# IC-STUDIO-
Clothing brand 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>INFINITE CELEBRATIONS — 無限</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Shippori+Mincho:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@300;400;500;700&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
:root{
  --black:#0a0908;
  --charcoal:#151310;
  --charcoal2:#1c1915;
  --line:#2a2620;
  --gold:#c9a24a;
  --gold-bright:#e8c874;
  --blood:#a4291f;
  --blood-bright:#c9382c;
  --bone:#ece6d8;
  --mist:#8c8578;
}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  background:var(--black);
  color:var(--bone);
  font-family:'Inter',sans-serif;
  font-weight:300;
  overflow-x:hidden;
  min-height:100vh;
}
::selection{background:var(--blood);color:var(--bone);}
::-webkit-scrollbar{width:6px;}
::-webkit-scrollbar-thumb{background:var(--line);}

.eyebrow{
  font-family:'Noto Sans JP',sans-serif;
  letter-spacing:.3em;
  text-transform:uppercase;
  font-size:11px;
  color:var(--gold);
  display:flex;
  align-items:center;
  gap:10px;
}
.eyebrow .kanji{font-size:16px;letter-spacing:0;color:var(--blood-bright);}
h1,h2,h3{
  font-family:'Shippori Mincho',serif;
  font-weight:600;
  letter-spacing:.01em;
  color:var(--bone);
}
a{color:inherit;text-decoration:none;}
button{font-family:'Inter',sans-serif;cursor:pointer;border:none;background:none;color:inherit;}

/* ---------- NAV ---------- */
header{
  position:sticky;top:0;z-index:200;
  background:rgba(10,9,8,.88);
  backdrop-filter:blur(10px);
  border-bottom:1px solid var(--line);
}
.nav-inner{
  max-width:1240px;margin:0 auto;
  display:flex;align-items:center;justify-content:space-between;
  padding:16px 28px;
}
.brand{display:flex;align-items:center;gap:12px;}
.seal{
  width:34px;height:34px;border-radius:50%;
  border:1.5px solid var(--blood-bright);
  display:flex;align-items:center;justify-content:center;
  font-family:'Noto Sans JP',sans-serif;color:var(--blood-bright);font-size:15px;
  flex-shrink:0;
}
.brand-name{font-family:'Shippori Mincho',serif;font-size:19px;letter-spacing:.04em;}
.brand-name b{color:var(--gold-bright);font-weight:700;}
.brand-sub{font-size:9px;letter-spacing:.35em;color:var(--mist);text-transform:uppercase;margin-top:2px;}

nav.links{display:flex;gap:34px;font-size:13px;letter-spacing:.06em;text-transform:uppercase;}
nav.links a{color:var(--mist);transition:color .25s;position:relative;padding:4px 0;}
nav.links a:hover,nav.links a.active{color:var(--bone);}
nav.links a.active::after{content:'';position:absolute;bottom:-2px;left:0;right:0;height:1px;background:var(--gold);}

.nav-actions{display:flex;align-items:center;gap:22px;}
.icon-btn{position:relative;font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--mist);display:flex;align-items:center;gap:6px;}
.icon-btn:hover{color:var(--bone);}
.cart-count{
  background:var(--blood-bright);color:var(--bone);
  font-size:10px;width:16px;height:16px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
}
.hamburger{display:none;font-size:22px;color:var(--bone);}
@media(max-width:860px){
  nav.links{display:none;}
  .hamburger{display:block;}
}

/* ---------- MOBILE MENU ---------- */
.mobile-menu{
  position:fixed;inset:0;background:var(--black);z-index:300;
  display:none;flex-direction:column;padding:28px;
  animation:fadeIn .25s ease;
}
.mobile-menu.open{display:flex;}
.mobile-menu a{font-family:'Shippori Mincho',serif;font-size:26px;padding:16px 0;border-bottom:1px solid var(--line);color:var(--bone);}
.mobile-menu .close{align-self:flex-end;font-size:26px;color:var(--gold);margin-bottom:20px;}

/* ---------- MARQUEE ---------- */
.marquee-wrap{background:var(--charcoal);border-bottom:1px solid var(--line);overflow:hidden;padding:9px 0;}
.marquee{display:flex;white-space:nowrap;animation:scroll 28s linear infinite;}
.marquee span{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--mist);padding:0 26px;border-right:1px solid var(--line);}
@keyframes scroll{0%{transform:translateX(0);}100%{transform:translateX(-50%);}}

/* ---------- HERO ---------- */
.hero{
  position:relative;min-height:88vh;
  display:flex;align-items:center;
  overflow:hidden;
  border-bottom:1px solid var(--line);
}
.hero-bg{
  position:absolute;inset:0;
  background:
    radial-gradient(ellipse at 50% 120%, rgba(164,41,31,.25), transparent 60%),
    linear-gradient(180deg, #0a0908 0%, #100d0a 100%);
}
.moon{
  position:absolute;right:8%;top:50%;transform:translateY(-50%);
  width:420px;height:420px;border-radius:50%;
  background:radial-gradient(circle at 35% 30%, var(--blood-bright), var(--blood) 55%, #4a0f0b 90%);
  box-shadow:0 0 120px rgba(164,41,31,.45);
  opacity:.55;
  animation:rise 6s ease-out;
}
@keyframes rise{from{transform:translateY(10%) scale(.9);opacity:0;}to{transform:translateY(-50%) scale(1);opacity:.55;}}
.torii-line{
  position:absolute;inset:0;opacity:.08;
  background-image:
    linear-gradient(var(--bone) 1px, transparent 1px),
    linear-gradient(90deg, var(--bone) 1px, transparent 1px);
  background-size:64px 64px;
  mask-image:radial-gradient(ellipse at 30% 40%, black, transparent 70%);
}
.hero-content{position:relative;z-index:2;max-width:1240px;margin:0 auto;padding:0 28px;width:100%;}
.hero-content .eyebrow{margin-bottom:22px;}
.hero-content h1{
  font-size:clamp(38px,6vw,76px);
  line-height:1.05;
  max-width:720px;
  margin-bottom:22px;
}
.hero-content h1 em{font-style:normal;color:var(--gold-bright);}
.hero-content p{color:var(--mist);max-width:480px;font-size:15px;line-height:1.7;margin-bottom:34px;}
.btn-primary{
  background:var(--gold);color:var(--black);
  padding:16px 38px;font-size:12px;letter-spacing:.18em;text-transform:uppercase;font-weight:600;
  transition:background .25s;
  display:inline-block;
}
.btn-primary:hover{background:var(--gold-bright);}
.btn-outline{
  border:1px solid var(--line);color:var(--bone);
  padding:15px 36px;font-size:12px;letter-spacing:.18em;text-transform:uppercase;
  transition:border-color .25s,color .25s;
  display:inline-block;
}
.btn-outline:hover{border-color:var(--gold);color:var(--gold-bright);}
.hero-actions{display:flex;gap:16px;flex-wrap:wrap;}

/* ---------- SECTION SHELL ---------- */
.section{max-width:1240px;margin:0 auto;padding:110px 28px;}
.section-head{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:52px;gap:20px;flex-wrap:wrap;}
.section-head h2{font-size:clamp(28px,3.4vw,42px);}
.section-head p{color:var(--mist);font-size:14px;max-width:340px;line-height:1.6;}

/* ---------- COLLECTIONS ---------- */
.collections{display:grid;grid-template-columns:repeat(4,1fr);gap:2px;background:var(--line);}
.collection-card{
  background:var(--charcoal);padding:38px 22px;min-height:220px;
  display:flex;flex-direction:column;justify-content:space-between;
  position:relative;overflow:hidden;transition:background .3s;cursor:pointer;
}
.collection-card:hover{background:var(--charcoal2);}
.collection-card .mark{font-family:'Shippori Mincho',serif;font-size:52px;color:var(--line);transition:color .3s;}
.collection-card:hover .mark{color:var(--blood-bright);}
.collection-card .name{font-family:'Shippori Mincho',serif;font-size:20px;}
.collection-card .count{font-size:11px;color:var(--mist);letter-spacing:.1em;text-transform:uppercase;margin-top:4px;}
@media(max-width:760px){.collections{grid-template-columns:repeat(2,1fr);}}

/* ---------- PRODUCT GRID ---------- */
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:24px;}
@media(max-width:980px){.grid{grid-template-columns:repeat(2,1fr);}}
@media(max-width:560px){.grid{grid-template-columns:1fr 1fr;gap:14px;}}

.card{cursor:pointer;}
.art{
  position:relative;aspect-ratio:4/5;border-radius:2px;overflow:hidden;
  display:flex;align-items:center;justify-content:center;
  margin-bottom:14px;background:var(--charcoal2);
}
.art .glyph{font-family:'Shippori Mincho',serif;font-size:30%;color:rgba(236,230,216,.16);position:relative;z-index:1;}
.art img{width:100%;height:100%;object-fit:cover;object-position:top center;position:relative;z-index:0;}
.art::after{content:'';position:absolute;inset:0;background:linear-gradient(180deg,transparent 55%, rgba(0,0,0,.5));pointer-events:none;}
.card:hover .art{transform:translateY(-4px);box-shadow:0 18px 40px rgba(0,0,0,.5);}
.art{transition:transform .35s, box-shadow .35s;}
.quick-add{
  position:absolute;bottom:12px;left:12px;right:12px;z-index:2;
  background:rgba(10,9,8,.85);border:1px solid var(--line);
  padding:10px;text-align:center;font-size:10px;letter-spacing:.16em;text-transform:uppercase;
  opacity:0;transform:translateY(8px);transition:.25s;
}
.card:hover .quick-add{opacity:1;transform:translateY(0);}
.card .pname{font-family:'Shippori Mincho',serif;font-size:16px;margin-bottom:4px;}
.card .pprice{font-size:13px;color:var(--gold);}
.badge{
  position:absolute;top:12px;left:12px;z-index:2;
  background:var(--blood-bright);color:var(--bone);font-size:9px;letter-spacing:.12em;
  text-transform:uppercase;padding:5px 9px;
}

/* ---------- FEATURE STRIP ---------- */
.strip{display:grid;grid-template-columns:repeat(4,1fr);border-top:1px solid var(--line);border-bottom:1px solid var(--line);}
.strip-item{padding:34px 24px;border-right:1px solid var(--line);}
.strip-item:last-child{border-right:none;}
.strip-item .n{font-family:'Shippori Mincho',serif;color:var(--gold);font-size:22px;margin-bottom:6px;}
.strip-item .t{font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--mist);}
@media(max-width:760px){.strip{grid-template-columns:repeat(2,1fr);}.strip-item{border-bottom:1px solid var(--line);}}

/* ---------- FOOTER ---------- */
footer{background:var(--charcoal);border-top:1px solid var(--line);padding:80px 28px 30px;}
.footer-inner{max-width:1240px;margin:0 auto;display:grid;grid-template-columns:1.4fr 1fr 1fr 1fr;gap:40px;}
.footer-inner h4{font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);margin-bottom:18px;}
.footer-inner a{display:block;color:var(--mist);font-size:13.5px;margin-bottom:12px;transition:color .2s;}
.footer-inner a:hover{color:var(--bone);}
.footer-bottom{max-width:1240px;margin:60px auto 0;padding-top:24px;border-top:1px solid var(--line);
  display:flex;justify-content:space-between;color:var(--mist);font-size:11.5px;letter-spacing:.05em;flex-wrap:wrap;gap:10px;}
@media(max-width:760px){.footer-inner{grid-template-columns:1fr 1fr;}}

/* ---------- PAGE (generic inner pages) ---------- */
.page{max-width:1240px;margin:0 auto;padding:60px 28px 120px;min-height:60vh;}
.back-link{display:inline-flex;align-items:center;gap:8px;font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--mist);margin-bottom:36px;}
.back-link:hover{color:var(--gold);}

/* ---------- PRODUCT DETAIL ---------- */
.pdp{display:grid;grid-template-columns:1fr 1fr;gap:64px;}
@media(max-width:860px){.pdp{grid-template-columns:1fr;gap:36px;}}
.gallery-main{aspect-ratio:4/5;position:relative;display:flex;align-items:center;justify-content:center;overflow:hidden;margin-bottom:14px;background:var(--charcoal2);}
.gallery-main::after{content:'';position:absolute;inset:0;background:linear-gradient(180deg,transparent 65%,rgba(0,0,0,.35));pointer-events:none;}
.gallery-main .glyph{font-family:'Shippori Mincho',serif;font-size:38%;color:rgba(236,230,216,.14);position:relative;z-index:1;}
.gallery-main img{width:100%;height:100%;object-fit:cover;object-position:top center;position:relative;z-index:0;}
.thumbs{display:flex;gap:10px;}
.thumb{width:74px;height:92px;border:1px solid var(--line);opacity:.6;cursor:pointer;transition:opacity .2s,border-color .2s;
  display:flex;align-items:center;justify-content:center;font-family:'Shippori Mincho',serif;font-size:22px;color:rgba(236,230,216,.3);overflow:hidden;background:var(--charcoal2);}
.thumb img{width:100%;height:100%;object-fit:cover;object-position:top center;}
.thumb.active,.thumb:hover{opacity:1;border-color:var(--gold);}

.pdp-info .eyebrow{margin-bottom:14px;}
.pdp-info h1{font-size:clamp(28px,3.6vw,42px);margin-bottom:10px;}
.pdp-info .price{font-size:20px;color:var(--gold);margin-bottom:22px;}
.pdp-info .desc{color:var(--mist);font-size:14px;line-height:1.8;margin-bottom:30px;max-width:460px;}
.size-row{display:flex;gap:10px;margin-bottom:10px;flex-wrap:wrap;}
.size-box{
  width:52px;height:44px;border:1px solid var(--line);display:flex;align-items:center;justify-content:center;
  font-size:12px;letter-spacing:.05em;transition:.2s;
}
.size-box:hover{border-color:var(--gold);}
.size-box.selected{background:var(--gold);color:var(--black);border-color:var(--gold);font-weight:600;}
.size-chart-link{font-size:11px;color:var(--mist);text-decoration:underline;text-underline-offset:3px;margin-bottom:26px;display:inline-block;}
.qty-row{display:flex;align-items:center;gap:16px;margin-bottom:26px;}
.stepper{display:flex;border:1px solid var(--line);}
.stepper button{width:38px;height:38px;font-size:16px;}
.stepper span{width:40px;text-align:center;line-height:38px;font-size:14px;}
.pdp-actions{display:flex;gap:14px;margin-bottom:34px;flex-wrap:wrap;}
.pdp-actions .btn-primary,.pdp-actions .btn-outline{flex:1;text-align:center;min-width:160px;}
.accordion{border-top:1px solid var(--line);}
.acc-item{border-bottom:1px solid var(--line);}
.acc-head{width:100%;text-align:left;padding:18px 0;display:flex;justify-content:space-between;align-items:center;font-size:13px;letter-spacing:.06em;text-transform:uppercase;color:var(--bone);}
.acc-body{max-height:0;overflow:hidden;transition:max-height .3s ease;color:var(--mist);font-size:13.5px;line-height:1.75;}
.acc-body inner{display:block;padding-bottom:18px;}
.acc-item.open .acc-body{max-height:260px;}
.review{padding:20px 0;border-bottom:1px solid var(--line);}
.review .stars{color:var(--gold);font-size:13px;margin-bottom:6px;}
.review .who{font-size:12px;color:var(--mist);letter-spacing:.05em;margin-bottom:6px;}
.review p{font-size:13.5px;color:var(--bone);line-height:1.7;}

/* ---------- CART ---------- */
.cart-layout{display:grid;grid-template-columns:1.6fr 1fr;gap:48px;align-items:start;}
@media(max-width:860px){.cart-layout{grid-template-columns:1fr;}}
.cart-item{display:grid;grid-template-columns:90px 1fr auto;gap:18px;padding:22px 0;border-bottom:1px solid var(--line);align-items:center;}
.cart-item .thumb-art{width:90px;height:112px;display:flex;align-items:center;justify-content:center;font-family:'Shippori Mincho',serif;color:rgba(236,230,216,.25);font-size:22px;overflow:hidden;background:var(--charcoal2);}
.cart-item .thumb-art img{width:100%;height:100%;object-fit:cover;object-position:top center;}
.cart-item h3{font-size:15px;margin-bottom:4px;}
.cart-item .meta{font-size:12px;color:var(--mist);margin-bottom:10px;}
.cart-item .price{color:var(--gold);font-size:14px;}
.remove-btn{font-size:11px;color:var(--mist);text-decoration:underline;margin-top:8px;}
.remove-btn:hover{color:var(--blood-bright);}
.summary-box{border:1px solid var(--line);padding:28px;}
.summary-box h3{font-size:15px;letter-spacing:.08em;text-transform:uppercase;margin-bottom:22px;}
.summary-row{display:flex;justify-content:space-between;font-size:13.5px;color:var(--mist);margin-bottom:14px;}
.summary-row.total{color:var(--bone);font-size:16px;border-top:1px solid var(--line);padding-top:16px;margin-top:6px;}
.summary-row.total b{color:var(--gold);}
.coupon-row{display:flex;gap:8px;margin:20px 0;}
.coupon-row input{flex:1;}
input,textarea,select{
  background:var(--charcoal2);border:1px solid var(--line);color:var(--bone);
  padding:12px 14px;font-family:'Inter',sans-serif;font-size:13px;width:100%;
}
input:focus,textarea:focus,select:focus{outline:none;border-color:var(--gold);}
.empty-state{text-align:center;padding:100px 20px;color:var(--mist);}
.empty-state h3{color:var(--bone);margin-bottom:10px;font-size:22px;}

/* ---------- CHECKOUT ---------- */
.checkout-layout{display:grid;grid-template-columns:1.3fr 1fr;gap:48px;}
@media(max-width:860px){.checkout-layout{grid-template-columns:1fr;}}
.form-block{margin-bottom:30px;}
.form-block h3{font-size:12px;letter-spacing:.14em;text-transform:uppercase;color:var(--gold);margin-bottom:16px;}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.form-grid.full{grid-template-columns:1fr;}
.field{margin-bottom:14px;}
.field label{display:block;font-size:11px;color:var(--mist);margin-bottom:6px;letter-spacing:.04em;}
.pay-options{display:flex;flex-direction:column;gap:10px;}
.pay-opt{border:1px solid var(--line);padding:14px 16px;display:flex;align-items:center;gap:12px;font-size:13px;cursor:pointer;transition:.2s;}
.pay-opt.selected{border-color:var(--gold);background:rgba(201,162,74,.06);}
.pay-opt .dot{width:14px;height:14px;border-radius:50%;border:1px solid var(--mist);flex-shrink:0;position:relative;}
.pay-opt.selected .dot::after{content:'';position:absolute;inset:3px;border-radius:50%;background:var(--gold);}

/* ---------- ACCOUNT ---------- */
.tabs{display:flex;gap:32px;border-bottom:1px solid var(--line);margin-bottom:40px;}
.tab{padding:12px 0;font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--mist);position:relative;}
.tab.active{color:var(--bone);}
.tab.active::after{content:'';position:absolute;bottom:-1px;left:0;right:0;height:2px;background:var(--gold);}
.order-row{display:grid;grid-template-columns:100px 1fr auto auto;gap:16px;align-items:center;padding:18px 0;border-bottom:1px solid var(--line);font-size:13px;}
.status-pill{font-size:10px;letter-spacing:.08em;text-transform:uppercase;padding:5px 10px;border:1px solid var(--gold);color:var(--gold);display:inline-block;}
.status-pill.delivered{border-color:#5a9c6e;color:#5a9c6e;}

/* ---------- ADMIN ---------- */
.admin-table{width:100%;border-collapse:collapse;}
.admin-table th{text-align:left;font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--mist);padding:12px 10px;border-bottom:1px solid var(--line);}
.admin-table td{padding:14px 10px;border-bottom:1px solid var(--line);font-size:13.5px;}
.mini-art{width:46px;height:58px;display:flex;align-items:center;justify-content:center;font-family:'Shippori Mincho',serif;color:rgba(236,230,216,.3);font-size:16px;overflow:hidden;background:var(--charcoal2);}
.mini-art img{width:100%;height:100%;object-fit:cover;object-position:top center;}
.admin-actions a{font-size:11px;color:var(--mist);margin-right:14px;text-decoration:underline;}
.admin-actions a:hover{color:var(--gold);}
.stat-row{display:grid;grid-template-columns:repeat(4,1fr);gap:20px;margin-bottom:50px;}
.stat-card{border:1px solid var(--line);padding:22px;}
.stat-card .num{font-family:'Shippori Mincho',serif;font-size:30px;color:var(--gold-bright);}
.stat-card .lbl{font-size:11px;color:var(--mist);letter-spacing:.08em;text-transform:uppercase;margin-top:6px;}
@media(max-width:760px){.stat-row{grid-template-columns:1fr 1fr;}}

.toast{
  position:fixed;bottom:28px;left:50%;transform:translateX(-50%) translateY(20px);
  background:var(--bone);color:var(--black);padding:14px 26px;font-size:13px;letter-spacing:.03em;
  z-index:500;opacity:0;transition:.3s;pointer-events:none;
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0);}

.fade-in{animation:fadeIn .4s ease;}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:translateY(0);}}

@media(prefers-reduced-motion:reduce){*{animation:none !important;transition:none !important;}}
</style>
</head>
<body>

<header>
  <div class="nav-inner">
    <div class="brand" onclick="go('home')" style="cursor:pointer">
      <div class="seal">無</div>
      <div>
        <div class="brand-name">INFINITE <b>CELEBRATIONS</b></div>
        <div class="brand-sub">Premium Streetwear · Est. India</div>
      </div>
    </div>
    <nav class
