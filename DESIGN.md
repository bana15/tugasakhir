# DESIGN — RakBuku Hobi

## Masalah dan pengguna
- Masalah yang ingin saya selesaikan: Catatan buku atau bacaan hobi sering tercecer dan sulit melihat progres bacaan atau item favorit secara cepat.
- Pengguna utama: Pelaku hobi membaca / kolektor bacaan yang ingin mencatat dan memantau koleksinya.
- Aksi utama pengguna: Menambah buku/item, menandai favorit, mencari dan memfilter koleksi, membuka detail, serta mengedit dan menghapus data.

## Fitur
- Fitur wajib yang akan saya buat: Dashboard dengan 3 kartu statistik dan 1 grafik Chart.js dari data koleksi; halaman Explore dengan search, filter, dan halaman detail `/explore/:id`; halaman Manage untuk CRUD lokal dengan validasi form; halaman About; navigasi aktif; halaman Not Found (`*`); tampilan responsif; serta 1 request `fetch()` API baca-saja dengan status loading dan error.
- Fitur unik pilihan saya: Tombol & filter **Favorit** untuk menyorot koleksi unggulan, ditambah panel rekomendasi buku dari Open Library API (tanpa API key) terpisah dari data koleksi lokal.
- Tambahan jika semua fitur wajib sudah lolos uji: Pengurutan daftar berdasarkan judul (A–Z) atau status favorit.

## Halaman dan alur pengguna
| Route | Isi halaman | Aksi utama |
|---|---|---|
| `/` | 3 kartu statistik dan 1 grafik Chart.js dari data koleksi | Memantau ringkasan dan masuk ke daftar/kelola |
| `/explore` | Daftar koleksi dinamis, pencarian judul/penulis, filter kategori/status/favorit, dan panel API | Mencari, memfilter, melihat rekomendasi API, dan membuka detail |
| `/explore/:id` | Detail lengkap satu item sesuai ID (atau pesan jelas jika ID tidak ada) | Melihat detail item dan kembali ke daftar |
| `/manage` | Form tambah/edit (controlled + validasi) dan daftar item untuk edit/hapus | Menambah, mengedit, mengubah favorit, dan menghapus item |
| `/about` | Tujuan aplikasi dan informasi pembuat yang aman dibagikan | Membaca informasi aplikasi dan navigasi |
| `*` | Pesan halaman tidak ditemukan dan tautan kembali | Kembali ke halaman utama |

Alur utama: Buka `/explore` -> tambah item baru di `/manage` -> buka detail `/explore/:id` -> edit atau tandai favorit -> refresh halaman dan pastikan data tetap tersimpan.

## Sketsa tampilan
- Desktop: Navbar di atas dengan penanda rute aktif; dashboard menaruh kartu statistik di atas dan grafik di bawah/samping; grid kartu rapi di `/explore` dan tabel/daftar aksi di `/manage`.
- Mobile: Navigasi ringkas dan responsif, kartu dan grafik tersusun vertikal satu kolom, form mudah diisi tanpa terpotong.
- Gaya: Tailwind CSS dengan palet bersih, kontras jelas, dan pembedaan tombol utama serta sekunder. Referensi: GitHub Primer (`https://primer.style/product/`) untuk daftar, label status, dan formulir.
- Kondisi UI: Pesan saat daftar kosong atau hasil filter tidak ada, pesan validasi saat input kosong/tidak valid, serta indikator loading dan pesan error saat request API gagal.

## Model data
- Nama entitas utama: BookItem (Koleksi Buku Hobi)
- Field dan tipe data: `id` (string unik), `title` (string), `author` (string), `category` (string), `status` (string: `"Wishlist"` | `"Sedang Dibaca"` | `"Selesai"`), `isFavorite` (boolean), `notes` (string)
- Contoh satu item: `{ id: "book-1", title: "Atomic Habits", author: "James Clear", category: "Pengembangan Diri", status: "Selesai", isFavorite: true, notes: "Fokus ke kebiasaan kecil harian." }`
- Sumber data awal: 6 item fiktif di `src/data/books.js` saat `localStorage` masih kosong
- Key localStorage: `rakbuku_hobi_items_v1`
- API baca-saja dan lokasi tampilannya: Open Library Search API (`https://openlibrary.org/search.json?q=...&limit=4`) di panel rekomendasi terpisah pada halaman `/explore`, sementara CRUD, statistik, dan grafik memakai data lokal.

## Komponen dan aliran data
| Komponen | Tanggung jawab | Props / callback |
|---|---|---|
| `Navbar` | Navigasi rute dan penanda link aktif | Rute aktif via `NavLink` |
| `StatCard` | Menampilkan satu kartu ringkasan angka | `label`, `value`, `subtitle` |
| `SearchBar` | Input pencarian serta filter kategori, status, dan favorit | `searchQuery`, `onSearchChange`, `category`, `onCategoryChange`, `status`, `onStatusChange`, `onlyFavorites`, `onToggleFavorites` |
| `ItemCard` | Menampilkan ringkasan item, status, favorit, dan link detail | `book`, `onToggleFavorite` |
| `ItemForm` | Form tambah/edit dengan controlled input dan validasi | `initialData`, `onSubmit`, `onCancel` |

- Pemilik state daftar: `App.jsx` melalui custom hook `useLocalStorage`.
- Setelah form disimpan: `ItemForm` memanggil callback `onSave`, lalu `App.jsx` memperbarui array state secara immutable (`map` saat edit, `[newItem, ...prev]` saat tambah) sehingga otomatis tersimpan ke `localStorage`.
- Hook yang dipakai: `useLocalStorage` (custom hook), serta `useState` dan `useEffect`.
- Angka ringkasan dan grafik dihitung dari: Array data koleksi lokal di `App.jsx` (total koleksi, sedang dibaca, selesai/favorit, dan jumlah buku per kategori di grafik Chart.js).

## Kriteria selesai
- [ ] Pengguna dapat menambah, melihat, mengedit, dan menghapus item.
- [ ] Perubahan tetap ada setelah refresh.
- [ ] Search, filter, detail, statistik, dan fitur favorit berfungsi.
- [ ] Loading/error API, input invalid, dan rute tidak valid bisa didemokan.
- [ ] Tampilan ponsel dan desktop sudah diuji.