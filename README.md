# Praktikum KB - Pertemuan 8: Jaringan Syaraf Tiruan 3 (CNN)

Repositori ini berisi source code untuk percobaan Jaringan Syaraf Tiruan menggunakan Convolutional Neural Network (CNN) untuk mengklasifikasi gambar Rock, Paper, Scissors.

## Struktur Folder

Pastikan struktur folder pada saat menjalankan proyek ini adalah sebagai berikut:
```text
.
├── main.ipynb              # Notebook utama pelatihan model CNN
├── README.md               # Dokumentasi cara menjalankan proyek
└── rockpaperscissors/      # Folder dataset yang sudah diekstrak dan dibersihkan
    ├── paper/
    ├── rock/
    └── scissors/
```

## Prasyarat (Requirements)

Sebelum menjalankan script, pastikan telah menginstall library yang dibutuhkan:
```bash
pip install numpy pandas tensorflow
```

## Penjelasan Kode

1. **Import Library:** Mengimpor modul-modul penting seperti `tensorflow`, `numpy`, dan komponen pembentuk model Keras (`Sequential`, `Conv2D`, `MaxPooling2D`, `Dense`, `Flatten`).
2. **Pre-processing Data:** Menggunakan `ImageDataGenerator` untuk membaca gambar dari direktori, melakukan normalisasi piksel (rescale `1./255`), dan membagi dataset menjadi 80% data latih (training) dan 20% data validasi (validation).
3. **Arsitektur CNN:**
   - 3 lapisan **Conv2D** & **MaxPooling2D** untuk mengekstrak fitur spasial dari gambar.
   - **Flatten** untuk meratakan output dari layer konvolusi menjadi satu dimensi.
   - **Dense (Fully Connected Layer)** untuk tahap klasifikasi akhir, dengan output 3 neuron menggunakan fungsi aktivasi `softmax` (untuk klasifikasi multi-kelas: Rock, Paper, Scissors).
4. **Compile & Training:** Model dikompilasi menggunakan loss `categorical_crossentropy` dan optimizer `adam`. Kemudian model dilatih (`model.fit`) selama 10 epochs.
5. **Evaluasi & Prediksi:** Mengukur performa model dengan `model.evaluate` dan melakukan pengujian prediksi awal menggunakan `model.predict`.

## Cara Menjalankan

1. Buka Jupyter Notebook, Google Colab, atau VS Code (dengan ekstensi Jupyter).
2. Buka file `main.ipynb` tersebut.
3. Jalankan blok sel kode (cell) satu per satu dari atas ke bawah secara berurutan.
4. Tunggu hingga proses training (10 epochs) selesai. Output akan menampilkan progress bar beserta metrik akurasi (accuracy) dan loss dari proses training dan validation.

> **Tugas Praktikum:**
> Untuk keperluan unggah (upload) ke GitHub sesuai instruksi modul, jadikan folder ini sebuah repository (menggunakan git init) lalu beri nama repositori pada saat pembuatan di GitHub dengan format:
> `NIM-PraktikumKB-Pertemuan8` (ganti `NIM` dengan Nomor Induk Mahasiswa milikmu).
