Cat > /mnt/user-data/outputs/vitalpaw-completo.html << 'HTMLEOF'
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VitalPaw — Cuando el problema viene de adentro</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --verde:#1B3A2D;--verde-m:#2A5940;--verde-cl:#4B8C65;
  --crema:#F7F3EC;--beige:#EDE7D9;--beige-osc:#D9D0BC;
  --acento:#C47B2B;--acento-cl:#E8A84A;
  --blanco:#FFFFFF;--texto:#1A1A1A;--texto-s:#4A4A4A;--muted:#888;--r:14px;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:'Inter',sans-serif;background:var(--crema);color:var(--texto);overflow-x:hidden}
h1,h2,h3{font-family:'Playfair Display',serif}

/* ── OVERLAY BASE ── */
.overlay{position:fixed;inset:0;z-index:500;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,.55);backdrop-filter:blur(4px)}
.overlay.active{display:flex}
.modal{background:var(--crema);border-radius:20px;padding:36px;width:90%;max-width:440px;position:relative;max-height:90vh;overflow-y:auto}
.modal-close{position:absolute;top:16px;right:18px;font-size:22px;cursor:pointer;color:var(--muted);line-height:1;background:none;border:none}
.modal-close:hover{color:var(--texto)}
.modal h2{font-size:22px;color:var(--verde);margin-bottom:6px}
.modal-sub{font-size:13px;color:var(--texto-s);margin-bottom:22px;line-height:1.5}
.field{margin-bottom:14px}
.field label{display:block;font-size:12px;font-weight:600;color:var(--verde);margin-bottom:5px;letter-spacing:.03em}
.field input{width:100%;padding:11px 14px;border:1.5px solid var(--beige-osc);border-radius:10px;font-size:14px;font-family:'Inter',sans-serif;background:var(--blanco);color:var(--texto);outline:none;transition:border-color .2s}
.field input:focus{border-color:var(--verde)}
.form-btn{width:100%;padding:14px;background:var(--verde);color:var(--blanco);border:none;border-radius:11px;font-size:15px;font-weight:600;cursor:pointer;font-family:'Inter',sans-serif;transition:background .2s;margin-top:4px}
.form-btn:hover{background:var(--verde-m)}
.form-link{text-align:center;font-size:13px;color:var(--texto-s);margin-top:14px}
.form-link a{color:var(--verde);font-weight:600;cursor:pointer;text-decoration:none}
.form-link a:hover{text-decoration:underline}
.form-msg{font-size:12px;color:#c0392b;margin-top:8px;display:none}
.form-msg.ok{color:var(--verde-cl)}

/* ── NAV ── */
nav{position:fixed;top:0;left:0;right:0;z-index:100;background:rgba(247,243,236,.97);backdrop-filter:blur(10px);border-bottom:1px solid var(--beige-osc);height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 5%}
.logo{font-family:'Playfair Display',serif;font-size:20px;font-weight:900;color:var(--verde);display:flex;align-items:center;gap:8px;text-decoration:none}
.nav-links{display:flex;gap:28px;align-items:center}
.nav-links a{font-size:13px;color:var(--texto-s);text-decoration:none}
.nav-links a:hover{color:var(--verde)}
.nav-right{display:flex;align-items:center;gap:10px}
.nav-login{font-size:13px;color:var(--texto-s);cursor:pointer;font-weight:500;background:none;border:none;font-family:'Inter',sans-serif}
.nav-login:hover{color:var(--verde)}
.nav-cart{position:relative;background:none;border:none;cursor:pointer;font-size:22px;padding:4px}
.cart-badge{position:absolute;top:-2px;right:-4px;background:var(--acento);color:var(--blanco);font-size:10px;font-weight:700;width:18px;height:18px;border-radius:50%;display:flex;align-items:center;justify-content:center;display:none}
.cart-badge.show{display:flex}
.nav-cta{background:var(--verde);color:var(--blanco);padding:9px 20px;border-radius:100px;font-size:13px;font-weight:600;text-decoration:none;transition:background .2s}
.nav-cta:hover{background:var(--verde-m)}
.user-chip{display:none;align-items:center;gap:6px;font-size:13px;color:var(--verde);font-weight:500}
.user-chip.show{display:flex}
.user-chip-av{width:28px;height:28px;border-radius:50%;background:var(--verde);color:var(--blanco);display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700}
.btn-logout{font-size:11px;color:var(--muted);background:none;border:none;cursor:pointer;font-family:'Inter',sans-serif}
.btn-logout:hover{color:var(--texto)}

/* ── HERO ── */
.hero{min-height:100vh;background:var(--verde);padding:110px 5% 80px;display:flex;align-items:center;position:relative;overflow:hidden}
.hero-orb{position:absolute;border-radius:50%;pointer-events:none}
.hero-orb-a{width:500px;height:500px;background:radial-gradient(circle,rgba(75,140,101,.28) 0%,transparent 70%);right:-80px;top:-80px}
.hero-orb-b{width:360px;height:360px;background:radial-gradient(circle,rgba(196,123,43,.1) 0%,transparent 70%);left:38%;bottom:-60px}
.hero-inner{max-width:1100px;margin:0 auto;width:100%;display:grid;grid-template-columns:1fr 420px;gap:60px;align-items:center;position:relative;z-index:1}
.hero-tag{display:inline-flex;align-items:center;gap:8px;border:1px solid rgba(255,255,255,.18);border-radius:100px;padding:6px 14px;font-size:11px;font-weight:500;letter-spacing:.08em;text-transform:uppercase;color:var(--acento-cl);margin-bottom:22px}
.hero h1{font-size:clamp(32px,4.5vw,54px);color:var(--blanco);line-height:1.08;letter-spacing:-.02em;margin-bottom:20px}
.hero h1 em{color:var(--acento-cl);font-style:italic}
.hero-desc{font-size:16px;font-weight:300;color:rgba(255,255,255,.68);line-height:1.75;margin-bottom:34px;max-width:460px}
.hero-btns{display:flex;gap:12px;flex-wrap:wrap}
.btn-a{background:var(--acento);color:var(--blanco);padding:15px 30px;border-radius:100px;font-size:14px;font-weight:600;text-decoration:none;transition:transform .2s,background .2s;display:inline-block}
.btn-a:hover{transform:translateY(-2px);background:#d4893a}
.btn-b{background:transparent;color:rgba(255,255,255,.8);padding:15px 26px;border-radius:100px;font-size:14px;text-decoration:none;border:1px solid rgba(255,255,255,.2);transition:background .2s;display:inline-block}
.btn-b:hover{background:rgba(255,255,255,.1)}
.hero-nums{display:flex;gap:32px;margin-top:44px;padding-top:30px;border-top:1px solid rgba(255,255,255,.1)}
.num-n{font-family:'Playfair Display',serif;font-size:28px;font-weight:700;color:var(--blanco);line-height:1}
.num-l{font-size:11px;color:rgba(255,255,255,.42);margin-top:4px;font-weight:300}

/* HERO CARD */
.hcard{background:var(--crema);border-radius:20px;padding:28px}
.hcard-tag{display:inline-block;background:var(--verde);color:var(--blanco);font-size:10px;font-weight:600;padding:5px 12px;border-radius:100px;margin-bottom:16px;letter-spacing:.04em;text-transform:uppercase}
.hcard h3{font-family:'Playfair Display',serif;font-size:17px;color:var(--verde);margin-bottom:5px}
.hcard-sub{font-size:13px;color:var(--texto-s);margin-bottom:14px;line-height:1.5}
.check-list{list-style:none;display:flex;flex-direction:column;gap:6px;margin-bottom:20px}
.check-list li{display:flex;align-items:center;gap:9px;font-size:13px;color:var(--texto-s);background:var(--blanco);border-radius:9px;padding:9px 13px;border:1px solid var(--beige-osc)}
.cdot{width:6px;height:6px;border-radius:50%;background:var(--acento);flex-shrink:0}
.hcard-precio-n{font-family:'Playfair Display',serif;font-size:32px;font-weight:700;color:var(--verde)}
.hcard-precio-o{font-size:14px;color:var(--muted);text-decoration:line-through;margin-left:6px}
.hcard-precio-d{font-size:11px;color:var(--verde-cl);margin-bottom:12px;margin-top:3px}
.hcard-btn{display:block;width:100%;text-align:center;background:var(--verde);color:var(--blanco);padding:14px;border-radius:11px;font-size:14px;font-weight:600;border:none;cursor:pointer;font-family:'Inter',sans-serif;transition:background .2s;margin-bottom:10px}
.hcard-btn:hover{background:var(--verde-m)}
.hcard-g{font-size:11px;color:var(--muted);text-align:center;display:flex;align-items:center;justify-content:center;gap:5px}

/* ── SECCIONES ── */
.sec{padding:88px 5%}
.inner{max-width:1100px;margin:0 auto}
.eyebrow{font-size:11px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--verde-cl);margin-bottom:11px}
.sec-title{font-size:clamp(26px,3.5vw,42px);color:var(--verde);line-height:1.15;letter-spacing:-.02em;margin-bottom:14px}
.sec-sub{font-size:16px;font-weight:300;color:var(--texto-s);line-height:1.75;max-width:560px}

/* SEÑALES */
.sec-senales{background:var(--beige)}
.senales-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:14px;margin-top:44px}
.senal-card{background:var(--blanco);border-radius:var(--r);padding:22px;border:1px solid var(--beige-osc);transition:transform .2s,box-shadow .2s}
.senal-card:hover{transform:translateY(-3px);box-shadow:0 8px 24px rgba(27,58,45,.08)}
.senal-ico{font-size:24px;margin-bottom:10px}
.senal-card h4{font-size:14px;font-weight:600;color:var(--verde);margin-bottom:5px}
.senal-card p{font-size:13px;color:var(--texto-s);line-height:1.65}

/* INTESTINO */
.sec-intestino{background:var(--crema)}
.intestino-layout{display:grid;grid-template-columns:1fr 1fr;gap:72px;align-items:center}
.intestino-vis{background:var(--verde);border-radius:20px;padding:48px 32px;display:flex;flex-direction:column;align-items:center;min-height:340px;justify-content:center;position:relative;overflow:hidden}
.intestino-vis::before{content:'';position:absolute;width:260px;height:260px;border-radius:50%;border:1px solid rgba(255,255,255,.07);top:50%;left:50%;transform:translate(-50%,-50%)}
.intestino-num{font-family:'Playfair Display',serif;font-size:80px;font-weight:900;color:var(--acento-cl);line-height:1;position:relative;z-index:1}
.intestino-lbl{font-size:13px;color:rgba(255,255,255,.52);text-align:center;margin-top:8px;position:relative;z-index:1;line-height:1.6;font-weight:300}
.razones{display:flex;flex-direction:column;gap:18px}
.razon{display:flex;gap:14px}
.razon-ico{width:40px;height:40px;border-radius:10px;background:var(--beige);display:flex;align-items:center;justify-content:center;font-size:18px;flex-shrink:0}
.razon h4{font-size:14px;font-weight:600;color:var(--verde);margin-bottom:4px}
.razon p{font-size:13px;color:var(--texto-s);line-height:1.65}

/* LAB */
.sec-lab{background:var(--verde);padding:88px 5%}
.lab-inner{max-width:1100px;margin:0 auto}
.lab-top{text-align:center;margin-bottom:44px}
.lab-eyebrow{font-size:11px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--acento-cl);margin-bottom:10px}
.lab-title{font-family:'Playfair Display',serif;font-size:clamp(24px,3.5vw,38px);color:var(--blanco);line-height:1.15;letter-spacing:-.02em;margin-bottom:12px}
.lab-sub{font-size:15px;font-weight:300;color:rgba(255,255,255,.6);line-height:1.75;max-width:480px;margin:0 auto}
.lab-grid{display:grid;grid-template-columns:2fr 1fr;gap:14px}
.lab-img{border-radius:14px;overflow:hidden;position:relative;aspect-ratio:4/3}
.lab-img.tall{grid-row:span 2;aspect-ratio:auto;min-height:300px}
.lab-img img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .4s}
.lab-img:hover img{transform:scale(1.04)}
.lab-cap{position:absolute;bottom:0;left:0;right:0;padding:20px 14px 12px;background:linear-gradient(to top,rgba(27,58,45,.9),transparent);font-size:11px;color:rgba(255,255,255,.82);font-weight:500}
.lab-badges{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-top:32px}
.lab-badge{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.14);border-radius:100px;padding:8px 16px;font-size:11px;color:rgba(255,255,255,.75);font-weight:500}

/* VS */
.sec-dif{background:var(--beige);padding:84px 5%}
.dif-inner{max-width:860px;margin:0 auto}
.dif-title{font-family:'Playfair Display',serif;font-size:clamp(24px,3.5vw,38px);color:var(--verde);text-align:center;margin-bottom:32px;letter-spacing:-.02em}
.dif-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.dif-col{border-radius:16px;padding:24px}
.dif-mal{background:var(--blanco);border:1px solid var(--beige-osc)}
.dif-bien{background:var(--verde)}
.dif-lbl{font-size:11px;font-weight:600;letter-spacing:.09em;text-transform:uppercase;margin-bottom:14px}
.dif-mal .dif-lbl{color:var(--muted)}
.dif-bien .dif-lbl{color:var(--acento-cl)}
.dif-row{display:flex;gap:9px;margin-bottom:11px;font-size:13px;line-height:1.5}
.dif-mal .dif-row{color:var(--texto-s)}
.dif-bien .dif-row{color:rgba(255,255,255,.88)}
.ico-x{color:#e57373;flex-shrink:0;font-weight:700}
.ico-ok{color:var(--acento-cl);flex-shrink:0;font-weight:700}

/* ── PRODUCTO / CARRITO ── */
.sec-prod{background:var(--crema)}
.prod-layout{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:start;margin-top:48px}
.prod-vis{background:var(--verde);border-radius:20px;padding:48px 28px;display:flex;flex-direction:column;align-items:center;gap:20px;position:sticky;top:80px}
.goteros{display:flex;gap:22px;align-items:flex-end}
.gotero{display:flex;flex-direction:column;align-items:center;gap:5px}
.bottle{width:68px;height:132px;background:var(--crema);border-radius:9px 9px 7px 7px;display:flex;flex-direction:column;align-items:center;justify-content:center;border:2px solid var(--beige-osc);position:relative;gap:5px}
.bottle-lg{width:84px;height:160px}
.bcap{position:absolute;top:-14px;left:50%;transform:translateX(-50%);width:20px;height:16px;background:var(--verde-m);border-radius:3px 3px 0 0}
.bcap-lg{width:26px;height:20px}
.btag{background:var(--verde);color:var(--blanco);font-size:9px;font-weight:700;padding:3px 7px;border-radius:3px;letter-spacing:.05em;text-transform:uppercase}
.bico{font-size:26px}
.bico-lg{font-size:34px}
.bsub{font-size:10px;color:var(--muted)}
.prod-chip{background:var(--acento);color:var(--blanco);font-size:11px;font-weight:600;padding:7px 16px;border-radius:100px;margin-top:4px}

.packs{display:flex;flex-direction:column;gap:10px}
.pack{background:var(--blanco);border-radius:var(--r);border:2px solid transparent;padding:16px 18px;cursor:pointer;transition:border-color .2s}
.pack:hover{border-color:var(--beige-osc)}
.pack.sel{border-color:var(--acento)}
.pack-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:6px}
.pack-nom{font-size:14px;font-weight:600;color:var(--verde)}
.pack-chip{font-size:10px;font-weight:700;padding:3px 9px;border-radius:100px;background:var(--verde);color:var(--blanco)}
.pack-chip.oro{background:var(--acento)}
.pack-precios{display:flex;align-items:baseline;gap:7px}
.pack-p{font-family:'Playfair Display',serif;font-size:24px;font-weight:700;color:var(--verde)}
.pack-o{font-size:13px;color:var(--muted);text-decoration:line-through}
.pack-d{font-size:12px;color:var(--texto-s);margin-top:3px}
.pack-extra{font-size:11px;color:var(--verde-cl);font-weight:500;margin-top:4px}

.cart-actions{display:flex;flex-direction:column;gap:10px;margin-top:12px}
.add-cart-btn{display:block;background:var(--acento);color:var(--blanco);text-align:center;padding:15px;border-radius:12px;font-size:15px;font-weight:600;border:none;cursor:pointer;font-family:'Inter',sans-serif;transition:background .2s}
.add-cart-btn:hover{background:#d4893a}
.wa-btn{display:flex;align-items:center;justify-content:center;gap:10px;background:var(--blanco);color:var(--verde);text-align:center;padding:13px;border-radius:12px;font-size:14px;font-weight:600;text-decoration:none;border:2px solid var(--verde);transition:background .2s}
.wa-btn:hover{background:var(--beige)}
.wa-ico{font-size:18px}
.g-strip{display:flex;align-items:center;gap:9px;background:var(--beige);border-radius:11px;padding:12px 14px;border:1px solid var(--beige-osc);margin-top:4px}
.g-strip p{font-size:13px;color:var(--texto-s);line-height:1.4}
.g-strip strong{color:var(--verde)}

/* ── CARRITO LATERAL ── */
.cart-drawer{position:fixed;top:0;right:-420px;width:420px;max-width:95vw;height:100vh;background:var(--crema);z-index:400;box-shadow:-4px 0 30px rgba(0,0,0,.15);transition:right .3s ease;display:flex;flex-direction:column}
.cart-drawer.open{right:0}
.cart-header{padding:22px 24px;border-bottom:1px solid var(--beige-osc);display:flex;align-items:center;justify-content:space-between}
.cart-header h3{font-family:'Playfair Display',serif;font-size:18px;color:var(--verde)}
.cart-close{background:none;border:none;font-size:22px;cursor:pointer;color:var(--muted)}
.cart-close:hover{color:var(--texto)}
.cart-items{flex:1;overflow-y:auto;padding:20px 24px;display:flex;flex-direction:column;gap:12px}
.cart-empty{text-align:center;padding:40px 20px;color:var(--muted);font-size:14px}
.cart-empty-ico{font-size:40px;margin-bottom:12px}
.cart-item{background:var(--blanco);border-radius:12px;padding:14px;border:1px solid var(--beige-osc);display:flex;gap:12px;align-items:center}
.cart-item-ico{font-size:28px;flex-shrink:0}
.cart-item-info{flex:1}
.cart-item-nom{font-size:14px;font-weight:600;color:var(--verde)}
.cart-item-desc{font-size:12px;color:var(--muted);margin-top:2px}
.cart-item-price{font-family:'Playfair Display',serif;font-size:16px;font-weight:700;color:var(--verde);margin-top:4px}
.cart-item-qty{display:flex;align-items:center;gap:8px;margin-top:6px}
.qty-btn{width:26px;height:26px;border-radius:50%;background:var(--beige);border:none;font-size:16px;cursor:pointer;display:flex;align-items:center;justify-content:center;font-weight:600;color:var(--verde);transition:background .15s}
.qty-btn:hover{background:var(--beige-osc)}
.qty-n{font-size:14px;font-weight:600;color:var(--verde);min-width:20px;text-align:center}
.remove-btn{background:none;border:none;color:var(--muted);cursor:pointer;font-size:16px;margin-left:auto;padding:4px}
.remove-btn:hover{color:#e57373}
.cart-footer{padding:20px 24px;border-top:1px solid var(--beige-osc)}
.cart-total-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.cart-total-lbl{font-size:14px;color:var(--texto-s)}
.cart-total-n{font-family:'Playfair Display',serif;font-size:24px;font-weight:700;color:var(--verde)}
.checkout-btn{display:block;width:100%;background:var(--verde);color:var(--blanco);padding:15px;border-radius:12px;font-size:15px;font-weight:600;border:none;cursor:pointer;font-family:'Inter',sans-serif;transition:background .2s;margin-bottom:10px}
.checkout-btn:hover{background:var(--verde-m)}
.cart-wa-btn{display:flex;align-items:center;justify-content:center;gap:8px;width:100%;background:var(--blanco);color:var(--verde);padding:13px;border-radius:12px;font-size:14px;font-weight:600;border:2px solid var(--verde);cursor:pointer;font-family:'Inter',sans-serif;text-decoration:none;transition:background .2s}
.cart-wa-btn:hover{background:var(--beige)}
.cart-backdrop{position:fixed;inset:0;z-index:399;background:rgba(0,0,0,.4);display:none}
.cart-backdrop.show{display:block}

/* TOAST */
.toast{position:fixed;bottom:90px;left:50%;transform:translateX(-50%) translateY(20px);background:var(--verde);color:var(--blanco);padding:12px 22px;border-radius:100px;font-size:13px;font-weight:600;opacity:0;transition:all .3s;z-index:600;pointer-events:none;white-space:nowrap}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* CHECKOUT MODAL */
.checkout-form .field{margin-bottom:12px}
.checkout-steps{display:flex;gap:0;margin-bottom:22px}
.cstep{flex:1;text-align:center;font-size:11px;font-weight:600;color:var(--muted);padding-bottom:8px;border-bottom:2px solid var(--beige-osc);letter-spacing:.04em}
.cstep.active{color:var(--verde);border-bottom-color:var(--verde)}
.checkout-section{display:none}
.checkout-section.active{display:block}
.order-summary{background:var(--beige);border-radius:10px;padding:14px;margin-bottom:16px}
.order-sum-row{display:flex;justify-content:space-between;font-size:13px;color:var(--texto-s);margin-bottom:6px}
.order-sum-row.total{font-weight:700;color:var(--verde);font-size:15px;margin-top:8px;padding-top:8px;border-top:1px solid var(--beige-osc)}
.method-opts{display:flex;flex-direction:column;gap:8px;margin-bottom:14px}
.method-opt{display:flex;align-items:center;gap:10px;padding:12px 14px;border-radius:10px;border:1.5px solid var(--beige-osc);cursor:pointer;transition:border-color .2s;font-size:13px;color:var(--texto-s)}
.method-opt:hover{border-color:var(--verde)}
.method-opt input{accent-color:var(--verde)}
.success-screen{text-align:center;padding:16px 0}
.success-ico{font-size:52px;margin-bottom:14px}
.success-screen h3{font-family:'Playfair Display',serif;font-size:20px;color:var(--verde);margin-bottom:8px}
.success-screen p{font-size:13px;color:var(--texto-s);line-height:1.6}

/* EVOLUCIÓN */
.sec-evol{background:var(--beige)}
.evol-steps{display:grid;grid-template-columns:repeat(3,1fr);gap:0;margin-top:48px;position:relative}
.evol-steps::before{content:'';position:absolute;top:32px;left:14%;right:14%;height:1px;background:var(--beige-osc)}
.evol-step{text-align:center;padding:0 20px}
.evol-dot{width:64px;height:64px;border-radius:50%;background:var(--verde);color:var(--blanco);display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:20px;font-weight:700;margin:0 auto 16px;position:relative;z-index:1}
.evol-per{font-size:10px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--verde-cl);margin-bottom:6px}
.evol-step h4{font-size:14px;font-weight:600;color:var(--verde);margin-bottom:6px}
.evol-step p{font-size:13px;color:var(--texto-s);line-height:1.65}

/* TESTIMONIOS */
.sec-voces{background:var(--crema)}
.voces-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:14px;margin-top:40px}
.voz{background:var(--blanco);border-radius:16px;padding:22px;border:1px solid var(--beige-osc)}
.voz-stars{color:var(--acento);font-size:12px;margin-bottom:10px;letter-spacing:2px}
.voz-txt{font-size:13px;color:var(--texto-s);line-height:1.75;margin-bottom:16px;font-style:italic;font-weight:300}
.voz-autor{display:flex;align-items:center;gap:10px}
.voz-av{width:36px;height:36px;border-radius:50%;background:var(--verde);color:var(--blanco);display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:600;flex-shrink:0}
.voz-nom{font-size:13px;font-weight:600;color:var(--verde)}
.voz-perro{font-size:11px;color:var(--muted);margin-top:2px}

/* FAQ */
.sec-faq{background:var(--beige)}
.faq-wrap{max-width:700px;margin:40px auto 0;display:flex;flex-direction:column;gap:8px}
.faq-item{background:var(--blanco);border-radius:12px;border:1px solid var(--beige-osc);overflow:hidden}
.faq-q{padding:17px 20px;font-size:14px;font-weight:500;color:var(--verde);cursor:pointer;display:flex;justify-content:space-between;align-items:center;user-select:none;gap:10px}
.faq-q:hover{background:var(--crema)}
.faq-arr{font-size:14px;color:var(--verde-cl);transition:transform .25s;flex-shrink:0}
.faq-a{padding:0 20px;font-size:13px;color:var(--texto-s);line-height:1.75;max-height:0;overflow:hidden;transition:max-height .3s ease,padding .3s;font-weight:300}
.faq-item.open .faq-a{max-height:220px;padding:0 20px 16px}
.faq-item.open .faq-arr{transform:rotate(180deg)}

/* CTA */
.sec-cta{background:var(--verde);padding:100px 5%;text-align:center}
.cta-wrap{max-width:640px;margin:0 auto}
.sec-cta h2{font-size:clamp(28px,5vw,48px);color:var(--blanco);margin-bottom:14px;line-height:1.12;letter-spacing:-.02em}
.sec-cta h2 em{color:var(--acento-cl);font-style:italic}
.sec-cta p{font-size:16px;font-weight:300;color:rgba(255,255,255,.62);margin-bottom:36px;line-height:1.75}
.cta-btns{display:flex;gap:12px;justify-content:center;flex-wrap:wrap}
.cta-btn-main{display:inline-block;background:var(--acento);color:var(--blanco);padding:16px 44px;border-radius:100px;font-size:15px;font-weight:600;text-decoration:none;transition:transform .2s,background .2s;border:none;cursor:pointer;font-family:'Inter',sans-serif}
.cta-btn-main:hover{transform:translateY(-2px);background:#d4893a}
.cta-btn-wa{display:inline-flex;align-items:center;gap:8px;background:rgba(255,255,255,.1);color:var(--blanco);padding:16px 32px;border-radius:100px;font-size:15px;font-weight:600;text-decoration:none;border:1px solid rgba(255,255,255,.22);transition:background .2s}
.cta-btn-wa:hover{background:rgba(255,255,255,.18)}
.cta-g{display:inline-flex;align-items:center;gap:6px;margin-top:18px;font-size:12px;color:rgba(255,255,255,.36);font-weight:300}

/* WA FLOAT */
.wa{position:fixed;bottom:24px;right:24px;z-index:300;width:54px;height:54px;border-radius:50%;background:#25D366;display:flex;align-items:center;justify-content:center;text-decoration:none;font-size:24px;box-shadow:0 4px 16px rgba(37,211,102,.4);transition:transform .2s}
.wa:hover{transform:scale(1.1)}

/* FOOTER */
footer{background:#111;color:rgba(255,255,255,.38);padding:36px 5%;text-align:center;font-size:12px;font-weight:300}
footer a{color:rgba(255,255,255,.38);text-decoration:none}
footer a:hover{color:rgba(255,255,255,.65)}
.footer-brand{font-family:'Playfair Display',serif;color:var(--acento-cl);font-size:15px;margin-bottom:6px}
.footer-links{display:flex;justify-content:center;gap:16px;flex-wrap:wrap;margin:8px 0 10px}

/* RESPONSIVE */
@media(max-width:900px){
  .hero-inner,.intestino-layout,.prod-layout{grid-template-columns:1fr;gap:36px}
  .dif-grid{grid-template-columns:1fr}
  .evol-steps{grid-template-columns:1fr;gap:26px}
  .evol-steps::before{display:none}
  .nav-links{display:none}
  .hero-nums{flex-wrap:wrap;gap:16px}
  .prod-vis{position:static}
  .lab-grid{grid-template-columns:1fr}
  .lab-img.tall{min-height:220px}
  .cart-drawer{width:100%;max-width:100%}
}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{transition:none!important}}
</style>
</head>
<body>

<!-- ══════════════ NAV ══════════════ -->
<nav>
  <a href="#" class="logo">🐾 VitalPaw</a>
  <div class="nav-links">
    <a href="#senales">Señales</a>
    <a href="#producto">Solución</a>
    <a href="#voces">Testimonios</a>
    <a href="#faq">FAQ</a>
  </div>
  <div class="nav-right">
    <div class="user-chip" id="userChip">
      <div class="voz-av" id="userAv">VP</div>
      <span id="userName">Usuario</span>
      <button class="btn-logout" onclick="logout()">Salir</button>
    </div>
    <button class="nav-login" id="navLoginBtn" onclick="openModal('loginModal')">Iniciar sesión</button>
    <button class="nav-cart" onclick="toggleCart()" aria-label="Carrito">
      🛒
      <span class="cart-badge" id="cartBadge">0</span>
    </button>
    <a href="#producto" class="nav-cta">Comprar</a>
  </div>
</nav>

<!-- ══════════════ MODAL LOGIN ══════════════ -->
<div class="overlay" id="loginModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('loginModal')">×</button>
    <h2>Bienvenido</h2>
    <p class="modal-sub">Ingresá a tu cuenta para ver tus pedidos y gestionar tus datos.</p>
    <div id="loginForm">
      <div class="field"><label>Correo electrónico</label><input type="email" id="loginEmail" placeholder="tu@email.com"></div>
      <div class="field"><label>Contraseña</label><input type="password" id="loginPass" placeholder="••••••••"></div>
      <p class="form-msg" id="loginErr">Email o contraseña incorrectos.</p>
      <button class="form-btn" onclick="doLogin()">Ingresar</button>
      <p class="form-link">¿No tenés cuenta? <a onclick="switchModal('loginModal','registerModal')">Registrate gratis</a></p>
    </div>
  </div>
</div>

<!-- ══════════════ MODAL REGISTRO ══════════════ -->
<div class="overlay" id="registerModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('registerModal')">×</button>
    <h2>Crear cuenta</h2>
    <p class="modal-sub">Registrate para hacer el seguimiento de tus pedidos.</p>
    <div class="field"><label>Nombre completo</label><input type="text" id="regName" placeholder="Tu nombre"></div>
    <div class="field"><label>Correo electrónico</label><input type="email" id="regEmail" placeholder="tu@email.com"></div>
    <div class="field"><label>Contraseña</label><input type="password" id="regPass" placeholder="Mínimo 6 caracteres"></div>
    <p class="form-msg" id="regErr"></p>
    <button class="form-btn" onclick="doRegister()">Crear cuenta</button>
    <p class="form-link">¿Ya tenés cuenta? <a onclick="switchModal('registerModal','loginModal')">Iniciá sesión</a></p>
  </div>
</div>

<!-- ══════════════ MODAL CHECKOUT ══════════════ -->
<div class="overlay" id="checkoutModal">
  <div class="modal checkout-form" style="max-width:500px">
    <button class="modal-close" onclick="closeModal('checkoutModal')">×</button>
    <h2 style="margin-bottom:20px">Finalizar compra</h2>
    <div class="checkout-steps">
      <div class="cstep active" id="cstep1">1 · Datos</div>
      <div class="cstep" id="cstep2">2 · Envío</div>
      <div class="cstep" id="cstep3">3 · Pago</div>
    </div>

    <div class="checkout-section active" id="csec1">
      <div class="order-summary" id="orderSummary"></div>
      <div class="field"><label>Nombre completo</label><input type="text" id="coName" placeholder="Como figura en tu DNI"></div>
      <div class="field"><label>Correo electrónico</label><input type="email" id="coEmail" placeholder="Para enviarte la confirmación"></div>
      <div class="field"><label>Teléfono</label><input type="tel" id="coPhone" placeholder="11 1234-5678"></div>
      <button class="form-btn" onclick="goStep(2)">Continuar →</button>
    </div>

    <div class="checkout-section" id="csec2">
      <div class="field"><label>Dirección</label><input type="text" id="coAddr" placeholder="Calle y número"></div>
      <div class="field"><label>Ciudad / Localidad</label><input type="text" id="coCity" placeholder="Ciudad"></div>
      <div class="field"><label>Provincia</label><input type="text" id="coProv" placeholder="Provincia"></div>
      <div class="field"><label>Código postal</label><input type="text" id="coCp" placeholder="1234"></div>
      <button class="form-btn" onclick="goStep(3)">Continuar →</button>
      <p class="form-link" style="margin-top:10px"><a onclick="goStep(1)">← Volver</a></p>
    </div>

    <div class="checkout-section" id="csec3">
      <div class="order-summary" id="orderSummary2"></div>
      <p style="font-size:13px;font-weight:600;color:var(--verde);margin-bottom:10px">Método de pago</p>
      <div class="method-opts">
        <label class="method-opt"><input type="radio" name="metodo" value="transferencia" checked> 🏦 &nbsp;Transferencia bancaria / CBU</label>
        <label class="method-opt"><input type="radio" name="metodo" value="mercadopago"> 💳 &nbsp;Mercado Pago / tarjeta</label>
        <label class="method-opt"><input type="radio" name="metodo" value="whatsapp"> 💬 &nbsp;Coordinar por WhatsApp</label>
      </div>
      <button class="form-btn" onclick="finalizarCompra()">Confirmar pedido ✓</button>
      <p class="form-link" style="margin-top:10px"><a onclick="goStep(2)">← Volver</a></p>
    </div>

    <div class="checkout-section" id="csecOk">
      <div class="success-screen">
        <div class="success-ico">🎉</div>
        <h3>¡Pedido confirmado!</h3>
        <p>Te enviamos la confirmación a tu correo.<br>En 24hs te contactamos para coordinar el pago y el envío.<br><br>¿Dudas? Escribinos por WhatsApp.</p>
        <a href="https://wa.me/5401168898428?text=Hola!%20Acabo%20de%20hacer%20un%20pedido%20en%20VitalPaw" style="display:inline-block;margin-top:18px;background:var(--verde);color:#fff;padding:12px 24px;border-radius:100px;font-size:14px;font-weight:600;text-decoration:none">Ir a WhatsApp →</a>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════ CARRITO LATERAL ══════════════ -->
<div class="cart-backdrop" id="cartBackdrop" onclick="toggleCart()"></div>
<div class="cart-drawer" id="cartDrawer">
  <div class="cart-header">
    <h3>🛒 Tu carrito</h3>
    <button class="cart-close" onclick="toggleCart()">×</button>
  </div>
  <div class="cart-items" id="cartItems">
    <div class="cart-empty">
      <div class="cart-empty-ico">🐾</div>
      <p>Tu carrito está vacío.<br>Elegí un kit para empezar.</p>
    </div>
  </div>
  <div class="cart-footer">
    <div class="cart-total-row">
      <span class="cart-total-lbl">Total</span>
      <span class="cart-total-n" id="cartTotal">$0</span>
    </div>
    <button class="checkout-btn" onclick="openCheckout()">Finalizar compra →</button>
    <a class="cart-wa-btn" href="https://wa.me/5401168898428?text=Hola!%20Quiero%20hacer%20un%20pedido%20de%20VitalPaw" target="_blank">
      <span class="wa-ico">💬</span> Pedir por WhatsApp
    </a>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<!-- ══════════════ HERO ══════════════ -->
<section class="hero">
  <div class="hero-orb hero-orb-a"></div>
  <div class="hero-orb hero-orb-b"></div>
  <div class="hero-inner">
    <div>
      <div class="hero-tag">🌿 Fórmula natural · Respaldo científico</div>
      <h1>Llevás meses buscando una respuesta.<br><em>Estaba en el intestino.</em></h1>
      <p class="hero-desc">La picazón, el olor, la piel irritada — no son el problema. Son la consecuencia. Cuando la microbiota intestinal de tu perro está desequilibrada, el cuerpo lo grita por la piel. VitalPaw trabaja en la raíz, no en el síntoma.</p>
      <div class="hero-btns">
        <a href="#producto" class="btn-a">Ver el tratamiento completo</a>
        <a href="#intestino" class="btn-b">¿Cómo funciona? ↓</a>
      </div>
      <div class="hero-nums">
        <div><div class="num-n">+3.200</div><div class="num-l">perros tratados</div></div>
        <div><div class="num-n">98%</div><div class="num-l">mejora en 30 días</div></div>
        <div><div class="num-n">90 días</div><div class="num-l">garantía sin preguntas</div></div>
      </div>
    </div>
    <div class="hcard">
      <div class="hcard-tag">🐕 Revisá esta lista</div>
      <h3>¿Tu perro vive con alguna de estas cosas?</h3>
      <p class="hcard-sub">Si reconocés dos o más, la microbiota está fallando — y esto lo cambia.</p>
      <ul class="check-list">
        <li><span class="cdot"></span> Se rasca o lame sin que nada lo calme</li>
        <li><span class="cdot"></span> Patas, panza o orejas que siempre huelen</li>
        <li><span class="cdot"></span> Manchas rojas o pelaje que se cae en zonas</li>
        <li><span class="cdot"></span> Barriga que suena, gases o caca blanda</li>
        <li><span class="cdot"></span> Pelo sin brillo aunque lo cuides bien</li>
        <li><span class="cdot"></span> Menos energía que antes, más quieto</li>
      </ul>
      <div><span class="hcard-precio-n">$54.990</span><span class="hcard-precio-o">$72.000</span></div>
      <p class="hcard-precio-d">Kit completo · Probióticos + Omega 3 en gotero · Envío gratis</p>
      <button class="hcard-btn" onclick="addToCartById('kit')">Agregar al carrito 🛒</button>
      <div class="hcard-g">🛡️ 90 días de garantía — si no ves cambios, te devolvemos todo</div>
    </div>
  </div>
</section>

<!-- SEÑALES -->
<section class="sec sec-senales" id="senales">
  <div class="inner">
    <div class="eyebrow">Señales del cuerpo</div>
    <h2 class="sec-title">Tu perro no "es así". Está diciéndote algo.</h2>
    <p class="sec-sub">Cada síntoma tiene una explicación. Y casi siempre apunta al mismo lugar: el intestino.</p>
    <div class="senales-grid">
      <div class="senal-card"><div class="senal-ico">🐾</div><h4>Lamido y rascado constante</h4><p>Se lastima las patas, sacude la cabeza, no puede parar. La piel reacciona a la inflamación que genera un intestino que no está bien.</p></div>
      <div class="senal-card"><div class="senal-ico">💨</div><h4>Olor que vuelve siempre</h4><p>Lo bañaste ayer y ya huele. El olor corporal persistente es un desequilibrio en la microbiota que se expresa por la piel.</p></div>
      <div class="senal-card"><div class="senal-ico">🔴</div><h4>Zonas rojas o irritadas</h4><p>Manchas, escamas, áreas sin pelo. La inflamación sistémica del intestino deteriorado se ve en la piel antes que en cualquier otro lado.</p></div>
      <div class="senal-card"><div class="senal-ico">🌀</div><h4>Digestión que falla</h4><p>Ruidos en la panza, caca blanda, come pasto y vomita. El cuerpo intenta reequilibrarse cuando la flora intestinal está comprometida.</p></div>
      <div class="senal-card"><div class="senal-ico">🐩</div><h4>Pelaje que perdió su brillo</h4><p>Seco, quebradizo, sin vida. El omega 3 y los nutrientes solo se absorben bien cuando el intestino funciona correctamente.</p></div>
      <div class="senal-card"><div class="senal-ico">🌙</div><h4>Ánimo apagado</h4><p>El intestino fabrica el 90% de la serotonina. Cuando falla, tu perro lo siente — más quieto, duerme más, juega menos.</p></div>
    </div>
  </div>
</section>

<!-- INTESTINO -->
<section class="sec sec-intestino" id="intestino">
  <div class="inner">
    <div class="intestino-layout">
      <div class="intestino-vis">
        <div class="intestino-num">80%</div>
        <div class="intestino-lbl">del sistema inmune de tu perro<br>opera desde el intestino</div>
      </div>
      <div>
        <div class="eyebrow">La raíz del problema</div>
        <h2 class="sec-title">Lo que no te dijeron en la veterinaria</h2>
        <div class="razones">
          <div class="razon"><div class="razon-ico">🧴</div><div><h4>Las cremas y shampoos no llegan</h4><p>Tratan lo que se ve, no lo que lo genera. Por eso mejoran un par de días y después todo vuelve exactamente igual.</p></div></div>
          <div class="razon"><div class="razon-ico">⚠️</div><div><h4>Los corticoides tapan, no curan</h4><p>Bloquean la respuesta inflamatoria de forma artificial. El cuerpo se adapta, la dosis sube, el problema de fondo sigue intacto.</p></div></div>
          <div class="razon"><div class="razon-ico">🌿</div><div><h4>La solución real es interna</h4><p>Cuando la microbiota intestinal se recupera, la inflamación cede, la piel mejora sola y el pelaje vuelve a brillar. VitalPaw trabaja exactamente ahí.</p></div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- LAB -->
<section class="sec-lab">
  <div class="lab-inner">
    <div class="lab-top">
      <div class="lab-eyebrow">Producción y calidad</div>
      <div class="lab-title">Cada gota tiene respaldo científico</div>
      <p class="lab-sub">VitalPaw se formula en laboratorio certificado. Cada lote se controla antes de salir al mercado.</p>
    </div>
    <div class="lab-grid">
      <div class="lab-img tall">
        <img src="https://images.unsplash.com/photo-1532187863486-abf9dbad1b69?w=700&q=82&auto=format&fit=crop" alt="Laboratorio VitalPaw">
        <div class="lab-cap">Formulación en laboratorio certificado</div>
      </div>
      <div style="display:flex;flex-direction:column;gap:14px">
        <div class="lab-img" style="flex:1">
          <img src="https://images.unsplash.com/photo-1579154204601-01588f351e67?w=420&q=82&auto=format&fit=crop" alt="Control de calidad">
          <div class="lab-cap">Control de calidad por lote</div>
        </div>
        <div class="lab-img" style="flex:1">
          <img src="https://images.unsplash.com/photo-1581093458791-9f3c3250a8b0?w=420&q=82&auto=format&fit=crop" alt="Análisis">
          <div class="lab-cap">Trazabilidad de ingredientes</div>
        </div>
      </div>
    </div>
    <div class="lab-badges">
      <div class="lab-badge">✓ Sin conservantes artificiales</div>
      <div class="lab-badge">✓ Control de calidad por lote</div>
      <div class="lab-badge">✓ Ingredientes rastreables</div>
      <div class="lab-badge">✓ Apto desde los 3 meses</div>
      <div class="lab-badge">✓ Todas las razas y tamaños</div>
    </div>
  </div>
</section>

<!-- VS -->
<section class="sec-dif">
  <div class="dif-inner">
    <h2 class="dif-title">Qué cambia cuando atacás la causa real</h2>
    <div class="dif-grid">
      <div class="dif-col dif-mal">
        <div class="dif-lbl">Tratamientos convencionales</div>
        <div class="dif-row"><span class="ico-x">✕</span> Solo cubren el síntoma externo</div>
        <div class="dif-row"><span class="ico-x">✕</span> El problema vuelve al dejar el tratamiento</div>
        <div class="dif-row"><span class="ico-x">✕</span> Riesgo de efectos secundarios</div>
        <div class="dif-row"><span class="ico-x">✕</span> No actúan sobre la microbiota</div>
        <div class="dif-row"><span class="ico-x">✕</span> Sin garantía de resultado</div>
        <div class="dif-row"><span class="ico-x">✕</span> Rechazo frecuente del animal</div>
      </div>
      <div class="dif-col dif-bien">
        <div class="dif-lbl">VitalPaw</div>
        <div class="dif-row"><span class="ico-ok">✓</span> Va directo al origen intestinal</div>
        <div class="dif-row"><span class="ico-ok">✓</span> Mejora sostenida en el tiempo</div>
        <div class="dif-row"><span class="ico-ok">✓</span> Fórmula 100% natural</div>
        <div class="dif-row"><span class="ico-ok">✓</span> Restaura el equilibrio de la microbiota</div>
        <div class="dif-row"><span class="ico-ok">✓</span> 90 días de garantía total</div>
        <div class="dif-row"><span class="ico-ok">✓</span> Gotero fácil, va en la comida</div>
      </div>
    </div>
  </div>
</section>

<!-- PRODUCTO -->
<section class="sec sec-prod" id="producto">
  <div class="inner">
    <div class="eyebrow">La solución</div>
    <h2 class="sec-title">Un gotero al día. Nada más.</h2>
    <p class="sec-sub">Probióticos que restauran la flora intestinal y omega 3 que reduce la inflamación. Todo en un gotero que va directo en el plato.</p>
    <div class="prod-layout">
      <div class="prod-vis">
        <div class="goteros">
          <div class="gotero"><div class="bottle"><div class="bcap"></div><div class="btag">Probióticos</div><div class="bico">🧫</div></div><div class="bsub">60 dosis</div></div>
          <div class="gotero"><div class="bottle bottle-lg"><div class="bcap bcap-lg"></div><div class="btag">Omega 3</div><div class="bico bico-lg">🐟</div></div><div class="bsub">250 ml</div></div>
        </div>
        <div class="prod-chip">🌿 Kit completo — el más elegido</div>
      </div>
      <div>
        <div class="packs" id="packList">
          <div class="pack" data-id="omega" onclick="selectPack(this)">
            <div class="pack-top"><span class="pack-nom">Omega 3 solo</span><span class="pack-chip">Empezar</span></div>
            <div class="pack-precios"><span class="pack-p">$28.990</span><span class="pack-o">$38.000</span></div>
            <p class="pack-d">250 ml · 30–60 días · Envío gratis</p>
          </div>
          <div class="pack sel" data-id="kit" onclick="selectPack(this)">
            <div class="pack-top"><span class="pack-nom">Kit completo — Omega 3 + Probióticos</span><span class="pack-chip oro">⭐ Más elegido</span></div>
            <div class="pack-precios"><span class="pack-p">$54.990</span><span class="pack-o">$72.000</span></div>
            <p class="pack-d">60–90 días · Envío gratis</p>
            <p class="pack-extra">+ Guía de alimentación natural de regalo 🎁</p>
          </div>
          <div class="pack" data-id="kitx2" onclick="selectPack(this)">
            <div class="pack-top"><span class="pack-nom">Kit completo x2 — hasta 6 meses</span><span class="pack-chip">35% OFF</span></div>
            <div class="pack-precios"><span class="pack-p">$97.990</span><span class="pack-o">$150.000</span></div>
            <p class="pack-d">6 cuotas sin interés</p>
            <p class="pack-extra">+ 2 regalos incluidos 🎁🎁</p>
          </div>
        </div>
        <div class="cart-actions">
          <button class="add-cart-btn" onclick="addSelectedToCart()">🛒 Agregar al carrito</button>
          <a class="wa-btn" href="https://wa.me/5401168898428?text=Hola!%20Quiero%20el%20Kit%20VitalPaw" target="_blank">
            <span class="wa-ico">💬</span> Pedir por WhatsApp
          </a>
        </div>
        <div class="g-strip" style="margin-top:12px">
          <div style="font-size:20px">🛡️</div>
          <p><strong>Garantía de 90 días.</strong> Si tu perro no muestra mejoras, te devolvemos el dinero completo. Solo mandanos un mensaje.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- EVOLUCIÓN -->
<section class="sec sec-evol">
  <div class="inner">
    <div class="eyebrow" style="text-align:center">Semana a semana</div>
    <h2 class="sec-title" style="text-align:center">Cómo cambia tu perro con el tiempo</h2>
    <div class="evol-steps">
      <div class="evol-step"><div class="evol-dot">1</div><div class="evol-per">Semanas 1–4</div><h4>El intestino empieza a recuperarse</h4><p>Los probióticos colonizan el intestino y el omega 3 reduce la inflamación. La digestión mejora y el pelaje gana vida.</p></div>
      <div class="evol-step"><div class="evol-dot">2</div><div class="evol-per">Mes 2</div><h4>La piel responde, el rascado cede</h4><p>La irritación baja. Las zonas rojas mejoran. Tu perro tiene más energía y mejor humor.</p></div>
      <div class="evol-step"><div class="evol-dot">3</div><div class="evol-per">Mes 3</div><h4>El cambio es visible y se mantiene</h4><p>Pelaje brillante, piel limpia, sin olor, sin rascado. El intestino equilibrado sostiene el resultado.</p></div>
    </div>
  </div>
</section>

<!-- TESTIMONIOS -->
<section class="sec sec-voces" id="voces">
  <div class="inner">
    <div class="eyebrow">Historias reales</div>
    <h2 class="sec-title">Lo que cambió para ellos</h2>
    <div class="voces-grid">
      <div class="voz"><div class="voz-stars">★★★★★</div><p class="voz-txt">"Dos años viendo a Luna lamerse las patas hasta sangrar. Probamos todo. Con VitalPaw, en el mes tres ya casi no lo hacía. No entiendo cómo un gotero en la comida pudo lograr lo que nada más logró."</p><div class="voz-autor"><div class="voz-av">MC</div><div><div class="voz-nom">María Celeste</div><div class="voz-perro">🐕 Luna — Beagle, 3 años</div></div></div></div>
      <div class="voz"><div class="voz-stars">★★★★★</div><p class="voz-txt">"El olor de Rocky era insoportable, lo bañaba dos veces por semana. En tres semanas de VitalPaw el pelaje cambió completamente. El olor desapareció solo. Mi veterinaria me preguntó qué le daba."</p><div class="voz-autor"><div class="voz-av">SG</div><div><div class="voz-nom">Sofía García</div><div class="voz-perro">🐕 Rocky — Golden, 5 años</div></div></div></div>
      <div class="voz"><div class="voz-stars">★★★★★</div><p class="voz-txt">"Mochi tenía la piel siempre inflamada. Gastamos fortunas en cremas y antibióticos. Dos meses con VitalPaw y la piel estaba limpia. Nada de corticoides, nada de efectos secundarios."</p><div class="voz-autor"><div class="voz-av">LR</div><div><div class="voz-nom">Laura Rodríguez</div><div class="voz-perro">🐩 Mochi — Caniche, 4 años</div></div></div></div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="sec sec-faq" id="faq">
  <div class="inner">
    <div class="eyebrow" style="text-align:center">Dudas frecuentes</div>
    <h2 class="sec-title" style="text-align:center">Antes de arrancar, leé esto</h2>
    <div class="faq-wrap">
      <div class="faq-item"><div class="faq-q">¿Cómo se le da el gotero?<span class="faq-arr">↓</span></div><div class="faq-a">Directamente sobre la comida de siempre, una vez al día. No hace falta cambiar nada de su dieta. La mayoría de los perros lo comen sin notar nada diferente.</div></div>
      <div class="faq-item"><div class="faq-q">¿Cuánto le corresponde según su peso?<span class="faq-arr">↓</span></div><div class="faq-a">Hasta 10 kg: media cucharadita. Entre 10 y 25 kg: una cucharadita. Más de 25 kg: una cucharadita y media. La dosis exacta viene en el envase.</div></div>
      <div class="faq-item"><div class="faq-q">¿Cuándo voy a ver resultados?<span class="faq-arr">↓</span></div><div class="faq-a">El omega 3 mejora el pelaje en 3 a 4 semanas. Los probióticos equilibran la microbiota en el primer mes y el rascado empieza a ceder entre el mes 2 y el 3.</div></div>
      <div class="faq-item"><div class="faq-q">¿Es seguro? ¿Tiene efectos secundarios?<span class="faq-arr">↓</span></div><div class="faq-a">100% natural — sin corticoides, sin conservantes artificiales. No tiene efectos secundarios documentados. Apto desde los 3 meses y para cualquier raza o tamaño.</div></div>
      <div class="faq-item"><div class="faq-q">¿Qué pasa si no funciona?<span class="faq-arr">↓</span></div><div class="faq-a">Te devolvemos el 100% dentro de los 90 días de la compra. Sin formularios. Mandanos un mensaje por WhatsApp con tu pedido y lo procesamos de inmediato.</div></div>
      <div class="faq-item"><div class="faq-q">¿Mandan a todo el país?<span class="faq-arr">↓</span></div><div class="faq-a">Sí, a toda la Argentina. Envío gratis en todos los pedidos. Llega en 2 a 5 días hábiles según la zona.</div></div>
    </div>
  </div>
</section>

<!-- CTA FINAL -->
<section class="sec-cta">
  <div class="cta-wrap">
    <h2>Ya sabés dónde está el problema.<br><em>Es hora de resolverlo.</em></h2>
    <p>Miles de perros mejoraron cuando sus dueños dejaron de tratar la piel y empezaron a tratar el intestino. El tuyo puede ser el próximo.</p>
    <div class="cta-btns">
      <button class="cta-btn-main" onclick="addToCartById('kit');toggleCart()">🛒 Agregar al carrito</button>
      <a class="cta-btn-wa" href="https://wa.me/5401168898428?text=Hola!%20Quiero%20información%20sobre%20VitalPaw" target="_blank">💬 Pedir por WhatsApp</a>
    </div>
    <div><div class="cta-g">🛡️ Garantía total a 90 días · Sin preguntas · Devolución completa</div></div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p class="footer-brand">VitalPaw</p>
  <p style="margin-bottom:8px;font-size:11px">Cuando el problema viene de adentro, la solución también.</p>
  <div class="footer-links">
    <a href="#">Política de privacidad</a>
    <a href="#">Política de envíos</a>
    <a href="#">Política de reembolso</a>
    <a href="mailto:vitalpaw12@gmail.com">vitalpaw12@gmail.com</a>
  </div>
  <p style="font-size:11px;opacity:.3">© 2026 VitalPaw. Todos los derechos reservados.</p>
</footer>

<a href="https://wa.me/5401168898428?text=Hola!%20Quiero%20información%20sobre%20VitalPaw" class="wa" target="_blank" title="WhatsApp">💬</a>

<script>
/* ── PRODUCTOS ── */
const PRODUCTS = {
  omega:  { id:'omega',  nom:'Omega 3 solo',                  ico:'🐟', desc:'250 ml · 30–60 días',          precio:28990 },
  kit:    { id:'kit',    nom:'Kit completo (Omega 3 + Probióticos)', ico:'🌿', desc:'60–90 días · Regalo incluido', precio:54990 },
  kitx2:  { id:'kitx2', nom:'Kit completo x2 (6 meses)',      ico:'🎁', desc:'6 cuotas sin interés',          precio:97990 }
};

/* ── CARRITO ── */
let cart = {};
let selectedPack = 'kit';

function fmt(n){ return '$' + n.toLocaleString('es-AR'); }

function addToCartById(id){
  cart[id] = cart[id] ? { ...cart[id], qty: cart[id].qty + 1 } : { ...PRODUCTS[id], qty: 1 };
  updateCart();
  showToast('✓ ' + PRODUCTS[id].nom + ' agregado');
}

function addSelectedToCart(){
  addToCartById(selectedPack);
  toggleCart();
}

function selectPack(el){
  document.querySelectorAll('.pack').forEach(p=>p.classList.remove('sel'));
  el.classList.add('sel');
  selectedPack = el.dataset.id;
}

function removeFromCart(id){
  delete cart[id];
  updateCart();
}

function changeQty(id, delta){
  if(!cart[id]) return;
  cart[id].qty += delta;
  if(cart[id].qty <= 0) delete cart[id];
  updateCart();
}

function updateCart(){
  const keys = Object.keys(cart);
  const total = keys.reduce((s,k)=>s + cart[k].precio * cart[k].qty, 0);
  const count = keys.reduce((s,k)=>s + cart[k].qty, 0);

  /* badge */
  const badge = document.getElementById('cartBadge');
  badge.textContent = count;
  count > 0 ? badge.classList.add('show') : badge.classList.remove('show');

  /* total */
  document.getElementById('cartTotal').textContent = fmt(total);

  /* items */
  const container = document.getElementById('cartItems');
  if(keys.length === 0){
    container.innerHTML = '<div class="cart-empty"><div class="cart-empty-ico">🐾</div><p>Tu carrito está vacío.<br>Elegí un kit para empezar.</p></div>';
    return;
  }
  container.innerHTML = keys.map(k=>{
    const p = cart[k];
    return `<div class="cart-item">
      <div class="cart-item-ico">${p.ico}</div>
      <div class="cart-item-info">
        <div class="cart-item-nom">${p.nom}</div>
        <div class="cart-item-desc">${p.desc}</div>
        <div class="cart-item-price">${fmt(p.precio * p.qty)}</div>
        <div class="cart-item-qty">
          <button class="qty-btn" onclick="changeQty('${k}',-1)">−</button>
          <span class="qty-n">${p.qty}</span>
          <button class="qty-btn" onclick="changeQty('${k}',1)">+</button>
        </div>
      </div>
      <button class="remove-btn" onclick="removeFromCart('${k}')">✕</button>
    </div>`;
  }).join('');
}

function toggleCart(){
  const drawer = document.getElementById('cartDrawer');
  const backdrop = document.getElementById('cartBackdrop');
  drawer.classList.toggle('open');
  backdrop.classList.toggle('show');
}

/* ── TOAST ── */
function showToast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'), 2500);
}

/* ── MODALES ── */
function openModal(id){ document.getElementById(id).classList.add('active'); document.body.style.overflow='hidden'; }
function closeModal(id){ document.getElementById(id).classList.remove('active'); document.body.style.overflow=''; }
function switchModal(from,to){ closeModal(from); openModal(to); }

document.querySelectorAll('.overlay').forEach(o=>{
  o.addEventListener('click',e=>{ if(e.target===o) closeModal(o.id); });
});

/* ── AUTH ── */
let users = JSON.parse(localStorage.getItem('vp_users')||'{}');
let session = JSON.parse(localStorage.getItem('vp_session')||'null');

function updateNavAuth(){
  const chip = document.getElementById('userChip');
  const loginBtn = document.getElementById('navLoginBtn');
  if(session){
    chip.classList.add('show');
    loginBtn.style.display='none';
    document.getElementById('userName').textContent = session.name.split(' ')[0];
    document.getElementById('userAv').textContent = session.name.split(' ').map(w=>w[0]).join('').slice(0,2).toUpperCase();
  } else {
    chip.classList.remove('show');
    loginBtn.style.display='';
  }
}

function doLogin(){
  const email = document.getElementById('loginEmail').value.trim();
  const pass  = document.getElementById('loginPass').value;
  const err   = document.getElementById('loginErr');
  if(!users[email] || users[email].pass !== pass){
    err.style.display='block'; return;
  }
  err.style.display='none';
  session = { email, name: users[email].name };
  localStorage.setItem('vp_session', JSON.stringify(session));
  updateNavAuth();
  closeModal('loginModal');
  showToast('¡Bienvenido, ' + session.name.split(' ')[0] + '!');
}

function doRegister(){
  const name  = document.getElementById('regName').value.trim();
  const email = document.getElementById('regEmail').value.trim();
  const pass  = document.getElementById('regPass').value;
  const err   = document.getElementById('regErr');
  if(!name||!email||pass.length<6){
    err.textContent='Completá todos los campos (contraseña mín. 6 caracteres).';
    err.style.display='block'; return;
  }
  if(users[email]){
    err.textContent='Ese email ya está registrado.';
    err.style.display='block'; return;
  }
  users[email]={ name, pass };
  localStorage.setItem('vp_users', JSON.stringify(users));
  session={ email, name };
  localStorage.setItem('vp_session', JSON.stringify(session));
  updateNavAuth();
  closeModal('registerModal');
  showToast('¡Cuenta creada! Bienvenido, ' + name.split(' ')[0] + '!');
}

function logout(){
  session=null;
  localStorage.removeItem('vp_session');
  updateNavAuth();
  showToast('Sesión cerrada');
}

/* ── CHECKOUT ── */
let currentStep = 1;

function openCheckout(){
  if(Object.keys(cart).length===0){ showToast('Tu carrito está vacío'); return; }
  renderOrderSummary();
  goStep(1);
  toggleCart();
  openModal('checkoutModal');
}

function renderOrderSummary(){
  const keys=Object.keys(cart);
  const total=keys.reduce((s,k)=>s+cart[k].precio*cart[k].qty,0);
  const rows=keys.map(k=>`<div class="order-sum-row"><span>${cart[k].ico} ${cart[k].nom} x${cart[k].qty}</span><span>${fmt(cart[k].precio*cart[k].qty)}</span></div>`).join('');
  const html=rows+`<div class="order-sum-row total"><span>Total</span><span>${fmt(total)}</span></div>`;
  document.getElementById('orderSummary').innerHTML=html;
  document.getElementById('orderSummary2').innerHTML=html;
}

function goStep(n){
  currentStep=n;
  [1,2,3].forEach(i=>{
    document.getElementById('cstep'+i).classList.toggle('active',i===n);
    document.getElementById('csec'+i).classList.toggle('active',i===n);
  });
  document.getElementById('csecOk').classList.remove('active');
}

function finalizarCompra(){
  const metodo = document.querySelector('input[name="metodo"]:checked').value;
  if(metodo==='whatsapp'){
    const items=Object.values(cart).map(p=>`${p.nom} x${p.qty}`).join(', ');
    const total=Object.values(cart).reduce((s,p)=>s+p.precio*p.qty,0);
    const txt=encodeURIComponent(`Hola! Quiero hacer un pedido de VitalPaw:\n${items}\nTotal: ${fmt(total)}`);
    window.open('https://wa.me/5401168898428?text='+txt,'_blank');
  }
  [1,2,3].forEach(i=>{
    document.getElementById('csec'+i).classList.remove('active');
    document.getElementById('cstep'+i).classList.remove('active');
  });
  document.getElementById('csecOk').classList.add('active');
  cart={};
  updateCart();
}

/* ── FAQ ── */
document.querySelectorAll('.faq-q').forEach(q=>{
  q.addEventListener('click',()=>{
    const item=q.parentElement;
    const wasOpen=item.classList.contains('open');
    document.querySelectorAll('.faq-item').forEach(i=>i.classList.remove('open'));
    if(!wasOpen) item.classList.add('open');
  });
});

/* ── INIT ── */
updateNavAuth();
updateCart();
</script>
</body>
</html>
HTMLEOF
