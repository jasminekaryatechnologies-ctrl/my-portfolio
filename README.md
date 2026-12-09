<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Jasmine Portfolio</title>
<meta name="claude:search" content="One-page portfolio of an SEO, AEO and GEO digital marketing executive. Scroll through expertise, projects, an FAQ schema timeline, two managed websites with technical SEO and sitemap highlights, social profile links, experience and contact details. Dark glass look with animated aurora background, also known as a personal resume website.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap">
<style>
/* Layout: one-page dark glass portfolio. Aurora ground, frosted cards with cursor spotlight, sticky glass nav, scroll-to-top ring. */
:root{
  --bg:#070b17; --fg:#eaf0ff; --muted:#a6b3d1; --line:rgba(255,255,255,.14);
  --accent:#7d9bff; --accent2:#4fd0e0; --accent3:#c58bff; --mark:#ffd479;
  --ok:#4cd6a1; --wip:#f2b84b;
  --glass:rgba(255,255,255,.07);
  --display:'Bricolage Grotesque','Segoe UI',system-ui,sans-serif;
  --body:'IBM Plex Sans','Segoe UI',system-ui,sans-serif;
  --mono:'IBM Plex Mono',ui-monospace,Menlo,Consolas,monospace;
  color-scheme:dark;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:calc(76px + env(safe-area-inset-top,0px))}
body{margin:0;background:var(--bg);color:var(--fg);font:400 16px/1.6 var(--body);overflow-x:hidden}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:70;background:rgba(7,11,23,.92)}
a{color:var(--accent2)}
a:focus-visible,button:focus-visible{outline:3px solid var(--accent2);outline-offset:3px;border-radius:8px}
h1,h2,h3,h4{font-family:var(--display);line-height:1.1;margin:0;text-wrap:balance}
h2{font-size:clamp(1.8rem,4.4vw,2.6rem);letter-spacing:-.015em}
h3{font-size:1.15rem}
p{margin:0}
ul{margin:0}
.wrap{max-width:1080px;margin:0 auto;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
section{padding-block:64px}
.label{font:500 .74rem/1 var(--mono);letter-spacing:.14em;text-transform:uppercase;color:var(--accent2)}
.head{display:flex;flex-direction:column;gap:10px;margin-bottom:30px;max-width:660px}
.head p{color:var(--muted)}

/* aurora ground */
.aurora{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none;background:radial-gradient(1200px 700px at 50% -10%,#101a3a 0%,transparent 70%),var(--bg)}
.orb{position:absolute;border-radius:50%;filter:blur(70px);opacity:.55;will-change:transform}
.o1{width:520px;height:520px;left:-120px;top:4%;background:radial-gradient(circle at 30% 30%,#3d5afe,#1b2a8a 70%)}
.o2{width:460px;height:460px;right:-100px;top:22%;background:radial-gradient(circle at 60% 40%,#14b8c8,#0b5566 70%)}
.o3{width:420px;height:420px;left:30%;bottom:-120px;background:radial-gradient(circle at 50% 50%,#9a4dff,#3b1a78 70%)}
.grain{position:absolute;inset:0;background-image:linear-gradient(rgba(255,255,255,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.035) 1px,transparent 1px);background-size:56px 56px;mask-image:radial-gradient(ellipse at 50% 20%,#000 20%,transparent 75%);-webkit-mask-image:radial-gradient(ellipse at 50% 20%,#000 20%,transparent 75%)}

/* glass */
.glass{position:relative;background:linear-gradient(150deg,rgba(255,255,255,.11),rgba(255,255,255,.035));border:1px solid var(--line);border-radius:20px;-webkit-backdrop-filter:blur(18px) saturate(150%);backdrop-filter:blur(18px) saturate(150%);box-shadow:0 22px 44px -26px rgba(0,0,0,.8),inset 0 1px 0 rgba(255,255,255,.28);overflow:hidden;min-width:0;transition:transform .25s ease,border-color .25s ease,box-shadow .25s ease}
.glass::before{content:"";position:absolute;inset:0;pointer-events:none;opacity:0;transition:opacity .3s;background:radial-gradient(340px circle at var(--mx,50%) var(--my,0%),rgba(125,155,255,.26),transparent 62%)}
.glass::after{content:"";position:absolute;left:0;right:0;top:0;height:42%;pointer-events:none;background:linear-gradient(180deg,rgba(255,255,255,.07),transparent)}
.glass:hover{border-color:rgba(125,155,255,.55);box-shadow:0 26px 50px -24px rgba(61,90,254,.55),inset 0 1px 0 rgba(255,255,255,.35)}
.glass:hover::before{opacity:1}
.pad{padding:22px}
.gtext{background:linear-gradient(100deg,#fff 0%,var(--accent) 45%,var(--accent2) 75%,var(--accent3) 100%);background-size:220% 100%;-webkit-background-clip:text;background-clip:text;color:transparent}

/* nav */
.scrollbar{position:fixed;left:0;right:0;top:env(safe-area-inset-top,0px);height:3px;z-index:80;transform-origin:left;transform:scaleX(var(--sp,0));background:linear-gradient(90deg,var(--accent),var(--accent2),var(--accent3))}
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:60;background:rgba(7,11,23,.55);-webkit-backdrop-filter:blur(16px) saturate(150%);backdrop-filter:blur(16px) saturate(150%);border-bottom:1px solid var(--line)}
nav .wrap{display:flex;align-items:center;justify-content:space-between;gap:14px;padding-block:12px}
.brand{font:700 1.15rem var(--display);letter-spacing:-.01em;white-space:nowrap}
.brand i{font-style:normal;color:var(--accent2)}
nav ul{display:flex;gap:4px;list-style:none;padding:0;overflow-x:auto;scrollbar-width:none;min-width:0}
nav ul::-webkit-scrollbar{display:none}
nav li a{display:block;white-space:nowrap;padding:7px 12px;border-radius:999px;color:var(--muted);text-decoration:none;font-size:.9rem;transition:background .2s,color .2s}
nav li a:hover{color:var(--fg);background:rgba(255,255,255,.08)}
nav li a.on{color:#fff;background:linear-gradient(110deg,rgba(125,155,255,.35),rgba(79,208,224,.28));box-shadow:inset 0 1px 0 rgba(255,255,255,.3)}

/* buttons */
.btn{display:inline-flex;align-items:center;gap:8px;padding:12px 22px;border-radius:999px;font-weight:600;text-decoration:none;border:1px solid var(--line);color:var(--fg);background:rgba(255,255,255,.06);transition:transform .2s,box-shadow .2s,background .2s;cursor:pointer;font-family:var(--body);font-size:1rem}
.btn:hover{background:rgba(255,255,255,.12)}
.btn.primary{position:relative;overflow:hidden;border-color:transparent;color:#06101f;background:linear-gradient(110deg,var(--accent),var(--accent2));box-shadow:0 12px 28px -12px var(--accent),inset 0 1px 0 rgba(255,255,255,.6)}
.btn.primary::after{content:"";position:absolute;top:0;bottom:0;left:-40%;width:30%;background:linear-gradient(100deg,transparent,rgba(255,255,255,.55),transparent);transform:skewX(-20deg)}
.btn.primary:hover{background:linear-gradient(110deg,#9db4ff,#7fe3ee)}

/* hero */
.hero-grid{display:grid;grid-template-columns:1.1fr 1fr;gap:40px;padding-block:64px 36px;align-items:center}
.hero h1{font-size:clamp(3rem,9vw,5.6rem);letter-spacing:-.03em;margin:16px 0 14px;padding-bottom:.08em}
.lede{font-size:1.2rem;color:var(--muted);max-width:36ch}
.lede b{color:var(--fg);font-weight:600;background:linear-gradient(transparent 62%,rgba(255,212,121,.35) 62%)}
.rot{display:inline-block;min-width:1ch;color:var(--accent2);font-weight:600;border-right:2px solid var(--accent2);padding-right:3px}
.cta{display:flex;gap:12px;flex-wrap:wrap;margin-top:26px}
.serp{display:flex;flex-direction:column;gap:14px;padding:20px}
.bar{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:999px;padding:9px 16px;font-size:.9rem;min-width:0;background:rgba(0,0,0,.2)}
.bar svg{flex:none}
.bar span{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.answer{background:rgba(125,155,255,.14);border:1px solid rgba(125,155,255,.3);border-radius:12px;padding:14px 16px;display:flex;flex-direction:column;gap:8px;font-size:.93rem}
.url{font:400 .78rem var(--mono);color:var(--muted);overflow-wrap:anywhere}
.rt{font:600 1.05rem var(--body);color:var(--accent2);margin:2px 0}
.rd{font-size:.88rem;color:var(--muted)}
.cap{font:400 .74rem var(--mono);color:var(--muted)}

/* grids */
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,290px),1fr));gap:18px}
.tile{display:flex;flex-direction:column;gap:8px}
.tile p,.card p,.panel li{color:var(--muted);font-size:.95rem}
.two{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.panel{display:flex;flex-direction:column;gap:12px}
.panel .big{font:700 2.8rem/1 var(--display)}
.panel ul{padding-left:1.1rem;display:flex;flex-direction:column;gap:6px}

/* projects */
.work{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,320px),1fr));gap:18px;margin-top:18px}
.card{display:flex;flex-direction:column;gap:10px}
.card ul{padding-left:1.1rem;color:var(--muted);font-size:.9rem;display:flex;flex-direction:column;gap:4px}
.tags{display:flex;gap:6px;flex-wrap:wrap;margin-top:auto;padding-top:6px}
.tag{font:500 .72rem var(--mono);padding:4px 10px;border-radius:999px;background:rgba(125,155,255,.16);border:1px solid rgba(125,155,255,.3);color:#c9d6ff}
.work .extra{display:none}
.work.open .extra{display:flex}
.pv-wrap{display:flex;justify-content:center;margin-top:28px}
.pv{position:relative;overflow:hidden;gap:10px}
.pv-count{font:500 .75rem var(--mono);background:rgba(6,16,31,.2);padding:3px 8px;border-radius:999px}
.pv-arrow{transition:transform .35s ease}
.pv[aria-expanded="true"] .pv-arrow{transform:rotate(180deg)}
.pv[aria-expanded="true"] .pv-count{display:none}

/* faq timeline */
.feature{padding:26px}
.feature h3{font-size:1.5rem;margin:6px 0 8px}
.feature>p{color:var(--muted);max-width:60ch}
.steps{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;margin-top:22px;position:relative}
.step{position:relative;text-align:left;cursor:pointer;color:var(--fg);font:inherit;background:rgba(255,255,255,.05);border:1px solid var(--line);border-radius:14px;padding:14px;display:flex;flex-direction:column;gap:6px;transition:transform .2s,border-color .2s,background .2s;min-width:0}
.step:hover{transform:translateY(-3px);border-color:rgba(125,155,255,.6)}
.step[aria-selected="true"]{background:linear-gradient(150deg,rgba(125,155,255,.3),rgba(79,208,224,.16));border-color:var(--accent)}
.step .d{font:500 .72rem var(--mono);color:var(--muted)}
.step .t{font-weight:600;font-size:.92rem;line-height:1.3}
.badge{align-self:flex-start;font:600 .7rem var(--body);padding:3px 10px;border-radius:999px;display:inline-flex;align-items:center;gap:6px;color:var(--ok);background:rgba(76,214,161,.14)}
.badge.wip{color:var(--wip);background:rgba(242,184,75,.14)}
.badge.wip::before{content:"";width:7px;height:7px;border-radius:50%;background:currentColor}
.detail{margin-top:14px;padding:16px 18px;border-radius:14px;background:rgba(0,0,0,.22);border:1px solid var(--line);min-height:84px}
.detail h4{font-size:1.05rem;margin-bottom:4px}
.detail p{color:var(--muted);font-size:.95rem}

/* websites */
.sites{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.site{display:flex;flex-direction:column}
.chrome{display:flex;align-items:center;gap:8px;padding:12px 16px;border-bottom:1px solid var(--line);background:rgba(0,0,0,.22)}
.dot{width:10px;height:10px;border-radius:50%;background:rgba(255,255,255,.28);flex:none}
.domain{margin-left:8px;flex:1;min-width:0;font:500 .82rem var(--mono);padding:5px 12px;border-radius:999px;background:rgba(255,255,255,.07);border:1px solid var(--line);color:var(--fg);text-decoration:none;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.domain:hover{border-color:var(--accent2)}
.sbody{padding:20px;display:flex;flex-direction:column;gap:12px;flex:1}
.sbody h3{font-size:1.35rem}
.sbody>p{color:var(--muted);font-size:.95rem}
.seg{display:flex;gap:4px;padding:4px;border-radius:999px;background:rgba(0,0,0,.25);border:1px solid var(--line);align-self:flex-start;max-width:100%;overflow-x:auto}
.seg button{font:500 .84rem var(--body);color:var(--muted);background:transparent;border:0;padding:7px 14px;border-radius:999px;cursor:pointer;white-space:nowrap;transition:background .2s,color .2s}
.seg button:hover{color:var(--fg)}
.seg button[aria-selected="true"]{color:#06101f;background:linear-gradient(110deg,var(--accent),var(--accent2))}
.panelx ul{list-style:none;padding:0;display:flex;flex-direction:column;gap:8px}
.panelx li{display:flex;gap:10px;font-size:.93rem;color:var(--fg)}
.panelx li::before{content:"";flex:none;width:7px;height:7px;margin-top:.55em;border-radius:50%;background:linear-gradient(110deg,var(--accent),var(--accent2))}
.visit{margin-top:auto;padding-top:6px;font-weight:600;color:var(--accent2);text-decoration:none;display:inline-flex;gap:6px;align-items:center}
.visit:hover{text-decoration:underline}
.note{margin-top:18px;color:var(--muted);font-size:.92rem;max-width:70ch}

/* social */
.socials{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));gap:18px}
.soc{display:flex;flex-direction:column;gap:12px;text-decoration:none;color:var(--fg)}
.soc .ic{width:52px;height:52px;border-radius:14px;display:grid;place-items:center;font:700 1.35rem var(--display);color:#fff;box-shadow:inset 0 1px 0 rgba(255,255,255,.5),0 10px 22px -10px rgba(0,0,0,.7)}
.ic.li{background:linear-gradient(145deg,#3b82f6,#1d4ed8)}
.ic.ig{background:linear-gradient(145deg,#f58529,#dd2a7b 55%,#8134af)}
.ic.fb{background:linear-gradient(145deg,#4c8dff,#1c3fbf)}
.soc p{color:var(--muted);font-size:.93rem}
.soc .go{margin-top:auto;font-weight:600;color:var(--accent2);display:inline-flex;gap:6px;align-items:center}
.soc .go span{transition:transform .25s}
.soc:hover .go span{transform:translate(3px,-3px)}
.soc .h{font:400 .78rem var(--mono);color:var(--muted);overflow-wrap:anywhere}

/* process */
.pstep{display:flex;flex-direction:column;gap:6px;padding:20px}
.pstep .n{font:500 .8rem var(--mono);color:var(--accent2)}
.pstep p{color:var(--muted);font-size:.9rem}
.psteps{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,170px),1fr));gap:14px}

/* rows */
.rows{display:flex;flex-direction:column;gap:14px}
.row{display:grid;grid-template-columns:190px 1fr;gap:24px;padding:22px}
.row .when{color:var(--muted);font-size:.9rem}
.row ul{margin:8px 0 0;padding-left:1.1rem;color:var(--muted);display:flex;flex-direction:column;gap:5px;font-size:.95rem}
.who{font-weight:600}
.sub{color:var(--muted)}

/* tools marquee */
.marq{overflow:hidden;mask-image:linear-gradient(90deg,transparent,#000 8%,#000 92%,transparent);-webkit-mask-image:linear-gradient(90deg,transparent,#000 8%,#000 92%,transparent)}
.track{display:flex;gap:10px;width:max-content}
.chip{border:1px solid var(--line);background:rgba(255,255,255,.07);border-radius:999px;padding:9px 18px;font-size:.92rem;white-space:nowrap;-webkit-backdrop-filter:blur(8px);backdrop-filter:blur(8px)}

/* contact */
.contact-card{padding:40px 28px;background:linear-gradient(130deg,rgba(125,155,255,.35),rgba(79,208,224,.22) 55%,rgba(197,139,255,.28))}
.contact-grid{display:flex;flex-direction:column;gap:16px;max-width:640px;position:relative;z-index:1}
.lines{display:flex;flex-direction:column;gap:6px;font-size:1.05rem}
.lines span,.lines a{overflow-wrap:anywhere}
.lines a{color:#fff}
footer{padding-block:28px 40px;color:var(--muted);font-size:.85rem}

/* scroll to top */
.totop{position:fixed;right:calc(16px + env(safe-area-inset-right,0px));bottom:calc(16px + env(safe-area-inset-bottom,0px));z-index:75;width:56px;height:56px;border-radius:50%;border:0;padding:3px;cursor:pointer;background:conic-gradient(var(--accent2) calc(var(--sp,0) * 360deg),rgba(255,255,255,.18) 0);opacity:0;transform:translateY(16px) scale(.8);pointer-events:none;transition:opacity .3s,transform .3s;box-shadow:0 14px 30px -10px rgba(0,0,0,.8)}
.totop.show{opacity:1;transform:none;pointer-events:auto}
.totop span{width:100%;height:100%;border-radius:50%;display:grid;place-items:center;color:#fff;background:rgba(10,16,34,.92);-webkit-backdrop-filter:blur(10px);backdrop-filter:blur(10px)}
.totop:hover span{background:rgba(30,44,90,.95)}
.totop svg{transition:transform .25s}
.totop:hover svg{transform:translateY(-3px)}

@media (max-width:860px){
  .hero-grid,.two,.sites{grid-template-columns:1fr}
  .steps{grid-template-columns:repeat(2,minmax(0,1fr))}
  .row{grid-template-columns:1fr;gap:6px}
  section{padding-block:48px}
  .orb{opacity:.4}
}
@media (max-width:520px){.brand{display:none}.steps{grid-template-columns:1fr}}

@keyframes drift1{from{transform:translate3d(0,0,0)}to{transform:translate3d(90px,60px,0)}}
@keyframes drift2{from{transform:translate3d(0,0,0)}to{transform:translate3d(-80px,70px,0)}}
@keyframes drift3{from{transform:translate3d(0,0,0)}to{transform:translate3d(60px,-80px,0)}}
@keyframes flow{from{background-position:0 0}to{background-position:220% 0}}
@keyframes shine{from{left:-40%}to{left:140%}}
@keyframes caret{0%,100%{border-right-color:transparent}50%{border-right-color:var(--accent2)}}
@keyframes fadeUp{from{opacity:0;transform:translateY(20px)}}
@keyframes rise{from{opacity:.2;transform:translateY(32px) scale(.97)}to{opacity:1;transform:none}}
@keyframes slide{from{transform:translateX(0)}to{transform:translateX(-50%)}}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.35;transform:scale(1.5)}}
@keyframes pop{from{opacity:0;transform:translateY(24px) scale(.96)}to{opacity:1;transform:none}}
@keyframes swap{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
@media (prefers-reduced-motion:no-preference){
  .o1{animation:drift1 16s ease-in-out infinite alternate}
  .o2{animation:drift2 19s ease-in-out infinite alternate}
  .o3{animation:drift3 22s ease-in-out infinite alternate}
  .gtext{animation:flow 9s linear infinite}
  .btn.primary::after{animation:shine 3.2s ease-in-out infinite}
  .btn.primary:hover{transform:translateY(-2px)}
  .rot{animation:caret .8s step-end infinite}
  .hero-grid>div:first-child>*{animation:fadeUp .8s ease backwards}
  .hero-grid>div:first-child>*:nth-child(2){animation-delay:.1s}
  .hero-grid>div:first-child>*:nth-child(3){animation-delay:.2s}
  .hero-grid>div:first-child>*:nth-child(4){animation-delay:.3s}
  .serp{animation:fadeUp .9s .25s ease backwards}
  .track{animation:slide 38s linear infinite}
  .marq:hover .track{animation-play-state:paused}
  .badge.wip::before{animation:pulse 1.4s ease-in-out infinite}
  .work.open .extra{animation:pop .6s cubic-bezier(.2,.8,.2,1) backwards;animation-delay:calc(var(--i,0) * 90ms)}
  .detail,.panelx:not([hidden]) ul{animation:swap .35s ease}
  @supports (animation-timeline:view()){
    .rv{animation:rise linear backwards;animation-timeline:view();animation-range:entry 0% entry 40%}
  }
}
@media (prefers-reduced-motion:reduce){
  .marq{mask-image:none;-webkit-mask-image:none}
  .track{flex-wrap:wrap;width:auto}
  .track .dup{display:none}
  html{scroll-behavior:auto}
}
</style>

<div class="aurora" aria-hidden="true"><div class="orb o1"></div><div class="orb o2"></div><div class="orb o3"></div><div class="grain"></div></div>
<div class="scrollbar" id="sbar" aria-hidden="true"></div>

<nav>
  <div class="wrap">
    <span class="brand">Jasmine<i>.</i></span>
    <ul id="navlinks">
      <li><a href="#expertise">Expertise</a></li>
      <li><a href="#aeo-geo">AEO and GEO</a></li>
      <li><a href="#work">Projects</a></li>
      <li><a href="#websites">Websites</a></li>
      <li><a href="#social">Social</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </div>
</nav>

<header class="hero" id="top">
  <div class="wrap hero-grid">
    <div>
      <span class="label">Digital Marketing Enthusiast</span>
      <h1 class="gtext">Jasmine</h1>
      <p class="lede">Connecting <b>creativity</b> with data driven strategies. <span class="rot" id="rot">SEO</span></p>
      <div class="cta">
        <a class="btn primary" href="#work" data-mag>See my work</a>
        <a class="btn" href="#websites" data-mag>Websites I manage</a>
      </div>
    </div>
    <div class="serp glass" data-tilt aria-label="Illustration of a search result">
      <div class="bar">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="M20 20l-4-4"/></svg>
        <span>Jasmine, SEO and digital marketing, Chennai</span>
      </div>
      <div class="answer">
        <span class="label">Answer</span>
        <p>Jasmine is an SEO and digital marketing executive at Karya Technologies, Chennai. She works on technical SEO, on-page and off-page SEO, AEO, keyword research and content.</p>
      </div>
      <div>
        <div class="url">portfolio › jasmine</div>
        <div class="rt">Jasmine | SEO, AEO and GEO Portfolio</div>
        <div class="rd">Site audits, FAQ schema, local SEO pages and B2B content.</div>
      </div>
      <span class="cap">Illustration of how I optimize pages to be found.</span>
    </div>
  </div>
</header>

<section id="expertise">
  <div class="wrap">
    <div class="head rv">
      <span class="label">Expertise</span>
      <h2>What I do</h2>
      <p>Search visibility for B2B IT services and software sites, from the code behind a page to the words on it.</p>
    </div>
    <div class="grid">
      <div class="tile glass pad rv" data-tilt><span class="label">Technical SEO</span><h3>Site health and indexing</h3><p>Website audits, page-speed analysis, sitemaps, Search Console submissions and tag tracking.</p></div>
      <div class="tile glass pad rv" data-tilt><span class="label">On-page and off-page</span><h3>Pages that rank</h3><p>Meta data, keyword placement, internal structure, backlink and profile submissions.</p></div>
      <div class="tile glass pad rv" data-tilt><span class="label">Local SEO</span><h3>City-level visibility</h3><p>Location pages for services in US cities, written around local search terms.</p></div>
      <div class="tile glass pad rv" data-tilt><span class="label">AEO</span><h3>Direct answers</h3><p>FAQ content and FAQ schema so search engines can lift a clear answer from the page.</p></div>
      <div class="tile glass pad rv" data-tilt><span class="label">GEO</span><h3>Cited by AI tools</h3><p>Answer-first, entity-focused writing that AI search tools can quote with confidence.</p></div>
      <div class="tile glass pad rv" data-tilt><span class="label">Content and keywords</span><h3>Writing with intent</h3><p>Keyword research and positioning, then blogs, articles and case studies for each page.</p></div>
    </div>
  </div>
</section>

<section id="aeo-geo">
  <div class="wrap">
    <div class="head rv">
      <span class="label">Focus area</span>
      <h2>AEO and GEO, in practice</h2>
      <p>People now get answers from featured snippets, voice assistants and AI chat tools. I structure pages so they are the source of those answers.</p>
    </div>
    <div class="two">
      <div class="panel glass pad rv" data-tilt>
        <span class="big gtext">AEO</span>
        <h3>Answer Engine Optimization</h3>
        <ul>
          <li>Write FAQ question sets from real customer questions</li>
          <li>Add FAQ schema to pages and publish it live</li>
          <li>Open sections with a short, direct answer</li>
          <li>Target featured snippets and People Also Ask boxes</li>
        </ul>
      </div>
      <div class="panel glass pad rv" data-tilt>
        <span class="big gtext">GEO</span>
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
    <div class="head rv">
      <span class="label">Selected work</span>
      <h2>Projects</h2>
      <p>Audits, schema, local pages, content and design that I planned, built and shipped.</p>
    </div>

    <div class="feature glass rv">
      <span class="label">AEO project</span>
      <h3>FAQ Schema and AEO Rollout</h3>
      <p>From analysis to the live server: the questions, the schema markup and the update, step by step. Select a step to see what I did.</p>
      <div class="steps" role="tablist" aria-label="FAQ schema rollout steps">
        <button class="step" role="tab" id="st0" aria-selected="true" aria-controls="sd" data-i="0"><span class="d">16 Sep 2026</span><span class="t">AEO procedures analysis</span><span class="badge wip">In progress</span></button>
        <button class="step" role="tab" id="st1" aria-selected="false" aria-controls="sd" data-i="1"><span class="d">22 Sep 2026</span><span class="t">FAQ section questions</span><span class="badge">Completed</span></button>
        <button class="step" role="tab" id="st2" aria-selected="false" aria-controls="sd" data-i="2"><span class="d">24 Sep 2026</span><span class="t">FAQ schema questions insertion</span><span class="badge">Completed</span></button>
        <button class="step" role="tab" id="st3" aria-selected="false" aria-controls="sd" data-i="3"><span class="d">25 Sep 2026</span><span class="t">FAQ schema server update</span><span class="badge">Completed</span></button>
      </div>
      <div class="detail" id="sd" role="tabpanel" aria-live="polite">
        <h4 id="sdt">AEO procedures analysis</h4>
        <p id="sdp">Studying the answer engine optimization steps to apply across the site's pages, so each page opens with a direct answer and carries structured data.</p>
      </div>
      <div class="tags" style="margin-top:14px"><span class="tag">FAQ schema</span><span class="tag">Featured snippets</span><span class="tag">People Also Ask</span><span class="tag">Direct answers</span></div>
    </div>

    <div class="work" id="workGrid">
      <article class="card glass pad rv" data-tilt>
        <span class="label">Technical SEO</span>
        <h3>Website audit and health checks</h3>
        <p>Full audit of two websites, with manual testing, page-speed analysis and URL review, followed by sitemap updates and Google Tag Manager tracking changes.</p>
        <div class="tags"><span class="tag">Search Console</span><span class="tag">Tag Manager</span><span class="tag">PageSpeed Insights</span></div>
      </article>
      <article class="card glass pad rv" data-tilt>
        <span class="label">Local SEO</span>
        <h3>US city service pages</h3>
        <p>Managed IT Services and Power Platform pages written for local search, then converted to HTML for the site.</p>
        <ul><li>Austin, Texas</li><li>Boston</li><li>Denver, Colorado</li><li>Philadelphia</li><li>California</li></ul>
        <div class="tags"><span class="tag">Local keywords</span><span class="tag">HTML</span></div>
      </article>
      <article class="card extra glass pad" data-tilt>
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
      <article class="card extra glass pad" data-tilt>
        <span class="label">Keywords and ads</span>
        <h3>Keyword research and positioning</h3>
        <p>New keyword research and positioning for Quality Assurance, Business Intelligence, Industry Solutions and Digital Transformation pages, plus negative keywords and broad-match cleanup for Google Ads.</p>
        <div class="tags"><span class="tag">SEMrush</span><span class="tag">Google Ads</span></div>
      </article>
      <article class="card extra glass pad" data-tilt>
        <span class="label">Product marketing</span>
        <h3>Marketplace and brand content</h3>
        <p>Azure Marketplace listings for KRMS, KTMS and an AI agent product, a product brochure section and website copy, LinkedIn posts and competitor analysis, and Canva case study banners.</p>
        <div class="tags"><span class="tag">Azure Marketplace</span><span class="tag">LinkedIn</span><span class="tag">Canva</span></div>
      </article>
      <article class="card extra glass pad" data-tilt>
        <span class="label">Design project</span>
        <h3>A Professional Website Banner Design</h3>
        <p>Designed and implemented a visually appealing, brand-consistent website banner that was responsive and optimized for various devices.</p>
        <div class="tags"><span class="tag">Canva</span><span class="tag">Responsive</span></div>
      </article>
      <article class="card extra glass pad" data-tilt>
        <span class="label">Social media optimization</span>
        <h3>Healthcare Profile Optimization and Content Planning</h3>
        <p>Optimized healthcare social media profiles with SEO-friendly names, bios, keywords and links, then planned a content calendar and posted the content to keep engagement consistent and searchable.</p>
        <ul><li>SEO-friendly profile optimization</li><li>Content planning and scheduling</li><li>Posting healthcare content</li></ul>
        <div class="tags"><span class="tag">Profile SEO</span><span class="tag">Content calendar</span><span class="tag">Healthcare</span></div>
      </article>
    </div>
    <div class="pv-wrap">
      <button class="btn primary pv" id="pv" type="button" aria-expanded="false" aria-controls="workGrid" data-mag>
        <span id="pvt">Preview all</span>
        <span class="pv-count">+5</span>
        <svg class="pv-arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 9l6 6 6-6"/></svg>
      </button>
    </div>
  </div>
</section>

<section id="websites">
  <div class="wrap">
    <div class="head rv">
      <span class="label">Website management</span>
      <h2>Websites I manage</h2>
      <p>I look after the SEO, tracking, sitemaps and content of a services website and a product website. Switch the tabs to see the technical SEO, the sitemap work and the day-to-day management for each.</p>
    </div>
    <div class="sites">

      <article class="site glass rv" data-site>
        <div class="chrome"><span class="dot"></span><span class="dot"></span><span class="dot"></span><a class="domain" href="https://karyatech.com" target="_blank" rel="noopener">karyatech.com</a></div>
        <div class="sbody">
          <span class="label">Services website</span>
          <h3>KARYA Technologies</h3>
          <p>IT solutions, system integrator and enterprise software company: digital transformation, data management, quality assurance, cloud and IT infrastructure.</p>
          <div class="seg" role="tablist" aria-label="KARYA website work">
            <button role="tab" aria-selected="true" data-t="0">Technical SEO</button>
            <button role="tab" aria-selected="false" data-t="1">Sitemaps</button>
            <button role="tab" aria-selected="false" data-t="2">Management</button>
          </div>
          <div class="panelx" data-p="0"><ul>
            <li>Website testing analysis for SEO</li>
            <li>Full audit with page-speed analysis and URL review</li>
            <li>Search Console submissions</li>
            <li>Google Tag Manager tracking update, old code to new code</li>
          </ul></div>
          <div class="panelx" data-p="1" hidden><ul>
            <li>Sitemap coding updates and Google Search Console submission</li>
            <li>Sitemap submission for newly updated content, 2 Sep 2026</li>
            <li>Sitemap updated after each round of page changes</li>
          </ul></div>
          <div class="panelx" data-p="2" hidden><ul>
            <li>Managed the services website for SEO, content and tracking</li>
            <li>City-specific Managed IT Services and Power Platform pages</li>
            <li>FAQ content with FAQ schema on service pages</li>
            <li>Blogs, articles and case studies written for the service pages</li>
          </ul></div>
          <a class="visit" href="https://karyatech.com" target="_blank" rel="noopener">Open karyatech.com <span aria-hidden="true">↗</span></a>
        </div>
      </article>

      <article class="site glass rv" data-site>
        <div class="chrome"><span class="dot"></span><span class="dot"></span><span class="dot"></span><a class="domain" href="https://kdapt.com" target="_blank" rel="noopener">kdapt.com</a></div>
        <div class="sbody">
          <span class="label">Product website</span>
          <h3>KDAPT</h3>
          <p>A Generative BI platform that turns ERP data into real-time, AI-driven insights, with features, industries, product videos and publications.</p>
          <div class="seg" role="tablist" aria-label="KDAPT website work">
            <button role="tab" aria-selected="true" data-t="0">Technical SEO</button>
            <button role="tab" aria-selected="false" data-t="1">Sitemaps</button>
            <button role="tab" aria-selected="false" data-t="2">Management</button>
          </div>
          <div class="panelx" data-p="0"><ul>
            <li>Website audit with page-speed analysis</li>
            <li>SEO meta data updates pushed to the server</li>
            <li>Search Console submissions</li>
            <li>Google Tag Manager tracking update, old code to new code</li>
          </ul></div>
          <div class="panelx" data-p="1" hidden><ul>
            <li>Sitemap updates and submissions</li>
            <li>Sitemap submission for newly updated content, 2 Sep 2026</li>
          </ul></div>
          <div class="panelx" data-p="2" hidden><ul>
            <li>Managed the product website for SEO, content and tracking</li>
            <li>Brochure section content and logo</li>
            <li>Website copy for product pages</li>
            <li>Content for the Publications area, such as case studies</li>
          </ul></div>
          <a class="visit" href="https://kdapt.com" target="_blank" rel="noopener">Open kdapt.com <span aria-hidden="true">↗</span></a>
        </div>
      </article>

    </div>
    <p class="note">Day-to-day upkeep across both sites also covered a chatbot fix and webinar calendar updates.</p>
  </div>
</section>

<section id="social">
  <div class="wrap">
    <div class="head rv">
      <span class="label">Social media optimization</span>
      <h2>Social profiles</h2>
      <p>The company profiles that sit beside the websites. Content, posting and profile work happen here, and each profile links back to the sites.</p>
    </div>
    <div class="socials">
      <a class="soc glass pad rv" data-tilt href="https://www.linkedin.com/company/2234739" target="_blank" rel="noopener">
        <div class="ic li" aria-hidden="true">in</div>
        <h3>LinkedIn company page</h3>
        <p>LinkedIn post content, post categorization and competitor analysis.</p>
        <span class="h">linkedin.com/company/2234739</span>
        <span class="go">Open profile <span aria-hidden="true">↗</span></span>
      </a>
      <a class="soc glass pad rv" data-tilt href="https://www.instagram.com/karya_technologies/" target="_blank" rel="noopener">
        <div class="ic ig" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3.5" y="3.5" width="17" height="17" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.2" cy="6.8" r="1" fill="currentColor" stroke="none"/></svg></div>
        <h3>Instagram</h3>
        <p>The company's Instagram profile, with visual posts that point back to the websites.</p>
        <span class="h">instagram.com/karya_technologies</span>
        <span class="go">Open profile <span aria-hidden="true">↗</span></span>
      </a>
      <a class="soc glass pad rv" data-tilt href="https://www.facebook.com/KARYATechnologiesInc" target="_blank" rel="noopener">
        <div class="ic fb" aria-hidden="true">f</div>
        <h3>Facebook</h3>
        <p>The company's Facebook page, kept consistent with the other profiles.</p>
        <span class="h">facebook.com/KARYATechnologiesInc</span>
        <span class="go">Open profile <span aria-hidden="true">↗</span></span>
      </a>
    </div>
  </div>
</section>

<section>
  <div class="wrap">
    <div class="head rv">
      <span class="label">Process</span>
      <h2>How I work on a page</h2>
    </div>
    <div class="psteps">
      <div class="pstep glass rv" data-tilt><span class="n">01</span><h3>Audit</h3><p>Check speed, indexing, URLs and tracking.</p></div>
      <div class="pstep glass rv" data-tilt><span class="n">02</span><h3>Research</h3><p>Find the keywords and questions people search.</p></div>
      <div class="pstep glass rv" data-tilt><span class="n">03</span><h3>Write</h3><p>Draft answer-first copy with clear headings.</p></div>
      <div class="pstep glass rv" data-tilt><span class="n">04</span><h3>Implement</h3><p>Add meta data, schema and sitemaps.</p></div>
      <div class="pstep glass rv" data-tilt><span class="n">05</span><h3>Review</h3><p>Check top interactors and index status each month.</p></div>
    </div>
  </div>
</section>

<section id="experience">
  <div class="wrap">
    <div class="head rv">
      <span class="label">Experience</span>
      <h2>Where I have worked</h2>
    </div>
    <div class="rows">
      <div class="row glass rv">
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
      <div class="row glass rv">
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
    <div class="head rv">
      <span class="label">Toolkit</span>
      <h2>Tools I use</h2>
    </div>
    <div class="marq">
      <div class="track">
        <span class="chip">Google Search Console</span><span class="chip">Google Analytics</span><span class="chip">Google Tag Manager</span><span class="chip">SEMrush</span><span class="chip">WordPress</span><span class="chip">HTML</span><span class="chip">Canva</span><span class="chip">Microsoft Excel</span><span class="chip">Meta Business Suite</span>
        <span class="chip dup" aria-hidden="true">Google Search Console</span><span class="chip dup" aria-hidden="true">Google Analytics</span><span class="chip dup" aria-hidden="true">Google Tag Manager</span><span class="chip dup" aria-hidden="true">SEMrush</span><span class="chip dup" aria-hidden="true">WordPress</span><span class="chip dup" aria-hidden="true">HTML</span><span class="chip dup" aria-hidden="true">Canva</span><span class="chip dup" aria-hidden="true">Microsoft Excel</span><span class="chip dup" aria-hidden="true">Meta Business Suite</span>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="wrap">
    <div class="head rv">
      <span class="label">Education and learning</span>
      <h2>Background</h2>
    </div>
    <div class="rows">
      <div class="row glass rv"><div class="when">Degree</div><div><div class="who">B.E., Electronics and Communication Engineering</div><div class="sub">SA Engineering College · CGPA 8.03</div></div></div>
      <div class="row glass rv"><div class="when">Diploma</div><div><div class="who">Computer Application</div><div class="sub">Apollo Computer Education, Avadi · 80%</div></div></div>
      <div class="row glass rv"><div class="when">Certifications</div><div><div class="who">Search Engine Optimization · AEO Foundations · On Page Essentials · Digital Marketing Fundamentals</div><div class="sub">SEO Foundations (LinkedIn, Apr 2024) · Digital Marketing Training (Infosys Springboard, Aug 2023)</div></div></div>
      <div class="row glass rv"><div class="when">Recognition</div><div><div class="who">2nd rank, Independence Day Art Literary Competition</div><div class="sub">Paper presented at ICICI-2024, Velammal Institute of Technology</div></div></div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="wrap">
    <div class="contact-card glass rv">
      <div class="contact-grid">
        <h2>Let's talk about your search visibility</h2>
        <p>Open to SEO, AEO and GEO roles in Chennai and remote.</p>
        <div class="lines">
          <span id="mail">jasminekaryatechnologies@gmail.com</span>
          <span>+91 9344658208</span>
          <a href="https://www.linkedin.com/in/jasmine-i-a7201722b" target="_blank" rel="noopener">LinkedIn profile</a>
        </div>
        <div class="cta" style="margin-top:4px"><button class="btn" id="copy" type="button" data-mag>Copy email</button></div>
      </div>
    </div>
  </div>
</section>

<footer><div class="wrap">Jasmine · 170, Poonamalle Road, Avadi, Chennai</div></footer>

<button class="totop" id="totop" type="button" aria-label="Scroll to top"><span><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 19V5M5 12l7-7 7 7"/></svg></span></button>

<script>
(function(){
  var reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var fine=window.matchMedia('(pointer: fine)').matches;
  var root=document.documentElement;

  /* scroll progress, scroll to top */
  var sbar=document.getElementById('sbar'),top=document.getElementById('totop');
  function onScroll(){
    var h=root.scrollHeight-window.innerHeight;
    var p=h>0?Math.min(1,Math.max(0,window.scrollY/h)):0;
    root.style.setProperty('--sp',p.toFixed(4));
    top.classList.toggle('show',window.scrollY>480);
  }
  window.addEventListener('scroll',onScroll,{passive:true});window.addEventListener('resize',onScroll);onScroll();
  top.addEventListener('click',function(){window.scrollTo({top:0,behavior:reduce?'auto':'smooth'})});

  /* nav scrollspy */
  var links=[].slice.call(document.querySelectorAll('#navlinks a'));
  if('IntersectionObserver' in window){
    var map={};links.forEach(function(a){var s=document.querySelector(a.getAttribute('href'));if(s)map[s.id]=a});
    var io=new IntersectionObserver(function(es){
      es.forEach(function(e){
        if(e.isIntersecting){
          links.forEach(function(a){a.classList.remove('on')});
          var a=map[e.target.id];if(a){a.classList.add('on');
            try{a.scrollIntoView({block:'nearest',inline:'center'})}catch(x){}}
        }
      });
    },{rootMargin:'-40% 0px -55% 0px'});
    Object.keys(map).forEach(function(id){io.observe(document.getElementById(id))});
  }

  /* cursor spotlight + tilt */
  [].forEach.call(document.querySelectorAll('.glass'),function(el){
    el.addEventListener('pointermove',function(ev){
      var r=el.getBoundingClientRect(),x=ev.clientX-r.left,y=ev.clientY-r.top;
      el.style.setProperty('--mx',x+'px');el.style.setProperty('--my',y+'px');
      if(fine&&!reduce&&el.hasAttribute('data-tilt')){
        var rx=((y/r.height)-.5)*-6,ry=((x/r.width)-.5)*6;
        el.style.transform='perspective(900px) rotateX('+rx.toFixed(2)+'deg) rotateY('+ry.toFixed(2)+'deg) translateY(-3px)';
      }
    });
    el.addEventListener('pointerleave',function(){el.style.transform=''});
  });

  /* magnetic buttons */
  if(fine&&!reduce){
    [].forEach.call(document.querySelectorAll('[data-mag]'),function(b){
      b.addEventListener('pointermove',function(ev){
        var r=b.getBoundingClientRect();
        var x=(ev.clientX-(r.left+r.width/2))*.2,y=(ev.clientY-(r.top+r.height/2))*.3;
        b.style.transform='translate('+x.toFixed(1)+'px,'+y.toFixed(1)+'px)';
      });
      b.addEventListener('pointerleave',function(){b.style.transform=''});
    });
    /* orb parallax */
    var orbs=[].slice.call(document.querySelectorAll('.orb'));
    window.addEventListener('pointermove',function(ev){
      var nx=ev.clientX/window.innerWidth-.5,ny=ev.clientY/window.innerHeight-.5;
      orbs.forEach(function(o,i){var k=(i+1)*14;o.style.marginLeft=(nx*k).toFixed(1)+'px';o.style.marginTop=(ny*k).toFixed(1)+'px'});
    },{passive:true});
  }

  /* rotating hero words */
  var rot=document.getElementById('rot');
  if(rot&&!reduce){
    var words=['SEO','AEO','GEO','Technical SEO','Local SEO'],wi=0,ci=words[0].length,del=true;
    (function tick(){
      var w=words[wi];
      if(del){ci--;if(ci<=0){del=false;wi=(wi+1)%words.length;ci=0}}
      else{ci++;if(ci>=words[wi].length){del=true;rot.textContent=words[wi];setTimeout(tick,1700);return}}
      rot.textContent=words[wi].slice(0,ci)||'​';
      setTimeout(tick,del?45:85);
    })();
  }else if(rot){rot.textContent='SEO, AEO and GEO.'}

  /* faq timeline */
  var steps=[].slice.call(document.querySelectorAll('.step'));
  var data=[
    ['AEO procedures analysis','Studying the answer engine optimization steps to apply across the site\'s pages, so each page opens with a direct answer and carries structured data. Started 16 Sep 2026 and still in progress.'],
    ['FAQ section questions','Wrote the FAQ question set for the site\'s pages, built from the questions customers ask. Completed 22 Sep 2026.'],
    ['FAQ schema questions insertion','Inserted FAQ schema markup for those questions into the pages, so search engines can lift the answers. Completed 24 Sep 2026.'],
    ['FAQ schema server update','Pushed the FAQ schema update to the live server. Started 25 Sep 2026 and completed.']
  ];
  var sdt=document.getElementById('sdt'),sdp=document.getElementById('sdp'),sd=document.getElementById('sd');
  function pick(i){
    steps.forEach(function(s,j){s.setAttribute('aria-selected',j===i)});
    sdt.textContent=data[i][0];sdp.textContent=data[i][1];
    sd.style.animation='none';void sd.offsetWidth;sd.style.animation='';
  }
  steps.forEach(function(s,i){
    s.addEventListener('click',function(){pick(i)});
    s.addEventListener('keydown',function(ev){
      var n=null;
      if(ev.key==='ArrowRight')n=(i+1)%steps.length;
      if(ev.key==='ArrowLeft')n=(i+steps.length-1)%steps.length;
      if(n!==null){ev.preventDefault();pick(n);steps[n].focus()}
    });
  });

  /* website tabs */
  [].forEach.call(document.querySelectorAll('[data-site]'),function(site){
    var tabs=[].slice.call(site.querySelectorAll('.seg button')),ps=[].slice.call(site.querySelectorAll('.panelx'));
    tabs.forEach(function(t,i){
      t.addEventListener('click',function(){
        tabs.forEach(function(x,j){x.setAttribute('aria-selected',j===i)});
        ps.forEach(function(p,j){p.hidden=j!==i});
      });
    });
  });

  /* preview all */
  var g=document.getElementById('workGrid'),b=document.getElementById('pv'),t=document.getElementById('pvt');
  var extras=g.querySelectorAll('.extra');
  [].forEach.call(extras,function(c,i){c.style.setProperty('--i',i)});
  b.addEventListener('click',function(){
    var open=g.classList.toggle('open');
    b.setAttribute('aria-expanded',open);
    t.textContent=open?'Show less':'Preview all';
    if(open&&extras[0]){setTimeout(function(){extras[0].scrollIntoView({behavior:reduce?'auto':'smooth',block:'nearest'})},120)}
  });

  /* copy email */
  var cb=document.getElementById('copy'),m=document.getElementById('mail');
  cb.addEventListener('click',function(){
    var tx=m.textContent;
    function done(){cb.textContent='Copied';setTimeout(function(){cb.textContent='Copy email'},1800)}
    function fallback(){var r=document.createRange();r.selectNodeContents(m);var s=getSelection();s.removeAllRanges();s.addRange(r);cb.textContent='Selected, press copy'}
    try{navigator.clipboard.writeText(tx).then(done,fallback)}catch(e){fallback()}
  });
})();
</script>

</body></html>
