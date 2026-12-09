---
name: weekly-report
description: Computes Lime Hut's weekly funnel numbers and Acquisition Arbitrage reinvestment from ad data and crm/leads.csv. Use for the weekly report or any ROI question.
---
# التقرير الأسبوعي

## المدخلات
- صرف الإعلانات للأسبوع (من مدير الإعلانات أو تصدير CSV)
- `crm/leads.csv`

## الحسبة
| البند | المعادلة |
| --- | --- |
| عملاء جدد | عدد الصفوف الجديدة |
| مؤهلون | qualified = yes |
| تكلفة المؤهل | الصرف ÷ المؤهلين |
| مواعيد محجوزة | stage ≥ booked |
| نسبة الحضور | visited ÷ booked |
| نسبة الإغلاق | won ÷ visited |
| الإيراد الجديد | مجموع قيم won |
| CAC | الصرف ÷ won |
| العائد | الإيراد ÷ الصرف |

## إعادة الاستثمار
اقترح نسبة ثابتة من الربح (يحددها المالك، مثلًا 10–20%) تعود للإعلانات الشهر القادم، مع الميزانية الناتجة.

## الشكل
سطر النتيجة أولًا ("الأسبوع ربح/خسر X، تكلفة المؤهل Y")، ثم الجدول، ثم 3 قرارات للأسبوع القادم.
