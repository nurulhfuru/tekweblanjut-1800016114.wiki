Langkah-langkah dalam membuat aplikasi buku alamat menggunakan angular dan codeigniter adalah sebagai berikut :
1. Memulai Angular
   - Buka cmd dengan menekan ****win+r****. Pastikan Anda telah menginstal angular. Kemudian masukkan perintah ****ng new 
     buku-alamat****
     untuk membuat project baru. Perintah tersebut akan menghasilkan output ****"Would you like to add Angular 
     routing?"**** maka pilih ****y****. Dan untuk ****"Which stylesheet format would you like to use?"**** pilih 
     ****CSS****

     ![1 ng new buku alamat](https://user-images.githubusercontent.com/62320918/79226732-d3661480-7e99-11ea-9504-29766f5b3fd2.PNG)

   - Setelah itu masuk ke project yang telah dibuat dengan perintah ****cd buku-alamat****, lalu ****ng serve****

     ![2 cd, ng serve](https://user-images.githubusercontent.com/62320918/79226742-d7923200-7e99-11ea-882a-f4de5d710f72.PNG)

   - Kemudian buka ****http://localhost:4200/****, maka tampilannya seperti berikut

     ![3 localhost](https://user-images.githubusercontent.com/62320918/79226747-d8c35f00-7e99-11ea-963d-3dc3c53d6a99.PNG)

2. Memasang Template
   - Untuk memasukkan Material Design kedalam project angular masukkan perintah ****ng add @angular/material****. Lalu 
     pilih tema yang ada sesuai dengan yang diinginkan

     ![4 md](https://user-images.githubusercontent.com/62320918/79226750-d95bf580-7e99-11ea-8220-fb0faba57b25.PNG)

   - Setelah itu buka text editor seperti Visual Studio Code/lainnya untuk membuka folder ****src=>app**** yang berisi 
     ****app-routing-module.ts****, ****app.component.css****, ****app.component.html****, ****app.component.ts****, dan 
     ****app.module.ts**** dari project buku-alamat

     ![5 buka visual code](https://user-images.githubusercontent.com/62320918/79226753-da8d2280-7e99-11ea-99b1-70206a86a6d6.PNG)

   - Kemudian buka file ****app.module.ts**** dan masukkan kode program seperti berikut

     ![6 kode pertama](https://user-images.githubusercontent.com/62320918/79226756-db25b900-7e99-11ea-8c0c-3d9b9dba5a2b.PNG)

   - Memasukkan komponen desain pada file ****app.component.html****

     ![7 appcomp html](https://user-images.githubusercontent.com/62320918/79226758-dbbe4f80-7e99-11ea-846a-f6fb8172b604.PNG)

3. Membuat Toolbar
   - Tambahkan CSS pada file ****app.component.css****

     ![8 app comp css](https://user-images.githubusercontent.com/62320918/79226760-dc56e600-7e99-11ea-8975-6097246630a1.PNG)

   - Tambahkan modul komponen Button pada ****app.module.ts****

     ![9 tambahan button](https://user-images.githubusercontent.com/62320918/79226761-dcef7c80-7e99-11ea-9001-5474909dd129.PNG)

   - Tambahkan button pada ****app.component.html****

     ![10 fgnfgh](https://user-images.githubusercontent.com/62320918/79226765-deb94000-7e99-11ea-8866-a4127bb2e6dd.PNG)

4. Membuat Card Daftar Alamat
   - Memasukkan komponen ****Card****, ****List****, dan ****Icon**** kedalam file ****app.module.ts****

     ![11 tambahan card list icon](https://user-images.githubusercontent.com/62320918/79227176-79198380-7e9a-11ea-8228-48a85ba8a716.PNG)

   - Membuat desain card pada file ****app.component.html****. Gambar pada matListAvatar mengarah pada folder src/assets dengan kode program seperti yang saya blok pada gambar dibawah

     ![12 avatar](https://user-images.githubusercontent.com/62320918/79227187-7c147400-7e9a-11ea-9635-9bd64dc6b84e.PNG)

   - Menambahkan CSS pada file ****app.component.css****

     ![13 container csss](https://user-images.githubusercontent.com/62320918/79227190-7dde3780-7e9a-11ea-90b9-6023b633fe84.PNG)

   - Buka file ****app.module.ts**** dan masukkan kode program seperti berikut

     ![14 tambhan mat module menu](https://user-images.githubusercontent.com/62320918/79227193-7e76ce00-7e9a-11ea-8457-f98a6f0bb381.PNG)

   - Pada file ****app.component.html**** tambahkan kode seperti yang saya blok pada digambar dibawah

     ![15 appCompHtml tambahan detail edit delete](https://user-images.githubusercontent.com/62320918/79227197-7f0f6480-7e9a-11ea-9434-122947cf643d.PNG)

5. Dialog Penambahan Alamat
   - Tambahkan modul ****MatDialog****, ****MatFormField****, dan ****MatInput**** pada file ****app.module.ts****

     ![16 pada appmodults tambahan dialog field input](https://user-images.githubusercontent.com/62320918/79227200-7fa7fb00-7e9a-11ea-9458-a42be74ffb14.PNG)

   - Buka cmd (pastikan sudah berada dalam project buku-alamat) dan masukkan perintah ****ng generate component**** tambah 
     alamat untuk membuat beberapa file secara otomatis seperti berikut

     ![17 ng generate](https://user-images.githubusercontent.com/62320918/79227204-80d92800-7e9a-11ea-9a7b-22d08bd8283e.PNG)

   - Tambahkan kode baru pada file ****app.module.ts****

     ![18 entry comp pd modul ts](https://user-images.githubusercontent.com/62320918/79227205-80d92800-7e9a-11ea-9443-7a1871efe6cb.PNG)

   - Pada file ****tambah-alamat/tambah-alamat.component.html**** masukkan kode seperti berikut

     ![19 kode html 1](https://user-images.githubusercontent.com/62320918/79227206-820a5500-7e9a-11ea-9777-e00bed6eb2fc.PNG)

   - Tambahkan kode berikut pada file ****app.component.ts****

     ![20 menambahkan kode pd app comp ts](https://user-images.githubusercontent.com/62320918/79227209-820a5500-7e9a-11ea-90e9-6093d06fb022.PNG)

   - Menambahkan perintah ****(click)="tambahAlamat()"**** pada file ****app.component.html****

     ![21 tambahan click pd comp html](https://user-images.githubusercontent.com/62320918/79227210-833b8200-7e9a-11ea-9d51-dd74d7eda214.PNG)
     
     Perintah ****(click)="tambahAlamat()**** adalah trigger untuk memanggil fungsi ****tambahAlamat()**** pada saat 
     tombol TAMBAH ALAMAT ditekan.

6. Dialog Detail Alamat
   - Masukkan perintah ****ng generate component detail-alamat****

     ![1 ng generate detail alamat](https://user-images.githubusercontent.com/62320918/80087642-3f86ef00-8510-11ea-8487-2a9f31f15259.PNG)

   - Pada file ****detail-alamat.component.html**** masukkan kode seperti berikut

     ![2 kode html pd detail alamat comp html](https://user-images.githubusercontent.com/62320918/80087646-40b81c00-8510-11ea-9208-ecc5b98711a3.PNG)

   - Kemudian tambahkan komponen ****DetailAlamatComponent**** pada ****EntryComponents**** pada ****file 
     app.module.ts****

     ![3 tambahan detailalamatcomp pada entryComp pd modul ts](https://user-images.githubusercontent.com/62320918/80087651-4281df80-8510-11ea-96fd-37459de5763c.PNG)

   - Lalu tambahkan juga komponen ****DetailAlamatComponent**** pada ****app.component.ts**** dan buat juga fungsi untuk 
     membuka dialog seperti berikut

     ![4 tambahan komponen detailalamatcomp pada comp ts](https://user-images.githubusercontent.com/62320918/80087652-4281df80-8510-11ea-8ecc-353c0c71780e.PNG)

   - Kemudian memanggil fungsi ****detailAlamat()**** melalui tombol DETAIL pada list menu

     ![5 panggil fungsi detail alamat pd app comp html](https://user-images.githubusercontent.com/62320918/80087655-431a7600-8510-11ea-8e44-8bbf7f7a13f7.PNG)

7. Membuat Dialog Konfirmasi Hapus Data
   - Masukkan perintah ****ng g c dialog-konfirmasi**** untuk membuat komponen dialog-konfirmasi

     ![6 ng dialog konfirmasi - Copy](https://user-images.githubusercontent.com/62320918/80087659-444ba300-8510-11ea-9d38-820d7bfd5d9a.PNG)

   - Menambahkan ****DialogKonfirmasiComponent**** pada atribut ****entryComponents**** pada file ****app.module.ts****

     ![7 tambahan diaog konf comp pd entry](https://user-images.githubusercontent.com/62320918/80087661-444ba300-8510-11ea-8af8-81eb3345379f.PNG)

   - Import komponen ****DialogKonfirmasiComponent**** pada ****app.component.ts**** dan tambahkan fungsi untuk 
     menampilkan dialog

     ![8 import komp dialogkonfComp pd app comp ts](https://user-images.githubusercontent.com/62320918/80087663-44e43980-8510-11ea-8c7f-b62a49ae8c2e.PNG)

   - Tambahkan kode HTML pada file ****dialog-konfirmasi/dialog-konfirmasi.html**** seperti berikut

     ![9 kode html pd dialod konf html](https://user-images.githubusercontent.com/62320918/80087667-457cd000-8510-11ea-989a-6f512652ac42.PNG)

   - Tambahkan fungsi ****konfirmasi()**** pada dialog ****-konfirmasi/dialog-konfirmasi.ts**** untuk memberikan nilai 
     true saat pengguna menekan tombol Ya, Hapus!

     ![10](https://user-images.githubusercontent.com/62320918/80087668-46156680-8510-11ea-8cf1-9e2a4c3345a5.PNG)

8. Membuat API menggunakan Codeigniter
   - Instalasi Codeigniter, framework PHP yang digunakan untuk membuat API adalah Codeigniter. Unduh file dari repositori 
     github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs 
     pada XAMPP. Ubah nama folder menjadi ****rest-api****. Pastikan file dalam folder htdods seperti gambar berikut
     
     ![1 file dalam htdocs](https://user-images.githubusercontent.com/62320918/80096343-461c6300-851e-11ea-907b-e7ac6b669fe5.PNG)

     Dan file dalam folder ****rest-api**** seperti gambar berikut

     ![2 file dalam rest api](https://user-images.githubusercontent.com/62320918/80096347-47e62680-851e-11ea-8301-0683b828d220.PNG)

   - Setelah itu memasang modul HTTP pada ****app.module.ts**** seperti kode berikut

     ![3 memasang modul HTTP pd app modul ts](https://user-images.githubusercontent.com/62320918/80096349-47e62680-851e-11ea-99fd-9e6ec44156ed.PNG)

   - Masukkan perintah ****ng g service api**** pada cmd untuk membuat api.service.ts

     ![4 ng servis api](https://user-images.githubusercontent.com/62320918/80096351-49175380-851e-11ea-8d38-ac787789001b.PNG)

   - Setelah itu, memanggil data pada server melalui komponen ****app.component.ts****. Tambahkan kode berikut ini pada 
     file ****app.component.ts****

     ![6 memanggil data pd server pd app comp ts](https://user-images.githubusercontent.com/62320918/80096353-49afea00-851e-11ea-8c2c-6ea99cd3aad2.PNG)

   - Membuat fungsi pada ****api.service.ts****

     ![5 fungsi pd api servis ts](https://user-images.githubusercontent.com/62320918/80096352-49175380-851e-11ea-80a9-8e6dae2a9a4f.PNG)

   - Jalankan aplikasi Angular dan periksa halaman console pada browser. Lihat bagian Network, jika terdapat keterangan 
     ****OK**** maka permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server 
     sesuai dengan yang diharapkan

     ![7 Status OK](https://user-images.githubusercontent.com/62320918/80096355-4a488080-851e-11ea-9fd2-33447abe00a1.PNG)

9. Menampilkan Data Server
   - Membuat Mysql database. Buatlah data dummy pada Mysql database. Buka aplikasi ****Phpmyadmin**** melalui browser 
     dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat

     ![8 buat table alamat, dan isi seperti berikut new](https://user-images.githubusercontent.com/62320918/80096356-4ae11700-851e-11ea-937f-5cbf833125ca.PNG)

   - Masukkan perintah ****INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) 
     VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 
     'DIY','23456');****

     ![9 insert into alamat](https://user-images.githubusercontent.com/62320918/80096357-4b79ad80-851e-11ea-9ac0-0c1795d8ce9b.PNG)

   - Buka file pada ****application/config/database.php**** dan isikan buku_alamat pada atribut database

     ![10 buka file database php](https://user-images.githubusercontent.com/62320918/80096359-4c124400-851e-11ea-95f2-036b5c2f95e2.PNG)

   - Buka file ****application/controllers/Api.php**** yang ada pada aplikasi API Codeigniter

     ![11 buka file api php](https://user-images.githubusercontent.com/62320918/80096360-4c124400-851e-11ea-8ec6-efa222da1e7d.PNG)

10. Menampilkan Data pada Aplikasi Angular
   - Update file ****api.service.ts****

     ![12 pertama update file api srvis ts](https://user-images.githubusercontent.com/62320918/80096362-4caada80-851e-11ea-9338-a74ea6e0767f.PNG)

   - Update file ****app.component.ts****

     ![13 kedua update file app compts](https://user-images.githubusercontent.com/62320918/80096363-4d437100-851e-11ea-8428-e8f65a1dcb4a.PNG)

   - Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan 
     memeriksa Network pada Browser

     ![14  buka bku alamat dan periksa di network (baca)](https://user-images.githubusercontent.com/62320918/80096364-4ddc0780-851e-11ea-80d1-e7ac52725836.PNG)

   - Update file ****app.component.html****

     ![15 ketiga update file app comp html](https://user-images.githubusercontent.com/62320918/80096366-4ddc0780-851e-11ea-858a-76d9bf3e9379.PNG)

   - Maka tampilan data yang berhasil diambil dari server seperti berikut

     ![16 data akan tampil pd list yg sdh dibuat](https://user-images.githubusercontent.com/62320918/80096367-4e749e00-851e-11ea-94a5-1b947946d30f.PNG)

11. Menambahkan Data Baru
   - Tambahkan kode seperti berikut pada file ****api.service.ts

     ![1 buka kembali api servis ts](https://user-images.githubusercontent.com/62320918/80097517-4b7aad00-8520-11ea-8b2c-219964f3dd15.PNG)

   - Tambahkan kode pada file ****tambah-alamat.component.ts****

     ![2 buka file tambah alamat comp ts](https://user-images.githubusercontent.com/62320918/80097524-4cabda00-8520-11ea-8ee1-fa4e49991ebc.PNG)

   - Tambahkan kode pada file ****tambah-alamat.component.html****

     ![3 buka file tambah alamat comp html](https://user-images.githubusercontent.com/62320918/80097527-4ddd0700-8520-11ea-9a07-01f7488da442.PNG)
     ![3 buka file tambah alamat comp html (lanjutan)](https://user-images.githubusercontent.com/62320918/80097526-4ddd0700-8520-11ea-990f-ab079292ebc3.PNG)

   - Tambahkan modul Form pada ****app.module.ts**** dengan kode seperti berikut

     ![4 tambahkan modul form pd app modul ts](https://user-images.githubusercontent.com/62320918/80097528-4e759d80-8520-11ea-9ae9-171dbb06a834.PNG)

   - Buka file ****app.component.ts**** dan sesuaikan kode seperti berikut

     ![5 file app comp ts sesuaikan kode mjd spt dibawah](https://user-images.githubusercontent.com/62320918/80097529-4f0e3400-8520-11ea-8707-526fd98645ba.PNG)

12. Menampilkan Data
   - Sesuaiakan trigger pada tombol yang membuka dialog detail data pada file ****app.component.html****

     ![1](https://user-images.githubusercontent.com/62320918/80097562-59303280-8520-11ea-9c05-11b5b0adb548.PNG)

   - Tambahkan kode pada file ****app.component.ts****

     ![2](https://user-images.githubusercontent.com/62320918/80097565-59c8c900-8520-11ea-86ed-969d52cb6900.PNG)

   - Tambahkan kode pada file ****detail-alamat.component.ts****

     ![3](https://user-images.githubusercontent.com/62320918/80097567-5a615f80-8520-11ea-960e-dcfbb4a13951.PNG)

   - Tambahkan kode pada file ****detail-alamat.component.html****

     ![4](https://user-images.githubusercontent.com/62320918/80097570-5af9f600-8520-11ea-97d5-e4d267320705.PNG)

13. Memperbarui Data
   - Buka file ****app.component.html**** dan pastikan tombol ****Edit Data**** sudah memuat perintah untuk membuka 
     dialog, dilengkapi dengan parameter item ****(editAlamat(item))****

     ![1](https://user-images.githubusercontent.com/62320918/80097603-69481200-8520-11ea-9d39-4b14f91bb5f9.PNG)

   - Sesuaikan kode pada ****app.component.ts**** sehingga fungsi untuk menampilkan dialog formulir menjadi seperti 
     berikut

     ![2](https://user-images.githubusercontent.com/62320918/80097606-6a793f00-8520-11ea-97f6-61bd747827eb.PNG)

   - Sesuaikan kode pada file ****tambah-alamat.component.ts**** seperti berikut

     ![3](https://user-images.githubusercontent.com/62320918/80097610-6b11d580-8520-11ea-8290-5108c047eace.PNG)

   - Sesuaikan kode pada ****app.component.ts**** seperti berikut

     ![4](https://user-images.githubusercontent.com/62320918/80097613-6baa6c00-8520-11ea-8478-42bc95a4bbe3.PNG)

14. Menghapus Data
   - Buka ****app.component.ts**** dan sesuaikan kode seperti bebrikut

     ![1](https://user-images.githubusercontent.com/62320918/80097662-8086ff80-8520-11ea-98bc-c9cf1538e447.PNG)

   - Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data

     ![2](https://user-images.githubusercontent.com/62320918/80097663-81b82c80-8520-11ea-9936-cb314acce405.PNG)

15. Mendistribusikan Aplikasi ke Website
   - Masukkan perintah ****ng build --base-href ./**** agar dapat dijalankan pada browser. Perintah tersebut akan 
     menciptakan folder dist pada proyek Angular

     ![file pd dist](https://user-images.githubusercontent.com/62320918/80097672-87157700-8520-11ea-8da3-e0349f329c4b.PNG)

   - Kemudian pindahkan isi folder tersebut pada folder ****htdocs**** pada ****Xampp****. Pastikan nama folder pada 
     htdocs adalah ****buku-alamat****. Akses melalui browser dengan alamat ****localhost/buku-alamat****. Maka 
     tampilannya seperti berikut

     ![jadi deh](https://user-images.githubusercontent.com/62320918/80097675-87ae0d80-8520-11ea-8074-87257086de3f.PNG)

     Langkah terkhir adalah dengan push project yang telah dibuat ke dalam github yang seebelumnya telah dibuat.