# NERDESİN YAVŞAK
Hadi
<!doctype html>
<html lang="tr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>SANAYİ BEKLEME MERKEZİ • HAMZA</title>
  <style>
    :root {
      --bg1: #ff7a00;
      --bg2: #ff4800;
      --card: rgba(18, 18, 20, 0.86);
      --text: #ffffff;
      --accent: #ffd000;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: radial-gradient(circle at top, var(--bg1), var(--bg2));
      color: var(--text);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      overflow: hidden;
      padding: 20px;
    }

    .stripe {
      position: fixed;
      left: -10%;
      width: 120%;
      height: 26px;
      background: repeating-linear-gradient(
        -45deg,
        #111 0 16px,
        var(--accent) 16px 32px
      );
      opacity: 0.9;
      z-index: 1;
    }
    .stripe.top { top: 14px; transform: rotate(-1.2deg); }
    .stripe.bottom { bottom: 14px; transform: rotate(1.2deg); }

    .panel {
      position: relative;
      z-index: 2;
      width: min(760px, 100%);
      background: var(--card);
      border: 2px solid rgba(255, 208, 0, 0.45);
      border-radius: 24px;
      padding: 32px 24px;
      text-align: center;
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.45);
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(255, 208, 0, 0.16);
      color: var(--accent);
      font-weight: 700;
      font-size: 0.85rem;
      letter-spacing: 0.06em;
      margin-bottom: 14px;
    }

    h1 {
      margin: 0 0 14px;
      font-size: clamp(2rem, 7vw, 4.4rem);
      line-height: 1.05;
      font-weight: 900;
      text-transform: uppercase;
      text-shadow: 0 6px 0 rgba(0, 0, 0, 0.35);
    }

    .sub {
      margin: 0 0 22px;
      color: #ffd6a6;
      font-size: 1.05rem;
      min-height: 1.5em;
    }

    .timer {
      font-variant-numeric: tabular-nums;
      font-size: 1.5rem;
      font-weight: 800;
      color: var(--accent);
      margin-bottom: 24px;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      justify-content: center;
      position: relative;
      min-height: 54px;
    }

    button {
      border: 0;
      border-radius: 14px;
      padding: 13px 20px;
      font-size: 1rem;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.12s ease, opacity 0.15s ease;
    }
    button:active { transform: scale(0.96); }

    .btn-copy { background: var(--accent); color: #111; }
    .btn-alt { background: #2d2d33; color: #fff; border: 1px solid rgba(255,255,255,0.18); }
    .btn-run { background: #ff5b00; color: #fff; position: relative; }

    .status {
      margin-top: 16px;
      font-size: 0.95rem;
      color: #8dffb0;
      min-height: 1.2em;
    }
  </style>
</head>
<body>
  <div class="stripe top"></div>
  <div class="panel">
    <div class="badge">SANAYİ BEKLEME MERKEZİ • SAKARYA</div>
    <h1>asalak Hamza ne zaman geliyorsun</h1>
    <p class="sub" id="line">Çay soğudu, lift boşta, millet seni bekliyor.</p>
    <div class="timer" id="timer">Bekleme süresi: 00:00:00</div>

    <div class="actions">
      <button class="btn-run" id="dodgeBtn">Geliyorum (Yalan)</button>
      <button class="btn-alt" id="fiveMinBtn">Yoldayım (5 dk)</button>
      <button class="btn-copy" id="copyBtn">Yazıyı Kopyala</button>
    </div>
    <div class="status" id="status"></div>
  </div>
  <div class="stripe bottom"></div>

  <script>
    const lines = [
      "Çay soğudu, lift boşta, millet seni bekliyor.",
      "\"Kapıdayım\" dediğin saatten beri iki vardiya geçti.",
      "Anahtar takımı paslandı, sen hâlâ yoldasın.",
      "Kurye bile senden önce geldi, sen nerdesin Hamza?"
    ];
    let idx = 0;
    const lineEl = document.getElementById("line");
    setInterval(() => {
      idx = (idx + 1) % lines.length;
      lineEl.textContent = lines[idx];
    }, 3400);

    const start = Date.now();
    const timerEl = document.getElementById("timer");
    setInterval(() => {
      const sec = Math.floor((Date.now() - start) / 1000);
      const h = String(Math.floor(sec / 3600)).padStart(2, "0");
      const m = String(Math.floor((sec % 3600) / 60)).padStart(2, "0");
      const s = String(sec % 60).padStart(2, "0");
      timerEl.textContent = `Bekleme süresi: ${h}:${m}:${s}`;
    }, 1000);

    const dodgeBtn = document.getElementById("dodgeBtn");
    const statusEl = document.getElementById("status");
    function moveBtn() {
      const x = (Math.random() - 0.5) * 220;
      const y = (Math.random() - 0.5) * 90;
      dodgeBtn.style.transform = `translate(${x}px, ${y}px)`;
      statusEl.textContent = "Yalan radar yakaladı, buton kaçtı.";
    }
    dodgeBtn.addEventListener("mouseenter", moveBtn);
    dodgeBtn.addEventListener("touchstart", (e) => { e.preventDefault(); moveBtn(); });

    document.getElementById("fiveMinBtn").addEventListener("click", () => {
      statusEl.textContent = "Klasik 5 dakika sayacı başlatıldı (inanmıyoruz).";
    });

    document.getElementById("copyBtn").addEventListener("click", async () => {
      const text = "asalak Hamza ne zaman geliyorsun";
      try {
        await navigator.clipboard.writeText(text);
        statusEl.textContent = "Yazı panoya kopyalandı.";
      } catch {
        statusEl.textContent = text;
      }
    });
  </script>
</body>
</html>
