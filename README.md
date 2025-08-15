# task-pay
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="description" content="Как заработать в интернете на выполнении заданий. Деньги за задания без вложений для детей и подростков." />
  <meta name="keywords" content="деньги за задания, как заработать в интернете, заработок без вложений, задания за деньги, Taskpay" />
  <title>Taskpay.ru — Деньги за задания в интернете</title>
  <style>
    :root{
      --bg1: #0f172a;
      --accent: #ffd166;
      --accent-2: #06d6a0;
      --muted: rgba(255,255,255,0.9);
      --glass: rgba(255,255,255,0.06);
      --glass-2: rgba(255,255,255,0.03);
      --radius: 16px;
      font-family: Inter, "Segoe UI", Roboto, Arial, sans-serif;
    }

    /* Page layout */
    html,body{height:100%;margin:0;background:linear-gradient(180deg,#041023 0%, #071730 50%, #09203a 100%); color:var(--muted); -webkit-font-smoothing:antialiased;}
    .wrap{min-height:100%;display:flex;flex-direction:column;align-items:center;padding:38px 20px;box-sizing:border-box;}
    header{max-width:1100px;width:100%;text-align:center;margin-bottom:18px;}
    header h1{font-size:2.1rem;margin:0 0 6px;color:var(--accent);}
    header p{margin:0;font-size:1rem;color:rgba(255,255,255,0.8);}

    /* Card */
    main.card{max-width:1000px;width:100%;background:linear-gradient(180deg,var(--glass),var(--glass-2));border-radius:var(--radius);padding:28px;box-shadow:0 10px 30px rgba(2,6,23,0.6);backdrop-filter:blur(6px);position:relative;overflow:hidden;}
    .two-col{display:grid;grid-template-columns:1fr 360px;gap:22px;align-items:start;}
    @media (max-width:880px){ .two-col{grid-template-columns:1fr; } }

    /* Article */
    article h2{color:var(--accent);margin-top:0;}
    article p{line-height:1.6;color:rgba(255,255,255,0.92);margin:8px 0;font-size:1rem;}
    article ul{padding-left:18px;margin:8px 0;}
    article li{margin:6px 0;color:rgba(255,255,255,0.9);}

    /* CTA */
    .cta{display:flex;flex-direction:column;align-items:center;gap:12px;padding:18px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.015));box-shadow: inset 0 1px 0 rgba(255,255,255,0.02); }
    .ref-btn{display:inline-flex;align-items:center;gap:10px;padding:14px 20px;border-radius:999px;background:linear-gradient(90deg,var(--accent),#ffb347);color:#08101a;text-decoration:none;font-weight:700;box-shadow:0 8px 20px rgba(255,209,102,0.12);transform:translateY(0);transition:transform .18s ease, box-shadow .18s ease;}
    .ref-btn:hover{transform:translateY(-6px);box-shadow:0 18px 30px rgba(255,209,102,0.16);}
    .small{font-size:0.92rem;color:rgba(255,255,255,0.9);}

    /* Minimalist animated graphics area */
    .visual {
      position:relative;
      width:100%;
      height:220px;
      border-radius:12px;
      display:flex;
      align-items:center;
      justify-content:center;
      overflow:visible;
    }
    /* floating shapes */
    .dot{
      position:absolute;border-radius:50%;opacity:0.95;
      filter:drop-shadow(0 8px 18px rgba(4,12,30,0.6));
      transform:translate3d(0,0,0);
    }
    .dot.a{width:86px;height:86px;background:linear-gradient(135deg, rgba(255,209,102,0.14), rgba(255,209,102,0.06));left:-10%;top:10%;animation:floatA 8s ease-in-out infinite;}
    .dot.b{width:60px;height:60px;background:linear-gradient(135deg, rgba(6,214,160,0.12), rgba(6,214,160,0.05));right:6%;top:6%;animation:floatB 10s ease-in-out infinite;}
    .dot.c{width:44px;height:44px;background:linear-gradient(135deg, rgba(255,255,255,0.06), rgba(255,255,255,0.02));left:30%;bottom:6%;animation:floatC 7s ease-in-out infinite;}

    @keyframes floatA{0%{transform:translateY(0) translateX(0);}50%{transform:translateY(-16px) translateX(6px);}100%{transform:translateY(0) translateX(0);}}
    @keyframes floatB{0%{transform:translateY(0) translateX(0);}50%{transform:translateY(22px) translateX(-8px);}100%{transform:translateY(0) translateX(0);}}
    @keyframes floatC{0%{transform:translateY(0);}50%{transform:translateY(-10px);}100%{transform:translateY(0);} }

    /* Animated coin */
    .coin-wrap{display:flex;flex-direction:column;align-items:center;gap:10px;}
    .coin{
      width:72px;height:72px;border-radius:50%;display:grid;place-items:center;
      background:conic-gradient(from 200deg, #ffd166, #ffb347 40%, #ffd166 70%);
      box-shadow:0 8px 30px rgba(0,0,0,0.35), inset 0 -6px 12px rgba(0,0,0,0.08);
      transform-origin:center; animation:spinCoin 2.2s linear infinite;
    }
    .coin svg{width:34px;height:34px;display:block;}
    @keyframes spinCoin{0%{transform:rotateY(0) translateY(0);}50%{transform:rotateY(180deg) translateY(-6px);}100%{transform:rotateY(360deg) translateY(0);} }

    /* Minimal chart */
    .mini-chart{width:100%;max-width:460px; height:120px; display:block;}
    .chart-wrap{width:100%;display:flex;flex-direction:column;gap:8px;align-items:stretch;}
    .chart-legend{display:flex;justify-content:space-between;font-size:0.86rem;color:rgba(255,255,255,0.8);}

    /* footer */
    footer{max-width:1000px;width:100%;text-align:center;margin-top:22px;color:rgba(255,255,255,0.6);font-size:0.9rem;}

    /* small helpers */
    .muted{color:rgba(255,255,255,0.75);font-size:0.95rem;}
    .pill{display:inline-block;padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.03);font-size:0.86rem;color:rgba(255,255,255,0.9)}

    /* accessibility focus */
    .ref-btn:focus{outline:3px solid rgba(255,209,102,0.25);}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>Taskpay.ru — Деньги за задания</h1>
      <p>Быстрый и безопасный способ заработать в интернете — простые задания для детей и подростков.</p>
    </header>

    <main class="card" role="main" aria-labelledby="article-title">
      <div class="two-col">
        <section aria-labelledby="article-title">
          <article>
            <h2 id="article-title">Как заработать в интернете с Taskpay?</h2>
            <p>Taskpay — это площадка, где вы выполняете небольшие задания и получаете деньги. Это удобно, безопасно и не требует вложений. Подходит для начинающих и школьников — достаточно интернета и желания помогать проектам расти.</p>

            <h3>Типы заданий</h3>
            <ul>
              <li>Подписки и лайки в социальных сетях</li>
              <li>Прохождение опросов и тестов</li>
              <li>Регистрации и пробные задания</li>
              <li>Тестирование сайтов и приложений</li>
            </ul>

            <h3>Советы для успеха</h3>
            <p class="muted">Чем больше заданий вы выполняете — тем выше будет ваш доход. Приглашайте друзей и получайте бонусы — так заработок растёт быстрее.</p>

            <p class="small">Важно: всегда проверяйте правила задания и не разглашайте личную информацию. Родителям советуется контролировать аккаунты детей младше 14 лет.</p>
          </article>
        </section>

        <aside class="cta" aria-labelledby="cta-title">
          <div class="visual" aria-hidden="true">
            <!-- floating shapes -->
            <div class="dot a" aria-hidden="true"></div>
            <div class="dot b" aria-hidden="true"></div>
            <div class="dot c" aria-hidden="true"></div>

            <!-- animated coin and mini chart -->
            <div class="coin-wrap" style="position:relative;z-index:2;">
              <div class="coin" title="Монетка — символ заработка">
                <!-- simple ruble/coin svg -->
                <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                  <path d="M12 3C7.03 3 3 7.03 3 12s4.03 9 9 9 9-4.03 9-9-4.03-9-9-9z" fill="white" opacity="0.06"/>
                  <path d="M8 10.5h4.5c1.66 0 3-1.34 3-3S14.16 4.5 12.5 4.5H8" stroke="#08101a" stroke-width="0.6" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M8 13.5h6" stroke="#08101a" stroke-width="0.9" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M8 16.5h6.5" stroke="#08101a" stroke-width="0.9" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </div>

              <!-- animated svg chart -->
              <div style="width:260px;margin-top:10px;">
                <svg class="mini-chart" viewBox="0 0 260 120" role="img" aria-label="Рост заработка: анимация">
                  <!-- grid faint -->
                  <defs>
                    <linearGradient id="g1" x1="0" x2="0" y1="0" y2="1">
                      <stop offset="0%" stop-color="white" stop-opacity="0.06"/>
                      <stop offset="100%" stop-color="white" stop-opacity="0.02"/>
                    </linearGradient>
                  </defs>

                  <rect x="0" y="0" width="260" height="120" rx="8" fill="url(#g1)"></rect>

                  <!-- area under curve -->
                  <path id="area" d="M10 100 L40 86 L80 72 L120 62 L160 50 L200 40 L250 30 L250 100 Z"
                        fill="rgba(255,209,102,0.08)"></path>

                  <!-- line -->
                  <path id="line" d="M10 100 L40 86 L80 72 L120 62 L160 50 L200 40 L250 30"
                        fill="none" stroke="rgba(255,209,102,0.98)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"
                        stroke-dasharray="1000" stroke-dashoffset="1000"></path>

                  <!-- animated points -->
                  <g id="dots" fill="#fff">
                    <circle cx="10" cy="100" r="3" opacity="0.9"></circle>
                    <circle cx="40" cy="86" r="3" opacity="0.9"></circle>
                    <circle cx="80" cy="72" r="3" opacity="0.9"></circle>
                    <circle cx="120" cy="62" r="3" opacity="0.9"></circle>
                    <circle cx="160" cy="50" r="3" opacity="0.9"></circle>
                    <circle cx="200" cy="40" r="3" opacity="0.9"></circle>
                    <circle cx="250" cy="30" r="3" opacity="0.9"></circle>
                  </g>

                  <!-- labels -->
                  <text x="10" y="18" font-size="11" fill="rgba(255,255,255,0.8)">Примерный рост за неделю</text>

                  <style>
                    /* animate line draw using SMIL-like CSS technique */
                    @keyframes drawLine {
                      0% { stroke-dashoffset: 1000; }
                      100% { stroke-dashoffset: 0; }
                    }
                    /* small bounce for points */
                    @keyframes pop {
                      0%{ transform:translateY(0); opacity:0; }
                      60%{ transform:translateY(-6px); opacity:1; }
                      100%{ transform:translateY(0); opacity:1; }
                    }
                    /* apply via inline animation attributes below */
                  </style>

                </svg>
              </div>
            </div>
          </div>

          <!-- CTA content under visuals -->
          <div style="width:100%;display:flex;flex-direction:column;align-items:center;">
            <div style="display:flex;flex-direction:column;gap:8px;align-items:center;padding-top:6px;">
              <a class="ref-btn" href="https://taskpay.ru/?ref=3999571" target="_blank" rel="noopener noreferrer" aria-label="Перейти на Taskpay — начать зарабатывать">
                <!-- small arrow svg -->
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                  <path d="M5 12h14" stroke="#08101a" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M13 6l6 6-6 6" stroke="#08101a" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                Начать на Taskpay
              </a>

              <div class="small">Больше заданий — больше денег. <span class="pill">Без вложений</span></div>
            </div>
          </div>
        </aside>
      </div>

      <!-- below the fold: more info and repeated CTA -->
      <div style="margin-top:18px;display:flex;gap:14px;flex-wrap:wrap;align-items:center;justify-content:space-between;">
        <div style="max-width:66%;">
          <h3 style="color:var(--accent-2);margin:6px 0 6px;">Почему это работает</h3>
          <p class="muted">Маркетологи платят за внимание и активность: ваши лайки и подписки помогают проектам расти — а вам за это платят. Это честная модель вознаграждения за простую работу.</p>
        </div>

        <div style="min-width:220px;">
          <a class="ref-btn" href="https://taskpay.ru/?ref=3999571" target="_blank" rel="noopener noreferrer">Получить бонус и начать</a>
        </div>
      </div>
    </main>

    <footer>
      © 2025 Taskpay.ru — Легально, безопасно и без вложений. Родителям: контролируйте аккаунты детей младше 14 лет.
    </footer>
  </div>

  <script>
    // Animate SVG line drawing and pop points
    (function(){
      const line = document.getElementById('line');
      if(line){
        // get total length and apply animation
        const len = line.getTotalLength();
        line.style.strokeDasharray = String(len);
        line.style.strokeDashoffset = String(len);
        line.style.transition = 'stroke-dashoffset 1.6s cubic-bezier(.2,.9,.2,1)';
        // trigger after small delay
        setTimeout(()=> { line.style.strokeDashoffset = '0'; }, 360);
      }

      // pop dots sequentially
      const svg = document.querySelector('.mini-chart');
      if(svg){
        const points = svg.querySelectorAll('circle');
        points.forEach((c,i)=>{
          c.style.transformOrigin = 'center';
          c.style.transition = 'transform 360ms cubic-bezier(.2,.9,.2,1), opacity 360ms';
          // staggered reveal
          setTimeout(()=> {
            c.style.transform = 'translateY(-6px)';
            c.style.opacity = '1';
            setTimeout(()=> c.style.transform = 'translateY(0)', 360);
          }, 420 + i*120);
        });
      }

      // subtle accessibility: reduce motion if user prefers reduced motion
      const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)');
      if(prefersReduced.matches){
        // stop animations by removing animation properties
        document.querySelectorAll('.coin').forEach(e=> e.style.animation='none');
        document.querySelectorAll('.dot').forEach(e=> e.style.animation='none');
        if(line) line.style.transition = 'none', line.style.strokeDashoffset = '0';
      }
    })();
  </script>
</body>
</html>
