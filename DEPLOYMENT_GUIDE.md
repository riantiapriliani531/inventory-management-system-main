# 🚀 DEPLOYMENT GUIDE - RENDER.COM (FREE TIER)

## ⚡ STEP 1: Persiapan (5 menit)

### 1.1 Pastikan project di GitHub
```bash
# Jika belum, buat .gitignore terlebih dahulu:
echo "venv/" > .gitignore
echo "instance/" >> .gitignore
echo ".env" >> .gitignore
echo "__pycache__/" >> .gitignore
echo "*.pyc" >> .gitignore

# Push ke GitHub
git add .
git commit -m "Prepare for Render deployment"
git push origin main
```

### 1.2 File yang sudah ready:
- ✅ `requirements.txt` - semua dependencies
- ✅ `Procfile` - web server config
- ✅ `render.yaml` - deployment automation
- ✅ `test.py` - main app

---

## 🔧 STEP 2: Create Render Account & Deploy (10 menit)

### 2.1 Sign up di Render.com
1. Buka https://render.com
2. Klik **"Sign up with GitHub"**
3. Authorize Render untuk akses repository GitHub kamu

### 2.2 Import & Deploy dari Dashboard
1. Di Render dashboard, klik **"New +"** → **"Web Service"**
2. Pilih **"Connect a repository"**
3. Pilih repository `managemant-system-main`
4. Isi form:

```
Name:              inventory-system
Environment:       Python 3
Region:            Singapore (recommended) / pilih terdekat
Plan:              Free
Build Command:     (auto-detect) atau: pip install -r requirements.txt
Start Command:     (auto-detect) atau: gunicorn test:app
```

5. Klik **"Create Web Service"**

### 2.3 Auto-Create Database
Render akan:
- ✅ Auto-detect PostgreSQL dari render.yaml
- ✅ Create database gratis
- ✅ Set DATABASE_URL otomatis

**Tunggu 5-10 menit sampai deployment selesai...**

---

## ✅ STEP 3: Verifikasi & Testing

### 3.1 Cek Status Deploy
- Klik service "inventory-system"
- Lihat "Logs" untuk memastikan tidak ada error
- Status berubah menjadi **"Live"** ✓

### 3.2 Test Application
```
URL: https://inventory-system-xxxxx.onrender.com/
```

**Test these:**
- ✅ Homepage: `/` → tampil beranda
- ✅ Login: `/dashboard` → masuk dengan admin/admin123
- ✅ Inventori: `/inventori/A` → tampil list barang
- ✅ Export: `/export-excel` → download xlsx

### 3.3 Database Check
```python
# Render otomatis:
1. Create database
2. Set DATABASE_URL env variable
3. Auto-run db.py init_db() saat pertama kali akses
```

---

## 📝 STEP 4: Update Environment Variables (Penting!)

1. Di Render dashboard, buka service "inventory-system"
2. Klik **"Environment"**
3. Pastikan ada 3 variables:

| Key | Value |
|-----|-------|
| `FLASK_ENV` | `production` |
| `SECRET_KEY` | `(auto-generated oleh render)` |
| `DATABASE_URL` | `(auto-set oleh PostgreSQL)` |

---

## 🎯 STEP 5: Custom Domain (Optional)

1. Di service settings, klik **"Custom Domains"**
2. Masukkan domain kamu (e.g., `inventory.example.com`)
3. Follow DNS setup instructions

---

## ⚠️ IMPORTANT NOTES

### Free Tier Limitations:
- 🟡 **Spin Down:** Service stop setelah 15 min inaktif
- 🟡 **Cold Start:** Pertama kali akses setelah tidur butuh 30-60 detik
- 🟢 **Always On:** Upgrade ke paid jika mau 24/7

### Database Backup:
- PostgreSQL free tier tidak auto-backup
- Manual backup: Download SQL export dari Render dashboard

### Monitoring:
- Render memberikan 100GB bandwidth/month (free tier)
- Monitor di dashboard: Analytics → Bandwidth

---

## 🔄 STEP 6: Auto-Deploy dari GitHub (Setup Sekaligus)

Setiap push ke GitHub → Render auto-deploy otomatis:
```bash
git add .
git commit -m "Update feature"
git push origin main  # → Render akan auto-deploy dalam 2-5 menit
```

Cek status deploy:
- Render dashboard → "Deployments" tab

---

## 🆘 TROUBLESHOOTING

### Error: "ModuleNotFoundError: No module named 'flask'"
```
Solusi: requirements.txt tidak ter-install
→ Re-run deployment atau check "Build Logs"
```

### Error: "database connection failed"
```
Solusi: Database belum siap
→ Tunggu 5 menit, lalu refresh halaman
```

### Error: "SECRET_KEY not set"
```
Solusi: Environment variable belum ter-set
→ Cek Environment tab di Render, set SECRET_KEY manual
```

### App berjalan tapi database kosong
```
Solusi: db.py init_db() tidak jalan
→ Buka app sekali (cold start) untuk trigger init
→ Database akan auto-create dengan data default
```

---

## ✨ SELESAI!

Aplikasi sudah live dan ready untuk production! 🎉

```
Domain:  https://inventory-system-xxxxx.onrender.com/
Admin:   admin / admin123
User:    user / user123
```

---

## 📊 Bandwidth & Performance Tips

- **Minimalkan image size** di `/uploads`
- **Enable gzip** di Render settings
- **Cache static files** untuk faster load

---

## 🚀 Next Steps

1. ✅ Test aplikasi production
2. ⚠️ Monitor Render logs untuk issues
3. 💰 Upgrade ke paid jika traffic tinggi
4. 🔐 Change default passwords di production!

