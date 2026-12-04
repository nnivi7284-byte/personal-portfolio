
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nivi Home Store</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f8f6f2;
    color: #333;
}

header {
    background: #354b3c;
    color: white;
    text-align: center;
    padding: 25px;
}

nav {
    background: #26382d;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
}

.hero {
    background: #e5eadf;
    padding: 60px 15px;
    text-align: center;
}

.hero h2 {
    font-size: 32px;
    color: #354b3c;
}

.hero p {
    margin: 15px;
}

button {
    background: #354b3c;
    color: white;
    border: none;
    padding: 11px 18px;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #718c70;
}

.products {
    padding: 35px 15px;
    text-align: center;
}

.products h2 {
    color: #354b3c;
    margin-bottom: 20px;
}

#search {
    width: 90%;
    max-width: 400px;
    padding: 12px;
    margin-bottom: 25px;
    border: 1px solid #aaa;
    border-radius: 5px;
}

.product-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.card {
    background: white;
    width: 220px;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 8px #ccc;
}

.product-image {
    font-size: 65px;
    padding: 15px;
}

.card h3 {
    margin: 10px;
}

.price {
    color: #354b3c;
    font-weight: bold;
    margin: 12px;
}

.cart {
    background: white;
    padding: 25px;
    margin: 25px auto;
    max-width: 600px;
    border-radius: 10px;
}

.cart h2 {
    color: #354b3c;
    margin-bottom: 15px;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    padding: 10px;
    border-bottom: 1px solid #ddd;
}

.cart-item button {
    padding: 5px 10px;
}

#total {
    margin: 20px 0;
}

footer {
    background: #354b3c;
    color: white;
    text-align: center;
    padding: 20px;
}
</style>
</head>

<body>

<header>
    <h1>🏠 NIVI HOME STORE</h1>
    <p>Make Your Home Beautiful</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#products">Products</a>
    <a href="#cart">My Cart 🛒</a>
</nav>

<section class="hero" id="home">
    <h2>Welcome to Nivi Home Store!</h2>
    <p>Everything Your Home Needs in One Place.</p>
    <a href="#products">
        <button>Shop Now</button>
    </a>
</section>

<section class="products" id="products">

    <h2>Our Home Products</h2>

    <input type="text" id="search"
    placeholder="Search home products..."
    oninput="searchProducts()">

    <div class="product-container" id="productList">

        <div class="card" data-name="Sofa">
            <div class="product-image">🛋️</div>
            <h3>Sofa</h3>
            <p class="price">₹12,999</p>
            <button onclick="addToCart('Sofa',12999)">
                Add to Cart
            </button>
        </div>

        <div class="card" data-name="Lamp">
            <div class="product-image">💡</div>
            <h3>Table Lamp</h3>
            <p class="price">₹799</p>
            <button onclick="addToCart('Table Lamp',799)">
                Add to Cart
            </button>
        </div>

        <div class="card" data-name="Flower Pot">
            <div class="product-image">🪴</div>
            <h3>Flower Pot</h3>
            <p class="price">₹399</p>
            <button onclick="addToCart('Flower Pot',399)">
                Add to Cart
            </button>
        </div>

        <div class="card" data-name="Wall Clock">
            <div class="product-image">🕰️</div>
            <h3>Wall Clock</h3>
            <p class="price">₹599</p>
            <button onclick="addToCart('Wall Clock',599)">
                Add to Cart
            </button>
        </div>

        <div class="card" data-name="Dinner Set">
            <div class="product-image">🍽️</div>
            <h3>Dinner Set</h3>
            <p class="price">₹1,499</p>
            <button onclick="addToCart('Dinner Set',1499)">
                Add to Cart
            </button>
        </div>

        <div class="card" data-name="Bed">
            <div class="product-image">🛏️</div>
            <h3>Bed</h3>
            <p class="price">₹9,999</p>
            <button onclick="addToCart('Bed',9999)">
                Add to Cart
            </button>
        </div>

        <div class="card" data-name="Cushion">
            <div class="product-image">🛋️</div>
            <h3>Cushion</h3>
            <p class="price">₹299</p>
            <button onclick="addToCart('Cushion',299)">
                Add to Cart
            </button>
        </div>

        <div class="card" data-name="Mirror">
            <div class="product-image">🪞</div>
            <h3>Wall Mirror</h3>
            <p class="price">₹899</p>
            <button onclick="addToCart('Wall Mirror',899)">
                Add to Cart
            </button>
        </div>

    </div>
</section>

<section class="cart" id="cart">
    <h2>🛒 My Shopping Cart</h2>

    <div id="cartItems">
        Your cart is empty.
    </div>

    <h3 id="total">Total: ₹0</h3>

    <button onclick="clearCart()">Clear Cart</button>
</section>

<footer>
    <h3>Nivi Home Store</h3>
    <p>Thank you for shopping with us!</p>
    <p>© 2026 All Rights Reserved</p>
</footer>

<script>

let cart = [];

function addToCart(name, price) {
    cart.push({name: name, price: price});
    displayCart();
}

function displayCart() {

    let cartItems = document.getElementById("cartItems");
    let total = 0;

    cartItems.innerHTML = "";

    if (cart.length === 0) {
        cartItems.innerHTML = "Your cart is empty.";
    }

    cart.forEach(function(item, index) {

        total += item.price;

        cartItems.innerHTML += `
            <div class="cart-item">
                <span>${item.name} - ₹${item.price}</span>
                <button onclick="removeItem(${index})">
                    Remove
                </button>
            </div>
        `;
    });

    document.getElementById("total").innerText =
        "Total: ₹" + total;
}

function removeItem(index) {
    cart.splice(index, 1);
    displayCart();
}

function clearCart() {
    cart = [];
    displayCart();
}

function searchProducts() {

    let search = document.getElementById("search")
        .value.toLowerCase();

    let products = document.querySelectorAll(".card");

    products.forEach(function(product) {

        let name = product.getAttribute("data-name")
            .toLowerCase();

        product.style.display =
            name.includes(search) ? "block" : "none";
    });
}

</script>

</body>
</html>
