# 🚀 Quick Start Guide - Login App dengan n8n + Google Sheets

## ⏱️ Waktu Setup: ~15 menit

---

## 1. SIAPKAN GOOGLE SHEETS (3 menit)

### ✅ Langkah:
1. Buka [Google Drive](https://drive.google.com)
2. **New → Google Sheets**
3. Rename: `Auth Database`
4. **Sheet 1** (rename tab dari "Sheet1"): `users_registered`
   - Header (baris 1):
   ```
   ID | firstName | lastName | email | phone | address | password | createdAt | status
   ```

5. **Sheet 2** (New tab): `login_logs`
   - Header:
   ```
   timestamp | email | status | reason
   ```

6. **Share** → Get link sharing (Editor permission)
7. **Copy Sheet ID** dari URL:
   ```
   https://docs.google.com/spreadsheets/d/{COPY_THIS_PART}/edit
   ```

---

## 2. SETUP N8N (5 menit)

### ✅ Langkah:
1. Buka [n8n.io](https://n8n.io) → Sign up
2. **Credentials** → **+ Create New** → **Google Sheets**
3. Authorize dengan Google account
4. Save (nama: `Google Sheets - Auth`)
5. **Dashboard** → **+ Create New** → **Workflow**
6. Rename: `Login & Registrasi`

### ✅ Import Workflow (lebih cepat):
1. Di n8n dashboard, klik **Menu** → **Import from file**
2. Upload file `n8n-workflow.json` (dari paket ini)
3. Edit nodes untuk masukkan:
   - **Google Sheets credential** (dari step 3)
   - **Sheet ID** (dari Google Sheets step 7)

4. **Activate** toggle (ON) - workflow sekarang live!
5. **Copy Webhook URL** dari Webhook node:
   ```
   Format: https://your-instance.n8n.cloud/webhook/auth
   ```

---

## 3. UPDATE HTML FILE (2 menit)

Buka `auth-form.html`:

Cari baris ini (~line 416):
```javascript
const N8N_WEBHOOK_URL = 'https://YOUR_N8N_INSTANCE.com/webhook/your-webhook-path';
```

Ganti dengan webhook URL dari n8n:
```javascript
const N8N_WEBHOOK_URL = 'https://your-instance.n8n.cloud/webhook/auth';
```

**Save file.**

---

## 4. DEPLOY HTML (3 menit)

### Option A: VERCEL (Recommended)
1. Upload `auth-form.html` ke GitHub repo
2. Buka [vercel.com](https://vercel.com)
3. **Add New Project** → Import dari GitHub
4. **Deploy** ✅
5. Live di: `https://your-project.vercel.app/auth-form.html`

### Option B: NETLIFY
1. Upload ke GitHub
2. Buka [netlify.com](https://netlify.com)
3. Drag & drop project folder atau import dari GitHub
4. **Deploy** ✅

### Option C: LOKAL (untuk testing)
```bash
# Buka terminal, cd ke folder HTML
python -m http.server 8000

# Buka browser:
http://localhost:8000/auth-form.html
```

---

## ✅ TESTING

### 1. Test Registrasi
1. Buka app di browser
2. Klik tab **"Daftar"**
3. Isi form lengkap:
   ```
   Nama Depan: John
   Nama Belakang: Doe
   Email: john@example.com
   Telepon: 081234567890
   Alamat: Jl. Test No. 1
   Password: password123
   Confirm: password123
   ```
4. Click **Daftar**
5. ✅ Harus lihat: "Registrasi berhasil!"
6. **Check Google Sheets** → `users_registered` sheet → data harus ada!

### 2. Test Login
1. Klik tab **"Login"**
2. Isi:
   ```
   Email: john@example.com
   Password: password123
   ```
3. Click **Login**
4. ✅ Harus lihat: "Login berhasil! Selamat datang John Doe"

### Debugging jika ada error:
- **Browser Console** (F12) → Check error message
- **n8n Dashboard** → Click workflow → **Execution** tab
- Lihat logs untuk tahu mana yang error

---

## 📋 FILE YANG ANDA DAPAT

```
📦 paket-login-app/
├── auth-form.html           ← File HTML form (buka di browser)
├── SETUP_N8N.md            ← Dokumentasi lengkap
├── n8n-workflow.json       ← Workflow siap import ke n8n
└── QUICKSTART.md           ← File ini
```

---

## ⚙️ SETTINGS PENTING

### Google Sheets ID
- Dari URL: `docs.google.com/spreadsheets/d/{SHEET_ID}/edit`
- Masukkan di setiap Google Sheets node di n8n

### n8n Webhook URL
- Dari Webhook node → lihat di properties
- Format: `https://instance.n8n.cloud/webhook/auth`
- Paste di HTML: `N8N_WEBHOOK_URL`

### CORS Error?
Jika ada error CORS di browser:
- Di n8n, edit **Respond to Webhook** node
- Tambah header:
```json
{
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
  "Content-Type": "application/json"
}
```

---

## 🔒 SECURITY (PENTING untuk Production!)

❌ **JANGAN gunakan di production tanpa:**
- Password hashing (bcrypt)
- JWT authentication
- Email verification
- Rate limiting
- HTTPS only

✅ **Untuk upgrade later:**
1. Install bcryptjs di n8n
2. Hash password sebelum simpan
3. Generate JWT token di login
4. Verify token di setiap request

Lihat `SETUP_N8N.md` untuk detail implementasi.

---

## 🆘 TROUBLESHOOTING

### Error: "Terjadi kesalahan: Failed to fetch"
- ✅ Pastikan webhook URL benar di HTML
- ✅ Pastikan n8n workflow sudah **Activated**
- ✅ Check CORS settings

### Error: "Email tidak terdaftar" tapi sudah register
- ✅ Check Google Sheets data benar-benar tersimpan
- ✅ Pastikan email column named "email" (case-sensitive)

### Password tidak cocok meski benar
- ✅ Password check case-sensitive (Abc123 ≠ abc123)
- ✅ Ada space di awal/akhir? Trim input

### Data tidak masuk ke Google Sheets
- ✅ Pastikan sheet name benar: `users_registered`, `login_logs`
- ✅ Pastikan Google Sheets credential connected
- ✅ Check n8n execution logs

---

## 📞 NEXT STEPS

1. ✅ Buat Google Sheets
2. ✅ Setup n8n Workflow
3. ✅ Deploy HTML
4. ⬜ Add password hashing
5. ⬜ Add email verification
6. ⬜ Create dashboard untuk logged-in users
7. ⬜ Add 2FA

---

Selamat! Login app Anda sudah siap! 🎉

Punya pertanyaan? Check `SETUP_N8N.md` untuk dokumentasi lengkap.
