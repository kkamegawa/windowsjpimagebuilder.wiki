# Plan: Fix image build timeout caused by update loop and language pack

- Issue: [#19](https://github.com/kkamegawa/windowsjpimagebuilder/issues/19)
- Pull request: [#20](https://github.com/kkamegawa/windowsjpimagebuilder/pull/20)
- Japanese version: [Plan 19 Fix image build timeout ja](https://github.com/kkamegawa/windowsjpimagebuilder/wiki/Plan-19-Fix-image-build-timeout_ja)

## Background

The `itws2025jpeast` build failed with `Operation timed out` after exceeding
`buildTimeoutInMinutes: 240`. The customization log identifies two independent problems,
both reproduced in the preceding run, so neither is transient.

1. The `WindowsUpdate` customizer detects, installs and reboots for KB5007651 (Windows
   Security platform update) in an endless loop. The update is installed by Defender and
   is never recorded as installed by the Windows Update agent. The failed build repeated
   the cycle 57 times over about 166 minutes. `updateLimit` does not bound this, because
   the Packer windows-update provisioner re-runs its in-VM script with a fresh counter
   after every reboot.
2. The inline `Install-Language -Language ja-JP -CopyToSettings -Verbose` customizer ran
   for about 61 minutes and then failed with ErrorCode `-2147024894` (`0x80070002`,
   ERROR_FILE_NOT_FOUND) and "Language pack or features could only be partially
   installed", without indicating which Feature on Demand was missing.

Time budget of the failed run:

| Time (UTC) | Step | Duration |
| --- | --- | --- |
| 20:32-20:39 | VM creation, WinRM, .NET 4.8.1, PowerShell 7.6.6 | ~7 min |
| 20:39-21:40 | `Install-Language ja-JP` (failed) | ~61 min |
| 21:40-21:45 | Restart, ja-JP defaults, first Windows Update batch | ~5 min |
| 21:45-00:30 | KB5007651 loop, 57 iterations | ~166 min |
| 00:30 | Cancelled on timeout, VM deleted | - |

## Goals

- The Windows Server 2025 image build completes inside the existing 240 minute budget.
- A language pack problem is visible in the build log as the specific component that
  failed, instead of a single opaque one hour call.
- The same update loop cannot occur in the 2019 and 2022 templates.

## Scope

| Item | In scope |
| --- | --- |
| `WindowsUpdate` filters in all four image templates | Yes |
| ja-JP install step of the Windows Server 2025 template | Yes |
| `Initialize-VM.ps1` and its checksum in four templates | No - avoided by design |
| `buildTimeoutInMinutes` | No - see Out of scope |
| Windows Server 2019 / 2022 language pack scripts | No - they do not use `Install-Language` |

## Design

### 1. Exclude the updates that cause the loop

Add title based exclusions to the `filters` array of the `WindowsUpdate` customizer in
`images/windows2019image.bicep`, `images/windows2019image_gen2.bicep`,
`images/windows2022image.bicep` and `images/windows2025image.bicep`:

```bicep
filters: [
  'exclude:$_.Title -like \'*Preview*\''
  'exclude:$_.Title -like \'*Windows Security platform*\''
  'exclude:$_.Title -like \'*KB 5007651*\''
  'exclude:$_.Title -like \'*KB2267602*\''
  'include:$true'
]
```

`*Windows Security platform*` matches the localized Japanese title as well, because the
product name itself is not translated. `KB 5007651` is written with the space that the
update title uses.

KB2267602 (Defender security intelligence) is excluded for a different reason: it is
about 1.5 GB per download and is refreshed daily, so it has no value in a golden image.

All four templates are changed because they share the same filter block and KB5007651 is
offered on Windows Server 2019 and 2022 as well.

### 2. Bound and instrument the ja-JP install

Replace the inline customizer with `images/Windows2025/Install-JapaneseLanguage.ps1`,
referenced by `scriptUri` and `sha256Checksum` like every other script in this
repository.

`Install-Language` stays the primary mechanism, because it is the supported way to
install a display language on Windows Server. The script wraps it so that it:

1. re-enables automatic updates for the duration of the install, so the Features on
   Demand source is reachable, and restores the original `NoAutoUpdate` value in a
   `finally` block. `Initialize-VM.ps1` is therefore left untouched and its checksum
   stays valid in all four templates;
2. derives one deadline from `-TimeoutMinutes` (default 25) that covers the whole step:
   `Install-Language` and every `Add-WindowsCapability` retry run under the remaining
   time, and the retry loop stops once the deadline is exhausted, so no single download
   can consume the build budget. The operations run in a child Windows PowerShell
   process rather than a background job, because the job infrastructure is unavailable
   when the host runs in a restricted language mode, and a child process can be killed
   outright when the deadline is reached;
3. reports every ja-JP and und-JPAN capability as `Installed` or `NotPresent` and
   retries the missing ones individually with `Add-WindowsCapability`, so the log names
   the component that failed;
4. fails only when the language itself is missing, checked with `Get-InstalledLanguage`
   - the same precondition `install-languagepack.ps1` already uses. Missing optional
   capabilities are warnings, because several are not offered for the Server SKU.

## Out of scope

`buildTimeoutInMinutes` stays at 240. The update loop was unbounded, so raising the
timeout would only delay the same failure. With the filters in place the expected build
time is roughly 90-100 minutes.

## Verification

- `az bicep build` succeeds for all four templates.
- The compiled ARM JSON emits the filter strings and the new `scriptUri` /
  `sha256Checksum` as intended.
- The filter expressions are evaluated in PowerShell against the update titles taken
  from the failed build's customization log:

  | Update title | Expected | Result |
  | --- | --- | --- |
  | Windows Security platform ... KB 5007651 | excluded | excluded |
  | Defender security intelligence KB2267602 | excluded | excluded |
  | Cumulative Update Preview KB5065999 | excluded | excluded |
  | Cumulative update KB5065426 | included | included |
  | Defender platform KB4052623 | included | included |
  | Malicious Software Removal Tool KB890830 | included | included |

- `Install-JapaneseLanguage.ps1` parses cleanly with the PowerShell language parser.
- `sha256Checksum` matches the git blob (LF) content, which is what
  `raw.githubusercontent.com` serves.

## Rollout

The Azure Pipelines definition deletes and recreates each image template before
deploying, so the immutability of `customize` on an existing template is not a concern.
After the pull request is merged, the next scheduled run picks up the change; a manual
run can be triggered earlier to confirm the build time.

The scripts are fetched from the `main` branch by `scriptUri`, so the new script must be
merged to `main` before a build is started, otherwise the `sha256Checksum` check fails.
