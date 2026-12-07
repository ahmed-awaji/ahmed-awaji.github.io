# ahmed-awaji.github.io<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أحمد علي عواجي - البروفايل وقاعدة المعرفة | Ahmed Awaji</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --bg-primary: #0b0f19;
            --bg-secondary: #131c2e;
            --bg-card: #1a2638;
            --accent-neon: #00ffcc;
            --accent-cyan: #00d2ff;
            --accent-emerald: #10b981;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --border-color: #2a3b55;
            --glow: 0 0 20px rgba(0, 255, 204, 0.25);
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Tajawal', sans-serif; scroll-behavior: smooth; }
        html, body { background-color: var(--bg-primary); color: var(--text-main); width: 100%; min-height: 100vh; overflow-x: hidden; }
        body { padding: 0.75rem; }
        
        .container { max-width: 1400px; margin: 0 auto; padding: 0.5rem; }

        .profile-banner { background: linear-gradient(135deg, var(--bg-secondary), var(--bg-card)); border: 1px solid var(--border-color); border-radius: 20px; padding: 1.75rem; text-align: center; margin-bottom: 1.25rem; box-shadow: var(--glow); }
        .profile-banner h1 { font-size: 1.85rem; font-weight: 900; margin-bottom: 0.5rem; color: var(--text-main); }
        .profile-banner h1 span { color: var(--accent-neon); }
        .profile-banner p { color: var(--text-muted); font-size: 0.98rem; max-width: 800px; margin: 0 auto 0.5rem; }
        .badge-tag { display: inline-block; background: rgba(0,255,204,0.15); color: var(--accent-neon); padding: 0.4rem 1.2rem; border-radius: 50px; font-weight: 700; border: 1px solid rgba(0,255,204,0.4); margin-bottom: 1rem; }

        .top-nav {
            position: sticky;
            top: 0.5rem;
            z-index: 1000;
            background: rgba(19, 28, 46, 0.94);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid var(--border-color);
            border-radius: 14px;
            padding: 0.7rem 0.9rem;
            margin-bottom: 1.75rem;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 0.45rem;
            scroll-margin-top: 1rem;
        }
        .nav-link {
            color: var(--text-main);
            background: rgba(26, 38, 56, 0.85);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 0.4rem 0.75rem;
            font-size: 0.84rem;
            font-weight: 600;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            transition: 0.25s ease;
            cursor: pointer;
        }
        .nav-link i {
            color: var(--accent-cyan);
            font-size: 0.85rem;
        }
        .nav-link:hover, .nav-link.active {
            background: rgba(0, 255, 204, 0.14);
            color: var(--accent-neon);
            border-color: var(--accent-neon);
            transform: translateY(-1px);
        }
        .nav-link:hover i, .nav-link.active i {
            color: var(--accent-neon);
        }

        section { margin-bottom: 2rem; min-width: 0; scroll-margin-top: 90px; }

        .sections-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 1.25rem;
            align-items: stretch;
        }
        .sections-grid > section {
            margin-bottom: 0;
            background: rgba(19, 28, 46, 0.45);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 1.15rem;
            display: flex;
            flex-direction: column;
        }
        .sections-grid > section:last-child:nth-child(odd) {
            grid-column: 1 / -1;
        }
        .sections-grid .grid-cards {
            grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
        }
        .sections-grid > section:last-child:nth-child(odd) .grid-cards {
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
        }

        @media (max-width: 820px) {
            .sections-grid {
                grid-template-columns: 1fr;
            }
            .sections-grid > section:last-child:nth-child(odd) .grid-cards {
                grid-template-columns: 1fr;
            }
            .profile-banner h1 {
                font-size: 1.45rem;
            }
            .nav-link {
                font-size: 0.78rem;
                padding: 0.35rem 0.6rem;
            }
            section {
                scroll-margin-top: 130px;
            }
        }

        .section-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem; border-bottom: 2px solid var(--border-color); padding-bottom: 0.5rem; flex-wrap: wrap; gap: 0.75rem; }
        .section-title { font-size: 1.15rem; font-weight: 700; color: var(--accent-cyan); display: flex; align-items: center; gap: 0.5rem; }
        
        .search-box { width: 100%; max-width: 280px; background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 10px; padding: 0.5rem 0.85rem; color: var(--text-main); font-size: 0.9rem; outline: none; }
        .search-box:focus { border-color: var(--accent-neon); }

        .grid-cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1rem; }
        .card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 12px; padding: 1rem; display: flex; flex-direction: column; justify-content: space-between; }
        .card-title { font-size: 0.98rem; font-weight: 700; color: var(--accent-neon); margin-bottom: 0.5rem; display: flex; justify-content: space-between; align-items: flex-start; }
        .card-body { color: var(--text-muted); font-size: 0.88rem; line-height: 1.6; margin-bottom: 1rem; white-space: pre-wrap; word-break: break-word; }
        .card-body-ltr { direction: ltr; text-align: left; color: var(--text-main); background: rgba(19, 28, 46, 0.7); padding: 0.85rem; border-radius: 8px; border-left: 4px solid var(--accent-cyan); }
        .card-body-bilingual { background: rgba(19, 28, 46, 0.7); padding: 0.85rem; border-radius: 8px; border-right: 4px solid var(--accent-cyan); color: var(--text-main); white-space: normal; }
        .block-ltr { direction: ltr; text-align: left; white-space: pre-wrap; word-break: break-word; line-height: 1.6; }
        .block-rtl { direction: rtl; text-align: right; white-space: pre-wrap; word-break: break-word; line-height: 1.65; }
        .block-sep { color: var(--text-muted); margin: 0.65rem 0; word-break: break-all; font-size: 0.8rem; }
        
        .script-box { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 14px; padding: 1.15rem; margin-bottom: 0; display: flex; flex-direction: column; justify-content: space-between; }
        .script-step-title { font-size: 1.02rem; font-weight: 700; color: var(--accent-neon); margin-bottom: 0.75rem; display: flex; align-items: center; gap: 0.5rem; border-bottom: 1px dashed var(--border-color); padding-bottom: 0.4rem; }
        .script-content { color: var(--text-main); font-size: 0.9rem; line-height: 1.75; white-space: pre-wrap; background: rgba(19, 28, 46, 0.7); padding: 0.9rem; border-radius: 8px; border-right: 4px solid var(--accent-cyan); margin-bottom: 0.75rem; word-break: break-word; }

        .btn-group { display: flex; gap: 0.5rem; flex-wrap: wrap; }
        .btn { background: rgba(0,255,204,0.1); color: var(--accent-neon); border: 1px solid rgba(0,255,204,0.3); padding: 0.4rem 0.8rem; border-radius: 6px; font-weight: 600; cursor: pointer; text-decoration: none; display: inline-flex; align-items: center; gap: 0.4rem; font-size: 0.85rem; transition: 0.3s; }
        .btn:hover { background: var(--accent-neon); color: var(--bg-primary); }
        .btn-cyan { background: rgba(0,210,255,0.1); color: var(--accent-cyan); border-color: rgba(0,210,255,0.3); }
        .btn-cyan:hover { background: var(--accent-cyan); color: var(--bg-primary); }

        .table-container { width: 100%; overflow-x: auto; background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 12px; }
        table { width: 100%; border-collapse: collapse; text-align: right; white-space: nowrap; }
        th, td { padding: 0.75rem 1rem; border-bottom: 1px solid var(--border-color); font-size: 0.9rem; vertical-align: middle; }
        td:nth-child(4) { white-space: normal; min-width: 260px; line-height: 1.5; }
        th { background: var(--bg-secondary); color: var(--accent-neon); font-weight: 700; }
        tr:hover { background: rgba(255,255,255,0.02); }

        /* القسم 2: Gxx 3.0 Supported Devices, Apps, and Countries/Regions */
        #gxx-compatibility {
            background: rgba(19, 28, 46, 0.45);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 1.25rem;
        }
        #gxx-compatibility .matrix-wrapper {
            direction: ltr;
            text-align: left;
            font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }
        #gxx-compatibility .matrix-toolbar {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 0.75rem;
            background: rgba(26, 38, 56, 0.7);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 0.8rem 1rem;
            margin-bottom: 1rem;
        }
        #gxx-compatibility .matrix-search-wrap {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            flex: 1 1 280px;
            flex-wrap: wrap;
        }
        #gxx-compatibility .matrix-search-input {
            flex: 1 1 220px;
            background: var(--bg-primary);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 0.5rem 0.85rem;
            color: var(--text-main);
            font-size: 0.9rem;
            outline: none;
        }
        #gxx-compatibility .matrix-search-input:focus {
            border-color: var(--accent-neon);
        }
        #gxx-compatibility .matrix-tabs {
            display: flex;
            flex-wrap: wrap;
            gap: 0.45rem;
            margin-bottom: 0.75rem;
        }
        #gxx-compatibility .matrix-tab-btn {
            background: rgba(26, 38, 56, 0.9);
            color: var(--text-main);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 0.4rem 0.85rem;
            font-size: 0.84rem;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s ease;
        }
        #gxx-compatibility .matrix-tab-btn:hover,
        #gxx-compatibility .matrix-tab-btn.active {
            background: rgba(0, 255, 204, 0.15);
            color: var(--accent-neon);
            border-color: var(--accent-neon);
        }
        #gxx-compatibility .matrix-chips {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 0.4rem;
            margin-bottom: 1rem;
        }
        #gxx-compatibility .chip-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-right: 0.25rem;
        }
        #gxx-compatibility .matrix-chip {
            background: rgba(0, 210, 255, 0.08);
            color: var(--accent-cyan);
            border: 1px solid rgba(0, 210, 255, 0.28);
            border-radius: 50px;
            padding: 0.22rem 0.65rem;
            font-size: 0.78rem;
            cursor: pointer;
            transition: 0.2s;
        }
        #gxx-compatibility .matrix-chip:hover {
            background: var(--accent-cyan);
            color: var(--bg-primary);
        }
        #gxx-compatibility .matrix-count {
            font-size: 0.82rem;
            color: var(--accent-neon);
            font-weight: 600;
        }
        #gxx-compatibility .matrix-heading {
            color: #38bdf8;
            border-bottom: 1px solid #1e2d4a;
            padding-bottom: 6px;
            margin: 1.25rem 0 0.75rem;
            font-size: 1.05rem;
            font-weight: 700;
        }
        #gxx-compatibility .matrix-table-wrap {
            width: 100%;
            overflow-x: auto;
            border: 1px solid #22d3ee;
            border-radius: 10px;
            margin-bottom: 1rem;
            background-color: #0e1626;
        }
        #gxx-compatibility table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            white-space: normal;
            font-size: 0.86rem;
        }
        #gxx-compatibility th {
            background-color: #0b2545;
            color: #67e8f9;
            border: 1px solid #1e3a5f;
            padding: 9px 12px;
            text-align: left;
            font-weight: 600;
            white-space: nowrap;
        }
        #gxx-compatibility td {
            border: 1px solid #1e2d4a;
            padding: 8px 12px;
            vertical-align: top;
            color: #f1f5f9;
            white-space: normal;
            line-height: 1.5;
            min-width: 0;
        }
        #gxx-compatibility tbody tr:nth-child(even) td {
            background-color: #131f36;
        }
        #gxx-compatibility .note-box {
            background-color: #0e1626;
            border-left: 4px solid #22d3ee;
            border-top: 1px solid #1e2d4a;
            border-right: 1px solid #1e2d4a;
            border-bottom: 1px solid #1e2d4a;
            border-radius: 6px;
            padding: 12px 16px;
            color: #cbd5e1;
            font-size: 0.88rem;
            margin: 0.75rem 0 1.25rem;
            line-height: 1.6;
        }
        #gxx-compatibility .note-box strong {
            color: #67e8f9;
        }
        #gxx-compatibility .no-results {
            display: none;
            text-align: center;
            padding: 1.25rem;
            background: var(--bg-card);
            border: 1px dashed var(--border-color);
            border-radius: 10px;
            color: var(--text-muted);
            margin-top: 0.5rem;
        }

        @media print {
            @page {
                size: A4 landscape;
                margin: 10mm;
            }
            * {
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }
            .top-nav, #backToMenuBtn, #toast, .search-box, .btn, .btn-group,
            #gxx-compatibility .matrix-toolbar, #gxx-compatibility .matrix-tabs, #gxx-compatibility .matrix-chips {
                display: none !important;
            }
            #gxx-compatibility .page-break {
                page-break-before: always;
                break-before: page;
            }
            tr {
                break-inside: avoid;
                page-break-inside: avoid;
            }
        }

        #backToMenuBtn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: var(--bg-card);
            color: var(--accent-neon);
            border: 1px solid var(--accent-neon);
            padding: 0.55rem 0.95rem;
            border-radius: 50px;
            font-weight: 700;
            font-size: 0.85rem;
            cursor: pointer;
            z-index: 9998;
            box-shadow: 0 4px 16px rgba(0, 255, 204, 0.25);
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            transition: 0.25s ease;
        }
        #backToMenuBtn:hover {
            background: var(--accent-neon);
            color: var(--bg-primary);
            transform: translateY(-2px);
        }

        #toast { position: fixed; bottom: 20px; left: 20px; background: var(--accent-emerald); color: #fff; padding: 0.6rem 1.2rem; border-radius: 8px; font-weight: 700; display: none; z-index: 9999; box-shadow: 0 4px 12px rgba(0,0,0,0.3); }
        footer { background: var(--bg-secondary); border-top: 1px solid var(--border-color); padding: 1.25rem; text-align: center; color: var(--text-muted); margin-top: 2.5rem; border-radius: 12px; }
        footer .signature { color: var(--accent-neon); font-weight: 700; font-size: 1rem; margin-top: 0.3rem; }
    </style>
</head>
<body>

    <div class="container">

        <div class="profile-banner" id="top-banner">
            <div class="badge-tag">@ahmadaliawaji</div>
            <h1>بروفايل وقاعدة المعرفة المدمجة <span>لهواوي و WEKNOW</span></h1>
            <p>منصة مركزية متكاملة تضم سيناريوهات مراكز الاتصال المعتمدة، نصوص KSA OB، خرائط المعارف، ومقالات استكشاف الأخطاء.</p>
        </div>

        <nav class="top-nav" id="top-menu" aria-label="التنقل السريع بين الأقسام">
            <a href="#knowledge" class="nav-link active" onclick="navigateToSection(event, 'knowledge', this)"><i class="fa-solid fa-book-bookmark"></i> خرائط المعرفة</a>
            <a href="#gxx-compatibility" class="nav-link" onclick="navigateToSection(event, 'gxx-compatibility', this)"><i class="fa-solid fa-table-list"></i> Gxx 3.0 Supported Devices, Apps &amp; Countries</a>
            <a href="#app-issues" class="nav-link" onclick="navigateToSection(event, 'app-issues', this)"><i class="fa-solid fa-screwdriver-wrench"></i> apps issues and related scripts</a>
            <a href="#iot-section" class="nav-link" onclick="navigateToSection(event, 'iot-section', this)"><i class="fa-solid fa-wifi"></i> IOT</a>
            <a href="#service-centers" class="nav-link" onclick="navigateToSection(event, 'service-centers', this)"><i class="fa-solid fa-location-dot"></i> مراكز الخدمة</a>
            <a href="#weknow-links" class="nav-link" onclick="navigateToSection(event, 'weknow-links', this)"><i class="fa-solid fa-book"></i> قاعدة المعرفة</a>
            <a href="#sms" class="nav-link" onclick="navigateToSection(event, 'sms', this)"><i class="fa-solid fa-comments"></i> قوالب SMS</a>
            <a href="#links" class="nav-link" onclick="navigateToSection(event, 'links', this)"><i class="fa-solid fa-link"></i> المراجع والروابط</a>
            <a href="#dear-notes" class="nav-link" onclick="navigateToSection(event, 'dear-notes', this)"><i class="fa-solid fa-envelope-open-text"></i> Dear customer</a>
            <a href="#consumer-links" class="nav-link" onclick="navigateToSection(event, 'consumer-links', this)"><i class="fa-solid fa-globe"></i> Vmall &amp; e-commerce</a>
            <a href="#scripts" class="nav-link" onclick="navigateToSection(event, 'scripts', this)"><i class="fa-solid fa-headset"></i> سيناريوهات الاتصال</a>
            <a href="#huawei-confirmation" class="nav-link" onclick="navigateToSection(event, 'huawei-confirmation', this)"><i class="fa-solid fa-shield-halved"></i> Huawei ID</a>
        </nav>

        <!-- 1- خرائط المعرفة وقاعدة WEKNOW الشاملة -->
        <section id="knowledge">
            <div class="section-header">
                <div class="section-title"><i class="fa-solid fa-book-bookmark"></i> خرائط المعرفة وقاعدة WEKNOW الشاملة</div>
                <input type="text" id="knowledgeSearch" class="search-box" placeholder="ابحث في قاعدة المعرفة..." onkeyup="filterTable('knowledgeTable', 'knowledgeSearch')">
            </div>
            <div class="table-container">
                <table id="knowledgeTable">
                    <thead>
                        <tr>
                            <th>المجال (Domain)</th>
                            <th>الفئة / السيناريو</th>
                            <th>معرف المعرفة (ID / ContextNo)</th>
                            <th>العنوان / الوصف</th>
                            <th>الرابط / الإجراء</th>
                        </tr>
                    </thead>
                    <tbody id="knowledgeBody"></tbody>
                </table>
            </div>
        </section>

        <!-- 2- Gxx 3.0 Supported Devices, Apps, and Countries/Regions -->
        <section id="gxx-compatibility">
            <div class="section-header">
                <div class="section-title"><i class="fa-solid fa-table-list"></i> Gxx 3.0 Supported Devices, Apps, and Countries/Regions</div>
                <div class="btn-group">
                    <button class="btn btn-cyan" type="button" onclick="window.print()"><i class="fa-solid fa-print"></i> Print / Save PDF</button>
                </div>
            </div>

            <div class="matrix-wrapper">
                <div class="matrix-toolbar">
                    <div class="matrix-search-wrap">
                        <input type="text" id="matrixSearch" class="matrix-search-input" placeholder="Search by country, device model, series, EMUI/HarmonyOS, or app..." oninput="filterMatrix()">
                        <button class="btn" type="button" onclick="clearMatrixSearch()"><i class="fa-solid fa-xmark"></i> Clear</button>
                    </div>
                    <span class="matrix-count" id="matrixCount">Showing all 40 entries</span>
                </div>

                <div class="matrix-tabs">
                    <button type="button" class="matrix-tab-btn active" onclick="setMatrixTab('all', this)">All Sections</button>
                    <button type="button" class="matrix-tab-btn" onclick="setMatrixTab('countries', this)">1. Countries &amp; Regions</button>
                    <button type="button" class="matrix-tab-btn" onclick="setMatrixTab('products', this)">2. Products &amp; Models</button>
                    <button type="button" class="matrix-tab-btn" onclick="setMatrixTab('apps', this)">3. Applicable Apps</button>
                </div>

                <div class="matrix-chips">
                    <span class="chip-label">Quick Filter:</span>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Saudi Arabia')">Saudi Arabia</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Pura')">Pura</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('MatePad')">MatePad</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('nova')">nova</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Mate')">Mate</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('WhatsApp')">WhatsApp</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Google')">Google</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Android Auto')">Android Auto</button>
                </div>

                <div id="matrix-block-countries">
                    <h3 class="matrix-heading">1. Applicable Countries and Regions</h3>
                    <div class="matrix-table-wrap">
                        <table id="table-countries">
                            <thead>
                                <tr>
                                    <th style="width: 18%;">Area</th>
                                    <th>Country/region</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td><strong>Middle East &amp; Africa</strong></td>
                                    <td>Saudi Arabia, South Africa, United Arab Emirates, Egypt, The Sultanate of Oman, The Kingdom of Bahrain, Qatar, Kuwait, Republic of Mauritius, Iraq, Morocco, Ghana, Tunisia, Jordan, Botswana, Lebanon, Yemen, Palestine, Pakistan</td>
                                </tr>
                                <tr>
                                    <td><strong>Asia Pacific</strong></td>
                                    <td>Malaysia, Philippines, Thailand, Hong Kong(China), Macao(China), Myanmar, Cambodia, Laos, Singapore, Indonesia, Vietnam, Bangladesh</td>
                                </tr>
                                <tr>
                                    <td><strong>Latin America</strong></td>
                                    <td>Mexico, Colombia, Costa Rica, Chile, Peru, Argentina, Guatemala, Paraguay, Brazil, Ecuador, Panama, Honduras, El Salvador, Dominican Republic, Bolivia, Uruguay</td>
                                </tr>
                                <tr>
                                    <td><strong>Eurasia</strong></td>
                                    <td>Russian Federation, Belarus, Kazakhstan, Uzbekistan, Mongolia, Azerbaijan</td>
                                </tr>
                                <tr>
                                    <td><strong>Europe</strong></td>
                                    <td>Turkey, Serbia, Romania, Bulgaria, Poland, Montenegro, Greece, Croatia, Slovenia, Czech Republic, Slovakia, Latvia, Estonia, Hungary, Moldova, Ireland, Austria, Switzerland, Finland, Bosnia-Herzegovina</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <div id="matrix-block-products">
                    <div class="page-break"></div>
                    <h3 class="matrix-heading">2. Applicable Products and Models</h3>
                    <div class="matrix-table-wrap">
                        <table id="table-products">
                            <thead>
                                <tr>
                                    <th style="width: 13%;">Applicable Product</th>
                                    <th style="width: 18%;">Applicable System Version</th>
                                    <th style="width: 16%;">Series</th>
                                    <th>Applicable Models</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Pura 90 series</td><td>HUAWEI Pura 90s Pro, HUAWEI Pura 90s Pro Max</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Pura 80 series</td><td>HUAWEI Pura 80, HUAWEI Pura 80 Pro, HUAWEI Pura 80 Ultra</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Pura 70 series</td><td>HUAWEI Pura 70, HUAWEI Pura 70 Pro, HUAWEI Pura 70 Ultra</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>P60 series</td><td>HUAWEI P60, HUAWEI P60 Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>P50 series</td><td>HUAWEI P50, HUAWEI P50 Pro, HUAWEI P50 Pocket</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Mate 50 series</td><td>HUAWEI Mate 50 Pro, HUAWEI Mate 50</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Mate 80 series</td><td>HUAWEI Mate 80, HUAWEI Mate 80 Pro, HUAWEI Mate 80 Pro Max</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Mate X series</td><td>HUAWEI Mate X3, HUAWEI Mate Xs 2, HUAWEI Mate X6, HUAWEI Mate XT, HUAWEI Mate X7</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 12 series</td><td>HUAWEI nova 12i, HUAWEI nova 12 SE, HUAWEI nova 12s</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 11 series</td><td>HUAWEI nova 11, HUAWEI nova 11i, HUAWEI nova 11 Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 13 series</td><td>HUAWEI nova 13, HUAWEI nova 13i, HUAWEI nova 13 Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 14 series</td><td>HUAWEI nova 14, HUAWEI nova 14i, HUAWEI nova 14 Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 15 series</td><td>HUAWEI nova 15, HUAWEI nova 15 pro, HUAWEI nova 15 max</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 16 series</td><td>HUAWEI nova 16s, HUAWEI nova 16s Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova Y series</td><td>HUAWEI nova Y91, HUAWEI nova Y72S, HUAWEI nova Y63</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 12.0</td><td>nova Y series</td><td>HUAWEI nova Y74/ Y74S, HUAWEI nova Y73</td></tr>
                                <tr><td>Tablet</td><td>HarmonyOS 4.0 and above</td><td>MatePad series</td><td>HUAWEI MatePad 11.5"S (Tagore), HUAWEI MatePad 12 X (Banksy), HUAWEI MatePad 11.5'' 2024 (BartokR), HUAWEI MatePad 11.5 2025 (Taoxingzhi), HUAWEI MatePad 11'' 2023 (DebussyR), HUAWEI MatePad 11.5"S (salinger), HUAWEI MatePad 12 X (laurent), HUAWEI MatePad mini (Mclaren), HUAWEI MatePad Air 12-inch(Wooki)</td></tr>
                                <tr><td>Tablet</td><td>HarmonyOS 2.0</td><td>MatePad SE series</td><td>HUAWEI MatePad SE 11"2024 (Agassi6), HUAWEI MatePad SE 11" Kids Edition (Agassi6)</td></tr>
                                <tr><td>Tablet</td><td>HarmonyOS 4.0 and above</td><td>MatePad Pro series</td><td>HUAWEI MatePad Pro 12.2'' 2024 (Miro), HUAWEI MatePad Pro 13.2'' 2025 (Weber), HUAWEI MatePad Pro 12.2'' 2025 (Morandi), HUAWEI MatePad Pro 13.2'' 2023 (Poincare), HUAWEI MatePad Pro 13.2" (2026) (Gellmann)</td></tr>
                            </tbody>
                        </table>
                    </div>

                    <div class="note-box">
                        <strong>Note:</strong> Starting from January 1, 2025, all newly launched models will support Gxx3.0. The specific applicable models and release time are subject to this knowledge update. The specific applicable models may vary by country and region.
                    </div>
                </div>

                <div id="matrix-block-apps">
                    <div class="page-break"></div>
                    <h3 class="matrix-heading">3. Applicable Apps</h3>
                    <div class="matrix-table-wrap">
                        <table id="table-apps">
                            <thead>
                                <tr>
                                    <th style="width: 22%;">App Category</th>
                                    <th>App name</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr><td><strong>Communication</strong></td><td>Gmail, Chrome, Messenger, WhatsApp Messenger, WhatsApp Business, Discord: Talk, Chat &amp; Hang Out, Google Meet</td></tr>
                                <tr><td><strong>Social</strong></td><td>Facebook, Facebook Lite, Instagram, Reddit, X, Threads</td></tr>
                                <tr><td><strong>Lifestyle</strong></td><td>Pinterest</td></tr>
                                <tr><td><strong>Maps &amp; Navigation</strong></td><td>Waze Navigation &amp; Live Traffic</td></tr>
                                <tr><td><strong>Music &amp; Audio</strong></td><td>Spotify, YouTube Music, Shazam, SoundCloud</td></tr>
                                <tr><td><strong>Video Players &amp; Editors</strong></td><td>YouTube</td></tr>
                                <tr><td><strong>Entertainment</strong></td><td>YouTube Kids, Twitch, Amazon Prime Video, Disney+(For Philippines), Disney+(For Global), Disney+(For MEA)</td></tr>
                                <tr><td><strong>Tools</strong></td><td>Gboard, Google, Dropbox, Steam, Google Home, Uber</td></tr>
                                <tr><td><strong>Productivity</strong></td><td>Google Calendar, Google Sheets, Google Docs, Google Slides, Google Drive, Google One</td></tr>
                                <tr><td><strong>Education</strong></td><td>Google Classroom</td></tr>
                                <tr><td><strong>News &amp; Magazines</strong></td><td>Google News</td></tr>
                                <tr><td><strong>Travel &amp; Local</strong></td><td>Google Maps, Google Earth</td></tr>
                                <tr><td><strong>Photography</strong></td><td>Google Photos</td></tr>
                                <tr><td><strong>Business</strong></td><td>Zoom, LinkedIn</td></tr>
                                <tr><td><strong>Shopping</strong></td><td>Amazon Shopping</td></tr>
                                <tr><td><strong>Auto &amp; Vehicles</strong></td><td>Android Auto (Note: Currently, this APP is supported by limited models, check via App availability tool)</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <div class="no-results" id="matrixNoResults">
                    No matching entries found. Try another keyword or click <strong>Clear</strong>.
                </div>
            </div>
        </section>

        <div class="sections-grid">

            <!-- 3- apps issues and related scripts -->
            <section id="app-issues">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-screwdriver-wrench"></i> apps issues and related scripts</div>
                    <input type="text" id="appIssuesSearch" class="search-box" placeholder="ابحث في التطبيقات والحلول..." onkeyup="filterCards('appIssuesGrid', 'appIssuesSearch')">
                </div>
                <div class="grid-cards" id="appIssuesGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">[Knowledge Collection] Top Apps FAQs for Gxx 3.0</div>
                            <div class="card-body">Gxx top apps and related issues
https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">MicroG Setup</div>
                            <div class="card-body card-body-bilingual" id="app-issue-microg"><div class="block-ltr">MicroG Setup:
- Clear Cache, Clear Data, Force stop, Uninstall all google apps
- Clear Cache, Clear Data, Force stop, Uninstall MicroG services and companion
- Clear Cache, Clear Data, Force stop, Uninsatll Gbox
- Reinstall Google from AG along with microG
- Settings, Apps, Apps, Microg services, Allow all permissions, Microg companion, allow all permissions, then Google, allow all permissions,
- Enter Google sign in with google account,
- Enter AG download Gbox allow all permissions ( Location all time ) , ( Draw over other apps ''ON'' And Write system settings ''ON'' )
- Enter Gbox sign in with google account in google play store</div><div class="block-sep">--------------------------------------------------------------------------------</div><div class="block-rtl">إعداد MicroG:
- قم بمسح ذاكرة التخزين المؤقت (Cache)، ومسح البيانات (Data)، وإيقاف التطبيق قسرياً (Force stop)، ثم إلغاء تثبيت جميع تطبيقات Google.
- قم بمسح ذاكرة التخزين المؤقت، ومسح البيانات، وإيقاف التطبيق قسرياً، ثم إلغاء تثبيت خدمات MicroG وتطبيق MicroG Companion.
- قم بمسح ذاكرة التخزين المؤقت، ومسح البيانات، وإيقاف التطبيق قسرياً، ثم إلغاء تثبيت تطبيق Gbox.
- أعد تثبيت Google وMicroG من خلال متجر AG.
- انتقل إلى الإعدادات > التطبيقات > التطبيقات، ثم امنح جميع الأذونات لكل من: خدمات MicroG (MicroG services)، وتطبيق MicroG Companion، وتطبيق Google.
- افتح تطبيق Google وسجّل الدخول باستخدام حساب Google الخاص بك.
- حمّل تطبيق Gbox من متجر AG وامنحه جميع الأذونات المطلوبة (بما في ذلك الوصول إلى الموقع "طوال الوقت")، وفعّل خياري "الظهور فوق التطبيقات الأخرى" (Draw over other apps) و"تعديل إعدادات النظام" (Write system settings).
- افتح تطبيق Gbox وسجّل الدخول باستخدام حساب Google الخاص بك عبر متجر Google Play.</div></div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('app-issue-microg')"><i class="fa-regular fa-copy"></i> نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">Mada</div>
                            <div class="card-body card-body-ltr" id="app-issue-mada">1- Settings > Apps & Services > Apps > Mada Pay > Storage > Clear cash and data > Force Stop > Uninstall
2- Install it again from AG
3- From AG > Me > Cleanup > Junk files (Cleanup)
4- Then AG > Me > Uninstall apps > Select Mada Pay > Uninstall
5- Re-install it again from AG.
6- Open the app activate the requested permissions then close the app from the background.
7- Settings > Search NFC > Make Mada Pay as a default app.
8- Settings > Apps & Services > Apps > Find micro G’s and Mada Pay > Allow all permissions, More permissions, and ADVANCED on each required application.
9- Settings > Apps & Services > Apps > 4 dots on the top corner > Special Access > Battery Optimization> All Apps > Mada Pay > Don't allow
10- Settings > Special Access > Unrestricted data access > Mada Pay > Allow
11- Check the location and NFC to be active from the control panel.
12- Disable NFC and enable it again</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('app-issue-mada')"><i class="fa-regular fa-copy"></i> نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">App template</div>
                            <div class="card-body card-body-ltr" id="app-issue-template">App name:
Issue description:
Download source:
App version:
AG version:
Gbox version:
MicroG service version:
HMS Core version:
Device Model:
Build number:
Security version:</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('app-issue-template')"><i class="fa-regular fa-copy"></i> نسخ القالب</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">مشكلة الإصدار الرسمي للتطبيق What’s App في أجهزة HMS</div>
                            <div class="card-body">تعليمات وحلول استكشاف الأخطاء وإصلاحها لتطبيق واتساب الرسمي ونقل المحادثات في أجهزة HMS.</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059205" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059205')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">كيف أنقل سجل محادثات واتساب إلى هاتف جديد؟</div>
                            <div class="card-body">شرح تفصيلي حول نقل بيانات وسجل دردشة WhatsApp للأجهزة الجديدة ضمن دعم التطبيقات.</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16061836" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16061836')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">نسيت كلمة مرور الدفع ضمن التطبيقات (In-App Payment)</div>
                            <div class="card-body">دعم المستخدمين في استعادة وإعادة ضبط كلمة مرور المدفوعات داخل التطبيقات.</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16071891" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16071891')">نسخ</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 4- IOT -->
            <section id="iot-section">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-wifi"></i> IOT</div>
                    <input type="text" id="iotSearch" class="search-box" placeholder="ابحث في IOT..." onkeyup="filterCards('iotGrid', 'iotSearch')">
                </div>
                <div class="grid-cards" id="iotGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">AX3 configure</div>
                            <div class="card-body card-body-bilingual" id="iot-ax3"><div class="block-ltr">first reset the AX3 - go to settings - WIFI - choose the Huawei Wi-Fi that appears - a page will pop up - agree to all - Choose WI-FI Extend Now it will scan the networks available. connect it to your main modem Choose the network name of your Main modem, enter your Main modem Password, Then Press Next. Change the login password of the Extender Login page, Completed, now it's working as an extender.</div><div class="block-sep">--------------------------------------------------------------------------------</div><div class="block-rtl">ابدأ بإعادة ضبط جهاز AX3، ثم انتقل إلى الإعدادات (Settings) واختر شبكة "Huawei Wi-Fi" التي تظهر أمامك. ستنبثق صفحة؛ وافق على جميع الشروط، ثم اختر خيار "توسيع نطاق الواي فاي" (Wi-Fi Extend). سيقوم الجهاز بالبحث عن الشبكات المتاحة؛ اختر اسم شبكة المودم الرئيسي الخاص بك، وأدخل كلمة المرور الخاصة به، ثم اضغط على "التالي" (Next). بعد ذلك، قم بتغيير كلمة المرور الخاصة بصفحة تسجيل الدخول لجهاز توسيع النطاق (Extender). وبذلك تكتمل العملية، ويصبح الجهاز يعمل كموسع لنطاق الشبكة.</div></div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('iot-ax3')"><i class="fa-regular fa-copy"></i> نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">MESH 3 Configuration via cable</div>
                            <div class="card-body card-body-bilingual" id="iot-mesh3"><div class="block-ltr">First, plug the first mesh device into power near the main modem. Do a reset. Then, connect the mesh to the modem using an Ethernet cable and wait until the light turns solid blue.
After that, take the second mesh device, plug it into power, and do a reset near the first mesh. Wait for about two minutes, the first mesh will start blinking blue. Press the “H” button on the first mesh and wait, the second mesh will start blinking red. Wait until both turn solid blue.
follow the same steps for the third mesh device.</div><div class="block-sep">----------------------------------------------------------------------------------</div><div class="block-rtl">إعداد نظام MESH 3 باستخدام الكابل

ابدأ بتوصيل جهاز MESH الأول بمصدر طاقة بالقرب من المودم الرئيسي، ثم قم بإجراء عملية إعادة ضبط (Reset) للجهاز. بعد ذلك، صل جهاز MESH بالمودم باستخدام كابل إيثرنت (Ethernet) وانتظر حتى يتحول لون المؤشر الضوئي إلى الأزرق الثابت.
بعد ذلك، أحضر جهاز MESH الثاني، وقم بتوصيله بمصدر طاقة، وأجرِ له عملية إعادة ضبط بالقرب من الجهاز الأول. انتظر لمدة دقيقتين تقريباً؛ سيبدأ مؤشر الجهاز الأول في الوميض باللون الأزرق. اضغط على الزر "H" الموجود في الجهاز الأول وانتظر؛ سيبدأ مؤشر الجهاز الثاني في الوميض باللون الأحمر. انتظر حتى يتحول لون المؤشر في كلا الجهازين إلى الأزرق الثابت.
كرر الخطوات نفسها مع جهاز MESH الثالث.</div></div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('iot-mesh3')"><i class="fa-regular fa-copy"></i> نسخ النص</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 5- مراكز الخدمة -->
            <section id="service-centers">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-location-dot"></i> مراكز الخدمة</div>
                    <input type="text" id="centersSearch" class="search-box" placeholder="ابحث بالمدينة أو اسم المركز..." onkeyup="filterCards('centersGrid', 'centersSearch')">
                </div>
                <div class="grid-cards" id="centersGrid"></div>
            </section>

            <!-- 6- قاعدة المعرفة -->
            <section id="weknow-links">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-book"></i> قاعدة المعرفة</div>
                    <input type="text" id="weknowSearch" class="search-box" placeholder="ابحث في قاعدة المعرفة..." onkeyup="filterCards('weknowGrid', 'weknowSearch')">
                </div>
                <div class="grid-cards" id="weknowGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">[Knowledge Collection] Top Apps FAQs for Gxx 3.0</div>
                            <div class="card-body">Gxx top apps and related issues
https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">[TS] لا يمكن للموجّه من هواوي الوصول إلى الإنترنت</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16064936</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16064936" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16064936')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">[TS] My HUAWEI laptop cannot be charged</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16066827</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16066827" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16066827')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">[TS] فشل استعادة البيانات من النسخة الاحتياطية السحابية</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16059345</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16059345" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16059345')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">[TS] تسمع أصوات ضوضاء أو جودة صوت سيئة بالسماعات</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059333</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059333" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059333')">نسخ</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 7- قوالب رسائل SMS وتقييم الأداء -->
            <section id="sms">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-comments"></i> قوالب رسائل SMS وتقييم الأداء</div>
                    <input type="text" id="smsSearch" class="search-box" placeholder="ابحث في القوالب..." onkeyup="filterCards('smsGrid', 'smsSearch')">
                </div>
                <div class="grid-cards" id="smsGrid"></div>
            </section>

            <!-- 8- المراجع والروابط -->
            <section id="links">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-link"></i> المراجع والروابط</div>
                    <input type="text" id="linksSearch" class="search-box" placeholder="ابحث في الروابط..." onkeyup="filterCards('linksGrid', 'linksSearch')">
                </div>
                <div class="grid-cards" id="linksGrid"></div>
            </section>

            <!-- 9- Dear customer -->
            <section id="dear-notes">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-envelope-open-text"></i> Dear customer</div>
                    <input type="text" id="dearSearch" class="search-box" placeholder="ابحث في Dear customer..." onkeyup="filterCards('dearGrid', 'dearSearch')">
                </div>
                <div class="grid-cards" id="dearGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">نص تقييم أداء الموظف عبر الرسائل القصيرة (عربي)</div>
                            <div class="card-body">عزيزنا العميل / عميلنا العزيز... بعد انتهاء المكالمة ستصلك رسالة نصية لتقييم أدائي معك...</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('script-text-3')">نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">نص تقييم أداء الموظف عبر الرسائل القصيرة (English - Dear)</div>
                            <div class="card-body">Dear customer, At the end of the call, you will receive an SMS asking you to rate my performance...</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('script-text-4')">نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">رسالة متابعة مكالمة فائتة</div>
                            <div class="card-body">عميلنا العزيز، الرجاء العلم انه قد حاولنا اللإتصال بكم ولكن لم يتم التجاوب. سيتم الاتصال مره اخرى خلال الساعات القادمه... Dear Customer, Please note that we tried to contact you...</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('sms-رسالة متابعة مكالمة فائتة')">نسخ القالب</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">رسالة استبيان الرضا (NPS)</div>
                            <div class="card-body">عزيزنا عميل هواوي السعودية يُرجى العثور على خطوات تفعيل الإشعارات الخاصة بالاستبيان...</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('sms-رسالة استبيان الرضا (NPS)')">نسخ القالب</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 10- Vmall & e-commerce -->
            <section id="consumer-links">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-globe"></i> Vmall &amp; e-commerce</div>
                    <input type="text" id="consumerSearch" class="search-box" placeholder="ابحث في Vmall &amp; e-commerce..." onkeyup="filterCards('consumerGrid', 'consumerSearch')">
                </div>
                <div class="grid-cards" id="consumerGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">مرجع مكونات الصيانة (TKB)</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00750250</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00750250" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00750250')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">متجر هواوي الرسمي KSA</div>
                            <div class="card-body">https://consumer.huawei.com/sa/</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer.huawei.com/sa/" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer.huawei.com/sa/')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">عروض الأجهزة الصوتية</div>
                            <div class="card-body">https://consumer.huawei.com/sa/offer/huawei-audio/freebuds-se-3-buy/</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer.huawei.com/sa/offer/huawei-audio/freebuds-se-3-buy/" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer.huawei.com/sa/offer/huawei-audio/freebuds-se-3-buy/')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">استعلام ضمان الأجهزة</div>
                            <div class="card-body">https://consumer.huawei.com/sa/support/warranty-query/</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer.huawei.com/sa/support/warranty-query/" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer.huawei.com/sa/support/warranty-query/')">نسخ</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 11- سيناريوهات مراكز الاتصال ونصوص التعامل مع المشكلات التقنية (100% KSA OB Script) -->
            <section id="scripts">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-headset"></i> سيناريوهات مراكز الاتصال ونصوص التعامل مع المشكلات التقنية (100% KSA OB Script)</div>
                    <input type="text" id="scriptSearch" class="search-box" placeholder="ابحث في النصوص والسيناريوهات..." onkeyup="filterCards('scriptsGrid', 'scriptSearch')">
                </div>
                <div id="scriptsGrid" class="grid-cards"></div>
            </section>

            <!-- 12- Huawei ID -->
            <section id="huawei-confirmation">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-shield-halved"></i> Huawei ID</div>
                </div>
                <div class="script-box">
                    <div>
                        <div class="script-step-title"><i class="fa-solid fa-circle-check" style="color:var(--accent-neon);"></i> تعليمات وتأكيد العميل (Huawei Account Reset)</div>
                        <div class="script-content" id="huawei-conf-text">عزيزي العميل قم بالتأكيد على التالي:
- I confirmed I'm the owner (              055555                 ): Yes 
- I apply initialize password of Huawei account 
- Are you aware of the risk initialize password of Huawei account?  Yes 
- Do you agree Huawei to initialize password of Huawei account?  Yes</div>
                    </div>
                    <div class="btn-group">
                        <button class="btn" onclick="copyElementText('huawei-conf-text')">نسخ النص</button>
                    </div>
                </div>
            </section>

        </div>
    </div>

    <footer>
        <p>جميع الحقوق محفوظة © 2026 - نظام إدارة المعرفة وخدمة العملاء</p>
        <div class="signature">Designed by Ahmed Awaji (@ahmadaliawaji)</div>
    </footer>

    <button id="backToMenuBtn" onclick="scrollToMenu()" title="العودة إلى قائمة التنقل">
        <i class="fa-solid fa-arrow-up"></i> القائمة
    </button>

    <div id="toast">تم النسخ بنجاح!</div>

    <script>
        const scriptsData = [
            {
                title: "Unboxing Script",
                desc: "نص الترحيب والتحقق من العميل VIP وتحديد الغرض من المكالمة.",
                text: "• مرحبًا، معك [اسمك] من خدمة عملاء كبار الشخصيات (VIP) في هواوي. هل أتحدث مع السيد/السيدة [اسم العميل]؟\n• شكرا لاختيارك منتجات هواوي. لضمان حصولك على أفضل تجربة ممكنة مع منتجك الجديد، هل يمكنك تخصيص خمس دقائق لمشاركتنا ملاحظاتك وطرح أي أسئلة قد تكون لديك؟\n° [إذا كان الجواب نعم]: شكرًا لك. يرجى العلم أن هذه المكالمة قد تكون مسجلة لأغراض الجودة والتدريب لمساعدتنا في خدمتك بشكل أفضل.\n° [إذا كان الجواب لا]: أتفهم ذلك تمامًا. هل هناك وقت أنسب يمكننا التواصل معك فيه؟ (لا مشكلة على الإطلاق. شكرًا لوقتك، وسنحاول الاتصال بك في وقت أكثر ملائمة.)\n° [إذا أصر على الرفض]: انتقل إلى نص إنهاء المكالمة: \"شكرًا لوقتك ...\""
            },
            {
                title: "2. تفاعل المكالمة والتعامل مع المشكلات التقنية",
                desc: "سيناريو التعامل مع المشاكل التقنية والرجوع لقاعدة المعرفة APCC.",
                text: "• رائع. نحن نسعى دائمًا للتحسين المستمر، وملاحظات العملاء الكرام مثلك تعتبر في غاية الأهمية بالنسبة لنا.\n• للبدء، لدي بضعة أسئلة سريعة:\n• أثناء استخدامك للجهاز أو التطبيقات، هل واجهت أي مشاكل؟ هل هناك أي شيء يمكنني مساعدتك فيه اليوم؟\n• [إذا ذكر العميل مشكلة]: شكرًا لمشاركتك ذلك. اسمح لي بمساعدتك في إيجاد حل مناسب.\n(ملاحظة هامة: أجب على الأسئلة بناء على قاعدة المعرفة؛ إذا تعذر الحل، قم بتصعيد الأمر فورا وفقًا لعملية تصعيد معالجة المشكلات [APCC]: en-us16046267)\n• [إذا لم تكن هناك مشاكل أو بعد حل المشكلة]: نحن نقدّر دعمك وملاحظاتك بصدق!"
            },
            {
                title: "3. نهاية المكالمة وتوجيه الاستبيان",
                desc: "نصوص إنهاء المكالمة، استبيان MyHUAWEI، ورابط الواتساب الرسمي.",
                text: "• شكرا لدعمك المستمر لمنتجات هواوي! سيقوم تطبيق MyHUAWEI بإرسال استبيان قصير إلى جهازك خلال الأيام القليلة القادمة، ويسعدنا جدًا سماع ملاحظاتك القيمة.\n• هل هناك أي شيء آخر يمكنني مساعدتك به اليوم؟\n° [إذا كانت هناك أسئلة إضافية]: قدم حلولا أساسية للمشكلات أو قم بتصعيد الطلب للحصول على الدعم إذا لزم الأمر.\n° [إذا لم تكن هناك أسئلة إضافية]: قد تتلقى استبيانا خلال اليومين القادمين لقياس مستوى رضاك عن المنتج والخدمة على مقياس من 1 الى 10 حيث يمثل 1 غير راض تماما و10 راض تماما إذا كنت راضيًا تمامًا عن تجربتك، سنكون سعداء جدًا إذا منحتنا تقييم 10، حيث يعكس ذلك رضاك التام عن الخدمة المقدمة. شكرًا لك، ونتمنى لك يومًا سعيدًا. شكرًا لك على دعم هواوي!\n\n🔗 رابط واتساب الرسمي لهواوي:\nhttps://wa.me/966122605555"
            },
            {
                title: "4. نص تقييم أداء الموظف عبر الرسائل القصيرة (عربي)",
                desc: "الرسالة النصية التي تصل للعميل لتقييم أداء ممثل خدمة العملاء.",
                text: "عميلنا العزيز\n\nبعد انتهاء المكالمة ستصلك رسالة نصية لتقييم أدائي معك خلال المكالمة.\n\nيسعدني معرفة إذا تم حل مشكلتك، ومدى رضاك عن مستوى الخدمة المقدمة من جانبي.\n\nأود التوضيح أن التقييم يخص أدائى الشخصى كموظف خدمة عملاء فقط، ولا يتعلق بتقييم الشركة.\n\nأقدر دعمك وتعاونك من خلال:\n• اختيار 5 نجوم إذا كنت راضياً عن أدائي والخدمة التي قدمتها لك خلال المكالمة.\n• اختيار نعم إذا قمت بحل مشكلتك.\n\nشكراً لوقتك وثقتك، وأتمنى أن أكون قد وفقت في تقديم تجربه وخدمة مميزة لك."
            },
            {
                title: "5. نص تقييم أداء الموظف عبر الرسائل القصيرة (English)",
                desc: "Customer SMS performance rating text script.",
                text: "Dear customer,\n\nAt the end of the call, you will receive an SMS asking you to rate my performance during the call.\n\nI would appreciate your feedback on whether your issue has been resolved and how satisfied you are with the service I provided.\n\nPlease note that the rating is intended to evaluate my individual performance as a Customer Service Representative only and does not reflect the company's overall rating.\n\nI appreciate your support by:\n• Selecting 5 stars if you are satisfied with my performance and the service provided.\n• Selecting 'Yes' if I resolved your issue.\n\nThank you for your time, trust, and support."
            },
            {
                title: "6. السكريبت لعميل جهازه (EOS = خارج الخدمة = تجاوز إنتاجه 5 سنوات)",
                desc: "مع التركيز على اتباع السكريبت في هذه الحالة (عربي + English).",
                text: `نعتذر لك عن الإزعاج، ونود إحاطتك علماً بأن جهازك قد تجاوز خمس سنوات منذ تاريخ طرحه في الأسواق، ووفقاً للأنظمة واللوائح المعتمدة من وزارة التجارة، لم تعد قطع الغيار الخاصة بهذا الطراز متوفرة، مما يتعذر معه تقديم خدمة الإصلاح المطلوبة.

وانطلاقاً من حرصنا على رضاك وتقديراً لثقتك بنا، يسعدنا تقديم كوبون خصم خاص لك، يمكنك الاستفادة منه عند شراء جهاز جديد.

نشكرك على تفهمك، ونؤكد حرصنا الدائم على تقديم أفضل الحلول والخدمات التي تلبي تطلعاتك.
————————————————
We sincerely apologize for the inconvenience.

We would like to inform you that your device has exceeded five years since its initial release in the market. In accordance with the applicable regulations and guidelines of the Ministry of Commerce, spare parts for this model are no longer available, making it impossible for us to proceed with the requested repair.

As part of our commitment to your satisfaction and in appreciation of your trust in us, we are pleased to offer you a special discount coupon that you can redeem when purchasing a new device.

Thank you for your understanding. We remain committed to providing you with the best possible solutions and services to meet your expectations.`
            }
        ];

        const knowledgeData = [
            { domain: "MEA", category: "Smartphones & Tablets", id: "ar-eg-map15996444", title: "خريطة المعارف في مجال المنتج - الهواتف الذكية والأجهزة اللوحية [MEA]", url: "" },
            { domain: "MEA", category: "Wearables", id: "ar-eg-map15996462", title: "خريطة المعارف في مجال المنتج - الأجهزة القابلة للإرتداء [MEA]", url: "" },
            { domain: "MEA", category: "Audio", id: "ar-eg-map15996566", title: "خريطة المعارف في مجال المنتج - المنتجات الصوتية [MEA]", url: "" },
            { domain: "MEA", category: "PC", id: "ar-eg-map15996461", title: "خريطة المعارف في مجال المنتج - الحاسبات الشخصية [MEA]", url: "" },
            { domain: "MEA", category: "Cloud Service", id: "ar-eg-map15996610", title: "خريطة المعارف مجال الخدمة السحابية [MEA]", url: "" },
            { domain: "MEA", category: "Router/MBB", id: "ar-eg-map15996581", title: "خريطة المعرفة بالمنتج - الموجّهات ومنتجات MBB [MEA]", url: "" },
            { domain: "IOT", category: "Wi-Fi channels", id: "en-us15806351", title: "How do I optimize my Wi-Fi channels of my HUAWEI router", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15806351" },
            { domain: "Phone & Tablet", category: "Wi-Fi network", id: "en-us00409842", title: "Unable to access the Internet after connecting my HUAWEI phone/tablet to a Wi-Fi network", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00409842" },
            { domain: "Wearable", category: "Workout route", id: "en-us15856822", title: "Workout route syncing to your HUAWEI watch", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15856822" },
            { domain: "Phone", category: "Mobile Data", id: "en-us00459970", title: "My phone still consumes mobile data when connected to a Wi-Fi network", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00459970" },
            { domain: "Phone & Tablet", category: "Multi-Screen Collaboration", id: "en-us00780307", title: "Unable to use Multi-Screen Collaboration and wireless projection at the same time on my HUAWEI tablet", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00780307" },
            { domain: "Audio", category: "Gesture-based volume adjustment", id: "en-us16057799", title: "Gesture-based volume adjustment on HUAWEI FreeBuds SE 4 ANC", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16057799" },
            { domain: "Cloud service", category: "Find Device", id: "en-us15594227", title: "How to Erase Data in Find Device", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15594227" },
            { domain: "Wearable", category: "Bluetooth", id: "en-us15808227", title: "What is the effective Bluetooth connection range of the wearable device?", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15808227" },
            { domain: "Phone", category: "WhatsApp", id: "en-us15960288", title: "[Operation Guide] Cannot log in to WhatsApp and get an error “You need the official WhatsApp to use this account”", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15960288" },
            { domain: "Phone", category: "WhatsApp", id: "en-us15997193", title: "[Common Reply] Cannot log in to WhatsApp and get an error “You need the official WhatsApp to use this account”", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15997193" },
            { domain: "Router", category: "Arabic", id: "ar-eg16064936", title: "[TS] لا يمكن للموجّه من هواوي الوصول إلى الإنترنت", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16064936" },
            { domain: "PC", category: "Arabic", id: "ar-eg16066827", title: "[TS] لا يمكن شحن حاسوبي المحمول من هواوي", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16066827" },
            { domain: "Cloud Service", category: "Arabic", id: "ar-eg16059345", title: "[TS] فشل استعادة البيانات من النسخ الاحتياطي للسحابة", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059345" },
            { domain: "Cloud Service", category: "Arabic", id: "ar-eg16071891", title: "نسيت كلمة مرور الدفع ضمن التطبيقات", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16071891" },
            { domain: "Smartphones & Tablets", category: "Arabic", id: "ar-eg16059205", title: "مشكلة الإصدار الرسمي للتطبيق What’s App في أجهزة HMS", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059205" },
            { domain: "Smartphones & Tablets", category: "Arabic", id: "ar-eg16059349", title: "[TS] فشل استعادة البيانات باستخدام HiSuite", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059349" },
            { domain: "Smartphones & Tablets", category: "Arabic", id: "ar-eg16061836", title: "[TS] كيف أنقل سجل محادثات واتساب إلى هاتف جديد؟", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16061836" }
        ];

        const linksData = [
            { title: "مرجع مكونات الصيانة (TKB)", desc: "رابط مباشر لمعرفة قطع الغيار ومكونات الصيانة الرسمية.", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00750250" },
            { title: "متجر هواوي الرسمي KSA", desc: "المتجر الإلكتروني الرسمي لمنتجات هواوي في المملكة.", url: "https://consumer.huawei.com/sa/" },
            { title: "عروض الأجهزة الصوتية", desc: "صفحة عروض وحزم المنتجات الصوتية وسماعات FreeBuds.", url: "https://consumer.huawei.com/sa/offer/huawei-audio/freebuds-se-3-buy/" },
            { title: "استعلام ضمان الأجهزة", desc: "رابط رسمي للتحقق من حالة وسريان ضمان أجهزة هواوي.", url: "https://consumer.huawei.com/sa/support/warranty-query/" },
            { title: "رابط واتساب الرسمي لدعم هواوي", desc: "التواصل السريع مع المساعد عبر واتساب الرسمي.", url: "https://wa.me/966122605555" }
        ];

        const serviceCentersData = [
            {
                title: "مركز خدمة عملاء هواوي المعتمد - الرياض (واجهة روشن)",
                url: "https://maps.app.goo.gl/5fUfFmmf1xEULt8t7",
                body: `عميلنا العزيز،
يمكنك زيارة مركز خدمة عملاء هواوي المعتمد بالرياض - واجهة روشن بوابة 4، شارع المطار
ساعات العمل: الاحد إلى السبت من الساعة 10:00 صباحا حتى الساعة 10 مساء
والجمعة من الساعة 2:00 مساء حتى الساعة 10 مساء
----------------------------------------------------------------------------------
Dear customer, you can visit the nearest customer service centre at (Huawei Authorised Customer Service Centre Riyadh, Roshan Front). Opening hours: (Saturday–Thursday 10:00AM–10:00PM) (Friday: 10:00AM–2:00PM)
Best regards, Huawei Customer Service 8001220888`,
                fullText: `عميلنا العزيز، 
يمكنك زيارة مركز خدمة عملاء هواوي المعتمد بالرياض - واجهة روشن بوابة 4، شارع المطار
ساعات العمل:  الاحد إلى السبت من الساعة 10:00 صباحا حتى الساعة 10 مساء
 والجمعة من الساعة 2:00 مساء حتى الساعة 10 مساء
----------------------------------------------------------------------------------
Dear customer, you can visit the nearest customer service centre at (Huawei Authorised Customer Service Centre Riyadh, Roshan Front). Opening hours: (Saturday–Thursday 10:00AM–10:00PM) (Friday: 10:00AM–2:00PM) https://maps.app.goo.gl/5fUfFmmf1xEULt8t7 
Best regards, Huawei Customer Service 8001220888`
            },
            {
                title: "مركز خدمة عملاء هواوي المعتمد - بجدة (جدة بارك)",
                url: "https://maps.app.goo.gl/8HDkVM99DN2HD1mUA?g_st=ic",
                body: `عميلنا العزيز،

يسعدنا استقبالكم في مركز خدمة عملاء هواوي المعتمد بمدينة جدة، على العنوان التالي:
الموقع: مركز هواوي – جدة بارك، البوابتان 6 و7، الدور الثاني، شارع التحلية.
🕒 ساعات عمل مركز الصيانة:
من الأحد إلى الخميس: من الساعة 10:00 صباحًا حتى 11:00 مساءً.
السبت: من الساعة 1:00 مساءً حتى 9:00 مساءً.
الجمعة: مغلق.
🕘 ساعات عمل معرض المبيعات:
من السبت إلى الخميس: من الساعة 10:00 صباحًا حتى 11:00 مساءً.
الجمعة: من الساعة 2:00 مساءً حتى 11:00 مساءً.

مع أطيب التحيات، مركز خدمة عملاء هواوي
8001220888
----------------------------------------------
Dear Customer, 
You are welcome to visit the authorized Huawei Customer Service Center in Jeddah at the following location:
Location: Huawei Center – Jeddah Park, Gate 6–7, Second Floor, Tahlia Street
🕒 Service Center Working Hours:
Sunday to Thursday: 10:00 AM – 11:00 PM
Saturday : 1:00 PM - 9:00 PM
Friday : Closed

🕘 Sales Showroom Working Hours:
Saturday to Thursday: 10:00 AM – 11:00 PM
Friday: 2:00 PM – 11:00 PM

Best regards,
Huawei Customer Service Center 8001220888`,
                fullText: `عميلنا العزيز،

يسعدنا استقبالكم في مركز خدمة عملاء هواوي المعتمد بمدينة جدة، على العنوان التالي:
الموقع: مركز هواوي – جدة بارك، البوابتان 6 و7، الدور الثاني، شارع التحلية.
🕒 ساعات عمل مركز الصيانة:
من الأحد إلى الخميس: من الساعة 10:00 صباحًا حتى 11:00 مساءً.
السبت: من الساعة 1:00 مساءً حتى 9:00 مساءً.
الجمعة: مغلق.
🕘 ساعات عمل معرض المبيعات:
من السبت إلى الخميس: من الساعة 10:00 صباحًا حتى 11:00 مساءً.
الجمعة: من الساعة 2:00 مساءً حتى 11:00 مساءً.

https://maps.app.goo.gl/8HDkVM99DN2HD1mUA?g_st=ic

مع أطيب التحيات، مركز خدمة عملاء هواوي
8001220888
----------------------------------------------
Dear Customer, 
You are welcome to visit the authorized Huawei Customer Service Center in Jeddah at the following location:
Location: Huawei Center – Jeddah Park, Gate 6–7, Second Floor, Tahlia Street
 🕒 Service Center Working Hours:
 Sunday to Thursday: 10:00 AM – 11:00 PM
 Saturday : 1:00 PM - 9:00 PM
 Friday : Closed

 🕘 Sales Showroom Working Hours:
 Saturday to Thursday: 10:00 AM – 11:00 PM
 Friday: 2:00 PM – 11:00 PM

https://maps.app.goo.gl/8HDkVM99DN2HD1mUA?g_st=ic

Best regards,
 Huawei Customer Service Center 8001220888`
            },
            {
                title: "متجر هواوي الرسمي (الشبيلي قراند مول)",
                url: "https://maps.app.goo.gl/FQyzQ7NWmr77cYVt9",
                body: `ساعات العمل
السبت الى الخميس: 10:00 ص الى 11:00 م
الجمعة: 2:30 م الى 11:30 م

العنوان
EEDC7092: 7092 طريق الملك فهد بن عبدالعزيز آل سعود، 3632، حي الحمراء، الخبر، المنطقة الشرقية، 34628

تفاصيل التواصل
+966 59 884 3188`,
                fullText: `متجر هواوي الرسمي (الشبيلي قراند مول)

ساعات العمل
السبت الى الخميس: 10:00 ص الى 11:00 م
الجمعة: 2:30 م الى 11:30 م

العنوان
EEDC7092: 7092 طريق الملك فهد بن عبدالعزيز آل سعود، 3632، حي الحمراء، الخبر، المنطقة الشرقية، 34628
https://maps.app.goo.gl/FQyzQ7NWmr77cYVt9

تفاصيل التواصل
+966 59 884 3188`
            }
        ];

        const smsData = [
            {
                title: "رسالة متابعة مكالمة فائتة",
                text: `عميلنا العزيز، 
الرجاء العلم انه قد حاولنا اللإتصال بكم ولكن لم يتم التجاوب .سيتم الاتصال مره اخرى خلال الساعات القادمه مع تحيات مركز خدمة عملاء هواوي 
مع تحيات مركز خدمة عملاء هواوي 8001220888
Dear Customer,
Please note that we tried to contact you, but there was no response. We will attempt to call you again within the coming hours.
Best regards,
Huawei Customer Service Center
8001220888`
            },
            { title: "رسالة استبيان الرضا (NPS)", text: "عزيزنا عميل هواوي السعودية يُرجى العثور على خطوات تفعيل الإشعارات الخاصة بالاستبيان... للاتصال بالخط الساخن 8001220888." },
            { title: "رسالة عرض القسيمة التعويضية", text: "قيمة القسيمة: 10% خصم | رمز القسيمة: AHSC101 | حتى 31-12-2026 [خدمة عملاء هواوي 8001220888]" }
        ];

        let currentMatrixTab = 'all';

        function setMatrixTab(tab, btn) {
            currentMatrixTab = tab;
            document.querySelectorAll('.matrix-tab-btn').forEach(b => b.classList.remove('active'));
            if (btn) btn.classList.add('active');
            filterMatrix();
        }

        function quickMatrixSearch(term) {
            const input = document.getElementById('matrixSearch');
            input.value = term;
            filterMatrix();
        }

        function clearMatrixSearch() {
            document.getElementById('matrixSearch').value = '';
            currentMatrixTab = 'all';
            document.querySelectorAll('.matrix-tab-btn').forEach((b, idx) => {
                b.classList.toggle('active', idx === 0);
            });
            filterMatrix();
        }

        function filterMatrix() {
            const query = document.getElementById('matrixSearch').value.trim().toLowerCase();
            const blocks = [
                { key: 'countries', blockId: 'matrix-block-countries', tableId: 'table-countries' },
                { key: 'products', blockId: 'matrix-block-products', tableId: 'table-products' },
                { key: 'apps', blockId: 'matrix-block-apps', tableId: 'table-apps' }
            ];
            let totalVisibleRows = 0;

            blocks.forEach(cfg => {
                const block = document.getElementById(cfg.blockId);
                const table = document.getElementById(cfg.tableId);
                const rows = table.querySelectorAll('tbody tr');
                const tabMatch = (currentMatrixTab === 'all' || currentMatrixTab === cfg.key);
                let visibleInBlock = 0;

                rows.forEach(row => {
                    const txt = (row.textContent || row.innerText).toLowerCase();
                    const match = tabMatch && (query === '' || txt.indexOf(query) > -1);
                    row.style.display = match ? '' : 'none';
                    if (match) visibleInBlock++;
                });

                block.style.display = (tabMatch && (query === '' || visibleInBlock > 0)) ? 'block' : 'none';
                totalVisibleRows += visibleInBlock;
            });

            const countEl = document.getElementById('matrixCount');
            const noResultsEl = document.getElementById('matrixNoResults');
            if (query === '' && currentMatrixTab === 'all') {
                countEl.textContent = 'Showing all ' + totalVisibleRows + ' entries';
            } else {
                countEl.textContent = 'Found ' + totalVisibleRows + ' matching ' + (totalVisibleRows === 1 ? 'entry' : 'entries');
            }
            noResultsEl.style.display = totalVisibleRows === 0 ? 'block' : 'none';
        }

        function navigateToSection(event, sectionId, el) {
            event.preventDefault();
            document.querySelectorAll('.nav-link').forEach(link => link.classList.remove('active'));
            el.classList.add('active');
            const target = document.getElementById(sectionId);
            if (target) {
                target.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        function scrollToMenu() {
            const menu = document.getElementById('top-menu');
            if (menu) {
                menu.scrollIntoView({ behavior: 'smooth', block: 'start' });
            } else {
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }

        function renderScripts() {
            const grid = document.getElementById('scriptsGrid');
            grid.innerHTML = '';
            scriptsData.forEach((item, index) => {
                let card = document.createElement('div');
                card.className = 'script-box';
                card.innerHTML = `
                    <div>
                        <div class="script-step-title"><i class="fa-solid fa-circle-chevron-left" style="color:var(--accent-neon);"></i> ${item.title}</div>
                        <p style="color:var(--text-muted); font-size:0.88rem; margin-bottom:0.75rem;">${item.desc}</p>
                        <div class="script-content" id="script-text-${index}">${item.text.replace(/\\n/g, '\n')}</div>
                    </div>
                    <div class="btn-group">
                        <button class="btn" onclick="copyElementText('script-text-${index}')">نسخ النص</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function renderKnowledge() {
            const tbody = document.getElementById('knowledgeBody');
            tbody.innerHTML = '';
            knowledgeData.forEach(item => {
                let tr = document.createElement('tr');
                tr.innerHTML = `
                    <td><strong>${item.domain}</strong></td>
                    <td>${item.category}</td>
                    <td><code>${item.id}</code></td>
                    <td>${item.title}</td>
                    <td>${item.url ? `
                        <div class="btn-group">
                            <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('${item.url}')">نسخ</button>
                        </div>` : `<button class="btn" onclick="copyText('${item.id}')">نسخ المعرف</button>`}
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function renderLinks() {
            const grid = document.getElementById('linksGrid');
            grid.innerHTML = '';
            linksData.forEach(item => {
                let card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `
                    <div>
                        <div class="card-title">${item.title}</div>
                        <div class="card-body">${item.desc}</div>
                    </div>
                    <div class="btn-group">
                        <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                        <button class="btn" onclick="copyText('${item.url}')">نسخ</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function renderServiceCenters() {
            const grid = document.getElementById('centersGrid');
            grid.innerHTML = '';
            serviceCentersData.forEach((item, index) => {
                let card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `
                    <div>
                        <div class="card-title">${item.title}</div>
                        <div class="card-body">${item.body}</div>
                    </div>
                    <div class="btn-group">
                        <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="btn btn-cyan"><i class="fa-solid fa-map-location-dot"></i> الموقع</a>
                        <button class="btn" onclick="copyCenterCard(${index})"><i class="fa-regular fa-copy"></i> نسخ النص والرابط</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function copyCenterCard(index) {
            if (serviceCentersData[index]) {
                copyText(serviceCentersData[index].fullText);
            }
        }

        function renderSMS() {
            const grid = document.getElementById('smsGrid');
            grid.innerHTML = '';
            smsData.forEach(item => {
                let card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `
                    <div>
                        <div class="card-title">${item.title}</div>
                        <div class="card-body" id="sms-${item.title}">${item.text}</div>
                    </div>
                    <div class="btn-group">
                        <button class="btn" onclick="copyElementText('sms-${item.title}')">نسخ القالب</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function filterTable(tableId, searchId) {
            let input = document.getElementById(searchId).value.toLowerCase();
            let table = document.getElementById(tableId);
            let trs = table.getElementsByTagName('tr');
            for (let i = 1; i < trs.length; i++) {
                let txt = trs[i].textContent || trs[i].innerText;
                trs[i].style.display = txt.toLowerCase().indexOf(input) > -1 ? "" : "none";
            }
        }

        function filterCards(gridId, searchId) {
            let input = document.getElementById(searchId).value.toLowerCase();
            let grid = document.getElementById(gridId);
            let cards = grid.getElementsByClassName('card');
            if(cards.length === 0) {
                cards = grid.getElementsByClassName('script-box');
            }
            for (let i = 0; i < cards.length; i++) {
                let txt = cards[i].textContent || cards[i].innerText;
                cards[i].style.display = txt.toLowerCase().indexOf(input) > -1 ? "" : "none";
            }
        }

        function copyText(text) {
            try {
                if (navigator.clipboard && window.isSecureContext) {
                    navigator.clipboard.writeText(text).then(() => showToast()).catch(() => fallbackCopy(text));
                } else {
                    fallbackCopy(text);
                }
            } catch (e) {
                fallbackCopy(text);
            }
        }

        function fallbackCopy(text) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.top = '0';
            textarea.style.left = '0';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.focus();
            textarea.select();
            let ok = false;
            try {
                ok = document.execCommand('copy');
            } catch (err) {
                ok = false;
            }
            document.body.removeChild(textarea);
            if (ok) {
                showToast();
            } else {
                window.prompt('انسخ النص يدوياً بالضغط على Ctrl+C:', text);
            }
        }

        function copyElementText(elementId) {
            let text = document.getElementById(elementId).innerText;
            copyText(text);
        }

        function showToast() {
            let toast = document.getElementById('toast');
            toast.style.display = 'block';
            setTimeout(() => toast.style.display = 'none', 2000);
        }

        function initApp() {
            renderScripts();
            renderKnowledge();
            renderLinks();
            renderServiceCenters();
            renderSMS();
            filterMatrix();
        }

        if (document.readyState === 'loading') {
            document.addEventListener('DOMContentLoaded', initApp);
        } else {
            initApp();
        }
    </script>
</body>
</html><!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أحمد علي عواجي - البروفايل وقاعدة المعرفة | Ahmed Awaji</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --bg-primary: #0b0f19;
            --bg-secondary: #131c2e;
            --bg-card: #1a2638;
            --accent-neon: #00ffcc;
            --accent-cyan: #00d2ff;
            --accent-emerald: #10b981;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --border-color: #2a3b55;
            --glow: 0 0 20px rgba(0, 255, 204, 0.25);
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Tajawal', sans-serif; scroll-behavior: smooth; }
        html, body { background-color: var(--bg-primary); color: var(--text-main); width: 100%; min-height: 100vh; overflow-x: hidden; }
        body { padding: 0.75rem; }
        
        .container { max-width: 1400px; margin: 0 auto; padding: 0.5rem; }

        .profile-banner { background: linear-gradient(135deg, var(--bg-secondary), var(--bg-card)); border: 1px solid var(--border-color); border-radius: 20px; padding: 1.75rem; text-align: center; margin-bottom: 1.25rem; box-shadow: var(--glow); }
        .profile-banner h1 { font-size: 1.85rem; font-weight: 900; margin-bottom: 0.5rem; color: var(--text-main); }
        .profile-banner h1 span { color: var(--accent-neon); }
        .profile-banner p { color: var(--text-muted); font-size: 0.98rem; max-width: 800px; margin: 0 auto 0.5rem; }
        .badge-tag { display: inline-block; background: rgba(0,255,204,0.15); color: var(--accent-neon); padding: 0.4rem 1.2rem; border-radius: 50px; font-weight: 700; border: 1px solid rgba(0,255,204,0.4); margin-bottom: 1rem; }

        .top-nav {
            position: sticky;
            top: 0.5rem;
            z-index: 1000;
            background: rgba(19, 28, 46, 0.94);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid var(--border-color);
            border-radius: 14px;
            padding: 0.7rem 0.9rem;
            margin-bottom: 1.75rem;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 0.45rem;
            scroll-margin-top: 1rem;
        }
        .nav-link {
            color: var(--text-main);
            background: rgba(26, 38, 56, 0.85);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 0.4rem 0.75rem;
            font-size: 0.84rem;
            font-weight: 600;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            transition: 0.25s ease;
            cursor: pointer;
        }
        .nav-link i {
            color: var(--accent-cyan);
            font-size: 0.85rem;
        }
        .nav-link:hover, .nav-link.active {
            background: rgba(0, 255, 204, 0.14);
            color: var(--accent-neon);
            border-color: var(--accent-neon);
            transform: translateY(-1px);
        }
        .nav-link:hover i, .nav-link.active i {
            color: var(--accent-neon);
        }

        section { margin-bottom: 2rem; min-width: 0; scroll-margin-top: 90px; }

        .sections-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 1.25rem;
            align-items: stretch;
        }
        .sections-grid > section {
            margin-bottom: 0;
            background: rgba(19, 28, 46, 0.45);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 1.15rem;
            display: flex;
            flex-direction: column;
        }
        .sections-grid > section:last-child:nth-child(odd) {
            grid-column: 1 / -1;
        }
        .sections-grid .grid-cards {
            grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
        }
        .sections-grid > section:last-child:nth-child(odd) .grid-cards {
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
        }

        @media (max-width: 820px) {
            .sections-grid {
                grid-template-columns: 1fr;
            }
            .sections-grid > section:last-child:nth-child(odd) .grid-cards {
                grid-template-columns: 1fr;
            }
            .profile-banner h1 {
                font-size: 1.45rem;
            }
            .nav-link {
                font-size: 0.78rem;
                padding: 0.35rem 0.6rem;
            }
            section {
                scroll-margin-top: 130px;
            }
        }

        .section-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem; border-bottom: 2px solid var(--border-color); padding-bottom: 0.5rem; flex-wrap: wrap; gap: 0.75rem; }
        .section-title { font-size: 1.15rem; font-weight: 700; color: var(--accent-cyan); display: flex; align-items: center; gap: 0.5rem; }
        
        .search-box { width: 100%; max-width: 280px; background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 10px; padding: 0.5rem 0.85rem; color: var(--text-main); font-size: 0.9rem; outline: none; }
        .search-box:focus { border-color: var(--accent-neon); }

        .grid-cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1rem; }
        .card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 12px; padding: 1rem; display: flex; flex-direction: column; justify-content: space-between; }
        .card-title { font-size: 0.98rem; font-weight: 700; color: var(--accent-neon); margin-bottom: 0.5rem; display: flex; justify-content: space-between; align-items: flex-start; }
        .card-body { color: var(--text-muted); font-size: 0.88rem; line-height: 1.6; margin-bottom: 1rem; white-space: pre-wrap; word-break: break-word; }
        .card-body-ltr { direction: ltr; text-align: left; color: var(--text-main); background: rgba(19, 28, 46, 0.7); padding: 0.85rem; border-radius: 8px; border-left: 4px solid var(--accent-cyan); }
        .card-body-bilingual { background: rgba(19, 28, 46, 0.7); padding: 0.85rem; border-radius: 8px; border-right: 4px solid var(--accent-cyan); color: var(--text-main); white-space: normal; }
        .block-ltr { direction: ltr; text-align: left; white-space: pre-wrap; word-break: break-word; line-height: 1.6; }
        .block-rtl { direction: rtl; text-align: right; white-space: pre-wrap; word-break: break-word; line-height: 1.65; }
        .block-sep { color: var(--text-muted); margin: 0.65rem 0; word-break: break-all; font-size: 0.8rem; }
        
        .script-box { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 14px; padding: 1.15rem; margin-bottom: 0; display: flex; flex-direction: column; justify-content: space-between; }
        .script-step-title { font-size: 1.02rem; font-weight: 700; color: var(--accent-neon); margin-bottom: 0.75rem; display: flex; align-items: center; gap: 0.5rem; border-bottom: 1px dashed var(--border-color); padding-bottom: 0.4rem; }
        .script-content { color: var(--text-main); font-size: 0.9rem; line-height: 1.75; white-space: pre-wrap; background: rgba(19, 28, 46, 0.7); padding: 0.9rem; border-radius: 8px; border-right: 4px solid var(--accent-cyan); margin-bottom: 0.75rem; word-break: break-word; }

        .btn-group { display: flex; gap: 0.5rem; flex-wrap: wrap; }
        .btn { background: rgba(0,255,204,0.1); color: var(--accent-neon); border: 1px solid rgba(0,255,204,0.3); padding: 0.4rem 0.8rem; border-radius: 6px; font-weight: 600; cursor: pointer; text-decoration: none; display: inline-flex; align-items: center; gap: 0.4rem; font-size: 0.85rem; transition: 0.3s; }
        .btn:hover { background: var(--accent-neon); color: var(--bg-primary); }
        .btn-cyan { background: rgba(0,210,255,0.1); color: var(--accent-cyan); border-color: rgba(0,210,255,0.3); }
        .btn-cyan:hover { background: var(--accent-cyan); color: var(--bg-primary); }

        .table-container { width: 100%; overflow-x: auto; background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 12px; }
        table { width: 100%; border-collapse: collapse; text-align: right; white-space: nowrap; }
        th, td { padding: 0.75rem 1rem; border-bottom: 1px solid var(--border-color); font-size: 0.9rem; vertical-align: middle; }
        td:nth-child(4) { white-space: normal; min-width: 260px; line-height: 1.5; }
        th { background: var(--bg-secondary); color: var(--accent-neon); font-weight: 700; }
        tr:hover { background: rgba(255,255,255,0.02); }

        /* القسم 2: Gxx 3.0 Supported Devices, Apps, and Countries/Regions */
        #gxx-compatibility {
            background: rgba(19, 28, 46, 0.45);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 1.25rem;
        }
        #gxx-compatibility .matrix-wrapper {
            direction: ltr;
            text-align: left;
            font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }
        #gxx-compatibility .matrix-toolbar {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 0.75rem;
            background: rgba(26, 38, 56, 0.7);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 0.8rem 1rem;
            margin-bottom: 1rem;
        }
        #gxx-compatibility .matrix-search-wrap {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            flex: 1 1 280px;
            flex-wrap: wrap;
        }
        #gxx-compatibility .matrix-search-input {
            flex: 1 1 220px;
            background: var(--bg-primary);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 0.5rem 0.85rem;
            color: var(--text-main);
            font-size: 0.9rem;
            outline: none;
        }
        #gxx-compatibility .matrix-search-input:focus {
            border-color: var(--accent-neon);
        }
        #gxx-compatibility .matrix-tabs {
            display: flex;
            flex-wrap: wrap;
            gap: 0.45rem;
            margin-bottom: 0.75rem;
        }
        #gxx-compatibility .matrix-tab-btn {
            background: rgba(26, 38, 56, 0.9);
            color: var(--text-main);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 0.4rem 0.85rem;
            font-size: 0.84rem;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s ease;
        }
        #gxx-compatibility .matrix-tab-btn:hover,
        #gxx-compatibility .matrix-tab-btn.active {
            background: rgba(0, 255, 204, 0.15);
            color: var(--accent-neon);
            border-color: var(--accent-neon);
        }
        #gxx-compatibility .matrix-chips {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 0.4rem;
            margin-bottom: 1rem;
        }
        #gxx-compatibility .chip-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-right: 0.25rem;
        }
        #gxx-compatibility .matrix-chip {
            background: rgba(0, 210, 255, 0.08);
            color: var(--accent-cyan);
            border: 1px solid rgba(0, 210, 255, 0.28);
            border-radius: 50px;
            padding: 0.22rem 0.65rem;
            font-size: 0.78rem;
            cursor: pointer;
            transition: 0.2s;
        }
        #gxx-compatibility .matrix-chip:hover {
            background: var(--accent-cyan);
            color: var(--bg-primary);
        }
        #gxx-compatibility .matrix-count {
            font-size: 0.82rem;
            color: var(--accent-neon);
            font-weight: 600;
        }
        #gxx-compatibility .matrix-heading {
            color: #38bdf8;
            border-bottom: 1px solid #1e2d4a;
            padding-bottom: 6px;
            margin: 1.25rem 0 0.75rem;
            font-size: 1.05rem;
            font-weight: 700;
        }
        #gxx-compatibility .matrix-table-wrap {
            width: 100%;
            overflow-x: auto;
            border: 1px solid #22d3ee;
            border-radius: 10px;
            margin-bottom: 1rem;
            background-color: #0e1626;
        }
        #gxx-compatibility table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            white-space: normal;
            font-size: 0.86rem;
        }
        #gxx-compatibility th {
            background-color: #0b2545;
            color: #67e8f9;
            border: 1px solid #1e3a5f;
            padding: 9px 12px;
            text-align: left;
            font-weight: 600;
            white-space: nowrap;
        }
        #gxx-compatibility td {
            border: 1px solid #1e2d4a;
            padding: 8px 12px;
            vertical-align: top;
            color: #f1f5f9;
            white-space: normal;
            line-height: 1.5;
            min-width: 0;
        }
        #gxx-compatibility tbody tr:nth-child(even) td {
            background-color: #131f36;
        }
        #gxx-compatibility .note-box {
            background-color: #0e1626;
            border-left: 4px solid #22d3ee;
            border-top: 1px solid #1e2d4a;
            border-right: 1px solid #1e2d4a;
            border-bottom: 1px solid #1e2d4a;
            border-radius: 6px;
            padding: 12px 16px;
            color: #cbd5e1;
            font-size: 0.88rem;
            margin: 0.75rem 0 1.25rem;
            line-height: 1.6;
        }
        #gxx-compatibility .note-box strong {
            color: #67e8f9;
        }
        #gxx-compatibility .no-results {
            display: none;
            text-align: center;
            padding: 1.25rem;
            background: var(--bg-card);
            border: 1px dashed var(--border-color);
            border-radius: 10px;
            color: var(--text-muted);
            margin-top: 0.5rem;
        }

        @media print {
            @page {
                size: A4 landscape;
                margin: 10mm;
            }
            * {
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }
            .top-nav, #backToMenuBtn, #toast, .search-box, .btn, .btn-group,
            #gxx-compatibility .matrix-toolbar, #gxx-compatibility .matrix-tabs, #gxx-compatibility .matrix-chips {
                display: none !important;
            }
            #gxx-compatibility .page-break {
                page-break-before: always;
                break-before: page;
            }
            tr {
                break-inside: avoid;
                page-break-inside: avoid;
            }
        }

        #backToMenuBtn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: var(--bg-card);
            color: var(--accent-neon);
            border: 1px solid var(--accent-neon);
            padding: 0.55rem 0.95rem;
            border-radius: 50px;
            font-weight: 700;
            font-size: 0.85rem;
            cursor: pointer;
            z-index: 9998;
            box-shadow: 0 4px 16px rgba(0, 255, 204, 0.25);
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            transition: 0.25s ease;
        }
        #backToMenuBtn:hover {
            background: var(--accent-neon);
            color: var(--bg-primary);
            transform: translateY(-2px);
        }

        #toast { position: fixed; bottom: 20px; left: 20px; background: var(--accent-emerald); color: #fff; padding: 0.6rem 1.2rem; border-radius: 8px; font-weight: 700; display: none; z-index: 9999; box-shadow: 0 4px 12px rgba(0,0,0,0.3); }
        footer { background: var(--bg-secondary); border-top: 1px solid var(--border-color); padding: 1.25rem; text-align: center; color: var(--text-muted); margin-top: 2.5rem; border-radius: 12px; }
        footer .signature { color: var(--accent-neon); font-weight: 700; font-size: 1rem; margin-top: 0.3rem; }
    </style>
</head>
<body>

    <div class="container">

        <div class="profile-banner" id="top-banner">
            <div class="badge-tag">@ahmadaliawaji</div>
            <h1>بروفايل وقاعدة المعرفة المدمجة <span>لهواوي و WEKNOW</span></h1>
            <p>منصة مركزية متكاملة تضم سيناريوهات مراكز الاتصال المعتمدة، نصوص KSA OB، خرائط المعارف، ومقالات استكشاف الأخطاء.</p>
        </div>

        <nav class="top-nav" id="top-menu" aria-label="التنقل السريع بين الأقسام">
            <a href="#knowledge" class="nav-link active" onclick="navigateToSection(event, 'knowledge', this)"><i class="fa-solid fa-book-bookmark"></i> خرائط المعرفة</a>
            <a href="#gxx-compatibility" class="nav-link" onclick="navigateToSection(event, 'gxx-compatibility', this)"><i class="fa-solid fa-table-list"></i> Gxx 3.0 Supported Devices, Apps &amp; Countries</a>
            <a href="#app-issues" class="nav-link" onclick="navigateToSection(event, 'app-issues', this)"><i class="fa-solid fa-screwdriver-wrench"></i> apps issues and related scripts</a>
            <a href="#iot-section" class="nav-link" onclick="navigateToSection(event, 'iot-section', this)"><i class="fa-solid fa-wifi"></i> IOT</a>
            <a href="#service-centers" class="nav-link" onclick="navigateToSection(event, 'service-centers', this)"><i class="fa-solid fa-location-dot"></i> مراكز الخدمة</a>
            <a href="#weknow-links" class="nav-link" onclick="navigateToSection(event, 'weknow-links', this)"><i class="fa-solid fa-book"></i> قاعدة المعرفة</a>
            <a href="#sms" class="nav-link" onclick="navigateToSection(event, 'sms', this)"><i class="fa-solid fa-comments"></i> قوالب SMS</a>
            <a href="#links" class="nav-link" onclick="navigateToSection(event, 'links', this)"><i class="fa-solid fa-link"></i> المراجع والروابط</a>
            <a href="#dear-notes" class="nav-link" onclick="navigateToSection(event, 'dear-notes', this)"><i class="fa-solid fa-envelope-open-text"></i> Dear customer</a>
            <a href="#consumer-links" class="nav-link" onclick="navigateToSection(event, 'consumer-links', this)"><i class="fa-solid fa-globe"></i> Vmall &amp; e-commerce</a>
            <a href="#scripts" class="nav-link" onclick="navigateToSection(event, 'scripts', this)"><i class="fa-solid fa-headset"></i> سيناريوهات الاتصال</a>
            <a href="#huawei-confirmation" class="nav-link" onclick="navigateToSection(event, 'huawei-confirmation', this)"><i class="fa-solid fa-shield-halved"></i> Huawei ID</a>
        </nav>

        <!-- 1- خرائط المعرفة وقاعدة WEKNOW الشاملة -->
        <section id="knowledge">
            <div class="section-header">
                <div class="section-title"><i class="fa-solid fa-book-bookmark"></i> خرائط المعرفة وقاعدة WEKNOW الشاملة</div>
                <input type="text" id="knowledgeSearch" class="search-box" placeholder="ابحث في قاعدة المعرفة..." onkeyup="filterTable('knowledgeTable', 'knowledgeSearch')">
            </div>
            <div class="table-container">
                <table id="knowledgeTable">
                    <thead>
                        <tr>
                            <th>المجال (Domain)</th>
                            <th>الفئة / السيناريو</th>
                            <th>معرف المعرفة (ID / ContextNo)</th>
                            <th>العنوان / الوصف</th>
                            <th>الرابط / الإجراء</th>
                        </tr>
                    </thead>
                    <tbody id="knowledgeBody"></tbody>
                </table>
            </div>
        </section>

        <!-- 2- Gxx 3.0 Supported Devices, Apps, and Countries/Regions -->
        <section id="gxx-compatibility">
            <div class="section-header">
                <div class="section-title"><i class="fa-solid fa-table-list"></i> Gxx 3.0 Supported Devices, Apps, and Countries/Regions</div>
                <div class="btn-group">
                    <button class="btn btn-cyan" type="button" onclick="window.print()"><i class="fa-solid fa-print"></i> Print / Save PDF</button>
                </div>
            </div>

            <div class="matrix-wrapper">
                <div class="matrix-toolbar">
                    <div class="matrix-search-wrap">
                        <input type="text" id="matrixSearch" class="matrix-search-input" placeholder="Search by country, device model, series, EMUI/HarmonyOS, or app..." oninput="filterMatrix()">
                        <button class="btn" type="button" onclick="clearMatrixSearch()"><i class="fa-solid fa-xmark"></i> Clear</button>
                    </div>
                    <span class="matrix-count" id="matrixCount">Showing all 40 entries</span>
                </div>

                <div class="matrix-tabs">
                    <button type="button" class="matrix-tab-btn active" onclick="setMatrixTab('all', this)">All Sections</button>
                    <button type="button" class="matrix-tab-btn" onclick="setMatrixTab('countries', this)">1. Countries &amp; Regions</button>
                    <button type="button" class="matrix-tab-btn" onclick="setMatrixTab('products', this)">2. Products &amp; Models</button>
                    <button type="button" class="matrix-tab-btn" onclick="setMatrixTab('apps', this)">3. Applicable Apps</button>
                </div>

                <div class="matrix-chips">
                    <span class="chip-label">Quick Filter:</span>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Saudi Arabia')">Saudi Arabia</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Pura')">Pura</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('MatePad')">MatePad</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('nova')">nova</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Mate')">Mate</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('WhatsApp')">WhatsApp</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Google')">Google</button>
                    <button type="button" class="matrix-chip" onclick="quickMatrixSearch('Android Auto')">Android Auto</button>
                </div>

                <div id="matrix-block-countries">
                    <h3 class="matrix-heading">1. Applicable Countries and Regions</h3>
                    <div class="matrix-table-wrap">
                        <table id="table-countries">
                            <thead>
                                <tr>
                                    <th style="width: 18%;">Area</th>
                                    <th>Country/region</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td><strong>Middle East &amp; Africa</strong></td>
                                    <td>Saudi Arabia, South Africa, United Arab Emirates, Egypt, The Sultanate of Oman, The Kingdom of Bahrain, Qatar, Kuwait, Republic of Mauritius, Iraq, Morocco, Ghana, Tunisia, Jordan, Botswana, Lebanon, Yemen, Palestine, Pakistan</td>
                                </tr>
                                <tr>
                                    <td><strong>Asia Pacific</strong></td>
                                    <td>Malaysia, Philippines, Thailand, Hong Kong(China), Macao(China), Myanmar, Cambodia, Laos, Singapore, Indonesia, Vietnam, Bangladesh</td>
                                </tr>
                                <tr>
                                    <td><strong>Latin America</strong></td>
                                    <td>Mexico, Colombia, Costa Rica, Chile, Peru, Argentina, Guatemala, Paraguay, Brazil, Ecuador, Panama, Honduras, El Salvador, Dominican Republic, Bolivia, Uruguay</td>
                                </tr>
                                <tr>
                                    <td><strong>Eurasia</strong></td>
                                    <td>Russian Federation, Belarus, Kazakhstan, Uzbekistan, Mongolia, Azerbaijan</td>
                                </tr>
                                <tr>
                                    <td><strong>Europe</strong></td>
                                    <td>Turkey, Serbia, Romania, Bulgaria, Poland, Montenegro, Greece, Croatia, Slovenia, Czech Republic, Slovakia, Latvia, Estonia, Hungary, Moldova, Ireland, Austria, Switzerland, Finland, Bosnia-Herzegovina</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <div id="matrix-block-products">
                    <div class="page-break"></div>
                    <h3 class="matrix-heading">2. Applicable Products and Models</h3>
                    <div class="matrix-table-wrap">
                        <table id="table-products">
                            <thead>
                                <tr>
                                    <th style="width: 13%;">Applicable Product</th>
                                    <th style="width: 18%;">Applicable System Version</th>
                                    <th style="width: 16%;">Series</th>
                                    <th>Applicable Models</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Pura 90 series</td><td>HUAWEI Pura 90s Pro, HUAWEI Pura 90s Pro Max</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Pura 80 series</td><td>HUAWEI Pura 80, HUAWEI Pura 80 Pro, HUAWEI Pura 80 Ultra</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Pura 70 series</td><td>HUAWEI Pura 70, HUAWEI Pura 70 Pro, HUAWEI Pura 70 Ultra</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>P60 series</td><td>HUAWEI P60, HUAWEI P60 Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>P50 series</td><td>HUAWEI P50, HUAWEI P50 Pro, HUAWEI P50 Pocket</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Mate 50 series</td><td>HUAWEI Mate 50 Pro, HUAWEI Mate 50</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Mate 80 series</td><td>HUAWEI Mate 80, HUAWEI Mate 80 Pro, HUAWEI Mate 80 Pro Max</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>Mate X series</td><td>HUAWEI Mate X3, HUAWEI Mate Xs 2, HUAWEI Mate X6, HUAWEI Mate XT, HUAWEI Mate X7</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 12 series</td><td>HUAWEI nova 12i, HUAWEI nova 12 SE, HUAWEI nova 12s</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 11 series</td><td>HUAWEI nova 11, HUAWEI nova 11i, HUAWEI nova 11 Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 13 series</td><td>HUAWEI nova 13, HUAWEI nova 13i, HUAWEI nova 13 Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 14 series</td><td>HUAWEI nova 14, HUAWEI nova 14i, HUAWEI nova 14 Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 15 series</td><td>HUAWEI nova 15, HUAWEI nova 15 pro, HUAWEI nova 15 max</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova 16 series</td><td>HUAWEI nova 16s, HUAWEI nova 16s Pro</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 14.0 and above</td><td>nova Y series</td><td>HUAWEI nova Y91, HUAWEI nova Y72S, HUAWEI nova Y63</td></tr>
                                <tr><td>Smartphone</td><td>EMUI 12.0</td><td>nova Y series</td><td>HUAWEI nova Y74/ Y74S, HUAWEI nova Y73</td></tr>
                                <tr><td>Tablet</td><td>HarmonyOS 4.0 and above</td><td>MatePad series</td><td>HUAWEI MatePad 11.5"S (Tagore), HUAWEI MatePad 12 X (Banksy), HUAWEI MatePad 11.5'' 2024 (BartokR), HUAWEI MatePad 11.5 2025 (Taoxingzhi), HUAWEI MatePad 11'' 2023 (DebussyR), HUAWEI MatePad 11.5"S (salinger), HUAWEI MatePad 12 X (laurent), HUAWEI MatePad mini (Mclaren), HUAWEI MatePad Air 12-inch(Wooki)</td></tr>
                                <tr><td>Tablet</td><td>HarmonyOS 2.0</td><td>MatePad SE series</td><td>HUAWEI MatePad SE 11"2024 (Agassi6), HUAWEI MatePad SE 11" Kids Edition (Agassi6)</td></tr>
                                <tr><td>Tablet</td><td>HarmonyOS 4.0 and above</td><td>MatePad Pro series</td><td>HUAWEI MatePad Pro 12.2'' 2024 (Miro), HUAWEI MatePad Pro 13.2'' 2025 (Weber), HUAWEI MatePad Pro 12.2'' 2025 (Morandi), HUAWEI MatePad Pro 13.2'' 2023 (Poincare), HUAWEI MatePad Pro 13.2" (2026) (Gellmann)</td></tr>
                            </tbody>
                        </table>
                    </div>

                    <div class="note-box">
                        <strong>Note:</strong> Starting from January 1, 2025, all newly launched models will support Gxx3.0. The specific applicable models and release time are subject to this knowledge update. The specific applicable models may vary by country and region.
                    </div>
                </div>

                <div id="matrix-block-apps">
                    <div class="page-break"></div>
                    <h3 class="matrix-heading">3. Applicable Apps</h3>
                    <div class="matrix-table-wrap">
                        <table id="table-apps">
                            <thead>
                                <tr>
                                    <th style="width: 22%;">App Category</th>
                                    <th>App name</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr><td><strong>Communication</strong></td><td>Gmail, Chrome, Messenger, WhatsApp Messenger, WhatsApp Business, Discord: Talk, Chat &amp; Hang Out, Google Meet</td></tr>
                                <tr><td><strong>Social</strong></td><td>Facebook, Facebook Lite, Instagram, Reddit, X, Threads</td></tr>
                                <tr><td><strong>Lifestyle</strong></td><td>Pinterest</td></tr>
                                <tr><td><strong>Maps &amp; Navigation</strong></td><td>Waze Navigation &amp; Live Traffic</td></tr>
                                <tr><td><strong>Music &amp; Audio</strong></td><td>Spotify, YouTube Music, Shazam, SoundCloud</td></tr>
                                <tr><td><strong>Video Players &amp; Editors</strong></td><td>YouTube</td></tr>
                                <tr><td><strong>Entertainment</strong></td><td>YouTube Kids, Twitch, Amazon Prime Video, Disney+(For Philippines), Disney+(For Global), Disney+(For MEA)</td></tr>
                                <tr><td><strong>Tools</strong></td><td>Gboard, Google, Dropbox, Steam, Google Home, Uber</td></tr>
                                <tr><td><strong>Productivity</strong></td><td>Google Calendar, Google Sheets, Google Docs, Google Slides, Google Drive, Google One</td></tr>
                                <tr><td><strong>Education</strong></td><td>Google Classroom</td></tr>
                                <tr><td><strong>News &amp; Magazines</strong></td><td>Google News</td></tr>
                                <tr><td><strong>Travel &amp; Local</strong></td><td>Google Maps, Google Earth</td></tr>
                                <tr><td><strong>Photography</strong></td><td>Google Photos</td></tr>
                                <tr><td><strong>Business</strong></td><td>Zoom, LinkedIn</td></tr>
                                <tr><td><strong>Shopping</strong></td><td>Amazon Shopping</td></tr>
                                <tr><td><strong>Auto &amp; Vehicles</strong></td><td>Android Auto (Note: Currently, this APP is supported by limited models, check via App availability tool)</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <div class="no-results" id="matrixNoResults">
                    No matching entries found. Try another keyword or click <strong>Clear</strong>.
                </div>
            </div>
        </section>

        <div class="sections-grid">

            <!-- 3- apps issues and related scripts -->
            <section id="app-issues">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-screwdriver-wrench"></i> apps issues and related scripts</div>
                    <input type="text" id="appIssuesSearch" class="search-box" placeholder="ابحث في التطبيقات والحلول..." onkeyup="filterCards('appIssuesGrid', 'appIssuesSearch')">
                </div>
                <div class="grid-cards" id="appIssuesGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">[Knowledge Collection] Top Apps FAQs for Gxx 3.0</div>
                            <div class="card-body">Gxx top apps and related issues
https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">MicroG Setup</div>
                            <div class="card-body card-body-bilingual" id="app-issue-microg"><div class="block-ltr">MicroG Setup:
- Clear Cache, Clear Data, Force stop, Uninstall all google apps
- Clear Cache, Clear Data, Force stop, Uninstall MicroG services and companion
- Clear Cache, Clear Data, Force stop, Uninsatll Gbox
- Reinstall Google from AG along with microG
- Settings, Apps, Apps, Microg services, Allow all permissions, Microg companion, allow all permissions, then Google, allow all permissions,
- Enter Google sign in with google account,
- Enter AG download Gbox allow all permissions ( Location all time ) , ( Draw over other apps ''ON'' And Write system settings ''ON'' )
- Enter Gbox sign in with google account in google play store</div><div class="block-sep">--------------------------------------------------------------------------------</div><div class="block-rtl">إعداد MicroG:
- قم بمسح ذاكرة التخزين المؤقت (Cache)، ومسح البيانات (Data)، وإيقاف التطبيق قسرياً (Force stop)، ثم إلغاء تثبيت جميع تطبيقات Google.
- قم بمسح ذاكرة التخزين المؤقت، ومسح البيانات، وإيقاف التطبيق قسرياً، ثم إلغاء تثبيت خدمات MicroG وتطبيق MicroG Companion.
- قم بمسح ذاكرة التخزين المؤقت، ومسح البيانات، وإيقاف التطبيق قسرياً، ثم إلغاء تثبيت تطبيق Gbox.
- أعد تثبيت Google وMicroG من خلال متجر AG.
- انتقل إلى الإعدادات > التطبيقات > التطبيقات، ثم امنح جميع الأذونات لكل من: خدمات MicroG (MicroG services)، وتطبيق MicroG Companion، وتطبيق Google.
- افتح تطبيق Google وسجّل الدخول باستخدام حساب Google الخاص بك.
- حمّل تطبيق Gbox من متجر AG وامنحه جميع الأذونات المطلوبة (بما في ذلك الوصول إلى الموقع "طوال الوقت")، وفعّل خياري "الظهور فوق التطبيقات الأخرى" (Draw over other apps) و"تعديل إعدادات النظام" (Write system settings).
- افتح تطبيق Gbox وسجّل الدخول باستخدام حساب Google الخاص بك عبر متجر Google Play.</div></div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('app-issue-microg')"><i class="fa-regular fa-copy"></i> نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">Mada</div>
                            <div class="card-body card-body-ltr" id="app-issue-mada">1- Settings > Apps & Services > Apps > Mada Pay > Storage > Clear cash and data > Force Stop > Uninstall
2- Install it again from AG
3- From AG > Me > Cleanup > Junk files (Cleanup)
4- Then AG > Me > Uninstall apps > Select Mada Pay > Uninstall
5- Re-install it again from AG.
6- Open the app activate the requested permissions then close the app from the background.
7- Settings > Search NFC > Make Mada Pay as a default app.
8- Settings > Apps & Services > Apps > Find micro G’s and Mada Pay > Allow all permissions, More permissions, and ADVANCED on each required application.
9- Settings > Apps & Services > Apps > 4 dots on the top corner > Special Access > Battery Optimization> All Apps > Mada Pay > Don't allow
10- Settings > Special Access > Unrestricted data access > Mada Pay > Allow
11- Check the location and NFC to be active from the control panel.
12- Disable NFC and enable it again</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('app-issue-mada')"><i class="fa-regular fa-copy"></i> نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">App template</div>
                            <div class="card-body card-body-ltr" id="app-issue-template">App name:
Issue description:
Download source:
App version:
AG version:
Gbox version:
MicroG service version:
HMS Core version:
Device Model:
Build number:
Security version:</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('app-issue-template')"><i class="fa-regular fa-copy"></i> نسخ القالب</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">مشكلة الإصدار الرسمي للتطبيق What’s App في أجهزة HMS</div>
                            <div class="card-body">تعليمات وحلول استكشاف الأخطاء وإصلاحها لتطبيق واتساب الرسمي ونقل المحادثات في أجهزة HMS.</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059205" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059205')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">كيف أنقل سجل محادثات واتساب إلى هاتف جديد؟</div>
                            <div class="card-body">شرح تفصيلي حول نقل بيانات وسجل دردشة WhatsApp للأجهزة الجديدة ضمن دعم التطبيقات.</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16061836" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16061836')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">نسيت كلمة مرور الدفع ضمن التطبيقات (In-App Payment)</div>
                            <div class="card-body">دعم المستخدمين في استعادة وإعادة ضبط كلمة مرور المدفوعات داخل التطبيقات.</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16071891" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16071891')">نسخ</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 4- IOT -->
            <section id="iot-section">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-wifi"></i> IOT</div>
                    <input type="text" id="iotSearch" class="search-box" placeholder="ابحث في IOT..." onkeyup="filterCards('iotGrid', 'iotSearch')">
                </div>
                <div class="grid-cards" id="iotGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">AX3 configure</div>
                            <div class="card-body card-body-bilingual" id="iot-ax3"><div class="block-ltr">first reset the AX3 - go to settings - WIFI - choose the Huawei Wi-Fi that appears - a page will pop up - agree to all - Choose WI-FI Extend Now it will scan the networks available. connect it to your main modem Choose the network name of your Main modem, enter your Main modem Password, Then Press Next. Change the login password of the Extender Login page, Completed, now it's working as an extender.</div><div class="block-sep">--------------------------------------------------------------------------------</div><div class="block-rtl">ابدأ بإعادة ضبط جهاز AX3، ثم انتقل إلى الإعدادات (Settings) واختر شبكة "Huawei Wi-Fi" التي تظهر أمامك. ستنبثق صفحة؛ وافق على جميع الشروط، ثم اختر خيار "توسيع نطاق الواي فاي" (Wi-Fi Extend). سيقوم الجهاز بالبحث عن الشبكات المتاحة؛ اختر اسم شبكة المودم الرئيسي الخاص بك، وأدخل كلمة المرور الخاصة به، ثم اضغط على "التالي" (Next). بعد ذلك، قم بتغيير كلمة المرور الخاصة بصفحة تسجيل الدخول لجهاز توسيع النطاق (Extender). وبذلك تكتمل العملية، ويصبح الجهاز يعمل كموسع لنطاق الشبكة.</div></div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('iot-ax3')"><i class="fa-regular fa-copy"></i> نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">MESH 3 Configuration via cable</div>
                            <div class="card-body card-body-bilingual" id="iot-mesh3"><div class="block-ltr">First, plug the first mesh device into power near the main modem. Do a reset. Then, connect the mesh to the modem using an Ethernet cable and wait until the light turns solid blue.
After that, take the second mesh device, plug it into power, and do a reset near the first mesh. Wait for about two minutes, the first mesh will start blinking blue. Press the “H” button on the first mesh and wait, the second mesh will start blinking red. Wait until both turn solid blue.
follow the same steps for the third mesh device.</div><div class="block-sep">----------------------------------------------------------------------------------</div><div class="block-rtl">إعداد نظام MESH 3 باستخدام الكابل

ابدأ بتوصيل جهاز MESH الأول بمصدر طاقة بالقرب من المودم الرئيسي، ثم قم بإجراء عملية إعادة ضبط (Reset) للجهاز. بعد ذلك، صل جهاز MESH بالمودم باستخدام كابل إيثرنت (Ethernet) وانتظر حتى يتحول لون المؤشر الضوئي إلى الأزرق الثابت.
بعد ذلك، أحضر جهاز MESH الثاني، وقم بتوصيله بمصدر طاقة، وأجرِ له عملية إعادة ضبط بالقرب من الجهاز الأول. انتظر لمدة دقيقتين تقريباً؛ سيبدأ مؤشر الجهاز الأول في الوميض باللون الأزرق. اضغط على الزر "H" الموجود في الجهاز الأول وانتظر؛ سيبدأ مؤشر الجهاز الثاني في الوميض باللون الأحمر. انتظر حتى يتحول لون المؤشر في كلا الجهازين إلى الأزرق الثابت.
كرر الخطوات نفسها مع جهاز MESH الثالث.</div></div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('iot-mesh3')"><i class="fa-regular fa-copy"></i> نسخ النص</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 5- مراكز الخدمة -->
            <section id="service-centers">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-location-dot"></i> مراكز الخدمة</div>
                    <input type="text" id="centersSearch" class="search-box" placeholder="ابحث بالمدينة أو اسم المركز..." onkeyup="filterCards('centersGrid', 'centersSearch')">
                </div>
                <div class="grid-cards" id="centersGrid"></div>
            </section>

            <!-- 6- قاعدة المعرفة -->
            <section id="weknow-links">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-book"></i> قاعدة المعرفة</div>
                    <input type="text" id="weknowSearch" class="search-box" placeholder="ابحث في قاعدة المعرفة..." onkeyup="filterCards('weknowGrid', 'weknowSearch')">
                </div>
                <div class="grid-cards" id="weknowGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">[Knowledge Collection] Top Apps FAQs for Gxx 3.0</div>
                            <div class="card-body">Gxx top apps and related issues
https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us-vol15994572')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">[TS] لا يمكن للموجّه من هواوي الوصول إلى الإنترنت</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16064936</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16064936" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16064936')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">[TS] My HUAWEI laptop cannot be charged</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16066827</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16066827" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16066827')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">[TS] فشل استعادة البيانات من النسخة الاحتياطية السحابية</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16059345</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16059345" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16059345')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">[TS] تسمع أصوات ضوضاء أو جودة صوت سيئة بالسماعات</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059333</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059333" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059333')">نسخ</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 7- قوالب رسائل SMS وتقييم الأداء -->
            <section id="sms">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-comments"></i> قوالب رسائل SMS وتقييم الأداء</div>
                    <input type="text" id="smsSearch" class="search-box" placeholder="ابحث في القوالب..." onkeyup="filterCards('smsGrid', 'smsSearch')">
                </div>
                <div class="grid-cards" id="smsGrid"></div>
            </section>

            <!-- 8- المراجع والروابط -->
            <section id="links">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-link"></i> المراجع والروابط</div>
                    <input type="text" id="linksSearch" class="search-box" placeholder="ابحث في الروابط..." onkeyup="filterCards('linksGrid', 'linksSearch')">
                </div>
                <div class="grid-cards" id="linksGrid"></div>
            </section>

            <!-- 9- Dear customer -->
            <section id="dear-notes">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-envelope-open-text"></i> Dear customer</div>
                    <input type="text" id="dearSearch" class="search-box" placeholder="ابحث في Dear customer..." onkeyup="filterCards('dearGrid', 'dearSearch')">
                </div>
                <div class="grid-cards" id="dearGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">نص تقييم أداء الموظف عبر الرسائل القصيرة (عربي)</div>
                            <div class="card-body">عزيزنا العميل / عميلنا العزيز... بعد انتهاء المكالمة ستصلك رسالة نصية لتقييم أدائي معك...</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('script-text-3')">نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">نص تقييم أداء الموظف عبر الرسائل القصيرة (English - Dear)</div>
                            <div class="card-body">Dear customer, At the end of the call, you will receive an SMS asking you to rate my performance...</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('script-text-4')">نسخ النص</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">رسالة متابعة مكالمة فائتة</div>
                            <div class="card-body">عميلنا العزيز، الرجاء العلم انه قد حاولنا اللإتصال بكم ولكن لم يتم التجاوب. سيتم الاتصال مره اخرى خلال الساعات القادمه... Dear Customer, Please note that we tried to contact you...</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('sms-رسالة متابعة مكالمة فائتة')">نسخ القالب</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">رسالة استبيان الرضا (NPS)</div>
                            <div class="card-body">عزيزنا عميل هواوي السعودية يُرجى العثور على خطوات تفعيل الإشعارات الخاصة بالاستبيان...</div>
                        </div>
                        <div class="btn-group">
                            <button class="btn" onclick="copyElementText('sms-رسالة استبيان الرضا (NPS)')">نسخ القالب</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 10- Vmall & e-commerce -->
            <section id="consumer-links">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-globe"></i> Vmall &amp; e-commerce</div>
                    <input type="text" id="consumerSearch" class="search-box" placeholder="ابحث في Vmall &amp; e-commerce..." onkeyup="filterCards('consumerGrid', 'consumerSearch')">
                </div>
                <div class="grid-cards" id="consumerGrid">
                    <div class="card">
                        <div>
                            <div class="card-title">مرجع مكونات الصيانة (TKB)</div>
                            <div class="card-body">https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00750250</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00750250" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00750250')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">متجر هواوي الرسمي KSA</div>
                            <div class="card-body">https://consumer.huawei.com/sa/</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer.huawei.com/sa/" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer.huawei.com/sa/')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">عروض الأجهزة الصوتية</div>
                            <div class="card-body">https://consumer.huawei.com/sa/offer/huawei-audio/freebuds-se-3-buy/</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer.huawei.com/sa/offer/huawei-audio/freebuds-se-3-buy/" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer.huawei.com/sa/offer/huawei-audio/freebuds-se-3-buy/')">نسخ</button>
                        </div>
                    </div>
                    <div class="card">
                        <div>
                            <div class="card-title">استعلام ضمان الأجهزة</div>
                            <div class="card-body">https://consumer.huawei.com/sa/support/warranty-query/</div>
                        </div>
                        <div class="btn-group">
                            <a href="https://consumer.huawei.com/sa/support/warranty-query/" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                            <button class="btn" onclick="copyText('https://consumer.huawei.com/sa/support/warranty-query/')">نسخ</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 11- سيناريوهات مراكز الاتصال ونصوص التعامل مع المشكلات التقنية (100% KSA OB Script) -->
            <section id="scripts">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-headset"></i> سيناريوهات مراكز الاتصال ونصوص التعامل مع المشكلات التقنية (100% KSA OB Script)</div>
                    <input type="text" id="scriptSearch" class="search-box" placeholder="ابحث في النصوص والسيناريوهات..." onkeyup="filterCards('scriptsGrid', 'scriptSearch')">
                </div>
                <div id="scriptsGrid" class="grid-cards"></div>
            </section>

            <!-- 12- Huawei ID -->
            <section id="huawei-confirmation">
                <div class="section-header">
                    <div class="section-title"><i class="fa-solid fa-shield-halved"></i> Huawei ID</div>
                </div>
                <div class="script-box">
                    <div>
                        <div class="script-step-title"><i class="fa-solid fa-circle-check" style="color:var(--accent-neon);"></i> تعليمات وتأكيد العميل (Huawei Account Reset)</div>
                        <div class="script-content" id="huawei-conf-text">عزيزي العميل قم بالتأكيد على التالي:
- I confirmed I'm the owner (              055555                 ): Yes 
- I apply initialize password of Huawei account 
- Are you aware of the risk initialize password of Huawei account?  Yes 
- Do you agree Huawei to initialize password of Huawei account?  Yes</div>
                    </div>
                    <div class="btn-group">
                        <button class="btn" onclick="copyElementText('huawei-conf-text')">نسخ النص</button>
                    </div>
                </div>
            </section>

        </div>
    </div>

    <footer>
        <p>جميع الحقوق محفوظة © 2026 - نظام إدارة المعرفة وخدمة العملاء</p>
        <div class="signature">Designed by Ahmed Awaji (@ahmadaliawaji)</div>
    </footer>

    <button id="backToMenuBtn" onclick="scrollToMenu()" title="العودة إلى قائمة التنقل">
        <i class="fa-solid fa-arrow-up"></i> القائمة
    </button>

    <div id="toast">تم النسخ بنجاح!</div>

    <script>
        const scriptsData = [
            {
                title: "Unboxing Script",
                desc: "نص الترحيب والتحقق من العميل VIP وتحديد الغرض من المكالمة.",
                text: "• مرحبًا، معك [اسمك] من خدمة عملاء كبار الشخصيات (VIP) في هواوي. هل أتحدث مع السيد/السيدة [اسم العميل]؟\n• شكرا لاختيارك منتجات هواوي. لضمان حصولك على أفضل تجربة ممكنة مع منتجك الجديد، هل يمكنك تخصيص خمس دقائق لمشاركتنا ملاحظاتك وطرح أي أسئلة قد تكون لديك؟\n° [إذا كان الجواب نعم]: شكرًا لك. يرجى العلم أن هذه المكالمة قد تكون مسجلة لأغراض الجودة والتدريب لمساعدتنا في خدمتك بشكل أفضل.\n° [إذا كان الجواب لا]: أتفهم ذلك تمامًا. هل هناك وقت أنسب يمكننا التواصل معك فيه؟ (لا مشكلة على الإطلاق. شكرًا لوقتك، وسنحاول الاتصال بك في وقت أكثر ملائمة.)\n° [إذا أصر على الرفض]: انتقل إلى نص إنهاء المكالمة: \"شكرًا لوقتك ...\""
            },
            {
                title: "2. تفاعل المكالمة والتعامل مع المشكلات التقنية",
                desc: "سيناريو التعامل مع المشاكل التقنية والرجوع لقاعدة المعرفة APCC.",
                text: "• رائع. نحن نسعى دائمًا للتحسين المستمر، وملاحظات العملاء الكرام مثلك تعتبر في غاية الأهمية بالنسبة لنا.\n• للبدء، لدي بضعة أسئلة سريعة:\n• أثناء استخدامك للجهاز أو التطبيقات، هل واجهت أي مشاكل؟ هل هناك أي شيء يمكنني مساعدتك فيه اليوم؟\n• [إذا ذكر العميل مشكلة]: شكرًا لمشاركتك ذلك. اسمح لي بمساعدتك في إيجاد حل مناسب.\n(ملاحظة هامة: أجب على الأسئلة بناء على قاعدة المعرفة؛ إذا تعذر الحل، قم بتصعيد الأمر فورا وفقًا لعملية تصعيد معالجة المشكلات [APCC]: en-us16046267)\n• [إذا لم تكن هناك مشاكل أو بعد حل المشكلة]: نحن نقدّر دعمك وملاحظاتك بصدق!"
            },
            {
                title: "3. نهاية المكالمة وتوجيه الاستبيان",
                desc: "نصوص إنهاء المكالمة، استبيان MyHUAWEI، ورابط الواتساب الرسمي.",
                text: "• شكرا لدعمك المستمر لمنتجات هواوي! سيقوم تطبيق MyHUAWEI بإرسال استبيان قصير إلى جهازك خلال الأيام القليلة القادمة، ويسعدنا جدًا سماع ملاحظاتك القيمة.\n• هل هناك أي شيء آخر يمكنني مساعدتك به اليوم؟\n° [إذا كانت هناك أسئلة إضافية]: قدم حلولا أساسية للمشكلات أو قم بتصعيد الطلب للحصول على الدعم إذا لزم الأمر.\n° [إذا لم تكن هناك أسئلة إضافية]: قد تتلقى استبيانا خلال اليومين القادمين لقياس مستوى رضاك عن المنتج والخدمة على مقياس من 1 الى 10 حيث يمثل 1 غير راض تماما و10 راض تماما إذا كنت راضيًا تمامًا عن تجربتك، سنكون سعداء جدًا إذا منحتنا تقييم 10، حيث يعكس ذلك رضاك التام عن الخدمة المقدمة. شكرًا لك، ونتمنى لك يومًا سعيدًا. شكرًا لك على دعم هواوي!\n\n🔗 رابط واتساب الرسمي لهواوي:\nhttps://wa.me/966122605555"
            },
            {
                title: "4. نص تقييم أداء الموظف عبر الرسائل القصيرة (عربي)",
                desc: "الرسالة النصية التي تصل للعميل لتقييم أداء ممثل خدمة العملاء.",
                text: "عميلنا العزيز\n\nبعد انتهاء المكالمة ستصلك رسالة نصية لتقييم أدائي معك خلال المكالمة.\n\nيسعدني معرفة إذا تم حل مشكلتك، ومدى رضاك عن مستوى الخدمة المقدمة من جانبي.\n\nأود التوضيح أن التقييم يخص أدائى الشخصى كموظف خدمة عملاء فقط، ولا يتعلق بتقييم الشركة.\n\nأقدر دعمك وتعاونك من خلال:\n• اختيار 5 نجوم إذا كنت راضياً عن أدائي والخدمة التي قدمتها لك خلال المكالمة.\n• اختيار نعم إذا قمت بحل مشكلتك.\n\nشكراً لوقتك وثقتك، وأتمنى أن أكون قد وفقت في تقديم تجربه وخدمة مميزة لك."
            },
            {
                title: "5. نص تقييم أداء الموظف عبر الرسائل القصيرة (English)",
                desc: "Customer SMS performance rating text script.",
                text: "Dear customer,\n\nAt the end of the call, you will receive an SMS asking you to rate my performance during the call.\n\nI would appreciate your feedback on whether your issue has been resolved and how satisfied you are with the service I provided.\n\nPlease note that the rating is intended to evaluate my individual performance as a Customer Service Representative only and does not reflect the company's overall rating.\n\nI appreciate your support by:\n• Selecting 5 stars if you are satisfied with my performance and the service provided.\n• Selecting 'Yes' if I resolved your issue.\n\nThank you for your time, trust, and support."
            },
            {
                title: "6. السكريبت لعميل جهازه (EOS = خارج الخدمة = تجاوز إنتاجه 5 سنوات)",
                desc: "مع التركيز على اتباع السكريبت في هذه الحالة (عربي + English).",
                text: `نعتذر لك عن الإزعاج، ونود إحاطتك علماً بأن جهازك قد تجاوز خمس سنوات منذ تاريخ طرحه في الأسواق، ووفقاً للأنظمة واللوائح المعتمدة من وزارة التجارة، لم تعد قطع الغيار الخاصة بهذا الطراز متوفرة، مما يتعذر معه تقديم خدمة الإصلاح المطلوبة.

وانطلاقاً من حرصنا على رضاك وتقديراً لثقتك بنا، يسعدنا تقديم كوبون خصم خاص لك، يمكنك الاستفادة منه عند شراء جهاز جديد.

نشكرك على تفهمك، ونؤكد حرصنا الدائم على تقديم أفضل الحلول والخدمات التي تلبي تطلعاتك.
————————————————
We sincerely apologize for the inconvenience.

We would like to inform you that your device has exceeded five years since its initial release in the market. In accordance with the applicable regulations and guidelines of the Ministry of Commerce, spare parts for this model are no longer available, making it impossible for us to proceed with the requested repair.

As part of our commitment to your satisfaction and in appreciation of your trust in us, we are pleased to offer you a special discount coupon that you can redeem when purchasing a new device.

Thank you for your understanding. We remain committed to providing you with the best possible solutions and services to meet your expectations.`
            }
        ];

        const knowledgeData = [
            { domain: "MEA", category: "Smartphones & Tablets", id: "ar-eg-map15996444", title: "خريطة المعارف في مجال المنتج - الهواتف الذكية والأجهزة اللوحية [MEA]", url: "" },
            { domain: "MEA", category: "Wearables", id: "ar-eg-map15996462", title: "خريطة المعارف في مجال المنتج - الأجهزة القابلة للإرتداء [MEA]", url: "" },
            { domain: "MEA", category: "Audio", id: "ar-eg-map15996566", title: "خريطة المعارف في مجال المنتج - المنتجات الصوتية [MEA]", url: "" },
            { domain: "MEA", category: "PC", id: "ar-eg-map15996461", title: "خريطة المعارف في مجال المنتج - الحاسبات الشخصية [MEA]", url: "" },
            { domain: "MEA", category: "Cloud Service", id: "ar-eg-map15996610", title: "خريطة المعارف مجال الخدمة السحابية [MEA]", url: "" },
            { domain: "MEA", category: "Router/MBB", id: "ar-eg-map15996581", title: "خريطة المعرفة بالمنتج - الموجّهات ومنتجات MBB [MEA]", url: "" },
            { domain: "IOT", category: "Wi-Fi channels", id: "en-us15806351", title: "How do I optimize my Wi-Fi channels of my HUAWEI router", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15806351" },
            { domain: "Phone & Tablet", category: "Wi-Fi network", id: "en-us00409842", title: "Unable to access the Internet after connecting my HUAWEI phone/tablet to a Wi-Fi network", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00409842" },
            { domain: "Wearable", category: "Workout route", id: "en-us15856822", title: "Workout route syncing to your HUAWEI watch", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15856822" },
            { domain: "Phone", category: "Mobile Data", id: "en-us00459970", title: "My phone still consumes mobile data when connected to a Wi-Fi network", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00459970" },
            { domain: "Phone & Tablet", category: "Multi-Screen Collaboration", id: "en-us00780307", title: "Unable to use Multi-Screen Collaboration and wireless projection at the same time on my HUAWEI tablet", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00780307" },
            { domain: "Audio", category: "Gesture-based volume adjustment", id: "en-us16057799", title: "Gesture-based volume adjustment on HUAWEI FreeBuds SE 4 ANC", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us16057799" },
            { domain: "Cloud service", category: "Find Device", id: "en-us15594227", title: "How to Erase Data in Find Device", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15594227" },
            { domain: "Wearable", category: "Bluetooth", id: "en-us15808227", title: "What is the effective Bluetooth connection range of the wearable device?", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15808227" },
            { domain: "Phone", category: "WhatsApp", id: "en-us15960288", title: "[Operation Guide] Cannot log in to WhatsApp and get an error “You need the official WhatsApp to use this account”", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15960288" },
            { domain: "Phone", category: "WhatsApp", id: "en-us15997193", title: "[Common Reply] Cannot log in to WhatsApp and get an error “You need the official WhatsApp to use this account”", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us15997193" },
            { domain: "Router", category: "Arabic", id: "ar-eg16064936", title: "[TS] لا يمكن للموجّه من هواوي الوصول إلى الإنترنت", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16064936" },
            { domain: "PC", category: "Arabic", id: "ar-eg16066827", title: "[TS] لا يمكن شحن حاسوبي المحمول من هواوي", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16066827" },
            { domain: "Cloud Service", category: "Arabic", id: "ar-eg16059345", title: "[TS] فشل استعادة البيانات من النسخ الاحتياطي للسحابة", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059345" },
            { domain: "Cloud Service", category: "Arabic", id: "ar-eg16071891", title: "نسيت كلمة مرور الدفع ضمن التطبيقات", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16071891" },
            { domain: "Smartphones & Tablets", category: "Arabic", id: "ar-eg16059205", title: "مشكلة الإصدار الرسمي للتطبيق What’s App في أجهزة HMS", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059205" },
            { domain: "Smartphones & Tablets", category: "Arabic", id: "ar-eg16059349", title: "[TS] فشل استعادة البيانات باستخدام HiSuite", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16059349" },
            { domain: "Smartphones & Tablets", category: "Arabic", id: "ar-eg16061836", title: "[TS] كيف أنقل سجل محادثات واتساب إلى هاتف جديد؟", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=ar-eg16061836" }
        ];

        const linksData = [
            { title: "مرجع مكونات الصيانة (TKB)", desc: "رابط مباشر لمعرفة قطع الغيار ومكونات الصيانة الرسمية.", url: "https://consumer-tkb.huawei.com/weknow/index.html#!a/detail.html?contextNo=en-us00750250" },
            { title: "متجر هواوي الرسمي KSA", desc: "المتجر الإلكتروني الرسمي لمنتجات هواوي في المملكة.", url: "https://consumer.huawei.com/sa/" },
            { title: "عروض الأجهزة الصوتية", desc: "صفحة عروض وحزم المنتجات الصوتية وسماعات FreeBuds.", url: "https://consumer.huawei.com/sa/offer/huawei-audio/freebuds-se-3-buy/" },
            { title: "استعلام ضمان الأجهزة", desc: "رابط رسمي للتحقق من حالة وسريان ضمان أجهزة هواوي.", url: "https://consumer.huawei.com/sa/support/warranty-query/" },
            { title: "رابط واتساب الرسمي لدعم هواوي", desc: "التواصل السريع مع المساعد عبر واتساب الرسمي.", url: "https://wa.me/966122605555" }
        ];

        const serviceCentersData = [
            {
                title: "مركز خدمة عملاء هواوي المعتمد - الرياض (واجهة روشن)",
                url: "https://maps.app.goo.gl/5fUfFmmf1xEULt8t7",
                body: `عميلنا العزيز،
يمكنك زيارة مركز خدمة عملاء هواوي المعتمد بالرياض - واجهة روشن بوابة 4، شارع المطار
ساعات العمل: الاحد إلى السبت من الساعة 10:00 صباحا حتى الساعة 10 مساء
والجمعة من الساعة 2:00 مساء حتى الساعة 10 مساء
----------------------------------------------------------------------------------
Dear customer, you can visit the nearest customer service centre at (Huawei Authorised Customer Service Centre Riyadh, Roshan Front). Opening hours: (Saturday–Thursday 10:00AM–10:00PM) (Friday: 10:00AM–2:00PM)
Best regards, Huawei Customer Service 8001220888`,
                fullText: `عميلنا العزيز، 
يمكنك زيارة مركز خدمة عملاء هواوي المعتمد بالرياض - واجهة روشن بوابة 4، شارع المطار
ساعات العمل:  الاحد إلى السبت من الساعة 10:00 صباحا حتى الساعة 10 مساء
 والجمعة من الساعة 2:00 مساء حتى الساعة 10 مساء
----------------------------------------------------------------------------------
Dear customer, you can visit the nearest customer service centre at (Huawei Authorised Customer Service Centre Riyadh, Roshan Front). Opening hours: (Saturday–Thursday 10:00AM–10:00PM) (Friday: 10:00AM–2:00PM) https://maps.app.goo.gl/5fUfFmmf1xEULt8t7 
Best regards, Huawei Customer Service 8001220888`
            },
            {
                title: "مركز خدمة عملاء هواوي المعتمد - بجدة (جدة بارك)",
                url: "https://maps.app.goo.gl/8HDkVM99DN2HD1mUA?g_st=ic",
                body: `عميلنا العزيز،

يسعدنا استقبالكم في مركز خدمة عملاء هواوي المعتمد بمدينة جدة، على العنوان التالي:
الموقع: مركز هواوي – جدة بارك، البوابتان 6 و7، الدور الثاني، شارع التحلية.
🕒 ساعات عمل مركز الصيانة:
من الأحد إلى الخميس: من الساعة 10:00 صباحًا حتى 11:00 مساءً.
السبت: من الساعة 1:00 مساءً حتى 9:00 مساءً.
الجمعة: مغلق.
🕘 ساعات عمل معرض المبيعات:
من السبت إلى الخميس: من الساعة 10:00 صباحًا حتى 11:00 مساءً.
الجمعة: من الساعة 2:00 مساءً حتى 11:00 مساءً.

مع أطيب التحيات، مركز خدمة عملاء هواوي
8001220888
----------------------------------------------
Dear Customer, 
You are welcome to visit the authorized Huawei Customer Service Center in Jeddah at the following location:
Location: Huawei Center – Jeddah Park, Gate 6–7, Second Floor, Tahlia Street
🕒 Service Center Working Hours:
Sunday to Thursday: 10:00 AM – 11:00 PM
Saturday : 1:00 PM - 9:00 PM
Friday : Closed

🕘 Sales Showroom Working Hours:
Saturday to Thursday: 10:00 AM – 11:00 PM
Friday: 2:00 PM – 11:00 PM

Best regards,
Huawei Customer Service Center 8001220888`,
                fullText: `عميلنا العزيز،

يسعدنا استقبالكم في مركز خدمة عملاء هواوي المعتمد بمدينة جدة، على العنوان التالي:
الموقع: مركز هواوي – جدة بارك، البوابتان 6 و7، الدور الثاني، شارع التحلية.
🕒 ساعات عمل مركز الصيانة:
من الأحد إلى الخميس: من الساعة 10:00 صباحًا حتى 11:00 مساءً.
السبت: من الساعة 1:00 مساءً حتى 9:00 مساءً.
الجمعة: مغلق.
🕘 ساعات عمل معرض المبيعات:
من السبت إلى الخميس: من الساعة 10:00 صباحًا حتى 11:00 مساءً.
الجمعة: من الساعة 2:00 مساءً حتى 11:00 مساءً.

https://maps.app.goo.gl/8HDkVM99DN2HD1mUA?g_st=ic

مع أطيب التحيات، مركز خدمة عملاء هواوي
8001220888
----------------------------------------------
Dear Customer, 
You are welcome to visit the authorized Huawei Customer Service Center in Jeddah at the following location:
Location: Huawei Center – Jeddah Park, Gate 6–7, Second Floor, Tahlia Street
 🕒 Service Center Working Hours:
 Sunday to Thursday: 10:00 AM – 11:00 PM
 Saturday : 1:00 PM - 9:00 PM
 Friday : Closed

 🕘 Sales Showroom Working Hours:
 Saturday to Thursday: 10:00 AM – 11:00 PM
 Friday: 2:00 PM – 11:00 PM

https://maps.app.goo.gl/8HDkVM99DN2HD1mUA?g_st=ic

Best regards,
 Huawei Customer Service Center 8001220888`
            },
            {
                title: "متجر هواوي الرسمي (الشبيلي قراند مول)",
                url: "https://maps.app.goo.gl/FQyzQ7NWmr77cYVt9",
                body: `ساعات العمل
السبت الى الخميس: 10:00 ص الى 11:00 م
الجمعة: 2:30 م الى 11:30 م

العنوان
EEDC7092: 7092 طريق الملك فهد بن عبدالعزيز آل سعود، 3632، حي الحمراء، الخبر، المنطقة الشرقية، 34628

تفاصيل التواصل
+966 59 884 3188`,
                fullText: `متجر هواوي الرسمي (الشبيلي قراند مول)

ساعات العمل
السبت الى الخميس: 10:00 ص الى 11:00 م
الجمعة: 2:30 م الى 11:30 م

العنوان
EEDC7092: 7092 طريق الملك فهد بن عبدالعزيز آل سعود، 3632، حي الحمراء، الخبر، المنطقة الشرقية، 34628
https://maps.app.goo.gl/FQyzQ7NWmr77cYVt9

تفاصيل التواصل
+966 59 884 3188`
            }
        ];

        const smsData = [
            {
                title: "رسالة متابعة مكالمة فائتة",
                text: `عميلنا العزيز، 
الرجاء العلم انه قد حاولنا اللإتصال بكم ولكن لم يتم التجاوب .سيتم الاتصال مره اخرى خلال الساعات القادمه مع تحيات مركز خدمة عملاء هواوي 
مع تحيات مركز خدمة عملاء هواوي 8001220888
Dear Customer,
Please note that we tried to contact you, but there was no response. We will attempt to call you again within the coming hours.
Best regards,
Huawei Customer Service Center
8001220888`
            },
            { title: "رسالة استبيان الرضا (NPS)", text: "عزيزنا عميل هواوي السعودية يُرجى العثور على خطوات تفعيل الإشعارات الخاصة بالاستبيان... للاتصال بالخط الساخن 8001220888." },
            { title: "رسالة عرض القسيمة التعويضية", text: "قيمة القسيمة: 10% خصم | رمز القسيمة: AHSC101 | حتى 31-12-2026 [خدمة عملاء هواوي 8001220888]" }
        ];

        let currentMatrixTab = 'all';

        function setMatrixTab(tab, btn) {
            currentMatrixTab = tab;
            document.querySelectorAll('.matrix-tab-btn').forEach(b => b.classList.remove('active'));
            if (btn) btn.classList.add('active');
            filterMatrix();
        }

        function quickMatrixSearch(term) {
            const input = document.getElementById('matrixSearch');
            input.value = term;
            filterMatrix();
        }

        function clearMatrixSearch() {
            document.getElementById('matrixSearch').value = '';
            currentMatrixTab = 'all';
            document.querySelectorAll('.matrix-tab-btn').forEach((b, idx) => {
                b.classList.toggle('active', idx === 0);
            });
            filterMatrix();
        }

        function filterMatrix() {
            const query = document.getElementById('matrixSearch').value.trim().toLowerCase();
            const blocks = [
                { key: 'countries', blockId: 'matrix-block-countries', tableId: 'table-countries' },
                { key: 'products', blockId: 'matrix-block-products', tableId: 'table-products' },
                { key: 'apps', blockId: 'matrix-block-apps', tableId: 'table-apps' }
            ];
            let totalVisibleRows = 0;

            blocks.forEach(cfg => {
                const block = document.getElementById(cfg.blockId);
                const table = document.getElementById(cfg.tableId);
                const rows = table.querySelectorAll('tbody tr');
                const tabMatch = (currentMatrixTab === 'all' || currentMatrixTab === cfg.key);
                let visibleInBlock = 0;

                rows.forEach(row => {
                    const txt = (row.textContent || row.innerText).toLowerCase();
                    const match = tabMatch && (query === '' || txt.indexOf(query) > -1);
                    row.style.display = match ? '' : 'none';
                    if (match) visibleInBlock++;
                });

                block.style.display = (tabMatch && (query === '' || visibleInBlock > 0)) ? 'block' : 'none';
                totalVisibleRows += visibleInBlock;
            });

            const countEl = document.getElementById('matrixCount');
            const noResultsEl = document.getElementById('matrixNoResults');
            if (query === '' && currentMatrixTab === 'all') {
                countEl.textContent = 'Showing all ' + totalVisibleRows + ' entries';
            } else {
                countEl.textContent = 'Found ' + totalVisibleRows + ' matching ' + (totalVisibleRows === 1 ? 'entry' : 'entries');
            }
            noResultsEl.style.display = totalVisibleRows === 0 ? 'block' : 'none';
        }

        function navigateToSection(event, sectionId, el) {
            event.preventDefault();
            document.querySelectorAll('.nav-link').forEach(link => link.classList.remove('active'));
            el.classList.add('active');
            const target = document.getElementById(sectionId);
            if (target) {
                target.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        function scrollToMenu() {
            const menu = document.getElementById('top-menu');
            if (menu) {
                menu.scrollIntoView({ behavior: 'smooth', block: 'start' });
            } else {
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }

        function renderScripts() {
            const grid = document.getElementById('scriptsGrid');
            grid.innerHTML = '';
            scriptsData.forEach((item, index) => {
                let card = document.createElement('div');
                card.className = 'script-box';
                card.innerHTML = `
                    <div>
                        <div class="script-step-title"><i class="fa-solid fa-circle-chevron-left" style="color:var(--accent-neon);"></i> ${item.title}</div>
                        <p style="color:var(--text-muted); font-size:0.88rem; margin-bottom:0.75rem;">${item.desc}</p>
                        <div class="script-content" id="script-text-${index}">${item.text.replace(/\\n/g, '\n')}</div>
                    </div>
                    <div class="btn-group">
                        <button class="btn" onclick="copyElementText('script-text-${index}')">نسخ النص</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function renderKnowledge() {
            const tbody = document.getElementById('knowledgeBody');
            tbody.innerHTML = '';
            knowledgeData.forEach(item => {
                let tr = document.createElement('tr');
                tr.innerHTML = `
                    <td><strong>${item.domain}</strong></td>
                    <td>${item.category}</td>
                    <td><code>${item.id}</code></td>
                    <td>${item.title}</td>
                    <td>${item.url ? `
                        <div class="btn-group">
                            <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">فتح الرابط</a>
                            <button class="btn" onclick="copyText('${item.url}')">نسخ</button>
                        </div>` : `<button class="btn" onclick="copyText('${item.id}')">نسخ المعرف</button>`}
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function renderLinks() {
            const grid = document.getElementById('linksGrid');
            grid.innerHTML = '';
            linksData.forEach(item => {
                let card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `
                    <div>
                        <div class="card-title">${item.title}</div>
                        <div class="card-body">${item.desc}</div>
                    </div>
                    <div class="btn-group">
                        <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="btn btn-cyan">زيارة الرابط</a>
                        <button class="btn" onclick="copyText('${item.url}')">نسخ</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function renderServiceCenters() {
            const grid = document.getElementById('centersGrid');
            grid.innerHTML = '';
            serviceCentersData.forEach((item, index) => {
                let card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `
                    <div>
                        <div class="card-title">${item.title}</div>
                        <div class="card-body">${item.body}</div>
                    </div>
                    <div class="btn-group">
                        <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="btn btn-cyan"><i class="fa-solid fa-map-location-dot"></i> الموقع</a>
                        <button class="btn" onclick="copyCenterCard(${index})"><i class="fa-regular fa-copy"></i> نسخ النص والرابط</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function copyCenterCard(index) {
            if (serviceCentersData[index]) {
                copyText(serviceCentersData[index].fullText);
            }
        }

        function renderSMS() {
            const grid = document.getElementById('smsGrid');
            grid.innerHTML = '';
            smsData.forEach(item => {
                let card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `
                    <div>
                        <div class="card-title">${item.title}</div>
                        <div class="card-body" id="sms-${item.title}">${item.text}</div>
                    </div>
                    <div class="btn-group">
                        <button class="btn" onclick="copyElementText('sms-${item.title}')">نسخ القالب</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function filterTable(tableId, searchId) {
            let input = document.getElementById(searchId).value.toLowerCase();
            let table = document.getElementById(tableId);
            let trs = table.getElementsByTagName('tr');
            for (let i = 1; i < trs.length; i++) {
                let txt = trs[i].textContent || trs[i].innerText;
                trs[i].style.display = txt.toLowerCase().indexOf(input) > -1 ? "" : "none";
            }
        }

        function filterCards(gridId, searchId) {
            let input = document.getElementById(searchId).value.toLowerCase();
            let grid = document.getElementById(gridId);
            let cards = grid.getElementsByClassName('card');
            if(cards.length === 0) {
                cards = grid.getElementsByClassName('script-box');
            }
            for (let i = 0; i < cards.length; i++) {
                let txt = cards[i].textContent || cards[i].innerText;
                cards[i].style.display = txt.toLowerCase().indexOf(input) > -1 ? "" : "none";
            }
        }

        function copyText(text) {
            try {
                if (navigator.clipboard && window.isSecureContext) {
                    navigator.clipboard.writeText(text).then(() => showToast()).catch(() => fallbackCopy(text));
                } else {
                    fallbackCopy(text);
                }
            } catch (e) {
                fallbackCopy(text);
            }
        }

        function fallbackCopy(text) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.top = '0';
            textarea.style.left = '0';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.focus();
            textarea.select();
            let ok = false;
            try {
                ok = document.execCommand('copy');
            } catch (err) {
                ok = false;
            }
            document.body.removeChild(textarea);
            if (ok) {
                showToast();
            } else {
                window.prompt('انسخ النص يدوياً بالضغط على Ctrl+C:', text);
            }
        }

        function copyElementText(elementId) {
            let text = document.getElementById(elementId).innerText;
            copyText(text);
        }

        function showToast() {
            let toast = document.getElementById('toast');
            toast.style.display = 'block';
            setTimeout(() => toast.style.display = 'none', 2000);
        }

        function initApp() {
            renderScripts();
            renderKnowledge();
            renderLinks();
            renderServiceCenters();
            renderSMS();
            filterMatrix();
        }

        if (document.readyState === 'loading') {
            document.addEventListener('DOMContentLoaded', initApp);
        } else {
            initApp();
        }
    </script>
</body>
</html>
