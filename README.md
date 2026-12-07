<div align="center">

<img src="docs/img/banner.svg" alt="MIKU-BOT-REPO" width="100%"/>

# 📦 MIKU-BOT-REPO

### Repo script bot untuk **Miku Bot Launcher** 🎤

![Launcher](https://img.shields.io/badge/Untuk-Miku%20Bot%20Launcher-12A89F?style=for-the-badge&logo=android&logoColor=white)
![Format](https://img.shields.io/badge/Format-ZIP%20%2B%20index.json-3B8FE8?style=for-the-badge)
![Node](https://img.shields.io/badge/Node.js-Baileys-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

</div>

---

## 📖 Apa ini?

Repo ini adalah **etalase script bot**. Aplikasi Miku Bot Launcher membaca `index.json`, menampilkan daftar bot, lalu mengunduh dan memasangnya otomatis — mirip sistem skin pada aplikasi VTuber. 🎭

```mermaid
flowchart LR
    A[📱 Launcher] -->|baca| B[📜 index.json]
    B --> C[📦 scripts/*.zip]
    C -->|unduh & pasang| A
```

## 🗂️ Struktur

```text
MIKU-BOT-REPO/
├── index.json            📜 daftar bot
├── scripts/
│   └── miku-bot.zip      📦 script bot (zip)
├── docs/img/             🖼️ gambar README
└── README.md
```

## 🚀 Memakai repo ini

1. 🍴 Fork / upload repo ini ke akun GitHub kamu.
2. 📱 Di Miku Bot Launcher → tab **Skrip** → ikon ✏️ → isi:
   `https://github.com/USERNAME/MIKU-BOT-REPO`
3. 🔄 Segarkan daftar → pilih bot → **Unduh**.

> 💡 Launcher mencoba branch `master` lalu `main`. Branch lain: `https://github.com/USERNAME/MIKU-BOT-REPO/tree/nama-branch`.

## 📜 Format `index.json`

```json
{
  "scripts": [
    {
      "id": "miku-bot",
      "name": "MIKU-BOT",
      "version": "1.0.0",
      "author": "Cimon",
      "description": "Bot WhatsApp Baileys (comeback).",
      "zip": "scripts/miku-bot.zip"
    }
  ]
}
```

| Kolom | Wajib | Keterangan |
|---|:---:|---|
| `id` | ✅ | Huruf, angka, `-`, `_` (maks 64). Jadi nama folder di HP. |
| `name` | ➖ | Nama tampilan. |
| `version` | ➖ | **Naikkan** untuk memunculkan tombol *Perbarui* di aplikasi. |
| `author`, `description` | ➖ | Info pada kartu bot. |
| `zip` | ✅ | Path relatif ke `index.json` atau URL `https://…` penuh. |

## ➕ Menambah bot baru

1. 📁 Siapkan script bot, **zip** (boleh ada folder induk di dalamnya).
2. 📤 Taruh di `scripts/nama-bot.zip`.
3. 📝 Tambah entri di `index.json`.
4. ✅ Commit — selesai. Tidak perlu update APK!

## 🧩 Isi zip bot

```text
NAMA-BOT/
├── install-cmd.txt   🔧 perintah pasang paket (pkg) — dijalankan sekali
├── run-cmd.txt       ▶️ perintah menjalankan bot (mis. npm start)
├── package.json      📥 dipasang otomatis dengan `npm i`
├── settings.mjs      ⚙️ pengaturan → jadi formulir di aplikasi
├── launcher.json     🏷️ (opsional) label ramah untuk formulir
└── index.mjs …
```

**`install-cmd.txt`**
```bash
yes | pkg update && yes | pkg upgrade && yes | pkg install nodejs ffmpeg imagemagick
```

**`run-cmd.txt`**
```bash
npm start
```

**`launcher.json`** *(opsional)*
```json
{
  "name": "MIKU-BOT",
  "configFiles": ["settings.mjs"],
  "labels": {
    "phoneNumber": { "title": "Nomor WhatsApp bot", "hint": "Awali kode negara, tanpa +" },
    "balasan.error": { "title": "Pesan error" }
  }
}
```

## 🔄 Saat pengguna memperbarui

Kode ditimpa, tetapi file berikut **tidak disentuh**: `node_modules`, `settings.mjs/.js/.json`, `config.json/.js`, `.env`, sesi login (`jadibot-session`, `session*`, `auth*`), `temp`, `database`. 🛡️

## 🤖 Bot yang tersedia

| Bot | Versi | Deskripsi |
|---|---|---|
| 🎤 **MIKU-BOT** | 1.0.1 | Bot WhatsApp Baileys: pairing code, game, sticker, fake call, dll. |

---

<div align="center">

Dibuat dengan 💙 untuk **Miku Bot Launcher** · © MieKue ‖ A.ID Community

</div>
