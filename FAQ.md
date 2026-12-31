# Generals Δ · Help for Android

[العربية](#العربية) · [Install](README.md) · [Touch controls](controls/README.md) · [Online](ONLINE.md)

## Installation and updates

**What do I need?**  
Use a 64-bit ARM phone running Android 7.0 or later with Vulkan 1.1 and an up-to-date Android System WebView. You need your own supported PC game files for both *Generals* and *Zero Hour*. The APK does not supply the original games.

**Which folder should I select?**  
Keep the two original game folders together under one parent folder. In **Choose game folder**, select that parent and grant access. Keep the original file structure. If verification fails, check the source files, storage space and folder permission. Try an unmodified supported installation.

**I have a previous public release. Should I uninstall it?**  
Keep it installed. Back up important saves, check which Google account is linked and install the new public APK over the public app. Let the importer finish. If asked, select your original files again. Save files created under older rules may not resume correctly after a balance update.

**Why are there two icons, or why did Android refuse an update?**  
A separate test build keeps its own storage. A linked player profile does not transfer local saves. Do not clear storage or remove the older installation to resolve an unexpected signing conflict. Check that you downloaded **HQ-General.apk** from [the public release](https://github.com/xlucu/Generals-Delta/releases/tag/v1.2.0-android.1) and report the exact error.

## Online play

**What if the online service is temporarily unavailable?**  
When the lobby confirms that the free daily request limit was reached, it shows the next reset in your phone’s time zone. [Cloudflare resets the request counter at 00:00 UTC](https://developers.cloudflare.com/workers/platform/limits/). Try again after that time. Other service issues can still delay access. The **Contact technical support** button opens your email app. Send only the details you choose. If you have no mail app, use [the project email](mailto:xlucugamer@gmail.com).

For other failures, including a weak connection or an unconfirmed service error, the app offers a normal retry. During a match, keep it open for recovery. You can play offline with imported files.

**Google asks me for a new name. Where is my profile?**  
To restore a linked player, leave the name blank and choose the original Google account. If you have an older device-only profile, open it on its original installation and link it first. Compare the friend code. Avoid creating a second profile while troubleshooting. Google is required for online play only.

**I see a friend in the lobby. Why can't we start?**  
Compare public app versions and game files, then check the selected map, available seats, readiness and any prompt to allow mixed controls. Being in the same lobby does not prove that the two simulations are compatible. PC cross-play is unavailable.

**Where did a room or map go?**  
Clear any filters and refresh. Private, full and ranked rooms do not appear in the public list. Ask for the room code if appropriate. Quick play keeps [separate map lists](MAPS.md) for Casual and Ranked.

**The match lost connection. Should I restart?**  
Keep the match open on the same device and restore the connection. Closing the game can prevent recovery. A one-sided disconnect during a verified [ranked match](RANKED.md#disconnects) can count as a loss. If both sides lose connection and cannot resume, their ratings stay unchanged.

**Why did team voice stop?**  
Check microphone permission, bring the game to the foreground and make sure both players selected the same channel. If you were defeated and stayed to watch, enable voice again in the [spectator channel](SPECTATOR.md). It is isolated from active players.

## Controls and performance

**Where do I learn the gestures?**  
Open **Android settings → Controls** and read the simplified or advanced guide. Practise selecting units and moving the camera in a skirmish. If custom controls overlap, check the button layout and reset it if needed.

**Does a higher frame-rate setting guarantee that speed?**  
No. It sets a target. Large armies, heat and display limits can reduce the actual rate. Try a lower target and compare the same scene. Rendering speed and simulation timing are separate.

## Getting help

For a personal account question, a disputed result or a player report, use **Player support** in the game. Review the details, select **Confirm and submit**, then keep the receipt. For a reproducible technical bug, [open a public issue](https://github.com/xlucu/Generals-Delta/issues/new) with your app version, device model, Android version, mode and steps. Remove account details, room codes, private messages and personal information from screenshots.

## العربية

**ماذا أفعل إذا توقفت خدمة الأونلاين مؤقتًا؟**  
عندما تتأكد الردهة من نفاد حصة الطلبات المجانية، تظهر ساعة التجدد حسب توقيت هاتفك. تعيد [Cloudflare](https://developers.cloudflare.com/workers/platform/limits/) ضبط العداد عند منتصف الليل بالتوقيت العالمي. يمكنك المحاولة بعد هذا الموعد، وقد تتأخر عودة الخدمة لأسباب أخرى. يفتح زر «تواصل مع الدعم الفني» تطبيق البريد، وأنت تقرر ما إذا كنت سترسل الرسالة. إذا لم يكن لديك تطبيق بريد فاستخدم [بريد المشروع](mailto:xlucugamer@gmail.com).

إذا لم يتأكد سبب الانقطاع تظهر رسالة إعادة المحاولة العادية. أثناء المباراة أبقها مفتوحة لمحاولة الاستعادة. يمكنك اللعب دون إنترنت بالملفات المستوردة.

**ما المتطلبات؟**  
هاتف ARM بمعمارية 64 بت، أندرويد 7.0 أو أحدث، دعم Vulkan 1.1 ومكوّن Android System WebView محدّث. تحتاج ملفات نسختيك الأصليتين المدعومتين من *Generals* و*Zero Hour*. ضع مجلدي اللعبتين داخل مجلد واحد واختر المجلد الأب، ثم اسمح بالوصول. عند فشل التحقق راجع المساحة والصلاحيات وسلامة الملفات الأصلية.

**كيف أحدّث دون فقدان بياناتي؟**  
احتفظ بنسخة من ملفات الحفظ المهمة وتأكد من ربط ملف اللاعب. ثبّت النسخة العامة الجديدة فوق العامة السابقة دون حذفها. إذا طلب التطبيق ملفات الأصل فاخترها مجددًا. قد لا تعمل بعض المباريات المحفوظة القديمة بعد تغيّر قواعد اللعب. نسخة الاختبار لها تخزين منفصل، وربط Google لا ينقل ملفات الحفظ المحلية. عند رفض التحديث تحقّق من مصدر الملف ولا تمسح بيانات التطبيق.

**كيف أستعيد ملف اللاعب؟**  
اترك حقل الاسم فارغًا واختر حساب Google المرتبط بالملف. إذا كان ملفك محفوظًا على الجهاز فقط، افتحه من التطبيق القديم واربطه أولًا. تأكّد من رمز الصداقة قبل إنشاء أي ملف جديد. اللعب دون اتصال لا يتطلب Google.

**أرى صديقي ولا نستطيع البدء، ما السبب؟**  
طابقا إصدار التطبيق وملفات اللعبة والخريطة. راجعا المقاعد والجاهزية ورسالة الموافقة على التحكم المختلط. الغرف الخاصة والممتلئة والمصنّفة لا تظهر ضمن الغرف العامة. راجع [الخرائط](MAPS.md#العربية) إذا اختفت خريطة من أحد الوضعين.

**انقطع الاتصال أو توقف الصوت، ماذا أفعل؟**  
اترك المباراة مفتوحة على الجهاز نفسه وأعد الاتصال. راجع [قواعد المصنّف](RANKED.md#العربية) قبل الخروج. للصوت تأكد من إذن الميكروفون واختيار القناة نفسها. إذا خسرت وتابعت [المشاهدة](SPECTATOR.md#العربية) افتح الميكروفون مجددًا على قناة المشاهدين.

**كيف أضبط التحكم والأداء؟**  
افتح إعدادات أندرويد ثم التحكم واختر الدليل المبسّط أو المتقدّم. جرّب الإيماءات في مناوشة وأعد ضبط أماكن الأزرار عند الحاجة. معدل الإطارات المحدّد هدف وقد ينخفض عند ارتفاع الحرارة أو ازدحام المعركة بالوحدات.

**أين أرسل المشكلة؟**  
للحسابات والنتائج والتبليغ عن لاعب استخدم **دعم اللاعب** داخل اللعبة. راجع التفاصيل واختر **تأكيد الإرسال** واحتفظ بالإيصال. للمشكلات التقنية العامة [افتح بلاغًا](https://github.com/xlucu/Generals-Delta/issues/new) وأرفق رقم الإصدار وطراز الجهاز ونظام أندرويد والخطوات التي أدّت للمشكلة. أخفِ بياناتك الشخصية ورموز الغرف والرسائل الخاصة.
