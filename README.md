# Kadlux-exclusive.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kadlux Clothing | Premium Streetwear</title>
  <meta name="description" content="Discover Kadlux Clothing. Premium minimalist streetwear for the modern generation.">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&family=Montserrat:wght@600;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>

<header class="navbar">
  <div class="logo">KADLUX</div>
  <nav class="nav-links">
    <a href="#">Men</a>
    <a href="#">Women</a>
    <a href="#">Accessories</a>
    <a href="#">Sale</a>
  </nav>
  <div class="nav-icons">
    <button aria-label="Search">🔍</button>
    <button aria-label="Cart">🛒</button>
  </div>
</header>

<section class="hero">
  <div class="hero-content">
    <h1>Redefine Street Luxury</h1>
    <p>New Collection 2026</p>
    <a href="/shop" class="btn-primary">Shop The Collection</a>
  </div>
</section>

<section class="featured-categories">
  <h2>Shop By Category</h2>
  <div class="category-grid">
    <div class="category-card">Men</div>
    <div class="category-card">Women</div>
    <div class="category-card">Accessories</div>
  </div>
</section>

<section class="best-sellers">
  <h2>Best Sellers</h2>
  <div class="product-carousel">
    <!-- Product Card -->
    <div class="product-card">
      <img src="product1.jpg" alt="Kadlux Black Hoodie" loading="lazy">
      <h3>Black Luxe Hoodie</h3>
      <p>$120</p>
      <button class="btn-secondary">Quick Add</button>
    </div>
  </div>
</section>

<section class="value-props">
  <div>✔ Premium Fabrics</div>
  <div>✔ Sustainable Packaging</div>
  <div>✔ Free Worldwide Shipping</div>
</section>

<section class="instagram-feed">
  <h2>As Seen On Instagram</h2>
  <div class="insta-grid">
    <!-- Instagram API images -->
  </div>
</section>

<section class="newsletter">
  <h2>Join The Kadlux Community</h2>
  <form>
    <input type="email" placeholder="Enter your email" required>
    <button type="submit">Subscribe</button>
  </form>
</section>

<footer>
  <p>© 2026 Kadlux Clothing</p>
</footer>

</body>
</html>
<section class="product-page">

  <div class="product-gallery">
    <img src="main-product.jpg" alt="Kadlux Oversized Hoodie" id="mainImage">
    <div class="thumbnail-row">
      <img src="thumb1.jpg" alt="Side View" loading="lazy">
      <img src="thumb2.jpg" alt="Back View" loading="lazy">
    </div>
  </div>

  <div class="product-info">
    <h1>Oversized Luxe Hoodie</h1>
    <p class="price">$120</p>
    <p class="description">
      Crafted from heavyweight organic cotton with a relaxed silhouette.
    </p>

    <div class="color-selector">
      <label>Color:</label>
      <button class="color-swatch black"></button>
      <button class="color-swatch beige"></button>
    </div>

    <div class="size-selector">
      <label>Size:</label>
      <select required>
        <option value="">Select Size</option>
        <option>S</option>
        <option>M</option>
        <option>L</option>
        <option>XL</option>
      </select>
      <a href="#" class="size-guide">Size Guide</a>
    </div>

    <div class="quantity">
      <label>Qty:</label>
      <input type="number" value="1" min="1">
    </div>

    <button class="btn-primary add-to-cart">Add to Cart</button>

    <div class="accordion">
      <button>Shipping & Returns</button>
      <div class="panel">
        <p>Free shipping worldwide. 30-day returns.</p>
      </div>
    </div>

  </div>

</section>

<section class="related-products">
  <h2>You May Also Like</h2>
  <div class="product-grid">
    <!-- Cross-sell products -->
  </div>
</section> 
