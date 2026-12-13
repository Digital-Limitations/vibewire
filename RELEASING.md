# Release files and versioning

## Release files

**Windows x64** · [Online Setup](https://github.com/Digital-Limitations/vibewire/releases/download/v1.8.0/VibeWire-1.8.0-windows-x64-setup.exe) downloads selected components. [Offline Setup](https://github.com/Digital-Limitations/vibewire/releases/download/v1.8.0/VibeWire-1.8.0-windows-x64-offline-setup.exe) includes all selectable components. Both support Complete, Lite and Modular for free.

Neither installer is Windows Authenticode-signed. Compare your download with [SHA256SUMS.txt](https://github.com/Digital-Limitations/vibewire/releases/download/v1.8.0/SHA256SUMS.txt). The in-app updater verifies a separate publisher signature and the installer hash.

For browser installation and pairing, see the [Companion guide](README.md#browser-companion-223).

| File | Purpose |
| --- | --- |
| `component-manifest.json` | Component versions, dependencies, GitHub download locations, sizes, and checksums. |
| `RELEASE-NOTES.md` | The release notes included in the update workflow. The manifest includes their expected SHA-256. |
| `SHA256SUMS.txt` | The expected SHA-256 fingerprints. Use it to compare the installer you downloaded with the published copy. |
| `update-manifest-win-x64.json` | The Windows Stable updater’s metadata, including the release version, installer name, size, and SHA-256. |
| `update-manifest-win-x64.json.sig` | The detached publisher signature for the manifest. The updater checks it with its built-in public key. |
| GitHub’s **Source code (zip)** / **Source code (tar.gz)** | Automatic archives of the tagged repository. Use the setup executable to install Vibe Wire. |

To verify a manual download, open PowerShell in the folder containing the installer. Replace the sample name with your downloaded filename and compare the result with SHA256SUMS.txt from the same release.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\VibeWire-1.7.0-windows-x64-setup.exe
```

Compare the full hash with the installer line in `SHA256SUMS.txt` from the same release.

## Versioning policy

- Give every change to published installer bytes a new version and Git tag. Use a patch version such as `1.0.1` for compatible fixes.
- Publish the installer, release notes, checksums, and matching signed update metadata together. Verify the actual download and the upgrade from the prior release before announcing it.
- Keep the published installer, tag, and signed files for earlier versions intact. Changes to the GitHub release description can clarify instructions independently of the attached files.
- Use the existing Stable signature and manifest files. Stable remains the public default.

The 1.0.0 installer was refreshed once to enable bug reporting. Users who installed the first 1.0.0 build can rerun the current installer manually. Future installer fixes will have a new version so the updater can offer them.
