# Event-ku (My Events)

**Untuk apa:** melihat semua Event yang sudah kamu ikuti.

**Siapa yang bisa membuka:** pengguna dengan role Player yang aktif.

**Cara membuka:** di menu samping, di bawah **Board**, klik **Events**. Halaman yang terbuka berjudul **My Events** dengan keterangan **Events you have joined.**

![Halaman My Events yang masih kosong, dengan kolom pencarian, tulisan No events yet, dan tombol Browse events](../images/pemain-events-1.png)

Halaman **My Events** menampilkan kartu untuk setiap Event yang kamu ikuti:

- gambar spanduk (atau placeholder) dan label status Event (**Published**, **Completed**, **Cancelled**, atau **Archived**),
- judul Event (klik untuk membuka detail),
- nama Host dengan ikon mahkota (atau **Unknown DM** kalau namanya tidak tersedia),
- hari dan jam mulai (atau **Date to be announced**),
- label posisimu di party: **Registered** (terdaftar), **Attended** (hadir), atau **Absent** (tidak hadir),
- jumlah anggota, misalnya "1 / 6" kalau ada jatah party, atau angka saja kalau tidak ada batas.

Label di halaman ini berbeda dengan halaman Event publik: status yang di papan publik ditulis **Recruiting** di sini menjadi **Published**, dan posisi **Enlisted** di sini menjadi **Registered**. Artinya sama; lihat [Hadiah Event](../pengunjung/event.md#hadiah-event).

![Halaman My Events berisi satu kartu Event Test Manual Event berstatus Published, host Yonaka, tanggal Fri, 20 Nov 2026 · 19:00, label Registered, dan jumlah anggota 1 / 6](../images/pemain-events-2.png)

### Mencari dan menyaring

1. Ketik judul di kolom **Search by title (min. 3 characters)…**. Hasil diperbarui setelah minimal 3 huruf.
2. Di pilihan status, pilih **All statuses**, **Published**, **Completed**, **Cancelled**, atau **Archived**.
3. Di pilihan posisimu, pilih **Any seat**, **Registered**, **Attended**, atau **Absent**.

Saringan langsung berlaku begitu kamu memilih.

Setiap halaman memuat 12 Event. Di bawah daftar ada tulisan seperti "Showing 1–1 of 1". Klik nomor halaman atau panah untuk berpindah.

### Kalau daftarmu kosong

- Kalau kamu belum ikut Event apa pun, muncul **No events yet** dengan catatan **Join an event from the events board and it will show up here.** Klik **Browse events** untuk membuka [papan Events](../pengunjung/event.md) dan bergabung dengan sebuah party.
- Kalau saringanmu tidak cocok, muncul **No events match**. Klik **Clear filters**.
- Kalau gagal dimuat, muncul **Could not load your events**. Klik **Try again**.

## Detail Event di Board (Event Detail)

**Untuk apa:** melihat semua informasi tentang Event yang kamu ikuti, termasuk detail tempat dan daftar lengkap party.

**Siapa yang bisa membuka:** pengguna dengan role Player yang aktif, untuk Event yang ia ikuti.

**Cara membuka:** klik judul Event di halaman **My Events**.

![Event Detail dengan jejak My Events, judul Event Detail, placeholder spanduk, judul Test Manual Event, label Published, alamat /test-manual-event, dan kartu Event Details](../images/pemain-event-detail-1.png)

Halaman **Event Detail** berisi:

- Spanduk: gambar (atau placeholder), judul, status, dan alamat pendek Event (misalnya "/test-manual-event"). Kalau Event itu bisa dilihat di papan publik, alamat pendek itu bisa diklik (ada ikon panah kecil di sebelahnya; keterangannya **View public page**) dan membuka halaman Event publiknya di tab baru, misalnya untuk dibagikan ke teman. Untuk status lain, alamat pendek hanya berupa teks biasa.
- **Event Details**: keterangan lengkap Event (atau **No description has been written for this event yet.**).
- **Event Info**:
  - **Party Size**, misalnya "Up to 6 adventurers" (atau **No limit**),
  - **Rewards**, misalnya "1 EXP" (atau **No rewards** kalau EXP dan Gold keduanya 0),
  - **Starts** (atau **Not scheduled yet**),
  - **Location · Online** atau **Location · Offline**, berisi detail tempat atau tautan. Kalau Event berlangsung **Offline** dan Host menambahkan tautan peta, di bawahnya ada tautan **Open location map**.
  - **Feedback Form**, berisi tautan **Open feedback form** ke formulir umpan balik dari Host. Baris ini hanya muncul kalau Host menambahkan tautan formulir.
- **Chronicle**: **Written By** (nama Host, klik untuk membuka kartu petualangnya), **Recorded** (tanggal dibuat), dan **Last Updated**.
- **Party**: foto anggota party.

Tautan **Open location map** dan **Open feedback form** terbuka di tab baru, jadi halaman Event Detail tetap terbuka.

Klik panah kiri di sebelah judul, atau **My Events** di jejak halaman, untuk kembali.

### Menyalin keterangan Event untuk Discord

1. Di kartu **Event Details**, klik ikon salin (**Copy for Discord**) di pojok kanan atas.
2. Muncul pesan **Description copied**.
3. Tempel di Discord atau aplikasi lain.

Kalau gagal, muncul **Couldn't copy the description**. Coba lagi, atau pastikan perambanmu mengizinkan akses papan klip.

### Melihat seluruh anggota party

1. Di kartu **Party**, klik **Show more**.
2. Jendela **Party** terbuka dengan daftar lengkap anggota beserta label **Registered**, **Attended**, atau **Absent**.
3. Untuk mencari anggota, ketik minimal 3 huruf di kolom **Type minimum 3 characters to search ...**.
4. Gulir ke bawah; anggota berikutnya dimuat otomatis.

Kalau belum ada anggota, muncul **No adventurers have joined this party yet.**

> **Perlu kamu tahu:** Halaman ini hanya untuk melihat. Untuk bergabung atau keluar dari party, atau untuk berkomentar di Tavern Talk, buka halaman Event di [papan Events](../pengunjung/event.md#detail-event).
