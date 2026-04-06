# Page 2: Mengatur Project, Database & Template Engine

| [**← Kembali ke page 1**](../artikel-tutorial/tutorial-artikel-crud-data.md) | 

| [**Lanjut ke Halaman 3 →**](page-3-views-routes.md) |

---

## 1. Software yang Dibutuhkan

| Software | Versi | Fungsi |
|----------|-------|--------|
| Node.js | v24.11.1 | runtime JavaScript |
| npm | v11.6.2 | package manager |
| Text Editor | - | VS Code |

### Tutorial Cek Instalasi 
ketik pada terminal:

```bash
node --version    # untuk cek versi node
npm --version     # untuk Cek versi npm
```

---

## 2. Inisialisasi Project

### 2.1 Buat Folder Project
ketik pada GitBash :

```bash
cd d: # untuk masuk ke folder D
mkdir ti-iv-p1 # membuat folder project
cd ti-iv-p1 # buka folder yang telah dibuat
mkdir pertemuan-2 # buat sub-folder project
cd pertemuan-2 # buka dan masuk ke sub-folder
code pertemuan-2 # untuk memulai project
```
Setelah selesai membuat project, GitBash akan mengarahkan user ke VS Code

### 2.2 Inisialisasi npm
setelah masuk ke VS Code, buka terminal dan ketik :

```bash
npm init -y
```

**Output `package.json` awal:**
```json
{
  "name": "pertemuan-2",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
```

### 2.3 Update `package.json`

Tambahkan script `dev` untuk nodemon:

```json
{
  "name": "pertemuan-2",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "nodemon index.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs",
  "dependencies": {
    "better-sqlite3": "^12.6.2",
    "express": "^5.2.1",
    "express-handlebars": "^8.0.6"
  },
  "devDependencies": {
    "nodemon": "^3.1.14"
  }
}
```

---

## 3. Install All Dependencies
ketik pada Terminal :
```bash
npm i nodemon -D
npm i express // Memudahkan membuat server web
npm i express-handlebars // Template Engine Menggunakan handlebars
npm i better-sqlite3 // Library SQLite
```

---

## 4. Atur Database

### 4.1 Buat File `.gitignore`

```bash
"node_modules/" > .gitignore
```

### 4.2 Syntax Untuk Mengatur Database

```javascript
const DB = require('better-sqlite3');
const db = new DB('mahasiswa.db') //File database akan dibuat otomatis;

# Buat tabel jika belum ada
db.exec(`
    CREATE TABLE IF NOT EXISTS mahasiswa (
        nim TEXT PRIMARY KEY,
        nama TEXT NOT NULL,
        alamat TEXT NOT NULL
    )
`);
```

### 4.3 Tampilan Database Yang Telah Dibuat

![](./jpg-page2/database.png)

---

## 5. Atur Handlebars

### 5.1 Konfigurasi Handlebars

```javascript
const express = require('express');
const path = require('path');

const { engine } = require('express-handlebars');

const hbs = engine({
    extname: 'hbs',    
    defaultLayout: 'main',
    layoutsDir: path.join(__dirname, 'views', 'layouts'),
    helpers: {
        noUrut: (index) => index + 1   
    }
});

const app = express();

app.engine('hbs', hbs);
app.set('view engine', 'hbs');
app.set('views', path.join(__dirname, 'views'));
```

### 5.2 Penjelasan Tiap Konfigurasi

| Konfigurasi | Penjelasan |
|-------------|------------|
| `extname: 'hbs'` | File template menggunakan ekstensi `.hbs` |
| `defaultLayout: 'main'` | Semua halaman menggunakan layout `main.hbs` |
| `layoutsDir` | Lokasi folder layout |
| `helpers` | Fungsi custom untuk pengurutan nomor dari 1 |

### 5.3 Contoh Layout (`views/layouts/main.hbs`)
![](./jpg-page2/layout%20views.png)

```html
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Program Input Data Mahasiswa</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
</head>
<body>
    <div class="container"> 
        {{{body}}}
    </div>
</body>
</html>
```

---

## 6. Tambahkan Body Parser

```javascript
const bodyParser = require('body-parser');

app.use(bodyParser.urlencoded({ extended: false }));
```

**Fungsi:** Dapat mengubah data dari form HTML menjadi object JavaScript.

---

## Rangkuman Page 2

| Step | File/Folder | Keterangan |
|------|-------------|------------|
| 1. | `package.json` | Konfigurasi project & dependencies |
| 2. | `.gitignore` | Mengabaikan node_modules dan mahasiswa.db |
| 3. | Database setup | membuat tabel database mahasiswa dengan better-sqlite3 |
| 4. | Handlebars  | Template engine dengan layout system |
| 5. | Body parser | ubah data dari form HTML menjadi object JavaScript |
| 6. | Folder `views/` | Struktur template aplikasi |

---

| **[← Kembali ke Page 1](index.md)** | 

| **[Lanjut ke Page 3: Views & Routes →](./page3.md)** |
