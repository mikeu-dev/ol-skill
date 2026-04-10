# OpenLayers AI Skill

Ruang kerja (workspace) ini berisi alur kerja (workflow) agen AI yang ditujukan secara ketat untuk membangun dan merawat pengembangan fitur berbasis OpenLayers di dalam proyek apa pun. Skill ini menegakkan praktik terbaik (best practices) industri seperti konsep modular imports, penggunaan transfer transformasi sistem proyeksi yang akurat antara `EPSG:3857` (default) dan koordinat letak geografis `EPSG:4326` pengguna, sistem optimalisasi perenderan performa untuk caching *vector style element*, serta metode penanganan lifecycle (*framework-agnostic lifecycle handling*).

## Penggunaan

Saat menginstruksikan AI (melalui prompt chat) untuk menjalankan fungsi program yang berkaitan erat dengan pemetaan interaktif, pastikan file/konteks di dalam workspace folder ini (atau skill ini) bisa diakses aktif oleh spesifikasi AI agar secara pakem menugaskan agen mengikuti aturan kerja praktik modern *OpenLayers library*.

### Contoh Perintah (Prompt)
- "Menggunakan skill OpenLayers, tambahkan lapisan layer poligon peta benua dunia dari dataset GeoJSON ke layar pengguna kemudian warnai dengan corak rona biru."
- "Tolong buatkan satu file *.svelte khusus yang membungkus komponen antarmuka peta OpenLayers. Tambahkan juga kontrol interaksi menggambar bentuk (Draw Interaction)."
