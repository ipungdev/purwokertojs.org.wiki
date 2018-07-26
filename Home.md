Welcome to the purwokertojs.org wiki!

Langkah Awal
* Pastikan anda sudah menginstal package yang dibutuhkan anda bisa cek di package.json

Cara membuat database : 
* Pastikan server mongodb anda aktif!
* Download aplikasi MongoDb Compass untuk mempermudah
* Koneksikan MongoDb Compass anda agar terhubung dengan sever MongoDB dengan **PORT 27017**
* Setelah terhubung anda bisa Create Database atau membuat database baru MongoDB

Cara mengoneksikan MongoDb dengan NodeJs App
* Buka file app.js 
* Cek code berikut

***

> `//hubungkan ke Mongodb
> mongoose.connect('mongodb://localhost/mo_purwokertojs')
>   .then(() => console.log('Berhasil terhubung dengan MongoDB'))
>   .catch((err) => console.error(err));
> /*`

***

* Ubah **mo_purwokertojs** dengan nama database anda.
* Mongoose secara otomatis generate collections dengan imbuhan huruf 's' disetiap collections yang dibuat. Misalkan anda membuat collection **event** di Models, maka secara otomatis akan tersimpan nama collection dengan **"events"**

Import dan Export data Collection
* https://docs.mongodb.com/compass/master/import-export/#import-data-into-a-collection

Membuat username dan password untuk super admin dengan ketik 
* node data/init 

* file admin diconfig di init.js
* url admin : localhost:3000/administrator/login
* username : superadmin
* pass : rahasia123