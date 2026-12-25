<div align="center">

# Noctelle

**Aplikasi pencatatan dan ringkasan tidur berbasis Flutter.**

<img src="https://skillicons.dev/icons?i=flutter,dart,sqlite" alt="Tech stack" />

</div>

Noctelle membantu pengguna memahami pola tidurnya: mencatat sesi tidur,
melihat skor dan progres target durasi, serta menerima pengingat waktu tidur.
Dibuat sebagai proyek mata kuliah Pemrograman Perangkat Lunak, dengan splash
screen animasi singkat sebelum membuka beranda.

## Fitur utama

- Ringkasan skor tidur dan progres target durasi yang dapat disesuaikan
- Catatan sesi tidur dengan riwayat dan filter berdasarkan skor
- Grafik mingguan pola tidur (`fl_chart`)
- Pengaturan waktu tidur dan preferensi pengingat
  (`flutter_local_notifications`)
- Penyimpanan lokal dengan SQLite (`sqflite`) dan preferensi
  (`shared_preferences`)
- State management dengan Provider

## Teknologi

| Kebutuhan | Paket |
| --- | --- |
| Framework | Flutter, Dart |
| State management | `provider` |
| Database lokal | `sqflite`, `path` |
| Grafik | `fl_chart` |
| Notifikasi | `flutter_local_notifications` |
| Sensor & layar | `sensors_plus`, `wakelock_plus` |
| Format tanggal | `intl` |

## Menjalankan

```bash
git clone https://github.com/rikihardiantoTI/Project-Pemrograman-Perangkat-Lunak-Noctelle.git
cd Project-Pemrograman-Perangkat-Lunak-Noctelle
flutter pub get

# versi web di Chrome
flutter run -d chrome

# emulator / perangkat Android
flutter devices
flutter run
```

## Pengujian

```bash
flutter test
```

## Struktur proyek

```text
lib/
├── main.dart   # Entry point aplikasi
├── data/       # Akses data (SQLite, preferensi)
└── models/     # Model data sesi tidur
```
