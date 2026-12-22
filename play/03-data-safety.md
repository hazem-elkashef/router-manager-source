# Data safety — الإجابات الجاهزة (النسخة 1.8.47، فيها إعلانات وشراء)

## القسم الأول
**Does your app collect or share any of the required user data types?**
→ **Yes** — نوع واحد فقط: **Device or other IDs → Advertising ID**.

| السؤال | الإجابة |
|---|---|
| Data type | Device or other IDs → **Advertising ID** |
| Collected or shared? | **Collected** (وجوجل شريك إعلان، فتُعتبر كذلك **Shared** مع شركاء إعلانات) |
| Purpose | **Advertising or marketing** |
| Is it optional? | **No** (بيتبعت تلقائياً مع طلب الإعلان) |
| Is it processed ephemerally? | No |
| Is it required to use the app? | **No** — التطبيق شغال بالكامل من غير إعلانات لو اشتريت النسخة الكاملة |

## باقي الأسئلة
- **Is all of the user data collected by your app encrypted in transit?** → **Yes** (كل الاتصالات HTTPS، وطلبات الإعلان بتمر على جوجل بـHTTPS).
- **Do you provide a way for users to request that their data be deleted?** → **Yes**، بالبريد المذكور في سياسة الخصوصية (hazem.elkashef@gmail.com). بيانات التطبيق كلها محلية وتُحذف بحذف التطبيق.
- **Data collected by third-party SDKs?** → **Yes**: Google Mobile Ads (AdMob) — Advertising ID + بيانات تقنية. وGoogle Play Billing لإتمام الشراء (بيانات الدفع بتتعامل مع جوجل، والمطوّر ما بيشوفهاش).
- **Contains ads?** → **Yes** (AdMob، إعلان بيني بعد عمليتين ناجحتين).
- **In-app purchases?** → **Yes**: منتج واحد غير متكرر (router_full).

## الصلاحيات اللي لازم تتبرر في الكونسول
- `ACCESS_FINE_LOCATION`: لقراءة نتايج فحص الواي فاي فقط.
  «صلاحية الموقع بتُستخدم فقط لقراءة نتايج فحص شبكات الواي فاي حواليك. التطبيق ما بيحددش مكانك ولا بيبعت حاجة.»
- `com.android.vending.BILLING`: لشراء النسخة الكاملة مرة واحدة.
- `com.google.android.gms.permission.AD_ID`: بيضيفه AdMob تلقائياً لعرض الإعلانات.

## Data deletion
لا يوجد حساب على سيرفر. كل البيانات (أسماء الأجهزة، بيانات دخول الراوتر، آخر قراءة) محلية على الجهاز وتُحذف بحذف التطبيق، وأي طلب حذف بالبريد بيتنفذ.
