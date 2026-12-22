<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>بانگهێشتناما شەهیانا Rahman & Soraya</title>
<link href="https://googleapis.com" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Noto Kufi Arabic',sans-serif;background:#fdfbf7;color:#2c2c2c;text-align:center;line-height:1.9;padding-bottom:85px}
.en{font-family:'Playfair Display',serif}
.wrap{max-width:540px;margin:0 auto;padding:24px 16px 30px}
.arch{background:#fff;border:2px solid #b89146;border-radius:240px 240px 20px 20px;padding:60px 20px 40px;box-shadow:0 10px 30px rgba(184,145,70,.12);margin-bottom:22px}
.badge{display:inline-block;background:#f3ece0;color:#3b4a3f;padding:4px 16px;border-radius:20px;font-size:.9rem;font-weight:700;margin:10px 0}
h1{font-size:2.9rem;color:#3b4a3f;line-height:1.2;margin:8px 0}
.amp{color:#b89146;font-style:italic}
.desc{color:#555;font-size:.98rem;margin:12px auto 20px;max-width:380px}
.date-box{display:inline-block;border-top:1px solid #b89146;border-bottom:1px solid #b89146;padding:6px 22px;font-size:1.3rem;font-weight:700;color:#3b4a3f;letter-spacing:2px;direction:ltr}
.card{background:#fff;border-radius:18px;padding:26px 18px;margin-bottom:18px;border:1px solid #ece5d8;box-shadow:0 4px 15px rgba(0,0,0,.03)}
h2{color:#3b4a3f;font-size:1.3rem;margin-bottom:12px}
.timer{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;direction:ltr}
.t-box{background:#fdfbf7;border:1px solid #e5dccb;border-radius:12px;padding:10px 4px}
.t-box span{display:block;font-size:1.5rem;font-weight:700;color:#3b4a3f}
.t-box small{font-size:.78rem;color:#b89146;font-weight:700}
.row{padding:12px 0;border-bottom:1px solid #f2ece1}
.row:last-child{border-bottom:none;padding-bottom:0}
.lbl{display:block;font-size:.85rem;color:#b89146;font-weight:700}
.val{font-size:1.1rem;font-weight:700;color:#3b4a3f}
.btn{display:inline-block;background:#3b4a3f;color:#fff;text-decoration:none;padding:11px 26px;border-radius:28px;font-size:.95rem;font-weight:700;margin-top:14px;border:none;cursor:pointer;font-family:inherit}
.call{display:block;max-width:230px;margin:10px auto 0;padding:9px 18px;border-radius:25px;border:1.5px solid #3b4a3f;color:#3b4a3f;text-decoration:none;font-weight:700;direction:ltr}
footer{margin-top:25px;color:#666;font-size:.88rem}
.music-float{position:fixed;bottom:16px;left:50%;transform:translateX(-50%);background:#3b4a3f;color:#fff;border:2px solid #b89146;padding:12px 24px;border-radius:40px;font-family:inherit;font-size:.95rem;font-weight:700;box-shadow:0 6px 20px rgba(0,0,0,.3);cursor:pointer;z-index:999;white-space:nowrap}
.music-float.on{background:#b89146;color:#fff;border-color:#3b4a3f}
</style>
</head>
<body>

<audio id="weddingSong" loop preload="auto" playsinline></audio>
<button id="mBtn" class="music-float" onclick="toggleSong()">🎵 بیکێ بخەملینن - هەڤال ئیبراهیم</button>

<div class="wrap">
  <div class="arch">
    <p style="color:#b89146;font-size:.95rem">ب ناڤێ خودایێ مەزن و دلۆڤان</p>
    <span class="badge">بانگهێشتناما شەهیانێ</span>
    <h1 class="en">Rahman <span class="amp">&amp;</span> Soraya</h1>
    <p class="desc">دگەل خێزانێن خۆ، ب خۆشحالی ڤە بانگهێشتا هەوە دکەین بۆ ئامادەبوون د ئاهەنگا شەهیانا مە دا</p>
    <div class="date-box en">2026 . 12 . 29</div>
  </div>

  <div class="card">
    <h2>دەمێ مای بۆ شەهیانێ</h2>
    <div class="timer">
      <div class="t-box"><span id="d">06</span><small>ڕۆژ</small></div>
      <div class="t-box"><span id="h">18</span><small>دەمژمێر</small></div>
      <div class="t-box"><span id="m">00</span><small>خولەک</small></div>
      <div class="t-box"><span id="s">00</span><small>چرکە</small></div>
    </div>
  </div>

  <div class="card">
    <h2>زانیاریێن ئاهەنگێ</h2>
    <div class="row"><span class="lbl">ڕۆژ و ڕێکەفت</span><span class="val">سێشەمبی • ٢٠٢٦/١٢/٢٩</span></div>
    <div class="row"><span class="lbl">دەمژمێر</span><span class="val">سەعەت 5:00 مەغرب</span></div>
    <div class="row"><span class="lbl">هونەرمەندێ شەهیانێ</span><span class="val">عەباس عاشق (Abbas Ashiq)</span></div>
  </div>

  <div class="card">
    <h2>جهێ ئاهەنگێ</h2>
    <p class="val" style="font-size:1.25rem">هۆڵا نیوستایل (New Style Hall)</p>
    <p style="color:#666">باژێرێ شێلادزێ</p>
    <a href="https://google.com" target="_blank" class="btn">دیتنا جهی ل سەر نەخشەی 📍</a>
  </div>

  <div class="card">
    <h2>وێنەگرتنا شەهیانێ</h2>
    <p class="val">نیوستایل گروپ (New Style Group)</p>
    <p style="color:#666;font-size:.9rem">ژمارێن تەلەفۆنێن وێنەگریێ:</p>
    <a href="tel:07504581138" class="call">📞 0750 458 11 38</a>
    <a href="tel:07514581138" class="call">📞 0751 458 11 38</a>
  </div>

  <button class="btn" onclick="sharePage()" style="width:100%;max-width:280px">شەیرکرنا بانگهێشتنامێ ↗</button>

  <footer>
    <p class="en" style="font-size:1.25rem;color:#3b4a3f;font-weight:700">Rahman &amp; Soraya</p>
    <p>٢٠٢٦/١٢/٢٩ • هۆڵا نیوستایل - شێلادزێ</p>
  </footer>
</div>

<script>
const song = document.getElementById("weddingSong");
const btn = document.getElementById("mBtn");
let songReady = false;

fetch("https://github.com")
  .then(r => r.json())
  .then(files => {
    const audioFile = files.find(f => /\.(mp3|m4a|ogg|wav)$/i.test(f.name));
    if (audioFile) {
      song.src = encodeURI(audioFile.name);
      songReady = true;
    }
  })
  .catch(() => {
    song.src = "song.mp3";
  });

function toggleSong() {
  if (!song.src && !songReady) {
    song.src = "song.mp3";
  }
  if (song.paused) {
    song.play().then(() => {
      btn.textContent = "⏸ ڕاگرتنا سترانێ";
      btn.classList.add("on");
    }).catch(e => {
      alert("هیڤیە ١ خولەکێ چاڤەڕێ بە یان دەنگێ مۆبایلێ بلند بکە");
    });
  } else {
    song.pause();
    btn.textContent = "🎵 بیکێ بخەملینن - هەڤال ئیبراهیم";
    btn.classList.remove("on");
  }
}

(function() {
  var target = new Date(2026, 11, 29, 17, 0, 0).getTime();
  function updateTimer() {
    var diff = target - new Date().getTime();
    if (diff <= 0) return;
    document.getElementById("d").textContent = Math.floor(diff / 86400000);
    document.getElementById("h").textContent = Math.floor((diff % 86400000) / 3600000);
    document.getElementById("m").textContent = Math.floor((diff % 3600000) / 60000);
    document.getElementById("s").textContent = Math.floor((diff % 60000) / 1000);
  }
  updateTimer();
  setInterval(updateTimer, 1000);
})();

function sharePage() {
  if (navigator.share) {
    navigator.share({
      title: 'بانگهێشتناما شەهیانا Rahman & Soraya',
      text: 'بانگهێشتا هەوە دکەین بۆ شەهیانا Rahman & Soraya ل ڕۆژا سێشەمبی ٢٠٢٦/١٢/٢٩ سەعەت ٥:٠٠ مەغرب ل هۆڵا نیوستایل - شێلادزێ',
      url: "https://mrekani1993-del.github.io/Rahman-Soraya/"
    });
  } else {
    navigator.clipboard.writeText("https://mrekani1993-del.github.io/Rahman-Soraya/");
    alert("لینک هاتە کۆپیکرن!");
  }
}
</script>
</body>
</html>
