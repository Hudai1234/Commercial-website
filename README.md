# Ex02 Commercial Website
## Date: 05-12-26

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
## index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GlowUp | Beauty & Skincare</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Navigation Bar -->
    <header>
        <div class="logo">🌸 GlowUp</div>

        <nav>
            <a href="#home">Home</a>
            <a href="#products">Products</a>
            <a href="#categories">Categories</a>
            <a href="#about">About Us</a>
            <a href="#contact">Contact</a>
        </nav>

        <a href="#products" class="header-btn">Shop Now</a>
    </header>

    <!-- Home Section -->
    <section class="hero" id="home">

        <div class="hero-content">

            <span class="tag">WELCOME TO GLOWUP</span>

            <h1>Glow Naturally,<br>Shine Beautifully</h1>

            <p>
                Discover the beauty of healthy skin.
                Explore our amazing skincare and beauty
                collection made to bring out your natural glow.
            </p>

            <div class="hero-buttons">
                <a href="#products" class="primary-btn">Shop Now</a>
                <a href="#about" class="secondary-btn">Learn More</a>
            </div>

            <div class="features">
                <div>
                    <h3>100+</h3>
                    <p>Beauty Products</p>
                </div>

                <div>
                    <h3>10K+</h3>
                    <p>Happy Customers</p>
                </div>

                <div>
                    <h3>100%</h3>
                    <p>Self Care</p>
                </div>
            </div>

        </div>

        <div class="hero-image">
            <img src="https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=900"
                 alt="Skincare products">
        </div>

    </section>

    <!-- Categories Section -->
    <section class="categories" id="categories">

        <div class="section-heading">
            <span class="tag">EXPLORE OUR COLLECTION</span>
            <h2>Beauty Categories</h2>
            <p>Everything you need for your daily beauty routine.</p>
        </div>

        <div class="category-container">

            <div class="category-card">
                <img src="https://images.unsplash.com/photo-1556229010-6c3f2c9ca5f8?w=500"
                     alt="Face care">
                <h3>Face Care</h3>
                <p>Care for your beautiful skin.</p>
            </div>

            <div class="category-card">
                <img src="https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=500"
                     alt="Skin care">
                <h3>Skin Care</h3>
                <p>Healthy skin starts with care.</p>
            </div>

            <div class="category-card">
                <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=500"
                     alt="Makeup">
                <h3>Makeup</h3>
                <p>Express your unique beauty.</p>
            </div>

        </div>

    </section>

    <!-- Products Section -->
    <section class="products-section" id="products">

        <div class="section-heading">
            <span class="tag">OUR BEST COLLECTION</span>
            <h2>Popular Beauty Products</h2>
            <p>Choose your favourites and glow every day.</p>
        </div>

        <div class="product-container">

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=500"
                     alt="Face Serum">
                <span class="product-tag">Popular</span>
                <h3>Vitamin C Serum</h3>
                <p>For a fresh and glowing look.</p>
                <div class="product-bottom">
                    <h4>₹299</h4>
                    <button>Buy Now</button>
                </div>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1556229010-6c3f2c9ca5f8?w=500"
                     alt="Face Cream">
                <span class="product-tag">Best Seller</span>
                <h3>Moisturizing Cream</h3>
                <p>Keeps your skin soft and smooth.</p>
                <div class="product-bottom">
                    <h4>₹249</h4>
                    <button>Buy Now</button>
                </div>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=500"
                     alt="Face Cleanser">
                <span class="product-tag">New</span>
                <h3>Gentle Face Wash</h3>
                <p>Refresh your skin every morning.</p>
                <div class="product-bottom">
                    <h4>₹199</h4>
                    <button>Buy Now</button>
                </div>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1601049541289-9b1b7bbbfe19?w=500"
                     alt="Body Lotion">
                <span class="product-tag">Favourite</span>
                <h3>Body Lotion</h3>
                <p>Daily hydration for soft skin.</p>
                <div class="product-bottom">
                    <h4>₹349</h4>
                    <button>Buy Now</button>
                </div>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=500"
                     alt="Makeup kit">
                <span class="product-tag">Trending</span>
                <h3>Beauty Makeup Kit</h3>
                <p>Your everyday beauty essentials.</p>
                <div class="product-bottom">
                    <h4>₹499</h4>
                    <button>Buy Now</button>
                </div>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1608571423902-eed4a5ad8108?w=500"
                     alt="Beauty oil">
                <span class="product-tag">Special</span>
                <h3>Beauty Hair Oil</h3>
                <p>Care for healthy-looking hair.</p>
                <div class="product-bottom">
                    <h4>₹279</h4>
                    <button>Buy Now</button>
                </div>
            </div>

        </div>

    </section>

    <!-- About Section -->
    <section class="about-section" id="about">

        <div class="about-image">
            <img src="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?w=800"
                 alt="Beauty skincare care">
        </div>

        <div class="about-content">

            <span class="tag">ABOUT GLOWUP</span>

            <h2>Beauty Begins<br>With Self Care</h2>

            <p>
                At GlowUp, we believe that every person
                deserves to feel confident and beautiful.
                Our goal is to make beauty and skincare
                simple, enjoyable and accessible.
            </p>

            <p>
                Discover products that make your daily
                skincare routine more special.
            </p>

            <a href="#products" class="primary-btn">
                Explore Products
            </a>

        </div>

    </section>

    <!-- Contact Section -->
    <section class="contact-section" id="contact">

        <div class="section-heading">
            <span class="tag">GET IN TOUCH</span>
            <h2>Contact Us</h2>
            <p>We would love to hear from you!</p>
        </div>

        <div class="contact-container">

            <div class="contact-card">
                <h3>👩 Website Developer</h3>
                <p>Your Name</p>
            </div>

            <div class="contact-card">
                <h3>📞 Phone</h3>
                <p>+91 9876543210</p>
            </div>

            <div class="contact-card">
                <h3>✉ Email</h3>
                <p>glowup@example.com</p>
            </div>

        </div>

    </section>

    <!-- Footer -->
    <footer>

        <div class="footer-content">

            <div>
                <h2>🌸 GlowUp</h2>
                <p>Love yourself. Glow every day.</p>
            </div>

            <div>
                <h3>Quick Links</h3>
                <a href="#home">Home</a>
                <a href="#products">Products</a>
                <a href="#categories">Categories</a>
                <a href="#about">About Us</a>
                <a href="#contact">Contact</a>
            </div>

            <div>
                <h3>Contact Details</h3>
                <p>+91 9876543210</p>
                <p>glowup@example.com</p>
            </div>

        </div>

        <div class="copyright">
            <p>© 2026 GlowUp. All Rights Reserved.</p>
            <p>Designed with Love 💗</p>
        </div>

    </footer>

</body>
</html>


```



## style.css

```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 80px;
}

body {
    font-family: Arial, sans-serif;
    background: #fff8f8;
    color: #392b32;
}

/* Navigation */

header {
    background: white;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
}

.logo {
    font-size: 28px;
    font-weight: bold;
    color: #d45d83;
}

nav {
    display: flex;
    gap: 22px;
    flex-wrap: wrap;
}

nav a {
    text-decoration: none;
    color: #392b32;
    font-weight: bold;
    transition: 0.3s;
}

nav a:hover {
    color: #d45d83;
}

.header-btn {
    text-decoration: none;
    background: #d45d83;
    color: white;
    padding: 12px 22px;
    border-radius: 25px;
}

/* Hero Section */

.hero {
    width: 90%;
    min-height: 500px;
    margin: 25px auto;
    padding: 50px;
    background: #fce5ed;
    border-radius: 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 40px;
    flex-wrap: wrap;
}

.hero-content {
    flex: 1;
    min-width: 280px;
}

.tag {
    color: #d45d83;
    font-size: 13px;
    font-weight: bold;
    letter-spacing: 2px;
}

.hero h1 {
    font-size: 45px;
    line-height: 1.2;
    margin: 25px 0;
}

.hero-content > p {
    color: #796a71;
    line-height: 1.8;
    max-width: 450px;
    margin-bottom: 25px;
}

.hero-buttons {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
}

.primary-btn,
.secondary-btn {
    display: inline-block;
    padding: 13px 25px;
    border-radius: 8px;
    text-decoration: none;
    transition: 0.3s;
}

.primary-btn {
    background: #d45d83;
    color: white;
}

.secondary-btn {
    border: 1px solid #d45d83;
    color: #d45d83;
}

.primary-btn:hover {
    background: #ad3d65;
}

.secondary-btn:hover {
    background: #f8d1df;
}

/* Hero Image */

.hero-image {
    flex: 1;
    min-width: 280px;
    display: flex;
    justify-content: center;
}

.hero-image img {
    width: 100%;
    max-width: 430px;
    height: 380px;
    object-fit: cover;
    border-radius: 50%;
    border: 8px solid white;
}

/* Statistics */

.features {
    display: flex;
    gap: 35px;
    margin-top: 40px;
    flex-wrap: wrap;
}

.features h3 {
    color: #d45d83;
    margin-bottom: 8px;
}

.features p {
    font-size: 12px;
    color: #796a71;
}

/* Section Heading */

.section-heading {
    text-align: center;
    margin-bottom: 40px;
}

.section-heading h2 {
    font-size: 35px;
    margin: 15px 0;
}

.section-heading p {
    color: #796a71;
}

/* Categories */

.categories {
    padding: 70px 7%;
}

.category-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.category-card {
    background: white;
    width: 300px;
    padding: 15px;
    border-radius: 15px;
    text-align: center;
    box-shadow: 0 5px 20px rgba(100, 40, 60, 0.10);
    transition: 0.3s;
}

.category-card:hover {
    transform: translateY(-8px);
}

.category-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    border-radius: 10px;
}

.category-card h3 {
    margin: 15px 0 8px;
}

.category-card p {
    color: #796a71;
    font-size: 13px;
}

/* Products */

.products-section {
    padding: 70px 7%;
    background: #fcecf1;
}

.product-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.product-card {
    background: white;
    width: 250px;
    padding: 15px;
    border-radius: 15px;
    box-shadow: 0 5px 20px rgba(100, 40, 60, 0.10);
    position: relative;
    transition: 0.3s;
}

.product-card:hover {
    transform: translateY(-8px);
}

.product-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 10px;
}

.product-tag {
    display: inline-block;
    background: #fce5ed;
    color: #d45d83;
    padding: 5px 10px;
    font-size: 11px;
    border-radius: 20px;
    margin-top: 12px;
}

.product-card h3 {
    margin: 12px 0;
}

.product-card p {
    font-size: 13px;
    color: #796a71;
    min-height: 35px;
}

.product-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 15px;
}

.product-bottom h4 {
    color: #d45d83;
    font-size: 20px;
}

.product-card button {
    background: #d45d83;
    color: white;
    border: none;
    padding: 10px 15px;
    border-radius: 7px;
    cursor: pointer;
}

.product-card button:hover {
    background: #ad3d65;
}

/* About Section */

.about-section {
    background: #fff1f5;
    padding: 70px 8%;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 50px;
    flex-wrap: wrap;
}

.about-image {
    flex: 1;
    min-width: 280px;
}

.about-image img {
    width: 100%;
    max-width: 450px;
    height: 350px;
    object-fit: cover;
    border-radius: 20px;
}

.about-content {
    flex: 1;
    min-width: 280px;
}

.about-content h2 {
    font-size: 40px;
    margin: 20px 0;
}

.about-content p {
    line-height: 1.8;
    color: #796a71;
    margin-bottom: 20px;
}

/* Contact Section */

.contact-section {
    padding: 70px 7%;
}

.contact-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.contact-card {
    background: white;
    padding: 30px;
    width: 280px;
    text-align: center;
    border-radius: 15px;
    box-shadow: 0 4px 15px rgba(100, 40, 60, 0.10);
}

.contact-card h3 {
    color: #d45d83;
    margin-bottom: 15px;
}

.contact-card p {
    color: #796a71;
    overflow-wrap: anywhere;
}

/* Footer */

footer {
    background: #492d3a;
    color: white;
    padding: 45px 7% 20px;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    gap: 30px;
    flex-wrap: wrap;
}

.footer-content h2 {
    color: #ffb6cc;
    margin-bottom: 15px;
}

.footer-content h3 {
    margin-bottom: 15px;
}

.footer-content p {
    color: #f0dce4;
    margin-bottom: 10px;
}

.footer-content a {
    display: block;
    text-decoration: none;
    color: #f0dce4;
    margin-bottom: 10px;
}

.footer-content a:hover {
    color: #ffb6cc;
}

.copyright {
    border-top: 1px solid #755365;
    text-align: center;
    padding-top: 20px;
    margin-top: 30px;
    color: #f0dce4;
    line-height: 1.8;
}

/* Responsive Design */

@media (max-width: 768px) {

    header {
        flex-direction: column;
        text-align: center;
    }

    nav {
        justify-content: center;
        gap: 15px;
    }

    .hero {
        padding: 30px 20px;
        text-align: center;
    }

    .hero h1 {
        font-size: 32px;
    }

    .hero-content > p {
        margin-left: auto;
        margin-right: auto;
    }

    .hero-buttons {
        justify-content: center;
    }

    .hero-image img {
        height: 280px;
    }

    .features {
        justify-content: center;
    }

    .category-card,
    .product-card {
        width: 100%;
        max-width: 320px;
    }

    .about-section {
        text-align: center;
    }

    .footer-content {
        flex-direction: column;
        text-align: center;
    }
}
```

## OUTPUT
![alt text](image1.png)
![alt text](image2.png)
![alt text](image3.png)
![alt text](image4.png)

## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.