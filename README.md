<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Full Project Implementation: Portfolio • To‑Do • Products</title>
  <style>
    :root{
      --bg: #0f172a;          /* slate-900 */
      --panel: #111827;       /* gray-900 */
      --panel-2: #0b1220;     /* deeper */
      --text: #e5e7eb;        /* gray-200 */
      --muted: #94a3b8;       /* slate-400 */
      --brand: #22d3ee;       /* cyan-400 */
      --accent: #a78bfa;      /* violet-400 */
      --ok: #34d399;          /* green-400 */
      --warn: #f59e0b;        /* amber-500 */
      --danger: #ef4444;      /* red-500 */
      --card: #111827;
      --radius: 16px;
      --shadow: 0 10px 25px rgba(0,0,0,.25);
    }

    *{ box-sizing: border-box; }
    html, body { height: 100%; }
    body{
      margin: 0; font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Helvetica, Arial, "Apple Color Emoji", "Segoe UI Emoji";
      background: linear-gradient(180deg, var(--bg), #060a14 65%);
      color: var(--text);
    }

    /* Layout */
    .container{ width: min(1200px, 92vw); margin: 0 auto; padding: 24px 0 64px; }
    header{
      position: sticky; top: 0; z-index: 50; backdrop-filter: blur(10px);
      background: rgba(3, 6, 12, .6); border-bottom: 1px solid rgba(255,255,255,.06);
    }
    .nav{ display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 16px 0; }
    .brand{ display:flex; align-items:center; gap:10px; font-weight:700; letter-spacing:.3px; }
    .brand .dot{ width:12px; height:12px; background:linear-gradient(135deg,var(--brand),var(--accent)); border-radius:50%; box-shadow:0 0 18px var(--brand); }
    .nav a{ color: var(--muted); text-decoration: none; padding: 8px 12px; border-radius: 10px; transition: .2s ease; }
    .nav a:hover, .nav a.active{ color: var(--text); background: rgba(255,255,255,.05); }

    main{ display:grid; gap: 56px; margin-top: 16px; }
    section{ scroll-margin-top: 96px; }
    .section-card{ background: radial-gradient(100% 100% at 0% 0%, rgba(167,139,250,.08), rgba(34,211,238,.03) 50%, rgba(17,24,39,.5) 100%), var(--panel);
      border: 1px solid rgba(255,255,255,.06); border-radius: var(--radius); box-shadow: var(--shadow); padding: 28px; }

    h1,h2,h3{ margin: 0 0 12px; line-height: 1.2; }
    h1{ font-size: clamp(28px, 3.5vw, 40px); }
    h2{ font-size: clamp(22px, 2.5vw, 28px); }
    p{ color: var(--muted); margin: 0 0 16px; }

    .grid{ display:grid; gap: 16px; }
    .grid.cols-3{ grid-template-columns: repeat(1, 1fr); }
    @media (min-width: 640px){ .grid.cols-3{ grid-template-columns: repeat(2, 1fr); } }
    @media (min-width: 980px){ .grid.cols-3{ grid-template-columns: repeat(3, 1fr); } }

    .card{ background: var(--card); border: 1px solid rgba(255,255,255,.06); border-radius: 14px; padding: 16px; box-shadow: var(--shadow); }
    .pill{ display:inline-block; padding: 6px 10px; border-radius: 999px; background: rgba(34,211,238,.1); color: var(--brand); border: 1px solid rgba(34,211,238,.25); font-size: 12px; }

    .row{ display:flex; gap:12px; align-items:center; }
    .row.wrap{ flex-wrap: wrap; }
    .spacer{ flex:1; }
    .btn{ cursor: pointer; border: 1px solid rgba(255,255,255,.1); background: rgba(255,255,255,.04); color: var(--text); border-radius: 12px; padding: 10px 14px; font-weight: 600; }
    .btn:hover{ background: rgba(255,255,255,.08); }
    .btn.primary{ background: linear-gradient(135deg, var(--brand), var(--accent)); color: #001119; border: none; }
    .btn.ghost{ background: transparent; border: 1px dashed rgba(255,255,255,.25); }
    input, select, textarea{ width:100%; padding:12px 14px; border-radius:12px; background:#0a1324; color:var(--text); border: 1px solid rgba(255,255,255,.12); outline:none; }
    input::placeholder, textarea::placeholder{ color: #718096; }
    label{ font-size: 13px; color: var(--muted); }
    form{ display:grid; gap:12px; }

    /* Hero */
    .hero{ display:grid; gap: 16px; align-items:center; grid-template-columns: 1fr; }
    @media (min-width: 900px){ .hero{ grid-template-columns: 1.1fr .9fr; } }
    .hero .panel{ background: linear-gradient(145deg, rgba(34,211,238,.08), rgba(167,139,250,.1)); border: 1px solid rgba(255,255,255,.06); padding: 20px; border-radius: 16px; }

    /* Projects cards */
    .project-card h3{ margin-bottom: 6px; }
    .project-card p{ font-size: 14px; }

    /* To‑Do */
    .todo-wrap{ display:grid; gap: 16px; grid-template-columns: 1fr; }
    @media (min-width: 900px){ .todo-wrap{ grid-template-columns: 1fr 1fr; } }
    .todo-item{ display:flex; align-items:center; gap: 10px; padding: 10px 12px; border-radius: 12px; border: 1px solid rgba(255,255,255,.08); background: #0b1220; }
    .todo-item.done{ opacity:.7; text-decoration: line-through; }
    .todo-actions{ display:flex; gap:8px; margin-left:auto; }

    /* Products */
    .product-grid{ display:grid; gap:14px; grid-template-columns: repeat(1,1fr); }
    @media (min-width: 640px){ .product-grid{ grid-template-columns: repeat(2,1fr); } }
    @media (min-width: 980px){ .product-grid{ grid-template-columns: repeat(3,1fr); } }
    .product-card h4{ margin: 6px 0; }
    .price{ font-weight:700; }

    footer{ text-align:center; color:var(--muted); padding: 32px 0; }
    .small{ font-size:12px; color:var(--muted); }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <div class="brand">
        <span class="dot"></span>
        <span>Full Project Implementation</span>
      </div>
      <nav class="row wrap">
        <a href="#portfolio" class="active">Portfolio</a>
        <a href="#todo">To‑Do App</a>
        <a href="#products">Products</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- =================== PORTFOLIO (Step 1) =================== -->
    <section id="portfolio" class="section-card">
      <div class="hero">
        <div>
          <h1>Personal Portfolio Website</h1>
          <p>Objective: <strong>Combine HTML, CSS, and JavaScript to build fully‑functioning projects.</strong> Step 1 is to design & build a portfolio with <em>About</em>, <em>Projects</em>, and <em>Contact</em> sections — fully responsive.</p>
          <div class="row wrap" style="gap:10px; margin-top:8px;">
            <a class="btn primary" href="#projects-list">See Projects</a>
            <a class="btn" href="#contact">Contact Me</a>
          </div>
        </div>
        <div class="panel">
          <div class="row wrap" style="gap:10px; align-items:center;">
            <span class="pill">Responsive</span>
            <span class="pill">Accessible</span>
            <span class="pill">Vanilla JS</span>
          </div>
          <p style="margin-top:10px">This single file showcases all three mini‑apps. Use the top navigation to jump between sections.</p>
        </div>
      </div>

      <!-- About -->
      <div style="margin-top:24px" class="card">
        <h2>About</h2>
        <p>Hello! I'm <strong>Your Name</strong>, a web developer focused on clean UI, performance, and delightful UX. I enjoy building projects that solve real problems and look great on every screen size.</p>
        <div class="row wrap" style="gap:10px">
          <span class="pill">HTML5</span>
          <span class="pill">CSS3</span>
          <span class="pill">JavaScript</span>
          <span class="pill">LocalStorage</span>
          <span class="pill">Filtering & Sorting</span>
        </div>
      </div>

      <!-- Projects -->
      <div id="projects-list" style="margin-top:24px" class="card">
        <h2>Projects</h2>
        <div class="grid cols-3">
          <article class="project-card card">
            <h3>To‑Do / Notes App</h3>
            <p>Tasks persist via <code>localStorage</code>. Add, complete, filter, and remove tasks; everything survives page refresh.</p>
            <a class="btn" href="#todo">Open To‑Do App</a>
          </article>
          <article class="project-card card">
            <h3>Product Listing</h3>
            <p>Filter by category & price and sort by rating or price. Client‑side demo with mock data.</p>
            <a class="btn" href="#products">Open Products</a>
          </article>
          <article class="project-card card">
            <h3>Portfolio</h3>
            <p>Responsive single‑page layout with accessible components and utility classes.</p>
            <a class="btn" href="#portfolio">Go to Top</a>
          </article>
        </div>
      </div>

      <!-- Contact -->
      <div id="contact" style="margin-top:24px" class="card">
        <h2>Contact</h2>
        <form id="contactForm" novalidate>
          <div class="row" style="gap:12px">
            <div style="flex:1">
              <label for="name">Name</label>
              <input id="name" name="name" placeholder="Jane Doe" required />
            </div>
            <div style="flex:1">
              <label for="email">Email</label>
              <input id="email" name="email" type="email" placeholder="jane@example.com" required />
            </div>
          </div>
          <div>
            <label for="message">Message</label>
            <textarea id="message" name="message" placeholder="Tell me about your project…" rows="4" required></textarea>
          </div>
          <div class="row" style="gap:10px; align-items:center;">
            <button class="btn primary" type="submit">Send</button>
            <span class="small" id="contactStatus" role="status" aria-live="polite"></span>
          </div>
        </form>
      </div>
    </section>

    <!-- =================== TO‑DO APP (Step 2) =================== -->
    <section id="todo" class="section-card">
      <h2>To‑Do / Note‑Taking App (with LocalStorage)</h2>
      <p>Step 2: Create a to‑do or note‑taking app and <strong>enhance it with LocalStorage</strong> so tasks/notes persist across refreshes.</p>

      <div class="todo-wrap">
        <div class="card">
          <h3>Add Task</h3>
          <form id="todoForm" class="row" style="gap:10px" autocomplete="off">
            <input id="todoInput" placeholder="e.g., Finish portfolio case study" required />
            <button class="btn primary" type="submit">Add</button>
          </form>

          <div class="row wrap" style="gap:8px; margin-top:12px">
            <button class="btn ghost" data-filter="all">All</button>
            <button class="btn ghost" data-filter="active">Active</button>
            <button class="btn ghost" data-filter="completed">Completed</button>
            <span class="spacer"></span>
            <button class="btn" id="clearCompleted">Clear Completed</button>
          </div>
        </div>

        <div class="card">
          <h3>Tasks</h3>
          <div id="todoList" aria-live="polite"></div>
          <p class="small" style="margin-top:10px">Data key: <code>todos</code> in <code>localStorage</code>.</p>
        </div>
      </div>
    </section>

    <!-- =================== PRODUCT LISTING (Step 3) =================== -->
    <section id="products" class="section-card">
      <h2>Product Listing with Filtering & Sorting</h2>
      <p>Step 3: Build a product page where users can filter by <strong>category</strong> or <strong>price</strong>, and sort by criteria like <strong>rating</strong>.</p>

      <div class="card" style="margin-bottom:14px">
        <form id="productControls" class="row wrap" style="gap:10px; align-items:flex-end">
          <div style="min-width:180px; flex:1">
            <label for="q">Search</label>
            <input id="q" placeholder="Search by name…" />
          </div>
          <div style="min-width:180px">
            <label for="category">Category</label>
            <select id="category">
              <option value="all">All</option>
              <option>Electronics</option>
              <option>Clothing</option>
              <option>Books</option>
              <option>Home</option>
            </select>
          </div>
          <div>
            <label for="minPrice">Min Price</label>
            <input id="minPrice" type="number" min="0" step="1" placeholder="0" />
          </div>
          <div>
            <label for="maxPrice">Max Price</label>
            <input id="maxPrice" type="number" min="0" step="1" placeholder="9999" />
          </div>
          <div>
            <label for="sort">Sort</label>
            <select id="sort">
              <option value="rating-desc">Rating ↓</option>
              <option value="price-asc">Price ↑</option>
              <option value="price-desc">Price ↓</option>
              <option value="name-asc">Name A → Z</option>
            </select>
          </div>
          <button class="btn" type="reset" id="resetProducts">Reset</button>
        </form>
      </div>

      <div id="productGrid" class="product-grid" aria-live="polite"></div>
    </section>
  </main>

  <footer>
    <div class="container">
      Built with ❤ using HTML, CSS & JavaScript. Fully responsive, no frameworks.
    </div>
  </footer>

  <script>
    // -------------- Utilities --------------
    const $ = (sel, ctx=document) => ctx.querySelector(sel);
    const $$ = (sel, ctx=document) => Array.from(ctx.querySelectorAll(sel));

    // -------------- Nav active state --------------
    const links = $$('.nav a');
    const sections = ['portfolio','todo','products'].map(id => document.getElementById(id));
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if(entry.isIntersecting){
          links.forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#' + entry.target.id));
        }
      })
    }, { threshold: .5 });
    sections.forEach(s => observer.observe(s));

    // -------------- Contact form (demo) --------------
    $('#contactForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const name = $('#name').value.trim();
      const email = $('#email').value.trim();
      const msg = $('#message').value.trim();
      const status = $('#contactStatus');
      if(!name || !email || !msg){
        status.textContent = 'Please fill in all fields.';
        status.style.color = 'var(--warn)';
        return;
      }
      status.textContent = 'Thanks! Your message has been staged (demo only).';
      status.style.color = 'var(--ok)';
      e.target.reset();
    });

    // -------------- To‑Do App with LocalStorage --------------
    const TODO_KEY = 'todos';
    const state = { filter: 'all', items: [] };

    function loadTodos(){
      try{ state.items = JSON.parse(localStorage.getItem(TODO_KEY)) || []; }
      catch{ state.items = []; }
    }
    function saveTodos(){ localStorage.setItem(TODO_KEY, JSON.stringify(state.items)); }

    function renderTodos(){
      const list = $('#todoList');
      list.innerHTML = '';
      const filtered = state.items.filter(t => {
        if(state.filter === 'active') return !t.done;
        if(state.filter === 'completed') return t.done;
        return true;
      });
      if(filtered.length === 0){
        list.innerHTML = '<p class="small">No tasks found. Add one above!</p>';
        return;
      }
      filtered.forEach((t) => {
        const row = document.createElement('div');
        row.className = 'todo-item' + (t.done ? ' done' : '');
        row.innerHTML = `
          <input type="checkbox" aria-label="Toggle done" ${t.done ? 'checked' : ''} />
          <span style="flex:1">${escapeHtml(t.text)}</span>
          <div class="todo-actions">
            <button class="btn ghost" aria-label="Edit">Edit</button>
            <button class="btn" aria-label="Delete">Delete</button>
          </div>`;
        const [checkbox, textSpan, actions] = [row.children[0], row.children[1], row.children[2]];
        checkbox.addEventListener('change', () => { t.done = !t.done; saveTodos(); renderTodos(); });
        actions.children[0].addEventListener('click', () => {
          const newText = prompt('Edit task', t.text);
          if(newText !== null){ t.text = newText.trim(); saveTodos(); renderTodos(); }
        });
        actions.children[1].addEventListener('click', () => {
          state.items = state.items.filter(x => x !== t); saveTodos(); renderTodos();
        });
        list.appendChild(row);
      });
    }

    function escapeHtml(str){ return str.replace(/[&<>"]/g, s => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[s])); }

    $('#todoForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const input = $('#todoInput');
      const text = input.value.trim();
      if(!text) return;
      state.items.unshift({ text, done:false, id: crypto.randomUUID?.() || Date.now() });
      input.value = '';
      saveTodos();
      renderTodos();
    });

    $$('#todo [data-filter]').forEach(btn => btn.addEventListener('click', () => {
      state.filter = btn.dataset.filter; renderTodos();
    }));

    $('#clearCompleted').addEventListener('click', () => {
      state.items = state.items.filter(t => !t.done); saveTodos(); renderTodos();
    });

    loadTodos();
    renderTodos();

    // -------------- Product Listing: filter & sort --------------
    const products = [
      { id:1, name:'Noise‑Cancel Headphones', category:'Electronics', price:199, rating:4.5 },
      { id:2, name:'Cotton Crew T‑Shirt', category:'Clothing', price:19, rating:4.2 },
      { id:3, name:'Stainless Water Bottle', category:'Home', price:29, rating:4.7 },
      { id:4, name:'4K Action Camera', category:'Electronics', price:249, rating:4.3 },
      { id:5, name:'Minimal Desk Lamp', category:'Home', price:59, rating:4.6 },
      { id:6, name:'Modern JavaScript (Book)', category:'Books', price:39, rating:4.8 },
      { id:7, name:'Denim Jacket', category:'Clothing', price:69, rating:4.1 },
      { id:8, name:'E‑Reader', category:'Electronics', price:129, rating:4.4 },
      { id:9, name:'Cozy Throw Blanket', category:'Home', price:45, rating:4.0 },
      { id:10, name:'Data Structures (Book)', category:'Books', price:49, rating:4.9 },
    ];

    function renderProducts(list){
      const grid = $('#productGrid');
      grid.innerHTML = '';
      if(list.length === 0){ grid.innerHTML = '<p class="small">No products match your filters.</p>'; return; }
      list.forEach(p => {
        const card = document.createElement('article');
        card.className = 'product-card card';
        card.innerHTML = `
          <div class="pill">${p.category}</div>
          <h4>${p.name}</h4>
          <div class="row" style="justify-content:space-between">
            <div>⭐ ${p.rating.toFixed(1)}</div>
            <div class="price">$${p.price}</div>
          </div>
          <div class="row" style="gap:8px; margin-top:10px">
            <button class="btn">Add to Cart</button>
            <button class="btn ghost">Wishlist</button>
          </div>
        `;
        grid.appendChild(card);
      });
    }

    function applyProductFilters(){
      const q = $('#q').value.trim().toLowerCase();
      const cat = $('#category').value;
      const min = parseFloat($('#minPrice').value || '0');
      const max = parseFloat($('#maxPrice').value || Number.MAX_SAFE_INTEGER);
      const sort = $('#sort').value;

      let list = products.filter(p => (
        (cat === 'all' || p.category === cat) &&
        (p.price >= min && p.price <= max) &&
        (q === '' || p.name.toLowerCase().includes(q))
      ));

      list.sort((a,b) => {
        switch(sort){
          case 'rating-desc': return b.rating - a.rating;
          case 'price-asc': return a.price - b.price;
          case 'price-desc': return b.price - a.price;
          case 'name-asc': return a.name.localeCompare(b.name);
        }
        return 0;
      });

      renderProducts(list);
    }

    $('#productControls').addEventListener('input', applyProductFilters);
    $('#productControls').addEventListener('change', applyProductFilters);
    $('#resetProducts').addEventListener('click', (e) => {
      e.preventDefault();
      $('#q').value = '';
      $('#category').value = 'all';
      $('#minPrice').value = '';
      $('#maxPrice').value = '';
      $('#sort').value = 'rating-desc';
      applyProductFilters();
    });

    renderProducts(products);

  </script>
</body>
</html>
