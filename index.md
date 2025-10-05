<!doctype html>
<html lang="en">
<head>
  <!-- Meta -->
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>OrbitDocs — Documentation Cloud Platform</title>
  <meta name="description" content="OrbitDocs is a cloud-native documentation platform: GitHub-first workflows, versioning, instant search, and AI-assisted authoring." />
  <meta name="theme-color" content="#0b5cff" />
  <meta property="og:title" content="OrbitDocs — Documentation Cloud Platform" />
  <meta property="og:description" content="Spin up world-class docs with zero friction. Git-native, secure, blazing fast." />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="data:image/svg+xml;utf8,<?xml version='1.0' encoding='UTF-8'?><svg xmlns='http://www.w3.org/2000/svg' width='1200' height='630'><rect width='100%' height='100%' fill='%230b5cff'/><text x='50%' y='50%' fill='white' font-size='72' font-family='Arial,Helvetica,sans-serif' text-anchor='middle' dominant-baseline='middle'>OrbitDocs</text></svg>" />

  <!-- Favicon (data URI) -->
  <link rel="icon" href="data:image/svg+xml;utf8,<?xml version='1.0' encoding='UTF-8'?><svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'><defs><linearGradient id='g' x1='0' x2='1' y1='0' y2='1'><stop stop-color='%230b5cff'/><stop offset='1' stop-color='%233d8bff'/></linearGradient></defs><rect width='64' height='64' rx='12' fill='url(%23g)'/><path d='M16 22h20a8 8 0 110 16H16' fill='none' stroke='white' stroke-width='4' stroke-linecap='round'/><circle cx='16' cy='30' r='3' fill='white'/></svg>">

  <!-- Styles -->
  <style>
    /* CSS Reset (trimmed) */
    *,*::before,*::after{box-sizing:border-box}
    html,body{margin:0;padding:0}
    img{max-width:100%;display:block}
    a{color:inherit}

    :root{
      --bg: #0b0d12;
      --bg-soft:#0f131b;
      --surface:#131826;
      --text:#e8eefc;
      --muted:#aab7d4;
      --link:#6aa2ff;
      --brand:#0b5cff;
      --brand-2:#3d8bff;
      --ok:#16a34a;
      --warn:#eab308;
      --danger:#ef4444;
      --shadow: 0 10px 30px rgba(0,0,0,.25);
      --radius: 12px;
      --font: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
      --code: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
    }
    @media (prefers-color-scheme: light) {
      :root{ --bg:#f6f8fd; --bg-soft:#eef3ff; --surface:#ffffff; --text:#0c1222; --muted:#425676; --link:#0b5cff; }
    }
    html.dark { --bg:#0b0d12; --bg-soft:#0f131b; --surface:#131826; --text:#e8eefc; --muted:#aab7d4; --link:#6aa2ff; }

    body{
      font-family:var(--font);
      background: var(--bg);
      color: var(--text);
      line-height:1.55;
    }

    /* Layout */
    .skip-link{position:absolute;left:-9999px;top:auto;width:1px;height:1px;overflow:hidden}
    .skip-link:focus{position:static;width:auto;height:auto;padding:.5rem 1rem;background:var(--brand);color:white;border-radius:8px;margin:.5rem}

    header{
      position:sticky;top:0;z-index:50;
      backdrop-filter:saturate(1.2) blur(8px);
      background: color-mix(in oklab, var(--bg) 70%, transparent);
      border-bottom:1px solid color-mix(in oklab, var(--surface) 70%, var(--bg));
    }
    .nav{
      max-width:1200px;margin:0 auto;padding:.75rem 1rem;display:flex;align-items:center;gap:1rem;
    }
    .brand{display:flex;align-items:center;gap:.6rem;font-weight:800;letter-spacing:.2px}
    .brand-logo{width:28px;height:28px;border-radius:8px;background:linear-gradient(135deg,var(--brand),var(--brand-2));box-shadow:var(--shadow)}
    .nav a{padding:.4rem .7rem;border-radius:8px;text-decoration:none;color:var(--muted)}
    .nav a[aria-current="page"]{color:var(--text);background:color-mix(in oklab, var(--surface) 70%, transparent)}
    .spacer{flex:1}
    .cta{background:linear-gradient(135deg,var(--brand),var(--brand-2));color:white;padding:.55rem .9rem;border-radius:10px;font-weight:700}
    .ghost{border:1px solid color-mix(in oklab, var(--brand) 40%, var(--surface)); color:var(--link); border-radius:10px}
    .theme-toggle{border:1px solid color-mix(in oklab, var(--surface) 60%, var(--bg));padding:.45rem .7rem;border-radius:10px;cursor:pointer;background:var(--surface);color:var(--text)}

    .wrap{max-width:1200px;margin:0 auto;padding:1rem}
    .hero{display:grid;grid-template-columns:1.2fr .8fr;gap:2rem;align-items:center;padding:2.2rem 0}
    .hero h1{font-size:clamp(2rem,4vw,3.2rem);line-height:1.1;margin:0 0 .75rem}
    .hero p{color:var(--muted);font-size:1.05rem}
    .hero .actions{display:flex;gap:.75rem;flex-wrap:wrap;margin-top:1.25rem}
    .card{background:var(--surface);border:1px solid color-mix(in oklab, var(--surface) 70%, var(--bg));border-radius:var(--radius);box-shadow:var(--shadow)}
    .card-pad{padding:1rem}
    .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem}
    .grid-2{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem}
    @media (max-width:960px){ .hero{grid-template-columns:1fr} .grid-3{grid-template-columns:1fr} .grid-2{grid-template-columns:1fr} }
    .kpi{display:flex;align-items:center;gap:.75rem}
    .kpi .dot{width:10px;height:10px;border-radius:999px;background:var(--ok);box-shadow:0 0 0 4px color-mix(in oklab, var(--ok) 20%, transparent)}
    .muted{color:var(--muted)}
    .section{padding:1.25rem 0}
    .section h2{margin:.2rem 0 0.6rem;font-size:1.6rem}
    .badge{font-size:.75rem;padding:.2rem .45rem;border-radius:999px;background:color-mix(in oklab, var(--brand) 25%, var(--surface));color:var(--link);border:1px solid color-mix(in oklab, var(--brand) 35%, var(--surface))}
    .list{display:grid;gap:.4rem}
    .list li{padding:.4rem .6rem;border-radius:8px}
    .list li:hover{background:color-mix(in oklab, var(--surface) 60%, var(--bg))}

    /* Docs layout */
    .docs{display:grid;grid-template-columns:260px 1fr;gap:1rem}
    @media (max-width:1000px){ .docs{grid-template-columns:1fr} }
    .sidebar{position:sticky;top:64px;align-self:start;max-height:calc(100svh - 80px);overflow:auto;border:1px solid color-mix(in oklab, var(--surface) 70%, var(--bg));border-radius:var(--radius);background:var(--surface)}
    .sidebar h3{padding:.9rem 1rem;margin:0;border-bottom:1px solid color-mix(in oklab, var(--surface) 70%, var(--bg))}
    .side-links{list-style:none;margin:0;padding:.5rem}
    .side-links a{display:block;padding:.45rem .6rem;border-radius:8px;color:var(--muted);text-decoration:none}
    .side-links a.active{background:color-mix(in oklab, var(--brand) 18%, var(--surface));color:var(--text)}
    .search{display:flex;gap:.5rem;padding:.5rem}
    .search input{flex:1;padding:.55rem .7rem;border-radius:8px;border:1px solid color-mix(in oklab, var(--surface) 65%, var(--bg));background:var(--bg);color:var(--text)}
    .search button{border:1px solid color-mix(in oklab, var(--surface) 60%, var(--bg));border-radius:8px;background:var(--surface);color:var(--text);padding:.55rem .7rem;cursor:pointer}
    .doc-body{padding:1rem;border:1px solid color-mix(in oklab, var(--surface) 70%, var(--bg));border-radius:var(--radius);background:var(--surface)}
    .doc-body h1{margin-top:0}
    .prose p{color:var(--muted)}
    .prose code{font-family:var(--code);padding:.1rem .3rem;border-radius:6px;background:color-mix(in oklab, var(--surface) 60%, var(--bg));border:1px solid color-mix(in oklab, var(--surface) 55%, var(--bg))}
    pre{background:color-mix(in oklab, var(--surface) 60%, var(--bg));border:1px solid color-mix(in oklab, var(--surface) 55%, var(--bg));padding:1rem;border-radius:10px;overflow:auto}
    pre code{font-family:var(--code);font-size:.92rem}

    /* Pricing */
    .price{display:flex;align-items:baseline;gap:.25rem}
    .price .amt{font-size:2rem;font-weight:800}
    .price .unit{color:var(--muted)}
    .plan ul{margin:0;padding-left:1.1rem}
    .plan li{margin:.35rem 0}

    /* Footer */
    footer{border-top:1px solid color-mix(in oklab, var(--surface) 70%, var(--bg));margin-top:2rem}
    .foot{max-width:1200px;margin:0 auto;padding:1rem;color:var(--muted);font-size:.95rem;display:flex;flex-wrap:wrap;gap:.75rem;align-items:center;justify-content:space-between}
    .foot a{color:var(--link)}
  </style>
</head>
<body>
  <a href="#main" class="skip-link">Skip to content</a>
  <header role="banner" aria-label="Primary">
    <nav class="nav" aria-label="Top">
      <div class="brand">
        <div class="brand-logo" aria-hidden="true"></div>
        <a href="#/" class="brand-name" aria-current="page">OrbitDocs</a>
        <span class="badge">Docs Cloud</span>
      </div>
      <a href="#/docs">Docs</a>
      <a href="#/how-it-works">How it works</a>
      <a href="#/pricing">Pricing</a>
      <a href="#/blog">Blog</a>
      <div class="spacer"></div>
      <button class="theme-toggle" id="themeToggle" aria-label="Toggle theme">☾</button>
      <a href="#/get-started" class="cta">Get started</a>
      <a href="#/contact" class="ghost" style="padding:.55rem .9rem">Contact sales</a>
    </nav>
  </header>

  <main id="main" class="wrap" tabindex="-1">
    <!-- HERO / HOME -->
    <section id="home" class="hero" data-route="/">
      <div>
        <h1>Spin up world-class docs in hours, not months.</h1>
        <p>
          OrbitDocs is a cloud-native documentation platform built for speed, governance, and delightful reading.
          GitHub-first workflows, versioned releases, instant search, and AI-assisted authoring, all out of the box.
        </p>
        <div class="actions">
          <a class="cta" href="#/get-started">Get started — free</a>
          <a class="ghost" href="#/how-it-works">See how it works</a>
          <a class="ghost" href="#/pricing">View pricing</a>
        </div>
        <div class="section">
          <div class="grid-3">
            <div class="card card-pad">
              <div class="kpi"><span class="dot"></span><strong>Git-native workflow</strong></div>
              <p class="muted">PR-based edits, CI checks, and automatic previews. Your source of truth stays in GitHub.</p>
            </div>
            <div class="card card-pad">
              <div class="kpi"><span class="dot"></span><strong>Versioned releases</strong></div>
              <p class="muted">Cut stable releases on launch day. Keep legacy docs live without breaking SEO.</p>
            </div>
            <div class="card card-pad">
              <div class="kpi"><span class="dot"></span><strong>AI assist</strong></div>
              <p class="muted">Lint for clarity, generate snippets, and auto-file issues for broken links or regressions.</p>
            </div>
          </div>
        </div>
      </div>
      <div>
        <div class="card card-pad">
          <h3 style="margin-top:0">Why readers love it</h3>
          <ul class="list">
            <li>Legible typography, wide code blocks, accessible contrast</li>
            <li>Keyboard-friendly navigation &amp; instant search</li>
            <li>Dark/light mode that remembers your preference</li>
            <li>Mobile-first layout that scales beautifully</li>
          </ul>
        </div>
        <div class="card card-pad" style="margin-top:1rem">
          <h3 style="margin-top:0">Why teams adopt it</h3>
          <ul class="list">
            <li>Zero-config hosting &amp; CDN</li>
            <li>Role-based access &amp; SSO (SAML/OIDC)</li>
            <li>Structured release flows &amp; changelogs</li>
            <li>Built-in SEO &amp; analytics hooks</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- HOW IT WORKS -->
    <section class="section" data-route="/how-it-works" hidden>
      <h2>How it works</h2>
      <div class="grid-3">
        <div class="card card-pad">
          <h3>1) Connect your repo</h3>
          <p class="muted">Point OrbitDocs at your GitHub repository. We auto-import Markdown, OpenAPI/Swagger, and code samples.</p>
          <pre><code># one-time GitHub App install
Settings → Integrations → Install OrbitDocs
# we sync /docs, /openapi, /guides</code></pre>
        </div>
        <div class="card card-pad">
          <h3>2) Ship a version</h3>
          <p class="muted">Create a release branch (e.g., <code>release-1.4</code>). We build versioned docs and maintain a stable URL for SEO.</p>
          <pre><code>git checkout -b release-1.4
git push origin release-1.4
# CI builds and publishes /v/1.4 + /stable</code></pre>
        </div>
        <div class="card card-pad">
          <h3>3) Automate quality</h3>
          <p class="muted">Optional AI checks: readability, broken links, API drift, and snippet freshness. Fail CI when standards slip.</p>
          <pre><code>orbitscan check --readability --links --api-drift
# exit 1 if thresholds exceeded</code></pre>
        </div>
      </div>
      <div class="card card-pad" style="margin-top:1rem">
        <h3>Architecture at a glance</h3>
        <p class="muted">Edge-rendered pages, static assets on CDN, search index built at publish, and optional AI agent wired to your repo.</p>
        <ul class="list">
          <li>Content → Markdown/MDX, OpenAPI, images</li>
          <li>CI → Linting, tests, linkcheck, index build</li>
          <li>CDN → Atomic deploys &amp; rollbacks</li>
          <li>Auth → SSO for private docs, roles for editors</li>
        </ul>
      </div>
    </section>

    <!-- DOCS -->
    <section class="section" data-route="/docs" hidden>
      <div class="docs">
        <aside class="sidebar" aria-label="Documentation sidebar">
          <h3 style="margin:0">Documentation</h3>
          <div class="search" role="search">
            <input id="searchInput" type="search" placeholder="Search docs…" aria-label="Search docs">
            <button id="clearSearch" aria-label="Clear search">✕</button>
          </div>
          <ul class="side-links" id="navLinks"></ul>
        </aside>
        <article class="doc-body">
          <div id="docContent" class="prose"></div>
        </article>
      </div>
    </section>

    <!-- PRICING -->
    <section class="section" data-route="/pricing" hidden>
      <h2>Pricing</h2>
      <p class="muted">Transparent, value-based pricing. Start free. Scale as you grow.</p>
      <div class="grid-3">
        <div class="card card-pad plan">
          <h3>Starter</h3>
          <div class="price"><span class="amt">£0</span><span class="unit">/mo</span></div>
          <p class="muted">For individuals and small teams.</p>
          <ul>
            <li>1 project, community support</li>
            <li>Unlimited readers</li>
            <li>Basic search &amp; analytics</li>
          </ul>
          <div class="actions" style="margin-top:.75rem">
            <a class="cta" href="#/get-started">Get started</a>
          </div>
        </div>
        <div class="card card-pad plan">
          <h3>Growth</h3>
          <div class="price"><span class="amt">£99</span><span class="unit">/mo</span></div>
          <p class="muted">For product teams shipping fast.</p>
          <ul>
            <li>Up to 5 projects, custom domain</li>
            <li>Versioned releases</li>
            <li>Role-based access &amp; SSO</li>
          </ul>
          <div class="actions" style="margin-top:.75rem">
            <a class="cta" href="#/get-started">Start 14-day trial</a>
          </div>
        </div>
        <div class="card card-pad plan">
          <h3>Enterprise</h3>
          <div class="price"><span class="amt">Custom</span></div>
          <p class="muted">For regulated and global orgs.</p>
          <ul>
            <li>Private cloud/VPC &amp; SAML</li>
            <li>Audit logs &amp; compliance</li>
            <li>Dedicated support &amp; SLAs</li>
          </ul>
          <div class="actions" style="margin-top:.75rem">
            <a class="ghost" href="#/contact">Contact sales</a>
          </div>
        </div>
      </div>
      <p class="muted" style="margin-top:.6rem">All plans include CDN, SSL, instant rollbacks, and basic monitoring.</p>
    </section>

    <!-- GET STARTED (CTA) -->
    <section class="section" data-route="/get-started" hidden>
      <h2>Get started</h2>
      <div class="grid-2">
        <div class="card card-pad">
          <h3>Kick the tyres locally</h3>
          <p class="muted">Try the developer experience in minutes.</p>
          <pre><code>npx orbitdocs@latest init my-docs
cd my-docs
npm run dev  # http://localhost:5173</code></pre>
        </div>
        <div class="card card-pad">
          <h3>Connect GitHub</h3>
          <p class="muted">Point to your repo; we’ll build previews on each PR.</p>
          <pre><code># in OrbitDocs dashboard
Projects → New → Connect GitHub → Select /docs path
# add reviewers, branch protections, and CI checks</code></pre>
        </div>
      </div>
      <div class="card card-pad" style="margin-top:1rem">
        <h3>Next steps</h3>
        <ul class="list">
          <li><a href="#/docs/getting-started">Read: Getting Started</a></li>
          <li><a href="#/pricing">Pick a plan</a></li>
          <li><a href="#/contact">Talk to sales</a></li>
        </ul>
      </div>
    </section>

    <!-- CONTACT -->
    <section class="section" data-route="/contact" hidden>
      <h2>Contact sales</h2>
      <div class="grid-2">
        <div class="card card-pad">
          <form onsubmit="event.preventDefault(); alert('Thanks! We will be in touch.');">
            <label>Name<br><input required type="text" style="width:100%;padding:.55rem;border-radius:8px;border:1px solid color-mix(in oklab, var(--surface) 65%, var(--bg));background:var(--bg);color:var(--text)"></label><br><br>
            <label>Email<br><input required type="email" style="width:100%;padding:.55rem;border-radius:8px;border:1px solid color-mix(in oklab, var(--surface) 65%, var(--bg));background:var(--bg);color:var(--text)"></label><br><br>
            <label>Message<br><textarea rows="4" style="width:100%;padding:.55rem;border-radius:8px;border:1px solid color-mix(in oklab, var(--surface) 65%, var(--bg));background:var(--bg);color:var(--text)"></textarea></label><br><br>
            <button class="cta" type="submit">Request demo</button>
          </form>
        </div>
        <div class="card card-pad">
          <h3>What to expect</h3>
          <p class="muted">A 30-minute discovery to map your content, governance needs, and release flow. We’ll propose a rollout plan and success metrics.</p>
        </div>
      </div>
    </section>

    <!-- BLOG (placeholder) -->
    <section class="section" data-route="/blog" hidden>
      <h2>Blog</h2>
      <p class="muted">Coming soon — changelogs, best practices, and deep dives.</p>
      <div class="grid-2">
        <div class="card card-pad">
          <h3>Documentation Design System 2025</h3>
          <p class="muted">Typography, spacing, and color decisions that improve time-on-page by ~12%.</p>
          <a class="ghost" href="#/docs/design-system">Read design system</a>
        </div>
        <div class="card card-pad">
          <h3>Versioned Releases Without SEO Pain</h3>
          <p class="muted">How to keep <code>/stable</code> canonical while preserving <code>/v/x.y</code> history.</p>
          <a class="ghost" href="#/docs/versioning">Read guide</a>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer>
      <div class="foot">
        <div>© <span id="year"></span> OrbitDocs</div>
        <div>
          <a href="#/docs">Docs</a> ·
          <a href="#/how-it-works">How it works</a> ·
          <a href="#/pricing">Pricing</a> ·
          <a href="#/contact">Contact</a>
        </div>
      </div>
    </footer>
  </main>

  <!-- Client-side docs content + router + search -->
  <script>
    // --- Theme persistence
    const root = document.documentElement;
    const userPref = localStorage.getItem('theme');
    if(userPref){ root.classList.toggle('dark', userPref === 'dark'); }
    document.getElementById('themeToggle').addEventListener('click', () => {
      const isDark = root.classList.toggle('dark');
      localStorage.setItem('theme', isDark ? 'dark' : 'light');
    });

    // --- Year
    document.getElementById('year').textContent = new Date().getFullYear();

    // --- Minimal SPA Router (hash-based)
    const routes = Array.from(document.querySelectorAll('[data-route]'));
    function setActiveNav(){
      const path = location.hash.replace('#','') || '/';
      document.querySelectorAll('nav a').forEach(a=>{
        const href = a.getAttribute('href');
        const match = href && href.startsWith('#/') ? href.slice(1) === path : href==='#/';
        a.setAttribute('aria-current', (href && href.slice(1)===path) ? 'page' : null);
      });
    }
    function renderRoute(){
      const path = location.hash.replace('#','') || '/';
      routes.forEach(sec=>{
        sec.hidden = sec.getAttribute('data-route') !== path;
      });
      setActiveNav();
      if(path.startsWith('/docs')){
        // load default doc if none
        const parts = path.split('/').filter(Boolean);
        const slug = parts[2] || 'getting-started';
        renderDoc(slug);
      }
      // focus main for a11y
      document.getElementById('main').focus({preventScroll:true});
    }
    window.addEventListener('hashchange', renderRoute);
    window.addEventListener('load', renderRoute);

    // --- Demo docs content (editable)
    const DOCS = [
      { slug:'getting-started', title:'Getting Started', body: `
        <p>Welcome to OrbitDocs. This guide helps you ship a high-quality docs site in minutes.</p>
        <ol>
          <li>Connect your GitHub repository.</li>
          <li>Import content from <code>/docs</code> and <code>/openapi</code>.</li>
          <li>Publish a version and send your readers the <code>/stable</code> URL.</li>
        </ol>
        <h2>Local quickstart</h2>
        <pre><code>npx orbitdocs@latest init my-docs
cd my-docs
npm run dev</code></pre>
      `},
      { slug:'design-system', title:'Design System for Docs', body: `
        <p>Readable docs are a product. We optimise for scan-ability, rhythm, and contrast.</p>
        <ul>
          <li>Font stack: system sans; code: monospace; line length: ~72ch</li>
          <li>Headings spaced 1.2–1.6× body, consistent vertical rhythm</li>
          <li>Code blocks with generous padding and horizontal scroll</li>
          <li>Dark/light themes with accessible contrast ratios</li>
        </ul>
        <h2>Code blocks</h2>
        <pre><code>// Example: fetch a widget
fetch('/api/widgets/42')
  .then(r => r.json())
  .then(console.log)</code></pre>
      `},
      { slug:'versioning', title:'Versioning Strategy', body: `
        <p>Use release branches (<code>release-x.y</code>) and maintain <code>/stable</code> as canonical.</p>
        <ul>
          <li><code>/v/1.2</code> → locked, historical docs</li>
          <li><code>/stable</code> → redirects to the newest stable version</li>
          <li>Search index includes stable and latest two versions</li>
        </ul>
      `},
      { slug:'api-reference', title:'API Reference (OpenAPI)', body: `
        <p>Drop your <code>openapi.yaml</code> into <code>/openapi</code>. We generate reference pages and SDK snippets.</p>
        <pre><code>paths:
  /v1/widgets:
    get:
      summary: List widgets
      responses:
        '200':
          description: OK</code></pre>
      `},
      { slug:'governance', title:'Governance & Quality', body: `
        <p>Enable AI linting to guard tone, structure, and link integrity. Fail CI on threshold breaches.</p>
        <pre><code>orbitscan check --readability 60 --links --snippets --no-passive-voice</code></pre>
      `}
    ];

    // --- Build sidebar
    const navEl = document.getElementById('navLinks');
    function buildSidebar(list=DOCS){
      navEl.innerHTML = '';
      list.forEach(d=>{
        const li = document.createElement('li');
        const a = document.createElement('a');
        a.href = '#/docs/'+d.slug;
        a.textContent = d.title;
        if(location.hash.includes(d.slug)) a.classList.add('active');
        a.addEventListener('click', ()=>{
          document.querySelectorAll('.side-links a').forEach(x=>x.classList.remove('active'));
          a.classList.add('active');
        });
        li.appendChild(a);
        navEl.appendChild(li);
      });
    }
    buildSidebar();

    // --- Render doc
    function renderDoc(slug){
      const doc = DOCS.find(d=>d.slug===slug) || DOCS[0];
      const el = document.getElementById('docContent');
      el.innerHTML = `<h1>${doc.title}</h1>${doc.body}`;
      // highlight active in sidebar
      document.querySelectorAll('.side-links a').forEach(a=>{
        a.classList.toggle('active', a.getAttribute('href') === '#/docs/'+doc.slug);
      });
    }

    // --- Client-side search (very small, naive full-text)
    const input = document.getElementById('searchInput');
    const clearBtn = document.getElementById('clearSearch');
    if(input){
      input.addEventListener('input', ()=>{
        const q = input.value.trim().toLowerCase();
        if(!q){ buildSidebar(); return; }
        const filtered = DOCS.filter(d=> (d.title.toLowerCase().includes(q) || d.body.toLowerCase().includes(q)));
        buildSidebar(filtered.length ? filtered : [{slug:'nope', title:'No results', body:''}]);
      });
      clearBtn.addEventListener('click', ()=>{
        input.value=''; buildSidebar(); input.focus();
      });
    }

    // --- Keyboard shortcuts
    window.addEventListener('keydown', (e)=>{
      // '/' focuses search when in docs
      if(e.key==='/' && location.hash.startsWith('#/docs')){
        e.preventDefault();
        input && input.focus();
      }
      // 't' toggles theme
      if(e.key.toLowerCase()==='t'){ document.getElementById('themeToggle').click(); }
    });
  </script>
</body>
</html>
