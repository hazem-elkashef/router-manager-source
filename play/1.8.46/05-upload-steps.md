# خطوات الرفع على Play Console (مرة واحدة)

## 1) إنشاء التطبيق
- Console → Create app.
- App name: **مدير الراوتر: فحص وتحكم** (أو الاسم اللي تختاره، بحد أقصى 30 حرفاً).
- Default language: **العربية (مصر)** — وأضف الإنجليزية كلغة تانية لو تحب.
- App or game: **App**. Free or paid: **Free**.
- وافق على الإقرارات (Developer Program Policies + US export laws).

## 2) الصفحة الرئيسية (Store listing)
- **App icon:** `icon-512.png` (512×512، 32-bit PNG).
- **Feature graphic:** `feature-graphic-1024x500.png` (1024×500، PNG بدون شفافية).
- **Screenshots (الهاتف):** 2 على الأقل، و8 كحد أقصى. الموجود دلوقتي: `shot-1-rules.png` (1080×1920). محتاج باقي الشاشات من تليفون الدكتور (شوف `06-screenshots-needed.md`).
- **Short description:** من `01-store-listing-ar.md`.
- **Full description:** من `01-store-listing-ar.md`.

## 3) سياسة الخصوصية
- الرابط الجاهز (مستند عام، قراءة فقط لأي شخص عنده الرابط):
  https://docs.google.com/document/d/1uamHO5_aAAkCP7ALe_HS9u8p_sSGOes2dtzaoKFi7XE/edit?usp=sharing
- حطه في: Store presence → App content → Privacy policy.
- بريد التواصل داخل السياسة: **hazem.elkashef@gmail.com**.

## 4) App content (كل قسم لازم يتحفظ)
- **Privacy policy:** الرابط من فوق.
- **App access:** «All functionality is available without special access» — **لأ**. التطبيق محتاج بيانات دخول الراوتر. اختَر «All or some functionality is restricted» واكتب:
  «التطبيق بيتصل براوتر المستخدم على شبكته المحلية ويحتاج اسم المستخدم وكلمة السر الخاصين بالراوتر (المستخدم الافتراضي admin). مفيش بيانات دخول بتتطلب من فريق المراجعة للأسف، لأن الوصول لراوتر البيت مش ممكن من برّه.»
  (لو راجع جوجل طلب بيانات دخول، اكتب نفس التبرير.)
- **Ads:** No.
- **Content rating:** املأ الاستبيان بإجابات `04-content-rating.md`.
- **Target audience:** 18+ (أو 13+)، ومش موجّه للأطفال.
- **Data safety:** إجابات `03-data-safety.md`.
- **Government apps:** No. **Financial features:** No. **Health:** No.

## 5) الإصدار
- Testing → Internal testing → Create new release.
- **Upload:** `router-manager-1.8.46.aab` (موقّع بنفس مفتاح الإصدارات، نسخة 1.8.46 / versionCode 122).
- **Release notes (ar):**
  «أول إصدار على المتجر. قراءة أجهزة الشبكة وقواعد الوقت والمواقع الممنوعة، حظر الأجهزة بالأسماء، تحليل القنوات وتغييرها بتأكيد وقراءة تحقق، وإعادة تشغيل الراوتر.»
- راجع التحذيرات (Warnings) قبل النشر، وبعدين ابدأ النشر التدريجي (Staged rollout).

## 6) بعد الرفع
- لو جوجل طلب توقيع التطبيق (App signing): اختَر **Use the same key** وارفع نفس الـkeystore، أو خلي جوجل يدير المفتاح مع الاحتفاظ بمفتاح الرفع.
- **مهم:** أي نسخة تتبعت للمتجر لازم تتحمل بنفس مفتاح الرفع (نفس بصمة الشهادة 7C:3F:D3:…:75)، وإلا الرفع بيترفض.
