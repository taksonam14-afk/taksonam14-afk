<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>GitHub Profile — Sonam × Rohit</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600;700&family=Inter:wght@300;400;600;700;900&display=swap');

  :root {
    --bg: #0d0221;
    --bg2: #0a0118;
    --purple: #6a0dad;
    --violet: #A06CD5;
    --blue: #6BAFFF;
    --glow: #9b59b6;
    --text: #c9d1d9;
    --dim: #8b949e;
    --card: rgba(106,13,173,0.08);
    --border: rgba(160,108,213,0.2);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    overflow-x: hidden;
  }

  #particles {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 0;
  }

  .wrapper {
    position: relative;
    z-index: 1;
    max-width: 960px;
    margin: 0 auto;
    padding: 0 20px 60px;
  }

  /* HERO */
  .hero {
    text-align: center;
    padding: 80px 20px 60px;
  }

  .hero-wave-top {
    width: 100%;
    height: 8px;
    background: linear-gradient(90deg, #0d0221, #6a0dad, #A06CD5, #6BAFFF, #A06CD5, #6a0dad, #0d0221);
    border-radius: 4px;
    margin-bottom: 50px;
    animation: waveShift 4s linear infinite;
    background-size: 200% 100%;
  }

  @keyframes waveShift {
    0% { background-position: 0% 50%; }
    100% { background-position: 200% 50%; }
  }

  .hero h1 {
    font-family: 'Fira Code', monospace;
    font-size: clamp(2.4rem, 6vw, 4.5rem);
    font-weight: 700;
    background: linear-gradient(135deg, #ffffff 0%, #A06CD5 40%, #6BAFFF 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    animation: fadeSlideDown 1s ease both;
  }

  .hero-sub {
    margin-top: 14px;
    font-size: 1rem;
    color: var(--violet);
    letter-spacing: 2px;
    text-transform: uppercase;
    animation: fadeSlideDown 1s 0.2s ease both;
    opacity: 0;
  }

  .typing-wrap {
    margin: 28px auto;
    height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    animation: fadeSlideDown 1s 0.4s ease both;
    opacity: 0;
  }

  #typed {
    font-family: 'Fira Code', monospace;
    font-size: 1.05rem;
    color: var(--blue);
    border-right: 2px solid var(--blue);
    padding-right: 4px;
    animation: blink 0.75s step-end infinite;
    white-space: nowrap;
  }

  @keyframes blink { 50% { border-color: transparent; } }

  .badges {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    justify-content: center;
    margin-top: 28px;
    animation: fadeSlideDown 1s 0.6s ease both;
    opacity: 0;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    padding: 7px 16px;
    border-radius: 6px;
    font-family: 'Fira Code', monospace;
    font-size: 0.78rem;
    font-weight: 600;
    border: 1px solid var(--border);
    background: var(--card);
    color: var(--violet);
    transition: all 0.25s ease;
  }
  .badge:hover {
    background: rgba(106,13,173,0.3);
    border-color: var(--violet);
    transform: translateY(-2px);
    box-shadow: 0 4px 20px rgba(106,13,173,0.35);
    color: #fff;
  }
  .badge .dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--violet);
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.5;transform:scale(0.8)} }

  @keyframes fadeSlideDown {
    from { opacity: 0; transform: translateY(-20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* DIVIDER */
  .divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--purple), var(--violet), var(--blue), var(--violet), var(--purple), transparent);
    margin: 48px 0;
    opacity: 0.6;
  }

  /* SECTION */
  .section { margin-bottom: 56px; }

  .section-label {
    font-family: 'Fira Code', monospace;
    font-size: 0.72rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--violet);
    margin-bottom: 6px;
    opacity: 0.7;
  }

  .section-title {
    font-size: 1.55rem;
    font-weight: 700;
    color: #fff;
    margin-bottom: 24px;
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .section-title::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(90deg, var(--border), transparent);
  }

  /* CODE BLOCK */
  .code-block {
    background: #080115;
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 28px 32px;
    font-family: 'Fira Code', monospace;
    font-size: 0.85rem;
    line-height: 1.9;
    position: relative;
    overflow: hidden;
  }
  .code-block::before {
    content: '● ● ●';
    position: absolute;
    top: 12px; left: 20px;
    color: var(--dim);
    font-size: 0.7rem;
    letter-spacing: 4px;
  }
  .code-block .line { display: block; }
  .c-purple { color: #bd93f9; }
  .c-blue   { color: #6BAFFF; }
  .c-green  { color: #50fa7b; }
  .c-yellow { color: #f1fa8c; }
  .c-orange { color: #ffb86c; }
  .c-dim    { color: var(--dim); }
  .c-white  { color: #fff; }

  /* CARDS */
  .cards {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 18px;
  }
  @media(max-width: 640px) { .cards { grid-template-columns: 1fr; } }

  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 22px 24px;
    transition: all 0.3s ease;
  }
  .card:hover {
    background: rgba(106,13,173,0.18);
    border-color: var(--violet);
    transform: translateY(-4px);
    box-shadow: 0 8px 32px rgba(106,13,173,0.25);
  }
  .card-icon { font-size: 1.6rem; margin-bottom: 10px; }
  .card h3 { font-size: 0.95rem; font-weight: 700; color: #fff; margin-bottom: 6px; }
  .card p  { font-size: 0.82rem; color: var(--dim); line-height: 1.6; }
  .card .tag-row { margin-top: 12px; display: flex; flex-wrap: wrap; gap: 6px; }
  .tag {
    font-family: 'Fira Code', monospace;
    font-size: 0.68rem;
    padding: 3px 10px;
    border-radius: 4px;
    background: rgba(160,108,213,0.12);
    border: 1px solid rgba(160,108,213,0.25);
    color: var(--violet);
  }

  /* TECH PILLS */
  .tech-group { margin-bottom: 22px; }
  .tech-group-label {
    font-family: 'Fira Code', monospace;
    font-size: 0.72rem;
    color: var(--dim);
    letter-spacing: 2px;
    margin-bottom: 10px;
    text-transform: uppercase;
  }
  .tech-row { display: flex; flex-wrap: wrap; gap: 9px; }
  .tech-pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 14px;
    border-radius: 6px;
    font-family: 'Fira Code', monospace;
    font-size: 0.75rem;
    font-weight: 600;
    border: 1px solid var(--border);
    background: rgba(13,2,33,0.8);
    color: var(--text);
    transition: all 0.2s ease;
  }
  .tech-pill:hover {
    border-color: var(--violet);
    color: #fff;
    background: rgba(106,13,173,0.2);
    transform: translateY(-2px);
  }

  /* STATS */
  .stats-row {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 16px;
    margin-bottom: 28px;
  }
  @media(max-width:540px){ .stats-row{grid-template-columns:1fr 1fr;} }
  .stat-box {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 18px 16px;
    text-align: center;
    transition: all 0.3s ease;
  }
  .stat-box:hover {
    border-color: var(--violet);
    transform: translateY(-3px);
    box-shadow: 0 6px 24px rgba(106,13,173,0.2);
  }
  .stat-num {
    font-family: 'Fira Code', monospace;
    font-size: 1.8rem;
    font-weight: 700;
    background: linear-gradient(135deg, var(--violet), var(--blue));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    display: block;
  }
  .stat-label { font-size: 0.75rem; color: var(--dim); margin-top: 4px; }

  .stats-imgs {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    margin-bottom: 16px;
  }
  @media(max-width:560px){ .stats-imgs{grid-template-columns:1fr;} }
  .stats-imgs img { width: 100%; border-radius: 10px; border: 1px solid var(--border); }

  /* TIMELINE */
  .timeline { position: relative; padding-left: 28px; }
  .timeline::before {
    content: '';
    position: absolute;
    left: 8px; top: 0; bottom: 0;
    width: 2px;
    background: linear-gradient(180deg, var(--purple), var(--violet), var(--blue));
  }
  .tl-item { position: relative; margin-bottom: 24px; }
  .tl-item::before {
    content: '';
    position: absolute;
    left: -24px; top: 5px;
    width: 10px; height: 10px;
    border-radius: 50%;
    background: var(--violet);
    border: 2px solid var(--bg);
    box-shadow: 0 0 8px var(--violet);
  }
  .tl-year { font-family: 'Fira Code', monospace; font-size: 0.72rem; color: var(--violet); letter-spacing: 2px; }
  .tl-text { font-size: 0.88rem; color: var(--text); margin-top: 3px; line-height: 1.6; }

  /* AI TABLE */
  .ai-table { width: 100%; border-collapse: collapse; font-size: 0.85rem; }
  .ai-table th {
    text-align: left; padding: 10px 16px;
    background: rgba(106,13,173,0.15);
    border: 1px solid var(--border);
    color: var(--violet);
    font-family: 'Fira Code', monospace;
    font-size: 0.75rem; letter-spacing: 1px;
  }
  .ai-table td {
    padding: 11px 16px;
    border: 1px solid rgba(160,108,213,0.1);
    color: var(--text); vertical-align: top;
  }
  .ai-table tr:hover td { background: rgba(106,13,173,0.08); }
  .ai-table td:first-child { color: #fff; font-weight: 600; }

  /* CONNECT */
  .connect-row { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; }
  .connect-btn {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 10px 22px; border-radius: 8px;
    border: 1px solid var(--border); background: var(--card);
    color: var(--violet); font-family: 'Fira Code', monospace;
    font-size: 0.82rem; font-weight: 600; text-decoration: none;
    transition: all 0.25s ease;
  }
  .connect-btn:hover {
    background: rgba(106,13,173,0.3); border-color: var(--violet);
    color: #fff; transform: translateY(-3px);
    box-shadow: 0 6px 24px rgba(106,13,173,0.3);
  }

  /* QUOTE */
  .quote {
    text-align: center; padding: 40px 20px;
    font-family: 'Fira Code', monospace;
    font-size: 0.95rem; color: var(--dim); font-style: italic;
  }
  .quote::before, .quote::after {
    content: ''; display: block; height: 1px;
    background: linear-gradient(90deg, transparent, var(--border), transparent);
    margin: 20px auto; width: 60%;
  }
  .quote span { color: var(--violet); }

  /* FOOTER */
  .footer-wave { text-align: center; padding: 30px 0 10px; }
  .footer-wave-bar {
    height: 6px;
    background: linear-gradient(90deg, #0d0221, #6a0dad, #A06CD5, #6BAFFF, #A06CD5, #6a0dad, #0d0221);
    background-size: 200% 100%;
    animation: waveShift 3s linear infinite;
    border-radius: 3px; margin-bottom: 20px;
  }
  .footer-text { font-family: 'Fira Code', monospace; font-size: 0.75rem; color: var(--dim); }

  /* SCROLL REVEAL */
  .reveal { opacity: 0; transform: translateY(30px); transition: all 0.7s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  /* GLITCH */
  .hero h1:hover { animation: glitch 0.4s steps(2) infinite; }
  @keyframes glitch {
    0%  { text-shadow: 2px 0 #6BAFFF, -2px 0 #A06CD5; }
    25% { text-shadow: -3px 0 #6BAFFF, 3px 0 #A06CD5; }
    50% { text-shadow: 3px 0 #A06CD5, -3px 0 #6BAFFF; }
    75% { text-shadow: -2px 0 #6BAFFF, 2px 0 #A06CD5; }
    100%{ text-shadow: 2px 0 #6BAFFF, -2px 0 #A06CD5; }
  }
</style>
</head>
<body>

<canvas id="particles"></canvas>

<div class="wrapper">

  <!-- HERO -->
  <div class="hero">
    <div class="hero-wave-top"></div>
    <h1>Sonam &amp; Rohit Sharma</h1>
    <p class="hero-sub">AI Engineer · Researcher · Builder of Real-World Products</p>
    <div class="typing-wrap"><span id="typed"></span></div>
    <div class="badges">
      <span class="badge"><span class="dot"></span>Open to Internships</span>
      <span class="badge">🏜️ Jodhpur, Rajasthan</span>
      <span class="badge">🏛️ Lachoo College</span>
      <span class="badge">🤖 AI Engineer in the making</span>
      <span class="badge">📚 Ancient Intelligence × Modern AI</span>
    </div>
  </div>

  <div class="divider"></div>

  <!-- ABOUT -->
  <div class="section reveal">
    <div class="section-label">// who I am</div>
    <div class="section-title">🧠 About Me</div>
    <div class="code-block" style="padding-top:48px">
      <span class="line"><span class="c-purple">class</span> <span class="c-blue">Developer</span>:</span>
      <span class="line">    <span class="c-purple">def</span> <span class="c-green">__init__</span>(self):</span>
      <span class="line">        self.<span class="c-orange">name</span>       = <span class="c-yellow">"Sonam / Rohit Sharma"</span></span>
      <span class="line">        self.<span class="c-orange">college</span>    = <span class="c-yellow">"Lachoo College of Science &amp; Technology, Jodhpur"</span></span>
      <span class="line">        self.<span class="c-orange">mission</span>    = <span class="c-yellow">"Build AI products that solve real problems"</span></span>
      <span class="line">        self.<span class="c-orange">superpower</span> = <span class="c-yellow">"2500-year-old frameworks → modern systems thinking"</span></span>
      <span class="line">        self.<span class="c-orange">focus</span>      = [<span class="c-yellow">"Generative AI"</span>, <span class="c-yellow">"RAG Systems"</span>, <span class="c-yellow">"Agentic AI"</span>,</span>
      <span class="line">                          <span class="c-yellow">"Ancient Intelligence"</span>, <span class="c-yellow">"Full Stack Dev"</span>]</span>
      <span class="line">        self.<span class="c-orange">hobbies</span>    = [<span class="c-yellow">"Trekking 🧗"</span>, <span class="c-yellow">"Basketball 🏀"</span>, <span class="c-yellow">"Swimming 🏊"</span>,</span>
      <span class="line">                          <span class="c-yellow">"Riding 🏍️"</span>, <span class="c-yellow">"Entrepreneurship 💡"</span>]</span>
      <span class="line">    <span class="c-purple">def</span> <span class="c-green">current_status</span>(self):</span>
      <span class="line">        <span class="c-purple">return</span> <span class="c-yellow">"Shipping AI agents, writing The Nalanda Code &amp; building fest apps 🚀"</span></span>
    </div>
  </div>

  <div class="divider"></div>

  <!-- CURRENT FOCUS -->
  <div class="section reveal">
    <div class="section-label">// active projects</div>
    <div class="section-title">🔭 Current Focus</div>
    <div class="cards">
      <div class="card">
        <div class="card-icon">🏛️</div>
        <h3>The Nalanda Code</h3>
        <p>Narrative non-fiction on Śīlabhadra's mind-technology. Grounded in Xuanzang's records. 280–320 pages.</p>
        <div class="tag-row"><span class="tag">LaTeX</span><span class="tag">Research</span><span class="tag">Academic Writing</span></div>
      </div>
      <div class="card">
        <div class="card-icon">🏥</div>
        <h3>MediAI OS</h3>
        <p>RAG-powered multi-agent healthcare OS — CardioShield AI, CareNav AI, Sanjeevani AI &amp; TriageAlert AI.</p>
        <div class="tag-row"><span class="tag">LangChain</span><span class="tag">RAG</span><span class="tag">Vector DB</span></div>
      </div>
      <div class="card">
        <div class="card-icon">🎪</div>
        <h3>Mood Indigo Web App</h3>
        <p>Digital festival platform with custom Neon Glitch design system — brand guidelines &amp; component specs.</p>
        <div class="tag-row"><span class="tag">React</span><span class="tag">CSS3</span><span class="tag">Design System</span></div>
      </div>
      <div class="card">
        <div class="card-icon">🩺</div>
        <h3>Sahayak — AIIMS Assistant</h3>
        <p>Voice-enabled hospital navigation. Hindi + English bilingual. FastAPI backend, text-to-speech.</p>
        <div class="tag-row"><span class="tag">FastAPI</span><span class="tag">AI APIs</span><span class="tag">Voice UI</span></div>
      </div>
    </div>
  </div>

  <div class="divider"></div>

  <!-- TECH STACK -->
  <div class="section reveal">
    <div class="section-label">// tools I build with</div>
    <div class="section-title">🛠️ Tech Stack</div>
    <div class="tech-group">
      <div class="tech-group-label">languages</div>
      <div class="tech-row">
        <span class="tech-pill">🐍 Python</span>
        <span class="tech-pill">☕ Java</span>
        <span class="tech-pill">🟨 JavaScript</span>
        <span class="tech-pill">📄 HTML5</span>
        <span class="tech-pill">🎨 CSS3</span>
        <span class="tech-pill">📐 LaTeX</span>
        <span class="tech-pill">📝 Markdown</span>
      </div>
    </div>
    <div class="tech-group">
      <div class="tech-group-label">frontend</div>
      <div class="tech-row">
        <span class="tech-pill">⚛️ React</span>
        <span class="tech-pill">⚡ Vite</span>
        <span class="tech-pill">🌊 Tailwind CSS</span>
        <span class="tech-pill">🅱️ Bootstrap</span>
      </div>
    </div>
    <div class="tech-group">
      <div class="tech-group-label">backend</div>
      <div class="tech-row">
        <span class="tech-pill">🧪 Flask</span>
        <span class="tech-pill">🚀 FastAPI</span>
        <span class="tech-pill">🟩 Node.js</span>
        <span class="tech-pill">🐳 Docker</span>
      </div>
    </div>
    <div class="tech-group">
      <div class="tech-group-label">ai &amp; generative ai</div>
      <div class="tech-row">
        <span class="tech-pill">🦜 LangChain</span>
        <span class="tech-pill">🧬 ChromaDB</span>
        <span class="tech-pill">💎 Google Gemini</span>
        <span class="tech-pill">⚡ Groq</span>
        <span class="tech-pill">🦙 Ollama</span>
        <span class="tech-pill">🔍 RAG</span>
        <span class="tech-pill">🤖 AI Agents</span>
        <span class="tech-pill">💬 Prompt Engineering</span>
        <span class="tech-pill">🧠 Claude AI</span>
      </div>
    </div>
    <div class="tech-group">
      <div class="tech-group-label">databases &amp; deploy</div>
      <div class="tech-row">
        <span class="tech-pill">🔥 Firebase</span>
        <span class="tech-pill">🗄️ SQLite</span>
        <span class="tech-pill">🌐 Netlify</span>
        <span class="tech-pill">🚂 Railway</span>
        <span class="tech-pill">🎨 Render</span>
      </div>
    </div>
  </div>

  <div class="divider"></div>

  <!-- PROJECTS -->
  <div class="section reveal">
    <div class="section-label">// what I've shipped</div>
    <div class="section-title">🚀 Featured Projects</div>
    <div class="cards">
      <div class="card">
        <div class="card-icon">🚗</div>
        <h3>AutoFixNow</h3>
        <p>On-demand vehicle breakdown platform — live location, mechanic dashboard, quotation system.</p>
        <p style="margin-top:8px;color:#A06CD5;font-size:0.78rem">🏆 Pitched at National-Level AI Event</p>
        <div class="tag-row"><span class="tag">Flask</span><span class="tag">SQLite</span><span class="tag">JS</span><span class="tag">Geocoding</span></div>
      </div>
      <div class="card">
        <div class="card-icon">📖</div>
        <h3>NovalAura</h3>
        <p>AI-powered multi-modal storytelling platform. Story listening + reading modes, writer community.</p>
        <p style="margin-top:8px;color:#6BAFFF;font-size:0.78rem">👥 Built with Simran Kanwar &amp; Sakshi Soni</p>
        <div class="tag-row"><span class="tag">React</span><span class="tag">Firebase</span><span class="tag">AI APIs</span></div>
      </div>
      <div class="card">
        <div class="card-icon">📜</div>
        <h3>Ancient Intelligence Files</h3>
        <p>Operational Markdown skill files — Chanakya · Pāṇini · Aryabhata · Brahmagupta. Primary-source verified.</p>
        <div class="tag-row"><spa
