<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Phoenix Tempest | Arvin Siyami</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #09090b;
            --card-bg: #121216;
            --card-border: #27272a;
            --text-main: #f4f4f5;
            --text-muted: #a1a1aa;
            --accent-gold: #eab308;
            --accent-gold-glow: rgba(234, 179, 8, 0.15);
            --accent-purple: #a855f7;
            --success: #22c55e;
            --danger: #ef4444;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.7;
            overflow-x: hidden;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        /* Hero Section */
        .hero {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            padding: 60px 20px;
            background: linear-gradient(180deg, #18181b 0%, var(--bg-color) 100%);
            border-bottom: 1px solid var(--card-border);
            position: relative;
        }

        .logo-container {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            overflow: hidden;
            border: 2px solid var(--accent-gold);
            box-shadow: 0 0 30px var(--accent-gold-glow);
            margin-bottom: 25px;
        }

        .logo-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .brand-subtitle {
            font-family: 'Playfair Display', serif;
            color: var(--accent-gold);
            font-size: 1.4rem;
            letter-spacing: 2px;
            margin-bottom: 10px;
            text-transform: uppercase;
        }

        h1 {
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 10px;
            letter-spacing: -0.5px;
        }

        .job-title {
            color: var(--accent-purple);
            font-size: 1.25rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 20px;
        }

        .hero-desc {
            max-width: 700px;
            color: var(--text-muted);
            font-size: 1.05rem;
        }

        /* Grid Sections */
        .grid-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            margin: 40px 0;
        }

        .stat-card {
            background-color: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 12px;
            padding: 25px;
            text-align: center;
            transition: transform 0.3s ease, border-color 0.3s ease;
        }

        .stat-card:hover {
            transform: translateY(-4px);
            border-color: var(--accent-gold);
        }

        .stat-value {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 5px;
        }

        .stat-label {
            color: var(--text-muted);
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .text-gold { color: var(--accent-gold); }
        .text-success { color: var(--success); }
        .text-danger { color: var(--danger); }
        .text-purple { color: var(--accent-purple); }

        /* Content Sections */
        section {
            background-color: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 16px;
            padding: 35px;
            margin-bottom: 30px;
        }

        h2 {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 12px;
            border-bottom: 1px solid var(--card-border);
            padding-bottom: 15px;
        }

        .specs-list {
            list-style: none;
        }

        .specs-list li {
            padding: 12px 0;
            border-bottom: 1px solid var(--card-border);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .specs-list li:last-child {
            border-bottom: none;
        }

        .spec-name {
            color: var(--text-muted);
        }

        .spec-val {
            font-weight: 600;
        }

        p.section-text {
            color: var(--text-muted);
            margin-bottom: 15px;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 40px 20px;
            color: var(--text-muted);
            font-size: 0.9rem;
            border-top: 1px solid var(--card-border);
            margin-top: 60px;
        }

        @media (max-width: 768px) {
            h1 { font-size: 2.2rem; }
            .hero { padding: 40px 15px; }
            section { padding: 20px; }
        }
    </style>
</head>
<body>

    <!-- Hero Header -->
    <header class="hero">
        <div class="logo-container">
            <img src="cPmHDms4CwK1qi_-Hq_8WzZyfF4-bdZkx2uGTiyzAN48rZQuRw.webp" alt="Phoenix Tempest Logo">
        </div>
        <div class="brand-subtitle">Phoenix Tempest</div>
        <h1>Arvin Siyami</h1>
        <div class="job-title">Geometric Market Analyst</div>
        <p class="hero-desc">
            Specialized in NDS (Faz Logic) methodology, decoding market dynamics through pure geometry and advanced structural schematics. Operating with institutional precision and rigorous risk protocols.
        </p>
    </header>

    <div class="container">

        <!-- Performance Statistics -->
        <div class="grid-stats">
            <div class="stat-card">
                <span class="stat-value text-gold">40% - 100%</span>
                <span class="stat-label">Monthly Return</span>
            </div>
            <div class="stat-card">
                <span class="stat-value text-success">7 / 10</span>
                <span class="stat-label">Win Rate</span>
            </div>
            <div class="stat-card">
                <span class="stat-value text-purple">1 : 3</span>
                <span class="stat-label">Risk to Reward</span>
            </div>
            <div class="stat-card">
                <span class="stat-value text-danger">3%</span>
                <span class="stat-label">Risk Per Trade</span>
            </div>
        </div>

        <!-- Strategy & Methodology -->
        <section>
            <h2>Methodology & Core Framework</h2>
            <p class="section-text">
                My analytical edge is built upon the NDS (Faz Logic) framework. I do not rely on lagging indicators; instead, I treat the price action as a geometric landscape governed by structural schematics and mathematical symmetry.
            </p>
            <ul class="specs-list">
                <li>
                    <span class="spec-name">Core Strategy</span>
                    <span class="spec-val text-gold">NDS (Faz Logic / Market Geometry)</span>
                </li>
                <li>
                    <span class="spec-name">Primary Markets</span>
                    <span class="spec-val">Dow Jones (US30) & Gold (XAUUSD)</span>
                </li>
                <li>
                    <span class="spec-name">Execution Timeframes</span>
                    <span class="spec-val">1m, 15m, 1h Confluence</span>
                </li>
                <li>
                    <span class="spec-name">Market Experience</span>
                    <span class="spec-val">3 Years Total (1 Yr Crypto + 2 Yrs Forex)</span>
                </li>
            </ul>
        </section>

        <!-- Risk Management Protocols -->
        <section>
            <h2>Risk Management & Discipline</h2>
            <p class="section-text">
                Capital preservation supersedes profitability. Execution is strictly bound by rule-based algorithmic parameters to filter out emotional decision-making.
            </p>
            <ul class="specs-list">
                <li>
                    <span class="spec-name">Per-Trade Allocation</span>
                    <span class="spec-val text-success">Strictly 3% of Total Equity</span>
                </li>
                <li>
                    <span class="spec-name">Execution Protocol</span>
                    <span class="spec-val">Zero discretionary entry without verified trading plan alignment</span>
                </li>
                <li>
                    <span class="spec-name">Market Filtering</span>
                    <span class="spec-val text-danger">Complete avoidance during high manipulation and anomalous volatility days</span>
                </li>
            </ul>
        </section>

    </div>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Phoenix Tempest &mdash; Arvin Siyami. All Rights Reserved.</p>
        <p style="font-size: 0.8rem; margin-top: 5px; color: #71717a;">Institutional Grade Geometric Analysis &amp; Proprietary Execution.</p>
    </footer>

</body>
</html>
# -t
