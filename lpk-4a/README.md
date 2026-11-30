# LKP 4A - REST API Sederhana dengan Express

## Deskripsi
Proyek ini adalah implementasi RESTful API sederhana menggunakan Express.js dengan data in-memory untuk operasi CRUD (Create, Read, Update, Delete) pada item barang.

## Instalasi

```bash
npm install
```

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
  "data": [
    {
      "id": 1,
      "nama": "Laptop",
      "harga": 8000000
    },
    {
      "id": 2,
      "nama": "Mouse",
      "harga": 150000
    }
  ]
}
```

### 2. GET - Mendapatkan Item Berdasarkan ID

**Endpoint:** `GET /api/items/:id`

**Parameter:**
- `id` (number) - ID item yang ingin diambil

**Contoh:** `GET /api/items/1`

**Response Sukses:**
```json
{
  "sukses": true,
  "data": {
    "id": 1,
    "nama": "Laptop",
    "harga": 8000000
  }
}
```

**Response Error (404):**
```json
{
  "sukses": false,
  "pesan": "Item tidak ditemukan"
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
  "harga": 300000
}
```

**Response Sukses (201):**
```json
{
  "sukses": true,
  "data": {
    "id": 3,
    "nama": "Keyboard",
    "harga": 300000
  }
}
```

**Response Error (400):**
```json
{
  "sukses": false,
  "pesan": "nama dan harga wajib diisi"
}
```

### 4. PUT - Mengubah Item

**Endpoint:** `PUT /api/items/:id`

**Parameter:**
- `id` (number) - ID item yang ingin diubah

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "harga": 7500000
}
```

atau

```json
{
  "nama": "Laptop Gaming",
  "harga": 7500000
}
```

**Response Sukses:**
```json
{
  "sukses": true,
  "data": {
    "id": 1,
    "nama": "Laptop",
    "harga": 7500000
  }
}
```

**Response Error (404):**
```json
{
  "sukses": false,
  "pesan": "Item tidak ditemukan"
}
```

### 5. DELETE - Menghapus Item

**Endpoint:** `DELETE /api/items/:id`

**Parameter:**
- `id` (number) - ID item yang ingin dihapus

**Contoh:** `DELETE /api/items/2`

**Response Sukses:**
```json
{
  "sukses": true,
  "pesan": "Item berhasil dihapus"
}
```

**Response Error (404):**
```json
{
  "sukses": false,
  "pesan": "Item tidak ditemukan"
}
```

## Testing

Gunakan Postman atau curl untuk menguji endpoint:

### Contoh Penggunaan dengan curl:

```bash
# GET semua items
curl http://localhost:3000/api/items

# GET item by id
curl http://localhost:3000/api/items/1

# POST item baru
curl -X POST http://localhost:3000/api/items \
  -H "Content-Type: application/json" \
  -d '{"nama":"Keyboard","harga":300000}'

# PUT update item
curl -X PUT http://localhost:3000/api/items/1 \
  -H "Content-Type: application/json" \
  -d '{"harga":7500000}'

# DELETE item
curl -X DELETE http://localhost:3000/api/items/2
```

## Teknologi yang Digunakan
- Node.js
- Express.js
- Nodemon (development)

## Struktur Data

Setiap item memiliki struktur:
```javascript
{
  id: Number,      // ID unik (auto-increment)
  nama: String,    // Nama item
  harga: Number    // Harga item
}
```

## Author
Mahasiswa PBP 2024

## License
ISC
