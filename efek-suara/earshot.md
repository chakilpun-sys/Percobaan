# earshot (catatan referensi)

- Sumber: https://github.com/Leonxlnx/earshot (lisensi MIT; suara hasil render milik pengguna)
- Fungsi: pembuat efek suara untuk agen coding (Claude Code). Minta suara dengan kata-kata, lalu dirender dari katalog 922 desain dengan kode di CPU.
- Fitur tambahan: `earshot build` (menyusun suara dari potongan rekaman) dan "mendengarkan" file audio memakai model lokal CLAP dan AST.
- Teknologi: Python 3.10+, numpy, scipy, soundfile, soxr, numba. Untuk listening: torch, transformers, librosa. ffmpeg hanya untuk format tertentu (ogg, mp3, m4a, webm) dan membaca video.
- Pasang: `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"` atau `npx skills add Leonxlnx/earshot`.
- Catatan risiko:
  - Instalasi dari git+https menjalankan kode tanpa tinjauan. Pasang versi tertentu (tag/commit) dan periksa kodenya dulu.
  - Pemakaian pertama fitur listening mengunduh ~1,1 GB model dari Hugging Face (2,2 GB di disk). Bisa dijalankan offline dengan EARSHOT_OFFLINE=1.
  - `earshot llm` mengunggah audio ke Gemini, hanya aktif dengan flag --yes-upload dan GEMINI_API_KEY milik pengguna.
  - Nama `earshot` di PyPI milik proyek lain.
- Status: belum dipasang atau diuji. Info di atas dari README, belum dari kode sumber.
- Dicatat: 2026-12-19
