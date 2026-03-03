<!DOCTYPE html>
<html lang="el">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Goalkeeper Elite Store</title>
<style>
/* ------------------- GLOBAL ------------------- */
body {
  margin:0;
  font-family: Arial, sans-serif;
  background: #fff;
  color: #111;
  transition: background 0.3s, color 0.3s;
}
.dark-mode {
  background: #111;
  color: #fff;
}

/* ------------------- HEADER ------------------- */
header {
  background: #000;
  color: #fff;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 40px;
}
.logo {
  font-weight: bold;
  font-size: 24px;
  letter-spacing: 1px;
}
nav a {
  color: #fff;
  margin-left: 20px;
  text-decoration: none;
  font-weight: bold;
}
nav a:hover { text-decoration: underline; }
.toggle-dark {
  cursor: pointer;
  background: #fff;
  color: #000;
  padding: 5px 10px;
  border-radius: 5px;
  margin-left: 20px;
  font-size: 14px;
}

/* ------------------- HERO / SLIDER ------------------- */
.slider {
  position: relative;
  width: 100%;
  height: 380px;
  overflow: hidden;
}
.slide {
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  position: absolute;
  opacity: 0;
  transition: opacity 1s ease-in-out;
}
.slide.active { opacity: 1; }
.slide-text {
  position: absolute;
  bottom: 30px;
  left: 50px;
  color: white;
  font-size: 48px;
  text-shadow: 2px 2px 6px black;
}

/* ------------------- CONTAINER ------------------- */
.container { max-width: 1200px; margin:auto; padding:40px 20px; }
h2 { border-left:5px solid black; padding-left:10px; }

/* ------------------- PRODUCTS ------------------- */
.products { display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:25px; }
.product { border:1px solid #ddd; padding:15px; border-radius:8px; text-align:center; position:relative; }
.product img { width:100%; border-radius:8px; height:250px; object-fit:cover; }
.product .sale { position:absolute; top:10px; left:10px; background:red; color:white; padding:5px; font-size:12px; border-radius:5px; }
.size-label { margin-top:10px; font-weight:bold; color:#555; }
button { margin-top:12px; padding:10px 15px; width:100%; border:none; background:black; color:white; border-radius:5px; cursor:pointer; }
button:hover { background:#333; }

/* ------------------- CART ------------------- */
.cart { position:fixed; right:20px; bottom:20px; width:300px; background:white; border:1px solid #ddd; padding:15px; border-radius:8px; box-shadow:0 2px 10px rgba(0,0,0,0.2); }
.cart-item { display:flex; justify-content:space-between; margin-bottom:8px; }

/* ------------------- SEARCH ------------------- */
#search-bar { margin-bottom:20px; padding:10px; width:100%; max-width:400px; border:1px solid #ccc; border-radius:5px; }

/* ------------------- CONTACT ------------------- */
#contact p { font-size:18px; }

/* ------------------- FOOTER ------------------- */
footer { background:#000; color:white; padding:20px; text-align:center; margin-top:40px; }
</style>
</head>
<body>

<header>
  <div class="logo">Goalkeeper Elite Store</div>
  <nav>
    <a href="#">Αρχική</a>
    <a href="#gloves">Γάντια</a>
    <a href="#clothing">Ρουχισμός</a>
    <a href="#contact">Επικοινωνία</a>
    <span class="toggle-dark" onclick="toggleDark()">Dark Mode</span>
  </nav>
</header>

<!-- SLIDER -->
<div class="slider">
  <div class="slide active" style="background-image:url('https://images.pexels.com/photos/6002783/pexels-photo-6002783.jpeg')">
    <div class="slide-text">Εξοπλισμός Τερματοφύλακα</div>
  </div>
  <div class="slide" style="background-image:url('https://images.pexels.com/photos/3076763/pexels-photo-3076763.jpeg')">
    <div class="slide-text">Γάντια & Ρουχισμός</div>
  </div>
  <div class="slide" style="background-image:url('https://images.pexels.com/photos/3076764/pexels-photo-3076764.jpeg')">
    <div class="slide-text">Προστασία & Στυλ</div>
  </div>
</div>

<div class="container" id="gloves">
  <h2>Γάντια Τερματοφύλακα</h2>
  <input type="text" id="search-bar" placeholder="Αναζήτηση προϊόντων..." onkeyup="filterProducts('gloves')">

  <div class="products" id="gloves-products">

    <div class="product" data-name="Pro Grip Elite">
      <div class="sale">Προσφορά!</div>
      <img src="https://images.pexels.com/photos/6002785/pexels-photo-6002785.jpeg" alt="">
      <h3>Pro Grip Elite</h3>
      <p>Τιμή: 59.90€</p>
      <p class="size-label">Νούμερα: 7, 8, 9, 10, 11</p>
      <button onclick="addToCart('Pro Grip Elite', 59.90)">Προσθήκη στο καλάθι</button>
    </div>

    <div class="product" data-name="Extreme Control X">
      <img src="https://images.pexels.com/photos/6002792/pexels-photo-6002792.jpeg" alt="">
      <h3>Extreme Control X</h3>
      <p>Τιμή: 69.90€</p>
      <p class="size-label">Νούμερα: 7, 8, 9, 10</p>
      <button onclick="addToCart('Extreme Control X', 69.90)">Προσθήκη στο καλάθι</button>
    </div>

    <div class="product" data-name="Impact Pro Max">
      <div class="sale">Προσφορά!</div>
      <img src="https://images.pexels.com/photos/114296/pexels-photo-114296.jpeg" alt="">
      <h3>Impact Pro Max</h3>
      <p>Τιμή: 74.90€</p>
      <p class="size-label">Νούμερα: 8, 9, 10, 11</p>
      <button onclick="addToCart('Impact Pro Max', 74.90)">Προσθήκη στο καλάθι</button>
    </div>

  </div>
</div>

<div class="container" id="clothing">
  <h2>Ρουχισμός Τερματοφύλακα</h2>
  <input type="text" id="search-bar2" placeholder="Αναζήτηση προϊόντων..." onkeyup="filterProducts('clothing')">

  <div class="products" id="clothing-products">

    <div class="product" data-name="GK Protection Shirt">
      <img src="https://images.pexels.com/photos/3076764/pexels-photo-3076764.jpeg" alt="">
      <h3>GK Protection Shirt</h3>
      <p>Τιμή: 39.90€</p>
      <p class="size-label">Νούμερα: S, M, L, XL</p>
      <button onclick="addToCart('GK Protection Shirt', 39.90)">Προσθήκη στο καλάθι</button>
    </div>

    <div class="product" data-name="GK Armour Pants">
      <div class="sale">Προσφορά!</div>
      <img src="https://images.pexels.com/photos/3076763/pexels-photo-3076763.jpeg" alt="">
      <h3>GK Armour Pants</h3>
      <p>Τιμή: 44.90€</p>
      <p class="size-label">Νούμερα: S, M, L, XL</p>
      <button onclick="addToCart('GK Armour Pants', 44.90)">Προσθήκη στο καλάθι</button>
    </div>

  </div>
</div>

<div class="container" id="contact">
  <h2>Επικοινωνία</h2>
  <p><strong>Τηλέφωνο:</strong> 210 555 1234</p>
  <p><strong>Πόλη – Περιοχή:</strong> Αθήνα, Νέο Ηράκλειο</p>
  <p><strong>Email:</strong> goalkeeper-shop@example.com</p>
</div>

<div class="cart">
  <h3>🛒 Καλάθι</h3>
  <div id="cart-items"></div>
  <p><strong>Σύνολο: <span id="total">0</span> €</strong></p>
</div>

<footer>
  © 2025 Goalkeeper Elite Store – All Rights Reserved
</footer>

<script>
/* ------------------- DARK MODE ------------------- */
function toggleDark() {
  document.body.classList.toggle('dark-mode');
}

/* ------------------- SLIDER ------------------- */
let slides = document.querySelectorAll('.slide');
let current = 0;
setInterval(() => {
  slides[current].classList.remove('active');
  current = (current+1)%slides.length;
  slides[current].classList.add('active');
}, 4000);

/* ------------------- CART ------------------- */
let total = 0;
function addToCart(name, price) {
  const cart = document.getElementById("cart-items");
  const item = document.createElement("div");
  item.classList.add("cart-item");
  item.innerHTML = `<span>${name}</span><span>${price.toFixed(2)}€</span>`;
  cart.appendChild(item);
  total += price;
  document.getElementById("total").innerText = total.toFixed(2);
}

/* ------------------- SEARCH FILTER ------------------- */
function filterProducts(section) {
  let input = document.getElementById(section==='gloves'?'search-bar':'search-bar2').value.toLowerCase();
  let products = document.getElementById(section==='gloves'?'gloves-products':'clothing-products').getElementsByClassName('product');
  for (let p of products) {
    p.style.display = p.dataset.name.toLowerCase().includes(input)?'block':'none';
  }
}
</script>
</body>
</html>
