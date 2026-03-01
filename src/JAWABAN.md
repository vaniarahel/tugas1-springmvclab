# Jawaban Week 4 Lab

## Latihan 1

### Eksperimen 1: @Controller vs @RestController
- /test/view → ___
- /test/text → ___
- Kesimpulan: ___

### Eksperimen 2: Template Tidak Ada
- HTTP Status: ___
- Error: ___

### Eksperimen 3: @RequestParam vs @PathVariable
| URL | Hasil |
|---|---|
| /greet | Selamat Pagi, Mahasiswa! |
| /greet?name=Budi | Selamat Pagi, Budi! |
| /greet?name=Budi&waktu=Siang | Selamat Siang, Budi! |
| /greet/Ani | Halo, Ani! |
| /greet/Ani/detail | Halo, Ani! |
| /greet/Ani/detail?lang=EN | Hello, Ani! |

**Pertanyaan:**

- URL mana yang pakai `@RequestParam`? 
  - /greet
- URL mana yang pakai `@PathVariable`? 
  - /greet/Ani
- URL mana yang pakai keduanya? 
  - /greet/Ani/detail?lang=EN

### Pertanyaan Refleksi
1. @Controller digunakan untuk mengembalikan nama template HTML, sedangkan @RestController digunakan untuk API yang langsung mengembalikan data (biasanya dalam bentuk JSON)
2. itu membuat kode lebih efisien dan mudah dirawat. jika ada perubahan desain, cukup ubah satu file saja dan semua endpoint otomatis ikut berubah
3. controller sebaiknya menginject ProductService karena ada prinsip epmisahan tanggung jawab. Dengan memisahkan ke Service, struktur aplikasi jadi lebih bersih, modular, dan scalable
4. model.addAttribute("products", products) digunakan pada @Controller untuk mengirim data ke template agar bisa ditampilkan di halaman HTML. Sedangkan pada @RestController, kita bisa langsung return products, dan Spring otomatis mengubahnya menjadi JSON. Jadi perbedaannya adalah: Model dipakai untuk rendering tampilan (server-side rendering), sedangkan return langsung di @RestController dipakai untuk mengirim data mentah sebagai response API.
5. Jika membuka http://localhost:8080/products/abc sementara endpoint mengharapkan ID bertipe angka (misalnya @PathVariable Long id), maka akan terjadi error seperti 400 Bad Request. Ini karena Spring mencoba mengkonversi "abc" menjadi angka, tetapi gagal. Proses binding tipe data tidak bisa dilakukan, sehingga request dianggap tidak valid.
6. Menggunakan @RequestMapping("/products") di level class membuat kode lebih ringkas dan terstruktur. Kita tidak perlu menulis /products berulang-ulang di setiap @GetMapping. Jika suatu saat path utama ingin diubah (misalnya menjadi /api/products), cukup ubah di satu tempat saja. Ini membuat kode lebih bersih, konsisten, dan mudah di-maintain.
7. Kata "Model" dalam lab ini punya beberapa arti berbeda. Pertama, Model pada parameter method Controller adalah objek yang digunakan untuk mengirim data dari Controller ke View (template). Kedua, folder model/ atau class seperti Product adalah representasi struktur data atau entitas dalam aplikasi. Jadi, Model di Controller adalah alat untuk membawa data ke tampilan, sedangkan Model dalam folder atau class adalah struktur data itu sendiri. Keduanya berbeda fungsi meskipun namanya sama.

## Latihan 2

### Eksperimen 1: Fragment Tidak Ada
Apakah error?              [Ya]
Error message:             Error resolving fragment / TemplateInputException
Jika nama fragment salah, Thymeleaf akan melempar error dan gagal merender halaman karena fragment tidak ditemukan

### Eksperimen 2: Static Resource
CSS masih bekerja?         [Ya]
Karena /css/style.css adalah path absolut, dan Spring Boot secara default memang menyajikan file statis dari folder static/.

### Pertanyaan Refleksi
1. Thymeleaf Fragment untuk navbar dan footer membuat tampilan lebih reusable dan rapi. Kita cukup membuat satu fragment, lalu bisa dipakai di banyak halaman. Jika ada perubahan, cukup edit satu tempat saja.
2. Folder static/ berisi file statis seperti CSS, JS, dan gambar yang diakses langsung oleh browser, sedangkan templates/ berisi file HTML yang diproses oleh Thymeleaf. CSS ada di static/ karena tidak perlu diproses template engine dan hanya disajikan apa adanya.
3. th:replace mengganti seluruh tag dengan isi fragment, sedangkan th:insert hanya memasukkan isi fragment ke dalam tag yang sudah ada. Jadi struktur HTML yang dihasilkan bisa berbeda saat dilihat di Inspect Element.
4. @{} digunakan agar Thymeleaf bisa membuat URL yang dinamis dan menyesuaikan context path aplikasi. Ini lebih aman dan fleksibel dibanding menulis path secara manual.
5. Jika Controller tidak memakai DI dan langsung new ProductService(), maka kita kehilangan manfaat Dependency Injection seperti fleksibilitas, kemudahan testing, dan pengelolaan bean oleh Spring. Kode jadi lebih kaku dan sulit dikembangkan.