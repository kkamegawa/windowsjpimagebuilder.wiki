# 計画: 更新プログラムのループと言語パックによるイメージビルドのタイムアウト修正

- Issue: [#19](https://github.com/kkamegawa/windowsjpimagebuilder/issues/19)
- Pull request: [#20](https://github.com/kkamegawa/windowsjpimagebuilder/pull/20)
- English version: [Plan 19 Fix image build timeout](https://github.com/kkamegawa/windowsjpimagebuilder/wiki/Plan-19-Fix-image-build-timeout)

## 背景

`itws2025jpeast` のビルドが `buildTimeoutInMinutes: 240` を超過し `Operation timed out`
で失敗しました。customization.log から独立した2つの問題が特定でき、いずれも直前の
ビルドでも再現しているため、一時的な障害ではありません。

1. `WindowsUpdate` カスタマイザが KB5007651 (Windows Security platform の更新プログラム)
   の検出・インストール・再起動を無限に繰り返します。この更新は Defender 自身が
   インストールするため、Windows Update エージェント側に適用済みとして記録されません。
   失敗したビルドではこのサイクルが約166分間で57回繰り返されました。`updateLimit` では
   抑止できません。Packer の windows-update プロビジョナは再起動のたびに VM 上の
   スクリプトをカウンタをリセットして再実行するためです。
2. インラインの `Install-Language -Language ja-JP -CopyToSettings -Verbose` カスタマイザが
   約61分実行された後、ErrorCode `-2147024894` (`0x80070002`, ERROR_FILE_NOT_FOUND) と
   「Language pack or features could only be partially installed」で失敗しました。
   どの Feature on Demand が取得できなかったかは出力されません。

失敗したビルドの時間内訳:

| 時刻 (UTC) | 工程 | 所要 |
| --- | --- | --- |
| 20:32-20:39 | VM作成、WinRM、.NET 4.8.1、PowerShell 7.6.6 | 約7分 |
| 20:39-21:40 | `Install-Language ja-JP` (失敗) | 約61分 |
| 21:40-21:45 | 再起動、ja-JP 既定化、初回 Windows Update | 約5分 |
| 21:45-00:30 | KB5007651 のループ、57回 | 約166分 |
| 00:30 | タイムアウトによりキャンセル、VM削除 | - |

## 目標

- Windows Server 2025 のイメージビルドが既存の240分の予算内で完了すること。
- 言語パックの問題が、1時間のブラックボックスではなく、失敗した具体的なコンポーネント名
  としてビルドログに現れること。
- 同じ更新ループが 2019 および 2022 のテンプレートでも発生しないこと。

## スコープ

| 項目 | 対象 |
| --- | --- |
| 4つのイメージテンプレートの `WindowsUpdate` フィルタ | 対象 |
| Windows Server 2025 テンプレートの ja-JP 導入手順 | 対象 |
| `Initialize-VM.ps1` と4テンプレート分のチェックサム | 対象外 (設計で回避) |
| `buildTimeoutInMinutes` | 対象外 (「対象外の項目」参照) |
| Windows Server 2019 / 2022 の言語パックスクリプト | 対象外 (`Install-Language` 未使用) |

## 設計

### 1. ループの原因となる更新プログラムを除外する

`images/windows2019image.bicep`、`images/windows2019image_gen2.bicep`、
`images/windows2022image.bicep`、`images/windows2025image.bicep` の `WindowsUpdate`
カスタマイザの `filters` に、タイトルベースの除外を追加します。

```bicep
filters: [
  'exclude:$_.Title -like \'*Preview*\''
  'exclude:$_.Title -like \'*Windows Security platform*\''
  'exclude:$_.Title -like \'*KB 5007651*\''
  'exclude:$_.Title -like \'*KB2267602*\''
  'include:$true'
]
```

`*Windows Security platform*` は製品名自体が翻訳されないため、日本語化されたタイトルにも
一致します。`KB 5007651` は更新タイトルの表記どおり空白を含めて指定します。

KB2267602 (Defender セキュリティ インテリジェンス) は別の理由で除外します。1回あたり
約1.5GB あり日次で更新されるため、ゴールデンイメージに焼き込む価値がありません。

4つのテンプレートすべてを変更するのは、同一のフィルタブロックを共有しており、KB5007651 は
Windows Server 2019 および 2022 にも提供されるためです。

### 2. ja-JP 導入に上限と可観測性を持たせる

インラインのカスタマイザを `images/Windows2025/Install-JapaneseLanguage.ps1` に置き換え、
本リポジトリの他のスクリプトと同様に `scriptUri` と `sha256Checksum` で参照します。

`Install-Language` は Windows Server で表示言語を導入する際のサポートされた方法であるため、
主たる手段として維持します。スクリプトはこれを次のようにラップします。

1. インストール中のみ自動更新を再度有効化して Feature on Demand の取得元に到達できる
   ようにし、`finally` ブロックで元の `NoAutoUpdate` の値を復元する。これにより
   `Initialize-VM.ps1` は無改変のままとなり、4テンプレートのチェックサムも有効なまま
   維持される。
2. `-TimeoutMinutes` (既定25分) から工程全体を覆う単一の期限を導出する。
   `Install-Language` と各 `Add-WindowsCapability` のリトライはいずれも残り時間の範囲で
   実行され、期限を使い切った時点でリトライを打ち切る。これにより個々のダウンロードが
   ビルド全体の予算を消費することはない。実行はバックグラウンドジョブではなく子の
   Windows PowerShell プロセスで行う。ホストが制限付き言語モードで動作する場合ジョブ
   基盤が利用できないことと、期限到達時に子プロセスなら確実に終了させられるためである。
3. ja-JP および und-JPAN の各 capability を `Installed` / `NotPresent` として出力し、
   不足分を `Add-WindowsCapability` で個別に再試行して、失敗したコンポーネント名を
   ログに残す。
4. 言語本体が導入されていない場合のみ失敗とする。判定には `install-languagepack.ps1` が
   既に使用している `Get-InstalledLanguage` を用いる。オプションの capability の欠落は
   警告に留める。Server SKU には提供されないものが複数あるためである。

## 対象外の項目

`buildTimeoutInMinutes` は240分のまま据え置きます。更新のループには上限がなかったため、
タイムアウトを延ばしても同じ失敗を先送りするだけです。フィルタ適用後の想定所要時間は
約90〜100分です。

## 検証

- 4つのテンプレートすべてで `az bicep build` が成功すること。
- コンパイル後の ARM JSON に、意図したフィルタ文字列と新しい `scriptUri` /
  `sha256Checksum` が出力されること。
- 失敗したビルドの customization.log から採取した更新タイトルに対して、フィルタ式を
  PowerShell で評価すること。

  | 更新タイトル | 期待 | 結果 |
  | --- | --- | --- |
  | Windows Security platform ... KB 5007651 | 除外 | 除外 |
  | Defender セキュリティ インテリジェンス KB2267602 | 除外 | 除外 |
  | 累積更新プログラム (Preview) KB5065999 | 除外 | 除外 |
  | 累積更新プログラム KB5065426 | 適用 | 適用 |
  | Defender プラットフォーム KB4052623 | 適用 | 適用 |
  | 悪意のあるソフトウェアの削除ツール KB890830 | 適用 | 適用 |

- `Install-JapaneseLanguage.ps1` が PowerShell のパーサで構文エラーなく解析できること。
- `sha256Checksum` が git blob (LF) の内容と一致すること。これが
  `raw.githubusercontent.com` が配信する内容である。

## 展開

Azure Pipelines の定義はデプロイ前に各イメージテンプレートを削除して再作成するため、既存
テンプレートの `customize` の不変性は問題になりません。プルリクエストのマージ後、次回の
スケジュール実行で変更が反映されます。ビルド時間を早期に確認する場合は手動実行できます。

スクリプトは `scriptUri` により `main` ブランチから取得されるため、ビルドを開始する前に
新しいスクリプトが `main` にマージされている必要があります。そうでない場合
`sha256Checksum` の検証に失敗します。
