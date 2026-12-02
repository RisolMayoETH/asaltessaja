# directing-claymation-videos (asaltessaja)

Agent Skill (**sutradara saja**, kompatibel **Claude Code** & **Codex**) untuk mengubah ide atau naskah menjadi rencana sutradara + prompt siap-tempel **Google Flow** (**Nano Banana** untuk gambar ingredient & **Veo 3.1** untuk video) berdurasi **~72 detik (9:16, 9 klip × 8 detik)**.

## Isi Repository

- [SKILL.md](./directing-claymation-videos/SKILL.md) — instruksi inti sutradara & alur wajib 5 tahap (*Intake → Proposal + Gerbang Konfirmasi → Ingredient `16:9` Turnaround & Sync → Prompt Klip Standalone/Extend dengan Kunci 180° & Fisika Kausal → Rakit*)
- [README.md Skill](./directing-claymation-videos/README.md) — panduan penggunaan ringkas skill
- [references/](./directing-claymation-videos/references/) — referensi `style-lock.md`, `shot-grammar.md`, dan `flow-workflow.md`
- [examples/kurir-ojol-72s.md](./directing-claymation-videos/examples/kurir-ojol-72s.md) — contoh lengkap 9 klip (72 detik, 31 shot)

## Cara Instal dari GitHub

Clone repo ini lalu salin folder `directing-claymation-videos` ke direktori skill **Claude Code** atau **Codex**:

```bash
git clone https://github.com/RisolMayoETH/asaltessaja.git
```

**PowerShell (Windows):**
```powershell
Copy-Item -Recurse -Force ".\asaltessaja\directing-claymation-videos" "$HOME\.claude\skills\directing-claymation-videos"
Copy-Item -Recurse -Force ".\asaltessaja\directing-claymation-videos" "$HOME\.codex\skills\directing-claymation-videos"
```

## Contoh Perintah

```text
Gunakan $directing-claymation-videos untuk membuat video claymation dari cerita ini: seorang kurir ojol muda yang kelelahan seharian mengantar paket ke pelanggan-pelanggan aneh di perumahan kampung, lalu malamnya disuruh gedor rolling door toko yang sudah tutup dan berakhir pasrah menatap HP.
```
