# Keyboard Anjing Laut 3D

Game 3D orang-pertama sederhana: berjalan di depan meja kayu dan menekan
keyboard kartun yang 43 tombolnya dihuni 29 anjing laut dan 16 kucing.
Tombol anjing laut berbunyi "ah!", tombol kucing berbunyi "meow!", dan
hewan di atas tombol ikut tenggelam serta gepeng sesaat saat ditekan.

Di atas meja juga ada monitor di belakang keyboard, tumpukan buku di sisi
kiri, gelas oranye di depan-kiri keyboard, dan anjing laut putih besar di
ujung kanan meja.

## Cara main

Buka `index.html` di browser, dengan file `assets-data-1.js` sampai
`assets-data-6.js` tetap berada di folder yang sama — file-file itu berisi
model 3D, tekstur, dan suara game, dan dimuat otomatis oleh `index.html`.
Tidak perlu server. Di GitHub, aktifkan GitHub Pages dari branch utama
supaya game bisa dimainkan langsung dari browser.

- **Seret mouse / layar** — menoleh, mengikuti gerakan secara langsung
- **Ketuk anjing laut / kucing** — menekan tombol di bawahnya
- **Joystick kiri bawah** — berjalan
- **Tombol putar & RESET kanan bawah** — memutar pandangan / kembali ke awal
- **Keyboard fisik** — tombol yang sama ikut tertekan (WASD / panah untuk berjalan)

## Isi repository

- `index.html` — halaman game beserta library three.js (sekitar 1,0 MB)
- `assets-data-1.js` … `assets-data-6.js` — data aset game (model 3D,
  tekstur, suara) sebagai data URI base64, dipecah menjadi enam file
  masing-masing di bawah 2,5 MB supaya bisa di-push ke GitHub; urutan
  muatnya diatur oleh `index.html`, jangan diganti namanya
- `README.md` — file ini
