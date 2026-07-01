<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Aqua Cart - Premium Aquarium Shop</title>
    
    <meta name="description" content="Premium quality fishes, filters, premium food and custom aquarium accessories in Karad, Satara.">
    <meta property="og:title" content="Smart Aqua Cart">
    <meta property="og:description" content="Premium Quality Fishes and Their Accessories">
    <meta name="theme-color" content="#0d1b2a">
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --bg-base: #060b13;
            --bg-surface: rgba(15, 23, 42, 0.6);
            --bg-card: rgba(30, 41, 59, 0.45);
            --border-glass: rgba(255, 255, 255, 0.08);
            --border-glow: rgba(0, 242, 254, 0.2);
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent-aqua: #00f2fe;
            --accent-emerald: #059669;
            --accent-gradient: linear-gradient(135deg, #00f2fe 0%, #4facfe 100%);
            --accent-glow: 0px 0px 20px rgba(0, 242, 254, 0.4);
            --radius-lg: 24px;
            --radius-md: 16px;
            --font-primary: 'Plus Jakarta Sans', sans-serif;
        }

        /* Alternate Themes Data Classes */
        body.theme-light {
            --bg-base: #f1f5f9; --bg-surface: rgba(255, 255, 255, 0.7); --bg-card: rgba(255, 255, 255, 0.9);
            --border-glass: rgba(15, 23, 42, 0.08); --text-main: #0f172a; --text-muted: #64748b;
        }
        body.theme-emerald {
            --accent-aqua: #10b981; --accent-gradient: linear-gradient(135deg, #10b981 0%, #059669 100%);
            --border-glow: rgba(16, 185, 129, 0.2); --accent-glow: 0px 0px 20px rgba(16, 185, 129, 0.4);
        }
        body.theme-royal {
            --accent-aqua: #8b5cf6; --accent-gradient: linear-gradient(135deg, #8b5cf6 0%, #6d28d9 100%);
            --border-glow: rgba(139, 92, 246, 0.2); --accent-glow: 0px 0px 20px rgba(139, 92, 246, 0.4);
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: var(--font-primary); -webkit-tap-highlight-color: transparent; }
        html { scroll-behavior: smooth; }
        body { background-color: var(--bg-base); color: var(--text-main); overflow-x: hidden; transition: background 0.3s, color 0.3s; }

        /* Loader & Core UI Elements */
        #loading-screen { position: fixed; inset: 0; background: var(--bg-base); z-index: 9999; display: flex; flex-direction: column; justify-content: center; align-items: center; gap: 1rem; transition: opacity 0.5s ease; }
        .spinner { width: 50px; height: 50px; border: 4px solid var(--border-glass); border-top-color: var(--accent-aqua); border-radius: 50%; animation: spin 1s linear infinite; }
        @keyframes spin { to { transform: rotate(360deg); } }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--bg-base); }
        ::-webkit-scrollbar-thumb { background: var(--border-glass); border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--accent-aqua); }

        /* Header & Navigation Glassmorphism */
        header { position: sticky; top: 0; z-index: 900; background: var(--bg-surface); backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px); border-bottom: 1px solid var(--border-glass); transition: all 0.3s ease; }
        .nav-container { max-width: 1400px; margin: 0 auto; padding: 1.25rem 2rem; display: flex; justify-content: space-between; align-items: center; }
        .logo-wrap { display: flex; flex-direction: column; cursor: pointer; user-select: none; }
        .logo-title { font-size: 1.6rem; font-weight: 800; tracking: -0.5px; background: var(--accent-gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; text-transform: uppercase; }
        .logo-tag { font-size: 0.65rem; font-weight: 600; color: var(--text-muted); tracking: 1px; margin-top: -2px; }
        .nav-actions { display: flex; align-items: center; gap: 1.5rem; }
        .nav-btn { background: none; border: none; color: var(--text-main); font-size: 1.3rem; cursor: pointer; position: relative; width: 44px; height: 44px; border-radius: 50%; display: flex; justify-content: center; align-items: center; transition: all 0.2s ease; border: 1px solid transparent; }
        .nav-btn:hover { background: var(--border-glass); border-color: var(--border-glass); color: var(--accent-aqua); transform: translateY(-2px); }
        .btn-badge { position: absolute; top: 2px; right: 2px; background: var(--accent-gradient); color: #000; font-size: 0.7rem; font-weight: 700; width: 18px; height: 18px; border-radius: 50%; display: flex; justify-content: center; align-items: center; }

        /* Hero Banner with Isometric Layers */
        .hero { position: relative; max-width: 1400px; margin: 2rem auto; padding: 4rem 2rem; border-radius: var(--radius-lg); overflow: hidden; background: radial-gradient(circle at 80% 20%, rgba(0, 242, 254, 0.15) 0%, transparent 50%), var(--bg-card); border: 1px solid var(--border-glass); display: flex; align-items: center; min-height: 450px; }
        .hero-content { max-width: 600px; z-index: 2; position: relative; }
        .hero-badge { display: inline-flex; align-items: center; gap: 0.5rem; padding: 0.5rem 1rem; background: rgba(0, 242, 254, 0.1); border: 1px solid var(--border-glow); border-radius: 30px; font-size: 0.8rem; font-weight: 600; color: var(--accent-aqua); margin-bottom: 1.5rem; }
        .hero-title { font-size: 3.5rem; font-weight: 800; line-height: 1.1; margin-bottom: 1.5rem; }
        .hero-title span { background: var(--accent-gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .hero-desc { color: var(--text-muted); font-size: 1.1rem; line-height: 1.6; margin-bottom: 2rem; }
        .hero-cta { display: inline-flex; align-items: center; gap: 0.75rem; padding: 1rem 2rem; background: var(--accent-gradient); color: #000; font-weight: 700; text-decoration: none; border-radius: var(--radius-md); box-shadow: var(--accent-glow); transition: all 0.3s ease; border: none; cursor: pointer; }
        .hero-cta:hover { transform: translateY(-3px) scale(1.02); filter: brightness(1.1); }
        .hero-bg-img { position: absolute; right: 0; top: 0; bottom: 0; width: 50%; background-size: cover; background-position: center; opacity: 0.65; mask-image: linear-gradient(to left, rgba(0,0,0,1) 60%, rgba(0,0,0,0)); -webkit-mask-image: linear-gradient(to left, rgba(0,0,0,1) 60%, rgba(0,0,0,0)); z-index: 1; }

        /* Main Container layout */
        main { max-width: 1400px; margin: 0 auto; padding: 0 2rem 5rem 2rem; }
        .section-head { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 2rem; margin-top: 4rem; }
        .section-info h2 { font-size: 2rem; font-weight: 800; }
        .section-info p { color: var(--text-muted); margin-top: 0.25rem; }

        /* Search & Filter Component UI */
        .controls-bar { display: flex; flex-direction: column; gap: 1.5rem; margin-bottom: 3rem; background: var(--bg-surface); padding: 1.5rem; border-radius: var(--radius-md); border: 1px solid var(--border-glass); }
        .search-wrapper { position: relative; width: 100%; }
        .search-wrapper i { position: absolute; left: 1.25rem; top: 50%; transform: translateY(-50%); color: var(--text-muted); }
        .search-input { width: 100%; padding: 1.1rem 1.25rem 1.1rem 3.2rem; background: rgba(0,0,0,0.25); border: 1px solid var(--border-glass); border-radius: var(--radius-md); color: #fff; font-size: 1rem; outline: none; transition: all 0.3s; }
        .search-input:focus { border-color: var(--accent-aqua); box-shadow: 0 0 15px rgba(0,242,254,0.15); }
        .categories-scroll { display: flex; gap: 0.75rem; overflow-x: auto; padding-bottom: 0.5rem; scrollbar-width: none; }
        .categories-scroll::-webkit-scrollbar { display: none; }
        .cat-btn { padding: 0.75rem 1.5rem; background: var(--bg-card); border: 1px solid var(--border-glass); border-radius: 30px; color: var(--text-muted); font-weight: 600; font-size: 0.9rem; cursor: pointer; transition: all 0.2s ease; white-space: nowrap; }
        .cat-btn.active, .cat-btn:hover { background: var(--accent-gradient); color: #000; border-color: transparent; font-weight: 700; transform: translateY(-2px); }

        /* Premium Product Card Grid */
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(290px, 1fr)); gap: 2rem; }
        .prod-card { background: var(--bg-card); border-radius: var(--radius-lg); border: 1px solid var(--border-glass); overflow: hidden; position: relative; transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1); display: flex; flex-direction: column; }
        .prod-card:hover { transform: translateY(-10px); border-color: var(--accent-aqua); box-shadow: var(--accent-glow), 0 20px 40px rgba(0,0,0,0.4); }
        
        .prod-img-box { position: relative; padding-top: 100%; background: #000; overflow: hidden; }
        .prod-img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1); }
        .prod-card:hover .prod-img { transform: scale(1.08) rotate(1deg); }
        .prod-badges { position: absolute; top: 1rem; left: 1rem; display: flex; flex-direction: column; gap: 0.5rem; z-index: 2; }
        .badge { padding: 0.4rem 0.8rem; border-radius: 8px; font-size: 0.7rem; font-weight: 700; text-transform: uppercase; color: #000; box-shadow: 0 4px 10px rgba(0,0,0,0.2); }
        .badge-hot { background: #ff3366; color: #fff; }
        .badge-sale { background: #00f2fe; color: #000; }
        .badge-stock { background: #64748b; color: #fff; }
        
        .prod-wish { position: absolute; top: 1rem; right: 1rem; background: rgba(15,23,42,0.6); border: 1px solid var(--border-glass); width: 40px; height: 40px; border-radius: 50%; display: flex; justify-content: center; align-items: center; color: #fff; cursor: pointer; backdrop-filter: blur(10px); z-index: 2; transition: all 0.2s; }
        .prod-wish:hover { transform: scale(1.1); background: rgba(255,51,102,0.2); color: #ff3366; border-color: #ff3366; }
        .prod-wish.active { background: #ff3366; color: #fff; border-color: #ff3366; }
        
        .prod-info { padding: 1.5rem; display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between; }
        .prod-cat { font-size: 0.75rem; font-weight: 700; color: var(--accent-aqua); text-transform: uppercase; tracking: 0.5px; margin-bottom: 0.5rem; }
        .prod-title { font-size: 1.1rem; font-weight: 700; line-height: 1.4; color: var(--text-main); margin-bottom: 1rem; cursor: pointer; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; height: 44px; }
        .prod-title:hover { color: var(--accent-aqua); }
        
        .prod-price-row { display: flex; align-items: baseline; gap: 0.75rem; margin-bottom: 1.25rem; }
        .price-current { font-size: 1.4rem; font-weight: 800; color: #fff; }
        .price-old { font-size: 1rem; text-decoration: line-through; color: var(--text-muted); }
        
        .prod-action-btn { width: 100%; padding: 0.9rem; background: rgba(255,255,255,0.05); border: 1px solid var(--border-glass); border-radius: var(--radius-md); color: var(--text-main); font-weight: 700; cursor: pointer; display: flex; justify-content: center; align-items: center; gap: 0.5rem; transition: all 0.2s ease; }
        .prod-action-btn:hover:not(:disabled) { background: var(--accent-gradient); color: #000; box-shadow: var(--accent-glow); border-color: transparent; }
        .prod-action-btn:disabled { opacity: 0.4; cursor: not-allowed; }

        /* Modals & Slide-Out Panels Drawers */
        .drawer-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.7); backdrop-filter: blur(8px); z-index: 1000; opacity: 0; pointer-events: none; transition: opacity 0.4s ease; }
        .drawer-overlay.open { opacity: 1; pointer-events: auto; }
        .drawer { position: fixed; top: 0; right: 0; bottom: 0; width: 100%; max-width: 500px; background: rgba(10,20,35,0.95); backdrop-filter: blur(30px); border-left: 1px solid var(--border-glass); z-index: 1001; transform: translateX(100%); transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1); display: flex; flex-direction: column; }
        .drawer.open { transform: translateX(0); }
        
        .drawer-header { padding: 1.5rem 2rem; border-bottom: 1px solid var(--border-glass); display: flex; justify-content: space-between; align-items: center; }
        .drawer-title { font-size: 1.4rem; font-weight: 800; display: flex; align-items: center; gap: 0.75rem; }
        .drawer-close { background: none; border: none; color: var(--text-main); font-size: 1.5rem; cursor: pointer; width: 40px; height: 40px; border-radius: 50%; display: flex; justify-content: center; align-items: center; border: 1px solid transparent; }
        .drawer-close:hover { background: var(--border-glass); border-color: var(--border-glass); }
        
        .drawer-body { flex-grow: 1; overflow-y: auto; padding: 2rem; }
        .drawer-footer { padding: 2rem; border-top: 1px solid var(--border-glass); background: rgba(0,0,0,0.2); }

        /* Cart Summary Items */
        .cart-item { display: flex; gap: 1rem; padding-bottom: 1.5rem; margin-bottom: 1.5rem; border-bottom: 1px solid var(--border-glass); position: relative; }
        .cart-item-img { width: 80px; height: 80px; object-fit: cover; border-radius: 12px; border: 1px solid var(--border-glass); }
        .cart-item-details { flex-grow: 1; display: flex; flex-direction: column; justify-content: space-between; }
        .cart-item-title { font-weight: 600; font-size: 1rem; line-height: 1.3; }
        .cart-item-price { font-weight: 700; color: var(--accent-aqua); }
        .cart-qty-ctrl { display: flex; align-items: center; gap: 0.25rem; background: rgba(0,0,0,0.2); border: 1px solid var(--border-glass); border-radius: 8px; width: fit-content; margin-top: 0.5rem; }
        .qty-btn { background: none; border: none; color: #fff; width: 32px; height: 32px; font-size: 0.9rem; cursor: pointer; display: flex; justify-content: center; align-items: center; }
        .qty-btn:hover { color: var(--accent-aqua); }
        .qty-val { width: 30px; text-align: center; font-size: 0.9rem; font-weight: 600; }
        .cart-item-remove { position: absolute; right: 0; bottom: 1.5rem; background: none; border: none; color: var(--text-muted); cursor: pointer; font-size: 1rem; }
        .cart-item-remove:hover { color: #ff3366; }
        
        .summary-row { display: flex; justify-content: space-between; font-size: 1.1rem; margin-bottom: 1rem; }
        .total-row { font-size: 1.4rem; font-weight: 800; color: #fff; border-top: 1px dashed var(--border-glass); padding-top: 1rem; margin-top: 1rem; }

        /* Form Inputs Styling */
        .form-group { margin-bottom: 1.25rem; }
        .form-group label { display: block; font-size: 0.85rem; font-weight: 600; color: var(--text-muted); margin-bottom: 0.5rem; text-transform: uppercase; }
        .form-control { width: 100%; padding: 0.9rem 1.25rem; background: rgba(0,0,0,0.3); border: 1px solid var(--border-glass); border-radius: var(--radius-md); color: #fff; font-size: 1rem; outline: none; }
        .form-control:focus { border-color: var(--accent-aqua); }

        /* Quickview Details Modal */
        .modal { position: fixed; inset: 0; z-index: 1100; display: flex; justify-content: center; align-items: center; padding: 2rem; opacity: 0; pointer-events: none; transition: opacity 0.3s; }
        .modal.open { opacity: 1; pointer-events: auto; }
        .modal-card { background: rgba(10,20,35,0.95); backdrop-filter: blur(30px); border: 1px solid var(--border-glass); width: 100%; max-width: 900px; border-radius: var(--radius-lg); display: grid; grid-template-columns: 1fr 1fr; overflow: hidden; position: relative; box-shadow: 0 30px 60px rgba(0,0,0,0.6); }
        .modal-close { position: absolute; top: 1.5rem; right: 1.5rem; z-index: 5; background: rgba(0,0,0,0.5); border: none; color: #fff; width: 44px; height: 44px; border-radius: 50%; display: flex; justify-content: center; align-items: center; cursor: pointer; }
        .modal-img-box { position: relative; background: #000; overflow: hidden; display: flex; justify-content: center; align-items: center; }
        .modal-img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.3s ease; cursor: zoom-in; }
        .modal-body { padding: 3rem 2.5rem; display: flex; flex-direction: column; justify-content: center; }

        /* Hidden Owner Panel Dashboard Styling */
        #admin-panel { max-width: 1400px; margin: 2rem auto; display: none; background: rgba(15,23,42,0.9); border: 1px solid var(--border-glow); border-radius: var(--radius-lg); padding: 2.5rem; box-shadow: 0 20px 50px rgba(0,0,0,0.5); }
        .admin-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-glass); padding-bottom: 1.5rem; margin-bottom: 2.5rem; }
        .admin-tabs { display: flex; gap: 1rem; border-bottom: 1px solid var(--border-glass); margin-bottom: 2rem; overflow-x: auto; padding-bottom: 2px; }
        .admin-tab { padding: 0.75rem 1.5rem; background: none; border: none; color: var(--text-muted); font-weight: 600; cursor: pointer; border-bottom: 2px solid transparent; }
        .admin-tab.active { color: var(--accent-aqua); border-bottom-color: var(--accent-aqua); }
        .admin-content-section { display: none; }
        .admin-content-section.active { display: block; }
        
        .admin-grid-two { display: grid; grid-template-columns: 1fr 2fr; gap: 2rem; }
        .admin-table-wrap { overflow-x: auto; background: rgba(0,0,0,0.2); border-radius: var(--radius-md); border: 1px solid var(--border-glass); }
        .admin-table { width: 100%; border-collapse: collapse; text-align: left; }
        .admin-table th { padding: 1rem; background: rgba(255,255,255,0.05); font-weight: 600; color: var(--text-muted); font-size: 0.85rem; text-transform: uppercase; }
        .admin-table td { padding: 1rem; border-bottom: 1px solid var(--border-glass); vertical-align: middle; }
        .admin-actions-cell { display: flex; gap: 0.5rem; }
        .mini-btn { padding: 0.4rem 0.8rem; border-radius: 6px; font-size: 0.8rem; font-weight: 600; border: 1px solid var(--border-glass); background: rgba(255,255,255,0.05); color: #fff; cursor: pointer; }
        .mini-btn:hover { background: var(--accent-aqua); color: #000; border-color: transparent; }
        .mini-btn-del:hover { background: #ff3366; color: #fff; }

        /* Floating Sticky Action Widgets */
        .floating-triggers { position: fixed; bottom: 2rem; right: 2rem; display: flex; flex-direction: column; gap: 0.75rem; z-index: 850; }
        .float-btn { width: 56px; height: 56px; border-radius: 50%; display: flex; justify-content: center; align-items: center; color: #fff; font-size: 1.5rem; text-decoration: none; box-shadow: 0 10px 25px rgba(0,0,0,0.4); transform: scale(1); transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275); position: relative; border: none; cursor: pointer; }
        .float-btn:hover { transform: scale(1.1) translateY(-3px); }
        .btn-wa { background: #25d366; box-shadow: 0 10px 25px rgba(37,211,102,0.3); }
        .btn-call { background: #00f2fe; color: #000; box-shadow: 0 10px 25px rgba(0,242,254,0.3); }
        .btn-totop { background: rgba(30,41,59,0.8); backdrop-filter: blur(10px); border: 1px solid var(--border-glass); opacity: 0; pointer-events: none; }
        .btn-totop.visible { opacity: 1; pointer-events: auto; }

        /* Toast Popup Alerts */
        .toast-container { position: fixed; top: 2rem; left: 50%; transform: translateX(-50%); z-index: 2000; display: flex; flex-direction: column; gap: 0.5rem; }
        .toast { background: rgba(15,23,42,0.9); border: 1px solid var(--accent-aqua); color: #fff; padding: 1rem 2rem; border-radius: 30px; box-shadow: var(--accent-glow); display: flex; align-items: center; gap: 0.75rem; font-weight: 600; font-size: 0.95rem; animation: toastIn 0.3s forwards, toastOut 0.3s cubic-bezier(0.16, 1, 0.3, 1) 2.7s forwards; }
        @keyframes toastIn { from { transform: translateY(-20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
        @keyframes toastOut { to { transform: translateY(-20px); opacity: 0; } }

        /* Structural Page Features Blocks */
        .benefits-section { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem; margin: 5rem 0; }
        .benefit-card { background: var(--bg-card); border: 1px solid var(--border-glass); padding: 2.5rem; border-radius: var(--radius-lg); text-align: center; transition: all 0.3s; }
        .benefit-card:hover { border-color: var(--border-glow); transform: translateY(-5px); }
        .benefit-icon { font-size: 2.5rem; background: var(--accent-gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 1.5rem; }
        .benefit-card h3 { font-size: 1.25rem; margin-bottom: 0.75rem; }
        .benefit-card p { color: var(--text-muted); font-size: 0.95rem; line-height: 1.5; }

        .faq-grid { display: flex; flex-direction: column; gap: 1rem; max-width: 800px; margin: 0 auto; }
        .faq-item { background: var(--bg-card); border: 1px solid var(--border-glass); border-radius: var(--radius-md); overflow: hidden; }
        .faq-q { padding: 1.25rem 2rem; font-weight: 700; display: flex; justify-content: space-between; align-items: center; cursor: pointer; }
        .faq-a { padding: 0 2rem; height: 0; overflow: hidden; color: var(--text-muted); line-height: 1.6; transition: all 0.3s ease; }
        .faq-item.open .faq-a { padding-bottom: 1.25rem; height: auto; }
        .faq-item.open .faq-q i { transform: rotate(180deg); color: var(--accent-aqua); }

        footer { border-top: 1px solid var(--border-glass); background: rgba(4,8,15,0.8); padding: 4rem 2rem 2rem 2rem; margin-top: 5rem; }
        .footer-grid { max-width: 1400px; margin: 0 auto; display: grid; grid-template-columns: 2fr repeat(auto-fit, minmax(200px, 1fr)); gap: 3rem; padding-bottom: 3rem; border-bottom: 1px solid var(--border-glass); }
        .footer-info h4 { font-size: 1.4rem; font-weight: 800; background: var(--accent-gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 1rem; }
        .footer-info p { color: var(--text-muted); line-height: 1.6; margin-bottom: 1.5rem; max-width: 350px; }
        .footer-socials { display: flex; gap: 1rem; }
        .footer-col h5 { font-size: 1.1rem; margin-bottom: 1.25rem; position: relative; }
        .footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 0.75rem; }
        .footer-col ul a { color: var(--text-muted); text-decoration: none; transition: color 0.2s; }
        .footer-col ul a:hover { color: var(--accent-aqua); }
        .footer-bottom { max-width: 1400px; margin: 0 auto; padding-top: 2rem; display: flex; justify-content: space-between; align-items: center; color: var(--text-muted); font-size: 0.9rem; flex-wrap: wrap; gap: 1rem; }

        /* Media Queries & Responsive Refinements */
        @media (max-width: 992px) {
            .hero { flex-direction: column; text-align: center; padding: 3rem 1.5rem; min-height: auto; }
            .hero-content { max-width: 100%; margin-bottom: 2rem; display: flex; flex-direction: column; align-items: center; }
            .hero-title { font-size: 2.5rem; }
            .hero-bg-img { position: relative; width: 100%; height: 250px; mask-image: none; -webkit-mask-image: none; border-radius: var(--radius-md); opacity: 0.9; }
            .modal-card { grid-template-columns: 1fr; max-height: 90vh; overflow-y: auto; }
            .modal-body { padding: 2rem 1.5rem; }
            .admin-grid-two { grid-template-columns: 1fr; }
        }
        @media (max-width: 576px) {
            .nav-container { padding: 1rem; }
            .logo-title { font-size: 1.3rem; }
            main { padding: 0 1rem 4rem 1rem; }
            .grid { grid-template-columns: 1fr; }
            .drawer-body { padding: 1.25rem; }
        }
    </style>
</head>
<body>

    <div id="loading-screen">
        <div class="spinner"></div>
        <p style="font-weight:600; letter-spacing:1px; color:var(--text-muted);">SMART AQUA CART</p>
    </div>

    <header>
        <div class="nav-container">
            <div class="logo-wrap" id="main-logo-trigger">
                <span class="logo-title" id="display-shop-name">Smart Aqua Cart</span>
                <span class="logo-tag" id="display-shop-tagline">Premium Quality Fishes & Accessories</span>
            </div>
            <div class="nav-actions">
                <button class="nav-btn" onclick="toggleDrawer('wishlist-drawer')" title="View Wishlist">
                    <i class="fa-regular fa-heart"></i>
                    <span class="btn-badge" id="wishlist-count">0</span>
                </button>
                <button class="nav-btn" onclick="toggleDrawer('cart-drawer')" title="Open Cart">
                    <i class="fa-solid fa-bag-shopping"></i>
                    <span class="btn-badge" id="cart-count">0</span>
                </button>
                <button class="nav-btn" onclick="triggerAdminAuth()" title="System Configuration">
                    <i class="fa-solid fa-gear"></i>
                </button>
            </div>
        </div>
    </header>

    <section id="admin-panel">
        <div class="admin-header">
            <div>
                <h2>Store Management Console</h2>
                <p>Configure inventories, adjust details, or export system payloads instantly</p>
            </div>
            <button class="hero-cta" style="background:#ff3366; color:#fff; box-shadow:none; padding:0.6rem 1.2rem;" onclick="exitAdminMode()">Exit Dashboard</button>
        </div>

        <div class="admin-tabs">
            <button class="admin-tab active" onclick="switchAdminTab(event, 'adm-products')">Products Base</button>
            <button class="admin-tab" onclick="switchAdminTab(event, 'adm-categories')">Category Matrix</button>
            <button class="admin-tab" onclick="switchAdminTab(event, 'adm-store')">Metadata & Layout</button>
            <button class="admin-tab" onclick="switchAdminTab(event, 'adm-backup')">Payload Utilities</button>
        </div>

        <div id="adm-products" class="admin-content-section active">
            <div class="admin-grid-two">
                <form id="product-upsert-form" onsubmit="handleProductSubmit(event)" style="background:rgba(0,0,0,0.2); padding:1.5rem; border-radius:var(--radius-md); border:1px solid var(--border-glass);">
                    <h3 id="form-action-title" style="margin-bottom:1.5rem;">Add Master Product</h3>
                    <input type="hidden" id="edit-prod-id">
                    
                    <div class="form-group">
                        <label>Product Label Name</label>
                        <input type="text" id="form-p-name" class="form-control" required>
                    </div>
                    <div class="form-group" style="display:grid; grid-template-columns:1fr 1fr; gap:1rem;">
                        <div>
                            <label>Base Price (₹)</label>
                            <input type="number" id="form-p-price" class="form-control" required>
                        </div>
                        <div>
                            <label>Offer Price (₹)</label>
                            <input type="number" id="form-p-offer" class="form-control">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Assigned Catalog Category</label>
                        <select id="form-p-cat" class="form-control" required style="background:#0a1423;"></select>
                    </div>
                    <div class="form-group">
                        <label>Direct Image Link (ImgBB Direct URL)</label>
                        <input type="url" id="form-p-img" class="form-control" required>
                    </div>
                    <div class="form-group" style="display:grid; grid-template-columns:1fr 1fr; gap:1rem; margin-top:1.5rem;">
                        <label style="display:flex; align-items:center; gap:0.5rem; cursor:pointer; text-transform:none;">
                            <input type="checkbox" id="form-p-featured"> Mark as ⭐ Featured
                        </label>
                        <label style="display:flex; align-items:center; gap:0.5rem; cursor:pointer; text-transform:none;">
                            <input type="checkbox" id="form-p-bestseller"> Mark as 🔥 Best Seller
                        </label>
                    </div>
                    <button type="submit" class="hero-cta" style="width:100%; justify-content:center; margin-top:1.5rem;">Commit Record to Storage</button>
                    <button type="button" id="form-cancel-edit" class="mini-btn" style="width:100%; margin-top:0.5rem; display:none;" onclick="resetProductForm()">Cancel Modifications</button>
                </form>

                <div>
                    <div style="margin-bottom:1rem; display:flex; gap:1rem;">
                        <input type="text" id="admin-search-input" class="form-control" placeholder="Filter active catalog records..." oninput="renderAdminProducts()">
                    </div>
                    <div class="admin-table-wrap">
                        <table class="admin-table">
                            <thead>
                                <tr>
                                    <th>Asset</th>
                                    <th>Pricing Structure</th>
                                    <th>Status Metrics</th>
                                    <th>Layout Execution</th>
                                    <th>Operations</th>
                                </tr>
                            </thead>
                            <tbody id="admin-products-rows"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>

        <div id="adm-categories" class="admin-content-section">
            <div class="admin-grid-two">
                <div style="background:rgba(0,0,0,0.2); padding:1.5rem; border-radius:var(--radius-md); border:1px solid var(--border-glass);">
                    <h3 style="margin-bottom:1.25rem;">Inject New Category Entry</h3>
                    <div class="form-group">
                        <label>Unique Category Title</label>
                        <input type="text" id="new-cat-name" class="form-control" placeholder="e.g., Aquascaping Elements">
                    </div>
                    <button class="hero-cta" style="width:100%; justify-content:center;" onclick="createNewCategory()">Append Category Definition</button>
                </div>
                <div class="admin-table-wrap">
                    <table class="admin-table">
                        <thead>
                            <tr>
                                <th>Category Name String</th>
                                <th style="text-align:right;">Operations</th>
                            </tr>
                        </thead>
                        <tbody id="admin-categories-rows"></tbody>
                    </table>
                </div>
            </div>
        </div>

        <div id="adm-store" class="admin-content-section">
            <form onsubmit="saveStoreSettings(event)" style="display:grid; grid-template-columns:1fr 1fr; gap:2rem;">
                <div style="background:rgba(0,0,0,0.2); padding:1.5rem; border-radius:var(--radius-md); border:1px solid var(--border-glass); display:flex; flex-direction:column; gap:1.25rem;">
                    <h3>Corporate Core Meta</h3>
                    <div class="form-group">
                        <label>Business Title Label</label>
                        <input type="text" id="cfg-shop-name" class="form-control">
                    </div>
                    <div class="form-group">
                        <label>Tagline Subtext</label>
                        <input type="text" id="cfg-shop-tagline" class="form-control">
                    </div>
                    <div class="form-group" style="display:grid; grid-template-columns:1fr 1fr; gap:1rem;">
                        <div>
                            <label>Primary Telephone Line</label>
                            <input type="text" id="cfg-shop-phone" class="form-control">
                        </div>
                        <div>
                            <label>WhatsApp Routing Number</label>
                            <input type="text" id="cfg-shop-wa" class="form-control">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Support Email Address</label>
                        <input type="email" id="cfg-shop-email" class="form-control">
                    </div>
                    <div class="form-group">
                        <label>Geographic Physical Address</label>
                        <input type="text" id="cfg-shop-address" class="form-control">
                    </div>
                </div>

                <div style="background:rgba(0,0,0,0.2); padding:1.5rem; border-radius:var(--radius-md); border:1px solid var(--border-glass); display:flex; flex-direction:column; gap:1.25rem;">
                    <h3>Theming, Assets & Banners</h3>
                    <div class="form-group">
                        <label>Primary Hero Showcase Image (Direct link)</label>
                        <input type="url" id="cfg-hero-img" class="form-control">
                    </div>
                    <div class="form-group">
                        <label>Formspree Processing Endpoint Token</label>
                        <input type="text" id="cfg-formspree-id" class="form-control" placeholder="e.g., xanybgrw">
                    </div>
                    <div class="form-group">
                        <label>Active Client UI System Theme</label>
                        <select id="cfg-theme" class="form-control" style="background:#0a1423;" onchange="applyGlobalTheme(this.value)">
                            <option value="dark">Deep Ocean Obsidian (Dark Theme)</option>
                            <option value="light">Reflective Glass Prism (Light Theme)</option>
                            <option value="emerald">Coral Reef Emerald (Green Highlight)</option>
                            <option value="royal">Abyssal Kingdom Royal (Purple Gold Glow)</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Footer Brand Summary Note</label>
                        <input type="text" id="cfg-footer-text" class="form-control">
                    </div>
                    <button type="submit" class="hero-cta" style="margin-top:auto; justify-content:center;">Commit Profile Transformations</button>
                </div>
            </form>
        </div>

        <div id="adm-backup" class="admin-content-section">
            <div style="background:rgba(0,0,0,0.2); padding:2rem; border-radius:var(--radius-md); border:1px solid var(--border-glass); text-align:center; max-width:600px; margin:0 auto;">
                <i class="fa-solid fa-database" style="font-size:3rem; margin-bottom:1.5rem; color:var(--accent-aqua);"></i>
                <h3 style="margin-bottom:1rem;">Export or Restructure Database Payloads</h3>
                <p style="color:var(--text-muted); margin-bottom:2rem; font-size:0.95rem;">Manage the persistent state machine stored in this terminal. You can extract backups as plain JSON or deploy standard datasets.</p>
                
                <div style="display:flex; flex-direction:column; gap:1rem;">
                    <button class="hero-cta" style="justify-content:center;" onclick="exportStoreDataPayload()">
                        <i class="fa-solid fa-download"></i> Extract Backup (JSON Object Document)
                    </button>
                    
                    <label class="hero-cta" style="justify-content:center; background:rgba(255,255,255,0.05); border:1px solid var(--border-glass); box-shadow:none; color:#fff; cursor:pointer;">
                        <i class="fa-solid fa-upload"></i> Restore Backup Payload Document
                        <input type="file" id="import-payload-file" accept=".json" style="display:none;" onchange="importStoreDataPayload(event)">
                    </label>
                    
                    <button class="hero-cta" style="justify-content:center; background:#ff3366; color:#fff; box-shadow:none;" onclick="hardResetStorePipeline()">
                        <i class="fa-solid fa-trash-can"></i> Factory Reset Ecosystem Database
                    </button>
                </div>
            </div>
        </div>
    </section>

    <section class="hero" id="home-hero-banner">
        <div class="hero-content">
            <div class="hero-badge">
                <i class="fa-solid fa-certificate"></i> Verified Importer Satara District
            </div>
            <h1 class="hero-title">Elevate Your Space with <span>Underwater Masterpieces</span></h1>
            <p class="hero-desc">Discover pristine local handpicked livestock, medical-grade biological filtration mechanics, and premium high-growth formula provisions tailored for exquisite aquascapes.</p>
            <button class="hero-cta" onclick="document.getElementById('catalog-anchor').scrollIntoView();">
                Explore Premium Collection <i class="fa-solid fa-arrow-right-long"></i>
            </button>
        </div>
        <div class="hero-bg-img" id="display-hero-img"></div>
    </section>

    <main>
        <div id="catalog-anchor" style="position:relative; top:-100px;"></div>
        
        <div class="section-head" id="featured-section-title">
            <div class="section-info">
                <h2>Curated Showpieces</h2>
                <p>Top shelf exotic choices and highly recommended configurations</p>
            </div>
        </div>
        <div class="grid" id="featured-products-grid" style="margin-bottom:4rem;"></div>

        <div class="section-head">
            <div class="section-info">
                <h2>Enterprise Master Catalog</h2>
                <p>Browse through our complete ecosystem collection with advanced real-time lookups</p>
            </div>
        </div>

        <div class="controls-bar">
            <div class="search-wrapper">
                <i class="fa-solid fa-magnifying-glass"></i>
                <input type="text" id="client-search-input" class="search-input" placeholder="Query products by name, feature set, or taxonomic classification..." oninput="handleClientLookup()">
            </div>
            <div class="categories-scroll" id="client-categories-filter-bar"></div>
        </div>

        <div class="grid" id="master-products-grid"></div>

        <section class="benefits-section">
            <div class="benefit-card">
                <i class="fa-solid fa-shield-halved benefit-icon"></i>
                <h3>Zero Compromise Health</h3>
                <p>Every organism undergoes a complete multi-tier therapeutic isolation regimen before becoming available for local distribution.</p>
            </div>
            <div class="benefit-card">
                <i class="fa-solid fa-user-tie benefit-icon"></i>
                <h3>Expert Consulting</h3>
                <p>Get professional water-parameter balancing, nitrogen ecosystem validation, and strategic architecture advisory services directly from our staff.</p>
            </div>
            <div class="benefit-card">
                <i class="fa-solid fa-truck-ramp-box benefit-icon"></i>
                <h3>Safe Local Transit</h3>
                <p>Securely packed in pure oxygenated thermal containers to guarantee ideal transition loops to your display tanks.</p>
            </div>
        </section>

        <section style="margin:5rem 0;">
            <div style="text-align:center; margin-bottom:3rem;">
                <h2 style="font-size:2rem; font-weight:800;">Operational Knowledge Base</h2>
                <p style="color:var(--text-muted); margin-top:0.25rem;">Everything you need to know about placing on-demand acquisition orders</p>
            </div>
            <div class="faq-grid">
                <div class="faq-item">
                    <div class="faq-q" onclick="toggleFaqAccordion(this)">How does this portal process zero-cost checkout? <i class="fa-solid fa-chevron-down"></i></div>
                    <div class="faq-a">This premium ecosystem runs without high merchant gateways. Orders compile into structured cryptographic data profiles dispatched directly to our dispatch counter via email. Our logistics team then reaches out to you instantly via WhatsApp to coordinate delivery logistics.</div>
                </div>
                <div class="faq-item">
                    <div class="faq-q" onclick="toggleFaqAccordion(this)">Can I order exotic variants not registered in the matrix? <i class="fa-solid fa-chevron-down"></i></div>
                    <div class="faq-a">Absolutely. Use the dedicated WhatsApp interface node directly or include any targeted requests in the custom submission field inside the checkout sequence form panel.</div>
                </div>
            </div>
        </section>
    </main>

    <div class="drawer-overlay" id="cart-drawer-overlay" onclick="toggleDrawer('cart-drawer')"></div>
    <div class="drawer" id="cart-drawer">
        <div class="drawer-header">
            <span class="drawer-title"><i class="fa-solid fa-box-open" style="color:var(--accent-aqua)"></i> Acquisition Manifest</span>
            <button class="drawer-close" onclick="toggleDrawer('cart-drawer')"><i class="fa-solid fa-xmark"></i></button>
        </div>
        <div class="drawer-body" id="cart-items-container"></div>
        <div class="drawer-footer" id="cart-summary-footer" style="display:none;">
            <div class="summary-row"><span>Items Allocation Total:</span><span id="cart-subtotal-val">₹0</span></div>
            <div class="summary-row total-row"><span>Grand Aggregate:</span><span id="cart-grandtotal-val" style="color:var(--accent-aqua)">₹0</span></div>
            <button class="hero-cta" style="width:100%; justify-content:center; margin-top:1.5rem;" onclick="showCheckoutSequenceForm()">Advance to Verification Dispatch</button>
        </div>
    </div>

    <div class="drawer-overlay" id="wishlist-drawer-overlay" onclick="toggleDrawer('wishlist-drawer')"></div>
    <div class="drawer" id="wishlist-drawer">
        <div class="drawer-header">
            <span class="drawer-title"><i class="fa-solid fa-heart" style="color:#ff3366"></i> Saved Showpieces</span>
            <button class="drawer-close" onclick="toggleDrawer('wishlist-drawer')"><i class="fa-solid fa-xmark"></i></button>
        </div>
        <div class="drawer-body" id="wishlist-items-container"></div>
    </div>

    <div class="drawer-overlay" id="checkout-drawer-overlay" onclick="toggleDrawer('checkout-drawer')"></div>
    <div class="drawer" id="checkout-drawer">
        <div class="drawer-header">
            <span class="drawer-title"><i class="fa-solid fa-file-invoice-dollar" style="color:var(--accent-aqua)"></i> Dispatch Verification Form</span>
            <button class="drawer-close" onclick="toggleDrawer('checkout-drawer')"><i class="fa-solid fa-xmark"></i></button>
        </div>
        <div class="drawer-body">
            <form id="checkout-submission-form" onsubmit="handleOrderCheckoutExecution(event)">
                <input type="hidden" name="_subject" value="New Enterprise Manifest Order Confirmation Target">
                <input type="hidden" name="Order_Summary_Matrix" id="hidden-email-summary">
                
                <div class="form-group">
                    <label>Client Full Name</label>
                    <input type="text" name="Client_Name" class="form-control" required placeholder="e.g., Aniket Chavan">
                </div>
                <div class="form-group">
                    <label>Active Contact Cellular Line</label>
                    <input type="tel" name="Client_Phone" class="form-control" required placeholder="e.g., 9876543210">
                </div>
                <div class="form-group">
                    <label>Geographic Delivery Drop Location Address</label>
                    <textarea name="Client_Destination" class="form-control" rows="3" required placeholder="Provide complete house/shop location coordinates..." style="resize:none; font-family:inherit;"></textarea>
                </div>
                <div class="form-group">
                    <label>Custom Setup Directives / Logistics Notes</label>
                    <textarea name="Logistics_Directives" class="form-control" rows="2" placeholder="e.g., Deliver post 18:00 hrs or bring extra ecosystem water conditioner..." style="resize:none; font-family:inherit;"></textarea>
                </div>
                
                <div style="background:rgba(0,242,254,0.05); border:1px solid var(--border-glow); padding:1rem; border-radius:var(--radius-md); margin-top:2rem;">
                    <p style="font-size:0.85rem; line-height:1.4; color:var(--text-muted);"><i class="fa-solid fa-circle-info" style="color:var(--accent-aqua)"></i> Clicking submit securely transmits this manifest data package. The clearing system will automatically reset your temporary cache elements.</p>
                </div>
                
                <button type="submit" class="hero-cta" style="width:100%; justify-content:center; margin-top:1.5rem;">Transmit Encrypted Order Bundle</button>
            </form>
        </div>
    </div>

    <div class="drawer-overlay" id="quickview-modal-overlay" onclick="closeQuickviewModal()"></div>
    <div class="modal" id="quickview-modal">
        <div class="modal-card">
            <button class="modal-close" onclick="closeQuickviewModal()"><i class="fa-solid fa-xmark"></i></button>
            <div class="modal-img-box">
                <img id="qv-target-image" src="" alt="Target Profile Image Spec" class="modal-img" onmousemove="executeImageZoomLens(event)" onmouseleave="resetImageZoomLens()">
            </div>
            <div class="modal-body">
                <span id="qv-target-category" class="prod-cat">Catalog Entry</span>
                <h2 id="qv-target-title" style="font-size:1.8rem; margin:0.5rem 0 1rem 0; font-weight:800; line-height:1.2;">Asset Title Header</h2>
                <div class="prod-price-row">
                    <span id="qv-target-price" class="price-current" style="font-size:2rem;">₹0</span>
                    <span id="qv-target-oldprice" class="price-old" style="font-size:1.3rem;"></span>
                </div>
                <p id="qv-target-desc" style="color:var(--text-muted); line-height:1.6; margin-bottom:2rem; font-size:0.95rem;">Premium architecture configuration optimization standard parameters specification sheet placeholder text.</p>
                
                <div id="qv-action-area-wrapper"></div>
                
                <div style="margin-top:2rem; border-top:1px solid var(--border-glass); padding-top:1.5rem;">
                    <span style="font-size:0.8rem; font-weight:700; text-transform:uppercase; color:var(--text-muted); display:block; margin-bottom:0.75rem;">Share Asset Specification Link</span>
                    <button class="mini-btn" onclick="copyAssetShareNetworkLink()"><i class="fa-regular fa-copy"></i> Duplicate Link Route</button>
                </div>
            </div>
        </div>
    </div>

    <div class="floating-triggers">
        <button class="float-btn btn-totop" id="scroll-to-top-anchor" onclick="window.scrollTo({top:0, behavior:'smooth'})" title="Top"><i class="fa-solid fa-arrow-up"></i></button>
        <a href="tel:7350039389" id="widget-call-route" class="float-btn btn-call" title="Call Operations"><i class="fa-solid fa-phone"></i></a>
        <a href="https://wa.me/917350039389" id="widget-wa-route" target="_blank" class="float-btn btn-wa" title="WhatsApp Counter"><i class="fa-solid fa-whatsapp"></i></a>
    </div>

    <div class="toast-container" id="toast-rendering-channel"></div>

    <footer>
        <div class="footer-grid">
            <div class="footer-info">
                <h4 id="footer-display-brand">Smart Aqua Cart</h4>
                <p id="footer-display-tag">Premium Quality Fishes and Their Accessories</p>
                <div class="footer-socials">
                    <a href="#" class="nav-btn"><i class="fa-brands fa-instagram"></i></a>
                    <a href="#" class="nav-btn"><i class="fa-brands fa-facebook"></i></a>
                    <a href="#" class="nav-btn"><i class="fa-brands fa-youtube"></i></a>
                </div>
            </div>
            <div class="footer-col">
                <h5>Operational Categories</h5>
                <ul>
                    <li><a href="javascript:void(0)" onclick="executeCatalogCategoryFilter('Live Fishes')">Premium Live Fishes</a></li>
                    <li><a href="javascript:void(0)" onclick="executeCatalogCategoryFilter('Fish Food')">Optimized Nutrition Feeds</a></li>
                    <li><a href="javascript:void(0)" onclick="executeCatalogCategoryFilter('Filters')">Advanced Fluid Filtration</a></li>
                    <li><a href="javascript:void(0)" onclick="executeCatalogCategoryFilter('Turtle food')">Specialty Reptile Diet</a></li>
                </ul>
            </div>
            <div class="footer-col">
                <h5>Facility Parameters</h5>
                <ul>
                    <li><span style="color:var(--text-muted); display:block; margin-bottom:0.25rem;"><i class="fa-solid fa-location-dot" style="color:var(--accent-aqua)"></i> Geographic Hub:</span> <span id="footer-display-address">Karad, Satara, MH</span></li>
                    <li><span style="color:var(--text-muted); display:block; margin-bottom:0.25rem;"><i class="fa-solid fa-envelope" style="color:var(--accent-aqua)"></i> Secure Wire Line:</span> <span id="footer-display-email">smartaquariumkarad634@gmail.com</span></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <span>&copy; 2026 Smart Aqua Cart Network. All Rights Reserved. Development Paradigm Phase Zero Engine.</span>
            <span>Locally Engineered for Satara State Supply Chains</span>
        </div>
    </footer>

    <script>
        // System Master Baseline Dataset Core Definition
        const MASTER_ECOSYSTEM_INITIAL_PRODUCTS = [
            { id: "p1", name: "Bluepet Aquarium Powerfilter 6000F", price: 320, category: "Filters", img: "https://i.ibb.co/4ZxR9JpS/1782745859148.webp", isStock: true, featured: true, bestseller: false, description: "High-performance mechanical fluid loop processing unit tailored for clear tank stability." },
            { id: "p2", name: "Bluepet Aquarium Powerfilter 1000F", price: 350, category: "Filters", img: "https://i.ibb.co/Z6D6DWRM/product-jpeg.jpg", isStock: true, featured: false, bestseller: true, description: "Mid-tier silent distribution pump optimized for small/medium environments requiring uniform flow vectors." },
            { id: "p3", name: "Premium sponge filter XF-380", price: 250, category: "Filters", img: "https://i.ibb.co/Jjdm4N7b/g-Iz-Ozi-HU.webp", isStock: true, featured: true, bestseller: false, description: "Medical-grade biofiltration block optimizing colony maturation spaces for nitrifying cultures." },
            { id: "p4", name: "Premium Sponge Filter XF-280", price: 200, category: "Filters", img: "https://i.ibb.co/dJHDzpLN/71p4-Sso-Vvj-L.jpg", isStock: true, featured: false, bestseller: false, description: "Compact design biological fluid treatment element for safe nursery systems housing fry." },
            { id: "p5", name: "Aquarium Airpump For fishes", price: 200, category: "Filters", img: "https://i.ibb.co/rRgyjSwj/portable-aquarium-air-pump.jpg", isStock: true, featured: false, bestseller: false, description: "Silent continuous high-volume atmospheric distribution air pump ensuring optimal oxygen balance." },
            { id: "p6", name: "6 in 1 Biological Sponge", price: 280, category: "Filters", img: "https://i.ibb.co/tPM0vQdL/1683465900149-SKU-0046-0.webp", isStock: true, featured: false, bestseller: true, description: "Multi-layered mechanical foam pad set built to capture fine physical particulate matter." },
            { id: "p7", name: "Best Quality Siphon Pipe", price: 180, category: "Filters", img: "https://i.ibb.co/DHPpFDLN/51j0-X8-B5-KQL.jpg", isStock: true, featured: false, bestseller: false, description: "Manual vacuum water exchange tool designed for fast gravel bed cleanup operations." },
            { id: "p8", name: "Premium Colour Enhancing Royal Arowana Food (100gm)", price: 250, category: "Fish Food", img: "https://i.ibb.co/HTmSKwCB/71c-OFRBmi-PL.jpg", isStock: true, featured: true, bestseller: true, description: "Pro-level dynamic astaxanthin element formulation designed to optimize lipid coloration patterns." },
            { id: "p9", name: "Taiyo Turtle Food 250gm", price: 250, category: "Turtle food", img: "https://i.ibb.co/ccnMLzTW/51yv-UMAh-P6-L-AC-UF1000-1000-QL80.jpg", isStock: true, featured: false, bestseller: false, description: "High-calcium floating sticks designed to encourage uniform shell growth and maintain clear water conditions." },
            { id: "p10", name: "Tokyo Gold turtle food 500gm", price: 350, category: "Turtle food", img: "https://i.ibb.co/5Xc9t7DZ/7183b1-K6ah-L.jpg", isStock: true, featured: false, bestseller: false, description: "Enriched nutrient profile supporting immune resistance markers and vital organ longevity." },
            { id: "p11", name: "Taiyo Pink Fish Food 1kg", price: 550, category: "Fish Food", img: "https://i.ibb.co/gbCY2zb9/61-Sf-T-xt-Uo-L.jpg", isStock: true, featured: false, bestseller: false, description: "Bulk economy packaging ideal for multi-tank maintenance facilities and community feeds." },
            { id: "p12", name: "Taiyo Pink Fish Food 500gm", price: 350, category: "Fish Food", img: "https://i.ibb.co/ymJx94d5/Taiyo-Pink.png", isStock: true, featured: false, bestseller: false, description: "Standard high-palatability feed designed for immediate acceptance by diverse tropical species." },
            { id: "p13", name: "Opalfin Premium Quality Ultrafine Fish food (100gm)", price: 120, category: "Fish Food", img: "https://i.ibb.co/M53dPDy9/IMG-20260629-214330.jpg", isStock: true, featured: false, bestseller: false, description: "Micro-milled slow-sinking granules engineered for mid-water neon and small community schools." },
            { id: "p14", name: "Opalfin Nutrimax Fish Food", price: 100, category: "Fish Food", img: "https://i.ibb.co/6Rbdg0JV/IMG-20260629-202101.jpg", isStock: true, featured: false, bestseller: false, description: "Daily nutrient balance compound loaded with marine trace enzymes to boost metabolic performance." },
            { id: "p15", name: "Opalfin Xtrabite Fish Food Pellets 100gm", price: 120, category: "Fish Food", img: "https://i.ibb.co/M53dPDy9/IMG-20260629-214330.jpg", isStock: true, featured: false, bestseller: false, description: "High protein extrusion pellets triggering aggressive consumption responses from medium chiclids." },
            { id: "p16", name: "Opalfin Guppy Plus", price: 150, category: "Fish Food", img: "https://i.ibb.co/LDTmp86h/IMG-20260629-202123.jpg", isStock: true, featured: false, bestseller: false, description: "Specialty tailored micro-flakes mixed with immune enhancers protecting delicate caudal fins." },
            { id: "p17", name: "Optimum Premium Fish Food 100gm", price: 80, category: "Fish Food", img: "https://i.ibb.co/HDtWZtK8/Untitleddesign-64-fb49fadc-f93d-47f9-ae9c-ccdd929f4e3c.png", isStock: true, featured: false, bestseller: false, description: "Classic reliable foundation baseline choice for all common variety community setups." }
        ];

        const MASTER_INITIAL_CATEGORIES = ["All Assets", "Live Fishes", "Fish Food", "Filters", "Turtle food", "Aquascaping Elements"];

        const MASTER_DEFAULT_PROFILE = {
            shopName: "Smart Aqua Cart", tagline: "Premium Quality Fishes and Their Accessories",
            phone: "7350039389", waNumber: "917350039389", email: "smartaquariumkarad634@gmail.com",
            address: "Karad, Dist - Satara, Maharashtra", heroImg: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&q=80&w=1200",
            formspreeId: "", theme: "dark", footerText: "Smart Aqua Cart Premium Network Framework Node"
        };

        // System Runtime Application State
        let storeProducts = [];
        let storeCategories = [];
        let storeConfig = {};
        let shoppingCart = [];
        let itemWishlist = [];
        let selectedCategoryFilter = "All Assets";
        let activeAdminTargetId = null;

        // Application Initialization Lifecycle
        window.addEventListener('DOMContentLoaded', () => {
            initializeDatabaseInfrastructure();
            synchronizeUIMetadataElements();
            renderApplicationEcosystem();
            setupInteractiveLogoTrigger();
            
            // Clear Loader
            setTimeout(() => {
                const loader = document.getElementById('loading-screen');
                if (loader) loader.style.opacity = '0';
                setTimeout(() => loader?.remove(), 500);
            }, 600);

            // Scroll Widget Visibility
            window.addEventListener('scroll', () => {
                const btn = document.getElementById('scroll-to-top-anchor');
                if(window.scrollY > 400) btn.classList.add('visible');
                else btn.classList.remove('visible');
            });
        });

        function initializeDatabaseInfrastructure() {
            if(!localStorage.getItem('sac_products')) {
                localStorage.setItem('sac_products', JSON.stringify(MASTER_ECOSYSTEM_INITIAL_PRODUCTS));
            }
            if(!localStorage.getItem('sac_categories')) {
                localStorage.setItem('sac_categories', JSON.stringify(MASTER_INITIAL_CATEGORIES));
            }
            if(!localStorage.getItem('sac_config')) {
                localStorage.setItem('sac_config', JSON.stringify(MASTER_DEFAULT_PROFILE));
            }
            
            storeProducts = JSON.parse(localStorage.getItem('sac_products'));
            storeCategories = JSON.parse(localStorage.getItem('sac_categories'));
            storeConfig = JSON.parse(localStorage.getItem('sac_config'));
            shoppingCart = JSON.parse(localStorage.getItem('sac_cart')) || [];
            itemWishlist = JSON.parse(localStorage.getItem('sac_wishlist')) || [];
        }

        function pushStateToLocalStorage() {
            localStorage.setItem('sac_products', JSON.stringify(storeProducts));
            localStorage.setItem('sac_categories', JSON.stringify(storeCategories));
            localStorage.setItem('sac_config', JSON.stringify(storeConfig));
            localStorage.setItem('sac_cart', JSON.stringify(shoppingCart));
            localStorage.setItem('sac_wishlist', JSON.stringify(itemWishlist));
        }

        function synchronizeUIMetadataElements() {
            document.getElementById('display-shop-name').innerText = storeConfig.shopName;
            document.getElementById('display-shop-tagline').innerText = storeConfig.tagline;
            document.title = `${storeConfig.shopName} - Premium Aquarium Store`;
            document.getElementById('display-hero-img').style.backgroundImage = `url('${storeConfig.heroImg}')`;
            
            // Sync Footer Elements
            document.getElementById('footer-display-brand').innerText = storeConfig.shopName;
            document.getElementById('footer-display-tag').innerText = storeConfig.tagline;
            document.getElementById('footer-display-address').innerText = storeConfig.address;
            document.getElementById('footer-display-email').innerText = storeConfig.email;
            
            // Communications Routing
            document.getElementById('widget-call-route').href = `tel:${storeConfig.phone}`;
            document.getElementById('widget-wa-route').href = `https://wa.me/${storeConfig.waNumber}`;
            
            applyGlobalTheme(storeConfig.theme);
            updateWidgetCounters();
        }

        function applyGlobalTheme(themeString) {
            document.body.className = ''; 
            if(themeString !== 'dark') {
                document.body.classList.add(`theme-${themeString}`);
            }
            storeConfig.theme = themeString;
        }

        function updateWidgetCounters() {
            document.getElementById('cart-count').innerText = shoppingCart.reduce((acc, item) => acc + item.qty, 0);
            document.getElementById('wishlist-count').innerText = itemWishlist.length;
        }

        function showNotificationToast(msg) {
            const container = document.getElementById('toast-rendering-channel');
            const element = document.createElement('div');
            element.className = 'toast';
            element.innerHTML = `<i class="fa-solid fa-circle-check"></i> <span>${msg}</span>`;
            container.appendChild(element);
            setTimeout(() => element.remove(), 3000);
        }

        // UI Drawer Toggle Mechanisms
        function toggleDrawer(drawerId) {
            document.getElementById(`${drawerId}-overlay`).classList.toggle('open');
            document.getElementById(drawerId).classList.toggle('open');
            if(drawerId === 'cart-drawer') compileCartDisplay();
            if(drawerId === 'wishlist-drawer') compileWishlistDisplay();
        }

        // Primary Core Catalog Frontend Rendering Engines
        function renderApplicationEcosystem() {
            const catalogGrid = document.getElementById('master-products-grid');
            const featuredGrid = document.getElementById('featured-products-grid');
            const filterBar = document.getElementById('client-categories-filter-bar');
            
            // Build Filters
            filterBar.innerHTML = '';
            storeCategories.forEach(cat => {
                const btn = document.createElement('button');
                btn.className = `cat-btn ${selectedCategoryFilter === cat ? 'active' : ''}`;
                btn.innerText = cat;
                btn.onclick = () => executeCatalogCategoryFilter(cat);
                filterBar.appendChild(btn);
            });

            // Filter Dataset
            const query = document.getElementById('client-search-input').value.toLowerCase();
            let processData = storeProducts.filter(p => {
                const matchesSearch = p.name.toLowerCase().includes(query) || p.category.toLowerCase().includes(query);
                const matchesCat = (selectedCategoryFilter === "All Assets" || p.category === selectedCategoryFilter);
                return matchesSearch && matchesCat;
            });

            // Master List Engine
            catalogGrid.innerHTML = '';
            if(processData.length === 0) {
                catalogGrid.innerHTML = `<div style="grid-column:1/-1; text-align:center; padding:4rem; color:var(--text-muted);"><i class="fa-solid fa-cubes" style="font-size:3rem; margin-bottom:1rem;"></i><p>No catalog elements match the filter parameters.</p></div>`;
            } else {
                processData.forEach(p => catalogGrid.appendChild(buildProductCardDOMElement(p)));
            }

            // Featured Showcase
            featuredGrid.innerHTML = '';
            const featuredData = storeProducts.filter(p => p.featured);
            if(featuredData.length === 0) {
                document.getElementById('featured-section-title').style.display = 'none';
                featuredGrid.style.display = 'none';
            } else {
                document.getElementById('featured-section-title').style.display = 'flex';
                featuredGrid.style.display = 'grid';
                featuredData.forEach(p => featuredGrid.appendChild(buildProductCardDOMElement(p)));
            }
        }

        function buildProductCardDOMElement(p) {
            const wrapper = document.createElement('div');
            wrapper.className = 'prod-card';
            
            const hasPromo = p.offerPrice && p.offerPrice < p.price;
            const isSaved = itemWishlist.includes(p.id);
            
            wrapper.innerHTML = `
                <div class="prod-img-box">
                    <img class="prod-img" src="${p.img}" alt="${p.name}" loading="lazy" onclick="triggerQuickviewInspector('${p.id}')">
                    <div class="prod-badges">
                        ${p.bestseller ? '<span class="badge badge-hot">Hot</span>' : ''}
                        ${hasPromo ? `<span class="badge badge-sale">-${Math.round(100 - (p.offerPrice/p.price*100))}%</span>` : ''}
                        ${!p.isStock ? '<span class="badge badge-stock">Out of Stock</span>' : ''}
                    </div>
                    <button class="prod-wish ${isSaved ? 'active' : ''}" onclick="toggleProductWishlist(event, '${p.id}')"><i class="fa-solid fa-heart"></i></button>
                </div>
                <div class="prod-info">
                    <div>
                        <span class="prod-cat">${p.category}</span>
                        <h3 class="prod-title" onclick="triggerQuickviewInspector('${p.id}')">${p.name}</h3>
                    </div>
                    <div>
                        <div class="prod-price-row">
                            <span class="price-current">₹${hasPromo ? p.offerPrice : p.price}</span>
                            ${hasPromo ? `<span class="price-old">₹${p.price}</span>` : ''}
                        </div>
                        <button class="prod-action-btn" ${!p.isStock ? 'disabled' : ''} onclick="injectItemToCart('${p.id}')">
                            <i class="fa-solid fa-cart-plus"></i> ${p.isStock ? 'Acquire Asset' : 'Allocation Locked'}
                        </button>
                    </div>
                </div>
            `;
            return wrapper;
        }

        function executeCatalogCategoryFilter(catString) {
            selectedCategoryFilter = catString;
            renderApplicationEcosystem();
        }

        function handleClientLookup() {
            renderApplicationEcosystem();
        }

        // Cart Architecture Control Sets
        function injectItemToCart(prodId) {
            const product = storeProducts.find(p => p.id === prodId);
            if(!product || !product.isStock) return;

            const existing = shoppingCart.find(item => item.id === prodId);
            if(existing) existing.qty += 1;
            else shoppingCart.push({ id: prodId, qty: 1 });

            pushStateToLocalStorage();
            updateWidgetCounters();
            showNotificationToast("Asset assigned to manifest frame");
        }

        function alterCartQuantity(prodId, delta) {
            const target = shoppingCart.find(item => item.id === prodId);
            if(!target) return;
            
            target.qty += delta;
            if(target.qty <= 0) {
                shoppingCart = shoppingCart.filter(item => item.id !== prodId);
            }
            pushStateToLocalStorage();
            updateWidgetCounters();
            compileCartDisplay();
        }

        function purgeCartItem(prodId) {
            shoppingCart = shoppingCart.filter(item => item.id !== prodId);
            pushStateToLocalStorage();
            updateWidgetCounters();
            compileCartDisplay();
        }

        function compileCartDisplay() {
            const container = document.getElementById('cart-items-container');
            const footer = document.getElementById('cart-summary-footer');
            container.innerHTML = '';

            if(shoppingCart.length === 0) {
                container.innerHTML = `<div style="text-align:center; padding:3rem 0; color:var(--text-muted);"><i class="fa-solid fa-basket-shopping" style="font-size:2.5rem; margin-bottom:1rem;"></i><p>Manifest is empty.</p></div>`;
                footer.style.display = 'none';
                return;
            }

            footer.style.display = 'block';
            let computedTotal = 0;

            shoppingCart.forEach(item => {
                const p = storeProducts.find(x => x.id === item.id);
                if(!p) return;
                const activePrice = p.offerPrice && p.offerPrice < p.price ? p.offerPrice : p.price;
                const extensionCost = activePrice * item.qty;
                computedTotal += extensionCost;

                const card = document.createElement('div');
                card.className = 'cart-item';
                card.innerHTML = `
                    <img src="${p.img}" class="cart-item-img" alt="">
                    <div class="cart-item-details">
                        <div>
                            <h4 class="cart-item-title">${p.name}</h4>
                            <span class="cart-item-price">₹${activePrice}</span>
                        </div>
                        <div class="cart-qty-ctrl">
                            <button class="qty-btn" onclick="alterCartQuantity('${p.id}', -1)"><i class="fa-solid fa-minus"></i></button>
                            <span class="qty-val">${item.qty}</span>
                            <button class="qty-btn" onclick="alterCartQuantity('${p.id}', 1)"><i class="fa-solid fa-plus"></i></button>
                        </div>
                    </div>
                    <button class="cart-item-remove" onclick="purgeCartItem('${p.id}')"><i class="fa-regular fa-trash-can"></i></button>
                `;
                container.appendChild(card);
            });

            document.getElementById('cart-subtotal-val').innerText = `₹${computedTotal}`;
            document.getElementById('cart-grandtotal-val').innerText = `₹${computedTotal}`;
        }

        // Wishlist Control Sets
        function toggleProductWishlist(e, id) {
            e.stopPropagation();
            if(itemWishlist.includes(id)) {
                itemWishlist = itemWishlist.filter(x => x !== id);
                showNotificationToast("Removed from wish catalog");
            } else {
                itemWishlist.push(id);
                showNotificationToast("Added to wish catalog");
            }
            pushStateToLocalStorage();
            updateWidgetCounters();
            renderApplicationEcosystem();
        }

        function compileWishlistDisplay() {
            const container = document.getElementById('wishlist-items-container');
            container.innerHTML = '';
            if(itemWishlist.length === 0) {
                container.innerHTML = `<div style="text-align:center; padding:3rem 0; color:var(--text-muted);"><i class="fa-solid fa-heart-crack" style="font-size:2.5rem; margin-bottom:1rem;"></i><p>No targets bookmarked.</p></div>`;
                return;
            }
            itemWishlist.forEach(id => {
                const p = storeProducts.find(x => x.id === id);
                if(!p) return;
                const card = document.createElement('div');
                card.className = 'cart-item';
                card.innerHTML = `
                    <img src="${p.img}" class="cart-item-img" alt="">
                    <div class="cart-item-details">
                        <div>
                            <h4 class="cart-item-title">${p.name}</h4>
                            <span class="cart-item-price">₹${p.price}</span>
                        </div>
                        <button class="mini-btn" style="width:max-content; margin-top:0.5rem;" onclick="injectItemToCart('${p.id}'); toggleDrawer('wishlist-drawer');">Move to Manifest</button>
                    </div>
                    <button class="cart-item-remove" onclick="toggleProductWishlist(event, '${p.id}'); compileWishlistDisplay();"><i class="fa-solid fa-xmark"></i></button>
                `;
                container.appendChild(card);
            });
        }

        // Inspector Core Quickview Lens Components
        function triggerQuickviewInspector(prodId) {
            const p = storeProducts.find(x => x.id === prodId);
            if(!p) return;
            
            activeAdminTargetId = prodId; 
            const hasPromo = p.offerPrice && p.offerPrice < p.price;
            
            document.getElementById('qv-target-image').src = p.img;
            document.getElementById('qv-target-category').innerText = p.category;
            document.getElementById('qv-target-title').innerText = p.name;
            document.getElementById('qv-target-price').innerText = `₹${hasPromo ? p.offerPrice : p.price}`;
            document.getElementById('qv-target-oldprice').innerText = hasPromo ? `₹${p.price}` : '';
            document.getElementById('qv-target-desc').innerText = p.description || "No deep specification data package provided for this asset variant. Contact verification deck for sizing logs.";
            
            const btnWrap = document.getElementById('qv-action-area-wrapper');
            btnWrap.innerHTML = `
                <button class="hero-cta" style="width:100%; justify-content:center;" ${!p.isStock ? 'disabled' : ''} onclick="injectItemToCart('${p.id}'); closeQuickviewModal();">
                    <i class="fa-solid fa-cart-plus"></i> ${p.isStock ? 'Initialize Asset Acquisition' : 'Allocation Pool Exhausted'}
                </button>
            `;
            
            document.getElementById('quickview-modal-overlay').classList.add('open');
            document.getElementById('quickview-modal').classList.add('open');
        }

        function closeQuickviewModal() {
            document.getElementById('quickview-modal-overlay').classList.remove('open');
            document.getElementById('quickview-modal').classList.remove('open');
        }

        function executeImageZoomLens(e) {
            const img = document.getElementById('qv-target-image');
            const box = img.parentElement;
            const x = e.clientX - box.getBoundingClientRect().left;
            const y = e.clientY - box.getBoundingClientRect().top;
            img.style.transformOrigin = `${x}px ${y}px`;
            img.style.transform = "scale(2)";
        }
        function resetImageZoomLens() {
            const img = document.getElementById('qv-target-image');
            img.style.transformOrigin = "center center";
            img.style.transform = "scale(1)";
        }

        function copyAssetShareNetworkLink() {
            const syntheticLink = `${window.location.origin}${window.location.pathname}?assetId=${activeAdminTargetId}`;
            navigator.clipboard.writeText(syntheticLink).then(() => {
                showNotificationToast("Direct routing link duplicated to clipboard");
            });
        }

        // Checkout & Validation Dispatches
        function showCheckoutSequenceForm() {
            toggleDrawer('cart-drawer');
            toggleDrawer('checkout-drawer');
        }

        function handleOrderCheckoutExecution(e) {
            e.preventDefault();
            
            // Build Text Document Manifest Summary
            let textSummary = `========================================\n`;
            textSummary += `  SMART AQUA CART ONLINE ORDER MANIFEST \n`;
            textSummary += `========================================\n\n`;
            
            let totalAccumulator = 0;
            shoppingCart.forEach((item, index) => {
                const p = storeProducts.find(x => x.id === item.id);
                if(!p) return;
                const activePrice = p.offerPrice && p.offerPrice < p.price ? p.offerPrice : p.price;
                const aggregate = activePrice * item.qty;
                totalAccumulator += aggregate;
                
                textSummary += `${index + 1}. ${p.name}\n`;
                textSummary += `   Quantity: ${item.qty} units | Item Cost: ₹${activePrice} | Net: ₹${aggregate}\n\n`;
            });

            const clientName = e.target.elements['Client_Name'].value;
            const clientPhone = e.target.elements['Client_Phone'].value;
            const clientAddress = e.target.elements['Client_Destination'].value;
            const clientNotes = e.target.elements['Logistics_Directives'].value;

            textSummary += `----------------------------------------\n`;
            textSummary += `GRAND AGGREGATE TOTAL: ₹${totalAccumulator}\n`;
            textSummary += `----------------------------------------\n\n`;
            textSummary += `CLIENT LOGISTICS INFO:\n`;
            textSummary += `- Full Name: ${clientName}\n`;
            textSummary += `- Contact Line: ${clientPhone}\n`;
            textSummary += `- Delivery Grid Destination: ${clientAddress}\n`;
            textSummary += `- Directives: ${clientNotes || "None Provided"}\n\n`;
            textSummary += `========================================\n`;

            document.getElementById('hidden-email-summary').value = textSummary;

            // Target Formspree Endpoint Action Configuration Rule
            const form = document.getElementById('checkout-submission-form');
            if(storeConfig.formspreeId) {
                form.action = `https://formspree.io/f/${storeConfig.formspreeId}`;
                // Let browser execute regular transmission pipeline fallback
                executeCartPurgeSequence(clientName, textSummary);
            } else {
                // WhatsApp fallback execution vector directly
                executeCartPurgeSequence(clientName, textSummary, true);
            }
        }

        function executeCartPurgeSequence(name, text, openWaDirectly = false) {
            showNotificationToast("Processing transmission packets...");
            
            setTimeout(() => {
                shoppingCart = [];
                pushStateToLocalStorage();
                updateWidgetCounters();
                toggleDrawer('checkout-drawer');
                
                alert(`Order processed, ${name}! Smart Aqua Cart will contact you via WhatsApp to verify item routing.`);
                
                if(openWaDirectly) {
                    const waEncodedString = encodeURIComponent(text);
                    window.open(`https://wa.me/${storeConfig.waNumber}?text=${waEncodedString}`, '_blank');
                } else {
                    window.open(`https://wa.me/${storeConfig.waNumber}?text=Hi%20Smart%20Aqua%20Cart,%20I%20just%20submitted%20an%20order%20manifest%20via%20your%20digital%20portal.%20Please%20verify.`, '_blank');
                }
            }, 800);
        }

        // Hidden Owner Control Panels Admin Layer Engine Mechanisms
        let logoPressTimer;
        function setupInteractiveLogoTrigger() {
            const logo = document.getElementById('main-logo-trigger');
            logo.addEventListener('mousedown', () => { logoPressTimer = setTimeout(triggerAdminAuth, 3000); });
            logo.addEventListener('mouseup', () => clearTimeout(logoPressTimer));
            logo.addEventListener('touchstart', () => { logoPressTimer = setTimeout(triggerAdminAuth, 3000); });
            logo.addEventListener('touchend', () => clearTimeout(logoPressTimer));
        }

        function triggerAdminAuth() {
            const pass = prompt("Enter structural master ecosystem key token:", "");
            if(pass === "smartaquarium123") {
                showNotificationToast("System validation authorization complete");
                document.getElementById('admin-panel').style.display = 'block';
                document.getElementById('admin-panel').scrollIntoView();
                populateAdminDashboards();
            } else if (pass !== null) {
                alert("Master authentication token misaligned. System locked.");
            }
        }

        function exitAdminMode() {
            document.getElementById('admin-panel').style.display = 'none';
            window.scrollTo({top: 0, behavior: 'smooth'});
        }

        function switchAdminTab(e, tabId) {
            document.querySelectorAll('.admin-tab').forEach(b => b.classList.remove('active'));
            document.querySelectorAll('.admin-content-section').forEach(s => s.classList.remove('active'));
            e.target.classList.add('active');
            document.getElementById(tabId).classList.add('active');
        }

        function populateAdminDashboards() {
            renderAdminProducts();
            renderAdminCategories();
            
            // Map configuration fields inputs
            document.getElementById('cfg-shop-name').value = storeConfig.shopName;
            document.getElementById('cfg-shop-tagline').value = storeConfig.tagline;
            document.getElementById('cfg-shop-phone').value = storeConfig.phone;
            document.getElementById('cfg-shop-wa').value = storeConfig.waNumber;
            document.getElementById('cfg-shop-email').value = storeConfig.email;
            document.getElementById('cfg-shop-address').value = storeConfig.address;
            document.getElementById('cfg-hero-img').value = storeConfig.heroImg;
            document.getElementById('cfg-formspree-id').value = storeConfig.formspreeId || '';
            document.getElementById('cfg-theme').value = storeConfig.theme;
            document.getElementById('cfg-footer-text').value = storeConfig.footerText;

            // Map Category Options Selection Dropdown
            const select = document.getElementById('form-p-cat');
            select.innerHTML = '';
            storeCategories.filter(c => c !== "All Assets").forEach(c => {
                select.innerHTML += `<option value="${c}">${c}</option>`;
            });
        }

        function renderAdminProducts() {
            const tbody = document.getElementById('admin-products-rows');
            tbody.innerHTML = '';
            
            const searchVal = document.getElementById('admin-search-input').value.toLowerCase();
            const filtering = storeProducts.filter(p => p.name.toLowerCase().includes(searchVal));

            filtering.forEach((p, idx) => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>
                        <div style="display:flex; align-items:center; gap:0.75rem;">
                            <img src="${p.img}" style="width:40px; height:40px; object-fit:cover; border-radius:6px;">
                            <div>
                                <div style="font-weight:600; font-size:0.9rem;">${p.name}</div>
                                <div style="font-size:0.75rem; color:var(--text-muted);">${p.category}</div>
                            </div>
                        </div>
                    </td>
                    <td>
                        <div style="font-size:0.9rem;">Base: ₹${p.price}</div>
                        <div style="font-size:0.8rem; color:var(--accent-aqua);">Promo: ₹${p.offerPrice || '--'}</div>
                    </td>
                    <td>
                        <button class="mini-btn" onclick="toggleAdminStockState('${p.id}')" style="background:${p.isStock ? 'rgba(5,150,105,0.2)' : 'rgba(255,51,102,0.2)'}">
                            ${p.isStock ? 'In Stock' : 'Exhausted'}
                        </button>
                    </td>
                    <td>
                        <div style="display:flex; gap:0.25rem;">
                            <button class="mini-btn" onclick="shiftAdminProductOrderIndex(${idx}, -1)"><i class="fa-solid fa-arrow-up"></i></button>
                            <button class="mini-btn" onclick="shiftAdminProductOrderIndex(${idx}, 1)"><i class="fa-solid fa-arrow-down"></i></button>
                        </div>
                    </td>
                    <td class="admin-actions-cell">
                        <button class="mini-btn" onclick="loadProductIntoEditor('${p.id}')"><i class="fa-regular fa-pen-to-square"></i></button>
                        <button class="mini-btn mini-btn-del" onclick="deleteProductRecord('${p.id}')"><i class="fa-regular fa-trash-can"></i></button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function handleProductSubmit(e) {
            e.preventDefault();
            const editId = document.getElementById('edit-prod-id').value;
            
            const payload = {
                id: editId || 'p_' + Date.now(),
                name: document.getElementById('form-p-name').value,
                price: parseFloat(document.getElementById('form-p-price').value),
                offerPrice: parseFloat(document.getElementById('form-p-offer').value) || null,
                category: document.getElementById('form-p-cat').value,
                img: document.getElementById('form-p-img').value,
                featured: document.getElementById('form-p-featured').checked,
                bestseller: document.getElementById('form-p-bestseller').checked,
                isStock: editId ? storeProducts.find(x=>x.id===editId).isStock : true,
                description: "Ecosystem asset entry optimized verified configuration specifications module."
            };

            if(editId) {
                const index = storeProducts.findIndex(x => x.id === editId);
                storeProducts[index] = payload;
                showNotificationToast("Catalog entry record modified");
            } else {
                storeProducts.push(payload);
                showNotificationToast("New configuration record committed");
            }

            pushStateToLocalStorage();
            resetProductForm();
            populateAdminDashboards();
            renderApplicationEcosystem();
        }

        function loadProductIntoEditor(id) {
            const p = storeProducts.find(x => x.id === id);
            if(!p) return;
            
            document.getElementById('edit-prod-id').value = p.id;
            document.getElementById('form-p-name').value = p.name;
            document.getElementById('form-p-price').value = p.price;
            document.getElementById('form-p-offer').value = p.offerPrice || '';
            document.getElementById('form-p-cat').value = p.category;
            document.getElementById('form-p-img').value = p.img;
            document.getElementById('form-p-featured').checked = p.featured;
            document.getElementById('form-p-bestseller').checked = p.bestseller;
            
            document.getElementById('form-action-title').innerText = "Modify Inventory Record";
            document.getElementById('form-cancel-edit').style.display = 'block';
        }

        function resetProductForm() {
            document.getElementById('product-upsert-form').reset();
            document.getElementById('edit-prod-id').value = '';
            document.getElementById('form-action-title').innerText = "Add Master Product";
            document.getElementById('form-cancel-edit').style.display = 'none';
        }

        function deleteProductRecord(id) {
            if(confirm("Confirm removal of this inventory configuration data record?")) {
                storeProducts = storeProducts.filter(x => x.id !== id);
                pushStateToLocalStorage();
                populateAdminDashboards();
                renderApplicationEcosystem();
                showNotificationToast("Asset record dropped");
            }
        }

        function toggleAdminStockState(id) {
            const p = storeProducts.find(x => x.id === id);
            if(p) p.isStock = !p.isStock;
            pushStateToLocalStorage();
            renderAdminProducts();
            renderApplicationEcosystem();
        }

        function shiftAdminProductOrderIndex(idx, delta) {
            const targetIdx = idx + delta;
            if(targetIdx < 0 || targetIdx >= storeProducts.length) return;
            
            const temporary = storeProducts[idx];
            storeProducts[idx] = storeProducts[targetIdx];
            storeProducts[targetIdx] = temporary;
            
            pushStateToLocalStorage();
            renderAdminProducts();
            renderApplicationEcosystem();
        }

        // Category Matrix Subroutines
        function renderAdminCategories() {
            const tbody = document.getElementById('admin-categories-rows');
            tbody.innerHTML = '';
            storeCategories.filter(c => c !== "All Assets").forEach(cat => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td style="font-weight:600;">${cat}</td>
                    <td style="text-align:right;"><button class="mini-btn mini-btn-del" onclick="deleteCategoryMatrixEntry('${cat}')">Delete Node</button></td>
                `;
                tbody.appendChild(tr);
            });
        }

        function createNewCategory() {
            const input = document.getElementById('new-cat-name');
            const val = input.value.trim();
            if(val && !storeCategories.includes(val)) {
                storeCategories.push(val);
                pushStateToLocalStorage();
                input.value = '';
                populateAdminDashboards();
                renderApplicationEcosystem();
                showNotificationToast("Category space structure generated");
            }
        }

        function deleteCategoryMatrixEntry(catName) {
            if(confirm(`Drop category schema node "${catName}"? Associated items will lose mapping.`)) {
                storeCategories = storeCategories.filter(c => c !== catName);
                pushStateToLocalStorage();
                populateAdminDashboards();
                renderApplicationEcosystem();
            }
        }

        // Save Global Meta Changes
        function saveStoreSettings(e) {
            e.preventDefault();
            storeConfig.shopName = document.getElementById('cfg-shop-name').value;
            storeConfig.tagline = document.getElementById('cfg-shop-tagline').value;
            storeConfig.phone = document.getElementById('cfg-shop-phone').value;
            storeConfig.waNumber = document.getElementById('cfg-shop-wa').value;
            storeConfig.email = document.getElementById('cfg-shop-email').value;
            storeConfig.address = document.getElementById('cfg-shop-address').value;
            storeConfig.heroImg = document.getElementById('cfg-hero-img').value;
            storeConfig.formspreeId = document.getElementById('cfg-formspree-id').value;
            storeConfig.theme = document.getElementById('cfg-theme').value;
            storeConfig.footerText = document.getElementById('cfg-footer-text').value;

            pushStateToLocalStorage();
            synchronizeUIMetadataElements();
            renderApplicationEcosystem();
            showNotificationToast("System profile configuration operational updates committed");
        }

        // JSON Payload File Transmissions
        function exportStoreDataPayload() {
            const dataPackage = { products: storeProducts, categories: storeCategories, config: storeConfig };
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(dataPackage));
            const dlAnchor = document.createElement('a');
            dlAnchor.setAttribute("href", dataStr);
            dlAnchor.setAttribute("download", "SmartAquaCart_Ecosystem_Manifest.json");
            document.body.appendChild(dlAnchor);
            dlAnchor.click();
            dlAnchor.remove();
        }

        function importStoreDataPayload(e) {
            const reader = new FileReader();
            reader.onload = function(event) {
                try {
                    const parsed = JSON.parse(event.target.result);
                    if(parsed.products && parsed.categories && parsed.config) {
                        storeProducts = parsed.products;
                        storeCategories = parsed.categories;
                        storeConfig = parsed.config;
                        pushStateToLocalStorage();
                        synchronizeUIMetadataElements();
                        populateAdminDashboards();
                        renderApplicationEcosystem();
                        showNotificationToast("Database framework synchronized from payload");
                    } else { alert("Data specification signature missing critical records parameters."); }
                } catch(err) { alert("Corrupted JSON document structure."); }
            };
            reader.readAsText(e.target.files[0]);
        }

        function hardResetStorePipeline() {
            if(confirm("DANGER: Wipe persistent tracking loops and redeploy factory defaults?")) {
                localStorage.clear();
                initializeDatabaseInfrastructure();
                synchronizeUIMetadataElements();
                populateAdminDashboards();
                renderApplicationEcosystem();
                showNotificationToast("Ecosystem data structures reset to standard defaults.");
            }
        }

        function toggleFaqAccordion(el) {
            el.parentElement.classList.toggle('open');
        }
    </script>
</body>
</html> SMART-AQUARIUM-KARAD-2--7
