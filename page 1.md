<!DOCTYPE html>
<html lang="sl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fantasy Factory</title>

<style>
* { margin: 0; padding: 0; box-sizing: border-box; scroll-behavior: smooth; }

body {
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #140f2d, #1f1b3a, #2b1f54);
    color: white;
    overflow-x: hidden;
}

/* NAVIGATION */
nav {
    position: fixed;
    width: 100%;
    background: rgba(0,0,0,0.6);
    backdrop-filter: blur(10px);
    padding: 15px;
    text-align: center;
    z-index: 1000;
}
nav a {
    color: white;
    text-decoration: none;
    margin: 0 15px;
    font-weight: bold;
    transition: 0.3s;
}
nav a:hover { color: #ff4ecd; }

/* HERO */
header {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center; 
    background: radial-gradient(circle at center, #6c2bd9, #140f2d);
}
header h1 {
    font-size: 4em;
    animation: glow 2s infinite alternate;
}
header p { margin-top: 20px; font-size: 1.3em; }

@keyframes glow {
    from { text-shadow: 0 0 10px #ff4ecd; }
    to { text-shadow: 0 0 25px #9b59ff; }
}

.btn {
    margin-top: 30px;
    padding: 12px 30px;
    background: linear-gradient(45deg, #ff4ecd, #6c2bd9);
    border-radius: 30px;
    text-decoration: none;
    color: white;
    transition: 0.3s;
}
.btn:hover { transform: scale(1.1); }

/* SECTIONS */
section {
    padding: 100px 20px;
    text-align: center;
}

h2 {
    font-size: 2.5em;
    margin-bottom: 40px;
}

/* CARDS */
.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
}

.card {
    background: rgba(255,255,255,0.05);
    padding: 30px;
    width: 260px;
    border-radius: 15px;
    transition: 0.3s;
}
.card:hover {
    transform: translateY(-10px);
    background: rgba(255,255,255,0.1);
}

/* GALLERY */
.gallery img {
    width: 250px;
    border-radius: 15px;
    transition: 0.3s;
}
.gallery img:hover { transform: scale(1.05); }

/* TEAM */
.team-member {
    width: 200px;
}
.team-member img {
    width: 100%;
    border-radius: 50%;
    margin-bottom: 15px;
}

/* SHOP */
.product button {
    margin-top: 10px;
    padding: 8px 15px;
    border: none;
    border-radius: 20px;
    background: #ff4ecd;
    color: white;
    cursor: pointer;
}
.product button:hover { background: #9b59ff; }

/* FOOTER */
footer {
    background: black;
    padding: 30px;
    text-align: center;
}
</style>
</head>

<body>

<nav>
<a href="#about">O nas</a>
<a href="#services">Storitve</a>
<a href="#events">Dogodki</a>
<a href="#gallery">Galerija</a>
<a href="#team">Ekipa</a>
<a href="#shop">Trgovina</a>
<a href="#contact">Kontakt</a>
</nav>

<header>
<h1>Fantasy Factory</h1>
<p>Kjer domišljija postane resničnost</p>
<a href="#about" class="btn">Vstopi v svet fantazije</a>
</header>

<section id="about">
<h2>O nas</h2>
<p>Fantasy Factory je kreativni studio, blagovna znamka in event prostor,
kjer ustvarjamo fantazijske svetove, nepozabne dogodke in edinstvene izdelke.</p>
</section>

<section id="services">
<h2>Naše storitve</h2>
<div class="cards">
<div class="card"><h3>Digitalna umetnost</h3><p>Ilustracije, koncepti, NFT in vizualne zgodbe.</p></div>
<div class="card"><h3>Game Design</h3><p>Razvoj fantazijskih svetov in likov.</p></div>
<div class="card"><h3>Branding</h3><p>Čarobna identiteta za znamke in projekte.</p></div>
</div>
</section>

<section id="events">
<h2>Dogodki</h2>
<div class="cards">
<div class="card"><h3>Fantasy Nights</h3><p>Tematski večeri in cosplay zabave.</p></div>
<div class="card"><h3>Workshops</h3><p>Delavnice digitalne umetnosti.</p></div>
<div class="card"><h3>Launch eventi</h3><p>Predstavitve novih projektov.</p></div>
</div>
</section>

<section id="gallery">
<h2>Galerija</h2>
<div class="cards gallery">
<img src="https://via.placeholder.com/250x200" alt="">
<img src="https://via.placeholder.com/250x200" alt="">
<img src="https://via.placeholder.com/250x200" alt="">
</div>
</section>

<section id="team">
<h2>Ekipa</h2>
<div class="cards">
<div class="team-member">
<img src="https://via.placeholder.com/200" alt="">
<h3>Aria Moon</h3>
<p>Creative Director</p>
</div>
<div class="team-member">
<img src="https://via.placeholder.com/200" alt="">
<h3>Draven Night</h3>
<p>Lead Designer</p>
</div>
</div>
</section>

<section id="shop">
<h2>Spletna trgovina</h2>
<div class="cards">
<div class="card product">
<h3>Fantasy Art Print</h3>
<p>30€</p>
<button>Kupi</button>
</div>
<div class="card product">
<h3>Magic Hoodie</h3>
<p>55€</p>
<button>Kupi</button>
</div>
</div>
</section>

<section id="contact">
<h2>Kontakt</h2>
<p>Email: info@fantasyfactory.si</p>
<p>Instagram: @fantasyfactory</p>
</section>

<footer>
© 2026 Fantasy Factory | Vse pravice pridržane
</footer>

</body>
</html>

