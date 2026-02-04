<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RATE — эксклюзивная одежда</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Helvetica Neue', Arial, sans-serif;
        }

        :root {
            --primary: #000;
            --secondary: #fff;
            --accent: #333;
            --light-gray: #f5f5f5;
            --gray: #888;
        }

        body {
            background-color: var(--secondary);
            color: var(--primary);
            line-height: 1.6;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background-color: var(--primary);
            color: var(--secondary);
            padding: 20px 0;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid var(--accent);
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 2.2rem;
            font-weight: 800;
            letter-spacing: 3px;
            text-transform: uppercase;
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 25px;
        }

        nav ul li a {
            color: var(--secondary);
            text-decoration: none;
            font-weight: 500;
            letter-spacing: 1px;
            transition: opacity 0.3s;
        }

        nav ul li a:hover {
            opacity: 0.7;
        }

        .icons {
            display: flex;
            gap: 20px;
            position: relative;
        }

        .icons i {
            font-size: 1.2rem;
            cursor: pointer;
            transition: opacity 0.3s;
        }

        .icons i:hover {
            opacity: 0.7;
        }

        .cart-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background-color: var(--secondary);
            color: var(--primary);
            width: 20px;
            height: 20px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            font-weight: bold;
        }

        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            background-color: var(--primary);
            color: var(--secondary);
            padding: 80px 0;
            text-align: center;
            margin-bottom: 60px;
        }

        .hero h1 {
            font-size: 4rem;
            font-weight: 800;
            letter-spacing: 5px;
            margin-bottom: 20px;
            text-transform: uppercase;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 600px;
            margin: 0 auto 30px;
            color: var(--gray);
        }

        .btn {
            display: inline-block;
            background-color: var(--secondary);
            color: var(--primary);
            padding: 15px 40px;
            text-decoration: none;
            font-weight: 600;
            letter-spacing: 1px;
            text-transform: uppercase;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background-color: var(--gray);
            color: var(--secondary);
        }

        .btn-outline {
            background-color: transparent;
            color: var(--secondary);
            border: 1px solid var(--secondary);
        }

        .btn-outline:hover {
            background-color: var(--secondary);
            color: var(--primary);
        }

        /* Категории */
        .categories {
            padding: 40px 0;
            margin-bottom: 60px;
        }

        .categories h2 {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 40px;
            text-transform: uppercase;
            letter-spacing: 3px;
            text-align: center;
        }

        .category-buttons {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 15px;
            margin-bottom: 40px;
        }

        .category-btn {
            padding: 12px 30px;
            background-color: transparent;
            border: 1px solid var(--primary);
            color: var(--primary);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .category-btn:hover, .category-btn.active {
            background-color: var(--primary);
            color: var(--secondary);
        }

        /* Товары */
        .products {
            margin-bottom: 80px;
        }

        .section-title {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 40px;
            text-transform: uppercase;
            letter-spacing: 3px;
            text-align: center;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 40px;
        }

        .product-card {
            position: relative;
            overflow: hidden;
            transition: transform 0.3s;
        }

        .product-card:hover {
            transform: translateY(-10px);
        }

        .product-image {
            background-color: var(--primary);
            height: 400px;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
            cursor: pointer;
        }

        .product-image i {
            font-size: 4rem;
            color: var(--secondary);
            opacity: 0.3;
            transition: opacity 0.3s;
        }

        .product-image:hover i {
            opacity: 0.7;
        }

        .product-info {
            padding: 20px 0;
            text-align: center;
        }

        .product-category {
            font-size: 0.8rem;
            font-weight: 600;
            letter-spacing: 1px;
            margin-bottom: 5px;
            text-transform: uppercase;
            color: var(--gray);
        }

        .product-name {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 10px;
        }

        .product-price {
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 15px;
        }

        .add-to-cart {
            background-color: var(--primary);
            color: var(--secondary);
            border: none;
            padding: 10px 20px;
            font-weight: 600;
            letter-spacing: 1px;
            text-transform: uppercase;
            cursor: pointer;
            transition: opacity 0.3s;
            width: 100%;
        }

        .add-to-cart:hover {
            opacity: 0.8;
        }

        /* Корзина */
        .cart-overlay {
            position: fixed;
            top: 0;
            right: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            z-index: 1000;
            display: none;
            justify-content: flex-end;
        }

        .cart-sidebar {
            width: 100%;
            max-width: 450px;
            height: 100%;
            background-color: var(--secondary);
            padding: 30px;
            overflow-y: auto;
            position: relative;
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 1px solid var(--light-gray);
        }

        .cart-header h2 {
            font-size: 1.8rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .close-cart {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        .cart-items {
            margin-bottom: 30px;
        }

        .cart-item {
            display: flex;
            margin-bottom: 20px;
            padding-bottom: 20px;
            border-bottom: 1px solid var(--light-gray);
        }

        .cart-item-image {
            width: 80px;
            height: 100px;
            background-color: var(--primary);
            display: flex;
            justify-content: center;
            align-items: center;
            margin-right: 15px;
        }

        .cart-item-image i {
            color: var(--secondary);
            opacity: 0.5;
            font-size: 1.5rem;
        }

        .cart-item-info {
            flex: 1;
        }

        .cart-item-name {
            font-weight: 600;
            margin-bottom: 5px;
        }

        .cart-item-category {
            font-size: 0.9rem;
            color: var(--gray);
            margin-bottom: 10px;
        }

        .cart-item-price {
            font-weight: 700;
            margin-bottom: 10px;
        }

        .cart-item-actions {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .quantity-btn {
            width: 25px;
            height: 25px;
            background-color: var(--primary);
            color: var(--secondary);
            border: none;
            cursor: pointer;
            font-weight: bold;
        }

        .cart-item-quantity {
            font-weight: 600;
        }

        .remove-item {
            background: none;
            border: none;
            color: var(--gray);
            cursor: pointer;
            margin-left: 15px;
            font-size: 0.9rem;
        }

        .remove-item:hover {
            color: var(--primary);
        }

        .cart-total {
            margin-top: 20px;
            padding-top: 20px;
            border-top: 2px solid var(--primary);
            display: flex;
            justify-content: space-between;
            font-size: 1.2rem;
            font-weight: 700;
        }

        .cart-empty {
            text-align: center;
            padding: 40px 0;
            color: var(--gray);
        }

        .checkout-btn {
            width: 100%;
            margin-top: 20px;
        }

        /* Footer */
        footer {
            background-color: var(--primary);
            color: var(--secondary);
            padding: 60px 0 30px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-column h3 {
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 10px;
        }

        .footer-column ul li a {
            color: var(--gray);
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-column ul li a:hover {
            color: var(--secondary);
        }

        .newsletter {
            margin-top: 20px;
        }

        .newsletter input {
            width: 100%;
            padding: 12px;
            background-color: transparent;
            border: 1px solid var(--gray);
            color: var(--secondary);
            margin-bottom: 10px;
        }

        .newsletter button {
            width: 100%;
        }

        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icons i {
            font-size: 1.2rem;
            cursor: pointer;
            transition: opacity 0.3s;
        }

        .social-icons i:hover {
            opacity: 0.7;
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid var(--accent);
            color: var(--gray);
            font-size: 0.9rem;
        }

        /* Адаптивность */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 3rem;
            }
            
            .product-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
        }

        @media (max-width: 768px) {
            .mobile-menu {
                display: block;
            }

            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background-color: var(--primary);
                flex-direction: column;
                padding: 20px 0;
                text-align: center;
            }

            nav ul.active {
                display: flex;
            }

            nav ul li {
                margin: 10px 0;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .category-buttons {
                gap: 10px;
            }
            
            .category-btn {
                padding: 10px 20px;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo">RATE</div>
            
            <nav>
                <ul id="nav-menu">
                    <li><a href="#new">Новинки</a></li>
                    <li><a href="#bestsellers">Бестселлеры</a></li>
                    <li><a href="#categories">Категории</a></li>
                    <li><a href="#men">Мужское</a></li>
                    <li><a href="#women">Женское</a></li>
                    <li><a href="#about">О нас</a></li>
                </ul>
            </nav>
            
            <div class="icons">
                <i class="fas fa-search" id="search-icon"></i>
                <i class="fas fa-user" id="user-icon"></i>
                <i class="fas fa-shopping-bag" id="cart-icon"></i>
                <div id="cart-count" class="cart-count">0</div>
                <div class="mobile-menu" id="mobile-menu">
                    <i class="fas fa-bars"></i>
                </div>
            </div>
        </div>
    </header>

    <!-- Корзина -->
    <div class="cart-overlay" id="cart-overlay">
        <div class="cart-sidebar">
            <div class="cart-header">
                <h2>Корзина</h2>
                <button class="close-cart" id="close-cart">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            
            <div class="cart-items" id="cart-items">
                <!-- Товары из корзины будут добавляться сюда -->
                <div class="cart-empty" id="cart-empty">Ваша корзина пуста</div>
            </div>
            
            <div class="cart-total" id="cart-total" style="display: none;">
                <span>Итого:</span>
                <span id="total-price">$0</span>
            </div>
            
            <button class="btn checkout-btn" id="checkout-btn" style="display: none;">Оформить заказ</button>
        </div>
    </div>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>Эксклюзивная одежда RATE</h1>
            <p>Минимализм, инновации и бескомпромиссное качество. Уникальные коллекции, созданные для тех, кто ценит стиль и индивидуальность.</p>
            <a href="#new" class="btn">Смотреть новинки</a>
        </div>
    </section>

    <!-- Категории -->
    <section class="categories" id="categories">
        <div class="container">
            <h2 class="section-title">Категории</h2>
            <div class="category-buttons">
                <button class="category-btn active" data-category="all">Все товары</button>
                <button class="category-btn" data-category="jeans">Джинсы</button>
                <button class="category-btn" data-category="hoodie">Худи</button>
                <button class="category-btn" data-category="tshirt">Футболки</button>
            </div>
        </div>
    </section>

    <!-- Новинки -->
    <section class="products" id="new">
        <div class="container">
            <h2 class="section-title">Новинки</h2>
            <div class="product-grid" id="product-grid">
                <!-- Товары будут загружаться динамически -->
            </div>
        </div>
    </section>

    <!-- Бестселлеры -->
    <section class="products" id="bestsellers">
        <div class="container">
            <h2 class="section-title">Бестселлеры</h2>
            <div class="product-grid" id="bestseller-grid">
                <!-- Товары будут загружаться динамически -->
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Магазин RATE</h3>
                    <p>Эксклюзивные коллекции одежды. Минимализм, инновации и бескомпромиссное качество. Создано для тех, кто ценит стиль и индивидуальность.</p>
                    <div class="social-icons">
                        <i class="fab fa-instagram"></i>
                        <i class="fab fa-telegram"></i>
                        <i class="fab fa-vk"></i>
                        <i class="fab fa-youtube"></i>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>Категории</h3>
                    <ul>
                        <li><a href="#new">Новинки</a></li>
                        <li><a href="#bestsellers">Бестселлеры</a></li>
                        <li><a href="#men">Мужская одежда</a></li>
                        <li><a href="#women">Женская одежда</a></li>
                        <li><a href="#jeans">Джинсы</a></li>
                        <li><a href="#hoodie">Худи</a></li>
                        <li><a href="#tshirt">Футболки</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Помощь</h3>
                    <ul>
                        <li><a href="#shipping">Доставка и оплата</a></li>
                        <li><a href="#returns">Возврат и обмен</a></li>
                        <li><a href="#sizing">Таблица размеров</a></li>
                        <li><a href="#faq">Частые вопросы</a></li>
                        <li><a href="#contact">Контакты</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Новостная рассылка</h3>
                    <p>Подпишитесь на рассылку, чтобы первыми узнавать о новинках и эксклюзивных предложениях.</p>
                    <div class="newsletter">
                        <input type="email" placeholder="Ваш email" id="newsletter-email">
                        <button class="btn" id="subscribe-btn">Подписаться</button>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 RATE. Все права защищены.</p>
            </div>
        </div>
    </footer>

    <script>
        // Данные товаров
        const products = [
            { id: 1, name: "Узкие джинсы", category: "jeans", price: 299, icon: "fas fa-pants", isNew: true, isBestseller: false },
            { id: 2, name: "Оверсайз худи", category: "hoodie", price: 199, icon: "fas fa-tshirt", isNew: true, isBestseller: true },
            { id: 3, name: "Белая футболка", category: "tshirt", price: 89, icon: "fas fa-tshirt", isNew: true, isBestseller: false },
            { id: 4, name: "Рваные джинсы", category: "jeans", price: 349, icon: "fas fa-pants", isNew: false, isBestseller: true },
            { id: 5, name: "Черное худи", category: "hoodie", price: 179, icon: "fas fa-vest", isNew: false, isBestseller: true },
            { id: 6, name: "Футболка с лого", category: "tshirt", price: 99, icon: "fas fa-tshirt", isNew: false, isBestseller: false },
            { id: 7, name: "Прямые джинсы", category: "jeans", price: 279, icon: "fas fa-pants", isNew: true, isBestseller: false },
            { id: 8, name: "Серое худи", category: "hoodie", price: 189, icon: "fas fa-tshirt", isNew: false, isBestseller: true }
        ];

        // Корзина
        let cart = JSON.parse(localStorage.getItem('rate-cart')) || [];
        let currentCategory = 'all';

        // DOM элементы
        const productGrid = document.getElementById('product-grid');
        const bestsellerGrid = document.getElementById('bestseller-grid');
        const cartIcon = document.getElementById('cart-icon');
        const cartOverlay = document.getElementById('cart-overlay');
        const closeCart = document.getElementById('close-cart');
        const cartItemsContainer = document.getElementById('cart-items');
        const cartEmpty = document.getElementById('cart-empty');
        const cartTotal = document.getElementById('cart-total');
        const totalPriceElement = document.getElementById('total-price');
        const checkoutBtn = document.getElementById('checkout-btn');
        const cartCount = document.getElementById('cart-count');
        const categoryButtons = document.querySelectorAll('.category-btn');
        const mobileMenuBtn = document.getElementById('mobile-menu');
        const navMenu = document.getElementById('nav-menu');

        // Инициализация
        document.addEventListener('DOMContentLoaded', function() {
            displayProducts();
            displayBestsellers();
            updateCartCount();
            updateCartDisplay();
            
            // Фильтрация по категориям
            categoryButtons.forEach(button => {
                button.addEventListener('click', function() {
                    // Убираем активный класс у всех кнопок
                    categoryButtons.forEach(btn => btn.classList.remove('active'));
                    // Добавляем активный класс нажатой кнопке
                    this.classList.add('active');
                    
                    currentCategory = this.getAttribute('data-category');
                    displayProducts();
                });
            });
        });

        // Отображение товаров
        function displayProducts() {
            productGrid.innerHTML = '';
            
            let filteredProducts = products;
            
            if (currentCategory !== 'all') {
                filteredProducts = products.filter(product => product.category === currentCategory);
            }
            
            const newProducts = filteredProducts.filter(product => product.isNew);
            
            if (newProducts.length === 0) {
                productGrid.innerHTML = '<p style="grid-column: 1/-1; text-align: center; color: var(--gray);">Товаров в этой категории пока нет</p>';
                return;
            }
            
            newProducts.forEach(product => {
                const productCard = createProductCard(product);
                productGrid.appendChild(productCard);
            });
        }

        // Отображение бестселлеров
        function displayBestsellers() {
            bestsellerGrid.innerHTML = '';
            
            const bestsellerProducts = products.filter(product => product.isBestseller);
            
            if (bestsellerProducts.length === 0) {
                bestsellerGrid.innerHTML = '<p style="grid-column: 1/-1; text-align: center; color: var(--gray);">Бестселлеров пока нет</p>';
                return;
            }
            
            bestsellerProducts.forEach(product => {
                const productCard = createProductCard(product);
                bestsellerGrid.appendChild(productCard);
            });
        }

        // Создание карточки товара
        function createProductCard(product) {
            const card = document.createElement('div');
            card.className = 'product-card';
            
            // Определяем название категории для отображения
            let categoryName = '';
            switch(product.category) {
                case 'jeans': categoryName = 'Джинсы'; break;
                case 'hoodie': categoryName = 'Худи'; break;
                case 'tshirt': categoryName = 'Футболки'; break;
            }
            
            card.innerHTML = `
                <div class="product-image">
                    <i class="${product.icon}"></i>
                </div>
                <div class="product-info">
                    <div class="product-category">${categoryName}</div>
                    <div class="product-name">${product.name}</div>
                    <div class="product-price">$${product.price}</div>
                    <button class="add-to-cart" data-id="${product.id}">Добавить в корзину</button>
                </div>
            `;
            
            // Обработчик добавления в корзину
            const addToCartBtn = card.querySelector('.add-to-cart');
            addToCartBtn.addEventListener('click', function() {
                addToCart(product.id);
            });
            
            return card;
        }

        // Добавление товара в корзину
        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            
            // Проверяем, есть ли товар уже в корзине
            const existingItem = cart.find(item => item.id === productId);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({
                    id: product.id,
                    name: product.name,
                    category: product.category,
                    price: product.price,
                    icon: product.icon,
                    quantity: 1
                });
            }
            
            // Сохраняем корзину в localStorage
            localStorage.setItem('rate-cart', JSON.stringify(cart));
            
            // Обновляем отображение
            updateCartCount();
            updateCartDisplay();
            
            // Показываем уведомление
            showNotification(`Товар "${product.name}" добавлен в корзину`);
        }

        // Обновление счетчика корзины
        function updateCartCount() {
            const totalItems = cart.reduce((total, item) => total + item.quantity, 0);
            cartCount.textContent = totalItems;
            
            if (totalItems > 0) {
                cartCount.style.display = 'flex';
            } else {
                cartCount.style.display = 'none';
            }
        }

        // Обновление отображения корзины
        function updateCartDisplay() {
            cartItemsContainer.innerHTML = '';
            
            if (cart.length === 0) {
                cartEmpty.style.display = 'block';
                cartTotal.style.display = 'none';
                checkoutBtn.style.display = 'none';
                return;
            }
            
            cartEmpty.style.display = 'none';
            
            let totalPrice = 0;
            
            cart.forEach(item => {
                const itemTotal = item.price * item.quantity;
                totalPrice += itemTotal;
                
                // Определяем название категории для отображения
                let categoryName = '';
                switch(item.category) {
                    case 'jeans': categoryName = 'Джинсы'; break;
                    case 'hoodie': categoryName = 'Худи'; break;
                    case 'tshirt': categoryName = 'Футболки'; break;
                }
                
                const cartItem = document.createElement('div');
                cartItem.className = 'cart-item';
                cartItem.innerHTML = `
                    <div class="cart-item-image">
                        <i class="${item.icon}"></i>
                    </div>
                    <div class="cart-item-info">
                        <div class="cart-item-name">${item.name}</div>
                        <div class="cart-item-category">${categoryName}</div>
                        <div class="cart-item-price">$${item.price}</div>
                        <div class="cart-item-actions">
                            <button class="quantity-btn decrease-quantity" data-id="${item.id}">-</button>
                            <span class="cart-item-quantity">${item.quantity}</span>
                            <button class="quantity-btn increase-quantity" data-id="${item.id}">+</button>
                            <button class="remove-item" data-id="${item.id}">Удалить</button>
                        </div>
                    </div>
                `;
                
                cartItemsContainer.appendChild(cartItem);
            });
            
            // Обновляем общую сумму
            totalPriceElement.textContent = `$${totalPrice}`;
            cartTotal.style.display = 'flex';
            checkoutBtn.style.display = 'block';
            
            // Добавляем обработчики для кнопок в корзине
            document.querySelectorAll('.decrease-quantity').forEach(button => {
                button.addEventListener('click', function() {
                    const id = parseInt(this.getAttribute('data-id'));
                    updateQuantity(id, -1);
                });
            });
            
            document.querySelectorAll('.increase-quantity').forEach(button => {
                button.addEventListener('click', function() {
                    const id = parseInt(this.getAttribute('data-id'));
                    updateQuantity(id, 1);
                });
            });
            
            document.querySelectorAll('.remove-item').forEach(button => {
                button.addEventListener('click', function() {
                    const id = parseInt(this.getAttribute('data-id'));
                    removeFromCart(id);
                });
            });
        }

        // Изменение количества товара
        function updateQuantity(productId, change) {
            const itemIndex = cart.findIndex(item => item.id === productId);
            
            if (itemIndex !== -1) {
                cart[itemIndex].quantity += change;
                
                // Если количество стало 0 или меньше, удаляем товар
                if (cart[itemIndex].quantity <= 0) {
                    cart.splice(itemIndex, 1);
                }
                
                // Сохраняем корзину в localStorage
                localStorage.setItem('rate-cart', JSON.stringify(cart));
                
                // Обновляем отображение
                updateCartCount();
                updateCartDisplay();
            }
        }

        // Удаление товара из корзины
        function removeFromCart(productId) {
            cart = cart.filter(item => item.id !== productId);
            
            // Сохраняем корзину в localStorage
            localStorage.setItem('rate-cart', JSON.stringify(cart));
            
            // Обновляем отображение
            updateCartCount();
            updateCartDisplay();
            
            // Показываем уведомление
            showNotification('Товар удален из корзины');
        }

        // Показать уведомление
        function showNotification(message) {
            // Создаем элемент уведомления
            const notification = document.createElement('div');
            notification.textContent = message;
            notification.style.cssText = `
                position: fixed;
                bottom: 20px;
                right: 20px;
                background-color: var(--primary);
                color: var(--secondary);
                padding: 15px 20px;
                border-radius: 5px;
                z-index: 1001;
                font-weight: 600;
                box-shadow: 0 4px 12px rgba(0,0,0,0.2);
                animation: slideIn 0.3s ease-out;
            `;
            
            document.body.appendChild(notification);
            
            // Удаляем уведомление через 3 секунды
            setTimeout(() => {
                notification.style.animation = 'slideOut 0.3s ease-out';
                setTimeout(() => {
                    document.body.removeChild(notification);
                }, 300);
            }, 3000);
        }

        // Открытие/закрытие корзины
        cartIcon.addEventListener('click', function() {
            cartOverlay.style.display = 'flex';
        });

        closeCart.addEventListener('click', function() {
            cartOverlay.style.display = 'none';
        });

        // Закрытие корзины при клике на оверлей
        cartOverlay.addEventListener('click', function(e) {
            if (e.target === cartOverlay) {
                cartOverlay.style.display = 'none';
            }
        });

        // Оформление заказа
        checkoutBtn.addEventListener('click', function() {
            if (cart.length === 0) return;
            
            const totalPrice = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
            alert(`Заказ оформлен! Сумма заказа: $${totalPrice}\n\nСпасибо за покупку в магазине RATE!`);
            
            // Очищаем корзину после оформления заказа
            cart = [];
            localStorage.setItem('rate-cart', JSON.stringify(cart));
            
            // Обновляем отображение
            updateCartCount();
            updateCartDisplay();
            cartOverlay.style.display = 'none';
        });

        // Мобильное меню
        mobileMenuBtn.addEventListener('click', () => {
            navMenu.classList.toggle('active');
        });

        // Плавная прокрутка
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 100,
                        behavior: 'smooth'
                    });
                    
                    // Закрытие мобильного меню после клика
                    navMenu.classList.remove('active');
                }
            });
        });

        // Подписка на рассылку
        document.getElementById('subscribe-btn').addEventListener('click', function() {
            const email = document.getElementById('newsletter-email').value;
            
            if (email && email.includes('@')) {
                showNotification('Спасибо за подписку!');
                document.getElementById('newsletter-email').value = '';
            } else {
                showNotification('Пожалуйста, введите корректный email');
            }
        });

        // Добавляем стили для анимации уведомлений
        const style = document.createElement('style');
        style.textContent = `
            @keyframes slideIn {
                from {
                    transform: translateX(100%);
                    opacity: 0;
                }
                to {
                    transform: translateX(0);
                    opacity: 1;
                }
            }
            
            @keyframes slideOut {
                from {
                    transform: translateX(0);
                    opacity: 1;
                }
                to {
                    transform: translateX(100%);
                    opacity: 0;
                }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
