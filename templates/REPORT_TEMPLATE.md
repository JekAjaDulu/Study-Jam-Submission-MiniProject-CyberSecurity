### B. Template `templates/REPORT_TEMPLATE.md`

```markdown
# Laporan Bug Bounty — OWASP NodeGoat

* **Nama Lengkap:** [Isi Nama Lengkap]
* **Email Terdaftar:** [Isi Email]
* **Tanggal Pengujian:** [DD/MM/YYYY]
* **Target:** OWASP NodeGoat

---

## Ringkasan Eksekutif (Executive Summary)

| No | Judul Kerentanan | Kategori OWASP | Tingkat Keparahan (Severity) | Endpoint / Fitur Terdampak |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [Contoh: Reflected XSS pada Halaman Contributions] | A03:2021 - Injection | Medium / High | `/contributions` |
| 2 | [Contoh: NoSQL Injection pada Halaman Login] | A03:2021 - Injection | Critical | `/login` |

---

## Temuan #1: [Judul Kerentanan]

### 1. Informasi Kerentanan
* **Kategori OWASP:** [Misal: A01:2021 - Broken Access Control / A03:2021 - Injection]
* **Severity:** [Critical / High / Medium / Low / Informational]
* **Endpoint / Lokasi:** [Misal: `POST /contributions` atau file `app/routes/contributions.js`]

### 2. Deskripsi
[Jelaskan secara ringkas apa kerentanan yang ditemukan dan penyebab teknisnya pada aplikasi OWASP NodeGoat.]

### 3. Langkah Reproduksi (Steps to Reproduce)
1. Login ke aplikasi OWASP NodeGoat menggunakan akun pengguna standar.
2. Buka menu `[Nama Menu]` pada endpoint `[URL]`.
3. Masukkan payload berikut pada kolom `[Nama Input]`:
   ```text
   [Tempelkan payload atau permintaan HTTP dari Burp Suite / curl di sini]
Klik tombol [Submit] dan amati respons aplikasi.

4. Bukti Eksploitasi (Proof of Concept / PoC)
[Sertakan tangkapan layar yang memperlihatkan payload dan dampak keberhasilan eksploitasi. Pastikan nama file sama persis dengan yang ada di folder assets/.]

5. Dampak (Impact)
[Jelaskan risiko yang dapat terjadi jika kerentanan ini dieksploitasi oleh penyerang, misalnya pencurian sesi, akses data pengguna lain, atau eksekusi kode.]

6. Rekomendasi Perbaikan (Remediation)
[Jelaskan cara memperbaiki kerentanan tersebut, sebaiknya sertakan contoh potongan kode perbaikan pada Node.js/Express.]

Temuan #2: [Judul Kerentanan]
(Salin struktur poin 1 sampai 6 di atas untuk setiap temuan tambahan)
