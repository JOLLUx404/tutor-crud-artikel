![](./jpg-page1/images.png)

# Tutorial Membuat Aplikasi CRUD Data Mahasiswa

Aplikasi **CRUD** merupakan singkatan dari *create*, *read*, *update*, *delete*.aplikasi yang akan dibuat kali ini berguna  untuk mengelola data mahasiswa menggunakan package **Express.js**, **SQLite**, dan **Handlebars**.

---

## Apa Saja Package Yang Digunakan

### Dependencies Utama dan Dev Dependencies

Install package express, express-handlebars, better-sqlite3 dan nodemon dengan: `npm i express express-handlebars better-sqlite3 nodemon -D`

| Package | Fungsi | 
|---------|--------|
| **express** | Framework untuk Node.js | 
| **express-handlebars** | Template engine untuk HTML secara dinamis |
| **better-sqlite3** | Library untuk bisa membaca, menulis dan mengelola database | 
| **nodemon -D** | tools yang otomatis merestart server tiap kali ada perubahan pada file |
| **bootstrap** | library template yang membuat tampilan lebih menarik |

---

## Cara Cepat
ketik pada terminal : 
```bash
# 1. Inisialisasi folder
mkdir pertemuan-2 && cd pertemuan-2
npm init -y

# 2. Install dependencies
npm install express express-handlebars better-sqlite3
npm install nodemon -D

# 3. Lanjut ke [Page 2](./page2.md)
```

## Isi Halaman

| Halaman | Isi |
|---------|-----|
| **Page 1** | preview package dan arsitektur |
| **Page 2** | mengatur project, database, dan template engine yang akan digunakan |
| **Page 3** | Membuat folder views, routes, dan index.js |

---

## Output Aplikasi

### Preview List Data
![List Data](./jpg-page1/list%20data.png)

### Preview Tambah Data
![Tambah Data](./jpg-page1/tambah%20data.png)

### Preview Edit Data
![Edit Data](./jpg-page1/edit%20data.png)

---

**Lanjut ke [Page 2: Project, Database & Template Engine →](./page2.md)**