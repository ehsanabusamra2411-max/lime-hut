# Lime Hut Growth System

نظام وكلاء ذكاء اصطناعي لجلب مشاريع التصميم الداخلي والتشطيب لشركة Lime Hut، يعمل من **Claude Code Desktop**.

## التشغيل
1. افتح هذا المجلد في Claude Code Desktop.
2. املأ `business/profile.md` (أهم خطوة).
3. اطلب: "استخدم offer-strategist لبناء العرض".
4. ثم: "استخدم content-creator لكتابة 3 إعلانات".

## الوكلاء (`.claude/agents/`)
| الوكيل | الدور |
| --- | --- |
| offer-strategist | العرض والضمان والرسالة |
| content-creator | سكريبتات وصور وفيديوهات الإعلانات |
| ads-manager | حملات Meta وTikTok وتحسينها |
| whatsapp-qualifier | الرد الفوري والتأهيل وحجز المواعيد |
| crm-followup | خط العملاء والمتابعات والتذكيرات |
| sales-assistant | تجهيز الزيارات وعروض الأسعار |
| reporting-analyst | التقرير الأسبوعي وإعادة الاستثمار |
| social-media-manager | إدارة Facebook وInstagram وTikTok وYouTube |

## المهارات (`.claude/skills/`)
build-offer · ad-script · lead-qualification · weekly-report

## مهام مجدولة مقترحة (Desktop → Scheduled tasks)
| المهمة | التوقيت |
| --- | --- |
| crm-followup: "يحتاجك اليوم" | يوميًا 9 صباحًا |
| ads-manager: مراجعة الأداء | يوميًا 10 صباحًا |
| social-media-manager: خطة الأسبوع | الأحد |
| reporting-analyst: التقرير الأسبوعي | الخميس |

## المرحلة القادمة
خادم واتساب (WhatsApp Business Cloud API + Claude API) ليرد على العملاء 24/7، وربط Google Sheets بدل `crm/leads.csv`.
