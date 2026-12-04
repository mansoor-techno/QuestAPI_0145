# MyDataSiswa (QuestAPI_0145)

Aplikasi Android Jetpack Compose untuk menampilkan, menambah, melihat detail,
mengubah, dan menghapus data siswa melalui REST API PHP + MySQL menggunakan
Retrofit dan Kotlinx Serialization.

Pertemuan 12: tampil dan tambah data.
Pertemuan 13: detail, update (PUT) dan delete (DELETE) data. Materi ada di folder `task2/`.

## Screenshots

### 1. Tampil data (Read)

| Home – daftar siswa |
|:---:|
| <img src="screenshots/01_home_list.png" width="220"/> |

### 2. Tambah data (Create) – `POST insertTM.php`

| Entry (kosong) | Entry (terisi) | Home setelah tambah |
|:---:|:---:|:---:|
| <img src="screenshots/02_entry_empty.png" width="220"/> | <img src="screenshots/03_entry_filled.png" width="220"/> | <img src="screenshots/04_home_after_add.png" width="220"/> |

### 3. Detail data – `GET baca1Teman.php`

| Detail siswa |
|:---:|
| <img src="screenshots/05_detail.png" width="220"/> |

### 4. Ubah data (Update) – `PUT editTM.php`

| Edit (data dimuat) | Edit (data diubah) | Home setelah update | Detail setelah update |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/06_edit_loaded.png" width="200"/> | <img src="screenshots/07_edit_changed.png" width="200"/> | <img src="screenshots/08_home_after_edit.png" width="200"/> | <img src="screenshots/09_detail_after_edit.png" width="200"/> |

### 5. Hapus data (Delete) – `DELETE deleteTM.php`

| Konfirmasi hapus | Home setelah hapus |
|:---:|:---:|
| <img src="screenshots/10_delete_confirm.png" width="220"/> | <img src="screenshots/11_home_after_delete.png" width="220"/> |

## Struktur
- `apiservice` – `ServiceApiSiswa`
- `modeldata` – `DataSiswa`, `UIStateSiswa`, `DetailSiswa` dan fungsi konversi (`toDataSiswa`, `toUiStateSiswa`, `toDetailSiswa`)
- `repositori` – `RepositoryDataSiswa`, `ContainerApp`, `AplikasiDataSiswa`
- `uicontroller` – route (`DestinasiHome`, `DestinasiEntry`, `DestinasiDetail`, `DestinasiEdit`) dan `PetaNavigasi`
- `view` – `HalamanHome`, `HalamanEntry`, `HalamanDetail`, `HalamanEdit`, `SiswaTopAppBar`
- `viewmodel` – `HomeViewModel`, `EntryViewModel`, `DetailViewModel`, `EditViewModel`
- `viewmodel/provider` – `PenyediaViewModel`

## Server

| Endpoint | Method | Fungsi |
|---|---|---|
| `bacaTeman.php` | GET | Ambil semua data siswa |
| `insertTM.php` | POST | Tambah data siswa |
| `baca1teman.php?id=` | GET | Ambil satu data siswa |
| `editTM.php?id=` | PUT | Ubah data siswa |
| `deleteTM.php?id=` | DELETE | Hapus data siswa |

Salin isi folder `server/` ke `htdocs/umyTI/` (XAMPP), lalu jalankan
`server/teman.sql` untuk membuat database `TIUMY` dan tabel `teman`.
Emulator mengakses server lewat `http://10.0.2.2/umyTI/`.
