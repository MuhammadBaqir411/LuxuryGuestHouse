<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.5, user-scalable=yes">
  <meta name="description" content="Luxury Guest House Booking — Elegant rooms, seamless booking experience.">
  <title>Luxury Guest House · Book Your Stay</title>
  <!-- Font Awesome 6 for icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    /* ----- CSS Variables (Light & Dark Mode) ----- */
    :root {
      --bg: #fefcf8;
      --surface: #ffffff;
      --text: #2e2e2e;
      --text-light: #5e5e5e;
      --border: #e7dfd4;
      --primary: #b58b6e;
      --primary-dark: #9b6f54;
      --accent: #d4a373;
      --shadow: 0 12px 30px rgba(0, 0, 0, 0.05);
      --card-bg: #ffffff;
      --header-bg: rgba(255, 252, 248, 0.85);
      --footer-bg: #f5efe8;
      --modal-overlay: rgba(0,0,0,0.5);
      --button-text: #ffffff;
      --transition: all 0.3s ease;
    }
    body.dark {
      --bg: #1e1a17;
      --surface: #2a2520;
      --text: #f0e7de;
      --text-light: #c9bcae;
      --border: #4a4038;
      --primary: #c79a76;
      --primary-dark: #b3825a;
      --accent: #dba878;
      --shadow: 0 12px 30px rgba(0,0,0,0.3);
      --card-bg: #2f2923;
      --header-bg: rgba(30, 26, 23, 0.9);
      --footer-bg: #231f1b;
      --modal-overlay: rgba(0,0,0,0.7);
    }
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      font-family: 'Segoe UI', 'Inter', system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      transition: background 0.3s, color 0.3s;
      scroll-behavior: smooth;
      overflow-x: hidden;
    }
    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 24px;
    }
    section {
      padding: 60px 0;
    }
    h1, h2, h3 {
      font-weight: 500;
      letter-spacing: -0.3px;
    }
    button, .btn {
      background: var(--primary);
      color: var(--button-text);
      border: none;
      padding: 12px 28px;
      border-radius: 40px;
      font-weight: 600;
      font-size: 0.95rem;
      cursor: pointer;
      transition: var(--transition);
      display: inline-flex;
      align-items: center;
      gap: 8px;
      letter-spacing: 0.3px;
    }
    button:hover, .btn:hover {
      background: var(--primary-dark);
      transform: translateY(-2px);
      box-shadow: 0 8px 18px rgba(0,0,0,0.1);
    }
    .btn-outline {
      background: transparent;
      border: 1px solid var(--primary);
      color: var(--primary);
    }
    body.dark .btn-outline {
      color: var(--primary);
    }
    img {
      max-width: 100%;
      display: block;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      backdrop-filter: blur(12px);
      background: var(--header-bg);
      border-bottom: 1px solid var(--border);
      transition: var(--transition);
    }
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 24px;
      max-width: 1300px;
      margin: 0 auto;
    }
    .logo {
      font-size: 1.8rem;
      font-weight: 600;
      color: var(--primary);
      letter-spacing: -0.5px;
    }
    .nav-links {
      display: flex;
      gap: 32px;
      align-items: center;
    }
    .nav-links a {
      text-decoration: none;
      color: var(--text);
      font-weight: 500;
      transition: color 0.2s;
      cursor: pointer;
    }
    .nav-links a:hover {
      color: var(--primary);
    }
    .theme-toggle, .menu-toggle {
      background: none;
      border: none;
      font-size: 1.4rem;
      color: var(--text);
      cursor: pointer;
      padding: 8px;
    }
    .menu-toggle {
      display: none;
    }
    @media (max-width: 850px) {
      .menu-toggle {
        display: block;
      }
      .nav-links {
        position: absolute;
        top: 70px;
        left: 0;
        width: 100%;
        flex-direction: column;
        background: var(--surface);
        padding: 24px;
        gap: 20px;
        display: none;
        box-shadow: var(--shadow);
      }
      .nav-links.active {
        display: flex;
      }
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 28px;
      margin-top: 30px;
    }
    .card {
      background: var(--card-bg);
      border-radius: 20px;
      overflow: hidden;
      box-shadow: var(--shadow);
      transition: var(--transition);
      border: 1px solid var(--border);
    }
    .card:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 35px rgba(0,0,0,0.08);
    }
    .card img {
      height: 220px;
      object-fit: cover;
      width: 100%;
    }
    .card-content {
      padding: 20px;
    }
    .price {
      font-weight: 700;
      color: var(--primary);
      font-size: 1.3rem;
    }
    input, select, textarea {
      width: 100%;
      padding: 12px 16px;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: var(--surface);
      color: var(--text);
      font-size: 0.95rem;
      margin: 8px 0;
    }
    .modal {
      display: none;
      position: fixed;
      top:0; left:0; width:100%; height:100%;
      background: var(--modal-overlay);
      align-items: center;
      justify-content: center;
      z-index: 200;
    }
    .modal.active {
      display: flex;
    }
    .modal-box {
      background: var(--surface);
      padding: 30px;
      border-radius: 24px;
      max-width: 500px;
      width: 90%;
      box-shadow: 0 30px 50px rgba(0,0,0,0.3);
    }
    .toast {
      position: fixed;
      bottom: 30px;
      right: 30px;
      background: var(--primary-dark);
      color: white;
      padding: 12px 24px;
      border-radius: 40px;
      font-weight: 500;
      z-index: 300;
      opacity: 0;
      transition: opacity 0.4s;
    }
    .toast.show { opacity: 1; }
    .hidden { display: none !important; }
    .flex { display: flex; gap: 12px; flex-wrap: wrap; align-items: center; }
  </style>
</head>
<body>
  <header>
    <div class="navbar">
      <div class="logo"><i class="fas fa-feather-alt"></i> Maison Lumière</div>
      <div class="nav-links" id="navLinks">
        <a onclick="navigate('home')">Home</a>
        <a onclick="navigate('rooms')">Rooms</a>
        <a onclick="navigate('booking')">My Bookings</a>
        <a onclick="navigate('admin')">Admin</a>
        <button class="theme-toggle" id="themeToggle"><i class="fas fa-moon"></i></button>
      </div>
      <button class="menu-toggle" id="menuToggle"><i class="fas fa-bars"></i></button>
    </div>
  </header>

  <main id="app-content"></main>

  <footer style="background: var(--footer-bg); padding: 40px 24px; margin-top: 40px;">
    <div class="container grid" style="grid-template-columns: repeat(auto-fit, minmax(200px,1fr));">
      <div><h4>Maison Lumière</h4><p>Elegant stays since 2010.</p></div>
      <div><h4>Contact</h4><p><i class="fas fa-map-marker-alt"></i> 12 Rue de Lac, Paris</p><p>info@guesthouse.com</p></div>
      <div><h4>Follow</h4><div class="flex"><i class="fab fa-instagram"></i><i class="fab fa-facebook"></i></div></div>
    </div>
  </footer>

  <div id="modalContainer" class="modal"></div>
  <div id="toast" class="toast"></div>

  <script>
    (function() {
      // ---------- DATA STORAGE ----------
      const defaultRooms = [
        { id: 1, name: "Jasmine Suite", type: "suite", price: 220, capacity: 2, amenities: "wifi, balcony, minibar", image: "https://images.unsplash.com/photo-1590490360182-c33d57733427?w=500&q=80", desc: "Luxurious suite with garden view." },
        { id: 2, name: "Cedar Room", type: "double", price: 150, capacity: 2, amenities: "wifi, workspace", image: "https://images.unsplash.com/photo-1566665797739-1674de7a421a?w=500&q=80", desc: "Cozy double room." },
        { id: 3, name: "Family Loft", type: "family", price: 290, capacity: 4, amenities: "kitchen, wifi, terrace", image: "https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?w=500&q=80", desc: "Spacious loft for families." },
        { id: 4, name: "Monaco Single", type: "single", price: 95, capacity: 1, amenities: "wifi, desk", image: "https://images.unsplash.com/photo-1540518614846-7eded433c457?w=500&q=80", desc: "Perfect for solo traveler." }
      ];

      function getRooms() { return JSON.parse(localStorage.getItem('rooms')) || defaultRooms; }
      function saveRooms(rooms) { localStorage.setItem('rooms', JSON.stringify(rooms)); }
      function getBookings() { return JSON.parse(localStorage.getItem('bookings')) || []; }
      function saveBookings(bookings) { localStorage.setItem('bookings', JSON.stringify(bookings)); }
      function getUsers() { return JSON.parse(localStorage.getItem('users')) || [{email:'admin@guest.com', password:'admin123', role:'admin'}]; }

      if(!localStorage.getItem('rooms')) saveRooms(defaultRooms);
      if(!localStorage.getItem('users')) localStorage.setItem('users', JSON.stringify([{email:'admin@guest.com', password:'admin123', role:'admin'}]));

      // ---------- GLOBAL STATE ----------
      let currentPage = 'home';
      let currentUser = null;
      let darkMode = false;

      const appContent = document.getElementById('app-content');
      const modalContainer = document.getElementById('modalContainer');
      const toastEl = document.getElementById('toast');
      const themeToggle = document.getElementById('themeToggle');
      const menuToggle = document.getElementById('menuToggle');
      const navLinks = document.getElementById('navLinks');

      function showToast(msg) {
        toastEl.textContent = msg;
        toastEl.classList.add('show');
        setTimeout(() => toastEl.classList.remove('show'), 2500);
      }

      window.closeModal = () => modalContainer.classList.remove('active');
      modalContainer.addEventListener('click', (e) => { if(e.target === modalContainer) closeModal(); });

      function openModal(htmlContent) {
        modalContainer.innerHTML = `<div class="modal-box">${htmlContent}</div>`;
        modalContainer.classList.add('active');
      }

      window.navigate = function(page) {
        currentPage = page;
        renderPage();
        if(navLinks.classList.contains('active')) navLinks.classList.remove('active');
        window.scrollTo(0,0);
      };

      function applyTheme() {
        document.body.classList.toggle('dark', darkMode);
        themeToggle.innerHTML = darkMode ? '<i class="fas fa-sun"></i>' : '<i class="fas fa-moon"></i>';
      }
      themeToggle.addEventListener('click', ()=>{
        darkMode = !darkMode;
        applyTheme();
        localStorage.setItem('darkMode', darkMode);
      });
      darkMode = localStorage.getItem('darkMode') === 'true';
      applyTheme();

      menuToggle.addEventListener('click', ()=> navLinks.classList.toggle('active'));

      function roomCard(room) {
        return `<div class="card"><img src="${room.image}" alt="${room.name}"><div class="card-content"><h3>${room.name}</h3><p class="price">€${room.price}/night</p><p>👥 ${room.capacity} guests</p><button onclick="openBookingModal(${room.id})">Book Now</button></div></div>`;
      }

      window.openBookingModal = function(roomId) {
        const room = getRooms().find(r=>r.id===roomId);
        if(!room) return;
        const modalHtml = `
          <h3>Book ${room.name}</h3>
          <input type="date" id="modalCheckin" required>
          <input type="date" id="modalCheckout" required>
          <input type="number" id="modalGuests" min="1" max="${room.capacity}" value="1" placeholder="Guests">
          <p>Price: €<span id="calcPrice">0</span></p>
          <button id="confirmBookingBtn">Confirm Booking</button>
          <button class="btn-outline" onclick="closeModal()">Cancel</button>
        `;
        openModal(modalHtml);
        const checkin = document.getElementById('modalCheckin');
        const checkout = document.getElementById('modalCheckout');
        const guests = document.getElementById('modalGuests');
        const calcSpan = document.getElementById('calcPrice');
        const calcTotal = ()=> {
          if(checkin.value && checkout.value) {
            const diff = (new Date(checkout.value)-new Date(checkin.value))/(1000*3600*24);
            if(diff>0) calcSpan.textContent = diff*room.price;
            else calcSpan.textContent = '0';
          }
        };
        checkin.addEventListener('change', calcTotal);
        checkout.addEventListener('change', calcTotal);
        document.getElementById('confirmBookingBtn').addEventListener('click', ()=>{
          if(!checkin.value||!checkout.value) return showToast('Select dates');
          const cin = new Date(checkin.value);
          const cout = new Date(checkout.value);
          if(cout<=cin) return showToast('Invalid dates');
          const bookings = getBookings();
          const conflict = bookings.some(b=> b.roomId===room.id && !(cout<=new Date(b.checkin) || cin>=new Date(b.checkout)));
          if(conflict) return showToast('Room already booked for these dates');
          bookings.push({
            id: Date.now(), roomId: room.id, roomName: room.name,
            checkin: checkin.value, checkout: checkout.value,
            guests: guests.value, total: (cout-cin)/(1000*3600*24)*room.price,
            status: 'confirmed', user: currentUser?.email || 'guest'
          });
          saveBookings(bookings);
          closeModal();
          showToast('Booking confirmed!');
          if(currentPage==='booking') renderMyBookings();
        });
      };

      function renderHome() {
        const rooms = getRooms();
        appContent.innerHTML = `
          <section style="background:linear-gradient(rgba(0,0,0,0.3),rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1542314831-068cd1dbfeeb?w=1200&q=80'); background-size:cover; color:white; padding:100px 24px; text-align:center;">
            <h1 style="font-size:3rem;">Find Your Serenity</h1>
            <p>Luxury guest house with timeless elegance.</p>
            <div class="flex" style="justify-content:center; margin-top:30px;">
              <input type="date" id="homeCheckin" style="width:auto; background:white; color:black;">
              <input type="date" id="homeCheckout" style="width:auto; background:white; color:black;">
              <button onclick="navigate('rooms')"><i class="fas fa-search"></i> Check Availability</button>
            </div>
          </section>
          <section class="container"><h2>Featured Rooms</h2><div class="grid" id="featuredRooms"></div></section>
          <section class="container"><h2>Guest Reviews</h2><p>"Absolutely stunning experience!" – Emily R.</p></section>
        `;
        document.getElementById('featuredRooms').innerHTML = rooms.slice(0,3).map(r=> roomCard(r)).join('');
      }

      function renderRoomsPage() {
        const rooms = getRooms();
        appContent.innerHTML = `
          <section class="container"><h2>Our Rooms</h2>
            <div class="flex" style="margin:20px 0;">
              <select id="typeFilter"><option value="">All Types</option><option>suite</option><option>double</option><option>family</option><option>single</option></select>
              <select id="guestFilter"><option value="">Guests</option><option>1</option><option>2</option><option>3</option><option>4</option></select>
              <input type="number" id="priceMax" placeholder="Max price" style="width:120px;">
              <button id="applyFilterBtn">Filter</button>
            </div>
            <div class="grid" id="roomsGrid"></div>
          </section>
        `;
        const renderFiltered = () => {
          const type = document.getElementById('typeFilter')?.value || '';
          const guest = document.getElementById('guestFilter')?.value || '';
          const maxPrice = parseFloat(document.getElementById('priceMax')?.value) || Infinity;
          let filtered = rooms.filter(r=> (type? r.type===type : true) && (guest? r.capacity>=parseInt(guest):true) && r.price<=maxPrice);
          document.getElementById('roomsGrid').innerHTML = filtered.map(r=> roomCard(r)).join('');
        };
        renderFiltered();
        document.getElementById('applyFilterBtn').addEventListener('click', renderFiltered);
      }

      function renderMyBookings() {
        const bookings = getBookings();
        appContent.innerHTML = `<section class="container"><h2>My Bookings</h2><div class="grid">${bookings.length? bookings.map(b=>`<div class="card"><div class="card-content"><h3>${b.roomName}</h3><p>${b.checkin} → ${b.checkout}</p><p>€${b.total}</p><small>${b.status}</small></div></div>`).join(''): '<p>No bookings yet.</p>'}</div></section>`;
      }

      function renderAdmin() {
        if(!currentUser || currentUser.role!=='admin') {
          appContent.innerHTML = `<section class="container"><h2>Admin Login</h2>
            <input id="adminEmail" placeholder="Email" value="admin@guest.com"><input id="adminPass" type="password" placeholder="Password" value="admin123">
            <button id="adminLoginBtn">Login</button></section>`;
          document.getElementById('adminLoginBtn').addEventListener('click', ()=>{
            const email = document.getElementById('adminEmail').value;
            const pass = document.getElementById('adminPass').value;
            const users = getUsers();
            const user = users.find(u=>u.email===email && u.password===pass);
            if(user && user.role==='admin') { currentUser=user; renderAdmin(); showToast('Admin logged in'); }
            else showToast('Invalid credentials');
          });
          return;
        }
        const rooms = getRooms();
        const bookings = getBookings();
        const revenue = bookings.reduce((s,b)=>s+b.total,0);
        appContent.innerHTML = `
          <section class="container"><h2>Admin Dashboard</h2>
          <div class="flex"><div class="card"><div class="card-content"><h3>Revenue</h3><p>€${revenue}</p></div></div>
          <div class="card"><div class="card-content"><h3>Bookings</h3><p>${bookings.length}</p></div></div></div>
          <h3>Manage Rooms</h3>
          <div id="adminRoomList" class="grid"></div>
          <button id="addRoomBtn">+ Add Room</button>
          <h3>Bookings</h3><div class="grid">${bookings.map(b=>`<div class="card"><p>${b.roomName} (${b.checkin})</p></div>`).join('')}</div>
          </section>`;
        document.getElementById('adminRoomList').innerHTML = rooms.map(r=>`<div class="card"><div class="card-content"><h4>${r.name}</h4><button onclick="deleteRoom(${r.id})">Delete</button></div></div>`).join('');
        document.getElementById('addRoomBtn').addEventListener('click',()=>{
          const newRoom = { id: Date.now(), name:'New Room', type:'double', price:120, capacity:2, amenities:'wifi', image:'https://images.unsplash.com/photo-1560185893-a55cbc57c8f1?w=400', desc:'New'};
          rooms.push(newRoom); saveRooms(rooms); renderAdmin(); showToast('Room added');
        });
      }
      window.deleteRoom = (id)=> {
        let rooms = getRooms().filter(r=>r.id!==id);
        saveRooms(rooms);
        renderAdmin();
        showToast('Room deleted');
      };

      function renderPage() {
        switch(currentPage) {
          case 'home': renderHome(); break;
          case 'rooms': renderRoomsPage(); break;
          case 'booking': renderMyBookings(); break;
          case 'admin': renderAdmin(); break;
          default: renderHome();
        }
      }

      renderPage();
    })();
  </script>
</body>
</html>
