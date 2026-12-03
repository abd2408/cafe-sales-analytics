# Cafe Sales: Data Quality, Cleaning va Matplotlib Vizualizatsiyasi

## Loyiha maqsadi
Bu loyihada kafe kassasidan o'tgan 10 000 ta savdo cheki (2023-yil) tahlil qilindi. Maqsad: "iflos" ma'lumotdagi yashirin xatolarni (`UNKNOWN`, `ERROR`, bo'sh kataklar) topish, mantiqiy usullar bilan tiklash, toza jadval yaratish va Matplotlib grafiklari orqali biznes xulosalar chiqarish.

Ishlatilgan vositalar: Python, Pandas, NumPy, Matplotlib, Jupyter Notebook (VS Code).

## Dataset
- Fayl: `data/raw/dirty_cafe_sales.csv` (asl xom fayl, o'zgartirilmagan)
- Hajmi: 10 000 qator, 8 ustun
- Ustunlar: Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, Transaction Date
- Davr: 2023-01-01 dan 2023-12-31 gacha
- Asosiy muammo: barcha ustunlarda `UNKNOWN`, `ERROR` va bo'sh qiymatlar (Location'da 39.61%, Payment Method'da 31.78% gacha)

## Tozalash natijalari
10 000 qator → 1 882 katak tiklandi → 9 974 qator saqlandi (99.74% ma'lumot).

Bajarilgan ishlar:
- `UNKNOWN` va `ERROR` yozuvlari `NaN` ga aylantirildi, son va sana ustunlari to'g'ri tipga o'tkazildi.
- Bo'sh `Price Per Unit` mahsulot nomi (Item) orqali tiklandi.
- Bo'sh `Total Spent` formula orqali hisoblandi: `Quantity × Price Per Unit`.
- Bo'sh `Item` faqat narxi noyob 4 mahsulot (Cookie, Tea, Coffee, Salad) bo'yicha tiklandi. Cake/Juice ($3.0) va Sandwich/Smoothie ($4.0) taxmin qilinmadi.
- `Payment Method`, `Location` va `Item` dagi qolgan bo'shlar `Unknown` deb belgilandi (eng ko'p uchraydigan qiymat bilan to'ldirilmadi).
- `Transaction Date` dagi 460 ta bo'sh qiymat `NaT` holida qoldirildi (sana taxmin qilinmadi).
- Moliyaviy ustunlari tiklab bo'lmagan 26 ta qator o'chirildi.

## Grafiklar
### Tozalashdan oldin va keyin sifat
![Sifat](images/01_quality_before_after.png)

### Mahsulotlar bo'yicha tushum
![Tushum](images/02_item_revenue.png)

### To'lov usuli va joylashuv bo'yicha tushum
![To'lov va joylashuv](images/04_payment_location.png)

## Asosiy biznes xulosalar
1. **Salad tushumda 1-o'rinda:** Eng ko'p tushum Salad'dan kelgan ($19 095), undan keyin Sandwich ($13 716) va Smoothie ($13 344).
2. **Joylashuv ma'lumoti yetishmaydi:** Tushumning 39.7% da joylashuv, 31.2% da to'lov usuli yozilmay qolgan. Kassa (POS) tizimida bu maydonlarni majburiy qilish kerak.
3. **Savdo barqaror:** 2023-yilda oylik tushum $6 600 – $7 400 oralig'ida, kuchli mavsumiy o'zgarish yo'q.

## Loyiha tuzilmasi
```
cafe-sales-analytics/
├── data/
│   ├── raw/dirty_cafe_sales.csv
│   └── clean/clean_cafe_sales.csv
├── notebooks/
│   ├── 01_audit.ipynb
│   ├── 02_cleaning.ipynb
│   └── 03_charts.ipynb
├── images/
│   ├── 01_quality_before_after.png
│   ├── 02_item_revenue.png
│   ├── 03_monthly_trend.png
│   └── 04_payment_location.png
├── .gitignore
└── README.md
```