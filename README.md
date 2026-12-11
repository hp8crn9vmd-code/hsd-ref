# الهندسة العكسية لـ HSD وDriveDeck

**تاريخ الفحص** 10–11 ديسمبر 2026  
**النسخ المرجعية** HSD ‏0.8.2 (104)، وDriveDeck-HSD ‏0.7.0 (357)، وDriveDeck المستقل ‏0.7.8 (399). تشمل المقارنة HeadSwap Desktop ‏0.6.13 (56) مع DriveDeck المعدّل ‏0.6.9 (334)، وإصدار المؤلف HeadSwap ‏0.7.4 (373).

## 1. ما الذي ثبت؟

HSD هو تطبيق الإسقاط على هاتف Android. يدير الاتصال بوحدة السيارة، وينشئ سطح مكتب على شاشة افتراضية، ويرسل الصورة والصوت، ويعيد الإدخال إلى الهاتف. DriveDeck-HSD هو مشغّل اختياري يعمل داخل شاشة العرض التي يملكها HSD. يعرض تطبيقات الهاتف في بلاطات أو في وضع ملء الشاشة. تطبيقات الخرائط والموسيقى تظل عمليات Android مستقلة على الهاتف. أما DriveDeck المستقل فيمكن اختياره مشغّلًا للنظام عبر دور `HOME`. [معمارية HSD][arch] · [تكييف DriveDeck][adapt]

تحققت محليًا من بصمات APK وتوقيعاتها، وفحصت بيانات الحزم وملفات Manifest وDEX الناتجة عن التفكيك الساكن. ولتفسير السلوك راجعت شيفرة HSD وتكييف DriveDeck عند الالتزام `1cc8cd3a60d415c1d776e8139f8933090e508cfb`. راجعت أيضًا مود HeadSwap Desktop عند الالتزام `a421819dcbebd4992057820b1b8dc17f54d1ff8e`. أُجريت محليًا اختبارات Java وPython من مجموعتَي الرقع، واختُبر محوّل الألوان المبني من المصدر على Linux. نتائج التشغيل على Android والإسقاط مذكورة حسب سجلات الناشر. شيفرة DriveDeck الأصلية خاصة بحسب مؤلفه. رابط إصدار HeadSwap ‏0.7.0 (348) المشار إليه في دليل التكييف أعاد HTTP 404 أثناء الفحص، ولذلك يُستدل على دوره في إنتاج 357 من شيفرة التكييف والملف الناتج. [التزام HSD][hsd] · [مصدر HeadSwap Desktop][old-source] · [مرآة DriveDeck][mirror] · [الإصدار المشار إليه للبنية 348][dd348]

## 2. العينات وسلسلة الأدلة

| ملف APK | حزمة Android | الحد الأدنى / المستهدف | الحجم بالبايت | SHA-256 المحسوبة محليًا |
| --- | --- | --- | ---: | --- |
| `HSD-0.8.2.apk` | `com.hsd.universal` | API 29 / 37 | 25,200,860 | `5fb5ca7c73ddc429f16343d85af25277579faec163f7013a907a97049f123244` |
| `DriveDeck-HSD-0.7.0-code357.apk` | `ru.drivedeck.headswap` | API 26 / 35 | 815,876 | `9c8d4bc10d229e348bf925542b71e840d618ac48aaab29453aa769ad5a48e638` |
| `DriveDeck-0.7.8-code399.apk` | `ru.drivedeck.launcher` | API 26 / 35 | 960,165 | `2493c4aa96b9ee0ff1d7298313b61acaed0565f811f89d22fd7c601df2cdb671` |
| `HeadSwap-Desktop-0.6.13.apk` | `com.headswap.desk` | API 33 / 37 | 21,966,149 | `8588b6c3c9eced88a60329306a7de37abfcfcfd0a5e3cd852461a7440416e9b8` |
| `DriveDeck-HeadSwap-0.6.9-code334.apk` | `ru.drivedeck.headswap` | API 26 / 35 | 875,854 | `7cde71424f2d70b505033ee2e246101bc31c66f8de67493e533d5593817aa356` |
| `DriveDeck-HeadSwap-0.7.4-code373.apk` | `ru.drivedeck.headswap` | API 26 / 35 | 823,691 | `bb851e413efc23073b4666b38d2e5343ae2ea81bb552662c963af81244cf2774` |

تطابقت البصمات مع بيانات الإصدارات المنشورة. أعطى Android `apksig` ‏8.13.2 نتيجة تحقق ناجحة للحزم الست. حزم المضيفين 104 و56 تحققت باستخدام APK Signature Scheme v2، وتحققت حزم DriveDeck الأربع باستخدام v2 وv3. حُسبت بصمة SHA-256 لبايتات شهادة الموقّع في كل حزمة، ثم قورنت البصمات بين الحزم.

| الحزم ذات الشهادة المشتركة | بصمة شهادة الموقّع |
| --- | --- |
| HSD ‏104 وDriveDeck-HSD ‏357، باسم `Ildar Sadykov` | `6D:0F:08:8D:1A:84:77:71:CF:3C:B3:EB:83:64:E7:21:13:CB:1F:5C:FB:36:E2:DC:E7:1C:26:16:97:BA:8D:D8` |
| HeadSwap Desktop ‏56 وDriveDeck المعدّل ‏334، باسم `Android Debug` | `17:AC:92:2E:CA:E5:9A:C8:87:6E:FB:C4:34:3C:2D:D3:83:D5:80:CC:E9:C8:62:63:3F:A3:35:29:8A:84:19:E0` |
| DriveDeck المستقل ‏399 ونسخة المؤلف HeadSwap ‏373 | `C8:A2:E9:BC:CF:59:7C:2F:B6:DC:66:BE:E2:93:FC:13:F2:FC:47:EC:77:BC:6B:2B:0D:52:C1:1F:51:19:2A:B8` |

[إصدار HSD والحزمة المرافقة][release] · [إصدار HeadSwap Desktop والحزمة المرافقة][old-release] · [إصدار DriveDeck المستقل][stock] · [قناة HeadSwap للمؤلف][dd373] · [بيانات التحقق المنشورة][validation]

| العينة | ملفات DEX العليا | مكتبة JNI داخل `lib/` |
| --- | ---: | --- |
| HSD ‏104 | 31 | `libhsd_surface.so` |
| HeadSwap Desktop ‏56 | 15 | لا توجد |
| DriveDeck ‏334 | 2 | لا توجد |
| DriveDeck-HSD ‏357 | 2 | `libdrivedeck_io.so` |
| DriveDeck ‏373 | 1 | `libdrivedeck_io.so` |
| DriveDeck ‏399 | 1 | `libdrivedeck_io.so` |

ظهرت المكتبتان لأربع معماريات `arm64-v8a` و`armeabi-v7a` و`x86` و`x86_64`. في ملفات ELF لـ arm64 ربط فحص `readelf` الواجهة الأصلية في HSD بـ `CodecImageInput.convert` لمسار تحويل صورة الترميز، وربط المكتبة في عينات DriveDeck ‏357 و373 و399 بـ `ProviderIo.Native.nonblocking`. ترد مقارنة بايتات مكتبات DriveDeck في القسم السابع ونتائج اختبار محوّل HSD في القسم الثامن.

## 3. مسار الإسقاط في HSD

```mermaid
flowchart LR
    subgraph Phone["هاتف Android"]
        Apps["تطبيقات الهاتف"]
        Children["شاشات فرعية للبلاطات"]
        Parent["سطح مكتب على شاشة افتراضية"]
        Desktop["DriveDeck أو Android Desktop أو Samsung DeX"]
        Gateway["بوابة HSD لتضمين الشاشات"]
        Session["خدمة الإسقاط"]
        Apps --> Children --> Desktop --> Parent
        Desktop <-->|Binder وملكية الأسطح| Gateway
        Gateway --> Children
        Parent -->|صورة مشفرة| Session
        Apps -.->|صوت قابل للالتقاط| Session
        Session -->|إدخال موجه| Parent
    end
    Session -->|فيديو وصوت حسب المسار| HU["وحدة السيارة"]
    HU -->|لمس ومفاتيح| Session
```

يمثّل فرع الشاشات الفرعية وضع تضمين التطبيقات، والمسار الصوتي المنقّط يعتمد على صلاحيات Android. Bluetooth الصوتي المباشر مسار مستقل. [معمارية HSD][arch] · [مصدر سطح المكتب][source] · [خدمة الشاشات][dex]

| الطبقة | نقطة الدخول أو العقد | المسؤولية |
| --- | --- | --- |
| واجهة الهاتف وUSB | `DexSetupActivity` و`UsbAttachActivity` | إعداد الملف واختيار الاتصال. عند توصيل USB يمكن بدء خدمة الإسقاط في الخلفية إذا كانت شروط الإعداد والتفعيل جاهزة. |
| مالك الجلسة | `AutoService` و`BridgeService` و`ProjectionRoute` | تحويل اختيار المستخدم إلى نقطة اتصال وإدارة التبديل وإغلاق الجلسة. يعالج `BridgeService` جانب CarLife، ويختار `AutoService` نقاط Android Auto وCarPlay. |
| سطح المكتب | `DesktopProjectionSource` و`DexUserService` | دورة حياة الشاشة الافتراضية والأسطح، فتح سطح المكتب، توجيه اللمس والمفاتيح والدوران. يكيّف مصدر العرض المشترك الفيديو والصوت للمسار. |
| الصوت | `DesktopAudioCapture` | يراجع الإذن وجاهزية جلسة الصوت ويجمع PCM أثناء جلسة مناسبة. |
| Android Auto | `AutoProjection` و`:aap-transport` و`:aap-transport:wire` | تفاوض جلسة الإسقاط وقنوات العرض والصوت والإدخال، مع تعريف رسائل Protobuf في وحدة `wire`. |
| Baidu CarLife | `CarLifeSession` وواجهات `CarTransport` | تشغيل القنوات والوسائط والتحكم. يمكن إرسال بيانات المسار والانعطاف إلى العدادات أو HUD المتوافقين وفق الاشتراك. |
| CarPlay | `CarPlayProjection` و`CarPlayAirSession` | تهيئة لاسلكية ثم جلسة AirPlay للفيديو والصوت والتحكم. |
| المكوّنات | `EmbeddedDisplayService` و`:desktop-panel-sdk` و`ComponentPackages` | البوابة الموقّعة للنسخة المرافقة، ووحدة SDK منفصلة للواجهات الخارجية، والتحقق من حزم المكوّنات. |

[Manifest الخاص بـ HSD][manifest] · [وحدات Gradle][settings] · [مالك الجلسة][bridge] · [مسار الاتصال][routes] · [التقاط الصوت][audio] · [وحدة الرسائل][wire]

### الاتصال وإدارة الجلسة

- **Android Auto** يضم USB بوضع Android accessory، والاتصال اللاسلكي بتهيئة Bluetooth ثم Wi-Fi، ومسارَي LAN حيث يمكن للهاتف أن يكون خادمًا أو عميلًا. تعالج `AutoProjection` تفاوض العرض وبدء الفيديو والتركيز. حالة العرض المستقر تعتمد أيضًا على تأكيد المستقبِل. تتحقق طبقة الهوية من صلاحية الاعتماد وتحتفظ بآخر اعتماد صالح عند تعثر التحديث. [المسارات][routes] · [AutoService][autoservice] · [AutoProjection][aa] · [ملاحظات الإصدار][notes]
- **Baidu CarLife** يدعم USB والشبكة اللاسلكية. تدير `CarLifeSession` الأوامر واشتراكات العدادات وتوقيت الفيديو. عند التزاحم تُعطى أولوية للصوت والأوامر على فيديو ينتظر الإرسال، على حدود الرسائل، بما يبقي الكاتب متاحًا للقنوات الأخرى. [جلسة CarLife][cl] · [ترتيب الحزم][clqueue]
- **CarPlay** يستخدم Bluetooth/iAP2 للتهيئة ثم Wi-Fi للإسقاط. تفصل طبقة AirPlay بين رسائل التحكم والأحداث وتربط ردود التحكم بطلباتها. يمر اللمس عبر مسار التحكم إلى مصدر سطح المكتب. [جلسة CarPlay][cp] · [جلسة AirPlay][air] · [ملاحظات الإصدار][notes]

### الإحداثيات والأداء والصوت

- تفصل `AaVideoLayout` بين أبعاد الترميز والمنطقة المرئية والمنطقة الآمنة للواجهة. تحول اللمس من نظام إحداثيات وحدة السيارة إلى إحداثيات سطح المكتب بعد الهوامش. في البلاطات يضاف تحويل من مساحة العرض في المشغّل إلى مساحة المخزن المؤقت المتفق عليها مع المضيف. [هندسة عرض Android Auto][aalayout] · [تكييف هندسة البلاطات][patch]
- طابور فيديو Android Auto يحتفظ بحد أقصى ثمانية إطارات منتظرة ويطبق حد عمر 100 مللي ثانية. عند انتهاء الصلاحية أو الازدحام يتخلص من سلسلة الإطارات المترابطة ويطلب إطارًا مفتاحيًا لاستئناف فك الترميز. الزمن المحسوب يخص طابور الانتظار المحلي. [PendingVideoFrames][queue]
- إعداد الإطارات يتيح Auto و15 و30 و60 وفق قدرة المستقبِل والجهاز. يمكن تعديل مستويَي الموسيقى والملاحة في الصوت المار عبر HSD. فصل تركيز العرض عن استمرار الصوت يعالج الانتقال إلى كاميرا السيارة، وتعيد جلسة CarLife فتح مسار الوسائط بعد المكالمة. Bluetooth الصوتي المباشر يخضع لإعدادات الصوت خارج HSD. [ملاحظات الإصدار][notes] · [التقاط الصوت][audio] · [جلسة CarLife][cl]

## 4. DriveDeck المستقل

بدأ الفحص من Manifest ثم ربط نقاط الدخول بمراجع Android داخل DEX. تحتوي العينة 399 على أسماء أصناف واضحة إلى جانب أصناف قصيرة الأسماء، لذا تُستخدم أسماء المكوّنات التي يكشفها النظام والواجهات التي تستدعيها الشيفرة لإسناد الوظائف. [العينة 399][stock]

| المجال | ما يظهر في APK | دلالة الدليل |
| --- | --- | --- |
| بدء التشغيل | `DriveDeckApplication` و`MainActivity`، مع فئات `HOME` و`LAUNCHER`، وأنشطة المساعدة والصوت و`VIEW` | واجهة مشغّل يمكن للنظام فتحها، مع نقاط دخول إضافية. |
| عرض البلاطات والتطبيقات | مراجع `VirtualDisplay` و`TextureView` و`AppWidgetHost`، وأسماء مثل `TopwayNativeWindow` و`TopwayTaskKeeper` | البنية تتضمن عرضًا داخل البلاطات، واستضافة عناصر واجهة Android، ومسارات تكامل لأجهزة معينة. |
| الموسيقى | `NotificationBridgeService` بإذن ربط مستمع الإشعارات، و`StockMusicService` و`TechBtMusicService`، ومراجع `MediaController` | يوجد وصول إلى جلسات الوسائط ومسارات تكامل خاصة بمصادر موسيقى. منح الوصول الفعلي يخضع لإعدادات الجهاز. |
| لوحة المفاتيح والإدخال | `DriveDeckKeyboard` بإذن `BIND_INPUT_METHOD` و`LauncherAccessibilityService` بإذن `BIND_ACCESSIBILITY_SERVICE` | نقطتا ربط منفصلتان لخدمتي Android. حالة التفعيل والصلاحيات تتحدد في النظام. |
| الإعدادات والتشغيل التلقائي | `assets/settings_schema.json` و`assets/ui_language_packs.json` و`assets/drivedeck-apps.json`، ومستقبِلات تشغيل لمكوّنات إمكانية الوصول والصوت ونقطة الاتصال | موارد مضمّنة لتعريف الإعدادات واللغات وكتالوج التطبيقات، مع نقاط دخول عند إقلاع النظام. |
| التحديث والتشخيص | `UpdateInstallReceiver` و`DiagnosticUploadJob`، ومزوّدا تصدير التخطيط والتشخيص غير المصدّرين، ومراجع `Signature` و`MessageDigest` و`PackageInstaller` | الحزمة تضم مسارات للتحديث والتشخيص. لا تثبت هذه المراجع وحدها شروط كل فرع وقت التشغيل. |

يعلن Manifest المستقل أذونات نظام مثل `INJECT_EVENTS` و`ADD_TRUSTED_DISPLAY` و`MANAGE_ACTIVITY_TASKS`. وجود طلب إذن في Manifest يثبت التصريح به فقط. مصدر التحديث المستقر المنشور يعلن الإصدار 399 بالحجم والبصمة المطابقين للملف المفحوص. يحتوي بيان القناة على حقول الإصدار والرابط والحجم والبصمة والتوقيع. فُحص تطابق الحجم والبصمة، وتحقق توقيع APK مستقلًا عبر `apksig`. توقيع JSON نفسه خارج نتائج التحقق المحلي. [مرآة التحديثات][mirror] · [ملفات القنوات][channels]

## 5. ما الذي يضيفه تكييف DriveDeck لـ HSD؟

### البناء والاختلافات التي تظهر في الحزمة

تعتمد عملية بناء 357 على نسخة المؤلف المخصصة أصلًا لـ HeadSwap ‏0.7.0 (348). تسجل `profiles.py` لها البصمة المتوقعة `03942533e47b3698deeee84f50359681f5bb7c53c27a4bd9ca3db081d66a3e5f`. يحدد البناء رقعة اعتماده حسب بصمة ملف الإدخال، ويستخدم عارض نسخة المؤلف في مسار 348 ويضيف مساعدين وسياسة هندسة مشتركة. ثم يعيد بناء الحزمة ويحاذيها ويتحقق من بياناتها وتوقيعها. ملفات التكييف التاريخية تستهدف أيضًا 300 و331، ولكل ملف إدخال محدد بالهاش ورقعة خاصة. الفحص الحالي قرأ مسار البناء ولم يُنشئ نسخة APK جديدة. [برنامج البناء][build] · [بروفايلات البناء][profiles] · [رقعة 348→357][patch]

في 357، يتفرع `HsdActivity` من `MainActivity` ويعمل في عملية `:hsd`، ويربطه Manifest بإذن `com.hsd.universal.permission.EMBED_DISPLAY`. يتيح عزل العملية للنسخة المرافقة الاحتفاظ باتصال Binder مستقل عندما يفتح HSD وHeadSwap Desktop سطحَي مكتب منفصلين. تُحسم هوية المضيف باستخدام الشاشة الحالية ومعلومات الإطلاق، ثم يُفحص تطابق التوقيع قبل استخدام المكوّن المقابل. بقيت خدمة مستمع الإشعارات، وتختفي فئة `HOME` وخدمتا لوحة مفاتيح DriveDeck وإمكانية الوصول من Manifest للعينة المرافقة. هذه مقارنة بين 399 و357 عبر قناتين وإصدارين. تُنسب التغييرات إلى الرقعة فقط حيث تظهر فيها صراحةً. [مطابقة المضيف][host] · [ضوابط فتح النشاط][displayonly] · [رقعة 348→357][patch]

### عقد Binder بين النسخة المرافقة والمضيف

واجهة `IEmbeddedDisplayGateway` في HSD تعلن الإصدار 1. الخدمة `.embed.EmbeddedDisplayService` مصدّرة بإذن مستوى `signature` وتتحقق من حزمة وUID المتصل. السجل يقيّد كل مقبض بمالك الجلسة والشاشة الأم الحالية. يحدد `EmbeddedGatewayPolicy` سعة مقبضين للبلاطات، وتحسب السعة الحجوزات قيد الإنشاء أو التحرير حتى تأكيد الإغلاق. [عقد AIDL][aidl] · [الخدمة][gateway] · [سياسة البوابة][policy] · [سجل الجلسات][registry]

| المجموعة | العمليات | وظيفة التكامل |
| --- | --- | --- |
| الاستعلام عن التوافق | `version` و`capabilities` | اختيار الوظائف بحسب الإصدار والقدرات التي يعلنها المضيف. |
| إدارة الشاشة الفرعية | `create` و`resize` و`release` و`producerLifetime` | تمرير سطح العرض ورمز المالك والهندسة، ثم إغلاق الشاشة الفرعية بعد تحرير المنتج للسطح أو ثبوت انتهاء عمليته. |
| التطبيق والإدخال | `launch` و`touch` و`touchPoints` و`back` | فتح التطبيق المستهدف وإرجاع الإدخال إلى الشاشة الفرعية المحددة. يدعم عقد اللمس المتعدد حتى نقطتين. |
| العودة والهندسة | `taskState` و`desktopRenderConfig` و`appRenderConfig` | معرفة حالة مهمة تطبيق، واستلام DPI وسياسة التصحيح المناسبة للمضيف والحزمة. |
| الإشعارات | `notificationStatus` و`showNotifications` و`openNotification` | عمليات مشروطة بدعم المضيف. الميزة معطلة في بناء HSD المفحوص رغم وجودها في واجهة AIDL. |

[عقد AIDL][aidl] · [مفتاح ميزة إشعارات وحدة السيارة][notify]

### دورة حياة البلاطة والعودة من ملء الشاشة

1. يعمل المشغّل على الشاشة الثانوية للمضيف. يمرر سطحًا ورمز ملكية إلى بوابة HSD. ينشئ المضيف شاشة فرعية تابعة للجلسة ويربطها بالسطح الذي تظهر صورته في البلاطة.
2. تتفق الجهتان على هندسة العرض والمنطق الخاص باللمس. تدعم السياسة المشتركة حدودًا حتى ‎3840×2160‎ أو ‎2160×3840‎ بحسب الاتجاه. تصحيح DPI يطبق على التطبيقات المحددة ويحدّه سقف الأبعاد وميزانية البكسلات، وهي منفصلة عن دقة فيديو الإسقاط.
3. لملء الشاشة يفتح المضيف `DriveDeckFullscreenActivity` على الشاشة المسقَطة. عند الرجوع، ينتظر التكييف إقرار الهندسة ثم يستعلم عن حالة المهمة في البلاطة. القيمة `0` تعني أنها غائبة وتسمح بإعادة فتحها. القيمة `-1` تعني حالة مجهولة، و`1` و`2` تعنيان وجود مهمة. إبقاء المهمة يحافظ على صفحات التطبيق المفتوحة.
4. عند انقطاع الجلسة أو موت المالك يُغلق الحجز المرتبط بها. يتيح عقد التحرير للمستهلك معرفة متى توقف المنتج عن استخدام السطح قبل التخلص منه. [السجل][registry] · [سياسة هندسة العرض][geometry] · [نشاط ملء الشاشة][fullscreen] · [استعادة المهام][restore] · [رقعة النسخة 357][patch]

### مسارا تحديث منفصلان

التحديث المستقل يأتي من قناة DriveDeck الخاصة بالمؤلف. يجلب HSD النسخة المرافقة المتوافقة من كتالوج المكوّنات. يعتمد الاختيار على رقم البناء وحجم الملف وبصمته ومصدره، ويتحقق المثبّت من هوية الحزمة والناشر. يقارن HSD توقيع DriveDeck المرافق بتوقيعه قبل الاعتماد عليه. تضبط رقعة 357 واجهة التحديث لتوجّه المستخدم إلى «المكوّنات» في HSD. [قنوات DriveDeck][channels] · [كتالوج HSD][catalog] · [التحقق من حزم المكوّنات][packages] · [رقعة التكييف][patch]

## 6. المود الأقدم في HeadSwap Desktop

### خط الإصدارات ومصدر كل تعديل

| مسار البناء في المصدر | الإدخال | المخرج | شكل التكامل |
| --- | --- | --- | --- |
| HeadSwap Desktop، المحوّل القديم | DriveDeck ‏0.6.8 (300) | ‎0.6.8 (305) | رقعة `patch.py` ومساعد Java خاص برموز هذه الحزمة. |
| HeadSwap Desktop ‏0.6.13 | DriveDeck ‏0.6.9 (331) | ‎0.6.9 (334) | `patch_069.py` و`app_update_patch_069.py` مع عميل Binder مضاف. فُحص ملف 334 المنشور محليًا. |
| بروفايل تاريخي في شجرة HSD ‏0.8.2 | DriveDeck ‏0.6.9 (331) | ‎0.6.9 (338) | مسار في بروفايلات HSD لنفس إدخال 331. يختلف رقم المخرج عن 334. |
| HSD ‏0.8.2 | إصدار المؤلف HeadSwap ‏0.7.0 (348) | DriveDeck-HSD ‏0.7.0 (357) | `patch_070.py` يكيّف عارض المؤلف. فُحص ملف 357 المنشور محليًا. |

[بروفايلات HeadSwap Desktop][old-profiles] · [دليل مود 334][old-adapt] · [بروفايلات HSD][profiles]

### مضمون المود من الشيفرة وملف الإصدار

1. **تثبيت الإدخال ومعالجة الرموز.** يطابق الملف `profiles.py` نسخة 331 مع SHA-256 ‏`e32ac90ed66d7d325653ed475cd3623d41d7737aeb321813991aedab7b06a003`. يحدد عارض النسخة 331 بالاسم `c.g8`، بينما يستخدم 300 الاسم `c.Y7`. يتحقق `generate_symbols` من تصريحات الحقول والدوال وأنواعها داخل Smali قبل إنتاج `CompanionSymbols` الذي يستخدمه المساعد. لهذا ترتبط خريطة الرموز بإصدار دخل معين. أعاد رابط APK الأصلي 331 رمز 404 أثناء التحقق. مصدر الرقعة وحزمة 334 كلاهما متاحان. [البروفايلات][old-profiles] · [مرجع إصدار 331][dd331] · [إصدار 334][old-release]
2. **حصر التشغيل في الشاشة الخارجية.** يغيّر المود الحزمة من `ru.drivedeck.launcher` إلى `ru.drivedeck.headswap` ويحتفظ بمدخل `ru.drivedeck.launcher.MainActivity`. تنقل الرقعة فتح الأنشطة إلى مساعد يتحقق من العرض المضيف، وتعيد توجيه العارض إلى `TextureView` وبوابة المضيف. تُزال منها مطالبة اختيار HOME وخدمات التشغيل العام التي لا تلزم هذا الوضع. يؤكد Manifest لـ 334 غياب `HOME`، كما يظهر عميل `EmbeddedDisplayClient` في DEX الإضافي. [رقعة 331→334][old-patch] · [عميل 334][old-client] · [أرشيف الرقع المنشور][old-patchzip]
3. **فصل تحديث التطبيق عن التكييف.** يعزل المود تحقق التحديث وتنزيل APK المستقل في حين يحافظ على البيانات المساندة مثل الطقس. يعرض HeadSwap التحديث المتوافق من قسم المكوّنات ويشترط صلاحية الإصدار وتطابق توقيعه. الحزمة 334 وHeadSwap Desktop 56 موقعان بالشهادة نفسها. اختلفت هذه الشهادة عن شهادة HSD 104 ورفيقه 357. الحزم 334 و357 و373 تستخدم اسم الحزمة ذاته بتواقيع مختلفة، لذا لا يمكن الاستدلال على صلاحية الترقية برقم الإصدار وحده. [رقعة تحديث 334][old-update] · [بناء HeadSwap Desktop][old-build] · [كتالوج HSD][catalog]
4. **صلة الرقع المنشورة بالشيفرة.** يحتوي `DriveDeck-0.6.9-source-patches.zip` على بروفايلات الإصدارات وعميل Binder والرقع ومساعدات التضمين واختبارات الوحدة. حسب الفحص المحلي بلغ حجمه 81,621 بايت وطابقت بصمته `a98e10050f0b7e1ac6fde6168ac55c27f58422e28fe859c7c61f5bef5f9952f4` الأصل المنشور. يتضمن إصدار 0.6.13 كذلك رقعة ثنائية منفصلة تعتمد 331 لإنتاج 334، بحسب دليل الناشر. [أرشيف المصدر][old-patchzip] · [إصدار 0.6.13][old-release] · [دليل المود][old-adapt]

### ما ورثه HSD وما تغيّر

| المحور | HeadSwap Desktop ‏56 وDriveDeck ‏334 | HSD ‏104 وDriveDeck ‏357 |
| --- | --- | --- |
| النقل | مسار إسقاط Baidu CarLife عبر USB والاتصال اللاسلكي في الإصدار الموثق. | إضافة مسارات Android Auto وCarPlay، مع استمرار CarLife. |
| دور المضيف | `com.headswap.desk`، من API 33، ويملك شاشة الإسقاط والتحكم والإدخال. | `com.hsd.universal`، من API 29، مع بقاء ملكية العرض والمدخلات للمضيف. |
| موضع تنفيذ التضمين | عميل Java مضاف للنسخة المعدلة. يعتمد على خريطة رموز العارض من 331. | يستخدم 357 العارض المضمّن في إصدار المؤلف 348. تضيف الرقعة إدارة المضيف الفعلي ونشاط `HsdActivity` في عملية `:hsd`. |
| بوابة الشاشات | `com.headswap.desk.permission.EMBED_DISPLAY` وإذن `signature`، مع فحص UID والتوقيع عند الخدمات. | `com.hsd.universal.permission.EMBED_DISPLAY` للمضيف الجديد. الإصدار الرقمي للبوابة بقي 1، والرقعة تميّز المضيف الذي يملك الشاشة. |
| تكامل سطح مكتب مستقل | Profile API v1 يتيح لمكوّن مثل CarBridge توقيعه المستقل واستخدام محرك Android Desktop. | وحدة `:desktop-panel-sdk` تستمر بجانب بوابة DriveDeck الخاصة. |

أظهرت مقارنة تعاريف AIDL تطابق أسماء وتواقيع وأرقام المعاملات الست عشرة من 0 إلى 15. غيّر HSD namespace الواجهة في المصدر إلى `com.hsd.universal.embed` وصرّح بـ `@Descriptor` يُبقي المعرّف التسلسلي `com.headswap.desk.embed.IEmbeddedDisplayGateway`. يفسر ذلك استمرارية عقد Binder. صلاحية الاتصال تتحدد أيضًا بإذن المضيف وبمطابقة الحزمة والتوقيع وملكية الشاشة. Profile API v1 عقد آخر يستعمل عميل جلسة مرتبطًا بالمكوّن المختار، مع توقيع المكوّن الخاص به. [AIDL القديم][old-aidl] · [AIDL في HSD][aidl] · [بوابة HeadSwap Desktop][old-gateway] · [بوابة HSD][gateway] · [SDK القديم][old-sdk]

تُظهر عينة المؤلف اللاحقة 373 الفرق بين قناة HeadSwap ونسخة HSD الموقّعة. تحمل 373 حزمة `ru.drivedeck.headswap`، ويتضمن Manifest نشاط `MainActivity` وإذن `com.headswap.desk.permission.EMBED_DISPLAY`. لم يظهر فيها `HOME` ولا نشاط `HsdActivity` الخاص بعينة 357. ظهرت لها شهادة قناة DriveDeck المستقلة 399 نفسها. لذا يمكن استعمال 373 مرجعًا للمقارنة بين القنوات، بينما يثبت مصدر ملفات البناء أن 348 هو الإدخال المحدد لـ 357. [إصدار المؤلف 373][dd373] · [رقعة 348→357][patch]

## 7. تحليل أعمق للتنفيذ والبيانات

### دورة العرض والصوت في HSD

| المرحلة | ما ينفّذه المصدر | ما يؤثر في النتيجة |
| --- | --- | --- |
| إعداد المسار | يقرأ `ProjectionRoute` اختيار الاتصال، ويقرأ `DexPrefs` اختيار سطح المكتب وسياسة الصوت والشاشة. يتحقق `DesktopAccess` من جاهزية مسار التفعيل المحدّد. | اختيار بروتوكول الاتصال مستقل عن اختيار Android Desktop أو DriveDeck أو Samsung DeX. |
| إنشاء العرض | يبدأ مصدر سطح المكتب بمقاس يختاره المسار ويُسند له سطح إخراج. يحدد `DesktopModePolicy` خصائص العرض بحسب نسخة Android وقدرات النظام. | على API 29–32 يظل سلوك الأنشطة تحت القفل الآمن تابعًا لـ Android. سياسة التركيز المستقل للشاشات تبدأ من API 34. |
| تشغيل البلاطة | يربط المضيف السطح بمعرّف شاشة فرعية وبحجز للجلسة، ويتحقق من الهندسة قبل الإنشاء أو التحجيم. يسمح بحد أدنى 128 بكسل للضلع، وبكثافة 96–1280 DPI. للبلاطتين ميزانية مشتركة 10,368,000 بكسل، ولملء الشاشة حجز مستقل. | رفض الحجم أو غياب إقرار التحجيم يوقف اعتماد الهندسة الجديدة. عند قبولها تُطبّق على الرسم وعلى إحداثيات اللمس. |
| تهيئة الفيديو | يمر المسار الاعتيادي عبر سطح الترميز. يُستخدم `CodecImageInput` كمسار بديل عند تزويد المشفّر بهندسة مخزن لا توافق ما أعلنه لمدخل السطح. | يقرأ المسار البديل RGBA من OpenGL ويكتب YUV إلى `MediaCodec`. عند انشغال المشفّر يتخطى إطارًا قبل الترميز. |
| التزامن في CarLife | يحتسب `DesktopAvTimeline` توقيت الالتقاط على ساعة رتيبة واحدة، ويتعلّم زمن عبور إطار كامل. عند فتح كاميرا السيارة يعيد حالة فك الفيديو ويحافظ على الخط الزمني لعيّنات الصوت. | يفصل القياس بين التأخير المقصود لمزامنة الوسائط والازدحام الفعلي. في النقل أحادي القناة يكمل الكاتب الرسالة الحالية ثم يعطي الصوت والتحكم أولوية. |
| تبديل الجلسة | يميز `BridgeHost` حجز الجلسة الحالية من إعادة التوصيل. قد يبقى سطح المكتب فترة سماح قابلة لإعادة الاستخدام في مسار CarLife عند الانقطاع. | تعتمد إعادة الاستخدام على بقاء المصدر صالحًا والسياسات المرتبطة بالجلسة. عند إغلاق المالك أو الشاشة تُرفض العمليات القديمة ويُحرّر السطح. |

[اختيار سطح المكتب][desktop-mode] · [الجاهزية للتشغيل][desktop-access] · [التفضيلات][dex-prefs] · [قيود الشاشات الفرعية][child-policy] · [إدخال الصور إلى المشفّر][codec-kt] · [الخط الزمني في CarLife][av-timeline] · [نقل CarLife أحادي التدفق][stream-transport] · [دورة حياة BridgeHost][bridge-host]

يعلن DriveDeck-HSD ‏357 الميزة `com.hsd.projection.NATIVE_TILE_GEOMETRY=true` في Manifest. تقبل سياسة HSD هذه العلامة، وتتعامل كذلك مع الأرقام التاريخية 336–338 التي سبقت العلامة. غابت هذه العلامة عن 334 و373 و399. هذا يفسر لماذا يعتمد اكتشاف هندسة البلاطة الكبيرة على قدرة معلنة أو على مجموعة إصدارات بعينها. [سياسة الاكتشاف][desktop-mode] · [رقعة 357][patch]

### حدود المكتبات الأصلية

**HSD.** يبني CMake المكتبة `libhsd_surface.so` من `codec_yuv.c`. يقرأ المحوّل RGBA بترتيب صفوف OpenGL من أسفل إلى أعلى، ويكتب YUV ‎4:2:0‎ بترتيب أعلى إلى أسفل وبنطاق BT.601 المحدود. تُحسب عيّنتا U وV من متوسط الكتلة ‎2×2‎ مع معالجة الحواف الفردية. يستخدم المصدر مخازن مباشرة ويحترم المسافة بين الصفوف والبكسلات لكل مستوى. ظهر حد محاذاة ELF البالغ 16 KiB في ترويسات تحميل عينة arm64-v8a، ويوافق إعداد CMake. [مصدر التحويل][codec-c] · [CMake][codec-cmake] · [مدخل MediaCodec][codec-kt]

**DriveDeck.** قورنت ملفات `libdrivedeck_io.so` من 357 و373 و399 بايتًا ببايت لكل معمارية. كل الفروق محصورة في قسم معرّف البناء `.note.gnu.build-id`. قسم الشيفرة نفسه `.text` والبيانات الأخرى متطابقة في العينات الثلاث لكل معمارية. في تعليمات x86-64 يقرأ `ProviderIo.Native.nonblocking` الأعلام الحالية للواصف عبر `fcntl` ويضيف `O_NONBLOCK` عند الحاجة. إذا فشلت قراءة الأعلام أو كتابتها يعيد رمز الخطأ. هذا الجزء الأصلي يتعلق بسلوك الإدخال/الإخراج للواصف. لم تظهر المكتبة في 334. [حزمة 357][release] · [حزمة 373][dd373] · [حزمة 399][stock] · [حزمة 334][old-release]

| معمارية `libdrivedeck_io.so` | حجم الملف بالبايت | حجم `.text` | SHA-256 لقسم `.text` المشترك بين 357 و373 و399 |
| --- | ---: | ---: | --- |
| `arm64-v8a` | 4,184 | 216 | `2eddce97f6d7aff74a88d6e51f9599e6f6014bd1c1ff61653fa53d1f160c60c0` |
| `armeabi-v7a` | 2,888 | 148 | `12490fc018510a961a3e0a38106b83b9a27d0e302444a0b8ab0dda733e0e61f7` |
| `x86` | 3,268 | 328 | `239332880ac3d234e70534e17fe925b73de97b4030a173f47729bb321bf8c4f1` |
| `x86_64` | 4,184 | 222 | `3287a2c0e13795d65bee17e031792ea8acf5aaa66dc541f6ca1fe3b6db00de57` |

### بيانات الإعدادات والتوافق بين الإصدارات

في HSD يُحفظ اختيار النقل في تفضيلات `projection-route`، وتُحفظ خيارات سطح المكتب في `hsd_dex`. يفحص `DexPrefs` وجود بيانات قبل تعيين ملف سطح المكتب الأول، ويحافظ على خيارات المستخدم السابقة. في DriveDeck المستقل يقرأ مسار استيراد الإعدادات `settings_schema.json` ويستخدم مفاتيح `exact` والبادئات `prefix` لتمييز الأسماء والأنواع. هذه قوائم تعريف مضمنة. يمكن أن تحمل بيانات المستخدم الفعلية قيمًا وتخطيطات مختلفة. [اختيار النقل][routes] · [تفضيلات HSD][dex-prefs] · [توجيه DriveDeck إلى الشاشة المضيفة][displayonly] · [العينة 399][stock]

| الحزمة | مفاتيح `drive_deck.exact` | بادئات `drive_deck.prefix` | سجلات اللغات في APK | كتالوج `drivedeck-apps.json` |
| --- | ---: | ---: | ---: | --- |
| 334 | 131 | 14 | 6 | غائب |
| 357 | 142 | 14 | 6 | غائب |
| 373 | 141 | 14 | 7 | غائب |
| 399 | 156 | 14 | 7 | موجود |

تحتوي العينات الأربع على النطاقين `drivedeck_obd` و`yandex_weather`، بواقع 52 مفتاحًا و9 بادئات للأول ومفتاح واحد للثاني. في الانتقال من 334 إلى 357 بقيت أنواع المفاتيح المشتركة كما هي داخل هذا المخطط وظهرت 11 إضافة في `drive_deck.exact`. تضيف 357 المفاتيح المنطقية `hsd_fullscreen_menu` لقائمة التطبيقات و`hsd_join_panes` لوصل البلاطات، وتسجّل مفاتيح أزرار الرجوع وHome في المخطط. تظهر هذه المفاتيح الأربعة في 357 بينما تغيب عن 373، وتشرح شيفرة التكييف وظيفتها. يتضمّن ملف اللغات حجم كل حزمة لغة وبصمتها ورابطها. وجود لغة في القائمة يدل على تعريفها في مورد APK. [رقعة تكامل 357][patch] · [مود 334][old-adapt] · [إصدارات 373][dd373] · [إصدار 399][stock]

## 8. حالة الاختبارات وحدود التغطية

| التحقق | الحالة |
| --- | --- |
| تطابق SHA-256 وأحجام العينات وسلامة ZIP | تحقق محلي لحزم APK الست. |
| التوقيع المشفّر لـ APK ومطابقة شهادة HSD والنسخة المرافقة | تحقق محلي عبر Android `apksig`، مع مطابقة شهادات الأزواج الموثقة. |
| حزم Android وبيانات SDK ونقاط الدخول والمكتبات | تحقق محلي من APK المفككة باستخدام Apktool 3.0.3. |
| اختبارات Java للدمج | نجحت ثماني مجموعات من شجرة HSD وسبع من أرشيف رقع 334 على OpenJDK 21. شملت هندسة الرسم، إقرار التحجيم والتحرير، إعادة المحاولة، تسليم السطح، ترتيب اللمس عبر الازدحام، واستعادة المهمة في HSD. |
| اختبارات Python للرقع التاريخية | نجح 12 اختبارًا في كل من شجرة HSD وأرشيف 334. تستخدم عينات Smali صغيرة لفحص فصل التحديث عن المهام المشتركة مثل الطقس ورفض المقاطع التي لا تطابق التوقعات. |
| محوّل الألوان من مصدر HSD | جُمِع `codec_yuv.c` كواجهة JNI لـ Linux x86-64. نجحت ثلاث مجموعات من حالات الفحص بمخازن اصطناعية تغطي إطار ‎3×3‎ واتجاه الصفوف، وإطار ‎2×2‎ لاختبار متوسط الصفاء اللوني، والمخازن القصيرة أو غير المباشرة وتداخل الصفوف. المقارنة شملت كل بايت ومواضع الحشو. [مصدر المحوّل][codec-c] |
| مود 331 إلى 334 | مقارنة مصدر المود مع الحزمة المنشورة 334 وملف الرقع. لم يتوفر APK ‏331 من رابط المؤلف المرجعي. |
| تكييف 348 إلى 357 | تحليل ساكن لرقعة البناء وعقد التكامل والحزمة الناتجة. رابط الأصل 348 غير متاح أثناء الفحص. |
| اختبارات الإصدار 0.8.2 | يذكر الناشر نجاح 1,580 اختبار وحدة و13 سيناريو للحزم الموقّعة على Android 16 و17. يسجل lint صفر أخطاء و156 تحذيرًا. |
| HeadSwap Desktop ‏0.6.13 | يذكر الناشر نجاح خمسة سيناريوهات على كل من محاكيات Android 13–17، ونجاح 1,388 اختبار وحدة مع 27 اختبارًا متخطى، وسبعة اختبارات SDK. [سجل التحقق][old-tests] |
| Android 10–17 | سجل الناشر لـ RC8 يذكر 71 نجاحًا وحالتَي فشل للصورة على Android 10. لم تُحسب اختبارات الصوت الأصلي غير المتاحة على Android 10–12 ضمن النجاحات. |
| جهاز سيارة فعلي، التقاط جلسات، واختبار وقت التشغيل محليًا | لم تُنفّذ ضمن هذا الفحص. لم تتوفر في بيئة الفحص أداة ADB أو محاكي Android أو جهاز سيارة. نتائج Linux تخص المنطق ومحوّل الألوان فقط. |

يوضح ناشر HSD أيضًا أن سلوك التطبيقات أثناء قفل الهاتف على Android 10–12 يعتمد على النظام والتطبيق، وأن Android 17 قد يحتفظ بتفعيل قائم عبر إعادة اتصالات مع تعطيل التصحيح. إعادة تشغيل الهاتف أو إنهاء العملية قد يتطلب تفعيلًا جديدًا. حالة Android 10 المعروفة تشمل فساد الصورة على المحاكي الذي اختبره الناشر. [نتائج تحقق الإصدار][validation] · [حدود إصدار HSD][notes]

### إعادة التحقق من نتائج الملف

يمكن إعادة فحص أي عينة عامة بحساب `sha256sum` للملف ومقارنته بالجدول، ثم تشغيل `apksigner verify --verbose --print-certs`. لاستخراج Manifest وبيانات `minSdk` و`targetSdk` واختلافات المكوّنات، تُفك الحزمة باستخدام Apktool 3.0.3 ويُقرأ `AndroidManifest.xml` و`apktool.yml`. ولتتبع تكامل المضيف يبدأ الفحص من AIDL ثم `EmbeddedDisplayService` ثم `EmbeddedSessionRegistry`، ومعها رقعة `patch_070.py` في الالتزام المثبّت. لإعادة التحقق من تطابق JNI في DriveDeck، استخرج ملفات `libdrivedeck_io.so` من الحزم الثلاث، وقارن بايتات الملف بواسطة `cmp`، ثم حدّد موضع الفروق وأقسام ELF بواسطة `readelf -WS`. [إصدار HSD][release] · [إصدار DriveDeck المستقل][stock] · [عقد AIDL][aidl] · [رقعة التكييف][patch]

## 9. مصادر المشروع وحقوقه

تطبيق الهاتف HSD موثق في شجرة HSD المستقلة. مصدر المود الأقدم موجود في مجلد `tools/drivedeck-companion` في HeadSwap Desktop. يحمل HSD ومصدر HeadSwap Desktop رخصة GPL-3.0. تعود حقوق تطبيق DriveDeck الأصلي وأصوله إلى RotkivKiv. ترتبط تفاصيل النتائج بإصداراتها وملفات مصدرها المنشورة. [حقوق ومساهمات HSD][credits] · [رخصة HSD][license] · [مصدر مود HeadSwap Desktop][old-source] · [بناء HeadSwap Desktop][old-build]

[hsd]: https://github.com/hp8crn9vmd-code/HSD/tree/1cc8cd3a60d415c1d776e8139f8933090e508cfb
[arch]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/docs/architecture.md
[adapt]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/README.md
[release]: https://github.com/SadykovIV/HSD/releases/tag/v0.8.2
[stock]: https://github.com/RotkivKiv/DriveDeck-Updates/releases/tag/stable-code399
[dd348]: https://github.com/RotkivKiv/DriveDeck-Updates/releases/tag/headswap-code348
[mirror]: https://github.com/RotkivKiv/DriveDeck-Updates/blob/f2c219afb222374f35dfd31175c8950fe5be6a16/README.md
[channels]: https://github.com/RotkivKiv/DriveDeck-Updates/releases/tag/channels
[validation]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/docs/releases/0.8.2-validation.json
[notes]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/docs/releases/0.8.2.md#english
[settings]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/settings.gradle.kts
[wire]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/aap-transport/wire/build.gradle.kts
[manifest]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/AndroidManifest.xml
[bridge]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/BridgeService.kt
[autoservice]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/AutoService.kt
[routes]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/ProjectionRoute.kt
[source]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/DesktopProjectionSource.kt
[dex]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/dex/DexUserService.kt
[audio]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/dex/DesktopAudioCapture.kt
[aa]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/AutoProjection.kt
[aalayout]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/AaVideoLayout.kt
[cl]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/CarLifeSession.kt
[clqueue]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/link/AudioQueueAdmission.kt
[cp]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/CarPlayProjection.kt
[air]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/carplay/CarPlayAirSession.kt
[queue]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/aap-transport/src/main/java/net/prototux/aare/aap/channels/PendingVideoFrames.kt
[build]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/build.py
[profiles]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/profiles.py
[patch]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/patch_070.py
[host]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/HSDHost.java
[displayonly]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/DisplayOnlyLaunch.java
[aidl]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/aidl/com/hsd/universal/embed/IEmbeddedDisplayGateway.aidl
[gateway]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/embed/EmbeddedDisplayService.kt
[policy]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/embed/EmbeddedGatewayPolicy.kt
[registry]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/embed/EmbeddedSessionRegistry.kt
[geometry]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/shared/com/hsd/universal/shared/DesktopRenderPolicy.java
[notify]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/notify/HuNotificationFeature.kt
[fullscreen]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/desktop/DriveDeckFullscreenActivity.kt
[restore]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/tools/drivedeck-companion/shared/com/hsd/universal/shared/EmbeddedTaskRestore.java
[catalog]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/update/ComponentCatalog.kt
[packages]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/update/ComponentPackages.kt
[credits]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/CREDITS.md
[license]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/LICENSE

[old-source]: https://github.com/SadykovIV/headswap_desk/tree/a421819dcbebd4992057820b1b8dc17f54d1ff8e
[old-release]: https://github.com/SadykovIV/headswap_desk/releases/tag/v0.6.13
[dd331]: https://github.com/RotkivKiv/DriveDeck-Updates/releases/tag/stable-code331
[dd373]: https://github.com/RotkivKiv/DriveDeck-Updates/releases/tag/headswap-code373
[old-patchzip]: https://github.com/SadykovIV/headswap_desk/releases/download/v0.6.13/DriveDeck-0.6.9-source-patches.zip
[old-profiles]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/tools/drivedeck-companion/profiles.py
[old-adapt]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/tools/drivedeck-companion/README.md
[old-patch]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/tools/drivedeck-companion/patch_069.py
[old-update]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/tools/drivedeck-companion/app_update_patch_069.py
[old-client]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/tools/drivedeck-companion/EmbeddedDisplayClient.java
[old-build]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/BUILDING.md
[old-aidl]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/tools/drivedeck-companion/aidl/com/headswap/desk/embed/IEmbeddedDisplayGateway.aidl
[old-gateway]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/android/app/src/main/java/com/headswap/desk/embed/EmbeddedDisplayService.kt
[old-sdk]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/sdk/desktop-panel-v1/README.md
[old-tests]: https://github.com/SadykovIV/headswap_desk/blob/a421819dcbebd4992057820b1b8dc17f54d1ff8e/docs/TESTING-0.6.13.md

[desktop-mode]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/dex/DesktopModePolicy.kt
[desktop-access]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/dex/DesktopAccess.kt
[dex-prefs]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/dex/DexPrefs.kt
[child-policy]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/dex/EmbeddedDisplayPolicy.kt
[codec-kt]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/aa/CodecImageInput.kt
[av-timeline]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/link/DesktopAvTimeline.kt
[stream-transport]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/link/StreamTransport.kt
[bridge-host]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/java/com/hsd/universal/aa/BridgeHost.kt
[codec-c]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/cpp/codec_yuv.c
[codec-cmake]: https://github.com/hp8crn9vmd-code/HSD/blob/1cc8cd3a60d415c1d776e8139f8933090e508cfb/android/app/src/main/cpp/CMakeLists.txt
