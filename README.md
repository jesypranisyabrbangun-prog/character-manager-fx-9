# Character Manager Sprint #7
## Migrasi ke JavaFX — Kelompok 9

### 1. Deskripsi Proyek

Character Manager merupakan aplikasi pengelolaan data karakter yang dikembangkan menggunakan bahasa pemrograman Java dan JavaFX dengan menerapkan arsitektur MVC (Model-View-Controller).

Proyek ini bertujuan untuk mempelajari penerapan pemisahan antara Model, View, dan Controller serta penggunaan Git dan GitHub dalam kolaborasi pengembangan perangkat lunak.

### 2. Tujuan Proyek

- Menerapkan konsep arsitektur MVC.
- Mengembangkan antarmuka aplikasi menggunakan JavaFX dan FXML.
- Menghubungkan Model, View, dan Controller.
- Mengelola data karakter dengan baik.
- Menerapkan kolaborasi menggunakan Git dan GitHub.
- Memahami penggunaan Scene Builder dalam pembuatan tampilan aplikasi.

### 3. Anggota Kelompok

| No. | Nama Anggota | NIM | Peran |
|---|---|---|---|
| 1 | Jesy Pranisya Br Bangun | 253303621230 | Model Manager |
| 2 | Den Gegana | 253303621242 | View Manager |
| 3 | Shelomita Cristi | 253303621207 | Controller Manager |

### 4. Pembagian Tugas

| Peran | Tanggung Jawab |
|---|---|
| Model Manager | Mengelola data karakter, validasi, dan aturan bisnis aplikasi. |
| View Manager | Membuat tampilan aplikasi menggunakan JavaFX, FXML, dan Scene Builder. |
| Controller Manager | Menghubungkan View dengan Model serta mengatur interaksi pengguna. |

### 5. Teknologi yang Digunakan

- Java
- JavaFX
- FXML
- Scene Builder
- Maven
- Visual Studio Code
- Git
- GitHub

### 6. Struktur Branch Git

Repository menggunakan beberapa branch untuk memisahkan pekerjaan setiap anggota kelompok.

- `main` — Branch utama proyek.
- `feature/model` — Branch untuk pengembangan Model.
- `feature/view` — Branch untuk pengembangan View.
- `feature/controller` — Branch untuk pengembangan Controller.

### 7. Penerapan Arsitektur MVC

**Model**

Bertanggung jawab mengelola data karakter dan aturan bisnis, seperti penambahan karakter, validasi nama, jenis karakter, serta level karakter.

**View**

Bertanggung jawab menampilkan antarmuka aplikasi kepada pengguna menggunakan JavaFX dan FXML.

**Controller**

Bertanggung jawab menerima interaksi pengguna, memanggil fungsi pada Model, dan memperbarui tampilan melalui View.

### 8. Aturan Kolaborasi Tim

1. Setiap anggota mengerjakan tugas pada branch masing-masing.
2. Setiap perubahan kode harus disimpan menggunakan Git.
3. Commit menggunakan format Conventional Commits.
4. Penggabungan kode dilakukan melalui Pull Request.
5. Setiap perubahan diperiksa sebelum digabungkan ke branch `main`.
6. Anggota kelompok harus mengikuti kesepakatan yang terdapat pada `CONTRACT.md`.

### 9. Dokumentasi Proyek

| File | Keterangan |
|---|---|
| `README.md` | Berisi informasi dan dokumentasi proyek. |
| `CONTRACT.md` | Berisi kesepakatan antarlapisan Model, View, dan Controller. |

### 10. Repository GitHub

Repository: [Character Manager FX Kelompok 9](https://github.com/jesypranisyabrbangun-prog/character-manager-fx-9)

### 11. Penutup

Melalui proyek Character Manager Sprint #7, anggota kelompok diharapkan dapat memahami penerapan arsitektur MVC menggunakan Java
