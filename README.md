# Praktikum5

## Penjelasan 

Program ini dibuat menggunakan Python dan memanfaatkan struktur data dictionary untuk menyimpan data mahasiswa. Program dapat menambah, mengubah, menghapus, menampilkan, dan mencari data mahasiswa melalui menu interaktif


Program ini bertujuan mengelola daftar nilai mahasiswa menggunakan dictionary, menyediakan menu interaktif yang dapat memudahkan pengguna dan menghitung nilai akhir berdasarkan bobot untuk tugas = 30%, UTS = 35%, UAS = 35%.

## 1. Struktur Data (Dictionary)

Data mahasiswa disimpan dalam dictionary dengan format berikut:

data = {
    "NIM": {
        "nama": "...",
        "tugas": nilai,
        "uts": nilai,
        "uas": nilai,
        "akhir": nilai
    }
}

Key utama = NIM mahasiswa

Value = dictionary berisi data nilai mahasiswa


Struktur ini dipilih karena:

Mudah diakses menggunakan kunci

Cocok untuk menyimpan data banyak mahasiswa

Mudah diubah dan dihapus



---

## 2. Perhitungan Nilai Akhir

Nilai akhir dihitung menggunakan rumus:

Nilai Akhir = 30% * Tugas + 35% * UTS + 35% * UAS

Dalam program ditulis sebagai:

akhir = round((0.30 * tugas) + (0.35 * uts) + (0.35 * uas), 2)

Fungsi round() digunakan agar nilai akhir hanya tampil 2 angka di belakang koma.

## Flowchart
![WhatsApp Image 2025-11-22 at 18 46 29](https://github.com/user-attachments/assets/d2a1bcf5-3065-4116-9efb-aba688146472)

## Program Python
### Input
<img width="1920" height="1080" alt="Screenshot 2025-11-22 164353" src="https://github.com/user-attachments/assets/239ff24c-4a34-4158-a034-8dfa3d92a866" />

### Output
<img width="1920" height="1080" alt="Screenshot 2025-11-22 164308" src="https://github.com/user-attachments/assets/38ccb0c3-9769-4238-a2b7-8ace5765e337" />





