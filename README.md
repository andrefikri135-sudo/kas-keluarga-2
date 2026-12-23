# Kas Keluarga

Aplikasi keuangan rumah tangga (PWA) yang berjalan offline. Tanpa backend, cloud, atau CDN.

## Coba di komputer
    python3 serve.py
Buka http://localhost:8080. Jangan membuka index.html langsung (file://), aplikasi tidak akan jalan.

## Pasang di Android
Service Worker dan instalasi PWA mewajibkan HTTPS. Unggah seluruh isi folder ini ke hosting statis (hanya file aplikasi; data keuangan tidak pernah dikirim):

- **Netlify**: masuk ke app.netlify.com/drop, seret folder `kas`.
- **GitHub Pages**: buat repository, unggah isi folder, lalu Settings > Pages > Deploy from a branch.

Lalu di HP Android:
1. Buka alamat HTTPS tersebut di Chrome (perlu internet sekali ini saja).
2. Tunggu tulisan **Siap offline** di bagian atas.
3. Menu ⋮ > **Tambahkan ke layar utama** / **Instal aplikasi**.
4. Aktifkan mode pesawat, buka dari ikon, pastikan tetap jalan.

Data terikat pada alamat web. Jika pindah alamat, simpan backup dulu lalu pulihkan di alamat baru.

## Cara pakai singkat
- Tombol **+** (Dashboard/Transaksi): catat pemasukan, pengeluaran, atau transfer.
- Ikon pengaturan (kanan atas): akun, kategori, backup/restore, CSV, tema, pembatasan saldo negatif.
- Lakukan backup JSON rutin, simpan salinannya di luar HP.

## Aturan perhitungan
- Saldo akun = saldo awal + pemasukan − pengeluaran ± transfer (semua tanggal, termasuk yang bertanggal ke depan).
- Transfer tidak dihitung sebagai pemasukan/pengeluaran.
- Persentase tabungan = (pemasukan − pengeluaran) ÷ pemasukan.
- Sisa anggaran memakai anggaran bulanan bila diisi; bila tidak, jumlah anggaran kategori.
- Peringatan muncul pada 80% dan saat terlampaui.
- Dana target tabungan adalah catatan alokasi, tidak mengubah saldo akun.
- Minggu dihitung Senin sampai Minggu.
- Menghapus kategori memindahkan transaksinya ke "lainnya". Akun yang punya transaksi tidak bisa dihapus.

## Struktur kode
    index.html, css/styles.css, manifest.json, sw.js, serve.py
    js/app.js        navigasi, form, aksi
    js/views.js      tampilan halaman
    js/ui.js         komponen (sheet, toast, grafik)
    js/db.js         IndexedDB dan transaksi atomik
    js/calc.js       perhitungan murni, CSV
    js/validate.js   validasi backup
    vendor/          Chart.js (lokal)
    icons/, tests/

## Database IndexedDB `kas-keluarga` (versi 1)
| Store | Key | Isi |
|---|---|---|
| accounts | id | name, type (tunai/bank/ewallet/tabungan), initial |
| categories | id | name, type (income/expense) |
| transactions (indeks: date) | id | date, type (income/expense/transfer), amount, categoryId, accountId, toAccountId, note, createdAt |
| budgets | id = bulan\|categoryId | month, categoryId (atau TOTAL), amount |
| goals | id | name, target, date |
| goalEntries | id | goalId, amount (+/−), date |
| settings | key | theme, preventNegative, lastBackup |

Saldo tidak disimpan, selalu dihitung dari transaksi. Nominal berupa bilangan bulat rupiah.

## Pengembangan
- Uji perhitungan: `node --test tests/*.test.js`
- Uji browser: lihat baris pertama `tests/e2e.mjs`
- Setiap mengubah file, naikkan `VERSION` di `sw.js`, lalu tutup dan buka ulang aplikasi.
