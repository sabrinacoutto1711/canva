<!doctype html>
<html lang="pt-BR" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Agro Forte, Futuro Sustentável</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/p5@1.9.0/lib/p5.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&amp;family=Source+Sans+3:wght@300;400;600;700&amp;display=swap" rel="stylesheet">
  <style>
    html, body { height: 100%; margin: 0; overflow-x: hidden; }
    body { font-family: 'Source Sans 3', sans-serif; }
    .font-display { font-family: 'Playfair Display', serif; }
    
    #hero-canvas { position: absolute; top: 0; left: 0; z-index: 0; }
    
    .section-fade { opacity: 0; transform: translateY(40px); transition: opacity 0.8s ease, transform 0.8s ease; }
    .section-fade.visible { opacity: 1; transform: translateY(0); }
    
    .leaf-float { animation: leafFloat 6s ease-in-out infinite; }
    @keyframes leafFloat { 0%, 100% { transform: translateY(0) rotate(0deg); } 50% { transform: translateY(-12px) rotate(5deg); } }
    
    .pulse-green { animation: pulseGreen 3s ease-in-out infinite; }
    @keyframes pulseGreen { 0%, 100% { box-shadow: 0 0 0 0 rgba(34,197,94,0.4); } 50% { box-shadow: 0 0 0 20px rgba(34,197,94,0); } }
    
    .gradient-text { background: linear-gradient(135deg, #166534, #65a30d); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
    
    .card-hover { transition: transform 0.3s ease, box-shadow 0.3s ease; }
    .card-hover:hover { transform: translateY(-8px); box-shadow: 0 20px 40px rgba(0,0,0,0.1); }
    
    .nav-blur { backdrop-filter: blur(12px); background: rgba(255,255,255,0.85); }
    
    .progress-bar { height: 4px; background: linear-gradient(90deg, #166534, #65a30d); transform-origin: left; transition: transform 0.3s ease; }
    
    #interactive-canvas { border-radius: 16px; overflow: hidden; }

    .tag-agrinho {
      background: linear-gradient(135deg, #166534, #65a30d);
      color: white;
      padding: 6px 16px;
      border-radius: 20px;
      font-weight: 700;
      font-size: 14px;
      display: inline-block;
    }

    .stat-number { font-size: 2.5rem; font-weight: 900; }
    
    @media (max-width: 768px) {
      .stat-number { font-size: 1.8rem; }
    }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 <script src="/_sdk/telemetry_sdk.js"></script></head>
 <body class="h-full bg-[#f8faf5] text-[#1a2e05]">
  <!-- Progress Bar -->
  <div class="fixed top-0 left-0 w-full z-50">
   <div class="progress-bar" id="progressBar" style="transform: scaleX(0);"></div>
  </div><!-- Navigation -->
  <nav class="fixed top-1 left-0 w-full z-40 nav-blur border-b border-green-100">
   <div class="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between">
    <div class="flex items-center gap-2">
     <span class="text-2xl">🌱</span> <span class="font-display font-bold text-green-900 text-lg">AgroSustentável</span>
    </div>
    <div class="hidden md:flex items-center gap-6 text-sm font-semibold text-green-800">
     <a href="#inicio" class="hover:text-green-600 transition">Início</a> <a href="#sobre" class="hover:text-green-600 transition">Sobre</a> <a href="#dados" class="hover:text-green-600 transition">Dados</a> <a href="#interativo" class="hover:text-green-600 transition">Interativo</a> <a href="#solucoes" class="hover:text-green-600 transition">Soluções</a> <a href="#creditos" class="hover:text-green-600 transition">Créditos</a>
    </div><span class="tag-agrinho">🏷️ agrinho</span>
   </div>
  </nav><!-- Hero Section -->
  <section id="inicio" class="relative w-full" style="height: 100%;">
   <div id="hero-canvas"></div>
   <div class="relative z-10 flex flex-col items-center justify-center h-full text-center px-4">
    <div class="leaf-float mb-6">
     <span class="text-7xl">🌾</span>
    </div>
    <h1 id="mainTitle" class="font-display font-900 text-4xl md:text-6xl lg:text-7xl gradient-text mb-6 max-w-4xl leading-tight">Agro Forte, Futuro Sustentável</h1>
    <p class="text-lg md:text-xl text-green-800 max-w-2xl mb-8 font-light">Equilíbrio entre produção e meio ambiente: o caminho para alimentar o mundo sem destruir o planeta.</p><a href="#sobre" class="pulse-green bg-green-700 hover:bg-green-800 text-white px-8 py-4 rounded-full font-semibold text-lg transition-all"> Explorar <span class="ml-2">↓</span> </a>
   </div>
  </section><!-- Sobre Section -->
  <section id="sobre" class="w-full py-20 px-4">
   <div class="max-w-6xl mx-auto section-fade">
    <div class="text-center mb-16">
     <span class="text-sm font-bold text-green-600 uppercase tracking-widest">Sobre o Tema</span>
     <h2 class="font-display text-3xl md:text-5xl font-bold text-green-900 mt-4">O Desafio do Nosso Tempo</h2>
    </div>
    <div class="grid md:grid-cols-2 gap-12 items-center">
     <div>
      <p class="text-lg text-green-800 leading-relaxed mb-6">O Brasil é um dos maiores produtores de alimentos do mundo. Mas como garantir que essa produção continue crescendo sem comprometer os recursos naturais para as próximas gerações?</p>
      <p class="text-lg text-green-800 leading-relaxed mb-6">A resposta está no <strong>equilíbrio</strong>: tecnologias sustentáveis, práticas de conservação do solo, uso racional da água e integração entre lavoura, pecuária e floresta.</p>
      <p class="text-lg text-green-800 leading-relaxed">Um agro forte não precisa ser inimigo do meio ambiente. Pelo contrário — a sustentabilidade é o que garante a força do agro no longo prazo.</p>
     </div>
     <div class="grid grid-cols-2 gap-4">
      <div class="bg-white rounded-2xl p-6 shadow-lg card-hover text-center">
       <span class="text-4xl mb-3 block">🌍</span>
       <h4 class="font-bold text-green-900">Preservação</h4>
       <p class="text-sm text-green-700 mt-2">Proteção dos biomas brasileiros</p>
      </div>
      <div class="bg-white rounded-2xl p-6 shadow-lg card-hover text-center">
       <span class="text-4xl mb-3 block">🚜</span>
       <h4 class="font-bold text-green-900">Tecnologia</h4>
       <p class="text-sm text-green-700 mt-2">Agricultura de precisão</p>
      </div>
      <div class="bg-white rounded-2xl p-6 shadow-lg card-hover text-center">
       <span class="text-4xl mb-3 block">💧</span>
       <h4 class="font-bold text-green-900">Água</h4>
       <p class="text-sm text-green-700 mt-2">Irrigação inteligente</p>
      </div>
      <div class="bg-white rounded-2xl p-6 shadow-lg card-hover text-center">
       <span class="text-4xl mb-3 block">🌳</span>
       <h4 class="font-bold text-green-900">Integração</h4>
       <p class="text-sm text-green-700 mt-2">Lavoura-Pecuária-Floresta</p>
      </div>
     </div>
    </div>
   </div>
  </section><!-- Dados Section -->
  <section id="dados" class="w-full py-20 px-4 bg-green-900">
   <div class="max-w-6xl mx-auto section-fade">
    <div class="text-center mb-16">
     <span class="text-sm font-bold text-green-300 uppercase tracking-widest">Em Números</span>
     <h2 class="font-display text-3xl md:text-5xl font-bold text-white mt-4">O Agro Brasileiro</h2>
    </div>
    <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
     <div class="text-center p-6">
      <div class="stat-number text-green-300" id="stat1">
       0%
      </div>
      <p class="text-green-100 mt-2 text-sm">do PIB nacional</p>
     </div>
     <div class="text-center p-6">
      <div class="stat-number text-green-300" id="stat2">
       0M
      </div>
      <p class="text-green-100 mt-2 text-sm">hectares preservados</p>
     </div>
     <div class="text-center p-6">
      <div class="stat-number text-green-300" id="stat3">
       0%
      </div>
      <p class="text-green-100 mt-2 text-sm">de energia renovável</p>
     </div>
     <div class="text-center p-6">
      <div class="stat-number text-green-300" id="stat4">
       0+
      </div>
      <p class="text-green-100 mt-2 text-sm">países alimentados</p>
     </div>
    </div>
   </div>
  </section><!-- Interactive P5.js Section -->
  <section id="interativo" class="w-full py-20 px-4">
   <div class="max-w-5xl mx-auto section-fade">
    <div class="text-center mb-12">
     <span class="text-sm font-bold text-green-600 uppercase tracking-widest">Experimente</span>
     <h2 class="font-display text-3xl md:text-5xl font-bold text-green-900 mt-4">Ecossistema Interativo</h2>
     <p class="text-green-700 mt-4 max-w-xl mx-auto">Mova o mouse para plantar árvores e veja o ecossistema crescer. Clique para adicionar animais. O equilíbrio depende de você!</p>
    </div>
    <div id="interactive-canvas" class="mx-auto shadow-2xl" style="max-width: 800px;"></div>
    <div class="flex justify-center gap-4 mt-6 flex-wrap">
     <button onclick="resetEcosystem()" class="bg-green-700 hover:bg-green-800 text-white px-6 py-3 rounded-full font-semibold transition"> 🔄 Reiniciar </button> <button onclick="toggleRain()" class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-full font-semibold transition"> 🌧️ Chuva </button> <button onclick="addButterflies()" class="bg-amber-500 hover:bg-amber-600 text-white px-6 py-3 rounded-full font-semibold transition"> 🦋 Borboletas </button>
    </div>
   </div>
  </section><!-- Soluções Section -->
  <section id="solucoes" class="w-full py-20 px-4 bg-gradient-to-b from-green-50 to-[#f8faf5]">
   <div class="max-w-6xl mx-auto section-fade">
    <div class="text-center mb-16">
     <span class="text-sm font-bold text-green-600 uppercase tracking-widest">Caminhos</span>
     <h2 class="font-display text-3xl md:text-5xl font-bold text-green-900 mt-4">Soluções Sustentáveis</h2>
    </div>
    <div class="grid md:grid-cols-3 gap-8">
     <div class="bg-white rounded-3xl p-8 shadow-lg card-hover border border-green-100">
      <div class="w-16 h-16 bg-green-100 rounded-2xl flex items-center justify-center text-3xl mb-6">
       🌿
      </div>
      <h3 class="font-display font-bold text-xl text-green-900 mb-3">Plantio Direto</h3>
      <p class="text-green-700 leading-relaxed">Reduz a erosão em até 90% e aumenta a matéria orgânica do solo, mantendo a terra fértil por gerações.</p>
     </div>
     <div class="bg-white rounded-3xl p-8 shadow-lg card-hover border border-green-100">
      <div class="w-16 h-16 bg-blue-100 rounded-2xl flex items-center justify-center text-3xl mb-6">
       💧
      </div>
      <h3 class="font-display font-bold text-xl text-green-900 mb-3">Irrigação por Gotejamento</h3>
      <p class="text-green-700 leading-relaxed">Economiza até 70% de água comparado à irrigação convencional, levando água diretamente à raiz.</p>
     </div>
     <div class="bg-white rounded-3xl p-8 shadow-lg card-hover border border-green-100">
      <div class="w-16 h-16 bg-amber-100 rounded-2xl flex items-center justify-center text-3xl mb-6">
       🐄
      </div>
      <h3 class="font-display font-bold text-xl text-green-900 mb-3">Sistema ILPF</h3>
      <p class="text-green-700 leading-relaxed">Integração Lavoura-Pecuária-Floresta: produção diversificada que recupera pastagens degradadas.</p>
     </div>
    </div>
   </div>
  </section><!-- Quiz Section -->
  <section id="quiz" class="w-full py-20 px-4">
   <div class="max-w-3xl mx-auto section-fade">
    <div class="text-center mb-12">
     <span class="text-sm font-bold text-green-600 uppercase tracking-widest">Teste seus Conhecimentos</span>
     <h2 class="font-display text-3xl md:text-4xl font-bold text-green-900 mt-4">Quiz Sustentável</h2>
    </div>
    <div id="quizContainer" class="bg-white rounded-3xl p-8 shadow-xl border border-green-100">
     <div id="quizContent"></div>
    </div>
   </div>
  </section><!-- Créditos Section -->
  <section id="creditos" class="w-full py-16 px-4 bg-green-900">
   <div class="max-w-4xl mx-auto text-center">
    <span class="tag-agrinho mb-6">🏷️ agrinho</span>
    <h2 class="font-display text-2xl md:text-3xl font-bold text-white mt-6 mb-4">Créditos</h2>
    <p class="text-green-200 mb-2">Projeto desenvolvido para o <strong class="text-white">Programa Agrinho 2025</strong></p>
    <p class="text-green-200 mb-2">Tema: <em>"Agro forte, futuro sustentável: equilíbrio entre produção e meio ambiente"</em></p>
    <p class="text-green-300 mt-6 text-sm">Desenvolvido com HTML, CSS e JavaScript (P5.js)</p>
    <p class="text-green-300 text-sm mt-1">© 2025 - Todos os direitos reservados</p>
    <div class="mt-8 flex justify-center gap-4 flex-wrap text-green-400 text-xs">
     <span>Fontes de dados: IBGE, Embrapa, MAPA</span>
    </div>
   </div>
  </section>
  <script>
    // Element SDK
    const defaultConfig = {
      site_title: 'Agro Forte, Futuro Sustentável',
      background_color: '#f8faf5',
      surface_color: '#ffffff',
      text_color: '#1a2e05',
      primary_action_color: '#166534',
      secondary_action_color: '#65a30d',
      font_family: 'Playfair Display',
      font_size: 16
    };

    window.elementSdk.init({
      defaultConfig,
      onConfigChange: async (config) => {
        const title = config.site_title || defaultConfig.site_title;
        document.getElementById('mainTitle').textContent = title;
        
        document.body.style.backgroundColor = config.background_color || defaultConfig.background_color;
        document.body.style.color = config.text_color || defaultConfig.text_color;
        
        const font = config.font_family || defaultConfig.font_family;
        document.querySelectorAll('.font-display').forEach(el => {
          el.style.fontFamily = `${font}, serif`;
        });

        const baseSize = config.font_size || defaultConfig.font_size;
        document.body.style.fontSize = `${baseSize}px`;
      },
      mapToCapabilities: (config) => ({
        recolorables: [
          { get: () => config.background_color || defaultConfig.background_color, set: (v) => { config.background_color = v; window.elementSdk.setConfig({ background_color: v }); } },
          { get: () => config.surface_color || defaultConfig.surface_color, set: (v) => { config.surface_color = v; window.elementSdk.setConfig({ surface_color: v }); } },
          { get: () => config.text_color || defaultConfig.text_color, set: (v) => { config.text_color = v; window.elementSdk.setConfig({ text_color: v }); } },
          { get: () => config.primary_action_color || defaultConfig.primary_action_color, set: (v) => { config.primary_action_color = v; window.elementSdk.setConfig({ primary_action_color: v }); } },
          { get: () => config.secondary_action_color || defaultConfig.secondary_action_color, set: (v) => { config.secondary_action_color = v; window.elementSdk.setConfig({ secondary_action_color: v }); } }
        ],
        borderables: [],
        fontEditable: {
          get: () => config.font_family || defaultConfig.font_family,
          set: (v) => { config.font_family = v; window.elementSdk.setConfig({ font_family: v }); }
        },
        fontSizeable: {
          get: () => config.font_size || defaultConfig.font_size,
          set: (v) => { config.font_size = v; window.elementSdk.setConfig({ font_size: v }); }
        }
      }),
      mapToEditPanelValues: (config) => new Map([
        ['site_title', config.site_title || defaultConfig.site_title]
      ])
    });

    // Scroll animations
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) entry.target.classList.add('visible');
      });
    }, { threshold: 0.1 });
    document.querySelectorAll('.section-fade').forEach(el => observer.observe(el));

    // Progress bar
    window.addEventListener('scroll', () => {
      const scrolled = window.scrollY / (document.documentElement.scrollHeight - window.innerHeight);
      document.getElementById('progressBar').style.transform = `scaleX(${scrolled})`;
    });

    // Stats animation
    function animateStats() {
      const targets = [{ id: 'stat1', end: 24, suffix: '%' }, { id: 'stat2', end: 218, suffix: 'M' }, { id: 'stat3', end: 83, suffix: '%' }, { id: 'stat4', end: 160, suffix: '+' }];
      targets.forEach(t => {
        let current = 0;
        const step = t.end / 60;
        const interval = setInterval(() => {
          current += step;
          if (current >= t.end) { current = t.end; clearInterval(interval); }
          document.getElementById(t.id).textContent = Math.round(current) + t.suffix;
        }, 25);
      });
    }
    const statsObserver = new IntersectionObserver((entries) => {
      if (entries[0].isIntersecting) { animateStats(); statsObserver.disconnect(); }
    }, { threshold: 0.3 });
    statsObserver.observe(document.getElementById('dados'));

    // Hero P5.js sketch
    let heroSketch = new p5((p) => {
      let particles = [];
      let canvasW = window.innerWidth;
      let canvasH = window.innerHeight;
      
      p.setup = () => {
        const c = p.createCanvas(canvasW, canvasH);
        c.parent('hero-canvas');
        for (let i = 0; i < 50; i++) {
          particles.push({ 
            x: p.random(canvasW), 
            y: p.random(canvasH), 
            size: p.random(4, 12), 
            speed: p.random(0.2, 0.8), 
            opacity: p.random(50, 150), 
            type: p.random() > 0.5 ? 'leaf' : 'dot' 
          });
        }
      };
      
      p.draw = () => {
        p.clear();
        particles.forEach(pt => {
          pt.y -= pt.speed;
          pt.x += p.sin(p.frameCount * 0.01 + pt.size) * 0.3;
          if (pt.y < -20) { pt.y = canvasH + 20; pt.x = p.random(canvasW); }
          if (pt.type === 'leaf') {
            p.push(); 
            p.translate(pt.x, pt.y); 
            p.rotate(p.frameCount * 0.02 + pt.size);
            p.noStroke(); 
            p.fill(34, 197, 94, pt.opacity);
            p.ellipse(0, 0, pt.size, pt.size * 2);
            p.pop();
          } else {
            p.noStroke(); 
            p.fill(101, 163, 13, pt.opacity);
            p.circle(pt.x, pt.y, pt.size);
          }
        });
      };
      
      p.windowResized = () => { 
        canvasW = window.innerWidth;
        canvasH = window.innerHeight;
        p.resizeCanvas(canvasW, canvasH); 
      };
    });

    // Interactive ecosystem P5.js
    let trees = [], animals = [], raindrops = [], butterflies = [];
    let isRaining = false;
    let ecosystemP5;

    function resetEcosystem() { trees = []; animals = []; raindrops = []; butterflies = []; }
    function toggleRain() { isRaining = !isRaining; }
    function addButterflies() { for (let i = 0; i < 5; i++) butterflies.push({ x: Math.random() * 780 + 10, y: Math.random() * 300 + 50, vx: (Math.random() - 0.5) * 2, vy: (Math.random() - 0.5) * 1.5, color: [Math.random()*255, Math.random()*100 + 100, Math.random()*255] }); }

    ecosystemP5 = new p5((p) => {
      let canvasWidth = 800;
      let canvasHeight = 450;
      
      p.setup = () => {
        const c = p.createCanvas(canvasWidth, canvasHeight);
        c.parent('interactive-canvas');
      };
      
      p.draw = () => {
        // Sky gradient
        for (let y = 0; y < 300; y++) {
          const col = p.lerpColor(p.color(135, 206, 235), p.color(200, 230, 255), y / 300);
          p.stroke(col);
          p.line(0, y, canvasWidth, y);
        }
        
        // Ground
        for (let y = 300; y < canvasHeight; y++) {
          const col = p.lerpColor(p.color(76, 175, 80), p.color(56, 142, 60), (y - 300) / 150);
          p.stroke(col);
          p.line(0, y, canvasWidth, y);
        }

        // Sun
        p.noStroke(); 
        p.fill(255, 235, 59, 200);
        p.circle(700, 60, 80);
        p.fill(255, 235, 59, 50);
        p.circle(700, 60, 120);

        // Trees
        trees.forEach(t => {
          p.fill(101, 67, 33); 
          p.noStroke();
          p.rect(t.x - 5, t.y - t.h, 10, t.h);
          p.fill(34, 139, 34, 200);
          p.ellipse(t.x, t.y - t.h - 15, t.w, t.w);
          p.fill(46, 160, 46, 150);
          p.ellipse(t.x - 8, t.y - t.h - 8, t.w * 0.7, t.w * 0.7);
          if (t.h < t.maxH) t.h += 0.5;
          if (t.w < t.maxW) t.w += 0.3;
        });

        // Animals
        animals.forEach(a => {
          a.x += a.vx;
          if (a.x > canvasWidth + 20 || a.x < -20) a.vx *= -1;
          p.fill(a.color); 
          p.noStroke();
          p.ellipse(a.x, a.y, 20, 14);
          p.ellipse(a.x + (a.vx > 0 ? 10 : -10), a.y - 4, 10, 10);
        });

        // Rain
        if (isRaining) {
          if (p.frameCount % 2 === 0) raindrops.push({ x: p.random(canvasWidth), y: 0, speed: p.random(4, 8) });
          p.stroke(100, 149, 237, 150); 
          p.strokeWeight(2);
          for (let i = raindrops.length - 1; i >= 0; i--) {
            raindrops[i].y += raindrops[i].speed;
            p.line(raindrops[i].x, raindrops[i].y, raindrops[i].x, raindrops[i].y + 10);
            if (raindrops[i].y > canvasHeight) raindrops.splice(i, 1);
          }
          p.strokeWeight(1);
        }

        // Butterflies
        butterflies.forEach(b => {
          b.x += b.vx; 
          b.y += b.vy + p.sin(p.frameCount * 0.05) * 0.5;
          if (b.x < 0 || b.x > canvasWidth) b.vx *= -1;
          if (b.y < 20 || b.y > 280) b.vy *= -1;
          p.noStroke(); 
          p.fill(b.color[0], b.color[1], b.color[2], 200);
          p.ellipse(b.x - 6, b.y - 3, 12, 8);
          p.ellipse(b.x + 6, b.y - 3, 12, 8);
          p.fill(50); 
          p.ellipse(b.x, b.y, 4, 10);
        });

        // Instructions
        p.fill(0, 0, 0, 80); 
        p.noStroke(); 
        p.textSize(12); 
        p.textAlign(p.LEFT);
        p.text('🖱️ Mova para plantar | Clique para adicionar animais', 15, 25);

        // Tree count
        p.textAlign(p.RIGHT);
        p.fill(34, 139, 34); 
        p.textSize(14);
        p.text(`🌳 ${trees.length} árvores | 🐄 ${animals.length} animais | 🦋 ${butterflies.length} borboletas`, canvasWidth - 15, 25);
      };

      p.mouseMoved = () => {
        if (p.mouseX > 0 && p.mouseX < canvasWidth && p.mouseY > 0 && p.mouseY < canvasHeight) {
          if (p.frameCount % 15 === 0 && trees.length < 50) {
            trees.push({ 
              x: p.mouseX, 
              y: 300 + p.random(20), 
              h: 5, 
              w: 5, 
              maxH: p.random(40, 80), 
              maxW: p.random(30, 55) 
            });
          }
        }
        return false;
      };

      p.mousePressed = () => {
        if (p.mouseX > 0 && p.mouseX < canvasWidth && p.mouseY > 0 && p.mouseY < canvasHeight && animals.length < 20) {
          const colors = [[139, 90, 43], [80, 80, 80], [200, 150, 50], [255, 255, 255]];
          animals.push({ 
            x: p.mouseX, 
            y: 305 + Math.random() * 30, 
            vx: (Math.random() - 0.5) * 2, 
            color: colors[Math.floor(Math.random() * colors.length)] 
          });
        }
        return false;
      };
    });


    // Quiz
    const questions = [
      { q: 'O que é o sistema ILPF?', options: ['Irrigação Lateral Por Filtragem', 'Integração Lavoura-Pecuária-Floresta', 'Instituto de Logística e Produção Florestal'], answer: 1 },
      { q: 'Quanto de água a irrigação por gotejamento pode economizar?', options: ['Até 30%', 'Até 50%', 'Até 70%'], answer: 2 },
      { q: 'O plantio direto reduz a erosão em até:', options: ['50%', '70%', '90%'], answer: 2 },
      { q: 'Quantos países o Brasil ajuda a alimentar?', options: ['Mais de 80', 'Mais de 160', 'Mais de 200'], answer: 1 }
    ];
    let currentQ = 0, score = 0;

    function renderQuiz() {
      const container = document.getElementById('quizContent');
      if (currentQ >= questions.length) {
        container.innerHTML = `<div class="text-center"><span class="text-5xl mb-4 block">${score >= 3 ? '🏆' : '📚'}</span><h3 class="font-display text-2xl font-bold text-green-900 mb-2">Resultado: ${score}/${questions.length}</h3><p class="text-green-700 mb-6">${score >= 3 ? 'Parabéns! Você conhece bem a sustentabilidade no agro!' : 'Continue aprendendo sobre o agro sustentável!'}</p><button onclick="currentQ=0;score=0;renderQuiz();" class="bg-green-700 hover:bg-green-800 text-white px-6 py-3 rounded-full font-semibold transition">Tentar Novamente</button></div>`;
        return;
      }
      const q = questions[currentQ];
      container.innerHTML = `<div class="mb-4 text-sm text-green-600 font-semibold">Pergunta ${currentQ + 1} de ${questions.length}</div><h3 class="font-display text-xl font-bold text-green-900 mb-6">${q.q}</h3><div class="space-y-3">${q.options.map((opt, i) => `<button onclick="checkAnswer(${i})" class="w-full text-left p-4 rounded-xl border-2 border-green-200 hover:border-green-500 hover:bg-green-50 transition font-medium text-green-800">${opt}</button>`).join('')}</div>`;
    }

    function checkAnswer(i) {
      if (i === questions[currentQ].answer) score++;
      currentQ++;
      renderQuiz();
    }
    renderQuiz();

    // Smooth scroll
    document.querySelectorAll('a[href^="#"]').forEach(a => {
      a.addEventListener('click', (e) => {
        e.preventDefault();
        document.querySelector(a.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
      });
    });

    lucide.createIcons();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'a087e04a3d1b9d59',t:'MTc4MDkyMTQ5NA=='};var a=document.createElement('script');a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
