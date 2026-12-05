# mxss-note
catatan seputar mXSS

Alur sederhananya: Pemicu

1. Sanitizer mengurai HTML menjadi DOM (uraian pertama)
2. Sanitizer mengecek DOM itu dan membuang yang berbahaya → "sudah aman"
3. DOM diubah kembali menjadi string
4. String dimasukkan ke innerHTML, lalu browser mengurainya lagi (uraian kedua)
5. Hasil uraian kedua ternyata beda dari yang dicek di langkah 2
6. Bagian berbahaya muncul dan tidak ada yang mengecek → mXSS
