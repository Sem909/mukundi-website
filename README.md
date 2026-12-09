<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mukundi Construction &amp; Projects | Multi-Disciplinary Solutions</title>
  <style>
    :root {
      --navy: #14212b;
      --navy-soft: #1d303e;
      --teal: #11999e;
      --teal-dark: #0d7d82;
      --amber: #e67e22;
      --amber-hover: #cf6d17;
      --whatsapp: #25d366;
      --whatsapp-hover: #1ebe5d;
      --bg-light: #f5f7f9;
      --white: #ffffff;
      --text-main: #1f2933;
      --text-muted: #52606d;
      --border-soft: #e2e8f0;
      --shadow-sm: 0 4px 14px rgba(20, 33, 43, 0.06);
      --shadow-md: 0 12px 28px rgba(20, 33, 43, 0.12);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, Roboto, Helvetica, Arial, sans-serif;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--bg-light);
      color: var(--text-main);
      line-height: 1.65;
    }

    /* Top Utility Bar */
    .topbar {
      background-color: #0d161d;
      color: #cbd5e1;
      font-size: 0.84rem;
      padding: 0.55rem 6%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .topbar a {
      color: #e2e8f0;
      text-decoration: none;
      font-weight: 500;
    }

    .topbar a:hover {
      color: #5eead4;
    }

    /* Header & Navigation */
    header {
      background-color: rgba(20, 33, 43, 0.97);
      backdrop-filter: blur(8px);
      padding: 0.85rem 6%;
      position: sticky;
      top: 0;
      z-index: 1000;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 4px 18px rgba(0, 0, 0, 0.18);
      border-bottom: 2px solid var(--teal);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.85rem;
      text-decoration: none;
    }

    .brand-logo-wrap {
      background-color: var(--white);
      padding: 0.3rem 0.55rem;
      border-radius: 7px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
    }

    .brand-logo-wrap img {
      height: 44px;
      width: auto;
      display: block;
      object-fit: contain;
    }

    .brand-title {
      color: var(--white);
      font-size: 1.05rem;
      font-weight: 700;
      letter-spacing: 0.4px;
      line-height: 1.2;
    }

    .brand-title span {
      display: block;
      font-size: 0.72rem;
      font-weight: 600;
      color: #6ee7ec;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    nav ul {
      list-style: none;
      display: flex;
      align-items: center;
      gap: 1.4rem;
      flex-wrap: wrap;
    }

    nav a {
      color: #f1f5f9;
      text-decoration: none;
      font-weight: 500;
      font-size: 0.94rem;
      transition: color 0.25s ease;
    }

    nav a:hover {
      color: #5eead4;
    }

    .nav-cta {
      background-color: var(--teal);
      color: var(--white) !important;
      padding: 0.55rem 1.1rem;
      border-radius: 6px;
      font-weight: 600 !important;
    }

    .nav-cta:hover {
      background-color: var(--teal-dark);
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(125deg, rgba(20, 33, 43, 0.88), rgba(17, 153, 158, 0.55)),
                  url('https://images.unsplash.com/photo-1541888946425-d81bb19240f5?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
      color: var(--white);
      padding: 6.5rem 6%;
      min-height: 80vh;
      display: flex;
      align-items: center;
    }

    .hero-inner {
      max-width: 780px;
    }

    .hero-badge {
      display: inline-block;
      background-color: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.3);
      color: #ccfbf1;
      padding: 0.35rem 0.9rem;
      border-radius: 50px;
      font-size: 0.82rem;
      font-weight: 600;
      letter-spacing: 0.6px;
      text-transform: uppercase;
      margin-bottom: 1.2rem;
    }

    .hero h1 {
      font-size: 3rem;
      line-height: 1.15;
      margin-bottom: 1.15rem;
      font-weight: 800;
    }

    .hero h1 span {
      color: #5eead4;
    }

    .hero p {
      font-size: 1.12rem;
      color: #e2e8f0;
      margin-bottom: 2rem;
      max-width: 660px;
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.45rem;
      padding: 0.85rem 1.7rem;
      border-radius: 6px;
      font-weight: 600;
      font-size: 0.98rem;
      text-decoration: none;
      border: none;
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .btn-primary {
      background-color: var(--teal);
      color: var(--white);
    }

    .btn-primary:hover {
      background-color: var(--teal-dark);
      transform: translateY(-2px);
    }

    .btn-amber {
      background-color: var(--amber);
      color: var(--white);
    }

    .btn-amber:hover {
      background-color: var(--amber-hover);
      transform: translateY(-2px);
    }

    .btn-whatsapp {
      background-color: var(--whatsapp);
      color: var(--white);
    }

    .btn-whatsapp:hover {
      background-color: var(--whatsapp-hover);
      transform: translateY(-2px);
    }

    /* Sections */
    section {
      padding: 5rem 6%;
    }

    .section-header {
      text-align: center;
      max-width: 720px;
      margin: 0 auto 3.2rem auto;
    }

    .section-kicker {
      color: var(--teal-dark);
      font-weight: 700;
      font-size: 0.82rem;
      text-transform: uppercase;
      letter-spacing: 1.2px;
      margin-bottom: 0.4rem;
    }

    .section-title {
      font-size: 2.2rem;
      color: var(--navy);
      margin-bottom: 0.65rem;
      font-weight: 800;
    }

    .section-subtitle {
      color: var(--text-muted);
      font-size: 1rem;
    }

    /* About Section */
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1.15fr;
      gap: 3rem;
      align-items: start;
      max-width: 1160px;
      margin: 0 auto;
    }

    .about-showcase {
      background: var(--white);
      padding: 1.25rem;
      border-radius: 12px;
      box-shadow: var(--shadow-md);
      border: 1px solid var(--border-soft);
    }

    .about-showcase > img {
      width: 100%;
      height: 300px;
      object-fit: cover;
      border-radius: 8px;
      margin-bottom: 1rem;
    }

    .logo-feature-card {
      display: flex;
      align-items: center;
      gap: 1rem;
      background: var(--bg-light);
      padding: 0.85rem 1rem;
      border-radius: 8px;
      border-left: 4px solid var(--teal);
    }

    .logo-feature-card img {
      width: 82px;
      height: auto;
      border-radius: 4px;
      background: var(--white);
      padding: 0.25rem;
    }

    .logo-feature-card p {
      font-size: 0.88rem;
      color: var(--text-muted);
      margin: 0;
    }

    .logo-feature-card strong {
      color: var(--navy);
      display: block;
      font-size: 0.95rem;
    }

    .about-content h3 {
      font-size: 1.65rem;
      color: var(--navy);
      margin-bottom: 0.9rem;
    }

    .about-content p {
      color: var(--text-muted);
      margin-bottom: 1rem;
    }

    .checklist {
      list-style: none;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0.7rem;
      margin: 1.3rem 0 1.6rem 0;
    }

    .checklist li {
      background: var(--white);
      padding: 0.65rem 0.85rem;
      border-radius: 6px;
      border: 1px solid var(--border-soft);
      font-weight: 600;
      font-size: 0.9rem;
      color: var(--navy);
    }

    .checklist li::before {
      content: "✓ ";
      color: var(--teal);
      font-weight: 800;
    }

    .compliance-box {
      background: var(--white);
      border: 1px solid var(--border-soft);
      border-top: 3px solid var(--amber);
      border-radius: 8px;
      padding: 1.15rem 1.3rem;
      font-size: 0.92rem;
      box-shadow: var(--shadow-sm);
    }

    .compliance-box strong {
      color: var(--navy);
      display: block;
      margin-bottom: 0.45rem;
      font-size: 1rem;
    }

    .compliance-list {
      list-style: none;
      color: var(--text-main);
    }

    .compliance-list li {
      margin-bottom: 0.3rem;
    }

    /* Services Section */
    .services-bg {
      background-color: #ebf0f5;
    }

    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.75rem;
      max-width: 1220px;
      margin: 0 auto;
    }

    .service-card {
      background: var(--white);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: var(--shadow-sm);
      border: 1px solid var(--border-soft);
      display: flex;
      flex-direction: column;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .service-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-md);
    }

    .service-card img {
      width: 100%;
      height: 195px;
      object-fit: cover;
    }

    .service-body {
      padding: 1.4rem;
      flex-grow: 1;
    }

    .service-tag {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      color: var(--teal-dark);
      background-color: #e6f7f7;
      padding: 0.2rem 0.6rem;
      border-radius: 4px;
      margin-bottom: 0.65rem;
    }

    .service-body h3 {
      color: var(--navy);
      font-size: 1.22rem;
      margin-bottom: 0.55rem;
    }

    .service-body p {
      color: var(--text-muted);
      font-size: 0.94rem;
    }

    /* Gallery Section */
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.4rem;
      max-width: 1220px;
      margin: 0 auto;
    }

    .gallery-item {
      background: var(--white);
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid var(--border-soft);
      box-shadow: var(--shadow-sm);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .gallery-item:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-md);
    }

    .gallery-item img {
      width: 100%;
      height: 210px;
      object-fit: cover;
      display: block;
    }

    .gallery-item img.logo-gallery-img {
      object-fit: contain;
      background-color: var(--white);
      padding: 1rem;
    }

    .gallery-caption {
      padding: 0.95rem 1.1rem;
      border-top: 1px solid var(--border-soft);
    }

    .gallery-caption strong {
      display: block;
      color: var(--navy);
      font-size: 0.98rem;
      margin-bottom: 0.2rem;
    }

    .gallery-caption span {
      color: var(--text-muted);
      font-size: 0.86rem;
    }

    /* Contact Section */
    .contact-card {
      max-width: 1080px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: minmax(290px, 1fr) minmax(320px, 1.3fr);
      background: var(--white);
      border-radius: 14px;
      overflow: hidden;
      box-shadow: var(--shadow-md);
      border: 1px solid var(--border-soft);
    }

    .contact-aside {
      background: linear-gradient(160deg, var(--navy) 0%, var(--navy-soft) 100%);
      color: var(--white);
      padding: 2.5rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 1.5rem;
    }

    .contact-aside h3 {
      font-size: 1.55rem;
      margin-bottom: 0.75rem;
      color: #5eead4;
    }

    .contact-aside p {
      color: #dbe4ee;
      margin-bottom: 0.95rem;
      font-size: 0.93rem;
    }

    .contact-aside a {
      color: var(--white);
      text-decoration: none;
      font-weight: 600;
    }

    .contact-aside a:hover {
      color: #5eead4;
    }

    .info-list {
      list-style: none;
      color: #dbe4ee;
      font-size: 0.9rem;
      margin-top: 0.3rem;
    }

    .info-list li {
      margin-bottom: 0.42rem;
    }

    .contact-form {
      padding: 2.5rem;
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .form-group {
      margin-bottom: 1.2rem;
      width: 100%;
    }

    .form-group label {
      display: block;
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--navy);
      margin-bottom: 0.4rem;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      display: block;
      width: 100%;
      max-width: 100%;
      padding: 0.8rem 0.95rem;
      border: 1px solid #cbd5e1;
      border-radius: 7px;
      font-size: 0.96rem;
      color: var(--text-main);
      background-color: var(--white);
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .form-group input:focus,
    .form-group select:focus,
    .form-group textarea:focus {
      outline: none;
      border-color: var(--teal);
      box-shadow: 0 0 0 3px rgba(17, 153, 158, 0.16);
    }

    #message.scope-box {
      width: 100%;
      min-width: 100%;
      max-width: 100%;
      min-height: 145px;
      height: 145px;
      resize: vertical;
      line-height: 1.5;
    }

    .form-status {
      margin-top: 0.9rem;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--teal-dark);
      min-height: 1.3rem;
    }

    /* Floating WhatsApp Button */
    .whatsapp-float {
      position: fixed;
      bottom: 22px;
      right: 22px;
      background-color: var(--whatsapp);
      color: var(--white);
      padding: 0.82rem 1.25rem;
      border-radius: 50px;
      font-weight: 700;
      font-size: 0.92rem;
      text-decoration: none;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.22);
      z-index: 1100;
      transition: transform 0.2s ease, background-color 0.2s ease;
    }

    .whatsapp-float:hover {
      background-color: var(--whatsapp-hover);
      transform: translateY(-3px);
    }

    /* Footer */
    footer {
      background-color: var(--navy);
      color: #cbd5e1;
      padding: 2rem 6%;
      text-align: center;
      font-size: 0.88rem;
    }

    footer strong {
      color: var(--white);
    }

    footer p {
      margin-bottom: 0.35rem;
    }

    /* Responsive Breakpoints */
    @media (max-width: 900px) {
      .about-grid,
      .contact-card {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 720px) {
      header {
        flex-direction: column;
        gap: 0.85rem;
      }

      nav ul {
        justify-content: center;
        gap: 0.9rem;
      }

      .hero h1 {
        font-size: 2.15rem;
      }

      .checklist {
        grid-template-columns: 1fr;
      }

      .contact-aside,
      .contact-form {
        padding: 1.5rem;
      }
    }
  </style>
</head>
<body>

  <!-- Top Contact Bar -->
  <div class="topbar">
    <div>WhatsApp &amp; Calls: <a href="https://wa.me/27711871383" target="_blank" rel="noopener">071 187 1383</a></div>
    <div>
      Email: <a href="mailto:mukundicons@outlook.com">mukundicons@outlook.com</a> &bull;
      <a href="mailto:semenyaconqueror@gmail.com">semenyaconqueror@gmail.com</a>
    </div>
  </div>

  <!-- Navigation Header -->
  <header>
    <a href="#home" class="brand">
      <div class="brand-logo-wrap">
        <img src="MUKUNDI LOGO.jpg" alt="Mukundi Construction &amp; Projects Logo" />
      </div>
      <div class="brand-title">
        MUKUNDI
        <span>Construction &amp; Projects</span>
      </div>
    </a>
    <nav>
      <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#gallery">Gallery</a></li>
        <li><a href="#contact">Contact</a></li>
        <li><a href="#contact" class="nav-cta">Get a Quote</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section id="home" class="hero">
    <div class="hero-inner">
      <span class="hero-badge">B-BBEE Level 1 Contributor &bull; CIDB 1GB</span>
      <h1>Building Structures, Tech &amp; <span>Dependable Supply</span></h1>
      <p>Mukundi Construction and Projects delivers quality construction, computer programming &amp; IT consultancy, corporate catering, and office equipment supply &amp; delivery.</p>
      <div class="btn-group">
        <a href="#contact" class="btn btn-amber">Request a Quote</a>
        <a href="#gallery" class="btn btn-primary">View Photo Gallery</a>
        <a href="https://wa.me/27711871383" target="_blank" rel="noopener" class="btn btn-whatsapp">WhatsApp: 071 187 1383</a>
      </div>
    </div>
  </section>

  <!-- About Section -->
  <section id="about">
    <div class="section-header">
      <div class="section-kicker">Who We Are</div>
      <h2 class="section-title">About Mukundi Construction &amp; Projects</h2>
      <p class="section-subtitle">Driven by integrity, technical capability, and timely execution for commercial, institutional, and private clients.</p>
    </div>

    <div class="about-grid">
      <div class="about-showcase">
        <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=900&q=80" alt="Construction site planning and project management" />
        <div class="logo-feature-card">
          <img src="MUKUNDI LOGO.jpg" alt="Mukundi brand mark" />
          <div>
            <strong>Mukundi Construction &amp; Projects</strong>
            <p>Delivering quality workmanship, IT &amp; programming consultancy, catering, and supply logistics.</p>
          </div>
        </div>
      </div>

      <div class="about-content">
        <h3>One Trusted Partner Across Key Industries</h3>
        <p>At <strong>Mukundi Construction and Projects</strong>, we combine practical field execution with modern business and technology support. Whether you need building and civil works, computer programming and IT consultancy, event catering, or office equipment supplied and delivered, our team is ready to assist.</p>
        <p>We focus on clear communication, dependable turnaround times, and practical solutions tailored to each client's budget and specifications.</p>

        <ul class="checklist">
          <li>Quality Workmanship</li>
          <li>Programming &amp; IT Advisory</li>
          <li>On-Time Delivery</li>
          <li>Responsive Client Support</li>
        </ul>

        <div class="compliance-box">
          <strong>Company Registration &amp; Compliance</strong>
          <ul class="compliance-list">
            <li><strong>Company Reg No.:</strong> 2022/877727/07</li>
            <li><strong>CSD Supplier No.:</strong> MAAA1571118</li>
            <li><strong>B-BBEE Status:</strong> B-BBEE Level 1 Contributor</li>
            <li><strong>CIDB Grading:</strong> CIDB 1GB</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- Services Section -->
  <section id="services" class="services-bg">
    <div class="section-header">
      <div class="section-kicker">What We Do</div>
      <h2 class="section-title">Our Core Services</h2>
      <p class="section-subtitle">Comprehensive capabilities designed to support projects, offices, events, and digital operations.</p>
    </div>

    <div class="services-grid">
      <!-- Construction -->
      <article class="service-card">
        <img src="https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&w=800&q=80" alt="Construction and building works" />
        <div class="service-body">
          <span class="service-tag">Division 01</span>
          <h3>Construction &amp; Projects</h3>
          <p>Building construction, renovations, maintenance, paving, plumbing, and general project execution built for durability and safety.</p>
        </div>
      </article>

      <!-- Computer Programming, IT & Consultancy -->
      <article class="service-card">
        <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80" alt="Computer programming and IT consultancy" />
        <div class="service-body">
          <span class="service-tag">Division 02</span>
          <h3>IT, Computer Programming &amp; Consultancy</h3>
          <p>Computer programming, software and systems support, IT consultancy and related activities, networking, and technical advisory services.</p>
        </div>
      </article>

      <!-- Catering -->
      <article class="service-card">
        <img src="https://images.unsplash.com/photo-1555244162-803834f70033?auto=format&fit=crop&w=800&q=80" alt="Catering and hospitality spread" />
        <div class="service-body">
          <span class="service-tag">Division 03</span>
          <h3>Catering Services</h3>
          <p>Hygienic, well-prepared catering for corporate functions, workshops, meetings, celebrations, and special events.</p>
        </div>
      </article>

      <!-- Supply & Delivery -->
      <article class="service-card">
        <img src="https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=800&q=80" alt="Office equipment and supply delivery" />
        <div class="service-body">
          <span class="service-tag">Division 04</span>
          <h3>Supply &amp; Delivery of Office Equipment</h3>
          <p>Reliable sourcing and delivery of office equipment, stationery, furniture, IT accessories, and general business supplies.</p>
        </div>
      </article>
    </div>
  </section>

  <!-- Photo Gallery Section -->
  <section id="gallery">
    <div class="section-header">
      <div class="section-kicker">Visual Showcase</div>
      <h2 class="section-title">Photo Gallery</h2>
      <p class="section-subtitle">Highlights across our brand identity, construction works, programming &amp; IT consultancy, catering, and office equipment supply.</p>
    </div>

    <div class="gallery-grid">
      <figure class="gallery-item">
        <img src="MUKUNDI LOGO.jpg" alt="Mukundi Construction and Projects official logo" class="logo-gallery-img" />
        <figcaption class="gallery-caption">
          <strong>Mukundi Construction &amp; Projects</strong>
          <span>Official Company Identity</span>
        </figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="watermarked_img_5816333021031038789.jpg" alt="Mukundi Construction and Projects service overview" />
        <figcaption class="gallery-caption">
          <strong>Multi-Disciplinary Operations</strong>
          <span>Construction, Programming, Catering &amp; Supply</span>
        </figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?auto=format&fit=crop&w=900&q=80" alt="Construction and structural works" />
        <figcaption class="gallery-caption">
          <strong>Construction &amp; Civil Works</strong>
          <span>Building &amp; Infrastructure Execution</span>
        </figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=900&q=80" alt="Computer programming and IT consultancy" />
        <figcaption class="gallery-caption">
          <strong>IT, Programming &amp; Consultancy</strong>
          <span>Software, Systems &amp; Technical Advisory</span>
        </figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1555244162-803834f70033?auto=format&fit=crop&w=900&q=80" alt="Corporate and event catering" />
        <figcaption class="gallery-caption">
          <strong>Corporate &amp; Event Catering</strong>
          <span>Functions, Meetings &amp; Events</span>
        </figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=900&q=80" alt="Office equipment and supply delivery" />
        <figcaption class="gallery-caption">
          <strong>Supply &amp; Delivery</strong>
          <span>Office Equipment &amp; Business Supplies</span>
        </figcaption>
      </figure>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="services-bg">
    <div class="section-header">
      <div class="section-kicker">Get In Touch</div>
      <h2 class="section-title">Contact Us</h2>
      <p class="section-subtitle">Reach out via WhatsApp, email, or the inquiry form below for quotes and project consultations.</p>
    </div>

    <div class="contact-card">
      <div class="contact-aside">
        <div>
          <h3>Mukundi Construction &amp; Projects</h3>
          <p>We welcome inquiries for construction projects, computer programming &amp; consultancy, catering, and office equipment supply.</p>
          <p><strong>WhatsApp / Phone:</strong><br /><a href="https://wa.me/27711871383" target="_blank" rel="noopener">071 187 1383</a></p>
          <p><strong>Email Addresses:</strong><br />
            <a href="mailto:mukundicons@outlook.com">mukundicons@outlook.com</a><br />
            <a href="mailto:semenyaconqueror@gmail.com">semenyaconqueror@gmail.com</a>
          </p>
          <p><strong>Physical Addresses:</strong></p>
          <ul class="info-list">
            <li>61 Harmonie Close, Rose Acres Estate, Montana, 0182, Pretoria</li>
            <li>246 Haramantsha Sinthumule, Louis Trichardt, 0920</li>
            <li>749 Gogobole, Tshilwavhusiku, 0938</li>
          </ul>
          <p style="margin-top: 0.9rem;"><strong>Working Hours:</strong></p>
          <ul class="info-list">
            <li>Mon – Fri: 07:30 – 17:00</li>
            <li>Saturday: 08:00 – 15:00</li>
            <li>Sunday: 09:00 – 13:00</li>
          </ul>
        </div>

        <a href="https://wa.me/27711871383" target="_blank" rel="noopener" class="btn btn-whatsapp">Chat on WhatsApp Now</a>
      </div>

      <form class="contact-form" id="inquiryForm" action="#" method="post">
        <div class="form-group">
          <label for="name">Full Name or Company</label>
          <input type="text" id="name" name="name" placeholder="Enter your name or organization" required />
        </div>

        <div class="form-group">
          <label for="email">Email Address</label>
          <input type="email" id="email" name="email" placeholder="you@example.com" required />
        </div>

        <div class="form-group">
          <label for="service">Required Service</label>
          <select id="service" name="service">
            <option value="construction">Construction &amp; Projects</option>
            <option value="it-programming-consultancy">Computer Programming, IT &amp; Consultancy</option>
            <option value="catering">Catering Services</option>
            <option value="office-supply">Supply &amp; Delivery of Office Equipment</option>
            <option value="other">Other / General Inquiry</option>
          </select>
        </div>

        <div class="form-group">
          <label for="message">Message / Scope of Work</label>
          <textarea
            id="message"
            name="message"
            class="scope-box"
            rows="6"
            placeholder="Describe your project scope, quantities, location, timeline, or inquiry..."
            required
          ></textarea>
        </div>

        <button type="submit" class="btn btn-primary">Send Inquiry</button>
        <div class="form-status" id="formStatus" role="status"></div>
      </form>
    </div>
  </section>

  <!-- Floating WhatsApp Button -->
  <a href="https://wa.me/27711871383" target="_blank" rel="noopener" class="whatsapp-float" aria-label="Chat on WhatsApp with Mukundi Construction and Projects">
    WhatsApp: 071 187 1383
  </a>

  <!-- Footer -->
  <footer>
    <p>&copy; 2026 <strong>Mukundi Construction and Projects</strong>. All Rights Reserved.</p>
    <p>Reg No.: 2022/877727/07 &bull; CSD: MAAA1571118 &bull; B-BBEE Level 1 Contributor &bull; CIDB 1GB</p>
    <p>WhatsApp: 071 187 1383 &bull; mukundicons@outlook.com &bull; semenyaconqueror@gmail.com</p>
  </footer>

  <script>
    const form = document.getElementById('inquiryForm');
    const statusEl = document.getElementById('formStatus');

    form.addEventListener('submit', function (event) {
      event.preventDefault();
      statusEl.textContent = 'Thank you! Your inquiry details have been noted. For urgent quotes, you can also message us on WhatsApp at 071 187 1383 or email mukundicons@outlook.com.';
      form.reset();
    });
  </script>
</body>
</html>
