# 📚 SiAbsen — Sistem Informasi Absensi Siswa

> **Demo langsung:** [https://username.github.io/siabsen](https://username.github.io/siabsen)

Aplikasi absensi siswa berbasis web **100% static** — tidak butuh server PHP/MySQL. Berjalan langsung di GitHub Pages menggunakan HTML, CSS, dan JavaScript murni.

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Ready-brightgreen?style=flat&logo=github)
![HTML5](https://img.shields.io/badge/HTML5-Static-orange?style=flat&logo=html5)
![No Backend](https://img.shields.io/badge/Backend-Tidak%20Diperlukan-blue?style=flat)

---

## ✨ Fitur

| Fitur | Admin | Guru | Orang Tua |
|---|:---:|:---:|:---:|
| Dashboard + Grafik | ✅ | ✅ | ✅ |
| CRUD Siswa | ✅ | ❌ | ❌ |
| CRUD Kelas | ✅ | ❌ | ❌ |
| CRUD Guru | ✅ | ❌ | ❌ |
| CRUD Mata Pelajaran | ✅ | ❌ | ❌ |
| Input Absensi | ✅ | ✅ | ❌ |
| Rekap Bulanan | ✅ | ✅ | ❌ |
| Lihat Rekap Anak | ❌ | ❌ | ✅ |
| Ekspor CSV | ✅ | ✅ | ❌ |

---

## 🔑 Akun Demo

| Role | Username | Password |
|---|---|---|
| Admin (TU) | `admin` | `admin123` |
| Guru | `guru01` | `guru123` |
| Orang Tua | `ortu001` | `ortu123` |

---

## 🚀 Cara Upload ke GitHub Pages

### Langkah 1 — Buat Repository
1. Buka [github.com/new](https://github.com/new)
2. Nama repo: `siabsen` *(bebas)*
3. Set **Public**
4. Klik **Create repository**

### Langkah 2 — Upload File
```bash
git clone https://github.com/USERNAME/siabsen.git
cd siabsen

# Copy file index.html ke folder ini
# lalu:
git add .
git commit -m "feat: SiAbsen v1.0 - Sistem Absensi Siswa"
git push origin main
```

### Langkah 3 — Aktifkan GitHub Pages
1. Buka repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` → folder: `/ (root)`
4. Klik **Save**
5. Tunggu 1-2 menit → akses di `https://USERNAME.github.io/siabsen`

---

## 📁 Struktur File

```
siabsen/
├── index.html      ← Seluruh aplikasi (1 file)
└── README.md       ← Dokumentasi ini
```

> Seluruh aplikasi hanya **1 file HTML** — mudah di-deploy dan di-maintain.

---

## 🛠️ Teknologi

- **HTML5** + **CSS3** — tampilan responsif tanpa framework
- **Vanilla JavaScript** — logika SPA (Single Page Application)
- **Chart.js** (CDN) — grafik dashboard
- **Font Awesome** (CDN) — ikon
- **Google Fonts** (CDN) — tipografi Plus Jakarta Sans

---

## 📌 Catatan

- Data bersifat **sementara** (in-memory) — refresh halaman akan reset ke data awal
- Cocok untuk **demo / presentasi / portofolio**
- Untuk produksi dengan data permanen, gunakan versi PHP+MySQL

---

## 📄 Lisensi
MIT License — bebas digunakan dan dimodifikasi.
