# Kontribusi

Repo ini arsip latihan Git; perubahan kecil (dokumentasi, aksesibilitas HTML, CI) diterima, perubahan stack perlu keputusan pemilik dulu. Perilaku komunitas mengikuti [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md); laporan keamanan mengikuti [SECURITY.md](SECURITY.md).

1. Buat issue dengan bukti (file:baris, output, langkah reproduksi) — pakai template yang ada.
2. Ubah seperlunya di branch kerja, jalankan validasi `.woodpecker.yaml` secara lokal (perintah `grep`/`test` di dalamnya bisa dijalankan langsung di shell; pipeline Woodpecker belum terbukti jalan, jadi validasi manual ini yang berlaku).
3. Buka pull request ke branch `main` (branch `developer` historis, bukan target PR) dengan template PR yang ada; commit dengan pesan jelas dan sebut issue terkait.
4. Periksa versi image CI (`alpine:` di `.woodpecker.yaml`) berkala dan naikkan bila sudah tidak didukung.

Jangan commit secret/token apa pun.
