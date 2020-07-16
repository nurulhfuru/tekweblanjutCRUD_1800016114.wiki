    CRUD adalah akronim untuk Create, Read, Update, dan Delete. Operasi CRUD adalah memanipulasi data dasar untuk database. Kita akan membuat aplikasi untuk melakukan CRUD data di database. Operasi Read sudah kita buat pada modul sebelumnya dengan menampilkan isi dari tabel user pada database yang telah dibuat.

Berikut merupakan langkah-langkah untuk melakukan CRUD data pada database:
1.  Buat tabel baru pada database yang sebelumnya telah dibuat dan beri nama tb_data atau sesuai dengan yang diinginkan.
2.  Buatlah kolom id_user, nama dan email kemudian isi sesuai yang diinginkan.
3.  Pada folder Models buat file baru dengan nama M_update.php dan tambahkan kode seperti berikut.
4.  Kemudian pada file User.php yang sebelumnya telah dibuat tambahkan dan lengkapi kodenya seperti berikut.
5.  Pada user_dashboard tambahkan kode berikut.
6.  Pada folder Views buat file tambah.php yang nantinya akan berfungsi untuk menambah data dalam database.
7.  Pada folder Views buat file editdata.php agar data dapat diedit.
8.  Buka http://localhost:8080/login, jika kita tidak memasukkan email dan password maka akan muncul pemberitahuan 'Anda belum login'.
9.  Jika kita login menggunakan email dan password sesuai dengan yang ada pada database maka kita akan menuju ke halaman user dengan tampilan seperti 
    berikut.
10. Jika kita menekan Delete maka akan muncul alert 'Apakah Anda yakin ingin menghapus data?' Jika menekan OK maka data akan terhapus begitu pula dengan 
    data yang ada pada database.
11. Jika menekan Tambah Data kita akan masuk ke halaman tambahdata, kita dapat menambahkan data sesuai dengan yang diinginkan.
12. Hasil dari data yang telah ditambahkan seperti berikut.
13. Dan jika kita menekan Edit maka akan masuk ke halaman edit, kita dapat mengedit data yang sebelumnya telah dibuat.
14. Maka hasil dari data yang diedit seperti berikut.