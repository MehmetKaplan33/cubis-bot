# 🔔 ÇÜBİS Takip Botu (`cubis-bot`)

Çukurova Üniversitesi Öğrenci Bilgi Sistemi (ÇÜBİS) üzerindeki yeni not ve ders güncellemelerini belirli aralıklarla kontrol edip Telegram üzerinden anlık bildirim gönderen Docker uyumlu Python botu.

## 🛠️ Teknolojiler
- `Python` · `Playwright` · `pyTelegramBotAPI` · `python-dotenv` · `Docker`

## ⚙️ Ortam Değişkenleri (`.env`)
- `OGRENCI_NO`
- `SIFRE`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`
- `KONTROL_ARALIGI_DAKIKA` (varsayılan: `3`)
