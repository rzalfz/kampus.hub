# 🎓 Kampus Hub

Aplikasi manajemen event kampus berbasis React + TypeScript + Vite, dengan penyimpanan data permanen menggunakan localStorage.

---

## 🚀 Cara Publikasi (Deploy)

### ✅ Pilihan 1 — Vercel (Paling Mudah)

1. Upload proyek ini ke GitHub
2. Buka [vercel.com](https://vercel.com) → login dengan GitHub
3. Klik **Add New → Project** → pilih repo ini → klik **Import**
4. Vercel otomatis mendeteksi Vite. Langsung klik **Deploy**
5. Selesai! Kamu mendapat link seperti `https://kampus-hub.vercel.app`

> File `vercel.json` sudah disiapkan otomatis di proyek ini.

---

### ✅ Pilihan 2 — Netlify (Drag & Drop, Tanpa GitHub)

1. Jalankan build di terminal:
   ```bash
   npm install
   npm run build
   ```
2. Buka [netlify.com](https://netlify.com) → login gratis
3. Di dashboard, **drag & drop folder `dist`** ke halaman utama
4. Selesai! Link langsung aktif

> File `netlify.toml` sudah disiapkan otomatis di proyek ini.

---

### ✅ Pilihan 3 — GitHub Pages (Otomatis via GitHub Actions)

1. Upload proyek ke GitHub
2. Buka **Settings → Pages** di repositorimu
3. Pada bagian **Source**, pilih **GitHub Actions**
4. Selesai! Setiap kali push ke branch `main`, aplikasi otomatis ter-deploy

> File `.github/workflows/deploy.yml` sudah disiapkan otomatis.

---

## 💻 Menjalankan di Lokal (Development)

```bash
npm install
npm run dev
```

Buka browser di `http://localhost:3000`

---

## 🗃️ Fitur Database

Aplikasi ini menggunakan **localStorage** sebagai database browser:

- ✅ Data registrasi event tersimpan permanen
- ✅ Data bookmark tersimpan permanen
- ✅ Event buatan sendiri tersimpan permanen
- ✅ Profil mahasiswa tersimpan permanen
- ✅ Klik ikon database di header untuk lihat info & reset database

---

## 🛠️ Tech Stack

- React 19 + TypeScript
- Vite 6
- Tailwind CSS 4
- Motion (Framer Motion)
- Lucide React Icons
- localStorage (database)
