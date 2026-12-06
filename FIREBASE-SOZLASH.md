# Promo kod tizimini ishga tushirish (Firebase, bepul Spark tarif)

## 1. Firebase loyihasi
1. https://console.firebase.google.com → **Add project**.
2. MUHIM: Google Sign-In (Drive sinxronizatsiya) uchun ishlatayotgan **Google Cloud loyihasini** tanlang
   (Add project oynasida "Select a Google Cloud project"). Shunda ilovadagi OAuth klient avtomatik mos tushadi.

## 2. Authentication
1. Build → Authentication → Get started → Sign-in method → **Google** → Enable → Save.
2. Agar ilovadagi Android OAuth klient boshqa loyihada bo'lsa: Google provayderi sozlamalarida
   **"Safelist client IDs from external projects"** ga o'sha Android client ID ni qo'shing.

## 3. Firestore
1. Build → Firestore Database → Create database → **Production mode** → joy: `eur3` (yoki yaqinroq).
2. Rules bo'limiga `firestore.rules` faylidagi matnni to'liq qo'ying.
3. Fayldagi `ADMIN_EMAIL@gmail.com` ni o'z Gmail manzilingizga (kichik harflarda) almashtiring → **Publish**.

## 4. Ilovaga kalitlarni yozish
Project settings (⚙) → General → **Web API Key** va **Project ID** ni oling.
`index.html` boshidagi qatorni to'ldiring:

    window.ML_FB={apiKey:"AIza...",projectId:"sizning-loyiha",admin:"sizning@gmail.com"};

`assets.zip` ni (ichida `assets/js/promo.js` bor) va `index.html` ni repoga qo'ying.

## 5. Ishlatish
- Foydalanuvchi: Do'kon → **🎟 Promo kod** → kod → Faollashtirish. (Google bilan kirgan bo'lishi kerak.)
- Admin (siz): o'sha oynada **"Admin: kodlarni boshqarish"** tugmasi faqat sizning akkauntingizda chiqadi.
  Kod yaratish: yulduz miqdori + sovg'a narsalar (kiyim/orol/bezak) + ixtiyoriy limit, muddat, shaxsiy email, faol/o'chiq.
  Istalgan payt tahrirlash yoki o'chirish mumkin (ishlatilgan sonini `uses` saqlaydi).
- Bitta foydalanuvchi bitta kodni **bir marta** ishlata oladi. Qayta ruxsat berish: Firestore → `redemptions` → `KOD_UID` hujjatini o'chirish.

## 6. Sinab ko'rish ro'yxati (qoidalar real Firebase'da tekshirilishi kerak)
1. Admin akkaunt bilan kod yarating → ro'yxatda ko'rinadi.
2. Boshqa Google akkaunt bilan kodni faollashtiring → yulduz/narsa qo'shiladi.
3. O'sha akkaunt bilan qayta urining → "allaqachon ishlatgansiz".
4. Limitni 1 ga qo'yib, uchinchi akkauntdan urining → "limit tugagan".
5. Oddiy akkaunt "Admin" ekranini ochishga urinsa → ochilmaydi, Firestore ham yozishni rad etadi.
Xato bo'lsa: Firestore → Rules → **Rules Playground** yoki ilovadagi xabar matnini yuboring.
