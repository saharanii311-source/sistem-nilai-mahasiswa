# sistem-nilai-mahasiswa
Aplikasi PHP sederhana untuk menghitung nilai akhir, grade, dan status kelulusan mahasiswa. 

# Sistem Nilai Mahasiswa

Aplikasi web sederhana berbasis PHP untuk menampilkan dan menghitung nilai mahasiswa Teknik Informatika.

## Fitur
- Menghitung rata-rata nilai harian dan nilai akhir
- Menentukan grade (A–E) dan status kelulusan
- Menampilkan statistik kelas

## Penilaian
Nilai akhir = Harian 30% + UTS 30% + UAS 40%

| Nilai Akhir | Grade |
|---|---|
| 85 ke atas | A |
| 75 – di bawah 85 | B |
| 65 – di bawah 75 | C |
| 50 – di bawah 65 | D |
| Di bawah 50 | E |

Lulus jika nilai akhir minimal 65.

## Teknologi
PHP 8.0+, HTML, CSS

## Cara Menjalankan
```bash
php -S localhost:8000
```
Lalu buka http://localhost:8000/nilai_siswa.php
