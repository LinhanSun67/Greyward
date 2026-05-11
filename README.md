[greyward-pitch.html](https://github.com/user-attachments/files/27587516/greyward-pitch.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Greyward · Pitch</title>
<style>
  :root {
    --onyx:   #2C2C2A;
    --iron:   #4A4845;
    --slate:  #888780;
    --ash:    #B4B2A9;
    --fog:    #F1EFE8;
    --signal: #1A3A5C;
    --sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    --serif: Georgia, 'Times New Roman', serif;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html, body {
    width: 100%; height: 100%;
    overflow: hidden;
    background: var(--onyx);
    font-family: var(--sans);
    -webkit-font-smoothing: antialiased;
  }

  #deck {
    width: 100%; height: 100dvh;
    position: relative;
    overflow: hidden;
  }

  /* ── SLIDES ── */
  .slide {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100dvh;
    display: flex;
    flex-direction: column;
    transform: translateX(100%);
    transition: transform 0.45s cubic-bezier(0.4, 0, 0.2, 1);
    will-change: transform;
    overflow: hidden; /* clips horizontal only; vertical handled per .slide-content */
  }
  .slide.active { transform: translateX(0); }

  .slide-dark  { background: var(--onyx); color: var(--fog); }
  .slide-light { background: var(--fog);  color: var(--onyx); }

  /* ── TOP RULE ── */
  .slide-top-rule {
    width: 100%;
    height: 1px;
    background: var(--iron);
    flex-shrink: 0;
  }
  .slide-light .slide-top-rule { background: var(--onyx); }

  /* ── LOGO LOCKUP ── */
  .logo-lockup {
    display: flex;
    align-items: flex-start;
    gap: 14px;
    padding: 16px 24px 8px;
    flex-shrink: 0;
  }

  .logo-bar {
    width: 4px;
    min-height: 38px;
    background: var(--fog);
    flex-shrink: 0;
    margin-top: 1px;
  }
  .slide-light .logo-bar { background: var(--onyx); }

  .logo-text { display: flex; flex-direction: column; gap: 4px; }

  .logo-wordmark {
    font-family: var(--serif);
    font-size: clamp(14px, 4vw, 18px);
    font-weight: 400;
    letter-spacing: 8px;
    color: var(--fog);
    line-height: 1;
  }
  .slide-light .logo-wordmark { color: var(--onyx); }

  .logo-sub {
    font-family: var(--sans);
    font-size: 9px;
    font-weight: 400;
    letter-spacing: 0.26em;
    color: var(--slate);
    text-transform: uppercase;
  }

  /* ── SLIDE CONTENT ── */
  .slide-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 0 24px 72px;
    overflow-y: auto;
    overflow-x: hidden;
    -webkit-overflow-scrolling: touch;
  }

  /* Slide 3 specifically: top-align so flow diagram isn't clipped on small screens */
  [data-slide="3"] .slide-content {
    justify-content: flex-start;
    padding-top: 10px;
  }

  /* ── SECTION LABEL ── */
  .section-label {
    font-family: var(--sans);
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 0.18em;
    color: var(--slate);
    text-transform: uppercase;
    margin-bottom: 14px;
  }
  .slide-dark .section-label { color: var(--ash); }

  /* ── HEADINGS ── */
  h1.slide-title {
    font-family: var(--serif);
    font-size: clamp(30px, 8vw, 46px);
    font-weight: 400;
    line-height: 1.1;
    color: var(--fog);
    margin-bottom: 16px;
  }

  h2.slide-title {
    font-family: var(--serif);
    font-size: clamp(22px, 5.5vw, 36px);
    font-weight: 400;
    line-height: 1.15;
    margin-bottom: 16px;
  }
  .slide-light h2.slide-title { color: var(--onyx); }
  .slide-dark  h2.slide-title { color: var(--fog); }

  /* ── BODY TEXT ── */
  .slide-body {
    font-family: var(--sans);
    font-size: 16px;
    font-weight: 400;
    line-height: 1.65;
    color: var(--slate);
    margin-bottom: 16px;
  }
  .slide-dark  .slide-body { color: var(--ash); }
  .slide-light .slide-body { color: var(--iron); }

  /* ── HORIZONTAL RULE ── */
  .slide-hr {
    width: 100%;
    border: none;
    border-top: 0.5px solid var(--iron);
    margin: 16px 0;
  }
  .slide-light .slide-hr { border-top-color: var(--ash); }

  /* ── STAT BLOCKS ── */
  .stat-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    margin-bottom: 12px;
  }
  .stat-row.three { grid-template-columns: 1fr 1fr 1fr; }

  .stat-block {
    border: 0.5px solid var(--iron);
    border-radius: 4px;
    padding: 14px;
  }
  .slide-light .stat-block {
    background: #fff;
    border-color: var(--ash);
  }
  .slide-dark .stat-block {
    background: rgba(255,255,255,0.03);
  }

  .stat-num {
    font-family: var(--serif);
    font-size: 26px;
    font-weight: 400;
    line-height: 1;
    margin-bottom: 5px;
  }
  .stat-num.signal { color: var(--signal); }
  .stat-num.fog    { color: var(--fog); }
  .stat-num.onyx   { color: var(--onyx); }
  /* Signal blue is invisible on dark backgrounds — override to fog */
  .slide-dark .stat-num.signal { color: var(--fog); }
  .slide-dark .check-list li.check::before { color: var(--ash); }
  .slide-dark .tag.signal { color: var(--fog); border-color: var(--iron); }
  .slide-dark .flow-num { color: var(--ash); }
  .slide-dark .cta-label { color: var(--fog); }
  .slide-dark .cta-block { border-color: var(--iron); }

  .stat-label {
    font-family: var(--sans);
    font-size: 13px;
    font-weight: 400;
    color: var(--slate);
    line-height: 1.4;
  }

  .stat-source {
    font-family: var(--sans);
    font-size: 9px;
    color: var(--ash);
    margin-top: 4px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  /* ── LIST ITEMS ── */
  .check-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 9px;
    margin-bottom: 16px;
  }

  .check-list li {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    font-family: var(--sans);
    font-size: 15px;
    font-weight: 400;
    line-height: 1.55;
  }
  .slide-light .check-list li { color: var(--onyx); }
  .slide-dark  .check-list li { color: var(--fog); }

  .check-list li::before {
    content: '—';
    color: var(--slate);
    flex-shrink: 0;
    margin-top: 1px;
    font-family: var(--sans);
  }
  .check-list li.check::before { content: '✓'; color: var(--signal); }
  .check-list li.cross::before { content: '✗'; color: var(--slate); }

  /* ── FLOW / PROCESS ── */
  .flow {
    display: flex;
    flex-direction: column;
    gap: 3px;
    margin-bottom: 8px;
  }

  .flow-step {
    display: flex;
    align-items: center;
    gap: 10px;
    border: 0.5px solid var(--ash);
    border-radius: 4px;
    padding: 10px 14px;
    font-family: var(--sans);
    font-size: 14px;
    background: #fff;
    color: var(--onyx);
  }

  .flow-num {
    font-family: var(--sans);
    font-size: 9px;
    font-weight: 500;
    letter-spacing: 0.18em;
    color: var(--signal);
    width: 20px;
    flex-shrink: 0;
  }

  .flow-arrow {
    padding-left: 20px;
    color: var(--ash);
    font-size: 14px;
    line-height: 1;
  }

  /* ── QUOTE BLOCK — vertical bar motif ── */
  .quote-block {
    border-left: 4px solid var(--signal);
    padding: 10px 16px;
    margin-bottom: 14px;
  }
  .slide-dark .quote-block { border-left-color: var(--ash); }

  .quote-text {
    font-family: var(--serif);
    font-size: 16px;
    font-weight: 400;
    font-style: italic;
    line-height: 1.6;
    color: var(--ash);
  }

  .quote-attr {
    font-family: var(--sans);
    font-size: 9px;
    letter-spacing: 0.18em;
    color: var(--slate);
    margin-top: 8px;
    text-transform: uppercase;
  }

  /* ── TAGS ── */
  .tag {
    display: inline-block;
    border: 0.5px solid var(--iron);
    border-radius: 0;
    font-family: var(--sans);
    font-size: 10px;
    font-weight: 500;
    padding: 5px 12px;
    color: var(--slate);
    margin: 3px 4px 3px 0;
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }
  .tag.signal { border-color: var(--signal); color: var(--signal); }
  .slide-light .tag { border-color: var(--ash); }

  /* ── MARKET TABLE ── */
  .market-table {
    border: 0.5px solid var(--ash);
    border-radius: 4px;
    overflow: hidden;
    margin-bottom: 14px;
    background: #fff;
  }

  .market-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 0.5px solid var(--ash);
  }
  .market-row:last-child { border-bottom: none; }

  .market-label {
    font-family: var(--sans);
    font-size: 14px;
    color: var(--iron);
  }
  .market-label strong {
    font-family: var(--sans);
    font-weight: 500;
    color: var(--onyx);
    display: block;
    margin-bottom: 2px;
    font-size: 11px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  .market-value {
    font-family: var(--serif);
    font-size: 18px;
    font-weight: 400;
    color: var(--onyx);
  }

  /* ── CTA BLOCK ── */
  .cta-block {
    border: 0.5px solid var(--signal);
    border-radius: 0;
    padding: 24px;
    margin-bottom: 16px;
  }

  .cta-label {
    font-family: var(--sans);
    font-size: 9px;
    font-weight: 500;
    letter-spacing: 0.26em;
    color: var(--signal);
    text-transform: uppercase;
    margin-bottom: 8px;
  }

  .cta-main {
    font-family: var(--serif);
    font-size: 22px;
    font-weight: 400;
    color: var(--fog);
    margin-bottom: 6px;
  }

  .cta-sub {
    font-family: var(--sans);
    font-size: 15px;
    color: var(--ash);
    line-height: 1.5;
  }

  /* ── SCROLL HINT ── */
  .scroll-hint {
    font-family: var(--sans);
    font-size: 9px;
    letter-spacing: 0.18em;
    color: var(--ash);
    text-transform: uppercase;
    text-align: center;
    margin-top: 8px;
    animation: pulse 2.5s ease-in-out infinite;
  }

  /* ── SWIPE HINT ── */
  .swipe-hint {
    font-family: var(--sans);
    font-size: 9px;
    letter-spacing: 0.18em;
    color: var(--slate);
    text-transform: uppercase;
    margin-top: 24px;
    animation: pulse 2.5s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 0.4; }
    50%       { opacity: 0.9; }
  }

  /* ── NAVIGATION BAR ── */
  #nav {
    position: fixed;
    bottom: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 24px 20px;
    background: var(--onyx);
    border-top: 0.5px solid var(--iron);
  }

  .nav-btn {
    background: transparent;
    border: 0.5px solid var(--iron);
    border-radius: 0;
    width: 40px; height: 40px;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer;
    font-size: 16px;
    color: var(--fog);
    font-family: var(--sans);
    transition: opacity 0.15s;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
  }
  .nav-btn:active  { opacity: 0.6; }
  .nav-btn:disabled { opacity: 0.2; cursor: default; }

  .nav-center {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
  }

  .progress-dots { display: flex; gap: 5px; align-items: center; }

  .dot {
    width: 4px; height: 4px;
    border-radius: 0;
    background: var(--iron);
    transition: all 0.3s;
    cursor: pointer;
  }
  .dot.active { background: var(--fog); width: 16px; }

  .slide-counter {
    font-family: var(--sans);
    font-size: 9px;
    color: var(--slate);
    letter-spacing: 0.18em;
    text-transform: uppercase;
  }

</style>
</head>
<body>

<div id="deck">

  <!-- SLIDE 0: TITLE — DARK -->
  <div class="slide slide-dark active" data-slide="0">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <h1 class="slide-title">Fraud doesn't<br>stop at one<br><em>bank.</em></h1>
      <p class="slide-body">Silent middleware that intercepts high-risk transfers before they execute — powered by cross-institution threat intelligence.</p>
      <hr class="slide-hr">
      <div>
        <span class="tag">B2B API</span>
        <span class="tag">Canadian banks</span>
        <span class="tag signal">Seed stage</span>
      </div>
      <p class="swipe-hint">Swipe to navigate →</p>
    </div>
  </div>

  <!-- SLIDE 1: THE PROBLEM — LIGHT -->
  <div class="slide slide-light" data-slide="1">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <div class="section-label">01 · The problem</div>
      <h2 class="slide-title">Canada's fraud crisis is accelerating.</h2>
      <div class="stat-row">
        <div class="stat-block">
          <div class="stat-num signal">$704M</div>
          <div class="stat-label">Reported losses, 2025</div>
          <div class="stat-source">CAFC · record high</div>
        </div>
        <div class="stat-block">
          <div class="stat-num signal">+300%</div>
          <div class="stat-label">Increase since 2020</div>
          <div class="stat-source">CAFC annual report</div>
        </div>
      </div>
      <div class="stat-row">
        <div class="stat-block">
          <div class="stat-num onyx">~$7–14B</div>
          <div class="stat-label">Estimated true losses (5–10% reporting rate)</div>
          <div class="stat-source">Statistics Canada</div>
        </div>
        <div class="stat-block">
          <div class="stat-num onyx">1 in 4</div>
          <div class="stat-label">Canadians report being a fraud victim</div>
          <div class="stat-source">Leger poll, 2026</div>
        </div>
      </div>
      <p class="slide-body" style="margin-bottom:0;">Bank Act amendments require fraud detection policies by Spring 2026.</p>
    </div>
  </div>

  <!-- SLIDE 2: THE BLIND SPOT — DARK -->
  <div class="slide slide-dark" data-slide="2">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <div class="section-label">02 · The blind spot</div>
      <h2 class="slide-title">Banks stop hackers. They can't stop you from being convinced.</h2>
      <ul class="check-list">
        <li class="cross">Card theft, credential fraud, unauthorized access — banks already solve this</li>
        <li class="cross">Victims are manipulated into sending the money themselves — the bank sees a valid transaction and has nothing to flag</li>
        <li class="cross">Romance scams, CRA impersonation, fake marketplaces, fraudulent investment platforms</li>
        <li class="cross">AI voice cloning and deepfakes make manipulation indistinguishable from real</li>
      </ul>
      <div class="quote-block">
        <div class="quote-text">"The fastest-growing fraud category isn't hacking — it's convincing people to send money themselves."</div>
        <div class="quote-attr">Canadian Anti-Fraud Centre · 2025 Annual Report</div>
      </div>
      <p class="slide-body" style="margin-bottom:0;">When a customer authorizes the transfer, every existing system is blind. That is exactly where Greyward intervenes.</p>
    </div>
  </div>

  <!-- SLIDE 3: SOLUTION — LIGHT -->
  <div class="slide slide-light" data-slide="3">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <div class="section-label">03 · The solution</div>
      <h2 class="slide-title">Greyward: the cross-bank fraud layer.</h2>
      <div class="flow">
        <div class="flow-step">
          <span class="flow-num">01</span>
          <span>Bank adds Greyward via <strong>one API call</strong> — no IT overhaul</span>
        </div>
        <div class="flow-arrow">↓</div>
        <div class="flow-step">
          <span class="flow-num">02</span>
          <span>User hits <strong>Confirm Transfer</strong> — scored against network intelligence in &lt;100ms</span>
        </div>
        <div class="flow-arrow">↓</div>
        <div class="flow-step">
          <span class="flow-num">03</span>
          <span>Low risk: <strong>executes invisibly.</strong> High risk: intercepted before money moves</span>
        </div>
        <div class="flow-arrow">↓</div>
        <div class="flow-step">
          <span class="flow-num">04</span>
          <span><strong>15-second AI safety check</strong> — guides user through personalized fraud detection</span>
        </div>
      </div>
      <p class="slide-body" style="margin-bottom:0;">No PII shared between institutions. Anonymized signals only. PIPEDA compliant.</p>
      <p class="scroll-hint" id="slide3-scroll-hint">↓ Scroll for more</p>
    </div>
  </div>

  <!-- SLIDE 4: WHY NOW — DARK -->
  <div class="slide slide-dark" data-slide="4">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <div class="section-label">04 · Why now</div>
      <h2 class="slide-title">Regulation just created the market.</h2>
      <ul class="check-list" style="margin-bottom:16px;">
        <li class="check">Bank Act amendments require fraud detection policies — Spring 2026</li>
        <li class="check">Canada's first Financial Crimes Agency launches 2026</li>
        <li class="check">Real-Time Rail (RTR) compresses fraud windows to milliseconds</li>
        <li class="check">AI-powered fraud attacks accelerating — smishing up sharply in 2025</li>
      </ul>
      <div class="stat-row">
        <div class="stat-block">
          <div class="stat-num signal">15.5%</div>
          <div class="stat-label">FDP market CAGR, 2025–2030</div>
          <div class="stat-source">MarketsandMarkets</div>
        </div>
        <div class="stat-block">
          <div class="stat-num signal">$65.7B</div>
          <div class="stat-label">Global market by 2030</div>
          <div class="stat-source">MarketsandMarkets</div>
        </div>
      </div>
    </div>
  </div>

  <!-- SLIDE 5: MARKET — LIGHT -->
  <div class="slide slide-light" data-slide="5">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <div class="section-label">05 · Market opportunity</div>
      <h2 class="slide-title">A focused beachhead in a massive market.</h2>
      <div class="market-table">
        <div class="market-row">
          <div class="market-label">
            <strong>TAM</strong>
            Canadian FDP market
          </div>
          <div class="market-value">~$1.3B CAD</div>
        </div>
        <div class="market-row">
          <div class="market-label">
            <strong>SAM</strong>
            Big Six banks
          </div>
          <div class="market-value">~$300M CAD</div>
        </div>
        <div class="market-row">
          <div class="market-label">
            <strong>SOM</strong>
            2–3 pilot banks, year 2
          </div>
          <div class="market-value">$1–6M ARR</div>
        </div>
      </div>
      <p class="slide-body" style="margin-bottom:0;">North America = 34% of global FDP market. Canada's 6 major banks control 90% of deposits. One deep integration beats shallow coverage everywhere.</p>
    </div>
  </div>

  <!-- SLIDE 6: DIFFERENTIATION — DARK -->
  <div class="slide slide-dark" data-slide="6">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <div class="section-label">06 · Differentiation</div>
      <h2 class="slide-title">Built different from day one.</h2>
      <ul class="check-list" style="margin-bottom:14px;">
        <li class="check"><strong>The flight simulator:</strong> a 15-second AI-driven safety check triggered on high-risk transfers — the only intervention that stops social engineering before money moves.</li>
        <li class="check"><strong>Cross-bank network:</strong> threat intelligence aggregated across member institutions. Value compounds with every bank that joins. Incumbents don't have this.</li>
        <li class="check"><strong>Silent middleware:</strong> sits between Confirm Transfer and execution. One API call. No IT overhaul, no UX disruption for low-risk users.</li>
        <li class="check"><strong>Canada-first:</strong> PIPEDA, OSFI, and RTR compliance baked in — not bolted on.</li>
        <li class="cross"><strong>Incumbents (SAS, FICO):</strong> single-institution, rules-based, blind to cross-bank patterns, 18-month deployment cycles.</li>
      </ul>
      <hr class="slide-hr">
      <div>
        <span class="tag">Network effect moat</span>
        <span class="tag">Regulatory alignment</span>
        <span class="tag signal">API-first</span>
      </div>
    </div>
  </div>

  <!-- SLIDE 7: TRACTION — LIGHT -->
  <div class="slide slide-light" data-slide="7">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <div class="section-label">07 · Where we are</div>
      <h2 class="slide-title">Pre-seed. Moving fast.</h2>
      <ul class="check-list" style="margin-bottom:16px;">
        <li class="check">Concept validated against real CAFC loss data</li>
        <li class="check">Top 10 nationally in Canada — Red Bull Basement 2025</li>
        <li class="check">Technical co-founder search active</li>
        <li>5 discovery calls with bank fraud/risk managers this month</li>
        <li>MVP timeline: 6 months to pilot-ready with technical co-founder</li>
      </ul>
      <div class="stat-row">
        <div class="stat-block">
          <div class="stat-num signal">6 mo</div>
          <div class="stat-label">To pilot-ready MVP</div>
        </div>
        <div class="stat-block">
          <div class="stat-num onyx">&lt;100ms</div>
          <div class="stat-label">Target API response</div>
        </div>
      </div>
    </div>
  </div>

  <!-- SLIDE 8: THE ASK — DARK -->
  <div class="slide slide-dark" data-slide="8">
    <div class="slide-top-rule"></div>
    <div class="logo-lockup">
      <div class="logo-bar"></div>
      <div class="logo-text">
        <div class="logo-wordmark">GREYWARD</div>
        <div class="logo-sub">Fraud Intelligence</div>
      </div>
    </div>
    <div class="slide-content">
      <div class="section-label">08 · The ask</div>
      <h2 class="slide-title">One conversation<br>can change this.</h2>
      <p class="slide-body">We're not here to sell you a product today. We want to understand your fraud blind spots — and show you what cross-bank intelligence could do for your institution.</p>
      <div class="cta-block">
        <div class="cta-label">What we need from you</div>
        <div class="cta-main">A 20-minute discovery call</div>
        <div class="cta-sub">Your fraud team + our founding team. No pitch, just questions.</div>
      </div>
      <hr class="slide-hr">
      <div style="display:flex; flex-direction:column; gap:6px;">
        <div style="font-family:var(--sans); font-size:9px; letter-spacing:0.26em; color:var(--slate); text-transform:uppercase;">Greyward Fraud Intelligence</div>
        <div style="font-family:var(--sans); font-size:13px; color:var(--ash);">linhansun@gmail.com</div>
      </div>
    </div>
  </div>

</div>

<!-- NAVIGATION -->
<div id="nav">
  <button class="nav-btn" id="prev-btn" onclick="navigate(-1)" disabled>←</button>
  <div class="nav-center">
    <div class="progress-dots" id="dots"></div>
    <div class="slide-counter" id="counter">01 / 09</div>
  </div>
  <button class="nav-btn" id="next-btn" onclick="navigate(1)">→</button>
</div>

<script>
const SLIDES = document.querySelectorAll('.slide');
const TOTAL  = SLIDES.length;
let current  = 0;

// Build dots
const dotsEl = document.getElementById('dots');
for (let i = 0; i < TOTAL; i++) {
  const d = document.createElement('div');
  d.className = 'dot' + (i === 0 ? ' active' : '');
  d.onclick = () => goTo(i);
  dotsEl.appendChild(d);
}

function pad(n) { return String(n).padStart(2, '0'); }

function updateUI() {
  document.getElementById('counter').textContent = pad(current + 1) + ' / ' + pad(TOTAL);
  document.getElementById('prev-btn').disabled = current === 0;
  document.getElementById('next-btn').disabled = current === TOTAL - 1;
  document.querySelectorAll('.dot').forEach((d, i) => {
    d.classList.toggle('active', i === current);
  });
}

function goTo(n) {
  if (n < 0 || n >= TOTAL || n === current) return;
  const forward = n > current;
  const out = SLIDES[current];
  const inn = SLIDES[n];
  const DUR = 440;
  const ease = `transform ${DUR}ms cubic-bezier(0.4, 0, 0.2, 1)`;

  // Snap incoming to correct off-screen side instantly
  inn.style.transition = 'none';
  inn.style.transform = forward ? 'translateX(100%)' : 'translateX(-100%)';
  void inn.offsetWidth; // force reflow

  // Both slides transition simultaneously
  inn.style.transition = ease;
  out.style.transition = ease;
  inn.style.transform = 'translateX(0)';
  out.style.transform = forward ? 'translateX(-100%)' : 'translateX(100%)';
  inn.classList.add('active');

  setTimeout(() => {
    out.classList.remove('active');
    out.style.transform = '';
    out.style.transition = '';
    inn.style.transform = '';
    inn.style.transition = '';
  }, DUR + 20);

  current = n;
  updateUI();
}

function navigate(dir) { goTo(current + dir); }

// Touch / swipe
let startX = 0, startY = 0;
document.getElementById('deck').addEventListener('touchstart', e => {
  startX = e.touches[0].clientX;
  startY = e.touches[0].clientY;
}, { passive: true });

document.getElementById('deck').addEventListener('touchend', e => {
  const dx = e.changedTouches[0].clientX - startX;
  const dy = e.changedTouches[0].clientY - startY;
  if (Math.abs(dx) > Math.abs(dy) && Math.abs(dx) > 40) navigate(dx < 0 ? 1 : -1);
}, { passive: true });

// Keyboard
document.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight' || e.key === 'ArrowDown') navigate(1);
  if (e.key === 'ArrowLeft'  || e.key === 'ArrowUp')   navigate(-1);
});

updateUI();

// Slide 3 scroll hint — hide once user scrolls down
(function() {
  const slide3 = document.querySelector('[data-slide="3"]');
  const hint = document.getElementById('slide3-scroll-hint');
  if (!slide3 || !hint) return;
  const content = slide3.querySelector('.slide-content');
  if (!content) return;

  // Check if content actually overflows — if not, hide hint
  function checkOverflow() {
    if (content.scrollHeight <= content.clientHeight + 4) {
      hint.style.display = 'none';
    } else {
      hint.style.display = '';
    }
  }

  content.addEventListener('scroll', () => {
    if (content.scrollTop > 10) hint.style.display = 'none';
  }, { passive: true });

  window.addEventListener('resize', checkOverflow);
  setTimeout(checkOverflow, 300);
})();
</script>
</body>
</html>
