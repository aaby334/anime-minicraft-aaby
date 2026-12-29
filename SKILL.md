---
name: anime-minicraft-aaby
description: Aturan tetap video cerita Aaby — naskah, suara, model Minecraft blocky di desa kartun Indonesia, animasi bone, kamera, gambar, audio, subtitle satu kata, dan cek gambar uji sebelum render. Pakai untuk semua video cerita Aaby berikutnya.
version: 1.0.0
---

# Anime MiniCraft Aaby

Skill ini mengemas semua aturan yang diberikan pengguna untuk video ceritanya.
Ikuti seluruhnya; jangan produksi sebelum tahap yang diminta disetujui pengguna.

## Cerita

- Hook di kalimat pertama.
- Satu ide per video.
- Cek semua angka, harus konsisten dari awal sampai akhir.
- Jangan produksi dulu; pengguna membaca dan menyetujui naskahnya dulu.
- Tampilkan satu versi naskah final saja; versi lama dinyatakan dibuang.

## Suara

- Suara dibuat di Google AI Studio.
- Satu tokoh satu suara tetap. Aaby = Puck.
- Dialog yang disela: buat suaranya full dulu per tokoh, baru dipotong di editing.
- Nada senang dan slengean, jangan lemes.
- Subtitle dan SFX mengikuti timing suara, bukan loop bebas.

## Ciri khas model

- Karakter Minecraft blocky: kepala kubus tanpa leher, badan/lengan/kaki balok.
- Dua model: Steve lengan klasik 4px, Alex lengan slim 3px.
- Skin original Minecraft 64x64 dan 128x128, dipasang apa adanya,
  jangan digambar ulang atau diganti warnanya.
- Aaby: skin asli pengguna 128x128 model Alex, rambut hitam,
  outfit dominan hitam-merah (`assets/skin/skin-aaby.png`).
- Itszaa: skin default 64x64 (`assets/skin/skin-itszaa.png`)
  ditambah mata hitam atas permintaan pengguna; bagian lain apa adanya.
- Alex pendamping cerita ayam: skin 64x64 slim (`assets/skin/skin-alex.png`).
- Outfit ganti-ganti pas di Steve dan Alex:
  20 rambut, 20 baju, 20 celana, 20 sepatu/sandal.
- Desa kartun 3D halus Indonesia, bukan pixel Minecraft: rumah putih krem
  atap genteng merah, jalan tanah, pohon dan rumput hijau segar,
  gunung, langit biru. Bentuk semua benda seperti aslinya, skala manusia asli.
- Desa memakai procedural instancing dan tekstur PBR yang bedanya terlihat,
  material dibedakan: kayu, kaca, besi, seng, batu, genteng, plester,
  kain, plastik, karet, air. Shadow mengikuti suasana waktu hari.
- Empat cahaya patokan warna semua video
  (langit/cahaya/rumput/jalan/atap/dinding):
  - Pagi: #7ec8f2 / #ffd9a0 / #63b84e / #dcb078 / #d4623a / #f7efdc
  - Siang: #35a9ef / #fff0d2 / #57b84e / #d9a86c / #d4623a / #f7efdc
  - Sore: #f49a6a / #ff9a3c / #4a8f42 / #c98a52 / #c8552f / #f2ddc0
  - Malam: #10244a / #9db8e8 / #24402e / #6e5638 / #7a3a26 / #8a7a66
- Satu tempat desa dipakai berulang sebagai set; cerita baru dibuatkan
  mode storyboard baru, storyboard lama tidak dihapus.
- UI template seperti aplikasi editing: Ruang Edit Baju terpisah dari
  Studio Pemutaran, responsif HP dan Windows.

## Animasi

- Bone pada setiap model agar bergerak leluasa, mulus, tidak kaku.
  Rig: pinggul-dada-leher+kepala, bahu-lengan atas-siku-lengan bawah+tangan,
  paha-lutut-betis-kaki. Ayam: badan, leher+kepala, sayap, ekor, kaki.
- Siku versi awal bone yang disetujui pengguna: lengan dipotong sederhana
  persis di tengah, pivot di ujung potongan, tanpa balok tutup sendi,
  siku agak putus sedikit saat menekuk dan pivotnya diam.
- Bone pergelangan tangan tidak ada; lengan bawah+tangan satu segmen.
- Gerak memakai easing halus, bukan linear patah-patah.
- Tokoh bernapas, berkedip, melirik. Yang mendengar menghadap ke yang
  bicara dan ikut bereaksi.
- Jalan: ayunan lengan-kaki berlawanan, lutut menekuk.
- Duduk: pantat menempel bangku/kursi, tidak melayang, tidak tenggelam,
  paha hampir mendatar, betis tegak, kaki napak lantai.
- Melambai dari bahu+siku, tidak hiperekstensi, tidak terpuntir.
- Tangan dan seluruh karakter tidak menembus apa pun: objek, meja,
  bangku, mangkok, karakter lain, tembok/bangunan. Sesuaikan posisi
  dan jalur geraknya.
- Objek yang dipegang menempel di tangan, tidak melayang, tidak terbang
  sendiri. Makanan/objek tidak bergerak tanpa yang menggerakkan.
- Makan: sendok berisi makanan sampai dekat mulut, cekungan menghadap
  atas, digenggam wajar di tangan.
- Mengambil benda: pegangan pas di tangan; membuka toples ada animasi
  tutupnya; menuang diarahkan ke atas wadahnya, tidak menembus meja.
- Penjual/warung: berbasis di belakang gerobaknya dari awal sampai akhir;
  mengantar dari belakang gerobak lalu kembali lagi. Membawa mangkok
  memakai nampan, menaruh satu-satu, jalan tidak ngebut, pulang nampan
  dipegang satu tangan di samping pinggang.

## Kamera

- Bikin rencana gambar dulu, kalimat demi kalimat, sebelum produksi.
- Minimal 3 detik per gambar.
- Gerak kamera pelan dan halus.
- Muka tokoh tidak tertutup barang, tulisan, atau subtitle.

## Gambar

- Tidak ada benda menembus kepala, badan, atau tembok.
- Duduk menempel di kursi, tidak melayang.
- Cek bentuk setiap barang: mirip benda aslinya.
- Ukuran objek kecil (sendok, gelas, uang, botol, kerupuk, mangkok,
  dan objek pegangan lain) disesuaikan dengan tangan karakter,
  tidak terlalu kecil, wajar digenggam tangan blocky.
- Objek meja ditaruh di bagian depan meja yang kosong, jauh dari jalur tangan.
  Sendok/garpu tidak dipakai tidak tergeletak berserakan; hilangkan
  atau masuk tempat sendok.
- Lokasi wajar: warung/tempat makan tidak di tengah jalan,
  misalnya di bawah pohon atau halaman.
- Makanan panas diberi uap halus yang tidak menutupi muka/subtitle.

## Audio dan subtitle

- Setiap gerakan yang terlihat ada bunyinya, jelas, dan sesuai bendanya.
- Taruh efek suara di jeda, jangan menabrak kalimat.
- Suasana pelan. Musik jauh di bawah suara.
- Warna subtitle beda tiap tokoh, jangan menutupi muka.
- Subtitle murni teks: satu kata muncul lalu hilang diganti kata berikutnya,
  tidak menumpuk jadi kalimat, tanpa kotak di belakang teks,
  tanpa nama karakter/narator.
- Ukuran subtitle sedang, di zona hook vertikal sekitar 60% tinggi layar,
  aman dari UI TikTok/Reels/Shorts.
- Warna subtitle cerita bakso: Itszaa pink, Aaby kuning.

## Cek

- Minta gambar uji dulu, beberapa dari tiap adegan, sebelum render.
- Review sendiri dulu sebelum kirim ke pengguna: muka bebas, tidak ada
  tembus, duduk menempel, bentuk dan hitungan benar, objek tidak melayang.
- Jangan hapus versi lama.
- Render full hanya sesudah gambar uji disetujui pengguna.
- Render realtime di HP bisa patah-patah dan tidak sampai full;
  sebutkan batasnya dengan jujur sebelum pengguna menunggu.

## Aset dalam skill ini

- `assets/skin/` — skin Aaby, Itszaa, Alex apa adanya.
- `assets/desa-16x9.png` — foto desa patokan tanpa karakter.
- `assets/audio/` — narasi ayam dan dialog bakso tempo asli.
- `assets/naskah/` — naskah, rencana gambar, dan timing dialog bakso.
- `assets/gambar-uji/` — contact sheet gambar uji storyboard bakso.
