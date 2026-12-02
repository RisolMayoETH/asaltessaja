# directing-claymation-videos

Agent Skill (**hanya sutradara**) untuk mengubah ide atau naskah menjadi paket produksi video vertikal **claymation ~72 detik (9:16, 9 klip × 8 detik)** siap-tempel untuk **Google Flow** (**Nano Banana** untuk gambar ingredient + **Veo 3.1** untuk video).

Skill ini **tidak merender video**—ia menyiapkan semua pemikiran penyutradaraan (proposal, *visual anchor* konsisten, *shot list* cepat ~1 cut/2 detik, audio/dialog + fallback VO, dan panduan rakit Scenebuilder) sebelum kamu menghabiskan kredit generate.

## Alur Kerja 5 Tahap

1. **INTAKE** — Terima ide/naskah (tanya maks 3 hal bila kurang: tokoh utama, punchline, jenis suara & durasi klip `8s`/`15s`).
2. **PROPOSAL** — Logline, maks 4 karakter + *visual anchor*, maks 4 lokasi + *Room & Prop Lock*, struktur klip. **Berhenti dan tunggu persetujuan.**
3. **INGREDIENT & SYNC** — Prompt gambar Nano Banana (`16:9` *Character Turnaround Sheet* untuk tab `Characters` Flow dengan `@Tag` & `Select a voice`, atau `9:16` netral + set lokasi kosong + *Composite Keyframe* `KF-1`), lalu **sinkronisasi warna/detail gambar final** sebelum membuat prompt video.
4. **PROMPT KLIP** — Blok siap-tempel untuk Veo 3.1 / Omni 1.2 Flash (maks 3 ingredient/`@Characters`, *STYLE LOCK* verbatim, `Start frame / Continuity` + kunci arah **180° Kiri–Kanan**, kontak fisik kausal, mode **Standalone `EXACT FIRST FRAME`** atau `Extend`, anti jeda hening & anti kata dobel, *End frame*, dan *Fallback VO* / subtitle).
5. **RAKIT** — Panduan Scenebuilder (urutan, trim, opsi *Frames to Video*, volume, BGM, watermark pojok kiri atas di editor, ekspor 9:16).

## Cara Instal

Salin folder `directing-claymation-videos` ke direktori skill agen kamu:

- **Claude Code (global):** `~/.claude/skills/directing-claymation-videos/`
- **Claude Code (per proyek):** `.claude/skills/directing-claymation-videos/`
- **Codex (global):** `~/.codex/skills/directing-claymation-videos/`
- **Codex (per proyek):** `.agents/skills/directing-claymation-videos/`

Atau di PowerShell (contoh instal global untuk keduanya dari folder proyek ini):

```powershell
Copy-Item -Recurse -Force ".\directing-claymation-videos" "$HOME\.claude\skills\directing-claymation-videos"
Copy-Item -Recurse -Force ".\directing-claymation-videos" "$HOME\.codex\skills\directing-claymation-videos"
```

## Contoh Perintah

```text
Gunakan $directing-claymation-videos untuk membuat video claymation dari cerita ini: seorang kurir ojol muda yang kelelahan seharian mengantar paket ke pelanggan-pelanggan aneh di perumahan kampung, lalu malamnya disuruh gedor rolling door toko yang sudah tutup dan berakhir pasrah menatap HP.
```

## Struktur Folder

```text
directing-claymation-videos/
├── SKILL.md                   # Instruksi inti & alur 5 tahap
├── README.md                  # Panduan instalasi & contoh perintah
├── references/
│   ├── style-lock.md          # STYLE LOCK verbatim, Visual Anchor & no-brand rules
│   ├── shot-grammar.md        # Ritme ~1 cut/2s, rotasi shot, audio & Fallback VO
│   └── flow-workflow.md       # Spesifikasi Google Flow, transisi model & panduan rakit
└── examples/
    └── kurir-ojol-72s.md       # Contoh lengkap 9 klip (72 detik) cerita kurir ojol
```
