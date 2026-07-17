# 🍔 FoodVision AI
**Developed by Wahyu Setiawan**

Selamat datang di repositori **FoodVision AI**! Aplikasi mobile cerdas ini dikembangkan menggunakan Flutter dan memanfaatkan kekuatan *Machine Learning* (TensorFlow Lite) untuk mengenali berbagai jenis makanan hanya dari sebuah gambar.

Tidak berhenti pada deteksi makanan, aplikasi ini semakin canggih dengan dukungan **Google Gemini AI** untuk memprediksi nilai gizi, serta terhubung dengan **MealDB API** untuk merekomendasikan resep masakan yang lezat dan sesuai dengan makanan yang terdeteksi.

---

## ✨ Sorotan Fitur

- **Deteksi Cerdas (TFLite)**: Mengklasifikasikan gambar makanan secara luring (offline) menggunakan model ML lokal. Proses berjalan sangat mulus berkat penggunaan *background isolate*.
- **Pilihan Gambar Fleksibel**: Ambil foto secara langsung melalui kamera atau pilih gambar dari galeri peranti Anda.
- **Pemotongan Gambar Presisi (Crop)**: Atur dan potong bagian gambar spesifik yang ingin dianalisis untuk meningkatkan akurasi.
- **Validasi Akurasi**: Sistem secara cerdas akan menolak atau memperingatkan pengguna jika tingkat keyakinan (*confidence score*) berada di bawah angka 60%.
- **Top 5 Prediksi**: Tidak hanya satu, aplikasi ini akan menampilkan hingga 5 kemungkinan prediksi teratas.
- **Resep Otomatis (MealDB API)**: Temukan bahan-bahan yang dibutuhkan beserta instruksi langkah demi langkah memasak berdasarkan makanan hasil deteksi.
- **Estimasi Gizi (Gemini AI)**: Ketahui rincian prakiraan nutrisi seperti protein, kalori, karbohidrat, dan lemak secara instan.

---

## 🏗️ Struktur Direktori & Arsitektur Kode

Kode dalam proyek ini disusun dengan rapi memisahkan antara logika aplikasi (*business logic*) dan antarmuka (*UI*) agar mudah dikelola, berskala besar, dan siap diproduksi:
- `lib/core/`: Menyimpan konfigurasi global seperti tema, palet warna, sistem *error handling*, dan ukuran tata letak.
- `lib/models/`: Berisi cetak biru (representasi) dari data yang mengalir di dalam aplikasi.
- `lib/pages/` & `lib/widgets/`: Komponen antarmuka yang modular (*Presentation Layer*).
- `lib/providers/`: Sentral manajemen *state* secara reaktif menggunakan `Provider`.
- `lib/repository/` & `lib/services/`: Lapisan pengolah data dan jembatan interaksi dengan API pihak ketiga maupun model TFLite.

---

## 🚀 Panduan Menjalankan Proyek

Sebelum mulai, pastikan Anda telah memasang Flutter SDK dan memiliki kunci API (API Key) dari Google AI Studio.

1. **Unduh Repositori**:
   ```bash
   git clone https://github.com/WaySTN/FoodVisionAI.git
   cd foodvision-ai
   ```

2. **Pasang Dependensi**:
   ```bash
   flutter pub get
   ```

3. **Jalankan Aplikasi dengan Aman**:
   Untuk memastikan keamanan API Key, kami menyuntikkannya langsung melalui perintah *run*. Masukkan kredensial Gemini Anda pada `YOUR_API_KEY`:
   ```bash
   flutter run --dart-define=GEMINI_API_KEY=YOUR_API_KEY
   ```

---

*© 2024 Wahyu Setiawan. All rights reserved. Dikembangkan untuk Submission Dicoding.*
