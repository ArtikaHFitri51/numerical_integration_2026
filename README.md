# Aplikasi Integrasi Numerik 

## 1. Deskripsi

Aplikasi ini dibuat untuk menghitung pendekatan nilai integral tentu menggunakan beberapa metode integrasi numerik. Aplikasi dikembangkan menggunakan Python dan Streamlit.

## 2. Metode Integrasi Numerik 

Aplikasi ini direncanakan menggunakan lima metode:

** 1. Rectangle Rule (Metode Segiempat)

** 2. Trapezoidal Rule (Metode Trapesium)

** 3. Midpoint Rule (Metode Titik Tengah)

** 4. Simpson 1/3

** 5. Simpson 3/8

## 3. Mode Input

Aplikasi menyediakan dua pilihan mode input:

** 1. Fungsi Matematika: pengguna memasukkan persamaan fungsi secara langsung.

** 2. Data Tabel: pengguna memasukkan pasangan nilai x dan f(x).

## 4. Teknologi yang Digunakan

** 1. Python

** 2. Streamlit

** 3. GitHub

** 4. Streamlit Community Cloud

## 5. Pengembangan Aplikasi

Aplikasi akan dikembangkan secara bertahap, mulai dari penyusunan rumus dan algoritma, implementasi kode Python, pembuatan antarmuka, hingga pengujian dan deployment.


## 6. Rancangan Metode Integrasi Numerik

### 6.1 Metode Pias

Metode Pias merupakan salah satu pendekatan untuk memperkirakan nilai integral tentu dengan membagi daerah integrasi menjadi beberapa bagian atau pias.

Dalam aplikasi ini, metode Pias yang akan digunakan meliputi:

**1. Rectangle Rule (Metode Segiempat)**

Metode ini memperkirakan luas daerah di bawah kurva menggunakan bentuk segiempat.

Untuk satu pias, pendekatannya dapat menggunakan titik ujung kiri atau kanan:

I ≈ h × f(x₀)

atau

I ≈ h × f(x₁)

Untuk aturan gabungan, rumus yang digunakan dalam materi adalah:

I ≈ (h/2) [f₀ + 2Σfᵢ + fₙ]

**2. Trapezoidal Rule (Metode Trapesium)**

Metode ini memperkirakan luas daerah di bawah kurva dengan membentuk trapesium pada setiap pias.

Rumus trapesium gabungan:

I ≈ (h/2) [f₀ + 2Σfᵢ + fₙ]

**3. Midpoint Rule (Metode Titik Tengah)**

Metode ini memperkirakan nilai integral dengan menggunakan nilai fungsi pada titik tengah setiap pias.

Rumus yang digunakan:

I ≈ h Σ f(xᵢ₊₁/₂)

Keterangan:

- I = pendekatan nilai integral.
- a = batas bawah integrasi.
- b = batas atas integrasi.
- n = jumlah pias.
- h = lebar setiap pias, dengan h = (b-a)/n.
- fᵢ = nilai fungsi pada titik ke-i.
- xᵢ₊₁/₂ = titik tengah setiap pias.
