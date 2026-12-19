# Panduan Ratu Melody Visualizer PRO

Aplikasi Windows untuk membuat video musik: latar video/gambar, spectrum (visualizer) yang bergerak mengikuti musik, lirik yang muncul tepat saat dinyanyikan, lalu export ke MP4 siap unggah. Bisa satu lagu, bisa juga playlist panjang.

Tampilan aplikasinya berbahasa Inggris. Di panduan ini nama tombol dan menu ditulis **tebal** persis seperti di aplikasi.

---

## 1. Kebutuhan komputer

| | Minimum (perkiraan) | Disarankan (sudah diuji) |
| --- | --- | --- |
| Sistem | Windows 10 atau 11, 64-bit | Windows 11 |
| Prosesor | Intel Core i5 / AMD Ryzen 5 (4 inti) | Intel Core i7 generasi 11 atau setara |
| RAM | 8 GB | 16 GB |
| Grafis | Grafis bawaan laptop (Intel UHD / Iris Xe, AMD Radeon) | sama; kartu grafis terpisah tidak wajib |
| Ruang kosong | 5 GB + ruang untuk hasil video | 10 GB atau lebih |
| Internet | Perlu saat instal pertama (unduh model AI ±1,7 GB) | |

Catatan jujur:

- Aplikasi ini diuji pada laptop Intel Core i7-1165G7, RAM 16 GB, grafis Intel Iris Xe, Windows 11. Di sana video 4 menit ukuran 1080p selesai di-export dalam ±1,5 menit, dan jauh lebih cepat bila **Turbo export** bisa dipakai (lihat bagian 8).
- Spek "minimum" di atas adalah perkiraan, belum diuji satu per satu. **Coba dulu versi trial 3 hari di komputer Anda sebelum membeli.**
- Belum tersedia untuk Mac, Linux, atau HP.
- Setelah model AI terpasang, aplikasi bisa dipakai tanpa internet. Lisensi juga tidak perlu internet.

---

## 2. Memasang aplikasi

1. Unduh installer dari halaman rilis: <https://github.com/RatuMelodi/ratu-melody-visualizer-releases/releases/latest>. Pilih file yang berakhiran `x64-setup.exe`.
2. Klik dua kali file itu. Windows mungkin menampilkan layar biru **"Windows protected your PC"**. Ini muncul karena aplikasi baru dan belum punya sertifikat penerbit. Klik **More info**, lalu **Run anyway**.
3. Ikuti langkah installer sampai selesai, lalu buka **Ratu Melody Visualizer PRO** dari Start Menu.

### Unduh model AI (sekali saja)

Saat pertama dibuka, aplikasi menawarkan **Download AI models** (±1,7 GB). Model ini dipakai untuk menyelaraskan lirik dengan nyanyian.

- Klik **Download AI models** dan biarkan sampai selesai. Lamanya tergantung internet (contoh: ±20 menit pada koneksi rumahan).
- Boleh di-**Pause** dan dilanjutkan lain waktu; unduhan meneruskan dari posisi terakhir.
- Tanpa model, semua fitur tetap jalan kecuali sinkronisasi lirik.

---

## 3. Trial dan lisensi

**Trial gratis 3 hari.** Semua fitur terbuka. Bedanya dengan versi berlisensi: video hasil export diberi watermark dan paling tinggi 720p. Setelah 3 hari, aplikasi terkunci sampai kunci lisensi dimasukkan. Project yang sudah dibuat tidak hilang.

**Lisensi berlaku untuk 1 komputer.** Kuncinya dibuat khusus untuk komputer Anda, jadi tidak bisa dipakai di komputer lain.

### Cara membeli dan mengaktifkan

1. Di aplikasi, klik tombol **Free trial: … days left** di pojok kanan atas.
2. Pada bagian **Device Code**, klik **Copy**. Bentuknya seperti `H9TQ-Y3F8-ZMTC-3QGC`.
3. Lakukan pembelian, lalu kirim **Device Code** itu beserta bukti pembayaran ke Ratu Melodi (lihat [Bantuan](#10-bantuan)).
4. Anda akan menerima **kunci lisensi**: teks panjang yang diawali `RMVP1.`
5. Salin **seluruh** teks itu, tempel di kotak **Paste the license key**, lalu klik **Activate**.
6. Tombol di pojok kanan atas berubah menjadi **Licensed**. Watermark dan batas 720p hilang.

Hal yang sering salah:

- Kunci lisensi bukan nomor seri pendek (`RM-2026…`). Kunci yang benar panjangnya ratusan huruf.
- Kunci harus disalin utuh, dari `RMVP1.` sampai huruf terakhir, tanpa spasi atau baris tambahan.
- Device Code harus berasal dari komputer yang akan dipakai, bukan dari komputer lain.

Simpan kunci lisensi dan nomor serinya di tempat yang aman. Nomor seri (`RM-…`) terlihat di aplikasi saat tombol **Licensed** diklik.

### Ketentuan

- **Coba dulu, baru beli.** Trial 3 hari membuka semua fitur, jadi Anda bisa memastikan aplikasi berjalan baik di komputer Anda. Karena itu pembelian yang sudah diaktifkan tidak dapat dikembalikan (tidak ada refund).
- **Satu lisensi untuk satu komputer.** Masa berlaku dihitung sejak kunci dibuat, sesuai paket yang dibeli.
- **Instal ulang Windows.** Device Code dibuat dari perangkat keras komputer, jadi umumnya tidak berubah saat Windows diinstal ulang. Masukkan lagi kunci lisensi yang sama. Kalau ternyata Device Code berubah, hubungi kami.
- **Ganti komputer.** Komputer baru punya Device Code baru, sehingga kunci lama tidak diterima di sana. Kirim Device Code yang baru beserta nomor seri lisensi Anda kepada kami untuk mendapat kunci pengganti. Kunci pengganti gratis 1 kali selama masa lisensi; untuk kebutuhan selebihnya, hubungi kami. Masa berlakunya mengikuti lisensi awal, dan lisensi di komputer lama tidak boleh dipakai lagi (hapus lewat **Licensed** → **Remove license…**).
- **Pembaruan.** Semua pembaruan aplikasi gratis selama lisensi masih aktif.

---

## 4. Membuat video pertama

Tab ada di sisi kiri. Urutan kerja yang disarankan dari atas ke bawah:

1. **Project**: pilih ukuran dan bentuk video dan, kalau mau cepat, pilih salah satu **Built-in templates** sebagai titik awal.
2. **Audio**: klik **+ Add songs…**. Pilih satu lagu, atau beberapa sekaligus untuk membuat playlist. Format: MP3, WAV, FLAC, M4A, AAC, OGG, OPUS, dan juga file video (MP4, MOV, MKV, WEBM) yang suaranya dipakai sebagai lagu. Urutan lagu bisa digeser. Membuat video tanpa lagu? Lihat bagian 5.
3. **Background**: pilih gambar atau video latar. Video yang lebih pendek dari lagu diulang otomatis (ada pilihan ulang halus maju-mundur). Untuk playlist bisa memakai beberapa video/gambar bergantian (**Mixed footage**). Di bagian paling bawah tab ini ada **Intro** dan **Outro**.
4. **Spectrum** (dulu bernama Visualizer): pilih gaya, warna, bentuk, posisi, dan seberapa kuat reaksinya terhadap dentuman. Di atas warna ada deretan tema warna siap pakai; tombol pipet di samping kotak warna mengambil warna langsung dari preview.
5. **Overlay**: tambahkan pemutar "Now Playing", judul lagu, tracklist, animasi **Subscribe / Follow** (YouTube, Spotify, YouTube Music, Apple Music, TikTok), **Cinema bars**, bingkai kamera, teks, **Running text** (teks berjalan), gambar, GIF, video efek, atau efek lewat **+ Effects** (lihat bagian 5). Tiap overlay bisa diberi **Mask** supaya hanya tampil di bagian tertentu.
6. **Lyrics**: tampilkan lirik (lihat bagian 6).
7. **Export**: simpan menjadi MP4 (lihat bagian 8).

Tips:

- Tekan tombol putar di bawah untuk melihat hasilnya langsung. Semua perubahan terlihat seketika.
- Benda di kanvas (spectrum, lirik, overlay) bisa diklik lalu digeser dan diubah ukurannya langsung.
- Simpan pekerjaan dengan **Save**. File project berakhiran `.mvp`. Jangan memindahkan atau mengganti nama file lagu/video yang dipakai project; kalau terlanjur, aplikasi akan meminta Anda menunjukkan lokasi barunya.
- **↶ / ↷** di kanan atas untuk membatalkan dan mengulang perubahan.
- Angka waktu di slider bisa diketik langsung, misalnya `0:40` atau `1:05:00`.

### Logo channel bulat yang berputar

Pilih overlay gambar (**Overlay** → **+ Image**), lalu buka bagian **Shape & spin**:

- **Shape** → **Circle**: gambar dipotong bulat. Cocok untuk logo yang punya latar kotak. Ada juga **Rounded corners**.
- **Zoom**: bila setelah dipotong masih tersisa cincin warna latar, naikkan sedikit (misalnya 110–120%).
- **Border**: garis tepi bulat, tebal dan warnanya bisa diatur.
- **Spin**: logo berputar terus. Nilai dalam putaran per menit; 6–10 terlihat tenang. Nilai minus = berlawanan arah jarum jam.

Untuk tampilan seperti video musik populer: pilih spectrum bulat (**Trap spectrum**, **Glow ring**, **Radial bars**, **Pulse ring**, atau **Particle circle**), letakkan logo bulat tepat di tengahnya, lalu di **Beat reaction** logo pilih **Kick** supaya logo ikut berdenyut.

Spectrum bulat juga bisa berputar: di tab **Spectrum**, geser slider **Spin** (putaran per menit, minus = berlawanan arah jarum jam). Berlaku untuk Radial bars, Radial wave, Pulse ring, Particle circle, Glow ring, Spike circle, dan Trap spectrum.

### Spectrum tiga warna

Di tab **Spectrum**, bagian **Colors**, centang **Three colors**. Pilih salah satu dari 9 palet (Studio LED, Sunset, Ocean, Aurora, Fire, Synthwave, Gold, Forest, Rose) atau tentukan ketiga warnanya sendiri.

Tidak tersedia untuk Speaker, VU meter, Glow ring, dan Trap spectrum, karena warna di gaya itu punya peran masing-masing.

### Trap spectrum

Garis neon pelangi di sekeliling logo bulat. Bagian tengahnya dibiarkan kosong untuk logo.

- **Pattern**: **Bunny ears (top)** (dua telinga miring ke atas), **Ears at the bottom**, **Planet ring (sides)** (tonjolan panjang ke kiri-kanan), **Four ears (cross)**, atau **All (ears + ring)**.
- **Color layers**: jumlah garis pelangi (0–8). **Front** = warna garis paling luar (putih), **First color layer** = warna awal pelangi.
- **Layer spacing**: jarak antargaris.
- **Spin**: spectrum berputar terus. Nilai dalam putaran per menit; 3–10 terlihat tenang. Nilai minus = berlawanan arah jarum jam.
- **Solid layers**: lapisan berisi penuh (gaya klasik), bukan garis.
- **Sensitivity**: seberapa jauh telinga melonjak saat bass masuk.

Lapisan luar turun lebih lambat dari lapisan dalam, jadi setelah dentuman bass garis-garis kembali satu per satu.

### Spectrum dan efek di belakang objek (Behind the subject)

Membuat cincin spectrum di belakang penyanyi, atau api di belakang speaker, seolah-olah menyatu dengan gambar latar. Hanya untuk latar **gambar**.

1. **Background** → bagian **Behind the subject** → klik **✂ Cut out the subject (AI)**. Pertama kali, aplikasi mengunduh model AI sekitar 225 MB. Memotong butuh beberapa detik sampai satu menit.
2. Di spectrum atau efek yang ingin ditaruh di belakang, centang **Behind the subject**.
3. Ada bagian yang terlewat, misalnya judul atau logo? Klik **+ Add area**, lalu tarik kotak di sekeliling bagian itu pada preview. Ada yang seharusnya di belakang tetapi ikut di depan? Klik **− Remove area** dan tarik kotak di atasnya.

Punya potongan objek sendiri (PNG transparan seukuran gambar latar)? Pakai **Use my PNG…**.

### Video klip berlagu sebagai latar

Ingin memakai video klip yang sudah ada lagunya, lalu menambahkan lirik dan spectrum?

1. **Background** → **Video**: pilih video itu.
2. Klik **♪ Use as a song (lyrics + spectrum)**. Video yang sama ditambahkan ke tab **Audio**, dan suara latarnya dimatikan supaya lagu tidak terdengar dobel.

Lirik, spectrum, dan denyut ketukan hanya membaca lagu di tab **Audio**. Bila kedua tempat sama-sama mengeluarkan suara, lagunya terdengar dobel (aplikasi memberi peringatan).

### Mixed footage: menyusun beberapa klip di timeline

Di **Background** → **Mixed footage** (dulu bernama Footage), beberapa video/gambar diputar bergantian.

Susunannya bisa diatur di timeline di bawah preview. Timeline bisa diedit bila klip diputar **In order** dengan **Each video's own length**; pada pilihan lain, klik **✂ Edit clips on a timeline** lebih dulu.

- **Memotong awal/akhir klip**: tarik tepi kiri atau kanan klip.
- **Mengubah urutan**: tarik klip ke tempat lain.
- **✂ Split** (tombol **S**): membelah klip di posisi garis putar. Untuk membuang bagian tengah sebuah video: belah di awal dan di akhir bagian itu, lalu hapus potongan tengahnya.
- **Duplicate**: klip yang sama dipakai sekali lagi. Tiap salinan punya potongan sendiri.
- **Delete**: menghapus klip dari susunan. File aslinya tidak terhapus.
- **No crossfade**: klip ini langsung muncul, tanpa memudar dari klip sebelumnya.
- **Fit song** menampilkan seluruh video, **Fit clips** hanya klip-klipnya. Zoom dengan tombol **−** / **+** atau **Ctrl** + roda mouse.

Gelombang lagu tampil di timeline yang sama, jadi pergantian klip mudah dipaskan dengan musik. Bila semua klip lebih pendek dari lagu, susunannya diulang; bagian ulangan tampil redup dengan tulisan "Repeats until the song ends".

### Memotong satu video latar

Latar biasa (**Background** → **Video**) juga punya timeline di bawah preview. Tarik ujung kiri atau kanan video untuk memakai bagian tertentu saja; bagian itulah yang diulang. Potongan ini berlaku juga untuk mode **Ping-pong** dan suara asli videonya. **Reset trim** mengembalikan video utuh.

### Intro dan outro

Klip pembuka dan penutup yang tampil **satu kali saja**: intro sebelum lagu pertama, outro setelah lagu terakhir. Contohnya animasi logo channel atau ajakan subscribe.

1. Buka **Background**, gulir ke paling bawah.
2. Klik **+ Add an intro (video / image)…** atau **+ Add an outro (video / image)…**.
3. Atur bagian yang dipakai dengan **Clip start** dan **Clip end**. Untuk gambar, atur lamanya dengan **Shown for**.
4. Klik **▶ Preview the intro** atau **▶ Preview the outro** untuk melihatnya.

Pengaturan lain:

- **Crossfade**: lama peralihan ke atau dari video lagu. 0 = langsung berganti.
- **Fit**: **Fit whole** menampilkan klip utuh, **Fill screen** memenuhi layar dengan memotong tepinya.
- **Use the intro's own sound** / **Use the outro's own sound**: memakai suara klipnya, dengan **Volume** sendiri.

Yang perlu diketahui:

- Selama intro dan outro, spectrum, overlay, dan lirik disembunyikan. Lagu dan latar baru mulai setelah intro selesai.
- Keduanya ditambahkan ke setiap video pada **One song**, **All songs, separate files**, dan **Batch**.
- File `.srt` otomatis digeser sepanjang intro supaya tetap pas dengan videonya.

### Zoom dan posisi latar

**Background** → bagian **Zoom & position**: perbesar gambar atau video latar melewati batas layar, lalu geser bagian mana yang terlihat.

- Klik **✥ Move / zoom on preview**: tarik untuk menggeser (otomatis pas di tengah; tahan **Alt** untuk bebas), tarik sudut atau putar roda mouse untuk zoom. Garis putus-putus menunjukkan seluruh gambar.
- Atau pakai slider **Zoom**, **Position X**, **Position Y**. **Reset** mengembalikan ke semula.

Beat pulse, Behind the subject, dan potongan objek AI ikut menyesuaikan.

### Mask: overlay hanya di bagian tertentu

Membuat hujan hanya terlihat di kaca jendela, atau efek hanya di satu sudut. Pilih overlay, lalu di bagian **Mask** centang **Mask (show only inside a shape)**.

1. Klik pada preview untuk menaruh titik-titik di sekeliling area (misalnya bingkai jendela). Atau mulai dari bentuk **▭** (kotak) / **◯** (lingkaran).
2. Tarik titik atau garis untuk merapikan bentuk; tarik bagian dalam bentuk untuk memindahkan semuanya. Klik kanan titik untuk menghapusnya.
3. Klik **Done** (atau **✓ Done editing**). **✎ Edit points on preview** untuk mengubah lagi.

Pengaturan:

- **Invert**: tampil di luar bentuk, bukan di dalam.
- **Feather**: tepi bentuk dibuat lembut (memudar selebar nilai itu). 0 = tepi tajam.
- **Expand**: memperbesar (+) atau mengecilkan (−) bentuk tanpa memindahkan titiknya.
- **Strength**: seberapa kuat bagian luar disembunyikan. 100% = hilang total.

Bentuk mask menempel di layar, bukan di kotak overlay, jadi tetap di tempatnya walau overlay digeser atau diperbesar.

### Running text (teks berjalan ala berita)

**Overlay** → **+ Running text**: pita dengan teks yang terus berjalan, seperti di siaran berita. Cocok untuk info rilis, ajakan follow, atau ucapan.

- **News items (one per line)**: satu baris = satu berita. `{title}` dan `{artist}` otomatis berganti sesuai lagu yang sedang diputar.
- Gaya siap pakai: **Breaking news**, **Classic TV**, **Sport**, **Minimal**, **Gold**, **Light**.
- **Label**: tulisan tetap di ujung pita, misalnya NOW PLAYING, berbentuk **Box**, **Arrow**, atau **Slant**. Kosongkan bila tidak perlu.
- **Separator** (pemisah antarberita), **Speed**, arah jalan, font, warna, dan **Accent line** bisa diatur.
- Ukuran teks mengikuti tinggi pita: tarik sudutnya di preview.

### Cinema bars (bar hitam film)

**Overlay** → **+ Cinema bars**: bar di atas dan bawah layar seperti film bioskop.

- **Show the bars**: **Opening only** (di pembuka, lalu bergeser hilang; atur **Shown for**) atau **Whole video** (sepanjang video, bisa dengan **Slide out at the end of the video**).
- **Bar size**: 2.39 : 1 (cinema widescreen), 2.00 : 1, 1.85 : 1 (slim bars), atau **Custom bar height**.
- Warna dan **Slide time** (lama bar bergeser masuk) bisa diatur. Dengan **Beat reaction**, bar ikut berdenyut.

---

## 5. Audio, suasana, dan konten tanpa lagu

Semua pengaturan di bawah ada di tab **Audio** dan berlaku untuk preview maupun hasil export.

### Memakai sebagian lagu (untuk Shorts, Reels, TikTok)

Di tab **Audio**, klik lagunya, lalu lihat bagian **Use part of the song**.

1. Pilih panjangnya: **15**, **30**, **45**, **60**, atau **90 s**. Aplikasi langsung memilih bagian paling keras, yang sering kali reff.
2. Kalau kurang pas, geser bagian yang terang di gelombang, tarik tepinya, atau ketik **Start** dan **End**. **▶ Play this part** memutarnya, **Find loudest part** mencari lagi bagian paling keras.
3. Klik **Full** untuk kembali memakai seluruh lagu.

Panjang video, lirik, dan spectrum ikut menyesuaikan. Analisis lirik juga hanya mengerjakan bagian itu, jadi jauh lebih cepat.

Teks lirik yang ditempel dianggap milik **seluruh lagu**. Bila Anda hanya menempel lirik bagian yang dipakai, nyalakan **The text above is only for the chosen part of the song** di tab **Lyrics**.

### Slowed + Reverb / Sped up

Di tab **Audio**, klik sebuah lagu, lalu buka **Slowed + Reverb / Sped up**.

1. Pilih preset: **Slowed + Reverb**, **Very slowed**, **Sped up**, atau **Nightcore**. Atau atur sendiri **Speed**, **Reverb**, dan **Room size**.
2. **Keep the pitch**: bila dicentang, nada tetap; bila tidak, lebih lambat juga lebih rendah seperti piringan hitam (gaya slowed yang umum).
3. **Replace the original in the playlist**: centang untuk mengganti lagu aslinya; tanpa centang, versi baru ditambahkan di bawahnya.
4. Klik **Make "…" version**.

Aplikasi membuat file lagu baru di samping file aslinya. Lirik yang sudah disinkronkan ikut diregangkan, jadi tetap pas tanpa sync ulang.

### Audio mixer

Centang **Mixer on (EQ, reverb, limiter)**. Lepas centangnya kapan saja untuk membandingkan dengan suara asli.

- **Preset**: Bass boost, Vocal clarity, Warm, Bright, Lo-fi, Small room, Concert hall, Dreamy. Setelah memilih preset, slider tetap bisa diubah.
- **EQ**: **Bass (100 Hz)**, **Mid** (dengan **Mid frequency**), **Treble (10 kHz)**.
- **Reverb**: **Room size** (besar ruangan) dan **Dry / wet** (seberapa banyak gema).
- **Limiter (louder, no clipping)**: membuat musik lebih keras tanpa pecah. **Input gain** menaikkan volume, **Ceiling** batas tertingginya.
- **Even out song volume**: tiap lagu diukur sekali, lalu volumenya disamakan supaya playlist tidak naik-turun. Pilih **Target loudness** (YouTube memakai sekitar −14 LUFS).

### Lo-fi

Centang **Lo-fi effect on** untuk suara seperti kaset atau piringan hitam tua:

- **Muffle**: nada tinggi dan bass dalam dikurangi, seperti radio lama.
- **Wobble (wow & flutter)**: nada naik-turun pelan seperti pita kaset yang agak melar. Paling terasa pada vokal dan piano.
- **Vinyl crackle**: bunyi kresek halus piringan hitam.

Efek ini untuk musik. Pada suara hujan atau suara alam saja, bedanya hampir tidak terdengar.

### Ambience sounds

Suara latar yang diulang terus di bawah musik, juga di jeda antarlagu: **Rain**, **Thunder (distant)**, **Fire crackle**, **Wind**, **Ocean waves**, **Stream / brook**, **Wind chimes**, **Birds**, **Firecrackers**, **Vinyl crackle**. Pilih lewat **+ Choose…**, atur **Volume** masing-masing, dan boleh ditumpuk (misalnya hujan + petir). Semua suara dibuat oleh aplikasi sendiri, jadi aman dipakai di YouTube.

### Efek gambar (+ Effects)

Di **Overlay** → **+ Effects**, efek dikelompokkan:

- **Rain & weather**: **Heavy rain** (hujan deras; **Wind (slant)** mengatur miringnya), **Light rain**, **Rain ripples & splashes** (riak dan cipratan di lantai atau jalan basah), **Rain on glass**, **Snow**, **Lightning**, **Ground fog**.
- **Fire & smoke**: **Fireplace fire**, **Candle flame**, **Embers & sparks**, **Coffee steam**, **Smoke (incense, candle)**.
- **Christmas lights**: lampu hias kelap-kelip dalam 5 susunan (lihat di bawah).
- **Lights**: **Stage spotlights**, **Lens flare**, **Light leak**, **Flickering light**, **Bokeh**.
- **Sky & magic**: **Twinkling stars**, **Meteor**, **Fireflies**, **Floating dust**, **Warp (from center)**.

Geser kotaknya ke tempat yang pas di gambar latar (misalnya bagian bawah kotak di sumbu lilin, di bibir cangkir, atau kotak riak air di atas lantai). Kekuatan, kecepatan, kedipan, cahaya, warna, dan reaksi ketukan bisa diatur. Untuk badai: **Heavy rain** + **Rain ripples & splashes** + **Lightning**, ditambah suara Rain dan Thunder.

**Rain on glass**: ukuran tetes air tetap sama walau kotaknya diperbesar, jadi satu kotak bisa menutup seluruh jendela. Atur **Drop size** (8–300%) dan **Spacing** (jarak antartetes). Supaya hujan hanya terlihat di kaca, pakai **Mask** (bagian 4).

### Lampu Natal (Christmas lights)

**Overlay** → **+ Effects** → kelompok **Christmas lights**. Pilih susunannya:

- **Tree garland**: untaian lampu melilit pohon.
- **Tree, scattered**: lampu tersebar di seluruh pohon.
- **String lights**: lampu gantung melengkung, misalnya di atap atau dinding.
- **Curtain**: untaian menjuntai, misalnya di depan jendela.
- **Everywhere**: lampu merata di seluruh kotak.

Untuk pohon di gambar latar, tarik kotaknya sampai sisi atas menyentuh **pucuk pohon** dan kedua sudut bawah berada di **dahan terbawah**. Untuk bentuk lain, pakai **Mask** (bagian 4).

- **Blinking**: **Twinkle** (kelap-kelip acak), **Colors in turn** (warna bergantian), **Running** (berjalan), **Slow fade** (terang-redup pelan), atau **Always on**. Kecepatannya diatur lewat **Speed**.
- **Colors**: Classic, Warm white, Cool white, Red & green, Gold & white, Icy blue, atau warna sendiri.
- **Lights** (jumlah lampu), **Bulb size**, **Glow**, dan **Show the wire** (kabelnya terlihat).

### Konten tanpa lagu (ASMR, suara alam, relaksasi)

1. Jangan tambahkan lagu. Di tab **Audio**, bagian **No songs? Video length**, isi panjang video (misalnya 1 jam).
2. Tambahkan **Ambience sounds** dan/atau suara asli video latar (di bawah).
3. Export seperti biasa.

### Suara asli video latar

**Background** → **Video** → centang **Use the video's own sound** dan atur volumenya. Rekaman pendek (misalnya hujan 2 menit dari HP) diulang mulus bersama gambarnya sampai video selesai. Suaranya ikut diproses Mixer dan 8D.

---

## 6. Lirik

Cara kerjanya: Anda memberi **teks lirik**, aplikasi mencari sendiri **kapan** tiap kata dinyanyikan. Hasil paling akurat didapat bila teksnya dari Anda.

### Cara utama: tempel teks, lalu sync

1. Buka tab **Lyrics**.
2. **1 · Lyric text**: tempel lirik lagu di kotak teks.
    - Satu baris teks = satu baris yang tampil di video.
    - Baris kosong = jeda antar bait.
    - Tulis persis seperti yang dinyanyikan, termasuk reff yang diulang. Kalau reff dinyanyikan tiga kali, tulis tiga kali.
    - Keterangan seperti `[Chorus]` atau `[Verse 2]` tidak perlu ditulis.
3. **2 · Sync to the vocals**: klik **Sync to vocals** dan tunggu. Pertama kali untuk tiap lagu butuh beberapa menit (kira-kira sepanjang lagunya); mengulang sync setelah itu hanya beberapa detik.
4. Putar lagu dan periksa hasilnya di daftar **Lines** atau di timeline bawah.

Biarkan **Sync mode** di **Precise mode**. **Fast mode** lebih cepat tetapi kurang tepat pada lagu yang musiknya ramai.

### Cara praktis: file .txt di samping lagu

Simpan lirik sebagai file `.txt` dengan **nama yang sama** dengan lagunya, di **folder yang sama**:

```
Musik\
  Fix You.mp3
  Fix You.txt
  Hargai Aku.mp3
  Hargai Aku.txt
```

Saat lagu ditambahkan di tab **Audio**, liriknya langsung terisi. Ini cara paling nyaman untuk playlist.

- Lagu sudah terlanjur ditambahkan sebelum file `.txt`-nya dibuat? Klik **Find lyrics in .txt files** (playlist) atau **Load from a text file…** (satu lagu).
- File `.lrc` juga dibaca; tanda waktunya diabaikan dan dihitung ulang oleh aplikasi.

### Playlist: sync semua lagu sekaligus

1. Siapkan file `.txt` untuk tiap lagu seperti di atas, lalu tambahkan semua lagu.
2. Di tab **Lyrics**, bagian **All songs**, klik **Sync all songs**. Boleh ditinggal; lagu dikerjakan satu per satu.
3. Pilih lagu lewat **Song being edited** untuk memeriksa masing-masing. Di daftar itu terlihat status tiap lagu: *no lyric text*, *text ready, not synced*, atau jumlah baris yang sudah sync.

### Memeriksa dan memperbaiki

- Kata bergaris bawah **kuning** atau **merah** berarti aplikasi kurang yakin. Dengarkan bagian itu.
- **Klik** sebuah baris untuk memutar dari sana.
- **Klik dua kali** baris untuk memperbaiki teksnya; baris itu disinkronkan ulang otomatis.
- Di timeline bawah, baris dan kata bisa **digeser** untuk mengatur waktunya dengan tangan.
- Baris yang sudah benar bisa **dikunci** (ikon gembok) supaya tidak berubah saat sync ulang.
- **✕** menghapus baris (misalnya ad-lib yang tidak perlu tampil).
- Ada baris yang terlewat? Klik **+ Add line**, ketik barisnya, dan aplikasi mencarikan waktunya.
- Seluruh lirik terasa sedikit terlalu cepat atau lambat? Geser **Timing offset**.

### Lirik bahasa Arab

Lirik berhuruf Arab bisa disinkronkan seperti biasa, baik dengan harakat maupun tanpa harakat (gundul). Tampilannya otomatis dari kanan ke kiri: sorotan Karaoke, Word box, Kinetic, dan Typewriter berjalan dari kanan.

Ingin cara baca Latin di bawah tulisan Arab, seperti video karaoke Arab? Tulis cara bacanya **tepat di bawah** tiap baris Arab:

```
يا نور الهلال
Ya nural hilal
أقبل تعال فالشوق طال
Aqbil ta'al fasyauqu thal
```

- Baris Latin itu tidak ikut disinkronkan sendiri. Ia tampil lebih kecil di bawah baris Arab, dan sorotannya ikut berjalan bersama kata Arab yang sedang dinyanyikan.
- Ada baris Latin yang memang dinyanyikan tersendiri (misalnya bait bahasa Inggris)? Beri satu baris kosong di antaranya.
- Cara baca bisa disembunyikan dengan mematikan **Show Latin reading** di bagian **Style**.
- Untuk tulisan Arab, pilih font dari kelompok **Arabic** (misalnya Amiri, Cairo, Tajawal, Reem Kufi, Aref Ruqaa).
- Lirik dengan harakat biasanya lebih tepat sinkronnya. Fitur tulis-lirik-otomatis menghasilkan huruf Arab tanpa harakat dan tanpa cara baca Latin.

### Tampilan lirik

Tidak ingin lirik tampil di video? Matikan **Show lyrics in the video** di bagian atas tab **Lyrics**. Teks dan hasil sinkronnya tetap tersimpan.

Di bagian **Style** ada enam gaya: Standard, Karaoke, Stacked, Word box, Kinetic, Typewriter. Atur juga font, warna, ukuran, garis tepi, bayangan, dan posisi. Gaya berlaku untuk semua lagu di project.

### Font

Daftar **Font** (di lirik dan di overlay teks, judul lagu, tracklist) dikelompokkan:

- **Windows**: font yang sudah ada di komputer (Segoe UI, Arial, Georgia, Impact, dll.).
- **Display**: 18 font bawaan untuk judul dan lirik (Montserrat, Poppins, Oswald, Bebas Neue, Anton, Playfair Display, Pacifico, Dancing Script, Great Vibes, Orbitron, Press Start 2P, dll.).
- **Arabic**: 10 font Arab bawaan (Amiri, Cairo, Tajawal, Noto Kufi Arabic, Reem Kufi, El Messiri, Aref Ruqaa, Lalezar, Rakkas, Marhey).
- **My fonts**: font Anda sendiri. Pilih **+ Add font file…** di paling bawah daftar, lalu pilih file `.ttf` atau `.otf`.

Font bawaan berlisensi bebas (SIL Open Font License), aman untuk video yang dimonetisasi. Font sendiri (misalnya unduhan dari situs font gratis) dimuat dari lokasi filenya, jadi **jangan pindahkan filenya** setelah ditambahkan. Periksa sendiri lisensinya: banyak font gratis hanya untuk pemakaian pribadi ("personal use"), bukan untuk channel yang menghasilkan uang.

### Menyimpan timestamp lirik (.srt, .lrc, .txt)

Setelah lirik disinkronkan, di bagian **2 · Sync to the vocals** ada **Save timestamps**:

- **.srt**: subtitle untuk YouTube atau aplikasi edit video.
- **.lrc**: lirik sinkron untuk pemutar musik.
- **.txt**: daftar sederhana "mulai - selesai baris".

Bila project memakai intro, waktu di file `.srt` sudah termasuk intronya. File `.lrc` untuk satu lagu tetap mengikuti lagunya.

Bila ada 2 lagu atau lebih yang sudah sinkron, centang **All songs, times of the whole video** untuk satu file berisi semua lagu dengan waktu sesuai video jadinya.

### Cadangan: tidak punya teks lirik

Bila teks lirik benar-benar tidak ada, buka **No lyric text? Let the app write it**. Aplikasi mendengarkan lagunya dan menuliskan liriknya sendiri. Ada dua cara, pilih salah satu:

**Online (Groq)**: cepat, sekitar 10 detik per lagu. Perlu internet dan API key gratis.

1. Klik tautan **Get a free key at console.groq.com/keys**, daftar, lalu buat key.
2. Tempel key di kotak **Paste API key**, klik **Add**. Cukup sekali; key tersimpan di komputer Anda.
3. Klik **Transcribe lyrics**.

**Local engine**: tanpa internet dan tanpa key, tetapi lebih lambat.

1. Pilih **Quality**: **Faster** (unduhan ±250 MB, sekitar 1,5 menit per lagu) atau **Most accurate** (unduhan ±1,1 GB, lebih lama).
2. Klik **Download the engine** (sekali saja).
3. Klik **Transcribe lyrics**.

Untuk playlist, tombol **All songs without text** mengerjakan semua lagu yang belum punya teks.

Hasil cara cadangan bisa salah dengar, terutama pada lagu yang musiknya ramai, jadi wajib diperiksa. Setelah selesai, liriknya langsung disinkronkan.

Selama teks lirik bisa didapat, pakai cara utama.

---

## 7. Batch render

Untuk yang mengelola channel playlist: membuat beberapa video sekaligus dari kumpulan lagu yang sama.

1. Siapkan project playlist seperti biasa (lagu, latar, spectrum, lirik).
2. Buka tab **Batch**, tentukan **Number of videos**.
3. Video 1 memakai urutan lagu dari tab **Audio**; video lainnya diacak, begitu juga urutan video latarnya. Klik **Reshuffle song orders** untuk acakan lain.
4. Isi **Title**, **Description**, dan **Tags** di bagian **YouTube text**. Tulis `{chapters}` di deskripsi untuk daftar lagu beserta waktunya.
5. Pilih folder tujuan dan mulai. Tiap video disimpan bersama satu file `.txt` berisi judul, deskripsi (dengan chapter), dan tag yang tinggal disalin ke YouTube.

Perlu minimal 2 lagu. Makin banyak lagu, makin berbeda urutan antar video.

- **Turbo export** juga bisa dinyalakan di sini, di bagian **Speed** (penjelasannya di bagian 8). Pada **Mixed footage** dengan **In order**, tiap video mendapat urutan klip yang berbeda dan Turbo tetap bekerja.
- Intro dan outro ditambahkan ke setiap video. Waktu chapter sudah memperhitungkan intronya.
- **Shut down the computer when finished** mematikan komputer setelah semua video selesai.
- Setelah selesai, **Copy speed details** menyalin laporan kecepatan tiap video. Tombol ini juga muncul bila proses gagal atau dibatalkan, lengkap dengan sebab berhentinya.

---

## 8. Export

1. Buka tab **Export**.
2. **Range**: seluruh video atau sebagian saja (berguna untuk tes cepat).
3. **Video**: pilih ukuran (480p sampai 4K) dan bentuk: sama dengan project, **Vertical 9:16** untuk Shorts/Reels/TikTok, atau **Square 1:1**.
4. Pilih lokasi simpan dan mulai. Hasilnya file MP4.

Catatan:

- Selama export, jangan tutup aplikasinya.
- Sambungkan charger laptop; mode hemat baterai memperlambat export.
- Ukuran lebih tinggi butuh waktu lebih lama dan file lebih besar. Untuk YouTube, 1080p sudah cukup.
- Versi trial: maksimal 720p dan ada watermark.
- Sebelum mulai, aplikasi memeriksa drive tujuan. Bila ruang kosongnya kurang, atau drive berformat FAT32 (sering pada flashdisk) sementara videonya lebih dari 4 GB, muncul peringatan. Simpan ke drive lain atau kosongkan ruang dulu.
- **Simpan hasil export ke SSD.** Menyimpan ke harddisk biasa (HDD), flashdisk, atau folder OneDrive yang sedang menyinkronkan bisa membuat export jauh lebih lambat.
- Setelah export selesai, aplikasi menampilkan kecepatan rata-rata dan kartu grafis yang dipakai. Tombol **Copy speed details** menyalin rinciannya; kirimkan ke kami bila export terasa lambat.

### Turbo export

Banyak video musik berisi gambar yang berulang: latar yang diputar terus, logo, tracklist. Dengan **Turbo export**, bagian berulang digambar **satu kali** lalu disalin, sehingga export bisa selesai berkali-kali lebih cepat.

1. Di tab **Export** (atau **Batch**), nyalakan **Turbo export**. Aplikasi menampilkan perkiraan berapa banyak yang harus digambar.
2. Bila Turbo belum bisa dipakai, aplikasi menyebutkan penyebabnya. Klik **Make Turbo-ready** untuk menyesuaikan project. Yang diubah tertulis di bawah tombol, dan bisa dibatalkan dengan **Ctrl+Z**.
3. Bila muncul tombol **Make Turbo faster**, masih ada bagian yang bisa dibuat berulang.

Contoh nyata di laptop Intel Iris Xe, ukuran 1080p:

| Video | Lama export dengan Turbo |
| --- | --- |
| Satu lagu, 4 menit 37 detik | 8 detik |
| Satu lagu dengan Running text, 4 menit 37 detik | 16 detik |
| Mixed footage, 4 menit 3 detik | 14 detik (tanpa Turbo 1 menit 18 detik) |
| Playlist, 59 menit | 2–4 menit |
| Batch 3 video, masing-masing 13 menit | 7 setengah menit untuk ketiganya |

**Loop motion** (tab **Spectrum**): agar bisa disalin, spectrum dan denyut ketukan mengulang potongan pendek dari lagu pertama. Gerakannya tetap hidup, tetapi **tidak lagi mengikuti lagu yang sedang diputar**. Bila gerakan harus pas dengan musik, biarkan **Loop motion** mati dan export tanpa Turbo.

Yang perlu diketahui:

- Bagian yang selalu berubah tetap digambar seperti biasa, misalnya saat lirik tampil. Video yang penuh lirik hanya sedikit lebih cepat.
- **Make Turbo-ready** mematikan bar kemajuan dan penunjuk waktu di pemutar "Now Playing", karena keduanya berubah terus. Pemutarnya sendiri tetap tampil.
- Dengan Loop motion, GIF, video overlay, dan Running text bisa berjalan sampai 8% lebih cepat atau lambat supaya pas dengan ulangannya. Efek partikel dan suasana bisa tampak sedikit lebih lembut daripada di preview.
- **Mixed footage** perlu **In order**. Dengan **Shuffle**, klip tidak berulang sehingga hampir tidak ada yang bisa disalin. Videonya juga harus lebih panjang dari **dua kali** satu putaran semua klip. Contoh: 6 klip dengan total 2 menit baru terbantu Turbo pada video di atas 4 menit. Untuk lagu pendek, pakai klip lebih sedikit atau lebih pendek.

### Mematikan komputer setelah export

Nyalakan **Shut down the computer when finished** di tab **Export** atau **Batch**, misalnya untuk export semalaman. Setelah selesai, muncul hitung mundur 60 detik dengan tombol **Cancel shutdown**.

**Simpan dulu pekerjaan di program lain.** Semua program yang terbuka ikut ditutup, dan pekerjaan yang belum disimpan di sana akan hilang. Komputer tidak dimatikan bila export gagal atau dibatalkan.

---

## 9. Pembaruan aplikasi

Bila ada versi baru, tombol emas **Update to v…** dengan titik merah berkedip muncul di bagian atas aplikasi, dan jendela info terbuka sekali. Klik tombol itu, unduh installer barunya, lalu jalankan. Tidak perlu uninstall versi lama; project, lisensi, dan model AI tetap ada.

Project dari versi lama bisa dibuka di versi baru. Sebaliknya, jangan membuka project dari versi baru di versi lama: fitur yang belum dikenal bisa hilang atau tampil keliru.

Pembeli pre-release mendapat semua pembaruan fitur tanpa biaya tambahan selama lisensinya masih aktif.

---

## 10. Bantuan

Kirim pesan ke Ratu Melodi di Threads: <https://www.threads.com/@ratumelodi155>

Supaya cepat dibantu, sertakan: versi aplikasi, apa yang Anda lakukan, dan tangkapan layar pesan yang muncul.

### Masalah yang sering ditanyakan

| Masalah | Yang perlu dicoba |
| --- | --- |
| Layar biru "Windows protected your PC" saat instal | Klik **More info**, lalu **Run anyway**. |
| "That is not a valid license key" | Salin ulang kunci secara utuh, mulai dari `RMVP1.`. Pastikan Device Code yang dikirim berasal dari komputer ini. |
| Unduhan model AI berhenti | Klik **Download AI models** lagi; unduhan melanjutkan dari posisi terakhir. |
| Tombol **Sync to vocals** tidak bisa diklik | Teks lirik masih kosong, lagu belum ditambahkan, atau model AI belum terunduh. |
| Lirik meleset di beberapa baris | Pastikan teks sama dengan yang dinyanyikan (reff ditulis berulang). Perbaiki barisnya dengan klik dua kali, atau geser di timeline. |
| Lirik meleset semua dengan selisih yang sama | Geser **Timing offset**. |
| "Missing media files" saat membuka project | File lagu/video dipindah atau diganti nama. Tunjukkan lokasi barunya. |
| Export lambat | Simpan ke SSD, tutup aplikasi lain, sambungkan charger, coba ukuran 1080p atau 720p. Untuk playlist, nyalakan **Turbo export**. |
| **Turbo export** tidak bisa dinyalakan | Ada bagian yang selalu berubah; namanya tertulis di bawah tombol. Klik **Make Turbo-ready**. |
| Turbo menyala, tetapi export tidak lebih cepat | Lirik tampil hampir sepanjang video, **Mixed footage** memakai **Shuffle**, atau klipnya terlalu panjang dibanding lagunya (lihat bagian 8). Pakai **In order** dengan klip lebih sedikit, atau matikan **Show lyrics in the video** bila lirik tidak diperlukan. |
| Spectrum tidak mengikuti musik | **Loop motion** menyala. Matikan di tab **Spectrum**. |
| Lirik tidak tampil sama sekali | Periksa **Show lyrics in the video** di bagian atas tab **Lyrics**. |
| Pesan "running without graphics acceleration" atau **Microsoft Basic Display Adapter** | Driver grafis belum terpasang, jadi export sangat lambat. Klik kanan Start → **Device Manager** → **Display adapters**. Pasang driver lewat **Settings** → **Windows Update** → **Advanced options** → **Optional updates** → **Driver updates**, atau unduh dari situs pembuat laptop/PC. Restart, lalu buka aplikasi lagi. |
| Unduhan model AI gagal ("timeout" atau "certificate") | Aplikasi sudah mencoba ulang sendiri. Bila tetap gagal, unduh file lewat tautan yang ditampilkan di browser, lalu pakai **Import from a folder…**. |
| Lagu terdengar dobel | Video yang sama dipakai di **Background** dengan **Use the video's own sound** dan di tab **Audio**. Matikan salah satunya. |
| Aplikasi terkunci setelah trial | Masukkan kunci lisensi. Project Anda tetap aman. |
| Export berhenti di tengah jalan | Baca pesannya: drive penuh, file terlalu besar untuk FAT32, akses ditolak, atau (tanpa keterangan) kemungkinan diblokir antivirus. Simpan ke drive lain atau tambahkan pengecualian di antivirus. |
| Font sendiri tertulis "(file missing)" | File font dipindah atau dihapus. Kembalikan ke tempat semula, atau hapus dari daftar lalu tambahkan lagi dari lokasi barunya. |
| Huruf Arab di lirik terputus atau berbentuk kotak | Pilih font dari kelompok **Arabic**. Sebagian font Latin tidak punya huruf Arab. |
