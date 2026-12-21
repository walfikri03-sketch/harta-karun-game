# Harta Karun Game

Game kelas satu file untuk mencari harta karun, dibuat untuk grup **FIKRI SAHIB**.

## Cara membuka

Buka `index.html` langsung di browser. Tidak perlu instalasi, server, atau koneksi internet.

> Catatan: di iPhone, membuka file dari aplikasi Files hanya menampilkan pratinjau dan JavaScript tidak berjalan. Untuk iPhone, file ini perlu dibuka dari tautan hosting lalu ditambahkan ke Home Screen.

## Fitur

- 4 tema yang bisa diganti: Grand Line, Galaxy, Hutan Petualangan, dan Retro Arcade.
- Bahasa Inggris dan Urdu (RTL).
- Daftar 9 santri dengan pilihan ikut/tidak dan pengaturan urutan main.
- Pengaturan ronde, berlian, kantong emas, bom, dan poin.
- Skor berjalan, giliran pemain, urutan baru, podium, dan peringkat akhir.
- Pengaturan bahasa, tema, urutan, dan pilihan pemain tersimpan di browser melalui `localStorage`.
- Semua CSS, JavaScript, dan dekorasi SVG berada di dalam satu file; tidak ada aset eksternal.

## Struktur

```text
.
├── index.html   # Seluruh game
└── README.md
```

## Pengembangan

Edit `index.html`, lalu refresh browser. Karena game ini tidak memakai build step atau dependensi, perubahan bisa langsung diuji dari file tersebut.
