# Aplikasi Integrasi Numerik 

## 1. Deskripsi

Aplikasi ini dibuat untuk menghitung pendekatan nilai integral tentu menggunakan beberapa metode integrasi numerik. Aplikasi dikembangkan menggunakan Python dan Streamlit.

## 2. Metode Integrasi Numerik 

Aplikasi ini direncanakan menggunakan lima metode:

**1. Rectangle Rule (Metode Segiempat)**

**2. Trapezoidal Rule (Metode Trapesium)**

**3. Midpoint Rule (Metode Titik Tengah)**

**4. Simpson 1/3**

**5. Simpson 3/8**

## 3. Mode Input

Aplikasi menyediakan dua pilihan mode input:

**1. Fungsi Matematika: pengguna memasukkan persamaan fungsi secara langsung.**

**2. Data Tabel: pengguna memasukkan pasangan nilai x dan f(x).**

## 4. Teknologi yang Digunakan

**1. Python**

**2. Streamlit**

**3. GitHub**

**4. Streamlit Community Cloud**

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


## 6.2 Metode Newton-Cotes

Metode Newton-Cotes merupakan metode integrasi numerik yang menggunakan pendekatan polinomial untuk memperkirakan nilai integral tentu. Dalam aplikasi ini, metode Newton-Cotes yang dibahas meliputi Metode Trapesium, Simpson 1/3, dan Simpson 3/8.

### 1. Metode Trapesium (Newton-Cotes)

Metode Trapesium dalam Newton-Cotes menggunakan pendekatan polinomial berderajat satu atau garis lurus untuk memperkirakan luas di bawah kurva.

**Rumus satu pias:**


I ≈ (h / 2) × [f(x₀) + f(x₁)]


**Rumus komposit:**

I ≈ (h / 2) × [f₀ + 2(f₁ + f₂ + ... + fₙ₋₁) + fₙ]

Keterangan:
- h: lebar setiap pias.
- n: jumlah pias.
- f_i: nilai fungsi pada titik ke-i.

**Perbedaan Metode Trapesium dalam Metode Pias dan Newton-Cotes:**

Metode Trapesium bukan dua metode yang berbeda. Keduanya menggunakan aturan dan rumus perhitungan yang sama, tetapi memiliki sudut pandang penjelasan yang berbeda.

- **Metode Pias:** Trapesium dijelaskan berdasarkan bentuk geometris setiap pias yang digunakan untuk memperkirakan luas di bawah kurva.
- **Newton-Cotes:** Trapesium dijelaskan berdasarkan pendekatan polinomial berderajat satu (linear) untuk memperkirakan fungsi.

Oleh karena itu, aplikasi hanya menyediakan satu pilihan Metode Trapesium agar tidak terjadi pengulangan metode.

### 2. Metode Simpson 1/3

Metode Simpson 1/3 menggunakan pendekatan polinomial berderajat dua atau berbentuk parabola untuk memperkirakan nilai integral.

**Rumus satu penerapan:**

I ≈ (h / 3) × [f(x₀) + 4f(x₁) + f(x₂)]

**Rumus komposit:**

I ≈ (h / 3) × [f₀ + 4(f₁ + f₃ + ...) + 2(f₂ + f₄ + ...) + fₙ]

**Ketentuan:** Jumlah pias (n) harus genap, misalnya 2, 4, 6, atau 8.

### 3. Metode Simpson 3/8

Metode Simpson 3/8 menggunakan pendekatan polinomial berderajat tiga atau berbentuk kurva kubik untuk memperkirakan nilai integral.

**Rumus satu penerapan:**

I ≈ (3h / 8) × [f(x₀) + 3f(x₁) + 3f(x₂) + f(x₃)]

**Rumus komposit:**

I ≈ (3h / 8) × [f₀ + 3(f₁ + f₂ + f₄ + f₅ + ...) + 2(f₃ + f₆ + ...) + fₙ]

**Ketentuan:** Jumlah pias (n) harus merupakan kelipatan tiga, misalnya 3, 6, 9, atau 12.
