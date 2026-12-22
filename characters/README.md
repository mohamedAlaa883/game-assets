# مجموعة شخصيات بشرية 3D (GLB) — جاهزة للألعاب

كل الموديلات هنا **rigged** (فيها هيكل عظمي كامل) و**متحركة**، بصيغة **GLB** (glTF 2.0 binary) — ملف واحد لكل شخصية، تقدر تحمّله على طول في three.js / Babylon.js / Unity / Godot / Blender.

## المجلدات

| مجلد | إيه اللي جواه | عدد |
|---|---|---|
| `men/` | رجالة بملابس مختلفة (Casual / LongSleeve / Shirt / Suit) | 4 |
| `women/` | ستات بملابس مختلفة (Alternative / Casual / Dress / TankTop) | 4 |
| `fantasy/` | شخصيات فانتازيا مدرّعة (Cleric / Monk / Ranger / Rogue / Warrior / Wizard) — تكستشرات مدمجة جوه الملف | 6 |
| `preview/` | صورة معاينة لكل موديل (منظر أمامي + جانبي) + contact-sheet | — |
| `licenses/` | نص رخصة CC0 من المصدر | — |

## الأنيميشنز

كل شخصية في `men/` و`women/` جواها **11 أنيميشن**:

`Idle` · `Walk` · `Run` · `Jump` · `RunningJump` · `Punch` · `SwordSlash` · `Death` · `Sitting` · `Standing` · `Clapping`

(الأسماء جوه الملف بتبدأ بـ`HumanArmature|Man_` للرجالة و`HumanArmature|Female_` للستات، مثلاً `HumanArmature|Man_Run`.)

شخصيات `fantasy/` كل واحدة جواها أنيميشنز مختلفة (من 11 لـ15)، وكلها فيها `Idle` و`Walk` و`Run`:

| الموديل | عدد الأنيميشنز | الأسماء |
|---|---|---|
| Cleric | 11 | `Death` · `Idle` · `Idle_Weapon` · `PickUp` · `Punch` · `RecieveHit` · `RecieveHit_Attacking` · `Run` · `Spell1` · `Staff_Attack` · `Walk` |
| Monk | 11 | `Attack` · `Attack2` · `Death` · `Idle` · `Idle_Attacking` · `PickUp` · `RecieveHit` · `RecieveHit_2` · `Roll` · `Run` · `Walk` |
| Ranger | 14 | `Bow_Draw` · `Bow_Shoot` · `Death` · `Idle` · `Idle_Attacking` · `Idle_Weapon` · `PickUp` · `Punch` · `RecieveHit` · `RecieveHit_2` · `Roll` · `Run` · `Run_Holding` · `Walk` |
| Rogue | 12 | `Attacking_Idle` · `Dagger_Attack` · `Dagger_Attack2` · `Death` · `Idle` · `PickUp` · `Punch` · `RecieveHit` · `RecieveHit_2` · `Roll` · `Run` · `Walk` |
| Warrior | 13 | `Death` · `Idle` · `Idle_Attacking` · `Idle_Weapon` · `PickUp` · `Punch` · `RecieveHit` · `Roll` · `Run` · `Run_Weapon` · `Sword_Attack` · `Sword_Attack2` · `Walk` |
| Wizard | 15 | `Death` · `Idle` · `Idle_Attacking` · `Idle_Weapon` · `PickUp` · `Punch` · `RecieveHit` · `RecieveHit_2` · `Roll` · `Run` · `Run_Weapon` · `Spell1` · `Spell2` · `Staff_Attack` · `Walk` |


الموديلات كلها في وضع **T-pose** في الوضع الافتراضي (الـbind pose)، والأنيميشنز موجودة جوه نفس الملف.

## المقاسات

| المجلد | الموديل | الحجم |
|---|---|---|
| men | Male_Casual | 482 KB |
| men | Male_LongSleeve | 492 KB |
| men | Male_Shirt | 486 KB |
| men | Male_Suit | 570 KB |
| women | Female_Alternative | 498 KB |
| women | Female_Casual | 572 KB |
| women | Female_Dress | 470 KB |
| women | Female_TankTop | 528 KB |
| fantasy | Cleric | 1924 KB |
| fantasy | Monk | 1684 KB |
| fantasy | Ranger | 1856 KB |
| fantasy | Rogue | 1593 KB |
| fantasy | Warrior | 1914 KB |
| fantasy | Wizard | 2059 KB |

إجمالي حجم الـGLB: 14.8 ميجا. صغير كفاية إنه يشتغل على الموبايل.

## ملاحظات

- مفيش أي ملفات خارجية (تكستشرات/بيناري) لازم تحمّلها مع الـGLB — كل حاجة جوه الملف الواحد.
- الرجالة والستات بألوان مواد (materials) مدمجة، ستايل low-poly نضيف. الفانتازيا فيها تكستشرات مدمجة.
- في نسخ إضافية من نفس الرجالة والستات بحواف ناعمة (Smooth) لو احتجتها — قولّي وأجيبها.
- المصدر والرخصة: شوف `CREDITS.md`. الرخصة **CC0 1.0** يعني ملك عام: تستخدمهم وتعدّل فيهم وتوزّعهم في ألعابك من غير أي شرط أو ذكر مصدر (الذكر مش مطلوب، بس مكتوب هنا للأمانة).
