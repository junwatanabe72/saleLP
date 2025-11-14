<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <title>ドローンによる外壁調査サービス | サンプルLP</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      --primary: #e60023;
      --primary-dark: #b0001b;
      --accent: #f8b500;
      --bg-light: #f7f7f9;
      --text-main: #222;
      --text-muted: #666;
      --border-light: #e0e0e5;
      --radius-lg: 18px;
      --shadow-soft: 0 10px 30px rgba(0,0,0,0.08);
      --max-width: 1120px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif;
      color: var(--text-main);
      background-color: #fff;
      line-height: 1.6;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img {
      max-width: 100%;
      display: block;
    }

    .container {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 0 16px;
    }

    /* Header */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255,255,255,0.97);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid rgba(0,0,0,0.05);
    }

    .header-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 16px;
      max-width: var(--max-width);
      margin: 0 auto;
      gap: 16px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 700;
      font-size: 18px;
    }

    .logo-mark {
      width: 32px;
      height: 32px;
      border-radius: 999px;
      background: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
      font-size: 16px;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 12px;
      font-size: 13px;
    }

    .tel-box {
      text-align: right;
      white-space: nowrap;
    }

    .tel-label {
      font-size: 11px;
      color: var(--text-muted);
    }

    .tel-number {
      font-weight: 700;
      font-size: 16px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 10px 18px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-weight: 600;
      font-size: 13px;
      gap: 8px;
      transition: transform 0.05s ease-out, box-shadow 0.05s ease-out, background 0.15s ease-out;
      text-decoration: none;
      white-space: nowrap;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
      box-shadow: var(--shadow-soft);
    }

    .btn-primary:hover {
      background: var(--primary-dark);
      transform: translateY(-1px);
    }

    .btn-outline {
      border: 1px solid var(--primary);
      color: var(--primary);
      background: #fff;
    }

    .btn-outline:hover {
      background: rgba(230,0,35,0.04);
    }

    .btn-pill-sm {
      padding: 6px 12px;
      font-size: 11px;
      border-radius: 999px;
    }

    /* Hero */
    .hero {
      background: radial-gradient(circle at top left, #ffeaea 0, #fff 45%, #fff 100%);
      padding: 32px 0 40px;
    }

    .hero-inner {
      display: grid;
      grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
      gap: 32px;
      align-items: center;
    }

    .hero-copy-eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      padding: 4px 10px;
      border-radius: 999px;
      background: #fff4f4;
      color: var(--primary-dark);
      margin-bottom: 12px;
    }

    .hero-copy-eyebrow span.badge {
      background: var(--primary);
      color: #fff;
      border-radius: 999px;
      padding: 3px 8px;
      font-size: 10px;
      font-weight: 700;
    }

    .hero-title {
      font-size: clamp(26px, 3.2vw, 32px);
      font-weight: 750;
      line-height: 1.3;
      margin-bottom: 12px;
    }

    .hero-subtitle {
      font-size: 14px;
      color: var(--text-muted);
      margin-bottom: 18px;
    }

    .hero-badges {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 18px;
    }

    .hero-badge {
      font-size: 11px;
      padding: 4px 10px;
      border-radius: 999px;
      background: #fff;
      border: 1px solid rgba(0,0,0,0.06);
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .hero-badge strong {
      color: var(--primary-dark);
    }

    .hero-ctas {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 10px;
    }

    .hero-note {
      font-size: 11px;
      color: var(--text-muted);
    }

    .hero-visual {
      border-radius: 24px;
      background: linear-gradient(135deg, #111827, #0b3954);
      padding: 18px;
      color: #e5e7eb;
      box-shadow: var(--shadow-soft);
      position: relative;
      overflow: hidden;
      min-height: 240px;
    }

    .hero-visual-tag {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      background: rgba(15,118,110,0.22);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .hero-visual-main {
      font-size: 18px;
      font-weight: 600;
      margin-bottom: 6px;
    }

    .hero-visual-sub {
      font-size: 12px;
      color: #9ca3af;
      margin-bottom: 16px;
    }

    .hero-visual-stats {
      display: grid;
      grid-template-columns: repeat(3, minmax(0,1fr));
      gap: 12px;
      margin-bottom: 16px;
    }

    .hero-stat {
      font-size: 11px;
      border-radius: 12px;
      padding: 8px 10px;
      background: rgba(31,41,55,0.9);
      border: 1px solid rgba(148,163,184,0.5);
    }

    .hero-stat strong {
      display: block;
      font-size: 14px;
      color: #fbbf24;
    }

    .hero-visual-drone {
      position: absolute;
      right: -10px;
      bottom: -26px;
      width: 180px;
      height: 180px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 20%, #ffffff, #0f172a);
      opacity: 0.18;
    }

    /* Section utilities */
    section {
      padding: 40px 0;
    }

    section:nth-of-type(odd) {
      background: #fff;
    }

    section:nth-of-type(even) {
      background: var(--bg-light);
    }

    .section-header {
      text-align: center;
      margin-bottom: 24px;
    }

    .section-kicker {
      font-size: 11px;
      color: var(--primary);
      font-weight: 600;
      letter-spacing: .08em;
      text-transform: uppercase;
      margin-bottom: 6px;
    }

    .section-title {
      font-size: 22px;
      font-weight: 700;
      margin-bottom: 6px;
    }

    .section-lead {
      font-size: 13px;
      color: var(--text-muted);
    }

    /* Law section */
    .law-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr);
      gap: 24px;
      align-items: flex-start;
    }

    .card {
      background: #fff;
      border-radius: var(--radius-lg);
      padding: 18px 20px;
      box-shadow: var(--shadow-soft);
      border: 1px solid rgba(0,0,0,0.02);
    }

    .card-title {
      font-size: 15px;
      font-weight: 600;
      margin-bottom: 8px;
    }

    .card-tag {
      display: inline-block;
      font-size: 11px;
      padding: 3px 8px;
      border-radius: 999px;
      background: #fef3c7;
      color: #92400e;
      margin-bottom: 8px;
    }

    .law-list {
      font-size: 13px;
      color: var(--text-muted);
      padding-left: 16px;
    }

    .law-list li + li {
      margin-top: 4px;
    }

    .law-note {
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 10px;
    }

    .law-badge-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }

    .pill {
      border-radius: 999px;
      border: 1px solid var(--border-light);
      padding: 4px 10px;
      font-size: 11px;
      background: #fff;
    }

    /* 4 features */
    .features-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 16px;
    }

    .feature {
      background: #fff;
      border-radius: 18px;
      padding: 14px 14px 16px;
      border: 1px solid var(--border-light);
      font-size: 12px;
    }

    .feature-icon {
      width: 24px;
      height: 24px;
      border-radius: 999px;
      background: #fee2e2;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      margin-bottom: 4px;
    }

    .feature-title {
      font-weight: 600;
      margin-bottom: 4px;
      font-size: 13px;
    }

    .feature-body {
      color: var(--text-muted);
    }

    /* Comparison */
    .comparison-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      background: #fff;
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: var(--shadow-soft);
    }

    .comparison-table th,
    .comparison-table td {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border-light);
      text-align: left;
    }

    .comparison-table thead th {
      background: #fef2f2;
      font-weight: 600;
    }

    .comparison-table thead th:nth-child(2) {
      color: var(--primary-dark);
    }

    .comparison-table tbody tr:last-child td {
      border-bottom: none;
    }

    /* Price examples */
    .price-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }

    .price-card {
      background: #fff;
      border-radius: var(--radius-lg);
      padding: 16px;
      border: 1px solid var(--border-light);
      font-size: 12px;
    }

    .price-title {
      font-weight: 600;
      margin-bottom: 4px;
      font-size: 13px;
    }

    .price-meta {
      font-size: 11px;
      color: var(--text-muted);
      margin-bottom: 8px;
    }

    .price-row {
      display: flex;
      justify-content: space-between;
      margin-top: 4px;
    }

    .price-row strong {
      color: var(--primary-dark);
    }

    /* Strengths */
    .strengths-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 16px;
    }

    .strength {
      background: #fff;
      border-radius: var(--radius-lg);
      padding: 14px 14px 16px;
      border: 1px solid var(--border-light);
      font-size: 12px;
    }

    .strength-label {
      font-size: 11px;
      color: var(--primary);
      font-weight: 600;
      margin-bottom: 4px;
    }

    .strength-title {
      font-weight: 600;
      margin-bottom: 4px;
      font-size: 13px;
    }

    .strength-body {
      color: var(--text-muted);
    }

    /* Flow */
    .flow-grid {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 14px;
      font-size: 12px;
    }

    .flow-step {
      background: #fff;
      border-radius: 16px;
      padding: 12px 12px 14px;
      border: 1px dashed var(--border-light);
      position: relative;
    }

    .flow-step-number {
      font-size: 11px;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 4px;
    }

    .flow-step-title {
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 4px;
    }

    /* Fleet */
    .fleet-grid {
      display: grid;
      grid-template-columns: minmax(0,1fr) minmax(0,1fr);
      gap: 16px;
      font-size: 12px;
    }

    .fleet-specs table {
      width: 100%;
      border-collapse: collapse;
    }

    .fleet-specs th,
    .fleet-specs td {
      padding: 6px 8px;
      border-bottom: 1px solid var(--border-light);
      font-size: 12px;
      text-align: left;
    }

    .fleet-specs th {
      width: 30%;
      color: var(--text-muted);
    }

    .image-placeholder {
      background: linear-gradient(135deg, #e5e7eb, #d1d5db);
      border-radius: 20px;
      min-height: 160px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 13px;
      color: #4b5563;
    }

    /* Cases */
    .case-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 16px;
      font-size: 12px;
    }

    .case-card {
      background: #fff;
      border-radius: var(--radius-lg);
      padding: 14px 14px 16px;
      border: 1px solid var(--border-light);
    }

    .case-label {
      font-size: 11px;
      color: var(--primary);
      font-weight: 600;
      margin-bottom: 4px;
    }

    .case-title {
      font-weight: 600;
      margin-bottom: 4px;
      font-size: 13px;
    }

    .case-meta {
      font-size: 11px;
      color: var(--text-muted);
      margin-bottom: 8px;
    }

    /* FAQ */
    .faq-list {
      max-width: 800px;
      margin: 0 auto;
    }

    .faq-item {
      border-radius: 14px;
      border: 1px solid var(--border-light);
      background: #fff;
      margin-bottom: 10px;
      overflow: hidden;
    }

    .faq-question {
      padding: 10px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      cursor: pointer;
      font-size: 13px;
    }

    .faq-question span {
      font-weight: 600;
    }

    .faq-toggle {
      font-size: 18px;
      line-height: 1;
      color: var(--text-muted);
      margin-left: 8px;
    }

    .faq-answer {
      padding: 0 14px 10px;
      font-size: 12px;
      color: var(--text-muted);
      display: none;
    }

    .faq-item.open .faq-answer {
      display: block;
    }

    /* Contact & footer */
    .contact-section {
      text-align: center;
    }

    .contact-section .btn {
      margin-top: 8px;
    }

    footer {
      padding: 24px 0 40px;
      background: #111827;
      color: #9ca3af;
      font-size: 12px;
    }

    .footer-inner {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 0 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .footer-company {
      font-weight: 600;
      color: #e5e7eb;
      margin-bottom: 4px;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr);
      gap: 16px;
    }

    .footer-table {
      width: 100%;
      border-collapse: collapse;
    }

    .footer-table th,
    .footer-table td {
      padding: 4px 0;
      text-align: left;
      vertical-align: top;
      font-size: 12px;
    }

    .footer-table th {
      width: 24%;
      color: #9ca3af;
      padding-right: 8px;
    }

    .footer-bottom {
      border-top: 1px solid #1f2937;
      padding-top: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .footer-links a {
      margin-right: 12px;
      font-size: 11px;
      color: #9ca3af;
    }

    /* Floating CTA */
    .floating-cta {
      position: fixed;
      right: 16px;
      bottom: 16px;
      z-index: 40;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .floating-cta .btn {
      font-size: 12px;
      padding: 8px 14px;
    }

    /* Responsive */
    @media (max-width: 960px) {
      .hero-inner {
        grid-template-columns: minmax(0,1fr);
      }
      .hero-visual {
        order: -1;
      }
      .law-grid {
        grid-template-columns: minmax(0,1fr);
      }
      .features-grid {
        grid-template-columns: repeat(2, minmax(0,1fr));
      }
      .price-grid {
        grid-template-columns: minmax(0,1fr);
      }
      .strengths-grid {
        grid-template-columns: repeat(2, minmax(0,1fr));
      }
      .flow-grid {
        grid-template-columns: repeat(3, minmax(0,1fr));
      }
      .fleet-grid {
        grid-template-columns: minmax(0,1fr);
      }
      .case-grid {
        grid-template-columns: repeat(2, minmax(0,1fr));
      }
      .footer-grid {
        grid-template-columns: minmax(0,1fr);
      }
    }

    @media (max-width: 640px) {
      .header-inner {
        padding: 8px 12px;
      }
      .header-actions {
        gap: 6px;
      }
      .hero {
        padding-top: 24px;
      }
      .features-grid {
        grid-template-columns: minmax(0,1fr);
      }
      .strengths-grid {
        grid-template-columns: minmax(0,1fr);
      }
      .flow-grid {
        grid-template-columns: repeat(2, minmax(0,1fr));
      }
      .case-grid {
        grid-template-columns: minmax(0,1fr);
      }
      .floating-cta {
        right: 10px;
        bottom: 10px;
      }
    }
  </style>
</head>
<body>
  <!-- Header -->
  <header>
    <div class="header-inner">
      <div class="logo">
        <div class="logo-mark">D</div>
        <div>
          <div>Drone Wall Inspection</div>
          <div style="font-size:11px;color:var(--text-muted);">ドローンによる外壁調査サービス</div>
        </div>
      </div>
      <div class="header-actions">
        <div class="tel-box">
          <div class="tel-label">平日 10:00〜20:00</div>
          <a href="tel:000-0000-0000" class="tel-number">000-0000-0000</a>
        </div>
        <a href="#contact" class="btn btn-primary btn-pill-sm">無料見積もり・ご相談</a>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero">
    <div class="container hero-inner">
      <div>
        <div class="hero-copy-eyebrow">
          <span class="badge">建築基準法12条対応</span>
          国に認められたドローン外壁調査
        </div>
        <h1 class="hero-title">
          足場いらずで、<br />
          高精度な外壁調査を<span style="color:var(--primary);">低コスト・短期間</span>で。
        </h1>
        <p class="hero-subtitle">
          高層マンション・オフィスビル・商業施設などの外壁を、ドローンと赤外線カメラで安全かつ網羅的に調査。<br />
          定期報告や大規模修繕前の事前診断にご利用いただけます。
        </p>
        <div class="hero-badges">
          <div class="hero-badge"><strong>工費 最大60%削減</strong>（足場・ゴンドラ不要）</div>
          <div class="hero-badge"><strong>最短1日</strong>で調査完了</div>
          <div class="hero-badge"><strong>全国対応</strong> / 実績多数</div>
        </div>
        <div class="hero-ctas">
          <a href="tel:000-0000-0000" class="btn btn-primary">
            電話で相談する
          </a>
          <a href="#contact" class="btn btn-outline">
            無料見積もりを依頼
          </a>
        </div>
        <div class="hero-note">
          ※調査対象・規模により費用・期間は変動します。正式見積もりは事前ヒアリングのうえ作成します。
        </div>
      </div>
      <div class="hero-visual" aria-hidden="true">
        <div class="hero-visual-tag">
          ● 外壁・屋根・太陽光パネルなど多用途に対応
        </div>
        <div class="hero-visual-main">
          ドローン×赤外線カメラで、<br />
          外壁の「浮き」「はく離リスク」を可視化。
        </div>
        <div class="hero-visual-sub">
          高解像度画像とサーモグラフィを組み合わせ、<br />
          打診に頼らない客観的な診断データを取得します。
        </div>
        <div class="hero-visual-stats">
          <div class="hero-stat">
            <strong>◯◯棟以上</strong>
            全国での調査実績にもとづくノウハウ
          </div>
          <div class="hero-stat">
            <strong>全国対応</strong>
            包括飛行許可により全国各地へ出張可能
          </div>
          <div class="hero-stat">
            <strong>専任パイロット</strong>
            経験豊富な操縦者が安全にフライト
          </div>
        </div>
        <div class="hero-visual-drone"></div>
      </div>
    </div>
  </section>

  <!-- Law / 国に認められた調査方法 -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">Legal</div>
        <h2 class="section-title">ドローン外壁調査は、定期報告制度で認められた調査方法です</h2>
        <p class="section-lead">
          建築基準法第12条に基づく定期報告制度の改正により、<br />
          一定の条件を満たしたドローン×赤外線調査が、従来の打診調査と同等の方法として整理されています。
        </p>
      </div>
      <div class="law-grid">
        <div class="card">
          <div class="card-tag">改正のポイント</div>
          <div class="card-title">「10年ごとの全面外壁調査」を、より安全かつ効率的に</div>
          <ul class="law-list">
            <li>特定行政庁が指定する建築物（マンション・オフィス・ホテル・商業施設・学校・病院など）は、定期的な外壁調査と報告が義務付けられています。</li>
            <li>おおむね10年ごとに全面調査を行い、タイル・モルタルの浮きや剥離のおそれがないかを確認する必要があります。</li>
            <li>近年の告示改正により、ドローンによる赤外線調査も、一定の実施要領に沿えば有効な調査方法として位置付けられました。</li>
          </ul>
          <div class="law-note">
            ※詳細な運用やローカルルールについては、所轄行政庁や検査機関の運用基準をご確認ください。
          </div>
        </div>
        <div class="card">
          <div class="card-title">ドローン活用で変わるポイント</div>
          <ul class="law-list">
            <li>高所足場やゴンドラ設置を前提としない調査計画が立てやすくなります。</li>
            <li>外壁全面を短期間でスキャンできるため、修繕計画の検討期間を短縮できます。</li>
            <li>赤外線画像をアーカイブしておくことで、経年劣化の比較検討も行いやすくなります。</li>
          </ul>
          <div class="law-badge-row">
            <div class="pill">建築基準法第12条 定期報告</div>
            <div class="pill">外壁全面調査</div>
            <div class="pill">赤外線画像×可視画像</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 4 Features -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">Features</div>
        <h2 class="section-title">ドローン外壁調査 4つの特徴</h2>
      </div>
      <div class="features-grid">
        <div class="feature">
          <div class="feature-icon">¥</div>
          <div class="feature-title">コスト削減・時間短縮</div>
          <div class="feature-body">
            足場やゴンドラの設置、ロープアクセス作業が大幅に減るため、調査コストと工程を圧縮できます。
          </div>
        </div>
        <div class="feature">
          <div class="feature-icon">◎</div>
          <div class="feature-title">高所を含めた網羅性</div>
          <div class="feature-body">
            人が近づきにくい高所・奥まった部分も含め、外壁全体を空から撮影し、見落としを抑えます。
          </div>
        </div>
        <div class="feature">
          <div class="feature-icon">📊</div>
          <div class="feature-title">客観的な画像データ</div>
          <div class="feature-body">
            可視・赤外線の画像データで記録するため、後日の再確認や第三者検証にも活用できます。
          </div>
        </div>
        <div class="feature">
          <div class="feature-icon">🛡</div>
          <div class="feature-title">高い安全性</div>
          <div class="feature-body">
            高所作業員のリスクを大きく減らし、万が一に備えた保険加入のもとで調査を行います。
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Comparison -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">Comparison</div>
        <h2 class="section-title">従来の外壁調査との比較</h2>
        <p class="section-lead">
          足場・ロープアクセスを前提とした打診調査と、ドローン×赤外線調査の違いを整理します。
        </p>
      </div>
      <table class="comparison-table">
        <thead>
          <tr>
            <th>項目</th>
            <th>ドローン×赤外線調査</th>
            <th>足場・ロープによる打診調査</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>工事費・調査費</td>
            <td>足場不要のため、トータルコストを抑えやすい</td>
            <td>足場・ゴンドラ・人件費がかさみやすい</td>
          </tr>
          <tr>
            <td>調査期間</td>
            <td>撮影は1〜数日で完了するケースが多い</td>
            <td>足場組立〜解体を含め、長期化しやすい</td>
          </tr>
          <tr>
            <td>安全性</td>
            <td>高所作業者のリスクを低減できる</td>
            <td>高所作業による転落・墜落リスクがつきまとう</td>
          </tr>
          <tr>
            <td>記録性・再現性</td>
            <td>画像データとして保存・比較が容易</td>
            <td>打診音・感触に依存し、記録は図面とメモが中心</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- Price examples -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">Cost Image</div>
        <h2 class="section-title">ケース別 見積りイメージ</h2>
        <p class="section-lead">
          建物の規模・立地・面数などによって費用は変動しますが、従来調査と比較したときのイメージを整理しています。<br />
          実際の金額は物件情報をもとに個別にお見積もりします。
        </p>
      </div>
      <div class="price-grid">
        <div class="price-card">
          <div class="price-title">20階建タワーマンション（全面調査）</div>
          <div class="price-meta">大規模修繕前の事前外壁診断 / 1棟</div>
          <div class="price-row">
            <span>従来調査（足場・ゴンドラ）</span>
            <strong>高額帯（例：◯◯◯◯万円〜）</strong>
          </div>
          <div class="price-row">
            <span>ドローン×赤外線調査</span>
            <strong>大幅に圧縮した水準に</strong>
          </div>
          <div style="font-size:11px;color:var(--text-muted);margin-top:6px;">
            ※金額は建物規模・仕様により大きく変動します。詳細は別途お打ち合わせのうえご提示します。
          </div>
        </div>
        <div class="price-card">
          <div class="price-title">10階建オフィスビル（2〜3面のみ調査）</div>
          <div class="price-meta">道路斜線側・セットバック側など、特定面のみ調査</div>
          <div class="price-row">
            <span>従来調査</span>
            <strong>足場・ロープ分の固定費がネック</strong>
          </div>
          <div class="price-row">
            <span>ドローン調査</span>
            <strong>必要面だけを短期で撮影可能</strong>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Strengths -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">Strengths</div>
        <h2 class="section-title">選ばれる理由</h2>
      </div>
      <div class="strengths-grid">
        <div class="strength">
          <div class="strength-label">Reason 01</div>
          <div class="strength-title">豊富な外壁調査実績</div>
          <div class="strength-body">
            全国各地のマンション・オフィス・商業施設など、多数の外壁調査を担当。物件種別ごとの注意点を踏まえた計画と運用が可能です。
          </div>
        </div>
        <div class="strength">
          <div class="strength-label">Reason 02</div>
          <div class="strength-title">経験豊富なパイロット</div>
          <div class="strength-body">
            法令・飛行ルールを理解した専任パイロットが在籍し、都市部や狭隘地での調査にも柔軟に対応します。
          </div>
        </div>
        <div class="strength">
          <div class="strength-label">Reason 03</div>
          <div class="strength-title">建築士・診断士による報告書</div>
          <div class="strength-body">
            建築の専門家が画像を解析し、修繕検討にそのまま使えるレポートを作成。将来の大規模修繕計画立案にも役立ちます。
          </div>
        </div>
        <div class="strength">
          <div class="strength-label">Reason 04</div>
          <div class="strength-title">外壁以外の点検にも対応</div>
          <div class="strength-body">
            屋上・屋根・太陽光パネル・看板・鉄塔・橋梁など、外装全般のドローン点検をワンストップで相談いただけます。
          </div>
        </div>
        <div class="strength">
          <div class="strength-label">Reason 05</div>
          <div class="strength-title">全国どこでも対応</div>
          <div class="strength-body">
            飛行許可の取得体制を整え、全国エリアの物件にスムーズに対応。複数物件をまとめてご依頼いただくことも可能です。
          </div>
        </div>
        <div class="strength">
          <div class="strength-label">Reason 06</div>
          <div class="strength-title">保険加入・近隣配慮</div>
          <div class="strength-body">
            各種損害保険に加入するとともに、事前の周知・安全確保を徹底し、近隣の方への配慮を行ったうえで飛行します。
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Flow -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">Flow</div>
        <h2 class="section-title">簡単5ステップで調査完了</h2>
      </div>
      <div class="flow-grid">
        <div class="flow-step">
          <div class="flow-step-number">STEP 1</div>
          <div class="flow-step-title">お問い合わせ</div>
          <div>物件情報・ご希望の時期・調査内容の概要をお知らせください。</div>
        </div>
        <div class="flow-step">
          <div class="flow-step-number">STEP 2</div>
          <div class="flow-step-title">事前ヒアリング</div>
          <div>図面や写真を共有いただき、必要に応じて現地確認を行います。</div>
        </div>
        <div class="flow-step">
          <div class="flow-step-number">STEP 3</div>
          <div class="flow-step-title">お見積り</div>
          <div>調査計画とあわせて、費用とスケジュールをご提案します。</div>
        </div>
        <div class="flow-step">
          <div class="flow-step-number">STEP 4</div>
          <div class="flow-step-title">ドローン調査</div>
          <div>安全対策を講じたうえで、現地にて外壁を撮影します。</div>
        </div>
        <div class="flow-step">
          <div class="flow-step-number">STEP 5</div>
          <div class="flow-step-title">報告書納品</div>
          <div>解析結果をまとめた報告書を納品し、内容をご説明します。</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Fleet -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">Equipment</div>
        <h2 class="section-title">使用機体・カメラ例</h2>
      </div>
      <div class="fleet-grid">
        <div class="card fleet-specs">
          <div class="card-title">ドローン機体（例）</div>
          <table>
            <tr><th>機種</th><td>産業用マルチローター機</td></tr>
            <tr><th>最大飛行時間</th><td>約◯◯分（条件により変動）</td></tr>
            <tr><th>運用範囲</th><td>最大◯km（電波・環境条件による）</td></tr>
            <tr><th>保護等級</th><td>防塵・防滴規格相当</td></tr>
            <tr><th>ペイロード</th><td>赤外線カメラ＋可視カメラ搭載</td></tr>
          </table>
        </div>
        <div class="card">
          <div class="card-title">赤外線・可視カメラ</div>
          <div class="image-placeholder">
            カメラ構成イメージ（ここに写真を配置）
          </div>
          <ul class="law-list" style="margin-top:10px;">
            <li>外壁の温度ムラから浮き・はく離の兆候を検知</li>
            <li>可視画像と組み合わせて位置を特定</li>
            <li>解析ソフトを用いて報告書に反映</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- Cases -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">Cases</div>
        <h2 class="section-title">導入事例（イメージ）</h2>
        <p class="section-lead">
          実際の案件にあわせて、物件種別・規模・調査範囲・所要日数などを整理した事例紹介を配置できます。
        </p>
      </div>
      <div class="case-grid">
        <div class="case-card">
          <div class="case-label">CASE 01</div>
          <div class="case-title">駅前マンション（地上15階建）</div>
          <div class="case-meta">外壁全面調査 / 調査期間：1日 / 用途：大規模修繕前診断</div>
          <div>赤外線画像により、足場なしで外壁全体の状態を把握。修繕範囲の検討に活用。</div>
        </div>
        <div class="case-card">
          <div class="case-label">CASE 02</div>
          <div class="case-title">都心オフィスビル（地上11階建）</div>
          <div class="case-meta">2面＋塔屋部分の重点調査 / 調査期間：1日</div>
          <div>道路側・隣地側の外壁を中心にドローンで調査。安全を確保しつつ短期間で完了。</div>
        </div>
        <div class="case-card">
          <div class="case-label">CASE 03</div>
          <div class="case-title">郊外大型物流施設</div>
          <div class="case-meta">広い外壁面のスポット調査 / 調査期間：1日</div>
          <div>高所の外壁・看板の状態をまとめて点検し、維持管理計画を見直す材料としました。</div>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section>
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">FAQ</div>
        <h2 class="section-title">よくあるご質問</h2>
      </div>
      <div class="faq-list">
        <div class="faq-item">
          <div class="faq-question">
            <span>ドローンによる外壁調査は、本当に定期報告で使えますか？</span>
            <div class="faq-toggle">＋</div>
          </div>
          <div class="faq-answer">
            建築基準法第12条に関する告示の改正により、一定の条件を満たすドローン×赤外線調査は、外壁調査の方法として運用上認められています。<br />
            ただし、地域ごとの運用や個別案件の判断もあるため、所轄行政庁・検査機関との事前確認を行ったうえで計画します。
          </div>
        </div>
        <div class="faq-item">
          <div class="faq-question">
            <span>調査エリアはどこまで対応できますか？</span>
            <div class="faq-toggle">＋</div>
          </div>
          <div class="faq-answer">
            原則として全国エリアでの対応が可能です。物件所在地や飛行制限空域の有無に応じて、事前に飛行計画や許可・承認の要否を確認します。
          </div>
        </div>
        <div class="faq-item">
          <div class="faq-question">
            <span>住民や近隣のプライバシーが心配です。</span>
            <div class="faq-toggle">＋</div>
          </div>
          <div class="faq-answer">
            調査日程や飛行時間帯を事前に告知するとともに、不要な箇所を撮影しないように飛行ルートを設計します。撮影データの取り扱いについても適切に管理します。
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <div class="container contact-section">
      <div class="section-header">
        <div class="section-kicker">Contact</div>
        <h2 class="section-title">外壁調査の無料見積もり受付中</h2>
        <p class="section-lead">
          「概算だけ知りたい」「まずは相談したい」といった段階でもお気軽にお問い合わせください。<br />
          図面や写真をご共有いただければ、より精度の高いお見積もりが可能です。
        </p>
      </div>
      <a href="tel:000-0000-0000" class="btn btn-primary">
        電話で相談する（平日 10:00〜20:00）
      </a>
      <br />
      <a href="#contact-form" class="btn btn-outline" style="margin-top:10px;">
        お問い合わせフォームへ
      </a>
      <div id="contact-form" style="margin-top:20px;font-size:12px;color:var(--text-muted);">
        ※ 実際のフォーム部分は、バックエンドやフォームサービスと連携して実装してください。
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <div class="footer-inner">
      <div>
        <div class="footer-company">ドローン外壁調査サービス（サンプル）</div>
        <div style="font-size:11px;">※実在の事業者情報ではなく、UI検討用のダミーです。</div>
      </div>
      <div class="footer-grid">
        <div>
          <table class="footer-table">
            <tr><th>会社名</th><td>サンプルドローン株式会社</td></tr>
            <tr><th>所在地</th><td>東京都〇〇区〇〇 0-0-0</td></tr>
            <tr><th>事業内容</th><td>ドローンによる外壁調査・点検 / 空撮 / ドローンスクール運営 等</td></tr>
            <tr><th>設立</th><td>20XX年X月X日</td></tr>
          </table>
        </div>
        <div>
          <table class="footer-table">
            <tr><th>TEL</th><td>000-0000-0000（平日 10:00〜20:00）</td></tr>
            <tr><th>参加団体</th><td>建築・ドローン関連団体 等（ここに任意で記載）</td></tr>
          </table>
        </div>
      </div>
      <div class="footer-bottom">
        <div class="footer-links">
          <a href="#">プライバシーポリシー</a>
          <a href="#">サイト利用規約</a>
        </div>
        <div>© Sample Drone Inc.</div>
      </div>
    </div>
  </footer>

  <!-- Floating CTA -->
  <div class="floating-cta">
    <a href="tel:000-0000-0000" class="btn btn-primary">電話で相談</a>
    <a href="#contact" class="btn btn-outline">無料相談フォーム</a>
  </div>

  <script>
    // FAQ アコーディオン
    document.querySelectorAll('.faq-question').forEach(function(q) {
      q.addEventListener('click', function() {
        const item = q.parentElement;
        const open = item.classList.contains('open');
        document.querySelectorAll('.faq-item').forEach(function(i) {
          i.classList.remove('open');
        });
        if (!open) {
          item.classList.add('open');
        }
      });
    });
  </script>
</body>
</html>
