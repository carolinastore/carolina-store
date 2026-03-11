<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Carolina Store</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Nunito:wght@300;400;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --cream: #fdf6ec;
      --warm: #f5e6cc;
      --terracotta: #c4622d;
      --rust: #a0421e;
      --sand: #d9b88c;
      --forest: #3d5a43;
      --dark: #2a1f14;
      --text: #3e2c1a;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Nunito', sans-serif;
      background-color: var(--cream);
      color: var(--text);
      overflow-x: hidden;
    }

    /* ── NOISE TEXTURE OVERLAY ── */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 1000;
      opacity: 0.5;
    }

    /* ── NAV ── */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 18px 48px;
      background: rgba(253, 246, 236, 0.88);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(196,98,45,0.12);
    }

    .nav-logo {
      font-family: 'Playfair Display', serif;
      font-size: 1.4rem;
      color: var(--terracotta);
      font-style: italic;
      letter-spacing: -0.5px;
    }

    .nav-links {
      display: flex;
      gap: 32px;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--text);
      font-size: 0.85rem;
      font-weight: 600;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      transition: color 0.2s;
    }

    .nav-links a:hover { color: var(--terracotta); }

    .nav-whatsapp {
      background: var(--forest);
      color: #fff !important;
      padding: 9px 20px;
      border-radius: 100px;
      transition: background 0.2s !important;
    }

    .nav-whatsapp:hover { background: #2e4433 !important; color: #fff !important; }

    /* ── HERO ── */
    .hero {
      min-height: 100vh;
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      padding: 100px 48px 60px;
      position: relative;
      overflow: hidden;
    }

    .hero-bg-pattern {
      position: absolute;
      inset: 0;
      background-image:
        repeating-linear-gradient(45deg, rgba(196,98,45,0.04) 0px, rgba(196,98,45,0.04) 1px, transparent 1px, transparent 20px),
        repeating-linear-gradient(-45deg, rgba(196,98,45,0.04) 0px, rgba(196,98,45,0.04) 1px, transparent 1px, transparent 20px);
    }

    .hero-content { position: relative; z-index: 2; }

    .hero-tag {
      display: inline-block;
      background: var(--terracotta);
      color: #fff;
      font-size: 0.7rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      padding: 6px 16px;
      border-radius: 100px;
      margin-bottom: 24px;
      animation: fadeUp 0.6s ease both;
    }

    .hero h1 {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.8rem, 5vw, 4.5rem);
      line-height: 1.1;
      color: var(--dark);
      margin-bottom: 24px;
      animation: fadeUp 0.6s 0.1s ease both;
    }

    .hero h1 em {
      color: var(--terracotta);
      font-style: italic;
    }

    .hero p {
      font-size: 1.05rem;
      line-height: 1.8;
      color: #6b4f35;
      max-width: 480px;
      margin-bottom: 40px;
      font-weight: 300;
      animation: fadeUp 0.6s 0.2s ease both;
    }

    .hero-buttons {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
      animation: fadeUp 0.6s 0.3s ease both;
    }

    .btn-primary {
      background: var(--terracotta);
      color: #fff;
      padding: 15px 32px;
      border-radius: 100px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.9rem;
      letter-spacing: 0.5px;
      transition: all 0.2s;
      box-shadow: 0 4px 20px rgba(196,98,45,0.3);
    }

    .btn-primary:hover {
      background: var(--rust);
      transform: translateY(-2px);
      box-shadow: 0 8px 28px rgba(196,98,45,0.4);
    }

    .btn-secondary {
      background: transparent;
      color: var(--text);
      padding: 15px 32px;
      border-radius: 100px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.9rem;
      border: 2px solid var(--sand);
      transition: all 0.2s;
    }

    .btn-secondary:hover {
      border-color: var(--terracotta);
      color: var(--terracotta);
    }

    .hero-visual {
      position: relative;
      z-index: 2;
      display: flex;
      justify-content: center;
      align-items: center;
      animation: fadeUp 0.8s 0.2s ease both;
    }

    .hero-mosaic {
      display: grid;
      grid-template-columns: 1fr 1fr;
      grid-template-rows: 1fr 1fr;
      gap: 12px;
      width: 420px;
      height: 420px;
    }

    .mosaic-item {
      border-radius: 16px;
      overflow: hidden;
      background: var(--warm);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3.5rem;
      position: relative;
    }

    .mosaic-item:first-child {
      grid-row: span 2;
      border-radius: 24px;
    }

    .mosaic-item .weave-bg {
      position: absolute;
      inset: 0;
      opacity: 0.15;
      background-image:
        repeating-linear-gradient(0deg, var(--terracotta) 0, var(--terracotta) 2px, transparent 2px, transparent 12px),
        repeating-linear-gradient(90deg, var(--terracotta) 0, var(--terracotta) 2px, transparent 2px, transparent 12px);
    }

    .mosaic-emoji { position: relative; z-index: 1; }

    /* ── SECTION HEADER ── */
    .section-header {
      text-align: center;
      margin-bottom: 56px;
    }

    .section-label {
      display: inline-block;
      font-size: 0.7rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--terracotta);
      font-weight: 600;
      margin-bottom: 12px;
    }

    .section-header h2 {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2rem, 3.5vw, 2.8rem);
      color: var(--dark);
      line-height: 1.2;
    }

    .section-header p {
      margin-top: 16px;
      font-size: 1rem;
      color: #6b4f35;
      font-weight: 300;
      max-width: 520px;
      margin-left: auto;
      margin-right: auto;
      line-height: 1.7;
    }

    /* ── CATALOG ── */
    #catalogo {
      padding: 100px 48px;
      background: var(--warm);
      position: relative;
    }

    #catalogo::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 4px;
      background: linear-gradient(90deg, var(--terracotta), var(--sand), var(--forest));
    }

    .catalog-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 28px;
      max-width: 1200px;
      margin: 0 auto;
    }

    .product-card {
      background: var(--cream);
      border-radius: 20px;
      overflow: hidden;
      box-shadow: 0 2px 12px rgba(60,30,10,0.08);
      transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
      cursor: pointer;
    }

    .product-card:hover {
      transform: translateY(-8px) scale(1.01);
      box-shadow: 0 16px 40px rgba(60,30,10,0.15);
    }

    .product-img {
      width: 100%;
      aspect-ratio: 4/3;
      background: linear-gradient(135deg, var(--warm), var(--sand));
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 5rem;
      position: relative;
      overflow: hidden;
    }

    .product-img::before {
      content: '';
      position: absolute;
      inset: 0;
      background-image:
        repeating-linear-gradient(30deg, rgba(196,98,45,0.07) 0, rgba(196,98,45,0.07) 1px, transparent 1px, transparent 14px),
        repeating-linear-gradient(-30deg, rgba(61,90,67,0.07) 0, rgba(61,90,67,0.07) 1px, transparent 1px, transparent 14px);
    }

    .product-emoji { position: relative; z-index: 1; filter: drop-shadow(0 4px 8px rgba(0,0,0,0.15)); }

    .product-badge {
      position: absolute;
      top: 12px;
      right: 12px;
      background: var(--terracotta);
      color: #fff;
      font-size: 0.65rem;
      font-weight: 700;
      letter-spacing: 1px;
      text-transform: uppercase;
      padding: 4px 10px;
      border-radius: 100px;
      z-index: 2;
    }

    .product-info {
      padding: 20px 24px 24px;
    }

    .product-info h3 {
      font-family: 'Playfair Display', serif;
      font-size: 1.2rem;
      color: var(--dark);
      margin-bottom: 6px;
    }

    .product-info .desc {
      font-size: 0.85rem;
      color: #7a5c40;
      line-height: 1.6;
      margin-bottom: 16px;
      font-weight: 300;
    }

    .product-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .price {
      font-family: 'Playfair Display', serif;
      font-size: 1.3rem;
      color: var(--terracotta);
      font-weight: 700;
    }

    .price span {
      font-size: 0.75rem;
      color: #aaa;
      font-family: 'Nunito', sans-serif;
      font-weight: 400;
      text-decoration: line-through;
      margin-left: 6px;
    }

    .btn-order {
      background: var(--forest);
      color: #fff;
      padding: 10px 18px;
      border-radius: 100px;
      text-decoration: none;
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.5px;
      transition: all 0.2s;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .btn-order:hover {
      background: #2e4433;
      transform: scale(1.05);
    }

    .colors {
      display: flex;
      gap: 6px;
      margin-bottom: 14px;
    }

    .color-dot {
      width: 14px;
      height: 14px;
      border-radius: 50%;
      border: 2px solid rgba(255,255,255,0.8);
      box-shadow: 0 0 0 1px rgba(0,0,0,0.1);
    }

    /* ── FEATURES ── */
    #nosotros {
      padding: 100px 48px;
      background: var(--cream);
    }

    .features-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 32px;
      max-width: 960px;
      margin: 0 auto;
    }

    .feature-item {
      text-align: center;
      padding: 40px 28px;
      border-radius: 20px;
      background: var(--warm);
      border: 1px solid rgba(196,98,45,0.1);
      transition: transform 0.2s;
    }

    .feature-item:hover { transform: translateY(-4px); }

    .feature-icon {
      font-size: 2.5rem;
      margin-bottom: 20px;
      display: block;
    }

    .feature-item h3 {
      font-family: 'Playfair Display', serif;
      font-size: 1.1rem;
      color: var(--dark);
      margin-bottom: 10px;
    }

    .feature-item p {
      font-size: 0.88rem;
      color: #7a5c40;
      line-height: 1.7;
      font-weight: 300;
    }

    /* ── PROCESS ── */
    .process-section {
      padding: 100px 48px;
      background: var(--dark);
      color: var(--cream);
    }

    .process-section .section-label { color: var(--sand); }
    .process-section h2 { color: var(--cream); }
    .process-section .section-header p { color: rgba(253,246,236,0.6); }

    .process-steps {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 2px;
      max-width: 900px;
      margin: 0 auto;
      position: relative;
    }

    .process-steps::before {
      content: '';
      position: absolute;
      top: 28px;
      left: 12%;
      right: 12%;
      height: 2px;
      background: linear-gradient(90deg, var(--terracotta), var(--sand));
    }

    .step {
      text-align: center;
      padding: 20px;
      position: relative;
    }

    .step-num {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      background: var(--terracotta);
      color: #fff;
      font-family: 'Playfair Display', serif;
      font-size: 1.3rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 20px;
      position: relative;
      z-index: 1;
    }

    .step h4 {
      font-family: 'Playfair Display', serif;
      font-size: 1rem;
      color: var(--cream);
      margin-bottom: 8px;
    }

    .step p {
      font-size: 0.82rem;
      color: rgba(253,246,236,0.55);
      font-weight: 300;
      line-height: 1.6;
    }

    /* ── CONTACT / CTA ── */
    #contacto {
      padding: 100px 48px;
      background: var(--warm);
      text-align: center;
    }

    .cta-box {
      background: var(--cream);
      border-radius: 28px;
      padding: 64px;
      max-width: 700px;
      margin: 0 auto;
      box-shadow: 0 4px 40px rgba(60,30,10,0.1);
      border: 1px solid rgba(196,98,45,0.12);
      position: relative;
      overflow: hidden;
    }

    .cta-box::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 5px;
      background: linear-gradient(90deg, var(--terracotta), var(--forest));
    }

    .cta-box .big-emoji {
      font-size: 4rem;
      display: block;
      margin-bottom: 24px;
    }

    .cta-box h2 {
      font-family: 'Playfair Display', serif;
      font-size: 2rem;
      color: var(--dark);
      margin-bottom: 16px;
      line-height: 1.2;
    }

    .cta-box p {
      color: #7a5c40;
      font-size: 1rem;
      line-height: 1.7;
      margin-bottom: 36px;
      font-weight: 300;
    }

    .btn-whatsapp {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      background: #25D366;
      color: #fff;
      padding: 18px 40px;
      border-radius: 100px;
      text-decoration: none;
      font-size: 1rem;
      font-weight: 700;
      letter-spacing: 0.5px;
      transition: all 0.25s;
      box-shadow: 0 4px 24px rgba(37,211,102,0.35);
    }

    .btn-whatsapp:hover {
      background: #1ebe5d;
      transform: translateY(-3px);
      box-shadow: 0 10px 36px rgba(37,211,102,0.4);
    }

    .btn-whatsapp svg {
      width: 22px;
      height: 22px;
      fill: #fff;
    }

    .contact-options {
      display: flex;
      justify-content: center;
      gap: 32px;
      margin-top: 32px;
      flex-wrap: wrap;
    }

    .contact-option {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.85rem;
      color: #7a5c40;
      font-weight: 300;
    }

    /* ── FOOTER ── */
    footer {
      background: var(--dark);
      color: rgba(253,246,236,0.5);
      text-align: center;
      padding: 32px 48px;
      font-size: 0.82rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: gap;
    }

    footer .footer-logo {
      font-family: 'Playfair Display', serif;
      font-size: 1.1rem;
      color: var(--sand);
      font-style: italic;
    }

    /* ── ANIMATIONS ── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .animate-on-scroll {
      opacity: 0;
      transform: translateY(28px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }

    .animate-on-scroll.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* ── RESPONSIVE ── */
    @media (max-width: 900px) {
      nav { padding: 16px 24px; }
      .nav-links { display: none; }
      .hero { grid-template-columns: 1fr; padding: 100px 24px 60px; }
      .hero-mosaic { width: 280px; height: 280px; margin: 40px auto 0; }
      #catalogo, #nosotros, #contacto, .process-section { padding: 80px 24px; }
      .features-grid { grid-template-columns: 1fr; }
      .process-steps { grid-template-columns: 1fr 1fr; }
      .process-steps::before { display: none; }
      .cta-box { padding: 40px 24px; }
      footer { flex-direction: column; gap: 12px; }
    }

    @media (max-width: 480px) {
      .catalog-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <!-- NAV -->
  <nav>
    <div class="nav-logo">Carolina Store</div>
    <ul class="nav-links">
      <li><a href="#catalogo">Catálogo</a></li>
      <li><a href="#nosotros">Nosotros</a></li>
      <li><a href="#contacto" class="nav-whatsapp">✉ Contacto</a></li>
    </ul>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <div class="hero-bg-pattern"></div>
    <div class="hero-content">
      <span class="hero-tag">✦ Hecho a mano con amor</span>
      <h1>Mochilas tejidas<br/><em>únicas</em> para ti</h1>
      <p>Cada puntada cuenta una historia. Diseños artesanales colombianos elaborados con los mejores hilos, llenos de color, textura y alma.</p>
      <div class="hero-buttons">
        <a href="#catalogo" class="btn-primary">Ver catálogo</a>
        <a href="#contacto" class="btn-secondary">Pedir la mía</a>
      </div>
    </div>
    <div class="hero-visual">
      <div class="hero-mosaic">
        <div class="mosaic-item">
          <div class="weave-bg"></div>
          <span class="mosaic-emoji">🎒</span>
        </div>
        <div class="mosaic-item">
          <div class="weave-bg"></div>
          <span class="mosaic-emoji">🧶</span>
        </div>
        <div class="mosaic-item">
          <div class="weave-bg"></div>
          <span class="mosaic-emoji">🌺</span>
        </div>
      </div>
    </div>
  </section>

  <!-- CATALOG -->
  <section id="catalogo">
    <div class="section-header animate-on-scroll">
      <span class="section-label">— Nuestros productos —</span>
      <h2>Catálogo artesanal</h2>
      <p>Cada mochila es única, tejida a mano con hilos de alta calidad. Personaliza colores y tamaños a tu gusto.</p>
    </div>

    <div class="catalog-grid">

      <!-- Producto 1 -->
      <div class="product-card animate-on-scroll">
        <div class="product-img">
          <span class="product-badge">⭐ Popular</span>
          <span class="product-emoji">🎒</span>
        </div>
        <div class="product-info">
          <h3>Mochila Wayuu Grande</h3>
          <div class="colors">
            <span class="color-dot" style="background:#c4622d"></span>
            <span class="color-dot" style="background:#3d5a43"></span>
            <span class="color-dot" style="background:#8b4513"></span>
            <span class="color-dot" style="background:#2c5f8a"></span>
          </div>
          <p class="desc">Mochila grande tejida a crochet con diseños geométricos tradicionales. Ideal para el diario.</p>
          <div class="product-footer">
            <div class="price">$120.000 <span>$150.000</span></div>
            <a href="https://wa.me/573008617943?text=Hola!%20Me%20interesa%20la%20Mochila%20Wayuu%20Grande%20%F0%9F%8E%92" target="_blank" class="btn-order">
              <svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.852L.057 23.93l6.225-1.635A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.886a9.896 9.896 0 01-5.031-1.378l-.361-.214-3.741.981 1-3.643-.235-.374A9.866 9.866 0 012.114 12C2.114 6.54 6.54 2.114 12 2.114c5.46 0 9.886 4.426 9.886 9.886 0 5.46-4.426 9.886-9.886 9.886z"/></svg>
              Pedir
            </a>
          </div>
        </div>
      </div>

      <!-- Producto 2 -->
      <div class="product-card animate-on-scroll">
        <div class="product-img">
          <span class="product-badge" style="background:var(--forest)">🌿 Nuevo</span>
          <span class="product-emoji">👜</span>
        </div>
        <div class="product-info">
          <h3>Mochila Boho Mediana</h3>
          <div class="colors">
            <span class="color-dot" style="background:#b5835a"></span>
            <span class="color-dot" style="background:#c4622d"></span>
            <span class="color-dot" style="background:#7a3b69"></span>
          </div>
          <p class="desc">Estilo bohemio con flecos y borlas. Perfecta para playa, ciudad o festivales.</p>
          <div class="product-footer">
            <div class="price">$85.000</div>
            <a href="https://wa.me/573001234567?text=Hola!%20Me%20interesa%20la%20Mochila%20Boho%20Mediana%20%F0%9F%91%9C" target="_blank" class="btn-order">
              <svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.852L.057 23.93l6.225-1.635A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.886a9.896 9.896 0 01-5.031-1.378l-.361-.214-3.741.981 1-3.643-.235-.374A9.866 9.866 0 012.114 12C2.114 6.54 6.54 2.114 12 2.114c5.46 0 9.886 4.426 9.886 9.886 0 5.46-4.426 9.886-9.886 9.886z"/></svg>
              Pedir
            </a>
          </div>
        </div>
      </div>

      <!-- Producto 3 -->
      <div class="product-card animate-on-scroll">
        <div class="product-img">
          <span class="product-emoji">🎀</span>
        </div>
        <div class="product-info">
          <h3>Bolso Mini Tejido</h3>
          <div class="colors">
            <span class="color-dot" style="background:#d4a0c8"></span>
            <span class="color-dot" style="background:#c4622d"></span>
            <span class="color-dot" style="background:#f5c518"></span>
            <span class="color-dot" style="background:#2c5f8a"></span>
          </div>
          <p class="desc">Mini bolso con asa larga, tejido en colores vibrantes. Ideal para salidas casuales.</p>
          <div class="product-footer">
            <div class="price">$55.000</div>
            <a href="https://wa.me/573001234567?text=Hola!%20Me%20interesa%20el%20Bolso%20Mini%20Tejido%20%F0%9F%8E%80" target="_blank" class="btn-order">
              <svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.852L.057 23.93l6.225-1.635A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.886a9.896 9.896 0 01-5.031-1.378l-.361-.214-3.741.981 1-3.643-.235-.374A9.866 9.866 0 012.114 12C2.114 6.54 6.54 2.114 12 2.114c5.46 0 9.886 4.426 9.886 9.886 0 5.46-4.426 9.886-9.886 9.886z"/></svg>
              Pedir
            </a>
          </div>
        </div>
      </div>

      <!-- Producto 4 -->
      <div class="product-card animate-on-scroll">
        <div class="product-img">
          <span class="product-badge" style="background:#7a3b69">🎁 Personalizable</span>
          <span class="product-emoji">🧺</span>
        </div>
        <div class="product-info">
          <h3>Mochila Personalizada</h3>
          <div class="colors">
            <span class="color-dot" style="background:#c4622d"></span>
            <span class="color-dot" style="background:#3d5a43"></span>
            <span class="color-dot" style="background:#2c5f8a"></span>
            <span class="color-dot" style="background:#d4a0c8"></span>
          </div>
          <p class="desc">Elige colores, tamaño y diseño. Te tejemos la mochila de tus sueños desde cero.</p>
          <div class="product-footer">
            <div class="price">Desde $90.000</div>
            <a href="https://wa.me/573001234567?text=Hola!%20Quiero%20una%20Mochila%20Personalizada%20%F0%9F%A7%BA%20%C2%BFme%20cuentas%20las%20opciones?" target="_blank" class="btn-order">
              <svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.852L.057 23.93l6.225-1.635A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.886a9.896 9.896 0 01-5.031-1.378l-.361-.214-3.741.981 1-3.643-.235-.374A9.866 9.866 0 012.114 12C2.114 6.54 6.54 2.114 12 2.114c5.46 0 9.886 4.426 9.886 9.886 0 5.46-4.426 9.886-9.886 9.886z"/></svg>
              Cotizar
            </a>
          </div>
        </div>
      </div>

      <!-- Producto 5 -->
      <div class="product-card animate-on-scroll">
        <div class="product-img">
          <span class="product-emoji">🌸</span>
        </div>
        <div class="product-info">
          <h3>Mochila Floral Tejida</h3>
          <div class="colors">
            <span class="color-dot" style="background:#e8a0b4"></span>
            <span class="color-dot" style="background:#c4622d"></span>
            <span class="color-dot" style="background:#f5e642"></span>
          </div>
          <p class="desc">Diseño floral en relieve, tejida con hilo de algodón orgánico. Suave y resistente.</p>
          <div class="product-footer">
            <div class="price">$98.000 <span>$120.000</span></div>
            <a href="https://wa.me/573001234567?text=Hola!%20Me%20interesa%20la%20Mochila%20Floral%20Tejida%20%F0%9F%8C%B8" target="_blank" class="btn-order">
              <svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.852L.057 23.93l6.225-1.635A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.886a9.896 9.896 0 01-5.031-1.378l-.361-.214-3.741.981 1-3.643-.235-.374A9.866 9.866 0 012.114 12C2.114 6.54 6.54 2.114 12 2.114c5.46 0 9.886 4.426 9.886 9.886 0 5.46-4.426 9.886-9.886 9.886z"/></svg>
              Pedir
            </a>
          </div>
        </div>
      </div>

      <!-- Producto 6 -->
      <div class="product-card animate-on-scroll">
        <div class="product-img">
          <span class="product-emoji">🎽</span>
        </div>
        <div class="product-info">
          <h3>Mochila Escolar Tejida</h3>
          <div class="colors">
            <span class="color-dot" style="background:#3d5a43"></span>
            <span class="color-dot" style="background:#2c5f8a"></span>
            <span class="color-dot" style="background:#c4622d"></span>
          </div>
          <p class="desc">Amplia y resistente, con bolsillos laterales. Para llevar todo lo que necesitas cada día.</p>
          <div class="product-footer">
            <div class="price">$135.000</div>
            <a href="https://wa.me/573001234567?text=Hola!%20Me%20interesa%20la%20Mochila%20Escolar%20Tejida%20%F0%9F%8E%BD" target="_blank" class="btn-order">
              <svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.852L.057 23.93l6.225-1.635A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.886a9.896 9.896 0 01-5.031-1.378l-.361-.214-3.741.981 1-3.643-.235-.374A9.866 9.866 0 012.114 12C2.114 6.54 6.54 2.114 12 2.114c5.46 0 9.886 4.426 9.886 9.886 0 5.46-4.426 9.886-9.886 9.886z"/></svg>
              Pedir
            </a>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- FEATURES -->
  <section id="nosotros">
    <div class="section-header animate-on-scroll">
      <span class="section-label">— Por qué elegirnos —</span>
      <h2>Artesanía con corazón</h2>
      <p>Cada mochila está creada con dedicación y amor por nuestra comunidad de tejedoras.</p>
    </div>

    <div class="features-grid">
      <div class="feature-item animate-on-scroll">
        <span class="feature-icon">🤲</span>
        <h3>100% Hecho a mano</h3>
        <p>Cada pieza es única, tejida punto por punto con dedicación y técnicas ancestrales.</p>
      </div>
      <div class="feature-item animate-on-scroll">
        <span class="feature-icon">🌿</span>
        <h3>Materiales naturales</h3>
        <p>Usamos hilos de algodón y lana de alta calidad, amigables con el planeta.</p>
      </div>
      <div class="feature-item animate-on-scroll">
        <span class="feature-icon">🎨</span>
        <h3>Personalizamos para ti</h3>
        <p>Dinos tus colores favoritos y creamos tu mochila soñada desde cero.</p>
      </div>
    </div>
  </section>

  <!-- PROCESS -->
  <section class="process-section">
    <div class="section-header animate-on-scroll">
      <span class="section-label">— Cómo funciona —</span>
      <h2>Tu mochila en 4 pasos</h2>
      <p>Pedir tu mochila tejida es muy fácil. Solo escríbenos y hacemos el resto.</p>
    </div>

    <div class="process-steps">
      <div class="step animate-on-scroll">
        <div class="step-num">1</div>
        <h4>Escríbenos</h4>
        <p>Contáctanos por WhatsApp y cuéntanos qué necesitas.</p>
      </div>
      <div class="step animate-on-scroll">
        <div class="step-num">2</div>
        <h4>Diseñamos</h4>
        <p>Elegimos colores, talla y estilo juntos contigo.</p>
      </div>
      <div class="step animate-on-scroll">
        <div class="step-num">3</div>
        <h4>Tejemos</h4>
        <p>Nuestras artesanas tejen tu mochila con amor y precisión.</p>
      </div>
      <div class="step animate-on-scroll">
        <div class="step-num">4</div>
        <h4>Te la enviamos</h4>
        <p>Hacemos envíos a todo Colombia con seguimiento.</p>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contacto">
    <div class="cta-box animate-on-scroll">
      <span class="big-emoji">💬</span>
      <h2>¿Lista para tu mochila perfecta?</h2>
      <p>Escríbenos por WhatsApp. Te respondemos rápido, te ayudamos a elegir y te enviamos tu pedido a casa.</p>
      <a href="https://wa.me/573008617943?text=Hola!%20Vi%20su%20catálogo%20y%20me%20gustaría%20pedir%20una%20mochila%20tejida%20%F0%9F%8E%92" target="_blank" class="btn-whatsapp">
        <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.852L.057 23.93l6.225-1.635A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.886a9.896 9.896 0 01-5.031-1.378l-.361-.214-3.741.981 1-3.643-.235-.374A9.866 9.866 0 012.114 12C2.114 6.54 6.54 2.114 12 2.114c5.46 0 9.886 4.426 9.886 9.886 0 5.46-4.426 9.886-9.886 9.886z"/></svg>
        Escribir al WhatsApp
      </a>
      <div class="contact-options">
        <span class="contact-option">📦 Envíos a todo Colombia</span>
        <span class="contact-option">⏱ Respuesta en menos de 1 hora</span>
        <span class="contact-option">✨ Pago contraentrega</span>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <span class="footer-logo">Tejidos del Alma</span>
    <span>© 2025 — Hecho con amor 🧶</span>
    <span>Barranquilla, Colombia</span>
  </footer>

  <!-- Floating WhatsApp Button -->
  <a href="https://wa.me/573008617943?text=Hola!%20Vi%20su%20catálogo%20de%20mochilas%20tejidas%20y%20me%20gustaría%20más%20información%20%F0%9F%8E%92"
     target="_blank"
     style="
       position:fixed; bottom:28px; right:28px; z-index:500;
       width:60px; height:60px; border-radius:50%;
       background:#25D366; display:flex; align-items:center; justify-content:center;
       box-shadow:0 4px 20px rgba(37,211,102,0.5);
       transition:transform 0.2s, box-shadow 0.2s;
       text-decoration:none;
     "
     onmouseover="this.style.transform='scale(1.1)';this.style.boxShadow='0 8px 28px rgba(37,211,102,0.6)'"
     onmouseout="this.style.transform='scale(1)';this.style.boxShadow='0 4px 20px rgba(37,211,102,0.5)'"
  >
    <svg width="30" height="30" viewBox="0 0 24 24" fill="white">
      <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/>
      <path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.852L.057 23.93l6.225-1.635A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.886a9.896 9.896 0 01-5.031-1.378l-.361-.214-3.741.981 1-3.643-.235-.374A9.866 9.866 0 012.114 12C2.114 6.54 6.54 2.114 12 2.114c5.46 0 9.886 4.426 9.886 9.886 0 5.46-4.426 9.886-9.886 9.886z"/>
    </svg>
  </a>

  <script>
    // Scroll animations
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry, i) => {
        if (entry.isIntersecting) {
          setTimeout(() => entry.target.classList.add('visible'), i * 80);
        }
      });
    }, { threshold: 0.12 });

    document.querySelectorAll('.animate-on-scroll').forEach(el => observer.observe(el));
  </script>
</body>
</html>
