# Order Management REST API (.NET 10 & SQL Server)

REST API untuk sistem manajemen pesanan (*Order Management*) yang dirancang untuk menangani skenario *high-concurrency*, *idempotency*, manajemen stok atomik, serta pelacakan terstruktur menggunakan **.NET 10** dan **SQL Server**.

---

## 1. Arsitektur & Solusi Concurrency

| Skenario / Kebutuhan | Strategi Solusi | Mekanisme Teknis |
| :--- | :--- | :--- |
| **Skenario A: Stock Deduction Race Condition** | **Atomic SQL Update + Check Constraint** | Menggunakan `ExecuteUpdateAsync` (`UPDATE Products SET StockQuantity = StockQuantity - @qty WHERE Id = @id AND StockQuantity >= @qty`) di dalam transaksi database, ditambah constraint `CK_Product_Stock_NonNegative` di SQL Server. |
| **Skenario B: Concurrent Order Status Update** | **Optimistic Concurrency Control (`RowVersion`)** | Entitas `Order` memiliki kolom `[Timestamp] byte[] RowVersion`. Jika dua admin mengubah status bersamaan, transaksi kedua memicu `DbUpdateConcurrencyException` dan mengembalikan HTTP `409 Conflict`. |
| **Skenario C: Duplicate Request / Idempotency** | **Database Unique Key Lock (`IdempotencyRecords`)** | Header `Idempotency-Key` disimpan sebagai Primary Key di tabel `IdempotencyRecords` sebelum proses bisnis berjalan. Request duplikat yang masuk bersamaan akan tertahan oleh *Unique Constraint* SQL Server dan menerima respons pesanan yang sudah dibuat. |
| **Observability & Error Handling** | **Serilog + Correlation ID + RFC 7807 (`ProblemDetails`)** | Setiap request memiliki `X-Correlation-ID` pada header dan log context. Semua error ditangani terpusat oleh `GlobalExceptionHandler` (`IExceptionHandler`). |

---

## 2. Identifikasi 2 Race Condition Tambahan & Solusinya

1. **Duplicate Product ID dalam Satu Payload Order (*Self-Race & Deadlock*):**
   - **Masalah:** Payload berisi item dengan `ProductId` yang sama lebih dari satu kali (misal: `ProductId: 1` qty `8` dan `ProductId: 1` qty `8` saat stok `15`), atau dua transaksi mengunci produk dengan urutan berbeda sehingga memicu *Deadlock*.
   - **Solusi:** Melakukan agregasi (`GroupBy(i => i.ProductId)`) di layer service sebelum menyentuh database, serta mengurutkan `OrderBy(x => x.ProductId)` secara *ascending* agar urutan penguncian baris di SQL Server selalu konsisten.

2. **Concurrent Order Cancellation (*Double Stock Refund*):**
   - **Masalah:** Dua request `POST /api/orders/{id}/cancel` dikirim bersamaan. Tanpa penguncian, stok dapat dikembalikan dua kali lipat.
   - **Solusi:** Kombinasi validasi *state machine* (`Pending`/`Confirmed` -> `Cancelled`) dan `RowVersion` pada tabel `Orders` menjamin hanya satu transaksi pembatalan yang berhasil melakukan commit dan mengembalikan stok.

---

## 3. Cara Menjalankan Project

1. Pastikan **SQL Server** berjalan secara lokal, lalu sesuaikan `ConnectionStrings:DefaultConnection` pada `src/OrderManagement.Api/appsettings.json` jika diperlukan.
2. Buka terminal di root folder dan jalankan API (database akan otomatis dibuat melalui `Database.EnsureCreated()` saat startup):
   ```bash
   dotnet run --project src/OrderManagement.Api
   ```
3. Buka dokumentasi interaktif API di browser:
   - **Swagger UI:** `http://localhost:5000/swagger`
   - **OpenAPI JSON:** `http://localhost:5000/openapi/v1.json`
4. Jalankan seluruh **Integration & Concurrency Tests**:
   ```bash
   dotnet test
   ```
