# Sentra Digital Batam — Layanan Contoh DevOps

Artefak praktikum mata kuliah **DevOps (RKS305)** — Program Studi Rekayasa Keamanan Siber, Politeknik Negeri Batam.

Repository ini berisi layanan web sederhana milik perusahaan fiktif **PT Sentra Digital Batam** beserta skrip otomasi yang dibangun bertahap setiap minggu praktikum: dari deployment manual, menjadi skrip otomatis, lalu skrip modular yang berlogging dan dikelola dengan Git secara tertata.

---

## Daftar Isi

1. [Identitas](#identitas)
2. [Struktur Repository](#struktur-repository)
3. [Prasyarat](#prasyarat)
4. [Cara Menjalankan](#cara-menjalankan)
5. [Skrip yang Tersedia](#skrip-yang-tersedia)
6. [Kontrak Exit Code](#kontrak-exit-code)
7. [Endpoint Aplikasi](#endpoint-aplikasi)
8. [Progres Praktikum](#progres-praktikum)
9. [Konvensi Commit](#konvensi-commit)
10. [Catatan Keamanan](#catatan-keamanan)
11. [Rilis](#rilis)

---

## Identitas

| Keterangan     | Isi                              |
|----------------|----------------------------------|
| Nama           | Tubagus Kafka                    |
| NIM            | `<isi NIM>`                      |
| Kelas          | RKS 3A Malam                     |
| Mata Kuliah    | DevOps (RKS305)                  |
| Dosen Pengampu | Antoni Haikal                    |

---

## Struktur Repository

```
app-sentra/
├── src/
│   └── app.py              # Aplikasi Flask (endpoint / dan /health)
├── lib/
│   └── common.sh           # Pustaka bersama: logging, validasi, fungsi umum
├── setup.sh                # Otomasi penyiapan venv, dependensi, dan smoke test
├── sysreport.sh            # Laporan kesehatan sistem (disk, memori, proses)
├── buat-log.sh             # Pembangkit log akses tiruan untuk latihan analisis
├── requirements.txt        # Dependensi Python dengan versi terkunci
├── HANDOVER.md             # Dokumen serah-terima manual (artefak simulasi Minggu 1)
├── POSTMORTEM.md           # Blameless postmortem atas kegagalan deployment manual
├── .gitignore              # Daftar berkas yang tidak boleh masuk repository
└── README.md               # Dokumen ini
```

> Sesuaikan pohon di atas bila nama atau letak berkas di repository Anda berbeda.

---

## Prasyarat

| Kebutuhan    | Versi minimum | Cek dengan             |
|--------------|---------------|------------------------|
| Linux / WSL2 | Ubuntu 22.04  | `cat /etc/os-release`  |
| Bash         | 5.x           | `bash --version`       |
| Python       | 3.10          | `python3 --version`    |
| Git          | 2.34          | `git --version`        |
| curl         | —             | `curl --version`       |
| shellcheck   | 0.8           | `shellcheck --version` |

Pemasangan cepat di Ubuntu/WSL2:

```bash
sudo apt update
sudo apt install -y git python3 python3-pip python3-venv curl shellcheck
```

---

## Cara Menjalankan

```bash
# 1. Clone melalui SSH
git clone git@github.com:<username>/praktikum-devops-m01.git
cd praktikum-devops-m01

# 2. Jalankan otomasi penyiapan
./setup.sh
```

Bila berhasil, terminal menampilkan pesan `SUKSES` dan aplikasi melayani di `http://127.0.0.1:5000`. Tekan **Ctrl + C** untuk menghentikannya.

Uji manual dari terminal lain:

```bash
curl -s http://127.0.0.1:5000/
curl -s http://127.0.0.1:5000/health
```

---

## Skrip yang Tersedia

| Berkas          | Fungsi                                                                 | Contoh pemakaian         |
|-----------------|------------------------------------------------------------------------|--------------------------|
| `setup.sh`      | Menyiapkan venv, memasang dependensi, menjalankan aplikasi & smoke test | `./setup.sh`             |
| `lib/common.sh` | Fungsi logging (`INFO`/`WARN`/`ERROR` + stempel waktu) dan validasi     | di-`source` oleh skrip lain |
| `sysreport.sh`  | Laporan kesehatan sistem; memberi tanda bila disk melewati ambang      | `./sysreport.sh -t 80`   |
| `buat-log.sh`   | Membangkitkan log akses acak untuk latihan `grep`/`awk`/`sort`/`uniq`   | `./buat-log.sh`          |

Seluruh skrip memakai *strict mode* `set -euo pipefail` dan lolos analisis statis:

```bash
shellcheck setup.sh sysreport.sh buat-log.sh lib/common.sh
```

---

## Kontrak Exit Code

| Kode | Arti                                                        |
|------|-------------------------------------------------------------|
| `0`  | Berhasil / sistem sehat                                     |
| `1`  | Galat penggunaan (opsi salah, argumen tidak valid, prasyarat tidak terpenuhi) |
| `2`  | Kondisi khusus — pada `sysreport.sh`: pemakaian disk melewati ambang |

Kode ini menjadi dasar keputusan lulus/gagal pada pipeline CI/CD di minggu-minggu berikutnya.

---

## Endpoint Aplikasi

| Method | Path      | Respons                                                   |
|--------|-----------|-----------------------------------------------------------|
| GET    | `/`       | JSON berisi `service`, `status`, `build`, dan `time`      |
| GET    | `/health` | `{"status": "ok"}` dengan HTTP 200                         |

Aplikasi sengaja di-*bind* ke `127.0.0.1`, bukan `0.0.0.0`, agar tidak terekspos ke jaringan lab bersama. Nilai `build` dapat diatur lewat variabel lingkungan `BUILD_ID`.

---

## Progres Praktikum

| Minggu | Job Sheet | Topik                                         | Hasil Utama                                        | Status |
|--------|-----------|-----------------------------------------------|----------------------------------------------------|--------|
| 1      | JS-DVO-01 | Introduction to DevOps                        | `setup.sh`, Value Stream Map, `POSTMORTEM.md`       | ✅     |
| 2      | JS-DVO-02 | Linux Foundation for DevOps                   | `lib/common.sh`, `sysreport.sh`, refaktor `setup.sh`| ✅     |
| 3      | JS-DVO-03 | Version Control (Basic) — Git                 | Autentikasi SSH, `.gitignore`, README, tag `v1.0.0` | 🔄     |
| 4      | JS-DVO-04 | Collaborative Development — Branching & PR    | Repository kelompok `sentra-kolaborasi`            | ⏳     |
| 5      | —         | Introduction to Containerization (Docker)     | —                                                  | ⏳     |

Keterangan: ✅ selesai · 🔄 sedang dikerjakan · ⏳ belum dimulai

---

## Konvensi Commit

Repository ini mengikuti [Conventional Commits](https://www.conventionalcommits.org/). Satu commit = satu perubahan logis (commit atomik).

| Awalan     | Dipakai untuk               | Contoh                                             |
|------------|-----------------------------|----------------------------------------------------|
| `feat`     | Fitur baru                  | `feat: tambahkan laporan kesehatan sistem`         |
| `fix`      | Perbaikan bug               | `fix: cegah galat saat port 5000 terpakai`         |
| `docs`     | Dokumentasi                 | `docs: tambahkan panduan penggunaan dan daftar skrip` |
| `refactor` | Ubah struktur tanpa ubah perilaku | `refactor: pisahkan fungsi logging ke lib/`  |
| `test`     | Pengujian                   | `test: tambahkan smoke test endpoint health`       |
| `chore`    | Pemeliharaan                | `chore: lengkapi daftar berkas yang diabaikan`     |

Sebelum setiap commit:

```bash
git status --short
git diff --staged      # tinjau isi yang akan di-commit
```

---

## Catatan Keamanan

- **Tidak ada kredensial di repository.** Token, password, kunci privat, dan berkas `.env` diblokir oleh `.gitignore`. Kredensial yang terlanjur ter-commit dianggap bocor: rotasi dulu, baru bersihkan riwayat.
- **Autentikasi memakai SSH (Ed25519)**, bukan Personal Access Token. Kunci privat berizin `600` dan tidak pernah meninggalkan mesin.
- **Izin berkas:** skrip memakai `chmod +x` (755). `chmod 777` tidak pernah digunakan.
- **Tidak ada `git push --force` pada branch bersama.** Pembatalan perubahan yang sudah di-push memakai `git revert`.
- Repository berstatus **private**; dosen ditambahkan sebagai collaborator.

Pemeriksaan cepat riwayat dari kemungkinan kredensial:

```bash
git log -p --all | grep -nEi '(ghp_|AKIA|BEGIN .*PRIVATE KEY|password *=)' | head
```

---

## Rilis

| Tag      | Keterangan                                                      |
|----------|-----------------------------------------------------------------|
| `v1.0.0` | Rilis pertama: deployment otomatis dan laporan sistem (Minggu 3) |

```bash
git tag -n          # daftar tag beserta pesannya
git show v1.0.0     # detail rilis
```

---

<sub>Politeknik Negeri Batam · Jurusan Teknik Informatika · DevOps RKS305 · 2026/2027</sub>
