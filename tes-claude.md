# Tes Claude

hallo

## Apa yang bisa Claude lakukan

Claude adalah asisten coding yang bekerja langsung di repo ini:

- **Menjelaskan kode**: fungsi, skrip, atau alur aplikasi.
- **Menulis & memperbaiki kode**: menambah fitur, memperbaiki bug, refactor.
- **Menjalankan perintah**: install dependensi, menjalankan aplikasi, tes, lint.
- **Git & GitHub**: commit, push, membuat pull request, membalas review, memantau CI.
- **Review**: mengecek bug dan keamanan pada perubahan kode.

## Cara memakai

### 1. Bahasa biasa (paling umum)

Cukup tulis permintaan dalam bahasa Indonesia atau Inggris, misalnya:

```text
jelaskan fungsi health() di src/app.py
perbaiki bug PORT di app.py
tambahkan unit test untuk endpoint /health
jalankan setup.sh dan cek hasilnya
buatkan pull request untuk perubahan ini
```

Tips: sebut nama file atau fungsi supaya lebih tepat.

### 2. Slash command

| Perintah            | Fungsi                                                |
|---------------------|-------------------------------------------------------|
| `/code-review`      | Review perubahan kode untuk mencari bug               |
| `/security-review`  | Review keamanan perubahan di branch ini               |
| `/simplify`         | Merapikan & menyederhanakan kode yang diubah          |
| `/init`             | Membuat `CLAUDE.md` berisi dokumentasi repo           |
| `/run`              | Menjalankan aplikasi untuk melihat hasilnya           |
| `/loop 5m <tugas>`  | Menjalankan tugas berulang tiap interval (mis. 5 menit)|
| `/help`             | Menampilkan bantuan                                   |

Contoh: `/code-review high` atau `/loop 10m cek status CI`.

### 3. File `CLAUDE.md`

Tulis aturan proyek (gaya kode, cara menjalankan tes, dll.) di file
`CLAUDE.md` di root repo. Claude akan membacanya otomatis di setiap sesi.
