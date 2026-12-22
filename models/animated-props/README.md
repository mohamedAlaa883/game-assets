# Animated Props | Car · Door · Tree · Bus

أربع بروبس متحركة (GLB) بحركات مدمجة جوه الملف نفسه. مفيش textures خارجية ومفيش ملفات أنيميشن منفصلة.

| الملف | اسم الحركة | المدة (ثانية) | الوصف |
|---|---|---:|---|
| `car-animated.glb` | `wheel-spin` | 1.00 | الـ4 عجل بيلفوا دورة كاملة 360°، Loop |
| `door-animated.glb` | `door-open-close` | 4.00 | الباب يفتح لـ100° ويثبت ويقفل، Loop |
| `tree-animated.glb` | `tree-sway` | 4.00 | الشجرة بتتمايل بلطف يمين وشمال، Loop |
| `bus-animated.glb` | `wheel-spin` | 1.00 | الـ4 عجل بيلفوا دورة كاملة 360°، Loop |

- المحاور: `+Y` لأعلى، الوحدة متر. الأصول محافظة على أبعادها الأصلية من الباكدجات.
- كل الحركات `in-place` و`Loop` ومسجّلة على nodes أو عظام جوه الملف. أول وآخر keyframe متطابقين، فالتكرار سلس.
- تشغيلها في المحرك: اختار اسم الحركة من قائمة الأنيميشن في المشغّل وفعّل Loop. مش محتاج أي سكربت.

## تفاصيل كل ملف

**`car-animated.glb`** — `sedan` من Kenney Car Kit 3.1.
الـ4 عجل nodes منفصلة أصلاً (`wheel-front-left` / `wheel-front-right` / `wheel-back-left` / `wheel-back-right`)، والـpivot في مركز كل عجل، فالتدوير حول محور X. texture الكولورماب اتضمّن جوه الملف (كان ملف خارجي في الأصل).

**`door-animated.glb`** — `door-type-a` من Kenney Retro Urban Kit.
الورقة اتفصلت في node لوحدها (`door-leaf`) والـpivot على المفصلة الشمال (`x = -0.147`)، بتلف حول محور Y. الإطار في node تاني (`door-frame`) وثابت. مادة الورقة اتخليت `doubleSided` عشان تبان وهي مفتوحة.

**`tree-animated.glb`** — `tree_default` من Kenney Nature Kit.
skeleton بسيط: 3 عظام (`sway-root` / `trunk-bone` / `crown-bone`) وأوزان skinning محسوبة على ارتفاع كل vertex، فالجذع ثابت تقريباً والقمة بتتمايل أكتر. الحركة على العظام نفسها (deformation حقيقي، مش تدوير للمجسم كله).

**`bus-animated.glb`** — 3D Bus by ajanhallinta (CC0). الباكدج الأصلي فيه `.blend` و`.fbx` و`.obj` بس، فاتعمل GLB من الـOBJ.
الـ4 عجل عندهم nodes لوحدهم (`wheelFL_Cylinder.003` / `wheelLR_Cylinder.002` / `wheelRR_Cylinder.001` / `wheelFR_Cylinder`) والـpivot في مركز كل عجل، بتلف حول محور Z. الـ9 مواد اتحولت لـ`baseColorFactor` (الموديل من غير textures أصلاً)، والمجسم اتوسّط على المحورين X وZ وقاعدته على `y = 0`.

## المعاينات

`preview/` فيه فيديو MP4 (24fps) وصورة PNG لكل بروب، معمولين بريندر للـGLB نفسه (مش صور منفصلة عن الملف).

- **ملاحظة على فيديو العربية والباص:** عجل Kenney متماثل دورانياً (أسطوانة ناعمة)، فاللف مش بيبان في صورة ثابتة. عشان كده في الفيديو 4 نقط برتقالية صغيرة على كل عجل بتلف معاه. النقط دي في المعاينة بس ومش موجودة في الـGLB.

## الاختبار

- Khronos glTF Validator: صفر أخطاء، صفر تحذيرات، صفر infos لكل الملفات الأربعة.
- الفريمات اتفحصت بصرياً: العجل بيلف، الباب بيفتح ويقفل، الشجرة بتتمايل.
- لم تُختبر داخل لعبة بعينها.

## المصادر والتراخيص

| الأصل | المصدر | الترخيص |
|---|---|---|
| sedan | Kenney Car Kit 3.1 | CC0 |
| door-type-a | Kenney Retro Urban Kit | CC0 |
| tree_default | Kenney Nature Kit | CC0 |
| Bus | 3D Bus by ajanhallinta (OpenGameArt) | CC0 |
