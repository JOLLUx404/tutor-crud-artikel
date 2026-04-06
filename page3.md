# Halaman 3: Membuat Views, Routes & Index.js

| [**← Kembali ke Page 2**](./page2.md) |

| [**Ke page 1**](../artikel-tutorial/tutorial-artikel-crud-data.md) |

---

## 1. Membuat Output List Mahasiswa

![](./jpg-page3/list%20data.png)

### 1.1 Setting Route di `index.js`

```javascript
app.get('/', (req, res) => {
    const mahasiswa = db.prepare('SELECT * FROM mahasiswa').all();
    res.render('index', { mahasiswa });
});
```

**Penjelasan:**
- `db.prepare('SELECT * FROM mahasiswa').all()` → mengambil semua data dari tabel 'mahasiwa'
- `res.render('index', { mahasiswa })` → Render `index.hbs` dengan data 'mahasiswa'

### 1.2 Template `views/index.hbs`
![](./jpg-page3/index.hbs.png)

```html
<h1>List Data Mahasiswa</h1>
<hr>
<a href="/mahasiswa/add" class="btn btn-primary mb-3">Tambah Data</a>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>No</th>
            <th>NIM</th>
            <th>Nama</th>
            <th>Alamat</th>
            <th>Aksi</th>
        </tr>
    </thead>
    <tbody>
        {{#each mahasiswa}}
        <tr>
            <td>{{noUrut @index}}.</td>
            <td>{{this.nim}}</td>
            <td>{{this.nama}}</td>
            <td>{{this.alamat}}</td>
            <td>
                <a href="/mahasiswa/edit/{{this.nim}}" class="btn btn-warning">Edit</a>
                {{!-- <a href="/mahasiswa/delete/{{this.nim}}" class="btn btn-danger" onclick="return confirm('Apakah Anda yakin ingin menghapus data ini?')">Delete</a> --}}
                <form action="/mahasiswa/delete/{{this.nim}}" 
                    method="POST" 
                    style="display: inline-block;">
                    <button type="submit" class="btn btn-danger" 
                    onclick="return confirm('Apakah Anda yakin ingin menghapus data ini?')">
                        Delete</button>
                </form>
            </td>
        </tr>
        {{/each}}
    </tbody>
</table>
```

**Syntax Handlebars:**

| Syntax | Fungsi |
|---------|--------|
| `{{#each mahasiswa}}` | Ngeloop array |
| `{{this.nim}}` | Akses property objek |
| `{{noUrut @index}}` | Memanggil helper dengan index (0-based) |
| `@index` | Index array saat ini |

---

## 2. Membuat Halaman Mahasiswsa 
![](./jpg-page3/Screenshot%202026-03-16%20202955.png)

### 2.1 Setting Routes di `index.js`

```javascript
app.get('/mahasiswa/add', (req, res) => {
    res.render('mahasiswa/add');
});

app.post('/mahasiswa/add', (req, res) => {
    const { nim, nama, alamat } = req.body;
    
    db.prepare(`INSERT INTO mahasiswa (nim, nama, alamat) 
            VALUES (?, ?, ?)`)
        .run(nim, nama, alamat);
    
    res.redirect('/'); 
});
```

### 2.2 Template `views/mahasiswa/add.hbs`

```html
<h1>Tambah Data Mahasiswa</h1>
        <hr>
        <form action="/mahasiswa/add" method="POST">
            <div class="mb-3">
                <label for="nim" class="form-label">NIM</label>
                <input type="text" class="form-control" id="nim" name="nim" required>
            </div>
            <div class="mb-3">
                <label for="nama" class="form-label">Nama</label>
                <input type="text" class="form-control" id="nama" name="nama" required>
            </div>
            <div class="mb-3">
                <label for="alamat" class="form-label">Alamat</label>
                <input type="text" class="form-control" id="alamat" name="alamat" required>
            </div>
            <button type="submit" class="btn btn-primary">Simpan</button>
        </form>
```

---

## 3. Membuat Halaman Edit Data

### 3.1 Setting Routes di `index.js`

```javascript
app.get('/mahasiswa/edit/:nim', (req, res) => {
    const { nim } = req.params;

    const mahasiswa = db.prepare('SELECT * FROM mahasiswa WHERE nim = ?')
    .get(nim);

    res.render('mahasiswa/edit',{
        mahasiswa
    });
});

app.post('/mahasiswa/edit/:nim', (req, res) => {
    const { nim } = req.params;
    const { nama, alamat } = req.body;
    
    db.prepare('UPDATE mahasiswa SET nama = ?, alamat = ? WHERE nim = ?')
      .run(nama, alamat, nim);
    
    res.redirect('/');
});
```

### 3.2 Template `views/mahasiswa/edit.hbs`

```html
<h1>Edit Data Mahasiswa</h1>
<hr>
<form action="/mahasiswa/edit/{{mahasiswa.nim}}" method="POST">
    <div class="mb-3">
        <label for="nim" class="form-label">NIM</label>
        <input type="text" class="form-control" id="nim" name="nim" required value="{{mahasiswa.nim}}" readonly>
    </div>
    <div class="mb-3">
        <label for="nama" class="form-label">Nama</label>
        <input type="text" class="form-control" id="nama" name="nama" required value="{{mahasiswa.nama}}">
    </div>
    <div class="mb-3">
        <label for="alamat" class="form-label">Alamat</label>
        <input type="text" class="form-control" id="alamat" name="alamat" required value="{{mahasiswa.alamat}}">
    </div>
    <button type="submit" class="btn btn-primary">Simpan</button>
</form>
```

---

## 4. Delete Data

```javascript
app.post('/mahasiswa/delete/:nim', (req, res) => {
    const { nim } = req.params;
    
    db.prepare(`DELETE FROM mahasiswa WHERE nim = ?`)
        .run(nim);
    
    res.redirect('/');
});
```

**Kenapa sih kira-kira menggunakan POST bukannya GET?**
GET biasanya aman hanya untuk operasi "read" sedangkan  POST digunakan untuk operasi yang mengharuskan perubahan data

---

## 5. Full Syntax

### `index.js` 

```javascript
const express = require('express');
const path = require('path');
const bodyParser = require('body-parser');

const { engine } = require('express-handlebars');

const DB = require('better-sqlite3');
const db = new DB('mahasiswa.db');

db.exec(`
    CREATE TABLE IF NOT EXISTS mahasiswa (
        nim TEXT PRIMARY KEY,
        nama TEXT NOT NULL,
        alamat TEXT NOT NULL
    )
`);

const hbs = engine({
    extname: 'hbs', 
    defaultLayout: 'main', 
    layoutsDir: path.join(__dirname, 'views', 'layouts'), 
    helpers: {
        noUrut: (index) => index + 1
    }
});

const app = express();
app.use(bodyParser.urlencoded({ extended: false })); 

app.engine('hbs', hbs);
app.set('view engine', 'hbs');
app.set('views', path.join(__dirname, 'views')); 

app.get('/', (req, res) => {
    const mahasiswa = db.prepare('SELECT * FROM mahasiswa').all();  
    res.render('index', {
        mahasiswa 
    });
});

app.get('/mahasiswa/add', (req, res) => {
    res.render('mahasiswa/add');
});

app.get('/mahasiswa/edit/:nim', (req, res) => {
    const { nim } = req.params;

    const mahasiswa = db.prepare('SELECT * FROM mahasiswa WHERE nim = ?')
    .get(nim);

    res.render('mahasiswa/edit',{
        mahasiswa
    });
});

app.post('/mahasiswa/add', (req, res) => {
    const { nim, nama, alamat } = req.body;
    
    db.prepare(`INSERT INTO mahasiswa (nim, nama, alamat) 
            VALUES (?, ?, ?)`)
        .run(nim, nama, alamat);
    
    res.redirect('/'); 
});

app.post('/mahasiswa/edit/:nim', (req, res) => {
    const { nim } = req.params;
    const { nama, alamat } = req.body;
    
    db.prepare('UPDATE mahasiswa SET nama = ?, alamat = ? WHERE nim = ?')
      .run(nama, alamat, nim);
    
    res.redirect('/');
});

app.post('/mahasiswa/delete/:nim', (req, res) => {
    const { nim } = req.params;
    
    db.prepare(`DELETE FROM mahasiswa WHERE nim = ?`)
        .run(nim);
    
    res.redirect('/');
});

app.listen(3000, () => {
    console.log('Server is running on http://localhost:3000');
});
```

---

## 6. Menjalankan Aplikasi
Ketik pada terminal VScode :

```bash
npm run dev
```

lalu buka browser: `http://localhost:3000`

---

## Screenshot Aplikasi

### Halaman List Data
![List](./jpg-page3/list%20data.png)

### Halaman Tambah
![Tambah](./jpg-page3/tambah%20data.png)

### Halaman Edit
![Edit](./jpg-page3/edit%20data.png)

---

| **[← Kembali ke page 2](./page2.md)** |

| **[Ke page 1](./index.md)**