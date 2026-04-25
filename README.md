# Todo CRUD API

REST API sederhana untuk aplikasi Todo List, dibangun menggunakan **Java Spring Boot** dan **PostgreSQL** sebagai database.

---

## Teknologi yang Digunakan

- **Java 21**
- **Spring Boot 3.4.1**
- **Spring Data JPA** — ORM untuk interaksi database
- **Spring Validation** — validasi request body
- **PostgreSQL** — database utama
- **dotenv-java** — membaca konfigurasi dari file `.env`

---

## Struktur Project

```
simple-curd-java/
├── src/
│   └── main/
│       ├── java/com/example/todo/
│       │   ├── TodoApplication.java        # Entry point aplikasi
│       │   ├── Todo.java                   # Entity / model database
│       │   ├── TodoRequest.java            # DTO untuk request body
│       │   ├── TodoRepository.java         # Interface JPA Repository
│       │   ├── TodoService.java            # Business logic
│       │   ├── TodoController.java         # REST endpoint
│       │   ├── TodoNotFoundException.java  # Custom exception
│       │   └── GlobalExceptionHandler.java # Handler error global
│       └── resources/
│           └── application.properties      # Konfigurasi aplikasi
├── .env.example                            # Template konfigurasi environment
├── todo-api.postman_collection.json        # Postman Collection siap pakai
└── pom.xml                                 # Dependency Maven
```

---

## Cara Menjalankan

### Prasyarat

Pastikan sudah terinstall:

- [Java 21+](https://www.oracle.com/java/technologies/downloads/)
- [Maven](https://maven.apache.org/) — `brew install maven`
- [PostgreSQL](https://www.postgresql.org/) — `brew install postgresql@16`

### 1. Clone / Download Project

```sh
git clone https://github.com/mhhidayat/simple-curd-java
cd simple-curd-java
```

### 2. Siapkan Database

```sh
# Jalankan PostgreSQL
brew services start postgresql@16

# Buat database baru
createdb todo
```

### 3. Konfigurasi Environment

Salin file template `.env.example` menjadi `.env`:

```sh
cp .env.example .env
```

Isi file `.env` sesuai konfigurasi lokal kamu:

```env
DB_URL=jdbc:postgresql://localhost:5432/todo
DB_USER=postgres
DB_PASSWORD=postgres
PORT=8080
```

### 4. Jalankan Aplikasi

```sh
mvn spring-boot:run
```

Aplikasi akan berjalan di `http://localhost:8080`. Tabel `todos` akan dibuat otomatis oleh Hibernate saat pertama kali dijalankan.

---

## Endpoint API

Base URL: `http://localhost:8080`

| Method   | Endpoint          | Deskripsi                 |
| -------- | ----------------- | ------------------------- |
| `GET`    | `/api/todos`      | Ambil semua todo          |
| `GET`    | `/api/todos/{id}` | Ambil todo berdasarkan ID |
| `POST`   | `/api/todos`      | Buat todo baru            |
| `PUT`    | `/api/todos/{id}` | Update todo               |
| `DELETE` | `/api/todos/{id}` | Hapus todo                |

### Request Body (POST / PUT)

```json
{
  "title": "Belajar Spring Boot",
  "description": "Membuat CRUD API dengan PostgreSQL",
  "completed": false
}
```

| Field         | Tipe      | Wajib | Keterangan                      |
| ------------- | --------- | ----- | ------------------------------- |
| `title`       | `string`  | Ya    | Judul todo, maks 255 karakter   |
| `description` | `string`  | Tidak | Deskripsi todo                  |
| `completed`   | `boolean` | Tidak | Status selesai, default `false` |

### Contoh Response

**GET /api/todos**

```json
[
  {
    "id": 1,
    "title": "Belajar Spring Boot",
    "description": "Membuat CRUD API dengan PostgreSQL",
    "completed": false,
    "createdAt": "2026-04-25T10:00:00Z",
    "updatedAt": "2026-04-25T10:00:00Z"
  }
]
```

**POST /api/todos** — `201 Created`

```json
{
  "id": 1,
  "title": "Belajar Spring Boot",
  "description": "Membuat CRUD API dengan PostgreSQL",
  "completed": false,
  "createdAt": "2026-04-25T10:00:00Z",
  "updatedAt": "2026-04-25T10:00:00Z"
}
```

**DELETE /api/todos/{id}** — `204 No Content`

### Response Error

**404 Not Found**

```json
{
  "timestamp": "2026-04-25T10:00:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Todo not found: 99"
}
```

**400 Bad Request** (validasi gagal)

```json
{
  "timestamp": "2026-04-25T10:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "errors": {
    "title": "must not be blank"
  }
}
```

---

## Postman Collection

File `todo-api.postman_collection.json` sudah tersedia di root project dan siap diimport ke Postman.

**Cara import:**

1. Buka Postman
2. Klik tombol **Import** di pojok kiri atas
3. Pilih file `todo-api.postman_collection.json`
4. Semua request langsung tersedia dan siap dicoba

Collection mencakup seluruh endpoint: List, Get by ID, Create, Update, dan Delete.

---

## Skema Database

Tabel `todos` dibuat otomatis oleh Hibernate:

| Kolom         | Tipe           | Keterangan                  |
| ------------- | -------------- | --------------------------- |
| `id`          | `BIGSERIAL`    | Primary key, auto increment |
| `title`       | `VARCHAR(255)` | Judul todo                  |
| `description` | `TEXT`         | Deskripsi todo              |
| `completed`   | `BOOLEAN`      | Status selesai              |
| `created_at`  | `TIMESTAMP`    | Waktu dibuat                |
| `updated_at`  | `TIMESTAMP`    | Waktu terakhir diubah       |
