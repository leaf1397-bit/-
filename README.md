<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>染 — 草木染・染色 | 櫨箱</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@300;400;700&family=Noto+Sans+JP:wght@300;400;500&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&display=swap" rel="stylesheet">
  <style>
    :root {
      --haze:#E8A800;--momiji:#CC3520;--kourou:#d66a35;
      --shinryo:#5A8A3C;--tsuru:#5C5142;--mi:#8B5E3C;
      --kinari:#f7f0e2;--white:#ffffff;
      --accent: #d66a35;
    }
    * { margin:0;padding:0;box-sizing:border-box; }
    html { scroll-behavior:smooth; }
    body { font-family:'Noto Sans JP',sans-serif;background:var(--white);color:var(--tsuru);overflow-x:hidden; }
    nav {
      position:fixed;top:0;left:0;right:0;z-index:100;
      display:flex;align-items:center;justify-content:space-between;
      padding:1.2rem 3rem;
      background:rgba(255,255,255,0.92);backdrop-filter:blur(10px);
      border-bottom:0.5px solid rgba(92,81,66,0.15);
    }
    .nav-left { display:flex;align-items:center;gap:1.5rem; }
    .nav-home {
      font-family:'Noto Serif JP',serif;font-size:18px;font-weight:700;letter-spacing:3px;
      background:linear-gradient(to right,var(--momiji),var(--kourou),var(--haze));
      -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
      text-decoration:none;
    }
    .nav-sep { color:var(--tsuru);opacity:0.3; }
    .nav-current { font-family:'Cormorant Garamond',serif;font-size:14px;letter-spacing:4px;color:var(--accent); }
    .nav-back {
      font-size:12px;letter-spacing:2px;text-decoration:none;
      color:var(--tsuru);opacity:0.6;transition:opacity 0.2s;
    }
    .nav-back:hover { opacity:1; }
    .hero {
      min-height:60vh;display:flex;align-items:center;
      padding:8rem 3rem 5rem;position:relative;overflow:hidden;
      background:linear-gradient(to bottom right, rgba(214,106,53,0.12) 0%, #ffffff 60%);
    }
    .hero-inner { max-width:900px;margin:0 auto;width:100%; }
    .hero-kanji {
      font-family:'Noto Serif JP',serif;
      font-size:clamp(80px,14vw,160px);font-weight:700;line-height:1;
      color:var(--accent);opacity:0.12;
      position:absolute;right:3rem;top:50%;transform:translateY(-50%);
      pointer-events:none;
    }
    .hero-eyebrow { font-family:'Cormorant Garamond',serif;font-size:13px;letter-spacing:6px;color:var(--accent);opacity:0.8;margin-bottom:1rem; }
    .hero-title { font-family:'Noto Serif JP',serif;font-size:clamp(36px,5vw,56px);font-weight:700;letter-spacing:4px;color:var(--tsuru);margin-bottom:0.5rem; }
    .hero-title-en { font-family:'Cormorant Garamond',serif;font-size:clamp(16px,2vw,22px);font-weight:300;letter-spacing:6px;color:var(--tsuru);opacity:0.4;margin-bottom:2rem; }
    .divider { width:40px;height:2px;border-radius:1px;background:var(--accent);margin:1.5rem 0; }
    .hero-desc { font-size:15px;line-height:2.4;color:var(--tsuru);opacity:0.8;max-width:600px;margin-bottom:1rem; }
    .hero-desc-en { font-family:'Cormorant Garamond',serif;font-size:13px;letter-spacing:1px;color:var(--tsuru);opacity:0.4;max-width:600px;line-height:2; }
    main { max-width:900px;margin:0 auto;padding:5rem 3rem; }
    .section { margin-bottom:5rem; }
    .section-label { font-family:'Cormorant Garamond',serif;font-size:11px;letter-spacing:5px;color:var(--accent);margin-bottom:1rem;text-transform:uppercase; }
    .section-title { font-family:'Noto Serif JP',serif;font-size:24px;font-weight:700;color:var(--tsuru);margin-bottom:1.5rem; }
    .img-row { display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:2rem; }
    .img-ph { aspect-ratio:4/3;background:var(--kinari);border:0.5px solid rgba(92,81,66,0.12);border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:10px;letter-spacing:2px;color:var(--tsuru);opacity:0.3; }
    .content-grid { display:grid;grid-template-columns:1fr 1fr;gap:3rem;align-items:start; }
    .content-text p { font-size:14px;line-height:2.4;color:var(--tsuru);opacity:0.8;margin-bottom:1.5rem; }
    .content-text p.en { font-family:'Cormorant Garamond',serif;font-size:13px;letter-spacing:1px;opacity:0.4;line-height:2; }
    .tags { display:flex;flex-wrap:wrap;gap:6px;margin-top:1.5rem; }
    .tag { font-size:11px;letter-spacing:1px;padding:4px 12px;border-radius:1px;border:0.5px solid rgba(92,81,66,0.2);color:var(--tsuru);opacity:0.7; }
    .items { display:flex;flex-direction:column;gap:0; }
    .item { display:flex;align-items:flex-start;gap:12px;padding:1.25rem 0;border-bottom:0.5px solid rgba(92,81,66,0.1); }
    .item:last-child { border-bottom:none; }
    .item-dot { width:8px;height:8px;border-radius:50%;background:var(--accent);margin-top:6px;flex-shrink:0; }
    .item-name { font-family:'Noto Serif JP',serif;font-size:15px;font-weight:700;color:var(--tsuru);margin-bottom:4px; }
    .item-desc { font-size:13px;line-height:2;color:var(--tsuru);opacity:0.65; }
    .related { background:var(--kinari);padding:4rem 3rem;margin-top:0; }
    .related-inner { max-width:900px;margin:0 auto; }
    .related-label { font-family:'Cormorant Garamond',serif;font-size:11px;letter-spacing:5px;color:var(--tsuru);opacity:0.5;margin-bottom:1.5rem;text-transform:uppercase; }
    .related-grid { display:grid;grid-template-columns:repeat(4,1fr);gap:8px; }
    .related-card {
      padding:1rem;border:0.5px solid rgba(92,81,66,0.15);border-radius:8px;
      background:var(--white);text-decoration:none;
      transition:transform 0.2s,box-shadow 0.2s;display:block;
    }
    .related-card:hover { transform:translateY(-2px);box-shadow:0 8px 24px rgba(92,81,66,0.1); }
    .related-kanji { font-family:'Noto Serif JP',serif;font-size:28px;font-weight:700;line-height:1;margin-bottom:4px; }
    .related-name { font-size:11px;color:var(--tsuru);opacity:0.6; }
    footer { background:var(--white);border-top:0.5px solid rgba(92,81,66,0.15);padding:2rem;text-align:center; }
    .footer-copy { font-size:11px;letter-spacing:1px;color:var(--tsuru);opacity:0.3; }
    @media(max-width:768px) {
      nav { padding:1rem 1.5rem; }
      .hero { padding:7rem 1.5rem 3rem; }
      main { padding:3rem 1.5rem; }
      .content-grid { grid-template-columns:1fr; }
      .related { padding:3rem 1.5rem; }
      .related-grid { grid-template-columns:repeat(4,1fr); }
    }
  </style>
</head>
<body>
  <nav>
    <div class="nav-left">
      <a href="index.html" class="nav-home">櫨箱</a>
      <span class="nav-sep">/</span>
      <a href="hazebako_hazenoki.html" class="nav-back">ハゼノキとは</a>
      <span class="nav-sep">/</span>
      <span class="nav-current">染</span>
    </div>
  </nav>

  <section class="hero">
    <div class="hero-kanji">染</div>
    <div class="hero-inner">
      <p class="hero-eyebrow">染 — SOME</p>
      <h1 class="hero-title">草木染・染色</h1>
      <p class="hero-title-en">Natural Dyeing</p>
      <div class="divider"></div>
      <p class="hero-desc">ハゼノキの葉・樹皮・実は草木染の世界で重要な染料として古くから用いられてきました。媒染によって黒・黄・灰など多様な色を生み出すことができ、現代の染色作家にも愛用されています。</p>
      <p class="hero-desc-en">Leaves, bark, and fruit of Hazenoki have long been prized as natural dyes, producing a range of colors from black to yellow depending on the mordant used.</p>
    </div>
  </section>

  <main>
    <div class="section">
      <p class="section-label">Gallery / 写真</p>
      <div class="img-row">
        <div class="img-ph">photo</div>
        <div class="img-ph">photo</div>
        <div class="img-ph">photo</div>
      </div>
    </div>

    <div class="section">
      <p class="section-label">About / 詳細</p>
      <div class="content-grid">
        <div class="content-text">
          <p>ハゼノキの葉・樹皮・実は草木染の世界で重要な染料として古くから用いられてきました。媒染によって黒・黄・灰など多様な色を生み出すことができ、現代の染色作家にも愛用されています。</p>
          <p>特に鉄媒染による「黒橡（くろつるばみ）」は深く渋い黒褐色を生み、灰汁やミョウバンによる媒染では明るい黄系統の色が得られます。同じ染料でも媒染剤の違いで全く異なる表情を見せるのが、ハゼノキ染めの奥深さです。</p>
          <p>かつては衣服や和紙の染色に広く使われ、地域ごとに独自の染め技法が受け継がれてきました。近年は天然染料への関心の高まりとともに、ハゼノキを用いた草木染が改めて注目を集めています。</p>
          <p>このページでは染色の技法・工程を紹介します。染め上がる「色」そのものや、黄櫨染・櫨染といった伝統色の文化的背景については「<a href="hazenoki_sai.html" style="color:var(--accent);">彩</a>」のページをご覧ください。</p>
          <p class="en">The leaves, bark, and fruit of Hazenoki have long been prized as natural dyes, producing a range of blacks, yellows, and grays depending on the mordant used.</p>
          <div class="tags">
                        <span class="tag">草木染</span>
            <span class="tag">媒染</span>
            <span class="tag">黒橡</span>
            <span class="tag">黄橡</span>
            <span class="tag">染色技法</span>
            <span class="tag">植物染料</span>
          </div>
        </div>
        <div class="items">
          <div class="item">
            <div class="item-dot"></div>
            <div>
              <div class="item-name">橡色（つるばみいろ）</div>
              <div class="item-desc">鉄媒染によって得られる黒みがかった灰褐色。奈良時代には庶民の服の色として広く用いられ、後に僧衣や貴人の喪服として使われた。</div>
            </div>
          </div>
          <div class="item">
            <div class="item-dot"></div>
            <div>
              <div class="item-name">黄橡（きつるばみ）</div>
              <div class="item-desc">灰汁媒染によって得られる黄系の色。暖かみのある自然な黄色で、現代の草木染にも人気がある。</div>
            </div>
          </div>
          <div class="item">
            <div class="item-dot"></div>
            <div>
              <div class="item-name">葉による染色</div>
              <div class="item-desc">ハゼノキの葉は秋に収穫し乾燥させて染料として使用。タンニンを多く含み、堅牢な染色ができる。</div>
            </div>
          </div>
          <div class="item">
            <div class="item-dot"></div>
            <div>
              <div class="item-name">樹皮・実の活用</div>
              <div class="item-desc">樹皮や実も染料として使用可能。部位や媒染の組み合わせで多様な色を生み出せる点が草木染の醍醐味。</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </main>

  <div class="related">
    <div class="related-inner">
      <p class="related-label">Other Categories / 他のカテゴリー</p>
      <div class="related-grid">
        <a href="hazenoki_sai.html" class="related-card"><div class="related-kanji" style="color:#CC3520;">彩</div><div class="related-name">伝統色・紅葉</div></a>
        <a href="hazenoki_hi.html" class="related-card"><div class="related-kanji" style="color:#E8A800;">灯</div><div class="related-name">和蝋燭</div></a>
        <a href="hazenoki_bu.html" class="related-card"><div class="related-kanji" style="color:#5C5142;">武</div><div class="related-name">都城大弓</div></a>
        <a href="hazenoki_bun.html" class="related-card"><div class="related-kanji" style="color:#8B5E3C;">文</div><div class="related-name">大衆芸能</div></a>
        <a href="hazenoki_gei.html" class="related-card"><div class="related-kanji" style="color:#5A8A3C;">芸</div><div class="related-name">漆器・現代芸術</div></a>
        <a href="hazenoki_shi.html" class="related-card"><div class="related-kanji" style="color:#5C5142;">史</div><div class="related-name">景観・史跡</div></a>
        <a href="hazenoki_ka.html" class="related-card"><div class="related-kanji" style="color:#d66a35;">化</div><div class="related-name">現代的利用</div></a>
        <a href="hazenoki_ki.html" class="related-card"><div class="related-kanji" style="color:#5A8A3C;">木</div><div class="related-name">木材・蜜源・薪</div></a>
      </div>
    </div>
  </div>

  <footer>
    <div style="display:flex;justify-content:center;margin-bottom:0.75rem;">
      <svg width="320" height="40" viewBox="0 0 640 80" xmlns="http://www.w3.org/2000/svg">
        <defs><style>
          .fml { font-family:'Noto Serif JP','Hiragino Mincho ProN','Yu Mincho',serif; }
          .fgl { font-family:'Noto Sans JP','Hiragino Kaku Gothic ProN',sans-serif; }
        </style></defs>
        <g transform="translate(320,40)">
          <text x="-170" y="12" text-anchor="middle" class="fml" font-size="36" font-weight="700" fill="#5C5142" letter-spacing="4">櫨箱</text>
          <text x="-108" y="12" text-anchor="middle" class="fml" font-size="28" fill="#5C5142">－</text>
          <text x="60"   y="12" text-anchor="middle" class="fgl" font-size="28" font-weight="400" fill="#5C5142" letter-spacing="3">HAZENOKI BOX</text>
          <text x="218"  y="12" text-anchor="middle" class="fml" font-size="28" fill="#5C5142">－</text>
        </g>
      </svg>
    </div>
    <p class="footer-copy">© 2026 HAZENOKI BOX. All rights reserved.</p>
  </footer>
</body>
</html>
