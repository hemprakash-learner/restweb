# Ex.07 Restaurant Website

## Date : 02 December 2026
## REG NO : 26016351

## AIM:
To develop a static restaurant website that displays food items and services using HTML and CSS.

## DESIGN STEPS
### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content for Royal Restaurant.

### Step 4:
Choosing the muted green, charcoal, pale grey, and warm beige colour scheme.

### Step 5:
Previewing the pages in a browser.

### Step 6:
Reviewing the HTML and CSS files.

### Step 7:
Publishing the website with GitHub Pages.

## PROGRAM
The complete program is in the files below. It uses plain HTML and CSS with no external libraries or frameworks.


### index.html
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Royal Restaurant is a neighbourhood restaurant serving fresh Mediterranean food in Chennai.">
  <title>Royal Restaurant | Fresh Mediterranean Kitchen</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="site-shell">
    <header class="site-header" id="home">
      <a class="brand" href="index.html" aria-label="Royal Restaurant home">
        <span class="brand-monogram" aria-hidden="true">RR</span>
        <span>ROYAL RESTAURANT</span>
      </a>
      <nav class="main-nav" aria-label="Main navigation"><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
    </header>

    <main>
      <section class="hero" aria-labelledby="hero-title">
        <div class="hero-shade"></div>
        <div class="hero-copy"><h1 id="hero-title">30% Off This Weekend</h1><p>Bring someone you love and share something delicious. Enjoy a little extra sunshine with fresh Mediterranean favourites, made with local ingredients and a generous squeeze of lemon.</p></div>
      </section>

      <section class="home-cards" aria-label="Restaurant highlights">
        <article class="feature-card"><h2>Our New Menu</h2><img src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=900&q=85" alt="Freshly grilled food ready to share"><p>Take a look at our seasonal menu, filled with bright flavours, fresh herbs, and dishes made for passing around the table.</p><a class="card-link" href="menu.html">See our new menu <span>↗</span></a></article>
        <article class="feature-card"><h2>Book a table</h2><img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=900&q=85" alt="Colourful fresh salad on a plate"><p>Make room for a long lunch, a relaxed dinner, or a small celebration. We will have a seat and something lovely waiting.</p><a class="card-link" href="contact.html">Book your table now <span>↗</span></a></article>
        <article class="feature-card hours-card"><h2>Opening Hours</h2><img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=900&q=85" alt="Chef preparing a fresh dish in the kitchen"><p>Good food and a warm welcome, all week long.</p><ul><li>Mon – Fri <span>12 pm – 10 pm</span></li><li>Saturday <span>12 pm – 11 pm</span></li><li>Sunday <span>12 pm – 9 pm</span></li></ul></article>
      </section>

      

      

      
    </main>

    <footer class="site-footer"><a class="footer-mark" href="index.html#home" aria-label="Back to top"><span class="footer-monogram" aria-hidden="true">RR</span></a><span class="footer-rule"></span><p>Designed and Developed by <strong>Hemprakash S</strong></p><small>© 2026 ROYAL RESTAURANT · CHENNAI</small></footer>
  </div>
</body>
</html>
```

### menu.html
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Our New Menu at Royal Restaurant Chennai.">
  <title>Our New Menu | Royal Restaurant</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body><div class="site-shell">
<header class="site-header" id="home">
      <a class="brand" href="index.html" aria-label="Royal Restaurant home">
        <span class="brand-monogram" aria-hidden="true">RR</span>
        <span>ROYAL RESTAURANT</span>
      </a>
      <nav class="main-nav" aria-label="Main navigation"><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
    </header>
<main><div class="inner-page-banner"><p class="eyebrow">FRESH FROM OUR KITCHEN</p><h1>Our New Menu</h1></div><section class="menu-section content-section" id="menu"><div class="section-intro"><p class="eyebrow">FRESH FROM OUR KITCHEN</p><h2>Our New Menu</h2><p>A bright, generous menu inspired by Mediterranean cooking and the best local produce.</p></div><div class="menu-grid">
        <article class="dish"><img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?auto=format&fit=crop&w=700&q=85" alt="Creamy tomato paneer curry"><div><h3>Lemon Herb Paneer</h3><p>Grilled paneer, garden herbs, lemon yoghurt</p><b>₹320</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=700&q=85" alt="Tomato curry served with herbs"><div><h3>Slow Sunday Tomato Curry</h3><p>Tomato, warm spices, cream, flatbread</p><b>₹420</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?auto=format&fit=crop&w=700&q=85" alt="Rice and herbs in a serving bowl"><div><h3>Garden Vegetable Pilaf</h3><p>Fragrant rice, seasonal vegetables, mint</p><b>₹360</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=700&q=85" alt="Fresh green salad with vegetables"><div><h3>Royal House Chopped Salad</h3><p>Crisp greens, cucumber, citrus dressing</p><b>₹280</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=700&q=85" alt="Golden pastry served with sauce"><div><h3>Golden Garden Parcels</h3><p>Flaky pastry, spiced potato, herb dip</p><b>₹180</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?auto=format&fit=crop&w=700&q=85" alt="Vegetable curry finished with herbs"><div><h3>Roasted Pumpkin Bowl</h3><p>Sweet pumpkin, chickpeas, lemon tahini</p><b>₹340</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?auto=format&fit=crop&w=700&q=85" alt="Grilled chicken with vegetables"><div><h3>Charcoal Chicken Skewers</h3><p>Marinated chicken, grilled lemon, greens</p><b>₹390</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1625944525533-473f1a3d54e7?auto=format&fit=crop&w=700&q=85" alt="Golden crisp flatbread with dip"><div><h3>Golden Lemon Flatbread</h3><p>Olive oil, herbs, whipped feta</p><b>₹260</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1604382355076-af4b0eb60143?auto=format&fit=crop&w=700&q=85" alt="Freshly baked savoury flatbread"><div><h3>Market Mushroom Toast</h3><p>Roasted mushrooms, sourdough, parsley</p><b>₹300</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?auto=format&fit=crop&w=700&q=85" alt="Scoops of creamy frozen dessert"><div><h3>Honey Lemon Kulfi</h3><p>Slow-set cream, local honey, pistachio</p><b>₹190</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=700&q=85" alt="Chocolate cake topped with cream"><div><h3>Chocolate Olive Oil Cake</h3><p>Dark cocoa, soft centre, vanilla cream</p><b>₹240</b></div></article>
        <article class="dish"><img src="https://images.unsplash.com/photo-1513558161293-cdaf765edfd7?auto=format&fit=crop&w=700&q=85" alt="Fresh citrus drink with ice"><div><h3>Fresh Lemon Fizz</h3><p>Fresh lemon, mint, sparkling soda</p><b>₹160</b></div></article>
      </div><p class="menu-note">All prices in INR · Please let us know about food allergies before ordering.</p></section></main>
<footer class="site-footer"><a class="footer-mark" href="index.html#home" aria-label="Back to top"><span class="footer-monogram" aria-hidden="true">RR</span></a><span class="footer-rule"></span><p>Designed and Developed by <strong>Hemprakash S</strong></p><small>© 2026 ROYAL RESTAURANT · CHENNAI</small></footer>
</div></body>
</html>
```

### administration.html
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Our Administration at Royal Restaurant Chennai.">
  <title>Our Administration | Royal Restaurant</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body><div class="site-shell">
<header class="site-header" id="home">
      <a class="brand" href="index.html" aria-label="Royal Restaurant home">
        <span class="brand-monogram" aria-hidden="true">RR</span>
        <span>ROYAL RESTAURANT</span>
      </a>
      <nav class="main-nav" aria-label="Main navigation"><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
    </header>
<main><div class="inner-page-banner"><p class="eyebrow">THE PEOPLE WHO MAKE IT SPECIAL</p><h1>Our Administration</h1></div><section class="team-section content-section" id="administration"><div class="section-intro"><p class="eyebrow">THE PEOPLE WHO MAKE IT SPECIAL</p><h2>Our Administration</h2><p>A friendly team that brings care to every plate and every visit.</p></div><div class="team-grid">
        <article class="person"><img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=600&q=85" alt="Portrait of Arjun Menon"><h3>Arjun Menon</h3><p>Restaurant Manager</p></article>
        <article class="person"><img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=600&q=85" alt="Portrait of Meera Iyer"><h3>Meera Iyer</h3><p>Head Chef</p></article>
        <article class="person"><img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&w=600&q=85" alt="Portrait of Karthik Rao"><h3>Karthik Rao</h3><p>Sous Chef</p></article>
        <article class="person"><img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=600&q=85" alt="Portrait of Nisha Thomas"><h3>Nisha Thomas</h3><p>Pastry Chef</p></article>
        <article class="person"><img src="https://images.unsplash.com/photo-1504257432389-52343af06ae3?auto=format&fit=crop&w=600&q=85" alt="Portrait of Dev Shah"><h3>Dev Shah</h3><p>Guest Experience Lead</p></article>
        <article class="person"><img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=600&q=85" alt="Portrait of Ananya Das"><h3>Ananya Das</h3><p>Events Coordinator</p></article>
      </div></section></main>
<footer class="site-footer"><a class="footer-mark" href="index.html#home" aria-label="Back to top"><span class="footer-monogram" aria-hidden="true">RR</span></a><span class="footer-rule"></span><p>Designed and Developed by <strong>Hemprakash S</strong></p><small>© 2026 ROYAL RESTAURANT · CHENNAI</small></footer>
</div></body>
</html>
```

### contact.html
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Contact Us at Royal Restaurant Chennai.">
  <title>Contact Us | Royal Restaurant</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body><div class="site-shell">
<header class="site-header" id="home">
      <a class="brand" href="index.html" aria-label="Royal Restaurant home">
        <span class="brand-monogram" aria-hidden="true">RR</span>
        <span>ROYAL RESTAURANT</span>
      </a>
      <nav class="main-nav" aria-label="Main navigation"><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
    </header>
<main><div class="inner-page-banner"><p class="eyebrow">COME ON IN</p><h1>Contact Us</h1></div><section class="contact-section content-section" id="contact"><div class="section-intro"><p class="eyebrow">COME ON IN</p><h2>Book a table</h2><p>We would love to save you a seat. Reach out to plan your next meal with us.</p></div><div class="contact-grid"><div class="contact-photo" role="img" aria-label="A warmly lit restaurant dining room"></div><div class="contact-details"><h3>Royal Restaurant Chennai</h3><p>24, Olive Street, Alwarpet<br>Chennai, Tamil Nadu 600018<br>India</p><p><strong>Phone</strong><br><a href="tel:+914442001846">+91 44 4200 1846</a></p><p><strong>Email</strong><br><a href="mailto:hello@royalrestaurant.example">hello@royalrestaurant.example</a></p><p><strong>Hours</strong><br>Mon – Fri, 12 pm – 10 pm<br>Saturday, 12 pm – 11 pm<br>Sunday, 12 pm – 9 pm</p></div></div></section></main>
<footer class="site-footer"><a class="footer-mark" href="index.html#home" aria-label="Back to top"><span class="footer-monogram" aria-hidden="true">RR</span></a><span class="footer-rule"></span><p>Designed and Developed by <strong>Hemprakash S</strong></p><small>© 2026 ROYAL RESTAURANT · CHENNAI</small></footer>
</div></body>
</html>
```

### styles.css
```css
:root{--page:#e9edeb;--paper:#f7f8f7;--ink:#242321;--muted:#5a5a54;--green:#455e55;--green-dark:#303130;--sand:#f3e4d3;--lemon:#d9e480;--line:#bfc7c1;--serif:Georgia,'Times New Roman',serif;--sans:Arial,Helvetica,sans-serif}*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:22px}body{margin:0;background:var(--page);color:var(--ink);font-family:var(--serif);font-size:16px;line-height:1.55}.site-shell{width:min(100% - 42px,1420px);margin:0 auto;background:var(--paper);padding:26px clamp(20px,5.3vw,78px) 0}.site-header{display:flex;align-items:center;flex-direction:column}.brand{display:flex;align-items:center;gap:18px;color:var(--green);font-weight:bold;font-size:clamp(25px,3vw,39px);letter-spacing:.2em;line-height:1;text-decoration:none;margin:6px 0 34px}.lemon-mark{width:78px;height:96px;overflow:visible}.lemon-shape{fill:var(--green)}.lemon-leaf{fill:var(--green)}.lemon-vein{fill:none;stroke:var(--page);stroke-width:3;stroke-linecap:round}.main-nav{display:flex;align-items:center;justify-content:space-between;width:100%;min-height:63px;padding:0 clamp(22px,3.4vw,45px);border-radius:22px;background:var(--green-dark);color:white;margin-bottom:32px}.main-nav a{color:inherit;text-decoration:none;font-family:var(--sans);font-weight:bold;font-size:clamp(14px,1.6vw,22px);letter-spacing:.015em;padding:17px 12px;transition:color .18s}.main-nav a:hover{color:var(--lemon)}.hero{position:relative;isolation:isolate;display:flex;align-items:center;min-height:clamp(230px,20vw,315px);overflow:hidden;border-radius:20px;background:#613b1e url('https://images.unsplash.com/photo-1551183053-bf91a1d81141?auto=format&fit=crop&w=2000&q=90') center 54%/cover no-repeat;color:white}.hero-shade{position:absolute;z-index:-1;inset:0;background:linear-gradient(90deg,rgba(28,20,15,.67),rgba(28,20,15,.24) 70%,rgba(28,20,15,.08))}.hero-copy{max-width:940px;padding:28px 22px 28px clamp(24px,3.5vw,48px)}.hero h1{font-size:clamp(30px,3.5vw,47px);line-height:1.1;margin:0 0 40px;font-weight:bold;letter-spacing:-.025em}.hero p{max-width:820px;font-size:clamp(13px,1.12vw,17px);line-height:1.55;font-weight:bold;margin:0}.home-cards{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:22px;margin:22px 0 26px}.feature-card{background:var(--sand);border-radius:22px;padding:24px 22px 25px;display:flex;flex-direction:column;min-width:0}.feature-card h2{font-size:clamp(21px,2vw,30px);line-height:1.2;margin:0 0 22px}.feature-card img{display:block;width:100%;height:clamp(150px,13vw,220px);object-fit:cover;margin-bottom:18px}.feature-card p{font-size:15px;line-height:1.6;margin:0 0 17px}.card-link{display:inline-flex;justify-content:space-between;align-items:center;gap:14px;color:#20201f;font-weight:bold;text-decoration:underline;text-underline-offset:3px;margin-top:auto}.card-link span{color:var(--green);text-decoration:none}.hours-card ul{list-style:none;padding:0 12px;margin:auto 0 0}.hours-card li{display:flex;justify-content:space-between;gap:8px;font-size:14px;border-bottom:1px solid rgba(36,35,33,.16);padding:7px 0}.hours-card li:last-child{border-bottom:0}.content-section{padding:72px 0 60px;border-top:1px solid var(--line)}.section-intro{max-width:700px;margin:0 auto 34px;text-align:center}.eyebrow{text-transform:uppercase;letter-spacing:.18em;font:700 11px/1.4 var(--sans);color:var(--green)}.section-intro h2{font-size:clamp(34px,4vw,48px);line-height:1.1;margin:9px 0 12px}.section-intro>p:last-child{max-width:560px;margin:0 auto;color:var(--muted)}.menu-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px}.dish{background:var(--sand);border-radius:16px;overflow:hidden;display:grid;grid-template-columns:42% 58%;min-height:150px}.dish img{height:100%;width:100%;min-height:150px;object-fit:cover}.dish>div{position:relative;padding:16px 15px 32px}.dish h3{font-size:17px;line-height:1.25;margin:0 0 7px}.dish p{font-size:12px;line-height:1.4;color:var(--muted);margin:0}.dish b{position:absolute;bottom:12px;right:14px;color:var(--green);font-size:14px}.menu-note{text-align:center;color:var(--muted);font:12px var(--sans);margin:23px 0 0}.team-section{background:#eef0ec;margin:0 calc(-1 * clamp(20px,5.3vw,78px));padding-left:clamp(20px,5.3vw,78px);padding-right:clamp(20px,5.3vw,78px)}.team-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:22px}.person{text-align:center;background:var(--sand);border-radius:16px;padding:14px 14px 19px}.person img{width:100%;height:230px;object-fit:cover;object-position:center 35%;display:block;margin-bottom:12px}.person h3{font-size:19px;margin:3px 0 2px}.person p{font:13px var(--sans);color:var(--muted);margin:0}.contact-grid{display:grid;grid-template-columns:1.1fr .9fr;gap:26px;max-width:1050px;margin:auto;align-items:stretch}.contact-photo{min-height:390px;border-radius:18px;background:url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1200&q=85') center/cover no-repeat}.contact-details{background:var(--sand);border-radius:18px;padding:27px 32px}.contact-details h3{font-size:25px;margin:0 0 12px}.contact-details p{margin:0 0 17px}.contact-details strong{color:var(--green)}.contact-details a{color:var(--ink)}.contact-details a:hover{color:var(--green)}.site-footer{display:grid;grid-template-columns:130px 1fr;gap:7px 28px;align-items:center;padding:26px 18px 18px;margin-top:5px}.footer-mark{width:80px;height:86px;border:2px solid var(--green);display:grid;place-items:center}.footer-mark svg{width:38px;height:48px;fill:var(--green)}.footer-mark .leaf{fill:var(--green)}.footer-rule{height:2px;width:100%;background:var(--green-dark)}.site-footer p{grid-column:1/-1;text-align:center;color:#566dd7;margin:11px 0 2px}.site-footer p strong{color:#c33d34}.site-footer small{grid-column:1/-1;text-align:center;color:var(--muted);font:10px var(--sans);letter-spacing:.12em;padding-bottom:12px}@media(max-width:900px){.site-shell{width:min(100% - 24px,1420px);padding-left:28px;padding-right:28px}.home-cards{gap:14px}.feature-card{padding:20px 17px}.feature-card p{font-size:13px}.menu-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.dish{min-height:140px}.dish img{min-height:140px}.team-section{margin-left:-28px;margin-right:-28px;padding-left:28px;padding-right:28px}}@media(max-width:600px){.site-shell{width:100%;padding:17px 16px 0}.brand{gap:11px;font-size:23px;letter-spacing:.14em;margin:4px 0 19px}.lemon-mark{width:47px;height:60px}.main-nav{border-radius:15px;min-height:52px;padding:0 9px;margin-bottom:18px}.main-nav a{font-size:11px;padding:15px 5px}.hero{min-height:240px;border-radius:15px;background-position:center}.hero-copy{padding:22px 19px}.hero h1{font-size:30px;margin-bottom:20px}.hero p{font-size:12px}.home-cards{grid-template-columns:1fr;gap:15px;margin:16px 0 21px}.feature-card{padding:20px;border-radius:16px}.feature-card h2{font-size:25px;margin-bottom:15px}.feature-card img{height:205px;margin-bottom:14px}.feature-card p{font-size:14px}.hours-card{min-height:370px}.content-section{padding:54px 0 45px}.section-intro{margin-bottom:25px}.section-intro h2{font-size:35px}.section-intro>p:last-child{font-size:14px}.menu-grid{grid-template-columns:1fr;gap:12px}.dish{min-height:125px;grid-template-columns:38% 62%}.dish img{min-height:125px}.dish>div{padding:13px 12px 30px}.dish h3{font-size:16px}.dish p{font-size:11px}.team-section{margin-left:-16px;margin-right:-16px;padding-left:16px;padding-right:16px}.team-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}.person{padding:9px 9px 14px}.person img{height:170px}.person h3{font-size:16px}.person p{font-size:11px}.contact-grid{grid-template-columns:1fr;gap:14px}.contact-photo{min-height:235px}.contact-details{padding:21px}.site-footer{grid-template-columns:65px 1fr;gap:9px 14px;padding:20px 4px 12px}.footer-mark{width:54px;height:60px}.footer-mark svg{width:27px;height:36px}.footer-rule{grid-column:2}.site-footer p{font-size:14px}.site-footer small{font-size:9px}}

.inner-page-banner{margin:0 0 18px;padding:38px 28px;text-align:center;border-radius:18px;background:var(--sand)}
.inner-page-banner .eyebrow{margin:0}.inner-page-banner h1{font-size:clamp(34px,4vw,48px);line-height:1.1;margin:8px 0 0}
@media(max-width:600px){.inner-page-banner{padding:27px 18px;border-radius:14px}.inner-page-banner h1{font-size:34px}}

.brand-monogram{display:grid;place-items:center;width:78px;height:78px;border:2px solid var(--green);border-radius:50%;color:var(--green);font:700 23px Georgia,'Times New Roman',serif;letter-spacing:.06em}.footer-monogram{color:var(--green);font:700 22px Georgia,'Times New Roman',serif;letter-spacing:.08em}
@media(max-width:600px){.brand-monogram{width:47px;height:47px;font-size:16px}.footer-monogram{font-size:16px}}
```

## OUTPUT

### Home page
![Royal Restaurant home page](screenshots/home-page.png)

### Home page cards and footer
![Royal Restaurant home page cards and footer](screenshots/home-page-footer.png)

### Menu page
![Royal Restaurant menu page](screenshots/menu-page.png)

## RESULT
The Royal Restaurant website with Home, Menu, Administration, and Contact Us pages was created using HTML and CSS.
