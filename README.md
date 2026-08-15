<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Experiencia Inmersiva | Landing Page</title>
  
  <!-- Tipografía Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800;900&display=swap" rel="stylesheet">

  <style>
    /* -------------------------------------------------------------------------- */
    /* DESIGN TOKENS & RESET                                                      */
    /* -------------------------------------------------------------------------- */
    :root {
      /* Colores intensos de alto contraste */
      --bg-main: #060913;
      --bg-card: #0F172A;
      --accent-blaze: #FF4800; /* Naranja neón/fuego */
      --accent-glow: #FF7300;
      --accent-electric: #FFE600; /* Amarillo eléctrico */
      --cyan-vibrant: #00F0FF;
      --text-main: #FFFFFF;
      --text-muted: #94A3B8;
      
      --font-primary: 'Plus Jakarta Sans', -apple-system, sans-serif;
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      font-family: var(--font-primary);
      background-color: var(--bg-main);
      color: var(--text-main);
      overflow-x: hidden;
    }

    body {
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    /* -------------------------------------------------------------------------- */
    /* UI ELEMENTS & BUTTONS                                                      */
    /* -------------------------------------------------------------------------- */
    .btn-primary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 18px 38px;
      font-weight: 800;
      font-size: 1.1rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #000;
      background: linear-gradient(135deg, var(--accent-electric) 0%, var(--accent-blaze) 100%);
      border: none;
      border-radius: 60px;
      cursor: pointer;
      text-decoration: none;
      box-shadow: 0 10px 30px rgba(255, 72, 0, 0.4);
      transition: transform 0.3s var(--ease-out), box-shadow 0.3s var(--ease-out);
    }

    .btn-primary:hover {
      transform: translateY(-3px) scale(1.02);
      box-shadow: 0 15px 40px rgba(255, 72, 0, 0.6);
    }

    .badge {
      display: inline-block;
      padding: 6px 16px;
      background: rgba(255, 72, 0, 0.15);
      border: 1px solid var(--accent-blaze);
      color: var(--accent-electric);
      font-weight: 800;
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 2px;
      border-radius: 100px;
      margin-bottom: 24px;
    }

    /* -------------------------------------------------------------------------- */
    /* NAVBAR                                                                     */
    /* -------------------------------------------------------------------------- */
    .navbar {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      z-index: 100;
      padding: 20px 40px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      backdrop-filter: blur(12px);
      background: rgba(6, 9, 19, 0.7);
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    .brand-logo {
      font-size: 1.6rem;
      font-weight: 900;
      letter-spacing: -1px;
      color: var(--text-main);
      text-decoration: none;
    }

    .brand-logo span {
      color: var(--accent-blaze);
    }

    /* -------------------------------------------------------------------------- */
    /* HERO SECTION (PARALLAX + RELEASES)                                         */
    /* -------------------------------------------------------------------------- */
    .hero {
      position: relative;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 120px 20px 80px;
      overflow: hidden;
    }

    .hero-bg {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 120%;
      object-fit: cover;
      opacity: 0.45;
      filter: brightness(0.8) contrast(1.2);
      transform: translateY(0);
      will-change: transform;
      z-index: 1;
    }

    .hero-overlay {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at center, rgba(6, 9, 19, 0.2) 0%, var(--bg-main) 90%);
      z-index: 2;
    }

    .hero-content {
      position: relative;
      z-index: 3;
      max-width: 900px;
      text-align: center;
    }

    .hero-title {
      font-size: clamp(3rem, 7vw, 5.5rem);
      font-weight: 900;
      line-height: 1.05;
      letter-spacing: -2px;
      margin-bottom: 24px;
      text-transform: uppercase;
    }

    .hero-title .highlight {
      background: linear-gradient(90deg, var(--accent-electric), var(--accent-blaze));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-description {
      font-size: clamp(1.1rem, 2vw, 1.4rem);
      color: var(--text-muted);
      max-width: 680px;
      margin: 0 auto 40px;
      font-weight: 400;
    }

    /* -------------------------------------------------------------------------- */
    /* FEATURE GALLERY (REAL PHOTOS CARDS)                                       */
    /* -------------------------------------------------------------------------- */
    .features-section {
      padding: 100px 20px;
      max-width: 1300px;
      margin: 0 auto;
    }

    .section-header {
      text-align: center;
      margin-bottom: 70px;
    }

    .section-title {
      font-size: clamp(2rem, 4vw, 3.2rem);
      font-weight: 900;
      letter-spacing: -1px;
    }

    .grid-container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 30px;
    }

    .card {
      position: relative;
      background: var(--bg-card);
      border-radius: 24px;
      overflow: hidden;
      border: 1px solid rgba(255, 255, 255, 0.08);
      transition: transform 0.4s var(--ease-out), border-color 0.4s var(--ease-out);
    }

    .card:hover {
      transform: translateY(-10px);
      border-color: var(--accent-blaze);
    }

    .card-image-wrapper {
      position: relative;
      width: 100%;
      height: 260px;
      overflow: hidden;
    }

    .card-image {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.6s var(--ease-out);
    }

    .card:hover .card-image {
      transform: scale(1.08);
    }

    .card-content {
      padding: 30px;
    }

    .card-tag {
      color: var(--cyan-vibrant);
      font-weight: 800;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      margin-bottom: 10px;
      display: block;
    }

    .card-title {
      font-size: 1.5rem;
      font-weight: 800;
      margin-bottom: 12px;
    }

    .card-text {
      color: var(--text-muted);
      font-size: 0.98rem;
      line-height: 1.6;
    }

    /* -------------------------------------------------------------------------- */
    /* STATS / IMPACT BANNER                                                     */
    /* -------------------------------------------------------------------------- */
    .stats-banner {
      margin: 80px 0;
      background: linear-gradient(135deg, #FF4800 0%, #7A00FF 100%);
      padding: 80px 20px;
      text-align: center;
    }

    .stats-grid {
      max-width: 1100px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 40px;
    }

    .stat-number {
      font-size: 3.8rem;
      font-weight: 900;
      color: #FFF;
      line-height: 1;
    }

    .stat-label {
      font-size: 1rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--accent-electric);
      margin-top: 10px;
    }

    /* -------------------------------------------------------------------------- */
    /* FOOTER                                                                     */
    /* -------------------------------------------------------------------------- */
    footer {
      padding: 50px 20px;
      text-align: center;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      color: var(--text-muted);
      font-size: 0.9rem;
    }

    /* Responsive adjustment */
    @media (max-width: 768px) {
      .navbar { padding: 15px 20px; }
      .hero { padding-top: 140px; }
    }
  </style>
</head>
<body>

  <!-- Navegación -->
  <nav class="navbar">
    <a href="#" class="brand-logo">POWER<span>ZONE</span></a>
    <a href="#cta" class="btn-primary" style="padding: 10px 24px; font-size: 0.85rem;">ACCESO</a>
  </nav>

  <!-- Hero Section con Parallax e Imagen Real -->
  <section class="hero">
    <!-- Foto real de fondo (Unsplash CDN alta velocidad) -->
    <img 
      src="https://images.unsplash.com/photo-1517838277536-f5f99be501cd?q=80&w=1920&auto=format&fit=crop" 
      alt="Atmósfera de alta intensidad" 
      class="hero-bg" 
      id="heroBg"
    >
    <div class="hero-overlay"></div>

    <div class="hero-content">
      <span class="badge">Rendimiento Extremo</span>
      <h1 class="hero-title">
        Diseñado para romper <br><span class="highlight">tus límites reales</span>
      </h1>
      <p class="hero-description">
        Una experiencia visual y funcional sin filtros. Colores intensos, velocidad pura y la potencia visual que tu marca necesita hoy.
      </p>
      <a href="#cta" class="btn-primary">EMPEZAR AHORA</a>
    </div>
  </section>

  <!-- Sección de Características con Imágenes Reales -->
  <section class="features-section">
    <div class="section-header">
      <h2 class="section-title">TECNOLOGÍA EN ACCIÓN</h2>
    </div>

    <div class="grid-container">
      
      <!-- Card 1 -->
      <div class="card">
        <div class="card-image-wrapper">
          <img 
            src="https://images.unsplash.com/photo-1550745165-9bc0b252726f?q=80&w=800&auto=format&fit=crop" 
            alt="Setup Cyberpunk Real" 
            class="card-image"
          >
        </div>
        <div class="card-content">
          <span class="card-tag">01 / POTENCIA</span>
          <h3 class="card-title">Motor Gráfico Directo</h3>
          <p class="card-text">Optimizaciones que cargan al instante. Sin renders aburridos ni degradados pasados de moda.</p>
        </div>
      </div>

      <!-- Card 2 -->
      <div class="card">
        <div class="card-image-wrapper">
          <img 
            src="https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?q=80&w=800&auto=format&fit=crop" 
            alt="Código y Matrices" 
            class="card-image"
          >
        </div>
        <div class="card-content">
          <span class="card-tag">02 / VELOCIDAD</span>
          <h3 class="card-title">Infraestructura Real</h3>
          <p class="card-text">Construido con tecnología de respuesta inmediata para garantizar la máxima conversión visual.</p>
        </div>
      </div>

      <!-- Card 3 -->
      <div class="card">
        <div class="card-image-wrapper">
          <img 
            src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?q=80&w=800&auto=format&fit=crop" 
            alt="Entrenamiento e Intensidad" 
            class="card-image"
          >
        </div>
        <div class="card-content">
          <span class="card-tag">03 / IMPACTO</span>
          <h3 class="card-title">Enfoque de Alta Fijación</h3>
          <p class="card-text">Diseño visual pensado para capturar la atención del usuario desde el primer milisegundo.</p>
        </div>
      </div>

    </div>
  </section>

  <!-- Banner de Estadísticas Intensas -->
  <section class="stats-banner" id="cta">
    <div class="stats-grid">
      <div>
        <div class="stat-number">99.9%</div>
        <div class="stat-label">Rendimiento Real</div>
      </div>
      <div>
        <div class="stat-number">0.2s</div>
        <div class="stat-label">Tiempo de Respuesta</div>
      </div>
      <div>
        <div class="stat-number">100%</div>
        <div class="stat-label">Impacto Visual</div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2026 POWERZONE. Todos los derechos reservados. Fotografías reales de Unsplash.</p>
  </footer>

  <!-- Script de Parallax suave -->
  <script>
    const heroBg = document.getElementById('heroBg');

    window.addEventListener('scroll', () => {
      const scrollPosition = window.pageYOffset;
      // Aplica traslación vertical suave al hacer scroll
      if (scrollPosition < window.innerHeight) {
        heroBg.style.transform = `translateY(${scrollPosition * 0.4}px)`;
      }
    });
  </script>
</body>
</html>
