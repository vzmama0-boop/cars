
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zema's | Automotive Visuals</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
html{scroll-behavior:smooth}
:root{--black:#0F0F0F;--brown:#6B4F3F;--soft-brown:#A0785A;--off-white:#EDE6DF}
body{background:var(--black);color:var(--off-white)}
a{color:inherit;text-decoration:none}
nav{position:sticky;top:0;z-index:10;display:flex;justify-content:space-between;align-items:center;padding:14px 16px;background:#0F0F0F;border-bottom:1px solid #333}
nav h1{font-size:19px}
nav h1 span{color:var(--soft-brown)}
.nav-links{display:flex;gap:18px;list-style:none;align-items:center;font-size:14px}
.nav-links a{cursor:pointer}
#menuBtn{display:none;background:none;border:1px solid #444;color:#fff;font-size:22px;width:42px;height:42px;border-radius:10px}
.mobile-menu{display:none;background:#161616}
.mobile-menu.open{display:block}
.mobile-menu a{display:block;padding:16px 20px;border-bottom:1px solid #222;cursor:pointer}

/* HERO - TULISAN JELAS */
.hero{min-height:85vh;display:flex;flex-direction:column;justify-content:flex-end;padding:0 16px 36px;background:url('one.jpg') center/cover no-repeat;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.15) 0%,rgba(0,0,0,.55) 45%,rgba(0,0,0,.92) 100%)}
.hero>*{position:relative;z-index:2}
.hero small{letter-spacing:3px;color:#fff;font-weight:800;font-size:11px;background:rgba(0,0,0,.65);padding:8px 12px;border-radius:999px;display:inline-block;width:fit-content;text-shadow:0 1px 4px rgba(0,0,0,.8)}
.hero h2{font-size:48px;line-height:1;margin:14px 0 10px;color:#fff;text-shadow:0 3px 12px rgba(0,0,0,.9),0 1px 3px rgba(0,0,0,.9)}
.hero p{margin:0 0 16px;color:#fff;font-size:15px;font-weight:600;background:rgba(0,0,0,.55);padding:10px 12px;border-radius:12px;width:fit-content;max-width:100%;text-shadow:0 1px 4px rgba(0,0,0,.8)}
.hero-btns{display:flex;gap:10px;flex-wrap:wrap}
.btn{padding:13px 22px;border-radius:999px;font-weight:700;font-size:14px}
.btn-light{background:var(--off-white);color:#111}
.preview{max-width:1100px;margin:auto;padding:36px 16px;scroll-margin-top:70px}
.preview h2{margin:6px 0 16px;font-size:28px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.grid div{display:block;border-radius:16px;overflow:hidden;background:#1a1a1a;aspect-ratio:4/3}
.grid img{width:100%;height:100%;object-fit:cover}
.view-full{margin-top:16px;text-align:center}
.view-full a{display:inline-block;background:var(--off-white);color:#111;padding:14px 28px;border-radius:999px;font-weight:800}
footer{text-align:center;padding:24px 16px;color:#888;font-size:12px;border-top:1px solid #333}

/* MODAL - IKUT DESIGN KAU, CUMA AKU KEMASKAN */
.modal{display:none;position:fixed;inset:0;background:rgba(15,15,15,.95);z-index:100;align-items:center;justify-content:center;padding:16px}
.modal.open{display:flex}
.modal-content{background:var(--black);border:1px solid var(--soft-brown);max-width:400px;width:100%;padding:25px;position:relative;border-radius:16px}
.modal-content h2{color:var(--soft-brown);margin-bottom:10px;letter-spacing:2px}
.modal-content p{font-size:14px;opacity:.9;line-height:1.6}
.close{color:var(--soft-brown);font-size:26px;position:absolute;top:8px;right:14px;cursor:pointer;line-height:1;background:none;border:none}
.close:hover{color:var(--brown)}

@media(max-width:640px){.nav-links{display:none}#menuBtn{display:block}.hero-btns .btn{flex:1}.grid{grid-template-columns:1fr}.hero h2{font-size:38px}}
</style>
</head>
<body>
<nav>
<h1>Zema's <span>•</span></h1>
<ul class="nav-links">
<li><a href="#preview">Preview</a></li>
<li><a onclick="openAbout()">About Me</a></li>
</ul>
<button id="menuBtn" onclick="toggleMenu()">☰</button>
</nav>
<div class="mobile-menu" id="mobileMenu">
<a href="#preview" onclick="toggleMenu()">Preview</a>
<a onclick="toggleMenu();openAbout()">About Me</a>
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
<p style="color:#A0785A;font-size:12px;letter-spacing:3px">PREVIEW</p>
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

<!-- MODAL ABOUT ME - DESIGN KAU -->
<div id="aboutModal" class="modal" onclick="if(event.target===this) closeAbout()">
  <div class="modal-content">
    <button class="close" onclick="closeAbout()">&times;</button>
    <h2>About Me</h2>
    <p>Hi I am Zema. I enjoy car culture and created this platform to share automotive experiences and events with others who appreciate it.</p>
    <p style="margin-top:12px;color:#A0785A;font-weight:700">MEETS • EVENTS • TRACK DAY</p>
  </div>
</div>

<script>
function toggleMenu(){document.getElementById('mobileMenu').classList.toggle('open')}
function openAbout(){document.getElementById('aboutModal').classList.add('open');document.body.style.overflow='hidden'}
function closeAbout(){document.getElementById('aboutModal').classList.remove('open');document.body.style.overflow=''}
document.addEventListener('keydown',function(e){if(e.key==='Escape') closeAbout()})
</script>
</body>
</html>
