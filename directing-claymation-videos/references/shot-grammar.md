# Shot Grammar, Pacing & Audio Reference

Panduan ini mengatur ritme cut cepat (~1 cut per 2 detik) dan tata audio untuk video claymation vertikal 9:16 berdurasi **72 detik (9 klip × 8 detik)**.

---

## 1. Matematika Ritme (Pacing Fleksibel Mengikuti Dialog & Durasi Klip)

- **Durasi per klip:** default **8 detik** (`9 klip × 8s = 72 detik`), atau **15 detik** jika model Flow user mendukung generasi 15s (mis. `7 klip × 15s = 105 detik`).
- **Jumlah shot per klip:** **fleksibel 1–4 shot**, ditentukan oleh panjang dialog dan kompleksitas aksi fisik:
  - Khusus klip **8 detik dengan aksi fisik berat** (menendang, melempar, menabrak, menjatuhkan benda), batasi **maksimal 2–3 shot** agar gerak kaki/tangan dan fisika benda tidak terburu-buru atau melenceng.
- **Tiga pola timecode standar per klip 8 detik:**
  - **Pola A — Dialog Panjang / Aksi Fisik Terukur (1–2 shot):** `0-4.5s` | `4.5-8s` (atau `0-4s` | `4-8s`) agar kalimat 8–14 kata terucap utuh atau aksi fisik terekam penuh dari awal sampai akibatnya.
  - **Pola B — Tektokan Sedang / Setup-Aksi-Reaksi (3 shot):** `0-2.5s` | `2.5-5.5s` | `5.5-8s` atau `0-2s` | `2-6s` | `6-8s`.
  - **Pola C — Aksi Cepat / Hook / Insert Benda (4 shot):** `0-2s` | `2-4s` | `4-6s` | `6-8s` *(pakai untuk aksi visual ringkas atau dialog 4–6 kata, hindari untuk tabrakan/benturan rumit)*.
- **Untuk klip 15 detik:** gunakan **3–4 shot** dengan durasi `3.5–5s` per shot agar tiap adegan punya ruang napas dan dialog tidak terburu-buru.

### Patokan Durasi Dialog -> Panjang Shot
Kecepatan bicara santai Bahasa Indonesia rata-rata **~2–3 kata/detik**. Jangan memotong shot di tengah kalimat:
- **4–6 kata:** beri shot `2–2.5s`
- **7–10 kata:** beri shot `3–4s`
- **11–14 kata:** beri shot `4.5–5.5s` (gunakan Pola A: 1–2 shot dalam klip)

---

## 2. Kamus Rotasi Shot (8 Tipe Wajib Dikenal)

Putar tipe shot di bawah agar visual terasa dinamis dan layar vertikal 9:16 tetap padat informasi:

| Tipe Shot | Fungsi Naratif | Contoh Penggunaan |
| :--- | :--- | :--- |
| **Wide Establishing** | Mengenalkan ruang & posisi tokoh/kendaraan | Kurir masuk gang kampung atau berdiri di depan ruko malam |
| **Extreme Close-Up (ECU) Wajah** | Menangkap kelelahan, kesal, atau *deadpan* | Mata setengah terpejam kurir saat membaca HP atau melontar sindiran |
| **Cutaway Reaksi Pelanggan** | Menjual komedi lewat ekspresi lawan bicara | Pelanggan melongo / cengo setelah disemprot balik oleh kurir |
| **Medium Over-the-Shoulder (OTS)** | Menjaga orientasi dua tokoh atau tokoh + HP | Dari balik bahu kurir melihat pelanggan di teras / layar HP |
| **Insert Tangan / Benda** | Fokus ke bukti fisik penyebab konflik | Jari bersarung tangan mengetuk selotip merah utuh di kotak styrofoam |
| **Low-Angle ke Gedung** | Memberi skala vertikal yang cocok untuk 9:16 | Mendongak dari halaman paving ke ibu-ibu di balkon kos lantai 3 |
| **Bird's-Eye Top-Down** | Kontras tinggi & rasa terisolasi/kecil | Kamera lurus dari atas balkon menatap kurir & motor bebek di bawah |
| **Closing Close-Up** | Mengunci emosi & punchline akhir | Wajah kurir disinari cahaya HP di malam hari sebelum layar gelap |

---

## 3. Aturan Emas Penyusunan Shot

1. **Satu aksi utama per shot:** jangan tulis *"he parks the moped, takes off his gloves, checks his phone, and sighs"* dalam 2 detik. Pilih **1 aksi jelas** (mis. *"taps the red tape seal once with one gloved finger"*).
2. **Satu gerakan kamera per shot:** gunakan satu gerakan saja per shot (`locked-off static`, `gentle slow push-in`, `slow tilt up`, `subtle pull-back`, atau `gentle rear tracking`).
3. **Dilarang dua shot berukuran sama berturutan:**
   - Di dalam 1 klip: hindari `Close-up -> Close-up` atau `Medium -> Medium`. Selalu ubah skala (mis. `Wide -> Insert -> ECU -> Medium`).
   - Antar-klip dalam adegan sama: perhatikan ukuran **shot terakhir Klip N** vs **shot pertama Klip N+1** agar tetap kontras.
4. **End Frame Hold:** akhiri shot terakhir setiap klip dengan pose diam atau gerakan melambat selama ~0,5 detik (*"holds pose for the final half-second"*). Ini memudahkan *trim* di Scenebuilder sekaligus menghasilkan frame terakhir yang bersih jika dipakai sebagai **Start frame** untuk *Frames to Video* di klip berikutnya.

---

## 3B. Aturan Logika Fisika AI (`Physical Causality Rules`)

Model video AI sering membuat benda **bergerak sendiri tanpa sentuhan**, **menabrak kaki meja bukan vasnya**, atau **muncul tiba-tiba di tengah klip** jika prompt kurang tegas. Terapkan 4 aturan ini di setiap prompt klip:

1. **Rantai Kontak Eksplisit (Tubuh -> Benda -> Sasaran Langsung):**
   - *Salah:* `"Ali plays with a ball in the living room; the ball rolls under the table and hits the table leg, breaking the vase."` *(bola bergerak sendiri & mengenai kaki meja)*
   - *Benar:* `"Ali swings his right leg back and kicks the striped ball hard with his brown sandal; the flying ball arcs upward and slams directly into the cream ceramic vase sitting on top of the wooden table, knocking it off onto the rug."`
2. **Deklarasikan Properti Sejak Detik `[0s]` (Anti Pop-In):**
   - Jika vas harus jatuh di detik ke-3, wajib tulis sejak shot pertama: *"on top of the wooden table, clearly visible from the very first frame [0s], sits the cream ceramic vase."*
3. **Kamera Statis Saat Benturan (`locked-off static camera`):**
   - Jangan gabungkan aksi menendang/jatuh/pecah dengan gerakan pan/push-in cepat—pakai `locked-off static camera` agar lintasan benda terbaca akurat.
4. **Anti Dialog Terulang:**
   - Pada shot pembuka atau segmen aksi fisik tanpa bicara, tulis tegas di prompt: `no speech, physical SFX only.` agar AI tidak mengulang kalimat dialog dari klip sebelumnya.

---

## 3C. Aturan Kontinuitas Transisi Klip (Lokasi Sama vs Pindah Lokasi)

Saat menyambung **Klip N -> Klip N+1**, pilih aturan sesuai kondisi lokasi:

- **Lokasi Sama (mis. Klip 1 -> Klip 2 di ruang tamu yang sama):**
  1. **Cara Terbaik (`Frames to Video`):** ambil **frame terakhir** Klip N lalu masukkan sebagai **Start frame** untuk Klip N+1. Tata letak kursi, meja, pencahayaan, dan posisi tokoh akan langsung menyambung mulus tanpa "loncat ruangan".
  2. **Jika Memakai `Ingredients to Video` pada Klip N+1:** **JANGAN buka Klip N+1 dengan Wide Shot penuh ruangan** karena AI akan menggambar ulang tata letak furnitur secara acak sehingga terlihat aneh saat disambung. Buka Klip N+1 dengan **shot rapat** (*Close-Up wajah / Insert tangan & benda / Over-the-Shoulder*) agar latar belakang terblur oleh *tilt-shift* dan pergeseran ruangan tersamarkan.
  3. **Wajib cantumkan baris `Start frame / Continuity:`** di tiap klip untuk mengunci kondisi properti saat `[0:00]` (utuh vs sudah pecah vs sudah bersih).
- **Pindah Lokasi (mis. ruang tamu -> halaman depan):**
  - Gunakan **Ingredients to Video** dengan **Wide Establishing Shot** agar penonton langsung paham perpindahan tempatnya.

---

## 3D. Aturan Video Percakapan (180° Kiri–Kanan, Anti Tukar Wajah, Anti Jeda Hening & Anti Kata Dobel)

Khusus konten yang fokus pada **dialog/obrolan** (mis. edukasi bahasa atau komedi dua tokoh di meja):

1. **Kunci Arah 180° (Screen-Left vs Screen-Right):**
   Jangan pernah membalik posisi duduk antar-shot atau antar-klip. Tulis tegas di setiap prompt:
   - `[CHAR-A] stays STRICTLY on the LEFT side of the frame facing RIGHT.`
   - `[CHAR-B] stays STRICTLY on the RIGHT side of the frame facing LEFT.`
2. **Pembeda Fisik Tajam (Anti Tukar Wajah):**
   Jika dua karakter berbeda usia/gender berbicara bergantian dalam *Close-Up*, ulangi pembeda kuncinya di tiap shot (mis. `young 18yo man, black topknot, smooth beardless face` vs `elderly 65yo man, bald head, white mustache`) agar AI tidak tertukar menempelkan wajah tokoh satu ke tokoh lainnya.
3. **Anti Jeda Hening (`< 2 detik`):**
   Pada konten percakapan, jangan menyisakan 2+ detik sunyi tanpa ucapan. Gunakan pola **`0-4s` (Tokoh A) + `4-8s` (Tokoh B)** agar obrolan terus mengalir hidup dan cocok dengan ritme video pendek.
4. **Anti Kata Dobel / Gagap di `Omni 1.2 Flash`:**
   - Tulis kalimat ucapan **CUKUP SEKALI** di dalam *Shot list* (hindari menulis ulang kalimat dialog yang sama di blok `Dialogue:` terpisah di bawahnya).
   - Tambahkan instruksi: `Speak each line ONCE cleanly at natural speed—no stutter, no echo, no repeated words.`
   - Sesuaikan durasi shot dengan panjang kalimat (jangan beri 5 detik untuk kalimat 4 kata karena AI akan mengisi sisa waktu dengan mengulang kata terakhir).
5. **Menunjuk Objek Spesifik:**
   Jika tokoh harus menunjuk benda di meja (mis. patung kucing kecil), **jangan pakai *Close-Up* wajah saja**—pakai **Medium two-shot** yang menampilkan tokoh sekaligus benda sasaran di dalam 1 frame.

---

## 4. Aturan Audio & Dialog Veo 3.1

### 3 Mode Audio (Pilih di Tahap 1 Intake)
1. **Mode Default — Audio Bawaan Veo (`ambience + SFX + dialog pendek`):**
   - Tulis dialog Bahasa Indonesia di dalam tanda kutip (`"..."`).
   - **Maksimal 1 kalimat per shot** (ideal 4–12 kata dengan durasi shot yang cukup agar pas diucapkan dalam 2–5 detik).
   - **Maksimal 2 kalimat dialog per klip 8 detik.** Sisakan ruang hening/reaksi/SFX agar ritme komedi tetap bernapas.
   - Tulis **SFX** dan **ambience** secara spesifik dalam Bahasa Inggris (mis. *puttering moped engine, metallic kickstand clack, distant rooster, quiet night crickets*).
   - **Jangan minta musik BGM berat di prompt Veo**; musik lebih rapi ditambahkan satu trek utuh saat tahap Rakit.
2. **Mode Voice-Over / Narasi Saja:**
   - Tulis `No dialogue, no lip-sync speech; clear ambience and physical SFX only.` di dalam prompt Veo.
   - Tulis naskah Voice-Over per klip secara terpisah untuk direkam/digenerate terpisah (TTS atau suara user).
3. **Mode Musik + SFX Saja:**
   - Tulis `No dialogue, no speech; physical SFX and subtle neighborhood ambience only.` di dalam prompt Veo, lalu isi trek musik di editor.

### Fallback Voice-Over (Wajib Ada di Setiap Klip)
Audio bawaan Veo kadang memotong suku kata Bahasa Indonesia, mengubah intonasi, atau tidak menghasilkan suara pada salah satu generasi. Karena itu, di bawah **setiap blok prompt klip**, selalu sertakan:
```markdown
**Fallback Voice-Over (jika audio Veo gagal / dubbing ulang):**
- `0-2s`: *(SFX / hening)*
- `2-4s` (Tokoh): "..."
```
Dengan begitu user tidak perlu membuang kredit hanya karena audio satu klip kurang jelas—cukup *mute* audio klip tersebut di editor dan tempelkan rekaman VO pengganti.
