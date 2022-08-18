## Left Join
Perhatikan dua table berikut ini.

![image](https://user-images.githubusercontent.com/94034809/185305103-c34338fe-dbf6-4767-bc1a-c2945a53b678.png)

Jika table kurs dikenakan operasi LEFT JOIN dengan table nilai_kurs dengan kondisi kurs.id = nilai_kurs.kurs_id. Ada berapa row yang akan dihasilkan?

JAWABAN

* 4 row
* `5 row`
* 20 row
* 1 row

## Right Join
Perhatikan dua table berikut ini.

![image](https://user-images.githubusercontent.com/94034809/185305210-cfaab174-b2a1-462f-932b-d180d1826b09.png)

Jika table kurs dikenakan operasi RIGHT JOIN dengan table nilai_kurs dengan kondisi kurs.id = nilai_kurs.kurs_id. Ada berapa row yang akan dihasilkan?

JAWABAN

* 4
* `5`
* 6
* 20

## Kesamaan 2 statement SQL

![image](https://user-images.githubusercontent.com/94034809/185305434-5b807ce6-8a3f-49d8-a943-a85e10473712.png)

Mengacu pada kedua table di atas, manakah perintah SQL yang akan mengeluarkan hasil yang sama dengan perintah SQL berikut:

SELECT * FROM table1 WHERE nama = 'Cyntia' OR nama = 'Rheny'

JAWABAN

* SELECT * FROM table1 WHERE nama = 'Cyntia' AND nama = 'Rheny'
* `SELECT * FROM table1 WHERE nama IN ('Cyntia', 'Rheny')`
* SELECT * FROM table1 WHERE nama LIKE ('Cyntia', 'Rheny')
* `SELECT * FROM table1 WHERE nama LIKE 'Cyntia' OR nama LIKE 'Rheny'`

## Union

![image](https://user-images.githubusercontent.com/94034809/185305634-4a0a5cce-7de6-4ab4-9804-81a3cd6d68fa.png)

Perintah SQL berikut akan menghasilkan berapa row?

SELECT nama FROM table1
UNION
SELECT nama FROM table2

JAWABAN

* 4
* 5
* `6`
* 25

## Inner Join

![image](https://user-images.githubusercontent.com/94034809/185305714-3dfd4d3b-fe88-47c5-b513-feb7c31bb34b.png)

Perintah SQL berikut akan menghasilkan berapa row?

SELECT * FROM table1
INNER JOIN table2 ON table2.nama = table1.nama

JAWABAN

* `4`
* 5
* 6
* 25

## Produk DQLab Mart

![image](https://user-images.githubusercontent.com/94034809/185305805-fc47d8e9-50ed-44cc-be77-3925f8731814.png)

Mengacu pada table ms_produk, tampilkan daftar produk yang memiliki harga antara 50.000 and 150.000.

Nama kolom yang harus ditampilkan: no_urut, kode_produk, nama_produk, dan harga.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query :

`SELECT * `

`FROM ms_produk `

`WHERE harga > 50000 AND harga < 150000;`

## Thumb drive di DQLab Mart

![image](https://user-images.githubusercontent.com/94034809/185306173-7fe4a7f9-1738-480c-9682-1105cf7040c2.png)

Tampilkan semua produk yang mengandung kata Flashdisk.

Nama kolom yang harus ditampilkan: no_urut, kode_produk, nama_produk, dan harga.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query :

`SELECT * `

`FROM ms_produk `

`WHERE nama_produk LIKE '%Flashdisk%';`

## Pelanggan Bergelar

![image](https://user-images.githubusercontent.com/94034809/185306352-4f4a92bb-793f-416e-b894-484f646b0632.png)

Tampilkan hanya nama-nama pelanggan yang hanya memiliki gelar-gelar berikut: S.H, Ir. dan Drs.

Nama kolom yang harus ditampilkan: no_urut, kode_pelanggan, nama_pelanggan, dan alamat.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query : 

`SELECT * `

`FROM ms_pelanggan `

`WHERE nama_pelanggan LIKE '%S.H.%' `

`OR nama_pelanggan LIKE '%Ir.%' `

`OR nama_pelanggan LIKE '%Drs.%';`

## Mengurutkan Nama Pelanggan

![image](https://user-images.githubusercontent.com/94034809/185306597-faf79eb0-d8be-48d7-8b1d-523a3cdd960f.png)

Tampilkan nama-nama pelanggan dan urutkan hasilnya berdasarkan kolom nama_pelanggan dari yang terkecil ke yang terbesar (A ke Z).

Nama kolom yang harus ditampilkan: nama_pelanggan.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query :

`SELECT nama_pelanggan `

`FROM ms_pelanggan `

`ORDER BY nama_pelanggan;`

## Mengurutkan Nama Pelanggan Tanpa Gelar

![image](https://user-images.githubusercontent.com/94034809/185306707-0500be5c-c3a6-45ee-a926-39e665cf8ef7.png)

Tampilkan nama-nama pelanggan dan urutkan hasilnya berdasarkan kolom nama_pelanggan dari yang terkecil ke yang terbesar (A ke Z), namun gelar tidak boleh menjadi bagian dari urutan. Contoh: Ir. Agus Nugraha harus berada di atas Heidi Goh.

Nama kolom yang harus ditampilkan: nama_pelanggan.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query : 

`SELECT nama_pelanggan `

`FROM ms_pelanggan `

`ORDER BY SUBSTRING_INDEX(nama_pelanggan, '. ', -1);`

## Nama Pelanggan yang Paling Panjang

![image](https://user-images.githubusercontent.com/94034809/185306790-06452156-151d-477b-a6dd-18a631254671.png)

Tampilkan nama pelanggan yang memiliki nama paling panjang. Jika ada lebih dari 1 orang yang memiliki panjang nama yang sama, tampilkan semuanya.

Nama kolom yang harus ditampilkan: nama_pelanggan.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query :

`SELECT nama_pelanggan FROM ms_pelanggan `

`WHERE LENGTH(nama_pelanggan) IN (SELECT MAX(LENGTH(nama_pelanggan)) `

`FROM ms_pelanggan);`

## Nama Pelanggan yang Paling Panjang dengan Gelar

![image](https://user-images.githubusercontent.com/94034809/185306905-ed37a724-75fd-464a-b10e-45e0fdd3d293.png)

Tampilkan nama orang yang memiliki nama paling panjang (pada row atas), dan nama orang paling pendek (pada row setelahnya). Gelar menjadi bagian dari nama. Jika ada lebih dari satu nama yang paling panjang atau paling pendek, harus ditampilkan semuanya.

Nama kolom yang harus ditampilkan: nama_pelanggan.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query :

`SELECT nama_pelanggan `

`FROM ms_pelanggan `

`WHERE LENGTH(nama_pelanggan) IN (SELECT MAX(LENGTH(nama_pelanggan)) FROM ms_pelanggan)`

`OR LENGTH(nama_pelanggan) IN (SELECT MIN(LENGTH(nama_pelanggan)) FROM ms_pelanggan) `

`ORDER BY LENGTH(nama_pelanggan) DESC;`

## Kuantitas Produk yang Banyak Terjual

![image](https://user-images.githubusercontent.com/94034809/185307253-67504df3-f3d7-488b-94f7-f998cd870aab.png)

Tampilkan produk yang paling banyak terjual dari segi kuantitas. Jika ada lebih dari 1 produk dengan nilai yang sama, tampilkan semua produk tersebut.

Nama kolom yang harus ditampilkan: kode_produk, nama_produk,total_qty.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query :

`SELECT ms_produk.kode_produk, ms_produk.nama_produk, SUM(tr_penjualan_detail.qty) AS total_qty`

`FROM ms_produk`

`INNER JOIN tr_penjualan_detail`

`ON ms_produk.kode_produk = tr_penjualan_detail.kode_produk`

`GROUP BY ms_produk.kode_produk, nama_produk`

`HAVING total_qty = 7;`

## Pelanggan Paling Tinggi Nilai Belanjanya

![image](https://user-images.githubusercontent.com/94034809/185307497-b0a7f28b-fe51-47cd-a265-69162b462702.png)

Siapa saja pelanggan yang paling banyak menghabiskan uangnya untuk belanja? Jika ada lebih dari 1 pelanggan dengan nilai yang sama, tampilkan semua pelanggan tersebut.

Nama kolom yang harus ditampilkan: kode_pelanggan, nama_pelanggan, total_harga.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query :

`SELECT ms_pelanggan.kode_pelanggan, ms_pelanggan.nama_pelanggan,` 

`SUM(tr_penjualan_detail.qty * tr_penjualan_detail.harga_satuan) AS total_harga`

`FROM ms_pelanggan`

`INNER JOIN tr_penjualan`

`ON ms_pelanggan.kode_pelanggan = tr_penjualan.kode_pelanggan`

`INNER JOIN tr_penjualan_detail`

`ON tr_penjualan.kode_transaksi = tr_penjualan_detail.kode_transaksi`

`GROUP BY ms_pelanggan.kode_pelanggan, ms_pelanggan.nama_pelanggan`

`ORDER BY total_harga DESC LIMIT 1;`

## Pelanggan yang Belum Pernah Berbelanja

![image](https://user-images.githubusercontent.com/94034809/185308543-35f8b93e-3519-4d09-963c-fa8d4f213223.png)

Tampilkan daftar pelanggan yang belum pernah melakukan transaksi.

Nama kolom yang harus ditampilkan: kode_pelanggan, nama_pelanggan, alamat.

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

code : 

`SELECT kode_pelanggan, nama_pelanggan, alamat`

`FROM ms_pelanggan`

`WHERE kode_pelanggan `

`NOT IN (SELECT kode_pelanggan FROM tr_penjualan);`

## Transaksi Belanja dengan Daftar Belanja lebih dari 1

![image](https://user-images.githubusercontent.com/94034809/185308688-89a4dd8a-fdce-4e85-ba45-5cf800dd4a18.png)

Tampilkan transaksi-transaksi yang memiliki jumlah item produk lebih dari 1 jenis produk. Dengan lain kalimat, tampilkan transaksi-transaksi yang memiliki jumlah baris data pada table tr_penjualan_detail lebih dari satu.

Nama kolom yang harus ditampilkan:  kode_transaksi, kode_pelanggan, nama_pelanggan, tanggal_transaksi, jumlah_detail

Semua table di atas sudah tersedia, Anda tinggal menulis query Anda dalam Code Editor.

query :

`SELECT tr_penjualan.kode_transaksi, tr_penjualan.kode_pelanggan, ms_pelanggan.nama_pelanggan, tr_penjualan.tanggal_transaksi, `

`COUNT(tr_penjualan_detail.qty) AS jumlah_detail`

`FROM tr_penjualan`

`INNER JOIN ms_pelanggan`

`ON tr_penjualan.kode_pelanggan = ms_pelanggan.kode_pelanggan`

`INNER JOIN tr_penjualan_detail`

`ON tr_penjualan.kode_transaksi = tr_penjualan_detail.kode_transaksi`

`GROUP BY tr_penjualan.kode_transaksi, tr_penjualan.kode_pelanggan, ms_pelanggan.nama_pelanggan, tr_penjualan.tanggal_transaksi`

`HAVING jumlah_detail > 1;`