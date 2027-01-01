TKSEB — الموقع الجديد
======================

المحتويات:
- index.html            الصفحة كلها
- assets/site.css       التنسيقات
- assets/site.js        البحث والفلترة والفورمات والتتبع
- assets/img/           الصور (الشعار، إثباتات الآراء والنتائج، صورة المشاركة)
- assets/contract-tkseb.pdf   العقد (صفحة واحدة)

الرفع على GitHub Pages:
1. افتح ريبو tkseb-eg.github.io.
2. ارفع محتويات الفولدر ده كله مكان الملفات القديمة (index.html + assets + robots.txt + sitemap.xml).
3. استنى دقيقة، وافتح https://tkseb-eg.github.io/ واعمل تحديث.

Google Tag Manager:
- الكود متسجل في index.html بمعرّف GTM-ND574FVJ (سكربت في الهيد + noscript بعد <body> مباشرة).
- كل كليك على زرار بيتبعت لـ dataLayer باسم حدث جاهز، وكل حدث فيه: tkseb_action، click_text، link_url، section، page_path، timestamp.

الأحداث اللي بتتبعت:
  tkseb_wa_nav           زرار واتساب في الشريط العلوي
  tkseb_cta_quote        أزرار "اطلب عرض سعر"
  tkseb_cta_accounts     زرار "شوف الحسابات"
  tkseb_quote_send       إرسال فورم عرض السعر
  tkseb_wa_quote_alt     لينك واتساب البديل في فورم العرض
  tkseb_wa_account       "اسأل على واتساب" جوه كارت حساب
  tkseb_open_account     "افتح الحساب" (لينك المنصة)
  tkseb_tg_account       "صور الحساب" (تليجرام)
  tkseb_wa_sell          "اعرض حسابك على واتساب"
  tkseb_wa_pack          أزرار الباقات
  tkseb_wa_followers     طلب تزويد متابعة
  tkseb_copy_wallet      نسخ رقم المحفظة
  tkseb_order_submit     إنشاء رقم طلب
  tkseb_copy_receipt     نسخ الإيصال
  tkseb_contract_open    تحميل العقد
  tkseb_wa_team          "اتكلم مع الفريق"
  tkseb_wa_support       واتساب الدعم
  tkseb_tg_complaint     الشكاوى
  tkseb_tg_channel       قناة تليجرام
  tkseb_acc_tab          تغيير منصة في كتالوج الحسابات (فيه platform)
  tkseb_tab              تغيير تاب الباقات/الإثباتات (فيه group و tab)
  tkseb_gallery_open     "شوف كل الصور"

في GTM: Trigger من نوع Custom Event، واسم الحدث زي ما هو فوق. تقدر تعمل Trigger واحد بـ regex: ^tkseb_ وتبني عليه تقارير GA4.

تعديل الأسعار أو بيانات حساب:
كل حساب جوه index.html في بلوك <article class="acc" ...> وجواه <dl class="specs">. غيّر النص اللي جوه <dd>. السعر كمان في data-price (رقم من غير فواصل) وهو اللي بيستخدمه الترتيب.
