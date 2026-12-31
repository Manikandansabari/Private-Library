# Document Saver

A local document library for this computer. Create an account to keep each
person's library separate. It does not require an Azure subscription. Email and
password sign-in works offline.

## Run it

1. Install Node.js 20 or newer.
2. From this folder, run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite (normally
   `http://localhost:5173/`).

The web app and API bind to `127.0.0.1`; they are not exposed to your network.
Stop the app with Ctrl+C in the terminal.

## Local files

On Windows, documents are stored under
`%LOCALAPPDATA%\Document Saver` by default. Other operating systems use
`~/.document-saver`. Documents, profile photos, and searchable metadata are kept separately, so
closing or restarting the app does not remove saved documents.

To select another storage folder, set `DOCUMENT_SAVER_DATA_DIR` before starting
the app. For example, in PowerShell:

```powershell
$env:DOCUMENT_SAVER_DATA_DIR = "D:\My Documents\Document Saver"
npm run dev
```

The storage folder contains the original documents, metadata, local accounts,
and hashed sign-in sessions. Back up the entire folder while the app is stopped
and protect the backup like your documents. Passwords are stored as scrypt
hashes; active sessions use expiring, HttpOnly cookies. Account access is
restricted by the app, but documents are not encrypted at rest. Enable Windows
device encryption or BitLocker to protect files if the computer is lost. This
app does not sync files between devices or provide online account recovery.

## Features

- Upload any file type up to 500 MB.
- Search by filename, folder, tag, or note.
- Organize files with folders and tags; add notes.
- Download or delete files.
- Create an account, edit its profile, change its password, and sign out other
  active sessions.
- Upload or remove a PNG, JPEG, or WebP profile photo (up to 2 MB).
- Preview PDF, common raster image, and plain-text files. Larger files and
  unsupported formats can still be downloaded.
