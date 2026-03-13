# Praktik Data Warehouse dan Data Mart

## Deskripsi
Repository ini berisi praktik pembuatan Data Warehouse dan Data Mart menggunakan Python di Google Colab sebagai bagian dari tugas mata kuliah Data Infrastructure and Analytics.

## Konsep yang Dipelajari
Pada praktik ini mempelajari beberapa konsep utama, yaitu:
- Data Warehouse
- Data Mart
- Dimension Table
- Fact Table
- Data Warehouse Layer

## Tools yang Digunakan
- Python
- Pandas
- Google Colab
- GitHub

## Dataset
Dataset yang digunakan merupakan data contoh yang berisi informasi:
- Order Date
- Year
- Month
- Category
- Sub-Category
- Region
- Sales
- Profit
- Profit Margin

## Langkah Praktik

### 1. Load Data
Dataset dimuat menggunakan library pandas.

### 2. Membuat Dimension Table
Dimension table yang dibuat:
- Dimension Date
- Dimension Product
- Dimension Region

### 3. Membuat Fact Table
Fact table berisi data utama untuk analisis seperti:
- Sales
- Profit
- Profit Margin

### 4. Menyimpan Data ke Warehouse Layer
Data yang telah diproses disimpan dalam bentuk file CSV.

### 5. Membuat Data Mart
Data Mart dibuat dengan menggabungkan fact table dan dimension table untuk menghasilkan dataset analisis penjualan.

## Hasil
Hasil dari praktik ini adalah struktur Data Warehouse sederhana yang terdiri dari:
- dim_date
- dim_product
- dim_region
- fact_sales
- sales_mart

## Penulis
Nama: (Isi nama kamu)
Mata Kuliah: Data Infrastructure and Analytics
