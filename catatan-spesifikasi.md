# Spesifikasi Mesin Pengujian

- CPU: AMD Ryzen 5 5600U with Radeon Graphics
- Jumlah thread (nproc): 12
- RAM: 7.4 GiB total (6.8 GiB free saat pengujian), Swap 2.0 GiB
- OS: Ubuntu 26.04.1 LTS (WSL di Windows)
- Docker: Docker version 29.10.1, build c48360f
- Model LLM: qwen2.5:0.5b (397 MB)
- Image Ollama: ollama/ollama:0.40.22

## Catatan Penting
- curl dari dalam WSL ke 127.0.0.1:11434 gagal karena port forwarding WSL + Docker Desktop.
- curl tidak tersedia di dalam image Ollama (exec: curl not found).
- Verifikasi API diganti dengan `docker exec so-ollama ollama list` dan `docker ps` yang menunjukkan port 127.0.0.1:11434->11434/tcp.
