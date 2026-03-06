# 🎓 Chinora Academy LMS Platformasi

**Chinora Academy** — bu zamonaviy, yuqori darajadagi xavfsizlikka ega va o‘quv jarayonini to‘liq nazorat qilishga mo‘ljallangan professional ta’lim platformasi. Platforma o‘quvchi va o‘qituvchi o‘rtasidagi masofaviy ta’limni tizimlashtirish uchun maxsus ishlab chiqilgan.

---

## 🚀 Loyiha Haqida

Ushbu platforma oddiy LMS emas, balki **bosqichma-bosqich ta’lim olish** (Sequential Learning) tizimiga asoslangan. O‘quvchi kurslarni shunchaki ko‘rib chiqmaydi, balki har bir darsni to‘liq o‘zlashtirib borishga majbur bo‘ladi.

### 🛠 Texnologiyalar
- **Frontend:** SvelteKit (Svelte 5 Runes) & Tailwind CSS
- **Backend:** Python (FastAPI/Django)
- **Ma'lumotlar bazasi:** PostgreSQL
- **Video Xavfsizligi:** Shaxsiy Streaming (Yuklab olish imkoniyatisiz)

---

## 💎 Asosiy Imkoniyatlar

### 👨‍💼 Administrator (Nazorat Markazi)
- **Kurslar Ierarxiyasi:** Kurs → Modul → Dars ko‘rinishidagi murakkab strukturani boshqarish.
- **Kontent Boshqaruvi:** Videolarni yuklash, matnli topshiriqlar va dars mavzularini tahrirlash.
- **Talabalar Boshqaruvi:** - Talabalarni qo‘shish va ularga unikal login-parol yaratish.
    - Har bir talabaning progressini real vaqt rejimida kuzatish.
- **Tekshiruv Tizimi:** Talabalar yuklagan topshiriqlarni ko‘rib chiqish, ball berish va izoh qoldirish.

### 👨‍🎓 Talaba (O‘quv Kabineti)
- **Shaxsiy Dashboard:** Faqat admin ruxsat bergan kurslarga kirish imkoniyati.
- **Progress Monitoring:** Kursning necha foizi tugatilganini ko‘rib borish.
- **Topshiriqlar:** Platforma orqali topshiriqlarni fayl yoki matn ko‘rinishida yuklash.
- **Cheklovlar:** Faqat ism, familiya va profil rasmini tahrirlash imkoniyati (Xavfsizlik uchun).

---

## 📈 Ta'lim Logikasi va Progress



Platforma o‘quvchini darslarni tashlab ketishiga yo‘l qo‘ymaydi:
1.  **Dars tugatildi:** Video 100% ko‘rilgandan so‘ng.
2.  **Modul tugatildi:** Ichidagi barcha darslar ko‘rib bo‘lingandan so‘ng.
3.  **Kurs tugatildi:** Barcha modullar yakunlanganda.

> **Muhim:** Topshiriq yuklash ixtiyoriy, lekin video ko‘rilmasa, keyingi dars qulflangan holatda qoladi.

---

## 🔒 Xavfsizlik va Anti-Pirat Nazorati

Biz intellektual mulkni himoya qilishga katta e'tibor berganmiz:
- **Single-Device Policy:** Bir vaqtning o‘zida bitta login bilan faqat bitta qurilmadan kirish mumkin. Ikkinchi qurilma kirsa, birinchisi avtomatik chiqib ketadi.
- **Anti-Download:** Videolar oqimli (streaming) ko‘rinishda uzatiladi, ularni oddiy yo‘llar bilan yuklab olish imkonsiz.
- **Admin-Controlled Auth:** Talaba o‘zi mustaqil ro‘yxatdan o‘ta olmaydi, bu esa faqat to‘lov qilgan foydalanuvchilar kirishini ta’minlaydi.

---

## 📂 Loyiha Strukturasi (Frontend)

```text
src/
├── lib/               # Umumiy komponentlar, API va Store'lar
├── routes/
│   ├── (auth)/        # Kirish va Avtorizatsiya sahifalari
│   ├── (app)/         # Talabalar uchun Dashboard va Kurslar
│   └── (admin)/       # Admin panel va Boshqaruv qismi
└── hooks.server.ts    # Session va Xavfsizlikni serverda tekshirish
