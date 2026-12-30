<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نبض زاخو - المعبر والسوق</title>
  <style>
    :root {
      --bg: #0b1017;
      --card: #131c27;
      --text: #eef3f8;
      --muted: #9fb0c3;
      --ok: #16a34a;
      --mid: #eab308;
      --bad: #dc2626;
      --accent: #38bdf8;
      --gold: #f59e0b;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding: 14px; }
    .wrap { max-width: 820px; margin: auto; }
    .header { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 12px; }
    .badge { font-size: 12px; padding: 5px 10px; border-radius: 999px; background: #1e293b; color: var(--accent); }
    .main-tabs { display: flex; gap: 8px; margin-bottom: 14px; }
    .main-tab {
      flex: 1; padding: 12px; border-radius: 12px; border: 1px solid rgba(255,255,255,.1);
      background: var(--card); color: var(--text); font-weight: 700; font-size: 15px; cursor: pointer;
    }
    .main-tab.active { background: var(--accent); color: #06131d; border-color: var(--accent); }
    .section { display: none; }
    .section.active { display: block; }
    .card {
      background: var(--card); border-radius: 16px; padding: 16px; margin-bottom: 12px;
      border: 1px solid rgba(255,255,255,.08);
    }
    .status-pill {
      display: inline-block; padding: 6px 14px; border-radius: 999px;
      font-weight: 700; font-size: 14px; color: #fff;
    }
    .ok { background: var(--ok); }
    .mid { background: var(--mid); color: #111; }
    .bad { background: var(--bad); }
    .meta { color: var(--muted); font-size: 13px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 10px; margin-bottom: 12px; }
    .ad {
      background: var(--card); border: 1px dashed rgba(56,189,248,.45);
      border-radius: 14px; padding: 14px;
    }
    .btn {
      display: inline-block; margin-top: 8px; padding: 8px 12px; border-radius: 10px;
      background: #22c55e; color: #052e16; text-decoration: none; font-weight: 700; font-size: 13px;
    }
    .sponsor {
      background: linear-gradient(90deg, #78350f, #451a03);
      border: 1px solid var(--gold); border-radius: 14px; padding: 12px 14px;
      display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 12px;
    }
    .city-tabs {
