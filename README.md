
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TRIBE — Find Your People</title>
<meta name="description" content="Discover adventures, find your people and experience more with TRIBE.">
<style>
:root{
--bg:#101812;--panel:#19251c;--lime:#c5ef78;
--white:#f5f7f1;--muted:#a6b1a5;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--white);
font-family:Arial,Helvetica,sans-serif}
a{text-decoration:none;color:inherit}
nav{height:76px;padding:0 7%;display:flex;
align-items:center;justify-content:space-between;
border-bottom:1px solid #29352c}
.logo{font-size:30px;font-weight:900;letter-spacing:5px}
.navlinks{display:flex;gap:28px;font-size:14px}
.navlinks a:hover{color:var(--lime)}
.navbutton{background:var(--lime);color:#142014;
padding:13px 20px;border-radius:3px;font-weight:bold}
.hero{min-height:590px;padding:100px 8%;
background:linear-gradient(90deg,#101812 0%,rgba(16,24,18,.87) 48%,rgba(16,24,18,.15)),
url('https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=1800') center/cover}
.eyebrow{color:var(--lime);font-size:12px;
letter-spacing:4px;font-weight:bold}
h1{font-size:clamp(55px,9vw,105px);line-height:.98;
letter-spacing:-4px;margin:28px 0}
.hero p{max-width:520px;font-size:18px;
line-height:1.8;color:#d0d8cf}
.cta{display:inline-block;margin-top:30px;
background:var(--lime);color:#172116;padding:17px 27px;
font-weight:bold;border-radius:3px}
section{padding:85px 8%}
.heading{font-size:clamp(30px,5vw,48px);margin:17px 0 35px}
.sub{color:var(--muted);line-height:1.7}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.activity{height:300px;border-radius:7px;overflow:hidden;
position:relative;background-position:center;background-size:cover}
.activity:after{content:"";position:absolute;inset:0;
background:linear-gradient(transparent 35%,rgba(0,0,0,.85))}
.activity div{position:absolute;z-index:1;bottom:24px;left:23px}
.activity h3{font-size:25px;margin-bottom:8px}
.activity p{font-size:13px;color:#e0e5dd}
.activity:hover{transform:translateY(-4px);transition:.25s}
.community{background:var(--panel)}
.communitybox{display:grid;grid-template-columns:1fr 1fr;gap:45px;align-items:center}
.community img{width:100%;height:350px;object-fit:cover;border-radius:7px}
.features{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:35px}
.feature{background:var(--panel);padding:27px;border-radius:6px}
.feature h3{margin:12px 0}
.feature p{color:var(--muted);line-height:1.6;font-size:14px}
.join{text-align:center;background:var(--lime);color:#172116}
.join .eyebrow{color:#40512d}
.join p{max-width:520px;margin:auto;line-height:1.7}
.join .cta{background:#172116;color:white}
footer{padding:35px 8%;display:flex;justify-content:space-between;
gap:15px;flex-wrap:wrap;color:var(--muted);font-size:13px}
@media(max-width:750px){
nav{padding:0 5%;height:68px}
.logo{font-size:24px}
.navlinks{gap:12px;font-size:12px}
.navlinks a:nth-child(2){display:none}
.navbutton{padding:10px 12px;font-size:12px}
.hero{padding:90px 6%;min-height:530px}
section{padding:65px 6%}
.grid{grid-template-columns:repeat(2,1fr);gap:12px}
.activity{height:220px}
.activity h3{font-size:19px}
.communitybox{grid-template-columns:1fr}
.features{grid-template-columns:1fr}
h1{letter-spacing:-2px}
}
@media(max-width:400px){
.grid{grid-template-columns:1fr}
.activity{height:250px}
}
</style>
</head>
<body>

<nav>
<div class="logo">TRIBE.</div>
<div class="navlinks">
<a href="#discover">Discover</a>
<a href="#community">Community</a>
<a href="#about">About</a>
</div>
<a class="navbutton" href="#join">JOIN TRIBE ↗</a>
</nav>

<header class="hero">
<div class="eyebrow">DISCOVER • CONNECT • EXPERIENCE</div>
<h1>FIND YOUR<br>PEOPLE.<br>LIVE MORE.</h1>
<p>Life happens beyond the ordinary. Discover new experiences, meet like-minded people and create stories worth sharing.</p>
<a class="cta" href="#discover">EXPLORE EXPERIENCES ↗</a>
</header>

<section id="discover">
<div class="eyebrow">YOUR WORLD IS WAITING</div>
<h2 class="heading">Find your next adventure.</h2>
<p class="sub">One community. Endless possibilities.</p>
<br>
<div class="grid">
<a class="activity" href="#join" style="background-image:url('https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=800')"><div><h3>Scuba Diving</h3><p>Discover another world.</p></div></a>
<a class="activity" href="#join" style="background-image:url('https://images.unsplash.com/photo-1522163182402-834f871fd851?w=800')"><div><h3>Skydiving</h3><p>Feel the freedom.</p></div></a>
<a class="activity" href="#join" style="background-image:url('https://images.unsplash.com/photo-1551632811-561732d1e306?w=800')"><div><h3>Trekking</h3><p>Find your trail.</p></div></a>
<a class="activity" href="#join" style="background-image:url('https://images.unsplash.com/photo-1517649763962-0c623066013b?w=800')"><div><h3>Cycling</h3><p>Go further together.</p></div></a>
<a class="activity" href="#join" style="background-image:url('https://images.unsplash.com/photo-1552674605-db6ffd4facb5?w=800')"><div><h3>Running</h3><p>Move with your people.</p></div></a>
<a class="activity" href="#join" style="background-image:url('https://images.unsplash.com/photo-1530549387789-4c1017266635?w=800')"><div><h3>Swimming</h3><p>Make every moment count.</p></div></a>
</div>
</section>

<section class="community" id="community">
<div class="communitybox">
<div>
<div class="eyebrow">MORE THAN AN ACTIVITY</div>
<h2 class="heading">Experiences are better together.</h2>
<p class="sub">Meet people who share your passion. Discover local communities. Find your next adventure partner. TRIBE brings people together through the things they love doing.</p>
<a class="cta" href="#join">BECOME PART OF TRIBE ↗</a>
</div>
<img src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac?w=1000" alt="Friends enjoying an outdoor adventure">
</div>
</section>

<section id="about">
<div class="eyebrow">THE TRIBE PHILOSOPHY</div>
<h2 class="heading">A world beyond screens.</h2>
<p class="sub">We believe the best stories are experienced, not scrolled. TRIBE is being built to connect people, activities, adventure centres and communities through real-world experiences.</p>
<div class="features">
<div class="feature"><div>01</div><h3>Discover</h3><p>Find experiences and activities that match your interests.</p></div>
<div class="feature"><div>02</div><h3>Connect</h3><p>Meet people who share your passion for adventure.</p></div>
<div class="feature"><div>03</div><h3>Experience</h3><p>Turn plans into memories and make every day count.</p></div>
</div>
</section>

<section class="join" id="join">
<div class="eyebrow">THE MOVEMENT STARTS WITH YOU</div>
<h2 class="heading">Your people are out there.</h2>
<p>Discover the world. Find your community. Make life an adventure.</p>
<a class="cta" href="mailto:hello@tribe.example?subject=Join%20TRIBE">JOIN THE MOVEMENT ↗</a>
</section>

<footer>
<strong>TRIBE.</strong>
<span>Discover. Connect. Experience.</span>
<span>© 2026 TRIBE</span>
</footer>
</body>
</html>
