 <!--
Marketplace - Amazon-like single-file HTML + CSS
Save this file as `index.html` and open in a browser.
This is a static front-end mockup (no backend). It includes:
- Responsive header with logo, search, account/cart
- Top navigation bar
- Hero banner
- Categories sidebar
- Product grid with sample product cards
- Product detail modal (CSS-only simulation)
- Footer

If you want JavaScript interactivity (search suggestions, cart functionality, product filters, pagination), I can add that next. If you want deployment instructions (GitHub Pages / Netlify), tell me and I'll give step-by-step commands.
-->

<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Marketplace — Amazon-like Demo</title>
  <style>
    /* ---------- Reset & Base ---------- */
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,'Segoe UI',Roboto,'Helvetica Neue',Arial}
    :root{
      --primary:#ff9900; /* Amazon-like accent */
      --dark:#111;
      --muted:#6b7280;
      --card:#fff;
      --bg:#f3f4f6;
      --radius:12px;
    }
    body{background:var(--bg);color:var(--dark);line-height:1.35}

    a{text-decoration:none;color:inherit}

    /* ---------- Header ---------- */
    .topbar{background:linear-gradient(180deg,#232f3e,#162027);color:#fff;padding:10px 18px;}
    .header{display:flex;align-items:center;gap:18px;max-width:1200px;margin:0 auto}
    .logo{display:flex;align-items:center;gap:10px;font-weight:700}
    .logo .mark{background:var(--primary);color:#000;padding:6px 10px;border-radius:6px;font-size:20px}
    .search{flex:1;display:flex;align-items:center}
    .search input{width:100%;padding:10px 14px;border-radius:6px 0 0 6px;border:0;outline:none;font-size:15px}
    .search .cat{background:#ececec;padding:10px;border-radius:6px 0 0 6px;margin-right:8px;font-size:13px}
    .search button{background:var(--primary);border:0;padding:10px 16px;border-radius:0 6px 6px 0;font-weight:700;cursor:pointer}
    .account{display:flex;gap:12px;align-items:center}
    .btn{background:transparent;border:0;color:#fff;cursor:pointer}

    /* ---------- Nav ---------- */
    .nav{background:#fff;padding:10px 18px;box-shadow:0 1px 0 rgba(0,0,0,0.06)}
    .nav-inner{max-width:1200px;margin:0 auto;display:flex;gap:12px;align-items:center}
    .nav a{padding:8px 10px;color:var(--dark);border-radius:6px}
    .nav a:hover{background:#f3f4f6}

    /* ---------- Layout ---------- */
    .container{max-width:1200px;margin:18px auto;display:grid;grid-template-columns:250px 1fr;gap:18px;padding:0 18px}

    /* ---------- Sidebar (categories) ---------- */
    .card{background:var(--card);padding:14px;border-radius:10px;box-shadow:0 1px 6px rgba(16,24,40,0.04)}
    .categories h3{margin:0 0 8px 0;font-size:16px}
    .categories ul{list-style:none;padding:0;margin:0}
    .categories li{padding:8px 6px;border-radius:6px;cursor:pointer}
    .categories li:hover{background:#f8fafc}

    /* ---------- Hero ---------- */
    .hero{display:block;border-radius:12px;overflow:hidden}
    .hero img{width:100%;display:block}

    /* ---------- Product grid ---------- */
    .toolbar{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
    .products{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
    .product{background:var(--card);padding:12px;border-radius:10px;display:flex;flex-direction:column;gap:8px}
    .product .img{height:180px;border-radius:8px;background:#f3f4f6;display:flex;align-items:center;justify-content:center;overflow:hidden}
    .product img{max-width:100%;max-height:100%;object-fit:cover}
    .title{font-size:14px;font-weight:600;min-height:38px}
    .price{font-size:16px;font-weight:800}
    .meta{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:13px}
    .stars{color:#f6ad55}
    .cta{display:flex;gap:8px}
    .add{background:var(--primary);border:0;padding:8px;border-radius:8px;color:#000;font-weight:700;cursor:pointer}
    .wish{background:#f3f4f6;border:0;padding:8px;border-radius:8px;cursor:pointer}

    /* ---------- Footer ---------- */
    footer{margin-top:24px;background:#111827;color:#fff;padding:28px 18px}
    .footer-inner{max-width:1200px;margin:0 auto;display:flex;gap:12px;flex-wrap:wrap}
    .footer-col{min-width:160px}
    .footer-col h4{margin:0 0 8px 0}
    .footer-col ul{list-style:none;padding:0;margin:0}
    .footer-col li{margin-bottom:6px;color:#d1d5db}

    /* ---------- Modal (product preview) ---------- */
    .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.45);padding:18px}
    .modal.open{display:flex}
    .modal-card{background:#fff;padding:18px;border-radius:10px;max-width:900px;width:100%;display:grid;grid-template-columns:1fr 1fr;gap:14px}
    .modal-card img{width:100%;height:360px;object-fit:cover;border-radius:8px}
    .modal-info h2{margin:0 0 6px 0}
    .close{background:#efefef;border:0;padding:8px 10px;border-radius:8px;cursor:pointer}

    /* ---------- Responsive ---------- */
    @media (max-width:980px){
      .container{grid-template-columns:1fr;}
      .products{grid-template-columns:repeat(2,1fr)}
      .modal-card{grid-template-columns:1fr}
    }
    @media (max-width:600px){
      .header{flex-direction:column;align-items:stretch}
      .products{grid-template-columns:1fr}
      .search input{font-size:14px}
      .logo .mark{font-size:18px}
    }

    /* ---------- Small helpers ---------- */
    .muted{color:var(--muted)}
    .pill{background:#f3f4f6;padding:6px 8px;border-radius:999px;font-size:13px}
  </style>
</head>
<body>
  <div class="topbar">
    <div class="header">
      <div class="logo">
        <div class="mark">Mkt</div>
        <div style="color:#fff">Marketplace</div>
      </div>

      <div class="search" role="search">
        <div class="cat">All</div>
        <input id="searchInput" placeholder="প্রোডাক্ট খুঁজুন — উদাহরণ: মোবাইল, ল্যাপটপ, ইত্যাদি" aria-label="search">
        <button onclick="alert('Search is demo-only. I can add JS search later!')">খুঁজুন</button>
      </div>

      <div class="account">
        <button class="btn">প্রিভিউ</button>
        <button class="btn">অ্যাকাউন্ট</button>
        <button class="btn">কার্ট (0)</button>
      </div>
    </div>
  </div>

  <nav class="nav">
    <div class="nav-inner">
      <a href="#">প্রথম পাতা</a>
      <a href="#">অফার</a>
      <a href="#">ইলেকট্রনিক্স</a>
      <a href="#">ক্লথিং</a>
      <a href="#">হোম & কিচেন</a>
      <a href="#">বেস্টসেলার</a>
      <a href="#">খেলনা</a>
    </div>
  </nav>

  <main class="container">
    <aside>
      <div class="card categories">
        <h3>ক্যাটাগরিস</h3>
        <ul>
          <li>ইলেকট্রনিক্স</li>
          <li>মোবাইল ফোন</li>
          <li>কম্পিউটার & ল্যাপটপ</li>
          <li>ফ্যাশন</li>
          <li>বই</li>
          <li>হোম & কিচেন</li>
          <li>সকল ক্যাটাগরি দেখুন</li>
        </ul>
      </div>

      <div class="card" style="margin-top:12px">
        <h3>ডিল অব দ্য ডে</h3>
        <div style="display:flex;gap:8px;margin-top:8px;align-items:center">
          <img src="https://via.placeholder.com/80x80.png?text=Deal" alt="deal" style="border-radius:8px">
          <div>
            <div style="font-weight:700">স্পেশাল প্রোডাক্ট</div>
            <div class="muted">মাত্র ৳1,999</div>
          </div>
        </div>
      </div>
    </aside>

    <section>
      <div class="hero card">
        <img src="https://via.placeholder.com/1200x360.png?text=Marketplace+Banner" alt="hero">
      </div>

      <div style="margin-top:12px" class="card">
        <div class="toolbar">
          <div><strong>সাজেশন অনুযায়ী</strong> — ১২৮ টি ফলাফল</div>
          <div class="muted">Sort by: <span class="pill">প্রস্তাবিত</span></div>
        </div>

        <div class="products" id="productGrid">
          <!-- Product 1 -->
          <article class="product" data-id="1">
            <div class="img"><img src="https://via.placeholder.com/400x300.png?text=Phone+1" alt="product"></div>
            <div class="title">স্মার্টফোন X100 — 6GB RAM, 128GB স্টোরেজ</div>
            <div class="meta"><div class="price">৳18,999</div><div class="stars">★★★★★</div></div>
            <div class="meta"><div class="muted">বিক্রেতা: সমৃদ্ধি স্টোর</div><div class="muted">🚚 ফ্রি শিপিং</div></div>
            <div class="cta">
              <button class="add" onclick="openModal(1)">বিস্তারিত দেখুন</button>
              <button class="wish">🖤</button>
            </div>
          </article>

          <!-- Product 2 -->
          <article class="product" data-id="2">
            <div class="img"><img src="https://via.placeholder.com/400x300.png?text=Laptop+1" alt="product"></div>
            <div class="title">ল্যাপটপ ProBook 14 — Intel i5, 8GB RAM</div>
            <div class="meta"><div class="price">৳42,500</div><div class="stars">★★★★☆</div></div>
            <div class="meta"><div class="muted">বিক্রেতা: টেক ওয়ার্ল্ড</div><div class="muted">🚚 স্টক রয়েছে</div></div>
            <div class="cta">
              <button class="add" onclick="openModal(2)">বিস্তারিত দেখুন</button>
              <button class="wish">🖤</button>
            </div>
          </article>

          <!-- Product 3 -->
          <article class="product" data-id="3">
            <div class="img"><img src="https://via.placeholder.com/400x300.png?text=Headset" alt="product"></div>
            <div class="title">ব্লুটুথ হেডসেট — ওভারইয়ার</div>
            <div class="meta"><div class="price">৳2,299</div><div class="stars">★★★★☆</div></div>
            <div class="meta"><div class="muted">বিক্রেতা: সাউন্ড হাব</div><div class="muted">🚚 দরজা প্রদান</div></div>
            <div class="cta">
              <button class="add" onclick="openModal(3)">বিস্তারিত দেখুন</button>
              <button class="wish">🖤</button>
            </div>
          </article>

          <!-- Product 4 -->
          <article class="product" data-id="4">
            <div class="img"><img src="https://via.placeholder.com/400x300.png?text=Watch" alt="product"></div>
            <div class="title">স্মার্ট ওয়াচ — ফিটনেস ট্র্যাকার</div>
            <div class="meta"><div class="price">৳3,499</div><div class="stars">★★★☆☆</div></div>
            <div class="meta"><div class="muted">বিক্রেতা: হেলথ গিয়ার</div><div class="muted">🚚 স্টক সীমিত</div></div>
            <div class="cta">
              <button class="add" onclick="openModal(4)">বিস্তারিত দেখুন</button>
              <button class="wish">🖤</button>
            </div>
          </article>

          <!-- Product 5 -->
          <article class="product" data-id="5">
            <div class="img"><img src="https://via.placeholder.com/400x300.png?text=Book" alt="product"></div>
            <div class="title">বেস্টসেলার: ওয়েব ডেভেলপমেন্ট বই</div>
            <div class="meta"><div class="price">৳499</div><div class="stars">★★★★★</div></div>
            <div class="meta"><div class="muted">বিক্রেতা: বুকশপ</div><div class="muted">🚚 দ্রুত পাঠানো</div></div>
            <div class="cta">
              <button class="add" onclick="openModal(5)">বিস্তারিত দেখুন</button>
              <button class="wish">🖤</button>
            </div>
          </article>

          <!-- Product 6 -->
          <article class="product" data-id="6">
            <div class="img"><img src="https://via.placeholder.com/400x300.png?text=Camera" alt="product"></div>
            <div class="title">ডিজিটাল ক্যামেরা — 24MP</div>
            <div class="meta"><div class="price">৳26,900</div><div class="stars">★★★★☆</div></div>
            <div class="meta"><div class="muted">বিক্রেতা: ফটোগিয়ার</div><div class="muted">🚚 ফ্রি রিটার্ন</div></div>
            <div class="cta">
              <button class="add" onclick="openModal(6)">বিস্তারিত দেখুন</button>
              <button class="wish">🖤</button>
            </div>
          </article>

        </div>
      </div>
    </section>
  </main>

  <!-- Modal (hidden) -->
  <div id="modal" class="modal" aria-hidden="true">
    <div class="modal-card">
      <div>
        <img id="modalImg" src="https://via.placeholder.com/600x400.png?text=Product+Image" alt="product">
      </div>
      <div class="modal-info">
        <button class="close" onclick="closeModal()">X</button>
        <h2 id="modalTitle">প্রোডাক্ট শিরোনাম</h2>
        <div style="margin:8px 0" class="price" id="modalPrice">৳0</div>
        <div class="muted">বিক্রেতা: <span id="modalSeller">নাম</span></div>
        <p style="margin-top:12px">এই অংশে প্রোডাক্টের বিস্তারিত বিবরণ থাকবে — ফিচার, স্পেসিফিকেশন, ওয়্যারেন্টি তথ্য ইত্যাদি।</p>
        <div style="margin-top:14px;display:flex;gap:10px">
          <button class="add">কার্টে যোগ করুন</button>
          <button class="wish">চেকআউট</button>
        </div>
      </div>
    </div>
  </div>

  <footer>
    <div class="footer-inner">
      <div class="footer-col">
        <h4>বিষয়সমূহ</h4>
        <ul>
          <li>কাস্টমার সার্ভিস</li>
          <li>রিটার্ন পলিসি</li>
          <li>শিপিং তথ্য</li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>কোম্পানি</h4>
        <ul>
          <li>আমাদের সম্পর্কে</li>
          <li>ক্যারিয়ার</li>
          <li>ব্লগ</li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>যোগাযোগ</h4>
        <ul>
          <li>support@example.com</li>
          <li>+880 1X XXXXXXXX</li>
        </ul>
      </div>
      <div style="flex:1"></div>
      <div style="min-width:200px;text-align:right;color:#9ca3af;">© 2025 Marketplace — ডেমো UI</div>
    </div>
  </footer>

  <script>
    // Small JS to power the modal preview (keeps page static otherwise)
    const products = [
      {id:1,title:'স্মার্টফোন X100 — 6GB RAM, 128GB স্টোরেজ',price:'৳18,999',img:'https://via.placeholder.com/600x400.png?text=Phone+1',seller:'সমৃদ্ধি স্টোর'},
      {id:2,title:'ল্যাপটপ ProBook 14 — Intel i5, 8GB RAM',price:'৳42,500',img:'https://via.placeholder.com/600x400.png?text=Laptop+1',seller:'টেক ওয়ার্ল্ড'},
      {id:3,title:'ব্লুটুথ হেডসেট — ওভারইয়ার',price:'৳2,299',img:'https://via.placeholder.com/600x400.png?text=Headset',seller:'সাউন্ড হাব'},
      {id:4,title:'স্মার্ট ওয়াচ — ফিটনেস ট্র্যাকার',price:'৳3,499',img:'https://via.placeholder.com/600x400.png?text=Watch',seller:'হেলথ গিয়ার'},
      {id:5,title:'বেস্টসেলার: ওয়েব ডেভেলপমেন্ট বই',price:'৳499',img:'https://via.placeholder.com/600x400.png?text=Book',seller:'বুকশপ'},
      {id:6,title:'ডিজিটাল ক্যামেরা — 24MP',price:'৳26,900',img:'https://via.placeholder.com/600x400.png?text=Camera',seller:'ফটোগিয়ার'}
    ];

    function openModal(id){
      const p = products.find(x=>x.id===id);
      if(!p) return;
      document.getElementById('modalImg').src = p.img;
      document.getElementById('modalTitle').textContent = p.title;
      document.getElementById('modalPrice').textContent = p.price;
      document.getElementById('modalSeller').textContent = p.seller;
      document.getElementById('modal').classList.add('open');
      document.getElementById('modal').setAttribute('aria-hidden','false');
    }
    function closeModal(){
      document.getElementById('modal').classList.remove('open');
      document.getElementById('modal').setAttribute('aria-hidden','true');
    }

    // close modal when clicking backdrop
    document.getElementById('modal').addEventListener('click', function(e){
      if(e.target === this) closeModal();
    });
  </script>
</body>
</html>
