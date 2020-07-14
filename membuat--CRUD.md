Setelah kita membuat tampilan login,disini kita akan membuat tampilan CRUD (Create, Read, Update, dan Delete) data di basisdata.
1.Pertama kita akan menambahkan data baru,buat file Product_view.php di folder app\view
 
![1](https://user-images.githubusercontent.com/62318591/87379238-f8ae1000-c5b9-11ea-8e45-744d9dce2c65.png)

2.Kemudian tambahkan codingan update(edit) data pada file Product_view.php di folder app\view 
 
![2](https://user-images.githubusercontent.com/62318591/87379241-f9df3d00-c5b9-11ea-9a2f-5c520595af97.png)

3.Selanjutnya tambahkan codingan delete pada file Product_view.php di folder app\view 
 
![3](https://user-images.githubusercontent.com/62318591/87379243-fb106a00-c5b9-11ea-9448-7ebe28594088.png)

4.tambahkan fungsi seperti berikut di bagian bawah Product_view.php di folder app\view
 
![4](https://user-images.githubusercontent.com/62318591/87379248-fcda2d80-c5b9-11ea-9104-0096101a10af.png)

5.selanjunya kita akan membuat controller di folder app\controller,yaitu ada 3 controller yaitu save,update,dan delete.
Fungsi edit untuk menampilkan form untuk mengedit data, dan fungsi update untuk mengupdate data dari form ke database.

![5](https://user-images.githubusercontent.com/62318591/87379251-fea3f100-c5b9-11ea-9b0b-04fa3050acb1.png)
 
6.kemudian kita buat Modelnya,buat file product_model.php kemudian fungsi saveproduct,update product dan delete product seperti berikut :
 
![6](https://user-images.githubusercontent.com/62318591/87379256-ffd51e00-c5b9-11ea-98cd-c7293c98416f.png)

7.selanjutnya kita akan membuat tampilan home,tambahkan codingan seperti berikut pada product_view.php sehingga menjadi seperti berikut :
 ![7](https://user-images.githubusercontent.com/62318591/87379261-02d00e80-c5ba-11ea-9755-f1c9a4b58d1b.png)
![7a](https://user-images.githubusercontent.com/62318591/87379264-0499d200-c5ba-11ea-8265-a82910765e7f.png)
![7b](https://user-images.githubusercontent.com/62318591/87379267-05caff00-c5ba-11ea-951d-413176ac18f8.png)
![7c](https://user-images.githubusercontent.com/62318591/87379270-06fc2c00-c5ba-11ea-946f-a523ad24f78f.png)
![7d](https://user-images.githubusercontent.com/62318591/87379198-e92ec700-c5b9-11ea-9989-ce6fb1ab9cdf.png)
  
Gambar di atas merupakan tampilan lengkap pada file product_view.php
8.selanjutnya kita juga tambahkan controller untuk menampilkan data seperti berikut :
 
![8](https://user-images.githubusercontent.com/62318591/87379206-eb912100-c5b9-11ea-98b4-ce481554e7c3.png)

Tampilan di atas merupakan tampilan lengkap di file controller.
9.tambahkan juga fungsi getproduct di file product_model seperti berikut :
 
![9](https://user-images.githubusercontent.com/62318591/87379209-ecc24e00-c5b9-11ea-844a-cfbe0b7046b9.png)

10.karena CRUD ini akan kita gabungkan dengan form_login yang sudah kita buat sebelumnya maka kita harus menggabungkan file CRUD ini ke dalam folder form_login seperi berikut :
 
![10](https://user-images.githubusercontent.com/62318591/87379213-ee8c1180-c5b9-11ea-96ec-dbe02cd2b5f4.png)

11.setelah itu kita harus mengubah link di bagian file login menjadi seperti berikut :
 
![11](https://user-images.githubusercontent.com/62318591/87379217-f055d500-c5b9-11ea-8abe-02d15c46bfeb.png)

Disini kita memanggil file product,dimana file product ini merupakan controller dari CRUD,baik itu menampilkan data,save,update dan delete.maka setelag kita berhasil login menggunakan email dan password yang sudah terdaftar maka otomatis kita akan menuju ke halaman home(CRUD) seperti berikut :
 
![11a](https://user-images.githubusercontent.com/62318591/87379219-f1870200-c5b9-11ea-90a8-65c54d0f50b4.png)

12.selanjutnya kita akan mencoba menambahkan data sekaligus melihat tampilan yang sudah kita buat.pertama klik tambah data maka akan muncul tampilan seperti berikut :
 
![12](https://user-images.githubusercontent.com/62318591/87379222-f2b82f00-c5b9-11ea-810f-b5db3d287d28.png)

13.masukan nama,email dan nomor hp sesuai dengan data,jika berhasil menambah data maka tampilannya akan berubah menjadi seperti berikut :
 
![13](https://user-images.githubusercontent.com/62318591/87379223-f350c580-c5b9-11ea-995c-770806987975.png)

14.kita akan mencoba mengubah atau edit data yang ada,klik edit maka akan muncul tampilan seperrti berikut :
 
![14](https://user-images.githubusercontent.com/62318591/87379227-f3e95c00-c5b9-11ea-8ec6-5f780ff11940.png)

15.kita akan mencoba mengedit email menjadi BeniWahyono@gmail.com jika berhasil maka tampilannya akan berubah menjadi seperti berikut :
 
![15](https://user-images.githubusercontent.com/62318591/87379231-f481f280-c5b9-11ea-982f-d25bbec58af9.png)

16.selanjutnya kita coba fungsi delete,klik Hapus maka akan munucl tampilan seperti berikut :
 
![16](https://user-images.githubusercontent.com/62318591/87379233-f5b31f80-c5b9-11ea-9bdd-7d27e41cdce9.png)

17.jika kita yakin untuk menghapus maka klik Ya dan tampilan CRUD akan berubah menjadi seperti berikut :
 
![17](https://user-images.githubusercontent.com/62318591/87379234-f6e44c80-c5b9-11ea-9889-1ee4698a04c3.png)








