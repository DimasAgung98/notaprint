# Product Requirements Document (PRD)
**Project Name:** Web Labeling Minuman Kanovi Escape
**Platform:** Web App (Mobile-Optimized for Android)
**Target Hardware:** Android Device & Printer Bluetooth Iware C5813 (Thermal 58mm)
**Paper Type:** Sticker Label 60x40mm (Continuous / No Gap Sensor configuration)

## 1. Objective
Membangun sebuah aplikasi web internal (*single-page application*) yang ringan dan cepat untuk mencetak label pesanan minuman. Aplikasi ini bertujuan mempercepat alur kerja barista dengan menggantikan penulisan manual di gelas menggunakan stiker label otomatis.

## 2. Core Features
* **Form Input Cepat:** Field untuk memasukkan "Nama Menu/Pesanan" dan "Jumlah".
* **Auto-Reset:** Setelah tombol cetak ditekan, form harus otomatis kosong dan fokus kembali ke input awal untuk pesanan berikutnya.
* **Integrasi Print RawBT:** Mengirim data teks mentah (ESC/POS) langsung ke aplikasi RawBT Print Service di Android menggunakan sistem URL Scheme (`intent://`).
* **Kalibrasi Kertas Manual:** Karena printer tidak memiliki *gap sensor* untuk stiker, sistem harus menambahkan *line feed* (baris kosong) dalam jumlah tertentu di akhir teks agar potongan kertas selalu presisi di tinggi 40mm.

## 3. Tech Stack Requirements
* **Frontend Framework:** html
* **Styling:** Tailwind CSS (fokus pada UI yang besar, jelas, dan ramah sentuhan/jempol).
* **State Management:** Native component state (tidak perlu state management rumit seperti Redux/Vuex kecuali diperlukan).

## 4. UI/UX Specifications
* **Layout:** Minimalis, *full-screen mobile view*.
* **Komponen Utama:**
    * Input Text `[Nama Orderan]` (Wajib isi).
    * Input Number `[Jumlah]` (Default: 1, dengan tombol cepat + dan -).
    * Button `[CETAK LABEL]` (Ukuran besar, warna mencolok/kontras).
* **Feedback:** Munculkan notifikasi *toast* kecil ("Label diproses...") saat tombol cetak ditekan.

## 5. Technical Logic & Print Workflow
1.  User memasukkan Nama Orderan dan Jumlah.
2.  User menekan tombol "CETAK LABEL".
3.  Web merakit *string template* untuk cetakan. Contoh format:
    ```text
    ====================
    [NAMA ORDERAN]
    Jumlah: [JUMLAH]
    ====================
    [Line Feed / Baris Kosong 1]
    [Line Feed / Baris Kosong 2]
    ... (jumlah line feed disesuaikan untuk mencapai tinggi 40mm)
    ```
4.  Web mengonversi *string* tersebut menjadi URL URI yang di- *encode* dan memicu Intent ke RawBT.
    * Contoh URL Scheme RawBT: `intent:[base64_or_urlencoded_text]#Intent;scheme=rawbt;package=ru.a402d.rawbtprinter;end;`
5.  Aplikasi RawBT di Android akan menangkap intent tersebut, mencetak ke Iware C5813 di latar belakang, dan langsung kembali (*seamless*) ke web app.

## 6. Development Milestones (Instruksi untuk Agent)
* **Tahap 1:** Buat struktur UI menggunakan Tailwind CSS. Pastikan input form responsif di layar HP.
* **Tahap 2:** Buat *function logic* untuk menangkap *value* dari form dan merakitnya menjadi format teks ESC/POS.
* **Tahap 3:** Implementasikan fungsi `window.location.href` dengan Intent Scheme RawBT. Berikan variabel khusus untuk jumlah *Line Feed* (misal: `const extraLines = 5;`) agar *developer* mudah menyesuaikan (*trial and error*) posisi berhentinya stiker 40mm.