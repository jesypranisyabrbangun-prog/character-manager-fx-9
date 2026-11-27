# CONTRACT.md
## Character Manager Sprint #7 — Kelompok 9

Dokumen ini berisi kesepakatan antara bagian Model, View, dan Controller dalam pengembangan aplikasi Character Manager menggunakan JavaFX dengan arsitektur MVC.

## 1. Struktur MVC

- **Model:** Mengelola data karakter dan aturan bisnis.
- **View:** Menampilkan antarmuka aplikasi menggunakan JavaFX dan FXML.
- **Controller:** Menghubungkan View dengan Model.

## 2. Model Contract

### Character
Data karakter terdiri dari:
- `name`: String
- `type`: CharacterType
- `level`: int

### CharacterType
Jenis karakter:
- WARRIOR
- MAGE
- ARCHER
- HEALER

### CharacterManager
Bertanggung jawab untuk:
- Menyimpan daftar karakter.
- Menambahkan karakter.
- Memeriksa nama karakter.
- Menghitung rata-rata level karakter.

## 3. View Contract

Nama komponen FXML yang direncanakan:
- `txtName`
- `cmbType`
- `spnLevel`
- `btnSave`
- `btnReset`
- `listCharacters`
- `lblAverageLevel`
- `lblStatus`

## 4. Controller Contract

Method handler yang direncanakan:
- `handleSave()`
- `handleReset()`

Controller bertugas membaca input, memanggil Model, dan memperbarui tampilan.

## 5. Aturan MVC

- Model tidak boleh mengimpor `javafx` atau `javax.swing`.
- View tidak boleh menyimpan logika bisnis.
- Controller menjadi penghubung Model dan View.
- Nama `fx:id` dan method harus disepakati bersama anggota tim.

## 6. Kesepakatan Git

Repository: `character-manager-fx-9`

Branch utama: `main`

Branch Model: `feature/model`

Branch View: `feature/view`

Branch Controller: `feature/controller`

Perubahan dari setiap branch akan digabungkan ke `main` melalui Pull Request setelah diperiksa.