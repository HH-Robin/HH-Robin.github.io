
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10152f">
<title>Celestial Reverie ✦</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  min-height: 100svh;
  color: white;
  font-family: "Segoe UI", sans-serif;
  background: #10152f;
  overflow-x: hidden;
}

/* 星空背景 */
body::before {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -2;
  background:
    linear-gradient(
      180deg,
      rgba(8,12,35,.12),
      rgba(12,15,48,.45) 50%,
      rgba(9,12,37,.85)
    ),
    url("https://github.com/user-attachments/assets/541a47cb-202e-425e-96f5-fc1e66160592")
    53% center / cover no-repeat;
  transform: scale(1.02);
}

body::after {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background: radial-gradient(
    ellipse at center,
    transparent 20%,
    rgba(5,8,30,.35) 100%
  );
}

/* 主页面 */
.container {
  width: 100%;
  min-height: 100vh;
  min-height: 100svh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 45px 20px;
}

.content {
  width: 100%;
  max-width: 480px;
  text-align: center;
  animation: fadeIn 1.5s ease both;
}

/* 顶部装饰 */
.ornament {
  color: #ffd9ee;
  font-size: 19px;
  letter-spacing: 7px;
  margin-bottom: 17px;
  text-shadow: 0 0 15px #ff9fd0;
}

/* 主标题 */
.title {
  font-family: Georgia, serif;
  font-size: clamp(32px, 8vw, 43px);
  font-weight: 500;
  letter-spacing: 1px;
  margin: 0 0 12px;
  text-shadow:
    0 0 12px #ff9fd0,
    0 0 30px #8c9fff;
  animation: float 4s ease-in-out infinite;
}

.subtitle {
  font-size: 15px;
  letter-spacing: 1.5px;
  color: #e6ddff;
  line-height: 1.8;
  margin-bottom: 34px;
}

/* 玻璃卡片 */
.card {
  background: rgba(16,20,57,.60);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(220,210,255,.35);
  border-radius: 22px;
  padding: 23px 21px;
  margin-bottom: 19px;
  box-shadow: 0 8px 35px rgba(0,0,0,.2);
  animation: rise 1s ease both;
}

.card h2 {
  font-family: Georgia, serif;
  font-weight: normal;
  font-size: 22px;
  color: #ffd9ee;
  margin: 0 0 17px;
  text-shadow: 0 0 12px #d5a5ff;
}

.card p {
  font-size: 15px;
  line-height: 1.9;
  color: #f2efff;
  margin: 5px 0;
}

.favorite {
  display: inline-block;
  margin-top: 12px;
  padding: 9px 19px;
  border-radius: 30px;
  background: rgba(191,173,255,.14);
  border: 1px solid rgba(211,194,255,.4);
  color: #ffe1f2;
}

/* 生日卡片 */
.bd {
  border: 1px solid rgba(232,199,122,.8);
  border-radius: 22px;
  overflow: hidden;
  background: linear-gradient(
    145deg,
    rgba(14,19,57,.88),
    rgba(46,39,105,.78)
  );
  box-shadow: 0 0 25px rgba(232,199,122,.16);
  margin-bottom: 19px;
}

.bd summary {
  list-style: none;
  cursor: pointer;
  padding: 20px 12px;
  color: #ffe3a3;
  font-size: 16px;
  letter-spacing: 1px;
  transition: .3s;
}

.bd summary::-webkit-details-marker {
  display: none;
}

.bd summary:hover {
  background: rgba(255,255,255,.06);
  text-shadow: 0 0 15px #ffd36e;
}

.bd[open] summary {
  border-bottom: 1px solid rgba(232,199,122,.3);
}

.inner {
  padding: 22px 17px;
  animation: rise .5s ease both;
}

.inner h3 {
  color: #ffe3a3;
  font-family: Georgia, serif;
  font-size: 21px;
  font-weight: normal;
  margin: 0 0 8px;
}

.inner p {
  color: #e9e5ff;
  font-size: 13px;
  line-height: 1.8;
}

/* 倒计时 */
.countdown {
  display: flex;
  gap: 8px;
  margin: 20px 0;
}

.countdown div {
  flex: 1;
  min-width: 0;
  padding: 12px 3px;
  border-radius: 12px;
  border: 1px solid rgba(232,199,122,.55);
  background: rgba(255,255,255,.07);
  font-size: 11px;
  color: #e8dcff;
}

.countdown span {
  display: block;
  font-family: Georgia, serif;
  font-size: 25px;
  color: #ffe3a3;
  margin-bottom: 5px;
  font-variant-numeric: tabular-nums;
}

/* 时钟 */
.clock {
  position: relative;
  width: 180px;
  height: 180px;
  margin: 22px auto;
  border-radius: 50%;
  border: 5px double #e8c77a;
  background: radial-gradient(#292765,#090c28);
  box-shadow:
    0 0 25px rgba(111,125,255,.5),
    inset 0 0 25px #000;
}

.clock::before {
  content: "";
  position: absolute;
  inset: 6px;
  border-radius: 50%;
  background: repeating-conic-gradient(
    #e8c77a 0deg 1deg,
    transparent 1deg 30deg
  );
  -webkit-mask: radial-gradient(transparent 65%, #000 66%);
  mask: radial-gradient(transparent 65%, #000 66%);
}

.clock b {
  position: absolute;
  font-family: Georgia, serif;
  color: #ffe3a3;
  font-size: 13px;
  transform: translate(-50%,-50%);
}

.clock i {
  position: absolute;
  left: 50%;
  bottom: 50%;
  transform-origin: bottom;
  border-radius: 4px;
}

#hh {
  width: 5px;
  height: 39px;
  margin-left: -2.5px;
  background: white;
}

#mh {
  width: 3px;
  height: 57px;
  margin-left: -1.5px;
  background: #b7c4ff;
}

#sh {
  width: 2px;
  height: 66px;
  margin-left: -1px;
  background: #ff8fc8;
  box-shadow: 0 0 8px #ff8fc8;
}

.clock em {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 10px;
  height: 10px;
  margin: -5px;
  border-radius: 50%;
  background: #e8c77a;
  z-index: 2;
}

/* X 按钮 */
.btn {
  display: block;
  text-decoration: none;
  color: #20183e;
  font-weight: bold;
  letter-spacing: 1px;
  background: linear-gradient(90deg,#ffb3d9,#c1caff);
  border-radius: 40px;
  padding: 14px;
  margin-top: 20px;
  box-shadow: 0 0 18px rgba(255,179,217,.25);
  transition: .3s;
}

.btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 0 25px #ffb3d9;
}

/* 底部 */
.footer {
  font-size: 12px;
  color: rgba(230,225,255,.7);
  letter-spacing: 2px;
  margin-top: 27px;
}

/* 飘落花瓣 */
.petals i {
  position: fixed;
  top: -30px;
  pointer-events: none;
  z-index: 5;
  font-style: normal;
  animation: fall linear infinite;
  opacity: .8;
}

/* 动画 */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes rise {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes float {
  50% { transform: translateY(-6px); }
}

@keyframes fall {
  to {
    transform: translate(70px,110vh) rotate(360deg);
  }
}

/* 手机适配 */
@media (max-width: 480px) {
  .container {
    padding: 35px 17px;
  }

  .subtitle {
    font-size: 14px;
    margin-bottom: 25px;
  }

  .card {
    padding: 21px 17px;
  }

  .card p {
    font-size: 14px;
  }

  .clock {
    width: 165px;
    height: 165px;
  }
}

/* 减少动态效果 */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
  }
}
</style>
</head>

<body>

<div class="petals" id="petals"></div>

<main class="container">
<div class="content">

  <div class="ornament">🌸 ✦ 🌸 🦋 🌸</div>

  <h1 class="title">Celestial Reverie</h1>

  <div class="subtitle">
    🌙 A little magic blooming under the stars
  </div>

  <section class="card">
    <h2>About Me</h2>

    <p>I love Arknights!</p>
    <p>Feel free to say hi and be friends.</p>

    <div class="favorite">
      Favorite · 🐰 Amiya
    </div>
  </section>

  <details class="bd">
    <summary>✦ Amiya's Birthday · Tap to Open ✦</summary>

    <div class="inner">

      <h3>Happy Birthday, Amiya! 🐰</h3>

      <p>
        A little star shines brighter today.<br>
        May your journey always be filled with hope.
      </p>

      <div class="countdown">
        <div>
          <span id="d">000</span>
          DAYS
        </div>
        <div>
          <span id="h">00</span>
          HOURS
        </div>
        <div>
          <span id="m">00</span>
          MINUTES
        </div>
        <div>
          <span id="s">00</span>
          SECONDS
        </div>
      </div>

      <p id="msg">Until the next magical day ✨</p>

      <div class="clock">
        <b style="left:50%;top:13%">12</b>
        <b style="left:87%;top:50%">3</b>
        <b style="left:50%;top:87%">6</b>
        <b style="left:13%;top:50%">9</b>

        <i id="hh"></i>
        <i id="mh"></i>
        <i id="sh"></i>
        <em></em>
      </div>

      <p>Every moment is a little miracle.</p>

    </div>
  </details>

  <a class="btn"
     href="https://x.com/"
     target="_blank"
     rel="noopener noreferrer">
    ✦ Follow me on X ✦
  </a>

  <div class="footer">
    MADE WITH ✦ AND A LITTLE MAGIC
  </div>

</div>
</main>

<script>
// 阿米娅生日倒计时：12月23日
function tick() {
  const now = new Date();
  let year = now.getFullYear();

  let birthday = new Date(year, 11, 23, 0, 0, 0);

  if (now >= birthday) {
    year++;
    birthday = new Date(year, 11, 23, 0, 0, 0);
  }

  let seconds = Math.max(
    0,
    Math.floor((birthday - now) / 1000)
  );

  const days = Math.floor(seconds / 86400);
  const hours = Math.floor(seconds / 3600) % 24;
  const minutes = Math.floor(seconds / 60) % 60;
  const secs = seconds % 60;

  document.getElementById("d").textContent =
    String(days).padStart(3, "0");

  document.getElementById("h").textContent =
    String(hours).padStart(2, "0");

  document.getElementById("m").textContent =
    String(minutes).padStart(2, "0");

  document.getElementById("s").textContent =
    String(secs).padStart(2, "0");

  const t =
    now.getHours() * 3600 +
    now.getMinutes() * 60 +
    now.getSeconds();

  document.getElementById("hh").style.transform =
    `rotate(${(t / 120) % 360}deg)`;

  document.getElementById("mh").style.transform =
    `rotate(${(t / 10) % 360}deg)`;

  document.getElementById("sh").style.transform =
    `rotate(${t * 6}deg)`;
}

tick();
setInterval(tick, 1000);

// 花瓣生成
const petals = document.getElementById("petals");

const symbols = ["🌸", "✦", "🌷", "✨"];

for (let i = 0; i < 18; i++) {
  const petal = document.createElement("i");

  petal.textContent =
    symbols[Math.floor(Math.random() * symbols.length)];

  petal.style.left = Math.random() * 100 + "vw";
  petal.style