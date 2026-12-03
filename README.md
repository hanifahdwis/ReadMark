# ReadMark

Aplikasi web untuk mencatat review buku pribadi. Pengguna dapat mendaftar, login, lalu menyimpan dan mengelola koleksi review buku miliknya sendiri.

---

## Deskripsi Aplikasi

Setiap buku punya ceritanya sendiri, begitu juga dengan kesan yang ditinggalkan setelah membacanya. Lewat ReadMark, pengguna bisa mencatat judul, penulis, genre, serta review pribadi dari novel yang sudah dibaca.
Pengguna dapat membuat akun dan memiliki ruang baca pribadi untuk mengelola koleksi review mereka. Jadi, setiap catatan tetap tersimpan secara terpisah dan hanya bisa diakses oleh pemiliknya.

**Fitur utama**

- Registrasi, login, dan logout
- Menambah review novel (judul, penulis, genre, review maksimal 500 karakter)
- Dashboard berisi seluruh review milik pengguna beserta totalnya
- Halaman detail review
- Menghapus review
- 12 pilihan genre (Fantasy, Sci-Fi, Romance, Misteri, Thriller, Horror, dan lainnya)
- Panel admin Django untuk mengelola data

---

## Tech Stack

- **Backend**: Django (Python)
- **Database**: SQLite
- **Frontend**: Django Template, HTML, dan CSS
- **Auth**: Sistem autentikasi bawaan Django

---

## Cara Menjalankan

### 1. Clone & Masuk Folder

```bash
git clone <url-repo>
cd ReadMark
```

### 2. Buat & Aktifkan Virtual Environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

> Setiap kali membuka terminal baru, aktifkan kembali venv sebelum menjalankan project.

### 3. Install Dependencies

```bash
pip install django
```

### 4. Jalankan Migrasi Database

```bash
python manage.py migrate
```

> File `db.sqlite3` akan otomatis terbuat di root project.

### 5. (Opsional) Buat Akun Admin

```bash
python manage.py createsuperuser
```

### 6. Jalankan Server

```bash
python manage.py runserver
```

---

## Akses Aplikasi

| Halaman | URL |
|---------|-----|
| Aplikasi | http://127.0.0.1:8000 |
| Registrasi | http://127.0.0.1:8000/register/ |
| Login | http://127.0.0.1:8000/login/ |
| Panel Admin | http://127.0.0.1:8000/admin/ |

---

## Catatan

- Langkah **3, 4, dan 5** hanya perlu dilakukan **sekali** saat pertama kali setup. Untuk run berikutnya, cukup aktifkan venv lalu langsung ke langkah 6.
- Folder `venv/`, file `db.sqlite3`, dan `.env` sudah ada di `.gitignore`.
- Pengaturan `DEBUG = True`, `ALLOWED_HOSTS = ['*']`, dan `SECRET_KEY` di `config/settings.py` hanya untuk development. Ganti sebelum deploy ke production.
