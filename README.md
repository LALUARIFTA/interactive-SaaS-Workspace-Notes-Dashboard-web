# NoteFlow — Dynamic Admin Panel Template

Dibuat oleh [Lalu Arif Trasna Ashari](https://github.com/LALUARIFTA) · [Portofolio](https://porto.laluarif.site/)

[**Buka demo NoteFlow**](https://laluarifta.github.io/interactive-SaaS-Workspace-Notes-Dashboard-web/)

NoteFlow adalah dashboard catatan dan tugas tim yang berjalan di browser. Gunakan contoh bawaan untuk mencoba papan Kanban, kalender, pencarian, dan analitik tanpa menyiapkan server aplikasi.

![Preview panel admin NoteFlow](assets/img/preview.png)

## Jalankan

Modul JavaScript memerlukan server HTTP. Membuka `index.html` melalui `file://` dapat memblokir pemuatan modul. Dengan Git dan Python 3:

```bash
git clone https://github.com/LALUARIFTA/interactive-SaaS-Workspace-Notes-Dashboard-web.git
cd interactive-SaaS-Workspace-Notes-Dashboard-web
python -m http.server 8000 --bind 127.0.0.1
```

Buka <http://127.0.0.1:8000/>. Sebagai alternatif, gunakan `npx serve .` dari folder yang sama dan ikuti URL yang dicetak server.

## Struktur

```
.
├── index.html              # entry, markup + Tailwind CDN
├── assets/
│   ├── css/
│   │   └── style.css       # style custom (sidebar, animasi, ring, dll.)
│   └── js/
│       ├── main.js         # bootstrap, renderAll, bridge ke window
│       ├── modals.js       # semua dialog + handler submit
│       ├── search.js       # pencarian global lintas entitas
│       ├── core/
│       │   ├── seed.js     # data template awal
│       │   ├── store.js    # state + persistensi localStorage
│       │   ├── ui.js       # helper DOM, modal, toast
│       │   └── router.js   # hash routing + theme
│       └── pages/
│           ├── dashboard.js      # notif, assignment, task, ring, board meeting
│           ├── workflows.js      # kanban board
│           ├── integrations.js
│           ├── notes.js
│           ├── analytics.js      # KPI & chart (dihitung dari state)
│           ├── calendar.js       # halaman event
│           ├── notifications.js  # feed + inbox
│           └── team.js
├── .gitignore
└── README.md
```

## Arsitektur data

- [store.js](assets/js/core/store.js) membaca dan menyimpan data di `localStorage`. Tambahkan catatan contoh dan muat ulang halaman dengan alamat dan port yang sama untuk memeriksa penyimpanan.
- [seed.js](assets/js/core/seed.js) berisi data awal. **Reset template data** mengganti perubahan lokal dengan contoh bawaan.
- Data tidak disinkronkan ke perangkat atau pengguna lain. Gunakan data contoh, bukan informasi pribadi tim.

## Publikasikan salinan di GitHub Pages

Buat **Fork** dan kirim perubahan ke repositori milikmu. Di **Settings → Pages**, pilih **Deploy from a branch**, cabang `main`, dan direktori `/ (root)`. `index.html` dan `assets/` harus berada di level yang sama. Setelah publikasi selesai, buka **Visit site** untuk mencoba hasilnya.

## Catatan

- Tailwind, Phosphor Icons, dan font dimuat via CDN — ganti dengan build Tailwind/`npm` bila butuh offline/produksi.
- Analitik dihitung dari data nyata (jumlah note, rata-rata progress task, jam mingguan, completion rate per departemen).
