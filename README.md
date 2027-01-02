# section2-alterra-learn-git

Latihan dasar manajemen versi dan branch dengan Git (konteks kelas Alterra Academy — Flutter disebut di halaman sebagai konteks kelas, bukan stack repo ini; isi repo hanya HTML statis).

## Status

Repo latihan tahun 2022, bukan aplikasi aktif. Isi halaman adalah catatan hasil eksperimen branch/merge.

## Branch

| Branch | Isi | Status |
| --- | --- | --- |
| `main` | Hasil akhir latihan, branch kanonis dan target PR | Aktif sebagai arsip |
| `developer` | Branch eksperimen latihan 2022, sudah di-merge ke `main` lewat PR #1 | Historis, jangan dikembangkan lagi |

## Isi

- `index.html` — halaman statis hasil latihan branch.
- `.woodpecker.yaml` — validasi dasar HTML untuk CI Woodpecker ci.dijoki.in (pipeline belum terbukti jalan; sampai terbukti, jalankan perintah validasinya secara manual).
- `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md`, `.github/CODEOWNERS` — tata kelola kontribusi, issue, dan keamanan.

## Cara menjalankan

Buka `index.html` langsung di browser, atau server statis lokal (hanya bind ke localhost):

```sh
python3 -m http.server 8000 --bind 127.0.0.1
# lalu buka http://localhost:8000
```

## Lisensi

GPL-3.0, lihat [LICENSE](LICENSE).

## Status arsip

Status interim: repo latihan 2022 yang dipertahankan publik sebagai
arsip belajar (`main` kanonis, `developer` historis). Wiki dan Projects
GitHub dimatikan pada gelombang audit 2027-01-02 karena tidak
terdokumentasi/tidak dipakai; menghidupkannya lagi atau mengarsipkan
repo di GitHub adalah keputusan pemilik (issue #8/#17).
