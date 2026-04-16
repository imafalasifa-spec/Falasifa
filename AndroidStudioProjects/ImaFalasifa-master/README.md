NAMA PEMBUAT : IMA MUHIMMAH FALASIFA
NPM : 24082010148

APLIKASI YANG KAMI BANGUN:

yang kami buat adalah aplikasi barter yang bisa mempermudah melakukan tukar-menukar barang secara modern, selain mempermudah orang yang tidak punya uang untuk membeli sesuatu barang atau jasa bisa menukarnya dengan barang lain.
kami membuat platform ini dengan nama **BARTERYUK** dengan filosofi mengajak masyarakat dari pada menukar barang/jasa tidak punya uang mending **BARTER YUK**.

---

**Fitur Utama:**
1. Sistem Registrasi
2. Sistem Login
3. Dashboard Marketplace
4. Manajemen Barang
5. Detail Barang Dinamin
6. Profil Pengguna

---

**DESKRIPSI FITUR:**

- **SISTEM REGISTRASI**: pendaftaran pengguna dengan mengisi Nama Lengkap, Email, dan Password.
- **SISTEM LOGIN**: Pengguna yang sudah terdaftar dapat masuk ke dalam sistem menggunakan data Email dan password
- **Dashboard Marketplace**: Tampilan barang-barang terbaru dengan sistem *Dot Indicator* yang interaktif, yang menampilkan daftar barang terbaru dan navigasi cepat ke fitur lainnya.
- **Manajemen Barang**: Pengguna dapat menambahkan barang yang ingin ditukar melalui formulir yang mudah digunakan.
- **Detail Barang Dinamis**: Menampilkan rincian barang dan secara otomatis menyesuaikan tombol aksi (Edit vs Ajukan Barter) berdasarkan kepemilikan.
- **Profil Pengguna**: Menampilkan informasi akun dan daftar koleksi barang pribadi ("Barang Saya").

---

**Struktur Proyek:**

```text
app/src/main/java/com/example/barteryuk/
├── adapter/
│   └── BarterAdapter.kt        # Pengelola list barang di UI
├── model/
│   └── BarterItem.kt           # Data class utama untuk barang
└── ui/
    ├── MainViewModel.kt        # Pusat data dan logika bisnis
    ├── HomeFragment.kt         # Dashboard utama
    ├── ProfileFragment.kt      # Manajemen akun dan "Barang Saya"
    ├── DetailFragment.kt       # Rincian barang & aksi barter
    ├── AddItemFragment.kt      # Form tambah barang baru
    ├── LoginFragment.kt        # Halaman masuk
    ├── RegisterFragment.kt     # Halaman pendaftaran
    └── WelcomeFragment.kt      # Splash/Welcome screen
```


