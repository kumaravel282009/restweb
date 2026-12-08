# Ex.05 Complex Problem: Restaurant Website
## Date:06-12-26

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
Publish the website in Localhost.

## PROGRAM:
```html
{% load static %}
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Fresh food and friendly service at Mesa & Mint.">
    <title>Mesa &amp; Mint | Restaurant</title>
    <link rel="stylesheet" href="{% static 'myapp/styles.css' %}">
</head>
<body>
    <header class="site-header" id="home">
        <a class="brand" href="#home">Mesa <span>&amp;</span> Mint</a>
        <nav aria-label="Main navigation">
            <a href="#menu">Menu</a>
            <a href="#about">About</a>
            <a href="#visit">Visit</a>
            <a href="{% url 'admin:index' %}">Staff</a>
        </nav>
    </header>

    <main>
        <section class="hero">
            <div class="hero-content">
                <p class="eyebrow">GOOD FOOD, GOOD COMPANY</p>
                <h1>Welcome to<br>Mesa &amp; Mint</h1>
                <p>Fresh, seasonal dishes made with care. Join us for a relaxed meal any day of the week.</p>
                <a class="button" href="#menu">See our menu</a>
            </div>
        </section>

        <section class="info-grid" id="menu" aria-label="Restaurant information">
            <article class="info-card">
                <h2>Our Menu</h2>
                <p>Enjoy comforting favorites and fresh seasonal dishes, prepared daily with local ingredients.</p>
                <a href="#visit">View today's specials</a>
            </article>
            <article class="info-card" id="about">
                <h2>About Us</h2>
                <p>A friendly neighborhood restaurant for good meals, warm service, and time well spent.</p>
                <a href="#visit">Come say hello</a>
            </article>
            <article class="info-card" id="visit">
                <h2>Visit Us</h2>
                <p>18 Garden Lane, Chicago<br>Tuesday – Sunday, 4 pm – 10 pm</p>
                <a href="mailto:hello@mesaandmint.example">Get in touch</a>
            </article>
        </section>
    </main>

    <footer class="site-footer">
        <a class="brand" href="#home">Mesa <span>&amp;</span> Mint</a>
        <p>Good food, good company.</p>
    </footer>
</body>
</html>

```


## OUTPUT:
![alt text](image.png)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
