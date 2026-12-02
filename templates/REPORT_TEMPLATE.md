# Laporan Bug Bounty — OWASP NodeGoat

* **Nama Lengkap:** [Isi Nama Lengkap]
* **Email Terdaftar:** [Isi Email]
* **Tanggal Pengujian:** [DD/MM/YYYY]
* **Target:** OWASP NodeGoat

---

## Ringkasan Eksekutif (Executive Summary)

| No | Judul Kerentanan | Kategori OWASP | Severity | Endpoint / Fitur Terdampak |
| :---: | :--- | :--- | :---: | :--- |
| 1 | [Contoh: Reflected XSS pada Halaman Contributions] | A03:2021 - Injection | High | `/contributions` |
| 2 | [Contoh: NoSQL Injection pada Halaman Login] | A03:2021 - Injection | Critical | `/login` |

---

## Temuan #1: [Judul Kerentanan]

### 1. Informasi Kerentanan
* **Kategori OWASP:** [Contoh: A01:2021 - Broken Access Control / A03:2021 - Injection]
* **Severity:** [Critical / High / Medium / Low / Informational]
* **Endpoint / Lokasi:** `[Contoh: POST /contributions atau app/routes/contributions.js]`

### 2. Deskripsi
[Jelaskan secara ringkas kerentanan yang ditemukan serta penyebab teknisnya pada aplikasi OWASP NodeGoat.]

### 3. Langkah Reproduksi (Steps to Reproduce)
1. Login ke aplikasi OWASP NodeGoat menggunakan akun pengguna standar.
2. Buka menu `[Nama Menu]` pada endpoint `[URL]`.
3. Masukkan payload berikut pada kolom `[Nama Input]`:

   ```text
   [Tempelkan payload atau permintaan HTTP dari Burp Suite / curl di sini]
   ```

4. Klik tombol `[Submit]` dan amati respons aplikasi yang muncul.

### 4. Bukti Eksploitasi (Proof of Concept / PoC)
> Pastikan gambar bukti sudah diunggah ke dalam folder `assets/` dan nama filenya sama persis (termasuk huruf besar dan kecil).

![Bukti Eksploitasi Temuan 1](./assets/poc-1.png)

### 5. Dampak (Impact)
[Jelaskan risiko yang dapat terjadi apabila kerentanan ini dieksploitasi oleh penyerang, misalnya pencurian sesi, akses data pengguna lain, atau eksekusi kode.]

### 6. Rekomendasi Perbaikan (Remediation)
[Jelaskan langkah mitigasi yang disarankan. Sertakan contoh perbaikan kode pada Node.js/Express jika memungkinkan.]

```javascript
// Contoh potongan kode perbaikan (opsional namun direkomendasikan)
```

---
## Temuan #2: [Judul Kerentanan]

> Salin seluruh struktur **poin 1 sampai 6** dari Temuan #1 di atas untuk mendokumentasikan temuan kedua dan seterusnya.

## Temuan #2: [Judul Kerentanan]

> Salin seluruh struktur **poin 1 sampai 6** dari Temuan #1 di atas untuk mendokumentasikan temuan kedua dan seterusnya.
