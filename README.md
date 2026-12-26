# Basma.-Tn
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Basma بصمة | Basma.tn</title>
  <style>
    :root {
      --bg: #070d19;
      --surface: #0e192e;
      --surface-2: #14233f;
      --text: #eef4ff;
      --muted: #9eb0ce;
      --accent: #18d2d9;
      --accent-2: #0ea5b7;
      --border: rgba(24, 210, 217, 0.22);
      --danger: #ff5c77;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at top, #10203d 0%, var(--bg) 55%);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.5;
    }
    header {
      position: sticky; top: 0; z-index: 20;
      backdrop-filter: blur(12px);
      background: rgba(7, 13, 25, 0.85);
      border-bottom: 1px solid var(--border);
      padding: 14px 20px;
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
      flex-wrap: wrap;
    }
    .brand { display: flex; align-items: center; gap: 10px; font-weight: 800; font-size: 1.2rem; }
    .brand span.badge {
      font-size: 0.75rem; color: var(--accent);
      border: 1px solid var(--border); padding: 2px 8px; border-radius: 999px;
    }
    .actions { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    button {
      cursor: pointer; border: 1px solid var(--border);
      background: var(--surface-2); color: var(--text);
      padding: 8px 14px; border-radius: 10px; font-weight: 600; font-size: 0.9rem;
      transition: 0.18s ease;
    }
    button:hover { border-color: var(--accent); transform: translateY(-1px); }
    button.primary {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #041018; border: none;
    }
    button.ghost { background: transparent; }
    button.danger { border-color: rgba(255, 92, 119, 0.45); color: #ff9cb0; }

    .hero { max-width: 1120px; margin: 28px auto 12px; padding: 0 20px; }
    .hero h1 { font-size: clamp(1.6rem, 4vw, 2.5rem); margin-bottom: 8px; }
    .hero p { color: var(--muted); max-width: 680px; }

    .toolbar {
      max-width: 1120px; margin: 18px auto 8px; padding: 0 20px;
      display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap;
    }
    .toolbar small { color: var(--muted); }

    .grid {
      max-width: 1120px; margin: 12px auto 56px; padding: 0 20px;
      display: grid; grid-template-columns: repeat(auto-fit, minmax(290px, 1fr)); gap: 20px;
    }
    .card {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 16px; overflow: hidden; display: flex; flex-direction: column;
    }
    .card.drag-over { outline: 2px dashed var(--accent); outline-offset: -4px; }
    .media {
      position: relative; aspect-ratio: 4 / 5; background: #091120; overflow: hidden;
    }
    .media img { width: 100%; height: 100%; object-fit: cover; display: block; }
    .img-fallback {
      position: absolute; inset: 0; display: none; flex-direction: column;
      align-items: center; justify-content: center; gap: 8px; padding: 16px;
      text-align: center; color: var(--muted); background: rgba(9, 17, 32, 0.92);
      font-size: 0.85rem;
    }
    .media.missing .img-fallback { display: flex; }
    .card-body { padding: 16px; display: flex; flex-direction: column; gap: 12px; flex: 1; }
    .card-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; }
    .price { color: var(--accent); font-weight: 800; white-space: nowrap; }
    .sizes { display: flex; gap: 6px; flex-wrap: wrap; }
    .size-btn { padding: 5px 10px; font-size: 0.8rem; border-radius: 8px; }
    .size-btn.active { background: var(--accent); color: #041018; border-color: var(--accent); }
    .card-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: auto; }
    .upload-row { display: flex; gap: 8px; }
    .upload-row button { flex: 1; font-size: 0.8rem; padding: 7px 10px; }

    .backdrop {
      position: fixed; inset: 0; background: rgba(2, 6, 14, 0.72);
      display: none; z-index: 40;
    }
    .backdrop.open { display: block; }
    .drawer {
      position: fixed; top: 0; inset-inline-end: 0; width: min(420px, 100vw); height: 100vh;
      background: var(--surface); border-inline-start: 1px solid var(--border);
      z-index: 50; padding: 20px; display: none; flex-direction: column; gap: 14px;
    }
    .drawer.open { display: flex; }
    .cart-items { flex: 1; overflow: auto; display: flex; flex-direction: column; gap: 10px; }
    .cart-item {
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: 12px; padding: 10px; display: flex; justify-content: space-between; gap: 10px;
    }
    .modal {
      position: fixed; inset: 50% auto auto 50%; transform: translate(-50%, -50%);
      width: min(560px, 94vw); max-height: 90vh; overflow: auto;
      background: var(--surface); border: 1px solid var(--border); border-radius: 18px;
      padding: 20px; z-index: 60; display: none;
    }
    .modal.open { display: block; }
    .modal img { width: 100%; max-height: 320px; object-fit: cover; border-radius: 12px; margin-bottom: 12px; }
    .row-between { display: flex; justify-content: space-between; align-items: center; gap: 10px; }
    .muted { color: var(--muted); font-size: 0.9rem; }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <svg width="26" height="26" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M12 3C7.5 3 4 6.5 4 11c0 5 2 8.5 4 10" stroke="#18d2d9" stroke-width="2" stroke-linecap="round"/>
        <path d="M12 7c-2.2 0-4 1.8-4 4 0 3.5 1.2 6.2 2.5 8" stroke="#18d2d9" stroke-width="2" stroke-linecap="round"/>
        <path d="M16 6.5c2 1.4 3.5 3.6 3.5 6.5 0 3-1 5.8-2.5 8" stroke="#9eb0ce" stroke-width="2" stroke-linecap="round"/>
      </svg>
      <span>Basma بصمة</span>
      <span class="badge">Basma.tn</span>
    </div>
    <div class="actions">
      <button id="langBtn" class="ghost">FR / AR</button>
      <button id="resetPhotosBtn" class="danger">Reset التصاور</button>
      <button id="openCartBtn" class="primary">السلة (<span id="cartCount">0</span>)</button>
    </div>
  </header>

  <section class="hero">
    <h1 id="heroTitle">إصدار بصمة المطروز</h1>
    <p id="heroDesc">ثلاث قطع ستريتوير مختارة بعناية: هودي أزرق كحلي، أونسومبل أكحل، وأونسومبل رمادي. الطلب مباشر عبر واتساب.</p>
  </section>

  <div class="toolbar">
    <small id="pathHint">المسارات المثبتة: images/navy-hoodie.jpg • images/black-set.jpg • images/grey-set.jpg</small>
    <small id="storageHint">يمكنك سحب صورة على أي بطاقة أو تبديلها محلياً في المتصفح.</small>
  </div>

  <main class="grid" id="productsGrid"></main>

  <div class="backdrop" id="backdrop"></div>

  <aside class="drawer" id="cartDrawer" aria-label="Cart">
    <div class="row-between">
      <h2 id="cartTitle">سلة الطلب</h2>
      <button id="closeCartBtn">✕</button>
    </div>
    <div class="cart-items" id="cartItems"></div>
    <div class="row-between">
      <strong id="totalLabel">المجموع</strong>
      <strong id="cartTotal">0 TND</strong>
    </div>
    <button id="whatsappOrderBtn" class="primary">إرسال الطلب عبر واتساب (+216 23 511 568)</button>
  </aside>

  <div class="modal" id="detailModal" role="dialog" aria-modal="true">
    <div class="row-between" style="margin-bottom:10px;">
      <h3 id="modalTitle"></h3>
      <button id="closeModalBtn">✕</button>
    </div>
    <img id="modalImg" alt="" />
    <p class="muted" id="modalDesc" style="margin-bottom:12px;"></p>
    <div class="row-between">
      <strong id="modalPrice" class="price"></strong>
      <button id="modalAddBtn" class="primary">أضف إلى السلة</button>
    </div>
  </div>

  <input type="file" id="fileInput" accept="image/*" hidden />

  <script>
    const WHATSAPP_NUMBER = "21623511568";
    const STORAGE_KEY = "basma_custom_photos_v1";

    const products = [
      {
        id: "navy-hoodie",
        name: { ar: "هودي أزرق كحلي مطروز", fr: "Hoodie Bleu Nuit Brodé" },
        desc: {
          ar: "قطن ثقيل بتطريز بصمة بارز وقصّة مريحة يومية.",
          fr: "Molleton épais avec broderie Basma et coupe streetwear."
        },
        price: 115,
        defaultSrc: "images/navy-hoodie.jpg",
        sizes: ["S", "M", "L", "XL"]
      },
      {
        id: "black-set",
        name: { ar: "أونسومبل أكحل مطروز", fr: "Ensemble Noir Brodé" },
        desc: {
          ar: "طقم كامل أسود بتفاصيل فيروزية وتطريز دقيق.",
          fr: "Ensemble complet noir avec accents turquoise et broderie."
        },
        price: 165,
        defaultSrc: "images/black-set.jpg",
        sizes: ["S", "M", "L", "XL"]
      },
      {
        id: "grey-set",
        name: { ar: "أونسومبل رمادي مطروز", fr: "Ensemble Gris Chiné Brodé" },
        desc: {
          ar: "طقم رمادي عملي بتشطيبات عالية وتناسق مثالي.",
          fr: "Ensemble gris chiné polyvalent aux finitions soignées."
        },
        price: 165,
        defaultSrc: "images/grey-set.jpg",
        sizes: ["S", "M", "L", "XL"]
      }
    ];

    let lang = "ar";
    let customPhotos = JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
    let selectedSizes = Object.fromEntries(products.map(p => [p.id, "M"]));
    let cart = [];
    let activeUploadProductId = null;
    let activeModalProductId = null;

    const i18n = {
      ar: {
        dir: "rtl",
        heroTitle: "إصدار بصمة المطروز",
        heroDesc: "ثلاث قطع ستريتوير مختارة بعناية: هودي أزرق كحلي، أونسومبل أكحل، وأونسومبل رمادي. الطلب مباشر عبر واتساب.",
        cartTitle: "سلة الطلب",
        totalLabel: "المجموع",
        whatsappBtn: "إرسال الطلب عبر واتساب (+216 23 511 568)",
        details: "التفاصيل",
        add: "أضف للسلة",
        upload: "رفع / تبديل الصورة",
        missing: "الملف غير موجود على السيرفر بعد. ارفع الصورة أو ضعها في المسار:",
        emptyCart: "السلة فارغة حالياً."
      },
      fr: {
        dir: "ltr",
        heroTitle: "Collection Basma Brodée",
        heroDesc: "Trois pièces streetwear : hoodie bleu nuit, ensemble noir et ensemble gris chiné. Commande directe sur WhatsApp.",
        cartTitle: "Panier",
        totalLabel: "Total",
        whatsappBtn: "Commander sur WhatsApp (+216 23 511 568)",
        details: "Détails",
        add: "Ajouter",
        upload: "Importer / Changer photo",
        missing: "Fichier introuvable sur le serveur. Importez ou placez-le ici :",
        emptyCart: "Votre panier est vide."
      }
    };

    function getImageSrc(product) {
      return customPhotos[product.id] || product.defaultSrc;
    }

    function renderProducts() {
      const t = i18n[lang];
      document.documentElement.lang = lang;
      document.documentElement.dir = t.dir;
      document.getElementById("heroTitle").textContent = t.heroTitle;
      document.getElementById("heroDesc").textContent = t.heroDesc;
      document.getElementById("cartTitle").textContent = t.cartTitle;
      document.getElementById("totalLabel").textContent = t.totalLabel;
      document.getElementById("whatsappOrderBtn").textContent = t.whatsappBtn;

      const grid = document.getElementById("productsGrid");
      grid.innerHTML = "";

      products.forEach(p => {
        const card = document.createElement("article");
        card.className = "card";

        const media = document.createElement("div");
        media.className = "media";

        const img = document.createElement("img");
        img.src = getImageSrc(p);
        img.alt = p.name[lang];
        img.onerror = () => media.classList.add("missing");
        img.onload = () => media.classList.remove("missing");

        const fallback = document.createElement("div");
        fallback.className = "img-fallback";
        fallback.innerHTML = `<div>${t.missing}</div><code>${p.defaultSrc}</code>`;

        media.append(img, fallback);

        card.addEventListener("dragover", e => { e.preventDefault(); card.classList.add("drag-over"); });
        card.addEventListener("dragleave", () => card.classList.remove("drag-over"));
        card.addEventListener("drop", e => {
          e.preventDefault();
          card.classList.remove("drag-over");
          const file = e.dataTransfer.files?.[0];
          if (file && file.type.startsWith("image/")) saveUploadedFile(p.id, file);
        });

        const body = document.createElement("div");
        body.className = "card-body";
        body.innerHTML = `
          <div class="card-top">
            <h3>${p.name[lang]}</h3>
            <span class="price">${p.price} TND</span>
          </div>
          <p class="muted">${p.desc[lang]}</p>
        `;

        const sizesDiv = document.createElement("div");
        sizesDiv.className = "sizes";
        p.sizes.forEach(sz => {
          const btn = document.createElement("button");
          btn.className = "size-btn" + (selectedSizes[p.id] === sz ? " active" : "");
          btn.textContent = sz;
          btn.onclick = () => { selectedSizes[p.id] = sz; renderProducts(); };
          sizesDiv.appendChild(btn);
        });

        const actions = document.createElement("div");
        actions.className = "card-actions";
        const detailBtn = document.createElement("button");
        detailBtn.textContent = t.details;
        detailBtn.onclick = () => openModal(p.id);

        const addBtn = document.createElement("button");
        addBtn.className = "primary";
        addBtn.textContent = t.add;
        addBtn.onclick = () => addToCart(p.id);
        actions.append(detailBtn, addBtn);

        const uploadRow = document.createElement("div");
        uploadRow.className = "upload-row";
        const uploadBtn = document.createElement("button");
        uploadBtn.textContent = t.upload;
        uploadBtn.onclick = () => {
          activeUploadProductId = p.id;
          document.getElementById("fileInput").click();
        };
        uploadRow.appendChild(uploadBtn);

        body.append(sizesDiv, actions, uploadRow);
        card.append(media, body);
        grid.appendChild(card);
      });
    }

    function saveUploadedFile(productId, file) {
      const reader = new FileReader();
      reader.onload = () => {
        customPhotos[productId] = reader.result;
        localStorage.setItem(STORAGE_KEY, JSON.stringify(customPhotos));
        renderProducts();
      };
      reader.readAsDataURL(file);
    }

    document.getElementById("fileInput").addEventListener("change", e => {
      const file = e.target.files?.[0];
      if (file && activeUploadProductId) saveUploadedFile(activeUploadProductId, file);
      e.target.value = "";
    });

    document.getElementById("resetPhotosBtn").onclick = () => {
      customPhotos = {};
      localStorage.removeItem(STORAGE_KEY);
      renderProducts();
    };

    document.getElementById("langBtn").onclick = () => {
      lang = lang === "ar" ? "fr" : "ar";
      renderProducts();
      renderCart();
    };

    function addToCart(productId) {
      const size = selectedSizes[productId] || "M";
      const existing = cart.find(i => i.productId === productId && i.size === size);
      if (existing) existing.qty += 1;
      else cart.push({ productId, size, qty: 1 });
      renderCart();
      openCart();
    }

    function renderCart() {
      const container = document.getElementById("cartItems");
      const countEl = document.getElementById("cartCount");
      const totalEl = document.getElementById("cartTotal");
      const totalQty = cart.reduce((s, i) => s + i.qty, 0);
      countEl.textContent = totalQty;

      if (!cart.length) {
        container.innerHTML = `<p class="muted">${i18n[lang].emptyCart}</p>`;
        totalEl.textContent = "0 TND";
        return;
      }

      let total = 0;
      container.innerHTML = "";
      cart.forEach((item, idx) => {
        const p = products.find(x => x.id === item.productId);
        total += p.price * item.qty;
        const row = document.createElement("div");
        row.className = "cart-item";
        row.innerHTML = `
          <div>
            <strong>${p.name[lang]}</strong>
            <div class="muted">${item.size} × ${item.qty} — ${p.price * item.qty} TND</div>
          </div>
          <button class="danger" data-idx="${idx}">✕</button>
        `;
        row.querySelector("button").onclick = () => { cart.splice(idx, 1); renderCart(); };
        container.appendChild(row);
      });
      totalEl.textContent = `${total} TND`;
    }

    function openCart() {
      document.getElementById("backdrop").classList.add("open");
      document.getElementById("cartDrawer").classList.add("open");
    }
    function closeOverlays() {
      document.getElementById("backdrop").classList.remove("open");
      document.getElementById("cartDrawer").classList.remove("open");
      document.getElementById("detailModal").classList.remove("open");
    }

    function openModal(productId) {
      const p = products.find(x => x.id === productId);
      activeModalProductId = productId;
      document.getElementById("modalTitle").textContent = p.name[lang];
      document.getElementById("modalImg").src = getImageSrc(p);
      document.getElementById("modalDesc").textContent = p.desc[lang];
      document.getElementById("modalPrice").textContent = `${p.price} TND`;
      document.getElementById("backdrop").classList.add("open");
      document.getElementById("detailModal").classList.add("open");
    }

    document.getElementById("openCartBtn").onclick = openCart;
    document.getElementById("closeCartBtn").onclick = closeOverlays;
    document.getElementById("closeModalBtn").onclick = closeOverlays;
    document.getElementById("backdrop").onclick = closeOverlays;
    document.getElementById("modalAddBtn").onclick = () => {
      if (activeModalProductId) { addToCart(activeModalProductId); closeOverlays(); openCart(); }
    };

    document.getElementById("whatsappOrderBtn").onclick = () => {
      if (!cart.length) return;
      const lines = cart.map(i => {
        const p = products.find(x => x.id === i.productId);
        return `- ${p.name[lang]} (${i.size}) x${i.qty} = ${p.price * i.qty} TND`;
      });
      const total = cart.reduce((s, i) => s + products.find(x => x.id === i.productId).price * i.qty, 0);
      const msg = encodeURIComponent(`طلب جديد - Basma بصمة:\n${lines.join("\n")}\nالمجموع: ${total} TND`);
      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${msg}`, "_blank");
    };

    renderProducts();
    renderCart();
  </script>
</body>
</html>
