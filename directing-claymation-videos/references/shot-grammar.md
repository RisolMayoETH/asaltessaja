# Shot Grammar, Pacing & Audio Reference

Panduan ini mengatur ritme cut cepat (~1 cut per 2 detik) dan tata audio untuk video claymation vertikal 9:16 berdurasi **72 detik (9 klip × 8 detik)**.

---

## 1. Matematika Ritme (Pacing Fleksibel Mengikuti Dialog)

- **Target total:** 9 klip × 8 detik = **72 detik**.
- **Jumlah shot per klip:** **fleksibel 1–4 shot**, ditentukan oleh panjang dialog dan kebutuhan napas komedi (tidak wajib dipaksa 4 shot jika ada kalimat panjang yang butuh waktu ucap alami).
- **Tiga pola timecode standar per klip 8 detik:**
  - **Pola A — Dialog Panjang / Monolog Komedi (1–2 shot):** `0-4.5s` | `4.5-8s` (atau `0-5s` | `5-8s`, atau `0-8s` *continuous shot*) agar kalimat 8–14 kata terucap utuh dan sinkron tanpa terpotong di tengah.
  - **Pola B — Tektokan Sedang / Setup-Dialog-Reaksi (3 shot):** `0-2s` | `2-6s` | `6-8s` (dialog utama mendapat 4 detik) atau `0-2.5s` | `2.5-5.5s` | `5.5-8s`.
  - **Pola C — Aksi Cepat / Hook / Insert Benda (4 shot):** `0-2s` | `2-4s` | `4-6s` | `6-8s` (untuk aksi visual cepat, *insert* detail, atau dialog super pendek 4–6 kata).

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
