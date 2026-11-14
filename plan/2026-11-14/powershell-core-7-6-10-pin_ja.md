# Azure Image Builder の PowerShell Core を 7.6.10 に固定

[English](https://github.com/kkamegawa/windowsjpimagebuilder/wiki/powershell-core-7-6-10-pin)

## 概要

Windows Server 2022 および 2025 の Azure Image Builder テンプレートで、PowerShell Core のバージョンを 7.6.10 に固定します。共通インストーラーが公式 x64 MSI をダウンロードし、SHA-256 チェックサムを検証してからサイレントインストールし、導入済みのバージョンを確認します。これにより、最新の GitHub リリースで MSI のファイル構成が変わるとビルドが失敗する依存をなくします。

## 関連 Issue

| 種別 | Issue |
|---|---|
| 関連する導入方法 | [Issue #16](https://github.com/kkamegawa/windowsjpimagebuilder/issues/16) |
| 関連する AIB のインストール挙動 | [Issue #17](https://github.com/kkamegawa/windowsjpimagebuilder/issues/17) |

## 背景

Windows Server 2022 と 2025 のイメージビルドは、PowerShell Core のインストール工程で `PowerShell MSI asset not found in latest release` として失敗しました。インストーラーが最新の非プレビューリリースから MSI を動的に探すため、リリースのパッケージ構成が変わると、検証や配布に進む前に両方のビルドが失敗します。また、Azure 上のテンプレートには `InstallPowerShellCore` カスタマイザーが含まれていましたが、リポジトリの Bicep 定義には反映されていませんでした。

指定バージョンは[PowerShell 7.6.10 の公式リリース](https://github.com/PowerShell/PowerShell/releases/tag/v7.6.10)から取得できます。

## 設計

1. Windows PowerShell 5.1 互換の `images/common/Install-PowerShellCore-GitHub.ps1` を追加します。明示した `v7.6.10` の x64 MSI URL を使い、導入前にリリースの SHA-256 を検証し、`msiexec` でサイレントインストールした後、`pwsh.exe` が 7.6.10 を返すことを確認して MSI を削除します。テンプレートを意図的に変更するまでは指定バージョンを維持するため、この MSI の Microsoft Update 連携を無効にします。
2. `images/windows2022image.bicep` と `images/windows2025image.bicep` に、昇格実行する PowerShell カスタマイザーとしてスクリプトを追加し、`sha256Checksum` を設定します。Azure 上の実効テンプレートと同じ順序になるよう、UDP ポート除外の後に配置します。
3. Windows Server 2019 と稼働中の Azure リソースはこの変更の対象外です。Bicep のデプロイと新しい Azure Image Builder ビルドの実行は、別の展開作業とします。

## 実装フェーズ

1. MSI の整合性と導入後のバージョンを検証する、バージョン固定インストーラーを追加します。
2. 共通スクリプトを Windows Server 2022/2025 のテンプレートから呼び出し、チェックサムを設定します。
3. 変更をマージした後にテンプレートをデプロイし、新しいイメージビルドで PowerShell Core 7.6.10 が正常に導入されることを確認します。

## 検証

- 固定した MSI の URL と SHA-256 が PowerShell 公式リリースと一致することを確認します。
- 2つの Bicep テンプレートが同じスクリプト URL を参照し、`sha256Checksum` がスクリプトの内容と一致することを確認します。
- イメージビルド中にインストーラーが MSI のチェックサムを検証し、`pwsh.exe` が正確に 7.6.10 を返すことを確認します。
- 両テンプレートに `az bicep build` を実行し、デプロイ後の Azure Image Builder 実行を確認します。これらのライブビルド検証は、今回のリポジトリ変更には含みません。
