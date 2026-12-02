# Whazapp

Whazapp adalah aplikasi desktop untuk WhatsApp Web di Linux dan Windows. Satu jendela, sampai tiga akun WhatsApp, dan notifikasi desktop.

Repo ini hanya berisi file rilis.

**Rilis 0.1.8 sedang disiapkan.** File 0.1.8 belum bisa diunduh. Sampai rilis itu terbit, unduh versi yang sudah ada di [halaman rilis terbaru](https://github.com/azislamayuda/zWhazapp/releases/latest).

## Unduh

Buka [rilis terbaru](https://github.com/azislamayuda/zWhazapp/releases/latest) dan pilih file untuk sistem Anda:

| Sistem | File |
|---|---|
| Linux (x86_64) | `Whazapp_<versi>_amd64.AppImage` |
| Windows 10/11 (x64) | `Whazapp_<versi>_x64-setup.exe` |
| Checksum | `SHA256SUMS` |

**Linux:** jadikan AppImage bisa dijalankan, lalu buka. Ganti `<versi>` dengan nomor versi file yang Anda unduh.

```sh
chmod +x Whazapp_<versi>_amd64.AppImage
./Whazapp_<versi>_amd64.AppImage
```

**Windows:** jalankan `Whazapp_<versi>_x64-setup.exe` dan ikuti installer.

Setelah aplikasi terbuka, pindai kode QR dengan WhatsApp di ponsel, sama seperti WhatsApp Web.

## Verifikasi file

Simpan `SHA256SUMS` di folder yang sama dengan file yang diunduh, lalu jalankan:

```sh
sha256sum -c SHA256SUMS
```

Setiap file yang cocok ditandai `OK`. Kalau Anda hanya mengunduh satu installer, tambahkan `--ignore-missing`. Jangan pakai file yang hasilnya `FAILED`; unduh ulang.

## Fitur utama

Baru di 0.1.8:

- Tooltip tombol akun di toolbar menunjukkan apakah akun aktif atau sedang tidur, ditambah jumlah pesan belum dibaca (Linux).
- Whazapp membuka lagi akun yang terakhir dipakai. Kalau slot akun itu belum pernah ditautkan, aplikasi mulai dari halaman Home.
- Settings punya bagian Updates di urutan paling bawah, setelah About. Di sana ada tombol Check for updates (sama seperti tombol di footer) dan changelog.
- Teks di Settings lebih gelap dan lebih mudah dibaca. Di AppImage Linux, teks panel kanan Settings kini sama tajamnya dengan teks di kotak hijau.

Fitur lain:

- Sampai tiga akun WhatsApp terpisah: Whaz 1, Whaz 2, dan Whaz 3.
- Akun yang tidak Anda buka selama 5 menit tidur untuk menghemat memori, lalu dimuat lagi saat dibuka. Akun yang sedang dalam panggilan atau memakai kamera atau mikrofon tidak pernah tidur (Linux).
- Kalau satu akun crash atau tidak merespons, Whazapp memuat ulang akun itu saja. Pemulihan menunggu panggilan selesai, dan berhenti setelah 3 kali dalam 5 menit dengan pesan penjelasan (Linux).
- Panggilan suara dan video di AppImage Linux.
- Zoom per akun: Ctrl+Plus dan Ctrl+Minus memperbesar atau memperkecil akun yang sedang dibuka, dari 50% sampai 200%. Ctrl+0 kembali ke 100%. Setiap akun menyimpan zoom-nya sendiri (Linux).
- Tombol senyap di toolbar menghentikan semua pop-up notifikasi sampai dinyalakan lagi. Badge jumlah pesan belum dibaca tetap diperbarui, dan pilihan ini tetap berlaku setelah aplikasi dibuka ulang (Linux).
- Tombol blur di halaman chat untuk menyamarkan isi pesan, daftar chat, gambar dan media, atau layar penuh. Pilihan disimpan per akun (Linux).
- Kunci chat dengan kata sandi pilihan Anda. Layar kunci hanya punya tombol "Unlock chats"; buka kunci untuk melanjutkan.
- Shortcut keyboard: Ctrl+1/2/3 untuk pindah akun, Ctrl+, untuk Settings, Ctrl+R atau F5 untuk memuat ulang, Ctrl+B untuk blur layar penuh, Ctrl+L untuk mengunci chat, Ctrl+Plus/Ctrl+Minus/Ctrl+0 untuk zoom, Ctrl+Q untuk keluar (Linux). Daftarnya ada di Settings.
- Cek update otomatis paling sering sekali per 24 jam, atau cek sendiri lewat tombol di footer atau Settings > Updates. Installer diperiksa dengan `SHA256SUMS` sebelum disimpan ke folder Unduhan.

## Catatan

- Akun yang sedang tidur tidak menerima notifikasi pesan baru sampai akun itu dibuka lagi.
- Di Windows, installer belum ditandatangani, jadi Windows SmartScreen bisa menampilkan peringatan. Pilih "More info", lalu "Run anyway".
- Whazapp adalah aplikasi komunitas dan tidak berafiliasi dengan WhatsApp LLC atau Meta. WhatsApp adalah merek dagang milik pemiliknya.

## Lisensi

[MIT](LICENSE)
