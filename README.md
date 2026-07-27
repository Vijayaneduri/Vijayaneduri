<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vijaya Neduri — Software Development Engineer</title>
<meta name="description" content="Vijaya Neduri — Full Stack (React & Django) and Android Developer. 4+ years building enterprise web and mobile products.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#13161C;
    --bg-panel:#1A1E26;
    --bg-panel-2:#20242E;
    --line:#2A2F3B;
    --text:#E7E9EE;
    --text-muted:#8B93A3;
    --amber:#F2B84B;
    --teal:#4FB8C9;
    --green:#7DD79A;
    --radius:6px;
    --mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace;
    --sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  }

  *{ box-sizing:border-box; margin:0; padding:0; }

  html{ scroll-behavior:smooth; }

  body{
    background:var(--bg);
    color:var(--text);
    font-family:var(--sans);
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }

  a{ color:inherit; text-decoration:none; }

  ::selection{ background:var(--amber); color:#13161C; }

  .wrap{
    max-width:920px;
    margin:0 auto;
    padding:0 24px;
  }

  /* ---------- NAV ---------- */
  header.nav{
    position:sticky;
    top:0;
    z-index:50;
    background:rgba(19,22,28,0.85);
    backdrop-filter:blur(8px);
    border-bottom:1px solid var(--line);
  }
  .nav-inner{
    max-width:920px;
    margin:0 auto;
    padding:16px 24px;
    display:flex;
    align-items:center;
    justify-content:space-between;
  }
  .logo{
    font-family:var(--mono);
    font-weight:600;
    font-size:14px;
    color:var(--amber);
    letter-spacing:0.02em;
  }
  .logo span{ color:var(--text-muted); }
  nav.links{ display:flex; gap:24px; }
  nav.links a{
    font-family:var(--mono);
    font-size:13px;
    color:var(--text-muted);
    transition:color .15s ease;
  }
  nav.links a:hover{ color:var(--teal); }
  @media (max-width:600px){
    nav.links{ gap:14px; }
    nav.links a{ font-size:11px; }
  }

  /* ---------- HERO / TERMINAL ---------- */
  .hero{ padding:72px 0 56px; }
  .terminal{
    background:var(--bg-panel);
    border:1px solid var(--line);
    border-radius:8px;
    overflow:hidden;
    box-shadow:0 20px 60px -20px rgba(0,0,0,0.6);
  }
  .terminal-bar{
    display:flex;
    align-items:center;
    gap:8px;
    padding:12px 16px;
    background:var(--bg-panel-2);
    border-bottom:1px solid var(--line);
  }
  .dot{ width:11px; height:11px; border-radius:50%; }
  .dot.red{ background:#E5645C; }
  .dot.yellow{ background:#E5B85C; }
  .dot.green{ background:#61C554; }
  .terminal-title{
    font-family:var(--mono);
    font-size:12px;
    color:var(--text-muted);
    margin-left:8px;
  }
  .terminal-body{
    padding:28px 24px 32px;
    font-family:var(--mono);
    font-size:15px;
  }
  .term-line{ display:flex; gap:10px; margin-bottom:6px; flex-wrap:wrap; }
  .prompt{ color:var(--green); white-space:nowrap; }
  .cmd{ color:var(--text); }
  .out{ color:var(--text-muted); margin:4px 0 18px 0; padding-left:20px; }
  .out strong{ color:var(--text); font-weight:600; }
  .out .amber{ color:var(--amber); }
  .out .teal{ color:var(--teal); }
  .cursor{
    display:inline-block;
    width:8px;
    height:16px;
    background:var(--amber);
    margin-left:4px;
    animation:blink 1s step-end infinite;
    vertical-align:middle;
  }
  @keyframes blink{ 50%{ opacity:0; } }
  @media (prefers-reduced-motion:reduce){
    .cursor{ animation:none; }
  }

  .hero-actions{
    display:flex;
    gap:12px;
    margin-top:24px;
    flex-wrap:wrap;
  }
  .btn{
    font-family:var(--mono);
    font-size:13px;
    padding:10px 18px;
    border-radius:var(--radius);
    border:1px solid var(--line);
    color:var(--text);
    transition:all .15s ease;
  }
  .btn.primary{
    background:var(--amber);
    color:#13161C;
    border-color:var(--amber);
    font-weight:600;
  }
  .btn.primary:hover{ background:#f7c669; }
  .btn:not(.primary):hover{ border-color:var(--teal); color:var(--teal); }

  /* ---------- SECTIONS ---------- */
  section{ padding:56px 0; border-top:1px solid var(--line); }
  .section-label{
    font-family:var(--mono);
    font-size:12px;
    color:var(--amber);
    letter-spacing:0.08em;
    text-transform:uppercase;
    margin-bottom:8px;
  }
  .section-label::before{ content:'// '; color:var(--text-muted); }
  h2{
    font-family:var(--mono);
    font-size:26px;
    font-weight:600;
    margin-bottom:24px;
    color:var(--text);
  }

  /* about */
  .about-text{ color:var(--text-muted); font-size:16px; max-width:680px; }
  .about-text strong{ color:var(--text); font-weight:600; }

  /* skills as json-ish tags */
  .skill-group{ margin-bottom:20px; }
  .skill-group-title{
    font-family:var(--mono);
    font-size:12px;
    color:var(--teal);
    margin-bottom:10px;
  }
  .tags{ display:flex; flex-wrap:wrap; gap:8px; }
  .tag{
    font-family:var(--mono);
    font-size:12.5px;
    padding:6px 12px;
    background:var(--bg-panel);
    border:1px solid var(--line);
    border-radius:20px;
    color:var(--text);
  }

  /* experience as git log */
  .commit{
    display:grid;
    grid-template-columns:20px 1fr;
    gap:16px;
    position:relative;
    padding-bottom:32px;
  }
  .commit:last-child{ padding-bottom:0; }
  .commit-rail{
    display:flex;
    flex-direction:column;
    align-items:center;
  }
  .commit-dot{
    width:12px; height:12px;
    border-radius:50%;
    background:var(--amber);
    border:3px solid var(--bg);
    box-shadow:0 0 0 1px var(--line);
    margin-top:4px;
    flex-shrink:0;
  }
  .commit-line{
    width:1px;
    flex:1;
    background:var(--line);
    margin-top:4px;
  }
  .commit-content{ padding-bottom:4px; }
  .commit-hash{
    font-family:var(--mono);
    font-size:12px;
    color:var(--teal);
  }
  .commit-role{
    font-size:17px;
    font-weight:600;
    color:var(--text);
    margin:4px 0 2px;
  }
  .commit-meta{
    font-family:var(--mono);
    font-size:12.5px;
    color:var(--text-muted);
    margin-bottom:12px;
  }
  .commit-body{
    color:var(--text-muted);
    font-size:14.5px;
    padding-left:0;
  }
  .commit-body li{ margin-bottom:6px; margin-left:18px; }
  .commit-body li::marker{ color:var(--amber); }

  /* projects */
  .projects-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:16px;
  }
  @media (max-width:640px){ .projects-grid{ grid-template-columns:1fr; } }
  .project-card{
    background:var(--bg-panel);
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:20px;
    transition:border-color .15s ease, transform .15s ease;
  }
  .project-card:hover{ border-color:var(--teal); transform:translateY(-2px); }
  .project-name{
    font-family:var(--mono);
    font-size:15px;
    font-weight:600;
    color:var(--amber);
    margin-bottom:6px;
  }
  .project-stack{
    font-family:var(--mono);
    font-size:11.5px;
    color:var(--teal);
    margin-bottom:10px;
  }
  .project-desc{ font-size:13.5px; color:var(--text-muted); }

  .extra-list{
    margin-top:20px;
    font-family:var(--mono);
    font-size:13px;
    color:var(--text-muted);
    line-height:1.9;
  }
  .extra-list span{ color:var(--text); }

  /* education */
  .edu-item{
    display:flex;
    justify-content:space-between;
    align-items:baseline;
    padding:14px 0;
    border-bottom:1px solid var(--line);
    flex-wrap:wrap;
    gap:6px;
  }
  .edu-item:last-child{ border-bottom:none; }
  .edu-name{ font-weight:600; }
  .edu-school{ color:var(--text-muted); font-size:14px; }

  /* contact / footer */
  footer{
    padding:56px 0 40px;
    text-align:center;
  }
  footer h2{ font-size:22px; }
  .contact-links{
    display:flex;
    justify-content:center;
    gap:16px;
    margin-top:20px;
    flex-wrap:wrap;
  }
  .footer-note{
    margin-top:40px;
    font-family:var(--mono);
    font-size:12px;
    color:var(--text-muted);
  }
</style>
</head>
<body>

<header class="nav">
  <div class="nav-inner">
    <div class="logo">vijaya<span>@</span>neduri<span>:~$</span></div>
    <nav class="links">
      <a href="#about">about</a>
      <a href="#stack">stack</a>
      <a href="#experience">experience</a>
      <a href="#projects">projects</a>
      <a href="#contact">contact</a>
    </nav>
  </div>
</header>

<main class="wrap">

  <section class="hero" id="top" style="border-top:none;">
    <div class="terminal">
      <div class="terminal-bar">
        <span class="dot red"></span>
        <span class="dot yellow"></span>
        <span class="dot green"></span>
        <span class="terminal-title">vijaya@portfolio — zsh</span>
      </div>
      <div class="terminal-body">
        <div class="term-line"><span class="prompt">➜ ~</span><span class="cmd">whoami</span></div>
        <div class="out">
          <strong>Vijaya Neduri</strong> — Software Development Engineer<br>
          Full Stack <span class="amber">(React & Django)</span> · <span class="teal">Android Developer</span><br>
          Vijayawada, Andhra Pradesh, India
        </div>
        <div class="term-line"><span class="prompt">➜ ~</span><span class="cmd">cat summary.txt</span></div>
        <div class="out">
          4+ years building scalable web and Android applications for enterprise and
          consumer products. Sole developer on multiple end-to-end mobile and frontend
          builds — from UI through third-party API integration to production deployment.
          Currently expanding into <span class="amber">AI-integrated apps</span> and
          <span class="teal">Web/Android security</span>.
        </div>
        <div class="term-line"><span class="prompt">➜ ~</span><span class="cmd">status<span class="cursor"></span></span></div>
      </div>
    </div>

    <div class="hero-actions">
      <a class="btn primary" href="mailto:vijayaneduri70@gmail.com">Email me</a>
      <a class="btn" href="https://linkedin.com/in/vijayaneduri" target="_blank" rel="noopener">LinkedIn</a>
      <a class="btn" href="tel:+919493561677">+91 94935 61677</a>
    </div>
  </section>

  <section id="about">
    <div class="section-label">01 — profile</div>
    <h2>About</h2>
    <p class="about-text">
      I'm a software engineer who has spent the last <strong>4+ years</strong> as the person teams
      hand end-to-end ownership to — Android apps built solo from first screen to Play Store,
      React frontends wired into enterprise Django backends, and the messy middle of integrating
      payment gateways, maps, and OTP auth into production. Right now I split my time between
      shipping compliance-heavy enterprise features and leveling up on AI-integrated tooling
      and Web/Android application security.
    </p>
  </section>

  <section id="stack">
    <div class="section-label">02 — toolbox</div>
    <h2>Tech Stack</h2>

    <div class="skill-group">
      <div class="skill-group-title">frontend</div>
      <div class="tags">
        <span class="tag">React (Vite)</span>
        <span class="tag">JavaScript</span>
        <span class="tag">HTML</span>
        <span class="tag">CSS</span>
        <span class="tag">Bootstrap</span>
      </div>
    </div>

    <div class="skill-group">
      <div class="skill-group-title">backend</div>
      <div class="tags">
        <span class="tag">Python</span>
        <span class="tag">Django</span>
        <span class="tag">Flask</span>
      </div>
    </div>

    <div class="skill-group">
      <div class="skill-group-title">mobile</div>
      <div class="tags">
        <span class="tag">Android (Java)</span>
        <span class="tag">Kotlin</span>
        <span class="tag">Android SDK</span>
        <span class="tag">Volley</span>
        <span class="tag">Glide</span>
      </div>
    </div>

    <div class="skill-group">
      <div class="skill-group-title">database</div>
      <div class="tags">
        <span class="tag">SQL</span>
      </div>
    </div>

    <div class="skill-group">
      <div class="skill-group-title">tools & cloud</div>
      <div class="tags">
        <span class="tag">Git</span>
        <span class="tag">AWS</span>
        <span class="tag">Android Studio</span>
        <span class="tag">VS Code</span>
        <span class="tag">Figma</span>
      </div>
    </div>

    <div class="skill-group">
      <div class="skill-group-title">security — learning</div>
      <div class="tags">
        <span class="tag">Web Pentesting</span>
        <span class="tag">Android Pentesting</span>
        <span class="tag">Burp Suite</span>
      </div>
    </div>
  </section>

  <section id="experience">
    <div class="section-label">03 — log</div>
    <h2>Experience</h2>

    <div class="commit">
      <div class="commit-rail">
        <div class="commit-dot"></div>
        <div class="commit-line"></div>
      </div>
      <div class="commit-content">
        <div class="commit-hash">HEAD → main</div>
        <div class="commit-role">Software Engineer, Station-S</div>
        <div class="commit-meta">Nov 2024 – Present · Sricity, India</div>
        <ul class="commit-body">
          <li>Sole Android developer on the team, owning mobile feature design and development end-to-end.</li>
          <li>Built scalable React.js frontends for enterprise products FACT.Safe and FACT.Inc — dynamic forms, dashboards, document management workflows.</li>
          <li>Contributed to FACT.Hub, a centralized Django backend connecting all FACT products, covering API development and analytics integration.</li>
          <li>Integrated payment gateways, OTP-based authentication, and location services.</li>
          <li>Delivered compliance-focused modules spanning GST, HR, Accounting, and Legal workflows.</li>
          <li>Collaborated on AWS-based deployment infrastructure across dev, test, and production environments.</li>
        </ul>
      </div>
    </div>

    <div class="commit">
      <div class="commit-rail">
        <div class="commit-dot" style="background:var(--teal);"></div>
        <div class="commit-line"></div>
      </div>
      <div class="commit-content">
        <div class="commit-hash">a3f0d1c</div>
        <div class="commit-role">Software Developer, Ontropi</div>
        <div class="commit-meta">Oct 2022 – Oct 2024 · Hyderabad, India</div>
        <ul class="commit-body">
          <li>Independently handled feature development, UI implementation, API integration, and bug fixing across mobile and web.</li>
          <li>Built interactive engagement apps — Quiz, Tambola, Crossword, and event-based modules.</li>
          <li>Developed JaMa DigiFarms, an Android app with Google Maps integration for farm location tracking, as sole mobile developer.</li>
          <li>Built a Discovery platform connecting investors and entrepreneurs.</li>
          <li>Integrated Razorpay for secure online transactions; implemented WebView bridges for consistent UI/UX.</li>
          <li>Optimized networking/performance with Volley and Glide; structured ticket-management workflows.</li>
        </ul>
      </div>
    </div>

    <div class="commit">
      <div class="commit-rail">
        <div class="commit-dot" style="background:var(--text-muted);"></div>
      </div>
      <div class="commit-content">
        <div class="commit-hash">7e21b0a</div>
        <div class="commit-role">Software Development Intern, LifeCykul</div>
        <div class="commit-meta">Jul 2022 – Sep 2022 · Hyderabad, India</div>
        <ul class="commit-body">
          <li>Contributed to Cusuma, a customer-support ticketing app — built Android features for ticket assignment, tracking, and status updates.</li>
          <li>Implemented admin workflows for ticket assignment, resolution tracking, and escalation.</li>
          <li>Built Android frontend features and supported backend API development with Python and Django.</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="projects">
    <div class="section-label">04 — build log</div>
    <h2>Key Projects</h2>

    <div class="projects-grid">
      <div class="project-card">
        <div class="project-name">FACT.Safe</div>
        <div class="project-stack">React · Encryption · OTP</div>
        <div class="project-desc">Secure digital vault for sensitive data with encryption and OTP-based access, plus compliance-focused document workflows.</div>
      </div>
      <div class="project-card">
        <div class="project-name">FACT.Inc</div>
        <div class="project-stack">React</div>
        <div class="project-desc">Reusable frontend modules powering structured data and information flow across organizations.</div>
      </div>
      <div class="project-card">
        <div class="project-name">JaMa DigiFarms</div>
        <div class="project-stack">Android · Google Maps · Razorpay</div>
        <div class="project-desc">Solo-built Android app for farm location tracking, with Razorpay payments and Volley/Glide-optimized networking.</div>
      </div>
      <div class="project-card">
        <div class="project-name">Campus Life</div>
        <div class="project-stack">Android</div>
        <div class="project-desc">Student engagement platform managing campus events, class schedules, notifications, and quizzes.</div>
      </div>
      <div class="project-card">
        <div class="project-name">AI Interview Platform</div>
        <div class="project-stack">React · Django · Gemini API</div>
        <div class="project-desc">AI-powered interview system with dynamic question generation, MCQ/voice/descriptive rounds, and scoring logic.</div>
      </div>
      <div class="project-card">
        <div class="project-name">OCR Data Extraction</div>
        <div class="project-stack">EasyOCR · OpenCV · PyMuPDF</div>
        <div class="project-desc">Pipeline for extracting structured data from documents using computer vision and OCR.</div>
      </div>
    </div>

    <div class="extra-list">
      <div><span>Book Website</span> — responsive React frontend for browsing and discovering books.</div>
      <div><span>Weather Reporting App</span> — built using web scraping.</div>
      <div><span>Astrology Chatbot</span> — built in Python.</div>
    </div>
  </section>

  <section id="education">
    <div class="section-label">05 — education</div>
    <h2>Education</h2>
    <div class="edu-item">
      <span class="edu-name">Bachelor of Computer Applications (BCA)</span>
      <span class="edu-school">KLU University</span>
    </div>
    <div class="edu-item">
      <span class="edu-name">Intermediate (MEC)</span>
      <span class="edu-school">Sri Chaitanya Junior College</span>
    </div>
    <div class="edu-item">
      <span class="edu-name">Secondary School Certificate (SSC)</span>
      <span class="edu-school">Heal Paradise High School</span>
    </div>
  </section>

  <footer id="contact">
    <div class="section-label" style="justify-content:center; display:block;">06 — contact</div>
    <h2>Let's build something</h2>
    <p class="about-text" style="margin:0 auto;">Open to full-stack, Android, and security-focused opportunities.</p>
    <div class="contact-links">
      <a class="btn primary" href="mailto:vijayaneduri70@gmail.com">vijayaneduri70@gmail.com</a>
      <a class="btn" href="https://linkedin.com/in/vijayaneduri" target="_blank" rel="noopener">linkedin.com/in/vijayaneduri</a>
      <a class="btn" href="tel:+919493561677">+91 94935 61677</a>
    </div>
    <div class="footer-note">exit 0 — thanks for reading</div>
  </footer>

</main>

</body>
</html>
