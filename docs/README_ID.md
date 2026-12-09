<div align="center">

<img src="../assets/demo.gif" alt="Demo Live UI DynotchFlow — Pill Lirik, Tema Normal & Matte Minimalist" width="100%" />

<br />

# DynotchFlow (`v1.0.6`)

**Dynamic Island super ringan untuk Windows 10 & 11**  
*Lirik lagu sinkron otomatis · Tema Normal Glow & Matte Minimalist · Google Calendar (`.ics`) · Cuaca & Jadwal Sholat · Shelf drag-and-drop — **RAM di bawah 50 MB**.*

[![Release](https://img.shields.io/github/v/release/Asikraam/DynotchFlow?style=for-the-badge&color=38bdf8&logo=github)](https://github.com/Asikraam/DynotchFlow/releases)
[![Downloads](https://img.shields.io/github/downloads/Asikraam/DynotchFlow/total?style=for-the-badge&color=f59e0b&label=Downloads&logo=github)](https://github.com/Asikraam/DynotchFlow/releases)

[Back to English README](../README.md) · [Changelog](../CHANGELOG.md) · [Download Rilis](https://github.com/Asikraam/DynotchFlow/releases/latest)

</div>

---

## ✨ Kenapa Pakai DynotchFlow?

- **Sangat Ringan (`< 50 MB` RAM & `0%` CPU saat Idle):** Jalan di atas layar dengan bridge WinRT native super kecil (`NotchBridge.exe`, total RAM settled `~11–45 MB`), aman menemani kerja, browsing multi-tab, maupun main game tanpa bikin berat.
- **2 Tema Rapi (`Normal` Glow & `Matte` Minimalist):** Pilih tema **Normal** (cahaya adaptif sampul album + efek langit cuaca) atau **Matte Minimalist** (permukaan hitam bersih `#09090b` / `#121215` tanpa glow). Ukuran kedua tema **100% identik (`524×266`)** dan sudut lengkung atasnya halus tanpa garis kotak titlebar.
- **Lirik Sinkron Otomatis dari Berbagai Pemutar & Video:** Mendukung **Spotify**, **YouTube**, **YouTube Music**, **Chrome**, **Edge**, **Brave**, hingga **VLC**. Pintar mencocokkan lagu R&B/Rap (`$` → `s`), judul *VEVO / COLORS SHOW / Tiny Desk*, *cover* akustik, maupun *Slowed + Reverb* — baris pendek otomatis rata tengah di pill, baris panjang bergeser halus (*marquee*), dan diam rapi ke `Judul · Artis` saat intro/instrumen/outro tanpa tombol manual yang mengganggu.
- **Semua Kebutuhan Harian di Atas Layar:** Cek jadwal **Google Calendar**, **Cuaca BMKG & 5 Waktu Sholat**, atur volume Windows cukup dengan *scroll* mouse di ikon volume, dan simpan file/catatan sementara di **Notch Shelf**.

---

## 📦 Cara Unduh & Instal (Tanpa Coding)

Pilih file sesuai kebutuhan dari halaman [**GitHub Releases**](https://github.com/Asikraam/DynotchFlow/releases/latest):

| Platform | Paket | Keterangan |
| :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | `DynotchFlow-Setup-v1.0.6-win-x64.exe` | **Direkomendasikan** — Installer 1-klik ke `%LOCALAPPDATA%\Programs\DynotchFlow` + shortcut |
| **Windows 10 / 11 (x64)** | `DynotchFlow-v1.0.6-win-x64-Portable.zip` | **Portabel** — Ekstrak lalu langsung buka `DynotchFlow.exe` tanpa instalasi |
| **macOS / Linux** | *UI Source* | UI berjalan dari source; dukungan bridge native macOS/Linux menyusul |

### Langkah Instalasi
**Paling Cepat (1 Perintah PowerShell — Tanpa Git & Tanpa Node.js):**
```powershell
$ProgressPreference='SilentlyContinue'; [Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12; $r=Invoke-RestMethod "https://api.github.com/repos/Asikraam/DynotchFlow/releases/latest"; $u=($r.assets|Where-Object{$_.name -like "*Setup*.exe"}|Select-Object -First 1).browser_download_url; $f="$env:TEMP\DynotchFlow-Setup.exe"; Invoke-WebRequest $u -OutFile $f; Start-Process $f
```

Atau unduh manual:
1. Unduh **`DynotchFlow-Setup-v1.0.6-win-x64.exe`** *(atau file `.zip` portabel)* di [**GitHub Releases**](https://github.com/Asikraam/DynotchFlow/releases/latest).
2. Klik 2x `.exe` untuk memasang dan langsung menjalankan DynotchFlow *(jika update dari versi sebelumnya, langsung timpa tanpa uninstall — setting & kalender aman).*
3. **Jika muncul peringatan Windows Defender SmartScreen (*"Windows protected your PC"*):** Hal ini wajar untuk proyek open-source mandiri tanpa sertifikat berbayar. Cukup klik **More info** → **Run anyway**. Semua kode terbuka dan build binary diverifikasi lewat [**GitHub Actions CI**](https://github.com/Asikraam/DynotchFlow/actions).

---

## 🖼️ Tampilan Fitur & Dual Tema

| Tema Normal (`Music`, `Calendar`, `Weather`, `Shelf`) | Tema Matte Minimalist & Pill Lirik |
| :---: | :---: |
| <img src="../assets/preview-music.png" alt="Tema Normal Musik" /> | <img src="../assets/preview-matte.png" alt="Tema Matte Minimalist Musik" /> |
| <img src="../assets/preview-settings.png" alt="Settings Tema Normal" /> | <img src="../assets/preview-matte-settings.png" alt="Settings Tema Matte" /> |

*(Lihat pratinjau lengkap **Collapsed Pill**, **Calendar**, **Weather**, dan **Shelf** di [README Utama](../README.md#️-ui-gallery)).*

---

## ⚡ Pengaturan Kilat (10 Detik)

- **Atur Kota Cuaca & Jadwal Sholat *(Otomatis Deteksi Zona Waktu Global)*:**
  Saat pertama kali dijalankan di luar Indonesia, DynotchFlow otomatis mendeteksi kota dari zona waktu Windows pengguna tanpa pelacakan apa pun — langsung memakai **Open-Meteo + AlAdhan MWL** secara global dan **BMKG + Kemenag RI** di seluruh Indonesia. Kamu juga bisa mengubah kota kapan saja lewat **`⚙` (Settings)** → isi **City (Weather & Prayer)** → **Apply**.
- **Sambungkan Google Calendar *(100% Aman, Terisolasi & Lokal di PC Sendiri)*:**
  1. Buka tab **Calendar** → klik **Connect Google Calendar (.ics)** *(atau **`⚙` → Get Link**)*.
  2. Browser bawaan akan membuka halaman pengaturan Google Calendar milik **akun Google pengguna itu sendiri** *(tanpa akun/kredensial terpasang di repo)*. Pilih kalendermu → gulir ke **Secret address in iCal format** → klik **Copy**.
  3. DynotchFlow langsung mendeteksi link dari clipboard dan sinkron otomatis tiap 5 menit *(mendukung Google `.ics`, `webcal://` Outlook/iCloud, banyak link sekaligus, serta acara offline `+ Event`)*.
- **Notifikasi WhatsApp Web, Gemini, Telegram & Discord di Dynotch:**
  1. Izinkan **Notifications** untuk `web.whatsapp.com` di browser dan aktifkan **Desktop notifications** di Settings WhatsApp Web.
  2. Di **`⚙` Settings → App Notifications**, pilih gaya **`Full` / `Sender` / `Minimal`**, lalu klik **`Win Notif`** jika ingin mematikan *Show notification banners* (biarkan *Show notifications in notification center* ON) supaya notif hanya tampil di Dynotch atas tanpa pojok kanan bawah.

---

## ⌨️ Pintasan Keyboard & Tips Cepat

- `Alt + H` / `Ctrl + Alt + H` — Sembunyikan island ke tepi atas layar (*Auto-Hide Top Edge*), sentuh tepi atas layar dengan kursor untuk memunculkannya kembali.
- `Ctrl + Alt + N` — Sembunyikan / tampilkan island secara cepat.
- **Scroll mouse** di ikon volume pada pill — Naik/turunkan volume Windows kelipatan genap (`±2`).
- **Klik baris lirik** saat panel Music terbuka — Langsung lompat ke detik lagu yang diklik *(untuk pemutar yang mendukung seek)*.

---

## 🛠️ Jalankan dari Source Code (Cukup 4 Perintah)

Prasyarat: **Windows 10/11 (64-bit)** dan **Node.js 18+** *(memakai compiler bawaan Windows `.NET Framework 4.x csc.exe`, tidak perlu install Visual Studio)*.

```powershell
git clone https://github.com/Asikraam/DynotchFlow.git
cd DynotchFlow
npm install
npm start
```

`npm start` otomatis memanggil `scripts/build-bridge.js` untuk meng-compile `NotchBridge.exe` jika belum ada atau berubah, lalu langsung menjalankan DynotchFlow.

### Belum Punya Git atau Node.js? (Sekali Jalan Tanpa Restart PowerShell)
Jika muncul error teks merah di PowerShell (`git : The term 'git' is not recognized...` atau `npm : The term 'npm' is not recognized...`), cukup jalankan **1 perintah** sampai selesai:

- **Opsi 1 — All-in-One Sekali Jalan (Fleksibel: otomatis pasang Git + Node.js/npm via `winget` atau fallback `nodejs.org`/ZIP, refresh `PATH`, clone, & jalankan):**
  ```powershell
  irm https://raw.githubusercontent.com/Asikraam/DynotchFlow/main/scripts/install.ps1 | iex
  ```
  *(Menjalankan [scripts/install.ps1](../scripts/install.ps1) — tetap jalan meski belum ada Git, Node.js, ataupun `winget`, tanpa restart PowerShell.)*

- **Opsi 2 — Langsung Pasang Installer `.exe` via PowerShell (Tanpa Git & Tanpa Node.js):**
  ```powershell
  $r = Invoke-RestMethod "https://api.github.com/repos/Asikraam/DynotchFlow/releases/latest"; $u = ($r.assets | Where-Object { $_.name -like "*Setup*.exe" } | Select-Object -First 1).browser_download_url; $f = "$env:TEMP\DynotchFlow-Setup.exe"; Invoke-WebRequest $u -OutFile $f; Start-Process $f
  ```

- **Opsi 3 — Jalankan dari Source via ZIP (Tanpa Git, butuh Node.js 18+):**
  ```powershell
  $zip = "$env:TEMP\DynotchFlow.zip"
  Invoke-WebRequest -Uri "https://github.com/Asikraam/DynotchFlow/archive/refs/heads/main.zip" -OutFile $zip
  Expand-Archive -Path $zip -DestinationPath "$PWD" -Force
  Set-Location "$PWD\DynotchFlow-main"
  npm install
  npm start
  ```
