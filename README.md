<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zema's | JDM 2000s</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}
html{scroll-behavior:smooth}
body{background:#0A0A0A;color:#fff;padding-top:65px;background-image:repeating-linear-gradient(0deg,rgba(255,255,255,.02) 0px,rgba(255,255,255,.02) 1px,transparent 1px,transparent 4px)}
a{color:inherit;text-decoration:none}

/* NAV JDM */
nav{position:fixed;top:0;left:0;right:0;z-index:50;display:flex;justify-content:space-between;align-items:center;padding:14px 16px;background:#0A0A0A;border-bottom:3px solid #FFE600;height:65px}
nav h1{font-family:Impact,'Arial Black',sans-serif;font-size:24px;font-style:italic;letter-spacing:1px;text-transform:uppercase}
nav h1 span{color:#FFE600}
.nav-links{display:flex;gap:18px;list-style:none;align-items:center;font-size:12px;font-weight:900;letter-spacing:1px;text-transform:uppercase}
#menuBtn{display:none;background:#FFE600;border:none;color:#000;font-size:22px;width:42px;height:42px;cursor:pointer;font-weight:900}

/* DRAWER */
.drawer-overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:60;display:none}
.drawer-overlay.open{display:block}
.drawer{position:fixed;top:0;right:0;z-index:70;width:280px;max-width:85vw;height:100dvh;background:#111;border-left:3px solid #FFE600;transform:translateX(100%);transition:transform .3s ease;display:flex;flex-direction:column;padding:18px}
.drawer.open{transform:translateX(0)}
.drawer-top{display:flex;justify-content:space-between;align-items:center;padding-bottom:16px;border-bottom:1px solid #333}
.drawer-top b{font-family:Impact,sans-serif;font-size:22px;font-style:italic;text-transform:uppercase}
.drawer-close{background:#FFE600;border:none;color:#000;width:36px;height:36px;font-size:16px;cursor:pointer;font-weight:900}
.drawer a{display:block;padding:16px 6px;border-bottom:1px solid #222;font-size:14px;font-weight:900;letter-spacing:1px;text-transform:uppercase;cursor:pointer}
.drawer small{margin-top:auto;color:#00E5FF;font-size:12px;padding-top:20px;font-weight:700;line-height:1.8}

/* HERO */
.hero{min-height:calc(88vh - 65px);display:flex;flex-direction:column;justify-content:flex-end;padding:0 16px 36px;background:url('one.jpg') center/cover no-repeat;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.15) 0%,rgba(0,0,0,.55) 45%,rgba(0,0,0,.92) 100%)}
.hero>*{position:relative;z-index:2}
.hero small{letter-spacing:2px;color:#000;font-weight:900;font-size:11px;background:#FFE600;padding:8px 12px;display:inline-block;width:fit-content;text-transform:uppercase}
.hero h2{font-family:Impact,'Arial Black',sans-serif;font-size:58px;line-height:.95;font-style:italic;text-transform:uppercase;margin:14px 0 10px;color:#fff;text-shadow:4px 4px 0 #FF0000}
.hero p{margin:0 0 16px;color:#fff;font-size:14px;font-weight:700;background:rgba(0,0,0,.6);padding:10px 12px;width:fit-content;max-width:100%}
.hero-btns{display:flex;gap:10px;flex-wrap:wrap}
.btn{padding:14px 24px;font-weight:900;font-size:13px;letter-spacing:1px;text-transform:uppercase;font-style:italic;border-radius:0}
.btn-light{background:#FFE600;color:#000;box-shadow:4px 4px 0 #FF0000}

/* PREVIEW */
.preview{max-width:1100px;margin:auto;padding:36px 16px;scroll-margin-top:80px}
.preview p{color:#FFE600;font-size:12px;letter-spacing:3px;font-weight:900}
.preview h2{font-family:Impact,sans-serif;font-size:36px;font-style:italic;text-transform:uppercase;margin:6px 0 16px;text-shadow:3px 3px 0 #FF0000}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;align-items:start}
.grid div{display:block;overflow:hidden;background:#111;border:3px solid #fff;box-shadow:4px 4px 0 #FFE600}
.grid img{width:100%;height:auto;display:block;object-fit:contain}
.view-full{margin-top:20px;text-align:center}
.view-full a{display:inline-block;background:#FFE600;color:#000;padding:15px 28px;font-weight:900;font-style:italic;text-transform:uppercase;box-shadow:4px 4px 0 #FF0000}
footer{text-align:center;padding:24px 16px;color:#fff;font-size:12px;font-weight:700;border-top:3px solid #FFE600;background:#111;line-height:1.9}

/* MODAL */
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.92);z-index:100;align-items:center;justify-content:center;padding:16px}
.modal.open{display:flex}
.modal-content{background:#111;border:3px solid #FFE600;max-width:400px;width:100%;padding:25px;position:relative;border-radius:0}
.modal-content h2{font-family:Impact,sans-serif;font-style:italic;text-transform:uppercase;color:#FFE600;margin-bottom:10px;letter-spacing:1px;text-shadow:2px 2px 0 #FF0000}
.modal-content p{font-size:14px;line-height:1.6}
.close{color:#FFE600;font-size:26px;position:absolute;top:8px;right:14px;cursor:pointer;line-height:1;background:none;border:none}
.close:hover{color:#fff}

@media(max-width:640px){.nav-links{display:none}#menuBtn{display:block}.hero-btns .btn{flex:1}.grid{grid-template-columns:1fr}.hero h2{font-size:44px}}
</style>
</head>
<body>
<nav>
<h1>Zema's <span>•</span></h1>
<ul class="nav-links">
<li><a onclick="openAbout()">About Me</a></li>
</ul>
<button id="menuBtn" onclick="openDrawer()">☰</button>
</nav>

<div class="drawer-overlay" id="drawerOverlay" onclick="closeDrawer()"></div>
<div class="drawer" id="drawer">
  <div class="drawer-top">
    <b>Zema's <span style="color:#FFE600">•</span></b>
    <button class="drawer-close" onclick="closeDrawer()">✕</button>
  </div>
  <a href="#preview" onclick="closeDrawer()">Preview</a>
  <a onclick="closeDrawer();openAbout()">About Me</a>
  <a href="https://vzmama0-boop.github.io/_/" onclick="closeDrawer()">View Full Gallery →</a>
  <small>NO STANCE, NO LIFE<br>© 2026 Zema</small>
</div>

<section class="hero">
<small>MEETS • EVENTS • TRACK DAY</small>
<h2>Automotive<br>Visuals</h2>
<p>Capturing moments at car events</p>
<div class="hero-btns">
<a class="btn btn-light" href="#preview">Preview ↓</a>
</div>
</section>

<section class="preview" id="preview">
<p>PREVIEW</p>
<h2>A Glimpse of My Gallery</h2>
<div class="grid">
<div><img src="moto.jpg" alt=""></div>
<div><img src="240z.jpg" alt=""></div>
<div><img src="letops.jpg" alt=""></div>
<div><img src="hya.jpg" alt=""></div>
</div>
<div class="view-full"><a href="https://vzmama0-boop.github.io/_/">View Full Gallery →</a></div>
</section>

<footer>© 2026 Zema — All shots by me unless stated<br>Built with passion in Malaysia</footer>

<div id="aboutModal" class="modal" onclick="if(event.target===this) closeAbout()">
  <div class="modal-content">
    <button class="close" onclick="closeAbout()">&times;</button>
    <h2>About Me</h2>
    <p>Hi I am Zema. I enjoy car culture and created this platform to share automotive experiences and events with others who appreciate it.</p>
  </div>
</div>

<script>
function openDrawer(){document.getElementById('drawer').classList.add('open');document.getElementById('drawerOverlay').classList.add('open')}
function closeDrawer(){document.getElementById('drawer').classList.remove('open');document.getElementById('drawerOverlay').classList.remove('open')}
function openAbout(){document.getElementById('aboutModal').classList.add('open');document.body.style.overflow='hidden'}
function closeAbout(){document.getElementById('aboutModal').classList.remove('open');document.body.style.overflow=''}
document.addEventListener('keydown',function(e){if(e.key==='Escape'){closeAbout();closeDrawer()}})
</script>
</body>
</html>
