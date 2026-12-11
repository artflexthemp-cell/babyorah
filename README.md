
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#081329">
<title>BABYORAH | Official Creator Website</title>
<meta name="description" content="The official BABYORAH website — Lekompo dance, music and community.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet">

<style>
:root {
--navy:#06152f;
--navy2:#0a2450;
--blue:#1769e0;
--violet:#287fe8;
--gold:#69b5ff;
--white:#f7faff;
--muted:#a9c1e4;
--line:rgba(115,174,255,.18);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--navy);color:var(--white);font-family:"DM Sans",sans-serif;overflow-x:hidden}
a{color:inherit;text-decoration:none}
button{font:inherit;cursor:pointer}
.glow{position:fixed;inset:0;pointer-events:none;z-index:-1;background:radial-gradient(ellipse at 12% 15%,rgba(40,87,184,.25),transparent 34%),radial-gradient(ellipse at 88% 42%,rgba(23,105,224,.22),transparent 35%),linear-gradient(145deg,#071126,#0b1934 58%,#090f22)}
.glow:after{content:"";position:absolute;inset:0;background-image:linear-gradient(rgba(255,255,255,.018) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.018) 1px,transparent 1px);background-size:48px 48px}
header{position:sticky;top:0;z-index:20;background:rgba(7,17,38,.92);backdrop-filter:blur(18px);border-bottom:1px solid var(--line)}
.nav{max-width:1160px;margin:auto;padding:16px 24px;display:flex;align-items:center;justify-content:space-between;gap:20px}
.brand{font-weight:800;letter-spacing:.16em;font-size:17px}
.brand span{color:var(--gold)}
.links{display:flex;gap:25px;align-items:center;color:#d3dced;font-size:13px}
.links a:hover{color:var(--gold)}
.pill{border:1px solid rgba(105,181,255,.65);border-radius:99px;padding:10px 17px;color:var(--gold);font-size:12px;font-weight:700;letter-spacing:.05em}
.menu{display:none;background:none;border:1px solid var(--line);color:white;border-radius:10px;padding:8px 11px}
main{max-width:1160px;margin:auto;padding:0 24px}
.hero{min-height:680px;display:grid;grid-template-columns:1.05fr .95fr;align-items:center;gap:54px;padding:70px 0 80px}
.eyebrow{color:var(--gold);letter-spacing:.28em;font-size:11px;font-weight:700;text-transform:uppercase}
h1{font-family:"Playfair Display",serif;font-size:clamp(58px,9vw,112px);line-height:.94;margin:20px 0 18px;letter-spacing:-.045em}
h1 span{color:transparent;-webkit-text-stroke:1px rgba(105,181,255,.9)}
.slogan{font-family:"Playfair Display",serif;font-size:clamp(20px,2.6vw,28px);line-height:1.4;color:#e7eaf3;max-width:530px}
.intro{color:var(--muted);line-height:1.8;max-width:470px;font-size:14px;margin:22px 0 30px}
.actions{display:flex;gap:13px;flex-wrap:wrap}
.btn{border:0;border-radius:99px;padding:14px 22px;font-size:12px;font-weight:700;letter-spacing:.07em;text-transform:uppercase}
.primary{background:linear-gradient(110deg,#145bd0,#3195ff);color:white;box-shadow:0 12px 35px rgba(40,87,184,.25)}
.secondary{border:1px solid var(--line);background:rgba(255,255,255,.04);color:white}
.hero-art{min-height:450px;position:relative;display:grid;place-items:center}
.orbit{width:min(390px,80vw);aspect-ratio:1;border-radius:50%;border:1px solid rgba(105,181,255,.32);display:grid;place-items:center;position:relative;box-shadow:0 0 90px rgba(40,87,184,.13),inset 0 0 70px rgba(23,105,224,.12)}
.orbit:before,.orbit:after{content:"";position:absolute;border-radius:50%;border:1px solid rgba(255,255,255,.09)}
.orbit:before{inset:25px}.orbit:after{inset:55px}
.monogram{font-family:"Playfair Display",serif;font-size:clamp(100px,18vw,180px);font-weight:800;letter-spacing:-.1em;padding-right:20px;color:transparent;-webkit-text-stroke:1px rgba(238,246,255,.9)}
.orbit-label{position:absolute;bottom:20px;right:-18px;background:#101f40;border:1px solid var(--line);padding:15px 18px;border-radius:14px;font-size:11px;letter-spacing:.12em;color:var(--gold)}
.floating{position:absolute;top:35px;left:0;color:#b8c9e7;font-size:10px;letter-spacing:.2em;writing-mode:vertical-rl}
section{padding:78px 0;border-top:1px solid var(--line)}
.section-head{display:flex;justify-content:space-between;align-items:end;gap:25px;margin-bottom:30px}
.section-head h2{font:700 clamp(32px,5vw,48px) "Playfair Display",serif;margin:10px 0 0}
.section-head p{color:var(--muted);max-width:390px;font-size:13px;line-height:1.7;margin:0}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:45px}
.stat{padding:23px;border:1px solid var(--line);border-radius:16px;background:rgba(255,255,255,.035)}
.stat strong{display:block;font:700 30px "Playfair Display",serif;color:var(--gold)}
.stat small{color:var(--muted);font-size:11px;letter-spacing:.12em;text-transform:uppercase}
.feature-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.feature{padding:25px;border-radius:18px;background:linear-gradient(145deg,rgba(23,105,224,.22),rgba(255,255,255,.025));border:1px solid var(--line);min-height:180px}
.feature .num{color:var(--gold);font-size:11px;letter-spacing:.2em}
.feature h3{font:700 23px "Playfair Display",serif;margin:25px 0 8px}
.feature p{color:var(--muted);font-size:13px;line-height:1.7;margin:0}
.video-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
.video{border:1px solid var(--line);background:rgba(255,255,255,.035);border-radius:16px;overflow:hidden;transition:.25s}
.video:hover{transform:translateY(-4px);border-color:rgba(105,181,255,.55)}
.video-art{aspect-ratio:9/12;background:radial-gradient(circle at 50% 35%,rgba(23,105,224,.45),transparent 35%),linear-gradient(145deg,#123d7e,#07152d);display:grid;place-items:center;position:relative}
.play{width:58px;height:58px;border-radius:50%;display:grid;place-items:center;border:1px solid rgba(255,255,255,.55);background:rgba(8,19,41,.45);font-size:19px;padding-left:4px}
.video-art:after{content:"BABYORAH";position:absolute;bottom:18px;left:18px;font-size:10px;letter-spacing:.25em;color:rgba(255,255,255,.7)}
.video-info{padding:14px 15px;display:flex;justify-content:space-between;align-items:center;gap:10px}
.video-info span{font-size:12px;color:#e7edf8}
.watch{color:var(--gold);font-size:11px;font-weight:700;white-space:nowrap}
.community{display:grid;grid-template-columns:1fr 1fr;gap:30px;align-items:center}
.community-panel{padding:28px;border:1px solid var(--line);border-radius:20px;background:linear-gradient(140deg,rgba(40,87,184,.2),rgba(23,105,224,.12))}
.community-panel h3{font:700 28px "Playfair Display",serif;margin:0 0 10px}
.community-panel p{color:var(--muted);font-size:13px;line-height:1.7}
.profile{border:1px solid var(--line);border-radius:20px;padding:28px}
.profile h3{font:700 25px "Playfair Display",serif;margin:0 0 8px}
.profile p{color:var(--muted);font-size:13px;line-height:1.7}
.profile a{color:var(--gold);font-size:13px;font-weight:700}
.notice{font-size:11px!important;color:#91a3c4!important;margin-top:14px}
footer{border-top:1px solid var(--line);padding:28px 24px;color:var(--muted);font-size:11px}
.foot{max-width:1160px;margin:auto;display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}
.like-button{display:inline-flex;align-items:center;gap:10px}
.like-button.liked{background:linear-gradient(110deg,#0d4ebd,#287fe8)}
.heart{font-size:18px}
@media(max-width:800px){
.hero{grid-template-columns:1fr;gap:15px;padding-top:65px}
.hero-art{min-height:340px;grid-row:1}
.hero-copy{grid-row:2}
.orbit{width:290px}.monogram{font-size:130px}
.links{display:none;position:absolute;top:64px;left:0;right:0;padding:20px 24px;background:#09152d;flex-direction:column;align-items:flex-start;border-bottom:1px solid var(--line)}
.links.show{display:flex}.menu{display:block}
.feature-grid{grid-template-columns:1fr}
.video-grid{grid-template-columns:repeat(2,1fr)}
.community{grid-template-columns:1fr}
.section-head{display:block}.section-head p{margin-top:12px}
}
@media(max-width:460px){
main{padding:0 18px}.nav{padding:14px 18px}
.video-grid{grid-template-columns:1fr 1fr;gap:9px}
.video-info{padding:11px}.video-info span{font-size:10px}
.watch{font-size:10px}.stats{gap:8px}
.stat{padding:15px 12px}.stat strong{font-size:24px}
.stat small{font-size:9px}.hero{min-height:auto;padding-bottom:65px}
}
</style>
</head>

<body>
<div class="glow"></div>

<header>
<nav class="nav">
<a class="brand" href="#home">BABY<span>ORAH</span></a>
<div class="links" id="navLinks">
<a href="#about">ABOUT</a>
<a href="#videos">VIDEOS</a>
<a href="#community">COMMUNITY</a>
<a href="#follow">LIKE</a>
</div>
<div style="display:flex;gap:10px;align-items:center">
<a class="pill" href="https://www.tiktok.com/@toplessorah" target="_blank" rel="noopener">TIKTOK ↗</a>
<button class="menu" id="menuBtn" aria-label="Open menu">☰</button>
</div>
</nav>
</header>

<main>
<div class="hero" id="home">
<div class="hero-copy">
<div class="eyebrow">THE OFFICIAL CREATOR EXPERIENCE</div>
<h1>BABY<span>ORAH</span></h1>
<div class="slogan">“I don't cause trouble, I'm trouble itself.”</div>
<p class="intro">A home for the dance, the music and the moments. Step into BABYORAH's world of Lekompo energy, performance and personality.</p>
<div class="actions">
<a class="btn primary" href="#videos">Explore videos</a>
<a class="btn secondary" href="https://www.tiktok.com/@toplessorah" target="_blank" rel="noopener">Visit TikTok ↗</a>
</div>
<div class="stats">
<div class="stat"><strong id="heroLikeCount">0</strong><small>Website likes</small></div>
<div class="stat"><strong>19</strong><small>Featured videos</small></div>
<div class="stat"><strong>∞</strong><small>Good energy</small></div>
</div>
</div>
<div class="hero-art">
<div class="floating">LEKOMPO · DANCE · MUSIC · COMMUNITY</div>
<div class="orbit"><div class="monogram">B</div><div class="orbit-label">OFFICIAL · BABYORAH</div></div>
</div>
</div>

<section id="about">
<div class="section-head">
<div><div class="eyebrow">GET TO KNOW THE CREATOR</div><h2>More than a moment.</h2></div>
<p>A digital stage celebrating movement, sound and self-expression. This space grows with every new performance and every fan who joins the community.</p>
</div>
<div class="feature-grid">
<article class="feature"><div class="num">01 / DANCE</div><h3>Lekompo energy</h3><p>Dance clips, signature moves and performances that bring the rhythm to life.</p></article>
<article class="feature"><div class="num">02 / MUSIC</div><h3>Sound & feeling</h3><p>Singing moments, music covers and favourite sounds shared with her audience.</p></article>
<article class="feature"><div class="num">03 / COMMUNITY</div><h3>The fan circle</h3><p>A place for supporters to follow the journey and celebrate new content together.</p></article>
</div>
</section>

<section id="videos">
<div class="section-head">
<div><div class="eyebrow">THE VIDEO COLLECTION</div><h2>Watch the moments.</h2></div>
<p>Selected TikTok posts, arranged as a creator gallery. Open any card to watch the original video on TikTok.</p>
</div>
<div class="video-grid" id="videoGrid"></div>
<p class="notice">TikTok short links are used for now. Some videos may open in the TikTok app or browser depending on TikTok's sharing and playback settings.</p>
</section>

<section id="community">
<div class="section-head">
<div><div class="eyebrow">THE COMMUNITY</div><h2>Be part of the story.</h2></div>
<p>A place for supporters to discover BABYORAH's latest content and celebrate the journey together.</p>
</div>
<div class="community">
<div class="community-panel">
<h3>Welcome to the BABYORAH community</h3>
<p>Enjoy the videos, share the website with friends and show your support by pressing the Like button.</p>
<div class="join-row">
<a class="btn primary" href="#videos">Explore videos</a>
<a class="btn secondary" href="#follow">Leave a like</a>
</div>
</div>
<div class="profile">
<div class="eyebrow">CREATOR PROFILE</div>
<h3>@toplessorah</h3>
<p>Follow BABYORAH on TikTok for the latest dance and music posts.</p>
<a href="https://www.tiktok.com/@toplessorah" target="_blank" rel="noopener">OPEN TIKTOK PROFILE ↗</a>
</div>
</div>
</section>

<section id="follow">
<div class="section-head">
<div><div class="eyebrow">SHOW YOUR SUPPORT</div><h2>Leave BABYORAH a like.</h2></div>
<p>Enjoying the website? Press Like to show your support. You can press it again whenever you want.</p>
</div>

<div class="community-panel" style="display:flex;justify-content:space-between;align-items:center;gap:20px;flex-wrap:wrap">
<div>
<div class="eyebrow">YOUR WEBSITE LIKES</div>
<h3 style="font:700 42px 'Playfair Display',serif;margin:10px 0" id="likeCount">0</h3>
<p style="margin:0;color:var(--muted);font-size:13px">Likes recorded on this device</p>
</div>
<button class="btn primary like-button" id="likeBtn" type="button">
<span class="heart">♥</span>
<span>LIKE BABYORAH</span>
</button>
</div>
<p class="notice" id="likeStatus" aria-live="polite">Your likes are saved on this device.</p>
</section>
</main>

<footer>
<div class="foot">
<span>© <span id="year"></span> BABYORAH · All rights reserved.</span>
<span>Designed by COMPASSION DIGITAL</span>
<a href="https://www.tiktok.com/@toplessorah" target="_blank" rel="noopener">@toplessorah ↗</a>
</div>
</footer>

<script>
"use strict";

// ===========================================
// BABYORAH VIDEO COLLECTION
// ===========================================

const videos = [
"https://vm.tiktok.com/ZSGj5mAab/",
"https://vm.tiktok.com/ZSGj5ukAW/",
"https://vm.tiktok.com/ZSGj5rbdB/",
"https://vm.tiktok.com/ZSGj5hdMG/",
"https://vm.tiktok.com/ZSGj52XcC/",
"https://vm.tiktok.com/ZSGj5hvhR/",
"https://vm.tiktok.com/ZSGj523bu/",
"https://vm.tiktok.com/ZSGj5jQgq/",
"https://vm.tiktok.com/ZSGj5NBgR/",
"https://vm.tiktok.com/ZSGj5SMck/",
"https://vm.tiktok.com/ZSGj5sq2o/",
"https://vm.tiktok.com/ZSGja1rA6/",
"https://vm.tiktok.com/ZSGj5XwY6/",
"https://vm.tiktok.com/ZSGj57Xjj/",
"https://vm.tiktok.com/ZSGj5gyUT/",
"https://vm.tiktok.com/ZSGj5q7V8/",
"https://vm.tiktok.com/ZSGj5cC9g/",
"https://vm.tiktok.com/ZSGj5cTGL/",
"https://vm.tiktok.com/ZSGj5qa6Q/"
];

const grid = document.getElementById("videoGrid");

videos.forEach((url, i) => {
  const card = document.createElement("article");
  card.className = "video";

  const link = document.createElement("a");
  link.href = url;
  link.target = "_blank";
  link.rel = "noopener";

  const art = document.createElement("div");
  art.className = "video-art";

  const play = document.createElement("div");
  play.className = "play";
  play.textContent = "▶";

  const info = document.createElement("div");
  info.className = "video-info";

  const label = document.createElement("span");
  label.textContent = "Featured video " + String(i + 1).padStart(2, "0");

  const watch = document.createElement("b");
  watch.className = "watch";
  watch.textContent = "WATCH ↗";

  art.appendChild(play);
  info.append(label, watch);
  link.append(art, info);
  card.appendChild(link);
  grid.appendChild(card);
});

// ===========================================
// MOBILE NAVIGATION
// ===========================================

document.getElementById("year").textContent = new Date().getFullYear();

document.getElementById("menuBtn").addEventListener("click", () => {
  document.getElementById("navLinks").classList.toggle("show");
});

document.querySelectorAll("#navLinks a").forEach(link => {
  link.addEventListener("click", () => {
    document.getElementById("navLinks").classList.remove("show");
  });
});

// ===========================================
// BABYORAH LIKE COUNTER
// ===========================================

const likeBtn = document.getElementById("likeBtn");
const likeCount = document.getElementById("likeCount");
const heroLikeCount = document.getElementById("heroLikeCount");
const likeStatus = document.getElementById("likeStatus");

let totalLikes = 0;

try {
  totalLikes = Number(localStorage.getItem("babyorah_likes")) || 0;
  if (!Number.isSafeInteger(totalLikes) || totalLikes < 0) {
    totalLikes = 0;
  }
} catch (error) {
  totalLikes = 0;
}

function updateLikeDisplay() {
  const formatted = totalLikes.toLocaleString();

  likeCount.textContent = formatted;
  heroLikeCount.textContent = formatted;
}

likeBtn.addEventListener("click", () => {
  totalLikes++;

  try {
    localStorage.setItem("babyorah_likes", String(totalLikes));
    likeStatus.textContent = "Thank you for supporting BABYORAH!";
  } catch (error) {
    likeStatus.textContent = "Like counted for this visit, but this browser could not save it.";
  }

  updateLikeDisplay();

  likeBtn.classList.add("liked");
  likeBtn.innerHTML = '<span class="heart">♥</span><span>LIKED!</span>';

  setTimeout(() => {
    likeBtn.classList.remove("liked");
    likeBtn.innerHTML = '<span class="heart">♥</span><span>LIKE BABYORAH</span>';
  }, 650);
});

updateLikeDisplay();

</script>
</body>
</html>
