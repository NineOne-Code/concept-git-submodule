# Konsep Git Submodule (versi contoh di repo ini)

Catatan singkat untuk menjelaskan Git submodule menggunakan contoh yang sudah ada di repo ini.

## Gambaran singkat

- Submodule adalah repo Git yang disematkan di dalam repo lain.
- Setiap submodule punya riwayat sendiri, tapi tersimpan sebagai referensi commit pada repo induk.
- Konfigurasi submodule disimpan di `.gitmodules` dan entri penunjuk commit disimpan sebagai entri khusus di index/commit induk.

## Struktur repo contoh ini

- Repo induk: folder `main-app` (berisi `src/` sebagai contoh kode utama).
- Submodule yang dipakai (lihat `.gitmodules`):
  - `main-app/shared-lib/qr_code_tools` → `https://github.com/NineOne-Code/qr_code_tools.git`
  - `main-app/shared-lib/flutter_html` → `https://github.com/NineOne-Code/flutter_html.git`
- Ringkas struktur:
  ```
  concept-git-submodule/        # repo ini
  ├─ .gitmodules                # daftar submodule dan URL-nya
  └─ main-app/
     ├─ src/                    # contoh kode utama
     └─ shared-lib/
        ├─ qr_code_tools/       # submodule
        └─ flutter_html/        # submodule
  ```

## Alur menambahkan submodule (sudah dilakukan di repo ini)

1. Tambah submodule:
   ```bash
   git submodule add https://github.com/NineOne-Code/qr_code_tools.git main-app/shared-lib/qr_code_tools
   git submodule add https://github.com/NineOne-Code/flutter_html.git main-app/shared-lib/flutter_html
   ```
2. Commit perubahan di repo induk:
   ```bash
   git add .gitmodules main-app/shared-lib
   git commit -m "Add qr_code_tools and flutter_html as submodules"
   ```

## Clone repo yang punya submodule

- Sekali langkah dengan inisialisasi dan fetch submodule:
  ```bash
  git clone --recurse-submodules <url-repo-ini>
  ```
- Jika sudah terlanjur clone tanpa opsi di atas:
  ```bash
  git submodule update --init --recursive
  ```

## Memperbarui submodule (misal `qr_code_tools`)

```bash
cd main-app/shared-lib/qr_code_tools
git pull origin main        # atau branch lain yang diinginkan
cd ../../..
git add main-app/shared-lib/qr_code_tools
git commit -m "Bump qr_code_tools to latest"
```

- Ulangi langkah serupa untuk `main-app/shared-lib/flutter_html`.
- Jika submodule punya submodule lagi, tambahkan `--recursive` saat `git pull` atau `git submodule update`.

## Bekerja di dalam submodule

- Submodule adalah repo penuh; buat branch dan commit seperti biasa:
  ```bash
  cd main-app/shared-lib/flutter_html
  git checkout -b feature/x
  # coding...
  git commit -am "Implement X"
  git push origin feature/x
  ```
- Kembali ke repo induk untuk menyimpan pointer commit terbaru:
  ```bash
  cd ../../..
  git add main-app/shared-lib/flutter_html
  git commit -m "Point flutter_html to feature/x commit"
  ```

## Menghapus submodule

1. Hapus entry di `.gitmodules` dan `.git/config`, lalu bersihkan direktori modul:

   ```bash
   git submodule deinit -f main-app/shared-lib/qr_code_tools
   git rm -f main-app/shared-lib/qr_code_tools
   rm -rf .git/modules/main-app/shared-lib/qr_code_tools

   git submodule deinit -f main-app/shared-lib/flutter_html
   git rm -f main-app/shared-lib/flutter_html
   rm -rf .git/modules/main-app/shared-lib/flutter_html
   git commit -m "Remove submodules"
   ```

## Praktik baik

- Gunakan branch yang stabil untuk submodule (mis. `main` atau `release/*`), lalu commit pointer yang jelas di repo induk.
- Tuliskan versi/commit hash di pesan commit saat memperbarui submodule.
- Gunakan `git status --short` untuk memantau perubahan pointer submodule (ditandai dengan `M path/submodule`).
- Saat CI/CD, pastikan langkah checkout menyertakan `submodules: true` atau jalankan `git submodule update --init --recursive`.

## Troubleshooting singkat

- Submodule kosong setelah clone: jalankan `git submodule update --init --recursive`.
- URL submodule berubah: edit `.gitmodules`, lalu `git submodule sync --recursive` dan `git submodule update`.
- Gagal checkout karena untracked di submodule: bereskan dari dalam submodule (`git clean -fdx`) atau commit/perbaiki dulu.
