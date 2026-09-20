# Blameless Postmortem - Insiden Kegagalan Deployment Manual

## Ringkasan Insiden
Dalam simulasi ini, aplikasi Flask "sentra-digital-batam" diserahkan dari Developer ke Operations dengan cara lama: berkas kode ditambah satu dokumen instruksi (HANDOVER.md). Operations bekerja di laptop yang berbeda dan hanya berpegang pada dokumen itu. Hasilnya, aplikasi baru berjalan setelah 20 menit dan 3 kali gagal, padahal di laptop Developer aplikasi yang sama berjalan normal.

Setelah serah-terima diganti dengan skrip otomatis (setup.sh), Operations di mesin yang berbeda dari mesin Developer menjalankan aplikasi dalam 3 menit tanpa perlu bertanya. Masih ada 1 kegagalan pada tahap ini, jadi skripnya masih bisa diperbaiki.

Kejadian ini disengaja untuk memperlihatkan "Wall of Confusion", yaitu keadaan ketika pengetahuan Developer tidak ikut sampai ke Operations.

## Kronologi (timeline)
Tanggal 21 September 2026 (WIB):
- Developer menyiapkan kode dan dokumen serah-terima (sekitar 2 menit, karena disalin dari modul), lalu mengirim paketnya ke Operations.
- Paket menunggu sekitar 3 menit sebelum mulai ditangani.
- 01:57 - Operations mulai menangani paket dan hanya berpegang pada HANDOVER.md.
- Operations gagal 3 kali sebelum aplikasi berjalan. Sekitar 17 menit habis untuk membaca pesan galat dan memperbaikinya.
- 02:17 - Aplikasi menjawab health check. Total waktu 20 menit.
- Developer dan Operations bertukar peran. Developer melengkapi berkas dependensi, membuat .gitignore, dan menulis setup.sh, lalu mengirim paketnya.
- 02:54 - Operations menjalankan ./setup.sh dan health check lulus. Total waktu 3 menit, dengan 1 kegagalan.

## Dampak (waktu terbuang, jumlah kegagalan)
- Waktu terbuang: 20 menit untuk satu kali serah-terima. Dari 23 menit kerja aktif seluruh alur, 17 menit dipakai untuk memperbaiki galat.
- Jumlah kegagalan: 3.
- Pertanyaan yang seharusnya diajukan ke Developer tetapi tidak bisa: 2.
- Flow Efficiency 85,2% (23 dari 27 menit). Angka ini terlihat bagus, tetapi kalau waktu perbaikan galat tidak dihitung sebagai kerja yang bernilai, tinggal 22,2% (6 dari 27 menit).
- Sesudah otomasi: waktu turun dari 20 menit menjadi 3 menit (hemat 17 menit), kegagalan dari 3 menjadi 1, pertanyaan tak terjawab dari 2 menjadi 0, dan langkah manual dari 4 menjadi 1.

## Akar Masalah pada SISTEM (bukan pada orang)
1. Serah-terima memakai dokumen bebas tanpa standar isi maupun daftar periksa. Hanya 60% isi dokumen yang bisa langsung dipakai.
2. Tidak ada pengujian di lingkungan bersih sebelum paket diserahkan. Kode berjalan sempurna di laptop Developer, tetapi masalah baru ketahuan setelah Operations mencobanya.
3. Dependensi tidak dikunci dan dikemas bersama kode secara otomatis. Tahap instalasi hanya 20% yang langsung berhasil, dan itu titik paling bermasalah.
4. Cara menjalankan aplikasi tersimpan di kepala orang dan di dokumen, bukan dalam bentuk yang bisa langsung dijalankan.
5. Bertanya saat serah-terima itu mahal: harus menunggu jawaban, konteks kerja terputus, dan bergantung pada orangnya sedang ada atau tidak.

Tidak satu pun dari ini adalah kesalahan seseorang. Kalau Developer dan Operations diganti orang lain, kejadian yang sama bisa terulang.

## Tindakan Perbaikan (action items) + penanggung jawab peran
| Tindakan | Penanggung jawab | Status |
|---|---|---|
| Mengunci dependensi (flask==3.0.3) dalam requirements.txt dan menyimpannya bersama kode di Git | Developer | Selesai |
| Mengganti dokumen manual dengan skrip setup.sh (cek prasyarat, virtual environment, instalasi, health check) | Developer | Selesai |
| Membuat .gitignore agar .venv dan berkas rahasia tidak ikut tersimpan | Developer | Selesai |
| Menelusuri dan memperbaiki penyebab 1 kegagalan yang masih terjadi setelah otomasi | Developer | Diusulkan |
| Menguji setup.sh di lingkungan bersih sebelum setiap serah-terima | Operations | Diusulkan |
| Menambahkan pemeriksaan otomatis pada pipeline CI/CD | Developer dan Operations | Diusulkan (materi minggu berikutnya) |

## Pelajaran yang Diambil
- Gagalnya serah-terima adalah masalah cara kerja, bukan masalah orang. Buktinya kode langsung jalan (100%), dan begitu serah-terima diganti dengan skrip, waktunya turun dari 20 menit menjadi 3 menit.
- Pengetahuan lebih aman ditulis sebagai skrip yang dijalankan daripada dokumen yang dibaca.
- Otomasi mengurangi masalah tetapi tidak menghilangkannya. Masih ada 1 kegagalan, jadi skrip juga perlu diuji dan diperbaiki terus.
- Ukur kondisi sebelum dan sesudah perbaikan, supaya klaim "lebih baik" punya bukti.
- Waktu 3 menit bisa berbeda di mesin lain, misalnya karena cache dan kecepatan internet.
