# lewih-print-service

Lewih Print Service downloads (receipt printer daemon for Lewih apps).

Built from [agus08/salon-saas-daemon](https://github.com/agus08/salon-saas-daemon).
This repo only hosts distributable binaries — source lives in that repo.

## Latest: v0.1.1

- `releases/v0.1.1/lewih-printer-daemon-windows-v0.1.1.exe` — self-contained
  Windows daemon (Node SEA build, no Node.js install required)
- `releases/v0.1.1/lewih-print-service-android-v0.1.1.apk` — signed Android
  release build ("Lewih Print Service")
- `releases/v0.1.1/SHA256SUMS.txt` — checksums for both files

### Windows

1. Download the `.exe` and run it (no install needed).
2. It opens `http://127.0.0.1:9100` in your browser to configure the
   network printer IP/port.
3. Leave it running; the Salon SaaS web app prints through
   `http://127.0.0.1:9100/print` on the same machine.

### Android

1. Download the `.apk` and install it on the Android device connected to
   the printer's network (allow install from unknown sources if prompted).
2. Open **Lewih Print Service**, set the printer IP/port, and start the
   foreground service.
3. The Salon SaaS web app on the same device prints through
   `http://127.0.0.1:9100/print`.

## Verifying a download

```bash
sha256sum -c releases/v0.1.1/SHA256SUMS.txt
```

## Version history

- **v0.1.1** (2026-07-21) — printer settings fixes, Private Network Access
  CORS header for the Android daemon, receiptWidth form parsing fix.
- **v0.1.0** (2026-07-18) — first distributable builds: Windows SEA exe,
  signed Android release APK, Indonesian localization.
