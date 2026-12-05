# Order Management REST API (.NET 10 & SQL Server)

REST API untuk sistem manajemen pesanan (*Order Management*) yang dibangun menggunakan **.NET 10** dan **SQL Server (Entity Framework Core 10)**. Proyek ini dirancang secara khusus untuk menangani skenario *high-concurrency*, mencegah *overselling*, menjaga *idempotency* transaksi, serta menyediakan *observability* dan pengujian paralel terotomatisasi.

---

## 🛠️ Tech Stack & Alasan Pemilihan

| Komponen | Teknologi | Alasan Teknis |
| :--- | :--- | :--- |
| **Framework** | ASP.NET Core Web API (.NET 10) | Performa tinggi, dukungan *native* OpenAPI 3.1, serta fitur `IExceptionHandler` untuk standar error RFC 7807. |
| **Database** | SQL Server / LocalDB | Mendukung transaksi ACID penuh, *row-level locking*, *Check Constraint*, dan tipe data `rowversion` (*timestamp*) untuk *Optimistic Concurrency*. |
| **ORM** | Entity Framework Core 10 | Mendukung `ExecuteUpdateAsync` untuk eksekusi query atomik langsung di level database tanpa memuat entitas ke memori. |
| **Logging** | Serilog + Custom Middleware | Menghasilkan *structured logging* lengkap dengan `X-Correlation-ID` pada setiap baris log untuk pelacakan (*tracing*) end-to-end. |
| **Testing** | xUnit + `WebApplicationFactory` | Memungkinkan pengujian *integration test* secara paralel terhadap instance server dan database SQL Server nyata. |

---

## 🔄 Tahapan Alur Aplikasi (End-to-End Request Lifecycle)

Setiap HTTP *request* yang masuk ke API diproses melalui tahapan berikut:

1. **Request Tracing (`CorrelationIdMiddleware`)**:
   * Sistem memeriksa header `X-Correlation-ID`. Jika tidak dikirim oleh *client*, server membuat UUID baru.
   * ID ini disuntikkan ke dalam `Serilog.Context.LogContext` dan dikembalikan pada *response header*, sehingga seluruh log dari awal *request* hingga eksekusi SQL memiliki ID pelacakan yang sama.
2. **Validasi Input & Header**:
   * Endpoint `POST /api/Orders` mewajibkan header `Idempotency-Key` dan memvalidasi DTO (`CustomerId`, `ShippingAddress`, dan minimal 1 item dengan `Quantity >= 1`).
3. **Fast-Path Idempotency Check**:
   * Sebelum membuka transaksi database, `OrderService` memeriksa tabel `IdempotencyRecords`. Jika `Key` sudah memiliki `OrderId`, API langsung mengembalikan data pesanan yang sudah ada (`200 OK`) beserta header `X-Idempotent-Replay: true`.
4. **Database Transaction & Pessimistic Key Lock (Skenario C)**:
   * Membuka transaksi database dan menyisipkan `Key` baru ke tabel `IdempotencyRecords` yang memiliki *Primary Key / Unique Index*.
   * Jika dua *request* identik masuk di milidetik yang sama, SQL Server otomatis menolak *insert* kedua dengan *Unique Constraint Violation* (Error 2601/2627). *Thread* kedua akan menangkap error tersebut, melakukan *rollback*, menunggu transaksi pemenang selesai *commit*, lalu mengembalikan hasil pesanan pertama.
5. **Agregasi Item & Pengurangan Stok Atomik (Skenario A)**:
   * Item dalam *payload* dikelompokkan berdasarkan `ProductId` dan diurutkan secara *ascending* untuk mencegah *Deadlock*.
   * Pengurangan stok dieksekusi secara atomik langsung di SQL Server:
     ```sql
     UPDATE Products
     SET StockQuantity = StockQuantity - @qty
     WHERE Id = @id AND StockQuantity >= @qty
     ```
   * Jika `rowsAffected == 0`, transaksi langsung di-*rollback* dan melempar `BusinessConflictException` (`409 Conflict`).
6. **Manajemen Status & Optimistic Concurrency (Skenario B)**:
   * Perubahan status divalidasi menggunakan *State Machine* (`Pending` -> `Confirmed` -> `Shipped` -> `Delivered`, atau `Cancelled` dari `Pending`/`Confirmed`).
   * Entitas `Order` dilengkapi kolom `[Timestamp] byte[] RowVersion`. Jika dua admin mengubah status pesanan yang sama secara bersamaan, admin kedua akan memicu `DbUpdateConcurrencyException` yang diterjemahkan menjadi `409 Conflict`.
7. **Global Exception Handling (`GlobalExceptionHandler`)**:
   * Seluruh *exception* ditangkap secara terpusat dan diformat menjadi JSON standar **RFC 7807 (`ProblemDetails`)** dengan HTTP status code yang konsisten (`400`, `404`, `409`, `422`, `500`).

---

## 🛡️ Analisis 2 Potensi Race Condition Tambahan

Selain skenario utama (Skenario A, B, dan C), sistem ini juga mengantisipasi dua potensi *race condition* berikut:

1. **Duplicate Product ID dalam Satu Payload Order (*Self-Race & Deadlock*)**
   * **Masalah**: *Client* mengirimkan array `items` berisi produk yang sama lebih dari satu kali dalam satu *request* (contoh: membeli Product ID `1` sebanyak `8` unit dan `8` unit lagi saat stok tersisa `15`), atau dua transaksi memesan kombinasi produk dengan urutan terbalik (`[A, B]` vs `[B, A]`).
   * **Solusi**: Aplikasi melakukan agregasi kuantitas (`GroupBy(i => i.ProductId)`) sebelum menyentuh database, serta mengurutkan daftar produk berdasarkan `ProductId` secara *ascending* (`OrderBy(x => x.ProductId)`) agar penguncian baris (*row lock*) di SQL Server selalu terjadi dalam urutan yang konsisten.
2. **Pembatalan Order Bersamaan (*Double Stock Refund*)**
   * **Masalah**: Dua *request* `POST /api/Orders/{id}/cancel` masuk bersamaan untuk pesanan yang sama. Tanpa penguncian, status berubah menjadi `Cancelled` dua kali dan stok produk bertambah dua kali lipat.
   * **Solusi**: Kombinasi validasi *state machine* dan pengecekan `RowVersion` (*Optimistic Locking*) pada tabel `Orders` menjamin hanya satu transaksi pembatalan yang berhasil melakukan *commit* dan mengeksekusi pengembalian stok.

---

## 🚀 Cara Menjalankan Aplikasi

1. **Pastikan SQL Server / LocalDB Aktif**:
   Periksa string koneksi di `src/OrderManagement.Api/appsettings.json`:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=(localdb)\MSSQLLocalDB;Database=OrderManagementDb;Trusted_Connection=True;TrustServerCertificate=True;"
   }
   ```
2. **Jalankan API**:
   ```bash
   cd src/OrderManagement.Api
   dotnet run
   ```
   *(Database `OrderManagementDb`, tabel, Check Constraint, dan data awal produk otomatis dibuat saat aplikasi pertama kali dijalankan).*
3. **Akses Dokumentasi & Demo UI**:
   * **Swagger UI**: `http://localhost:5000/swagger`
   * **Dashboard Simulasi Concurrency (Opsional)**: `http://localhost:5000`

---

## 🧪 Strategi Pengujian & Alasan Teknis (Testing)

Pengujian otomatis ditempatkan pada project `tests/OrderManagement.IntegrationTests/ConcurrencyTests.cs` dan dapat dijalankan menggunakan perintah `dotnet test` atau melalui **Test Explorer** di Visual Studio.

### Mengapa Pengujian Ini Sangat Bernilai?

1. **Menggunakan SQL Server Asli, Bukan In-Memory Database**:
   * *Unit test* biasa atau *EF Core In-Memory Database* tidak mendukung mekanisme *transaction isolation*, *row-level locking*, *Unique Index constraint violation*, maupun kalkulasi kolom `rowversion`.
   * Dengan menggunakan `WebApplicationFactory<Program>` yang terhubung langsung ke SQL Server, pengujian memvalidasi perilaku konkurensi yang identik dengan lingkungan *production*.
2. **Simulasi Parallel Execution Nyata (`Task.WhenAll`)**:
   * Ketiga pengujian inti menggunakan `Task.WhenAll` untuk menembakkan dua HTTP *request* secara bersamaan di milidetik yang sama:
     * **`ScenarioA_ConcurrentOrders_ShouldPreventOverselling`**: Dua *request* memesan masing-masing `10` unit pada produk berstok `15`. Terbukti satu transaksi sukses (`201 Created`), satu gagal (`409 Conflict`), dan sisa stok di database tepat `5` (tidak pernah minus).
     * **`ScenarioB_ConcurrentStatusUpdates_ShouldHandleOptimisticLocking`**: Dua admin mengubah status pesanan yang sama secara bersamaan (`Confirmed` vs `Cancelled`). Terbukti satu berhasil (`200 OK`) dan satu ditolak (`409 Conflict` / `422 Unprocessable Entity`).
     * **`ScenarioC_DuplicateConcurrentRequestsWithSameIdempotencyKey_ShouldCreateOnlyOneOrder`**: Dua *request* identik dengan `Idempotency-Key` yang sama masuk bersamaan. Terbukti hanya **1 order** yang tercipta di database dan kedua *request* menerima `OrderId` yang sama persis.
