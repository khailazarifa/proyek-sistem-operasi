# Proposal Tugas Akhir

## Bagian A - Prediksi: Memori Dikurangi
Jika batas memori diturunkan dari 128 MB menjadi misal 64 MB atau 32 MB, saya memprediksi program sibuk.py akan mati lebih cepat, bahkan sebelum mencapai hitungan besar, dengan exit=137 dan OOMKilled=true. Alasannya, program ini mengalokasikan 10 MB per blok sampai 410 MB. Dengan batas yang lebih kecil, kernel akan memanggil OOM Killer lebih awal karena tidak ada ruang lagi. Jika batas dinaikkan ke 512 MB, program diprediksi selesai karena kebutuhannya 410 MB masih muat.

## Bagian B - Prediksi: Thread Ditambah
Jika jumlah thread ditambah, misal program diubah menjadi multithread dan batas CPU dinaikkan dari 0.5 menjadi 2 atau 4, saya memprediksi hitungan dalam 5 detik akan naik secara mendekati linear sampai titik jenuh 12 thread yang dimiliki Ryzen 5 5600U ini. Alasannya, pada pengujian sebelumnya, pembatasan 0.5 tidak menurunkan hitungan secara signifikan, yang menunjukkan CPU masih punya sisa kapasitas. Penambahan thread akan memanfaatkan core yang menganggur. Namun setelah mendekati 12 thread, penambahan tidak lagi menaikkan performa secara linear karena terjadi perebutan CPU, context switching, dan batas memori yang sama.
