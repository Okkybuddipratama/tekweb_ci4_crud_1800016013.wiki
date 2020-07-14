**Membuat Aplikasi CRUD dengan codeigniter 4**

Dikarenakan menyambung project sebelumnya disini kita akan menggunkan folder pada project kemarin hanya saja kita akan membuat file baru pada model,view dan controller project sebelumnya:https://github.com/Okkybuddipratama/tekweb_ci4_1800016013
***


1.Membuka pada Terminal / Command Prompt seperti dibawah ini dan Jangan  lupa menyalakan XAMPP untuk menjalankan CodeIgniter4


<img width="427" alt="1" src="https://user-images.githubusercontent.com/62320636/87423088-f07ac280-c603-11ea-873f-eb61ffc4e080.PNG">

2.Membuat table baru pada database yang kita gunakan pada project kemarin dengan nama table "akun" sebagai penyimpan data dari CRUD yang akan kita buat,https://github.com/Okkybuddipratama/tekweb_ci4_1800016013


<img width="949" alt="0" src="https://user-images.githubusercontent.com/62320636/87423335-549d8680-c604-11ea-9c73-211a52a72cd8.PNG">

3.Tahap ini untuk membuat CRUD dengan Codeigniter4 saya menggunakan Bootstrap dan Jquery Link ada dibawah ini:

- https://getbootstrap.com/docs/4.4/getting-started/download/
- https://code.jquery.com/jquery-3.4.1.min.js


4.Selanjutnya membuat file pada models dengan nama User_models.php seperti dibawah ini lalu masukan script kode berikut ,pada script kode "akun" itu merupakan nama table pada database


<img width="165" alt="2" src="https://user-images.githubusercontent.com/62320636/87424702-99c2b800-c606-11ea-8c71-f5ec4e54f554.PNG">


<img width="577" alt="2 1" src="https://user-images.githubusercontent.com/62320636/87424717-a2b38980-c606-11ea-8b26-613116b82013.PNG">



* Model, digunakan jika kita ingin menambahkan model alternative kedalam controller

5.Lalu membuat file pada controller, controller berperan mengirimkan parameter, menangani inputan form, mengatur view dan model, mengaktifkan library dan helper codeIgniter dan sebagainya dalam membangun aplikasi menggunakan framework PHP codeIgniter. saya menggunakan nama"User_login.php dan akun.php 


<img width="170" alt="3" src="https://user-images.githubusercontent.com/62320636/87424979-1f466800-c607-11ea-8cb8-a05aafaab2b4.PNG">


<img width="511" alt="3 1" src="https://user-images.githubusercontent.com/62320636/87424991-23728580-c607-11ea-8634-dd958916c3f7.PNG">


<img width="475" alt="3 2" src="https://user-images.githubusercontent.com/62320636/87425009-2a999380-c607-11ea-89f5-bb0aea24c64f.PNG">



6.Tahap selanjutnya adalah membuat file pada view  informasi yang di tampilkan kepada User disini saya memberi nama User_view.php


<img width="170" alt="5" src="https://user-images.githubusercontent.com/62320636/87425360-b1e70700-c607-11ea-9b05-a99d33a45863.PNG">


<img width="710" alt="5 1" src="https://user-images.githubusercontent.com/62320636/87425386-bd3a3280-c607-11ea-9214-7e99592a4d03.PNG">


<img width="705" alt="5 2 2" src="https://user-images.githubusercontent.com/62320636/87425389-c1665000-c607-11ea-94d1-c45f2c2308de.PNG">


<img width="701" alt="5 3" src="https://user-images.githubusercontent.com/62320636/87425401-c5926d80-c607-11ea-8e2b-7fb279d564eb.PNG">


<img width="712" alt="5 4" src="https://user-images.githubusercontent.com/62320636/87425410-c925f480-c607-11ea-8396-93b525d0d199.PNG">


<img width="375" alt="5 5" src="https://user-images.githubusercontent.com/62320636/87425421-cd521200-c607-11ea-8911-e21f5a397986.PNG">



7.Selanjutnya adalah dengan menghubungkan antara login dengan tampilan CRUD ,ketika user klik menu login maka akan masuk ketampilan CRUD ,cara menghubungkannya adala dengan membuka pada conttrollers pada file login ubahalah sebagai berikut 


<img width="578" alt="10" src="https://user-images.githubusercontent.com/62320636/87425667-45203c80-c608-11ea-9002-c66aea3a11b2.PNG">

8.Maka hasil tampilannya akan sebagai berikut:


* User Melakukan Login


<img width="960" alt="0 1" src="https://user-images.githubusercontent.com/62320636/87425787-71d45400-c608-11ea-8a07-489a4bc790ae.PNG">


* Masuk ke tampilan CRUD
 

<img width="960" alt="0 2" src="https://user-images.githubusercontent.com/62320636/87425831-84e72400-c608-11ea-82d8-1b91a1d1a667.PNG">


* Ketika user ingin menambahkan data akan terlihat seperti ini:


<img width="378" alt="0 3" src="https://user-images.githubusercontent.com/62320636/87425884-9cbea800-c608-11ea-8153-99d1dc9c2c91.PNG">


* Data pun akan tertambah otomatis ditampilan CRUD maupun di Database


<img width="959" alt="0 4" src="https://user-images.githubusercontent.com/62320636/87425924-acd68780-c608-11ea-84e3-3d0750704d8b.PNG">


<img width="433" alt="0 5" src="https://user-images.githubusercontent.com/62320636/87425972-bd86fd80-c608-11ea-978e-b128e99a8db7.PNG">



* Ketika User ingin mengedit data tersebut maka akan tampil seperti ini:


<img width="379" alt="0 6" src="https://user-images.githubusercontent.com/62320636/87426032-d7284500-c608-11ea-9cfc-076b0a6fa96d.PNG">




* Data pada tampilan CRUD akan berubah sesuai dengan user ketikan dan pada databasenya juga


<img width="960" alt="0 7" src="https://user-images.githubusercontent.com/62320636/87426077-ec04d880-c608-11ea-842d-841968e9032e.PNG">




<img width="408" alt="0 8" src="https://user-images.githubusercontent.com/62320636/87426111-f4f5aa00-c608-11ea-927e-5492b316f425.PNG">



* Jika user akan menghapus data tersebut maka akan memunculkan peringatan (alert) 


<img width="553" alt="0 9" src="https://user-images.githubusercontent.com/62320636/87426282-240c1b80-c609-11ea-9890-d0ea1a6a008c.PNG">


* Ketika User menghapus data maka  data pun akan terapus pada tampilan CRUD begitupun Didatabasenya


<img width="960" alt="0 10" src="https://user-images.githubusercontent.com/62320636/87426363-40a85380-c609-11ea-9f6e-7b0ed5fb510a.PNG">




<img width="408" alt="0 11" src="https://user-images.githubusercontent.com/62320636/87426377-44d47100-c609-11ea-9ac2-b2c34d578787.PNG">
