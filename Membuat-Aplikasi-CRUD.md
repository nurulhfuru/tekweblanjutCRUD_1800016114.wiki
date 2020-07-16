CRUD adalah akronim untuk Create, Read, Update, dan Delete. Operasi CRUD adalah memanipulasi data dasar untuk database. Kita akan membuat aplikasi untuk melakukan CRUD data di database. Operasi Read sudah kita buat pada modul sebelumnya dengan menampilkan isi dari tabel user pada database yang telah dibuat. Berikut merupakan langkah-langkah untuk melakukan CRUD data pada database:
1.  Buat tabel baru pada database yang sebelumnya telah dibuat dan beri nama tb_data atau sesuai dengan yang diinginkan.

    ![1 buat tabel baru, tb data](https://user-images.githubusercontent.com/62320918/87674082-76d40780-c7b0-11ea-8e0f-cd28c996dd21.JPG)

2.  Buatlah kolom id_user, nama dan email kemudian isi sesuai yang diinginkan.

    ![2 isi setiap kolom pada tabel](https://user-images.githubusercontent.com/62320918/87674088-789dcb00-c7b0-11ea-8c8b-3e5da21ca358.JPG)

3.  Pada folder Models buat file baru dengan nama M_update.php dan tambahkan kode seperti berikut.

    ![3 buat file M update php pada folder models](https://user-images.githubusercontent.com/62320918/87674091-79366180-c7b0-11ea-961a-c3819c32c471.JPG)

4.  Kemudian pada file User.php yang sebelumnya telah dibuat tambahkan dan lengkapi kodenya seperti berikut.

    ![4 tambahan kode pada file userphp](https://user-images.githubusercontent.com/62320918/87674094-79366180-c7b0-11ea-9445-cd84ebee032f.JPG)
    ![5 tambahan kode pada file userphp](https://user-images.githubusercontent.com/62320918/87674097-79cef800-c7b0-11ea-8473-4bd60dcb6830.JPG)

5.  Pada user_dashboard tambahkan kode berikut.

    ![6 tambahkan kode pada file user dasbor](https://user-images.githubusercontent.com/62320918/87674212-adaa1d80-c7b0-11ea-88f0-2de0e129a6b5.JPG)
    ![7 lanjutan](https://user-images.githubusercontent.com/62320918/87674215-aedb4a80-c7b0-11ea-99c7-197500bbf618.JPG)
    ![8 lanjutan](https://user-images.githubusercontent.com/62320918/87674217-af73e100-c7b0-11ea-8223-07c62b699951.JPG)

6.  Pada folder Views buat file tambah.php yang nantinya akan berfungsi untuk menambah data dalam database.

    ![9 buat file tamvah dataphp pada folder views](https://user-images.githubusercontent.com/62320918/87674219-b00c7780-c7b0-11ea-998c-3dd43d5ead1c.JPG)
    ![10 buat file tamvah dataphp pada folder views](https://user-images.githubusercontent.com/62320918/87674222-b00c7780-c7b0-11ea-8825-62c8c119a88a.JPG)

7.  Pada folder Views buat file editdata.php agar data dapat diedit.

    ![11 buat file edit data pada folder views](https://user-images.githubusercontent.com/62320918/87674403-ea761480-c7b0-11ea-9bb3-67ad05a2e9d6.JPG)
    ![12 buat file edit data pada folder views](https://user-images.githubusercontent.com/62320918/87674405-eba74180-c7b0-11ea-9c9f-dc93555f6755.JPG)

8.  Buka http://localhost:8080/login, jika kita tidak memasukkan email dan password kemudian submit maka akan muncul pemberitahuan 'Anda belum login'.

    ![14 jika langsung submit maka akan ada alert kita blm login](https://user-images.githubusercontent.com/62320918/87674407-ec3fd800-c7b0-11ea-987a-c815999b7dab.JPG)

9.  Jika kita login menggunakan email dan password sesuai dengan yang ada pada database maka kita akan menuju ke halaman user dengan tampilan seperti 
    berikut.

    ![15 maka akan menuju halaman user](https://user-images.githubusercontent.com/62320918/87674486-07aae300-c7b1-11ea-9b1d-93ed6a26a20b.JPG)

10. Jika kita menekan Delete maka akan muncul alert 'Apakah Anda yakin ingin menghapus data?' Jika menekan OK maka data akan terhapus begitu pula dengan 
    data yang ada pada database.

    ![16 alert yakin hapus data](https://user-images.githubusercontent.com/62320918/87674488-08dc1000-c7b1-11ea-886c-9e108b675a6f.JPG)

11. Jika menekan Tambah Data kita akan masuk ke halaman tambahdata, kita dapat menambahkan data sesuai dengan yang diinginkan.

    ![17 jika tekan tambah maka akan ke halaman tambah data, masukkan sesuai keinginan](https://user-images.githubusercontent.com/62320918/87674562-1e513a00-c7b1-11ea-9c85-8a9857af5647.JPG)

12. Hasil dari data yang telah ditambahkan seperti berikut.

    ![18 maka data akan tertambah pada halaman tambahdata](https://user-images.githubusercontent.com/62320918/87674565-1f826700-c7b1-11ea-9231-73a3542c1fb9.JPG)

13. Dan jika kita menekan Edit maka akan masuk ke halaman edit, kita dapat mengedit data yang sebelumnya telah dibuat.

    ![19 jika tekan edit](https://user-images.githubusercontent.com/62320918/87674621-34f79100-c7b1-11ea-9d2c-817802d833f6.JPG)

14. Maka hasil dari data yang diedit seperti berikut.

    ![20 maka berubah](https://user-images.githubusercontent.com/62320918/87674625-3628be00-c7b1-11ea-8cef-8e62db5ddec7.JPG)