# Disclaimer untuk Orang Pelupa!!
* Gunakan perintah **"!" + Tab** untuk membuat format html secara cepat.

# A. HTML
* HTML adalah **HyperText Markup Language**. Sebuah bahasa markah yang digunakan untuk membuat halaman website, atau untuk membuat struktur.
* Apa yang bisa di lakukan HTML & CSS ? yaitu memungkinkan kita membuat website yang statis. HTML digunakan untuk membuat struktur dihalaman website jika kita bayangkan di badan kita ada kulit, daging, dan didalamnya tulang. HTML ini di ibaratkan Tulang yaitu sebagai struktur/pondasi. Sedangkan CSS untuk menghiasi struktur yang sudah HTML buat, seperti mengubah warna, memberikan warna yang ada di dalam website.
* **< !DOCTYPE html>** adalah Text yang penting, fungsi nya untuk dokumen type guna memberitahukan kepada borwser/website tentang tipe dokumen kita adalah HTML.
* **<html></html>** adalah untuk menulis/membuat kode html, jadi sebelum menulis kode html wajib gunakan tag dulu.
* **<head></head>** adalah untuk menampung informasi tambahan tentang website, seperti title/judul website dll. Lalu di informasi tambahan itu ada apa aja?
* Yaitu ada tag **<meta charset="utf-8">** tag meta membutuhkan 1 atribut yaitu "utf-8".
* Atribut adalah informasi tambahan untuk tag yang posisi nya setelah nama tag, jika tag berdiri sendiri (1 kata saja) lalu jika ada 2 kata maka kata yang ke 2 disebut atribut, dan atribut bisa membutuhkan nilai atau juga tidak membutuhkan nilai.
* Content adalah sesuatu yang ada di tengah-tengah antara tag pembuka dan penutup, contoh **<html lang="id">disini contentnya>/html>**. Content ini yang akan tampil di website/browser.

* Tag <nap> untuk menampilkan menu menu di web.
 
## A.1. Heading
* Tag heading berfungsi untuk membuat judul di halaman website, ada beberapa ukuran yaitu dari **h1 - h6**

## A.2. Anchor Element
* Anchor Element adalah untuk membuat link, caranya cukup gunakan tag **<a></a>**.
* Anchor element membutuhkan atribut, nama atributnya adalah **"href"** yaitu untuk mengarahkan kita ke tujuan yang diinginkan.
* Untuk menghadapi masalah Link yang InLine yaitu memiliki 2 baris link yang sejajar, maka untuk mencegahnya gunakan tag **:<br>:** (break line),contohnya ada di source code html.
* Untuk menghadapi masalah Link yang saling menimpa di halaman Html kita buat, maka untuk mencegahnya gunakan atribut **"target="_blank"**. Contohnya kode ada di source code html.

## A.3. Image
* Ini adalah cara memasukan Image ke html, gunakan tag **"<img src="masukkan link image".
* Dan ada atribut ke 2, yaitu **"alt="masukan nama image">** ini berfungsi sebagai alternatif tag untuk menginformasikan ketika link tag img src tidak bisa di akses, nah alt ini akan mewakili atau membackup gambar tersebut jikalau terjadi error.
* Lalu untuk opsi ke 2 memasukkan gambar, yaitu dengan cara mendownload dulu gambarnya lalu save ke source code html. Selanjutnya baru masukan nama logo tersebut dengan formatnya ke **<img src="logo.png misalnya"**.  

## A.4. Table
* Cara membuat table cukup dengan **"<table>"**
* Lalu masukan baris, cukup dengan **"<tr>"** (table row).
* Selanjutnya memasukan kolom, cukup dengan **"<td>"**(table data) "harus di tag <tr>".
* Lalu tinggal masukan data nya apa.

## A.5. Text Form
* Cara membuat Text Form cukup dengan **"<form>"**
* Lalu masukan tag **"<input type ="text">" dengan type nya text seperti dicontoh.
* Karna di tag input banyak sekali type, jadi yg digunakan hanya text.
* Jadi Text From itu memungkinkan kita mengirim data ke server, nah mengirim data ke server itu kita memerlukan bahasa lain selain html dan css
* Yaitu bahasa pemrograman Server said.
* Selanjutnya untuk menambahkan text melayang di atas input, gunakan atribut **"placeholder="Masukan Nama">"**
* Selain itu kita bisa menambahkan judul diatasnya, gunakan **"Nama Lengkap :"** di belakang input.
* Kalau mau input nya di bagian bawah, cukup gunakan tag **"<br>"**
* gunakan tag **"<label>"** di from untuk seolah olah input dan nama tadi satu komponen(Ngegabung)
* Selanjutnya ada namanya Tag **"<select>"** untuk variasi data ke bottom, seperti data untuk laki-laki dan perempuan.
* Lalu jika ingin membuat CheckBox, gunakan tag input type **"CheckBox"** 

## A.6. Tag div
* Div singkatan dari division atau pengelompokkan.

# B. CSS
* Cascading StyleSheet fungsi nya untuk **menghiasi** komponen-komponen atau struktur-struktur yang ada di dalam HTML.