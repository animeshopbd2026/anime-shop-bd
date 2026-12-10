from pathlib import Path
import zipfile, textwrap

out = Path("/mnt/data/anime_shop_bd_free_site")
out.mkdir(exist_ok=True)

html = r'''<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Anime Shop BD — anime-inspired hoodies and T-shirts. Explore the collection and order through WhatsApp.">
  <meta name="theme-color" content="#09090d">
  <title>Anime Shop BD | Anime Hoodies & T-Shirts</title>
  <style>
    :root{--bg:#09090d;--panel:#14141c;--panel2:#1b1b25;--red:#ed1c35;--red2:#ff4056;--white:#f7f7fb;--muted:#b7b7c4;--line:#30303c}
    *{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--white);font-family:Arial,Helvetica,sans-serif;line-height:1.6}
    a{color:inherit;text-decoration:none}.wrap{width:min(1120px,92%);margin:auto}
    header{position:sticky;top:0;z-index:10;background:#09090deF;border-bottom:1px solid var(--line);backdrop-filter:blur(12px)}
    .nav{height:72px;display:flex;align-items:center;justify-content:space-between;gap:20px}.brand{font-weight:900;letter-spacing:.5px;font-size:1.15rem}.brand span{color:var(--red)}
    nav{display:flex;gap:24px;align-items:center;font-size:.94rem;color:var(--muted)}nav a:hover{color:#fff}
    .btn{display:inline-flex;align-items:center;justify-content:center;background:var(--red);color:white;padding:12px 20px;border-radius:8px;font-weight:800;border:1px solid var(--red);transition:.2s}
    .btn:hover{background:var(--red2);transform:translateY(-2px)}.btn.outline{background:transparent;border-color:#555563}.btn.small{padding:9px 14px;font-size:.88rem}
    .hero{padding:88px 0 76px;position:relative;overflow:hidden;background:radial-gradient(ellipse at 78% 30%,#5b101d55,transparent 38%),linear-gradient(135deg,#0b0b11,#11111a 60%,#170b10)}
    .hero:after{content:"";position:absolute;right:-90px;top:30px;width:390px;height:390px;border:1px solid #ed1c3544;transform:rotate(35deg);box-shadow:0 0 0 35px #ed1c3510,0 0 0 70px #ed1c3508}
    .hero-inner{position:relative;z-index:1;max-width:720px}.eyebrow{color:var(--red2);font-weight:900;letter-spacing:3px;text-transform:uppercase;font-size:.78rem}
    h1{font-size:clamp(2.7rem,7vw,5.5rem);line-height:.98;letter-spacing:-2px;margin:16px 0 22px}h1 span{color:var(--red)}
    .hero p{font-size:1.1rem;color:var(--muted);max-width:590px;margin-bottom:28px}.actions{display:flex;gap:12px;flex-wrap:wrap}
    section{padding:72px 0}.section-head{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:28px}.section-head h2{font-size:clamp(1.8rem,4vw,2.6rem);margin:0;line-height:1.1}.section-head p{margin:8px 0 0;color:var(--muted)}
    .grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}.category{background:linear-gradient(145deg,#191923,#101017);border:1px solid var(--line);border-radius:16px;overflow:hidden;min-height:260px;display:flex;align-items:end;position:relative;padding:26px}
    .category:before{content:"";position:absolute;inset:0;background:radial-gradient(circle at 75% 35%,#ed1c3540,transparent 42%),linear-gradient(130deg,transparent 35%,#ed1c3515)}
    .category-content{position:relative;z-index:1}.category h3{font-size:1.7rem;margin:0 0 5px}.category p{color:var(--muted);margin:0 0 16px}
    .symbol{position:absolute;right:28px;top:24px;font-size:5rem;font-weight:900;color:#ffffff12;line-height:1}
    .features{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.feature{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:22px}.feature .num{color:var(--red2);font-weight:900;font-size:1.3rem}.feature h3{margin:8px 0 4px}.feature p{color:var(--muted);margin:0}
    .banner{background:linear-gradient(110deg,#50101c,#1a1018 70%);border:1px solid #78202d;border-radius:18px;padding:36px;display:flex;align-items:center;justify-content:space-between;gap:22px}.banner h2{font-size:clamp(1.6rem,4vw,2.5rem);margin:0 0 8px}.banner p{color:#e0cbd0;margin:0}
    .reviews{background:var(--panel);border:1px dashed #555563;border-radius:12px;padding:24px;color:var(--muted)}
    footer{border-top:1px solid var(--line);padding:30px 0;color:var(--muted);font-size:.9rem}.footer-row{display:flex;justify-content:space-between;gap:18px;flex-wrap:wrap}
    .wa-float{position:fixed;right:18px;bottom:18px;z-index:20;box-shadow:0 8px 30px #0009}
    @media(max-width:720px){nav{display:none}.hero{padding:68px 0 60px}.grid,.features{grid-template-columns:1fr}.category{min-height:220px}.section-head{display:block}.banner{display:block}.banner .btn{margin-top:18px}}
  </style>
</head>
<body>
<header>
  <div class="wrap nav">
    <a class="brand" href="#home">ANIME <span>SHOP</span> BD</a>
    <nav aria-label="Main navigation"><a href="#home">Home</a><a href="#collections">Collections</a><a href="#why-us">Why Us</a><a href="#reviews">Reviews</a></nav>
    <a class="btn small" href="https://wa.me/message/N5DHWT4UZZ3IC1" target="_blank" rel="noopener">Order on WhatsApp</a>
  </div>
</header>
<main>
  <section class="hero" id="home">
    <div class="wrap hero-inner">
      <div class="eyebrow">For the anime community</div>
      <h1>Wear Your<br><span>Anime Energy.</span></h1>
      <p>Discover anime-inspired hoodies and T-shirts from Anime Shop BD. Find your style and message us on WhatsApp to ask about designs, sizes and orders.</p>
      <div class="actions"><a class="btn" href="#collections">Explore Collections</a><a class="btn outline" href="https://wa.me/message/N5DHWT4UZZ3IC1" target="_blank" rel="noopener">Chat to Order</a></div>
    </div>
  </section>

  <section id="collections">
    <div class="wrap">
      <div class="section-head"><div><div class="eyebrow">Shop by category</div><h2>Choose Your Style</h2><p>Anime-inspired apparel for your everyday look.</p></div></div>
      <div class="grid">
        <article class="category"><div class="symbol" aria-hidden="true">影</div><div class="category-content"><h3>Anime Hoodies</h3><p>Explore hoodie designs and ask us about available sizes.</p><a class="btn small" href="https://wa.me/message/N5DHWT4UZZ3IC1" target="_blank" rel="noopener">Ask About Hoodies</a></div></article>
        <article class="category"><div class="symbol" aria-hidden="true">炎</div><div class="category-content"><h3>Anime T-Shirts</h3><p>Find a design that matches your anime style.</p><a class="btn small" href="https://wa.me/message/N5DHWT4UZZ3IC1" target="_blank" rel="noopener">Ask About T-Shirts</a></div></article>
      </div>
    </div>
  </section>

  <section id="why-us">
    <div class="wrap">
      <div class="section-head"><div><div class="eyebrow">Anime Shop BD</div><h2>Made for Anime Fans</h2><p>Have a question before ordering? Talk with us directly.</p></div></div>
      <div class="features">
        <article class="feature"><div class="num">01</div><h3>Anime Style</h3><p>Hoodies and T-shirts inspired by the anime world.</p></article>
        <article class="feature"><div class="num">02</div><h3>Size Questions</h3><p>Message us to confirm sizing and product details before ordering.</p></article>
        <article class="feature"><div class="num">03</div><h3>WhatsApp Ordering</h3><p>Contact Anime Shop BD directly to ask questions and place an order.</p></article>
      </div>
    </div>
  </section>

  <section id="reviews">
    <div class="wrap">
      <div class="section-head"><div><div class="eyebrow">Customer feedback</div><h2>Reviews</h2></div></div>
      <div class="reviews">Customer reviews will appear here once genuine customer feedback is added.</div>
    </div>
  </section>

  <section>
    <div class="wrap banner">
      <div><h2>Ready to find your next anime fit?</h2><p>Message Anime Shop BD on WhatsApp for product details and orders.</p></div>
      <a class="btn" href="https://wa.me/message/N5DHWT4UZZ3IC1" target="_blank" rel="noopener">Message Us on WhatsApp</a>
    </div>
  </section>
</main>
<footer><div class="wrap footer-row"><div><strong class="brand">ANIME <span>SHOP</span> BD</strong><div>Anime Hoodies &amp; T-Shirts</div></div><div>© <span id="year"></span> Anime Shop BD. All rights reserved.</div></div></footer>
<a class="btn wa-float" href="https://wa.me/message/N5DHWT4UZZ3IC1" target="_blank" rel="noopener" aria-label="Chat with Anime Shop BD on WhatsApp">WhatsApp</a>
<script>document.getElementById('year').textContent=new Date().getFullYear();</script>
</body>
</html>
'''
(out / "index.html").write_text(html, encoding="utf-8")
readme = """ANIME SHOP BD — FREE WEBSITE STARTER

Files:
- index.html: the website homepage.

Free publishing with GitHub Pages:
1. Create/sign in to a GitHub account.
2. Create a new public repository named anime-shop-bd.
3. Upload index.html to the repository root.
4. Open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Choose the main branch and /(root), then Save.
7. GitHub will show your free website address after publishing.

Notes:
- WhatsApp order buttons already use the WhatsApp link supplied by Anime Shop BD.
- Product prices, stock, delivery promises and customer reviews are intentionally not invented.
- Add real product photos, prices, sizes and genuine reviews before advertising specific products.
- GitHub Pages hosting is free for public repositories; a custom domain is optional and usually costs extra.
"""
(out / "README.txt").write_text(readme, encoding="utf-8")
zip_path = Path("/mnt/data/Anime_Shop_BD_Free_Website.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    z.write(out / "index.html", "index.html")
    z.write(out / "README.txt", "README.txt")
print(f"Created: {zip_path}")
