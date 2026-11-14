# Pin PowerShell Core to 7.6.10 in Azure Image Builder

[日本語](https://github.com/kkamegawa/windowsjpimagebuilder/wiki/powershell-core-7-6-10-pin_ja)

## Summary

Pin PowerShell Core to version 7.6.10 in the Windows Server 2022 and 2025 Azure Image Builder templates. A shared installer downloads the official x64 MSI, verifies its SHA-256 checksum, installs it silently, and confirms the installed version. This removes the build's dependency on the asset layout of whichever GitHub release is currently latest.

## Tracking

| Type | Issue |
|---|---|
| Related install method | [Issue #16](https://github.com/kkamegawa/windowsjpimagebuilder/issues/16) |
| Related AIB installation behavior | [Issue #17](https://github.com/kkamegawa/windowsjpimagebuilder/issues/17) |

## Background

The Windows Server 2022 and 2025 image builds both failed in the PowerShell Core installation step with `PowerShell MSI asset not found in latest release`. The installer depended on discovering an MSI in the latest non-preview release, so a change in release packaging could fail both builds before validation or distribution. The Azure templates also contained an `InstallPowerShellCore` customizer that was missing from the repository's Bicep definitions.

The requested version is available from the [official PowerShell 7.6.10 release](https://github.com/PowerShell/PowerShell/releases/tag/v7.6.10).

## Design

1. Add `images/common/Install-PowerShellCore-GitHub.ps1` as a Windows PowerShell 5.1-compatible installer. It uses the explicit `v7.6.10` x64 MSI URL, verifies the release SHA-256 before installation, runs `msiexec` silently, checks that `pwsh.exe` reports 7.6.10, and removes the downloaded MSI. Microsoft Update integration for the MSI is disabled so this build stays on the requested version until the template is deliberately changed.
2. Add the script as an elevated PowerShell customizer to `images/windows2022image.bicep` and `images/windows2025image.bicep`, with a `sha256Checksum` for the script. Place it after the UDP port exclusion step, matching the effective Azure template order.
3. Keep Windows Server 2019 and the live Azure resources outside this change. Deploying the updated Bicep and running a new Azure Image Builder build are separate rollout actions.

## Implementation phases

1. Add the version-pinned installer with MSI integrity and installed-version checks.
2. Wire the shared script into the Windows Server 2022 and 2025 templates and set its checksum.
3. After the change is merged, deploy the template updates and confirm a new image build installs PowerShell Core 7.6.10 successfully.

## Verification

- Confirm the pinned asset URL and MSI SHA-256 against the official PowerShell release.
- Confirm that both Bicep templates reference the same script URI and that their `sha256Checksum` matches the script content.
- The installer checks its downloaded MSI checksum and verifies `pwsh.exe` reports exactly 7.6.10 during an image build.
- Run `az bicep build` for both templates and verify a new Azure Image Builder run after deployment. These live build checks are not part of this repository edit.
