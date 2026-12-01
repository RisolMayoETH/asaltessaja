# Google Flow Workflow & Assembly Guide (RAKIT)

> **Catatan Perubahan Platform (Verified per 1 Desember 2026):**
> Fitur, pilihan model, batas kredit, dan durasi di **Google Flow** dapat berubah sewaktu-waktu. Selalu cek model yang aktif di menu dropdown Flow workspace kamu sebelum menjalankan seluruh 9 klip.

---

## 1. Spesifikasi & Batasan Google Flow (Acuan Teknis)

### Image Generation — Nano Banana (untuk Ingredient)
- **Model di Flow:** keluarga **Nano Banana** (*Nano Banana 2*, *Nano Banana Pro*, *Nano Banana 2 Lite*).
- **Rasio & Resolusi:** mendukung **9:16** native (vertikal), hingga 4 variasi per prompt, dan opsi upscale 2K/4K.
- **Praktik terbaik:** buat *Character Full-Body* dan *Character Close-Up* di latar polos netral agar **Veo** mudah membaca bentuk karakter tanpa gangguan latar.

### Video Generation — Veo 3.1 (untuk Klip)
- **Rasio aspek:** mendukung **9:16 vertical** secara native (termasuk pada *Ingredients to Video*).
- **Durasi klip:** pilihan `4s`, `6s`, atau `8s`. Saat memakai **Ingredients to Video** (*reference images*) atau resolusi 1080p/4K, durasi otomatis terkunci di **8 detik** — pas dengan struktur **9 klip × 8s = 72 detik**.
- **Batas Ingredient:** maksimal **3 gambar referensi (*ingredients*)** per generasi klip di *Ingredients to Video*. Karena itu setiap klip hanya boleh memakai kombinasi maks 3 aset (mis. `CHAR-1 Full-Body` + `CHAR-2 Full-Body` + `LOC-1`).
- **Audio bawaan:** Veo 3.1 menghasilkan dialog (dalam tanda kutip), SFX, dan ambience dalam satu kali generate. Jika sistem Flow gagal menghasilkan video/audio akibat error internal, kredit umumnya dikembalikan otomatis, namun pelafalan Bahasa Indonesia kadang masih perlu *dubbing* ulang memakai **Fallback VO**.
- **Frames to Video:** mendukung **Start frame** (dan opsional **End frame**) untuk mengunci komposisi awal/akhir klip.

### Catatan Transisi Model Flow (Desember 2026)
- Google menjadwalkan penghentian **Veo 3.1 Fast**, **Veo 3.1 Quality**, dan **Omni Flash 1.1** di aplikasi Google Flow per **5 Desember 2026** (setelah *Veo Extend* dihentikan 5 November 2026).
- Model penerus/tersisa di Flow adalah **Veo 3.1 Lite** (hemat kredit, 720p, 4s/6s/8s — catatan: cek di UI apakah akunmu mengizinkan *Ingredients* di Lite) dan **Gemini Omni Flash 1.2** (mendukung *ingredients*/referensi gambar, prompt berkode waktu `[0-2s]`, dan perpanjangan klip).
- **Kabar baik:** format prompt skill ini (`STYLE LOCK` + `Visual Anchor` verbatim + `shot timecode` + dialog bertanda kutip) kompatibel baik dengan **Veo 3.1** maupun **Gemini Omni Flash 1.2** tanpa perlu menulis ulang skrip.

---

## 2. Urutan Eksekusi Hemat Kredit

1. **Uji 1 Klip Dulu (Cara Cek Audio Dialog Indonesia — Pemula):**
   Sebelum menghabiskan kredit untuk semua aset, lakukan 1 tes singkat ini:
   - **Langkah 1:** Buka **Nano Banana** (pilih rasio **9:16**), tempel prompt gambar `ING-CHAR-1A` (tokoh utama Full-Body), lalu generate **1 gambar**.
   - **Langkah 2:** Masuk ke menu video **Ingredients to Video** (pastikan rasio **9:16**, durasi **8s**), unggah gambar `ING-CHAR-1A` tadi sebagai Ingredient, tempel prompt **Klip 1**, lalu klik **Generate**.
   - **Langkah 3:** Putar hasil video 8 detik dan cek **3 indikator audio**:
     1. Apakah suara dialog & SFX benar-benar keluar (tidak bisu)?
     2. Apakah pelafalan Bahasa Indonesia-nya terdengar wajar (tidak terdengar logat aneh atau terpotong)?
     3. Apakah gerak mulut karakter cukup sinkron dengan kalimatnya?
   - **Keputusan lanjutan:**
     - Jika ketiga indikator **bagus** -> lanjut generate sisa Ingredient & semua klip dengan mode audio bawaan Veo.
     - Jika audio **bisu / pelafalan aneh** -> **tidak perlu buang kredit** generate ulang klip yang sama; cukup pakai video yang sudah jadi, *mute* bagian dialognya di editor (CapCut), lalu isi suara pakai naskah **Fallback Voice-Over** (atau ubah sisa proyek ke mode VO/SFX saja).
2. **Generate Semua Ingredient (Nano Banana):** buat Full-Body + Face Close-Up per karakter, lalu Set Kosong per lokasi. Pilih hasil terbersih (tanpa teks/cacat jari).
3. **Generate Klip 1–9:** masukkan maksimal 3 ingredient per klip, tempel prompt persis, pastikan mode **9:16** dan durasi **8s**. Simpan hasil terbaik per klip.

---

## 3. Panduan Merakit (Scenebuilder & Editor)

### Langkah A — Susun di Google Flow Scenebuilder
1. Masukkan **Klip 1 sampai Klip 9** ke timeline **Scenebuilder** sesuai urutan.
2. **Opsi Kontinuitas `Frames to Video` (jika ingin sambungan mulus dalam 1 adegan):**
   - Jika transisi antara dua klip terjadi di lokasi & momen yang sama (mis. Klip 1 -> Klip 2, Klip 3 -> Klip 4, Klip 5 -> Klip 6, Klip 8 -> Klip 9), kamu bisa mengunduh/menangkap **frame terakhir** Klip N lalu menggunakannya sebagai **Start frame** pada mode **Frames to Video** untuk meng-generate Klip N+1.
   - Catatan: jika memakai *Frames to Video* dengan 1 Start frame, jelaskan juga di teks prompt karakter kedua yang masuk agar tetap konsisten, atau pakai *hard cut* dengan *Ingredients to Video* jika sudut kamera berubah drastis.
3. **Trim ringan:** potong `0.2–0.5 detik` di awal/akhir klip jika ada jeda diam atau gerak aneh di sambungan, jaga total durasi di kisaran **70–73 detik**.

### Langkah B — Finishing Audio, Watermark & Ekspor (CapCut / Premiere / DaVinci)
Karena Veo tidak selalu konsisten soal audio lintas klip dan dilarang menggambar logo/teks:
1. **Samakan volume (Loudness Normalization):** ratakan level dialog antar-klip ke sekitar **-14 LUFS** (puncak aman **-1 dBTP**).
2. **Tambal dialog gagal:** bila ada klip yang dialog Veo-nya sumbang/hilang, *mute* bagian dialog klip itu (atau ganti trek audio klip tersebut dengan ambience bersih) lalu tempel rekaman dari **Fallback Voice-Over**.
3. **Tambahkan stinger transisi & BGM:**
   - Beri *bass drop* / *whoosh* pendek di *hard cut* antar-episode pelanggan (mis. akhir Klip 2, 4, 6, 7).
   - Pasang **1 trek BGM** ringan/komedi-getir di level **-22 dB s.d. -18 dB** (*ducking* di bawah suara dialog).
4. **Logo / Watermark Channel:** letakkan logo kecil channel di **pojok kiri atas** dengan opasitas bersih sebagai *overlay layer* di editor (**JANGAN** pernah dibuat oleh Veo).
5. **Subtitle:** default **tidak memakai subtitle** di dalam video (mengikuti video referensi agar wajah plastisin tidak tertutup teks). Jika butuh versi subtitle, tambahkan sebagai layer terpisah di editor atau *closed caption* platform.
6. **Ekspor Final:** rasio **9:16**, resolusi **1080×1920** (atau **720×1280** / **576×1024** sesuai target platform), **30 fps**, format **MP4 (H.264, AAC 48 kHz)**.
