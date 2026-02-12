# 🚀 Fly.io Tezkor Qo'llanma

## O'rnatish (Windows)
```powershell
iwr https://fly.io/install.ps1 -useb | iex
```

## Login
```bash
flyctl auth login
```

## Deploy
```bash
cd vk-bot
flyctl launch
# Barcha savollarga "No" (PostgreSQL, Redis)
# Region: Frankfurt (fra)
# Deploy now? Yes
```

## Boshqarish
```bash
flyctl status              # Status
flyctl logs                # Loglar
flyctl apps restart        # Restart
flyctl scale count 0       # To'xtatish
flyctl scale count 1       # Yoqish
flyctl deploy              # Yangilash
```

## Muammolar
```bash
flyctl logs                # Xatoliklarni ko'rish
flyctl apps restart        # Restart
```

## Secrets (Opsional)
```bash
flyctl secrets set BOT_TOKEN=...
flyctl secrets set API_ID=...
flyctl secrets set API_HASH=...
```

---

**Tayyor!** Bot 24/7 ishlaydi! ✅
