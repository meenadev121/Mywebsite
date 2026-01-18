# Mywebsite
<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    *{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}
    body{background:#f4f6f8;color:#333;line-height:1.6}
    header{background:#0f172a;color:#fff;padding:20px 10%}
    header h1{font-size:28px}
    nav a{color:#fff;margin-right:20px;text-decoration:none;font-weight:500}
    section{padding:60px 10%}
    .hero{display:flex;flex-wrap:wrap;align-items:center;gap:40px}
    .hero-text{flex:1}
    .hero-text h2{font-size:36px;color:#0f172a}
    .hero-text p{margin:20px 0}
    .btn{display:inline-block;background:#2563eb;color:#fff;padding:12px 25px;border-radius:6px;text-decoration:none}
    .card-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}
    .card{background:#fff;padding:25px;border-radius:10px;box-shadow:0 4px 10px rgba(0,0,0,0.08)}
    footer{background:#0f172a;color:#fff;text-align:center;padding:20px}
    @media(max-width:768px){.hero-text h2{font-size:28px}}
  </style>
</head>
<body><header>
  <h1>My Website</h1>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </nav>
</header><section id="home">
  <div class="hero">
    <div class="hero-text">
      <h2>Hello, I'm Pavan</h2>
      <p>A professional working in a government department with an engineering background. I love learning, building skills, and growing continuously.</p>
      <a href="#contact" class="btn">Contact Me</a>
    </div>
  </div>
</section><section id="about">
  <h2>About Me</h2>
  <p>I am an engineer by education and currently serving in a government department. I believe in discipline, continuous learning, and personal growth.</p>
</section><section id="services">
  <h2>Services</h2>
  <div class="card-grid">
    <div class="card">
      <h3>Consultation</h3>
      <p>Professional guidance and structured problem solving.</p>
    </div>
    <div class="card">
      <h3>Documentation</h3>
      <p>Drafting official letters, notes, and reports.</p>
    </div>
    <div class="card">
      <h3>Learning Support</h3>
      <p>Helping with career growth and skill development.</p>
    </div>
  </div>
</section><section id="contact">
  <h2>Contact</h2>
  <p>Email: example@email.com</p>
  <p>Location: India</p>
</section><footer>
  <p>© 2026 My Portfolio. All Rights Reserved.</p>
</footer></body>
</html>
