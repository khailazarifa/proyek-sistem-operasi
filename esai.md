# Esai: Container dibandingkan Mesin Virtual

Berdasarkan pengamatan, container jauh lebih ringan dan cepat dibanding VM. Buktinya, docker ps menunjukkan container Ollama langsung Up dalam hitungan detik, tanpa boot OS baru. Saat ps aux dijalankan di container, hanya ada 1 proses (PID 1), sedangkan di host ada 27 proses. Ini karena container berbagi kernel yang sama dengan host, hanya dipisahkan oleh namespace dan cgroup. VM sebaliknya harus menjalankan kernel + OS sendiri, sehingga butuh RAM GB-an dan waktu boot menit-an.

Namun isolasi VM lebih kuat karena kernelnya benar-benar terpisah. Jika kernel host jebol, semua container bisa terpengaruh, sedangkan VM lain tetap aman. Pada pengujian batas sumber daya, container juga terbukti bisa dibatasi: CPU dibatasi hanya memperlambat (17.676.051 hitungan tetap selesai), sedangkan memori dibatasi sampai 128 MB menyebabkan OOMKilled exit 137. Di VM, pembatasan seperti ini dilakukan lewat hypervisor dan lebih kaku.

Kesimpulannya, container unggul untuk kecepatan, efisiensi, dan portabilitas seperti menjalankan LLM Qwen 0.5B hanya dengan satu perintah docker run, sedangkan VM unggul untuk isolasi keamanan tingkat tinggi dan menjalankan OS yang berbeda total.
