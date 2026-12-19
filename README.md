<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MILO Korean Cafe</title>

  <style>
    :root {
      --cream: #f7f2e9;
      --paper: #fffdf8;
      --latte: #c7a98a;
      --brown: #4a3a31;
      --brown-soft: #766458;
      --line: #e8dfd2;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      color: var(--brown);
      background: var(--paper);
      font-family: "Noto Sans TC", "Microsoft JhengHei", sans-serif;
    }

    button,
    input,
    select {
      font-family: inherit;
    }

    .topbar {
      height: 82px;
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      align-items: center;
      padding: 0 5.5%;
      border-bottom: 1px solid var(--line);
      background: rgba(255, 253, 248, 0.96);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 9px;
      color: var(--brown);
      text-decoration: none;
      font-size: 20px;
      font-weight: 700;
      letter-spacing: 3px;
    }

    .brand-mark {
      width: 34px;
      height: 34px;
      display: grid;
      place-items: center;
      border: 1.5px solid var(--brown);
      border-radius: 50%;
      font-family: Georgia, serif;
    }

    .nav-links {
      display: flex;
      gap: 38px;
    }

    .nav-links a {
      color: var(--brown);
      text-decoration: none;
      font-size: 14px;
    }

    .admin-button {
      justify-self: end;
      height: 42px;
      padding: 0 16px;
      border: 1px solid var(--line);
      border-radius: 24px;
      background: transparent;
      color: var(--brown);
      cursor: pointer;
    }

    .hero {
      min-height: 470px;
      display: grid;
      grid-template-columns: 52% 48%;
      background: var(--cream);
      overflow: hidden;
    }

    .hero-copy {
      align-self: center;
      padding-left: 10.5%;
    }

    .eyebrow {
      margin: 0 0 14px;
      color: #a18d7d;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 2.5px;
    }

    .hero h1 {
      margin: 0;
      font-family: Georgia, serif;
      font-size: clamp(48px, 5vw, 72px);
      line-height: 1.08;
    }

    .hero-description {
      margin: 24px 0 0;
      color: var(--brown-soft);
      line-height: 1.9;
    }

    .hero-art {
      position: relative;
      background: #d8c5af;
      clip-path: ellipse(78% 82% at 63% 50%);
    }

    .sun {
      position: absolute;
      width: 270px;
      height: 270px;
      top: 45%;
      right: 14%;
      transform: translateY(-50%);
      border-radius: 50%;
      background: #eadcca;
    }

    .cup {
      position: absolute;
      z-index: 2;
      width: 180px;
      height: 270px;
      top: 130px;
      right: 28%;
      filter: drop-shadow(0 18px 20px rgba(74, 58, 49, 0.14));
    }

    .cup-lid {
      position: absolute;
      z-index: 3;
      width: 166px;
      height: 22px;
      top: 34px;
      left: 7px;
      border: 2px solid #dacbb5;
      border-radius: 50%;
      background: #eee4d4;
    }

    .cup-body {
      position: absolute;
      width: 145px;
      height: 210px;
      bottom: 14px;
      left: 18px;
      display: grid;
      place-items: center;
      border-radius: 12px 12px 58px 58px;
      background: linear-gradient(145deg, #f7efe1, #e5d7c2);
      clip-path: polygon(4% 0, 96% 0, 82% 88%, 74% 100%, 26% 100%, 18% 88%);
      color: #9d8164;
      font-size: 17px;
      font-weight: 700;
      letter-spacing: 3px;
    }

    .leaf {
      position: absolute;
      z-index: 3;
      width: 95px;
      height: 42px;
      border-radius: 100% 0 100% 0;
      background: #8f9477;
    }

    .leaf-one {
      right: 8%;
      bottom: 78px;
      transform: rotate(-20deg);
    }

    .leaf-two {
      right: 43%;
      top: 72px;
      transform: rotate(145deg) scale(.7);
    }

    .menu-section {
      max-width: 1180px;
      margin: 0 auto;
      padding: 68px 28px 100px;
    }

    .menu-heading {
      display: flex;
      align-items: end;
      justify-content: space-between;
      margin-bottom: 30px;
    }

    .menu-heading h2 {
      margin: 0;
      font-family: Georgia, serif;
      font-size: 34px;
    }

    .category-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .category-tab {
      padding: 10px 16px;
      border: 0;
      border-radius: 22px;
      background: transparent;
      color: #9b8b7d;
      cursor: pointer;
    }

    .category-tab.active {
      background: var(--brown);
      color: white;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 18px;
    }

    .product-card {
      position: relative;
      overflow: hidden;
      border: 1px solid #eee6da;
      background: white;
      transition: transform .2s, box-shadow .2s;
    }

    .product-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 28px rgba(74, 58, 49, .08);
    }

    .product-image {
      height: 210px;
      display: grid;
      place-items: center;
      background: #eee5d7;
    }

    .badge {
      position: absolute;
      top: 12px;
      left: 12px;
      padding: 6px 9px;
      border-radius: 12px;
      background: rgba(255, 253, 248, .92);
      color: #9b8168;
      font-size: 11px;
    }

    .drink {
      width: 96px;
      height: 150px;
      border-radius: 12px 12px 28px 28px;
      background: linear-gradient(160deg, #d9b58e 0 58%, #b98864 58%);
      clip-path: polygon(5% 0, 95% 0, 82% 88%, 74% 100%, 26% 100%, 18% 88%);
      position: relative;
    }

    .drink::before {
      content: "";
      position: absolute;
      width: 108px;
      height: 18px;
      top: -5px;
      left: -6px;
      border: 2px solid rgba(117, 92, 70, .12);
      border-radius: 50%;
      background: #f3eadd;
    }

    .product-info {
      padding: 17px 18px 16px;
    }

    .product-name-row {
      display: flex;
      align-items: start;
      justify-content: space-between;
      gap: 8px;
    }

    .product-name {
      margin: 0;
      font-size: 16px;
    }

    .product-price {
      font-size: 15px;
      font-weight: 700;
      white-space: nowrap;
    }

    .product-subtitle {
      min-height: 34px;
      margin: 7px 0 15px;
      color: #9a8b7e;
      font-size: 12px;
    }

    .add-button {
      width: 100%;
      height: 38px;
      border: 1px solid var(--line);
      background: transparent;
      color: var(--brown);
      cursor: pointer;
    }

    .add-button:hover {
      border-color: var(--brown);
      background: var(--brown);
      color: white;
    }

    .floating-cart {
      position: fixed;
      z-index: 30;
      right: 28px;
      bottom: 28px;
      width: 64px;
      height: 64px;
      border: 0;
      border-radius: 50%;
      background: var(--brown);
      color: white;
      cursor: pointer;
    }

    .floating-cart span {
      position: absolute;
      top: 3px;
      right: 4px;
      width: 21px;
      height: 21px;
      display: grid;
      place-items: center;
      border-radius: 50%;
      background: #d7b68f;
      color: var(--brown);
      font-size: 11px;
      font-weight: 700;
    }

    .cart-panel {
      position: fixed;
      z-index: 50;
      top: 0;
      right: 0;
      bottom: 0;
      width: 390px;
      display: grid;
      grid-template-rows: auto 1fr auto;
      background: var(--paper);
      box-shadow: -12px 0 40px rgba(74, 58, 49, .12);
      transform: translateX(100%);
      transition: transform .28s ease;
    }

    .cart-panel.open {
      transform: translateX(0);
    }

    .backdrop {
      position: fixed;
      z-index: 45;
      inset: 0;
      background: rgba(74, 58, 49, .18);
      opacity: 0;
      pointer-events: none;
    }

    .backdrop.open {
      opacity: 1;
      pointer-events: auto;
    }

    .cart-header,
    .cart-footer {
      padding: 24px 28px;
    }

    .cart-header {
      display: flex;
      justify-content: space-between;
      border-bottom: 1px solid var(--line);
    }

    .cart-header h3 {
      margin: 0;
    }

    .close-cart,
    .dialog-close {
      border: 0;
      background: transparent;
      color: var(--brown);
      font-size: 28px;
      cursor: pointer;
    }

    .cart-items {
      overflow-y: auto;
      padding: 10px 28px;
    }

    .cart-empty {
      height: 100%;
      display: grid;
      place-items: center;
      color: #aa9b8d;
    }

    .cart-item {
      display: grid;
      grid-template-columns: 1fr auto;
      align-items: center;
      padding: 14px 0;
      border-bottom: 1px solid #f0e8dc;
    }

    .quantity {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .quantity button {
      width: 24px;
      height: 24px;
      border: 1px solid var(--line);
      border-radius: 50%;
      background: white;
      color: var(--brown);
      cursor: pointer;
    }

    .cart-footer {
      border-top: 1px solid var(--line);
    }

    .cart-total {
      display: flex;
      justify-content: space-between;
      margin-bottom: 16px;
    }

    .checkout-button {
      width: 100%;
      height: 50px;
      border: 0;
      background: var(--brown);
      color: white;
      cursor: pointer;
    }

    .toast {
      position: fixed;
      z-index: 80;
      left: 50%;
      bottom: 30px;
      transform: translate(-50%, 20px);
      padding: 12px 18px;
      border-radius: 24px;
      background: var(--brown);
      color: white;
      opacity: 0;
      transition: .25s;
    }

    .toast.show {
      transform: translate(-50%, 0);
      opacity: 1;
    }

    .admin-dialog {
      width: min(900px, calc(100vw - 40px));
      max-height: calc(100vh - 40px);
      padding: 0;
      border: 0;
      border-radius: 8px;
      color: var(--brown);
      box-shadow: 0 24px 80px rgba(74, 58, 49, .22);
    }

    .admin-dialog::backdrop {
      background: rgba(74, 58, 49, .32);
    }

    .admin-header {
      height: 92px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 20px 28px;
      border-bottom: 1px solid var(--line);
    }

    .admin-header h2 {
      margin: 0;
    }

    .admin-body {
      max-height: 410px;
      overflow-y: auto;
      padding: 24px 28px;
    }

    .item-editor-row,
    .category-editor-row {
      display: grid;
      gap: 8px;
      align-items: center;
      margin-bottom: 8px;
    }

    .item-editor-row {
      grid-template-columns: 1fr 1fr 90px 120px 32px;
    }

    .category-editor-row {
      grid-template-columns: 1fr 32px;
    }

    .item-editor-row input,
    .item-editor-row select,
    .category-editor-row input {
      height: 38px;
      padding: 0 8px;
      border: 1px solid var(--line);
      border-radius: 3px;
      color: var(--brown);
    }

    .remove-button,
    .add-item {
      border: 0;
      background: transparent;
      color: var(--brown);
      cursor: pointer;
    }

    .admin-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 28px;
      border-top: 1px solid var(--line);
    }

    .secondary-button,
    .primary-button {
      height: 42px;
      padding: 0 18px;
      border-radius: 3px;
      cursor: pointer;
    }

    .secondary-button {
      margin-right: 8px;
      border: 1px solid var(--line);
      background: white;
    }

    .primary-button {
      border: 1px solid var(--brown);
      background: var(--brown);
      color: white;
    }

    @media (max-width: 900px) {
      .nav-links {
        display: none;
      }

      .topbar {
        grid-template-columns: 1fr auto;
      }

      .hero {
        grid-template-columns: 60% 40%;
      }

      .product-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 600px) {
      .topbar {
        height: 68px;
        padding: 0 20px;
      }

      .admin-button {
        width: 42px;
        padding: 0;
      }

      .admin-button span {
        display: none;
      }

      .hero {
        min-height: 430px;
        grid-template-columns: 1fr;
      }

      .hero-copy {
        z-index: 3;
        padding: 55px 24px;
      }

      .hero h1 {
        font-size: 46px;
      }

      .hero-art {
        position: absolute;
        right: -100px;
        bottom: 0;
        width: 390px;
        height: 430px;
        opacity: .55;
      }

      .menu-section {
        padding: 48px 16px 90px;
      }

      .menu-heading {
        align-items: start;
      }

      .product-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 10px;
      }

      .product-image {
        height: 150px;
      }

      .product-info {
        padding: 13px 12px;
      }

      .cart-panel {
        width: 92vw;
      }

      .item-editor-row {
        grid-template-columns: 1fr 90px 32px;
      }

      .item-editor-row input:nth-child(2),
      .item-editor-row select {
        display: none;
      }
    }
  </style>
</head>

<body>
  <header class="topbar">
    <a class="brand" href="#">
      <span class="brand-mark">M</span>
      <span>MILO</span>
    </a>

    <nav class="nav-links">
      <a href="#menu">選購菜單</a>
      <a href="#about">關於 MILO</a>
    </nav>

    <button class="admin-button" id="adminButton" type="button">
      <span>⚙</span> 菜單管理
    </button>
  </header>

  <main>
    <section class="hero">
      <div class="hero-copy">
        <p class="eyebrow">SEOUL · DAILY BAKERY</p>
        <h1>慢下來，<br>享受一杯好茶。</h1>
        <p class="hero-description">
          精選韓式甜點與手作飲品，<br>
          為每個平凡時刻帶來溫柔。
        </p>
      </div>

      <div class="hero-art" aria-hidden="true">
        <div class="sun"></div>
        <div class="cup">
          <div class="cup-lid"></div>
          <div class="cup-body">MILO</div>
        </div>
        <div class="leaf leaf-one"></div>
        <div class="leaf leaf-two"></div>
      </div>
    </section>

    <section class="menu-section" id="menu">
      <div class="menu-heading">
        <div>
          <p class="eyebrow">MILO MENU</p>
          <h2>今日推薦</h2>
        </div>
        <div class="category-tabs" id="categoryTabs"></div>
      </div>

      <div class="product-grid" id="productGrid"></div>
    </section>
  </main>

  <button class="floating-cart" id="floatingCart" type="button">
    購物袋
    <span id="cartCount">0</span>
  </button>

  <aside class="cart-panel" id="cartPanel">
    <div class="cart-header">
      <div>
        <p class="eyebrow">YOUR ORDER</p>
        <h3>我的訂單</h3>
      </div>
      <button class="close-cart" id="closeCart" type="button">×</button>
    </div>

    <div class="cart-items" id="cartItems">
      <div class="cart-empty">購物袋是空的</div>
    </div>

    <div class="cart-footer">
      <div class="cart-total">
        <span>總計</span>
        <strong id="cartTotal">$0</strong>
      </div>
      <button class="checkout-button" id="checkoutButton" type="button">
        確認點餐
      </button>
    </div>
  </aside>

  <div class="backdrop" id="cartBackdrop"></div>
  <div class="toast" id="toast"></div>

  <dialog class="admin-dialog" id="adminDialog">
    <div class="admin-header">
      <div>
        <p class="eyebrow">MENU SETTINGS</p>
        <h2>菜單管理</h2>
      </div>
      <button class="dialog-close" id="closeAdmin" type="button">×</button>
    </div>

    <div class="admin-body">
      <h3>商品種類</h3>
      <div id="categoryEditor"></div>

      <h3>商品品項</h3>
      <button class="add-item" id="addItem" type="button">＋ 新增商品</button>
      <div id="itemEditor"></div>
    </div>

    <div class="admin-footer">
      <span id="saveStatus">變更尚未儲存</span>
      <div>
        <button class="secondary-button" id="cancelAdmin" type="button">取消</button>
        <button class="primary-button" id="saveMenu" type="button">儲存並更新</button>
      </div>
    </div>
  </dialog>

  <script>
    let menu = JSON.parse(localStorage.getItem("milo-menu")) || {
      categories: [
        { id: "coffee", name: "Coffee" },
        { id: "tea", name: "Tea" },
        { id: "ade", name: "Ade" },
        { id: "dessert", name: "Dessert" }
      ],
      items: [
        { id: "1", category: "coffee", name: "奶油拿鐵", subtitle: "濃郁咖啡香 × 絲滑奶泡", price: 145, badge: "人氣" },
        { id: "2", category: "coffee", name: "焦糖海鹽咖啡", subtitle: "焦糖甜感 × 海鹽尾韻", price: 155, badge: "人氣" },
        { id: "3", category: "coffee", name: "美式咖啡", subtitle: "清爽焙炒 × 醇厚回甘", price: 105, badge: "" },
        { id: "4", category: "tea", name: "焙茶拿鐵", subtitle: "日式焙茶 × 柔和鮮奶", price: 135, badge: "推薦" },
        { id: "5", category: "tea", name: "韓式柚子茶", subtitle: "酸甜柚香 × 醇厚果肉", price: 130, badge: "" },
        { id: "6", category: "ade", name: "葡萄柚氣泡飲", subtitle: "清爽葡萄柚 × 細緻氣泡", price: 140, badge: "清爽" },
        { id: "7", category: "dessert", name: "伯爵鬆餅", subtitle: "酥脆外皮 × 柔軟內餡", price: 165, badge: "每日限量" }
      ]
    };

    let activeCategory = "all";
    const cart = new Map();

    const productGrid = document.getElementById("productGrid");
    const categoryTabs = document.getElementById("categoryTabs");
    const cartPanel = document.getElementById("cartPanel");
    const cartBackdrop = document.getElementById("cartBackdrop");

    function escapeHtml(value) {
      return String(value).replace(/[&<>"']/g, character => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#039;"
      }[character]));
    }

    function renderMenu() {
      categoryTabs.innerHTML = "";

      const allButton = document.createElement("button");
      allButton.type = "button";
      allButton.className = "category-tab " + (activeCategory === "all" ? "active" : "");
      allButton.textContent = "全部";
      allButton.onclick = () => setCategory("all");
      categoryTabs.appendChild(allButton);

      menu.categories.forEach(category => {
        const button = document.createElement("button");
        button.type = "button";
        button.className = "category-tab " + (activeCategory === category.id ? "active" : "");
        button.textContent = category.name;
        button.onclick = () => setCategory(category.id);
        categoryTabs.appendChild(button);
      });

      const visibleItems = menu.items.filter(item =>
        activeCategory === "all" || item.category === activeCategory
      );

      productGrid.innerHTML = visibleItems.map(item => `
        <article class="product-card">
          <div class="product-image">
            ${item.badge ? `<span class="badge">${escapeHtml(item.badge)}</span>` : ""}
            <div class="drink"></div>
          </div>
          <div class="product-info">
            <div class="product-name-row">
              <h3 class="product-name">${escapeHtml(item.name)}</h3>
              <span class="product-price">$${Number(item.price)}</span>
            </div>
            <p class="product-subtitle">${escapeHtml(item.subtitle)}</p>
            <button class="add-button" type="button" data-id="${escapeHtml(item.id)}">
              加入訂單
            </button>
          </div>
        </article>
      `).join("");

      productGrid.querySelectorAll(".add-button").forEach(button => {
        button.onclick = () => addToCart(button.dataset.id);
      });
    }

    function setCategory(categoryId) {
      activeCategory = categoryId;
      renderMenu();
    }

    function addToCart(id) {
      cart.set(id, (cart.get(id) || 0) + 1);
      renderCart();
      showToast("已加入訂單");
    }

    function renderCart() {
      const cartItems = document.getElementById("cartItems");
      let count = 0;
      let total = 0;
      const rows = [];

      cart.forEach((quantity, id) => {
        const item = menu.items.find(entry => entry.id === id);
        if (!item) return;

        count += quantity;
        total += item.price * quantity;

        rows.push(`
          <div class="cart-item">
            <div>
              <strong>${escapeHtml(item.name)}</strong>
              <div>$${item.price}</div>
            </div>
            <div class="quantity">
              <button type="button" data-action="minus" data-id="${escapeHtml(id)}">−</button>
              <span>${quantity}</span>
              <button type="button" data-action="plus" data-id="${escapeHtml(id)}">＋</button>
            </div>
          </div>
        `);
      });

      cartItems.innerHTML = rows.length
        ? rows.join("")
        : '<div class="cart-empty">購物袋是空的</div>';

      document.getElementById("cartCount").textContent = count;
      document.getElementById("cartTotal").textContent = `$${total}`;

      cartItems.querySelectorAll(".quantity button").forEach(button => {
        button.onclick = () => {
          const id = button.dataset.id;
          const quantity = (cart.get(id) || 0)
            + (button.dataset.action === "plus" ? 1 : -1);

          if (quantity > 0) {
            cart.set(id, quantity);
          } else {
            cart.delete(id);
          }

          renderCart();
        };
      });
    }

    function openCart() {
      cartPanel.classList.add("open");
      cartBackdrop.classList.add("open");
    }

    function closeCart() {
      cartPanel.classList.remove("open");
      cartBackdrop.classList.remove("open");
    }

    function showToast(message) {
      const toast = document.getElementById("toast");
      toast.textContent = message;
      toast.classList.add("show");

      clearTimeout(showToast.timer);
      showToast.timer = setTimeout(() => {
        toast.classList.remove("show");
      }, 1800);
    }

    document.getElementById("floatingCart").onclick = openCart;
    document.getElementById("closeCart").onclick = closeCart;
    cartBackdrop.onclick = closeCart;

    document.getElementById("checkoutButton").onclick = () => {
      if (cart.size === 0) {
        showToast("購物袋是空的");
        return;
      }

      cart.clear();
      renderCart();
      closeCart();
      showToast("點餐已送出，謝謝！");
    };

    function renderAdmin() {
      const categoryEditor = document.getElementById("categoryEditor");
      categoryEditor.innerHTML = menu.categories.map(category => `
        <div class="category-editor-row" data-category-id="${escapeHtml(category.id)}">
          <input type="text" class="category-name" value="${escapeHtml(category.name)}">
          <button class="remove-button" type="button" data-remove-category="${escapeHtml(category.id)}">×</button>
        </div>
      `).join("");

      const itemEditor = document.getElementById("itemEditor");
      itemEditor.innerHTML = menu.items.map(item => `
        <div class="item-editor-row" data-item-id="${escapeHtml(item.id)}">
          <input type="text" class="item-name" value="${escapeHtml(item.name)}">
          <input type="text" class="item-subtitle" value="${escapeHtml(item.subtitle)}">
          <input type="number" class="item-price" value="${Number(item.price)}" min="0">
          <select class="item-category">
            ${menu.categories.map(category => `
              <option value="${escapeHtml(category.id)}"
                ${category.id === item.category ? "selected" : ""}>
                ${escapeHtml(category.name)}
              </option>
            `).join("")}
          </select>
          <button class="remove-button" type="button" data-remove-item="${escapeHtml(item.id)}">×</button>
        </div>
      `).join("");

      categoryEditor.querySelectorAll("[data-remove-category]").forEach(button => {
        button.onclick = () => {
          const id = button.dataset.removeCategory;
          menu.categories = menu.categories.filter(category => category.id !== id);
          menu.items = menu.items.filter(item => item.category !== id);
          renderAdmin();
        };
      });

      itemEditor.querySelectorAll("[data-remove-item]").forEach(button => {
        button.onclick = () => {
          const id = button.dataset.removeItem;
          menu.items = menu.items.filter(item => item.id !== id);
          renderAdmin();
        };
      });

      document.querySelectorAll(".item-editor-row input, .category-editor-row input")
        .forEach(input => {
          input.oninput = () => {
            document.getElementById("saveStatus").textContent = "變更尚未儲存";
          };
        });
    }

    const adminDialog = document.getElementById("adminDialog");

    document.getElementById("adminButton").onclick = () => {
      renderAdmin();
      adminDialog.showModal();
    };

    document.getElementById("closeAdmin").onclick = () => adminDialog.close();
    document.getElementById("cancelAdmin").onclick = () => adminDialog.close();

    document.getElementById("addItem").onclick = () => {
      menu.items.push({
        id: String(Date.now()),
        category: menu.categories[0]?.id || "",
        name: "新商品",
        subtitle: "商品描述",
        price: 120,
        badge: ""
      });
      renderAdmin();
    };

    document.getElementById("saveMenu").onclick = () => {
      document.querySelectorAll(".category-editor-row").forEach(row => {
        const id = row.dataset.categoryId;
        const category = menu.categories.find(entry => entry.id === id);

        if (category) {
          category.name = row.querySelector(".category-name").value.trim() || "未命名種類";
        }
      });

      document.querySelectorAll(".item-editor-row").forEach(row => {
        const item = menu.items.find(entry =>
          entry.id === row.dataset.itemId
        );

        if (!item) return;

        item.name = row.querySelector(".item-name").value.trim() || "未命名商品";
        item.subtitle = row.querySelector(".item-subtitle").value.trim();
        item.price = Number(row.querySelector(".item-price").value) || 0;
        item.category = row.querySelector(".item-category").value;
      });

      localStorage.setItem("milo-menu", JSON.stringify(menu));
      activeCategory = "all";
      renderMenu();
      adminDialog.close();
      showToast("菜單已儲存並更新");
    };

    renderMenu();
  </script>
</body>
</html>