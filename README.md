# ALGORA — Pythonni o‘zbek tilida o‘rganish

ALGORA — telefon va kompyuterga mos, o‘yinlashtirilgan Python ta’lim ilovasi. Loyiha HTML, CSS va Vanilla JavaScript’da yozilgan; foydalanuvchi progressi qurilmadagi LocalStorage’da saqlanadi.

## Imkoniyatlar

- 5 ta bo‘lim, 20 ta ketma-ket dars va 40 ta interaktiv mashq.
- Natijani topish, kod bloklarini yig‘ish va sintaksisni tuzatish mashqlari.
- XP, jonlar, kundalik seriya va ochiladigan darslar.
- Do‘ppi kiygan qaldirg‘och maskoti, tovush effektlari, confetti animatsiyasi va tungi rejim.
- PWA manifest va Service Worker orqali oflayn ochish imkoniyati.
- GitHub Actions orqali avtomatik Android debug APK yig‘ish.

> Eslatma: reyting sahifasidagi boshqa ishtirokchilar namuna ma’lumotlaridir. Haqiqiy ko‘p foydalanuvchili reyting uchun backend va akkauntlar kerak bo‘ladi.

## GitHub’ga to‘g‘ri yuklash

1. ZIP arxivni kompyuteringizda oching.
2. GitHub’da yangi repository yarating.
3. **`algora` degan ichki papkani emas, uning ICHIDAGI barcha fayl va papkalarni** repository’ning eng yuqori (root) darajasiga yuklang.
4. Yuklangandan keyin GitHub’da quyidagi yo‘l ko‘rinishi shart: `.github/workflows/build-apk.yml`.
5. Repository’ning **Actions** bo‘limiga kiring. Birinchi marta workflow ishlashi uchun **I understand my workflows, go ahead and enable them** tugmasi chiqsa, uni bosing.
6. Chap tomondan **Build ALGORA Android APK** workflow’ini tanlang.
7. **Run workflow → Run workflow** ni bosing. Yoki `main`/`master` branch’ga yangi commit yuborsangiz, avtomatik ishga tushadi.
8. Build muvaffaqiyatli tugagach, shu run sahifasining pastidagi **Artifacts** bo‘limidan **ALGORA-debug-APK** ni yuklab oling. ZIP ichida `app-debug.apk` bo‘ladi.

## APK’ni telefoningizga o‘rnatish

Yuklab olingan artifact ZIP’ni oching va `app-debug.apk` faylini telefonga yuboring. APK’ni ochib o‘rnating. Android xavfsizlik oynasi noma’lum manbadan o‘rnatishga ruxsat so‘rashi mumkin. Bu **debug/test APK**, Play Store uchun imzolangan release APK emas.

## GitHub Actions ishlamasa

- **Actions’da workflow ko‘rinmasa:** `.github/workflows/build-apk.yml` repository root’da ekanini tekshiring. U `algora/.github/...` ichida qolib ketmasin.
- **Actions o‘chirilgan bo‘lsa:** repository → **Actions** bo‘limida workflow’larni yoqing.
- **Build qizil (Failed) bo‘lsa:** workflow run’ni ochib, qizil xato chiqqan qadam logini ko‘ring.
- Build tugab, yashil bo‘lsa ham APK ko‘rinmasa: run sahifasidagi **Artifacts** bo‘limini tekshiring.

## Kompyuterda ishga tushirish

```bash
python3 -m http.server 8000
```

Brauzerda `http://localhost:8000` manzilini oching.

## Lokal Android APK yig‘ish

Node.js 20+, Java 17 va Android SDK o‘rnatilgan bo‘lishi kerak.

```bash
npm install
mkdir -p www
cp index.html style.css app.js lessons.js manifest.json service-worker.js icon.svg icon-192.png icon-512.png www/
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK manzili: `android/app/build/outputs/apk/debug/app-debug.apk`.

## Fayllar tuzilishi

```text
algora/
├── .github/workflows/build-apk.yml
├── index.html
├── style.css
├── app.js
├── lessons.js
├── manifest.json
├── service-worker.js
├── icon.svg
├── icon-192.png
├── icon-512.png
├── package.json
├── capacitor.config.json
└── README.md
```
