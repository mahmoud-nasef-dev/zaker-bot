# Zaker — AI Study Assistant

Zaker is a Telegram bot that helps university students study. It reads lecture PDFs, explains them in Arabic, and turns them into quizzes.

> ⚠️ The live Telegram bot is currently offline — it was deleted from Telegram on 2026-12-03 because of a hosting problem. The code in this repo still works; run it yourself with the instructions below.

## Features

- **Lecture PDF analysis** — quick summary, detailed explanation with examples, English-to-Arabic terms, interactive quiz, and step-by-step exercises
- **Translation and summarising** — English text translated and summarised in Arabic
- **Gamification** — XP points, 6 levels (Beginner to Legend), daily gift, streaks, leaderboard, and friend invites

## Tech

Python 3.11, python-telegram-bot, Google Gemini AI, pypdf, SQLite, Railway.

## How to run

```bash
git clone https://github.com/mahmoud-nasef-dev/zaker-bot.git
cd zaker-bot
pip install -r requirements.txt
```

Create a `.env` file with your keys (never commit this file):

```
GEMINI_API_KEY=your_key_here
TELEGRAM_BOT_TOKEN=your_token_here
```

Then run:

```bash
python bot.py
```

The live bot is currently offline, so run it yourself for now.

---

<div align="center">

# 🎓 ذاكر - Zaker

### مساعد الطالب الدراسي الذكي

بوت تيليجرام يساعد الطلاب الجامعيين في الدراسة باستخدام الذكاء الاصطناعي

[![Python](https://img.shields.io/badge/Python-3.11+-green?style=for-the-badge&logo=python)](https://www.python.org/)
[![Railway](https://img.shields.io/badge/Railway-Deployed-purple?style=for-the-badge&logo=railway)](https://railway.app/)

</div>

---

## 📖 عن المشروع

**ذاكر** هو بوت تيليجرام ذكي مصمم خصيصاً للطلاب الجامعيين، وخاصة طلاب **كلية الحاسبات والذكاء الاصطناعي**.

بيساعد الطالب يفهم المحاضرات الإنجليزية، يلخص المحتوى، ويعمل كويزات تفاعلية — كل ده بالعربي!

---

## ✨ المميزات

### 📄 تحليل PDF المحاضرات
- 📝 **ملخص سريع** (5-7 نقاط)
- 📚 **شرح تفصيلي** (كل نقطة بالتفصيل + أمثلة)
- 🔤 **قائمة المصطلحات** (إنجليزي → عربي)
- 🎯 **كويز تفاعلي** (أسئلة على المحتوى)
- 💡 **أمثلة عملية** (من الحياة الواقعية)
- 🧮 **تمارين ومسائل** (بالحل خطوة بخطوة)

### 🌍 ترجمة وتلخيص النصوص
- ترجمة فورية للإنجليزية
- تلخيص ذكي بالعربي
- دعم كامل للمحتوى العربي

### 🎮 نظام Gamification
- 💎 **نظام النقاط (XP)** — اكسب نقاط مع كل استخدام
- 🏆 **6 مستويات** — من "مبتدئ" لـ "أسطورة"
- 🎁 **هدية يومية** — نقاط مجانية كل 24 ساعة
- 🔥 **سلسلة الأيام** — مكافآت إضافية للاستمرارية
- 🥇 **لوحة المتصدرين** — تنافس مع أصحابك
- 👥 **دعوة الأصدقاء** — اكسب نقاط لدعوة أصحابك

### 🔐 حساب مميز
- 👑 **حساب Admin** للمطور
- 📊 **لوحة تحكم** بالإحصائيات
- ⭐ **باقات Premium** (قريباً)

---

## 🛠️ التقنيات المستخدمة

| التقنية | الاستخدام |
|---------|-----------|
| **Python 3.11** | لغة البرمجة الأساسية |
| **python-telegram-bot** | مكتبة بوت تيليجرام |
| **Google Gemini AI** | الذكاء الاصطناعي للتحليل |
| **pypdf** | قراءة ملفات PDF |
| **SQLite** | قاعدة البيانات |
| **Railway** | الاستضافة والنشر |
| **Git + GitHub** | إدارة الإصدارات |

---

## 🚀 طريقة الاستخدام

⚠️ البوت الحي متوقف حالياً بسبب مشكلة في الاستضافة — شغّل الكود بنفسك من الخطوات اللي تحت.

### 1. افتح البوت على تيليجرام
[**@trans_service_egypt_bot**](https://t.me/trans_service_egypt_bot)

### 2. اضغط `/start`

### 3. اختار من الأزرار:
- 📄 **تحليل PDF** — ارفع ملف محاضرة
- 🌍 **ترجمة** — ترجم أي نص
- 📝 **تلخيص** — لخص أي محتوى
- 💎 **نقاطي** — شوف نقاطك ومستواك
- 🎁 **هدية يومية** — استلم نقاط مجانية
- 🏆 **المتصدرين** — شوف أعلى الطلاب
- 👥 **دعوة أصدقاء** — شارك البوت

---

## 💎 مستويات النقاط

| المستوى | الاسم | النقاط المطلوبة |
|---------|-------|-----------------|
| 1 | 🌱 مبتدئ | 0 - 100 |
| 2 | 📚 طالب | 100 - 500 |
| 3 | ⭐ شاطر | 500 - 2000 |
| 4 | 🏆 متفوق | 2000 - 5000 |
| 5 | 💎 عبقري | 5000 - 10000 |
| 6 | 👑 أسطورة | 10000+ |

---

## 📊 مصادر النقاط

| النشاط | النقاط |
|--------|--------|
| تحليل نص | +5 |
| تحليل PDF | +10 |
| إكمال كويز | +15 |
| هدية يومية | +5 |
| دعوة صديق | +20 |
| 7 أيام متتالية | +50 (بونص) |
| 30 يوم متتالي | +500 (بونص) |

---

## 🔧 التثبيت والتشغيل

### المتطلبات:
- Python 3.11+
- حساب Telegram Bot
- مفتاح Google Gemini API

### الخطوات:

```bash
# 1. Clone the repository
git clone https://github.com/mahmoud-nasef-dev/zaker-bot.git
cd zaker-bot

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create .env file
echo "GEMINI_API_KEY=your_key_here" > .env
echo "TELEGRAM_BOT_TOKEN=your_token_here" >> .env

# 4. Run the bot
python bot.py