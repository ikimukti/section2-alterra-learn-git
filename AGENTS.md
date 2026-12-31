# AGENTS.md

Repo latihan Git (2022): satu halaman HTML statis `index.html`, tanpa build, tanpa dependensi, tanpa test framework. Branch kanonis `main`; branch `developer` historis hasil latihan.

- Jangan menambah framework/stack baru tanpa keputusan pemilik; ini arsip latihan.
- Validasi: perintah di `.woodpecker.yaml` (cek file, meta/struktur HTML, dan denylist nama file secret). Pipeline Woodpecker belum terbukti jalan, jadi jalankan perintah itu manual secara lokal. Buka `index.html` di browser untuk cek visual.
- Jangan commit secret/token/kredensial; `.gitignore` menutup `.env*`, `*.pem`, `*.key`, `*.p12`/`*.pfx`, kunci SSH, `.npmrc`, `credentials.json`.
- Lisensi GPL-3.0 yang sudah ada tidak diganti tanpa keputusan pemilik.
- Issue wajib bukti: path file + nomor baris, output perintah, atau hash commit.
