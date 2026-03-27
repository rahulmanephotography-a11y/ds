<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DS Food Mart - Online Grocery & Food</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --amazon-orange: #ff9900;
            --amazon-dark: #131921;
            --amazon-grey: #232f3e;
            --amazon-light: #f3f3f3;
            --amazon-blue: #007185;
            --text-primary: #0f1111;
            --text-secondary: #565959;
            --white: #ffffff;
            --danger: #cc0c39;
            --success: #007600;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #eaeded;
            color: var(--text-primary);
            overflow-x: hidden;
        }

        /* --- Navbar --- */
        .navbar {
            background: var(--amazon-dark);
            color: white;
            padding: 10px 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: white;
            text-decoration: none;
            border: 1px solid transparent;
            padding: 5px 10px;
            border-radius: 2px;
        }

        .logo:hover { border-color: white; }
        .logo span { color: var(--amazon-orange); }

        .search-bar {
            display: flex;
            flex: 1;
            max-width: 800px;
            margin: 0 20px;
        }

        .search-bar select {
            background: #cdcdcd;
            border: none;
            padding: 10px;
            border-radius: 4px 0 0 4px;
            outline: none;
        }

        .search-bar input {
            flex: 1;
            padding: 10px;
            border: none;
            font-size: 1rem;
        }

        .search-bar button {
            background: var(--amazon-orange);
            border: none;
            padding: 0 15px;
            border-radius: 0 4px 4px 0;
            cursor: pointer;
        }

        .nav-actions { display: flex; gap: 10px; align-items: center; }
        
        .nav-btn {
            background: none;
            border: none;
            color: white;
            cursor: pointer;
            text-align: left;
            padding: 8px 10px;
            border: 1px solid transparent;
            border-radius: 2px;
        }

        .nav-btn:hover { border-color: white; }
        .nav-btn .text-sm { font-size: 0.75rem; color: #ccc; }
        .nav-btn .text-bold { font-size: 0.9rem; font-weight: 700; }
        
        .cart-count {
            background: var(--amazon-orange);
            color: var(--amazon-dark);
            padding: 2px 6px;
            border-radius: 4px;
            font-weight: bold;
            position: absolute;
            top: -5px;
            right: -5px;
            font-size: 0.8rem;
        }

        /* --- Sub Nav --- */
        .sub-nav {
            background: var(--amazon-grey);
            padding: 8px 20px;
            display: flex;
            gap: 15px;
        }

        .sub-nav a {
            color: white;
            text-decoration: none;
            font-size: 0.9rem;
            padding: 5px;
            border: 1px solid transparent;
        }

        .sub-nav a:hover { border-color: white; }

        /* --- Main Layout --- */
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 15px;
        }

        .page { display: none; animation: fadeIn 0.3s; }
        .page.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        /* --- Banners --- */
        .hero-carousel {
            position: relative;
            height: 300px;
            background-size: cover;
            background-position: center;
            margin-bottom: 20px;
            display: flex;
            align-items: flex-end;
            padding: 20px;
            border-radius: 8px;
            color: white;
        }

        .hero-overlay {
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            border-radius: 8px;
        }

        .hero-content { position: relative; z-index: 2; }
        .hero-content h1 { font-size: 2.5rem; margin-bottom: 10px; }
        .hero-btn {
            background: var(--amazon-orange);
            color: black;
            padding: 10px 25px;
            border: none;
            border-radius: 20px;
            font-weight: 600;
            cursor: pointer;
        }

        /* --- Categories --- */
        .category-grid {
            display: flex;
            gap: 15px;
            overflow-x: auto;
            padding-bottom: 15px;
            margin-bottom: 20px;
        }

        .category-card {
            background: white;
            padding: 15px 25px;
            border-radius: 8px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.2s;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .category-card:hover { transform: translateY(-3px); }
        .category-card i { font-size: 1.5rem; color: var(--amazon-orange); margin-bottom: 5px; }

        /* --- Product Grid --- */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 20px;
        }

        .product-card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            position: relative;
            transition: box-shadow 0.2s;
        }

        .product-card:hover { box-shadow: 0 4px 15px rgba(0,0,0,0.15); }
        
        .product-img-container {
            height: 180px;
            width: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-bottom: 10px;
        }

        .product-img-container img {
            max-width: 100%;
            max-height: 100%;
            object-fit: contain;
        }

        .product-title {
            font-size: 1rem;
            height: 40px;
            overflow: hidden;
            color: var(--text-primary);
        }

        .product-rating { color: var(--amazon-orange); font-size: 0.9rem; margin: 5px 0; }
        
        .product-price {
            font-size: 1.2rem;
            font-weight: 700;
        }

        .product-price span { font-size: 0.8rem; }

        .badge {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--danger);
            color: white;
            padding: 2px 8px;
            font-size: 0.75rem;
            border-radius: 2px;
        }

        .wishlist-btn {
            position: absolute;
            top: 10px;
            right: 10px;
            background: white;
            border: none;
            font-size: 1.2rem;
            cursor: pointer;
            color: #ccc;
        }
        .wishlist-btn.active { color: var(--danger); }

        /* --- Buttons --- */
        .btn-cart {
            width: 100%;
            padding: 8px;
            background: var(--amazon-orange);
            border: none;
            border-radius: 20px;
            margin-top: 10px;
            cursor: pointer;
            font-weight: 600;
        }

        .btn-buy {
            width: 100%;
            padding: 8px;
            background: var(--amazon-dark);
            color: white;
            border: none;
            border-radius: 20px;
            margin-top: 5px;
            cursor: pointer;
            font-weight: 600;
        }

        /* --- Cart Page --- */
        .cart-layout {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 20px;
        }

        .cart-item {
            background: white;
            padding: 15px;
            border-radius: 8px;
            display: flex;
            gap: 20px;
            margin-bottom: 15px;
        }

        .cart-item img { width: 100px; height: 100px; object-fit: contain; }
        
        .cart-controls {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 10px;
        }

        .qty-btn {
            width: 30px;
            height: 30px;
            border: 1px solid #ccc;
            background: #f3f3f3;
            cursor: pointer;
            border-radius: 3px;
        }

        .checkout-card {
            background: white;
            padding: 20px;
            border-radius: 8px;
        }

        /* --- Chatbot --- */
        .chatbot-btn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 60px;
            height: 60px;
            background: var(--amazon-dark);
            color: white;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1.5rem;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            z-index: 999;
        }

        .chat-window {
            position: fixed;
            bottom: 90px;
            right: 20px;
            width: 350px;
            height: 500px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 5px 25px rgba(0,0,0,0.2);
            display: none;
            flex-direction: column;
            z-index: 999;
        }

        .chat-open { display: flex; }

        .chat-header {
            background: var(--amazon-dark);
            color: white;
            padding: 15px;
            border-radius: 10px 10px 0 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .chat-body {
            flex: 1;
            padding: 15px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .msg { padding: 10px 15px; border-radius: 15px; max-width: 85%; font-size: 0.9rem; }
        .user-msg { background: #f3f3f3; align-self: flex-end; }
        .ai-msg { background: var(--amazon-light); align-self: flex-start; border: 1px solid #ddd; }

        .chat-input-area {
            padding: 10px;
            border-top: 1px solid #eee;
            display: flex;
        }

        .chat-input-area input {
            flex: 1;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }

        .chat-input-area button {
            background: var(--amazon-orange);
            border: none;
            padding: 0 15px;
            margin-left: 5px;
            border-radius: 5px;
            cursor: pointer;
        }

        /* --- Admin Panel --- */
        .admin-nav {
            background: white;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 8px;
            display: flex;
            gap: 20px;
        }

        .admin-nav button {
            background: none;
            border: none;
            font-weight: 600;
            cursor: pointer;
            color: var(--text-secondary);
            padding: 5px;
        }

        .admin-nav button.active { color: var(--amazon-orange); border-bottom: 2px solid var(--amazon-orange); }

        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; margin-bottom: 5px; font-weight: 500; }
        .form-control {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        /* --- Tracking --- */
        .tracker { margin-top: 20px; position: relative; padding-left: 30px; }
        .tracker-line { position: absolute; left: 7px; top: 0; bottom: 0; width: 2px; background: #ddd; }
        .tracker-step { position: relative; margin-bottom: 30px; }
        .tracker-dot {
            position: absolute;
            left: -29px;
            top: 0;
            width: 16px;
            height: 16px;
            background: #ddd;
            border-radius: 50%;
        }
        .tracker-step.completed .tracker-dot { background: var(--success); }
        .tracker-step.completed h4 { color: var(--text-primary); }
        .tracker-step h4 { color: #ccc; margin-bottom: 2px; }
        .tracker-step p { font-size: 0.9rem; color: var(--text-secondary); }

        /* --- Footer --- */
        .footer {
            background: var(--amazon-dark);
            color: white;
            text-align: center;
            padding: 40px 20px;
            margin-top: 50px;
        }

        /* Mobile */
        @media (max-width: 768px) {
            .search-bar { display: none; }
            .cart-layout { grid-template-columns: 1fr; }
            .chat-window { width: 90%; right: 5%; bottom: 70px; height: 60vh; }
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar">
        <a href="#" class="logo" onclick="showPage('home')"><span>DS</span> Food Mart</a>
        
        <div class="search-bar">
            <select><option>All</option></select>
            <input type="text" placeholder="Search for food...">
            <button><i class="fas fa-search"></i></button>
        </div>

        <div class="nav-actions">
            <button class="nav-btn" onclick="showPage('account')">
                <div class="text-sm">Hello, User</div>
                <div class="text-bold">Account <i class="fas fa-caret-down"></i></div>
            </button>
            <button class="nav-btn" onclick="showPage('orders')">
                <div class="text-sm">Returns</div>
                <div class="text-bold">& Orders</div>
            </button>
            <button class="nav-btn" onclick="showPage('cart')" style="position: relative;">
                <i class="fas fa-shopping-cart fa-2x"></i>
                <span class="cart-count" id="cart-count">0</span>
            </button>
        </div>
    </nav>

    <!-- Sub Nav -->
    <div class="sub-nav">
        <a href="#" onclick="filterCategory('all')">All</a>
        <a href="#" onclick="filterCategory('Veg')">Fresh Veg</a>
        <a href="#" onclick="filterCategory('Non-Veg')">Non-Veg</a>
        <a href="#" onclick="filterCategory('Snacks')">Snacks</a>
        <a href="#" onclick="filterCategory('Drinks')">Drinks</a>
        <a href="#" onclick="showPage('admin')" style="margin-left: auto;">Admin Panel</a>
    </div>

    <!-- Main Content -->
    <div class="container">
        
        <!-- HOME PAGE -->
        <div id="page-home" class="page active">
            <div class="hero-carousel" style="background-image: url('https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=1350');">
                <div class="hero-overlay"></div>
                <div class="hero-content">
                    <h1>Summer Sale 🔥</h1>
                    <p>Up to 50% off on Fresh Fruits & Snacks</p>
                    <button class="hero-btn">Shop Now</button>
                </div>
            </div>

            <div class="category-grid">
                <div class="category-card" onclick="filterCategory('Veg')"><i class="fas fa-carrot"></i><div>Vegetables</div></div>
                <div class="category-card" onclick="filterCategory('Non-Veg')"><i class="fas fa-drumstick-bite"></i><div>Non-Veg</div></div>
                <div class="category-card" onclick="filterCategory('Snacks')"><i class="fas fa-cookie"></i><div>Snacks</div></div>
                <div class="category-card" onclick="filterCategory('Drinks')"><i class="fas fa-glass-cheers"></i><div>Drinks</div></div>
                <div class="category-card" onclick="filterCategory('Fruits')"><i class="fas fa-apple-alt"></i><div>Fruits</div></div>
            </div>

            <h2 style="margin-bottom: 15px;">Trending Products</h2>
            <div class="product-grid" id="product-grid">
                <!-- Products injected by JS -->
            </div>
        </div>

        <!-- PRODUCT DETAIL PAGE -->
        <div id="page-detail" class="page">
            <div style="display: grid; grid-template-columns: 350px 1fr; gap: 30px; background: white; padding: 30px; border-radius: 8px;">
                <div>
                    <img id="detail-img" src="" style="width: 100%; border: 1px solid #eee;">
                </div>
                <div>
                    <h1 id="detail-title" style="font-size: 1.5rem;"></h1>
                    <div id="detail-rating" class="product-rating"></div>
                    <hr style="margin: 15px 0;">
                    <div id="detail-price" style="font-size: 1.8rem; color: #b12704;"></div>
                    <p style="color: var(--text-secondary); margin-top: 10px;">Inclusive of all taxes</p>
                    
                    <div style="margin-top: 20px;">
                        <button class="btn-cart" onclick="addToCart(currentProduct.id)">Add to Cart</button>
                        <button class="btn-buy" onclick="addToCart(currentProduct.id); showPage('checkout');">Buy Now</button>
                    </div>

                    <div style="margin-top: 30px;">
                        <h3>Description</h3>
                        <p id="detail-desc" style="color: var(--text-secondary); line-height: 1.6;"></p>
                    </div>
                </div>
            </div>
        </div>

        <!-- CART PAGE -->
        <div id="page-cart" class="page">
            <h2 style="margin-bottom: 20px;">Shopping Cart</h2>
            <div class="cart-layout">
                <div id="cart-items">
                    <!-- Items injected -->
                </div>
                <div class="checkout-card" style="height: fit-content;">
                    <h3>Subtotal (<span id="total-items">0</span> items):</h3>
                    <div id="total-price" style="font-size: 1.5rem; margin: 10px 0;">₹0.00</div>
                    <button class="btn-buy" onclick="showPage('checkout')">Proceed to Checkout</button>
                </div>
            </div>
        </div>

        <!-- CHECKOUT PAGE -->
        <div id="page-checkout" class="page">
            <div style="background: white; padding: 30px; border-radius: 8px; max-width: 800px; margin: 0 auto;">
                <h2>Checkout</h2>
                <div style="margin-top: 20px;">
                    <div class="form-group">
                        <label>Full Name</label>
                        <input type="text" class="form-control" placeholder="Rahul Mane">
                    </div>
                    <div class="form-group">
                        <label>Delivery Address</label>
                        <textarea class="form-control" rows="3" placeholder="Street, City, Zip"></textarea>
                    </div>
                    <div class="form-group">
                        <label>Phone Number</label>
                        <input type="tel" class="form-control" placeholder="+91 774028528">
                    </div>
                    <div class="form-group">
                        <label>Payment Method</label>
                        <select class="form-control">
                            <option>Cash on Delivery</option>
                            <option>UPI Payment</option>
                            <option>Card Payment</option>
                        </select>
                    </div>
                    <div id="checkout-summary" style="background: #f3f3f3; padding: 15px; border-radius: 5px; margin-bottom: 20px;">
                        <h4>Order Total: ₹<span id="checkout-total">0</span></h4>
                    </div>
                    <button class="btn-buy" onclick="placeOrder()" style="width: 100%; padding: 15px; font-size: 1.1rem;">Place Order</button>
                </div>
            </div>
        </div>

        <!-- ORDER TRACKING -->
        <div id="page-tracking" class="page">
            <div style="background: white; padding: 30px; border-radius: 8px; max-width: 800px; margin: 0 auto;">
                <h2>Order Status</h2>
                <p style="color: var(--text-secondary);">Order ID: #DS12345</p>
                
                <div class="tracker">
                    <div class="tracker-line"></div>
                    <div class="tracker-step completed">
                        <div class="tracker-dot"></div>
                        <h4>Order Placed</h4>
                        <p>Your order has been placed successfully.</p>
                    </div>
                    <div class="tracker-step completed">
                        <div class="tracker-dot"></div>
                        <h4>Preparing</h4>
                        <p>Packaging your food items.</p>
                    </div>
                    <div class="tracker-step completed">
                        <div class="tracker-dot"></div>
                        <h4>Out for Delivery</h4>
                        <p>Agent: Rajesh (+91 9876543210)</p>
                    </div>
                    <div class="tracker-step">
                        <div class="tracker-dot"></div>
                        <h4>Delivered</h4>
                        <p>Estimated arrival: 10:30 AM</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- ORDERS HISTORY -->
        <div id="page-orders" class="page">
            <h2 style="margin-bottom: 20px;">Your Orders</h2>
            <div id="orders-list" style="display: grid; gap: 15px;">
                <!-- Mock orders injected -->
            </div>
        </div>

        <!-- CONTACT PAGE -->
        <div id="page-contact" class="page">
            <div style="background: white; padding: 30px; border-radius: 8px; max-width: 600px; margin: 0 auto; text-align: center;">
                <h2>Contact Us</h2>
                <p style="margin: 20px 0;">Need help? Reach out to our support team.</p>
                <div style="text-align: left; margin-top: 20px;">
                    <div style="display: flex; align-items: center; gap: 15px; margin-bottom: 15px;">
                        <i class="fas fa-phone-alt" style="font-size: 1.5rem; color: var(--amazon-orange);"></i>
                        <div>
                            <h4>Phone</h4>
                            <a href="tel:774028528">+91 774028528</a>
                        </div>
                    </div>
                    <div style="display: flex; align-items: center; gap: 15px; margin-bottom: 15px;">
                        <i class="fas fa-envelope" style="font-size: 1.5rem; color: var(--amazon-orange);"></i>
                        <div>
                            <h4>Email</h4>
                            support@dsfoodmart.com
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ADMIN PANEL -->
        <div id="page-admin" class="page">
            <h2>Admin Dashboard</h2>
            <div class="admin-nav">
                <button class="active">Manage Products</button>
                <button>View Orders</button>
            </div>

            <div style="display: grid; grid-template-columns: 1fr 2fr; gap: 20px;">
                <!-- Add Product Form -->
                <div style="background: white; padding: 20px; border-radius: 8px;">
                    <h3>Add New Product</h3>
                    <form onsubmit="addProduct(event)">
                        <div class="form-group">
                            <label>Name</label>
                            <input type="text" id="admin-name" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>Price (₹)</label>
                            <input type="number" id="admin-price" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>Category</label>
                            <select id="admin-cat" class="form-control">
                                <option>Veg</option>
                                <option>Non-Veg</option>
                                <option>Snacks</option>
                                <option>Drinks</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Image URL</label>
                            <input type="text" id="admin-img" class="form-control" placeholder="https://...">
                        </div>
                        <button type="submit" class="btn-buy">Add Product</button>
                    </form>
                </div>

                <!-- Product List -->
                <div style="background: white; padding: 20px; border-radius: 8px;">
                    <h3>Current Inventory</h3>
                    <div id="admin-product-list">
                        <!-- List injected -->
                    </div>
                </div>
            </div>
        </div>

        <!-- ACCOUNT PAGE -->
        <div id="page-account" class="page">
            <div style="background: white; padding: 30px; border-radius: 8px; max-width: 400px; margin: 0 auto;">
                <h2 style="text-align: center; margin-bottom: 20px;">Sign In</h2>
                <div class="form-group">
                    <label>Email or Phone</label>
                    <input type="text" class="form-control">
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" class="form-control">
                </div>
                <button class="btn-buy" style="width: 100%;">Sign In</button>
                <p style="text-align: center; margin-top: 15px; font-size: 0.9rem;">New customer? <a href="#">Create Account</a></p>
            </div>
        </div>

    </div>

    <!-- AI Chatbot UI -->
    <div class="chatbot-btn" onclick="toggleChat()"><i class="fas fa-robot"></i></div>
    <div class="chat-window" id="chat-window">
        <div class="chat-header">
            <h4>DS Food Assistant</h4>
            <i class="fas fa-times" onclick="toggleChat()" style="cursor: pointer;"></i>
        </div>
        <div class="chat-body" id="chat-body">
            <div class="ai-msg">Hello! 👋 I am your food assistant. What are you craving today?</div>
        </div>
        <div class="chat-input-area">
            <input type="text" id="chat-input" placeholder="Type a message...">
            <button onclick="sendChat()"><i class="fas fa-paper-plane"></i></button>
        </div>
    </div>

    <script>
        // --- DATA STORE ---
        let products = [
            { id: 1, name: "Fresh Organic Apples (1kg)", price: 150, img: "https://images.unsplash.com/photo-1560806887-1e4cd0b6cbd6?w=300", cat: "Veg", rating: 4.5, desc: "Fresh red apples sourced directly from orchards." },
            { id: 2, name: "Farm Fresh Eggs (12 pcs)", price: 80, img: "https://images.unsplash.com/photo-1518569656558-1f25e69d93d7?w=300", cat: "Non-Veg", rating: 4.8, desc: "High protein, organic brown eggs." },
            { id: 3, name: "Mixed Nuts Pack", price: 250, img: "https://images.unsplash.com/photo-1536591284546-1bea2a5f66d6?w=300", cat: "Snacks", rating: 4.2, desc: "Premium quality almonds, cashews, and walnuts." },
            { id: 4, name: "Orange Juice (1L)", price: 120, img: "https://images.unsplash.com/photo-1534353473418-4cfa6c56fd38?w=300", cat: "Drinks", rating: 4.7, desc: "Freshly squeezed orange juice with no added sugar." },
            { id: 5, name: "Grilled Chicken Breast", price: 300, img: "https://images.unsplash.com/photo-1532550907401-a500c9a57435?w=300", cat: "Non-Veg", rating: 4.6, desc: "Ready-to-eat perfectly grilled chicken." },
            { id: 6, name: "Chocolate Cookies", price: 99, img: "https://images.unsplash.com/photo-1499636136210-6f4ee915583e?w=300", cat: "Snacks", rating: 4.3, desc: "Crispy chocolate chip cookies." },
        ];

        let cart = [];
        let currentProduct = null;

        // --- PAGE NAVIGATION ---
        function showPage(pageName) {
            document.querySelectorAll('.page').forEach(el => el.classList.remove('active'));
            document.getElementById('page-' + pageName).classList.add('active');
            
            // Specific updates
            if(pageName === 'cart') renderCart();
            if(pageName === 'checkout') document.getElementById('checkout-total').innerText = calculateTotal();
            if(pageName === 'orders') renderOrders();
            if(pageName === 'admin') renderAdminProducts();
        }

        // --- PRODUCT RENDERING ---
        function renderProducts(data) {
            const grid = document.getElementById('product-grid');
            grid.innerHTML = '';
            
            data.forEach(p => {
                grid.innerHTML += `
                    <div class="product-card" onclick="showProduct(${p.id})">
                        ${p.price > 200 ? '<span class="badge">Best Seller</span>' : ''}
                        <button class="wishlist-btn" onclick="event.stopPropagation(); toggleWish(this)"><i class="far fa-heart"></i></button>
                        <div class="product-img-container">
                            <img src="${p.img}" alt="${p.name}">
                        </div>
                        <div class="product-title">${p.name}</div>
                        <div class="product-rating">⭐ ${p.rating}</div>
                        <div class="product-price">₹<span>${p.price}</span></div>
                        <button class="btn-cart" onclick="event.stopPropagation(); addToCart(${p.id})">Add to Cart</button>
                    </div>
                `;
            });
        }

        function filterCategory(cat) {
            if(cat === 'all') renderProducts(products);
            else renderProducts(products.filter(p => p.cat === cat));
        }

        function showProduct(id) {
            currentProduct = products.find(p => p.id === id);
            document.getElementById('detail-img').src = currentProduct.img;
            document.getElementById('detail-title').innerText = currentProduct.name;
            document.getElementById('detail-price').innerText = '₹' + currentProduct.price;
            document.getElementById('detail-rating').innerText = '⭐ ' + currentProduct.rating;
            document.getElementById('detail-desc').innerText = currentProduct.desc;
            showPage('detail');
        }

        // --- CART LOGIC ---
        function addToCart(id) {
            const item = products.find(p => p.id === id);
            const exist = cart.find(c => c.id === id);
            if(exist) exist.qty++;
            else cart.push({...item, qty: 1});
            
            updateCartCount();
            alert("Added to Cart!");
        }

        function removeFromCart(id) {
            cart = cart.filter(c => c.id !== id);
            updateCartCount();
            renderCart();
        }

        function updateCartCount() {
            const count = cart.reduce((acc, item) => acc + item.qty, 0);
            document.getElementById('cart-count').innerText = count;
        }

        function calculateTotal() {
            return cart.reduce((acc, item) => acc + (item.price * item.qty), 0);
        }

        function renderCart() {
            const container = document.getElementById('cart-items');
            container.innerHTML = '';
            if(cart.length === 0) {
                container.innerHTML = '<div style="background: white; padding: 30px; text-align: center; border-radius: 8px;"><h3>Your Cart is Empty</h3><p>Add some delicious items!</p></div>';
                return;
            }

            cart.forEach(item => {
                container.innerHTML += `
                    <div class="cart-item">
                        <img src="${item.img}" alt="${item.name}">
                        <div style="flex: 1;">
                            <h3 style="font-size: 1.1rem;">${item.name}</h3>
                            <div style="color: #b12704; font-weight: bold;">₹${item.price}</div>
                            <div class="cart-controls">
                                <button class="qty-btn" onclick="updateQty(${item.id}, -1)">-</button>
                                <span>Qty: ${item.qty}</span>
                                <button class="qty-btn" onclick="updateQty(${item.id}, 1)">+</button>
                                <button onclick="removeFromCart(${item.id})" style="background: none; border: none; color: #007185; cursor: pointer; margin-left: 20px;">Delete</button>
                            </div>
                        </div>
                    </div>
                `;
            });

            document.getElementById('total-items').innerText = cart.reduce((acc, i) => acc + i.qty, 0);
            document.getElementById('total-price').innerText = '₹' + calculateTotal();
        }

        function updateQty(id, change) {
            const item = cart.find(c => c.id === id);
            item.qty += change;
            if(item.qty <= 0) removeFromCart(id);
            else {
                updateCartCount();
                renderCart();
            }
        }

        function placeOrder() {
            alert("Order Placed Successfully! 🎉");
            cart = [];
            updateCartCount();
            showPage('tracking');
        }

        // --- ORDERS & ADMIN ---
        function renderOrders() {
            document.getElementById('orders-list').innerHTML = `
                <div style="background: white; padding: 20px; border-radius: 8px;">
                    <h3>Order Placed Yesterday</h3>
                    <p>Total: ₹450 | Status: Delivered</p>
                    <button onclick="showPage('tracking')" style="background: var(--amazon-orange); border: none; padding: 5px 10px; cursor: pointer; border-radius: 4px; margin-top: 10px;">Track Package</button>
                </div>
            `;
        }

        function renderAdminProducts() {
            const list = document.getElementById('admin-product-list');
            list.innerHTML = '';
            products.forEach(p => {
                list.innerHTML += `
                    <div style="display: flex; justify-content: space-between; align-items: center; padding: 10px; border-bottom: 1px solid #eee;">
                        <span>${p.name} (₹${p.price})</span>
                        <button onclick="deleteProduct(${p.id})" style="background: var(--danger); color: white; border: none; padding: 5px 10px; cursor: pointer; border-radius: 4px;">Delete</button>
                    </div>
                `;
            });
        }

        function addProduct(e) {
            e.preventDefault();
            const newProd = {
                id: products.length + 1,
                name: document.getElementById('admin-name').value,
                price: Number(document.getElementById('admin-price').value),
                cat: document.getElementById('admin-cat').value,
                img: document.getElementById('admin-img').value || "https://via.placeholder.com/300",
                rating: 4.0,
                desc: "Freshly added product."
            };
            products.push(newProd);
            renderProducts(products);
            renderAdminProducts();
            e.target.reset();
            alert("Product Added!");
        }

        function deleteProduct(id) {
            products = products.filter(p => p.id !== id);
            renderProducts(products);
            renderAdminProducts();
        }

        function toggleWish(btn) {
            btn.classList.toggle('active');
            const icon = btn.querySelector('i');
            icon.classList.toggle('far');
            icon.classList.toggle('fas');
        }

        // --- AI CHATBOT ---
        function toggleChat() {
            document.getElementById('chat-window').classList.toggle('chat-open');
        }

        function sendChat() {
            const input = document.getElementById('chat-input');
            const text = input.value.trim();
            if(!text) return;

            const body = document.getElementById('chat-body');
            body.innerHTML += `<div class="msg user-msg">${text}</div>`;
            input.value = '';

            // Simulated AI Response
            setTimeout(() => {
                let response = "I'm not sure about that. Try asking about snacks or drinks!";
                if(text.toLowerCase().includes('hungry')) response = "You should try our Grilled Chicken Breast! It's high in protein and delicious.";
                if(text.toLowerCase().includes('drink')) response = "We have fresh Orange Juice for ₹120. Perfect for summer!";
                if(text.toLowerCase().includes('healthy')) response = "Try the Organic Apples or Mixed Nuts for a healthy snack.";
                
                body.innerHTML += `<div class="msg ai-msg">${response}</div>`;
                body.scrollTop = body.scrollHeight;
            }, 800);
            
            // NOTE FOR REAL INTEGRATION:
            // To use real AI, you would make a fetch() call here to your backend
            // which connects to OpenAI API.
            /*
            fetch('YOUR_BACKEND_API_ENDPOINT', {
                method: 'POST',
                body: JSON.stringify({ message: text }),
                headers: { 'Content-Type': 'application/json' }
            })
            .then(res => res.json())
            .then(data => {
                body.innerHTML += `<div class="msg ai-msg">${data.reply}</div>`;
            });
            */
        }

        // Initialize
        renderProducts(products);
    </script>
</body>
</html># ds
goodd food
