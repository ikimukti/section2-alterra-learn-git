# Kontribusi

Repo ini arsip latihan Git; perubahan kecil (dokumentasi, aksesibilitas HTML, CI) diterima, perubahan stack perlu keputusan pemilik dulu.

1. Buat issue dengan bukti (file:baris, output, langkah reproduksi) — pakai template yang ada.
2. Ubah seperlunya, jalankan validasi `.woodpecker.yaml` secara lokal (perintah `grep`/`test` di dalamnya bisa dijalankan langsung di shell).
3. Commit dengan pesan jelas; sebut issue terkait.
4. Periksa versi image CI (`alpine:` di `.woodpecker.yaml`) berkala dan naikkan bila sudah tidak didukung.

Jangan commit secret/token apa pun.
