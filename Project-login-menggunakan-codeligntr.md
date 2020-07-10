CodeIgniter4 CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP.
 Tujuan framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka yang sederhana dan struktur logis untuk mengakses pustaka. 
CI memungkinkan pengembang fokus pada proyek dengan meminimalkan penulisan kode yang diperlukan.



    >Membuat Login Form dengan CodeIgniter 4



 1.pertama instal CodeIgniter dengan mengekstrak file CI yang sudah didownload dan dipindahkan ke file htdocs yang berada di xampp.
 CI 4 dilengkapi dengan web server bawaan, untuk menjalankan gunakan command line console masuk ke folder aplikasi anda, misalnya (C:\xampp\htdocs\ci) kemudian tuliskan perintah: php spark serve, jika sudah terinstal akan seperti gambar dibaha ini. 

![image](https://user-images.githubusercontent.com/62324153/87151504-2c4d1980-c2de-11ea-9728-f5ede9199f8e.png)

2.Untuk melihat apakah sudah terinstal atau belum menggunakan cmd dengan perintah seperti berikut :

![image](https://user-images.githubusercontent.com/62324153/87151622-60c0d580-c2de-11ea-9ed4-25f56b211aef.png)

3.Kemudian membuat database yang akan digunakan pada pembuatan form, 
caranya dengan menghidupkan xampp lalu akse https://localhost/phpmyadmin, lalu buat database seperti kebutuhan form, seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62324153/87151927-efcded80-c2de-11ea-8e44-16907b4b0601.png)

 4.masuk kedalam folder yang kita ekstrak tadi, pada kali ini folder saya , saya beri nama CI4. Kemudian kita buka folder tersebut pada teks/kode editor. Pada kali ini folder yang kita gunakan adalah app. Sebelum lanjut lebih dalam pada pembuatan form kita hubungkan dulu antara database dengan projek form kita dengan cara masuk pada folder app/config/database.php. sesuaikan database dg nama database yang kita buat , pada username diisi dengan root.

![image](https://user-images.githubusercontent.com/62324153/87152078-3a4f6a00-c2df-11ea-92c6-1c07ff09d801.png)

 5.membuat models, dengan cara klik kanan pada folder model lalu new file

![image](https://user-images.githubusercontent.com/62324153/87152181-6e2a8f80-c2df-11ea-9610-5439da6b8206.png)

 6.membuat controller untuk login dengan cara klik kanan pada folder controller lalu new file , kali ini file saya beri nama login.php kemudian masukkan kode seperti dibawah ini :

![image](https://user-images.githubusercontent.com/62324153/87152262-94e8c600-c2df-11ea-891c-812c897335f8.png)


7.mem buat user form nya pada folder view , user form adalah tampilan form yang akan ditampilkam , buat kode seperti dibawah ini:

![image](https://user-images.githubusercontent.com/62324153/87152327-b2b62b00-c2df-11ea-924b-86395237fa59.png)

 8.kita buat method login dan logout , yaitu dengan memasukkan kode seperti yang saya tandai dibawah ini

![image](https://user-images.githubusercontent.com/62324153/87152453-e729e700-c2df-11ea-924b-577ee0340a5e.png)

![image](https://user-images.githubusercontent.com/62324153/87152501-045eb580-c2e0-11ea-96af-ef2f64c12566.png)

9.lalu masukan mode seperidibawah ini pada login.php pada folder controler

![image](https://user-images.githubusercontent.com/62324153/87152610-396b0800-c2e0-11ea-8e0a-6df52fbd430e.png)

10.Tampilan Setelah semua selesai dan tampilan ketika melakukan masuk dengan email yang salah.

![image](https://user-images.githubusercontent.com/62324153/87152682-5c95b780-c2e0-11ea-8837-22951e2e9a61.png)

![image](https://user-images.githubusercontent.com/62324153/87152722-68817980-c2e0-11ea-9150-a0f59c1567c3.png)


11.Tampilan setelah login SUkses

![image](https://user-images.githubusercontent.com/62324153/87152873-b0080580-c2e0-11ea-91eb-956817e9a08e.png)





 
