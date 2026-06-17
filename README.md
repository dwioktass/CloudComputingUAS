<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dwi Okta Sulistiani</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:linear-gradient(
    135deg,
    #fff0f6,
    #ffe4ef,
    #fff8fb);
    color:#444;
}

/* NAVBAR */
nav{
    position:fixed;
    width:100%;
    top:0;
    z-index:1000;
    background:rgba(255,255,255,.5);
    backdrop-filter:blur(15px);
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 8%;
}

.logo{
    font-family:'Playfair Display',serif;
    font-size:28px;
    color:#d87093;
    font-weight:bold;
}

nav ul{
    display:flex;
    gap:30px;
    list-style:none;
}

nav ul li a{
    text-decoration:none;
    color:#555;
    font-weight:500;
    transition:.3s;
}

nav ul li a:hover{
    color:#d87093;
}

/* HERO */
.hero{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:40px;
}

.hero-content{
    max-width:800px;
}

.hero h1{
    font-family:'Playfair Display',serif;
    font-size:65px;
    color:#d87093;
    margin-bottom:20px;
}

.hero p{
    font-size:20px;
    margin-bottom:30px;
    color:#666;
}

.btn{
    display:inline-block;
    padding:14px 35px;
    background:#d87093;
    color:white;
    text-decoration:none;
    border-radius:50px;
    transition:.4s;
    box-shadow:0 10px 25px rgba(216,112,147,.3);
}

.btn:hover{
    transform:translateY(-5px);
}

/* SECTION */
section{
    padding:100px 10%;
}

.title{
    text-align:center;
    margin-bottom:50px;
}

.title h2{
    font-family:'Playfair Display',serif;
    font-size:40px;
    color:#d87093;
}

/* ABOUT */
.about{
    display:flex;
    flex-wrap:wrap;
    gap:40px;
    justify-content:center;
    align-items:center;
}

.profile{
    width:250px;
    height:250px;
    border-radius:50%;
    overflow:hidden;
    box-shadow:0 10px 30px rgba(216,112,147,.3);
}

.profile img{
    width:100%;
    height:100%;
    object-fit:cover;
}

.about-text{
    max-width:500px;
}

/* PORTFOLIO */
.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:25px;
}

.card{
    background:rgba(255,255,255,.6);
    backdrop-filter:blur(10px);
    padding:30px;
    border-radius:25px;
    transition:.4s;
    box-shadow:0 10px 25px rgba(0,0,0,.08);
}

.card:hover{
    transform:translateY(-10px);
}

.card h3{
    color:#d87093;
    margin-bottom:15px;
}

/* GALLERY */
.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.gallery img{
    width:100%;
    border-radius:20px;
    transition:.4s;
}

.gallery img:hover{
    transform:scale(1.05);
}

/* CONTACT */
.contact-box{
    max-width:700px;
    margin:auto;
}

input, textarea{
    width:100%;
    padding:15px;
    margin-bottom:15px;
    border:none;
    border-radius:15px;
    background:white;
}

button{
    background:#d87093;
    color:white;
    border:none;
    padding:15px 30px;
    border-radius:50px;
    cursor:pointer;
}

/* FOOTER */
footer{
    background:#d87093;
    color:white;
    text-align:center;
    padding:30px;
    margin-top:50px;
}

@media(max-width:768px){
.hero h1{
font-size:45px;
}
}
</style>
</head>

<body>

<nav>
<div class="logo">Dwi Okta</div>

<ul>
<li><a href="#home">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#portfolio">Portfolio</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

<!-- HERO -->
<section class="hero" id="home">
<div class="hero-content">
<h1>Welcome to My Website</h1>

<p>
Elegant • Modern • Aesthetic • Professional
</p>

<a href="#about" class="btn">Explore More</a>
</div>
</section>

<!-- ABOUT -->
<section id="about">

<div class="title">
<h2>About Me</h2>
</div>

<div class="about">

<div class="profile">
<img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=800" alt="">
</div>

<div class="about-text">
<h3>Hi, I'm Dwi Okta Sulistiani</h3>

<br>

<p>
Mahasiswa Teknik Informatika yang memiliki minat dalam
web development, data analysis, cloud computing,
dan desain digital aesthetic.
</p>

<br>

<p>
Saya senang membuat website modern dengan tampilan
yang elegan, profesional dan menarik.
</p>

</div>

</div>
</section>

<!-- PORTFOLIO -->
<section id="portfolio">

<div class="title">
<h2>My Portfolio</h2>
</div>

<div class="cards">

<div class="card">
<h3>Web Design</h3>
<p>
Desain website aesthetic dan responsive.
</p>
</div>

<div class="card">
<h3>UI/UX Design</h3>
<p>
Membuat tampilan modern dan user friendly.
</p>
</div>

<div class="card">
<h3>Cloud Computing</h3>
<p>
Implementasi teknologi cloud dan virtual machine.
</p>
</div>

</div>

</section>

<!-- GALLERY -->
<section>

<div class="title">
<h2>Gallery</h2>
</div>

<div class="gallery">

<img src="https://picsum.photos/500?1">
<img src="https://picsum.photos/500?2">
<img src="https://picsum.photos/500?3">
<img src="https://picsum.photos/500?4">

</div>

</section>

<!-- CONTACT -->
<section id="contact">

<div class="title">
<h2>Contact Me</h2>
</div>

<div class="contact-box">

<input type="text" placeholder="Nama">

<input type="email" placeholder="Email">

<textarea rows="5" placeholder="Pesan"></textarea>

<button>Kirim Pesan</button>

</div>

</section>

<footer>
<h3>Dwi Okta Sulistiani</h3>
<p>© 2026 All Rights Reserved</p>
</footer>

</body>
</html>
