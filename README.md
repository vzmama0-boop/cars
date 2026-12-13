<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zema's | Automotive Visuals</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}
html{scroll-behavior:smooth}
:root{--black:#1A120E;--brown:#2A1D17;--soft-brown:#A99A8D;--gold:#C8A97E;--off-white:#EDE6DF}
body{background:var(--black);color:var(--off-white);padding-top:65px}
a{color:inherit;text-decoration:none}
h1,h2{font-family:Georgia,'Times New Roman',serif;font-weight:400;letter-spacing:1px}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:50;display:flex;justify-content:space-between;align-items:center;padding:14px 18px;background:rgba(26,18,14,.96);backdrop-filter:blur(10px);border-bottom:1px solid #2E211B;height:65px}
nav h1{font-size:21px;letter-spacing:2px}
nav h1 span{color:var(--gold)}
.nav-links{display:flex;gap:18px;list-style:none;align-items:center;font-size:13px;letter-spacing:1px;text-transform:uppercase}
.nav-links a{cursor:pointer}
#menuBtn{display:none;background:none;border:1px solid #3A2A21;color:#fff;font-size:22px;width:42px;height:42px;border-radius:0;cursor:pointer}

/* DRAWER */
.drawer-overlay{position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:60;display:none}
.drawer-overlay.open{display:block}
.drawer{position:fixed;top:0;right:0;z-index:70;width:280px;max-width:85vw;height:100dvh;background:#201710;border-left:1px solid #2E211B;transform:translateX(100%);transition:transform .3s ease;display:flex;flex-direction:column;padding:18px}
.drawer.open{transform:translateX(0)}
.drawer-top{display:flex;justify-content:space-between;align-items:center;padding-bottom:16px;border-bottom:1px solid #2E211B}
.drawer-top b{font-size:19px;font-family:Georgia,serif;font-weight:400;letter-spacing:1px}
.drawer-close{background:none;border:1px solid #3A2A21;color:#fff;width:36px;height:36px;border-radius:0;font-size:16px;cursor:pointer}
.drawer a{display:block;padding:16px 6px;border-bottom:1px solid #2E211B;font-size:14px;letter-spacing:1px;cursor:pointer}
.drawer small{margin-top:auto;color:#A99A8D;font-size:12px;padding-top:20px;line-height:1.8;letter-spacing:.5px}

/* HERO */
.hero{min-height:calc(88vh - 65px);display:flex;flex-direction:column;justify-content:flex-end;padding:0 18px 40px;background:url('one.jpg') center/cover no-repeat;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.15) 0%,rgba(0,0,0,.55) 45%,rgba(0,0,0,.92) 100%)}
.hero>*{position:relative;z-index:2}
.hero small{letter-spacing:4px;color:#F5EEE6;font-weight:700;font-size:11px;background:rgba(0,0,0,.6);padding:9px 13px;display:inline-block;width:fit-content}
.hero h2{font-size:56px;line-height:1.05;margin:16px 0 10px;color:#fff;text-shadow:0 3px 12px rgba(0,0,0,.9)}
.hero p{margin:0 0 18px;color:#EDE6DF;font-size:15px;background:rgba(0,0,0,.55);padding:10px 13px;width:fit-content;max-width:100%;letter-spacing:.5px}
.hero-btns{display:flex;gap:10px;flex-wrap:wrap}
.btn{padding:14px 26px;font-weight:700;font-size:13px;letter-spacing:1px;text-transform:uppercase;border-radius:0}
.btn-light{background:var(--off-white);color:#111}
.btn-light:hover{background:var(--gold);color:#1A120E}

/* PREVIEW */
.preview{max-width:1100px;margin:auto;padding:48px 18px;scroll-margin-top:80px}
.preview p{color:var(--gold);font-size:11px;letter-spacing:4px}
.preview h2{margin:8px 0 20px;font-size:34px;color:#F5EEE6}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.grid div{display:block;overflow:hidden;background:#201710;aspect-ratio:4/3;border:1px solid rgba(200,169,126,.15)}
.grid img{width:100%;height:100%;object-fit:cover;transition:transform .6s ease}
.grid div:hover img{transform:scale(1.04)}
.view-full{margin-top:22px;text-align:center}
.view-full a{display:inline-block;background:var(--off-white);color:#111;padding:15px 30px;font-weight:800;font-size:13px;letter-spacing:1px;text-transform:uppercase;border-radius:0}
.view-full a:hover{background:var(--gold)}
footer{text-align:center;padding:28px 16px;color:#A99A8D;font-size:12px;letter-spacing:.5px;border-top:1px solid #2E211B;line-height:1.9}

/* MODAL */
.modal{display:none;position:fixed;inset:0;background:rgba(26,18,14,.96);z-index:100;align-items:center;justify-content:center;padding:16px}
.modal.open{display:flex}
.modal-content{background:var(--black);border:1px solid #3A2A21;max-width:420px;width:100%;padding:28px;position:relative;border-radius:0}
.modal-content h2{color:var(--gold);margin-bottom:12px;letter-spacing:2px;font-size:26px}
.modal-content p{font-size:14px;opacity:.9;line-height:1.7}
.close{color:var(--gold);font-size:26px;position:absolute;top:8px;right:14px;cursor:pointer;line-height:1;background:none;border:none}
.close:hover{color:#fff}

@media(max-width:640px){.nav-links{display:none}#menuBtn{display:block}.hero-btns .btn{flex:1}.grid{grid-template-columns:1fr}.hero h2{font-size:42px}.preview h2{font-size:28px}}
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
    <b>Zema's <span style="color:#C8A97E">•</span></b>
    <button class="drawer-close" onclick="closeDrawer()">✕</button>
  </div>
  <a href="#preview" onclick="closeDrawer()">Preview</a>
  <a onclick="closeDrawer();openAbout()">About Me</a>
  <a href="https://vzmama0-boop.github.io/_/" onclick="closeDrawer()">View Full Gallery →</a>
  <small>Built for the love of cars<br>© 2026 Zema</small>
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
