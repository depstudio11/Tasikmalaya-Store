# Tasikmalaya-Store
# Tasikmalaya Store  
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Tasikmalaya Store</title>
  <link rel="stylesheet" href="style.css"/>
</head>
<body>
  <header class="topbar">
    <div class="brand">Tasikmalaya <span class="bolt">⚡</span>tore</div>
    <nav class="nav">
      <button id="btn-login">Login</button>
      <button id="btn-cart">Keranjang (<span id="cart-count">0</span>)</button>
    </nav>
  </header>

  <main class="container">
    <section class="hero">
      <h1>Selamat datang di Tasikmalaya Store</h1>
      <p>Beli produk lokal dari penjual terpercaya.</p>
    </section>

    <section class="search">
      <input id="searchInput" placeholder="Cari produk..." />
      <button id="searchBtn">Cari</button>
    </section>

    <section id="products" class="grid">
      <!-- products injected by JS -->
    </section>
  </main>

  <template id="product-template">
    <article class="card">
      <img class="prod-img" src="" alt="produk"/>
      <h3 class="prod-title"></h3>
      <p class="prod-price"></p>
      <button class="btn-add">Tambah ke Keranjang</button>
    </article>
  </template>

  <script src="app.js"></script>
</body>
</html>// Simple demo product list (in-memory). Replace with API calls later.
const products = [
  {id:1, title:"Batik Tasik - Kain", price:85000, img:"https://via.placeholder.com/400x300?text=Batik+Tasik"},
  {id:2, title:"Kerajinan Anyaman", price:45000, img:"https://via.placeholder.com/400x300?text=Anyaman"},
  {id:3, title:"Madu Hutan", price:120000, img:"https://via.placeholder.com/400x300?text=Madu"}
];

const productsEl = document.getElementById('products');
const tpl = document.getElementById('product-template');

function renderProducts(list){
  productsEl.innerHTML = '';
  list.forEach(p=>{
    const el = tpl.content.cloneNode(true);
    el.querySelector('.prod-img').src = p.img;
    el.querySelector('.prod-title').textContent = p.title;
    el.querySelector('.prod-price').textContent = 'Rp ' + p.price.toLocaleString('id');
    el.querySelector('.btn-add').addEventListener('click', ()=>{
      addToCart(p);
    });
    productsEl.appendChild(el);
  });
}

let cart = [];
function addToCart(p){
  cart.push(p);
  document.getElementById('cart-count').textContent = cart.length;
  alert(p.title + " ditambahkan ke keranjang");
}

document.getElementById('searchBtn').addEventListener('click', ()=>{
  const q = document.getElementById('searchInput').value.toLowerCase();
  renderProducts(products.filter(p=>p.title.toLowerCase().includes(q)));
});

// initial render
renderProducts(products);{
  "app_name":"Tasikmalaya Store",
  "version":"0.1.0",
  "author":"Atep",
  "mvp":"marketplace lokal anggota"
}
