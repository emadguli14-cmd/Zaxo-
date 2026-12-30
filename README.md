<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نبض زاخو | معبر إبراهيم الخليل والسوق المحلي</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-2: #263449;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --green: #22c55e;
      --yellow: #eab308;
      --red: #ef4444;
      --border: #334155;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 40px;
    }
    header {
      background: linear-gradient(135deg, #0c4a6e, #0f172a);
      padding: 18px 16px;
      border-bottom: 1px solid var(--border);
      text-align: center;
    }
    header h1 { margin: 0 0 6px; font-size: 1.4rem; }
    header p { margin: 0; color: var(--muted); font-size: 0.9rem; }

    .container { max-width: 720px; margin: 0 auto; padding: 14px; }

    .tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 14px;
    }
    .tab-btn {
      padding: 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
    }
    .tab-btn.active {
      background: var(--accent);
      color: #0f172a;
      border-color: var(--accent);
    }

    .panel { display: none; }
    .panel.active { display: block; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
    }
    .card-title {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      font-weight: 700;
      font-size: 1.05rem;
    }
    .badge {
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
      color: #0f172a;
    }
    .bg-green { background: var(--green); }
    .bg-yellow { background: var(--yellow); }
    .bg-red { background: var(--red); color: #fff; }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }
    .stat-box {
      background: var(--card-2);
      padding: 10px;
      border-radius: 10px;
      text-align: center;
    }
    .stat-label { color: var(--muted); font-size: 0.8rem; margin-bottom: 4px; }
    .stat-val { font-size: 1.15rem; font-weight: 800; }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.95rem;
    }
    th, td {
      padding: 10px 6px;
      border-bottom: 1px solid var(--border);
      text-align: right;
    }
    th { color: var(--muted); font-size: 0.82rem; font-weight: 600; }
    tr:last-child td { border-bottom: none; }

    .ad-box {
      background: #172554;
      border: 1px dashed #60a5fa;
      border-radius: 12px;
      padding: 12px;
      text-align: center;
      font-size: 0.9rem;
      margin-top: 10px;
    }
    .ad-box strong { color: #93c5fd; display: block; margin-bottom: 4px; }

    .update-note {
      color: var(--muted);
      font-size: 0.8rem;
      text-align: center;
      margin-top: 8px;
    }
  </style>
</head>
<body>

<header>
  <h1>نبض زاخو</h1>
  <p>رادار معبر إبراهيم الخليل + أسعار الصرف والذهب (زاخو، دهوك، أربيل)</p>
</header>

<div class="container">
  <div class="tabs">
    <button class="tab-btn active" onclick="openTab('border', this)">رادار المعبر</button>
    <button class="tab-btn" onclick="openTab('market', this)">الصرف والذهب</button>
  </div>

  <!-- تبويب المعبر -->
  <div id="border" class="panel active">
    <div class="card">
      <div class="card-title">
        <span>الدخول إلى تركيا (خابور)</span>
        <span class="badge bg-yellow">متوسط</span>
      </div>
      <div class="grid-2">
        <div class="stat-box">
          <div class="stat-label">المسافرين / السيارات</div>
          <div class="stat-val">45 دقيقة</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">طابور الشاحنات</div>
          <div class="stat-val">معتدل</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">
        <span>الدخول إلى العراق (إبراهيم الخليل)</span>
        <span class="badge bg-green">سالك</span>
      </div>
      <div class="grid-2">
        <div class="stat-box">
          <div class="stat-label">المسافرين / السيارات</div>
          <div class="stat-val">20 دقيقة</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">طابور الشاحنات</div>
          <div class="stat-val">حركة طبيعية</div>
        </div>
      </div>
    </div>

    <div class="ad-box">
      <strong>مساحة إعلانية ثابتة</strong>
      لإعلانات مكاتب التخليص الكمركي وشركات النقل في زاخو
    </div>
    <p class="update-note" id="lastUpdate">آخر تحديث: --</p>
  </div>

  <!-- تبويب السوق -->
  <div id="market" class="panel">
    <div class="card">
      <div class="card-title">
        <span>أسعار الدولار مقابل الدينار (100$)</span>
        <span class="badge bg-green">سوق اليوم</span>
      </div>
      <table>
        <thead>
          <tr>
            <th>المدينة</th>
            <th>شراء</th>
            <th>بيع</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>زاخو</td><td>149,500</td><td>150,000</td></tr>
          <tr><td>دهوك</td><td>149,400</td><td>149,900</td></tr>
          <tr><td>أربيل</td><td>149,600</td><td>150,100</td></tr>
        </tbody>
      </table>
    </div>

    <div class="card">
      <div class="card-title">
        <span>أسعار الذهب والفضة</span>
        <span class="badge bg-yellow">مثقال</span>
      </div>
      <table>
        <thead>
          <tr>
            <th>العيار / النوع</th>
            <th>السعر التقريبي (دينار)</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>ذهب عيار 24</td><td>635,000</td></tr>
          <tr><td>ذهب عيار 21</td><td>555,000</td></tr>
          <tr><td>ذهب عيار 18</td><td>475,000</td></tr>
          <tr><td>الفضة (غرام)</td><td>1,600</td></tr>
        </tbody>
      </table>
    </div>

    <div class="ad-box">
      <strong>مساحة إعلانية ثابتة</strong>
      لإعلانات مكاتب الصيرفة ومحال الذهب في زاخو ودهوك وأربيل
    </div>
  </div>
</div>

<script>
  function openTab(tabId, btn) {
    document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    btn.classList.add('active');
  }

  const now = new Date();
  document.getElementById('lastUpdate').textContent =
    'آخر تحديث: ' + now.toLocaleDateString('ar-IQ') + ' - ' + now.toLocaleTimeString('ar-IQ', { hour: '2-digit', minute: '2-digit' });
</script>

</body>
</html>
