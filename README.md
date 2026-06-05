# petalandink
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Daisy Doodles – Stationery Shop</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --cream: #fdf8f2; --blush: #f2e0d5; --rose: #c97d6e;
      --brown: #4a2e25; --sage: #a8b89a; --text: #2e1f1a; --muted: #8a6f68;
    }
    html { scroll-behavior: smooth; }
    body { font-family: 'DM Sans', sans-serif; background: var(--cream); color: var(--text); overflow-x: hidden; }

    nav {
      position: fixed; top: 0; width: 100%; z-index: 100;
      background: rgba(253,248,242,0.92); backdrop-filter: blur(10px);
      border-bottom: 1px solid #e8ddd6; padding: 1rem 2.5rem;
      display: flex; align-items: center; justify-content: space-between;
    }
    .nav-logo { font-family: 'Playfair Display', serif; font-size: 1.4rem; color: var(--brown); text-decoration: none; }
    .nav-logo span { color: var(--rose); font-style: italic; }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a { text-decoration: none; color: var(--muted); font-size: 0.9rem; font-weight: 500; transition: color 0.2s; }
    .nav-links a:hover { color: var(--rose); }
    .nav-cart { background: var(--brown); color: #fff; border: none; padding: 0.6rem 1.2rem; border-radius: 2rem; font-size: 0.85rem; cursor: pointer; font-family: 'DM Sans', sans-serif; transition: background 0.2s; }
    .nav-cart:hover { background: var(--rose); }

    .hero { min-height: 100vh; display: grid; grid-template-columns: 1fr 1fr; align-items: center; padding: 8rem 4rem 4rem; gap: 4rem; }
    .hero-text h1 { font-family: 'Playfair Display', serif; font-size: clamp(2.4rem, 5vw, 3.8rem); line-height: 1.2; color: var(--brown); margin-bottom: 1.2rem; }
    .hero-text h1 em { color: var(--rose); font-style: italic; }
    .hero-text p { color: var(--muted); font-size: 1.05rem; line-height: 1.7; max-width: 420px; margin-bottom: 2rem; }
    .hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; }
    .btn-primary { background: var(--brown); color: #fff; padding: 0.85rem 2rem; border-radius: 3rem; text-decoration: none; font-weight: 500; font-size: 0.95rem; transition: all 0.2s; }
    .btn-primary:hover { background: var(--rose); transform: translateY(-2px); }
    .btn-outline { border: 1.5px solid var(--brown); color: var(--brown); padding: 0.85rem 2rem; border-radius: 3rem; text-decoration: none; font-weight: 500; font-size: 0.95rem; transition: all 0.2s; }
    .btn-outline:hover { background: var(--blush); }
    .hero-images { display: grid; grid-template-columns: 1fr 1fr; grid-template-rows: 260px 180px; gap: 12px; }
    .hero-img { border-radius: 16px; overflow: hidden; }
    .hero-img img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.4s; }
    .hero-img:hover img { transform: scale(1.04); }
    .hero-img:first-child { grid-row: span 2; }

    .marquee-wrap { background: var(--brown); color: #fff; padding: 0.9rem 0; overflow: hidden; }
    .marquee-track { display: flex; gap: 3rem; animation: marquee 18s linear infinite; white-space: nowrap; }
    .marquee-track span { font-size: 0.85rem; letter-spacing: 0.05em; opacity: 0.85; }
    .marquee-track span::before { content: "✦  "; color: var(--rose); }
    @keyframes marquee { from { transform: translateX(0); } to { transform: translateX(-50%); } }

    .section { padding: 5rem 4rem; }
    .section-header { text-align: center; margin-bottom: 3rem; }
    .section-header .tag { font-size: 0.75rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--rose); font-weight: 500; margin-bottom: 0.6rem; }
    .section-header h2 { font-family: 'Playfair Display', serif; font-size: clamp(1.8rem, 3vw, 2.6rem); color: var(--brown); }

    .categories { background: var(--blush); }
    .cat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 1.2rem; }
    .cat-card { background: #fff; border-radius: 16px; overflow: hidden; text-align: center; padding-bottom: 1rem; transition: transform 0.2s, box-shadow 0.2s; cursor: pointer; }
    .cat-card:hover { transform: translateY(-5px); box-shadow: 0 12px 30px rgba(74,46,37,0.1); }
    .cat-card img { width: 100%; height: 120px; object-fit: cover; }
    .cat-card p { margin-top: 0.8rem; font-weight: 500; font-size: 0.9rem; color: var(--brown); }
    .cat-card small { color: var(--muted); font-size: 0.78rem; }

    .products-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.8rem; }
    .product-card { background: #fff; border-radius: 20px; overflow: hidden; transition: transform 0.2s, box-shadow 0.2s; }
    .product-card:hover { transform: translateY(-6px); box-shadow: 0 16px 40px rgba(74,46,37,0.12); }
    .product-img { position: relative; }
    .product-img img { width: 100%; height: 220px; object-fit: cover; }
    .badge { position: absolute; top: 12px; left: 12px; background: var(--rose); color: #fff; font-size: 0.7rem; font-weight: 600; padding: 0.25rem 0.7rem; border-radius: 2rem; letter-spacing: 0.05em; }
    .badge.sale { background: var(--sage); }
    .product-info { padding: 1.2rem; }
    .product-info h3 { font-family: 'Playfair Display', serif; font-size: 1.05rem; color: var(--brown); margin-bottom: 0.3rem; }
    .product-info small { color: var(--muted); font-size: 0.8rem; }
    .product-footer { display: flex; align-items: center; justify-content: space-between; margin-top: 1rem; }
    .price { font-weight: 600; color: var(--brown); font-size: 1rem; }
    .price s { color: var(--muted); font-size: 0.85rem; font-weight: 400; margin-right: 0.3rem; }
    .add-btn { background: var(--brown); color: #fff; border: none; width: 36px; height: 36px; border-radius: 50%; font-size: 1.1rem; cursor: pointer; transition: background 0.2s; display: flex; align-items: center; justify-content: center; }
    .add-btn:hover { background: var(--rose); }

    .about-strip { background: var(--brown); color: #fff; display: grid; grid-template-columns: 1fr 1fr; min-height: 380px; overflow: hidden; }
    .about-img img { width: 100%; height: 100%; object-fit: cover; }
    .about-text { padding: 4rem; display: flex; flex-direction: column; justify-content: center; }
    .about-text .tag { font-size: 0.75rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--rose); margin-bottom: 1rem; }
    .about-text h2 { font-family: 'Playfair Display', serif; font-size: 2rem; margin-bottom: 1rem; line-height: 1.3; }
    .about-text p { opacity: 0.75; line-height: 1.7; font-size: 0.95rem; }

    .reviews { background: var(--blush); }
    .reviews-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.5rem; }
    .review-card { background: #fff; border-radius: 20px; padding: 1.8rem; }
    .stars { color: var(--rose); font-size: 0.9rem; margin-bottom: 1rem; }
    .review-card p { color: var(--text); font-size: 0.92rem; line-height: 1.7; margin-bottom: 1.2rem; font-style: italic; }
    .reviewer { display: flex; align-items: center; gap: 0.8rem; }
    .reviewer img { width: 42px; height: 42px; border-radius: 50%; object-fit: cover; }
    .reviewer-name { font-weight: 600; font-size: 0.88rem; color: var(--brown); }
    .reviewer-loc { font-size: 0.78rem; color: var(--muted); }

    .newsletter { text-align: center; padding: 5rem 2rem; background: var(--cream); }
    .newsletter h2 { font-family: 'Playfair Display', serif; font-size: 2rem; color: var(--brown); margin-bottom: 0.6rem; }
    .newsletter p { color: var(--muted); margin-bottom: 1.8rem; }
    .newsletter-form { display: flex; gap: 0.8rem; justify-content: center; flex-wrap: wrap; }
    .newsletter-form input { padding: 0.85rem 1.5rem; border-radius: 3rem; border: 1.5px solid #ddd; font-size: 0.9rem; width: 300px; font-family: 'DM Sans', sans-serif; outline: none; }
    .newsletter-form input:focus { border-color: var(--rose); }
    .newsletter-form button { background: var(--rose); color: #fff; border: none; padding: 0.85rem 2rem; border-radius: 3rem; font-size: 0.9rem; cursor: pointer; font-family: 'DM Sans', sans-serif; font-weight: 500; transition: background 0.2s; }
    .newsletter-form button:hover { background: var(--brown); }

    footer { background: var(--brown); color: #fff; padding: 3rem 4rem 2rem; display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 2rem; }
    .footer-brand .nav-logo { color: #fff; display: block; margin-bottom: 0.8rem; }
    .footer-brand p { opacity: 0.6; font-size: 0.88rem; line-height: 1.6; }
    footer h4 { font-size: 0.8rem; letter-spacing: 0.1em; text-transform: uppercase; opacity: 0.5; margin-bottom: 1rem; }
    footer ul { list-style: none; }
    footer ul li { margin-bottom: 0.6rem; }
    footer ul a { color: #fff; opacity: 0.75; text-decoration: none; font-size: 0.88rem; }
    footer ul a:hover { opacity: 1; }
    .footer-bottom { background: var(--brown); color: #fff; text-align: center; padding: 1.2rem; border-top: 1px solid rgba(255,255,255,0.1); font-size: 0.82rem; opacity: 0.5; }

    @media (max-width: 768px) {
      nav { padding: 1rem 1.5rem; }
      .nav-links { display: none; }
      .hero { grid-template-columns: 1fr; padding: 6rem 1.5rem 3rem; gap: 2rem; }
      .hero-images { grid-template-rows: 180px 120px; }
      .section { padding: 3rem 1.5rem; }
      .about-strip { grid-template-columns: 1fr; }
      .about-img { height: 220px; }
      footer { grid-template-columns: 1fr 1fr; padding: 2rem 1.5rem; }
    }
  </style>
</head>
<body>

<nav>
  <a class="nav-logo" href="#">Daisy <span>Doodles</span></a>
  <ul class="nav-links">
    <li><a href="#categories">Shop</a></li>
    <li><a href="#products">New Arrivals</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <button class="nav-cart">🛒 Cart (0)</button>
</nav>

<section class="hero">
  <div class="hero-text">
    <h1>Where Every Note<br>Becomes <em>Beautiful</em></h1>
    <p>Handpicked stationery for students, dreamers & creators. From journals that spark ideas to pens that glide — we've got your desk covered.</p>
    <div class="hero-btns">
      <a href="#products" class="btn-primary">Shop Now →</a>
      <a href="#categories" class="btn-outline">Browse Collections</a>
    </div>
  </div>
  <div class="hero-images">
    <div class="hero-img">
      <img src="https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?w=600&q=80" alt="Open journal with pen" />
    </div>
    <div class="hero-img">
      <img src="https://images.unsplash.com/photo-1586075010923-2dd4570fb338?w=400&q=80" alt="Colorful pens" />
    </div>
    <div class="hero-img">
      <img src="https://images.unsplash.com/photo-1589750602846-60028879da9f?w=400&q=80" alt="Stationery flatlay" />
    </div>
  </div>
</section>

<div class="marquee-wrap">
  <div class="marquee-track">
    <span>Free Shipping over ₹499</span><span>Handpicked Stationery</span><span>New Arrivals Weekly</span><span>Gift Wrapping Available</span><span>100% Customer Love</span>
    <span>Free Shipping over ₹499</span><span>Handpicked Stationery</span><span>New Arrivals Weekly</span><span>Gift Wrapping Available</span><span>100% Customer Love</span>
  </div>
</div>

<section class="section categories" id="categories">
  <div class="section-header">
    <p class="tag">Browse by Category</p>
    <h2>Everything You Love to Write With</h2>
  </div>
  <div class="cat-grid">
    <div class="cat-card"><img src="https://images.unsplash.com/photo-1531346878377-a5be20888e57?w=300&q=80" alt="Notebooks"/><p>Notebooks</p><small>Ruled, dotted & blank</small></div>
    <div class="cat-card"><img src="https://images.unsplash.com/photo-1601664765960-30a6a5fb0f4a?w=300&q=80" alt="Pens"/><p>Pens & Markers</p><small>Gel, brush & felt tip</small></div>
    <div class="cat-card"><img src="https://images.unsplash.com/photo-1507679799987-c73779587ccf?w=300&q=80" alt="Planners"/><p>Planners</p><small>Daily & weekly layouts</small></div>
    <div class="cat-card"><img src="https://images.unsplash.com/photo-1512909006721-3d6018887383?w=300&q=80" alt="Gift Sets"/><p>Gift Sets</p><small>Beautifully wrapped</small></div>
    <div class="cat-card"><img src="https://images.unsplash.com/photo-1513542789411-b6a5d4f31634?w=300&q=80" alt="Art Supplies"/><p>Art Supplies</p><small>Watercolors & sketching</small></div>
    <div class="cat-card"><img src="https://images.unsplash.com/photo-1519682337058-a94d519337bc?w=300&q=80" alt="Desk"/><p>Desk Essentials</p><small>Organizers & more</small></div>
  </div>
</section>

<section class="section" id="products">
  <div class="section-header">
    <p class="tag">Featured Products</p>
    <h2>Our Best Sellers</h2>
  </div>
  <div class="products-grid">
    <div class="product-card">
      <div class="product-img"><img src="https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?w=500&q=80" alt="Journal"/><span class="badge">New</span></div>
      <div class="product-info"><h3>Floral Hardcover Journal</h3><small>A5 · 200 pages · Ruled</small><div class="product-footer"><span class="price">₹349</span><button class="add-btn" onclick="addToCart(this)">+</button></div></div>
    </div>
    <div class="product-card">
      <div class="product-img"><img src="https://images.unsplash.com/photo-1583485088034-697b5bc54ccd?w=500&q=80" alt="Pens"/><span class="badge sale">Sale</span></div>
      <div class="product-info"><h3>Pastel Gel Pen Set</h3><small>12 colors · 0.5mm tip</small><div class="product-footer"><span class="price"><s>₹299</s> ₹219</span><button class="add-btn" onclick="addToCart(this)">+</button></div></div>
    </div>
    <div class="product-card">
      <div class="product-img"><img src="https://images.unsplash.com/photo-1506784365847-bbad939e9335?w=500&q=80" alt="Planner"/></div>
      <div class="product-info"><h3>Daisy Weekly Planner</h3><small>Undated · 52 weeks</small><div class="product-footer"><span class="price">₹449</span><button class="add-btn" onclick="addToCart(this)">+</button></div></div>
    </div>
    <div class="product-card">
      <div class="product-img"><img src="https://images.unsplash.com/photo-1512909006721-3d6018887383?w=500&q=80" alt="Gift Box"/><span class="badge">New</span></div>
      <div class="product-info"><h3>Starter Gift Box</h3><small>Journal + Pens + Stickers</small><div class="product-footer"><span class="price">₹699</span><button class="add-btn" onclick="addToCart(this)">+</button></div></div>
    </div>
  </div>
</section>

<div class="about-strip" id="about">
  <div class="about-img"><img src="https://images.unsplash.com/photo-1455390582262-044cdead277a?w=700&q=80" alt="Writing desk"/></div>
  <div class="about-text">
    <p class="tag">Our Story</p>
    <h2>More Than Just Stationery</h2>
    <p>Daisy Doodles started as a small collection of things we personally loved — journals with thick pages, pens that actually feel good, planners that don't make you anxious. We're based in Pondicherry and we ship love all across India.</p>
  </div>
</div>

<section class="section reviews">
  <div class="section-header">
    <p class="tag">Customer Love</p>
    <h2>Words That Warm Our Hearts</h2>
  </div>
  <div class="reviews-grid">
    <div class="review-card">
      <div class="stars">★★★★★</div>
      <p>"The floral journal is absolutely gorgeous! Paper quality is amazing — I've filled three already and ordering my fourth."</p>
      <div class="reviewer"><img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=100&q=80" alt="Priya"/><div><p class="reviewer-name">Priya Menon</p><p class="reviewer-loc">Chennai</p></div></div>
    </div>
    <div class="review-card">
      <div class="stars">★★★★★</div>
      <p>"Fast delivery, beautiful packaging. The gift box was perfect for my friend's birthday — she loved every single item!"</p>
      <div class="reviewer"><img src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=100&q=80" alt="Riya"/><div><p class="reviewer-name">Riya Sharma</p><p class="reviewer-loc">Bangalore</p></div></div>
    </div>
    <div class="review-card">
      <div class="stars">★★★★★</div>
      <p>"Ordering from Daisy Doodles for a year now. The pastel pens are my absolute favourite — smooth, pretty, and last so long!"</p>
      <div class="reviewer"><img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=100&q=80" alt="Ananya"/><div><p class="reviewer-name">Ananya R.</p><p class="reviewer-loc">Pondicherry</p></div></div>
    </div>
  </div>
</section>

<section class="newsletter" id="contact">
  <h2>Get 10% Off Your First Order</h2>
  <p>Subscribe and be the first to know about new arrivals and exclusive offers.</p>
  <div class="newsletter-form">
    <input type="email" placeholder="your@email.com" />
    <button>Subscribe ✦</button>
  </div>
</section>

<footer>
  <div class="footer-brand">
    <a class="nav-logo" href="#">Daisy <span>Doodles</span></a>
    <p>Curated stationery for everyone who loves beautiful things. Based in Pondicherry, shipping across India.</p>
  </div>
  <div><h4>Shop</h4><ul><li><a href="#">Notebooks</a></li><li><a href="#">Pens & Markers</a></li><li><a href="#">Planners</a></li><li><a href="#">Gift Sets</a></li></ul></div>
  <div><h4>Help</h4><ul><li><a href="#">Track Order</a></li><li><a href="#">Returns</a></li><li><a href="#">FAQ</a></li><li><a href="#">Contact Us</a></li></ul></div>
  <div><h4>Contact</h4><ul><li><a href="#">📧 hello@daisydoodles.in</a></li><li><a href="#">📞 +91 98765 43210</a></li><li><a href="#">📍 Pondicherry, India</a></li></ul></div>
</footer>
<div class="footer-bottom">© 2025 Daisy Doodles. Made with 🌼 in Pondicherry</div>

<script>
  let cartCount = 0;
  const cartBtn = document.querySelector('.nav-cart');
  function addToCart(btn) {
    cartCount++;
    cartBtn.textContent = "🛒 Cart (" + cartCount + ")";
    btn.textContent = '✓';
    btn.style.background = '#a8b89a';
    setTimeout(() => { btn.textContent = '+'; btn.style.background = ''; }, 1200);
  }
</script>
</body>
</html>