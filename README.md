# 📍📸 Check-in App — Native Power App Mission

Aplikasi mobile berbasis React Native (Expo) yang dirancang untuk melakukan pencatatan kehadiran atau check-in mandiri secara lokal. Aplikasi ini memanfaatkan integrasi fitur native perangkat keras seperti Kamera, Galeri, dan GPS (Global Positioning System) secara aman dengan penanganan sistem perizinan (*permission flow*) yang interaktif dan ramah pengguna.

---

## 🚀 Fitur Utama & Pembagian Level

### [LEVEL 1] Core Features
* **Akses Kamera & GPS:** Alur perizinan yang aman (Meminta izin ➡️ Cek status `granted` ➡️ Akses Fitur).
* **Penanganan Izin Komprehensif:** Jika izin ditolak, sistem menampilkan dialog edukatif yang ramah tanpa membuat aplikasi *crash*.
* **Manajemen Foto:** Mengambil URI foto dari kamera dan menampilkannya pada komponen pratinjau `<Image>`.
* **Pelacakan Koordinat:** Mengambil koordinat garis lintang (*latitude*) dan garis bujur (*longitude*) secara akurat.

### [LEVEL 2] Advanced Features (Tandai Khusus)
* **⭐️ Kamera + Galeri:** Memberikan kebebasan kepada pengguna untuk memilih sumber foto via dialog interaktif.
* **⭐️ Sinkronisasi Foto & Lokasi:** Mengunci koordinat GPS tepat saat foto check-in diambil dalam satu entri terpadu.
* **⭐️ Persistensi Data (AsyncStorage):** Riwayat check-in tersimpan aman di memori lokal ponsel dan otomatis dimuat ulang saat aplikasi dibuka kembali.
* **⭐️ Integrasi Google Maps (Linking):** Tombol pintas untuk membuka titik koordinat check-in langsung di aplikasi Google Maps.
* **⭐️ Akses Pengaturan HP (App Settings):** Menyediakan tombol navigasi langsung ke menu Pengaturan HP jika pengguna tidak sengaja menolak izin secara permanen.

### [LEVEL 3] Bonus Features
* **Reverse Geocoding:** Mengubah koordinat mentah menjadi nama jalan dan wilayah yang dapat dibaca manusia.
* **Priming Screen:** Layar edukasi awal sebelum sistem menampilkan pop-up izin bawaan OS untuk meningkatkan rasio persetujuan izin.
* **Informasi Cuaca Aktual:** Integrasi dengan Open-Meteo API secara *real-time* berdasarkan titik koordinat pengguna.
* **Manajemen Pratinjau:** Fitur hapus atau reset draf foto kembali ke gambar *placeholder*.

---

## 📸 Dokumentasi Antarmuka (Screenshots)

Berikut adalah visualisasi antarmuka aplikasi saat dijalankan di simulator:
<img width="717" height="1600" alt="chek3" src="https://github.com/user-attachments/assets/1de0677e-421b-4f8d-9c86-3346a3a41a21" />
<img width="717" height="1600" alt="chek1" src="https://github.com/user-attachments/assets/eb71e025-041d-4133-99c7-b5c73364158a" />
<img width="717" height="1600" alt="chek4" src="https://github.com/user-attachments/assets/73fb5de1-bca5-4a50-b407-2e0861fb483e" />

---

## 🛠 Tech Stack (Spesifikasi Teknologi)

Aplikasi dikembangkan menggunakan ekosistem teknologi modern berikut:
* **Framework Utama:** React Native (Expo SDK 50)
* **Bahasa Pemrograman:** JavaScript (ES6+)
* **Manajemen Kamera & Galeri:** `expo-image-picker`
* **Geolokasi & Alamat:** `expo-location`
* **Penyimpanan Lokal:** `@react-native-async-storage/async-storage`
* **Komunikasi Data Cuaca:** Fetch API (Open-Meteo REST API)

---

## 🚀 Cara Menjalankan Proyek

### Melalui Expo Snack (Paling Instan)
Anda dapat mencoba aplikasi ini secara langsung di browser tanpa perlu melakukan instalasi di komputer lokal melalui tautan berikut:

🔗 **[Coba Aplikasi di Expo Snack](https://snack.expo.dev/@meisyananda/mission-13?platform=web)** *(Catatan: Ganti URL ini dengan tautan Expo Snack spesifik milikmu)*

> **Tips di Expo Snack:** Pastikan tab dependensi di file `package.json` menggunakan
