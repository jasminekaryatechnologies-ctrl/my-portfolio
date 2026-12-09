<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Jasmine Portfolio</title>
<meta name="description" content="Personal portfolio website of Jasmine, an SEO, AEO and GEO focused digital marketing executive. Shows skills, selected work such as site audits, FAQ schema, local SEO pages and content, experience, education and contact details.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap">
<style>
/* Layout: one-page portfolio. Header styled like a search result + AI answer panel, then expertise, AEO/GEO focus, work cards, experience, education, contact. */
:root{
  --bg:#f4f6fa; --surface:#ffffff; --fg:#111a2c; --muted:#556079; --line:#dde3ee;
  --accent:#2d56e0; --accent2:#0b86a3; --accent-ink:#ffffff; --accent-soft:#e6ecff; --mark:#ffe58a;
  --display:'Bricolage Grotesque','Segoe UI',system-ui,sans-serif;
  --body:'IBM Plex Sans','Segoe UI',system-ui,sans-serif;
  --mono:'IBM Plex Mono',ui-monospace,Menlo,Consolas,monospace;
  color-scheme:light;
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#0c1220; --surface:#141c2f; --fg:#eaeef8; --muted:#9aa6c0; --line:#26314b;
  --accent:#7d9bff; --accent2:#4fd0e0; --accent-ink:#0c1220; --accent-soft:#1d2a4d; --mark:#6b5a12; color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#0c1220; --surface:#141c2f; --fg:#eaeef8; --muted:#9aa6c0; --line:#26314b;
  --accent:#7d9bff; --accent2:#4fd0e0; --accent-ink:#0c1220; --accent-soft:#1d2a4d; --mark:#6b5a12; color-scheme:dark}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--fg);font:400 16px/1.6 var(--body);padding-block:0}
img{max-width:100%}
a{color:var(--accent)}
a:focus-visible,button:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.wrap{max-width:1040px;margin:0 auto;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
h1,h2,h3{font-family:var(--display);line-height:1.1;text-wrap:balance;margin:0}
h2{font-size:clamp(1.7rem,4vw,2.3rem);letter-spacing:-.01em}
h3{font-size:1.15rem}
p{margin:0}
.label{font:500 .75rem/1 var(--mono);letter-spacing:.12em;text-transform:uppercase;color:var(--muted)}
section{padding-block:56px}
.head{display:flex;flex-direction:column;gap:10px;margin-bottom:28px;max-width:640px}
.head p{color:var(--muted)}

/* nav */
nav{border-bottom:1px solid var(--line)}
nav .wrap{display:flex;justify-content:space-between;align-items:center;gap:16px;padding-block:14px;flex-wrap:wrap}
.brand{font:700 1.1rem var(--display)}
nav ul{display:flex;gap:18px;list-style:none;margin:0;padding:0;flex-wrap:wrap}
nav a{color:var(--muted);text-decoration:none;font-size:.92rem}
nav a:hover{color:var(--fg)}

/* hero */
.hero{position:relative;isolation:isolate;overflow:hidden}
.hero::before{content:"";position:absolute;inset:-20%;z-index:-1;background:radial-gradient(520px 320px at 18% 25%,color-mix(in srgb,var(--accent) 24%,transparent),transparent 70%),radial-gradient(480px 300px at 82% 35%,color-mix(in srgb,var(--accent2) 22%,transparent),transparent 70%)}
.hero h1{background:linear-gradient(100deg,var(--fg) 0%,var(--accent) 60%,var(--accent2) 100%);-webkit-background-clip:text;background-clip:text;color:transparent;padding-bottom:.06em}
.panel .big{background:linear-gradient(100deg,var(--accent),var(--accent2));-webkit-background-clip:text;background-clip:text;color:transparent}
.tile,.card,.panel{transition:transform .22s ease,box-shadow .22s ease,border-color .22s ease}
.tile:hover,.card:hover,.panel:hover{transform:translateY(-4px);border-color:var(--accent);box-shadow:0 12px 28px -14px color-mix(in srgb,var(--accent) 45%,transparent)}
.chip{transition:background .2s,border-color .2s}.chip:hover{border-color:var(--accent);background:var(--accent-soft)}
.bar span{border-right:2px solid transparent}
.hero-grid{display:grid;grid-template-columns:1.1fr 1fr;gap:40px;padding-block:56px 40px;align-items:center}
.hero h1{font-size:clamp(2.6rem,7vw,4.4rem);letter-spacing:-.02em;margin:14px 0 16px}
.hero .lede{font-size:1.15rem;color:var(--muted);max-width:34ch}
.hero .lede b{color:var(--fg);font-weight:600;background:linear-gradient(transparent 60%,var(--mark) 60%)}
.cta{display:flex;gap:12px;flex-wrap:wrap;margin-top:24px}
.btn{display:inline-block;padding:11px 20px;border-radius:8px;font-weight:600;text-decoration:none;border:1.5px solid var(--accent)}
.btn.primary{background:linear-gradient(110deg,var(--accent),var(--accent2));color:var(--accent-ink);border-color:transparent}
.btn.ghost{color:var(--accent)}
.serp{min-width:0;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:18px;display:flex;flex-direction:column;gap:14px}
.bar{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:999px;padding:9px 16px;font-size:.9rem;color:var(--fg);min-width:0}
.bar svg{flex:none}
.bar span{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.answer{background:var(--accent-soft);border-radius:10px;padding:14px 16px;display:flex;flex-direction:column;gap:8px;font-size:.93rem}
.answer .label{color:var(--accent)}
.result .url{font:400 .78rem var(--mono);color:var(--muted);overflow-wrap:anywhere}
.result .t{font:600 1.05rem var(--body);color:var(--accent);margin:2px 0}
.result .d{font-size:.88rem;color:var(--muted)}
.cap{font:400 .72rem var(--mono);color:var(--muted)}

/* expertise */
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,280px),1fr));gap:16px}
.tile{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:20px;display:flex;flex-direction:column;gap:8px;min-width:0}
.tile p{color:var(--muted);font-size:.95rem}
.tile .label{color:var(--accent)}

/* AEO GEO */
.focus{background:var(--surface);border-block:1px solid var(--line)}
.two{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.panel{border:1px solid var(--line);border-radius:14px;padding:24px;display:flex;flex-direction:column;gap:12px;min-width:0;background:var(--bg)}
.panel .big{font:700 2.4rem/1 var(--display);color:var(--accent)}
.panel ul{margin:0;padding-left:1.1rem;display:flex;flex-direction:column;gap:6px;color:var(--muted);font-size:.95rem}

/* work */
.work{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,320px),1fr));gap:16px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:22px;display:flex;flex-direction:column;gap:10px;min-width:0}
.card p{color:var(--muted);font-size:.95rem}
.tags{display:flex;gap:6px;flex-wrap:wrap;margin-top:auto;padding-top:6px}
.tag{font:500 .72rem var(--mono);padding:4px 9px;border-radius:999px;background:var(--accent-soft);color:var(--accent)}
.card ul{margin:0;padding-left:1.1rem;color:var(--muted);font-size:.9rem;display:flex;flex-direction:column;gap:4px}

/* Preview all */
.work .card.extra{display:none}
.work.open .card.extra{display:flex}
.preview-wrap{display:flex;justify-content:center;margin-top:28px}
.preview-btn{position:relative;overflow:hidden;display:inline-flex;align-items:center;gap:10px;padding:13px 26px;border-radius:999px;border:0;cursor:pointer;font:600 .95rem var(--body);color:var(--accent-ink);background:linear-gradient(110deg,var(--accent),var(--accent2));box-shadow:0 10px 24px -12px var(--accent)}
.preview-btn:focus-visible{outline:3px solid var(--accent);outline-offset:3px}
.pv-count{font:500 .75rem var(--mono);background:rgba(255,255,255,.25);padding:3px 8px;border-radius:999px}
.pv-arrow{transition:transform .35s ease}
.preview-btn[aria-expanded="true"] .pv-arrow{transform:rotate(180deg)}
.preview-btn[aria-expanded="true"] .pv-count{display:none}
@keyframes pvPop{from{opacity:0;transform:translateY(24px) scale(.96)}to{opacity:1;transform:none}}
@keyframes pvShine{from{transform:translateX(-120%) skewX(-20deg)}to{transform:translateX(320%) skewX(-20deg)}}
@keyframes pvPulse{0%,100%{box-shadow:0 10px 24px -12px var(--accent)}50%{box-shadow:0 14px 34px -8px var(--accent2)}}

/* process */
.steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,170px),1fr));gap:0;border:1px solid var(--line);border-radius:12px;overflow:hidden;background:var(--surface)}
.step{padding:20px;border-right:1px solid var(--line);display:flex;flex-direction:column;gap:6px;min-width:0}
.step:last-child{border-right:0}
.step .n{font:500 .8rem var(--mono);color:var(--accent)}
.step p{color:var(--muted);font-size:.9rem}

/* experience + edu */
.rows{display:flex;flex-direction:column}
.row{display:grid;grid-template-columns:190px 1fr;gap:24px;padding-block:22px;border-top:1px solid var(--line)}
.row:last-child{border-bottom:1px solid var(--line)}
.row .when{color:var(--muted);font-size:.9rem}
.row ul{margin:8px 0 0;padding-left:1.1rem;color:var(--muted);display:flex;flex-direction:column;gap:5px;font-size:.95rem}
.row .who{font-weight:600}

/* tools */
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{border:1px solid var(--line);background:var(--surface);border-radius:8px;padding:7px 13px;font-size:.9rem}

/* contact */
.contact{background:linear-gradient(120deg,var(--accent),var(--accent2));color:var(--accent-ink)}
.contact h2{color:var(--accent-ink)}
.contact p{color:var(--accent-ink);opacity:.9}
.contact-grid{display:flex;flex-direction:column;gap:18px;max-width:640px}
.lines{display:flex;flex-direction:column;gap:8px;font-size:1.05rem}
.lines span,.lines a{color:var(--accent-ink);overflow-wrap:anywhere}
.copy{align-self:flex-start;font:600 .9rem var(--body);padding:9px 16px;border-radius:8px;border:1.5px solid var(--accent-ink);background:transparent;color:var(--accent-ink);cursor:pointer}
footer{padding-block:24px;color:var(--muted);font-size:.85rem}

@media (max-width:820px){
  .hero-grid,.two{grid-template-columns:1fr}
  .row{grid-template-columns:1fr;gap:6px}
  .step{border-right:0;border-bottom:1px solid var(--line)}
  .step:last-child{border-bottom:0}
  section{padding-block:44px}
}
@keyframes fadeUp{from{opacity:0;transform:translateY(18px)}}
@keyframes drift{from{transform:translate3d(-3%,-2%,0) scale(1)}to{transform:translate3d(3%,3%,0) scale(1.08)}}
@keyframes type{from{max-width:0}to{max-width:100%}}
@keyframes caret{0%,100%{border-right-color:transparent}50%{border-right-color:var(--accent)}}
@keyframes rise{from{opacity:0;transform:translateY(26px)}to{opacity:1;transform:none}}
@media (prefers-reduced-motion:no-preference){
  .btn,.copy{transition:transform .15s}.btn:hover,.copy:hover{transform:translateY(-2px)}
  .hero::before{animation:drift 14s ease-in-out infinite alternate}
  .hero-grid>div:first-child>*{animation:fadeUp .7s ease backwards}
  .hero-grid>div:first-child>*:nth-child(2){animation-delay:.1s}
  .hero-grid>div:first-child>*:nth-child(3){animation-delay:.2s}
  .hero-grid>div:first-child>*:nth-child(4){animation-delay:.3s}
  .serp{animation:fadeUp .8s .25s ease backwards}
  .bar span{display:inline-block;animation:type 2.4s steps(38,end) .6s backwards,caret .8s step-end 1.5s 6}
  @supports (animation-timeline:view()){
    .tile,.card:not(.extra),.panel,.step,.row{animation:rise linear backwards;animation-timeline:view();animation-range:entry 0% entry 40%}
  }
  /* Preview all animations */
  .work.open .card.extra{animation:pvPop .6s cubic-bezier(.2,.8,.2,1) backwards;animation-delay:calc(var(--i,0) * 90ms)}
  .preview-btn{animation:pvPulse 2.6s ease-in-out infinite;transition:transform .2s}
  .preview-btn:hover{transform:translateY(-3px)}
  .preview-btn::after{content:"";position:absolute;top:0;bottom:0;left:0;width:30%;background:rgba(255,255,255,.35);animation:pvShine 3s ease-in-out infinite}
  .preview-btn:hover .pv-arrow{transform:translateY(3px)}
  .preview-btn[aria-expanded="true"]:hover .pv-arrow{transform:rotate(180deg) translateY(3px)}
}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <span class="brand">Jasmine</span>
    <ul>
      <li><a href="#expertise">Expertise</a></li>
      <li><a href="#aeo-geo">AEO and GEO</a></li>
      <li><a href="#work">Work</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </div>
</nav>

<header class="hero">
  <div class="wrap hero-grid">
    <div>
      <span class="label">Digital Marketing Enthusiast</span>
      <h1>Jasmine</h1>
      <p class="lede">Connecting <b>creativity</b> with data driven strategies. SEO, AEO and GEO.</p>
      <div class="cta">
        <a class="btn primary" href="#work">See my work</a>
        <a class="btn ghost" href="#contact">Let's collaborate</a>
      </div>
    </div>
    <div class="serp" aria-label="Illustration of a search result">
      <div class="bar">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="M20 20l-4-4"/></svg>
        <span>Jasmine, SEO and digital marketing, Chennai</span>
      </div>
      <div class="answer">
        <span class="label">Answer</span>
        <p>Jasmine is an SEO and digital marketing executive at Karya Technologies, Chennai. She works on technical SEO, on-page and off-page SEO, AEO, keyword research and content.</p>
      </div>
      <div class="result">
        <div class="url">portfolio › jasmine</div>
        <div class="t">Jasmine | SEO, AEO and GEO Portfolio</div>
        <div class="d">Site audits, FAQ schema, local SEO pages and B2B content.</div>
      </div>
      <span class="cap">Illustration of how I optimize pages to be found.</span>
    </div>
  </div>
</header>

<section id="expertise">
  <div class="wrap">
    <div class="head">
      <span class="label">Expertise</span>
      <h2>What I do</h2>
      <p>Search visibility for B2B IT services and software sites, from the code behind a page to the words on it.</p>
    </div>
    <div class="grid">
      <div class="tile"><span class="label">Technical SEO</span><h3>Site health and indexing</h3><p>Website audits, page-speed analysis, sitemaps, Search Console submissions and tag tracking.</p></div>
      <div class="tile"><span class="label">On-page and off-page</span><h3>Pages that rank</h3><p>Meta data, keyword placement, internal structure, backlink and profile submissions.</p></div>
      <div class="tile"><span class="label">Local SEO</span><h3>City-level visibility</h3><p>Location pages for services in US cities, written around local search terms.</p></div>
      <div class="tile"><span class="label">AEO</span><h3>Direct answers</h3><p>FAQ content and FAQ schema so search engines can lift a clear answer from the page.</p></div>
      <div class="tile"><span class="label">GEO</span><h3>Cited by AI tools</h3><p>Answer-first, entity-focused writing that AI search tools can quote with confidence.</p></div>
      <div class="tile"><span class="label">Content and keywords</span><h3>Writing with intent</h3><p>Keyword research and positioning, then blogs, articles and case studies for each page.</p></div>
    </div>
  </div>
</section>

<section class="focus" id="aeo-geo">
  <div class="wrap">
    <div class="head">
      <span class="label">Focus area</span>
      <h2>AEO and GEO, in practice</h2>
      <p>People now get answers from featured snippets, voice assistants and AI chat tools. I structure pages so they are the source of those answers.</p>
    </div>
    <div class="two">
      <div class="panel">
        <span class="big">AEO</span>
        <h3>Answer Engine Optimization</h3>
        <ul>
          <li>Write FAQ question sets from real customer questions</li>
          <li>Add FAQ schema to pages and publish it live</li>
          <li>Open sections with a short, direct answer</li>
          <li>Target featured snippets and People Also Ask boxes</li>
        </ul>
      </div>
      <div class="panel">
        <span class="big">GEO</span>
        <h3>Generative Engine Optimization</h3>
        <ul>
          <li>Name products, services and places clearly so topics are easy to match</li>
          <li>Write complete, sourced-sounding pages that are easy to cite</li>
          <li>Build city and service pages that match local questions</li>
          <li>Keep structure and schema consistent across the site</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section id="work">
  <div class="wrap">
    <div class="head">
      <span class="label">Selected work</span>
      <h2>Projects from the KARYA and KDAPT websites</h2>
      <p>Work done at Karya Technologies for its services site and its KDAPT product site.</p>
    </div>
    <div class="work" id="workGrid">
      <article class="card">
        <span class="label">Technical SEO</span>
        <h3>Website audit and health checks</h3>
        <p>Full audit of both sites, with manual testing, page-speed analysis and URL review, followed by sitemap updates and Google Tag Manager tracking changes.</p>
        <div class="tags"><span class="tag">Search Console</span><span class="tag">Tag Manager</span><span class="tag">PageSpeed Insights</span></div>
      </article>
      <article class="card">
        <span class="label">AEO</span>
        <h3>FAQ schema rollout</h3>
        <p>Wrote the FAQ questions for the KARYA site, inserted FAQ schema and pushed the update to the live server.</p>
        <div class="tags"><span class="tag">FAQ schema</span><span class="tag">Featured snippets</span></div>
      </article>
      <article class="card">
        <span class="label">Local SEO</span>
        <h3>US city service pages</h3>
        <p>Managed IT Services and Power Platform pages written for local search, then converted to HTML for the site.</p>
        <ul><li>Austin, Texas</li><li>Boston</li><li>Denver, Colorado</li><li>Philadelphia</li><li>California</li></ul>
        <div class="tags"><span class="tag">Local keywords</span><span class="tag">HTML</span></div>
      </article>
      <article class="card extra">
        <span class="label">Content</span>
        <h3>Blogs, articles and case studies</h3>
        <ul>
          <li>Why SharePoint Still Powers the Modern Digital Workplace</li>
          <li>Why Power Platform Is the Backbone of Enterprise Automation</li>
          <li>Governance-First SharePoint Implementations</li>
          <li>What Modern Managed Services Should Deliver in 2026</li>
          <li>ERP License Optimization: Strategies for Auditing and Right-Sizing User Access</li>
          <li>Dynamics AX and GP migration case studies</li>
        </ul>
        <div class="tags"><span class="tag">Dynamics 365</span><span class="tag">SharePoint</span><span class="tag">Power Platform</span></div>
      </article>
      <article class="card extra">
        <span class="label">Keywords and ads</span>
        <h3>Keyword research and positioning</h3>
        <p>New keyword research and positioning for Quality Assurance, Business Intelligence, Industry Solutions and Digital Transformation pages, plus negative keywords and broad-match cleanup for Google Ads.</p>
        <div class="tags"><span class="tag">SEMrush</span><span class="tag">Google Ads</span></div>
      </article>
      <article class="card extra">
        <span class="label">Product marketing</span>
        <h3>Marketplace and brand content</h3>
        <p>Azure Marketplace listings for KRMS, KTMS and an AI agent product, KDAPT brochure and website copy, LinkedIn posts and competitor analysis, and Canva case study banners.</p>
        <div class="tags"><span class="tag">Azure Marketplace</span><span class="tag">LinkedIn</span><span class="tag">Canva</span></div>
      </article>
      <article class="card extra">
        <span class="label">Design project</span>
        <h3>A Professional Website Banner Design</h3>
        <p>Designed and implemented a visually appealing, brand-consistent website banner that was responsive and optimized for various devices.</p>
        <div class="tags"><span class="tag">Canva</span><span class="tag">Responsive</span></div>
      </article>
      <article class="card extra">
        <span class="label">Social media optimization</span>
        <h3>Healthcare Profile Optimization and Content Planning</h3>
        <p>Optimized healthcare social media profiles with SEO-friendly names, bios, keywords and links, then planned a content calendar and posted the content to keep engagement consistent and searchable.</p>
        <ul><li>SEO-friendly profile optimization</li><li>Content planning and scheduling</li><li>Posting healthcare content</li></ul>
        <div class="tags"><span class="tag">Profile SEO</span><span class="tag">Content calendar</span><span class="tag">Healthcare</span></div>
      </article>
    </div>
    <div class="preview-wrap">
      <button class="preview-btn" id="previewBtn" type="button" aria-expanded="false" aria-controls="workGrid">
        <span class="pv-text">Preview all</span>
        <span class="pv-count">+5</span>
        <svg class="pv-arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 9l6 6 6-6"/></svg>
      </button>
    </div>
  </div>
</section>

<section>
  <div class="wrap">
    <div class="head">
      <span class="label">Process</span>
      <h2>How I work on a page</h2>
    </div>
    <div class="steps">
      <div class="step"><span class="n">01</span><h3>Audit</h3><p>Check speed, indexing, URLs and tracking.</p></div>
      <div class="step"><span class="n">02</span><h3>Research</h3><p>Find the keywords and questions people search.</p></div>
      <div class="step"><span class="n">03</span><h3>Write</h3><p>Draft answer-first copy with clear headings.</p></div>
      <div class="step"><span class="n">04</span><h3>Implement</h3><p>Add meta data, schema and sitemaps.</p></div>
      <div class="step"><span class="n">05</span><h3>Review</h3><p>Check top interactors and index status each month.</p></div>
    </div>
  </div>
</section>

<section id="experience" class="focus">
  <div class="wrap">
    <div class="head">
      <span class="label">Experience</span>
      <h2>Where I have worked</h2>
    </div>
    <div class="rows">
      <div class="row">
        <div class="when">Karya Technologies<br>Guindy, Chennai</div>
        <div>
          <div class="who">SEO and Digital Marketing Executive</div>
          <ul>
            <li>Managed Karya services website and KDAPT product website.</li>
            <li>Performed AEO, technical SEO, website analysis, on-page and off-page SEO activities.</li>
            <li>Keyword research for AD campaign, and worked on the content part as well.</li>
          </ul>
        </div>
      </div>
      <div class="row">
        <div class="when">ACTE Technologies<br>Velachery, Chennai</div>
        <div>
          <div class="who">SEO Intern</div>
          <ul>
            <li>Managed clients, sourced and conducted keyword research and website audits using SEMrush.</li>
            <li>Created blogs and updated website content in CMS.</li>
            <li>Performed SEO for client websites.</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="wrap">
    <div class="head">
      <span class="label">Toolkit</span>
      <h2>Tools I use</h2>
    </div>
    <div class="chips">
      <span class="chip">Google Search Console</span><span class="chip">Google Analytics</span><span class="chip">Google Tag Manager</span><span class="chip">SEMrush</span><span class="chip">WordPress</span><span class="chip">HTML</span><span class="chip">Canva</span><span class="chip">Microsoft Excel</span><span class="chip">Meta Business Suite</span>
    </div>
  </div>
</section>

<section class="focus">
  <div class="wrap">
    <div class="head">
      <span class="label">Education and learning</span>
      <h2>Background</h2>
    </div>
    <div class="rows">
      <div class="row"><div class="when">Degree</div><div><div class="who">B.E., Electronics and Communication Engineering</div><div style="color:var(--muted)">SA Engineering College · CGPA 8.03</div></div></div>
      <div class="row"><div class="when">Diploma</div><div><div class="who">Computer Application</div><div style="color:var(--muted)">Apollo Computer Education, Avadi · 80%</div></div></div>
      <div class="row"><div class="when">Certifications</div><div><div class="who">Search Engine Optimization · AEO Foundations · On Page Essentials · Digital Marketing Fundamentals</div><div style="color:var(--muted)">SEO Foundations (LinkedIn, Apr 2024) · Digital Marketing Training (Infosys Springboard, Aug 2023)</div></div></div>
      <div class="row"><div class="when">Recognition</div><div><div class="who">2nd rank, Independence Day Art Literary Competition</div><div style="color:var(--muted)">Paper presented at ICICI-2024, Velammal Institute of Technology</div></div></div>
    </div>
  </div>
</section>

<section class="contact" id="contact">
  <div class="wrap">
    <div class="contact-grid">
      <h2>Let's talk about your search visibility</h2>
      <p>Open to SEO, AEO and GEO roles in Chennai and remote.</p>
      <div class="lines">
        <span id="mail">jasminekaryatechnologies@gmail.com</span>
        <span>+91 9344658208</span>
        <a href="https://www.linkedin.com/in/jasmine-i-a7201722b" target="_blank" rel="noopener">LinkedIn profile</a>
      </div>
      <button class="copy" id="copy" type="button">Copy email</button>
    </div>
  </div>
</section>

<footer><div class="wrap">Jasmine · 170, Poonamalle Road, Avadi, Chennai</div></footer>

<script>
(function(){
  var b=document.getElementById('copy'),m=document.getElementById('mail');
  b.addEventListener('click',function(){
    var t=m.textContent;
    function done(){b.textContent='Copied';setTimeout(function(){b.textContent='Copy email'},1800)}
    function fallback(){var r=document.createRange();r.selectNodeContents(m);var s=getSelection();s.removeAllRanges();s.addRange(r);b.textContent='Selected, press copy'}
    try{navigator.clipboard.writeText(t).then(done,fallback)}catch(e){fallback()}
  });
})();

(function(){
  var g=document.getElementById('workGrid'),b=document.getElementById('previewBtn');
  if(!g||!b)return;
  var t=b.querySelector('.pv-text'),extras=g.querySelectorAll('.card.extra');
  extras.forEach(function(c,i){c.style.setProperty('--i',i)});
  b.addEventListener('click',function(){
    var open=g.classList.toggle('open');
    b.setAttribute('aria-expanded',open);
    t.textContent=open?'Show less':'Preview all';
    if(open&&extras[0]){setTimeout(function(){extras[0].scrollIntoView({behavior:'smooth',block:'nearest'})},120)}
  });
})();
</script>
</body>
</html>
