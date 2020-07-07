1.pertama kita download framework CodeIgniter di halaman resmi melalui link : https://codeigniter.com/ seperti tampilan berikut :

2.kemudian klik download,setelah itu ekstrak file yang sudah kita download tadi ke dalam folder form_login yang ada di folder htdocs,karena disini saya menggunakan Xampp.maka di dalam file yg kita download ada folder dan file file seperti berikut :

3.kemudian hidupkan xampp,namun di codeIgniter 4 ini php servernya minimal versi 7.2,dan sini saya menggunakan versi 7.4.hidupkan xampp seperti berikut:

4.setelah itu kita cek instalasi maka masuk ke folder form+login kemudian cmd,dan tambahkan perintah C:\xampp\php\php spark serve seperti berikut :

Setelah itu kita bisa mengaksesnya melalui http://localhost:8080
5.kemudian kita membuat tampilan awal halaman di folder App/view kita kasih nama login.php kemudian masukan kode seperti berikut :


 
6.disini untuk header dan footer kita pisahkan agar nanti kita tidak menuliskannya berulang ulang,hanya kita panggil filenya saja,kita buat folder App/view/templates seperti berikut :

Untuk headernya codingannya seperti berikut :

Untuk footernya :

Kiat buat file content yang isinya seperti berikut :

Selain itu kita juga buat file baru untuk menampung 3 file di atas,kita beri nama wrapper,untuk codingannya seperti berikut :

7.selanjutnya kita akan membuat form login,pertama kita buat file user di folder App\controller kemudian masukan kode berikut :

Untuk title sebagai judul halaman sedangkan untuk tampilnya tersebut memanggil login.php
Kemudian echo view untuk menampilkan semua file wrapper yang di dalamnya ada header,footer,content,sedangkan $data di gunakan untuk mengirimkan data ke wrapper.
8.jangan lupa konfigurasi di bagian folder App/Config/routernya seperti berikut :

9.coba jalan kan di localhost dengan perintah http://localhost/form_login/ kemudian pilih public maka akan muncul tampilan seperti berikut :

10.setelah itu kita akan membuat database untuk menamping dari akun yang sudah mendaftarkan diri ke situs ini,pertama kita buka http://localhost/phpmyadmin/ 

11.kemudian klik baru – kemudian buat databasenya,beri nama praktikum,buat tabel user seperti berikut :

12.kemudian kita konfigurasi di bagian folder App/config/app.php ,di bagian baseURLnya kita ganti seperti berikut :

Urlnya kita copy dari alamat web kita,sedangkan indexpage kita kososngkan.
13.selanjutnya kita konfigurasu databasenya di folder App/config/database.php

Hostname nya localhost,usernamenya root,passwordnya kita kosongkan,databasenya kita mengarah ke database yang sudah kita buat,yaitu praktikum.
14.jangan lupa file env kita rubah seperti berikut :

Environmentnya kita ganti development kemudian save dengan nama .env
15.kemudian kita akan membuat peringatan atau alert apabila kita login menggunakan email yang tidak terdaftar atau passwordnya tidak terdaftar maka ada peringatan email atau password tidak terdaftar dan halaman web tetap berada di tampilan yang sama,pertama kita tambahkan codingan pengecekan ke database di file login.php ,untuk codingannya seperti berikut :

16.kita buat file koneksi.php yang isinya seperti berikut :

17.kita coba masuk dengan email yang belum kita daftarkan maka akan muncul peringatan seperti berikut :

Maka akan muncul peringatan seperti di atas.
18.kita coba untuk inputkan manual email dan password di database kita seperti berikut :
 
19.kemudian kita login menggunakan email yang sudah terdaftar di atas maka akan tampil seperti berikut :

Disini jika sudah berhasil masuk maka kita arahkan ke file index.html,untuk codingan di index html bisa kalian vareasi sesuka hati saja.Untuk letak file index.html nya berada di folder public.
20.setelah itu kita akan coba untuk membuat register,agar kita bisa mendaftarkan email tanpa harus menginputkan manual ke database,pertama kita buat fiile register di folder view seperti berikut :


21.kemudian kita buat file M_User pada folder model,untuk codingannya seperti berikut :

22.kemudian kita buka file user yang ada di controller kemudian tambahkan codingan seperti berikut :

Ini nanti jika sudah terdaftar maka akan muncul pemberitahuan registrasi berhasil.
23.kita coba daftar :

Maka jika kita klik daftar dan sudah berhasil maka akan muncul tampilan seperti berikut :

24.selanjutnya coba kita cek di database apakah sudag terdaftar atau belum :

Nah maka jika sudah register maka sudah otomatis masuk ke database.


