# Ex.05 Complex Problem: Restaurant Website
## Date:03 Nov 2026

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
## administartion.html
```

{% extends 'restaurant/base.html' %}

{% block content %}

<section>
    <h2>Our Administration Team</h2>

    <div class="admin-container">

        {% for person in people %}

        <div class="admin">
            <img src="{{ person.photo }}" alt="{{ person.name }}">
            <h3>{{ person.name }}</h3>
            <p>{{ person.role }}</p>
        </div>

        {% endfor %}

    </div>
</section>

{% endblock %}
```
## base.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon</title>
    <style>
        body {
            background: #edefee;
            margin: 5%;
            font-family: Georgia, serif;
        }

        header {
            text-align: center;
            color: #495e57;
            padding: 25px;
            letter-spacing: 5px;
        }

        nav {
            background: #333;
            padding: 15px;
            border-radius: 15px;
            display: flex;
            justify-content: space-around;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-size: 20px;
        }

        section {
            background: #f5e8d5;
            padding: 20px;
            margin-top: 20px;
            border-radius: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>🍋 LITTLE LEMON</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/menu/">Menu</a>
    <a href="/administration/">Administration</a>
    <a href="/contact/">Contact Us</a>
</nav>

{% block content %}
{% endblock %}
```
## contact.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon</title>
    <style>
        body {
            background: #edefee;
            margin: 5%;
            font-family: Georgia, serif;
        }

        header {
            text-align: center;
            color: #495e57;
            padding: 25px;
            letter-spacing: 5px;
        }

        nav {
            background: #333;
            padding: 15px;
            border-radius: 15px;
            display: flex;
            justify-content: space-around;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-size: 20px;
        }

        section {
            background: #f5e8d5;
            padding: 20px;
            margin-top: 20px;
            border-radius: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>🍋 LITTLE LEMON</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/menu/">Menu</a>
    <a href="/administration/">Administration</a>
    <a href="/contact/">Contact Us</a>
</nav>

{% block content %}
{% endblock %}
```
## home.html
```
{% extends 'restaurant/base.html' %}
{% block content %}

<style>
.banner {
    background: linear-gradient(#0005, #0005),
    url('https://images.unsplash.com/photo-1473093295043-cdd812d0e601');
    background-size: cover;
    background-position: center;
    color: white;
    padding: 35px;
    border-radius: 15px;
    margin-top: 25px;
}

.cards {
    display: flex;
    gap: 20px;
}

.cards section {
    flex: 1;
    min-width: 0;
}

.cards img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

@media(max-width: 700px) {
    .cards {
        flex-direction: column;
    }
}
</style>

<div class="banner">
    <h1>30% Off This Weekend</h1>
    <p>Enjoy delicious meals with your family
       and friends at Little Lemon Restaurant.
       Fresh food and amazing flavours await you!</p>
</div>

<div class="cards">

    <section>
        <h2>Our New Menu</h2>
        <img src="https://images.unsplash.com/photo-1544025162-d76694265947">
        <p>Discover our delicious dishes prepared
           using fresh ingredients and traditional
           recipes.</p>
        <a href="/menu/">See our new menu</a>
    </section>

    <section>
        <h2>Book a table</h2>
        <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd">
        <p>Enjoy a wonderful dining experience
           with your family and friends at
           Little Lemon.</p>
        <a href="/contact/">Book your table now</a>
    </section>

    <section>
        <h2>Opening Hours</h2>
        <img src="https://images.unsplash.com/photo-1556911220-bff31c812dba">
        <p>Visit our restaurant during the
           following opening hours.</p>

        <p>Mon - Fri: 2pm - 10pm</p>
        <p>Sat: 2pm - 11pm</p>
        <p>Sun: 2pm - 9pm</p>
    </section>

</div>

<footer style="text-align:right; margin-top:30px;">
    <hr>
    Copyright Little Lemon
</footer>

{% endblock %}
```

## OUTPUT:

![alt text](image.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
