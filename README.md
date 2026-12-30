# Folio desktop downloads

**Folio PDF** lets you edit, mark up, combine and inspect PDFs. **Folio Reader** keeps EPUBs and PDFs in a personal library with notes and reading progress. Install either app or both.

| App | Apple Silicon · macOS 14 or later | Windows x64 |
| --- | --- | --- |
| Folio PDF | [Download DMG](https://github.com/bz8768/folio-releases/releases/latest/download/Folio-PDF-Mac.dmg) | [Download setup EXE](https://github.com/bz8768/folio-releases/releases/latest/download/Folio-PDF-Windows-x64-Setup.exe) |
| Folio Reader | [Download DMG](https://github.com/bz8768/folio-releases/releases/latest/download/Folio-Reader-Mac.dmg) | [Download setup EXE](https://github.com/bz8768/folio-releases/releases/latest/download/Folio-Reader-Windows-x64-Setup.exe) |

[Release notes and previous versions](https://github.com/bz8768/folio-releases/releases) · [SHA-256 checksums](https://github.com/bz8768/folio-releases/releases/latest/download/SHA256SUMS.txt)

## Optional Windows WebView2 previews

[Try the smaller Windows x64 installers](https://github.com/bz8768/folio-releases/releases/tag/v2026.12.30.1). They share the Microsoft Edge WebView2 runtime and install alongside the stable apps. Each preview keeps separate data and checks for signed preview updates. Save edits to copies of your PDFs when trying the new editor.

**Moving a Reader library** requires an empty preview profile. Close the old Reader, install the preview, then use **Folio Reader Preview - Export from Electron** in Start. Keep the unencrypted backup private. Choose the backup when you first open the preview. The old and new libraries stay independent. See the preview release notes for details.

## First installation

Save open work, end any sharing session and quit the previous version. If your copy has no update menu, install the latest version once to enable future updates.

- **Mac** — Open the signed, notarised disk image. Drag the app into Applications and launch it from there.
- **Windows** — Run the setup file for your user account. The installers currently lack a Windows publisher certificate. Windows may display an unknown-publisher warning. Check the file against the published SHA-256 checksum and follow your organisation’s software policy.

## Updates

Each app can check GitHub automatically. To check manually, use the app menu on Mac or **Updates** on Windows. The apps verify signed update information before installing new versions. Update checks do not send your documents, notes or reading history.

- **Mac** — Open the app menu, then **Automatic Updates**. Enable **Check Daily** and **Download and Install on Quit** for automatic installation. Finish sharing and save any drafts before quitting.
- **Windows** — Open **Updates** and enable **Check Automatically**. When a new version is offered, choose **Download** and **Install on Exit**. Complete setup after closing the app.

The XML and JSON assets are for the apps. Use the installers in the table above. GitHub’s generated source archives contain only the contents of this downloads repository.
