# my-website<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Soléa — Handmade Footwear</title>
  <meta name="description" content="Handcrafted footwear made slowly, beautifully, and responsibly.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@500;600&family=Manrope:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --ink: #1d211a;
      --cream: #f7f3ea;
      --clay: #b66f4a;
      --sage: #7d856e;
      --line: rgba(29, 33, 26, 0.14);
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--ink);
      background: var(--cream);
      font-family: "Manrope", sans-serif;
    }
    img { width: 100%; display: block; object-fit: cover; }
    a { color: inherit; text-decoration: none; }
    button { font: inherit; }

    .announcement {
      padding: 9px 24px;
      background: var(--ink);
      color: white;
      text-align: center;
      font-size: 12px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
    }

    header {
      height: 82px;
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      align-items: center;
      padding: 0 4.5%;
      border-bottom: 1px solid var(--line);
    }
    nav { display: flex; gap: 28px; }
    nav a, .header-actions a {
      font-size: 13px;
      font-weight: 600;
    }
    .logo {
      font-family: "Cormorant Garamond", serif;
      font-size: 32px;
      letter-spacing: 0.08em;
    }
    .header-actions {
      display: flex;
      justify-content: flex-end;
      gap: 24px;
    }

    .hero {
      min-height: 650px;
      display: grid;
      grid-template-columns: 44% 56%;
    }
    .hero-copy {
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: flex-start;
      padding: 72px 11%;
      background: #ebe4d5;
    }
    .eyebrow {
      margin: 0 0 20px;
      color: var(--clay);
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.18em;
      text-transform: uppercase;
    }
    h1, h2, h3 {
      font-family: "Cormorant Garamond", serif;
      margin: 0;
      font-weight: 600;
    }
    h1 {
      max-width: 580px;
      font-size: clamp(64px, 7vw, 104px);
      line-height: 0.82;
      letter-spacing: -0.04em;
    }
    .hero-copy > p:not(.eyebrow) {
      max-width: 440px;
      margin: 30px 0;
      line-height: 1.8;
      color: #4c5046;
    }
    .button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-height: 52px;
      padding: 0 28px;
      border: 1px solid var(--ink);
      background: var(--ink);
      color: white;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      transition: 180ms;
    }
    .button:hover { background: transparent; color: var(--ink); }
    .hero-image { height: 650px; }

    .intro {
      display: grid;
      grid-template-columns: 1fr 1fr;
      padding: 110px 8%;
      gap: 8%;
      align-items: center;
    }
    .intro h2 {
      max-width: 600px;
      font-size: clamp(48px, 6vw, 78px);
      line-height: 0.95;
    }
    .intro-copy { max-width: 500px; }
    .intro-copy p {
      line-height: 1.9;
      color: #55594d;
    }

    .collection { padding: 40px 4.5% 110px; }
    .section-heading {
      display: flex;
      justify-content: space-between;
      align-items: end;
      margin-bottom: 28px;
    }
    .section-heading h2 { font-size: 54px; }
    .section-heading a {
      border-bottom: 1px solid var(--ink);
      padding-bottom: 4px;
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }
    .product-card { cursor: pointer; }
    .product-image {
      position: relative;
      height: 520px;
      background: #e8e2d5;
      overflow: hidden;
    }
    .product-image img { height: 100%; transition: transform 500ms ease; }
    .product-card:hover img { transform: scale(1.035); }
    .product-badge {
      position: absolute;
      left: 14px;
      top: 14px;
      padding: 8px 11px;
      background: var(--cream);
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
    }
    .product-info {
      display: flex;
      justify-content: space-between;
      gap: 16px;
      padding: 16px 2px;
    }
    .product-info h3 { font-size: 26px; }
    .product-info p { margin: 5px 0 0; color: #77796e; font-size: 13px; }
    .price { font-size: 14px; font-weight: 600; }

    .craft {
      display: grid;
      grid-template-columns: 55% 45%;
      background: #9b7358;
      color: white;
    }
    .craft-image { height: 620px; }
    .craft-copy {
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 70px 12%;
    }
    .craft-copy h2 { font-size: 64px; line-height: 0.95; }
    .craft-copy p { line-height: 1.9; opacity: 0.88; }
    .text-link {
      width: fit-content;
      margin-top: 12px;
      border-bottom: 1px solid white;
      padding-bottom: 5px;
      font-size: 12px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
    }

    .newsletter {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: end;
      gap: 40px;
      padding: 90px 8%;
    }
    .newsletter h2 { font-size: 58px; }
    .signup { display: flex; border-bottom: 1px solid var(--ink); }
    .signup input {
      flex: 1;
      min-width: 0;
      border: 0;
      background: transparent;
      padding: 16px 2px;
      outline: 0;
      font: inherit;
    }
    .signup button {
      border: 0;
      background: transparent;
      cursor: pointer;
      font-size: 12px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.12em;
    }

    footer {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr;
      gap: 40px;
      padding: 65px 4.5% 35px;
      background: var(--ink);
      color: white;
    }
    footer .logo { display: inline-block; margin-bottom: 20px; }
    footer p { max-width: 350px; color: #bfc2b7; line-height: 1.7; }
    footer h4 { margin: 8px 0 20px; font-size: 12px; text-transform: uppercase; letter-spacing: 0.12em; }
    footer a { display: block; margin: 12px 0; color: #bfc2b7; font-size: 13px; }

    @media (max-width: 900px) {
      header { grid-template-columns: 1fr auto; }
      header nav { display: none; }
      .logo { text-align: left; }
      .hero { grid-template-columns: 1fr; }
      .hero-copy { min-height: 490px; }
      .hero-image { height: 520px; order: -1; }
      .intro { grid-template-columns: 1fr; }
      .products { grid-template-columns: 1fr 1fr; }
      .product-card:last-child { display: none; }
      .craft { grid-template-columns: 1fr; }
      .newsletter { grid-template-columns: 1fr; }
    }
    @media (max-width: 600px) {
      header { height: 68px; padding: 0 20px; }
      .header-actions a:first-child { display: none; }
      .logo { font-size: 27px; }
      .hero-image { height: 420px; }
      .hero-copy { min-height: 430px; padding: 55px 20px; }
      h1 { font-size: 64px; }
      .intro { padding: 75px 20px; }
      .collection { padding: 20px 20px 75px; }
      .section-heading h2 { font-size: 42px; }
      .products { grid-template-columns: 1fr; }
      .product-card:last-child { display: block; }
      .product-image { height: 440px; }
      .craft-image { height: 430px; }
      .craft-copy { padding: 65px 20px; }
      .craft-copy h2 { font-size: 52px; }
      .newsletter { padding: 70px 20px; }
      .newsletter h2 { font-size: 46px; }
      footer { grid-template-columns: 1fr 1fr; padding: 55px 20px 30px; }
      footer > div:first-child { grid-column: 1 / -1; }
    }
  </style>
</head>
<body>
  <div class="announcement">Complimentary shipping on orders over $150</div>

  <header>
    <nav aria-label="Main navigation">
      <a href="#shop">Shop</a>
      <a href="#story">Our Story</a>
      <a href="#craft">Craftsmanship</a>
    </nav>
    <a href="#" class="logo" aria-label="Soléa home">SOLÉA</a>
    <div class="header-actions">
      <a href="#">Search</a>
      <a href="#">Bag (0)</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="hero-copy">
        <p class="eyebrow">The Spring Collection</p>
        <h1>Made for<br>your steps.</h1>
        <p>Thoughtfully handcrafted footwear in natural materials, designed for comfort and made to become more yours with every wear.</p>
        <a class="button" href="#shop">Discover the collection</a>
      </div>
      <img class="hero-image"
           src="https://images.unsplash.com/photo-1543163521-1bf539c55dd2?auto=format&fit=crop&w=1400&q=85"
           alt="Elegant tan handmade leather sandals">
    </section>

    <section class="intro" id="story">
      <h2>Footwear with soul, made slowly.</h2>
      <div class="intro-copy">
        <p>Each pair begins by hand in our small workshop, from carefully selected leather to the final hand-applied finish. No two pairs are exactly alike — and neither are the journeys they accompany.</p>
      </div>
    </section>

    <section class="collection" id="shop">
      <div class="section-heading">
        <h2>Best loved</h2>
        <a href="#">View all</a>
      </div>

      <div class="products">
        <article class="product-card">
          <div class="product-image">
            <span class="product-badge">Bestseller</span>
            <img src="https://images.unsplash.com/photo-1603487742131-4160ec999306?auto=format&fit=crop&w=900&q=85" alt="Brown leather sandal">
          </div>
          <div class="product-info">
            <div>
              <h3>The Aster</h3>
              <p>Vegetable-tanned leather</p>
            </div>
            <span class="price">$185</span>
          </div>
        </article>

        <article class="product-card">
          <div class="product-image">
            <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=900&q=85" alt="Handmade red leather shoe">
          </div>
          <div class="product-info">
            <div>
              <h3>The Paloma</h3>
              <p>Soft nappa leather</p>
            </div>
            <span class="price">$210</span>
          </div>
        </article>

        <article class="product-card">
          <div class="product-image">
            <span class="product-badge">New</span>
            <img src="https://images.unsplash.com/photo-1560343090-f0409e92791a?auto=format&fit=crop&w=900&q=85" alt="Minimal beige leather shoe">
          </div>
          <div class="product-info">
            <div>
              <h3>The Mira</h3>
              <p>Hand-braided leather</p>
            </div>
            <span class="price">$195</span>
          </div>
        </article>
      </div>
    </section>

    <section class="craft" id="craft">
      <img class="craft-image"
           src="https://images.unsplash.com/photo-1456324504439-367cee3b3c32?auto=format&fit=crop&w=1200&q=85"
           alt="Artisan working on handmade leather goods">
      <div class="craft-copy">
        <p class="eyebrow" style="color:#f3d4c3">Inside the workshop</p>
        <h2>Patient hands.<br>Honest materials.</h2>
        <p>From the first cut to the final stitch, every detail is considered by a skilled maker. Our workshop combines traditional techniques with responsible practices.</p>
        <a class="text-link" href="#">Explore our craft</a>
      </div>
    </section>

    <section class="newsletter">
      <h2>Notes from the workshop</h2>
      <form class="signup" onsubmit="event.preventDefault(); alert('Thank you for joining us.')">
        <input type="email" placeholder="Email address" aria-label="Email address" required>
        <button type="submit">Subscribe</button>
      </form>
    </section>
  </main>

  <footer>
    <div>
      <a href="#" class="logo">SOLÉA</a>
      <p>Small-batch footwear made by hand, to be worn for years.</p>
    </div>
    <div>
      <h4>Shop</h4>
      <a href="#">New arrivals</a>
      <a href="#">Sandals</a>
      <a href="#">Flats</a>
      <a href="#">Accessories</a>
    </div>
    <div>
      <h4>Help</h4>
      <a href="#">Shipping & returns</a>
      <a href="#">Size guide</a>
      <a href="#">Care</a>
      <a href="#">Contact</a>
    </div>
  </footer>
</body>
</html>
