# Test Integration Analyst - PT. XYZ

## 1. Deskripsi Diagram

Secara garis besar, diagram ini menggambarkan arsitektur integrasi untuk aplikasi pinjaman online PT. XYZ, mulai dari sisi client/background process, service backend, layer integrasi, sampai ke sistem inti perbankan beserta tools pendukungnya.

Penjelasan tiap komponen pada diagram:

1. **Service Worker (kiri atas)**
   Berperan menangani proses di background pada sisi aplikasi (mobile/web), misalnya untuk caching data ringan, sinkronisasi ulang saat koneksi tidak stabil, atau menerima notifikasi status pengajuan pinjaman.

2. **Backend Service / Spring Boot & Sync Process (kotak kiri tengah)**
   Tiga pasang ikon Spring dan ikon sinkronisasi di dalam satu blok menggambarkan beberapa service backend yang dipisah sesuai domain fiturnya (atau dijalankan dalam beberapa instance), misalnya untuk layanan registrasi/KYC, pengajuan pinjaman, dan pembayaran cicilan. Ikon panah melingkar menunjukkan adanya proses sinkronisasi data antar service maupun ke sistem eksternal.

3. **SOA / Service Oriented Architecture (tengah)**
   Menjadi layer integrasi yang menghubungkan service-service aplikasi dengan sistem di belakangnya. Pada gambar terlihat empat pilar SOA (People, Process, Platform, Practice), yang intinya memastikan layanan terstandar, bisa dipakai ulang (reusable), dan alur integrasinya rapi.

4. **Core Banking System (kanan atas)**
   Sistem inti tempat pencatatan seluruh data dan transaksi finansial, seperti data nasabah, rekening, limit kredit, pencairan dana (disbursement), hingga mutasi pembayaran angsuran.

5. **OpenAPI 3.1 (kanan bawah)**
   Standar spesifikasi/kontrak API yang dipakai sebagai acuan bersama antara tim mobile, backend, dan integrasi Core Banking agar format endpoint, request, response, dan autentikasi konsisten.

6. **Jenkins & Kibana (kiri bawah)**
   Tools pendukung operasional:
   - **Jenkins** untuk kebutuhan CI/CD (otomatisasi build, testing, dan deployment setiap ada pembaruan di service).
   - **Kibana** untuk monitoring dan melihat log aktivitas service, sehingga kalau ada kendala integrasi atau transaksi gagal ke Core Banking bisa cepat ditelusuri.

---

## 2. Rancangan Spesifikasi API

Untuk menangani alur utama pada aplikasi pinjaman online, berikut contoh rancangan spesifikasi API yang saling berkorelasi mulai dari simulasi, pengajuan, cek status, sampai pembayaran cicilan. Seluruh payload menggunakan format `camelCase`, nilai numerik diformat sebagai string decimal 2 angka di belakang koma, serta menggunakan `status`, `responseCode`, dan `errorCode` berbasis kode agar detail error internal tidak terekspos langsung ke client.

### Header Umum

Semua endpoint di bawah menggunakan header berikut:

```text
Authorization: Bearer <accessToken>
Content-Type: application/json
```

---

### 2.1 Simulasi Pinjaman

- **Endpoint**: `/api/v1/loans/simulate`
- **Method**: `POST`
- **Deskripsi**: Menghitung estimasi cicilan dan total pengembalian sebelum nasabah mengajukan pinjaman.

**Request Body**

```json
{
  "userId": "019b0c2e-7a10-7d3a-8b4e-1f2a3c4d5e6f",
  "loanAmount": "5000000.00",
  "tenorMonths": "6.00"
}
```

**Response `200 OK`**

```json
{
  "status": "00",
  "responseCode": "20000",
  "responseMessage": "Loan simulation calculated successfully",
  "data": {
    "loanAmount": "5000000.00",
    "tenorMonths": "6.00",
    "monthlyInterestRate": "2.50",
    "adminFee": "100000.00",
    "estimatedMonthlyInstallment": "958333.33",
    "totalRepayment": "5750000.00"
  }
}
```

**Response `400 Bad Request`**

```json
{
  "status": "01",
  "responseCode": "40000",
  "errorCode": "E1001",
  "responseMessage": "Invalid loan amount or tenor"
}
```

---

### 2.2 Pengajuan Pinjaman

- **Endpoint**: `/api/v1/loans/apply`
- **Method**: `POST`
- **Deskripsi**: Mengirimkan pengajuan pinjaman dari aplikasi mobile, lalu diteruskan ke Core Banking untuk verifikasi data dan pencatatan pengajuan.

**Request Body**

```json
{
  "userId": "019b0c2e-7a10-7d3a-8b4e-1f2a3c4d5e6f",
  "loanAmount": "5000000.00",
  "tenorMonths": "6.00",
  "purpose": "Working capital",
  "bankAccountNumber": "1234567890"
}
```

**Response `201 Created`**

```json
{
  "status": "00",
  "responseCode": "20100",
  "responseMessage": "Loan application submitted successfully",
  "data": {
    "loanId": "019c5f8a-1b20-7e4c-9a12-4b6c8d0e2f1a",
    "applicationStatus": "01",
    "loanAmount": "5000000.00",
    "tenorMonths": "6.00",
    "estimatedMonthlyInstallment": "958333.33"
  }
}
```

**Response `400 Bad Request`**

```json
{
  "status": "01",
  "responseCode": "40000",
  "errorCode": "E1002",
  "responseMessage": "Invalid bank account number"
}
```

**Response `500 Internal Server Error`**

```json
{
  "status": "99",
  "responseCode": "50000",
  "errorCode": "E5001",
  "responseMessage": "Unable to process request, please try again later"
}
```

---

### 2.3 Cek Status & Detail Pinjaman

- **Endpoint**: `/api/v1/loans/{loanId}`
- **Method**: `GET`
- **Deskripsi**: Mengambil status terkini pengajuan maupun informasi cicilan aktif berdasarkan `loanId` yang didapat dari endpoint pengajuan.

**Response `200 OK`**

```json
{
  "status": "00",
  "responseCode": "20000",
  "responseMessage": "Loan details retrieved successfully",
  "data": {
    "loanId": "019c5f8a-1b20-7e4c-9a12-4b6c8d0e2f1a",
    "userId": "019b0c2e-7a10-7d3a-8b4e-1f2a3c4d5e6f",
    "applicationStatus": "03",
    "approvedAmount": "5000000.00",
    "tenorMonths": "6.00",
    "monthlyInstallment": "958333.33",
    "remainingInstallments": "6.00",
    "nextDueDate": "2027-01-08"
  }
}
```

**Response `404 Not Found`**

```json
{
  "status": "01",
  "responseCode": "40400",
  "errorCode": "E2001",
  "responseMessage": "Loan record not found"
}
```

---

### 2.4 Pembayaran Cicilan

- **Endpoint**: `/api/v1/loans/{loanId}/repayments`
- **Method**: `POST`
- **Deskripsi**: Mencatat pembayaran cicilan untuk pinjaman aktif dan melakukan sinkronisasi mutasi pembayaran ke Core Banking.

**Request Body**

```json
{
  "userId": "019b0c2e-7a10-7d3a-8b4e-1f2a3c4d5e6f",
  "refNo": "20270108101530000123",
  "installmentNumber": "1.00",
  "paymentAmount": "958333.33",
  "paymentMethod": "VIRTUAL_ACCOUNT"
}
```

**Response `200 OK`**

```json
{
  "status": "00",
  "responseCode": "20000",
  "responseMessage": "Loan repayment processed successfully",
  "data": {
    "transactionId": "019d014b-3c80-7f91-a3b5-9e8d7c6b5a40",
    "refNo": "20270108101530000123",
    "loanId": "019c5f8a-1b20-7e4c-9a12-4b6c8d0e2f1a",
    "installmentNumber": "1.00",
    "paymentAmount": "958333.33",
    "paymentStatus": "00",
    "remainingInstallments": "5.00",
    "paidAt": "2027-01-08T10:15:30Z"
  }
}
```

**Response `400 Bad Request`**

```json
{
  "status": "01",
  "responseCode": "40000",
  "errorCode": "E3001",
  "responseMessage": "Payment amount does not match the billed installment"
}
```

**Response `500 Internal Server Error`**

```json
{
  "status": "99",
  "responseCode": "50000",
  "errorCode": "E5001",
  "responseMessage": "Unable to process request, please try again later"
}
```

---

### Referensi Code

| Code | Field | Keterangan |
| :--- | :--- | :--- |
| `00` | `status` | Success |
| `01` | `status` | Failed (validasi / data tidak ditemukan) |
| `99` | `status` | System / integration error |
| `01` | `applicationStatus` | Pending Review |
| `02` | `applicationStatus` | Approved |
| `03` | `applicationStatus` | Disbursed |
| `04` | `applicationStatus` | Rejected |
| `00` | `paymentStatus` | Paid |
| `01` | `paymentStatus` | Pending |
| `02` | `paymentStatus` | Failed |
| `20000` | `responseCode` | Request berhasil diproses (`200 OK`) |
| `20100` | `responseCode` | Resource berhasil dibuat (`201 Created`) |
| `40000` | `responseCode` | Kesalahan validasi request (`400 Bad Request`) |
| `40400` | `responseCode` | Data tidak ditemukan (`404 Not Found`) |
| `50000` | `responseCode` | Gangguan sistem/integrasi (`500 Internal Server Error`) |
| `E1001` | `errorCode` | Nominal atau tenor pinjaman di luar ketentuan |
| `E1002` | `errorCode` | Nomor rekening tidak valid atau belum terverifikasi |
| `E2001` | `errorCode` | `loanId` tidak ditemukan |
| `E3001` | `errorCode` | Nominal pembayaran cicilan tidak sesuai tagihan |
| `E5001` | `errorCode` | Timeout atau gangguan koneksi ke sistem downstream (Core Banking) |
