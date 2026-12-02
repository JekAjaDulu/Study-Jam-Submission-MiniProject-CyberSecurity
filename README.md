# Submission Mini Project — Cybersecurity Study Jam (OWASP NodeGoat)

Repositori ini merupakan tempat pengumpulan tugas akhir (Mini Project) berupa **Laporan Bug Bounty** dengan target aplikasi **OWASP NodeGoat** untuk Study Jam GDG on Campus Universitas Widyatama. Pull Request yang berstatus **Merged** menjadi syarat utama penerbitan **Sertifikat Mini Project**.

## Ketentuan Mini Project
* **Target Pengujian:** OWASP NodeGoat (dijalankan secara lokal).
* **Jumlah Temuan Minimal:** Minimal 3 kerentanan berbeda dari kategori OWASP Top 10, misalnya Injection, XSS, IDOR/Broken Access Control, atau Security Misconfiguration.
* **Tenggat Pengumpulan:** 12-12-2026 | 23:59 WIB
* **Aturan Ruang Lingkup (Scope):** Pengujian hanya boleh dilakukan pada environment OWASP NodeGoat yang telah ditentukan. Dilarang melakukan pengujian pada sistem atau domain di luar cakupan tugas.

## Struktur Folder Pengumpulan
Siapkan satu folder di komputer pribadi sebelum mengunggah ke GitHub dengan format penamaan `NamaLengkap_MiniProject_Cyber`:

```text
NamaLengkap_MiniProject_Cyber/
├── REPORT.md
└── assets/
    ├── poc-1.png
    ├── poc-2.png
    └── poc-3.png
```

* **`REPORT.md`**: Laporan hasil analisis kerentanan yang disusun mengikuti format pada file [`templates/REPORT_TEMPLATE.md`](./templates/REPORT_TEMPLATE.md).
* **`assets/`**: Folder berisi seluruh tangkapan layar (*screenshot*) bukti eksploitasi (PoC) yang ditautkan di dalam `REPORT.md`.

## Cara Pengumpulan
1. Siapkan folder `NamaLengkap_MiniProject_Cyber` berisi `REPORT.md` dan folder `assets/` di komputer Anda.
2. Klik tombol **Fork** di pojok kanan atas repositori ini, lalu klik **Create fork**.
3. Pada repositori hasil Fork di akun pribadi Anda, buka folder `submissions/`.
4. Klik **Add file → Upload files**.
5. Tarik (*drag and drop*) seluruh folder `NamaLengkap_MiniProject_Cyber` dari komputer Anda ke area upload, tunggu hingga seluruh file terupload, lalu klik **Commit changes**.
6. Buka file `submissions/NamaLengkap_MiniProject_Cyber/REPORT.md` di GitHub untuk memastikan format teks rapi dan seluruh gambar PoC tampil (tidak rusak).
7. Kembali ke halaman utama repositori Fork Anda, klik **Contribute → Open pull request**.
8. Isi formulir Pull Request yang muncul dengan lengkap, lalu klik **Create pull request**.
9. Tunggu peninjauan dari mentor. Jika status berubah menjadi **Merged**, tugas dinyatakan lulus dan tercatat untuk sertifikat.
