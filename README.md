<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Flint AI — Ignite Your Business Automation</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Familjen+Grotesk:ital,wght@0,400;0,500;0,600;0,700;1,400&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* ─────────────────────────────────────────
   FLINT AI — LANDING PAGE
   Aesthetic: Industrial Forge × Luxury Dark
   Accent: Ember Orange / Spark White
───────────────────────────────────────── */
*{box-sizing:border-box;margin:0;padding:0}

:root{
  --ember:#FF5C00;
  --ember-dim:rgba(255,92,0,.15);
  --ember-border:rgba(255,92,0,.25);
  --spark:#FFB347;
  --forge:#0A0805;
  --iron:#111009;
  --steel:#1A180F;
  --pewter:#2A2820;
  --ash:#9A9480;
  --bone:#E8E2D4;
  --white:#FAF8F4;
  --green:#2DB87A;
  --red:#E84B3A;
}

html{scroll-behavior:smooth}
body{
  background:var(--forge);
  color:var(--bone);
  font-family:'Familjen Grotesk',sans-serif;
  line-height:1.6;
  overflow-x:hidden;
  cursor:none;
}

/* ── CURSOR ── */
.cursor{position:fixed;width:10px;height:10px;background:var(--ember);border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);transition:transform .1s,width .2s,height .2s;mix-blend-mode:screen}
.cursor-ring{position:fixed;width:36px;height:36px;border:1px solid rgba(255,92,0,.4);border-radius:50%;pointer-events:none;z-index:9998;transform:translate(-50%,-50%);transition:transform .12s ease,width .2s,height .2s;mix-blend-mode:screen}
body:hover .cursor{opacity:1}

/* ── NAV ── */
nav{
  position:fixed;top:0;left:0;right:0;z-index:100;
  display:flex;align-items:center;justify-content:space-between;
  padding:20px 48px;
  background:rgba(10,8,5,0);
  transition:background .4s,backdrop-filter .4s,border-color .4s;
  border-bottom:1px solid transparent;
}
nav.scrolled{background:rgba(10,8,5,.92);backdrop-filter:blur(16px);border-color:rgba(255,92,0,.1)}
.nav-logo{display:flex;align-items:center;gap:10px;text-decoration:none}
.logo-mark{width:32px;height:32px;position:relative;display:flex;align-items:center;justify-content:center}
.logo-mark svg{width:32px;height:32px}
.logo-text{font-family:'Bebas Neue',sans-serif;font-size:26px;letter-spacing:.06em;color:var(--white);line-height:1}
.logo-text span{color:var(--ember)}
.nav-links{display:flex;align-items:center;gap:36px}
.nav-links a{font-size:13px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--ash);text-decoration:none;transition:color .2s}
.nav-links a:hover{color:var(--white)}
.nav-cta{
  background:var(--ember);color:#000;
  font-size:13px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;
  padding:10px 24px;border-radius:2px;text-decoration:none;
  transition:background .2s,transform .2s;
  font-family:'Familjen Grotesk',sans-serif;
}
.nav-cta:hover{background:var(--spark);transform:translateY(-1px)}

/* ── HERO ── */
.hero{
  min-height:100vh;
  display:flex;flex-direction:column;justify-content:flex-end;
  padding:0 48px 80px;
  position:relative;overflow:hidden;
}

/* Canvas for spark particles */
#spark-canvas{position:absolute;inset:0;pointer-events:none;z-index:1}

/* Big background text */
.hero-bg-text{
  position:absolute;
  right:-40px;top:50%;transform:translateY(-50%);
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(220px,30vw,400px);
  color:rgba(255,92,0,.04);
  line-height:1;
  letter-spacing:-.02em;
  pointer-events:none;
  z-index:0;
  user-select:none;
}

/* Diagonal grid */
.hero-grid{
  position:absolute;inset:0;
  background-image:
    linear-gradient(rgba(255,92,0,.04) 1px,transparent 1px),
    linear-gradient(90deg,rgba(255,92,0,.04) 1px,transparent 1px);
  background-size:60px 60px;
  z-index:0;
  mask-image:radial-gradient(ellipse 80% 80% at 50% 50%,black,transparent);
}

.hero-inner{position:relative;z-index:2;max-width:1100px}

.hero-eyebrow{
  display:inline-flex;align-items:center;gap:10px;
  font-family:'JetBrains Mono',monospace;
  font-size:11px;font-weight:600;letter-spacing:.18em;text-transform:uppercase;
  color:var(--ember);margin-bottom:32px;
  opacity:0;animation:fadeUp .8s .2s forwards;
}
.hero-eyebrow::before{content:'';width:32px;height:1px;background:var(--ember)}

.hero-h1{
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(72px,12vw,160px);
  line-height:.92;
  letter-spacing:-.01em;
  color:var(--white);
  margin-bottom:32px;
  opacity:0;animation:fadeUp .8s .35s forwards;
}
.hero-h1 .ember-word{
  color:var(--ember);
  position:relative;
  display:inline-block;
}
.hero-h1 .ember-word::after{
  content:'';
  position:absolute;
  bottom:-4px;left:0;right:0;height:3px;
  background:linear-gradient(90deg,var(--ember),transparent);
}

.hero-sub{
  font-size:18px;color:var(--ash);line-height:1.75;
  max-width:540px;margin-bottom:48px;
  opacity:0;animation:fadeUp .8s .5s forwards;
}
.hero-sub strong{color:var(--bone)}

.hero-actions{
  display:flex;align-items:center;gap:24px;flex-wrap:wrap;
  opacity:0;animation:fadeUp .8s .65s forwards;
}
.btn-primary{
  background:var(--ember);color:#000;
  font-weight:700;font-size:15px;letter-spacing:.04em;
  padding:16px 40px;border-radius:2px;text-decoration:none;
  display:inline-flex;align-items:center;gap:10px;
  transition:background .2s,transform .2s,box-shadow .2s;
  font-family:'Familjen Grotesk',sans-serif;
  border:none;cursor:pointer;
}
.btn-primary:hover{background:var(--spark);transform:translateY(-2px);box-shadow:0 12px 40px rgba(255,92,0,.3)}
.btn-secondary{
  color:var(--bone);font-size:15px;font-weight:600;
  text-decoration:none;display:inline-flex;align-items:center;gap:8px;
  border-bottom:1px solid rgba(255,255,255,.2);padding-bottom:2px;
  transition:color .2s,border-color .2s;
}
.btn-secondary:hover{color:var(--ember);border-color:var(--ember)}

.hero-stats{
  display:flex;gap:48px;margin-top:72px;padding-top:48px;
  border-top:1px solid var(--pewter);
  opacity:0;animation:fadeUp .8s .8s forwards;
  flex-wrap:wrap;
}
.hstat .hstat-n{
  font-family:'Bebas Neue',sans-serif;font-size:52px;
  color:var(--ember);line-height:1;display:block;
}
.hstat .hstat-l{font-size:13px;color:var(--ash);margin-top:4px}

/* ── LOGO TICKER ── */
.ticker-section{
  background:var(--iron);border-top:1px solid var(--pewter);border-bottom:1px solid var(--pewter);
  padding:20px 0;overflow:hidden;
}
.ticker-label{
  font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:.2em;
  text-transform:uppercase;color:var(--ember);padding:0 40px 0 48px;
  white-space:nowrap;flex-shrink:0;
  border-right:1px solid var(--pewter);margin-right:40px;
}
.ticker-wrap{display:flex;align-items:center;overflow:hidden;white-space:nowrap}
.ticker-track{
  display:inline-flex;gap:60px;align-items:center;
  animation:ticker 20s linear infinite;
}
.ticker-track:hover{animation-play-state:paused}
.ticker-item{
  font-family:'JetBrains Mono',monospace;font-size:13px;
  color:var(--ash);letter-spacing:.08em;white-space:nowrap;
  display:flex;align-items:center;gap:12px;
}
.ticker-item::before{content:'✦';color:var(--ember);font-size:9px}
@keyframes ticker{0%{transform:translateX(0)}100%{transform:translateX(-50%)}}

/* ── SECTIONS ── */
section{padding:120px 48px;max-width:1200px;margin:0 auto}
.section-full{max-width:none;padding:120px 0}

.section-label{
  font-family:'JetBrains Mono',monospace;
  font-size:11px;font-weight:600;letter-spacing:.2em;text-transform:uppercase;
  color:var(--ember);margin-bottom:20px;
  display:flex;align-items:center;gap:12px;
}
.section-label::after{content:'';height:1px;background:var(--pewter);width:60px}

.section-h2{
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(48px,6vw,88px);
  line-height:.95;letter-spacing:.01em;
  color:var(--white);margin-bottom:20px;
}
.section-h2 span{color:var(--ember)}

.section-p{font-size:17px;color:var(--ash);line-height:1.8;max-width:560px;margin-bottom:48px}

/* ── PROBLEM SECTION ── */
.problem-section{
  background:var(--iron);
  padding:120px 48px;
}
.problem-inner{max-width:1200px;margin:0 auto}
.problem-grid{display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center;margin-top:64px}
.problem-left .big-stat{
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(100px,15vw,180px);
  line-height:.85;color:var(--ember);
  margin-bottom:16px;display:block;
}
.problem-left p{font-size:18px;color:var(--ash);line-height:1.75;max-width:400px}
.problem-left p strong{color:var(--bone)}

.pain-list{list-style:none;display:flex;flex-direction:column;gap:0}
.pain-item{
  display:flex;align-items:flex-start;gap:20px;
  padding:24px 0;border-bottom:1px solid var(--pewter);
  opacity:0;transform:translateX(20px);
  transition:opacity .5s,transform .5s;
}
.pain-item.visible{opacity:1;transform:translateX(0)}
.pain-icon{
  width:44px;height:44px;background:var(--ember-dim);border:1px solid var(--ember-border);
  border-radius:3px;display:flex;align-items:center;justify-content:center;
  font-size:20px;flex-shrink:0;
}
.pain-body strong{display:block;color:var(--white);font-size:16px;font-weight:700;margin-bottom:4px}
.pain-body span{font-size:14px;color:var(--ash);line-height:1.65}

/* ── HOW IT WORKS ── */
.hiw-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--pewter);border:1px solid var(--pewter);border-radius:4px;overflow:hidden;margin-top:64px}
.hiw-card{
  background:var(--iron);padding:40px 32px;
  transition:background .2s;position:relative;overflow:hidden;
}
.hiw-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,transparent,var(--ember),transparent);
  transform:scaleX(0);transition:transform .3s;
}
.hiw-card:hover{background:var(--steel)}
.hiw-card:hover::before{transform:scaleX(1)}
.hiw-num{
  font-family:'Bebas Neue',sans-serif;font-size:72px;
  color:rgba(255,92,0,.1);line-height:1;margin-bottom:16px;
  transition:color .2s;
}
.hiw-card:hover .hiw-num{color:rgba(255,92,0,.2)}
.hiw-title{font-size:20px;font-weight:700;color:var(--white);margin-bottom:12px}
.hiw-body{font-size:14px;color:var(--ash);line-height:1.75}

/* ── INDUSTRIES ── */
.industries-section{background:var(--forge);padding:120px 48px}
.industries-inner{max-width:1200px;margin:0 auto}
.ind-tabs{display:flex;gap:0;border-bottom:1px solid var(--pewter);margin-bottom:64px}
.ind-tab{
  padding:16px 32px;font-size:14px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;
  color:var(--ash);cursor:pointer;border-bottom:2px solid transparent;
  transition:color .2s,border-color .2s;margin-bottom:-1px;
}
.ind-tab.active{color:var(--ember);border-color:var(--ember)}
.ind-panel{display:none}
.ind-panel.active{display:grid;grid-template-columns:1fr 1fr;gap:64px;align-items:center}
.ind-content h3{
  font-family:'Bebas Neue',sans-serif;font-size:52px;
  color:var(--white);line-height:1;margin-bottom:20px;
}
.ind-content h3 span{color:var(--ember)}
.ind-content p{font-size:16px;color:var(--ash);line-height:1.8;margin-bottom:28px}
.feat-pills{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:32px}
.feat-pill{
  background:var(--ember-dim);border:1px solid var(--ember-border);
  border-radius:2px;padding:6px 14px;
  font-size:13px;font-weight:600;color:var(--ember);
  font-family:'JetBrains Mono',monospace;letter-spacing:.04em;
}
.ind-visual{
  background:var(--iron);border:1px solid var(--pewter);border-radius:4px;padding:32px;
  position:relative;overflow:hidden;
}
.ind-visual::before{
  content:'';position:absolute;top:0;left:0;right:0;height:1px;
  background:linear-gradient(90deg,transparent,var(--ember),transparent);
}
.mock-chat{display:flex;flex-direction:column;gap:12px}
.msg{max-width:80%;padding:12px 16px;border-radius:4px;font-size:13.5px;line-height:1.6}
.msg-in{background:var(--steel);color:var(--bone);align-self:flex-start}
.msg-out{background:var(--ember);color:#000;font-weight:600;align-self:flex-end}
.msg-time{font-size:10px;color:var(--ash);font-family:'JetBrains Mono',monospace;align-self:flex-end;margin-top:-4px}
.msg-system{
  background:rgba(45,184,122,.08);border:1px solid rgba(45,184,122,.2);
  color:var(--green);font-size:12px;padding:8px 14px;border-radius:2px;
  font-family:'JetBrains Mono',monospace;align-self:center;text-align:center;
}

/* ── RESULTS ── */
.results-section{
  background:var(--ember);padding:100px 48px;
}
.results-inner{max-width:1200px;margin:0 auto}
.results-top{display:flex;align-items:flex-start;justify-content:space-between;gap:40px;margin-bottom:64px;flex-wrap:wrap}
.results-top h2{
  font-family:'Bebas Neue',sans-serif;font-size:clamp(52px,7vw,100px);
  color:#000;line-height:.92;max-width:500px;
}
.results-top p{font-size:17px;color:rgba(0,0,0,.65);line-height:1.75;max-width:360px;margin-top:16px}
.results-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:rgba(0,0,0,.15)}
.result-cell{background:rgba(0,0,0,.1);padding:32px 24px;text-align:center;transition:background .2s}
.result-cell:hover{background:rgba(0,0,0,.2)}
.result-n{font-family:'Bebas Neue',sans-serif;font-size:60px;color:#000;line-height:1;display:block}
.result-l{font-size:13px;color:rgba(0,0,0,.6);margin-top:4px;line-height:1.5}

/* ── TESTIMONIAL ── */
.testi-section{background:var(--iron);padding:120px 48px}
.testi-inner{max-width:1200px;margin:0 auto}
.testi-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;margin-top:64px}
.testi-card{
  background:var(--steel);border:1px solid var(--pewter);border-radius:4px;padding:32px;
  position:relative;transition:border-color .2s,transform .2s;
}
.testi-card:hover{border-color:var(--ember-border);transform:translateY(-4px)}
.testi-card::before{
  content:'"';font-family:'Bebas Neue',sans-serif;font-size:80px;
  color:var(--ember);opacity:.2;line-height:.6;position:absolute;top:20px;right:24px;
}
.testi-text{font-size:15px;color:var(--bone);line-height:1.8;margin-bottom:24px;font-style:italic}
.testi-author strong{display:block;color:var(--white);font-size:14px;font-weight:700}
.testi-author span{font-size:13px;color:var(--ash)}
.testi-rating{color:var(--ember);font-size:14px;margin-bottom:16px;letter-spacing:2px}

/* ── PRICING ── */
.pricing-section{background:var(--forge);padding:120px 48px}
.pricing-inner{max-width:1200px;margin:0 auto}
.pricing-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;margin-top:64px}
.price-card{
  background:var(--iron);border:1px solid var(--pewter);border-radius:4px;padding:40px;
  position:relative;transition:border-color .3s,transform .3s;
}
.price-card:hover{transform:translateY(-6px)}
.price-card.featured{
  border-color:var(--ember);background:var(--steel);
}
.price-card.featured::before{
  content:'MOST POPULAR';
  position:absolute;top:-12px;left:50%;transform:translateX(-50%);
  background:var(--ember);color:#000;
  font-size:10px;font-weight:700;letter-spacing:.15em;padding:4px 16px;border-radius:100px;
}
.price-tier{font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--ash);letter-spacing:.1em;text-transform:uppercase;margin-bottom:20px}
.price-amount{
  font-family:'Bebas Neue',sans-serif;font-size:64px;color:var(--white);line-height:1;margin-bottom:4px;
}
.price-amount sup{font-size:28px;vertical-align:super;color:var(--ember)}
.price-amount sub{font-size:18px;color:var(--ash);vertical-align:baseline}
.price-setup{font-size:13px;color:var(--ash);margin-bottom:32px;font-family:'JetBrains Mono',monospace}
.price-features{list-style:none;margin-bottom:36px}
.price-features li{
  font-size:14px;color:var(--bone);padding:9px 0;
  border-bottom:1px solid var(--pewter);display:flex;align-items:flex-start;gap:10px;
}
.price-features li:last-child{border-bottom:none}
.price-features li::before{content:'→';color:var(--ember);flex-shrink:0;font-weight:700}
.price-btn{
  display:block;text-align:center;padding:14px;border-radius:2px;
  font-weight:700;font-size:14px;letter-spacing:.06em;text-transform:uppercase;
  text-decoration:none;transition:all .2s;font-family:'Familjen Grotesk',sans-serif;
  border:1px solid var(--pewter);color:var(--bone);
}
.price-card.featured .price-btn{background:var(--ember);color:#000;border-color:var(--ember)}
.price-card.featured .price-btn:hover{background:var(--spark)}
.price-btn:hover{border-color:var(--ember);color:var(--ember)}

/* ── CTA SECTION ── */
.cta-section{
  background:var(--iron);padding:140px 48px;text-align:center;
  position:relative;overflow:hidden;
}
.cta-section::before{
  content:'';position:absolute;
  width:800px;height:800px;border-radius:50%;
  background:radial-gradient(circle,rgba(255,92,0,.08) 0%,transparent 70%);
  top:50%;left:50%;transform:translate(-50%,-50%);
  pointer-events:none;
}
.cta-inner{position:relative;z-index:1;max-width:700px;margin:0 auto}
.cta-inner h2{
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(60px,9vw,120px);line-height:.92;
  color:var(--white);margin-bottom:24px;
}
.cta-inner h2 span{color:var(--ember)}
.cta-inner p{font-size:18px;color:var(--ash);line-height:1.75;margin-bottom:48px}
.cta-form{display:flex;gap:12px;max-width:480px;margin:0 auto 20px}
.cta-input{
  flex:1;background:var(--steel);border:1px solid var(--pewter);border-radius:2px;
  padding:14px 20px;font-size:15px;color:var(--white);outline:none;
  font-family:'Familjen Grotesk',sans-serif;transition:border-color .2s;
}
.cta-input::placeholder{color:var(--ash)}
.cta-input:focus{border-color:var(--ember)}
.cta-note{font-size:13px;color:var(--ash);font-family:'JetBrains Mono',monospace;letter-spacing:.04em}

/* ── FOOTER ── */
footer{
  background:var(--forge);border-top:1px solid var(--pewter);
  padding:64px 48px 40px;
}
.footer-inner{max-width:1200px;margin:0 auto}
.footer-top{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:48px;margin-bottom:56px}
.footer-brand{font-family:'Bebas Neue',sans-serif;font-size:32px;color:var(--white);letter-spacing:.06em;margin-bottom:12px}
.footer-brand span{color:var(--ember)}
.footer-tagline{font-size:14px;color:var(--ash);line-height:1.7;margin-bottom:24px;max-width:260px}
.footer-col h4{font-size:12px;font-weight:700;letter-spacing:.14em;text-transform:uppercase;color:var(--ash);margin-bottom:20px;font-family:'JetBrains Mono',monospace}
.footer-col a{display:block;font-size:14px;color:var(--ash);text-decoration:none;margin-bottom:12px;transition:color .2s}
.footer-col a:hover{color:var(--ember)}
.footer-bottom{display:flex;justify-content:space-between;align-items:center;padding-top:32px;border-top:1px solid var(--pewter);font-size:12px;color:var(--pewter);flex-wrap:gap}
.footer-bottom a{color:var(--ash);text-decoration:none;font-family:'JetBrains Mono',monospace}

/* ── ANIMATIONS ── */
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}

.reveal{opacity:0;transform:translateY(32px);transition:opacity .7s,transform .7s}
.reveal.visible{opacity:1;transform:translateY(0)}
.reveal-delay-1{transition-delay:.1s}
.reveal-delay-2{transition-delay:.2s}
.reveal-delay-3{transition-delay:.3s}

/* ── MOBILE ── */
@media(max-width:768px){
  nav{padding:16px 20px}
  .nav-links{display:none}
  .hero,.problem-section,.industries-section,.results-section,.testi-section,.pricing-section,.cta-section,footer{padding-left:20px;padding-right:20px}
  section{padding:80px 20px}
  .problem-grid,.ind-panel.active,.pricing-grid,.testi-grid,.footer-top{grid-template-columns:1fr}
  .hiw-grid{grid-template-columns:1fr}
  .results-grid{grid-template-columns:1fr 1fr}
  .hero-stats{gap:28px}
  .cta-form{flex-direction:column}
}
</style>
</head>
<body>

<!-- CURSOR -->
<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- ── NAV ── -->
<nav id="mainNav">
  <a href="#" class="nav-logo">
    <div class="logo-mark">
      <svg viewBox="0 0 32 32" fill="none">
        <path d="M8 28L18 4L24 16L20 16L28 28" stroke="#FF5C00" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
        <path d="M4 20L14 20" stroke="#FF5C00" stroke-width="2" stroke-linecap="round" opacity=".4"/>
      </svg>
    </div>
    <span class="logo-text">FLINT<span>.</span>AI</span>
  </a>
  <div class="nav-links">
    <a href="#how-it-works">How It Works</a>
    <a href="#industries">Industries</a>
    <a href="#results">Results</a>
    <a href="#pricing">Pricing</a>
  </div>
  <a href="#contact" class="nav-cta">Book a Call →</a>
</nav>

<!-- ── HERO ── -->
<div class="hero">
  <canvas id="spark-canvas"></canvas>
  <div class="hero-grid"></div>
  <div class="hero-bg-text">FLINT</div>

  <div class="hero-inner">
    <div class="hero-eyebrow">AI Automation Agency · UK</div>

    <h1 class="hero-h1">
      EVERY MISSED<br>
      LEAD IS<br>
      <span class="ember-word">MONEY GONE.</span>
    </h1>

    <p class="hero-sub">
      Flint AI builds custom AI agents that respond to every enquiry in <strong>under 60 seconds</strong>, book appointments automatically, and recover revenue your business is quietly losing every single day.
    </p>

    <div class="hero-actions">
      <a href="#contact" class="btn-primary">
        Book a Free Strategy Call
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M3 8H13M9 4L13 8L9 12" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </a>
      <a href="#how-it-works" class="btn-secondary">See How It Works</a>
    </div>

    <div class="hero-stats">
      <div class="hstat"><span class="hstat-n">60s</span><div class="hstat-l">Response time vs 9hr average</div></div>
      <div class="hstat"><span class="hstat-n">70%</span><div class="hstat-l">Fewer no-shows, guaranteed</div></div>
      <div class="hstat"><span class="hstat-n">£2.6K</span><div class="hstat-l">Avg. extra revenue/month</div></div>
      <div class="hstat"><span class="hstat-n">7d</span><div class="hstat-l">From sign-up to live agent</div></div>
    </div>
  </div>
</div>

<!-- ── TICKER ── -->
<div class="ticker-section">
  <div class="ticker-wrap">
    <div class="ticker-label">TRUSTED BY</div>
    <div style="overflow:hidden;flex:1">
      <div class="ticker-track">
        <div class="ticker-item">Estate Agents</div>
        <div class="ticker-item">Restaurants & Hospitality</div>
        <div class="ticker-item">Beauty & Wellness Clinics</div>
        <div class="ticker-item">Dental Practices</div>
        <div class="ticker-item">Law Firms</div>
        <div class="ticker-item">Property Developers</div>
        <div class="ticker-item">Letting Agencies</div>
        <div class="ticker-item">Private Clinics</div>
        <!-- duplicate -->
        <div class="ticker-item">Estate Agents</div>
        <div class="ticker-item">Restaurants & Hospitality</div>
        <div class="ticker-item">Beauty & Wellness Clinics</div>
        <div class="ticker-item">Dental Practices</div>
        <div class="ticker-item">Law Firms</div>
        <div class="ticker-item">Property Developers</div>
        <div class="ticker-item">Letting Agencies</div>
        <div class="ticker-item">Private Clinics</div>
      </div>
    </div>
  </div>
</div>

<!-- ── PROBLEM ── -->
<div class="problem-section">
  <div class="problem-inner">
    <div class="section-label">The Problem</div>
    <div class="problem-grid">
      <div class="problem-left reveal">
        <span class="big-stat">9hrs</span>
        <p>That's the average time UK businesses take to respond to an inbound lead. <strong>By then, your prospect has already chosen someone else.</strong> You're not losing to better competitors — you're losing to faster ones.</p>
      </div>
      <ul class="pain-list">
        <li class="pain-item">
          <div class="pain-icon">📞</div>
          <div class="pain-body">
            <strong>Missed calls during peak hours</strong>
            <span>Your team is serving customers. The phone rings. Nobody picks up. That lead is gone in 4 minutes on average.</span>
          </div>
        </li>
        <li class="pain-item">
          <div class="pain-icon">💬</div>
          <div class="pain-body">
            <strong>Enquiries sitting unanswered overnight</strong>
            <span>40% of all web enquiries arrive outside business hours. They're cold by morning and usually booked elsewhere.</span>
          </div>
        </li>
        <li class="pain-item">
          <div class="pain-icon">🗓️</div>
          <div class="pain-body">
            <strong>No-shows destroying your diary</strong>
            <span>The industry average no-show rate is 22–30%. Every empty slot is lost revenue you can never recover.</span>
          </div>
        </li>
        <li class="pain-item">
          <div class="pain-icon">🔄</div>
          <div class="pain-body">
            <strong>Past customers who never came back</strong>
            <span>No automated follow-up means your best customers drift quietly to competitors. You spent money getting them. They should have stayed.</span>
          </div>
        </li>
      </ul>
    </div>
  </div>
</div>

<!-- ── HOW IT WORKS ── -->
<section id="how-it-works">
  <div class="section-label">How It Works</div>
  <h2 class="section-h2">UP AND RUNNING<br><span>IN 7 DAYS.</span></h2>
  <p class="section-p">We build, deploy, and manage your AI agent from scratch. Zero technical work from you. Zero disruption to how you operate.</p>

  <div class="hiw-grid reveal">
    <div class="hiw-card">
      <div class="hiw-num">01</div>
      <div class="hiw-title">Discovery Call</div>
      <div class="hiw-body">We spend 45 minutes understanding your business — how you get leads, where they fall through, what your ideal customer looks like, and what systems you currently use.</div>
    </div>
    <div class="hiw-card">
      <div class="hiw-num">02</div>
      <div class="hiw-title">We Build Your Agent</div>
      <div class="hiw-body">Our team builds a fully custom AI agent trained on your business. Your brand voice, your services, your booking rules. Integrated with WhatsApp, SMS, email, and your website in 5–7 days.</div>
    </div>
    <div class="hiw-card">
      <div class="hiw-num">03</div>
      <div class="hiw-title">Go Live & Profit</div>
      <div class="hiw-body">Your agent goes live and immediately starts capturing enquiries, qualifying leads, booking appointments, and recovering lost customers — 24 hours a day, 7 days a week, on autopilot.</div>
    </div>
  </div>
</section>

<!-- ── INDUSTRIES ── -->
<div class="industries-section" id="industries">
  <div class="industries-inner">
    <div class="section-label">Industries We Serve</div>
    <h2 class="section-h2">BUILT FOR<br><span>YOUR SECTOR.</span></h2>

    <div class="ind-tabs">
      <div class="ind-tab active" onclick="switchTab(0)">Estate Agents</div>
      <div class="ind-tab" onclick="switchTab(1)">Restaurants</div>
      <div class="ind-tab" onclick="switchTab(2)">Clinics & Wellness</div>
      <div class="ind-tab" onclick="switchTab(3)">Law Firms</div>
    </div>

    <!-- ESTATE AGENTS -->
    <div class="ind-panel active">
      <div class="ind-content reveal">
        <h3>NEVER MISS A<br><span>RIGHTMOVE</span><br>LEAD AGAIN.</h3>
        <p>Your AI agent responds to every Rightmove, Zoopla, and website enquiry within 60 seconds — qualifies buyers, answers property questions, and books viewings directly into your diary. Even at 11pm on a Sunday.</p>
        <div class="feat-pills">
          <span class="feat-pill">60s Lead Response</span>
          <span class="feat-pill">Auto Viewing Booking</span>
          <span class="feat-pill">No-Show Reminders</span>
          <span class="feat-pill">Buyer Qualification</span>
          <span class="feat-pill">Vendor Follow-Up</span>
        </div>
        <a href="#contact" class="btn-primary">Get My Free Demo →</a>
      </div>
      <div class="ind-visual reveal reveal-delay-2">
        <div class="mock-chat">
          <div class="msg msg-in">Hi, I saw your listing for the 3-bed in Didsbury. Is it still available?</div>
          <div class="msg-time">11:47pm</div>
          <div class="msg msg-out">Hi Sarah! Yes, 14 Oak Avenue is still available. It's a stunning 3-bed semi — had a full refurb in 2023. Are you looking to buy or are you currently renting?</div>
          <div class="msg msg-in">Looking to buy — we're chain-free actually</div>
          <div class="msg msg-out">Perfect — chain-free buyers are a priority for our vendors. I can book you a viewing this week. We have Thursday 4pm or Saturday 10am available. Which works best?</div>
          <div class="msg msg-in">Saturday 10am please!</div>
          <div class="msg-system">✓ Viewing booked — Saturday 10am · 14 Oak Avenue · Confirmation sent</div>
        </div>
      </div>
    </div>

    <!-- RESTAURANTS -->
    <div class="ind-panel">
      <div class="ind-content">
        <h3>FILL EVERY<br><span>TABLE.</span><br>EVERY NIGHT.</h3>
        <p>Your AI agent handles reservations, answers menu questions, sends reminders, and automatically re-engages guests who haven't visited in 30+ days. Your team focuses on the food. The AI handles everything else.</p>
        <div class="feat-pills">
          <span class="feat-pill">Instant Reservations</span>
          <span class="feat-pill">No-Show Reminders</span>
          <span class="feat-pill">Guest Reactivation</span>
          <span class="feat-pill">Upsell Flows</span>
          <span class="feat-pill">WhatsApp & SMS</span>
        </div>
        <a href="#contact" class="btn-primary">Get My Free Demo →</a>
      </div>
      <div class="ind-visual">
        <div class="mock-chat">
          <div class="msg msg-in">Do you have a table for 2 this Saturday evening?</div>
          <div class="msg msg-out">Hi! We'd love to have you 🍽️ We have 7:30pm or 9pm available this Saturday. Any preference?</div>
          <div class="msg msg-in">7:30 please — it's our anniversary</div>
          <div class="msg msg-out">Congratulations! 🥂 Table for 2 at 7:30pm booked. Would you like us to arrange anything special — flowers, a dessert message, or a wine recommendation?</div>
          <div class="msg-system">✓ Reservation confirmed · Reminder will be sent 24h & 2h before</div>
        </div>
      </div>
    </div>

    <!-- CLINICS -->
    <div class="ind-panel">
      <div class="ind-content">
        <h3>FULLY BOOKED.<br><span>ZERO</span><br>NO-SHOWS.</h3>
        <p>From first enquiry to confirmed appointment — your AI agent handles every step. Sends reminders, reschedules cancellations automatically, and follows up post-treatment to rebook returning clients.</p>
        <div class="feat-pills">
          <span class="feat-pill">Appointment Booking</span>
          <span class="feat-pill">Smart Reminders</span>
          <span class="feat-pill">Post-Treatment Follow-Up</span>
          <span class="feat-pill">Rebook Campaigns</span>
        </div>
        <a href="#contact" class="btn-primary">Get My Free Demo →</a>
      </div>
      <div class="ind-visual">
        <div class="mock-chat">
          <div class="msg msg-in">I'm interested in a consultation for Botox — do you have availability?</div>
          <div class="msg msg-out">Of course! Our next available consultation slots are Tuesday 2pm or Thursday 6pm. Our initial consultation is complimentary and takes about 30 minutes. Which works for you?</div>
          <div class="msg msg-in">Thursday 6pm</div>
          <div class="msg-system">✓ Consultation booked · Dr. Patel · Thursday 6pm · Confirmation & intake form sent</div>
        </div>
      </div>
    </div>

    <!-- LAW FIRMS -->
    <div class="ind-panel">
      <div class="ind-content">
        <h3>CAPTURE EVERY<br><span>NEW MATTER</span><br>24/7.</h3>
        <p>Prospective clients don't wait. Your AI agent handles initial enquiries, assesses case types, answers basic legal questions, and books consultation calls — immediately, any time of day.</p>
        <div class="feat-pills">
          <span class="feat-pill">24/7 Enquiry Handling</span>
          <span class="feat-pill">Case Type Qualification</span>
          <span class="feat-pill">Consultation Booking</span>
          <span class="feat-pill">Document Collection</span>
        </div>
        <a href="#contact" class="btn-primary">Get My Free Demo →</a>
      </div>
      <div class="ind-visual">
        <div class="mock-chat">
          <div class="msg msg-in">I need advice on a potential unfair dismissal — my employer let me go last week</div>
          <div class="msg msg-out">I'm sorry to hear that — you've come to the right place. Employment disputes are one of our core practice areas. Can I ask — were you employed for more than 2 years?</div>
          <div class="msg msg-in">Yes, 4 years</div>
          <div class="msg msg-out">Good — you have strong grounds for a claim. I can book you a free 30-minute consultation with one of our employment solicitors today or tomorrow. Which works?</div>
          <div class="msg-system">✓ Consultation booked · Free 30-min · Employment Law Team</div>
        </div>
      </div>
    </div>

  </div>
</div>

<!-- ── RESULTS ── -->
<div class="results-section" id="results">
  <div class="results-inner">
    <div class="results-top reveal">
      <h2>THE NUMBERS DON'T LIE.</h2>
      <p>Average results across Flint AI clients in their first 90 days. These aren't projections — they're what actually happened.</p>
    </div>
    <div class="results-grid reveal">
      <div class="result-cell"><span class="result-n">23</span><div class="result-l">Extra bookings per month recovered from missed leads</div></div>
      <div class="result-cell"><span class="result-n">71%</span><div class="result-l">Reduction in no-show rate within first 30 days</div></div>
      <div class="result-cell"><span class="result-n">£2.6K</span><div class="result-l">Average additional monthly revenue generated</div></div>
      <div class="result-cell"><span class="result-n">8×</span><div class="result-l">Average ROI on Flint AI monthly investment</div></div>
    </div>
  </div>
</div>

<!-- ── TESTIMONIALS ── -->
<div class="testi-section">
  <div class="testi-inner">
    <div class="section-label">Client Results</div>
    <h2 class="section-h2">WHAT OUR<br><span>CLIENTS SAY.</span></h2>
    <div class="testi-grid">
      <div class="testi-card reveal">
        <div class="testi-rating">★★★★★</div>
        <div class="testi-text">Within three weeks we were capturing leads we'd been missing for years. The AI books viewings while we're doing viewings — it's like having a 24/7 negotiator who never calls in sick.</div>
        <div class="testi-author"><strong>Marcus R.</strong><span>Director, independent estate agent · Manchester</span></div>
      </div>
      <div class="testi-card reveal reveal-delay-1">
        <div class="testi-rating">★★★★★</div>
        <div class="testi-text">Our no-show rate dropped from 26% to under 8% in the first month. We're not chasing confirmations anymore — the AI handles it all. Honestly can't imagine going back.</div>
        <div class="testi-author"><strong>Priya S.</strong><span>Owner, aesthetic clinic · Birmingham</span></div>
      </div>
      <div class="testi-card reveal reveal-delay-2">
        <div class="testi-rating">★★★★★</div>
        <div class="testi-text">The reactivation campaign alone brought back 14 guests we hadn't seen in over a year. That's direct revenue from people who would have just… drifted away. Game-changer.</div>
        <div class="testi-author"><strong>James K.</strong><span>Head Chef & Owner, fine dining restaurant · London</span></div>
      </div>
    </div>
  </div>
</div>

<!-- ── PRICING ── -->
<div class="pricing-section" id="pricing">
  <div class="pricing-inner">
    <div class="section-label">Pricing</div>
    <h2 class="section-h2">SIMPLE.<br><span>TRANSPARENT.</span></h2>
    <p class="section-p">No long contracts. No hidden fees. Cancel anytime. Every plan includes a 30-day money-back guarantee — if you don't see results, you don't pay.</p>

    <div class="pricing-grid">
      <div class="price-card reveal">
        <div class="price-tier">Starter</div>
        <div class="price-amount"><sup>£</sup>197<sub>/mo</sub></div>
        <div class="price-setup">+ £997 one-time setup</div>
        <ul class="price-features">
          <li>AI agent on 1 channel (WhatsApp or SMS)</li>
          <li>Instant lead response & qualification</li>
          <li>Automated appointment booking</li>
          <li>Basic reminder sequences</li>
          <li>Monthly performance report</li>
          <li>Email support</li>
        </ul>
        <a href="#contact" class="price-btn">Get Started →</a>
      </div>

      <div class="price-card featured reveal reveal-delay-1">
        <div class="price-tier">Growth</div>
        <div class="price-amount"><sup>£</sup>497<sub>/mo</sub></div>
        <div class="price-setup">+ £2,497 one-time setup</div>
        <ul class="price-features">
          <li>AI agent on all channels (WhatsApp, SMS, Email, Web)</li>
          <li>Advanced lead qualification flows</li>
          <li>Full booking & calendar integration</li>
          <li>No-show prevention sequences</li>
          <li>Monthly guest/lead reactivation campaigns</li>
          <li>Upsell & cross-sell automation</li>
          <li>Weekly performance dashboard</li>
          <li>Dedicated account manager</li>
        </ul>
        <a href="#contact" class="price-btn">Book a Call →</a>
      </div>

      <div class="price-card reveal reveal-delay-2">
        <div class="price-tier">Agency / Enterprise</div>
        <div class="price-amount"><sup>£</sup>997<sub>/mo</sub></div>
        <div class="price-setup">+ custom setup from £4,997</div>
        <ul class="price-features">
          <li>Everything in Growth</li>
          <li>Multi-branch or multi-location support</li>
          <li>Custom CRM & PMS integration</li>
          <li>Bespoke AI training on your data</li>
          <li>Priority builds & same-day support</li>
          <li>Quarterly strategy reviews</li>
          <li>White-label option available</li>
        </ul>
        <a href="#contact" class="price-btn">Talk to Us →</a>
      </div>
    </div>
  </div>
</div>

<!-- ── CTA ── -->
<div class="cta-section" id="contact">
  <div class="cta-inner reveal">
    <h2>READY TO<br><span>IGNITE?</span></h2>
    <p>Book a free 20-minute strategy call. We'll show you exactly where your business is losing revenue — and how Flint AI fixes it. No pitch. No pressure. Just real numbers.</p>
    <div class="cta-form">
      <input type="email" class="cta-input" placeholder="Your email address">
      <a href="flinnttai@gmail.com" class="btn-primary">Book Call →</a>
    </div>
    <div class="cta-note">Or email us directly: flinnttai@gmail.com · We reply within 2 hours</div>
  </div>
</div>

<!-- ── FOOTER ── -->
<footer>
  <div class="footer-inner">
    <div class="footer-top">
      <div>
        <div class="footer-brand">FLINT<span>.</span>AI</div>
        <div class="footer-tagline">AI automation agents for UK businesses. We build the system. You collect the revenue.</div>
        <div style="font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--ash)">hello@flintai.co.uk</div>
      </div>
      <div class="footer-col">
        <h4>Services</h4>
        <a href="#">Lead Response Agents</a>
        <a href="#">Booking Automation</a>
        <a href="#">Reactivation Campaigns</a>
        <a href="#">CRM Integration</a>
      </div>
      <div class="footer-col">
        <h4>Industries</h4>
        <a href="#">Estate Agents</a>
        <a href="#">Restaurants</a>
        <a href="#">Clinics & Wellness</a>
        <a href="#">Law Firms</a>
      </div>
      <div class="footer-col">
        <h4>Company</h4>
        <a href="#">About</a>
        <a href="#">Case Studies</a>
        <a href="#">Book a Call</a>
        <a href="#">Privacy Policy</a>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2025 Flint AI Ltd. All rights reserved.</span>
      <a href="#">Privacy</a>
    </div>
  </div>
</footer>

<script>
// ── CURSOR ──
const cursor = document.getElementById('cursor');
const ring = document.getElementById('cursorRing');
document.addEventListener('mousemove', e => {
  cursor.style.left = e.clientX + 'px';
  cursor.style.top = e.clientY + 'px';
  setTimeout(() => {
    ring.style.left = e.clientX + 'px';
    ring.style.top = e.clientY + 'px';
  }, 60);
});
document.querySelectorAll('a,button,.ind-tab').forEach(el => {
  el.addEventListener('mouseenter', () => {
    cursor.style.width = '20px'; cursor.style.height = '20px';
    ring.style.width = '56px'; ring.style.height = '56px';
  });
  el.addEventListener('mouseleave', () => {
    cursor.style.width = '10px'; cursor.style.height = '10px';
    ring.style.width = '36px'; ring.style.height = '36px';
  });
});

// ── NAV SCROLL ──
window.addEventListener('scroll', () => {
  document.getElementById('mainNav').classList.toggle('scrolled', window.scrollY > 60);
});

// ── SPARK CANVAS ──
const canvas = document.getElementById('spark-canvas');
const ctx = canvas.getContext('2d');
let sparks = [];
function resizeCanvas() {
  canvas.width = canvas.offsetWidth;
  canvas.height = canvas.offsetHeight;
}
resizeCanvas();
window.addEventListener('resize', resizeCanvas);

class Spark {
  constructor() { this.reset(); }
  reset() {
    this.x = Math.random() * canvas.width;
    this.y = canvas.height + 10;
    this.vx = (Math.random() - 0.5) * 1.5;
    this.vy = -(Math.random() * 2 + 0.5);
    this.life = 1;
    this.decay = Math.random() * 0.008 + 0.004;
    this.size = Math.random() * 2 + 0.5;
    this.hue = Math.random() > 0.7 ? 30 : 18;
  }
  update() {
    this.x += this.vx;
    this.y += this.vy;
    this.vy -= 0.01;
    this.life -= this.decay;
    if (this.life <= 0) this.reset();
  }
  draw() {
    ctx.save();
    ctx.globalAlpha = this.life * 0.6;
    ctx.fillStyle = `hsl(${this.hue}, 100%, 60%)`;
    ctx.shadowBlur = 6;
    ctx.shadowColor = `hsl(${this.hue}, 100%, 50%)`;
    ctx.beginPath();
    ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }
}

for (let i = 0; i < 80; i++) {
  const s = new Spark();
  s.y = Math.random() * canvas.height;
  sparks.push(s);
}

function animateSparks() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  sparks.forEach(s => { s.update(); s.draw(); });
  requestAnimationFrame(animateSparks);
}
animateSparks();

// ── SCROLL REVEALS ──
const reveals = document.querySelectorAll('.reveal, .pain-item');
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) { e.target.classList.add('visible'); }
  });
}, { threshold: 0.15 });
reveals.forEach(el => observer.observe(el));

// ── INDUSTRY TABS ──
const tabs = document.querySelectorAll('.ind-tab');
const panels = document.querySelectorAll('.ind-panel');
function switchTab(i) {
  tabs.forEach(t => t.classList.remove('active'));
  panels.forEach(p => p.classList.remove('active'));
  tabs[i].classList.add('active');
  panels[i].classList.add('active');
}

// ── PAIN ITEMS STAGGER ──
document.querySelectorAll('.pain-item').forEach((item, i) => {
  item.style.transitionDelay = (i * 0.12) + 's';
});
</script>
</body>
</html>
