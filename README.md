# Dota 2 Tactical Guide

Panduan taktis Dota 2 berbahasa Indonesia yang interaktif, ringan (tanpa build step), dan kompatibel untuk dibuka langsung di GitHub Pages maupun secara lokal.

**Live Site:** https://hamiaski.github.io/dota-guide/

---

## Struktur Halaman & Fitur

| Halaman | Fungsi | Konten Utama |
| --- | --- | --- |
| [`index.html`](index.html) | **Homepage (Entry GitHub Pages)** | Direktori 4 modul interaktif, ringkasan tata letak tim/lane, jadwal 15 menit pertama, dan 4 prinsip inti coaching. |
| [`dota_2_interactive_guide.html`](dota_2_interactive_guide.html) | **Workbench Panduan Interaktif (4 Tab)** | **1. Peta & Role:** Peta SVG 4 mode (*Lane & Matchup*, *Objektif & Rune*, *Dead Lane*, *Wave-to-Camp*) dan dossier Pos 1–Pos 5.<br>**2. Timer Objektif:** Simulasi jam pertandingan (`1x`/`5x`/`15x`), siklus Siang/Malam, perpindahan Roshan Pit, radar objektif, dan timing *Pulling/Stacking*.<br>**3. Playbook Coach:** Kerangka DPSP 4 fase, sistem prioritas laning, checklist review replay, dan 6 skenario latihan keputusan (*Autopilot vs High-MMR*).<br>**4. Mikro & Makro (Per Role):** Pemilih role Pos 1–Pos 5 dengan total 80 layer kurikulum (8 Mikro + 8 Makro per role), latihan praktis, `localStorage` per role, dan 15 referensi video YouTube coach. |
| [`glossary.html`](glossary.html) | **Glosarium & Referensi Cepat** | Pencarian dan filter kategori untuk 20 istilah penting (*Creep Aggro*, *Half-Pull*, *Shrine of Wisdom*, *Healing Lotus Pool*, *Tormentor*, *Madstone*, *Dead Lane*, *Wave-to-Camp*, *Map Starvation*, *Buyback Management*, dll.). |

---

## Struktur File Proyek

```text
.
├── index.html                          # Homepage utama (entry point GitHub Pages)
├── dota_2_interactive_guide.html       # Aplikasi workbench interaktif 4 tab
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

## Referensi Materi

* Catatan dasar & struktur layer oleh **HAMIASKI**
* Konsep makro, *DPSP Framework*, dan *Dead Lane* terinspirasi dari materi coaching [BalloonDota](https://balloondota.com)
* Konsep *Laning Prioritization System* dan pola farming *Wave-to-Camp* terinspirasi dari materi coaching [PainDota](https://paindota.com)
