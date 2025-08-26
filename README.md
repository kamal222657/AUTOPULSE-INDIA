<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AutoPulse India</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Roboto', sans-serif;
      margin: 0;
      background-color: #f4f4f4;
    }
    header {
      background-color: #003366;
      color: white;
      padding: 1rem;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background-color: #0055a5;
      padding: 0.5rem;
    }
    nav a {
      color: white;
      margin: 0 1rem;
      text-decoration: none;
    }
    .search-bar {
      margin: 2rem auto;
      text-align: center;
    }
    input[type="text"] {
      padding: 0.5rem;
      width: 60%;
      max-width: 400px;
    }
    .featured-cars {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1rem;
      padding: 1rem;
    }
    .car-card {
      background: white;
      padding: 1rem;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .car-card img {
      width: 100%;
      border-radius: 4px;
    }
    footer {
      background-color: #003366;
      color: white;
      text-align: center;
      padding: 1rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>AutoPulse India</h1>
    <p>Your gateway to Indian cars</p>
  </header>
  <nav>
    <a href="#">Home</a>
    <a href="#">New Cars</a>
    <a href="#">Used Cars</a>
    <a href="#">Compare</a>
    <a href="#">Reviews</a>
  </nav>
  <div class="search-bar">
    <input type="text" placeholder="Search by brand, model, or price..." />
  </div>
  <section class="featured-cars">
    <div class="car-card">
      <img src="https://via.placeholder.com/300x200" alt="Car 1" />
      <h3>Maruti Suzuki Swift</h3>
      <p>₹6.5 Lakh • Petrol • Manual</p>
    </div>
    <div class="car-card">
      <img src="https://via.placeholder.com/300x200" alt="Car 2" />
      <h3>Tata Nexon EV</h3>
      <p>₹14.5 Lakh • Electric • Automatic</p>
    </div>
    <div class="car-card">
      <img src="https://via.placeholder.com/300x200" alt="Car 3" />
      <h3>Hyundai Creta</h3>
      <p>₹11.0 Lakh • Diesel • Manual</p>
    </div>
  </section>
  <footer>
    <p>© 2025 AutoPulse India. All rights reserved.</p>
  </footer>
</body>
</html>
