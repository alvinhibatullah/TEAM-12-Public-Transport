<div align="center">

# 🚆 TEAM-12 Public Transport — Integrasi Sistem Enterprise

**Platform Microservices Transportasi Publik Berbasis Docker Compose & Nginx API Gateway**

[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Nginx](https://img.shields.io/badge/API%20Gateway-Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![Laravel](https://img.shields.io/badge/Laravel-12%20%26%2013-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Cache-Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![RabbitMQ](https://img.shields.io/badge/Event%20Bus-RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)

</div>

---

## 📖 Tentang Proyek

Repositori ini mengintegrasikan seluruh layanan (*microservices*) sistem transportasi publik milik **TEAM-12** ke dalam satu ekosistem terpadu menggunakan **Docker Compose** dan **Nginx API Gateway**.

Melalui jaringan internal bersama (`team-12-network`), setiap layanan berjalan secara independen dengan database masing-masing, namun dapat diakses melalui satu pintu gerbang terpusat (*single entry point*) pada port `80` serta saling terhubung dengan infrastruktur enterprise **IAE** (**SSO JWT**, **SOAP Legacy Audit**, dan **RabbitMQ**).

---

## 👥 Anggota Kelompok (TEAM-12)

| Nama | NIM | Layanan yang Ditangani |
| :--- | :---: | :--- |
| **Alvin Hibatullah** | `102022430022` | 🚌 Service Rute & Jadwal |
| **Bayu** | `102022400251` | 🎫 Service Tiket & Pembayaran |
| **Renaya** | `102022400154` | ⏱️ Service Notifikasi Delay |

---

## 🏗️ Arsitektur & Komponen Sistem

Seluruh container saling berkomunikasi melalui jaringan bridge Docker `team-12-network`:

```mermaid
flowchart LR
    Client["Client / Browser / Postman"] --> GW["Nginx API Gateway (:80)"]

    subgraph NET["Docker Network: team-12-network"]
        GW -->|"/api/v1/schedules"| S1["Rute & Jadwal (rute-jadwal-app)"]
        GW -->|"/api/v1/tickets & /graphql"| S2["Tiket & Pembayaran (ticket-pembayaran)"]
        GW -->|"/api/v1/delays"| S3["Notifikasi Delay (notifikasi-web)"]

        S1 --- DB1[("rute-jadwal-db (MySQL 8.4)")]
        S2 --- DB2[("ticket-pembayaran-db (MySQL 8.0)")]
        S2 --- RD2[("ticket-pembayaran-redis (Redis)")]
        S3 --- DB3[("notifikasi-db (MySQL)")]
    end

    S1 -.-> IAE["IAE Central Cloud (SSO JWT, SOAP Audit, RabbitMQ)"]
    S2 -.-> IAE
    S3 -.-> IAE
```

### Ringkasan Layanan

| Komponen | Container Utama | Penyimpanan | Tanggung Jawab |
| :--- | :--- | :--- | :--- |
| **API Gateway** | `team-12-api-gateway` (Nginx) | — | Pintu masuk tunggal (`:80`) yang merutekan request REST, Swagger, dan GraphQL ke service internal. |
| **Rute & Jadwal** | `rute-jadwal-app` (Laravel 13 / Sail) | `rute-jadwal-db` (MySQL 8.4) | Pengelolaan rute, jadwal keberangkatan, verifikasi JWT SSO, audit SOAP, & publish event `schedule.created`. |
| **Tiket & Pembayaran** | `ticket-pembayaran-web`, `ticket-pembayaran-app` (Laravel 12) | `ticket-pembayaran-db` (MySQL 8.0), `ticket-pembayaran-redis` | Pemesanan tiket (`UUID`), pembayaran (`LUNAS`), validasi `X-IAE-KEY` + JWT, consumer RabbitMQ, & GraphQL. |
| **Notifikasi Delay** | `notifikasi-web`, `notifikasi-app` | `notifikasi-db` (MySQL) | Pencatatan dan penyiaran kendala keterlambatan armada secara asinkron. |

---

## 🔀 Routing API Gateway (`http://localhost`)

| Layanan | Endpoint REST API | Dokumentasi & Playground |
| :--- | :--- | :--- |
| **Rute & Jadwal** | `http://localhost/api/v1/schedules` | `/schedules/api-docs` • `/schedules/docs-json` |
| **Tiket & Pembayaran** | `http://localhost/api/v1/tickets` | `/tickets/api-docs` • `/tickets/docs-json` • `/graphql` • `/graphql-playground` |
| **Notifikasi Delay** | `http://localhost/api/v1/delays` | `/delays/api-docs` • `/delays/docs-json` |

---

## 📂 Struktur Repositori

```text
TEAM-12-Public-Transport/
├── Gateway/
│   └── nginx.conf                  # Konfigurasi Reverse Proxy & API Gateway
├── Services/
│   ├── Rute-Jadwal/                # Microservice Rute & Jadwal (Alvin Hibatullah)
│   ├── Ticket-Pembayaran/          # Microservice Tiket & Pembayaran (Bayu)
│   └── Notifikasi/                 # Dokumentasi & konfigurasi Notifikasi Delay (Renaya)
├── docker-compose.yml              # Orkestrasi seluruh container & team-12-network
└── README.md
```

---

## 🚀 Cara Menjalankan Layanan (Docker)

Pastikan **Docker Desktop** sudah aktif, lalu jalankan perintah berikut di root folder proyek:

```bash
# 1. Nyalakan semua container gabungan
docker compose up -d

# 2. Lakukan migrasi database untuk Rute & Jadwal
docker exec -it rute-jadwal-app php artisan migrate --seed

# 3. Lakukan migrasi database untuk Ticket & Pembayaran
docker exec -it ticket-pembayaran-app php artisan migrate --seed

# 4. Lakukan migrasi database untuk Notifikasi Delay
docker exec -it notifikasi-app php artisan migrate
```

Setelah seluruh container aktif, layanan dapat diakses langsung melalui API Gateway:
- **API Rute & Jadwal:** `http://localhost/api/v1/schedules`
- **API Tiket & Pembayaran:** `http://localhost/api/v1/tickets`
- **API Notifikasi Delay:** `http://localhost/api/v1/delays`

---

## 📝 Rekap Log Prompting AI Kelompok

Berikut adalah catatan rekap penggunaan AI untuk membantu menyelesaikan kendala pemrograman selama pengerjaan proyek dari **Tugas 2**, **Tugas 3**, hingga **Tugas Besar**.

<details open>
<summary><strong>1. Bagian Layanan Rute & Jadwal (Alvin Hibatullah — 102022430022)</strong></summary>

#### Tugas 2 (Docker & Database)
- Cara mematikan Laragon agar tidak terjadi bentrok port dengan Docker di Windows.
- Mencari letak konfigurasi password database bawaan pada file docker compose Laravel Sail.
- Mengatasi kendala command docker sail not found di PowerShell Windows.
- Solusi error format waktu MySQL "incorrect datetime value" saat mengisi seeder jadwal.
- Mengatur `cors.php` agar tidak memicu CORS error saat diakses dari client luar.

#### Tugas 3 (SSO, SOAP, RabbitMQ)
- Pembuatan middleware verifikasi tanda tangan JWT RS256 menggunakan library `firebase-jwt`.
- Menyusun XML payload request secara manual untuk integrasi SOAP audit trail tanpa PHP-SOAP extension.
- Cara membaca dan mengambil data receipt number dari XML response server SOAP menggunakan `SimpleXMLElement`.
- Format payload JSON yang tepat untuk dipublikasikan ke broker RabbitMQ pusat.
- Menyesuaikan parameter SSO token dengan menambahkan field `nim` mahasiswa sesuai aturan baru.

#### Tugas Besar (API Gateway & Jaringan Docker)
- Menyatukan container Laravel Sail dan container PHP Nginx ke dalam satu network eksternal `team-12-network`.
- Solusi agar autoload composer tidak mengalami hang saat container database belum sepenuhnya aktif.
- Cara melakukan request API internal antar-container di Docker menggunakan hostname.

</details>

<details open>
<summary><strong>2. Bagian Layanan Tiket & Pembayaran (Bayu — 102022400251)</strong></summary>

#### Tugas 2 (Docker & Database)
- Membuat Dockerfile berbasis `php:8.2-fpm` dan memasang ekstensi `pdo_mysql` untuk koneksi database.
- Mengatur konfigurasi Nginx default agar request PHP-FPM diteruskan ke port `9000` container aplikasi.
- Menyusun seeder data tiket dan transaksi pembayaran untuk inisialisasi awal database.
- Mengatasi error database connection refused pada container Laravel saat pertama kali dinyalakan bersama MySQL.

#### Tugas 3 (SSO, SOAP, RabbitMQ)
- Membuat logika penanganan dan penyimpanan log audit XML untuk dikirimkan via client SOAP.
- Membuat consumer/subscriber RabbitMQ di Laravel menggunakan package `php-amqplib` untuk menangkap event `schedule.created` dari service Rute-Jadwal.
- Mengimplementasikan middleware validasi token M2M dari SSO dengan mencocokkan `nim` dan `api_key`.
- Mengatasi masalah antrean RabbitMQ yang tidak otomatis terbuat (`declare queue`) saat container consumer dijalankan.

#### Tugas Besar (API Gateway & Jaringan Docker)
- Menghubungkan container Nginx `ticket-pembayaran-web` ke jaringan bersama kelompok.
- Menguji koneksi pemanggilan API internal ke container `rute-jadwal-app` untuk mencocokkan ketersediaan jadwal sebelum tiket dibuat.

</details>

<details open>
<summary><strong>3. Bagian Notifikasi Delay (Renaya — 102022400154)</strong></summary>

#### Tugas 2 (Docker & Database)
- Menginisialisasi arsitektur database `notification_delay_db` untuk menyimpan data log notifikasi dan antrean delay.
- Menyusun skema migrasi tabel `delays` yang mencakup field `schedule_code`, `reason`, dan `delay_minutes` untuk kebutuhan tracking transaksi kritis.
- Mengonfigurasi koneksi database di dalam container Docker agar terhubung dengan layanan mikro lainnya dalam satu network yang sama.

#### Tugas 3 (SSO, SOAP, RabbitMQ)
- Pengembangan Service untuk menangani notification delay secara asinkronus menggunakan RabbitMQ.
- Implementasi `RabbitMqService` menggunakan pendekatan HTTP API (RabbitMQ Management Plugin) untuk pengiriman pesan event notification.
- Pembuatan route API `POST /api/test-rabbit` untuk pengujian integrasi publisher ke antrean pesan.
- Implementasi `ApiKeyMiddleware` untuk mengamankan akses API dengan verifikasi header `X-IAE-KEY` (NIM: `102022400154`).
- Integrasi `AuditService` untuk mengirimkan data transaksi ke sistem SOAP Legacy sebagai syarat validasi transaksi kritis.
- Penyusunan dokumen `analisis_tugas_3.md` yang merinci justifikasi transaksi kritis (data delay jadwal) yang memerlukan audit SOAP dan notifikasi RabbitMQ.
- Penyusunan Sequence Diagram untuk interaksi layanan `notification-delay-service` dengan SSO dan sistem Cloud Pusat.
- Pemetaan role pengguna ke tabel lokal setelah berhasil menangkap payload JWT dari SSO.

#### Tugas Besar (API Gateway & Jaringan Docker)
- Mengunggah source code service Notifikasi Delay ke repositori kelompok.
- Memperbarui dokumentasi `README.md` kelompok untuk menambahkan log pengerjaan service Notifikasi Delay.

</details>
