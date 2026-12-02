# Style Lock & Visual Anchor Reference

Dokumen ini mengunci estetika **claymation miniatur perumahan Indonesia** agar seluruh gambar **Nano Banana** dan klip video **Veo 3.1** terlihat seperti satu produksi stop-motion yang utuh.

---

## 1. STYLE LOCK Verbatim (Wajib Identik di Setiap Klip)

Salin salah satu blok di bawah **persis tanpa mengubah satu kata pun** ke dalam setiap prompt klip.

### Versi Siang (`Daylight`)
```text
Handmade claymation / plasticine stop-motion look, visible fingerprint texture and small imperfections, slightly stepped stop-motion motion (~12 fps feel), miniature practical set, tilt-shift shallow depth of field, soft warm natural daylight, pastel Indonesian neighborhood, cinematic vertical 9:16. No text, no subtitles, no logos, no watermark.
```

### Versi Malam (`Night`)
```text
Handmade claymation / plasticine stop-motion look, visible fingerprint texture and small imperfections, slightly stepped stop-motion motion (~12 fps feel), miniature practical set, tilt-shift shallow depth of field, cool blue dusk and warm streetlamp glow, pastel Indonesian neighborhood at night, cinematic vertical 9:16. No text, no subtitles, no logos, no watermark.
```

> **Adaptasi Dunia/Era Lain:** Untuk latar selain kampung Indonesia (mis. serial belajar bahasa Jepang era Edo), ganti hanya frasa lokasi (`pastel Indonesian neighborhood` -> `warm Edo-period traditional Japanese teahouse`) dengan tetap menjaga seluruh token gaya plastisin, sidik jari, ~12 fps, tilt-shift 9:16, dan larangan teks/logo secara identik di setiap klip.

---

## 2. Aturan Character Visual Anchor

Model generasi video tidak mengingat penampilan karakter dari klip sebelumnya hanya dari teks *"seperti klip 1"*. Karena itu:

1. **Tetapkan 1 blok Visual Anchor tetap per karakter** pada Tahap 2 (Proposal).
2. **Ulangi blok tersebut secara eksplisit (verbatim)** di:
   - Prompt **Nano Banana Full-Body**
   - Prompt **Nano Banana Face Close-Up** (minimal bagian kepala, wajah, dan kerah/bahu)
   - **Setiap prompt klip Veo 3.1** tempat karakter itu muncul.
3. **Anatomi Visual Anchor yang kuat (4 komponen):**
   - **Kepala & Rambut/Aksesori:** tekstur rambut tanah liat, helm/jepit rambut/topi.
   - **Wajah & Mata:** kantung mata, kelopak mata, alis tebal, bintik wajah, ekspresi dasar.
   - **Pakaian Lapis Atas-Bawah:** warna spesifik, strip/motif sederhana, patch/ikon generik.
   - **Alas Kaki & Properti Wajib:** sandal/sepatu, tas selempang, kendaraan atau barang bawaan.

### Frasa Terlarang (Jangan Pernah Dipakai di Prompt)
- *"seperti sebelumnya"* / *"same as before"* / *"as seen in the previous clip"*
- *"the same rider"* / *"the same woman"* tanpa deskripsi ulang
- *"continue from Clip X"* sebagai pengganti deskripsi karakter

---

## 2B. Aturan Sinkronisasi Ingredient (`Ingredient Sync Rule`)

Jika teks prompt klip menyebut warna yang berbeda dengan gambar Ingredient Nano Banana (misalnya teks menulis *"sofa hijau"* padahal gambar Ingredient sudah jadi *"sofa krem"*, atau teks menulis *"hijab pink"* padahal gambar memakai *"hijab hijau sage"*), model video akan bingung dan mencampur desain menjadi tidak konsisten.

**Aturan Emas:**
> **Gambar Ingredient Final = Sumber Kebenaran.** Teks Visual Anchor dan deskripsi lokasi di Tahap 4 **wajib diperbarui 100% mengikuti gambar Nano Banana yang benar-benar jadi** (bukan memaksa gambar mengikuti draf Proposal lama).

Checklist wajib sebelum menyusun Prompt Klip:
1. Cocokkan warna pakaian, hijab/rambut, celana, alas kaki setiap tokoh di gambar hasil Nano Banana.
2. Cocokkan warna sofa, bantal, meja, vas, motif dinding/lukisan, lampu, dan lantai di gambar lokasi Nano Banana.
3. Jika ada perbedaan dari Proposal awal, perbarui blok Visual Anchor & Room/Prop Lock terlebih dahulu baru tulis Prompt Klip.

---

## 3. Kamus Pengganti Merek Nyata (No-Brand Rule)

Jangan pernah menulis nama merek asli, aplikasi ojol, merek motor, atau tulisan spesifik pada kemasan/toko di prompt Veo atau Nano Banana.

| Elemen Asli (Dilarang) | Pengganti Aman di Prompt (Wajib) |
| :--- | :--- |
| Gojek / Grab / Maxim / ShopeeFood | `generic white scooter icon`, `forest-green and charcoal-black zip-up jacket with light-grey reflective strips` |
| Honda / Yamaha / Motor Supra | `vintage unbranded black-and-white underbone moped with cream leg shield and chrome spoke wheels` |
| Bendera Indonesia berlabel teks | `small red-and-white rectangular fabric patch on each sleeve` |
| Kotak Shopee / Tokopedia / GrabFood | `plain brown cardboard parcel box with simple parcel tape` atau `white styrofoam takeout box sealed with a strip of plain red tape` |
| WhatsApp / iPhone / Android | `unbranded black smartphone with glowing video-call screen` |
| Papan nama toko / spanduk berteks | `blank weathered pastel stucco wall` atau `closed dark charcoal corrugated metal rolling door` |

---

## 4. Kosakata Set Miniatur Indonesia

Gunakan detail arsitektur kampung/perumahan berikut agar set terasa otentik namun tetap miniatur plastisin:
- **Atap & Fasad:** `terracotta clay tile roofs`, `pastel cream and soft-mint stucco houses`, `pastel peach-and-cream three-story kos boarding house`.
- **Jalan & Batas:** `grey asphalt lane`, `black-and-white painted concrete curbs`, `grey herringbone paving-block courtyard`, `weathered brown and green iron fences`.
- **Utilitas & Properti:** `overhead black utility wires`, `wooden utility pole`, `potted tropical plants in terracotta pots`, `dark corrugated metal rolling-door storefront with a heavy silver padlock`, `warm yellow streetlamp`.
- **Langit Miniatur:** `soft blue sky with sculpted matte clay clouds` (siang) atau `cool blue dusk sky` (malam).

---

## 4B. Kunci Tata Letak & Keadaan Properti (`Room & Prop State Lock`)

Untuk adegan yang bertahan lebih dari 1 klip di **ruangan yang sama**, kunci dua hal ini di setiap klip:
1. **Anchor Furnitur Tetap:** warna & bentuk benda besar tidak boleh berubah antar-klip (mis. `beige sofa with yellow, sage-green, and coral pillows`, `low wooden coffee table`, `chunky woven beige rug`).
2. **State Properti per Klip (`Start frame / Continuity`):** nyatakan status benda yang berubah akibat cerita sejak detik `[0:00]` agar tidak hilang lalu muncul tiba-tiba (*pop-in*) atau kembali utuh:
   - *Contoh State 1 (Sebelum pecah):* `from the very first frame [0s], the intact cream ceramic vase with yellow flowers sits squarely on top of the low wooden coffee table.`
   - *Contoh State 2 (Sudah pecah):* `from [0s], the coffee table top is empty; broken cream ceramic shards and scattered yellow flowers lie on the beige rug beside the colorful striped ball.`
   - *Contoh State 3 (Sudah dibersihkan):* `from [0s], the rug is completely clean and the striped ball rests inside the wicker toy basket.`

---

## 5. Template Prompt Ingredient (Nano Banana)

### A. Character Full-Body (Netral, Latar Polos)
```text
[CHARACTER VISUAL ANCHOR], standing in a relaxed neutral three-quarter front pose, centered full-body character sheet on a plain solid light-grey matte studio background, soft even studio lighting, handmade claymation / plasticine stop-motion figure with visible fingerprint texture and small clay imperfections, tilt-shift miniature look, vertical 9:16. No text, no subtitles, no logos, no watermark.
```

### B. Character Close-Up Wajah (Latar Polos)
```text
Extreme close-up head-and-shoulders claymation portrait of [CHARACTER HEAD, FACE & COLLAR VISUAL ANCHOR], centered facing slightly toward camera with neutral signature expression, plain solid light-grey matte studio background, soft even studio lighting, visible plasticine fingerprint texture and sculpted clay imperfections, vertical 9:16. No text, no subtitles, no logos, no watermark.
```

### C. Location Miniature Set (Kosong Tanpa Orang)
```text
Empty miniature practical set of [LOCATION DESCRIPTION], completely empty with zero people and zero characters, handmade claymation / plasticine stop-motion miniature architecture with subtle clay imperfections, tilt-shift shallow depth of field, [LIGHTING: soft warm natural daylight / cool blue dusk and warm streetlamp glow], cinematic vertical 9:16. No text, no subtitles, no logos, no watermark.
```

### D. Composite Start Frame (Opsional — Gabungkan Karakter + Lokasi untuk Klip 1)
Gunakan di **Nano Banana** sambil melampirkan gambar Karakter + gambar Lokasi agar tata letak ruangan pada detik `0:00` Klip 1 terkunci 99% persis sebelum dianimasikan dengan mode **Frames to Video** / `EXACT FIRST FRAME`:
```text
Place the claymation character from image 1 standing in [STARTING POSE & PROP] inside this exact miniature room from image 2, keeping the exact furniture colors, pillows, wall art, table, and props completely unchanged, handmade claymation / plasticine stop-motion look, tilt-shift shallow depth of field, soft warm natural daylight, vertical 9:16. No text, no subtitles, no logos, no watermark.
```

### E. `16:9` Character Turnaround & Expression Sheet (Rekomendasi Utama untuk Tab `Characters` Flow)
Gunakan di **Nano Banana** dengan rasio **`16:9`**, lalu unggah hasilnya ke tab **`Characters`** di sidebar kiri Google Flow (`Portrait` + `Create body` + `Select a voice` + `Character info`) supaya tampak samping, belakang kepala, ekspresi, dan suara tokoh terkunci dengan tag `@NamaKarakter`:
```text
Create a clean 16:9 horizontal claymation character turnaround and expression reference sheet of [CHARACTER VISUAL ANCHOR]. On the left two-thirds, show 4 full-body standing views in a neat horizontal row: front view, left side profile, back view, and right side profile, matching exact proportions and outfit details. On the right one-third, show 4 close-up head-and-shoulders facial expressions in a 2x2 grid: [EXPRESSION 1, EXPRESSION 2, EXPRESSION 3, EXPRESSION 4]. Plain solid light-grey matte studio background, soft even studio lighting, handmade claymation / plasticine stop-motion figure with visible fingerprint texture. No text, no labels, no letters, no watermark.
```
