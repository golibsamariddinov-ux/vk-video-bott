# 🚀 Fly.io'da Deploy Qilish Qo'llanmasi

## 1️⃣ Fly.io CLI O'rnatish

### Windows uchun:
```powershell
# PowerShell'da (Admin sifatida):
iwr https://fly.io/install.ps1 -useb | iex
```

### Linux/Mac uchun:
```bash
curl -L https://fly.io/install.sh | sh
```

**Tekshirish:**
```bash
flyctl version
```

---

## 2️⃣ Fly.io'ga Ro'yxatdan O'tish

```bash
flyctl auth signup
```

Yoki agar account bor bo'lsa:
```bash
flyctl auth login
```

Browser ochiladi → Login qiling → Terminal'ga qaytaring

---

## 3️⃣ Fayllarni Tayyorlash

Papka tuzilishi:
```
vk-bot/
├── main.py
├── requirements.txt
├── Dockerfile
└── fly.toml
```

**Barcha fayllar tayyor!** (Men allaqachon yaratganman)

---

## 4️⃣ Deploy Qilish

### Boshlash:
```bash
# Papkangizga kiring:
cd vk-bot

# Fly app yaratish:
flyctl launch
```

### Savollar paydo bo'ladi:

**1. "Choose an app name"**
```
> vk-video-bot-123  (yoki bo'sh qoldiring - avtomatik nom)
```

**2. "Choose a region"**
```
> Frankfurt, Germany (fra)  (yoki yaqin joyi)
```

**3. "Would you like to set up a PostgreSQL database?"**
```
> No
```

**4. "Would you like to set up an Upstash Redis database?"**
```
> No
```

**5. "Would you like to deploy now?"**
```
> Yes
```

---

## 5️⃣ Deploy Monitoring

Deploy jarayonini kuzating:
```bash
flyctl logs
```

**Muvaffaqiyatli bo'lsa ko'rinadi:**
```
✅ Tayyor!
📋 Menu buyruqlari o'rnatildi!
```

---

## 6️⃣ Foydali Buyruqlar

### Status tekshirish:
```bash
flyctl status
```

### Loglarni ko'rish:
```bash
flyctl logs
```

### Restart qilish:
```bash
flyctl apps restart vk-video-bot-123
```

### Toxtatish:
```bash
flyctl scale count 0
```

### Qayta yoqish:
```bash
flyctl scale count 1
```

### O'chirish:
```bash
flyctl apps destroy vk-video-bot-123
```

---

## 7️⃣ Yangilash

Kod o'zgartirsangiz:

```bash
# 1. Git commit qiling (opsional)
git add .
git commit -m "Update"

# 2. Qayta deploy qiling
flyctl deploy
```

---

## 🔧 Troubleshooting

### Xatolik: "no open ports detected"
✅ **Yechim:** Fly.toml'da portlar kerak emas, ignor qiling

### Bot ishlamayapti:
```bash
# Loglarni tekshiring:
flyctl logs

# Restart qiling:
flyctl apps restart YOUR_APP_NAME
```

### Deploy sekin:
- Normal - birinchi marta 3-5 daqiqa
- Keyingi deploylar tezroq (1-2 daqiqa)

### Memory xatosi:
```bash
# fly.toml'da memory oshiring:
memory_mb = 512  # (256 o'rniga)

# Qayta deploy:
flyctl deploy
```

---

## 📊 Narx (Bepul Plan)

- ✅ 3 GB RAM/oy (256 MB 24/7 ishlaydi)
- ✅ 160 GB bandwidth
- ✅ 3 GB storage
- ✅ 1 app bepul

**Bot uchun bu yetadi!** 🎉

---

## 💡 Maslahatlar

1. **Dastlab test qiling:** 
   ```bash
   flyctl logs -a YOUR_APP_NAME
   ```

2. **Environment variables qo'shing (opsional):**
   ```bash
   flyctl secrets set BOT_TOKEN=your_token_here
   flyctl secrets set API_ID=your_id_here
   flyctl secrets set API_HASH=your_hash_here
   ```

3. **Monitoring:**
   ```bash
   # Har kuni tekshirish shart emas
   # Faqat muammo bo'lsa loglarni ko'ring
   ```

4. **Backup:**
   - GitHub'da kodingiz saqlanadi
   - Fly.io'dan o'chirilsa ham qayta deploy qilish oson

---

## ⚡ Tezkor Deploy (Qisqacha)

```bash
# 1. CLI o'rnatish
iwr https://fly.io/install.ps1 -useb | iex

# 2. Login
flyctl auth login

# 3. Bot papkasiga kirish
cd vk-bot

# 4. Deploy
flyctl launch

# 5. Loglarni ko'rish
flyctl logs

# ✅ Tayyor!
```

---

## 🎯 Natija

Botingiz 24/7 ishlaydi:
- ✅ Bepul (3 GB RAM/oy)
- ✅ Tez (Evropa serverlari)
- ✅ Ishonchli
- ✅ Oson boshqarish

---

Omad! Savollar bo'lsa so'rang! 🚀
