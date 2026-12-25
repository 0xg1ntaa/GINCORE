# GINCORE

**Your Personal AI Maid. One Shared Brain.**

A local-first Windows workspace that brings project context, files, conversation archives and checkpoint history together for compatible AI agents.

[Download GINCORE for Windows](https://github.com/0xg1ntaa/GINCORE/releases/latest) · [Release notes](release_notes.md)

![GINCORE Observatory dashboard with fictional project data](gincore-observatory.png)

*Illustrative dashboard with synthetic project, checkpoint and connection data; not evidence of live provider activity.*

## What it does

- **Observatory** — a graphite dashboard with interactive orbital agents, smooth round particles, adaptive rendering and connection status.
- **Shared context** — register a project folder, index supported files, and retrieve project context over local MCP.
- **Smart Handoff** — review the latest checkpoint, recent files, decisions, next steps and context freshness before switching agents.
- **Timeline** — filter recorded checkpoints, file changes, archives and relay activity. Historical review does not roll files back.
- **Historical import** — import a ChatGPT export or supported portable public JSON in batches; preview and deduplicate results before saving.
- **Local Codex history** — where a compatible Codex app-server is available, preview and import saved conversations belonging to the chosen, registered project.
- **Automatic checkpoint and context delivery** — optional project-scoped hooks for Antigravity and Codex. Supported event paths have been tested with synthetic fixtures, not verified in live native agent sessions.
- **Quota visibility** — refresh supported provider limits explicitly. Unknown or stale values are never represented as valid remaining quota.

## Compatibility

| Capability | Supported path |
| :--- | :--- |
| Project context / MCP | Compatible, explicitly connected local clients: Codex, Antigravity, OpenCode, Claude Desktop, Cursor and Gemini CLI (where available) |
| Automatic checkpoint and handoff | Supported Antigravity and Codex hook events; fixture-tested |
| Import existing Codex history | User-approved, read-only app-server import for the exact registered project; fixture-tested |
| Import existing ChatGPT history | User-selected account data export (JSON or ZIP), when the provider offers it |
| Other agents | Supported MCP integration or a compatible, user-prepared public export; native automatic history import is not universal |
| Quota | Supported authenticated native client/API; otherwise unknown |

GINCORE is not a replacement for an AI provider. It does not transfer account sessions, merge provider databases, create additional quota, or guarantee that any model has read a delivered handoff.

## Install on Windows

1. Open the [latest release](https://github.com/0xg1ntaa/GINCORE/releases/latest) and download the Windows x64 installer ZIP and its SHA-256 checksum file.
2. Verify the ZIP before opening it. In PowerShell:

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath ".\<downloaded-installer>.zip"
   ```

   Compare the resulting hash with the release checksum. A checksum verifies the downloaded bytes, not the publisher's identity.
3. Extract the complete ZIP and open **GINCORE-Setup.exe**.
4. Review the per-user installation location and select **Pasang GINCORE**. Windows 10/11 x64 is supported; administrator access and system Python are not required.
5. Launch GINCORE using the installed shortcut. On upgrade, the compatibility shortcut may still be called **OTAK**.

**Unsigned installer:** Windows may show an unknown-publisher warning. Only run a package from a source you trust, and do not disregard a warning if the package or provenance is unexpected.

Existing OTAK installations retain their technical identity, storage location and managed MCP integration paths. Close OTAK/GINCORE, active MCP sessions and its watcher before upgrading; back up your local data. Setup does not import anyone else's conversations.

## Your data stays yours

The local workspace uses the current Windows user's profile and a local database. Each user chooses their projects, agents and import sources. Conversation import and automatic context features are opt-in; no private account history, configuration, credentials or checkpoints are bundled with the installer. Historical archives do not become current checkpoints or get inserted automatically into live handoffs. Credential redaction is best effort, so review the material you choose to import.

## Bahasa Indonesia

GINCORE adalah ruang kerja AI lokal untuk mengelola konteks proyek, indeks berkas, checkpoint, arsip percakapan dan handoff antar-agent. Pengguna baru mulai dari penyimpanan lokal mereka sendiri. Riwayat Codex dapat diambil per proyek terdaftar apabila integrasi dan persetujuan pengguna tersedia; ChatGPT menggunakan ekspor akun resmi, bukan sinkronisasi universal saat instalasi.

Unduh ZIP installer melalui [Releases](https://github.com/0xg1ntaa/GINCORE/releases/latest), verifikasi SHA-256, ekstrak seluruh isi, lalu jalankan **GINCORE-Setup.exe**. Installer belum memiliki tanda tangan penerbit digital; hanya jalankan dari sumber tepercaya.

## Credits & distribution

The dashboard screenshot uses demonstration data. Its local Kim Ji-won photograph by Marie Claire Korea is licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Full source details and adaptations are credited in [PHOTO-ATTRIBUTION.txt](PHOTO-ATTRIBUTION.txt); the photograph's license is separate from the application. Neither the subject nor photographer endorses GINCORE.

This is a portfolio and binary-download repository. Application source code is not published here.