# NIM-PraktikumKB-Pertemuan9

Repositori ini dibuat untuk memenuhi tugas **Praktikum Kecerdasan Buatan (KB) - Pertemuan 9**. Repositori ini berisi implementasi **Algoritma Genetika (Genetic Algorithm)** untuk menyelesaikan **Knapsack Problem** menggunakan bahasa pemrograman Python.

---

## 📌 Anggota & Identitas
- **NIM**: H1D024085
- **Praktikum**: Kecerdasan Buatan (KB)
- **Pertemuan**: 9 (Algoritma Genetika)
- **Shift**: A

---

## 📂 Struktur Proyek
Proyek ini diorganisasi ke dalam folder `Algoritma Genetika` yang berisi modul-modul modular sebagai berikut:

```text
Algoritma Genetika/
├── InisiasiPopulasi.py    # Tahap 1: Inisiasi Populasi awal secara acak
├── EvaluasiFitness.py     # Tahap 2: Evaluasi nilai fitness setiap kromosom
├── selection.py           # Tahap 3: Metode Seleksi (Roulette Wheel & Tournament)
├── crossover.py           # Tahap 4: Proses Crossover (One-point, Two-point, & Uniform)
├── mutation.py            # Tahap 5: Proses Mutasi (Swap, Inversion, & Uniform)
└── main.py                # Tahap 6 & Utama: Loop Generasi, Evaluasi, Plotting & Hasil Akhir
```

---

## 🛠️ Alat dan Bahan
Untuk menjalankan kode dalam proyek ini, pastikan Anda memiliki:
1. **Python 3.x** terinstal pada sistem Anda.
2. Library **matplotlib** dan **numpy** untuk visualisasi grafik.
   Jika belum terinstal, jalankan perintah berikut:
   ```bash
   pip install matplotlib numpy
   ```

---

## 🚀 Cara Menjalankan Program
Untuk melihat jalannya seluruh alur Algoritma Genetika hingga menghasilkan kombinasi barang terbaik dan menampilkan grafiknya, jalankan file `main.py`:

```bash
python "Algoritma Genetika/main.py"
```

---

## 📊 Hasil Percobaan & Analisis
Program ini akan mengeluarkan output terminal yang menampilkan barang-barang terbaik yang terpilih beserta total nilai (fitness) dan total bobotnya, serta grafik perkembangan nilai fitness di setiap generasi.

### Contoh Output Terminal:
```text
Nilai Fitness Terbaik: 329
Total Bobot: 50
Barang Terpilih:
- Barang2
- Barang5
- Barang6
- Barang8
```

### Grafik Perkembangan Fitness:
Grafik visualisasi terdiri dari 3 plot:
1. **Warna Kuning**: Menunjukkan nilai fitness terendah (Worst Fitness).
2. **Warna Red**: Menunjukkan rata-rata fitness (Average Fitness).
3. **Warna Biru**: Menunjukkan nilai fitness tertinggi (Best Fitness).
4. **Titik Abu-abu**: Menunjukkan persebaran nilai fitness individu lainnya.
