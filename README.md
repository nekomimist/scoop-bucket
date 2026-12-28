# nekomimist Scoop bucket

[![CI](https://github.com/nekomimist/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/nekomimist/scoop-bucket/actions/workflows/ci.yml)
[![Update manifests](https://github.com/nekomimist/scoop-bucket/actions/workflows/update.yml/badge.svg)](https://github.com/nekomimist/scoop-bucket/actions/workflows/update.yml)

Windows packages for [Scoop](https://scoop.sh/), downloaded directly from their
upstream GitHub Releases.

## Install

With Scoop installed, add this bucket once in PowerShell.

```powershell
scoop bucket add nekomimist https://github.com/nekomimist/scoop-bucket
```

Choose [nmf](#nmf), [nskkzime](#nskkzime) or [NV](#nv).

## nmf

```powershell
scoop install nekomimist/nmf
nmf
```

Scoop selects the x64 or ARM64 package for your machine. You can also launch
**Nekomimist Filer** from the Start menu's **Scoop Apps** folder.

### Update

Wait for file operations to finish and close all nmf windows and processes
before updating. Run these commands from a separate PowerShell window:

```powershell
scoop update
scoop update nmf
```

Then launch `nmf` again. The standard configuration and runtime state remain in
`%APPDATA%\nekomimist\nmf\`. Explicit `-profile`, `-config-dir`, or `-state-dir`
overrides still apply; pass the same options when switching from a manual ZIP
installation. Update any old shortcuts to use the Scoop installation.

## nskkzime

Scoop selects the ZIP for Windows x64 or Windows 11 ARM64.
If you use the experimental ARM64 package, unregister it first.
Open ARM64 PowerShell 7 as administrator in the experimental package folder.
Run `.\tools\install-arm64x.ps1 -Action Unregister`.
Sign out and back in before continuing.

Open a non-packaged PowerShell from Explorer or the Start menu.
Use a normal window under the account that will manage the IME.
Setup stops if it detects data virtualization in a packaged terminal.

```powershell
scoop bucket add extras
scoop install nekomimist/nskkzime
```

Scoop installs the x64 and x86 Visual C++ runtimes.
The x64 redistributable also includes the ARM64 runtime.
Native setup works without PowerShell 7.
Approve UAC as the same user. Setup registers the IME machine-wide.
It stores protected versions under `%ProgramFiles%\nskkzime`.
Scoop keeps its own copy under `package/`.
Use one managing user. Global installation is unsupported.

Open **nskkzime Settings** in the **Scoop Apps** Start menu folder.
Configure the SKK dictionaries and zenz model separately.
Run `nskkzime_config --check-cpu` to check inference support.
Packages exclude dictionaries, models, settings, and learned data.

Close applications before `scoop update nskkzime`. Updating keeps the old IME
registration until the new installer switches it, with recovery on registration
failure. Applications using the old DLL need to be restarted, or sign out and
back in. Scoop's package state and the IME's registration recovery are separate;
see the packaged README for `Status` and `Recover` commands.

`scoop uninstall nskkzime` unregisters the IME and removes this user's broker
startup entry. Protected program files and user data are retained.
Follow the upstream [complete removal instructions](https://github.com/nekomimist/nskkzime/blob/main/docs/PACKAGE_README.md#完全削除)
if you want to delete them too. `scoop cleanup` only cleans Scoop's copies; it does
not remove the protected IME version directories.

## NV

Install the image viewer and open a folder or archive from PowerShell.

```powershell
scoop install nekomimist/nv
nv .\photos
nv .\book.zip
```

Scoop selects the native x64 or ARM64 build. To open NV from the Start
menu, choose **NV Image Viewer** in **Scoop Apps**. Drop files onto the
window to view them. Press **F1** to see the version and keyboard shortcuts.

Close NV before running `scoop update nv`. By default, NV keeps settings in
`%APPDATA%\nekomimist\nv\config.json` across updates.

## Packages

| Package | Application | Architectures |
| --- | --- | --- |
| `nmf` | [Nekomimist Filer](https://github.com/nekomimist/nmf) | x64, ARM64 |
| `nskkzime` | [nskkzime](https://github.com/nekomimist/nskkzime) | x64, Windows 11 ARM64 (both include an x86 IME DLL) |
| `nv` | [NV Image Viewer](https://github.com/nekomimist/nv) | x64, ARM64 |

Each package installs the full upstream ZIP, including `LICENSE` and
`licenses/`. The `nmf` package also includes `THIRD_PARTY_LICENSES.txt`.
The `nv` package includes `THIRD_PARTY_NOTICES.md`.

## Maintenance

The manifests in [bucket/](bucket/) track stable upstream releases.
The **Update manifests** workflow checks every four hours using Scoop's `checkver`
and `autoupdate` support, and commits updated versions, URLs, and SHA-256 hashes
to `main`. Hashes come from the release's `.zip.sha256` files. Prereleases are
excluded. No separate personal access token is needed; the workflow uses this
repository's `GITHUB_TOKEN` with `contents: write`.

After publishing an upstream release, maintainers can run **Update manifests**
from the Actions tab to refresh the bucket immediately. Scheduled runs may be
delayed by GitHub; GitHub also disables schedules in public repositories after
60 days without repository activity. Re-enable the schedule in Actions if it
has been disabled.

To check or update locally with Scoop installed:

```powershell
.\bin\checkver.ps1 nmf
.\bin\checkver.ps1 nmf -Update
```

CI runs Scoop's standard bucket validation on Windows PowerShell and PowerShell
7. To run it locally, install the `BuildHelpers` and `Pester` (5.2 or newer)
PowerShell modules, then run `.\bin\test.ps1`.

Automation uses [ScoopInstaller/GithubActions](https://github.com/ScoopInstaller/GithubActions)
and the conventions of [BucketTemplate](https://github.com/ScoopInstaller/BucketTemplate).

## License

The bucket definitions and maintenance files are MIT licensed; see [LICENSE](LICENSE).
Each packaged application retains its own license and bundled third-party notices.
