# Laporan Mini-Project Keamanan Aplikasi Web (OWASP NodeGoat)

* **Nama Lengkap:** Dzaki Ahmad Farid
* **Email Terdaftar:** dzakiahmadfarid@gmail.com (GitHub: JekAjaDulu)
* **Target:** OWASP NodeGoat (`http://localhost:4000`)

---

## Ringkasan Eksekutif (Executive Summary)

| No | Judul Kerentanan | Kategori OWASP | Severity | Endpoint Terdampak | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Insecure Direct Object Reference (IDOR) | A01:2021 - Broken Access Control | High | `/allocations/:userId` | Fixed & Verified |
| 2 | Stored Cross-Site Scripting (Stored XSS) | A03:2021 - Injection | High | `/profile` | Fixed & Verified |
| 3 | Server-Side JavaScript (SSJS) Injection | A03:2021 - Injection | Critical | `/contributions` | Fixed & Verified |

---

## Temuan #1: Insecure Direct Object Reference (IDOR)
* **Kategori OWASP:** A01:2021 - Broken Access Control
* **Severity:** High
* **Endpoint / Lokasi:** `GET /allocations/:userId` (`app/routes/allocations.js`)
* **Deskripsi:** Fungsi `displayAllocations` mengambil parameter `userId` langsung dari URL (`req.params.userId`) tanpa memverifikasi kecocokannya dengan sesi pengguna yang sedang login (`req.session.userId`).
* **Langkah Reproduksi:** Login sebagai `user1`, lalu ubah URL menjadi `http://localhost:4000/allocations/1`. Aplikasi menampilkan data alokasi aset milik **Node Goat Admin**.
* **Bukti Eksploitasi (PoC):**
![Bukti Eksploitasi IDOR](assets/poc-1.png)
* **Perbaikan & Verifikasi:** Mengubah `const { userId } = req.params;` menjadi `const { userId } = req.session;` di `app/routes/allocations.js`. Setelah container dibangun ulang, akses ke `/allocations/1` tetap menampilkan data milik `user1`.

---

## Temuan #2: Stored Cross-Site Scripting (Stored XSS)
* **Kategori OWASP:** A03:2021 - Injection
* **Severity:** High
* **Endpoint / Lokasi:** `POST /profile` (`app/routes/profile.js` & `app/views/profile.html`)
* **Deskripsi:** Input kolom profil (`lastName`, `firstName`, `address`) disimpan ke MongoDB dan dirender ke templat HTML (yang menonaktifkan *auto-escaping*) tanpa *HTML entity encoding*.
* **Langkah Reproduksi:** Buka menu **Profile**, masukkan `<script>alert('XSS_PoC_NodeGoat')</script>` pada kolom **Last Name**, lalu klik **Submit**. Peramban mengeksekusi skrip dan memunculkan pop-up alert.
* **Bukti Eksploitasi (PoC):**
![Bukti Eksploitasi Stored XSS](assets/poc-2.png)
* **Perbaikan & Verifikasi:** Menerapkan `ESAPI.encoder().encodeForHTML(...)` pada `doc.lastName`, `doc.firstName`, dan `doc.address` di `displayProfile` maupun `handleProfileUpdate` pada `app/routes/profile.js`. Setelah *rebuild* Docker, pop-up alert tidak lagi muncul.

---

## Temuan #3: Server-Side JavaScript (SSJS) Injection
* **Kategori OWASP:** A03:2021 - Injection
* **Severity:** Critical
* **Endpoint / Lokasi:** `POST /contributions` (`app/routes/contributions.js`)
* **Deskripsi:** Fungsi `handleContributionsUpdate` memproses input numerik (`preTax`, `afterTax`, `roth`) menggunakan fungsi `eval()`, memungkinkan eksekusi ekspresi JavaScript di sisi server Node.js.
* **Langkah Reproduksi:** Buka menu **Contributions**, masukkan `10 + 15` pada kolom **Pre-Tax (%)**, lalu klik **Submit**. Server mengevaluasi ekspresi menjadi `25 %`.
* **Bukti Eksploitasi (PoC):**
![Bukti Eksploitasi SSJS Injection](assets/poc-3.png)
* **Perbaikan & Verifikasi:** Mengganti `eval(req.body.preTax)` (serta `afterTax` dan `roth`) menjadi `parseInt(..., 10)` pada `app/routes/contributions.js`. Pengujian ulang dengan `10 + 15` hanya membaca nilai awal `10 %`.
