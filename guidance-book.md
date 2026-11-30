# Montaj uslubim — Guidance Book (Doktor H₂O · @suvyektiv)

> Oxirgi yangilanish: 2026-11-30. Faqat hozir ishlatilayotgan qoidalar. Eski uslublar (Structpoint, Remotion, AI kliplar, 1080x760 rasm qutisi, umumiy musiqa bed'i) olib tashlandi.
> Namuna: 28.11 "Futbolka filtr bo'ladimi?" reply reel'i (v3) — `_work/2026-11-28-futbolka-filtr/` (gen.py, chunks.json, plan.json, broll.py, reel.py, music_cloth.py, remix.py), repoda `reels/2026-11-28-futbolka-filtr/`.
> Biror qoida yetishmasa, Claude standart qiymatni ishlatadi va qaysilarini ishlatganini aytadi. Har renderdan oldin xatolar ro'yxati (§9) tekshiriladi.

## 0. Umumiy
- Platforma: Instagram Reels + YouTube Shorts. LinkedIn'ga reel qo'yilmaydi (faqat inglizcha carousel)
- Format: 9:16, 1080x1920 · 30 fps · 55–110 s
- Til: o'zbekcha. Ekrandagi barcha matn va post caption'lari YANGI alifboda (Ö Ğ Ş Ç, §3)
- Mavzu: faqat suv ta'minoti va oqova suv; har raqam manbasi bilan
- Ish tartibi: (1) research → `research/<sana>-...md` yoki izohdan kelgan savol; (2) script (`raw footage/<reel>/script.md`, faktlar jadvali bilan); (3) B-roll; (4) mening A-roll/ovozim; (5) to'liq render. Har bosqichda tasdig'imni ol
- Izohga javob (reply reel): izoh skrinshotini yuborsam, mavzu shu savol — shortlist kerak emas. Hook'ning tepa qismi reply sticker uchun bo'sh. IG'ga o'zim joylayman (Buffer'da IG draft qilinmaydi), YT draft — so'rasam
- Mavzu va ochilish jumlasini men aytsam — kengaytirma. Oddiy til, qisqa jumlalar, jargonsiz
- Fayllar joyi: barcha rasm, video, audio va model `D:\MediaBuffer\` da (`raw footage\<reel>\`, `_work\<reel>\`, `exports\`, `_models\navaistt`). OneDrive'dagi loyihada faqat kod, skript va matn
- Nomlash: e'lon sanasi bo'yicha (`YYYY-MM-DD-mavzu`); sana o'zgarsa hammasi qayta nomlanadi
- Vosita: ffmpeg + Python (PIL, numpy). Har yangi reel uchun oxirgi reel'ning `_work` skriptlari nusxalanadi

## 1. Tuzilma (8 qism) va hook
- 1 hook · 2 lead · 3 body 1 · 4 open loop · 5 body 2 · 6 open loop · 7 body 3 · 8 CTA
- Hook: savol yoki qiziq da'vo, birinchi 1–3 soniyada. Javob lead'da qisqa ("Javob: qisman ha")
- Reel boshida cover yo'q — birinchi kadr = hook
- Open loop ma'noni buzsa, kesiladi va qayta yozish taklif qilinadi
- Taqiqlangan: salomlashish, uzun kirish

## 2. A-roll, B-roll va kesish
- A-roll: men kameraga gapiraman (hook, open loop'lar, CTA; ba'zan butun matn). Telegram'dan vertikal 720x1280 yoki kvadrat video keladi → 1080x1920, yuz yuqori yarimda; kvadratda ~88% kenglik + xira fon (qo'llar kesilmasin). Kamera juda yaqin bo'lsa: B-roll to'liq ekran + yumaloq yuz inset
- Har A-roll videoning OXIRIGA qara (kameraga qo'l cho'zish, xira yuz) — bunday joy B-roll yoki maqola bilan yopiladi
- B-roll: real kadrlar — Pexels/Pixabay (kalit `tools/OpenMontage/.env`), maqolaning highlight qilingan sahifalari (`fig`: oq karta xira nusxasi ustida), rasmiy manba rasmlari. Multfilm/chizma/3D yo'q
- Oldingi reel'larda ishlatilgan kadr ISHLATILMAYDI: har klip ID'si `script.md` ga yoziladi va renderdan oldin `fp.py` (16x16 kulrang barmoq izi, `D:/MediaBuffer/raw footage` bilan) tekshiriladi. Bitta reel ichida har klip bir marta
- Yuklashdan oldin so'ra. Hamma kadr to'liq 1080x1920; 16:9 klipning 9:16 kesimini bir necha vaqtda ko'r (CROPX)
- Kamera: har kadrda sekin push-in (+5%). Men maqola/rasm haqida gapirsam, u butun tushuntirish davomida turadi (kesilmaydi)
- Kesish: silencedetect -35 dB / 0.35 s → pauza bo'laklari → NavaiSTT (`gen.py`, `tools/navaistt/.venv` python, bf16, greedy) → `chunks.json` (bo'lak: boshi, oxiri, qism, AYTILGAN matn). Keraksiz bo'laklar (to'ldiruvchi "a-a", qarsak, chetga gaplar) tashlanadi
- Har bo'lak aniq kadr soni bilan (oldidan 0.06 s, keyin 0.16 s) — rasm va ovoz siljimaydi
- `plan.json`: har kadr qaysi bo'lak/so'zdan boshlanadi. Kadr o'zi ko'rsatayotgan iboraga bog'lanadi; har kadr boshini subtitr bilan solishtir

## 3. Subtitr (Liquid Glass)
- Kuydirilgan, AYTILGAN so'zlar bilan bir xil. Faktik xato bo'lsa — men tanlayman
- Alifbo: yangi (o'→ö, g'→ğ, sh→ş, ch→ç); brend nomlari o'zgarmaydi (ChatGPT, China). Skript va STT eski alifboda, faqat render paytida o'giriladi
- Uzun tire (—) subtitrda YO'Q: vergul yoki nbsp bilan yopishgan qisqa "-"
- Uslub: Liquid Glass pill (`_work/2026-11-10-ichak-tayoqchasi/captions_glass.py`), Oswald SemiBold 70, kalit so'z va raqamlar Bold #84D2FD; rang har kadrda moslashadi (oq fonda navy)
- Joyi y ≈ 1440; bo'lak 21–22 belgigacha; quti o'ng cheti x ≤ 918; juftliklar ("E. coli") ajratilmaydi; ikki jumla bir bo'lakka qo'shilmaydi
- Ibora butunligicha chiqadi; yillar sanoqsiz va bo'shliqsiz

## 4. Grafika va ranglar
- Ranglar: navy #0B1F33, moviy #84D2FD, royal #1446A0, to'q moviy #1F6FB2, oq; ogohlantirish #FF785F, ijobiy #5ADC96
- Sarlavha paneli tepada (har qism nomi, KATTA HARF), raqam strip'i y≈1090–1350 (navy, 8 px moviy chiziq, Oswald Bold, glyph bbox bo'yicha)
- Ekranda stock manba yozuvi yo'q (manbalar caption'da); maqola kadrida qisqa iqtibos ("Colwell va boshq., PNAS 2003") mumkin
- Callout faqat rasmda ko'rinib turgan narsaga. Oswald'da "→" yo'q
- Video: saturation 0.95, contrast 1.04

## 5. Ovoz va musiqa
- Ovoz: highpass 80 Hz, kompressor 3:1 (-20 dB), loudnorm -16
- Musiqa: har reel uchun YANGI generatsiya (`music_<mavzu>.py`, sample'siz; tempo/tonallik/cholg'u oldingilardan farqli). Vaqtlar haqiqiy ovozdan (`music_timing.json`): open loop'da breakdown, body boshida zarba
- Mix (`remix.py`): musiqa loudnorm -20 / TP -6, sidechain ratio 6 → ovozdan ~18 dB past; loudnorm'siz mix → o'lchov → aniq gain -14 LUFS → alimiter level=0 limit 0.70. Eksportdan keyin ebur128 bilan O'LCHA (TP ≤ -1.5)
- Effekt tovushlar yengil, har sahnada emas
- Claude musiqani eshitolmaydi — faqat daraja/spektr tekshirilganini aytadi

## 6. Yakun va e'lon
- CTA: savol ("Kommentda yozing") + "Bizni kuzatishda davom eting, suv haqida suvyektiv fikrlaymiz!"
- Eksport: `D:\MediaBuffer\exports\YYYY-MM-DD-mavzu_vN.mp4` (+ `_musiqasiz`); N har safar oshadi. Telefonga 720p crf 26 `_tel` nusxa (<30 MB)
- Cover: o'zim tayyorlayman
- Repo (the-suvyektiv-media): `reels/YYYY-MM-DD-mavzu/reel.mp4` + `reel_musiqasiz.mp4` (+ cover bo'lsa)
- Buffer: YT Short DRAFT (Education); IG — oddiy reel'da draft, reply reel'da o'zim. Rejalashtirish: 21:00 Seul = 17:00 Toshkent, faqat tasdig'imdan keyin
- Story: o'zim qo'yishim mumkin — draft qilishdan oldin so'ra

## 7. Qo'shimcha qoidalarim
- Raqamlarni manbadan tekshir (`script.md` dagi faktlar jadvali); manbada yo'q fakt qo'shilmaydi; topilmagan raqam ovozda aytilmaydi
- Faktik xato ko'rsang — ayt, qarorni men qilaman
- Manba video va ovoz fayllarini hech qachon o'zgartirma yoki o'chirma
- "Tekshirdim" deyishdan oldin aniq nimani tekshirganingni ayt; har qism chegarasi va har subtitr boshi/oxiri kadrini ko'r
- Hech narsani o'zim tasdiqlamagunimcha e'lon qilma yoki rejalashtirma

## 8. Xatolar ro'yxati (renderdan oldin tekshir)
- Musiqa ovozdan baland yoki eshitilmaydigan darajada past; yakuniy peak o'qilmagan
- Taxminiy vaqtlar yakuniy deb yuborilgan; kadr noto'g'ri so'zda boshlangan
- Matn IG "xavfli zona"sida (pastki ~20%, o'ng ~15%); bo'lak juda uzun
- Subtitrda eski alifbo yoki uzun tire; brend nomi buzilgan
- Oldingi reel kadri qayta ishlatilgan; bitta klip ikki marta
- Jumla mazmuniga mos bo'lmagan kadr (masalan, data markaz o'rniga elektr stansiya minorasi)
- Versiya raqami qayta ishlatilgan; eksport uzunligi ovozdan qisqa
- To'liq ro'yxat: Claude xotirasidagi `reel-mistakes-checklist`
