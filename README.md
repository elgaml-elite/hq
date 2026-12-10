# ELGAML HQ — مكتب الفريق

موقع أيزومتري بيعرض فريق العمل، كل واحد على مكتبه بحالته وآخر حاجة عملها.

**الموقع:** https://elgaml-elite.github.io/hq/

## الملفات
- `index.html` — الصفحة كلها (المكتب الأيزومتري + القائمة).
- `status.json` — بيانات الفريق. ده المصدر الوحيد للحالة.

## إزاي الحالة بتتحدث
1. الصفحة بتقرأ `status.json` كل **٣٠ ثانية**، فأي تعديل بيظهر لوحده من غير reload.
2. كل عضو ليه وقت `at`. لو عدّى عليه أكتر من `idle_after_minutes` (٤٥ دقيقة حاليًا) بيتحول **فاضي** لوحده.
3. `state: "off"` بيخلي العضو فاضي دايمًا (زي وكيل تيك توك وقت الامتحانات).

## شكل status.json
```json
{
  "updated": "2026-12-10T22:38:00+02:00",
  "idle_after_minutes": 45,
  "team": [
    {"id":"salma","name":"سلمى","role":"تجربة الرومات","color":"#7c5cff",
     "state":"on","last":"جرّبت روم صوتي — ٣ طلبة دخلوا","at":"2026-12-10T22:35:00+02:00"}
  ]
}
```
`id` لازم يفضل زي ما هو (salma, karim, youssef, mahmoud, builder, tiktok) عشان الكارت يفضل فوق مكتبه.

## تحديث أوتوماتيك من وكيل أو n8n
أي حد عنده توكن للريبو يقدر يكتب الملف بـ GitHub API:

```
PUT https://api.github.com/repos/elgaml-elite/hq/contents/status.json
Authorization: Bearer <token>
{ "message": "status", "content": "<base64 للـ json>", "sha": "<sha الحالي>" }
```
