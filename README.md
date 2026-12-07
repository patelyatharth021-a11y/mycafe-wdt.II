<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Cafe</title>

    <script>
        (function () {
            var theme = "light";
            try {
                var saved = JSON.parse(localStorage.getItem("myCafeTheme"));
                if (saved === "dark" || saved === "light") {
                    theme = saved;
                } else if (window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches) {
                    theme = "dark";
                }
            } catch (e) {}
            document.documentElement.setAttribute("data-theme", theme);
        })();
    </script>

    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; scroll-behavior: smooth; }

        body { font-family: Arial, sans-serif; background: #f8f3ed; color: #333; }

        /* ================= HEADER ================= */
        header { background: #6f4e37; color: white; text-align: center; padding: 25px 15px; }
        header h1 { font-size: 38px; margin-bottom: 8px; }
        header p { font-size: 17px; }

        /* ================= NAVIGATION ================= */
        nav { background: #4b2e1f; padding: 16px; text-align: center; position: sticky; top: 0; z-index: 1000; }
        nav a { color: white; text-decoration: none; margin: 0 15px; font-size: 17px; font-weight: bold; transition: 0.3s; }
        nav a:hover { color: #ffd700; }

        /* ================= HERO ================= */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.45), rgba(0,0,0,0.45)),
                url("https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=1200") no-repeat center;
            background-size: cover;
            height: 430px;
            display: flex; justify-content: center; align-items: center;
            color: white; text-align: center;
        }
        .hero-content { padding: 30px; }
        .hero h2 { font-size: 48px; margin-bottom: 15px; }
        .hero p { font-size: 21px; margin-bottom: 25px; }
        .hero-btn { display: inline-block; background: #d69b55; color: white; padding: 13px 28px; border-radius: 7px; text-decoration: none; font-weight: bold; transition: 0.3s; }
        .hero-btn:hover { background: #b87936; }

        /* ================= MENU ================= */
        .menu { padding: 55px 30px; text-align: center; }
        .section-title { color: #6f4e37; font-size: 34px; margin-bottom: 10px; }
        .section-subtitle { color: #777; margin-bottom: 35px; }
        .menu-category { color: #4b2e1f; font-size: 27px; margin: 35px 0 20px; }
        .menu-items { display: flex; justify-content: center; gap: 25px; flex-wrap: wrap; }

        .card { background: white; width: 270px; padding: 18px; border-radius: 12px; box-shadow: 0 3px 15px rgba(0,0,0,0.15); transition: 0.3s; }
        .card:hover { transform: translateY(-7px); box-shadow: 0 7px 20px rgba(0,0,0,0.25); }
        .card img { width: 100%; height: 180px; object-fit: cover; border-radius: 10px; }
        .card h3 { margin: 15px 0 8px; color: #6f4e37; font-size: 21px; }
        .card p { color: #666; line-height: 1.5; }
        .price { color: #168a25 !important; font-size: 21px; font-weight: bold; margin-top: 10px; }

        .order-btn { display: inline-block; background: #6f4e37; color: white; text-decoration: none; padding: 9px 18px; border-radius: 6px; margin-top: 12px; transition: 0.3s; }
        .order-btn:hover { background: #4b2e1f; }

        /* ================= ABOUT ================= */
        .about { background: white; padding: 60px 30px; text-align: center; }
        .about-content { max-width: 850px; margin: auto; }
        .about p { font-size: 18px; line-height: 1.8; color: #555; }
        .features { display: flex; justify-content: center; flex-wrap: wrap; gap: 25px; margin-top: 35px; }
        .feature { width: 220px; padding: 25px; background: #f8f3ed; border-radius: 10px; }
        .feature h3 { color: #6f4e37; margin-bottom: 10px; }

        /* ================= LOGIN ================= */
        .login-section { padding: 60px 20px; background: #f8f3ed; text-align: center; }
        .login-box { width: 380px; max-width: 100%; margin: 30px auto 0; background: white; padding: 35px; border-radius: 12px; box-shadow: 0 4px 18px rgba(0,0,0,0.18); text-align: left; }
        .login-box h2 { text-align: center; color: #6f4e37; margin-bottom: 25px; }
        .input-group { margin-bottom: 18px; }
        .input-group label { display: block; margin-bottom: 7px; color: #4b2e1f; font-weight: bold; }
        .input-group input { width: 100%; padding: 12px; border: 1px solid #ccc; border-radius: 6px; font-size: 15px; }
        .login-btn { width: 100%; border: none; padding: 13px; background: #6f4e37; color: white; font-size: 17px; font-weight: bold; border-radius: 6px; cursor: pointer; }
        .login-btn:hover { background: #4b2e1f; }

        /* ================= PAYMENT ================= */
        .payment-section { background: #fff; padding: 60px 20px; text-align: center; }
        .payment-box { max-width: 600px; margin: 30px auto 0; background: #f8f3ed; padding: 35px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.15); text-align: left; }
        .payment-box h3 { color: #6f4e37; margin-bottom: 20px; text-align: center; }
        .payment-method { display: block; background: white; padding: 15px; margin: 12px 0; border: 1px solid #ddd; border-radius: 8px; cursor: pointer; }
        .payment-method:hover { border-color: #6f4e37; }
        .payment-method input { margin-right: 10px; }
        .payment-input { margin-top: 18px; }
        .payment-input label { display: block; margin-bottom: 7px; font-weight: bold; color: #4b2e1f; }
        .payment-input input { width: 100%; padding: 12px; border: 1px solid #ccc; border-radius: 6px; }
        .pay-btn { width: 100%; margin-top: 25px; padding: 14px; border: none; border-radius: 7px; background: #168a25; color: white; font-size: 18px; font-weight: bold; cursor: pointer; }
        .pay-btn:hover { background: #0d6719; }

        /* ================= CONTACT ================= */
        .contact { background: #6f4e37; color: white; text-align: center; padding: 50px 20px; }
        .contact h2 { margin-bottom: 20px; }
        .contact p { margin: 10px; font-size: 17px; }

        /* ================= FOOTER ================= */
        footer { background: #4b2e1f; color: white; text-align: center; padding: 18px; }

        /* ================= MOBILE ================= */
        @media (max-width: 700px) {
            header h1 { font-size: 30px; }
            nav a { display: inline-block; margin: 7px 8px; font-size: 15px; }
            .hero { height: 350px; }
            .hero h2 { font-size: 35px; }
            .hero p { font-size: 17px; }
            .menu { padding: 40px 15px; }
            .card { width: 100%; max-width: 350px; }
            .about { padding: 45px 20px; }
            .login-box, .payment-box { padding: 25px 20px; }
        }

        /* ================= INTERACTIVE UI (JS) ================= */
        nav a.active { color: #ffd700; text-decoration: underline; text-underline-offset: 6px; }
        .cart-badge { display: inline-block; background: #d69b55; color: white; font-size: 12px; padding: 2px 7px; border-radius: 999px; margin-left: 4px; vertical-align: middle; }

        .menu-controls { display: flex; flex-direction: column; align-items: center; gap: 15px; margin-bottom: 30px; }
        .filter-buttons { display: flex; justify-content: center; flex-wrap: wrap; gap: 10px; }
        .filter-btn { background: white; color: #4b2e1f; border: 2px solid #6f4e37; padding: 8px 18px; border-radius: 25px; font-size: 15px; font-weight: bold; cursor: pointer; transition: 0.25s; }
        .filter-btn:hover, .filter-btn.active { background: #6f4e37; color: white; }
        .menu-search { width: 100%; max-width: 380px; padding: 11px 16px; border: 1px solid #ccc; border-radius: 25px; font-size: 15px; outline: none; }
        .menu-search:focus { border-color: #6f4e37; }
        .no-results { display: none; color: #6f4e37; font-size: 18px; margin: 25px 0; font-weight: bold; }

        .order-btn { border: none; font-size: 15px; font-weight: bold; cursor: pointer; }
        .order-btn.added { background: #168a25; }

        .cart-summary { background: white; border: 1px solid #e2d6c8; border-radius: 10px; padding: 18px; margin-bottom: 22px; }
        .cart-summary h4 { color: #4b2e1f; margin-bottom: 12px; font-size: 18px; }
        .cart-empty { color: #777; font-size: 15px; text-align: center; padding: 10px 0; }
        .cart-empty a { color: #6f4e37; font-weight: bold; }
        .cart-item { display: flex; justify-content: space-between; align-items: center; gap: 10px; padding: 10px 0; border-bottom: 1px solid #eee; }
        .cart-item:last-of-type { border-bottom: none; }
        .cart-item-info { flex: 1; }
        .cart-item-name { font-weight: bold; color: #333; }
        .cart-item-price { font-size: 13px; color: #666; }
        .cart-qty-controls { display: flex; align-items: center; gap: 6px; }
        .qty-btn { width: 26px; height: 26px; border: 1px solid #ccc; background: #f8f3ed; color: #4b2e1f; font-weight: bold; border-radius: 4px; cursor: pointer; }
        .qty-btn:hover { background: #6f4e37; color: white; border-color: #6f4e37; }
        .remove-btn { background: transparent; border: none; color: #c0392b; font-size: 13px; font-weight: bold; cursor: pointer; margin-left: 4px; }
        .cart-total-row { display: flex; justify-content: space-between; align-items: center; border-top: 2px solid #e2d6c8; margin-top: 12px; padding-top: 12px; font-size: 18px; font-weight: bold; color: #4b2e1f; }

        .form-message { margin-top: 14px; padding: 10px 12px; border-radius: 6px; font-size: 14px; display: none; }
        .form-message.error { display: block; background: #fdecea; color: #b71c1c; border: 1px solid #f5c6cb; }
        .form-message.success { display: block; background: #eaf7ed; color: #168a25; border: 1px solid #b7e4c7; }

        .logged-in-panel { text-align: center; }
        .logged-in-panel p { margin-bottom: 18px; color: #4b2e1f; font-size: 16px; line-height: 1.5; }
        .logout-btn { background: #c0392b; }
        .logout-btn:hover { background: #962d22; }

        .order-receipt { display: none; margin-top: 20px; background: white; border: 2px solid #168a25; border-radius: 10px; padding: 20px; }
        .order-receipt h4 { color: #168a25; margin-bottom: 10px; font-size: 20px; }
        .order-receipt p { margin: 6px 0; color: #444; font-size: 15px; }

        .toast { position: fixed; bottom: 24px; right: 24px; background: #4b2e1f; color: white; padding: 13px 20px; border-radius: 8px; box-shadow: 0 6px 20px rgba(0,0,0,0.25); font-size: 15px; opacity: 0; transform: translateY(15px); pointer-events: none; transition: opacity 0.25s, transform 0.25s; z-index: 2000; }
        .toast.show { opacity: 1; transform: translateY(0); pointer-events: auto; }
        .toast a { color: #ffd700; font-weight: bold; margin-left: 8px; text-decoration: underline; }

        /* ================= SEPARATE PAGES (NAVIGATION) ================= */
        .page { display: none; min-height: 55vh; }
        .page.active { display: block; animation: pageIn 0.45s ease; }
        .hero.page { min-height: 0; }
        .hero.page.active { display: flex; }
        @keyframes pageIn {
            from { opacity: 0; transform: translateY(16px); }
            to   { opacity: 1; transform: none; }
        }

        /* ================= THEME TOGGLE ================= */
        .theme-toggle {
            background: rgba(255,255,255,0.12);
            border: 1px solid rgba(255,255,255,0.35);
            color: white;
            width: 38px; height: 38px;
            border-radius: 50%;
            font-size: 18px;
            cursor: pointer;
            margin-left: 12px;
            vertical-align: middle;
            transition: 0.3s;
        }
        .theme-toggle:hover { background: rgba(255,255,255,0.28); transform: rotate(20deg) scale(1.08); }

        body, header, nav, .card, .about, .feature, .login-section, .login-box,
        .payment-section, .payment-box, .payment-method, .cart-summary,
        .contact, footer, .filter-btn, .menu-search, .order-receipt {
            transition: background-color 0.35s ease, color 0.35s ease, border-color 0.35s ease, box-shadow 0.35s ease;
        }

        /* ================= CARD: CURSOR FOLLOW + POP OUT ================= */
        .card {
            position: relative;
            transition: transform 0.35s cubic-bezier(.2,.8,.2,1), box-shadow 0.35s ease,
                        opacity 0.3s ease, filter 0.3s ease, background-color 0.35s ease;
            will-change: transform;
        }
        .card::after {
            content: "";
            position: absolute; inset: 0;
            border-radius: inherit;
            pointer-events: none;
            opacity: 0;
            transition: opacity 0.3s ease;
            background: radial-gradient(circle at var(--mx, 50%) var(--my, 50%),
                        rgba(255,255,255,0.35), transparent 55%);
        }
        .card.is-hovered {
            transform: perspective(900px) rotateX(var(--rx, 0deg)) rotateY(var(--ry, 0deg)) scale(1.12);
            box-shadow: 0 28px 55px rgba(0,0,0,0.38);
            z-index: 20;
            transition: transform 0.08s linear, box-shadow 0.3s ease, opacity 0.3s ease, filter 0.3s ease;
        }
        .card.is-hovered::after { opacity: 1; }
        .card.is-hovered img { transform: translateZ(25px); box-shadow: 0 10px 22px rgba(0,0,0,0.3); }
        .card img { transition: transform 0.3s ease, box-shadow 0.3s ease; }
        .menu-items.has-hover .card:not(.is-hovered) { opacity: 0.55; filter: blur(1.5px); transform: scale(0.96); }

        @media (prefers-reduced-motion: reduce) {
            .card.is-hovered { transform: scale(1.05); }
            .page.active { animation: none; }
        }

        /* ================= DARK MODE ================= */
        html[data-theme="dark"] { color-scheme: dark; }
        [data-theme="dark"] body { background: #16110d; color: #eadfd2; }
        [data-theme="dark"] header { background: #3b2a1d; }
        [data-theme="dark"] nav { background: #241812; }
        [data-theme="dark"] nav a:hover,
        [data-theme="dark"] nav a.active { color: #ffd166; }

        [data-theme="dark"] .section-title,
        [data-theme="dark"] .card h3,
        [data-theme="dark"] .feature h3,
        [data-theme="dark"] .login-box h2,
        [data-theme="dark"] .payment-box h3 { color: #e8b988; }
        [data-theme="dark"] .section-subtitle { color: #a8998a; }
        [data-theme="dark"] .menu-category { color: #d9c3ab; }

        [data-theme="dark"] .card,
        [data-theme="dark"] .login-box,
        [data-theme="dark"] .cart-summary,
        [data-theme="dark"] .order-receipt,
        [data-theme="dark"] .payment-method { background: #251c16; }
        [data-theme="dark"] .card { box-shadow: 0 3px 15px rgba(0,0,0,0.55); }
        [data-theme="dark"] .card.is-hovered { box-shadow: 0 28px 55px rgba(0,0,0,0.75); }
        [data-theme="dark"] .card p { color: #b9ab9c; }
        [data-theme="dark"] .price { color: #4cc760 !important; }

        [data-theme="dark"] .about,
        [data-theme="dark"] .payment-section { background: #1d1611; }
        [data-theme="dark"] .about p { color: #c4b7a8; }
        [data-theme="dark"] .feature,
        [data-theme="dark"] .payment-box { background: #2b2019; }
        [data-theme="dark"] .login-section { background: #16110d; }
        [data-theme="dark"] .login-box,
        [data-theme="dark"] .payment-box { box-shadow: 0 4px 18px rgba(0,0,0,0.6); }

        [data-theme="dark"] .input-group label,
        [data-theme="dark"] .payment-input label,
        [data-theme="dark"] .logged-in-panel p,
        [data-theme="dark"] .cart-summary h4,
        [data-theme="dark"] .cart-total-row { color: #e3cfb8; }

        [data-theme="dark"] .input-group input,
        [data-theme="dark"] .payment-input input,
        [data-theme="dark"] .menu-search { background: #1a130f; color: #f1e7da; border-color: #5a4838; }
        [data-theme="dark"] input::placeholder { color: #8d7e70; }

        [data-theme="dark"] .payment-method { border-color: #4a3a2d; color: #eadfd2; }
        [data-theme="dark"] .payment-method:hover { border-color: #e8b988; }

        [data-theme="dark"] .filter-btn { background: #251c16; color: #e8b988; border-color: #8a6a4d; }
        [data-theme="dark"] .filter-btn:hover,
        [data-theme="dark"] .filter-btn.active { background: #a9744a; color: white; border-color: #a9744a; }

        [data-theme="dark"] .no-results,
        [data-theme="dark"] .cart-empty a { color: #e8b988; }
        [data-theme="dark"] .cart-empty { color: #a8998a; }
        [data-theme="dark"] .cart-summary { border-color: #4a3a2d; }
        [data-theme="dark"] .cart-item { border-bottom-color: #3a2d23; }
        [data-theme="dark"] .cart-item-name { color: #eadfd2; }
        [data-theme="dark"] .cart-item-price { color: #a8998a; }
        [data-theme="dark"] .cart-total-row { border-top-color: #4a3a2d; }
        [data-theme="dark"] .qty-btn { background: #342920; color: #eadfd2; border-color: #5a4838; }
        [data-theme="dark"] .qty-btn:hover { background: #a9744a; border-color: #a9744a; }
        [data-theme="dark"] .remove-btn { color: #ff7b6b; }

        [data-theme="dark"] .order-receipt p { color: #cfc2b3; }
        [data-theme="dark"] .form-message.error { background: #3a1d1b; color: #ff9d94; border-color: #6b2f2b; }
        [data-theme="dark"] .form-message.success { background: #17301d; color: #6fdc86; border-color: #2c5a37; }

        [data-theme="dark"] .login-btn,
        [data-theme="dark"] .order-btn { background: #a9744a; }
        [data-theme="dark"] .login-btn:hover,
        [data-theme="dark"] .order-btn:hover { background: #8a5c38; }
        [data-theme="dark"] .logout-btn { background: #c0392b; }
        [data-theme="dark"] .order-btn.added { background: #168a25; }

        [data-theme="dark"] .contact { background: #3b2a1d; }
        [data-theme="dark"] footer { background: #241812; }
        [data-theme="dark"] .toast { background: #3b2a1d; border: 1px solid #5a4838; }

        [data-theme="dark"] .hero {
            background: linear-gradient(rgba(0,0,0,0.62), rgba(0,0,0,0.62)),
                url("https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=1200") no-repeat center;
            background-size: cover;
        }
    </style>
</head>

<body>

<!-- ================= HEADER ================= -->
<header id="home">
    <h1>☕ My Cafe</h1>
    <p>Fresh Coffee • Delicious Food • Cozy Atmosphere</p>
</header>

<!-- ================= NAVIGATION ================= -->
<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#about">About</a>
    <a href="#login" id="nav-login">Login</a>
    <a href="#payment">Payment <span class="cart-badge" id="cart-count">0</span></a>
    <a href="#contact">Contact</a>
    <button type="button" class="theme-toggle" id="theme-toggle" aria-label="Switch to dark mode" title="Light / Dark mode">🌙</button>
</nav>

<!-- ================= HERO (HOME PAGE) ================= -->
<section class="hero page" data-page="home">
    <div class="hero-content">
        <h2>Welcome to My Cafe</h2>
        <p>Taste the happiness in every cup and every bite.</p>
        <a href="#menu" class="hero-btn">Explore Our Menu</a>
    </div>
</section>

<!-- ================= MENU ================= -->
<section class="menu page" id="menu" data-page="menu">

    <h2 class="section-title">Our Menu</h2>
    <p class="section-subtitle">Freshly prepared with love and served with a smile.</p>

    <div class="menu-controls">
        <div class="filter-buttons">
            <button type="button" class="filter-btn active" data-filter="all">All</button>
            <button type="button" class="filter-btn" data-filter="coffee">Coffee &amp; Beverages</button>
            <button type="button" class="filter-btn" data-filter="snacks">Snacks &amp; Fast Food</button>
            <button type="button" class="filter-btn" data-filter="desserts">Desserts</button>
        </div>
        <input type="text" id="menu-search" class="menu-search" placeholder="Search coffee, snacks, desserts...">
    </div>

    <p class="no-results" id="no-results">No menu items match your search.</p>

    <!-- COFFEE -->
    <h3 class="menu-category" data-category="coffee">☕ Coffee & Beverages</h3>

    <div class="menu-items" data-category="coffee">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1511920170033-f8396924c348?w=400" alt="Cappuccino">
            <h3>Cappuccino</h3>
            <p>Fresh hot coffee with creamy milk foam.</p>
            <p class="price">₹199</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=400" alt="Cafe Latte">
            <h3>Cafe Latte</h3>
            <p>Smooth espresso with steamed milk.</p>
            <p class="price">₹299</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=400" alt="Espresso">
            <h3>Espresso</h3>
            <p>Strong and rich classic Italian coffee.</p>
            <p class="price">₹149</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1578314675249-a6910f80cc4e?w=400" alt="Mocha">
            <h3>Chocolate Mocha</h3>
            <p>Espresso blended with chocolate and milk.</p>
            <p class="price">₹249</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=400" alt="Cold Coffee">
            <h3>Cold Coffee</h3>
            <p>Chilled creamy coffee topped with chocolate.</p>
            <p class="price">₹229</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1594631252845-29fc4cc8cde9?w=400" alt="Tea">
            <h3>Masala Tea</h3>
            <p>Traditional Indian tea with aromatic spices.</p>
            <p class="price">₹99</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

    </div>

    <!-- FAST FOOD -->
    <h3 class="menu-category" data-category="snacks">🍔 Snacks & Fast Food</h3>

    <div class="menu-items" data-category="snacks">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1528735602780-2552fd46c7af?w=400" alt="Sandwich">
            <h3>Grilled Sandwich</h3>
            <p>Crispy grilled sandwich filled with fresh vegetables.</p>
            <p class="price">₹199</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400" alt="Burger">
            <h3>Classic Burger</h3>
            <p>Juicy burger with fresh vegetables and special sauce.</p>
            <p class="price">₹249</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=400" alt="Pizza">
            <h3>Cheese Pizza</h3>
            <p>Hot pizza loaded with delicious melted cheese.</p>
            <p class="price">₹349</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=400" alt="French Fries">
            <h3>French Fries</h3>
            <p>Crispy golden fries served with special dip.</p>
            <p class="price">₹149</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1555949258-eb67b1ef0ceb?w=400" alt="Pasta">
            <h3>White Sauce Pasta</h3>
            <p>Creamy pasta prepared with herbs and cheese.</p>
            <p class="price">₹299</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=400" alt="Samosa">
            <h3>Cheese Samosa</h3>
            <p>Crispy samosa filled with spicy cheese mixture.</p>
            <p class="price">₹129</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

    </div>

    <!-- DESSERTS -->
    <h3 class="menu-category" data-category="desserts">🍰 Desserts</h3>

    <div class="menu-items" data-category="desserts">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1551024601-bec78aea704b?w=400" alt="Chocolate Cake">
            <h3>Chocolate Cake</h3>
            <p>Rich and delicious chocolate dessert.</p>
            <p class="price">₹399</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1559620192-032c4bc4674e?w=400" alt="Cheesecake">
            <h3>Cheesecake</h3>
            <p>Creamy cheesecake with a delicious topping.</p>
            <p class="price">₹349</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1569864358642-9d1684040f43?w=400" alt="Brownie">
            <h3>Chocolate Brownie</h3>
            <p>Soft, warm brownie filled with chocolate.</p>
            <p class="price">₹199</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=400" alt="Cake">
            <h3>Red Velvet Cake</h3>
            <p>Soft red velvet cake with creamy frosting.</p>
            <p class="price">₹399</p>
            <a href="#payment" class="order-btn">Order Now</a>
        </div>

    </div>

</section>

<!-- ================= ABOUT ================= -->
<section class="about page" id="about" data-page="about">
    <div class="about-content">
        <h2 class="section-title">About Us</h2>
        <br>
        <p>
            My Cafe serves freshly brewed coffee, tasty snacks,
            delicious food and amazing desserts. Our mission is to
            provide a relaxing place where friends and families can
            enjoy quality food and beverages.
        </p>

        <div class="features">
            <div class="feature">
                <h3>☕ Fresh Coffee</h3>
                <p>Freshly brewed coffee every day.</p>
            </div>
            <div class="feature">
                <h3>🍔 Tasty Food</h3>
                <p>Delicious cafe food prepared fresh.</p>
            </div>
            <div class="feature">
                <h3>❤️ Cozy Place</h3>
                <p>Comfortable atmosphere for everyone.</p>
            </div>
        </div>
    </div>
</section>

<!-- ================= LOGIN ================= -->
<section class="login-section page" id="login" data-page="login">

    <h2 class="section-title">Customer Login</h2>
    <p class="section-subtitle">Login to place your order.</p>

    <div class="login-box">
        <h2>Welcome Back ☕</h2>

        <form id="login-form" novalidate>
            <div class="input-group">
                <label for="login-email">Email Address</label>
                <input id="login-email" type="email" placeholder="Enter your email" required>
            </div>

            <div class="input-group">
                <label for="login-password">Password</label>
                <input id="login-password" type="password" placeholder="Enter your password" required>
            </div>

            <button class="login-btn" type="submit">Login</button>

            <div class="form-message" id="login-message" role="alert"></div>
        </form>

        <div class="logged-in-panel" id="logged-in-panel" style="display: none;">
            <p id="welcome-user-text"></p>
            <button type="button" class="login-btn logout-btn" id="logout-btn">Logout</button>
        </div>
    </div>
</section>

<!-- ================= PAYMENT ================= -->
<section class="payment-section page" id="payment" data-page="payment">

    <h2 class="section-title">Payment</h2>
    <p class="section-subtitle">Choose your preferred payment method.</p>

    <div class="payment-box">
        <h3>Complete Your Order 💳</h3>

        <div class="cart-summary" id="cart-summary">
            <h4>Your Order Summary</h4>
            <div id="cart-items-container"></div>
        </div>

        <div class="payment-input">
            <label for="customer-name">Customer Name</label>
            <input id="customer-name" type="text" placeholder="Enter your name">
        </div>

        <div class="payment-input">
            <label for="customer-mobile">Mobile Number</label>
            <input id="customer-mobile" type="tel" placeholder="Enter 10-digit mobile number" maxlength="10">
        </div>

        <div class="payment-input">
            <label for="customer-address">Delivery Address</label>
            <input id="customer-address" type="text" placeholder="Enter your address">
        </div>

        <br>

        <label class="payment-method">
            <input type="radio" name="payment" value="UPI Payment" checked>
            UPI Payment
        </label>

        <label class="payment-method">
            <input type="radio" name="payment" value="Credit / Debit Card">
            Credit / Debit Card
        </label>

        <label class="payment-method">
            <input type="radio" name="payment" value="Cash on Delivery">
            Cash on Delivery
        </label>

        <div class="payment-input" id="payment-details-group">
            <label for="payment-details" id="payment-details-label">UPI ID</label>
            <input id="payment-details" type="text" placeholder="e.g. name@upi">
        </div>

        <button class="pay-btn" id="pay-btn" type="button">Pay Now</button>

        <div class="form-message" id="payment-message" role="alert"></div>

        <div class="order-receipt" id="order-receipt"></div>
    </div>
</section>

<!-- ================= CONTACT ================= -->
<section class="contact page" id="contact" data-page="contact">
    <h2>Contact Us</h2>
    <p>📍 Near Rajhansh Cinema, in front of Siddhivinayak Temple, Adajan (Pal), Surat</p>
    <p>📞 +91 9724955855</p>
    <p>✉ mycafe@email.com</p>
</section>

<!-- ================= FOOTER ================= -->
<footer>
    <p>&copy; 2026 My Cafe. All Rights Reserved.</p>
</footer>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
    (function () {
        const STORAGE_KEYS = {
            cart: "myCafeCart",
            user: "myCafeUser"
        };

        let cart = loadStorage(STORAGE_KEYS.cart, []);
        let currentUser = loadStorage(STORAGE_KEYS.user, null);
        let activeCategory = "all";
        let toastTimer = null;

        // DOM references
        const navLinks = document.querySelectorAll("nav a");
        const filterButtons = document.querySelectorAll(".filter-btn");
        const searchInput = document.getElementById("menu-search");
        const noResultsMsg = document.getElementById("no-results");
        const menuCategories = document.querySelectorAll(".menu-category");
        const menuGroups = document.querySelectorAll(".menu-items");

        const cartCountEl = document.getElementById("cart-count");
        const cartContainer = document.getElementById("cart-items-container");
        const toastEl = document.getElementById("toast");

        const navLoginLink = document.getElementById("nav-login");
        const loginForm = document.getElementById("login-form");
        const loginEmailInput = document.getElementById("login-email");
        const loginPasswordInput = document.getElementById("login-password");
        const loginMessageEl = document.getElementById("login-message");
        const loggedInPanel = document.getElementById("logged-in-panel");
        const welcomeUserText = document.getElementById("welcome-user-text");
        const logoutBtn = document.getElementById("logout-btn");

        const customerNameInput = document.getElementById("customer-name");
        const customerMobileInput = document.getElementById("customer-mobile");
        const customerAddressInput = document.getElementById("customer-address");
        const paymentRadios = document.querySelectorAll('input[name="payment"]');
        const paymentDetailsGroup = document.getElementById("payment-details-group");
        const paymentDetailsLabel = document.getElementById("payment-details-label");
        const paymentDetailsInput = document.getElementById("payment-details");
        const payBtn = document.getElementById("pay-btn");
        const paymentMessageEl = document.getElementById("payment-message");
        const orderReceiptEl = document.getElementById("order-receipt");

        function loadStorage(key, fallback) {
            try {
                const raw = localStorage.getItem(key);
                return raw ? JSON.parse(raw) : fallback;
            } catch (err) {
                return fallback;
            }
        }

        function saveStorage(key, value) {
            try {
                if (value === null) {
                    localStorage.removeItem(key);
                } else {
                    localStorage.setItem(key, JSON.stringify(value));
                }
            } catch (err) {
                // Ignore storage errors in restricted environments
            }
        }

        function showMessage(el, text, type) {
            el.textContent = text;
            el.className = "form-message " + type;
        }

        function clearMessage(el) {
            el.textContent = "";
            el.className = "form-message";
        }

        function showToast(message, linkHref, linkText) {
            toastEl.textContent = message;
            if (linkHref && linkText) {
                const link = document.createElement("a");
                link.href = linkHref;
                link.textContent = linkText;
                toastEl.appendChild(link);
            }
            toastEl.classList.add("show");
            clearTimeout(toastTimer);
            toastTimer = setTimeout(function () {
                toastEl.classList.remove("show");
            }, 2800);
        }

        // ================= SEPARATE PAGE NAVIGATION =================

        const pages = document.querySelectorAll(".page");
        const validPages = Array.prototype.map.call(pages, function (p) {
            return p.getAttribute("data-page");
        });

        function showPage(id) {
            if (validPages.indexOf(id) === -1) {
                id = "home";
            }

            pages.forEach(function (page) {
                page.classList.toggle("active", page.getAttribute("data-page") === id);
            });

            navLinks.forEach(function (link) {
                const href = link.getAttribute("href");
                if (href && href.charAt(0) === "#") {
                    link.classList.toggle("active", href.slice(1) === id);
                }
            });

            window.scrollTo(0, 0);
        }

        function getPageFromHash() {
            return location.hash.slice(1) || "home";
        }

        // every in-page link (nav, buttons, toast, cart link) opens its own page
        document.addEventListener("click", function (event) {
            const link = event.target.closest('a[href^="#"]');
            if (!link) {
                return;
            }
            const id = link.getAttribute("href").slice(1);
            if (!id) {
                return;
            }
            event.preventDefault();
            if (getPageFromHash() === id) {
                showPage(id);
            } else {
                location.hash = id;
            }
        });

        window.addEventListener("hashchange", function () {
            showPage(getPageFromHash());
        });

        showPage(getPageFromHash());

        // ================= LIGHT / DARK MODE =================

        const themeBtn = document.getElementById("theme-toggle");

        function applyTheme(theme) {
            document.documentElement.setAttribute("data-theme", theme);
            themeBtn.textContent = theme === "dark" ? "☀️" : "🌙";
            themeBtn.setAttribute("aria-label", theme === "dark" ? "Switch to light mode" : "Switch to dark mode");
        }

        applyTheme(document.documentElement.getAttribute("data-theme") || "light");

        themeBtn.addEventListener("click", function () {
            const next = document.documentElement.getAttribute("data-theme") === "dark" ? "light" : "dark";
            applyTheme(next);
            saveStorage("myCafeTheme", next);
        });

        // ================= CARD: CURSOR FOLLOW + POP OUT =================

        if (window.matchMedia("(hover: hover) and (pointer: fine)").matches) {
            document.querySelectorAll(".card").forEach(function (card) {
                const group = card.closest(".menu-items");

                card.addEventListener("mouseenter", function () {
                    card.classList.add("is-hovered");
                    if (group) { group.classList.add("has-hover"); }
                });

                card.addEventListener("mousemove", function (event) {
                    const rect = card.getBoundingClientRect();
                    const x = (event.clientX - rect.left) / rect.width;
                    const y = (event.clientY - rect.top) / rect.height;
                    card.style.setProperty("--ry", ((x - 0.5) * 16).toFixed(2) + "deg");
                    card.style.setProperty("--rx", ((0.5 - y) * 16).toFixed(2) + "deg");
                    card.style.setProperty("--mx", (x * 100).toFixed(1) + "%");
                    card.style.setProperty("--my", (y * 100).toFixed(1) + "%");
                });

                card.addEventListener("mouseleave", function () {
                    card.classList.remove("is-hovered");
                    card.style.removeProperty("--rx");
                    card.style.removeProperty("--ry");
                    if (group) { group.classList.remove("has-hover"); }
                });
            });
        }

        // ================= MENU FILTER & SEARCH =================

        function filterMenu() {
            const query = searchInput.value.trim().toLowerCase();
            let totalVisible = 0;

            menuGroups.forEach(function (group, index) {
                const category = group.getAttribute("data-category");
                const heading = menuCategories[index];
                const matchesCategory = activeCategory === "all" || category === activeCategory;
                let groupVisibleCount = 0;

                const cards = group.querySelectorAll(".card");
                cards.forEach(function (card) {
                    const name = card.querySelector("h3").textContent.toLowerCase();
                    const desc = card.querySelector("p:not(.price)").textContent.toLowerCase();
                    const matchesSearch = !query || name.includes(query) || desc.includes(query);
                    const shouldShow = matchesCategory && matchesSearch;

                    card.style.display = shouldShow ? "" : "none";
                    if (shouldShow) {
                        groupVisibleCount++;
                        totalVisible++;
                    }
                });

                const showGroup = matchesCategory && groupVisibleCount > 0;
                group.style.display = showGroup ? "" : "none";
                if (heading) {
                    heading.style.display = showGroup ? "" : "none";
                }
            });

            noResultsMsg.style.display = totalVisible === 0 ? "block" : "none";
        }

        filterButtons.forEach(function (btn) {
            btn.addEventListener("click", function () {
                filterButtons.forEach(function (b) {
                    b.classList.remove("active");
                });
                btn.classList.add("active");
                activeCategory = btn.getAttribute("data-filter");
                filterMenu();
            });
        });

        searchInput.addEventListener("input", filterMenu);

        // ================= SHOPPING CART =================

        function getCartCount() {
            return cart.reduce(function (sum, item) {
                return sum + item.qty;
            }, 0);
        }

        function getCartTotal() {
            return cart.reduce(function (sum, item) {
                return sum + item.price * item.qty;
            }, 0);
        }

        function renderCart() {
            cartCountEl.textContent = getCartCount();
            cartContainer.innerHTML = "";

            if (cart.length === 0) {
                payBtn.textContent = "Pay Now";
                const emptyDiv = document.createElement("div");
                emptyDiv.className = "cart-empty";
                emptyDiv.textContent = "Your cart is empty. ";
                const menuLink = document.createElement("a");
                menuLink.href = "#menu";
                menuLink.textContent = "Browse Menu";
                emptyDiv.appendChild(menuLink);
                cartContainer.appendChild(emptyDiv);
                return;
            }

            cart.forEach(function (item, index) {
                const row = document.createElement("div");
                row.className = "cart-item";

                const info = document.createElement("div");
                info.className = "cart-item-info";

                const nameEl = document.createElement("div");
                nameEl.className = "cart-item-name";
                nameEl.textContent = item.name;

                const priceEl = document.createElement("div");
                priceEl.className = "cart-item-price";
                priceEl.textContent = "₹" + item.price + " × " + item.qty + " = ₹" + (item.price * item.qty);

                info.appendChild(nameEl);
                info.appendChild(priceEl);

                const controls = document.createElement("div");
                controls.className = "cart-qty-controls";

                const decBtn = document.createElement("button");
                decBtn.type = "button";
                decBtn.className = "qty-btn";
                decBtn.textContent = "-";
                decBtn.setAttribute("aria-label", "Decrease quantity of " + item.name);
                decBtn.addEventListener("click", function () {
                    updateItemQty(index, -1);
                });

                const qtyLabel = document.createElement("span");
                qtyLabel.textContent = item.qty;

                const incBtn = document.createElement("button");
                incBtn.type = "button";
                incBtn.className = "qty-btn";
                incBtn.textContent = "+";
                incBtn.setAttribute("aria-label", "Increase quantity of " + item.name);
                incBtn.addEventListener("click", function () {
                    updateItemQty(index, 1);
                });

                const removeBtn = document.createElement("button");
                removeBtn.type = "button";
                removeBtn.className = "remove-btn";
                removeBtn.textContent = "Remove";
                removeBtn.addEventListener("click", function () {
                    cart.splice(index, 1);
                    saveStorage(STORAGE_KEYS.cart, cart);
                    renderCart();
                });

                controls.appendChild(decBtn);
                controls.appendChild(qtyLabel);
                controls.appendChild(incBtn);
                controls.appendChild(removeBtn);

                row.appendChild(info);
                row.appendChild(controls);
                cartContainer.appendChild(row);
            });

            const totalRow = document.createElement("div");
            totalRow.className = "cart-total-row";

            const totalLabel = document.createElement("span");
            totalLabel.textContent = "Total Amount";

            const totalValue = document.createElement("span");
            totalValue.textContent = "₹" + getCartTotal();

            totalRow.appendChild(totalLabel);
            totalRow.appendChild(totalValue);
            cartContainer.appendChild(totalRow);

            payBtn.textContent = "Pay Now (₹" + getCartTotal() + ")";
        }

        function resetPayButton() {
            if (cart.length === 0) {
                payBtn.textContent = "Pay Now";
            }
        }

        function updateItemQty(index, delta) {
            cart[index].qty += delta;
            if (cart[index].qty <= 0) {
                cart.splice(index, 1);
            }
            saveStorage(STORAGE_KEYS.cart, cart);
            renderCart();
        }

        function addToCart(name, price) {
            const existing = cart.find(function (item) {
                return item.name === name;
            });
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ name: name, price: price, qty: 1 });
            }
            saveStorage(STORAGE_KEYS.cart, cart);
            renderCart();
            clearMessage(paymentMessageEl);
        }

        document.querySelectorAll(".card .order-btn").forEach(function (btn) {
            btn.addEventListener("click", function (event) {
                event.preventDefault();
                const card = btn.closest(".card");
                const name = card.querySelector("h3").textContent.trim();
                const priceText = card.querySelector(".price").textContent;
                const price = parseInt(priceText.replace(/[^\d]/g, ""), 10) || 0;

                addToCart(name, price);

                const originalText = "Order Now";
                btn.textContent = "Added ✓";
                btn.classList.add("added");
                setTimeout(function () {
                    btn.textContent = originalText;
                    btn.classList.remove("added");
                }, 1000);

                showToast(name + " added to cart!", "#payment", "Go to Payment");
            });
        });

        renderCart();

        // ================= CUSTOMER LOGIN =================

        function renderAuthState() {
            if (currentUser) {
                loginForm.style.display = "none";
                loggedInPanel.style.display = "block";
                welcomeUserText.textContent = "Signed in as " + currentUser.email + ". You are ready to place your order!";
                navLoginLink.textContent = "Hi, " + currentUser.name;
                if (!customerNameInput.value.trim()) {
                    customerNameInput.value = currentUser.name;
                }
            } else {
                loginForm.style.display = "block";
                loggedInPanel.style.display = "none";
                navLoginLink.textContent = "Login";
            }
        }

        loginForm.addEventListener("submit", function (event) {
            event.preventDefault();
            const email = loginEmailInput.value.trim();
            const password = loginPasswordInput.value;

            if (!email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
                showMessage(loginMessageEl, "Please enter a valid email address.", "error");
                return;
            }

            if (password.length < 4) {
                showMessage(loginMessageEl, "Password must be at least 4 characters long.", "error");
                return;
            }

            const rawName = email.split("@")[0].replace(/[._-]+/g, " ").trim() || "Guest";
            const displayName = rawName.charAt(0).toUpperCase() + rawName.slice(1);

            currentUser = { email: email, name: displayName };
            saveStorage(STORAGE_KEYS.user, currentUser);
            clearMessage(loginMessageEl);
            loginForm.reset();
            renderAuthState();
            showToast("Logged in as " + displayName + "!");
        });

        logoutBtn.addEventListener("click", function () {
            currentUser = null;
            saveStorage(STORAGE_KEYS.user, null);
            renderAuthState();
            showToast("You have been logged out.");
        });

        renderAuthState();

        // ================= PAYMENT HANDLING =================

        function updatePaymentFields() {
            const selected = document.querySelector('input[name="payment"]:checked');
            const method = selected ? selected.value : "UPI Payment";

            if (method === "Cash on Delivery") {
                paymentDetailsGroup.style.display = "none";
                paymentDetailsInput.value = "";
            } else if (method === "Credit / Debit Card") {
                paymentDetailsGroup.style.display = "block";
                paymentDetailsLabel.textContent = "Card Number";
                paymentDetailsInput.placeholder = "Enter 16-digit card number";
            } else {
                paymentDetailsGroup.style.display = "block";
                paymentDetailsLabel.textContent = "UPI ID";
                paymentDetailsInput.placeholder = "e.g. name@upi";
            }
        }

        paymentRadios.forEach(function (radio) {
            radio.addEventListener("change", updatePaymentFields);
        });
        updatePaymentFields();

        payBtn.addEventListener("click", function () {
            clearMessage(paymentMessageEl);
            orderReceiptEl.style.display = "none";

            if (cart.length === 0) {
                showMessage(paymentMessageEl, "Your cart is empty. Please add at least one item from the menu.", "error");
                return;
            }

            const name = customerNameInput.value.trim();
            const mobile = customerMobileInput.value.trim();
            const address = customerAddressInput.value.trim();
            const selectedMethod = document.querySelector('input[name="payment"]:checked').value;
            const paymentDetail = paymentDetailsInput.value.trim();

            if (!name) {
                showMessage(paymentMessageEl, "Please enter your name.", "error");
                customerNameInput.focus();
                return;
            }

            if (!/^\d{10}$/.test(mobile)) {
                showMessage(paymentMessageEl, "Please enter a valid 10-digit mobile number.", "error");
                customerMobileInput.focus();
                return;
            }

            if (address.length < 5) {
                showMessage(paymentMessageEl, "Please enter a complete delivery address.", "error");
                customerAddressInput.focus();
                return;
            }

            if (selectedMethod === "UPI Payment" && !/^[\w.-]+@[\w.-]+$/.test(paymentDetail)) {
                showMessage(paymentMessageEl, "Please enter a valid UPI ID (e.g. name@upi).", "error");
                paymentDetailsInput.focus();
                return;
            }

            if (selectedMethod === "Credit / Debit Card") {
                const digitsOnly = paymentDetail.replace(/[\s-]/g, "");
                if (!/^\d{12,19}$/.test(digitsOnly)) {
                    showMessage(paymentMessageEl, "Please enter a valid card number (12-19 digits).", "error");
                    paymentDetailsInput.focus();
                    return;
                }
            }

            const orderId = "MC-" + Math.floor(100000 + Math.random() * 900000);
            const totalPaid = getCartTotal();
            const itemsSummary = cart.map(function (item) {
                return item.name + " × " + item.qty;
            }).join(", ");

            orderReceiptEl.innerHTML = "";
            const heading = document.createElement("h4");
            heading.textContent = "Order Confirmed! 🎉";

            const lines = [
                "Order ID: " + orderId,
                "Customer: " + name + " (" + mobile + ")",
                "Items: " + itemsSummary,
                "Total Amount: ₹" + totalPaid,
                "Payment Method: " + selectedMethod,
                "Delivery Address: " + address
            ];

            orderReceiptEl.appendChild(heading);
            lines.forEach(function (line) {
                const p = document.createElement("p");
                p.textContent = line;
                orderReceiptEl.appendChild(p);
            });

            orderReceiptEl.style.display = "block";
            showMessage(paymentMessageEl, "Thank you! Your order has been placed.", "success");

            cart = [];
            saveStorage(STORAGE_KEYS.cart, cart);
            renderCart();
            paymentDetailsInput.value = "";
            showToast("Order " + orderId + " placed successfully!");
        });
    })();
</script>

</body>
</html>
