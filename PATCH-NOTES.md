# Generals Δ 1.2.0 · Unit and balance changes

[العربية](#العربية) · [Android release notes](RELEASE-NOTES.md) · [Search all 65 in English or Arabic](https://github.com/xlucu/Generals-Delta/releases/download/v1.2.0-android.1/Changes.html)

The numbers below follow the [Generals Online announcement](https://www.generals.online/updates/121826). The Android update adapts 65 items from [TheSuperHackers’ GeneralsGamePatch2 1.1.0](https://github.com/TheSuperHackers/GeneralsGamePatch2/compare/1.0.1...1.1.0), including 14 adjustments and 51 fixes. The two version numbers belong to different projects. Each source link opens the relevant contribution. Some items combine more than one change.

**Playing together?** Update every phone before starting a match. Changes to combat rules can make older versions incompatible. Keep a backup of older saves.

[USA](#usa) · [GLA](#gla) · [China](#china) · [Captured production buildings](#captured-production-buildings) · [Shared changes](#shared-changes)


## USA

| No. | Unit or feature | Type | Change | Source |
| --- | --- | --- | --- | --- |
| 1 | **Search and Destroy** | Adjustment | Strategy Center sight drops from 800 to 600 and stealth detection from 500 to 350. The 20% weapon range bonus remains. | [#219](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/219) |
| 2 | **Drone Armor** | Fix | Battle Drones gain 25 extra health instead of 50. Their upgraded total is 125, down from 150. | [#180](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/180) |
| 3 | **Microwave Tank** | Fix | The heat aura spares the Stinger Site structure. In standard GLA, damage no longer jumps to other defenders outside the aura. The ring now shows the actual radius of 100. | [#161](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/161) [#206](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/206) |
| 4 | **Raptor** | Adjustment | Standard Raptors reload in 4 seconds instead of 8. King Raptors stay at 2 seconds. | [#204](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/204) |
| 5 | **Comanche** | Adjustment | Before upgrades, ordinary Comanches take about 17% less damage from small arms and infantry missiles, and 23% less from explosions. | [#227](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/227) |
| 6 | **Countermeasures** | Adjustment | With this upgrade, ordinary Comanches take about 9% less explosion damage than they did with the previous upgrade. | [#227](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/227) |
| 7 | **Carpet Bomb** | Adjustment | The Air Force General unlocks this power at rank 3 instead of rank 1. Its bomber loses its missile defense laser. | [#197](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/197) [#218](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/218) |
| 8 | **Point Defense Laser** | Adjustment | The Air Force General’s aircraft defense lasers now fire every 0.5 seconds instead of every 0.25 seconds. | [#247](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/247) |
| 9 | **Spectre Gunship** | Fix | A falling gunship keeps its player color. Every USA faction gets a ground impact sound. | [#221](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/221) [#241](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/241) |
| 10 | **Dozer** | Fix | Mine clearing throws dirt across the full width of the blade, including on damaged dozers. | [#239](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/239) |
| 11 | **Microwave Tank** | Fix | Air Force, Laser and Super Weapon variants now use the tank’s own movement sounds, including when damaged, instead of Humvee audio. | [#174](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/174) |
| 12 | **Aurora** | Fix | The Laser General’s build menu shows the bomber’s description instead of the Microwave Tank description. | [#171](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/171) |

## GLA

| No. | Unit or feature | Type | Change | Source |
| --- | --- | --- | --- | --- |
| 13 | **Rocket Buggy** | Fix | Hits that incorrectly dealt 5 damage now deal the full 20. | [#193](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/193) |
| 14 | **Quad Cannon** | Fix | An ECM Tank can disable even a heroic Quad Cannon. | [#168](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/168) |
| 15 | **Battle Bus** | Fix | The chassis stays put when passengers turn to fire at aircraft. | [#183](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/183) |
| 16 | **Vehicle theft** | Fix | GLA players hear a warning when an enemy takes one of their vehicles. | [#246](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/246) |
| 17 | **Barracks** | Fix | The collision boundary follows the walls more closely across GLA factions. | [#211](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/211) |
| 18 | **Supply Stash** | Fix | The collision boundary matches the building’s shape across GLA factions. | [#248](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/248) |
| 19 | **Arms Dealer** | Fix | The collision boundary follows the factory walls more closely across GLA factions. | [#249](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/249) |
| 20 | **Anthrax Alpha** | Fix | Small toxin puddles have a damage radius of 7.5 instead of 12, matching Beta and Gamma. | [#213](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/213) |
| 21 | **Quad Cannon** | Fix | Muzzle flashes and barrel recoil match the timing of shots against ground targets. | [#178](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/178) |
| 22 | **Battle Bus** | Fix | The wreck stays at the point of destruction instead of sliding backward. | [#181](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/181) |
| 23 | **Terrorist** | Fix | The detonation sound also plays when the unit burns or is crushed. | [#195](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/195) [#224](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/224) |
| 24 | **Scorpion** | Fix | After two salvage upgrades, standard, Toxin and Demolition Scorpions reload while idle even after firing just one rocket. | [#250](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/250) |
| 25 | **Toxin Shells** | Fix | Toxic Scorpion shell impacts now show an explosion for standard GLA and Toxin. | [#242](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/242) |
| 26 | **SCUD Launcher** | Fix | Toxin and Demolition wrecks reflect the launcher’s salvage upgrades at destruction. | [#179](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/179) |
| 27 | **SCUD icons** | Fix | The AP Rockets icon appears for standard GLA and Demolition. Anthrax Beta also appears in cinematics. | [#202](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/202) |
| 28 | **Fake buildings** | Fix | Selecting a decoy plays the right sound for Toxin, Demolition and Stealth. | [#236](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/236) |
| 29 | **Fake Command Center** | Fix | The Toxin, Demolition or Stealth emblem remains visible after fortification. | [#237](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/237) |
| 30 | **Saboteur** | Fix | For standard GLA and Stealth, the first voice line comes from the actual spawn location. | [#238](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/238) |
| 31 | **Toxin RPG Trooper** | Fix | This trooper fires ordinary RPG rockets instead of faster, longer-range Stinger missiles. Anthrax Gamma still boosts damage. | [#215](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/215) |
| 32 | **Toxin RPG targeting** | Fix | Switching between air and ground targets no longer produces a double shot, even inside a Battle Bus. | [#185](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/185) |
| 33 | **Toxin Rebel** | Fix | The toxin pack remains visible on a Combat Cycle. | [#222](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/222) |
| 34 | **Advanced Demo Trap** | Fix | The Demolition General’s advanced trap uses the correct model during construction and sale. | [#240](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/240) |
| 35 | **Demolition Battle Bus** | Fix | Self-destruction leaves a wreck. | [#182](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/182) |
| 36 | **Jarmen Kell** | Fix | The Demolition General’s charge placement and detonation buttons now follow Colonel Burton’s order. | [#208](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/208) |
| 37 | **Stealth Palace** | Fix | The palace reveals itself to enemies when its garrison fires. | [#157](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/157) |
| 38 | **Saboteur** | Fix | Picking up salvage no longer promotes this unit. | [#184](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/184) |

## China

| No. | Unit or feature | Type | Change | Source |
| --- | --- | --- | --- | --- |
| 39 | **MiG** | Adjustment | Regular rearming takes 4 seconds instead of 8. Black Napalm and nuclear upgrades retain the 2-second reload. Returning aircraft give a low-fuel warning after losing their airfield. | [#164](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/164) [#196](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/196) |
| 40 | **Helix** | Adjustment | The first bomb is ready after 20 seconds instead of 30. Tao gets the nuclear bomb. Standard China, Tank and Infantry get napalm. Later bombs still take 10 seconds to recharge. | [#210](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/210) |
| 41 | **Carpet Bomber** | Fix | The Chinese bomber now sounds like a jet rather than a propeller aircraft. | [#212](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/212) |
| 42 | **Hacker** | Adjustment | Running speed increases by 25%, including for the Infantry General’s Super Hacker. | [#220](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/220) |
| 43 | **Hack Internet** | Adjustment | Setting up takes 4–6 seconds, down from as long as 11. Packing up takes 2.4–3.6 seconds. | [#198](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/198) |
| 44 | **Hacker experience** | Adjustment | Defeating a veteran, elite or heroic Hacker grants 60, 80 or 100 experience respectively, down from 100, 150 or 400. | [#203](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/203) |
| 45 | **Nuclear Missile** | Adjustment | Six blasts deliver 3,500 total damage and begin 0.6 seconds sooner. One strike can destroy a GLA building and its hole, or hit a Battle Bus again after it becomes a bunker. | [#194](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/194) |
| 46 | **Gattling Tank** | Adjustment | The tank keeps its firing speed for 2 seconds instead of 1 when switching ground targets. | [#226](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/226) |
| 47 | **Overlord and Emperor** | Fix | Standard and nuclear Overlords and the Tank General’s Emperor reload while idle after firing only one shell. | [#225](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/225) |
| 48 | **Helix Gattling Cannon** | Fix | The Helix-mounted gun no longer targets aircraft. | [#186](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/186) |
| 49 | **Gattling Tank wreck** | Fix | The wreck remains at the explosion site instead of moving backward. | [#163](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/163) |
| 50 | **Outposts** | Fix | Listening Outpost and Attack Outpost collision boundaries now match their hulls. | [#188](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/188) |
| 51 | **Tank Hunter** | Fix | A soldier thrown into the air by an explosion plays the correct death animation. | [#165](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/165) |
| 52 | **Gattling Cannon** | Fix | For a heavily damaged cannon on snowy maps, the animation matches the firing speed. On night maps, smoke appears only at full speed. | [#244](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/244) [#245](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/245) |
| 53 | **Frenzy** | Fix | The ability remains visible at Infantry and Nuclear Command Centers after the land mine upgrade. | [#205](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/205) |
| 54 | **Infantry Command Center** | Fix | After the mine upgrade, Carpet Bomb stays visible and the drop button keeps its position. | [#205](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/205) |
| 55 | **ECM Tank** | Fix | Wrecks stay at the point of destruction for every Chinese faction. | [#163](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/163) |

## Captured production buildings

| No. | Unit or feature | Type | Change | Source |
| --- | --- | --- | --- | --- |
| 56 | **Granger** | Fix | The Air Force General can build Stealth Fighters at captured standard USA, Laser and Super Weapon Air Fields. | [#187](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/187) |
| 57 | **Kassad** | Fix | The Stealth General can train Hijackers at captured standard GLA Barracks. | [#187](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/187) |
| 58 | **Tao** | Fix | The Nuclear General can build Nuke Cannons at captured standard China and Infantry War Factories. | [#187](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/187) |

## Shared changes

| No. | Unit or feature | Type | Change | Source |
| --- | --- | --- | --- | --- |
| 59 | **Snipers** | Fix | Heroic Pathfinders and Jarmen Kell leave red bullet trails. | [#199](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/199) |
| 60 | **Firestorm** | Fix | The Chinese firestorm sound continues without restarting its opening fade. | [#176](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/176) |
| 61 | **Female units** | Fix | Burning and poisoning use the correct voices on death. | [#169](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/169) |
| 62 | **Factory doors** | Fix | Damage no longer slams War Factory or Arms Dealer doors shut. Production timings stay the same. | [#167](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/167) |
| 63 | **Map beacons** | Adjustment | Each player can keep 5 beacons active at once, up from 3. | [#214](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/214) |
| 64 | **Messages** | Fix | Messages start fading after 7.5 seconds. | [#175](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/175) |
| 65 | **Generals Challenge** | Fix | The game logo stays visible during difficulty selection. | [#192](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/192) |

## العربية

تضم نسخة أندرويد **1.2.0** البنود الـ65 من تصحيح المجتمع **1.1.0**، منها 14 تعديلًا و51 إصلاحًا. يطابق ترتيبها [إعلان Generals Online](https://www.generals.online/ar/updates/121826)، وتفتح الأرقام في عمود المصدر تفاصيل المساهمات على GitHub. حدّثوا كل الهواتف قبل اللعب معًا واحتفظوا بنسخة احتياطية من ملفات الحفظ القديمة.

[تنزيل الدليل التفاعلي بالعربية والإنجليزية](https://github.com/xlucu/Generals-Delta/releases/download/v1.2.0-android.1/Changes.html) · افتح الملف المحمّل في المتصفح للتصفية حسب الجيش أو نوع التغيير أو اسم الوحدة.


### أمريكا

| رقم | الوحدة أو الميزة | النوع | التغيير | المصدر |
| --- | --- | --- | --- | --- |
| 1 | **Search and Destroy** | تعديل | انخفضت رؤية مركز الاستراتيجية من 800 إلى 600، ونطاق كشف التخفّي من 500 إلى 350. بقيت زيادة مدى أسلحة الوحدات 20%. | [#219](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/219) |
| 2 | **Drone Armor** | إصلاح | باتت الترقية تمنح الـBattle Drone مقدار 25 نقطة صحة إضافية بدل 50، ليصبح مجموعها 125 بدل 150. | [#180](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/180) |
| 3 | **Microwave Tank** | إصلاح | توقّف ضرر هالة الحرارة عن إصابة مبنى الـStinger Site. في GLA الأساسية لا ينتقل الضرر بين المدافعين خارج مدى الهالة. الحلقة المرئية تطابق نصف قطر الضرر الفعلي البالغ 100. | [#161](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/161) [#206](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/206) |
| 4 | **Raptor** | تعديل | هبط وقت التلقيم من 8 إلى 4 ثوانٍ للمقاتلة العادية. بقيت الـKing Raptor عند ثانيتين. | [#204](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/204) |
| 5 | **Comanche** | تعديل | قبل الترقيات، تتلقى النسخ العادية ضررًا أقل بنحو 17% من الرصاص وصواريخ المشاة و23% من الانفجارات. | [#227](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/227) |
| 6 | **Countermeasures** | تعديل | بعد ترقية وسائل الحماية تتلقى المروحية العادية ضرر انفجارات أقل بنحو 9% مقارنة بما كانت تتلقاه مع الترقية سابقًا. | [#227](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/227) |
| 7 | **Carpet Bomb** | تعديل | لدى جنرال الطيران، انتقلت القدرة من الرتبة الأولى إلى الثالثة وأزيل ليزر اعتراض الصواريخ من القاذفة. | [#197](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/197) [#218](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/218) |
| 8 | **Point Defense Laser** | تعديل | ارتفعت الفترة بين طلقات ليزر الحماية لطائرات جنرال الطيران من 0.25 إلى 0.5 ثانية، فانخفض معدل الإطلاق للنصف. | [#247](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/247) |
| 9 | **Spectre Gunship** | إصلاح | تحتفظ الطائرة بلون اللاعب عند السقوط، وأضيف صوت اصطدامها بالأرض لجميع جيوش أمريكا. | [#221](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/221) [#241](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/241) |
| 10 | **Dozer** | إصلاح | يظهر التراب على عرض الشفرة عند إزالة الألغام، حتى لو كانت الجرافة متضررة. | [#239](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/239) |
| 11 | **Microwave Tank** | إصلاح | نسخ الطيران والليزر والسلاح الخارق تستخدم صوت حركة الدبابة الخاص بها، بما فيه عند التضرر. كانت تستخدم صوت الـHumvee. | [#174](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/174) |
| 12 | **Aurora** | إصلاح | صُحّح وصف قاذفة جنرال الليزر في قائمة البناء، حيث كان يعرض وصف دبابة المايكرويف. | [#171](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/171) |

### جيش التحرير العالمي GLA

| رقم | الوحدة أو الميزة | النوع | التغيير | المصدر |
| --- | --- | --- | --- | --- |
| 13 | **Rocket Buggy** | إصلاح | الإصابات التي كانت تُحدث 5 نقاط ضرر بالخطأ تُحدث الآن كامل الضرر البالغ 20. | [#193](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/193) |
| 14 | **Quad Cannon** | إصلاح | دبابة الـECM تستطيع تعطيل المدفع حتى عند بلوغه رتبة البطل. | [#168](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/168) |
| 15 | **Battle Bus** | إصلاح | يتوقف هيكل الحافلة عن الدوران نحو الطائرات عندما يطلق الركاب النار عليها. | [#183](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/183) |
| 16 | **سرقة المركبات** | إصلاح | يُسمع تحذير عند استيلاء العدو على إحدى مركبات GLA. | [#246](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/246) |
| 17 | **Barracks** | إصلاح | تتطابق حدود إصابة الثكنة مع جدرانها بدقة أكبر لدى كل فروع GLA. | [#211](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/211) |
| 18 | **Supply Stash** | إصلاح | صُحّحت حدود إصابة مخزن الموارد في جميع الفروع لتتبع شكله. | [#248](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/248) |
| 19 | **Arms Dealer** | إصلاح | صارت حدود إصابة مصنع المركبات أقرب إلى جدران المبنى في كل الفروع. | [#249](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/249) |
| 20 | **Anthrax Alpha** | إصلاح | صغر نصف قطر ضرر البقع الصغيرة من 12 إلى 7.5، فتساوى مع Beta وGamma. | [#213](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/213) |
| 21 | **Quad Cannon** | إصلاح | وميض الفوهات وارتداد السبطانات يتزامنان الآن مع إطلاق النار على الأرض. | [#178](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/178) |
| 22 | **Battle Bus** | إصلاح | يبقى الحطام في مكان تدمير الحافلة ويختفي الانزلاق للخلف. | [#181](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/181) |
| 23 | **Terrorist** | إصلاح | يصدر صوت التفجير حتى عند احتراق الوحدة أو دهسها. | [#195](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/195) [#224](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/224) |
| 24 | **Scorpion** | إصلاح | بعد ترقيتَي الخردة، تُلقّم الدبابة أثناء الخمول ولو أطلقت صاروخًا واحدًا فقط. يشمل ذلك الجيش الأساسي والسموم والتفجير. | [#250](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/250) |
| 25 | **Toxin Shells** | إصلاح | أصبح الانفجار مرئيًا عند إصابة قذائف العقرب السامّة للهدف لدى الجيش الأساسي والسموم. | [#242](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/242) |
| 26 | **SCUD Launcher** | إصلاح | حطام قاذفات السكود عند السموم والتفجير يعكس ترقيات الخردة المكتسبة قبل التدمير. | [#179](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/179) |
| 27 | **أيقونات SCUD** | إصلاح | تظهر ترقية AP Rockets للجيش الأساسي والتفجير، وكذلك Anthrax Beta في المشاهد السينمائية. | [#202](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/202) |
| 28 | **المباني الوهمية** | إصلاح | عند اختيار مبنى مزيّف مع السموم أو التفجير أو التخفي يُسمع الآن صوت المبنى الوهمي الصحيح. | [#236](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/236) |
| 29 | **مركز القيادة الوهمي** | إصلاح | يبقى شعار جنرال السموم أو التفجير أو التخفي واضحًا بعد تحصين المباني. | [#237](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/237) |
| 30 | **Saboteur** | إصلاح | يُسمع أول تعليق للمخرّب من مكان ظهوره الحقيقي عند جيش GLA الأساسي والتخفي. | [#238](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/238) |
| 31 | **Toxin RPG** | إصلاح | استُبدلت صواريخ Stinger الأسرع والأبعد بصواريخ RPG العادية، مع استمرار مكافأة ضرر Anthrax Gamma. | [#215](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/215) |
| 32 | **تبديل الأهداف** | إصلاح | مُنع جندي صواريخ السموم من الإطلاق مرتين عند التبديل بين الأرض والجو، حتى داخل الحافلة. | [#185](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/185) |
| 33 | **Toxin Rebel** | إصلاح | تظهر حقيبة السموم على المتمرّد عندما يقود دراجة القتال. | [#222](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/222) |
| 34 | **Advanced Demo Trap** | إصلاح | تستخدم عبوة جنرال التفجير المتقدمة شكلها الصحيح أثناء البناء والبيع. | [#240](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/240) |
| 35 | **Demo Battle Bus** | إصلاح | تترك حافلة جنرال التفجير حطامًا عند تفجير نفسها. | [#182](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/182) |
| 36 | **Jarmen Kell** | إصلاح | توحّد ترتيب أزرار زرع الشحنات وتفجيرها عند جَرمِن جنرال التفجير مع ترتيب العقيد بيرتون. | [#208](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/208) |
| 37 | **Stealth Palace** | إصلاح | ينكشف قصر جنرال التخفي للأعداء عندما تطلق حاميته النار. | [#157](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/157) |
| 38 | **Saboteur** | إصلاح | لم يعد المخرّب يحصل على ترقية رتبة من جمع الخردة. | [#184](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/184) |

### الصين

| رقم | الوحدة أو الميزة | النوع | التغيير | المصدر |
| --- | --- | --- | --- | --- |
| 39 | **MiG** | تعديل | تراجع التلقيم العادي من 8 إلى 4 ثوانٍ، وبقي ثانيتين بعد النابالم الأسود أو الترقية النووية. أضيف تحذير نقص الوقود عند العودة بعد تدمير المطار. | [#164](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/164) [#196](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/196) |
| 40 | **Helix** | تعديل | تجهز القنبلة الأولى بعد 20 ثانية عوضًا عن 30. القنبلة نووية عند تاو ونابالم عند الصين الأساسية والدبابات والمشاة. يستغرق شحن القنابل التالية 10 ثوانٍ. | [#210](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/210) |
| 41 | **Carpet Bomber** | إصلاح | تستخدم القاذفة الصينية صوت محرك نفاث عوضًا عن صوت طائرة مروحية الدفع. | [#212](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/212) |
| 42 | **Hacker** | تعديل | زادت سرعة الركض 25%، ويشمل ذلك الـSuper Hacker لدى جنرال المشاة. | [#220](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/220) |
| 43 | **Hack Internet** | تعديل | يستغرق بدء الاختراق من 4 إلى 6 ثوانٍ بعدما كان يصل إلى 11. يستغرق طي المعدات من 2.4 إلى 3.6 ثانية. | [#198](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/198) |
| 44 | **خبرة قتل الهاكر** | تعديل | انخفضت الخبرة التي يكسبها الخصم من قتل الهاكر حسب رتبته. المخضرم من 100 إلى 60، والنخبة من 150 إلى 80، والبطل من 400 إلى 100. | [#203](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/203) |
| 45 | **Nuclear Missile** | تعديل | تتوزع 3500 نقطة ضرر على 6 انفجارات تبدأ أبكر بـ0.6 ثانية. يمكن لضربة واحدة إزالة مبنى GLA وحفرته، وضرب الحافلة بعد تحوّلها إلى ملجأ. | [#194](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/194) |
| 46 | **Gattling Tank** | تعديل | ارتفعت مهلة تبديل الهدف الأرضي مع الاحتفاظ بسرعة إطلاق النار من ثانية إلى ثانيتين. | [#226](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/226) |
| 47 | **Overlord وEmperor** | إصلاح | تعيد الأوفرلورد العادية والنووية والإمبراطور عند جنرال الدبابات التلقيم أثناء الخمول بعد إطلاق قذيفة واحدة. | [#225](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/225) |
| 48 | **Helix Gattling** | إصلاح | أُوقف استهداف الطائرات بمدفع الغاتلينغ المركّب على الهليكس. | [#186](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/186) |
| 49 | **حطام Gattling Tank** | إصلاح | يبقى الحطام عند موقع الانفجار وتتوقف إزاحته إلى الخلف. | [#163](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/163) |
| 50 | **عربات الرصد** | إصلاح | صُحّحت حدود الإصابة لتطابق هيكل كلّ من Listening Outpost وAttack Outpost. | [#188](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/188) |
| 51 | **Tank Hunter** | إصلاح | تظهر حركة الموت الصحيحة عندما يقذف الانفجار الجندي في الهواء. | [#165](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/165) |
| 52 | **Gattling Cannon** | إصلاح | عند الضرر الشديد، تتزامن الحركة مع سرعة الرمي على الثلج، وفي الخرائط الليلية لا يظهر الدخان إلا بأقصى سرعة. | [#244](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/244) [#245](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/245) |
| 53 | **Frenzy** | إصلاح | تظل القدرة ظاهرة في مركز قيادة المشاة والنووي بعد تطوير الألغام الأرضية. | [#205](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/205) |
| 54 | **مركز قيادة المشاة** | إصلاح | بعد تطوير الألغام يبقى القصف السجادي ظاهرًا ويحتفظ زر الإنزال الجوي بمكانه. | [#205](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/205) |
| 55 | **ECM Tank** | إصلاح | يبقى حطام الدبابة في مكان تدميرها عند كل فروع الصين. | [#163](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/163) |

### المباني المستولى عليها

| رقم | الوحدة أو الميزة | النوع | التغيير | المصدر |
| --- | --- | --- | --- | --- |
| 56 | **Granger** | إصلاح | يستطيع جنرال الطيران إنتاج Stealth Fighter في مطارات أمريكا الأساسية والليزر والسلاح الخارق التي يستولي عليها. | [#187](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/187) |
| 57 | **Kassad** | إصلاح | يستطيع جنرال التخفي تدريب Hijacker في ثكنات GLA الأساسية التي يحتلها. | [#187](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/187) |
| 58 | **Tao** | إصلاح | يستطيع جنرال النووي إنتاج Nuke Cannon في مصانع الصين الأساسية والمشاة بعد السيطرة عليها. | [#187](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/187) |

### تعديلات مشتركة

| رقم | الوحدة أو الميزة | النوع | التغيير | المصدر |
| --- | --- | --- | --- | --- |
| 59 | **القناصة** | إصلاح | تظهر آثار الطلقات الحمراء عند بلوغ Pathfinder وجَرمِن كيل رتبة البطل. | [#199](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/199) |
| 60 | **Firestorm** | إصلاح | يستمر صوت العاصفة النارية الصينية بسلاسة من دون تكرار تدرّج البداية. | [#176](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/176) |
| 61 | **أصوات الوحدات النسائية** | إصلاح | صُحّحت أصوات الموت بالحرق أو التسمّم التي كانت تستخدم أصواتًا رجالية. | [#169](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/169) |
| 62 | **أبواب المصانع** | إصلاح | لا تُغلق أبواب مصنع الحرب أو مصنع GLA فجأة عند تلقّي ضرر. لم تتغيّر أوقات الإنتاج. | [#167](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/167) |
| 63 | **إشارات الخريطة** | تعديل | ارتفع العدد المتزامن لكل لاعب من 3 إلى 5 إشارات. | [#214](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/214) |
| 64 | **الرسائل** | إصلاح | ضُبطت مهلة بدء تلاشي الرسالة على 7.5 ثانية. | [#175](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/175) |
| 65 | **Generals Challenge** | إصلاح | يبقى شعار اللعبة ظاهرًا عند تحديد مستوى الصعوبة. | [#192](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/192) |
