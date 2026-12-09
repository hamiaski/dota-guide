# Dota 2 Tactical Guide

Panduan taktis Dota 2 berbahasa Indonesia yang interaktif, ringan (tanpa build step), dan kompatibel untuk dibuka langsung di GitHub Pages maupun secara lokal.

**Live Site:** https://hamiaski.github.io/dota-guide/

---

## Struktur Halaman & Fitur

| Halaman | Fungsi | Konten Utama |
| --- | --- | --- |
| [`index.html`](index.html) | **Homepage (Entry GitHub Pages)** | Direktori 5 modul interaktif, pratinjau peta 7.39, strip cepat 5 role, ringkasan tata letak tim/lane, jadwal 15 menit pertama, dan 4 prinsip inti permainan. |
| [`dota_2_interactive_guide.html`](dota_2_interactive_guide.html) | **Workbench Panduan Interaktif (5 Tab)** | **1. Peta & Role:** Peta 7.39/7.42 interaktif 4 mode dengan seluruh 18 tower, Kontrol Zona & Twin Gate tepi luar, serta rincian Pos 1–Pos 5.<br>**2. Timer Objektif:** Simulasi jam pertandingan (`1x`/`5x`/`15x`), siklus Siang/Malam, Roshan dengan respawn menyusut hingga 5m, Tormentor 15:00 (`Greater Horn of Battle`), siklus mikro 60 detik, dan jadwal *Pulling/Stacking*.<br>**3. Fase Permainan:** Tabel terstruktur berdasar fase (Laning, Mid Game, Late Game) dengan baris kondisi **General (Umum)**, **Menang / Unggul**, dan **Kalah / Tertinggal** untuk semua role Pos 1–Pos 5.<br>**4. Mikro & Makro (Per Role):** Pemilih role Pos 1–Pos 5 dengan 80 layer kurikulum (8 Mikro + 8 Makro per role), latihan praktis, dan `localStorage` per role.<br>**5. Playbook & Tips:** Alur keputusan 4 fase, prioritas laning, 6 tips dan trik praktis di match, ensiklopedia 7 Power Rune, pemilih counter-item, checklist replay, dan 6 skenario kuis. |
| [`glossary.html`](glossary.html) | **Glosarium Istilah Dota 2** | Pencarian dan filter kategori untuk 20 istilah penting (*Creep Aggro*, *Half-Pull*, *Shrine of Wisdom*, *Healing Lotus Pool*, *Tormentor*, *Madstone*, *Hit-and-Run Wave Shoving*, *Wave-to-Camp*, *Map Starvation*, *Buyback Management*, dll.) lengkap dengan ikon item. |

---

## Struktur File Proyek

```text
.
├── index.html                          # Homepage utama (entry point GitHub Pages)
| [`dota_2_interactive_guide.html`](dota_2_interactive_guide.html) | **Workbench Panduan Interaktif (5 Tab)** |
├── glossary.html                       # Halaman detail glosarium istilah & pencarian
├── tokens.css                          # Design tokens warna OKLCH, spasi, & tipografi
├── base.css                            # Reset & aturan aksesibilitas dasar
├── guide.css                           # Stylesheet komponen antarmuka Console
├── Dota 2 Guide by HAMIASKI.md         # Versi Markdown lengkap & terverifikasi
├── Dota 2 Guide by HAMIASKI raw text.md# Arsip teks mentah awal
├── .gitignore                          # Mengabaikan file sementara (.hallmark/)
└── README.md                           # Dokumentasi repositori ini
```

---

## Menjalankan Secara Lokal

Karena seluruh halaman memakai HTML, CSS, dan JavaScript statis dengan path relatif (`./`), proyek ini dapat dijalankan dengan dua cara:

1. **Buka langsung:** Klik dua kali `index.html` di file explorer.
2. **Server lokal (opsional):**
   ```bash
   python -m http.server 8080
   # atau
   npx serve .
   ```
   Lalu buka `http://localhost:8080/`.

---

## Deploy di GitHub Pages

1. Push seluruh file pada branch `main`.
2. Di repositori GitHub, buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Situs akan tersedia di `https://hamiaski.github.io/dota-guide/`.

---

## Penyusun

Disusun dalam Bahasa Indonesia sebagai manual taktis praktis Dota 2 oleh **HAMIASKI**.
