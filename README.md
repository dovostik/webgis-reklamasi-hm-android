# Reklamasi HM – aplikasi Android

Pembungkus Android (Trusted Web Activity) untuk aplikasi web Reklamasi & Nursery PT Hamparan Mulya.
Isi aplikasi selalu mengikuti versi web terbaru, jadi APK tidak perlu dipasang ulang setiap ada pembaruan fitur.
Bisa dipakai tanpa sinyal setelah dibuka sekali saat online; catatan terkirim otomatis saat ada internet.

## Membuat APK
APK dibuat otomatis oleh GitHub Actions setiap ada perubahan di `main` (atau jalankan manual: Actions → Build APK → Run workflow)
dan diterbitkan di halaman **Releases**.

Butuh dua *repository secret* (Settings → Secrets and variables → Actions):
- `HM_KEYSTORE_B64` – isi file kunci tanda tangan (base64)
- `HM_KEY_PASS` – kata sandi kunci

Simpan file kunci (.jks) dan kata sandinya baik-baik. Kunci yang sama wajib dipakai untuk setiap versi; kalau hilang,
aplikasi di HP harus dihapus dulu sebelum memasang APK dengan kunci baru.

## Layar penuh tanpa bilah alamat (opsional)
`docs/assetlinks.json` sudah diterbitkan di `https://reklamasi-hm.pages.dev/.well-known/assetlinks.json` (dari repo aplikasi web).
