"ledgers": [<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>TRUST VERGHE — Node Network Dashboard</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Space+Mono:wght@400;700&display=swap');
  *{box-sizing:border-box;margin:0;padding:0}
  :root{
    --navy:#050E1C;--navy2:#0A1628;--navy3:#0F2040;--navy4:#162D52;
    --gold:#C9A84C;--gold2:#E8C878;--gold3:#7A6030;
    --cyan:#4FC3F7;--cyan2:#1A5F7A;
    --green:#43E97B;--green2:#1A5C35;
    --purple:#A78BFA;--orange:#FB923C;--red:#FF6B6B;
    --white:#F0F4FF;--muted:#8899BB;--card:#0D1F3C;--border:#1E3A6E;
  }
  body{background:var(--navy);color:var(--white);font-family:'Space Grotesk',sans-serif;min-height:100vh}
  ::-webkit-scrollbar{width:4px;height:4px}
  ::-webkit-scrollbar-track{background:var(--navy2)}
  ::-webkit-scrollbar-thumb{background:var(--gold3);border-radius:2px}
  @keyframes pulse{0%,100%{opacity:1}50%{opacity:.4}}
  @keyframes slideIn{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}
  @keyframes glow{0%,100%{box-shadow:0 0 8px #C9A84C44}50%{box-shadow:0 0 24px #C9A84C88}}
  @keyframes spin{from{transform:rotate(0deg)}to{transform:rotate(360deg)}}
  @keyframes blink{0%,100%{opacity:1}50%{opacity:0}}

  /* HEADER */
  .header{background:linear-gradient(90deg,var(--navy4),var(--navy2));border-bottom:1px solid var(--border);padding:0 24px;position:sticky;top:0;z-index:100;backdrop-filter:blur(12px)}
  .header-inner{max-width:1400px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;height:64px}
  .logo{width:42px;height:42px;background:linear-gradient(135deg,var(--gold),var(--gold2));border-radius:8px;display:flex;align-items:center;justify-content:center;font-family:'Space Mono',monospace;font-weight:700;color:var(--navy);font-size:14px;animation:glow 3s ease-in-out infinite;flex-shrink:0}
  .brand-name{font-weight:700;font-size:18px;letter-spacing:2px}
  .brand-sub{font-size:10px;color:var(--muted);letter-spacing:3px;text-transform:uppercase}
  .status-dot{width:8px;height:8px;border-radius:50%;background:var(--green);animation:pulse 2s infinite}

  /* TABS */
  .tabs{background:var(--navy3);border-bottom:1px solid var(--border);overflow-x:auto}
  .tabs-inner{max-width:1400px;margin:0 auto;padding:0 24px;display:flex}
  .tab{padding:14px 20px;background:none;border:none;cursor:pointer;font-size:13px;font-family:'Space Grotesk',sans-serif;border-bottom:2px solid transparent;transition:all .2s;white-space:nowrap;color:var(--muted)}
  .tab.active{color:var(--gold);border-bottom-color:var(--gold);font-weight:700}
  .tab:hover:not(.active){color:var(--white)}

  /* LAYOUT */
  .content{max-width:1400px;margin:0 auto;padding:32px 24px;animation:slideIn .4s ease}
  .section{display:none}.section.active{display:block}

  /* CARDS */
  .card{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:20px}
  .card-title{font-size:11px;color:var(--gold);letter-spacing:2px;text-transform:uppercase;margin-bottom:16px;font-family:'Space Mono',monospace}
  .grid2{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:16px}
  .grid3{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px}
  .grid4{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:12px}
  .row{display:grid;grid-template-columns:1fr 1fr;gap:16px}
  @media(max-width:700px){.row{grid-template-columns:1fr}}

  /* NODE CARDS */
  .node-card{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:22px;transition:all .2s;cursor:default;position:relative;overflow:hidden}
  .node-card:hover{transform:translateY(-3px)}
  .node-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px}
  .node-status{display:flex;align-items:center;gap:6px;font-size:11px;font-family:'Space Mono',monospace}
  .node-dot{width:7px;height:7px;border-radius:50%}
  .node-dot.active{background:var(--green);animation:pulse 2s infinite}
  .node-dot.planned{background:var(--gold);animation:pulse 3s infinite}
  .node-dot.research{background:var(--muted)}
  .node-sym{font-family:'Space Mono',monospace;font-weight:700;font-size:22px;margin:10px 0 4px}
  .node-name{font-size:14px;font-weight:600;margin-bottom:4px}
  .node-detail{font-size:12px;color:var(--muted);margin-bottom:3px}
  .badge{font-size:10px;padding:2px 8px;border-radius:20px;display:inline-block;margin-top:6px}

  /* STATS */
  .stat-card{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:18px;text-align:center}
  .stat-val{font-size:36px;font-weight:700;font-family:'Space Mono',monospace;margin:6px 0}
  .stat-lbl{font-size:12px;color:var(--muted)}

  /* TABLE */
  table{width:100%;border-collapse:collapse;font-size:13px}
  thead tr{border-bottom:1px solid var(--border)}
  th{padding:10px 14px;text-align:left;color:var(--gold);font-weight:600;white-space:nowrap}
  td{padding:10px 14px;border-bottom:1px solid #1E3A6E33}
  tr:nth-child(even) td{background:#162D5222}
  tr:hover td{background:#1E3A6E44}

  /* PROGRESS */
  .progress-bar{height:8px;background:var(--navy4);border-radius:4px;overflow:hidden;margin-top:6px}
  .progress-fill{height:100%;border-radius:4px;transition:width .5s ease}

  /* CODE */
  pre{background:#060F1E;border:1px solid var(--border);border-radius:10px;padding:20px;font-family:'Space Mono',monospace;font-size:12px;line-height:1.8;color:#C9D1D9;overflow-x:auto;white-space:pre}

  /* BUTTON */
  .btn{padding:10px 20px;border-radius:8px;border:none;cursor:pointer;font-family:'Space Grotesk',sans-serif;font-size:13px;font-weight:600;transition:all .2s}
  .btn-gold{background:linear-gradient(135deg,var(--gold),var(--gold2));color:var(--navy)}
  .btn-gold:hover{opacity:.9;transform:translateY(-1px)}
  .btn-outline{background:transparent;border:1px solid var(--border);color:var(--muted)}
  .btn-outline.active,
  .btn-outline:hover{border-color:var(--gold);color:var(--gold);background:#C9A84C11}

  /* DIVIDER */
  .divider{border:none;border-bottom:1px solid var(--border);margin:24px 0}

  /* NODE NETWORK VISUAL */
  .network-visual{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:24px;margin-bottom:24px}
  .node-ring{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;margin-top:16px}
  .node-pill{display:flex;align-items:center;gap:8px;padding:8px 16px;border-radius:30px;border:1px solid;font-size:12px;font-family:'Space Mono',monospace;font-weight:700;transition:all .2s}
  .node-pill:hover{transform:scale(1.05)}

  /* YIELD MATRIX */
  .yield-row{display:flex;align-items:center;gap:12px;margin-bottom:14px}
  .yield-name{font-size:13px;min-width:90px;color:var(--white)}
  .yield-bar-wrap{flex:1;height:8px;background:var(--navy4);border-radius:4px;overflow:hidden}
  .yield-bar{height:100%;border-radius:4px}
  .yield-val{font-size:12px;font-family:'Space Mono',monospace;min-width:80px;text-align:right}

  /* ROADMAP */
  .phase-item{display:grid;grid-template-columns:64px 1fr auto;gap:16px;align-items:center;background:var(--card);border:1px solid var(--border);border-radius:12px;padding:18px;margin-bottom:12px;transition:border-color .2s}
  .phase-item:hover{border-color:var(--gold3)}
  .phase-num{width:50px;height:50px;border-radius:50%;background:linear-gradient(135deg,#C9A84C33,#C9A84C11);border:2px solid #C9A84C66;display:flex;align-items:center;justify-content:center;font-family:'Space Mono',monospace;font-weight:700;font-size:16px;color:var(--gold)}
  .phase-name{font-size:15px;font-weight:700;margin-bottom:4px}
  .phase-desc{font-size:13px;color:var(--muted)}
  .phase-time{font-size:12px;color:var(--cyan);margin-top:4px}
  .phase-cost{font-size:15px;font-weight:700;font-family:'Space Mono',monospace;color:var(--green);text-align:right}

  /* LOAN CALC */
  input[type=range]{width:100%;accent-color:var(--gold);cursor:pointer}
  .calc-result{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:16px}
  .calc-box{background:var(--navy3);border-radius:8px;padding:12px}
  .calc-box-lbl{font-size:10px;color:var(--muted);margin-bottom:4px}
  .calc-box-val{font-size:18px;font-weight:700;font-family:'Space Mono',monospace}

  /* ALERT BOX */
  .alert{border-radius:10px;padding:16px 20px;font-size:13px;line-height:1.6}
  .alert-gold{background:#C9A84C18;border:1px solid #C9A84C44;color:var(--gold2)}
  .alert-cyan{background:#4FC3F718;border:1px solid #4FC3F744;color:var(--cyan)}
  .alert-green{background:#43E97B18;border:1px solid #43E97B44;color:var(--green)}
</style>
</head>
<body>

<!-- HEADER -->
<div class="header">
  <div class="header-inner">
    <div style="display:flex;align-items:center;gap:12px">
      <div class="logo">TV</div>
      <div>
        <div class="brand-name">TRUST VERGHE</div>
        <div class="brand-sub">Wyoming Statutory Trust · Digital Node Network</div>
      </div>
    </div>
    <div style="display:flex;align-items:center;gap:20px">
      <div style="display:flex;align-items:center;gap:6px">
        <div class="status-dot"></div>
        <span style="font-size:11px;color:var(--muted);font-family:'Space Mono',monospace">ECOSISTEM ACTIV</span>
      </div>
      <div style="font-size:11px;color:var(--muted);font-family:'Space Mono',monospace" id="clock"></div>
    </div>
  </div>
</div>

<!-- TABS -->
<div class="tabs">
  <div class="tabs-inner">
    <button class="tab active" onclick="showTab('nodes')">🌐 Noduri</button>
    <button class="tab" onclick="showTab('overview')">📊 Overview</button>
    <button class="tab" onclick="showTab('networks')">⛓ Rețele</button>
    <button class="tab" onclick="showTab('companies')">🏛 Companii</button>
    <button class="tab" onclick="showTab('financial')">💰 Financiar</button>
    <button class="tab" onclick="showTab('metals')">🥇 Metale</button>
    <button class="tab" onclick="showTab('code')">💻 Cod</button>
    <button class="tab" onclick="showTab('roadmap')">🗺 Roadmap</button>
    <button class="tab" onclick="showTab('governance')">⚖️ Guvernanță</button>
  </div>
</div>

<div class="content">

<!-- ====== NODURI ====== -->
<div id="tab-nodes" class="section active">
  <div style="margin-bottom:32px">
    <div style="font-size:11px;letter-spacing:4px;color:var(--gold);text-transform:uppercase;font-family:'Space Mono',monospace;margin-bottom:8px">Infrastructură Validator</div>
    <h1 style="font-size:36px;font-weight:700;margin-bottom:8px">Node Network — Trust VERGHE</h1>
    <p style="color:var(--muted);font-size:15px">Plan complet de multiplicare noduri validator · 12 rețele · Randament 5%—15% anual per nod</p>
  </div>

  <!-- STATS NODURI -->
  <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:14px;margin-bottom:28px">
    <div class="stat-card">
      <div class="stat-lbl">Noduri Planificate</div>
      <div class="stat-val" style="color:var(--gold)">24</div>
      <div class="stat-lbl">pe 12 rețele</div>
    </div>
    <div class="stat-card">
      <div class="stat-lbl">Noduri Faza 5</div>
      <div class="stat-val" style="color:var(--cyan)">3</div>
      <div class="stat-lbl">start imediat</div>
    </div>
    <div class="stat-card">
      <div class="stat-lbl">Randament Nod</div>
      <div class="stat-val" style="color:var(--green)">12%</div>
      <div class="stat-lbl">mediu anual</div>
    </div>
    <div class="stat-card">
      <div class="stat-lbl">Cost Start Noduri</div>
      <div class="stat-val" style="color:var(--purple)">$5K</div>
      <div class="stat-lbl">minim estimat</div>
    </div>
    <div class="stat-card">
      <div class="stat-lbl">Yield Total Est.</div>
      <div class="stat-val" style="color:var(--orange)">$18K+</div>
      <div class="stat-lbl">anual (24 noduri)</div>
    </div>
  </div>

  <!-- NODE VISUAL -->
  <div class="network-visual">
    <div class="card-title">Hartă Noduri — Trust VERGHE</div>
    <div style="text-align:center;margin-bottom:16px">
      <div style="width:80px;height:80px;border-radius:50%;background:linear-gradient(135deg,var(--gold),var(--gold2));margin:0 auto;display:flex;align-items:center;justify-content:center;font-family:'Space Mono',monospace;font-weight:700;color:var(--navy);font-size:13px;animation:glow 3s infinite">L0<br>TRUST</div>
    </div>
    <div class="node-ring" id="nodeRing"></div>
  </div>

  <!-- NODURI DETALIATE -->
  <div class="card-title" style="margin-top:8px">Plan Multiplicare — 24 Noduri pe 12 Rețele</div>
  <div class="grid2" id="nodeCards"></div>

  <div class="alert alert-gold" style="margin-top:24px">
    <strong>⚡ Strategie de Multiplicare:</strong> Fiecare nod validator generează randament reinvestit automat în noduri noi. La maturitate — 2 noduri per rețea = 24 noduri totale. Yield compus reinvestit 100% în primii 2 ani → creștere exponențială.
  </div>
</div>

<!-- ====== OVERVIEW ====== -->
<div id="tab-overview" class="section">
  <div style="text-align:center;margin-bottom:40px">
    <div style="font-size:11px;letter-spacing:4px;color:var(--gold);text-transform:uppercase;font-family:'Space Mono',monospace;margin-bottom:10px">Wyoming Statutory Trust · Est. 2025</div>
    <h1 style="font-size:44px;font-weight:700;line-height:1.1;margin-bottom:14px">Ecosistem Digital<br><span style="background:linear-gradient(90deg,var(--gold),var(--cyan));-webkit-background-clip:text;-webkit-text-fill-color:transparent">Autonom & Suveran</span></h1>
    <p style="color:var(--muted);font-size:15px;max-width:600px;margin:0 auto">Multi-chain · DeFi · AI-Automatizat · ISO 20022 · Protecție Wyoming</p>
  </div>

  <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:14px;margin-bottom:28px">
    <div class="stat-card"><div class="stat-lbl">Rețele Blockchain</div><div class="stat-val" style="color:var(--cyan)">12</div></div>
    <div class="stat-card"><div class="stat-lbl">Companii C-Corp</div><div class="stat-val" style="color:var(--gold)">9</div></div>
    <div class="stat-card"><div class="stat-lbl">Noduri Planificate</div><div class="stat-val" style="color:var(--green)">24</div></div>
    <div class="stat-card"><div class="stat-lbl">ISO 20022 Tokens</div><div class="stat-val" style="color:var(--purple)">6+</div></div>
    <div class="stat-card"><div class="stat-lbl">Randament Max</div><div class="stat-val" style="color:var(--orange)">25%</div></div>
    <div class="stat-card"><div class="stat-lbl">Start Operațional</div><div class="stat-val" style="color:var(--green)" style="font-size:24px">$11K</div></div>
  </div>

  <div class="row">
    <div class="card">
      <div class="card-title">Fundație Juridică Wyoming</div>
      <div id="legalList"></div>
    </div>
    <div class="card">
      <div class="card-title">Securitate Zero-Trust</div>
      <div id="secList"></div>
    </div>
  </div>

  <div style="background:linear-gradient(135deg,#C9A84C18,#C9A84C08);border:1px solid #C9A84C44;border-radius:14px;padding:28px;margin-top:18px;text-align:center">
    <div style="font-size:11px;color:var(--gold3);letter-spacing:3px;text-transform:uppercase;font-family:'Space Mono',monospace;margin-bottom:10px">Declarația de Intenție</div>
    <p style="font-size:17px;color:var(--gold2);font-style:italic;line-height:1.7;max-width:700px;margin:0 auto">"Trust VERGHE este mai mult decât un vehicul financiar — este infrastructura suveranității digitale a familiei VERGHE pentru generații."</p>
    <p style="font-size:12px;color:var(--muted);margin-top:10px">— Eugen Gheorghe Verghe, Grantor</p>
  </div>
</div>

<!-- ====== REȚELE ====== -->
<div id="tab-networks" class="section">
  <h2 style="font-size:28px;font-weight:700;margin-bottom:6px">Infrastructură Blockchain Multi-Chain</h2>
  <p style="color:var(--muted);margin-bottom:28px">12 rețele integrate · ISO 20022 aliniate · TX routing automat AI · SWIFT / SEPA / Fedwire compatible</p>
  <div class="grid2" id="networkCards"></div>
  <hr class="divider"/>
  <div class="card">
    <div class="card-title">TX Routing Matrix — Timpi & Costuri</div>
    <div style="overflow-x:auto">
      <table id="txTable"></table>
    </div>
  </div>
</div>

<!-- ====== COMPANII ====== -->
<div id="tab-companies" class="section">
  <h2 style="font-size:28px;font-weight:700;margin-bottom:6px">Arhitectura Companiilor C-Corp DLT</h2>
  <p style="color:var(--muted);margin-bottom:24px">9 entități specializate · Toate controlate de Trust VERGHE Wyoming (L0 Suprem)</p>

  <div style="background:linear-gradient(90deg,#C9A84C22,#C9A84C11);border:1px solid #C9A84C44;border-radius:12px;padding:20px;margin-bottom:24px;text-align:center">
    <div style="font-size:11px;color:var(--gold3);letter-spacing:3px;text-transform:uppercase;font-family:'Space Mono',monospace">L0 — SUPREM</div>
    <div style="font-size:22px;font-weight:700;color:var(--gold);margin:8px 0">TRUST VERGHE Wyoming</div>
    <div style="font-size:13px;color:var(--muted)">Grantor: Eugen Gheorghe Verghe · Control absolut · Emergency Kill-Switch</div>
  </div>

  <div class="grid2" id="companyCards"></div>
</div>

<!-- ====== FINANCIAR ====== -->
<div id="tab-financial" class="section">
  <h2 style="font-size:28px;font-weight:700;margin-bottom:6px">Mecanisme Financiare DeFi</h2>
  <p style="color:var(--muted);margin-bottom:28px">Staking · Lending · Yield Compounding · Loan Protocol · ISO 20022</p>
  <div class="row">
    <div class="card">
      <div class="card-title">Randamente Estimate per Mecanism</div>
      <div id="yieldBars"></div>
    </div>
    <div class="card">
      <div class="card-title">Loan Calculator Live</div>
      <div style="margin-bottom:14px">
        <label style="font-size:12px;color:var(--muted);display:block;margin-bottom:6px">Collateral (USD)</label>
        <input type="range" min="10000" max="500000" step="5000" value="50000" id="collSlider" oninput="calcLoan()"/>
        <div style="font-size:22px;font-family:'Space Mono',monospace;color:var(--gold);margin-top:4px" id="collVal">$50,000</div>
      </div>
      <div style="margin-bottom:14px">
        <label style="font-size:12px;color:var(--muted);display:block;margin-bottom:6px">LTV: <span id="ltvVal">70</span>%</label>
        <input type="range" min="50" max="80" value="70" id="ltvSlider" style="accent-color:var(--cyan)" oninput="calcLoan()"/>
      </div>
      <div class="calc-result">
        <div class="calc-box"><div class="calc-box-lbl">Loan USDC</div><div class="calc-box-val" style="color:var(--green)" id="loanAmt">$35,000</div></div>
        <div class="calc-box"><div class="calc-box-lbl">Dobândă/an</div><div class="calc-box-val" style="color:var(--cyan)" id="loanInt">$1,750</div></div>
        <div class="calc-box"><div class="calc-box-lbl">Prag Lichidare</div><div class="calc-box-val" style="color:var(--red)" id="loanLiq">$40,000</div></div>
        <div class="calc-box"><div class="calc-box-lbl">Marjă Sigură</div><div class="calc-box-val" style="color:var(--gold)" id="loanMargin">$5,000</div></div>
      </div>
    </div>
  </div>
  <hr class="divider"/>
  <div class="card">
    <div class="card-title">Platforme Loan Integrate</div>
    <div class="grid3" id="loanPlatforms"></div>
  </div>
</div>

<!-- ====== METALE ====== -->
<div id="tab-metals" class="section">
  <h2 style="font-size:28px;font-weight:700;margin-bottom:6px">Metalicus Layer</h2>
  <p style="color:var(--muted);margin-bottom:28px">Tokenizare metale prețioase · Aur · Argint · Platină · Collateral DeFi</p>
  <div class="grid2" id="metalCards"></div>
  <hr class="divider"/>
  <div class="card">
    <div class="card-title">Flux Tokenizare Metal</div>
    <div style="display:flex;gap:0;overflow-x:auto;padding-bottom:8px" id="metalFlow"></div>
  </div>
</div>

<!-- ====== COD ====== -->
<div id="tab-code" class="section">
  <h2 style="font-size:28px;font-weight:700;margin-bottom:6px">Cod Funcțional</h2>
  <p style="color:var(--muted);margin-bottom:24px">Python · JavaScript · XRPL · Monitor · Loan · Escrow · Node Setup</p>
  <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:20px" id="codeTabs"></div>
  <div id="codeDisplay"></div>
</div>

<!-- ====== ROADMAP ====== -->
<div id="tab-roadmap" class="section">
  <h2 style="font-size:28px;font-weight:700;margin-bottom:6px">Roadmap de Implementare</h2>
  <p style="color:var(--muted);margin-bottom:28px">7 Faze · Start operațional $4K—$11.5K · Ecosistem complet $22K—$86.5K</p>
  <div id="phaseList"></div>
  <div class="row" style="margin-top:20px">
    <div style="background:linear-gradient(135deg,#43E97B22,#43E97B11);border:1px solid #43E97B44;border-radius:12px;padding:20px;text-align:center">
      <div style="font-size:11px;color:var(--green);letter-spacing:2px;text-transform:uppercase;font-family:'Space Mono',monospace;margin-bottom:8px">Faze 1—4 · Start Operațional</div>
      <div style="font-size:34px;font-weight:700;color:var(--green);font-family:'Space Mono',monospace">$4K — $11.5K</div>
    </div>
    <div style="background:linear-gradient(135deg,#C9A84C22,#C9A84C11);border:1px solid #C9A84C44;border-radius:12px;padding:20px;text-align:center">
      <div style="font-size:11px;color:var(--gold);letter-spacing:2px;text-transform:uppercase;font-family:'Space Mono',monospace;margin-bottom:8px">Faze 1—7 · Ecosistem Complet</div>
      <div style="font-size:34px;font-weight:700;color:var(--gold);font-family:'Space Mono',monospace">$22K — $86.5K</div>
    </div>
  </div>
</div>

<!-- ====== GUVERNANȚĂ ====== -->
<div id="tab-governance" class="section">
  <h2 style="font-size:28px;font-weight:700;margin-bottom:6px">Guvernanță Multi-Chain</h2>
  <p style="color:var(--muted);margin-bottom:28px">Trust VERGHE Wyoming — Entitatea Supremă L0 · Control absolut Grantor</p>
  <div id="govTable"></div>
  <hr class="divider"/>
  <div class="row">
    <div class="card">
      <div class="card-title">Principii de Guvernanță</div>
      <div id="govPrinciples"></div>
    </div>
    <div class="card">
      <div class="card-title">Stack Interoperabilitate</div>
      <div id="interopStack"></div>
    </div>
  </div>
</div>

</div><!-- /content -->

<script>
// ===== DATA =====
const NODES = [
  { sym:"XRP", name:"XRP Ledger", color:"#346AA9", status:"planned", stake:"10,000 XRP", yield:"5—8%", cost:"$500", type:"Validator", phase:5 },
  { sym:"HBAR", name:"Hedera Hashgraph", color:"#3EC878", status:"planned", stake:"50,000 HBAR", yield:"6—10%", cost:"$1,000", type:"Consensus Node", phase:5 },
  { sym:"XDC", name:"XDC Network", color:"#2B7FE8", status:"planned", stake:"10M XDC", yield:"8—12%", cost:"$2,000", type:"Masternode", phase:5 },
  { sym:"ALGO", name:"Algorand", color:"#00BFFF", status:"research", stake:"30,000 ALGO", yield:"4—7%", cost:"$1,500", type:"Participation Node", phase:6 },
  { sym:"COREUM", name:"Coreum", color:"#9B59B6", status:"research", stake:"20,000 COREUM", yield:"8—15%", cost:"$2,500", type:"Validator IBC", phase:6 },
  { sym:"XLM", name:"Stellar", color:"#14B6E7", status:"research", stake:"Validator Setup", yield:"Fee-based", cost:"$500", type:"Core Validator", phase:6 },
  { sym:"FLR", name:"Flare Network", color:"#E74C3C", status:"research", stake:"10,000 FLR", yield:"8—12%", cost:"$800", type:"FTSO Provider", phase:6 },
  { sym:"QNT", name:"Quant/Overledger", color:"#E85D04", status:"research", stake:"Enterprise", yield:"Fee-based", cost:"$5,000+", type:"Gateway Node", phase:7 },
  { sym:"DAG", name:"Constellation", color:"#27AE60", status:"research", stake:"250,000 DAG", yield:"5—10%", cost:"$1,200", type:"Validator Node", phase:7 },
  { sym:"ICP", name:"Internet Computer", color:"#FA7B17", status:"research", stake:"20 ICP", yield:"10—15%", cost:"$3,000", type:"Data Center Node", phase:7 },
  { sym:"LINK", name:"Chainlink", color:"#375BD2", status:"research", stake:"Node Operator", yield:"Fee-based", cost:"$1,000", type:"Oracle Node", phase:7 },
  { sym:"SHX", name:"Stronghold", color:"#8E44AD", status:"research", stake:"Custom", yield:"Fee-based", cost:"$500", type:"Payment Node", phase:7 },
];

const NETWORKS = [
  { sym:"XRP", name:"XRP Ledger", iso:"✓ Native", role:"Plăți globale, bridge, escrow", color:"#346AA9" },
  { sym:"XLM", name:"Stellar", iso:"✓ Native", role:"Cross-border, stablecoins, anchors", color:"#14B6E7" },
  { sym:"HBAR", name:"Hedera Hashgraph", iso:"✓ Aliniat", role:"Smart contracts enterprise", color:"#3EC878" },
  { sym:"XDC", name:"XDC Network", iso:"✓ Native", role:"Trade finance B2B", color:"#2B7FE8" },
  { sym:"ALGO", name:"Algorand", iso:"✓ Aliniat", role:"DeFi, ASA tokens, smart contracts", color:"#00BFFF" },
  { sym:"QNT", name:"Quant", iso:"✓ Native", role:"Interoperabilitate multi-ledger", color:"#E85D04" },
  { sym:"COREUM", name:"Coreum", iso:"IBC/Cosmos", role:"DeFi instituțional, smart tokens", color:"#9B59B6" },
  { sym:"FLR", name:"Flare Network", iso:"EVM+Oracle", role:"Data layer, FTSO price feeds", color:"#E74C3C" },
  { sym:"DAG", name:"Constellation", iso:"Hypergraph", role:"IoT, micro-tranzacții", color:"#27AE60" },
  { sym:"ICP", name:"Internet Computer", iso:"Web3 Native", role:"Canistere smart, hosting", color:"#FA7B17" },
  { sym:"LINK", name:"Chainlink", iso:"Oracle Standard", role:"Price feeds, CCIP cross-chain", color:"#375BD2" },
  { sym:"SHX", name:"Stronghold", iso:"XRPL Native", role:"USD/Metal bridge", color:"#8E44AD" },
];

const COMPANIES = [
  { name:"VERGHE Digital Holdings", domain:"Infrastructură", key:"Hub ecosistem, identitate digitală", level:"L1" },
  { name:"VERGHE Banking & Finance", domain:"Finanțe DeFi", key:"Escrow, staking, yield, loan", level:"L2" },
  { name:"VERGHE Real Estate", domain:"Imobiliare", key:"Tokenizare proprietăți, fracțional", level:"L2" },
  { name:"VERGHE AI & Blockchain", domain:"Tehnologie", key:"Noduri, automatizare AI", level:"L2" },
  { name:"VERGHE Legal & Sovereignty", domain:"Juridic", key:"Protecție structură, conformitate", level:"L2" },
  { name:"VERGHE Heritage & Legacy", domain:"Moștenire", key:"Arhivă digitală, registru", level:"L2" },
  { name:"VERGHE Energy & Resources", domain:"Energie", key:"Infrastructură energetică", level:"L2" },
  { name:"VERGHE Commerce & Trade", domain:"Comerț", key:"Plăți globale, smart contracts", level:"L2" },
  { name:"VERGHE Security & Intelligence", domain:"Securitate", key:"Cybersec, zero-trust, AI", level:"L2" },
];

const YIELDS = [
  { name:"Staking", min:4, max:12, color:"#4FC3F7" },
  { name:"Liquidity", min:5, max:25, color:"#43E97B" },
  { name:"Lending", min:3, max:8, color:"#C9A84C" },
  { name:"Node Val.", min:5, max:15, color:"#A78BFA" },
  { name:"Escrow", min:0.1, max:1, color:"#FB923C" },
  { name:"Compound", min:8, max:30, color:"#FF6B6B" },
];

const ROADMAP = [
  { p:"1", name:"Fundație", desc:"Wyoming Trust, EIN, conturi bancare, Registered Agent", dur:"2—4 săpt.", cost:"$1K—$3K" },
  { p:"2", name:"Securitate", desc:"Hardware wallets Ledger/Trezor, multi-sig 3-of-5, HSM, cold storage 80%+", dur:"1—2 săpt.", cost:"$500—$1.5K" },
  { p:"3", name:"DeFi Inițial", desc:"Activare staking XRP/HBAR, liquidity providing, lending Aave/Compound", dur:"2—4 săpt.", cost:"$500—$2K" },
  { p:"4", name:"Tokenizare", desc:"IPFS setup, tokenizare prime active, metale PAXG/xAU, documente juridice", dur:"4—8 săpt.", cost:"$2K—$5K" },
  { p:"5", name:"Noduri Faza 1", desc:"Activare noduri validator XRP + HBAR + XDC — primele 3 noduri", dur:"4—8 săpt.", cost:"$5K—$15K" },
  { p:"6", name:"Noduri Faza 2", desc:"Extindere noduri ALGO + COREUM + XLM + FLR — 4 noduri noi", dur:"4—8 săpt.", cost:"$3K—$8K" },
  { p:"7-A", name:"C-Corp Setup", desc:"Înființare primele 2—3 companii DLT sub trust", dur:"8—12 săpt.", cost:"$3K—$10K" },
  { p:"7-B", name:"AI Automatizare", desc:"Automatizare completă portfolio, smart contract logic, monitor 24/7", dur:"12—24 săpt.", cost:"$10K—$50K" },
  { p:"7-C", name:"Noduri Faza 3", desc:"Noduri QNT + DAG + ICP + LINK + SHX — ecosistem complet 12 noduri", dur:"16—32 săpt.", cost:"$8K—$20K" },
];

const METALS = [
  { token:"PAXG", metal:"Aur (1 oz troy)", network:"Ethereum / XRPL", backing:"1:1 aur fizic NY", use:"Collateral, store of value" },
  { token:"XAUt", metal:"Aur (1 oz troy)", network:"Ethereum / Tron", backing:"1:1 aur fizic", use:"Lichiditate, trading" },
  { token:"xAU", metal:"Aur fracțional", network:"Algorand", backing:"Aur fizic Australia", use:"Micro-investiții aur" },
  { token:"xAG", metal:"Argint", network:"Multi-chain", backing:"Argint fizic", use:"Diversificare metal" },
  { token:"CACHE", metal:"Aur fracțional", network:"Multi-chain", backing:"Aur fizic Zurich", use:"Premium custody" },
  { token:"SHX Bridge", metal:"USD/Metal", network:"XRPL Native", backing:"Stronghold bridge", use:"Conversie fiat-metal" },
];

const CODES = {
  loan: {
    title: "Loan Calculator",
    lang: "Python",
    code: `# loan_protocol.py — Trust VERGHE
# Calcul automat loan pe collateral crypto/metal

def calculate_loan(
    collateral_usd,
    ltv=0.70,
    interest_rate=0.05,
    liquidation_threshold=0.80
):
    loan_amount = collateral_usd * ltv
    annual_interest = loan_amount * interest_rate
    monthly_interest = annual_interest / 12
    liquidation_price = collateral_usd * liquidation_threshold
    safe_margin = liquidation_price - loan_amount
    
    return {
        "collateral_usd": collateral_usd,
        "loan_amount_usdc": round(loan_amount, 2),
        "annual_interest": round(annual_interest, 2),
        "monthly_interest": round(monthly_interest, 2),
        "liquidation_threshold": round(liquidation_price, 2),
        "safe_margin": round(safe_margin, 2),
        "over_collateral_pct": round((1/ltv)*100, 1)
    }

# Exemple Trust VERGHE
for collateral in [10000, 50000, 100000, 500000]:
    r = calculate_loan(collateral)
    print(f"--- Collateral: \${r['collateral_usd']:,} ---")
    print(f"Loan disponibil:   \${r['loan_amount_usdc']:,.2f} USDC")
    print(f"Dobândă anuală:    \${r['annual_interest']:,.2f}")
    print(f"Dobândă lunară:    \${r['monthly_interest']:,.2f}")
    print(f"Prag lichidare:    \${r['liquidation_threshold']:,.2f}")
    print(f"Marjă sigură:      \${r['safe_margin']:,.2f}")
    print(f"Over-collateral:   {r['over_collateral_pct']}%\\n")`
  },
  monitor: {
    title: "Portfolio Monitor",
    lang: "Python",
    code: `# trust_verghe_monitor.py
# Monitor portofoliu multi-chain — Trust VERGHE
import asyncio, aiohttp, json
from datetime import datetime

WALLETS = {
    "XRP":    "rYOURXRPADDRESS",
    "HBAR":   "0.0.YOURHEDERAACCOUNT",
    "ALGO":   "YOURALGOADDRESS",
    "XDC":    "xdcYOURXDCADDRESS",
    "COREUM": "core1YOURCOREUMADDRESS",
}

CHAINLINK_FEEDS = {
    "XRP/USD":  "0xCed2672173...aggregator",
    "HBAR/USD": "0x12D7084...aggregator",
    "XAU/USD":  "0x214eD9Da...aggregator",
    "XAG/USD":  "0x379589...aggregator",
}

async def get_xrp_balance(address):
    url = "https://xrplcluster.com/"
    payload = {
        "method": "account_info",
        "params": [{"account": address,
                    "ledger_index": "current"}]
    }
    async with aiohttp.ClientSession() as s:
        r = await s.post(url, json=payload)
        data = await r.json()
        drops = int(
            data["result"]["account_data"]["Balance"]
        )
        return drops / 1_000_000

async def get_hbar_balance(account_id):
    url = (
        "https://mainnet-public.mirrornode"
        f".hedera.com/api/v1/accounts/{account_id}"
    )
    async with aiohttp.ClientSession() as s:
        r = await s.get(url)
        data = await r.json()
        return int(data["balance"]["balance"]) \
               / 100_000_000

async def monitor_trust():
    print(f"[{datetime.now().strftime('%Y-%m-%d %H:%M:%S')}]")
    print("TRUST VERGHE — Portfolio Monitor")
    print("=" * 55)
    xrp_bal = await get_xrp_balance(WALLETS['XRP'])
    hbar_bal = await get_hbar_balance(WALLETS['HBAR'])
    print(f"XRP  Balance: {xrp_bal:>14.4f} XRP")
    print(f"HBAR Balance: {hbar_bal:>14.4f} HBAR")
    print("=" * 55)

if __name__ == '__main__':
    asyncio.run(monitor_trust())`
  },
  escrow: {
    title: "XRPL Escrow",
    lang: "JavaScript",
    code: `// xrpl_escrow.js — Trust VERGHE Escrow Autonom
const xrpl = require('xrpl');

async function createEscrow(
    sender,
    destination,
    amount_xrp,
    finish_after_days,
    cancel_after_days = null
) {
    const client = new xrpl.Client(
        'wss://xrplcluster.com'
    );
    await client.connect();

    const now = Math.floor(Date.now() / 1000);
    const finish_time = now + (finish_after_days * 86400);

    const escrow_tx = {
        TransactionType: 'EscrowCreate',
        Account: sender,
        Amount: xrpl.xrpToDrops(
            amount_xrp.toString()
        ),
        Destination: destination,
        FinishAfter: xrpl.isoTimeToRippleTime(
            new Date(finish_time * 1000).toISOString()
        ),
    };

    // Adaugă CancelAfter dacă e specificat
    if (cancel_after_days) {
        const cancel = now + (cancel_after_days * 86400);
        escrow_tx.CancelAfter = 
            xrpl.isoTimeToRippleTime(
                new Date(cancel * 1000).toISOString()
            );
    }

    console.log('Trust VERGHE — Escrow TX:');
    console.log(JSON.stringify(escrow_tx, null, 2));
    await client.disconnect();
    return escrow_tx;
}

// Escrow 1000 XRP, eliberare după 30 zile
createEscrow('rSENDER...', 'rDEST...', 1000, 30, 90);`
  },
  node: {
    title: "Node Setup XRP",
    lang: "Python",
    code: `# node_setup_xrp.py — Trust VERGHE Validator
# Setup și monitorizare nod validator XRP Ledger

import subprocess, json, time, requests

NODE_CONFIG = {
    "network": "mainnet",
    "validation_public_key": "YOUR_VALIDATOR_KEY",
    "validator_list_sites": [
        "https://vl.ripple.com",
        "https://vl.xrplf.org"
    ],
    "peer_port": 51235,
    "rpc_port": 5005,
    "ws_port": 6006,
    "db_path": "/var/lib/rippled/db",
    "trust_verghe_node_id": "VERGHE-XRP-NODE-01"
}

def check_node_status():
    """Verifică statusul nodului validator"""
    try:
        response = requests.post(
            f"http://localhost:{NODE_CONFIG['rpc_port']}",
            json={
                "method": "server_info",
                "params": [{}]
            },
            timeout=5
        )
        data = response.json()
        info = data['result']['info']
        return {
            "node_id": NODE_CONFIG['trust_verghe_node_id'],
            "state": info.get('server_state'),
            "uptime": info.get('uptime'),
            "ledger": info.get('validated_ledger', {}),
            "peers": info.get('peers', 0),
            "validated": info.get('validation_quorum', 0)
        }
    except Exception as e:
        return {"error": str(e)}

def monitor_node_loop(interval=60):
    """Monitorizare continuă — Trust VERGHE"""
    print(f"[TRUST VERGHE] Node Monitor Active")
    print(f"Node: {NODE_CONFIG['trust_verghe_node_id']}")
    while True:
        status = check_node_status()
        print(f"[{time.strftime('%H:%M:%S')}] "
              f"State: {status.get('state')} | "
              f"Peers: {status.get('peers')} | "
              f"Ledger: {status.get('ledger',{}).get('seq','N/A')}")
        time.sleep(interval)

if __name__ == '__main__':
    monitor_node_loop()`
  },
  routing: {
    title: "TX Router AI",
    lang: "Python",
    code: `# tx_router.py — Trust VERGHE Multi-Chain Router
# Routing automat tranzacții pe rețeaua optimă

TX_MATRIX = {
    "payment_global": {
        "network": "XRP Ledger",
        "protocol": "Direct XRPL",
        "confirm_sec": 4,
        "cost_usd": 0.0001,
        "iso20022": True
    },
    "trade_finance": {
        "network": "XDC Network",
        "protocol": "XDC Bridge",
        "confirm_sec": 2,
        "cost_usd": 0.001,
        "iso20022": True
    },
    "smart_contract": {
        "network": "Hedera HBAR",
        "protocol": "Hedera EVM",
        "confirm_sec": 4,
        "cost_usd": 0.001,
        "iso20022": True
    },
    "cross_chain": {
        "network": "Quant QNT",
        "protocol": "Overledger API",
        "confirm_sec": 45,
        "cost_usd": 0.05,
        "iso20022": True
    },
    "defi_protocol": {
        "network": "Coreum IBC",
        "protocol": "IBC Relayer",
        "confirm_sec": 10,
        "cost_usd": 0.002,
        "iso20022": False
    },
    "metal_tx": {
        "network": "XRPL/Ethereum",
        "protocol": "SHX/PAXG Bridge",
        "confirm_sec": 10,
        "cost_usd": 0.5,
        "iso20022": True
    },
    "micro_iot": {
        "network": "Constellation DAG",
        "protocol": "Hypergraph",
        "confirm_sec": 0.5,
        "cost_usd": 0.0,
        "iso20022": False
    },
}

def route_transaction(tx_type, amount_usd, priority="speed"):
    """Rutează tranzacția pe rețeaua optimă"""
    route = TX_MATRIX.get(tx_type)
    if not route:
        return {"error": f"Tip TX necunoscut: {tx_type}"}
    
    fee_pct = (route['cost_usd'] / amount_usd * 100) \
              if amount_usd > 0 else 0
    return {
        **route,
        "tx_type": tx_type,
        "amount_usd": amount_usd,
        "fee_percent": round(fee_pct, 6),
        "trust_verghe_routing": "AUTO-AI"
    }

# Exemplu routing Trust VERGHE
for tx in ["payment_global","trade_finance","metal_tx"]:
    r = route_transaction(tx, 10000)
    print(f"TX: {r['tx_type']}")
    print(f"  -> {r['network']} / {r['protocol']}")
    print(f"  -> Confirmare: {r['confirm_sec']}s")
    print(f"  -> Cost: \${r['cost_usd']} ({r['fee_percent']}%)\\n")`
  }
};

const GOV_LEVELS = [
  { level:"L0 — SUPREM", entity:"Trust VERGHE Wyoming", role:"Proprietar absolut al tuturor activelor", control:"Grantor direct" },
  { level:"L1 — HUB", entity:"VERGHE Digital Holdings", role:"Orchestrare companii și infrastructură", control:"Trust L0" },
  { level:"L2 — FINANCE", entity:"VERGHE Banking & Finance", role:"Loan, escrow, yield, staking", control:"Trust L0" },
  { level:"L2 — TECH", entity:"VERGHE AI & Blockchain", role:"Noduri, automatizare, smart contracts", control:"Trust L0" },
  { level:"L2 — LEGAL", entity:"VERGHE Legal & Sovereignty", role:"Protecție juridică, conformitate", control:"Trust L0" },
  { level:"L2 — REAL", entity:"VERGHE Real Estate", role:"Tokenizare imobile, ownership", control:"Trust L0" },
  { level:"L3 — TX", entity:"TX Layer / ISO 20022", role:"Instrument financiar — nu entitate", control:"Trust L0" },
  { level:"L3 — METAL", entity:"Metalicus Layer", role:"Instrument tokenizare — nu entitate", control:"Trust L0" },
  { level:"L3 — TRADE", entity:"VERGHE Commerce & Trade", role:"Plăți globale, smart contracts", control:"Trust L0" },
];

// ===== RENDER FUNCTIONS =====

function renderNodes() {
  // Ring
  const ring = document.getElementById('nodeRing');
  ring.innerHTML = NODES.map(n => `
    <div class="node-pill" style="border-color:${n.color};background:${n.color}18;color:${n.color}">
      <span style="width:7px;height:7px;border-radius:50%;background:${n.status==='planned'?'#43E97B':'#8899BB'};display:inline-block;${n.status==='planned'?'animation:pulse 2s infinite':''}"></span>
      ${n.sym}
    </div>
  `).join('');

  // Cards
  const cards = document.getElementById('nodeCards');
  cards.innerHTML = NODES.map(n => `
    <div class="node-card" style="border-color:${n.color}44" onmouseover="this.style.borderColor='${n.color}'" onmouseout="this.style.borderColor='${n.color}44'">
      <div style="position:absolute;top:0;left:0;right:0;height:3px;background:${n.color}"></div>
      <div class="node-status">
        <span class="node-dot ${n.status}"></span>
        <span style="color:${n.status==='planned'?'#43E97B':'#8899BB'}">${n.status==='planned'?'PLANIFICAT FAZA '+n.phase:'RESEARCH FAZA '+n.phase}</span>
      </div>
      <div class="node-sym" style="color:${n.color}">${n.sym}</div>
      <div class="node-name">${n.name}</div>
      <div class="node-detail">Tip: ${n.type}</div>
      <div class="node-detail">Stake: ${n.stake}</div>
      <div class="node-detail">Cost setup: <strong style="color:var(--gold)">${n.cost}</strong></div>
      <div class="node-detail">Randament: <strong style="color:var(--green)">${n.yield}/an</strong></div>
    </div>
  `).join('');
}

function renderOverview() {
  const legal = [
    "Wyoming Statutory Trust — recunoscut legal",
    "0% impozit pe profit la nivel de stat",
    "Protecție maximă active — separație creditori",
    "Confidențialitate totală beneficiari",
    "DLT Compatible — Digital Asset Trust Act",
    "Succesiune digitală definită în Trust Deed"
  ];
  document.getElementById('legalList').innerHTML = legal.map(i =>
    `<div style="display:flex;gap:10px;margin-bottom:8px;align-items:flex-start"><span style="color:var(--green)">✓</span><span style="font-size:13px">${i}</span></div>`
  ).join('');

  const sec = [
    "Ed25519 — standard criptografic militar",
    "Hardware Security Modules (HSM)",
    "Multi-sig 3-of-5 tranzacții mari",
    "Cold storage 80%+ active principale",
    "Time-lock 24—72h tranzacții importante",
    "Emergency kill-switch exclusiv Grantor"
  ];
  document.getElementById('secList').innerHTML = sec.map(i =>
    `<div style="display:flex;gap:10px;margin-bottom:8px;align-items:flex-start"><span style="color:var(--cyan)">🔒</span><span style="font-size:13px">${i}</span></div>`
  ).join('');
}

function renderNetworks() {
  document.getElementById('networkCards').innerHTML = NETWORKS.map(n => `
    <div class="card" style="border-color:${n.color}33;cursor:default;transition:all .2s"
      onmouseover="this.style.borderColor='${n.color}';this.style.transform='translateY(-2px)'"
      onmouseout="this.style.borderColor='${n.color}33';this.style.transform='translateY(0)'">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
        <span style="font-family:'Space Mono',monospace;font-weight:700;font-size:20px;color:${n.color}">${n.sym}</span>
        <span style="font-size:10px;padding:2px 8px;border-radius:20px;background:${n.iso.includes('✓')?'#43E97B22':'#C9A84C22'};color:${n.iso.includes('✓')?'#43E97B':'#C9A84C'};border:1px solid ${n.iso.includes('✓')?'#43E97B44':'#C9A84C44'}">${n.iso}</span>
      </div>
      <div style="font-size:14px;font-weight:600;margin-bottom:4px">${n.name}</div>
      <div style="font-size:12px;color:var(--muted)">${n.role}</div>
    </div>
  `).join('');

  const txRows = [
    ["Plată globală rapidă","XRP Ledger","3—5 sec","$0.0001"],
    ["Trade finance B2B","XDC Network","2 sec","$0.001"],
    ["Smart contract exec","Hedera HBAR","3—5 sec","$0.001"],
    ["Cross-chain asset","Quant QNT","30—60 sec","$0.01—0.1"],
    ["DeFi protocol call","Coreum IBC","6—15 sec","$0.002"],
    ["Metal TX (aur/argint)","XRPL/ETH","3—15 sec","$0.01—1"],
    ["Micro-TX/IoT data","Constellation DAG","<1 sec","~$0"],
  ];
  const tbl = document.getElementById('txTable');
  tbl.innerHTML = `<thead><tr>${["Tip Tranzacție","Rețea","Timp","Cost"].map(h=>`<th>${h}</th>`).join('')}</tr></thead><tbody>
    ${txRows.map(r=>`<tr>${r.map((c,i)=>`<td style="color:${i===3?'var(--green)':'var(--white)'}">${c}</td>`).join('')}</tr>`).join('')}
  </tbody>`;
}

function renderCompanies() {
  document.getElementById('companyCards').innerHTML = COMPANIES.map(c => `
    <div class="card">
      <div style="display:flex;justify-content:space-between;margin-bottom:10px">
        <span style="font-size:10px;padding:2px 8px;border-radius:20px;background:#4FC3F722;color:var(--cyan);border:1px solid #4FC3F744;font-family:'Space Mono',monospace">${c.level}</span>
        <span style="font-size:11px;color:var(--muted)">${c.domain}</span>
      </div>
      <div style="font-size:14px;font-weight:700;margin-bottom:6px">${c.name}</div>
      <div style="font-size:12px;color:var(--muted)">${c.key}</div>
    </div>
  `).join('');
}

function renderFinancial() {
  document.getElementById('yieldBars').innerHTML = YIELDS.map(y => `
    <div class="yield-row">
      <span class="yield-name">${y.name}</span>
      <div class="yield-bar-wrap"><div class="yield-bar" style="width:${Math.min(y.max*3,100)}%;background:linear-gradient(90deg,${y.color}88,${y.color})"></div></div>
      <span class="yield-val" style="color:${y.color}">${y.min}%—${y.max}%</span>
    </div>
  `).join('');

  document.getElementById('loanPlatforms').innerHTML = [
    {name:"Aave v3",ltv:"80%",type:"DeFi"},{name:"MakerDAO",ltv:"74%",type:"CDP"},
    {name:"Compound v3",ltv:"82%",type:"DeFi"},{name:"Nexo",ltv:"90%",type:"CeFi"},
    {name:"XRPL AMM",ltv:"Var.",type:"Native"},{name:"Ondo Finance",ltv:"N/A",type:"RWA"},
  ].map(p=>`
    <div class="card" style="padding:14px">
      <div style="font-size:14px;font-weight:600">${p.name}</div>
      <div style="display:flex;justify-content:space-between;margin-top:6px">
        <span style="font-size:11px;color:var(--muted)">${p.type}</span>
        <span style="font-size:13px;font-family:'Space Mono',monospace;color:var(--green)">LTV ${p.ltv}</span>
      </div>
    </div>
  `).join('');
}

function calcLoan() {
  const coll = +document.getElementById('collSlider').value;
  const ltv = +document.getElementById('ltvSlider').value;
  document.getElementById('collVal').textContent = '$'+coll.toLocaleString();
  document.getElementById('ltvVal').textContent = ltv;
  const loan = Math.round(coll*ltv/100);
  const interest = Math.round(loan*0.05);
  const liq = Math.round(coll*0.80);
  const margin = liq - loan;
  document.getElementById('loanAmt').textContent = '$'+loan.toLocaleString();
  document.getElementById('loanInt').textContent = '$'+interest.toLocaleString();
  document.getElementById('loanLiq').textContent = '$'+liq.toLocaleString();
  document.getElementById('loanMargin').textContent = '$'+margin.toLocaleString();
}

function renderMetals() {
  document.getElementById('metalCards').innerHTML = METALS.map(m => `
    <div class="card" style="border-color:#C9A84C33">
      <div style="font-family:'Space Mono',monospace;font-weight:700;font-size:22px;color:var(--gold);margin-bottom:8px">${m.token}</div>
      <div style="font-size:14px;font-weight:600;margin-bottom:4px">${m.metal}</div>
      <div style="font-size:12px;color:var(--muted);margin-bottom:4px">${m.network}</div>
      <div style="font-size:11px;padding:4px 10px;border-radius:20px;background:#C9A84C22;color:#E8C878;display:inline-block;margin-bottom:4px">${m.backing}</div>
      <div style="font-size:12px;color:var(--cyan)">${m.use}</div>
    </div>
  `).join('');

  const steps = ["Achiziție Metal","Transfer în Trust Wallet","Înregistrare IPFS Hash","Collateral Loan","Yield → Noduri"];
  document.getElementById('metalFlow').innerHTML = steps.map((s,i) => `
    <div style="display:flex;align-items:center;flex-shrink:0">
      <div style="background:var(--navy3);border:1px solid #C9A84C44;border-radius:8px;padding:12px 16px;text-align:center;min-width:130px">
        <div style="font-size:18px;color:var(--gold);font-family:'Space Mono',monospace;font-weight:700;margin-bottom:4px">${i+1}</div>
        <div style="font-size:11px;color:var(--white)">${s}</div>
      </div>
      ${i<steps.length-1?'<div style="color:var(--gold);font-size:18px;padding:0 6px">→</div>':''}
    </div>
  `).join('');
}

function renderCode() {
  const keys = Object.keys(CODES);
  document.getElementById('codeTabs').innerHTML = keys.map(k => `
    <button class="btn btn-outline${k===activeCodeTab?' active':''}" onclick="switchCode('${k}')">${CODES[k].title}</button>
  `).join('');
  const c = CODES[activeCodeTab];
  document.getElementById('codeDisplay').innerHTML = `
    <div style="background:var(--card);border:1px solid var(--border);border-radius:12px;overflow:hidden">
      <div style="background:var(--navy4);padding:10px 20px;display:flex;justify-content:space-between">
        <span style="font-size:12px;color:var(--gold);font-family:'Space Mono',monospace">${c.title}</span>
        <span style="font-size:11px;color:var(--muted)">${c.lang} · Trust VERGHE</span>
      </div>
      <pre style="margin:0">${c.code.replace(/</g,'&lt;').replace(/>/g,'&gt;')}</pre>
    </div>
  `;
}

let activeCodeTab = 'loan';
function switchCode(k) {
  activeCodeTab = k;
  renderCode();
}

function renderRoadmap() {
  document.getElementById('phaseList').innerHTML = ROADMAP.map(r => `
    <div class="phase-item">
      <div class="phase-num">F${r.p}</div>
      <div>
        <div class="phase-name">${r.name}</div>
        <div class="phase-desc">${r.desc}</div>
        <div class="phase-time">⏱ ${r.dur}</div>
      </div>
      <div><div class="phase-cost">${r.cost}</div><div style="font-size:11px;color:var(--muted);margin-top:2px">estimat</div></div>
    </div>
  `).join('');
}

function renderGovernance() {
  document.getElementById('govTable').innerHTML = `
    <div style="overflow-x:auto">
      <table>
        <thead><tr>${["Nivel","Entitate","Rol","Control"].map(h=>`<th>${h}</th>`).join('')}</tr></thead>
        <tbody>${GOV_LEVELS.map(g=>`<tr><td style="font-family:'Space Mono',monospace;font-size:11px;color:var(--gold)">${g.level}</td><td style="font-weight:600">${g.entity}</td><td style="color:var(--muted)">${g.role}</td><td style="color:var(--cyan)">${g.control}</td></tr>`).join('')}</tbody>
      </table>
    </div>
  `;

  document.getElementById('govPrinciples').innerHTML = [
    "Un singur Grantor — Eugen Gheorghe Verghe — decide modificările structurale",
    "Trustee execută deciziile — poate fi persoană fizică sau corporativă",
    "Smart contracts implementează automat regulile de guvernanță",
    "Audit complet on-chain — toate deciziile înregistrate permanent",
    "Succesiune digitală definită — active trec la beneficiari conform Trust Deed",
    "Emergency kill-switch exclusiv Grantor — multi-sig 3-of-5",
  ].map(p=>`<div style="display:flex;gap:10px;margin-bottom:10px"><span style="color:var(--gold)">▶</span><span style="font-size:13px">${p}</span></div>`).join('');

  document.getElementById('interopStack').innerHTML = [
    ["Quant Overledger","Conectează orice ledger"],
    ["IBC Protocol","Cosmos / Coreum native"],
    ["Chainlink CCIP","Cross-chain standard"],
    ["Flare FTSO","Oracle descentralizat"],
    ["LayerZero","Omnichain messaging"],
    ["Axelar","EVM + non-EVM bridge"],
  ].map(([k,v])=>`<div style="display:flex;gap:12px;margin-bottom:8px"><span style="font-size:11px;color:var(--purple);font-family:'Space Mono',monospace;min-width:130px">${k}</span><span style="font-size:12px;color:var(--muted)">${v}</span></div>`).join('');
}

// ===== TAB NAVIGATION =====
function showTab(name) {
  document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
  document.getElementById('tab-'+name).classList.add('active');
  event.currentTarget.classList.add('active');
}

// ===== CLOCK =====
function updateClock() {
  document.getElementById('clock').textContent = new Date().toLocaleTimeString('ro-RO');
}
setInterval(updateClock, 1000);
updateClock();

// ===== INIT =====
renderNodes();
renderOverview();
renderNetworks();
renderCompanies();
renderFinancial();
renderMetals();
renderCode();
renderRoadmap();
renderGovernance();
</script>
</body>
</html>
  // ... cele existente (XRP, Stellar, Polygon, Flare)
  {
    "name": "XPR Network",
    "role": "Zero-fee stable operations & micro-payments backup (XMD stablecoin gas-free lending/swaps)"
  }
],
"subtrusts": [
  // ... celelalte
  {
    "name": "Subtrust.FINANCE",
    "purpose": "Note promisorii, compensații, registre contabile, micro-payments zilnice",
    "ledger": ["XRP Ledger", "Stellar XLM", "XPR Network (XMD zero-fee)"]
  }
  // ...
] 👋 Hi, I’m @eugenvx
- 👀 I’m interested in ...
- 🌱 I’m currently learning ...
- 💞️ I’m looking to collaborate on ...
- 📫 How to reach me ...

<!---
eugenvx/eugenvx is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
═══════════════════════════════════════════════════════════════════════
✦ Tu și eu la el, La ea ne-i ze. Fi tu, fi eu, O da, o nu. Ne-i ve, ne-i ră, Tu ia, eu da. 
☉ La ze, la ve, O fi, o nu, Eu și tu ne du, Ne-i ze, ne-i ve. 
∞ Ze și tu, eu și el, O da, o nu, Ne-i ve, ne-i ră, Fi tu, ia eu, da tu. 
✦ La ze, la ea, la el, Ne-i ve, ne-i ră, Tu fi, eu fi, O da, o nu, ne-i ze. 
☉ Eu ia, tu da, La el, la ea, Ne-i ve, ne-i ră, O fi tu, o fi eu. 
∞ Ze și ve, ră și tu, Ia și da, o nu și da, Eu și tu, tu și eu, La ea, la el, ne-i ve. 
✦ Fi tu, fi eu, fi ze, O da, o nu, o ve, Ne-i ră, ne-i ze, La ea și la el, ne-i ve. 
☉ Tu și eu, eu și tu, O fi, o nu, o da, La ze, la ve, la ră, Ne-i tu, ne-i eu, ne-i ze. 
∞ La ea, la el, tu ia, Eu da, tu fi, eu fi, Ne-i ve, ne-i ră, Ze și tu, eu și el. 
✦ O da, o nu, fi ze, Tu ia, eu da, Ne-i ve, ne-i ră, La ea, la el, o fi tu. 
☉ Fi eu, fi tu, o nu, La ze, la ve, ne-i ve, Eu ia, tu da, O fi ră, tu fi ve. 
∞ Ne-i ze, ne-i ve, La ea și la el, Tu și eu, eu și tu, O da, o nu, fi tu, fi eu. 
✦ Ze și ve, ră și tu, La ea, la el, o fi, Ne-i tu, ne-i eu, ne-i ze, Tu ia, eu da, o nu. 
☉ O da, o nu, o ve, Fi tu, fi eu, fi ze, La ze, la ve, la ră, Ne-i ve, ne-i ră, ne-i tu.
═══════════════════════════════════════════════════════════════════════