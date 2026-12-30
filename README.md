# Saku Dinas — Auto-Update Channel

Repositori ini hanya menyimpan manifest pembaruan (`version.json`) dan paket rilis kode (`PATCH-*.zip`) di GitHub Releases untuk fitur **Auto-Update Online** aplikasi portabel **Saku Dinas**.

- Tidak ada database, pengaturan kop, surat, maupun lampiran pengguna yang disimpan di sini.
- Seluruh data kerja pengguna tetap tersimpan 100% lokal di folder `data/` pada perangkat masing-masing.

## Cara Rilis Versi Baru (Admin)
1. Naikkan `APP_VERSION` di `saku_dinas_module.py`.
2. Jalankan `build_release.py --mode patch --notes "..." --patch-url "https://github.com/cecemeri48-beep/saku-dinas-updates/releases/download/vX.Y.Z/PATCH-Saku-Dinas_vX.Y.Z_YYYY-MM-DD.zip"`.
3. Upload file `PATCH-*.zip` ke **GitHub Releases** dengan tag `vX.Y.Z`.
4. Perbarui `version.json` di branch `main` dengan `version.json` terbaru yang dihasilkan `build_release.py`.
