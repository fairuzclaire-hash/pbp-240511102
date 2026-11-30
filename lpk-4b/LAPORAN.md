# LEMBAR KERJA PRAKTIKUM 4B

## Judul
Integrasi API dengan MongoDB Atlas

## Tujuan
Mahasiswa mampu mengintegrasikan Express dengan database MongoDB.

---

## Langkah Kerja

### Langkah 1 — Setup MongoDB Atlas

1. Daftar di [mongodb.com/cloud/atlas](https://mongodb.com/cloud/atlas)
2. Buat cluster **Free Tier (M0)**
3. Buat database user & password
4. Whitelist IP (`0.0.0.0/0` untuk development)
5. Salin connection string:
   ```
   mongodb+srv://<user>:<pass>@cluster.mongodb.net/pbp_db
   ```

---

### Langkah 2 — Setup Project

```bash
mkdir lpk-4b && cd lpk-4b
npm init -y
npm install express mongoose dotenv
npm install --save-dev nodemon
```

**Buat .env:**
```
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/pbp_db
PORT=3000
```

**Buat .gitignore:**
```
node_modules/
.env
```

---

### Langkah 3 — Struktur Project

```
lpk-4b/
├── .env
├── .gitignore
├── package.json
├── server.js
├── models/
│   └── Item.js
└── routes/
    └── items.js
```

---

### Langkah 4 — models/Item.js

```javascript
const mongoose = require("mongoose");

const itemSchema = new mongoose.Schema({
  nama: {
    type: String,
    required: [true, "Nama wajib diisi"]
  },
  harga: {
    type: Number,
    required: true,
    min: [0, "Harga tidak boleh negatif"]
  },
  kategori: {
    type: String,
    default: "umum"
  }
}, {
  timestamps: true
});

module.exports = mongoose.model("Item", itemSchema);
```

---

### Langkah 5 — routes/items.js

```javascript
const express = require("express");
const router = express.Router();
const Item = require("../models/Item");

// GET all
router.get("/", async (req, res) => {
  try {
    const items = await Item.find().sort({ createdAt: -1 });
    res.json({
      sukses: true,
      jumlah: items.length,
      data: items
    });
  } catch (err) {
    res.status(500).json({ sukses: false, pesan: err.message });
  }
});

// GET by id
router.get("/:id", async (req, res) => {
  try {
    const item = await Item.findById(req.params.id);
    if (!item) return res.status(404).json({ sukses: false, pesan: "Tidak ditemukan" });
    res.json({ sukses: true, data: item });
  } catch (err) {
    res.status(400).json({ sukses: false, pesan: "ID tidak valid" });
  }
});

// POST
router.post("/", async (req, res) => {
  try {
    const item = await Item.create(req.body);
    res.status(201).json({ sukses: true, data: item });
  } catch (err) {
    res.status(400).json({ sukses: false, pesan: err.message });
  }
});

// PUT
router.put("/:id", async (req, res) => {
  try {
    const item = await Item.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }
    );
    if (!item) return res.status(404).json({ sukses: false, pesan: "Tidak ditemukan" });
    res.json({ sukses: true, data: item });
  } catch (err) {
    res.status(400).json({ sukses: false, pesan: err.message });
  }
});

// DELETE
router.delete("/:id", async (req, res) => {
  try {
    const item = await Item.findByIdAndDelete(req.params.id);
    if (!item) return res.status(404).json({ sukses: false, pesan: "Tidak ditemukan" });
    res.json({ sukses: true, pesan: "Berhasil dihapus" });
  } catch (err) {
    res.status(400).json({ sukses: false, pesan: "ID tidak valid" });
  }
});

module.exports = router;
```

---

### Langkah 6 — server.js

```javascript
require("dotenv").config();
const express = require("express");
const mongoose = require("mongoose");
const itemsRouter = require("./routes/items");

const app = express();
app.use(express.json());
app.use("/api/items", itemsRouter);

const PORT = process.env.PORT || 3000;

mongoose.connect(process.env.MONGODB_URI)
  .then(() => {
    console.log("✅ MongoDB terhubung");
    app.listen(PORT, () => console.log(`🚀 Server: http://localhost:${PORT}`));
  })
  .catch(err => {
    console.error("❌ Gagal koneksi MongoDB:", err.message);
    process.exit(1);
  });
```

---

### Langkah 7 — Uji

Ulangi pengujian Postman seperti LKP 4A.

**Perhatikan:**
- ✅ Data tersimpan permanen (restart server, data tetap ada)
- ✅ `_id` dihasilkan otomatis oleh MongoDB
- ✅ `createdAt` & `updatedAt` otomatis ditambahkan

**Endpoint yang sama:**
- GET `/api/items` - Semua item
- GET `/api/items/:id` - Item by ID
- POST `/api/items` - Tambah item baru
- PUT `/api/items/:id` - Update item
- DELETE `/api/items/:id` - Hapus item

---

### Langkah 8 — Screenshot & Commit

**Screenshot yang diperlukan:**
1. GET all items
2. POST item baru
3. GET item by ID
4. PUT update item
5. DELETE item
6. **Screenshot MongoDB Atlas** (collection Item berisi data)

**Git Commit:**
```bash
git add lpk-4b/
git commit -m "LKP 4B: Integrasi API dengan MongoDB Atlas"
git push
```

**PENTING:** File `.env` TIDAK boleh di-commit!

---

## Luaran

- ✅ Project Express + MongoDB
- ✅ File .env (jangan di-commit)
- ✅ 5 screenshot Postman
- ✅ 1 screenshot MongoDB Atlas
- ✅ README.md dokumentasi lengkap
