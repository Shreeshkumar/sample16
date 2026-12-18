
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Titan Green Watch</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #071c15;
    color: white;
}

header {
    background: #03120d;
    text-align: center;
    padding: 25px;
    border-bottom: 2px solid #43d17d;
}

header h1 {
    color: #43d17d;
    font-size: 40px;
    letter-spacing: 6px;
}

header p {
    margin-top: 8px;
}

nav {
    background: #123c2b;
    padding: 18px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
}

nav a:hover {
    color: #43d17d;
}

.hero {
    min-height: 550px;
    display: flex;
    align-items: center;
    justify-content: space-around;
    flex-wrap: wrap;
    padding: 40px 20px;
    background: linear-gradient(120deg, #071c15, #174c35);
}

.content {
    max-width: 450px;
    padding: 20px;
}

.content h2 {
    font-size: 45px;
    color: #58e58e;
    margin-bottom: 20px;
}

.content h3 {
    margin-bottom: 15px;
}

.content p {
    line-height: 1.8;
    color: #ddd;
}

.price {
    color: #58e58e;
    font-size: 32px;
    margin: 25px 0;
}

.watch {
    width: 350px;
    height: 400px;
    object-fit: contain;
    border-radius: 15px;
    display: block;
    background: white;
}

button {
    padding: 15px 35px;
    background: #43d17d;
    color: #071c15;
    border: none;
    border-radius: 30px;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    background: white;
}

.features {
    padding: 50px 20px;
    text-align: center;
}

.features h2 {
    color: #58e58e;
    margin-bottom: 30px;
}

.feature-box {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.feature {
    background: #123c2b;
    padding: 30px;
    width: 220px;
    border-radius: 12px;
}

.feature h3 {
    color: #58e58e;
    margin-bottom: 10px;
}

footer {
    background: #03120d;
    text-align: center;
    padding: 25px;
    color: #58e58e;
}

@media(max-width: 600px) {
    .content h2 {
        font-size: 35px;
    }

    .watch {
        width: 280px;
        height: 320px;
    }
}
</style>
</head>

<body>

<header>
    <h1>TITAN</h1>
    <p>BE MORE. EVERY MOMENT.</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#collection">Collection</a>
    <a href="#features">Features</a>
    <a href="#contact">Contact</a>
</nav>

<section class="hero" id="collection">

    <div class="content">
        <h2>GREEN ELEGANCE</h2>

        <h3>Titan Green Dial Watch</h3>

        <p>
            Discover the elegance of Titan watches.
            Experience premium craftsmanship with
            a stylish green theme and modern design.
            Make every second special.
        </p>

        <div class="price">₹5,895</div>

        <button onclick="buyNow()">BUY NOW</button>
    </div>

    <img
        id="watchImage"
        class="watch"
        src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600"
        alt="Wristwatch"
        onerror="this.onerror=null;this.src='https://placehold.co/350x400/123c2b/58e58e?text=WATCH';"
    >

</section>

<section class="features" id="features">

    <h2>WATCH FEATURES</h2>

    <div class="feature-box">

        <div class="feature">
            <h3>Green Style</h3>
            <p>Attractive modern design.</p>
        </div>

        <div class="feature">
            <h3>Premium Quality</h3>
            <p>Elegant appearance.</p>
        </div>

        <div class="feature">
            <h3>Comfort Fit</h3>
            <p>Designed for everyday use.</p>
        </div>

    </div>
</section>

<footer id="contact">
    <h3>TITAN WATCH COLLECTION</h3>
    <p>Style | Quality | Precision</p>
    <p>© 2026 Titan Watch Website</p>
</footer>

<script>
function buyNow() {
    alert("Thank you for choosing Titan!");
}
</script>

</body>
</html>
