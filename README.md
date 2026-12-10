
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zema's | Automotive Visuals</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
html{scroll-behavior:smooth}
body{background:#0F0F0F;color:#EDE6DF}
a{color:inherit;text-decoration:none}
nav{position:sticky;top:0;z-index:10;display:flex;justify-content:space-between;align-items:center;padding:14px 16px;background:#0F0F0F;border-bottom:1px solid #333}
nav h1{font-size:19px}
nav h1 span{color:#A0785A}
.nav-links{display:flex;gap:18px;list-style:none;align-items:center;font-size:14px}
#menuBtn{display:none;background:none;border:1px solid #444;color:#fff;font-size:22px;width:42px;height:42px;border-radius:10px}
.mobile-menu{display:none;background:#161616}
.mobile-menu.open{display:block}
.mobile-menu a{display:block;padding:16px 20px;border-bottom:1px solid #222}

/* HERO - NI YANG AKU BETULKAN, TULISAN JADI JELAS */
.hero{min-height:85vh;display:flex;flex-direction:column;justify-content:flex-end;padding:0 16px 36px;background:url('one.jpg') center/cover no-repeat;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.15) 0%,rgba(0,0,0,.55) 45%,rgba(0,0,0,.92) 100%)}
.hero>*{position:relative;z-index:2}
.hero small{
  letter-spacing:3px;color:#fff;font-weight:800;font-size:11px;
  background:rgba(0,0,0,.65);padding:8px 12px;border-radius:999px;
  display:inline-block;width:fit-content;
  text-shadow:0 1px 4px rgba(0,0,0,.8);
}
.hero h2{
  font-size:48px;line-height:1;margin:14px 0 10px;color:#fff;
  text-shadow:0 3px 12px rgba(0,0,0,.9), 0 1px 3px rgba(0,0,0,.9);
}
.hero p{
  margin:0 0 16px;color:#fff;font-size:15px;font-weight:600;
  background:rgba(0,0,0,.55);padding:10px 12px;border-radius:12px;width:fit-content;max-width:100%;
  text-shadow:0 1px 4px rgba(0,0,0,.8);
}
.hero-btns{display:flex;gap:10px;flex-wrap:wrap}
.btn{padding:13px 22px;border-radius:999px;font-weight:700;font-size:14px}
.btn-light{background:#EDE6DF;color:#111}
.btn-ghost{border:1px solid #fff;color:#fff;background:rgba(0,0,0,.35)}

.about{max-width:1100px;margin:auto;padding:40px 16px 10px;scroll-margin-top:70px}
.about-card{background:#1a1a1a;border-radius:20px;overflow:hidden}
.about-text{padding:26px}
.about-text p{color:#bbb;margin-top:10px}
.about-card img{width:100%;height:240px;object-fit:cover}
.preview{max-width:1100px;margin:auto;padding:36px 16px;scroll-margin-top:70px}
.preview h2{margin:6px 0 16px;font-size:28px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.grid div{display:block;border-radius:16px;overflow:hidden;background:#1a1a1a;aspect-ratio:4/3}
.grid img{width:100%;height:100%;object-fit:cover}
.view-full{margin-top:16px;text-align:center}
.view-full a{display:inline-block;background:#EDE6DF;color:#111;padding:14px 28px;border-radius:999px;font-weight:800}
footer{text-align:center;padding:24px 16px;color:#888;font-size:12px;border-top:1px solid #333}
@media(max-width:640px){.nav-links{display:none}#menuBtn{display:block}.hero-btns .btn{flex:1}.grid{grid-template-columns:1fr}.hero h2{font-size:38px}}
</style>
</head>
<body>
<nav>
<h1>Zema's <span>•</span></h1>
<ul class="nav-links">
<li><a href="#preview">Preview</a></li>
</ul>
<button id="menuBtn" onclick="toggleMenu()">☰</button>
</nav>
<div class="mobile-menu" id="mobileMenu">
<a href="#about" onclick="toggleMenu()">About</a>
<a href="#preview" onclick="toggleMenu()">Preview</a>
</div>

<section class="hero">
<small>SEPANG • JDM • TRACK DAY</small>
<h2>Automotive<br>Visuals</h2>
<p>Capturing moments at car events</p>
<div class="hero-btns">
<a class="btn btn-light" href="#preview">Preview ↓</a>
<a class="btn btn-ghost" href="#about">About Me</a>
</div>
</section>

<section class="about" id="about">
<div class="about-card">
<div class="about-text">
<p style="color:#A0785A;font-size:12px;letter-spacing:3px">ABOUT ME</p>
<h2 style="margin-top:8px">Hi, I am Zema.</h2>
<p>I enjoy car culture and created this platform to share automotive experiences and events with others who appreciate it.</p>
<p>All shots by me unless stated.</p>
</div>
<img src="event.jpg" alt="">
</div>
</section>

<section class="preview" id="preview">
<p style="color:#A0785A;font-size:12px;letter-spacing:3px">PREVIEW</p>
<h2>A Glimpse of My Gallery</h2>
<div class="grid">
<div><img src="moto.jpg" alt=""></div>
<div><img src="one.jpg" alt=""></div>
<div><img src="f1.jpg" alt=""></div>
<div><img src="event.jpg" alt=""></div>
</div>
<div class="view-full"><a href="https://vzmama0-boop.github.io/_/">View Full Gallery →</a></div>
</section>

<footer>© 2026 Zema — All shots by me unless stated<br>Built with passion in Malaysia</footer>
<script>
function toggleMenu(){document.getElementById('mobileMenu').classList.toggle('open')}
</script>
</body>
</html>
