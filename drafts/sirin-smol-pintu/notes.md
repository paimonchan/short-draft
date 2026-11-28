# Catatan produksi - Sirin smol and pintu

Lane produksi: **belum ada** (calon nama: `cha_sirin_pintu_01`).

Draft ini ditulis pakai `docs/aturan-produksi.md` (aturan 1-16, hasil rombak `eskrim` v4 / `jaket` v5 /
`sandal` v3, plus revisi dari lane `apel` dan `tisu`).

## Kenapa bentuknya begini (dari riset, 2026-11-15)

- **Ini hook tipe "closure/satisfying", bukan "demonstration".** Benchmark 480 video (10 niche) menunjukkan
  hook "demonstration" cuma 0,85x views sedangkan problem 1,97x dan story 2,08x. Jadi yang dijual di frame
  pertama bukan "dia punya pintu", tapi **satu aksi yang penonton mau lihat selesai** (pinggul ngenain pintu
  sampai bunyi klik).
- **Frame 1 sudah membuka pertanyaan, kebaca sebelum detik 1,2** - jendela keluar tersibuk di feed ada di
  1,2-1,3 detik, jadi pintu terbuka + cahaya memanjang di lantai itu harus langsung kebaca sebagai "dia mau
  nutup pintu ini, nggak?".

## Hook (frame 1)

Pintu terbuka lebar di **belakangnya**, dan cahaya dari luar jatuh memanjang di lantai kayu sampai ke
tumitnya. Pertanyaannya visual: ditutup nggak? Jawabannya di beat 3 (ditutup, sekali, pakai pinggul), dan
**dipatahkan lagi** di beat 5 (pintunya menganga lagi).

## Running gag (3 kemunculan)

Pintu yang sama: (1) terbuka lebar dengan cahaya memanjang di frame pertama, (2) ditutup sekali dengan
pinggul lalu mengunci, (3) menganga lagi sepuluh senti saat dia melirik.

## Button

Dia tidak menutupnya untuk kedua kalinya. Pintunya dibiarkan menganga, dia cuma melirik lewat bahu lalu
angkat bahu kecil dan lanjut jalan - frame terakhir kembali ke keadaan frame pertama (pintu terbuka,
dia berjalan menjauh), jadi klipnya bisa di-loop tanpa jahitan.

## Peta beat -> segmen (~2,5 dtk/segmen, 6 segmen = 15 dtk)

1. beat 1 - berjalan menjauh dari pintu terbuka; kamera mundur di depannya
2. beat 2 - tiga langkah + satu langkah mundur kecil, pinggul sejajar bibir pintu
3. beat 3 - satu dorongan pinggul -> pintu mengunci (bunyi klik)
4. beat 4 - badan diputar balik ke depan, muka kembali ke lensa
5. beat 5 - pintu menganga lagi; dia melirik lewat bahu tanpa melambat
6. beat 6 - dagu terangkat, angkat bahu, lanjut jalan; kamera masih mundur

## Aturan produksi yang dipegang

- **Kamera (aturan 13):** ditulis eksplisit - orang lebih tinggi yang **mundur di depan dia**, menunduk ~50
  derajat. Semua arah ditulis relatif ke tubuhnya (pintu **di belakangnya**, langkah mundur **ke arah
  pintu**, pinggul **kanan**). Kamera **tidak pernah berhenti**; dia mundur dari frame pertama sampai frame
  terakhir.
- **Tanpa beat kembar (aturan 14):** tiap beat mengubah bentuk badan atau objek - jalan (siluet panjang) ->
  langkah mundur (siluet jadi pendek) -> dorongan pinggul (siluet miring, pintu berubah dari cahaya lebar
  jadi garis) -> putar badan (siluet berputar) -> pintu menganga (cahaya balik) -> angkat bahu + jalan.
  Tidak ada dua beat dengan isi sama.
- **Kaki dipakai (aturan 8 revisi):** jalan, satu langkah mundur kecil, dan satu langkah kecil saat memutar
  badan. Tidak ada angkat kaki setinggi lutut, tidak ada jongkok, tidak ada membungkuk.
- **Satu arah, payoff sekali (aturan 5):** dorongan pinggul **sekali**. Dorongan kedua tidak ada - kalau
  pintunya menganga lagi, dia **tidak** menutupnya lagi.
- **Muka tetap ke lensa (aturan 7):** untuk melihat pintu di belakangnya dia cuma **menoleh lewat bahu**,
  tidak menunduk, tidak berbalik penuh sampai rambut menutup muka.
- **Bahasa draft (aturan 10):** tanpa kosakata shot-type, tanpa kata freeze, tanpa negasi berulang. Kontak
  ditulis eksplisit: **pinggul kanan mendorong daun pintu**, pintu **mengunci**, badan **diputar**.
- **Objek kebaca dari POV atas (aturan 1):** yang dibaca bukan pintunya (pintu memang di belakang), tapi
  **cahaya di lantai**: mula-mula memanjang panjang sampai tumitnya, menyempit jadi setengah, hilang saat
  mengunci, lalu kembali sebagai garis sepuluh senti.

## Batasan H3 yang dipegang

Satu lokasi, satu take kontinu. Tidak ada potongan, tidak ada zoom, tidak ada pindah kamera.

## Opsi potong (kalau harus <=10 dtk)

Buang beat 2 - langsung dari berjalan ke dorongan pinggul; atau buang beat 5 kalau mau versi yang "menang
bersih" (tapi versi tanpa beat 5 kehilangan loop-nya).

## Opsi caption post-produksi (4-7 kata)

1. "nutupnya pakai pinggul"
2. "sekali, terus cuek"
3. "pintunya balik nganga"

## Aset

World lorong depan pintu + lantai kayu, satu daun pintu dengan engsel dan pengunci yang jelas (engsel harus
kelihatan supaya arah ayunannya kebaca dari atas), sumber cahaya dari luar pintu. Semua ref satu geometri
kamera dengan take (POV atas ~50 derajat).

## Risiko / belum terbukti

- **Kontak pinggul ke daun pintu itu kontak badan-ke-objek paling susah di draft ini.** Kalau render pertama
  bikin pintunya menembus badan atau dorongannya tidak kena, ganti jadi **dorongan tumit/telapak** di tengah
  langkah (kontak kaki ke pintu, jauh lebih sering berhasil di lane lain) - beat-nya tidak berubah, cuma
  bagian badan yang mendorong.
- **Cahaya pintu harus tetap sama bentuknya sepanjang klip**, karena itu satu-satunya penanda "pintu" yang
  kebaca dari POV atas. Kalau cahayanya goyang sendiri, hook-nya hilang di detik pertama.
- Jangan menambah pintu kedua atau pintu lain di belakang frame: satu pintu, satu cahaya, satu arah.
