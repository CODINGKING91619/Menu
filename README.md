<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Restaurant Menu</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px 0;
        }

        .container {
            max-width: 480px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }

        .header {
            background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
            padding: 30px 20px;
            text-align: center;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: pulse 3s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.1); opacity: 0.8; }
        }

        .logo {
            width: 80px;
            height: 80px;
            background: white;
            border-radius: 50%;
            margin: 0 auto 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.2);
            position: relative;
            z-index: 1;
        }

        .restaurant-name {
            font-size: 28px;
            font-weight: bold;
            margin-bottom: 5px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .restaurant-tagline {
            font-size: 14px;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .search-section {
            position: sticky;
            top: 0;
            background: white;
            padding: 12px 20px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            z-index: 101;
        }

        .search-box {
            width: 100%;
            padding: 10px 18px;
            border: 2px solid #e0e0e0;
            border-radius: 25px;
            font-size: 14px;
            transition: all 0.3s ease;
            background: #f8f9fa;
        }

        .search-box:focus {
            outline: none;
            border-color: #ff6b6b;
            background: white;
            box-shadow: 0 4px 12px rgba(255,107,107,0.2);
        }

        .search-box::placeholder {
            color: #999;
        }

        .filter-section {
            position: sticky;
            top: 65px;
            background: white;
            padding: 12px 20px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            z-index: 100;
            display: flex;
            gap: 10px;
            overflow-x: auto;
            scroll-behavior: smooth;
        }

        .filter-section::-webkit-scrollbar {
            height: 4px;
        }

        .filter-section::-webkit-scrollbar-track {
            background: #f1f1f1;
        }

        .filter-section::-webkit-scrollbar-thumb {
            background: #ff6b6b;
            border-radius: 4px;
        }

        .filter-btn {
            padding: 10px 18px;
            border: 2px solid #e0e0e0;
            background: white;
            border-radius: 25px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            white-space: nowrap;
            display: flex;
            align-items: center;
            gap: 6px;
            flex-shrink: 0;
        }

        .filter-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        .filter-btn.active {
            background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
            color: white;
            border-color: #ff6b6b;
        }

        .filter-btn .emoji {
            font-size: 16px;
        }

        .filter-count {
            background: rgba(0,0,0,0.1);
            padding: 2px 6px;
            border-radius: 10px;
            font-size: 11px;
            margin-left: 4px;
        }

        .active .filter-count {
            background: rgba(255,255,255,0.3);
        }

        .no-results {
            text-align: center;
            padding: 60px 20px;
            color: #999;
            display: none;
        }

        .no-results.show {
            display: block;
        }

        .no-results-icon {
            font-size: 60px;
            margin-bottom: 15px;
        }

        .no-results-text {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .no-results-hint {
            font-size: 14px;
            color: #bbb;
        }

        .menu-item.hidden {
            display: none;
        }

        .menu-section {
            padding: 20px;
        }

        .section-title {
            font-size: 22px;
            font-weight: bold;
            color: #333;
            margin: 25px 0 15px 0;
            padding-bottom: 10px;
            border-bottom: 3px solid #ff6b6b;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .category-divider {
            width: 100%;
            height: 2px;
            background: linear-gradient(90deg, transparent, #ddd, transparent);
            margin: 30px 0 20px 0;
        }

        .menu-item {
            display: flex;
            gap: 15px;
            padding: 15px;
            margin-bottom: 15px;
            background: #f8f9fa;
            border-radius: 15px;
            transition: all 0.3s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .menu-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            background: #fff;
        }

        .item-image {
            width: 120px;
            height: 120px;
            border-radius: 12px;
            object-fit: cover;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            flex-shrink: 0;
        }

        .item-details {
            flex: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .item-header {
            display: flex;
            justify-content: space-between;
            align-items: start;
            gap: 10px;
        }

        .item-name {
            font-size: 18px;
            font-weight: 600;
            color: #2d3436;
            margin-bottom: 8px;
        }

        .veg-badge {
            width: 18px;
            height: 18px;
            border: 2px solid #22a447;
            border-radius: 3px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .veg-badge::after {
            content: '';
            width: 8px;
            height: 8px;
            background: #22a447;
            border-radius: 50%;
        }

        .non-veg-badge {
            width: 18px;
            height: 18px;
            border: 2px solid #e74c3c;
            border-radius: 3px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .non-veg-badge::after {
            content: '';
            width: 8px;
            height: 8px;
            background: #e74c3c;
            border-radius: 50%;
        }

        .egg-badge {
            width: 18px;
            height: 18px;
            border: 2px solid #f39c12;
            border-radius: 3px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .egg-badge::after {
            content: '';
            width: 8px;
            height: 8px;
            background: #f39c12;
            border-radius: 50%;
        }

        .item-description {
            font-size: 13px;
            color: #636e72;
            line-height: 1.5;
            margin-bottom: 10px;
        }

        .size-options {
            display: flex;
            gap: 8px;
            margin: 10px 0;
            flex-wrap: wrap;
        }

        .size-option {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 6px 12px;
            background: white;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
            min-width: 70px;
        }

        .size-option:hover {
            border-color: #ff6b6b;
            background: #fff5f5;
            transform: scale(1.05);
        }

        .size-label {
            font-size: 10px;
            color: #666;
            text-transform: uppercase;
            font-weight: 600;
            margin-bottom: 2px;
        }

        .size-price {
            font-size: 14px;
            font-weight: bold;
            color: #ff6b6b;
        }

        .item-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
        }

        .item-price {
            font-size: 20px;
            font-weight: bold;
            color: #ff6b6b;
        }

        .add-btn {
            background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
            color: white;
            border: none;
            padding: 8px 20px;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 14px;
        }

        .add-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(255,107,107,0.4);
        }

        .add-btn:active {
            transform: scale(0.98);
        }

        .discount-badge {
            position: absolute;
            top: 10px;
            right: 10px;
            background: #22a447;
            color: white;
            padding: 4px 10px;
            border-radius: 5px;
            font-size: 12px;
            font-weight: 600;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .footer {
            background: #2d3436;
            color: white;
            text-align: center;
            padding: 20px;
            font-size: 12px;
        }

        .footer-note {
            margin-bottom: 10px;
            opacity: 0.8;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 10px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 5px;
        }

        @media (max-width: 500px) {
            .container {
                border-radius: 0;
                margin: 0;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="logo">🍽️</div>
            <div class="restaurant-name">Delicious Bites</div>
            <div class="restaurant-tagline">Fresh Food, Great Vibes</div>
        </div>

        <!-- SEARCH BAR -->
        <div class="search-section">
            <input type="text" class="search-box" placeholder="🔍 Search for dishes, cuisine, ingredients..." id="searchBox">
        </div>

        <!-- FILTER BUTTONS -->
        <div class="filter-section">
            <button class="filter-btn active" data-filter="all">
                <span class="emoji">🍴</span>
                <span>All</span>
            </button>
            <button class="filter-btn" data-filter="veg">
                <span class="emoji">🌱</span>
                <span>Veg</span>
            </button>
            <button class="filter-btn" data-filter="non-veg">
                <span class="emoji">🍗</span>
                <span>Non-Veg</span>
            </button>
            <button class="filter-btn" data-filter="beverages">
                <span class="emoji">🥤</span>
                <span>Drinks</span>
            </button>
            <button class="filter-btn" data-filter="desserts">
                <span class="emoji">🍰</span>
                <span>Desserts</span>
            </button>
        </div>

        <div class="menu-section">
            <!-- NO RESULTS MESSAGE -->
            <div class="no-results" id="noResults">
                <div class="no-results-icon">😔</div>
                <div class="no-results-text">No dishes found</div>
                <div class="no-results-hint">Try searching for something else</div>
            </div>

            <!-- VEGETARIAN SECTION -->
            <div class="section-title">🌱 Vegetarian Delights</div>

            <!-- Pizza with Size Options -->
            <div class="menu-item" data-category="veg">
                <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=400&h=400&fit=crop" alt="Margherita Pizza" class="item-image">
                <div class="item-details">
                    <div>
                        <div class="item-header">
                            <div class="item-name">Margherita Pizza</div>
                            <div class="veg-badge"></div>
                        </div>
                        <div class="item-description">
                            Fresh mozzarella, tomato sauce, basil leaves on a crispy thin crust. A classic Italian favorite!
                        </div>
                        <div class="size-options">
                            <div class="size-option">
                                <span class="size-label">Regular</span>
                                <span class="size-price">₹199</span>
                            </div>
                            <div class="size-option">
                                <span class="size-label">Medium</span>
                                <span class="size-price">₹299</span>
                            </div>
                            <div class="size-option">
                                <span class="size-label">Large</span>
                                <span class="size-price">₹399</span>
                            </div>
                        </div>
                    </div>
                    <div class="item-footer">
                        <div class="item-price">From ₹199</div>
                        <button class="add-btn">ADD</button>
                    </div>
                </div>
                <div class="discount-badge">20% OFF</div>
            </div>

            <!-- Pasta - Single Price -->
            <div class="menu-item" data-category="veg">
                <img src="https://images.unsplash.com/photo-1563379926898-05f4575a45d8?w=400&h=400&fit=crop" alt="Pasta" class="item-image">
                <div class="item-details">
                    <div>
                        <div class="item-header">
                            <div class="item-name">Creamy Alfredo Pasta</div>
                            <div class="veg-badge"></div>
                        </div>
                        <div class="item-description">
                            Perfectly cooked fettuccine in rich creamy Alfredo sauce with parmesan and herbs.
                        </div>
                    </div>
                    <div class="item-footer">
                        <div class="item-price">₹279</div>
                        <button class="add-btn">ADD</button>
                    </div>
                </div>
                <div class="discount-badge">15% OFF</div>
            </div>

            <!-- Paneer Tikka -->
            <div class="menu-item" data-category="veg">
                <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=400&h=400&fit=crop" alt="Paneer Tikka" class="item-image">
                <div class="item-details">
                    <div>
                        <div class="item-header">
                            <div class="item-name">Paneer Tikka</div>
                            <div class="veg-badge"></div>
                        </div>
                        <div class="item-description">
                            Marinated cottage cheese cubes grilled to perfection with bell peppers and onions.
                        </div>
                    </div>
                    <div class="item-footer">
                        <div class="item-price">₹249</div>
                        <button class="add-btn">ADD</button>
                    </div>
                </div>
            </div>

            <!-- CATEGORY DIVIDER -->
            <div class="category-divider"></div>

            <!-- NON-VEGETARIAN SECTION -->
            <div class="section-title">🍗 Non-Vegetarian Specials</div>

            <!-- Chicken Burger -->
            <div class="menu-item" data-category="non-veg">
                <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=400&h=400&fit=crop" alt="Chicken Burger" class="item-image">
                <div class="item-details">
                    <div>
                        <div class="item-header">
                            <div class="item-name">Grilled Chicken Burger</div>
                            <div class="non-veg-badge"></div>
                        </div>
                        <div class="item-description">
                            Juicy grilled chicken patty with lettuce, tomatoes, cheese, and special sauce in a toasted bun.
                        </div>
                    </div>
                    <div class="item-footer">
                        <div class="item-price">₹249</div>
                        <button class="add-btn">ADD</button>
                    </div>
                </div>
            </div>

            <!-- Chicken Biryani with Sizes -->
            <div class="menu-item" data-category="non-veg">
                <img src="https://images.unsplash.com/photo-1563379091339-03b21ab4a4f8?w=400&h=400&fit=crop" alt="Chicken Biryani" class="item-image">
                <div class="item-details">
                    <div>
                        <div class="item-header">
                            <div class="item-name">Hyderabadi Chicken Biryani</div>
                            <div class="non-veg-badge"></div>
                        </div>
                        <div class="item-description">
                            Aromatic basmati rice cooked with tender chicken pieces and authentic Hyderabadi spices.
                        </div>
                        <div class="size-options">
                            <div class="size-option">
                                <span class="size-label">Half</span>
                                <span class="size-price">₹199</span>
                            </div>
                            <div class="size-option">
                                <span class="size-label">Full</span>
                                <span class="size-price">₹349</span>
                            </div>
                        </div>
                    </div>
                    <div class="item-footer">
                        <div class="item-price">From ₹199</div>
                        <button class="add-btn">ADD</button>
                    </div>
                </div>
            </div>

            <!-- CATEGORY DIVIDER -->
            <div class="category-divider"></div>

            <!-- BEVERAGES SECTION -->
            <div class="section-title">🥤 Beverages</div>

            <!-- Fresh Juice with Sizes -->
            <div class="menu-item" data-category="beverages">
                <img src="https://images.unsplash.com/photo-1600271886742-f049cd451bba?w=400&h=400&fit=crop" alt="Fresh Juice" class="item-image">
                <div class="item-details">
                    <div>
                        <div class="item-header">
                            <div class="item-name">Fresh Orange Juice</div>
                            <div class="veg-badge"></div>
                        </div>
                        <div class="item-description">
                            Freshly squeezed orange juice, no added sugar or preservatives. Pure and refreshing!
                        </div>
                        <div class="size-options">
                            <div class="size-option">
                                <span class="size-label">Small</span>
                                <span class="size-price">₹79</span>
                            </div>
                            <div class="size-option">
                                <span class="size-label">Large</span>
                                <span class="size-price">₹129</span>
                            </div>
                        </div>
                    </div>
                    <div class="item-footer">
                        <div class="item-price">From ₹79</div>
                        <button class="add-btn">ADD</button>
                    </div>
                </div>
            </div>

            <!-- Cold Coffee -->
            <div class="menu-item" data-category="beverages">
                <img src="https://images.unsplash.com/photo-1517487881594-2787fef5ebf7?w=400&h=400&fit=crop" alt="Cold Coffee" class="item-image">
                <div class="item-details">
                    <div>
                        <div class="item-header">
                            <div class="item-name">Cold Coffee</div>
                            <div class="veg-badge"></div>
                        </div>
                        <div class="item-description">
                            Chilled coffee blended with milk, ice cream, and topped with chocolate sauce.
                        </div>
                    </div>
                    <div class="item-footer">
                        <div class="item-price">₹149</div>
                        <button class="add-btn">ADD</button>
                    </div>
                </div>
            </div>

            <!-- CATEGORY DIVIDER -->
            <div class="category-divider"></div>

            <!-- DESSERTS SECTION -->
            <div class="section-title">🍰 Desserts</div>

            <!-- Chocolate Brownie -->
            <div class="menu-item" data-category="desserts">
                <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?w=400&h=400&fit=crop" alt="Brownie" class="item-image">
                <div class="item-details">
                    <div>
                        <div class="item-header">
                            <div class="item-name">Chocolate Fudge Brownie</div>
                            <div class="egg-badge"></div>
                        </div>
                        <div class="item-description">
                            Warm, gooey chocolate brownie served with vanilla ice cream and chocolate drizzle.
                        </div>
                    </div>
                    <div class="item-footer">
                        <div class="item-price">₹179</div>
                        <button class="add-btn">ADD</button>
                    </div>
                </div>
            </div>

            <!-- Add more menu items below this line -->
        </div>

        <div class="footer">
            <div class="footer-note">
                ⭐ Thank you for choosing us! ⭐
            </div>
            <div class="contact-info">
                <div class="contact-item">📞 +91-XXXXXXXXXX</div>
                <div class="contact-item">📍 Your Location</div>
            </div>
        </div>
    </div>

    <script>
        // SEARCH AND FILTER FUNCTIONALITY
        const searchBox = document.getElementById('searchBox');
        const filterBtns = document.querySelectorAll('.filter-btn');
        const menuItems = document.querySelectorAll('.menu-item');
        const sectionTitles = document.querySelectorAll('.section-title');
        const categoryDividers = document.querySelectorAll('.category-divider');
        const noResults = document.getElementById('noResults');

        let currentFilter = 'all';
        let currentSearch = '';

        // Filter and search items
        function filterItems() {
            let visibleCount = 0;

            menuItems.forEach(item => {
                const itemCategory = item.getAttribute('data-category');
                const itemName = item.querySelector('.item-name').textContent.toLowerCase();
                const itemDesc = item.querySelector('.item-description').textContent.toLowerCase();
                
                const matchesFilter = currentFilter === 'all' || itemCategory === currentFilter;
                const matchesSearch = currentSearch === '' || 
                                     itemName.includes(currentSearch) || 
                                     itemDesc.includes(currentSearch);

                if (matchesFilter && matchesSearch) {
                    item.classList.remove('hidden');
                    visibleCount++;
                } else {
                    item.classList.add('hidden');
                }
            });

            // Show/hide section titles and dividers
            if (currentFilter === 'all' && currentSearch === '') {
                sectionTitles.forEach(title => title.style.display = 'flex');
                categoryDividers.forEach(divider => divider.style.display = 'block');
            } else {
                sectionTitles.forEach(title => title.style.display = 'none');
                categoryDividers.forEach(divider => divider.style.display = 'none');
            }

            // Show/hide no results message
            if (visibleCount === 0) {
                noResults.classList.add('show');
            } else {
                noResults.classList.remove('show');
            }
        }

        // Search box functionality
        searchBox.addEventListener('input', function() {
            currentSearch = this.value.toLowerCase().trim();
            filterItems();
        });

        // Filter button functionality
        filterBtns.forEach(btn => {
            btn.addEventListener('click', function() {
                // Remove active class from all buttons
                filterBtns.forEach(b => b.classList.remove('active'));
                
                // Add active class to clicked button
                this.classList.add('active');
                
                // Update current filter
                currentFilter = this.getAttribute('data-filter');
                
                // Apply filter
                filterItems();
            });
        });

        // Add interactive functionality
        document.querySelectorAll('.add-btn').forEach(btn => {
            btn.addEventListener('click', function(e) {
                e.stopPropagation();
                const itemName = this.closest('.menu-item').querySelector('.item-name').textContent;
                this.textContent = 'ADDED ✓';
                this.style.background = '#22a447';
                
                setTimeout(() => {
                    this.textContent = 'ADD';
                    this.style.background = 'linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%)';
                }, 1500);
            });
        });

        // Size option selection
        document.querySelectorAll('.size-option').forEach(option => {
            option.addEventListener('click', function(e) {
                e.stopPropagation();
                
                // Remove selection from siblings
                const siblings = this.parentElement.querySelectorAll('.size-option');
                siblings.forEach(sib => {
                    sib.style.borderColor = '#e0e0e0';
                    sib.style.background = 'white';
                });
                
                // Highlight selected
                this.style.borderColor = '#ff6b6b';
                this.style.background = '#fff5f5';
            });
        });

        // Smooth scroll on menu item click
        document.querySelectorAll('.menu-item').forEach(item => {
            item.addEventListener('click', function() {
                this.style.background = '#fff';
                setTimeout(() => {
                    this.style.background = '#f8f9fa';
                }, 200);
            });
        });
    </script>
</body>
</html># Menu
