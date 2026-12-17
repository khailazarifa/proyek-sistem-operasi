# Tugas Akhir - Apa yang Terjadi di OS Saat AI Berjalan

## Spesifikasi Komputer
Lihat catatan-spesifikasi.md

## Cara Menjalankan Ulang

1. Definisikan fungsi jalankan():
jalankan() {
  docker rm -f so-ollama >/dev/null 2>&1
  docker run -d --name so-ollama -p 127.0.0.1:11434:11434 \
    -v so-ollama:/root/.ollama "$@" ollama/ollama:0.40.22 >/dev/null
  sleep 3
}

2. Contoh Bagian A:
jalankan --memory 2g --memory-swap 3g
python3 ukur.py --label mem-2g

3. Contoh Bagian B2:
jalankan --cpuset-cpus 0,1
python3 ukur.py --label core2-thread-2 --threads 2

## Hasil
Semua hasil ada di hasil.csv, diukur 3x ulangan, diambil nilai tengah.
