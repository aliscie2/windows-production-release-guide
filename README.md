# Production Windows Release Guide

This is a practical release playbook for shipping a production Windows desktop app, especially a Tauri v2 app that produces NSIS `.exe` or WiX `.msi` installers.

It combines prior model findings into one operating guide and resolves disagreements against the official Microsoft and Tauri documentation checked on 2026-06-11.

## Short Answer

For the least frightening user install experience, publish through the Microsoft Store.

For a Tauri v2 app today, the fastest production-ready path is usually:

1. Build a signed NSIS `.exe` or WiX `.msi`.
2. Sign the installer and every contained PE file: `.exe`, `.dll`, helper binaries, sidecars, and uninstallers.
3. Configure WebView2 as an offline installer for the Store build.
4. Host the signed installer at an immutable, versioned HTTPS URL.
5. Submit that URL in Partner Center as an EXE/MSI app.
6. Keep a signed direct-download path for beta users, enterprise users, or fallback distribution.

MSIX is still the cleanest Microsoft Store format when feasible because Store MSIX packages get Microsoft-managed signing and Store-native install/update behavior. The catch is that Tauri currently documents its Microsoft Store path around EXE/MSI installers, not native MSIX generation. Treat MSIX as the best advanced path and Store MSI/EXE as the pragmatic production path for a Tauri-first release.

Unsigned installers are not production artifacts.

## Decision Matrix

| Path | User warning profile | Who signs? | Main requirement | Recommendation |
|---|---|---|---|---|
| Microsoft Store MSIX | Best Store experience; no SmartScreen download warning for Store install | Microsoft re-signs Store packages | Package as MSIX and pass Store certification | Best if MSIX packaging is feasible |
| Microsoft Store MSI/EXE | Store install avoids browser-download SmartScreen friction | You sign the installer and all PE files | Versioned HTTPS URL, silent install, offline installer | Best immediate path for Tauri v2 |
| Direct website download, signed | May still show SmartScreen until reputation builds | You sign everything | Stable signing identity and clean download reputation | Good secondary/beta path |
| Direct website download, unsigned | High-friction SmartScreen warning or policy block | Nobody | None | Do not ship |

## What The Models Agreed On

The important shared findings were:

- Unsigned Windows installers are for local testing only.
- For MSI/EXE distribution, signing only the outer installer is not enough.
- Every Portable Executable file in the shipped payload must be signed.
- Store MSIX and Store MSI/EXE are different paths.
- Store MSI/EXE submissions require a stable, versioned HTTPS download URL.
- Direct-download SmartScreen reputation cannot be guaranteed on day one, even for signed files.

## How To Resolve The Disagreements

### Store MSIX vs Store MSI/EXE

The lowest-warning path in principle is Microsoft Store distribution, and the most Store-native package is MSIX. Microsoft documents MSIX as the richer Store path, with Store hosting, Store signing, and OS-managed updates.

For Tauri v2, the most direct path is Store MSI/EXE. Tauri's Microsoft Store guide currently says Tauri generates EXE and MSI installers and instructs developers to create an EXE/MSI Store app, use an offline WebView2 installer, sign the app, and upload the installer elsewhere.

So the practical decision is:

- Use Store MSI/EXE if you need the fastest Tauri production release.
- Prototype MSIX separately if zero-friction Store-native installation matters enough to justify the extra packaging work.

### OV, EV, and Artifact Signing

Follow Microsoft's SmartScreen documentation over older or conflicting secondary guidance. Microsoft's current SmartScreen guidance says EV certificates no longer bypass SmartScreen reputation. OV and EV signatures can show a verified publisher name, but a new app or new file hash may still be reported as unrecognized until reputation accumulates.

Artifact Signing, formerly Trusted Signing, is attractive for CI because it avoids hardware-token handling and integrates with Microsoft tooling. However, Microsoft currently limits public-trust Artifact Signing identity validation to organizations in the USA, Canada, the European Union, and the United Kingdom, plus individual developers in the USA and Canada. If your company is outside those regions, verify eligibility before designing your build system around it.

If Artifact Signing is not available for your legal entity, use a CA-issued OV code-signing certificate and wire it into your Windows build pipeline.

## Production Requirements For Store MSI/EXE

Microsoft's MSI/EXE Store requirements are strict:

- The package must be `.exe` or `.msi`.
- The binary and all contained PE files must be digitally signed by a certificate chaining to a CA in the Microsoft Trusted Root Program.
- Partner Center needs a versioned HTTPS download URL.
- The binary at that URL must not change after submission.
- Each update needs a new versioned URL.
- Install must be silent, although a UAC prompt is allowed.
- The installer must be standalone/offline, not a web-downloader stub.

Use a URL shape like:

```text
https://releases.example.com/app-name/v1.2.3/AppName_1.2.3_x64-setup.exe
```

Avoid download pages, login gates, mutable "latest" URLs, and CDN rules that swap bytes behind the same URL.

## What Must Be Signed

Sign every PE file that ships to the user.

| Artifact | Sign? | Notes |
|---|---:|---|
| Outer NSIS setup `.exe` | Yes | Sign after payload files are finalized |
| Outer WiX `.msi` | Yes | Embedded payload files must also be signed |
| Main app `.exe` | Yes | Must be signed before installer packaging |
| Bundled `.dll` files | Yes | Any PE file in the install tree counts |
| Helper `.exe` files | Yes | Includes update helpers and service helpers |
| Sidecar binaries | Yes | Audit Tauri `externalBin` usage |
| NSIS uninstaller | Yes | It is a PE file too |
| Icons, images, JSON, config, WASM | No | Not PE files |

Recommended order:

1. Build the application binaries.
2. Sign inner `.exe` and `.dll` payload files.
3. Build the installer from the signed payload.
4. Sign the outer installer last.
5. Verify signatures on both the installer and unpacked payload.

## Tauri v2 Store MSI/EXE Configuration

For a Store MSI/EXE submission, prefer an offline WebView2 installer. Keep this in a separate config file so the Store build can differ from the direct-download build.

Create `src-tauri/tauri.microsoftstore.conf.json`:

```json
{
  "bundle": {
    "windows": {
      "webviewInstallMode": {
        "type": "offlineInstaller"
      }
    }
  }
}
```

Build with the base app first, then bundle with the Store override:

```bash
npm run tauri build -- --no-bundle
npm run tauri bundle -- --config src-tauri/tauri.microsoftstore.conf.json
```

Equivalent `yarn`, `pnpm`, `bun`, `deno`, and `cargo tauri` commands are also supported by Tauri.

## Signing Configuration

Use Tauri's Windows signing configuration to call your signing tool for produced Windows executables.

Example shape for Azure Artifact Signing or a compatible trusted-signing command:

```json
{
  "bundle": {
    "windows": {
      "signCommand": "trusted-signing-cli -e https://<region>.codesigning.azure.net -a <account-name> -c <certificate-profile> -d <app-name> %1"
    }
  }
}
```

Set signing credentials in the CI secret store, not in the repository.

Typical environment variables for an Entra app registration based setup:

```text
AZURE_CLIENT_ID=<client-id>
AZURE_TENANT_ID=<tenant-id>
AZURE_CLIENT_SECRET=<client-secret>
```

If you use a traditional OV certificate, use your certificate issuer's current instructions. Modern OV and EV certificates commonly require hardware-backed or cloud-backed private-key handling, so do not assume old `.pfx` workflows still apply to new certificates.

## Verification Commands

Run these checks on a Windows machine or Windows CI runner before publishing.

Audit every shipped PE file:

```powershell
Get-ChildItem -Recurse -Include *.exe,*.dll | ForEach-Object {
  $sig = Get-AuthenticodeSignature $_.FullName
  Write-Output "$($_.FullName): $($sig.Status)"
}
```

All production PE files should report `Valid`.

Verify a specific file with SignTool:

```powershell
signtool verify /pa /all .\AppName_1.2.3_x64-setup.exe
```

Test silent install:

```powershell
.\AppName_1.2.3_x64-setup.exe /S
```

For MSI:

```powershell
msiexec /i .\AppName_1.2.3_x64.msi /quiet /norestart
```

## Release Checklist

Use this as the production gate.

- Product name, publisher, version, icon, and installer metadata are final.
- Windows build uses release mode, not debug/dev mode.
- Store build uses offline WebView2 installer mode.
- Installer supports silent install.
- Installer is standalone and does not download app bits at install time.
- Main app executable is signed.
- All DLLs are signed.
- All helper EXEs and sidecars are signed.
- Uninstaller is signed.
- Outer installer is signed last.
- Signature verification passes on every shipped PE file.
- Installer has been tested on a clean Windows VM.
- Direct-download installer has been tested from the final HTTPS URL.
- Store URL is versioned and immutable.
- New app version uses a new URL.
- Release notes and support/contact URLs are ready.
- Partner Center account, app name, roles, and certification fields are ready.

## Partner Center Submission Flow

1. Enroll in Partner Center as an individual or company developer.
2. Create a new product and choose the EXE/MSI app path for a Tauri-native installer.
3. Reserve the app name.
4. Add package details:
   - Package URL: versioned HTTPS URL.
   - Architecture: `x64`, `arm64`, `x86`, or other applicable value.
   - Install parameters: `/S` for NSIS or the appropriate MSI silent command.
   - Supported language list.
5. Submit for certification.
6. For every update, upload a new signed installer to a new immutable URL and update the Store submission.

Use least-privilege access for people in Partner Center. Owner access should be reserved for account administration; build/release contributors usually only need submission-related roles.

## Direct Download Track

Keep a signed direct download even if the Store is primary. It is useful for beta testers, enterprise users, support recovery, and users who cannot access the Store.

Set expectations clearly:

- Signed direct downloads can still show SmartScreen prompts while reputation builds.
- Use the same publisher identity consistently.
- Do not rotate certificates or signing identities without a reason.
- Do not mutate released binaries after signing.
- Prefer versioned release assets over "latest" links.

GitHub Releases can work well for versioned public assets, but make sure the URL you give Partner Center is stable, direct, and version-specific.

## MSIX Option

If the team can invest in an advanced packaging path, evaluate MSIX:

- Package the Win32 app as MSIX using Microsoft's Desktop Bridge, MSIX Packaging Tool, Visual Studio packaging project, or a supported partner tool.
- Run the Windows App Certification Kit.
- Validate install, update, file associations, protocol handlers, app data paths, and uninstall behavior.
- Confirm that the app's runtime assumptions still work under MSIX packaging constraints.

MSIX is worth exploring when the Store is the only intended channel or when Store-native update and install behavior matter more than packaging simplicity.

## Known Pitfalls

- Signing only the installer and forgetting embedded `.dll` or sidecar `.exe` files.
- Rebuilding an installer after signing it, which invalidates the signature.
- Shipping a web installer to the Store path.
- Using a mutable URL such as `/latest/setup.exe`.
- Assuming EV removes all SmartScreen warnings.
- Assuming Artifact Signing is available in every country or region.
- Forgetting WebView2 offline installer mode for Store MSI/EXE.
- Testing on a developer machine only; always test on a clean Windows VM.

## Final Recommendation

For a production Tauri v2 Windows launch, ship:

1. Microsoft Store MSI/EXE as the primary public channel.
2. Signed direct-download NSIS EXE or MSI as a secondary channel.
3. A short MSIX feasibility spike if the team needs the most Store-native long-term path.

Do not spend money on EV solely to bypass SmartScreen. Do spend time making signing, timestamping, immutable URLs, silent install, and clean-VM verification boring and repeatable.

## Official References

- [Microsoft: SmartScreen reputation for Windows app developers](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)
- [Microsoft: How to distribute your Win32 application through Microsoft Store](https://learn.microsoft.com/en-us/windows/apps/distribute-through-store/how-to-distribute-your-win32-app-through-microsoft-store)
- [Microsoft: App package requirements for MSI/EXE app](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/app-package-requirements)
- [Microsoft: Upload app packages for MSI/EXE app](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/upload-app-packages)
- [Microsoft: Code signing options for Windows app developers](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft: Artifact Signing FAQ](https://learn.microsoft.com/en-us/azure/artifact-signing/faq)
- [Tauri: Microsoft Store distribution](https://v2.tauri.app/distribute/microsoft-store/)
- [Tauri: Windows installer](https://v2.tauri.app/distribute/windows-installer/)
- [Tauri: Windows code signing](https://v2.tauri.app/distribute/sign/windows/)
