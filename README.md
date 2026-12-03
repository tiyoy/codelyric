# CodeLyric Studio — 9:16 TypeScript Coding Lyric Video

🌐 **Live Demo:** [https://tiyoy.github.io/codelyric/](https://tiyoy.github.io/codelyric/)

Aplikasi web single-file (**HTML, CSS, JavaScript**) untuk membuat video lirik vertikal **9:16 (1080×1920)** bergaya coding **TypeScript di VS Code Dark Mode** dengan efek visual sinematik, **perpindahan angle kamera 3D dinamis (Multi-Angle)**, sinkronisasi audio, dan perekaman video HD hingga **120 FPS**.

---

## ✨ Fitur Utama

### 1. Tampilan IDE & Tipografi
- Tema pitch-black dark mode (`#08080a`) dengan chrome UI VS Code minimalis: tab aktif, tab kedua, dan breadcrumb (`[NAMA_FILE.ts] › fn [NAMA_FUNGSI]`) yang dapat dikustomisasi secara real-time.
- Font monospace modern (**JetBrains Mono** / **Fira Code**) dengan syntax highlighting neon cerah (`keyword`, `function`, `variable`, `string`, `type`, `emotion`, `comment`, `operator`).

### 2. Efek Visual Khas
- **Neon Bloom & Glow**: Pendar cahaya (`text-shadow`) neon kuat pada baris aktif serta kursor vertikal yang warnanya berubah dinamis mengikuti warna token yang sedang diketik.
- **Glossy Reflection**: Refleksi vertikal terbalik yang buram dan pudar tepat di bawah baris aktif seperti di atas kaca hitam mengilap.
- **3D Camera Tracking & Depth of Field**: Perspektif 3D miring (`rotateX`, `rotateY`, `rotateZ`) dengan fisika pegas (*spring physics*) yang mengikuti kursor secara mulus tanpa terpotong di sisi kanan, sementara baris di atasnya perlahan menjadi buram dan meredup.
- **Multi-Angle 3D Camera Cuts**: 8 preset sudut kamera 3D (*Low-Angle Left Dutch*, *High-Angle Right Sweep*, *Extreme Macro*, *Steep Right Profile*, *Left Whip Tilt*, *Wide Hero*, dll.) yang berpindah mulus dengan pivot tepat di posisi kursor sehingga teks tetap fokus di tengah frame.

### 3. Mikro-Interaksi IDE
- **Red Squiggly Error + Label**: Garis bergelombang merah dan badge error singkat pada kata kunci emosional/error.
- **IntelliSense Autocomplete**: Popup autocomplete muncul sesaat lalu memilih opsi pertama secara otomatis.
- **Typo + Backspace Natural**: Simulasi salah ketik 1 karakter lalu dihapus sebelum melanjutkan teks yang benar.
- **Outro Zoom-Out & Terminal**: Kamera zoom-out otomatis menyesuaikan lebar kode di akhir lagu dan panel **TERMINAL** terbuka di bawah menampilkan output eksekusi baris demi baris.

### 4. Kontrol Studio, Audio Sync & Export HD 120 FPS
- **Play/Pause**, **Restart**, dan **Timeline Scrubber** deterministik.
- **Upload Audio (MP3 / WAV / OGG / M4A)**: Sinkronisasi otomatis animasi dengan clock audio, dilengkapi toggle suara ketikan keyboard halus.
- **Upload / Export / Copy-Paste JSON**: Muat file `.json` lirik lewat tombol **↑ Upload JSON**, edit langsung di editor, atau unduh template lewat **↓ Export**.
- **Rekam Video HD (hingga 120 FPS / 48 Mbps)**: Dukungan `MediaRecorder` (`VP9` / `AV1` / `H.264`) dengan auto-crop frame 9:16, auto-maximize HD saat merekam, dan pencampuran audio otomatis.
- **Responsif**: Menyesuaikan ukuran layar desktop, laptop, tablet, hingga HP (portrait & landscape).

---

## 🚀 Cara Menjalankan

### Opsi 1 — Langsung di Browser
Buka file [`index.html`](./index.html) langsung menggunakan **Google Chrome** atau **Microsoft Edge**.

### Opsi 2 — Local Server (Direkomendasikan untuk Rekam Video Auto-Crop)
Jalankan server lokal di folder proyek agar fitur *Region Capture* (`CropTarget`) browser berjalan optimal:

```bash
npx http-server -p 8080
```

Lalu buka `http://localhost:8080` di browser.

---

## 📝 Format Data Lirik & Timing (JSON)

Anda bisa mengunggah file `.json` melalui tombol **↑ Upload JSON** atau menyalinnya langsung ke panel **Data Lirik & Timing (JSON)** lalu klik **Terapkan Lirik**.

```json
{
  "meta": {
    "workspace": "midnight-lyrics — VS Code",
    "tab1": "memory.ts",
    "tab2": "heart.d.ts",
    "fnName": "rememberYou"
  },
  "duration": 34.0,
  "outroStart": 25.5,
  "lines": [
    {
      "start": 0.4,
      "end": 2.8,
      "tokens": [
        { "t": "comment", "v": "// 02:14 AM — masih terjaga memikirkanmu" }
      ]
    },
    {
      "start": 6.3,
      "end": 9.8,
      "typo": { "at": 29, "wrong": "g", "pause": 0.28 },
      "tokens": [
        { "t": "plain", "v": "  " },
        { "t": "keyword", "v": "const " },
        { "t": "variable", "v": "hati" },
        { "t": "operator", "v": " = " },
        { "t": "string", "v": "\"pura-pura tenang\"" },
        { "t": "plain", "v": ";" }
      ]
    },
    {
      "start": 10.3,
      "end": 14.0,
      "tokens": [
        { "t": "plain", "v": "  " },
        { "t": "keyword", "v": "let " },
        { "t": "variable", "v": "rasa" },
        { "t": "operator", "v": " = " },
        {
          "t": "emotion",
          "v": "\"sakit_yang_tinggal\"",
          "error": "TS2322: Cannot heal 'sakit' automatically"
        },
        { "t": "plain", "v": ";" }
      ]
    },
    {
      "start": 14.5,
      "end": 18.6,
      "intellisense": {
        "at": 14,
        "showDuration": 1.15,
        "acceptText": "remember",
        "items": [
          { "label": "remember", "detail": "-> Promise<never>", "kind": "fn", "danger": true },
          { "label": "forget", "detail": "-> void", "kind": "fn", "danger": false }
        ]
      },
      "tokens": [
        { "t": "plain", "v": "  " },
        { "t": "keyword", "v": "await " },
        { "t": "variable", "v": "heart" },
        { "t": "plain", "v": "." },
        { "t": "function", "v": "remember" },
        { "t": "plain", "v": "(" },
        { "t": "string", "v": "\"namamu\"" },
        { "t": "plain", "v": ");" }
      ]
    }
  ],
  "terminal": [
    { "at": 26.3, "type": "cmd", "text": "$ npx ts-node memory.ts" },
    { "at": 29.7, "type": "error", "text": "✖ HeartbreakError: kamu === null" }
  ]
}
```

### Daftar Tipe Token (`t`)
| Tipe | Warna | Kegunaan |
| :--- | :--- | :--- |
| `keyword` | Ungu / Magenta Neon | `async`, `function`, `const`, `let`, `await`, `if`, `throw` |
| `function` | Biru Neon | Nama fungsi / method |
| `variable` | Cyan Neon | Nama variabel / objek |
| `string` | Kuning / Oranye Hangat | Teks lirik / string |
| `emotion` | Merah / Rose Neon | Kata emosional, `null`, nama Error |
| `type` | Emerald / Teal | Tipe TypeScript (`Promise`, `Malam`, `void`) |
| `number` | Pink Neon | Angka |
| `comment` | Abu-abu Italic | Komentar |
| `operator` | Indigo Terang | `=`, `:`, `===` |
| `plain` | Putih Lembut | Spasi, tanda baca, kurung |

---

## ⌨️ Shortcut Keyboard

| Tombol | Fungsi |
| :--- | :--- |
| `Space` | Play / Pause animasi |
| `F` | Masuk / keluar Mode Clean (Fullscreen untuk rekaman OBS) |
| `Esc` | Keluar dari Mode Clean |

---

## 🎬 Tips Hasil Video Paling Tajam (HD 120 FPS)
1. Gunakan browser **Chrome** atau **Edge** terbaru dan maksimalkan jendela browser (atau tekan `F11`).
2. Pastikan opsi **120 FPS (Ultra Smooth)**, **Ultra HD (48 Mbps)**, dan **Auto-Maximize HD saat Rekam** aktif.
3. Klik **● Rec HD**, pilih tab aplikasi ini pada dialog share browser — rekaman akan otomatis dimulai dari `00:00` dan mengunduh file `.webm` saat lagu selesai.
4. *Catatan*: Frame rate rekaman real-time mengikuti refresh rate layar Anda (monitor 120Hz+ merekam 120 FPS penuh; monitor 60Hz merekam 60 FPS Ultra HD).

---

## 👤 Kredit

Dibuat dengan niat baik dan secangkir kopi oleh **[Cecep Maulanaツ](https://www.instagram.com/cecep.maulana_/)**.
