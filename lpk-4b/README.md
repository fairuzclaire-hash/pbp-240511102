# LKP 4B - Integrasi API dengan MongoDB Atlas

## Deskripsi
Proyek ini adalah implementasi RESTful API menggunakan Express.js yang terintegrasi dengan MongoDB Atlas untuk operasi CRUD (Create, Read, Update, Delete) dengan penyimpanan data permanen.

## Perbedaan dengan LKP 4A
- **LKP 4A**: Menggunakan array in-memory (data hilang saat restart server)
- **LKP 4B**: Menggunakan MongoDB Atlas (data tersimpan permanen)

## Teknologi yang Digunakan
- Node.js
- Express.js
- MongoDB Atlas (Cloud Database)
- Mongoose (ODM)
- Dotenv (Environment Variables)
- Nodemon (Development)

## Struktur Project
```
lpk-4b/
├── .env                 # Environment variables (tidak di-commit)
├── .env.example         # Template environment variables
├── .gitignore           # File yang diabaikan git
├── package.json         # Dependencies dan scripts
├── server.js            # Entry point aplikasi
├── models/
│   └── Item.js         # Schema Mongoose untuk Item
└── routes/
    └── items.js        # Route handler untuk CRUD
```

## Setup MongoDB Atlas

### 1. Buat Akun MongoDB Atlas
- Daftar di [mongodb.com/cloud/atlas](https://mongodb.com/cloud/atlas)
- Verifikasi email

### 2. Buat Cluster
- Pilih **Free Tier (M0)**
- Pilih region terdekat (Singapore/Jakarta)
- Beri nama cluster (default: Cluster0)

### 3. Buat Database User
- Pergi ke **Database Access**
- Klik **Add New Database User**
- Buat username dan password (catat baik-baik!)
- Pilih role: **Read and write to any database**

### 4. Whitelist IP Address
- Pergi ke **Network Access**
- Klik **Add IP Address**
- Pilih **Allow Access from Anywhere** (0.0.0.0/0)
- **Note**: Hanya untuk development, jangan untuk production!

### 5. Dapatkan Connection String
- Pergi ke **Database** → **Connect**
- Pilih **Connect your application**
- Copy connection string:
  ```
  mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/pbp_db
  ```
- Ganti `<username>` dan `<password>` dengan yang Anda buat
- Ganti `pbp_db` dengan nama database yang diinginkan

## Instalasi

### 1. Install Dependencies
```bash
npm install express mongoose dotenv
npm install --save-dev nodemon
```

### 2. Buat File .env
Buat file `.env` di root project dan isi dengan:
```
MONGODB_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/pbp_db
PORT=3000
```

**PENTING**: Ganti dengan connection string MongoDB Atlas Anda!

## Menjalankan Aplikasi

### Mode Development (dengan nodemon)
```bash
npm run dev
```

### Mode Production
```bash
npm start
```

Server akan berjalan di `http://localhost:3000`

## Dokumentasi Endpoint API

Base URL: `http://localhost:3000`

### 1. GET - Mendapatkan Semua Item

**Endpoint:** `GET /api/items`

**Response:**
```json
{
  "sukses": true,
  "jumlah": 2,
  "data": [
    {
      "_id": "674a1b2c3d4e5f6a7b8c9d0e",
      "nama": "Laptop",
      "harga": 8000000,
      "kategori": "elektronik",
      "createdAt": "2024-11-30T10:30:00.000Z",
      "updatedAt": "2024-11-30T10:30:00.000Z"
    }
  ]
}
```

### 2. GET - Mendapatkan Item Berdasarkan ID

**Endpoint:** `GET /api/items/:id`

**Parameter:**
- `id` (string) - MongoDB ObjectId

**Contoh:** `GET /api/items/674a1b2c3d4e5f6a7b8c9d0e`

**Response Sukses:**
```json
{
  "sukses": true,
  "data": {
    "_id": "674a1b2c3d4e5f6a7b8c9d0e",
    "nama": "Laptop",
    "harga": 8000000,
    "kategori": "elektronik",
    "createdAt": "2024-11-30T10:30:00.000Z",
    "updatedAt": "2024-11-30T10:30:00.000Z"
  }
}
```

**Response Error (404):**
```json
{
  "sukses": false,
  "pesan": "Tidak ditemukan"
}
```

**Response Error (400 - ID tidak valid):**
```json
{
  "sukses": false,
  "pesan": "ID tidak valid"
}
```

### 3. POST - Menambah Item Baru

**Endpoint:** `POST /api/items`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "nama": "Keyboard",
  "harga": 300000,
  "kategori": "elektronik"
}
```

**Field:**
- `nama` (string, required) - Nama item
- `harga` (number, required) - Harga item (min: 0)
- `kategori` (string, optional) - Kategori item (default: "umum")

**Response Sukses (201):**
```json
{
  "sukses": true,
  "data": {
    "_id": "674a1b2c3d4e5f6a7b8c9d0f",
    "nama": "Keyboard",
    "harga": 300000,
    "kategori": "elektronik",
    "createdAt": "2024-11-30T10:35:00.000Z",
    "updatedAt": "2024-11-30T10:35:00.000Z"
  }
}
```

**Response Error (400):**
```json
{
  "sukses": false,
  "pesan": "Nama wajib diisi"
}
```

### 4. PUT - Mengubah Item

**Endpoint:** `PUT /api/items/:id`

**Parameter:**
- `id` (string) - MongoDB ObjectId

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "harga": 7500000,
  "kategori": "elektronik"
}
```

**Note**: Field yang tidak disertakan tidak akan diubah.

**Response Sukses:**
```json
{
  "sukses": true,
  "data": {
    "_id": "674a1b2c3d4e5f6a7b8c9d0e",
    "nama": "Laptop",
    "harga": 7500000,
    "kategori": "elektronik",
    "createdAt": "2024-11-30T10:30:00.000Z",
    "updatedAt": "2024-11-30T10:40:00.000Z"
  }
}
```

**Response Error (404):**
```json
{
  "sukses": false,
  "pesan": "Tidak ditemukan"
}
```

### 5. DELETE - Menghapus Item

**Endpoint:** `DELETE /api/items/:id`

**Parameter:**
- `id` (string) - MongoDB ObjectId

**Contoh:** `DELETE /api/items/674a1b2c3d4e5f6a7b8c9d0e`

**Response Sukses:**
```json
{
  "sukses": true,
  "pesan": "Berhasil dihapus"
}
```

**Response Error (404):**
```json
{
  "sukses": false,
  "pesan": "Tidak ditemukan"
}
```

## Schema Item (Mongoose)

```javascript
{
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
  },
  createdAt: Date,    // Auto-generated
  updatedAt: Date     // Auto-generated
}
```

## Testing dengan Postman

### Langkah Testing:

**1. GET All Items**
- Method: GET
- URL: `http://localhost:3000/api/items`

**2. POST Item Baru**
- Method: POST
- URL: `http://localhost:3000/api/items`
- Headers: `Content-Type: application/json`
- Body:
```json
{
  "nama": "Keyboard Mechanical",
  "harga": 850000,
  "kategori": "elektronik"
}
```

**3. GET Item by ID**
- Method: GET
- URL: `http://localhost:3000/api/items/<id_dari_response_POST>`

**4. PUT Update Item**
- Method: PUT
- URL: `http://localhost:3000/api/items/<id_item>`
- Headers: `Content-Type: application/json`
- Body:
```json
{
  "harga": 800000
}
```

**5. DELETE Item**
- Method: DELETE
- URL: `http://localhost:3000/api/items/<id_item>`

## Perbedaan dengan In-Memory (LKP 4A)

| Aspek | LKP 4A (In-Memory) | LKP 4B (MongoDB) |
|-------|-------------------|------------------|
| Penyimpanan | Array di RAM | Database cloud |
| Persistensi | Hilang saat restart | Permanen |
| ID | Integer (auto-increment) | ObjectId (MongoDB) |
| Timestamp | Manual | Otomatis (createdAt, updatedAt) |
| Validasi | Manual | Schema Mongoose |
| Skalabilitas | Terbatas | Unlimited |

## Troubleshooting

### Error: "MongoServerError: bad auth"
- Periksa username dan password di connection string
- Pastikan database user sudah dibuat di MongoDB Atlas

### Error: "MongooseServerSelectionError"
- Periksa koneksi internet
- Pastikan IP sudah di-whitelist (0.0.0.0/0)
- Periksa connection string sudah benar

### Error: "Nama wajib diisi"
- Pastikan field `nama` ada di request body POST

### Error: "ID tidak valid"
- Pastikan ID yang dikirim adalah ObjectId MongoDB yang valid (24 karakter hex)

## Environment Variables

File `.env` **TIDAK BOLEH** di-commit ke Git karena berisi data sensitif!

Gunakan `.env.example` sebagai template untuk tim.

## Author
Mahasiswa PBP 2024

## License
ISC
