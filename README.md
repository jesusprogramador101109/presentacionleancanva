<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>NexoWeb by Jesús — Tienda</title>
  <style>
    :root{
      --bg-dark:#0f172a;
      --bg-mid:#111827;
      --glass: rgba(255,255,255,0.04);
      --card: rgba(255,255,255,0.06);
      --muted:#94a3b8;
      --text:#e6eef8;
      --accent:#10b981;
      --accent-2:#f59e0b;
      --danger:#ef4444;
    }

    *{box-sizing:border-box;margin:0;padding:0}
    html,body{height:100%}
    body{
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: linear-gradient(180deg,var(--bg-dark),var(--bg-mid));
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
      padding-bottom:60px;
    }

    /* page layout */
    .wrap{max-width:1100px;margin:24px auto;padding:18px;}
    header{display:flex;justify-content:space-between;align-items:center;padding:14px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));backdrop-filter: blur(6px);}
    .brand{display:flex;gap:12px;align-items:center}
    .logo-box{width:52px;height:52px;border-radius:12px;background:var(--glass);display:flex;align-items:center;justify-content:center;font-weight:800;color:var(--text);font-size:18px}
    .brand-title{line-height:1}
    .brand-title h1{font-size:18px;margin-bottom:2px}
    .brand-title p{font-size:12px;color:var(--muted);margin:0}

    nav{display:flex;gap:12px;align-items:center}
    nav a, nav button{color:var(--text);text-decoration:none;background:transparent;border:0;font-size:14px;padding:6px 8px;cursor:pointer;border-radius:8px}
    nav a:hover, nav button:hover{color:var(--accent);background:rgba(255,255,255,0.01)}
    .icon-btn{background:var(--glass);padding:8px;border-radius:8px}

    /* hero */
    .hero{display:grid;grid-template-columns:1fr 320px;gap:18px;margin-top:18px}
    .hero .panel{background:var(--card);padding:18px;border-radius:12px}
    .hero h2{font-size:26px;margin-bottom:8px}
    .hero p{color:var(--muted);margin-bottom:12px}
    .hero .actions{display:flex;gap:10px}

    /* sections */
    section{margin-top:18px}
    .section-title{font-size:18px;margin-bottom:12px}
    .grid{display:grid;gap:14px}
    .grid-3{grid-template-columns:repeat(auto-fit,minmax(240px,1fr))}

    .card{background:rgba(255,255,255,0.03);padding:14px;border-radius:12px;display:flex;flex-direction:column;justify-content:space-between}
    .card h4{margin-bottom:8px}
    .card p{color:var(--muted);font-size:14px;margin-bottom:10px}

    .price{font-weight:700;font-size:18px}
    .card .row{display:flex;justify-content:space-between;align-items:center}

    input, textarea, select{
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.03);
      color: var(--text);
      padding:10px;
      border-radius:8px;
      width:100%;
      font-size:14px;
    }
    input::placeholder, textarea::placeholder{color:rgba(255,255,255,0.35)}
    textarea{min-height:110px;resize:vertical}

    .btn{background:var(--accent);color:#042014;border:0;padding:9px 14px;border-radius:10px;cursor:pointer;font-weight:700}
    .btn-outline{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--text);padding:9px 12px;border-radius:10px;cursor:pointer}
    .btn-ghost{background:transparent;border:0;color:var(--text)}

    /* cart floating panel */
    #cartPanel{
      position:fixed;right:18px;top:88px;width:340px;
      background:linear-gradient(180deg, rgba(17,24,39,0.96), rgba(15,23,42,0.98));
      border:1px solid rgba(255,255,255,0.04);
      padding:12px;border-radius:12px;display:none;flex-direction:column;gap:10px;z-index:60;box-shadow:0 10px 30px rgba(2,6,23,0.6)
    }
    #cartPanel h3{margin:0 0 6px 0}
    .cart-item{display:flex;justify-content:space-between;align-items:center;padding:8px;background:rgba(255,255,255,0.02);border-radius:8px}
    .cart-item small{display:block;color:var(--muted);font-size:12px}
    .cart-actions{display:flex;gap:8px;justify-content:flex-end}

    /* message toast */
    #toast{
      position:fixed;left:50%;transform:translateX(-50%);bottom:22px;background:var(--accent);color:#042014;padding:12px 18px;border-radius:10px;display:none;font-weight:700;z-index:80;
    }

    /* modals */
    .modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,0.6);display:none;align-items:center;justify-content:center;z-index:70}
    .modal{width:100%;max-width:480px;background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));padding:18px;border-radius:12px}
    .modal h3{margin-bottom:10px}

    .form-row{display:flex;gap:10px}
    .form-row .col{flex:1}

    footer{margin-top:28px;padding:20px;text-align:center;color:var(--muted);font-size:13px}

    @media(max-width:920px){
      .hero{grid-template-columns:1fr}
      #cartPanel{right:12px;left:12px;width:auto}
      header{flex-direction:column;gap:12px;align-items:flex-start}
      nav{flex-wrap:wrap}
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo-box">NW</div>
        <div class="brand-title">
          <h1>NexoWeb</h1>
          <p>by Jesús — Soluciones web a medida</p>
        </div>
      </div>

      <nav>
        <a href="#venta">Venta</a>
        <a href="#membresias">Membresías</a>
        <a href="#donaciones">Donaciones</a>
        <a href="#contacto">Contacto</a>
        <button id="btnLogin" class="btn-ghost">Iniciar sesión</button>
        <button id="btnCartToggle" class="icon-btn">🛒<span id="cartCountBadge" style="margin-left:6px;font-weight:700;color:var(--accent)"></span></button>
      </nav>
    </header>

    <!-- HERO -->
    <div class="hero">
      <div class="panel">
        <h2>Crea (o renueva) tu presencia online</h2>
        <p>Con NexoWeb by Jesús obtienes diseño, funcionalidad y soporte. Elige un plan, agrégalo al carrito y te contactamos para arrancar.</p>
        <div class="actions" style="margin-top:12px">
          <a href="#venta" class="btn">Ver ofertas</a>
          <a href="#contacto" class="btn-outline">Contáctanos</a>
        </div>
      </div>

      <div class="panel" style="display:flex;flex-direction:column;gap:8px;justify-content:center">
        <p style="color:var(--muted)">Resumen rápido</p>
        <ul style="color:var(--muted);font-size:14px;line-height:1.6">
          <li>Entrega en 7-30 días según complejidad</li>
          <li>Soporte y mantenimiento opcional</li>
          <li>Integración con pasarelas de pago y hosting</li>
        </ul>
      </div>
    </div>

    <!-- VENTA -->
    <section id="venta">
      <div class="section-title"><strong>Venta — Páginas web</strong></div>
      <div class="grid grid-3" id="productsContainer"></div>
    </section>

    <!-- MEMBRESÍAS -->
    <section id="membresias">
      <div class="section-title"><strong>Membresías</strong></div>
      <div class="grid grid-3" id="membersContainer"></div>
    </section>

    <!-- DONACIONES -->
    <section id="donaciones">
      <div class="section-title"><strong>Donaciones</strong></div>
      <div class="card" style="display:flex;flex-direction:column;gap:10px">
        <p style="color:var(--muted)">Si te gusta el trabajo y quieres apoyar el proyecto, puedes donar cualquier monto.</p>
        <div style="display:flex;gap:8px;flex-wrap:wrap" id="donationButtons"></div>
        <div style="display:flex;gap:8px;align-items:center;margin-top:6px">
          <input id="donCustom" type="number" placeholder="Otro monto (S/)" min="1" style="max-width:140px">
          <button class="btn" id="donCustomBtn">Donar</button>
        </div>
      </div>
    </section>

    <!-- CONTACTO -->
    <section id="contacto">
      <div class="section-title"><strong>Contacto</strong></div>
      <form id="contactForm" class="card" onsubmit="return false;">
        <input name="name" placeholder="Nombre" required>
        <input name="email" type="email" placeholder="Email" required>
        <textarea name="note" placeholder="¿En qué podemos ayudarte?"></textarea>
        <div style="display:flex;gap:8px;justify-content:flex-start">
          <button class="btn" id="contactSend">Enviar mensaje</button>
          <button type="button" class="btn-outline" onclick="location.href='mailto:jesus@nexoweb.example'">Enviar email</button>
        </div>
      </form>
    </section>

    <footer>
      <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px">
        <div>
          <strong>NexoWeb by Jesús</strong><br>Diseño y desarrollo web • Perú
        </div>
        <div style="text-align:right">
          © <span id="year"></span> NexoWeb. Todos los derechos reservados.<br>
          <small style="color:var(--muted)">Contacto: jesus@nexoweb.example</small>
        </div>
      </div>
    </footer>
  </div>

  <!-- CART PANEL -->
  <div id="cartPanel" role="dialog" aria-labelledby="cartTitle">
    <h3 id="cartTitle">🛒 Carrito</h3>
    <div id="cartItemsList" style="display:flex;flex-direction:column;gap:8px;max-height:300px;overflow:auto"></div>

    <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px">
      <div>
        <small style="color:var(--muted)">Total</small>
        <div style="font-weight:800;font-size:18px">S/ <span id="cartTotal">0</span></div>
      </div>
      <div class="cart-actions">
        <button class="btn-outline" id="cartClose">Cerrar</button>
        <button class="btn" id="cartCheckout">Pagar</button>
      </div>
    </div>
  </div>

  <!-- LOGIN MODAL -->
  <div id="loginBackdrop" class="modal-backdrop">
    <div class="modal">
      <h3>Iniciar sesión</h3>
      <form id="loginForm" onsubmit="return false;">
        <input name="email" type="email" placeholder="Email" required>
        <input name="password" type="password" placeholder="Contraseña" required>
        <div style="display:flex;gap:8px;margin-top:10px;justify-content:flex-end">
          <button class="btn-outline" type="button" onclick="closeLogin()">Cancelar</button>
          <button class="btn" id="loginSubmit">Entrar</button>
        </div>
      </form>
    </div>
  </div>

  <!-- PAYMENT MODAL -->
  <div id="paymentBackdrop" class="modal-backdrop">
    <div class="modal">
      <h3>Formulario de pago</h3>
      <p style="color:var(--muted);margin-bottom:10px">Introduce los datos de tu tarjeta. Este pago es <strong>simulado</strong>.</p>

      <form id="paymentForm" onsubmit="return false;">
        <label style="font-size:13px;color:var(--muted)">Nombre en la tarjeta</label>
        <input id="cardName" type="text" placeholder="Nombre tal como aparece en la tarjeta" required>

        <label style="font-size:13px;color:var(--muted);margin-top:8px">Número de tarjeta</label>
        <input id="cardNumber" type="text" placeholder="XXXX XXXX XXXX XXXX" maxlength="19" required>

        <div class="form-row" style="margin-top:8px">
          <div class="col">
            <label style="font-size:13px;color:var(--muted)">Fecha (MM/AA)</label>
            <input id="cardExpiry" type="text" placeholder="MM/AA" maxlength="5" required>
          </div>
          <div class="col" style="max-width:120px">
            <label style="font-size:13px;color:var(--muted)">CVV</label>
            <input id="cardCvv" type="password" placeholder="123" maxlength="4" required>
          </div>
        </div>

        <div style="display:flex;gap:8px;justify-content:flex-end;margin-top:12px">
          <button type="button" class="btn-outline" onclick="closePayment()">Cancelar</button>
          <button type="button" class="btn" id="confirmPaymentBtn">Confirmar pago</button>
        </div>
      </form>
    </div>
  </div>

  <!-- TOAST -->
  <div id="toast"></div>

  <script>
    // ---------- Data ----------
    const PRODUCTS = [
      { id: 1, title: "Landing Básica", price: 350, desc: "Página de aterrizaje profesional, 1-2 secciones." },
      { id: 2, title: "Página Corporativa", price: 700, desc: "Sitio institucional con contacto y equipo." },
      { id: 3, title: "Tienda E-commerce", price: 1200, desc: "Catálogo, carrito y pasarela de pago." },
    ];

    const MEMBERS = [
      { id: 'm1', name: 'Starter', price: 50, perks: 'Soporte básico · 1 revisión' },
      { id: 'm2', name: 'Pro', price: 90, perks: 'Soporte prioritario · 3 revisiones' },
      { id: 'm3', name: 'Agencia', price: 150, perks: 'Soporte 24/7 · Backup diario' },
    ];

    const DONATIONS = [5,10,25,50];

    // ---------- State ----------
    let cart = []; // {id,title,price,qty}
    let user = null;

    // ---------- Elements ----------
    const productsContainer = document.getElementById('productsContainer');
    const membersContainer = document.getElementById('membersContainer');
    const donationButtons = document.getElementById('donationButtons');
    const cartPanel = document.getElementById('cartPanel');
    const cartItemsList = document.getElementById('cartItemsList');
    const cartTotalEl = document.getElementById('cartTotal');
    const cartCountBadge = document.getElementById('cartCountBadge');
    const toast = document.getElementById('toast');

    const loginBackdrop = document.getElementById('loginBackdrop');
    const paymentBackdrop = document.getElementById('paymentBackdrop');

    document.getElementById('year').textContent = new Date().getFullYear();

    // ---------- Helpers ----------
    function showToast(msg, time=2500){
      toast.textContent = msg;
      toast.style.display = 'block';
      setTimeout(()=> toast.style.display = 'none', time);
    }

    function formatSoles(n){ return n.toLocaleString('es-PE'); }

    // ---------- Render UI ----------
    function renderProducts(){
      productsContainer.innerHTML = '';
      for(const p of PRODUCTS){
        const card = document.createElement('div');
        card.className = 'card';
        card.innerHTML = `
          <div>
            <h4>${p.title}</h4>
            <p>${p.desc}</p>
          </div>
          <div class="row">
            <div>
              <div class="price">S/ ${formatSoles(p.price)}</div>
              <small style="color:var(--muted)">Precio base</small>
            </div>
            <div style="display:flex;flex-direction:column;gap:8px">
              <button class="btn" onclick="handleAddToCart(${p.id})">Agregar</button>
              <button class="btn-outline" onclick="showQuickView(${p.id})">Ver</button>
            </div>
          </div>
        `;
        productsContainer.appendChild(card);
      }
    }

    function renderMembers(){
      membersContainer.innerHTML = '';
      for(const m of MEMBERS){
        const card = document.createElement('div');
        card.className = 'card';
        card.innerHTML = `
          <div>
            <h4>${m.name}</h4>
            <p style="color:var(--muted)">${m.perks}</p>
          </div>
          <div class="row">
            <div><strong>S/ ${formatSoles(m.price)}</strong><div style="font-size:12px;color:var(--muted)">/mes</div></div>
            <div><button class="btn" onclick="buyMembership('${m.name}', ${m.price})">Comprar</button></div>
          </div>
        `;
        membersContainer.appendChild(card);
      }
    }

    function renderDonations(){
      donationButtons.innerHTML = '';
      for(const d of DONATIONS){
        const btn = document.createElement('button');
        btn.className = 'btn-outline';
        btn.textContent = `S/ ${d}`;
        btn.onclick = ()=> donate(d);
        donationButtons.appendChild(btn);
      }
    }

    // ---------- Cart logic ----------
    function handleAddToCart(productId){
      const p = PRODUCTS.find(x=>x.id===productId);
      if(!p) return;
      const existing = cart.find(c=>c.id===productId);
      if(existing) existing.qty++;
      else cart.push({ id:p.id, title:p.title, price:p.price, qty:1 });
      renderCart();
      openCart();
      showToast(`${p.title} agregado al carrito`);
    }

    function renderCart(){
      cartItemsList.innerHTML = '';
      let total = 0;
      let count = 0;
      if(cart.length===0){
        cartItemsList.innerHTML = `<div style="color:var(--muted)">Tu carrito está vacío.</div>`;
      } else {
        for(const item of cart){
          total += item.price * item.qty;
          count += item.qty;
          const div = document.createElement('div');
          div.className = 'cart-item';
          div.innerHTML = `
            <div>
              <div style="font-weight:700">${item.title}</div>
              <small>S/ ${formatSoles(item.price)} · x${item.qty}</small>
            </div>
            <div style="display:flex;gap:6px;align-items:center">
              <button class="btn-outline" onclick="decreaseQty(${item.id})">-</button>
              <button class="btn-outline" onclick="increaseQty(${item.id})">+</button>
              <button style="background:var(--danger);color:white;border-radius:8px;padding:6px;border:0;cursor:pointer" onclick="removeFromCart(${item.id})">Eliminar</button>
            </div>
          `;
          cartItemsList.appendChild(div);
        }
      }
      cartTotalEl.textContent = formatSoles(total);
      cartCountBadge.textContent = count>0? `(${count})` : '';
    }

    function increaseQty(id){
      const it = cart.find(c=>c.id===id);
      if(it){ it.qty++; renderCart(); }
    }
    function decreaseQty(id){
      const it = cart.find(c=>c.id===id);
      if(it){ it.qty = Math.max(1, it.qty-1); renderCart(); }
    }
    function removeFromCart(id){
      cart = cart.filter(c=>c.id!==id);
      renderCart();
      showToast('Artículo eliminado');
    }

    function openCart(){ cartPanel.style.display = 'flex'; }
    function closeCart(){ cartPanel.style.display = 'none'; }

    // ---------- Checkout & Payment ----------
    document.getElementById('cartCheckout').addEventListener('click', ()=>{
      if(cart.length===0){ showToast('Tu carrito está vacío'); return; }
      openPayment();
    });

    function openPayment(){
      paymentBackdrop.style.display = 'flex';
      // prefill nothing; user fills
      document.getElementById('cardName').value = '';
      document.getElementById('cardNumber').value = '';
      document.getElementById('cardExpiry').value = '';
      document.getElementById('cardCvv').value = '';
    }
    function closePayment(){ paymentBackdrop.style.display = 'none'; }

    function validateCardNumber(str){
      const digits = str.replace(/\s+/g,'').replace(/[^0-9]/g,'');
      return digits.length === 16;
    }
    function formatCardNumberInput(value){
      return value.replace(/\D/g,'').slice(0,16).replace(/(.{4})/g,'$1 ').trim();
    }

    document.getElementById('cardNumber').addEventListener('input', (e)=>{
      e.target.value = formatCardNumberInput(e.target.value);
    });

    document.getElementById('cardExpiry').addEventListener('input',(e)=>{
      // format MM/YY
      let v = e.target.value.replace(/\D/g,'').slice(0,4);
      if(v.length>=3) v = v.slice(0,2) + '/' + v.slice(2);
      e.target.value = v;
    });

    document.getElementById('confirmPaymentBtn').addEventListener('click', ()=>{
      const name = document.getElementById('cardName').value.trim();
      const number = document.getElementById('cardNumber').value.trim();
      const expiry = document.getElementById('cardExpiry').value.trim();
      const cvv = document.getElementById('cardCvv').value.trim();

      // Basic validations
      if(name.length < 2){ showToast('Nombre en tarjeta inválido'); return; }
      if(!validateCardNumber(number)){ showToast('Número de tarjeta debe tener 16 dígitos'); return; }
      if(!/^\d{2}\/\d{2}$/.test(expiry)){ showToast('Fecha debe tener formato MM/AA'); return; }
      const [mm, yy] = expiry.split('/').map(s=>parseInt(s,10));
      if(!(mm>=1 && mm<=12)){ showToast('Mes inválido en la fecha'); return; }
      if(!/^\d{3,4}$/.test(cvv)){ showToast('CVV inválido'); return; }

      // Simulate payment processing
      showToast('Procesando pago...', 1200);
      setTimeout(()=>{
        // success
        closePayment();
        cart = [];
        renderCart();
        closeCart();
        showToast('Gracias por tu compra. Pronto recibirás un correo con los detalles.', 3500);
      }, 900);
    });

    // ---------- Memberships & Donations ----------
    function buyMembership(name, price){
      showToast(`Compraste la membresía ${name} — S/ ${formatSoles(price)}`);
    }

    function donate(amount){
      showToast(`Gracias por tu donación de S/ ${formatSoles(amount)} ❤️`);
    }
    document.getElementById('donCustomBtn').addEventListener('click', ()=>{
      const v = Number(document.getElementById('donCustom').value);
      if(!v || v<=0){ showToast('Introduce un monto válido'); return; }
      donate(v);
      document.getElementById('donCustom').value = '';
    });

    // ---------- Contact ----------
    document.getElementById('contactSend').addEventListener('click', ()=>{
      const form = document.getElementById('contactForm');
      const name = form.name.value.trim();
      if(!name){ showToast('Completa tu nombre'); return; }
      showToast(`Mensaje enviado. Gracias, ${name}.`);
      form.reset();
    });

    // ---------- Login ----------
    document.getElementById('btnLogin').addEventListener('click', ()=> openLogin());
    function openLogin(){ loginBackdrop.style.display = 'flex'; }
    function closeLogin(){ loginBackdrop.style.display = 'none'; }
    document.getElementById('loginSubmit').addEventListener('click', ()=>{
      const form = document.getElementById('loginForm');
      const email = form.email.value.trim();
      if(!email){ showToast('Introduce tu email'); return; }
      user = { email, name: 'Jesús' }; // simulated
      closeLogin();
      showToast(`¡Bienvenido, ${user.name}!`);
    });

    // ---------- Quick view (simple) ----------
    function showQuickView(id){
      const p = PRODUCTS.find(x=>x.id===id);
      if(!p) return;
      showToast(`${p.title} — Precio S/ ${formatSoles(p.price)}`);
    }

    // ---------- Cart open/close buttons ----------
    document.getElementById('btnCartToggle').addEventListener('click', ()=>{
      if(cartPanel.style.display === 'flex') closeCart(); else openCart();
    });
    document.getElementById('cartClose').addEventListener('click', ()=> closeCart());

    // ---------- init render ----------
    function init(){
      renderProducts();
      renderMembers();
      renderDonations();
      renderCart();
      document.getElementById('donationButtons').remove(); // remove duplicate container if any
      // set up quick donation nodes
      renderDonations();
    }
    init();

    // ---------- small helpers for global access (used inline in some handlers) ----------
    window.handleAddToCart = handleAddToCart;
    window.decreaseQty = decreaseQty;
    window.increaseQty = increaseQty;
    window.removeFromCart = removeFromCart;
    window.buyMembership = buyMembership;
    window.donate = donate;
    window.openCart = openCart;
    window.closeCart = closeCart;
    window.openPayment = openPayment;
    window.closePayment = closePayment;
    window.showQuickView = showQuickView;
  </script>
</body>
</html>
