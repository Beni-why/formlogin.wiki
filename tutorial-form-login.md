1.pertama kita download framework CodeIgniter di halaman resmi melalui link : https://codeigniter.com/ seperti tampilan berikut :

![1](https://user-images.githubusercontent.com/62318591/86693013-8034d580-c034-11ea-87e5-755d7d251c0b.png)

2.kemudian klik download,setelah itu ekstrak file yang sudah kita download tadi ke dalam folder form_login yang ada di folder htdocs,karena disini saya menggunakan Xampp.maka di dalam file yg kita download ada folder dan file file seperti berikut :

![2](https://user-images.githubusercontent.com/62318591/86693015-80cd6c00-c034-11ea-929b-bf3dd8235327.png)

3.kemudian hidupkan xampp,namun di codeIgniter 4 ini php servernya minimal versi 7.2,dan sini saya menggunakan versi 7.4.hidupkan xampp seperti berikut:

![3](https://user-images.githubusercontent.com/62318591/86693021-82972f80-c034-11ea-8277-3d23c94d9ec5.png)

4.setelah itu kita cek instalasi maka masuk ke folder form+login kemudian cmd,dan tambahkan perintah C:\xampp\php\php spark serve seperti berikut :

![4](https://user-images.githubusercontent.com/62318591/86693032-8460f300-c034-11ea-8505-4f713191c541.png)

Setelah itu kita bisa mengaksesnya melalui http://localhost:8080

5.kemudian kita membuat tampilan awal halaman di folder App/view kita kasih nama login.php kemudian masukan kode seperti berikut :

![5](https://user-images.githubusercontent.com/62318591/86693038-85922000-c034-11ea-8734-38565a64ef5f.png)
![5a](https://user-images.githubusercontent.com/62318591/86693047-875be380-c034-11ea-82b3-869ae7b0a0bb.png)
![5b](https://user-images.githubusercontent.com/62318591/86693052-87f47a00-c034-11ea-9ce9-5720c10d54cd.png)

6.disini untuk header dan footer kita pisahkan agar nanti kita tidak menuliskannya berulang ulang,hanya kita panggil filenya saja,kita buat folder App/view/templates seperti berikut :

![6](https://user-images.githubusercontent.com/62318591/86693058-8925a700-c034-11ea-8079-f6d2735368ee.png)

Untuk headernya codingannya seperti berikut :

![6a](https://user-images.githubusercontent.com/62318591/86693067-8b880100-c034-11ea-9bbb-c3b3ac2209eb.png)

Untuk footernya :

![6b](https://user-images.githubusercontent.com/62318591/86693078-8dea5b00-c034-11ea-8bd1-a9d3c489c74e.png)

Kita buat file content yang isinya seperti berikut :

![6c](https://user-images.githubusercontent.com/62318591/86693083-8fb41e80-c034-11ea-80d4-00c94b769f12.png)

Selain itu kita juga buat file baru untuk menampung 3 file di atas,kita beri nama wrapper,untuk codingannya seperti berikut :

![6d](https://user-images.githubusercontent.com/62318591/86693090-90e54b80-c034-11ea-9394-918172fdaf1b.png)

7.selanjutnya kita akan membuat form login,pertama kita buat file user di folder App\controller kemudian masukan kode berikut :

![7](https://user-images.githubusercontent.com/62318591/86693091-917de200-c034-11ea-8806-750af4ccc0dd.png)

Untuk title sebagai judul halaman sedangkan untuk tampilnya tersebut memanggil login.php
Kemudian echo view untuk menampilkan semua file wrapper yang di dalamnya ada header,footer,content,sedangkan $data di gunakan untuk mengirimkan data ke wrapper.

8.jangan lupa konfigurasi di bagian folder App/Config/routernya seperti berikut :

![8](https://user-images.githubusercontent.com/62318591/86693097-92af0f00-c034-11ea-8d99-0983f844dd8a.png)

9.coba jalan kan di localhost dengan perintah http://localhost/form_login/ kemudian pilih public maka akan muncul tampilan seperti berikut :

![9](https://user-images.githubusercontent.com/62318591/86693111-95a9ff80-c034-11ea-97ae-16e4a97dd250.png)

10.setelah itu kita akan membuat database untuk menamping dari akun yang sudah mendaftarkan diri ke situs ini,pertama kita buka http://localhost/phpmyadmin/ 

![10](https://user-images.githubusercontent.com/62318591/86693117-9773c300-c034-11ea-8efa-0eff62568039.png)

11.kemudian klik baru – kemudian buat databasenya,beri nama praktikum,buat tabel user seperti berikut :

![11](https://user-images.githubusercontent.com/62318591/86693125-993d8680-c034-11ea-8527-09096d9926df.png)

12.kemudian kita konfigurasi di bagian folder App/config/app.php ,di bagian baseURLnya kita ganti seperti berikut :

![12](https://user-images.githubusercontent.com/62318591/86693134-9b9fe080-c034-11ea-9b82-ea29d4f4481a.png)

Urlnya kita copy dari alamat web kita,sedangkan indexpage kita kososngkan.

13.selanjutnya kita konfigurasu databasenya di folder App/config/database.php

![13](https://user-images.githubusercontent.com/62318591/86693137-9c387700-c034-11ea-9bb0-09a62febea89.png)

Hostname nya localhost,usernamenya root,passwordnya kita kosongkan,databasenya kita mengarah ke database yang sudah kita buat,yaitu praktikum.

14.jangan lupa file env kita rubah seperti berikut :

![14](https://user-images.githubusercontent.com/62318591/86693141-9d69a400-c034-11ea-99e9-c745d098cea6.png)

Environmentnya kita ganti development kemudian save dengan nama .env

15.kemudian kita akan membuat peringatan atau alert apabila kita login menggunakan email yang tidak terdaftar atau passwordnya tidak terdaftar maka ada peringatan email atau password tidak terdaftar dan halaman web tetap berada di tampilan yang sama,pertama kita tambahkan codingan pengecekan ke database di file login.php ,untuk codingannya seperti berikut :

![15](https://user-images.githubusercontent.com/62318591/86693145-9e9ad100-c034-11ea-81b2-8667271298a5.png)

16.kita buat file koneksi.php yang isinya seperti berikut :

![16](https://user-images.githubusercontent.com/62318591/86693155-a0649480-c034-11ea-84c3-1bfde1577127.png)

17.kita coba masuk dengan email yang belum kita daftarkan maka akan muncul peringatan seperti berikut :

![17](https://user-images.githubusercontent.com/62318591/86693164-a195c180-c034-11ea-9283-d71837249407.png)

Maka akan muncul peringatan seperti di atas.

18.kita coba untuk inputkan manual email dan password di database kita seperti berikut :
 
![18](https://user-images.githubusercontent.com/62318591/86693170-a35f8500-c034-11ea-99ca-9f9b54a31cbe.png)

19.kemudian kita login menggunakan email yang sudah terdaftar di atas maka akan tampil seperti berikut :

![19](https://user-images.githubusercontent.com/62318591/86693178-a5294880-c034-11ea-90be-2dbc1a384d7d.png)

Disini jika sudah berhasil masuk maka kita arahkan ke file index.html,untuk codingan di index html bisa kalian vareasi sesuka hati saja.Untuk letak file index.html nya berada di folder public.

20.setelah itu kita akan coba untuk membuat register,agar kita bisa mendaftarkan email tanpa harus menginputkan manual ke database,pertama kita buat fiile register di folder view seperti berikut :

![20](https://user-images.githubusercontent.com/62318591/86693184-a65a7580-c034-11ea-8ac7-2ae5dfa728be.png)
![20a](https://user-images.githubusercontent.com/62318591/86693195-a8bccf80-c034-11ea-98b3-e9a7794b3137.png)
![20b](https://user-images.githubusercontent.com/62318591/86693206-aa869300-c034-11ea-907f-8e3dc82b002b.png)

21.kemudian kita buat file M_User pada folder model,untuk codingannya seperti berikut :

![21](https://user-images.githubusercontent.com/62318591/86693212-abb7c000-c034-11ea-9252-dc05cfd19432.png)

22.kemudian kita buka file user yang ada di controller kemudian tambahkan codingan seperti berikut :

![22](https://user-images.githubusercontent.com/62318591/86693215-ac505680-c034-11ea-8453-d4993e8e5e10.png)

Ini nanti jika sudah terdaftar maka akan muncul pemberitahuan registrasi berhasil.

23.kita coba daftar :

![23](https://user-images.githubusercontent.com/62318591/86692996-7c08b800-c034-11ea-8b33-5ffdee10206f.png)

Maka jika kita klik daftar dan sudah berhasil maka akan muncul tampilan seperti berikut :

![23a](https://user-images.githubusercontent.com/62318591/86693005-7e6b1200-c034-11ea-967e-469b17021eb3.png)

24.selanjutnya coba kita cek di database apakah sudag terdaftar atau belum :

![24](https://user-images.githubusercontent.com/62318591/86693008-7f9c3f00-c034-11ea-85a5-e0a190976657.png)

Nah maka jika sudah register maka sudah otomatis masuk ke database.









