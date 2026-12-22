<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rahman & Soraya | بانگەهیشتا شەهیانێ</title>
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --gold: #d4af37;
            --gold-light: #f3e5ab;
            --dark-bg: #0f1218;
            --card-bg: #181d27;
            --text-light: #f8f8f8;
            --text-muted: #cccccc;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: 'Amiri', serif;
            background-color: var(--dark-bg);
            color: var(--text-light);
            line-height: 1.9;
            text-align: center;
        }
        .en-font {
            font-family: 'Alex Brush', cursive;
            color: var(--gold);
            font-weight: normal;
            letter-spacing: 1px;
        }
        .music-btn {
            position: fixed;
            top: 18px;
            left: 18px;
            z-index: 1000;
            background: rgba(24, 29, 39, 0.9);
            border: 1.5px solid var(--gold);
            color: var(--gold);
            padding: 8px 16px;
            border-radius: 30px;
            font-family: 'Amiri', serif;
            font-size: 1rem;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.6);
            display: flex;
            align-items: center;
            gap: 6px;
        }
        header {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 25px 20px;
            background: radial-gradient(circle, #222836 0%, #0f1218 100%);
            border-bottom: 2px solid var(--gold);
        }
        .couple-photo-frame {
            width: 190px;
            height: 190px;
            border-radius: 50%;
            padding: 6px;
            background: linear-gradient(135deg, var(--gold), var(--gold-light), var(--gold));
            box-shadow: 0 0 25px rgba(212, 175, 55, 0.35);
            margin-bottom: 20px;
        }
        .couple-photo-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: 50%;
            border: 3px solid var(--dark-bg);
        }
        header h3 { font-size: 1.6rem; color: var(--gold-light); margin-bottom: 5px; }
        header h1 { font-size: 4.5rem; margin: 5px 0; line-height: 1.2; }
        header p { font-size: 1.4rem; letter-spacing: 2px; margin-bottom: 25px; color: var(--text-muted); }
        .btn {
            display: inline-block;
            padding: 12px 38px;
            background: linear-gradient(45deg, #c59b27, #e5c158);
            color: #111;
            text-decoration: none;
            font-weight: bold;
            border-radius: 30px;
            font-size: 1.2rem;
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.3);
        }
        #invitation {
            max-width: 650px;
            margin: 40px auto;
            padding: 40px 25px;
            background-color: var(--card-bg);
            border: 1px solid var(--gold);
            border-radius: 18px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.6);
        }
        .divider { color: var(--gold); font-size: 1.5rem; margin: 18px 0; }
        .details { font-size: 1.3rem; margin: 12px 0; }
        .info-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin: 25px 0;
        }
        .info-box {
            background-color: var(--dark-bg);
            border: 1px solid rgba(212, 175, 55, 0.4);
            border-radius: 12px;
            padding: 15px 10px;
        }
        .info-box span {
            display: block;
            font-size: 1rem;
            color: var(--text-muted);
            margin-bottom: 4px;
        }
        .info-box strong {
            font-size: 1.25rem;
            color: var(--gold);
        }
        .countdown {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 30px;
            direction: ltr;
        }
        .time-box {
            background: var(--dark-bg);
            border: 1px solid var(--gold);
            padding: 12px 10px;
            border-radius: 10px;
            min-width: 68px;
        }
        .time-box span {
            display: block;
            font-size: 1.6rem;
            font-weight: bold;
            color: var(--gold);
        }
        .time-box small { font-size: 0.9rem; color: var(--text-muted); }
        @media (max-width: 480px) {
            .info-grid { grid-template-columns: 1fr; }
            header h1 { font-size: 3.6rem; }
        }
    </style>
</head>
<body>

    <button class="music-btn" onclick="toggleMusic()" id="musicBtn">🎵 لێدانا مۆزیکێ</button>
    <audio id="bgMusic" loop>
        <source src="music.mp3" type="audio/mpeg">
    </audio>

    <header>
        <div class="couple-photo-frame">
            <img src="photo.jpg" alt="Rahman & Soraya" onerror="this.src='https://unsplash.com'">
        </div>
        <h3>ئاهەنگا شەهیانێ</h3>
        <h1 class="en-font">Rahman & Soraya</h1>
        <p>٢٠٢٦ / ١٢ / ٢٩</p>
        <a href="#invitation" class="btn" onclick="playMusicAuto()">بانگەهیشتێ ڤەکە</a>
    </header>

    <section id="invitation">
        <p style="font-size: 1.3rem;">دگەل خیزانێن خۆ</p>
        <h2 class="en-font" style="font-size: 3.5rem; margin: 5px 0;">Rahman & Soraya</h2>
        <p style="font-size: 1.3rem; color: var(--gold); font-weight: bold;">(ڕەحمان و سورەیا)</p>
        <p class="details">ب خۆشحالی ڤە بانگەهیشتا تە دکەن بۆ بەشداربوون د ئاهەنگا شەهیانا وان دا</p>
        
        <div class="divider">✦ ✦</div>
        
        <p class="details"><strong>ڕۆژا سێ شەمبی، ٢٠٢٦/١٢/٢٩</strong></p>
        <p style="color: var(--gold); font-weight: bold; font-size: 1.35rem;">دەمژمێر ٥:٠٠ مەغرب (ئێڤاری)</p>

        <div class="info-grid">
            <div class="info-box">
                <span>🏛️ هۆلا ئاهەنگێ</span>
                <strong>هۆلا نیوستایل</strong>
            </div>
            <div class="info-box">
                <span>📍 باژێڕ</span>
                <strong>شێلادزێ</strong>
            </div>
            <div class="info-box">
                <span>🎤 ب سترانێن هونەرمەند</span>
                <strong>عباس عاشق</strong>
            </div>
            <div class="info-box">
                <span>📸 وێنەگرتن و ڤیدیۆ</span>
                <strong>نیوستایل گروپ</strong>
            </div>
        </div>

        <div class="countdown" id="countdown">
            <div class="time-box"><span id="days">00</span><small>ڕۆژ</small></div>
            <div class="time-box"><span id="hours">00</span><small>دەمژمێر</small></div>
            <div class="time-box"><span id="minutes">00</span><small>خولەک</small></div>
            <div class="time-box"><span id="seconds">00</span><small>چرکە</small></div>
        </div>
    </section>

    <script>
        const targetDate = new Date("December 29, 2026 17:00:00").getTime();
        setInterval(() => {
            const now = new Date().getTime();
            const diff = targetDate - now;
            if (diff > 0) {
                document.getElementById("days").innerText = Math.floor(diff / (1000 * 60 * 60 * 24));
                document.getElementById("hours").innerText = Math.floor((diff / (1000 * 60 * 60)) % 24);
                document.getElementById("minutes").innerText = Math.floor((diff / 1000 / 60) % 60);
                document.getElementById("seconds").innerText = Math.floor((diff / 1000) % 60);
            }
        }, 1000);

        const music = document.getElementById("bgMusic");
        const musicBtn = document.getElementById("musicBtn");
        let isPlaying = false;

        function toggleMusic() {
            if (isPlaying) {
                music.pause();
                musicBtn.innerHTML = "🎵 لێدانا مۆزیکێ";
                isPlaying = false;
            } else {
                music.play();
                musicBtn.innerHTML = "⏸️ ڕاگرتنا مۆزیکێ";
                isPlaying = true;
            }
        }

        function playMusicAuto() {
            if (!isPlaying) {
                music.play().then(() => {
                    musicBtn.innerHTML = "⏸️ ڕاگرتنا مۆزیکێ";
                    isPlaying = true;
                }).catch(() => {});
            }
        }
    </script>

</body>
</html>
