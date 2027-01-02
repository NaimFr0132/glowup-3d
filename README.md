# Glow-up 3D

**Tingkatkan tampilan scene 3D, satu efek dalam setiap langkah.**

Skill untuk membantu AI memperbaiki material, pencahayaan, air, atmosfer, dan detail lingkungan di Blender, Unity, atau Three.js. Setiap perubahan menyebut teknik yang dipakai, lokasi penerapannya, dan hasil yang harus terlihat.

## Before / After: lingkungan

![Before dan after rumah pesisir: material polos dan air datar di kiri; tekstur batu, serat kayu, refleksi air, dan pencahayaan hangat di kanan.](assets/glowup-3d-before-after.png)

> Ilustrasi dibuat dengan AI menggunakan tool `image_gen` bawaan. Gambar ini menunjukkan arah visual dari beberapa tahap perbaikan, bukan screenshot hasil eksekusi skill di engine atau bukti performa. Karena dibuat secara generatif, detail kedua panel dapat berbeda. [Prompt gambar](assets/IMAGE_PROMPT.md).

| Bagian | Before | After yang dituju |
|---|---|---|
| Dinding batu | Permukaan rata dengan warna seragam | Detail permukaan dan variasi respons cahaya |
| Dermaga | Papan polos | Serat kayu dan variasi roughness |
| Atap | Warna genteng seragam | Variasi warna antargenteng |
| Air | Bidang biru datar | Riak, pantulan, dan dasar dangkal yang terlihat |
| Cahaya | Pencahayaan sederhana | Bayangan lembut dan pemisahan area terang–teduh |

## Before / After: karakter

![Karakter penjelajah sebelum dan sesudah perbaikan: pose dan pakaian serupa, dengan tambahan detail kulit, kain, kulit sepatu, serta pencahayaan pada panel after.](assets/character-before-after.png)

Perbaikan visual karakter mengikuti pola yang sama: satu efek, satu bagian tubuh atau pakaian, lalu bandingkan. Pertahankan identitas wajah, proporsi, pose, kamera, dan desain pakaian agar perubahan mudah dinilai.

| Tahap | Keyword | Lokasi | Hasil yang dituju |
|---|---|---|---|
| 1 | `Roughness variation` | Kulit wajah dan lengan | Respons cahaya tidak seragam seperti plastik |
| 2 | `Subsurface scattering` | Kulit, terutama telinga | Cahaya menembus tipis secara halus saat disinari dari belakang |
| 3 | `Normal mapping` | Kemeja dan celana | Anyaman kain terbaca tanpa mengubah siluet |
| 4 | `Edge wear` | Tepi sepatu kulit | Keausan mengikuti bagian yang sering bergesekan |
| 5 | `Softbox key light` | Satu sisi karakter | Bentuk wajah dan tubuh terbaca lewat bayangan lembut |

Contoh satu tahap:

```text
Keep the existing character, facial identity, proportions, clothing,
pose and camera. Improve only the olive shirt.
Apply Normal mapping to its fabric so that a subtle woven texture
becomes visible under the existing light without changing the silhouette.
Do not change anything else. Show a before/after from the same camera.
```

## Contoh rig karakter humanoid

![Ilustrasi tiga panel: armature di dalam karakter, kontrol IK di tangan dan kaki, lalu pose jongkok dengan kedua kaki menapak.](assets/character-rig-example.png)

**Rig mengatur cara karakter bergerak.** Armature berisi tulang; skinning menentukan pengaruh tulang terhadap mesh; kontrol membantu animator mengatur pose. Gambar ini memperlihatkan konsepnya. Rigging di bagian ini adalah panduan pendamping untuk karakter dan memerlukan pekerjaan tersendiri di engine atau aplikasi 3D.

| Panel | Isi | Fungsi |
|---|---|---|
| Armature | Rantai tulang badan, lengan, dan kaki | Menentukan sendi serta hubungan geraknya |
| IK Controls | Kontrol root, pinggul, tangan, kaki, dan pole target | Memudahkan pengaturan posisi tangan/kaki serta arah tekukan siku/lutut |
| Pose Test | Jongkok ringan dengan kaki menapak | Memeriksa hasil deformasi dan kestabilan kontrol kaki |

Struktur deformasi sederhana berikut adalah contoh penamaan, bukan skeleton wajib untuk semua engine. `.L` dan `.R` mengikuti sisi kiri dan kanan karakter.

```text
root (master, non-deform)
└── hips
    ├── spine → chest → neck → head
    │           ├── clavicle.L → upper_arm.L → forearm.L → hand.L
    │           └── clavicle.R → upper_arm.R → forearm.R → hand.R
    ├── thigh.L → shin.L → foot.L → toe.L
    └── thigh.R → shin.R → foot.R → toe.R
```

Kontrol tambahan: `CTRL_hand_ik.L/R`, `CTRL_foot_ik.L/R`, `CTRL_elbow_pole.L/R`, dan `CTRL_knee_pole.L/R`. Pisahkan kontrol dari rantai deformasi yang dikendalikannya agar tidak membentuk dependency cycle; matikan opsi deform pada tulang kontrol. Rangka sederhana ini belum mencakup jari individual atau facial rig.

Alur dasar di Blender:

1. Simpan salinan mesh dan siapkan A-pose/T-pose yang simetris. Tempatkan sendi bahu, siku, pinggul, dan lutut sesuai anatomi mesh.
2. Buat armature dengan nama kiri/kanan yang konsisten. Gunakan root untuk menggerakkan seluruh karakter.
3. Hubungkan mesh memakai Armature modifier dan vertex weights. Automatic Weights dapat menjadi titik awal; periksa serta rapikan hasilnya melalui Weight Paint.
4. Tambahkan IK pada `forearm` dan `shin` dengan chain length 2 untuk masing-masing lengan/kaki. Gunakan target tangan/kaki serta pole target untuk mengatur arah siku/lutut. Orientasi telapak memerlukan pengaturan rotasi tersendiri.
5. Rapikan dan normalisasi weights di bahu, siku, pinggul, dan lutut. Pastikan pakaian mengikuti tubuh dan tulang kontrol tidak menarik mesh secara langsung.
6. Uji pose netral, tangan terangkat, siku ditekuk, dan jongkok. Periksa mesh yang terjepit, tekukan terbalik, pakaian menembus tubuh, serta kaki bergeser. Setelah itu, uji ekspor di engine tujuan bila diperlukan.

Contoh instruksi rig satu tahap untuk proyek Blender yang memiliki mesh karakter:

```text
On the existing humanoid character in Blender, add two-bone IK controls
to both leg chains only. Use foot targets and knee pole targets with
non-deforming control bones outside the driven deformation chains.
Preserve the mesh, rest pose, existing weights and camera.
Test a shallow squat with planted feet and report any deformation issues.
Do not modify the arms or add facial controls in this pass.
```

> Gambar karakter dan rig dibuat dengan tool `image_gen` bawaan. Keduanya merupakan ilustrasi generatif; detail antarpanel dapat berbeda. Overlay tulang dan kontrol bukan spesifikasi teknis presisi. Paket ini belum menyertakan mesh, armature, animasi, atau file `.blend` yang dapat diuji. [Prompt ilustrasi](assets/IMAGE_PROMPT.md).

## Cara menggunakan

Panggil skill di asisten yang mendukungnya, lalu sebutkan engine, lokasi dalam scene, dan perubahan yang diinginkan. Sertakan screenshot atau file proyek bila tersedia.

```text
Gunakan skill glowup-3d untuk scene rumah pesisir saya di Blender.
Mulai dari papan dermaga di depan rumah: tambahkan Roughness variation
agar bagian kayu yang basah terlihat lebih mengilap daripada bagian kering.
Pertahankan bentuk objek, layout, dan kamera.
Terapkan satu efek dulu, lalu tampilkan before/after untuk dibandingkan.
```

Jika target lokasi atau perubahan belum jelas, tentukan keduanya sebelum mulai. Untuk perubahan besar, siapkan arah visual, referensi, dan bagian yang harus dipertahankan.

Eksekusi mengikuti akses yang tersedia: mengedit scene melalui tool engine, menulis skrip, atau menyusun prompt. Pembuatan render dan pengukuran performa memerlukan akses ke proyek dan engine terkait.

## Prinsip utama

- **Keyword + lokasi + hasil terlihat.** Contoh: `Normal mapping` pada dinding batu agar celah menangkap cahaya.
- **Satu efek setiap tahap.** Bandingkan hasil sebelum menerapkan efek berikutnya.
- **Pertahankan scene, layout, dan kamera** agar perbandingan mudah dinilai.
- **Perbaiki bagian yang paling terlihat palsu terlebih dahulu**, misalnya air datar atau material yang seragam.
- **Gunakan referensi nyata** untuk bentuk, skala, tekstur, dan pola keausan.
- **Kerjakan finishing terakhir.** Bloom dan color grading menyusul setelah bentuk, material, dan cahaya.
- **Jaga biaya render.** Gunakan fixed seed, instancing untuk objek berulang, dan sakelar untuk efek berat.
- **Catat hasilnya** di `GLOWUP_LOG.md`, termasuk perubahan yang dibatalkan.

## Alur kerja

1. Baca `GLOWUP_LOG.md`, arahan desain, dan render sebelumnya bila tersedia.
2. Tentukan engine beserta versinya dan target keluaran: gambar, animasi, atau game real-time.
3. Siapkan referensi dan ambil gambar awal dari kamera tetap.
4. Identifikasi 3–5 masalah visual beserta lokasinya; pilih satu untuk diperbaiki.
5. Terapkan satu efek, lalu ambil gambar dari kamera dan frame yang sama.
6. Bandingkan hasilnya: pertahankan, sesuaikan, atau batalkan. Ukur frame time untuk efek mahal pada game.
7. Catat hasil dan usulkan 1–3 perbaikan berikutnya yang paling terasa.

Urutan umum:

**Bentuk → permukaan → variasi → air → cahaya dan bayangan → langit → lampu lokal → atmosfer → gerak → kamera dan finishing.**

## Contoh tahapan: rumah pesisir

Kerjakan baris berikut secara terpisah. Gambar after di atas menggambarkan hasil gabungan beberapa perbaikan, bukan satu tahap.

| Tahap | Keyword | Lokasi | Hasil yang dituju |
|---|---|---|---|
| 1 | `Normal mapping` | Dinding batu | Celah dan tekstur terbaca saat terkena cahaya |
| 2 | `Roughness variation` | Papan dermaga | Bagian basah dan kering memantulkan cahaya secara berbeda |
| 3 | `Tile color variation` | Genteng | Warna antargenteng sedikit bervariasi |
| 4 | `Water refraction` | Air dangkal | Dasar terlihat dengan distorsi lembut |
| 5 | `Soft shadows` | Tanah dan area bawah atap | Objek terasa menapak dan memiliki kedalaman |
| 6 | `Color grading` | Gambar akhir | Warna menyatu sambil mempertahankan detail |

Implementasi dan biaya setiap efek bergantung pada engine, versi, serta render pipeline. Pada game, pastikan efek tetap menjaga keterbacaan jalur, karakter, dan objek penting.

## Template prompt

Gunakan keyword dan prompt berbahasa Inggris agar istilah teknik tetap konsisten.

```text
Keep the existing scene, layout and camera. Improve only [PLACE].
Apply [KEYWORD] to [PLACE] so that [VISIBLE RESULT].
Do not change anything else. Show a before/after from the same camera.
```

Contoh satu tahap:

```text
Keep the existing scene, layout and camera. Improve only the wooden jetty.
Apply Roughness variation to its existing planks so that wet areas near
the water reflect more light than the dry upper surfaces.
Do not change anything else. Show a before/after from the same camera.
```

## Catatan hasil

Simpan riwayat pekerjaan di `GLOWUP_LOG.md` pada root proyek. Skill tidak mengubah file instruksinya sendiri secara otomatis.

```text
## [tanggal] [lokasi] - [engine dan versi]
Direction: [arah visual]  References: [tautan referensi]
Pass: [keyword -> lokasi]  Settings: [nilai penting]
Result: kept / tuned / undone  Why: [perubahan yang terlihat]
Cost: [frame time sebelum -> sesudah, atau belum diukur]
User said: [tanggapan pengguna, atau belum ada]
Lesson: [pelajaran untuk tahap berikutnya]
```

## Menempatkan dokumentasi

Letakkan `README.md` dan folder `assets` di samping file `SKILL.md` milik skill. Salin keduanya bersama-sama agar gambar dan tautan prompt tetap terbaca.

```text
glowup-3d/
├── SKILL.md          # File utama skill yang sudah Anda miliki
├── README.md
└── assets/
    ├── glowup-3d-before-after.png
    ├── character-before-after.png
    ├── character-rig-example.png
    └── IMAGE_PROMPT.md
```

Paket dokumentasi ini berisi README dan aset ilustrasi; file utama `SKILL.md` memakai salinan skill Anda yang sudah tersedia.
