# Tugas Akhir Sistem Operasi: Apa yang Terjadi di OS Saat AI Berjalan

## 1. Isi repositori

- `hasil.csv`: hasil pengukuran LLM Ollama untuk Bagian A dan B.
- `hasil-tugas13-14.csv`: hasil eksperimen tambahan dari Tugas 13/14 (dipisahkan agar format CSV tidak bercampur).
- `ukur.py`: skrip pengukuran token/detik, page fault, context switch, dan memori container.
- `catatan-spesifikasi.md`: spesifikasi komputer pengujian.
- `esai.md`: esai perbandingan container dan mesin virtual.
- `proposal.md`: proposal dari tahap tugas sebelumnya.
- `sibuk.py` dan `Dockerfile`: program dan konfigurasi eksperimen tambahan.

## 2. Spesifikasi komputer

Lihat `catatan-spesifikasi.md`. Pengujian dilakukan pada AMD Ryzen 5 5600U, 12 CPU logis, RAM 7,4 GiB, Ubuntu melalui WSL, Docker 29.10.1, dan model `qwen2.5:0.5b`.

## 3. Prasyarat

- Ubuntu di WSL.
- Docker dapat dijalankan dari terminal Ubuntu.
- Python 3.
- Image `ollama/ollama:0.40.22`.
- Model `qwen2.5:0.5b` tersedia di volume Docker `so-ollama`.

Periksa Docker sebelum memulai:

```bash
docker version
docker ps
python3 --version
```

## 4. Fungsi untuk menjalankan container pengujian

Definisikan fungsi berikut sekali di terminal Ubuntu:

```bash
jalankan() {
  docker rm -f so-ollama >/dev/null 2>&1
  docker run -d --name so-ollama -p 127.0.0.1:11434:11434 \
    -v so-ollama:/root/.ollama "$@" ollama/ollama:0.40.22 >/dev/null
  sleep 3
}
```

Fungsi ini mengganti container bernama `so-ollama` untuk percobaan berikutnya. Volume bernama `so-ollama` tetap digunakan agar model yang sudah diunduh tersimpan. Jangan menghapus volume jika masih diperlukan untuk praktikum atau UAS.

Jika model belum tersedia di volume, unduh sekali setelah container berjalan:

```bash
docker exec so-ollama ollama pull qwen2.5:0.5b
```

## 5. Menjalankan pengukuran

Jalankan perintah dari folder proyek yang berisi `ukur.py`. Secara default, hasil baru ditambahkan ke `hasil.csv`. Jangan menghapus file hasil lama sebelum membuat salinan cadangan.

### Bagian A1 — Memori dengan swap

Contoh untuk batas 2 GB:

```bash
jalankan --memory 2g --memory-swap 3g
python3 ukur.py --label mem-2g
```

Ulangi dengan mengganti batas memori menjadi `1g`, `700m`, `500m`, `400m`, dan `300m`. Gunakan label yang sesuai, misalnya `mem-1g` atau `mem-300m`.

Jika pengukuran melewati batas waktu, catat timeout sebagai hasil percobaan. Jangan mengisi nilai token/detik atau page fault dengan perkiraan.

### Bagian A2 — Tanpa swap

Contoh untuk 500 MB:

```bash
jalankan --memory 500m --memory-swap 500m
python3 ukur.py --label noswap-500m --ulang 1 --batas-waktu 60
docker inspect so-ollama --format 'OOM={{.State.OOMKilled}} status={{.State.Status}}'
docker logs so-ollama 2>&1 | grep -i killed | head -3
```

Untuk percobaan lain, ganti batas menjadi `400m` dan `300m`, serta sesuaikan labelnya. Catat status OOM dan timeout secara terpisah karena percobaan yang dihentikan tidak selalu menghasilkan baris pengukuran lengkap di CSV.

### Bagian B1 — Semua CPU

Jalankan setiap percobaan dari container baru:

```bash
jalankan
python3 ukur.py --label thread-1 --threads 1

jalankan
python3 ukur.py --label thread-2 --threads 2

jalankan
python3 ukur.py --label thread-4 --threads 4

jalankan
python3 ukur.py --label thread-8 --threads 8
```

Catat jumlah CPU logis dengan `nproc`.

### Bagian B2 — Dibatasi dua CPU

```bash
jalankan --cpuset-cpus 0,1
python3 ukur.py --label core2-thread-1 --threads 1

jalankan --cpuset-cpus 0,1
python3 ukur.py --label core2-thread-2 --threads 2

jalankan --cpuset-cpus 0,1
python3 ukur.py --label core2-thread-4 --threads 4 --token 10 --batas-waktu 90
```

### Bagian B3 — Dua proses pesaing

Percobaan thread 1:

```bash
jalankan --cpuset-cpus 0,1
docker exec -d so-ollama sh -c 'timeout 200 sh -c "while :; do :; done" & timeout 200 sh -c "while :; do :; done"'
python3 ukur.py --label pesaing-thread-1 --threads 1 --token 40
```

Ulangi dari container baru untuk thread 2:

```bash
jalankan --cpuset-cpus 0,1
docker exec -d so-ollama sh -c 'timeout 200 sh -c "while :; do :; done" & timeout 200 sh -c "while :; do :; done"'
python3 ukur.py --label pesaing-thread-2 --threads 2 --token 40
```

## 6. Membaca hasil

Kolom utama `hasil.csv`:

- `token_per_detik`: kecepatan keluaran model.
- `pgfault`: jumlah page fault selama pengukuran.
- `pgmajfault`: jumlah major page fault selama pengukuran.
- `context_switch`: perubahan konteks proses/thread yang terukur.
- `memori_mb`: penggunaan memori container setelah pengukuran.

Skrip melakukan tiga ulangan secara default dan menampilkan nilai tengah (median). Percobaan yang memang diminta satu ulangan atau berhenti karena timeout/OOM harus dijelaskan di laporan dan tidak boleh diberi angka hasil rekaan.

## 7. Status kelengkapan data

File `hasil.csv` berisi 43 baris data LLM yang tersedia pada saat penataan file. Hasil eksperimen Tugas 13/14 disimpan terpisah di `hasil-tugas13-14.csv`.

Sebelum pengumpulan, cocokkan kembali apakah hasil A2 untuk 400 MB dan 300 MB sudah tersedia. Jika belum dilakukan atau tidak tersimpan, tulis sebagai keterbatasan data; jangan membuat angka pengganti. Simpan bukti terminal untuk hasil timeout dan OOM.

## 8. Catatan keselamatan dan pemeliharaan

- Jangan menjalankan perintah yang diusulkan model langsung pada host.
- Jangan menggunakan `--privileged`, memasang folder pribadi, atau memasang soket Docker ke container uji.
- Jangan menghapus volume Docker yang menyimpan model jika masih diperlukan.
- Perintah `docker rm -f so-ollama` pada fungsi `jalankan` hanya mengganti container bernama tersebut; periksa dahulu apakah container itu sedang dipakai untuk pekerjaan lain.
