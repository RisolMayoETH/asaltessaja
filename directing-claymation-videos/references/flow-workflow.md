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
- **Durasi klip:** pada Veo 3.1 tersedia pilihan `4s`, `6s`, atau `8s` (saat memakai **Ingredients to Video** atau 1080p/4K otomatis terkunci di **8 detik** — pas dengan struktur `9 × 8s = 72s`). Pada model penerus seperti **Gemini Omni Flash 1.2**, beberapa workspace menyediakan generasi hingga **15 detik** per klip.
- **Batas Ingredient:** maksimal **3 gambar referensi (*ingredients*)** per generasi klip di *Ingredients to Video*. Untuk adegan interior dengan furnitur rinci, sering kali lebih aman memasukkan **2 ingredient utama** (`Karakter` + `Lokasi`) daripada memaksa 3 sekaligus.
- **Audio bawaan:** Veo 3.1 menghasilkan dialog (dalam tanda kutip), SFX, dan ambience dalam satu kali generate. Jika sistem Flow gagal menghasilkan video/audio akibat error internal, kredit umumnya dikembalikan otomatis, namun pelafalan Bahasa Indonesia kadang masih perlu *dubbing* ulang memakai **Fallback VO**.
- **Frames to Video:** mendukung **Start frame** (dan opsional **End frame**) untuk mengunci komposisi awal/akhir klip.

### UI Chat Assistant Terbaru Google Flow (`Omni 1.2 Flash` — Desember 2026)
Di tampilan Google Flow terbaru (chat assistant di panel kanan + sidebar kiri):
- **Tab `Characters` (Sidebar Kiri):** buat profil per karakter menggunakan **Character Turnaround & Expression Sheet `16:9`** (atau potret polos) -> klik **`Create body`** -> pilih suara di **`Select a voice`** -> isi **`Character info`** -> klik **`Done`**. Panggil di chat memakai **`@NamaKarakter`** (atau tombol `+` -> `Characters`).
- **Kotak Chat Kanan (`What do you want to create?`):** klik tombol **`+`** untuk melampirkan gambar Keyframe/Ingredient atau video sebelumnya:
  - **Mode Standalone (`EXACT FIRST FRAME` — Terbaik untuk Video Percakapan):** buat 1 gambar Keyframe adegan (`KF-1`) di Nano Banana, lalu pakai gambar `KF-1` yang sama sebagai **`EXACT FIRST FRAME`** untuk tiap klip standalone `8s`. Kelebihannya: mudah diedit/dipotong rapat di CapCut dan mudah di-generate ulang per klip tanpa merusak klip lain.
  - **Mode `Continue/extend` (Terbaik untuk Aksi Fisik Berkelanjutan):** lampirkan video Klip N lalu lanjutkan `8s` berikutnya (maksimal ~3 klip / ~30 detik per rangkaian).

### Catatan Transisi Model Flow (Desember 2026)
- Google menjadwalkan penghentian **Veo 3.1 Fast**, **Veo 3.1 Quality**, dan **Omni Flash 1.1** di aplikasi Google Flow per **5 Desember 2026** (setelah *Veo Extend* dihentikan 5 November 2026).
- Model penerus/tersisa di Flow adalah **Veo 3.1 Lite** (hemat kredit, 720p, 4s/6s/8s — catatan: cek di UI apakah akunmu mengizinkan *Ingredients* di Lite) dan **Gemini Omni Flash 1.2** (mendukung *ingredients*/referensi gambar, prompt berkode waktu `[0-2s]`, dan perpanjangan klip).
- **Kabar baik:** format prompt skill ini (`STYLE LOCK` + `Visual Anchor` verbatim + `shot timecode` + dialog bertanda kutip) kompatibel baik dengan **Veo 3.1** maupun **Gemini Omni Flash 1.2** tanpa perlu menulis ulang skrip.

---

## 2. Urutan Eksekusi Anti-Drift & Hemat Kredit

1. **Generate Semua Ingredient di Nano Banana Dulu (`9:16`):**
   Buat Full-Body + Face Close-Up per karakter, lalu Set Kosong per lokasi. Pilih hasil terbersih (tanpa teks/cacat jari).
2. **Ingredient Sync Check (WAJIB sebelum generate video):**
   Cocokkan gambar yang keluar dengan teks Proposal (warna baju/hijab, sofa, bantal, vas, properti). Jika ada yang meleset dari rencana awal, **perbarui teks prompt klip mengikuti warna di gambar Ingredient** agar AI video tidak bingung.
3. **Opsi Composite Start Frame (Kunci Ruangan 99% untuk Klip 1):**
   Untuk ruangan dengan banyak properti penting (seperti meja, vas, sofa, lukisan), kamu bisa menggabungkan gambar Karakter + Lokasi di **Nano Banana** (lihat Template 5D di `references/style-lock.md`), lalu gunakan hasil gabungannya sebagai **Start frame** di mode **Frames to Video** untuk Klip 1.
4. **Uji 1 Klip Dulu (Cara Cek Audio & Logika Gerak — Pemula):**
   Sebelum menghabiskan kredit untuk sisa klip, lakukan 1 tes singkat:
   - **Langkah 1:** Pilih Klip 1 di **Ingredients to Video** (`9:16`, `8s` atau `15s`) atau **Frames to Video** jika pakai *Composite Start Frame*, tempel prompt Klip 1, lalu klik **Generate**.
   - **Langkah 2:** Putar hasil video dan cek **4 indikator**:
     1. Apakah warna sofa/properti/baju sama persis dengan Ingredient?
     2. Apakah logika fisika gerak masuk akal (kaki menendang bola, bukan bola jalan sendiri)?
     3. Apakah suara dialog Indonesia & SFX keluar wajar (tidak berulang atau terpotong)?
     4. Apakah gerak mulut cukup sinkron?
   - **Keputusan lanjutan:**
     - Jika **bagus** -> lanjut generate Klip 2 ke atas.
     - Jika audio **bisu / pelafalan aneh** -> **tidak perlu buang kredit** generate ulang klip yang sama; cukup pakai video yang sudah jadi, *mute* bagian dialognya di editor (CapCut), lalu isi suara pakai naskah **Fallback Voice-Over**.
5. **Protokol Sambungan Klip di Lokasi Sama (`Klip N -> Klip N+1`):**
   - **Pilihan Utama (`Frames to Video`):** tangkap/simpan **frame terakhir** dari Klip N (pakai fitur *Save frame* di Flow atau screenshot bersih ujung klip), lalu jadikan **Start frame** saat meng-generate Klip N+1. Ini mencegah tata letak ruangan berubah saat pindah dari Klip 1 ke Klip 2.
   - **Alternatif (`Ingredients to Video`):** jika tetap pakai *Ingredients to Video* untuk Klip N+1 di ruangan yang sama, pastikan shot pembuka Klip N+1 adalah **Close-Up / Insert / Over-the-Shoulder** (bukan Wide Shot penuh ruangan).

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
