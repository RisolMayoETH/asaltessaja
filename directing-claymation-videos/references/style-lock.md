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
