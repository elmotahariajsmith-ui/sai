// script.js

// Shopping Cart Management
let cart = [];

function addToCart(product) {
    cart.push(product);
    console.log(`${product.name} added to cart.`);
}

function removeFromCart(productId) {
    cart = cart.filter(product => product.id !== productId);
    console.log(`Product with ID ${productId} removed from cart.`);
}

function viewCart() {
    console.log('Current Cart:', cart);
}

// Product Filtering
function filterProducts(products, criteria) {
    return products.filter(product => {
        return Object.keys(criteria).every(key => {
            return product[key] === criteria[key];
        });
    });
}

// Animations
function fadeIn(element) {
    element.style.opacity = 0;
    let last = +new Date();
    const tick = function() {
        element.style.opacity = +element.style.opacity + (new Date() - last) / 400;
        last = +new Date();
        if (+element.style.opacity < 1) {
            requestAnimationFrame(tick);
        }
    };
    tick();
}

// Form Validation
function validateForm(form) {
    let isValid = true;
    for (let input of form.elements) {
        if (input.required && !input.value) {
            isValid = false;
            console.log(`${input.name} is required.`);
        }
    }
    return isValid;
}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
    <title>Product Catalog</title>
</head>
<body>
    <header>
        <h1>Product Catalog</h1>
        <div class="filters">
            <select id="categoryFilter">
                <option value="all">All Categories</option>
                <option value="electronics">Electronics</option>
                <option value="clothing">Clothing</option>
                <option value="accessories">Accessories</option>
            </select>
            <select id="sortingOptions">
                <option value="default">Sort by</option>
                <option value="priceAsc">Price: Low to High</option>
                <option value="priceDesc">Price: High to Low</option>
            </select>
        </div>
    </header>
    <main>
        <div class="product-grid">
            <div class="product-card">
                <img src="product1.jpg" alt="Product 1">
                <h2>Product 1</h2>
                <p>Category: Electronics</p>
                <p>Price: $100</p>
                <button class="detail-button">View Details</button>
            </div>
            <div class="product-card">
                <img src="product2.jpg" alt="Product 2">
                <h2>Product 2</h2>
                <p>Category: Clothing</p>
                <p>Price: $50</p>
                <button class="detail-button">View Details</button>
            </div>
            <!-- Add more products as needed -->
        </div>
        <div class="product-detail">
            <h2>Product Details</h2>
            <div id="detailContent">
                <p>Select a product to see the details</p>
            </div>
        </div>
    </main>
    <script src="script.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shopping Cart</title>
    <script src="https://js.stripe.com/v3/"></script>
    <style>
        body { font-family: Arial, sans-serif; }
        .cart { width: 300px; margin: auto; border: 1px solid #ccc; padding: 10px; }
        .item { display: flex; justify-content: space-between; margin: 10px 0; }
        .total { font-weight: bold; }
    </style>
</head>
<body>
    <div class="cart">
        <h2>Shopping Cart</h2>
        <div id="cart-items"></div>
        <div class="total">Total: $<span id="total">0.00</span></div>
        <button id="pay-button">Pay with Stripe</button>
    </div>

    <script>
        const cartItems = [
            { name: 'Product 1', price: 10.00, quantity: 1 },
            { name: 'Product 2', price: 15.00, quantity: 1 },
        ];

        function updateCart() {
            const cartDiv = document.getElementById('cart-items');
            cartDiv.innerHTML = '';
            let total = 0;

            cartItems.forEach((item, index) => {
                const itemDiv = document.createElement('div');
                itemDiv.classList.add('item');
                itemDiv.innerHTML = `
                    ${item.name} - $${item.price.toFixed(2)} x 
                    <input type='number' value='${item.quantity}' min='1' onchange='updateQuantity(${index}, this.value)'>
                    = $${(item.price * item.quantity).toFixed(2)}
                `;
                cartDiv.appendChild(itemDiv);
                total += item.price * item.quantity;
            });

            document.getElementById('total').innerText = total.toFixed(2);
        }

        function updateQuantity(index, quantity) {
            cartItems[index].quantity = parseInt(quantity);
            updateCart();
        }

        document.getElementById('pay-button').addEventListener('click', function () {
            // Call Stripe API to handle payment
            alert('Payment processing...'); // Placeholder for actual Stripe payment integration
        });

        updateCart();
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About Us</title>
</head>
<body>
    <h1>About Our Boutique</h1>
    <p>Welcome to our boutique! We are dedicated to providing our customers with unique and stylish products that reflect their individuality.</p>

    <h2>Our Mission</h2>
    <p>Our mission is to create a space where everyone feels inspired to express themselves through fashion. We aim to curate collections that are not only beautiful but also sustainable and ethically sourced.</p>

    <h2>Our Values</h2>
    <ul>
        <li>Quality: We believe in offering only the highest quality products.</li>
        <li>Sustainability: We are committed to sustainability and minimizing our environmental impact.</li>
        <li>Community: We value our community and strive to make a positive impact locally and globally.</li>
        <li>Inclusivity: Our boutique is a space for everyone, regardless of background or size.</li>
    </ul>

    <h2>Brand History</h2>
    <p>Founded in [Year], our boutique started as a small passion project aimed at bringing fashionable yet affordable clothing to our local community. Over the years, we've grown and adapted, but our core values remain the same.</p>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us</title>
</head>
<body>
    <h1>Contact Us</h1>
    <form action="/submit-contact" method="POST">
        <label for="name">Name:</label><br>
        <input type="text" id="name" name="name" required><br>
        <label for="email">Email:</label><br>
        <input type="email" id="email" name="email" required><br>
        <label for="message">Message:</label><br>
        <textarea id="message" name="message" required></textarea><br>
        <button type="submit">Submit</button>
    </form>
    <h2>Customer Support</h2>
    <p>If you need assistance, please reach out to our customer support team:</p>
    <p>Email: support@example.com</p>
    <p>Phone: (123) 456-7890</p>
</body>
</html>
