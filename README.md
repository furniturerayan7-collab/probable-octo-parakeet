<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FURNITURE RAYAN | ورشة الريان للأثاث والمطابخ</title>
  <style>
    :root {
      --bg: #f8f7f4;
      --surface: #ffffff;
      --ink: #18181b;
      --muted: #52525b;
      --accent: #b45309;
      --accent-ink: #ffffff;
      --line: #e4e4e7;
      --radius: 12px;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.65;
    }
    a { color: inherit; text-decoration: none; }
    .container { max-width: 1120px; margin: 0 auto; padding: 0 18px; }

    /* Header */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--line);
    }
    .nav {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 0;
    }
    .brand { font-weight: 800; font-size: 18px; }
    .brand small { display: block; font-weight: 500; color: var(--muted); font-size: 12px; }
    .nav-links { display: flex; flex-wrap: wrap; gap: 14px; font-size: 14px; }
    .nav-actions { display: flex; flex-wrap: wrap; gap: 8px; }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 10px 16px;
      border-radius: 10px;
      border: 1px solid var(--line);
      background: var(--surface);
      color: var(--ink);
      font-weight: 700;
      font-size: 14px;
      cursor: pointer;
    }
    .btn-primary {
      background: var(--accent);
      border-color: var(--accent);
      color: var(--accent-ink);
    }
    .btn-sm { padding: 7px 11px; font-size: 13px; }

    /* Hero */
    .hero { padding: 44px 0 28px; }
    .badge {
      display: inline-block;
      background: #fef3c7;
      color: #92400e;
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
    }
    h1 { font-size: clamp(28px, 4.5vw, 44px); line-height: 1.25; margin: 14px 0 12px; }
    .hero p { color: var(--muted); max-width: 68ch; margin: 0 0 20px; }
    .trust-row {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      margin-top: 18px;
      font-size: 14px;
      color: var(--muted);
    }

    /* Sections */
    section { padding: 34px 0; }
    h2 { font-size: 24px; margin: 0 0 8px; }
    .section-sub { color: var(--muted); margin: 0 0 20px; }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 16px;
    }
    .card {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }
    .card h3 { margin: 0 0 6px; font-size: 18px; }
    .meta { font-size: 13px; color: var(--muted); }
    .price { font-weight: 800; color: var(--accent); margin-top: 6px; }
    .card-actions { display: flex; flex-wrap: wrap; gap: 8px; }

    /* Form & FAQ */
    .form-box {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 20px;
      max-width: 700px;
    }
    .form-grid { display: grid; gap: 12px; }
    label { display: grid; gap: 6px; font-size: 14px; font-weight: 600; }
    input, select, textarea {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid #d4d4d8;
      font: inherit;
      background: #fff;
    }
    pre.preview {
      margin: 0;
      white-space: pre-wrap;
      background: #f4f4f5;
      padding: 12px;
      border-radius: 8px;
      font-size: 13px;
    }
    details {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 14px 16px;
    }
    details + details { margin-top: 10px; }
    summary { font-weight: 700; cursor: pointer; }
    details p { margin: 8px 0 0; color: var(--muted); }

    /* Footer */
    footer {
      margin-top: 40px;
      background: #18181b;
      color: #e4e4e7;
      padding: 28px 0;
      font-size: 14px;
    }
    footer .muted { color: #a1a1aa; }

    /* Drawers */
    .backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.45);
      z-index: 90;
    }
    .drawer {
      display: none;
      position: fixed;
      top: 0;
      width: min(410px, 100vw);
      height: 100vh;
      background: var(--surface);
      z-index: 100;
      padding: 18px;
      overflow-y: auto;
      box-shadow: 0 12px 36px rgba(0, 0, 0, 0.2);
    }
    .drawer-cart { left: 0; }
    .drawer-fav { right: 0; }
    .drawer-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid var(--line);
      padding-bottom: 12px;
      margin-bottom: 12px;
    }
    .drawer-head h3 { margin: 0; }
    .drawer-list { display: grid; gap: 10px; margin-bottom: 14px; }
    .drawer-item {
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 10px;
      display: grid;
      gap: 8px;
    }
    .row-between { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .qty-box { display: flex; align-items: center; gap: 6px; }
    .empty-state { display: none; text-align: center; padding: 24px 8px; color: var(--muted); }
    .drawer-footer { border-top: 1px solid var(--line); padding-top: 12px; display: grid; gap: 8px; }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a class="brand" href="#">
        FURNITURE RAYAN
        <small>ورشة الريان • القاهرة والجيزة</small>
      </a>
      <nav class="nav-links">
        <a href="#services">الأقسام</a>
        <a href="#catalog">النماذج</a>
        <a href="#quote">اطلب معاينة</a>
        <a href="#faq">الأسئلة الشائعة</a>
      </nav>
      <div class="nav-actions">
        <button type="button" class="btn btn-sm" id="openFavoritesBtn">
          المفضلة (<span id="favoritesCountBadge">0</span>)
        </button>
        <button type="button" class="btn btn-sm btn-primary" id="openCartBtn">
          سلة الطلبات (<span id="cartCountBadge">0</span>)
        </button>
      </div>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container">
        <span class="badge">تصنيع مباشر من الورشة • معاينة ورسم هندسي مجاني</span>
        <h1>مطابخ ودريسنج روم عمولة بسعر الورشة — مع رسم هندسي قبل التنفيذ</h1>
        <p>
          ننفّذ تصميمك على مقاس مساحتك بدقة في القاهرة والجيزة، من اختيار الخامات (HPL، أكريليك، قشرة، دهانات) حتى التركيب.
        </p>
        <div class="card-actions">
          <a class="btn btn-primary" href="#quote">احصل على عرض سعر عبر واتساب</a>
          <a class="btn" href="#catalog">تصفح النماذج</a>
        </div>
        <div class="trust-row">
          <span>✓ تسعير شفاف بعد رفع المقاسات</span>
          <span>✓ تفصيل حسب الطلب أو وحدات جاهزة</span>
          <span>✓ تواصل مباشر مع الورشة</span>
        </div>
      </div>
    </section>

    <section id="services">
      <div class="container">
        <h2>ماذا ننفّذ في ورشة الريان؟</h2>
        <p class="section-sub">كل قطعة تُصنّع حسب المساحة والاستخدام مع تأكيد السعر النهائي بعد المعاينة.</p>
        <div class="grid">
          <article class="card">
            <div>
              <h3>المطابخ</h3>
              <p class="meta">توزيع عملي للأجهزة والتخزين مع تشطيبات تتحمّل الاستخدام اليومي.</p>
            </div>
            <a class="btn btn-sm" href="#quote">اطلب مقاسًا مبدئيًا</a>
          </article>
          <article class="card">
            <div>
              <h3>دريسنج روم</h3>
              <p class="meta">تقسيم داخلي ذكي للأرفف والأدراج والإضاءة الجانبية حسب المساحة.</p>
            </div>
            <a class="btn btn-sm" href="#quote">صمّم خزانتك</a>
          </article>
          <article class="card">
            <div>
              <h3>غرف النوم والأبواب</h3>
              <p class="meta">غرف متكاملة وأبواب عمولة وفواصل خشبية وجِزامات للمداخل.</p>
            </div>
            <a class="btn btn-sm" href="#quote">احجز معاينة</a>
          </article>
        </div>
      </div>
    </section>

    <section id="catalog">
      <div class="container">
        <h2>نماذج وأفكار قابلة للتخصيص</h2>
        <p class="section-sub">النماذج استرشادية لتوضيح الخامات والتوزيع؛ السعر النهائي يُعتمد بعد رفع المقاسات.</p>
        <div class="grid" id="catalogGrid">
          <article class="card">
            <div>
              <h3>مطبخ عمولة HPL</h3>
              <div class="meta">مطابخ • خامة: HPL</div>
              <div class="price">تسعير حسب المقاس</div>
            </div>
            <div class="card-actions">
              <button
                type="button"
                class="btn btn-sm btn-primary"
                data-add-to-cart
                data-id="kitchen-hpl-01"
                data-name="مطبخ عمولة HPL"
                data-material="HPL"
                data-price="0"
              >أضف للسلة</button>
              <button
                type="button"
                class="btn btn-sm"
                data-fav-toggle
                data-id="kitchen-hpl-01"
                data-name="مطبخ عمولة HPL"
                data-category="مطابخ"
                data-material="HPL"
                data-price="0"
                data-fav-label-default="حفظ"
                data-fav-label-active="محفوظ"
              >حفظ</button>
            </div>
          </article>

          <article class="card">
            <div>
              <h3>دريسنج روم بإضاءة جانبية</h3>
              <div class="meta">دريسنج روم • خامة: قشرة أرو</div>
              <div class="price">تسعير حسب المقاس</div>
            </div>
            <div class="card-actions">
              <button
                type="button"
                class="btn btn-sm btn-primary"
                data-add-to-cart
                data-id="dressing-oak-02"
                data-name="دريسنج روم بإضاءة جانبية"
                data-material="قشرة أرو"
                data-price="0"
              >أضف للسلة</button>
              <button
                type="button"
                class="btn btn-sm"
                data-fav-toggle
                data-id="dressing-oak-02"
                data-name="دريسنج روم بإضاءة جانبية"
                data-category="دريسنج روم"
                data-material="قشرة أرو"
                data-price="0"
                data-fav-label-default="حفظ"
                data-fav-label-active="محفوظ"
              >حفظ</button>
            </div>
          </article>

          <article class="card">
            <div>
              <h3>باب عمولة مودرن</h3>
              <div class="meta">أبواب • خامة: دهان لاكيه</div>
              <div class="price">تسعير حسب المقاس</div>
            </div>
            <div class="card-actions">
              <button
                type="button"
                class="btn btn-sm btn-primary"
                data-add-to-cart
                data-id="door-lacquer-03"
                data-name="باب عمولة مودرن"
                data-material="دهان لاكيه"
                data-price="0"
              >أضف للسلة</button>
              <button
                type="button"
                class="btn btn-sm"
                data-fav-toggle
                data-id="door-lacquer-03"
                data-name="باب عمولة مودرن"
                data-category="أب
