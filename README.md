<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Restaurant</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>🍴 My Restaurant</h1>
  <nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="about.html">About</a>
    <a href="reservation.html">Reservation</a>
    <a href="order.html">Order</a>
    <a href="contact.html">Contact</a>
    <a href="signup.html">Sign Up</a>
    <a href="login.html">Login</a>
  </nav>
</header>

<section class="hero">
  <h2>Welcome to Our Restaurant!</h2>
  <p>Delicious food, cozy atmosphere.</p>
  <a href="reservation.html" class="btn">Reserve a Table</a>
</section>

<section class="featured-menu">
  <h2>Our Specials</h2>
  <div class="food-items">
    <div class="food-item">
      <img src="images/food1.jpg" alt="Dish 1">
      <h3>Biryani</h3>
      <p>PKR 500</p>
    </div>
    <div class="food-item">
      <img src="images/food2.jpg" alt="Dish 2">
      <h3>Chicken Karahi</h3>
      <p>PKR 600</p>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 My Restaurant | Contact: myrestaurant@gmail.com</p>
</footer>
<script src="js/main.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Menu - My Restaurant</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>🍴 My Restaurant</h1>
  <nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="about.html">About</a>
    <a href="reservation.html">Reservation</a>
    <a href="order.html">Order</a>
    <a href="contact.html">Contact</a>
    <a href="signup.html">Sign Up</a>
    <a href="login.html">Login</a>
  </nav>
</header>

<section class="menu">
  <h2>Our Delicious Menu</h2>
  <div class="food-items">
    <div class="food-item">
      <img src="images/food1.jpg" alt="Dish 1">
      <h3>Biryani</h3>
      <p>PKR 500</p>
    </div>
    <div class="food-item">
      <img src="images/food2.jpg" alt="Dish 2">
      <h3>Chicken Karahi</h3>
      <p>PKR 600</p>
    </div>
    <div class="food-item">
      <img src="images/food3.jpg" alt="Dish 3">
      <h3>Nihari</h3>
      <p>PKR 700</p>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 My Restaurant | Contact: myrestaurant@gmail.com</p>
</footer>
<script src="js/main.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>About Us - My Restaurant</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>🍴 My Restaurant</h1>
  <nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="about.html">About</a>
    <a href="reservation.html">Reservation</a>
    <a href="order.html">Order</a>
    <a href="contact.html">Contact</a>
    <a href="signup.html">Sign Up</a>
    <a href="login.html">Login</a>
  </nav>
</header>

<section class="about">
  <h2>About Us</h2>
  <p>We serve the best Pakistani food in town. Our chefs use fresh ingredients and traditional recipes to bring you a delightful experience.</p>
  <h3>Why Choose Us?</h3>
  <ul>
    <li>Fresh ingredients</li>
    <li>Fast service</li>
    <li>Cozy atmosphere</li>
    <li>Online orders & reservations</li>
  </ul>
</section>

<footer>
  <p>© 2026 My Restaurant | Contact: myrestaurant@gmail.com</p>
</footer>
<script src="js/main.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Reservation - My Restaurant</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>🍴 My Restaurant</h1>
  <nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="about.html">About</a>
    <a href="reservation.html">Reservation</a>
    <a href="order.html">Order</a>
    <a href="contact.html">Contact</a>
    <a href="signup.html">Sign Up</a>
    <a href="login.html">Login</a>
  </nav>
</header>

<section class="reservation">
  <h2>Reserve a Table</h2>
  <form id="reservationForm" onsubmit="return validateForm('reservationForm')">
    <input type="text" name="name" placeholder="Your Name">
    <input type="email" name="email" placeholder="Your Email">
    <input type="number" name="guests" placeholder="Number of Guests">
    <input type="date" name="date">
    <input type="time" name="time">
    <button type="submit">Reserve</button>
  </form>
</section>

<footer>
  <p>© 2026 My Restaurant | Contact: myrestaurant@gmail.com</p>
</footer>
<script src="js/main.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sign Up - My Restaurant</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>🍴 My Restaurant</h1>
  <nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="about.html">About</a>
    <a href="reservation.html">Reservation</a>
    <a href="order.html">Order</a>
    <a href="contact.html">Contact</a>
    <a href="signup.html">Sign Up</a>
    <a href="login.html">Login</a>
  </nav>
</header>

<section class="signup">
  <h2>Create an Account</h2>
  <form id="signupForm" onsubmit="return validateForm('signupForm')">
    <input type="text" name="name" placeholder="Your Name">
    <input type="email" name="email" placeholder="Your Email">
    <input type="password" name="password" placeholder="Password">
    <button type="submit">Sign Up</button>
  </form>
</section>

<footer>
  <p>© 2026 My Restaurant | Contact: myrestaurant@gmail.com</p>
</footer>
<script src="js/main.js"></script>
</body>
</html>
function validateForm(formId){
    let form = document.getElementById(formId);
    let name = form['name'].value;
    let email = form['email'].value;
    if(name == "" || email == ""){
        alert("Please fill all fields!");
        return false;
    }
    alert("Form submitted successfully!");
    return true;
}
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Order Online - My Restaurant</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>🍴 My Restaurant</h1>
  <nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="about.html">About</a>
    <a href="reservation.html">Reservation</a>
    <a href="order.html">Order</a>
    <a href="contact.html">Contact</a>
    <a href="signup.html">Sign Up</a>
    <a href="login.html">Login</a>
  </nav>
</header>

<section class="order">
  <h2>Order Your Food Online</h2>
  <form id="orderForm" onsubmit="return validateForm('orderForm')">
    <input type="text" name="name" placeholder="Your Name">
    <input type="email" name="email" placeholder="Your Email">
    <input type="text" name="address" placeholder="Delivery Address">
    <input type="text" name="order" placeholder="Your Order (e.g. Biryani, Karahi)">
    <button type="submit">Place Order</button>
  </form>
</section>

<footer>
  <p>© 2026 My Restaurant | Contact: myrestaurant@gmail.com</p>
</footer>
<script src="js/main.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Contact Us - My Restaurant</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>🍴 My Restaurant</h1>
  <nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="about.html">About</a>
    <a href="reservation.html">Reservation</a>
    <a href="order.html">Order</a>
    <a href="contact.html">Contact</a>
    <a href="signup.html">Sign Up</a>
    <a href="login.html">Login</a>
  </nav>
</header>

<section class="contact">
  <h2>Contact Us</h2>
  <form id="contactForm" onsubmit="return validateForm('contactForm')">
    <input type="text" name="name" placeholder="Your Name">
    <input type="email" name="email" placeholder="Your Email">
    <input type="text" name="message" placeholder="Your Message">
    <button type="submit">Send Message</button>
  </form>
  <p>Or Email us directly at: myrestaurant@gmail.com</p>
  <p>Location: Shahkot, Pakistan</p>
</section>

<footer>
  <p>© 2026 My Restaurant | Contact: myrestaurant@gmail.com</p>
</footer>
<script src="js/main.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Login - My Restaurant</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>🍴 My Restaurant</h1>
  <nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="about.html">About</a>
    <a href="reservation.html">Reservation</a>
    <a href="order.html">Order</a>
    <a href="contact.html">Contact</a>
    <a href="signup.html">Sign Up</a>
    <a href="login.html">Login</a>
  </nav>
</header>

<section class="login">
  <h2>Login to Your Account</h2>
  <form id="loginForm" onsubmit="return validateForm('loginForm')">
    <input type="email" name="email" placeholder="Email">
    <input type="password" name="password" placeholder="Password">
    <button type="submit">Login</button>
  </form>
</section>

<footer>
  <p>© 2026 My Restaurant | Contact: myrestaurant@gmail.com</p>
</footer>
<script src="js/main.js"></script>
</body>
</html>
