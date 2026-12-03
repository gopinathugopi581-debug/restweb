# Ex.07 Restaurant Website
## Date:03-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Administration | Little Lemon</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="wrap">
<header><div class="logo"><i></i>LITTLE LEMON</div></header>
<nav>
<a href="index.html" class="">Home</a>
<a href="menu.html" class="">Menu</a>
<a href="administration.html" class="on">Administration</a>
<a href="contact.html" class="">Contact Us</a>
</nav>
<main>
<h1>Meet Our Team</h1><section class="cards team">
<article class="card"><div class="photo" style="background-image:url(images/person1.jpg)"></div><h3>Arjun Mehta</h3><p>Head Chef</p></article>
<article class="card"><div class="photo" style="background-image:url(images/person2.jpg)"></div><h3>Priya Raman</h3><p>Restaurant Manager</p></article>
<article class="card"><div class="photo" style="background-image:url(images/person3.jpg)"></div><h3>Karthik Nair</h3><p>Sous Chef</p></article>
<article class="card"><div class="photo" style="background-image:url(images/person00.jpg)"></div><h3>Divya Sharma</h3><p>Pastry Chef</p></article>
<article class="card"><div class="photo" style="background-image:url(images/person5.jpg)"></div><h3>Rahul Verma</h3><p>Front of House</p></article>
<article class="card"><div class="photo" style="background-image:url(images/person6.jpg)"></div><h3>Meena Iyer</h3><p>Customer Relations</p></article>
</section>
</main>
</div>
<footer>&copy; 2026 Little Lemon. Designed by <b>Shrishanth S</b></footer>
</body></html>
contact.html

<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Contact Us | Little Lemon</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="wrap">
<header><div class="logo"><i></i>LITTLE LEMON</div></header>
<nav>
<a href="index.html" class="">Home</a>
<a href="menu.html" class="">Menu</a>
<a href="administration.html" class="">Administration</a>
<a href="contact.html" class="on">Contact Us</a>
</nav>
<main>
<h1>Contact Us</h1><section class="card"><address><p><b>Address:</b><br>12 Lemon Grove Street, Anna Nagar, Chennai, Tamil Nadu 600040</p><p><b>Phone:</b> <a href="tel:+914412345678">+91 44 1234 5678</a></p><p><b>Email:</b> <a href="mailto:hello@littlelemon.example">hello@littlelemon.example</a></p><p><b>Hours:</b> Mon - Fri 2pm - 10pm, Sat 2pm - 11pm, Sun 2pm - 9pm</p></address></section>
</main>
</div>
<footer>&copy; 2026 Little Lemon. Designed by <b>Shrishanth S</b></footer>
</body></html>
index.html

<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Home | Little Lemon</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="wrap">
<header><div class="logo"><i></i>LITTLE LEMON</div></header>
<nav>
<a href="index.html" class="on">Home</a>
<a href="menu.html" class="">Menu</a>
<a href="administration.html" class="">Administration</a>
<a href="contact.html" class="">Contact Us</a>
</nav>
<main>
<section class="banner"><h1>30% Off This Weekend</h1><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices. Duis at varius ligula. Integer pulvinar tempus quam, et consequat nulla viverra in.</p></section>
<section class="cards">
<article class="card"><h2>Our New Menu</h2><div class="img" style="background-image:url(images/grill.jpg)"></div><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices.</p><a href="menu.html">See our new menu</a></article>
<article class="card"><h2>Book a table</h2><div class="img" style="background-image:url(images/salad.jpg)"></div><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices.</p><a href="contact.html">Book your table now</a></article>
<article class="card"><h2>Opening Hours</h2><div class="img" style="background-image:url(images/chef.jpg)"></div><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices.</p><p>Mon - Fri: 2pm - 10pm<br>Sat: 2pm - 11pm<br>Sun: 2pm - 9pm</p></article>
</section>
</main>
</div>
<footer>&copy; 2026 Little Lemon. Designed by <b>Shrishanth S</b></footer>
</body></html>
menu.html

<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Menu | Little Lemon</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="wrap">
<header><div class="logo"><i></i>LITTLE LEMON</div></header>
<nav>
<a href="index.html" class="">Home</a>
<a href="menu.html" class="on">Menu</a>
<a href="administration.html" class="">Administration</a>
<a href="contact.html" class="">Contact Us</a>
</nav>
<main>
<h1>Our Menu</h1><section class="menu-grid">
<article class="card"><div class="img">🍕</div><h3>Margherita Pizza</h3><p>Tomato, basil, fresh mozzarella</p><p class="price">₹320</p></article>
<article class="card"><div class="img">🍝</div><h3>Penne Arrabbiata</h3><p>Spicy tomato sauce, garlic, chilli</p><p class="price">₹280</p></article>
<article class="card"><div class="img">🥗</div><h3>Greek Salad</h3><p>Feta, olives, cucumber, lemon dressing</p><p class="price">₹220</p></article>
<article class="card"><div class="img">🍢</div><h3>Grilled Kebab Skewers</h3><p>Charred vegetables and marinated meat</p><p class="price">₹350</p></article>
<article class="card"><div class="img">🍔</div><h3>Lemon Herb Burger</h3><p>Brioche bun, herb patty, house sauce</p><p class="price">₹260</p></article>
<article class="card"><div class="img">🍲</div><h3>Tomato Basil Soup</h3><p>Slow-cooked, served with garlic bread</p><p class="price">₹150</p></article>
<article class="card"><div class="img">🐟</div><h3>Lemon Butter Fish</h3><p>Pan-seared fish, lemon butter sauce</p><p class="price">₹420</p></article>
<article class="card"><div class="img">🍛</div><h3>Paneer Tikka Masala</h3><p>Creamy tomato gravy, charred paneer</p><p class="price">₹340</p></article>
<article class="card"><div class="img">🌯</div><h3>Falafel Wrap</h3><p>Chickpea falafel, hummus, pickled onions</p><p class="price">₹200</p></article>
<article class="card"><div class="img">🍰</div><h3>Lemon Tart</h3><p>Buttery crust with tangy lemon curd</p><p class="price">₹180</p></article>
<article class="card"><div class="img">🍨</div><h3>Gelato Trio</h3><p>Three seasonal scoops</p><p class="price">₹210</p></article>
<article class="card"><div class="img">🍹</div><h3>Fresh Lemonade</h3><p>Cold-pressed lemon, mint, pinch of salt</p><p class="price">₹90</p></article>
</section>
</main>
</div>
<footer>&copy; 2026 Little Lemon. Designed by <b>Shrishanth S</b></footer>
</body></html>
```


## OUTPUT:
<img width="1087" height="517" alt="image" src="https://github.com/user-attachments/assets/f2a433c7-2101-47c6-8160-cb20d1871854" />
<img width="1027" height="503" alt="image" src="https://github.com/user-attachments/assets/2968a15f-a951-46b0-8d12-56c9a428bc15" />
<img width="1037" height="487" alt="image" src="https://github.com/user-attachments/assets/703884c2-5397-4942-a1e4-19c828b60237" />
<img width="1035" height="470" alt="image" src="https://github.com/user-attachments/assets/04655224-ec73-4277-853e-f997e4c4d5bc" />



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
