# Generals Δ privacy on Android

[العربية](#العربية)

This notice covers the Android app and the built-in online service operated by Xlucu. You can play offline without an account.

## On your phone

Use Android’s file picker to select game folders, maps or a photo. The app prepares game files locally and stores settings, saves and replays on your phone. Replays can include player names and actions. Local diagnostics can include your device model, Android and app versions, memory use and recent app exits. Review reports before sharing them.

The app keeps up to 48 recent connection recovery events in local app storage. Each entry contains a timestamp, event number, elapsed time and a numeric reason or connection close code. This log does not include player names, room codes, sign-in credentials, messages or audio. New events replace older entries.

## Approved maps and public rooms

When the device has a connection, the app checks the configured room service for approved maps and downloads missing files and available thumbnails. This can use mobile data. After the first launch, Android can schedule this work in the background, including after a restart. The app uses the RECEIVE_BOOT_COMPLETED permission to keep the scheduled map check across restarts. Android determines when it runs. The game itself does not open at boot. Downloads do not require your account or upload local files. The app verifies content digests before activating the maps. Existing personal maps are preserved.

Public rooms share the host’s map identifier, start positions, starting funds, superweapon rule and visible seat settings. The directory supplies player names. Authorized staff can look up account IDs and apply or lift suspensions. The service stores staff email addresses and permissions, suspension reasons and expiry times and a history of administrative actions.

Administrative sign-in uses a separate Google web client. Google receives the sign-in request. The service checks the verified staff email against the owner and invited staff. It stores a hashed Google account identifier, session and recent sign-in challenge hashes and expiration times. An operator session expires within one hour. The dashboard does not store raw Google tokens. The owner can remove staff access.

## Availability and technical support

After a lobby connection failure the app may check the public map catalog for a confirmed daily request limit. This check uses the configured service and does not send game credentials, room codes or chat. The app formats the reset in the phone’s time zone. Contact technical support opens your email app with the project address. You decide what to include and whether to send it. If you send an email, the recipient will see your sender address and its contents.

## Online play

**Multiplayer → Online** connects to the lobby hosted on Cloudflare. The app sends its version, your player name and a random installation ID to handle lobby presence. Players can see your name, lobby status, public room details and your friend code.

The service checks room passwords, pairs players, measures connection quality and buffers recent commands in memory to keep matches synchronized. It normally reserves a disconnected player’s seat for 45 seconds. A host reservation can last up to three minutes longer while others play.

Direct WebRTC connections can reveal your IP address to other participants. Cloudflare’s connection and relay services may also process it. Optional third-party networking apps have their own privacy practices.

## Profiles and rankings

- **Device accounts.** Your private sign-in key stays on your phone. The service stores your public key, player name, friend code, friend requests, friends and blocks. Friends can see when you are online.
- **Google.** Online play requires a chosen name and a Google-linked profile. For player sign-in, the service verifies a Google ID token and keeps a hashed Google account identifier for future sign-ins. It does not save the token or your Google email address. Your phone remembers a non-exportable sign-in key for up to 12 hours and a local one-way account identifier for returning to the same authorized Google account. After expiration the game can request a new sign-in through Android. Choosing Sign out clears these local Google sign-in records.
- **Avatars.** Saving a photo uploads a cropped 96 × 96 JPEG. The service stores your avatar. Other signed-in players can view it and your ranked statistics.
- **Ranked matches.** Your profile shows the latest 20 results. The service also keeps ratings and separate records of match IDs, player IDs, results and times to prevent double scoring. Account and match records have no automatic deletion date.

## Chat and voice

Lobby chat is public. The service processes lobby and room chat, invitations and friend-only messages during delivery. Blocking an account does not hide ordinary room chat.

When you submit a support request, report or appeal, the service keeps the case, related account identifiers, your description, any public excerpt you choose to attach, and the decision. Authorized reviewers can read this information. A report does not automatically attach private conversations or audio. The service schedules the removal of attached excerpts after a case closes. The default period is 30 days and staff can change it. Other case records can remain after an excerpt is removed. Do not include passwords or private contact details in a report.

For matchmaking, the game reports the control type selected for play (touch, mouse, keyboard or both) to the room service. Participants see input indicators when player controls differ. The matchmaking flag does not contain typed text or a hardware identifier.

Voice chat requires microphone permission. Active players use **My team** or **Everyone**. Observers and defeated players can speak only to each other. Defeat mutes the microphone. Tap it to speak again on the observer channel. The game shares seat and observer status with the room service to separate the channels. Audio travels directly or through an encrypted relay. The app and room service do not record voice calls. Tap the microphone to mute or revoke permission in Android settings.

## Your data

Clearing app data or uninstalling can lock you out of an unlinked profile. It does not delete server records. There is no in-app account deletion button.

For access, correction or deletion requests, email [xlucugamer@gmail.com](mailto:xlucugamer@gmail.com) with your friend code and request. Never send passwords, sign-in codes or private keys.

## العربية

تخص هذه الصفحة تطبيق جنرال دلتا لأندرويد وخدمة الأونلاين التي يشغّلها Xlucu. يمكنك اللعب دون اتصال ودون إنشاء حساب.

### على الهاتف

يستخدم التطبيق أداة اختيار الملفات في أندرويد للوصول إلى مجلدات اللعبة أو الخرائط أو الصورة التي تختارها. تُجهّز ملفات اللعبة وتُحفظ الإعدادات والمباريات والإعادات على هاتفك. قد تتضمن الإعادات أسماء اللاعبين وأفعالهم. راجع تقارير الأعطال قبل مشاركتها، فقد تتضمن طراز الهاتف وإصدار النظام واللعبة واستخدام الذاكرة ومعلومات الخروج من التطبيق.

يحتفظ الهاتف بآخر 48 حدثًا لاستعادة الاتصال تتضمن التوقيت ورقم الحدث والمدة ورمز السبب. لا يتضمن هذا السجل أسماء اللاعبين أو رموز الغرف أو بيانات الدخول أو الرسائل أو الصوت.

### الخرائط واللعب الجماعي

عند تعذّر الاتصال بالردهة، قد يفحص التطبيق فهرس الخرائط العام للتأكد من بلوغ الحد اليومي للخدمة. لا يرسل الفحص بيانات الدخول أو رموز الغرف أو المحادثات. يُعرض وقت التجدد بتوقيت هاتفك. يفتح زر التواصل تطبيق البريد بعنوان المشروع. أنت تختار ما تكتبه وما إذا كنت سترسله. عند الإرسال يرى المستلم عنوان بريدك ومحتوى الرسالة.

قد يتحقق التطبيق من الخرائط المعتمدة وينزّل الملفات الناقصة والمعاينات عند توفر اتصال، مما قد يستهلك بيانات الهاتف. بعد التشغيل الأول، يمكن لأندرويد جدولة الفحص في الخلفية بعد إعادة تشغيل الجهاز. يُستخدم إذن بدء التشغيل للحفاظ على هذه الجدولة. لا يفتح التطبيق نفسه عند الإقلاع. لا تتطلب التنزيلات حسابًا ولا ترفع خرائطك الخاصة. يتحقق التطبيق من بصمة الملفات قبل تفعيلها ويحتفظ بالخرائط الشخصية.

تستضيف Cloudflare خدمة الغرف. يرسل التطبيق إصداره واسم اللاعب ومعرّف تثبيت عشوائيًا. يمكن للآخرين رؤية الاسم وحالة اللاعب ورمز الصداقة ومعلومات الغرف العامة، مثل الخريطة ومواقع البداية والمال وقواعد السلاح الخارق والمقاعد. تُستخدم فئة التحكم لاختيار الخصوم وإظهار اختلاف طرق اللعب، ولا تتضمن الحروف المكتوبة أو معرّف الجهاز المادي.

تتحقق الخدمة من كلمات مرور الغرف وتطابق اللاعبين وتقيس جودة الاتصال وتحتفظ مؤقتًا بالأوامر الأخيرة لاستعادة المزامنة. تُحجز مقاعد المنقطعين عادة لمدة تصل إلى 45 ثانية. قد يبقى حجز المضيف ثلاث دقائق إضافية أثناء لعب الآخرين. قد يكشف الاتصال المباشر عبر WebRTC عنوان الإنترنت للمشاركين، وقد تعالجه خدمات الاتصال والترحيل.

### الحساب والتصنيف

يتطلب اللعب عبر الإنترنت اسمًا وملفًا مرتبطًا بحساب Google. يبقى مفتاح الدخول الخاص على جهازك. تحتفظ الخدمة بالمفتاح العام وبيانات الملف والصداقة والحظر، وتتحقق من رمز Google وتحفظ بصمة معرّف الحساب. لا تحفظ بريد اللاعب أو رمز تسجيل الدخول. يحتفظ الهاتف بإثبات محلي للعودة لمدة تصل إلى 12 ساعة ومعرّف أحادي الاتجاه لاختيار الحساب نفسه. يمسح تسجيل الخروج بيانات العودة المحلية هذه.

يُرفع الجزء المختار من الصورة الشخصية بحجم 96 × 96 بكسل ويظهر للاعبين المسجّلين. يعرض الملف آخر 20 نتيجة. تحتفظ الخدمة بالنقاط ومعرّفات المباريات واللاعبين والنتائج والأوقات لمنع احتساب النتيجة مرتين. لا يوجد موعد حذف تلقائي لسجلات الحساب والمباريات.

### الدردشة والصوت والدعم

دردشة الردهة علنية. تعالج الخدمة رسائل الغرف والأصدقاء والدعوات لإيصالها. لا يخفي الحظر دردشة الغرفة العادية. يتطلب الصوت إذن الميكروفون. للمشاركين قناتا الفريق والجميع، وللمشاهدين والمهزومين قناة منفصلة. عند الهزيمة يُكتم الميكروفون حتى تعيد تشغيله. تُشارك حالة المشاهد والمقعد لفصل القنوات. ينتقل الصوت مباشرة أو عبر وسيط مشفّر. لا يسجل التطبيق أو خادم الغرف المكالمات. يمكنك كتم الصوت أو إلغاء الإذن من أندرويد.

تحتفظ الخدمة بطلبات الدعم والبلاغات والاعتراضات والمعرّفات ذات الصلة والوصف والمقتطف العلني الذي تختار إرفاقه والقرار. لا يرفق البلاغ المحادثات الخاصة أو الصوت تلقائيًا. يمكن للمراجعين المخوّلين الاطلاع عليه. تُجدول إزالة المقتطفات بعد إغلاق الحالة، والمدة الافتراضية 30 يومًا قابلة للتعديل. قد تستمر بقية سجلات الحالة.

تسجّل الخدمة إجراءات الإدارة وأسباب الإيقاف ومدته وصلاحيات المشرفين وبريدهم. يتم تسجيل دخول المشرفين عبر Google بشكل مستقل. يُحفظ معرّف حساب مجزّأ وبصمات الجلسات وطلبات التحقق ومواعيد انتهائها. تنتهي الجلسة خلال ساعة ويمكن سحب صلاحيات المشرف.

### طلبات البيانات

قد تفقد الوصول إلى ملف قديم غير مرتبط إذا حذفت التطبيق أو مسحت بياناته. لا يحذف ذلك سجلات الخدمة. لطلب الاطلاع على بياناتك أو تصحيحها أو حذفها، أرسل رمز الصداقة ونوع الطلب إلى [المطوّر](mailto:xlucugamer@gmail.com). لا ترسل كلمة مرور أو رمز دخول أو مفتاحًا خاصًا.
