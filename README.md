# Ex.05 Complex Problem: Restaurant Website
## Date:30.11.2026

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
```
index.html
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>AAHARA - Defines Taste and Flavours</title>

    <link rel="stylesheet" href="design.css">

</head>

<body>



    <section class="main-theme">


        <div class="brand">

            <h1>AAHARA</h1>

            <h2>DEFINES TASTE AND FLAVOURS</h2>

        </div>
        <nav class="navbar">

    <a href="index.html">HOME</a>

    <a href="menu.html">MENU</a>

    <a href="ADMIN.html">ADMIN</a>

    <a href="CONTACT.html">CONTACT</a>

</nav>

    </section>

</body>
    <footer>
        &copy; SARAVANAKUMAR - (26011394)
    </footer>

</html>

index.css

/* BASIC RESET */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    width: 100%;
    min-height: 100vh;
    font-family: Georgia, serif;
    overflow: hidden;
}


/* FULL SCREEN BACKGROUND IMAGE */

.main-theme {
    width: 100%;
    height: 100vh;

    background-image:
        linear-gradient(
            rgba(0, 0, 0, 0.30),
            rgba(0, 0, 0, 0.30)
        ),
        url("MAIN THEME.jpg");

    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;

    position: relative;
}


/* TOP LEFT BRAND NAME */

.brand {
    position: absolute;
    top: 40px;
    left: 50px;
    text-align: left;
}

.brand h1 {
    color: #E8AE55;
    font-size: 42px;
    letter-spacing: 6px;
    font-weight: bold;
}

.brand h2 {
    color: #FFF1D0;
    font-size: 17px;
    letter-spacing: 2px;
    margin-top: 8px;
    font-weight: normal;
}


/* TOP RIGHT HORIZONTAL NAVIGATION */

.navbar {
    position: absolute;
    top: 45px;
    right: 50px;

    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 35px;
}

.navbar a {
    color: #FFF1D0;
    text-decoration: none;
    font-size: 16px;
    letter-spacing: 2px;
    transition: 0.3s;
}

.navbar a:hover {
    color: #E8AE55;
}


/* MOBILE RESPONSIVE DESIGN */

@media (max-width: 600px) {

    .brand {
        top: 25px;
        left: 20px;
    }

    .brand h1 {
        font-size: 28px;
    }

    .brand h2 {
        font-size: 10px;
        letter-spacing: 1px;
    }

    .navbar {
        top: 110px;
        left: 20px;
        right: 20px;
        justify-content: space-between;
        gap: 8px;
    }

    .navbar a {
        font-size: 11px;
        letter-spacing: 0;
    }
}
footer {
    width: 100%;
    background-color: rgba(20, 15, 10, 0.95);
    color: #E8AE55;
    text-align: center;
    padding: 15px;
    font-family: Georgia, serif;
    font-size: 13px;
    letter-spacing: 1px;
    border-top: 1px solid #E8AE55;
}

menu.html
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AAHARA - World Cuisines</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>

    <header>
        <div class="brand">
            <h1>AAHARA</h1>
            <p>DEFINES TASTE AND FLAVOURS</p>
        </div>

        <nav>
            <a href="index.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="#">ADMIN</a>
            <a href="#">CONTACT</a>
        </nav>
    </header>

    <div class="country-container">

        <div class="country-card">
            <img src="indian theme.jpg" alt="Indian Food">
            <div class="country-info">
                <h2>INDIA</h2>
                <p>FAMOUS FOODS OF INDIA</p>
                <div class="food-item"><span>Chicken Biryani</span><span>₹250</span></div>
                <div class="food-item"><span>Masala Dosa</span><span>₹120</span></div>
                <div class="food-item"><span>Butter Chicken</span><span>₹280</span></div>
                <div class="food-item"><span>Paneer Tikka</span><span>₹220</span></div>
                <div class="food-item"><span>Indian Thali</span><span>₹300</span></div>
            </div>
        </div>

        <div class="country-card">
            <img src="itallian.jpg" alt="Italian Food">
            <div class="country-info">
                <h2>ITALY</h2>
                <p>FAMOUS FOODS OF ITALY</p>
                <div class="food-item"><span>Pizza</span><span>₹350</span></div>
                <div class="food-item"><span>Pasta</span><span>₹280</span></div>
                <div class="food-item"><span>Lasagna</span><span>₹320</span></div>
                <div class="food-item"><span>Risotto</span><span>₹300</span></div>
                <div class="food-item"><span>Tiramisu</span><span>₹220</span></div>
            </div>
        </div>

        <div class="country-card">
            <img src="china.jpg" alt="Chinese Food">
            <div class="country-info">
                <h2>CHINA</h2>
                <p>FAMOUS FOODS OF CHINA</p>
                <div class="food-item"><span>Dim Sum</span><span>₹200</span></div>
                <div class="food-item"><span>Fried Rice</span><span>₹180</span></div>
                <div class="food-item"><span>Kung Pao Chicken</span><span>₹280</span></div>
                <div class="food-item"><span>Chow Mein</span><span>₹220</span></div>
                <div class="food-item"><span>Peking Duck</span><span>₹450</span></div>
            </div>
        </div>

        <div class="country-card">
            <img src="france.jpg" alt="French Food">
            <div class="country-info">
                <h2>FRANCE</h2>
                <p>FAMOUS FOODS OF FRANCE</p>
                <div class="food-item"><span>Croissant</span><span>₹150</span></div>
                <div class="food-item"><span>Ratatouille</span><span>₹280</span></div>
                <div class="food-item"><span>French Onion Soup</span><span>₹200</span></div>
                <div class="food-item"><span>Crepes</span><span>₹180</span></div>
                <div class="food-item"><span>Macarons</span><span>₹220</span></div>
            </div>
        </div>

        <div class="country-card">
            <img src="THAI.jpg" alt="Thai Food">
            <div class="country-info">
                <h2>THAILAND</h2>
                <p>FAMOUS FOODS OF THAILAND</p>
                <div class="food-item"><span>Pad Thai</span><span>₹250</span></div>
                <div class="food-item"><span>Tom Yum Soup</span><span>₹220</span></div>
                <div class="food-item"><span>Green Curry</span><span>₹280</span></div>
                <div class="food-item"><span>Som Tam</span><span>₹180</span></div>
                <div class="food-item"><span>Mango Sticky Rice</span><span>₹200</span></div>
            </div>
        </div>

        <div class="country-card">
            <img src="mexico.jpg" alt="Mexican Food">
            <div class="country-info">
                <h2>MEXICO</h2>
                <p>FAMOUS FOODS OF MEXICO</p>
                <div class="food-item"><span>Tacos</span><span>₹220</span></div>
                <div class="food-item"><span>Burritos</span><span>₹250</span></div>
                <div class="food-item"><span>Quesadillas</span><span>₹230</span></div>
                <div class="food-item"><span>Enchiladas</span><span>₹280</span></div>
                <div class="food-item"><span>Nachos</span><span>₹180</span></div>
            </div>
        </div>

        <div class="country-card">
            <img src="images.jpg" alt="Japanese Food">
            <div class="country-info">
                <h2>JAPAN</h2>
                <p>FAMOUS FOODS OF JAPAN</p>
                <div class="food-item"><span>Sushi</span><span>₹350</span></div>
                <div class="food-item"><span>Ramen</span><span>₹280</span></div>
                <div class="food-item"><span>Tempura</span><span>₹300</span></div>
                <div class="food-item"><span>Takoyaki</span><span>₹220</span></div>
                <div class="food-item"><span>Mochi</span><span>₹180</span></div>
            </div>
        </div>

    </div>

</body>
    <footer>
        &copy; SARAVANAKUMAR - (26011394)
    </footer>
</html>

menu.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    font-family: Georgia, serif;
    color: white;
    background-image:
        linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
        url("MAIN THEME.jpg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 50px;
}

.brand h1 {
    color: #E8AE55;
    font-size: 35px;
    letter-spacing: 5px;
}

.brand p {
    color: #FFF1D0;
    font-size: 12px;
    letter-spacing: 2px;
    margin-top: 5px;
}

nav {
    display: flex;
    gap: 30px;
}

nav a {
    color: #FFF1D0;
    text-decoration: none;
    font-size: 15px;
    letter-spacing: 2px;
}

nav a:hover {
    color: #E8AE55;
}

.section-title {
    text-align: center;
    color: #E8AE55;
    letter-spacing: 3px;
    margin: 45px 0 30px;
}

.country-container {
    display: flex;
    flex-wrap: nowrap;
    gap: 25px;
    padding: 20px;
    overflow-x: auto;
    align-items: stretch;
}

.country-card {
    width: 320px;
    min-width: 320px;
    background: rgba(20, 15, 10, 0.88);
    border: 2px solid #E8AE55;
    border-radius: 12px;
    overflow: hidden;
    transition: 0.3s;
}

.country-card:hover {
    transform: translateY(-5px);
}

.country-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    display: block;
}

.country-info {
    padding: 22px;
}

.country-info h2 {
    color: #E8AE55;
    font-size: 27px;
    letter-spacing: 3px;
}

.country-info p {
    color: #FFF1D0;
    font-size: 12px;
    letter-spacing: 1px;
    margin-top: 8px;
    margin-bottom: 18px;
}

.food-item {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    align-items: center;
    padding: 14px 0;
    color: #FFF1D0;
    font-size: 14px;
    border-bottom: 1px solid rgba(255,255,255,0.2);
}

.food-item span:last-child {
    color: #E8AE55;
    font-weight: bold;
    white-space: nowrap;
}

.country-container::-webkit-scrollbar {
    height: 8px;
}

.country-container::-webkit-scrollbar-thumb {
    background: #E8AE55;
    border-radius: 10px;
}

.country-container::-webkit-scrollbar-track {
    background: rgba(255,255,255,0.15);
}

@media (max-width: 600px) {
    header {
        flex-direction: column;
        align-items: flex-start;
        gap: 25px;
        padding: 20px;
    }

    nav {
        flex-wrap: wrap;
        gap: 15px;
    }

    nav a {
        font-size: 12px;
    }

    .country-card {
        width: 280px;
        min-width: 280px;
    }

    .section-title {
        font-size: 18px;
    }
}
footer {
    width: 100%;
    background-color: rgba(20, 15, 10, 0.95);
    color: #E8AE55;
    text-align: center;
    padding: 15px;
    font-family: Georgia, serif;
    font-size: 13px;
    letter-spacing: 1px;
    border-top: 1px solid #E8AE55;
}
admin.html

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AAHARA - Admin Team</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

<header>
    <div class="brand">
        <h1>AAHARA</h1>
        <p>DEFINES TASTE AND FLAVOURS</p>
    </div>

    <nav>
        <a href="index.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
</header>

<h2 class="section-title">MEET OUR LEADERS</h2>
<p class="section-description">THE TEAM BEHIND AAHARA</p>

<div class="team-container">

    <div class="team-card">
        <img src="CEO.png" alt="CEO">
        <div class="team-info">
            <h2>SARAVANAKUMAR</h2>
            <p>CEO & FOUNDER</p>
        </div>
    </div>

    <div class="team-card">
        <img src="ROHIT.jpg" alt="Rohit Sharma">
        <div class="team-info">
            <h2>ROHIT SHARMA</h2>
            <p>HEAD OF MARKETING</p>
        </div>
    </div>

    <div class="team-card">
        <img src="LEODASS.jpg" alt="Leo">
        <div class="team-info">
            <h2>LEO</h2>
            <p>BRAND AMBASSADOR</p>
        </div>
    </div>

    <div class="team-card">
        <img src="CMM.jpg" alt="Vijay">
        <div class="team-info">
            <h2>CM VIJAY</h2>
            <p>PUBLIC RELATIONS MANAGER</p>
        </div>
    </div>

    <div class="team-card">
        <img src="SDAM.jpg" alt="Siddharth">
        <div class="team-info">
            <h2>SIDHARTH ABHIMANYU</h2>
            <p>TECHNOLOGY DIRECTOR</p>
        </div>
    </div>

    <div class="team-card">
        <img src="ROLEX.jpg" alt="Rolex">
        <div class="team-info">
            <h2>ROLEX</h2>
            <p>PREMIUM EXPERIENCE DIRECTOR</p>
        </div>
    </div>

    <div class="team-card">
        <img src="sanjeev.jpg" alt="Sanjeev Kapoor">
        <div class="team-info">
            <h2>SANJEEV KAPOOR</h2>
            <p>CHIEF COOK</p>
        </div>
    </div>

</div>

<footer>
    &copy; SARAVANAKUMAR - (26011394)
</footer>

</body>
</html>

admin.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    font-family: Georgia, serif;
    color: white;
    background-image:
        linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
        url("MAIN THEME.jpg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 50px;
}

.brand h1 {
    color: #E8AE55;
    font-size: 35px;
    letter-spacing: 5px;
}

.brand p {
    color: #FFF1D0;
    font-size: 12px;
    letter-spacing: 2px;
    margin-top: 5px;
}

nav {
    display: flex;
    gap: 30px;
}

nav a {
    color: #FFF1D0;
    text-decoration: none;
    font-size: 15px;
    letter-spacing: 2px;
}

nav a:hover {
    color: #E8AE55;
}

.section-title {
    text-align: center;
    color: #E8AE55;
    font-size: 32px;
    letter-spacing: 4px;
    margin-top: 45px;
}

.section-description {
    text-align: center;
    color: #FFF1D0;
    font-size: 13px;
    letter-spacing: 3px;
    margin-top: 12px;
    margin-bottom: 35px;
}

.team-container {
    display: flex;
    flex-wrap: nowrap;
    gap: 25px;
    padding: 20px;
    overflow-x: auto;
    align-items: stretch;
}

.team-card {
    min-width: 280px;
    width: 280px;
    background: rgba(20, 15, 10, 0.9);
    border: 2px solid #E8AE55;
    border-radius: 12px;
    overflow: hidden;
    transition: 0.3s;
    text-align: center;
}

.team-card:hover {
    transform: translateY(-8px);
}

.team-card img {
    width: 100%;
    height: 280px;
    object-fit: cover;
    display: block;
}

.team-info {
    padding: 22px 15px;
}

.team-info h2 {
    color: #E8AE55;
    font-size: 21px;
    letter-spacing: 2px;
}

.team-info p {
    color: #FFF1D0;
    font-size: 11px;
    letter-spacing: 1px;
    margin-top: 12px;
    margin-bottom: 20px;
}

.team-info button {
    background: #E8AE55;
    color: #21170D;
    border: none;
    padding: 12px 22px;
    font-weight: bold;
    letter-spacing: 1px;
    cursor: pointer;
    border-radius: 5px;
}

.team-info button:hover {
    background: #FFF1D0;
}

.team-container::-webkit-scrollbar {
    height: 8px;
}

.team-container::-webkit-scrollbar-thumb {
    background: #E8AE55;
    border-radius: 10px;
}

.team-container::-webkit-scrollbar-track {
    background: rgba(255,255,255,0.15);
}

footer {
    width: 100%;
    background-color: rgba(20, 15, 10, 0.95);
    color: #E8AE55;
    text-align: center;
    padding: 15px;
    font-family: Georgia, serif;
    font-size: 13px;
    letter-spacing: 1px;
    border-top: 1px solid #E8AE55;
    margin-top: 20px;
}

@media (max-width: 600px) {
    header {
        flex-direction: column;
        align-items: flex-start;
        gap: 25px;
        padding: 20px;
    }

    nav {
        flex-wrap: wrap;
        gap: 15px;
    }

    .section-title {
        font-size: 22px;
    }

    .team-card {
        width: 260px;
        min-width: 260px;
    }

    .team-card img {
        height: 250px;
    }

    footer {
        font-size: 11px;
    }
}

contact.html
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AAHARA - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <header>
        <div class="brand">
            <h1>AAHARA</h1>
            <p>DEFINES TASTE AND FLAVOURS</p>
        </div>

        <nav>
            <a href="index.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>
    </header>

    <main>
        <h2 class="section-title">CONTACT US</h2>
        <p class="section-description">WE WOULD LOVE TO HEAR FROM YOU</p>

        <section class="contact-info">

            <div class="info-card">
                <h2>VISIT US AT</h2>
                <p>AAHARA Restaurant</p>
                <p>Chennai, Tamil Nadu</p>
                <p>India</p>
            </div>

            <div class="info-card">
                <h2>OPENING HOURS</h2>
                <p>Monday - Sunday</p>
                <p>11:00 AM - 10:00 PM</p>
            </div>

            <div class="info-card">
                <h2>PHONE</h2>
                <p>Contact Number</p>
                <p>+91 9876543210</p>
            </div>

            <div class="info-card">
                <h2>EMAIL ID</h2>
                <p>Contact Email</p>
                <p>Aaharadefinesfood@aahara.com</p>
            </div>

        </section>
    </main>

    <footer>
        &copy; SARAVANAKUMAR - (26011394)
    </footer>

</body>
</html>

contact.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    font-family: Georgia, serif;
    color: white;
    background-color: black;
    background-image:
        linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
        url("MAIN THEME.jpg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 50px;
}

.brand h1 {
    color: #E8AE55;
    font-size: 35px;
    letter-spacing: 5px;
}

.brand p {
    color: #FFF1D0;
    font-size: 12px;
    letter-spacing: 2px;
    margin-top: 5px;
}

nav {
    text-align: right;
    display: flex;
    gap: 30px;
}

nav a {
    color: #FFF1D0;
    font-size: 15px;
    text-decoration: none;
    letter-spacing: 2px;
}

nav a:hover {
    color: #E8AE55;
}

main {
    background-color: rgba(0, 0, 0, 0.45);
    padding: 35px 20px;
    min-height: 65vh;
}

.section-title {
    color: #E8AE55;
    font-size: 45px;
    text-align: center;
    letter-spacing: 4px;
    margin-bottom: 15px;
}

.section-description {
    color: #FFF1D0;
    text-align: center;
    letter-spacing: 2px;
    margin-bottom: 40px;
}

.contact-info {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 25px;
}

.info-card {
    background-color: rgba(20, 15, 10, 0.9);
    border: 1px solid #E8AE55;
    border-radius: 10px;
    width: 230px;
    padding: 25px 15px;
    text-align: center;
    transition: 0.3s;
}

.info-card:hover {
    transform: translateY(-5px);
}

.info-card h2 {
    color: #E8AE55;
    font-size: 18px;
    letter-spacing: 2px;
    margin-bottom: 20px;
}

.info-card p {
    color: #FFF1D0;
    font-size: 14px;
    line-height: 1.8;
}

footer {
    background-color: rgba(20, 15, 10, 0.95);
    color: #E8AE55;
    text-align: center;
    padding: 18px 10px;
    font-size: 12px;
    letter-spacing: 1px;
    border-top: 1px solid #E8AE55;
}

@media (max-width: 600px) {
    header {
        flex-direction: column;
        align-items: flex-start;
        gap: 25px;
        padding: 20px;
    }

    nav {
        flex-wrap: wrap;
        gap: 15px;
    }

    .section-title {
        font-size: 30px;
    }

    .info-card {
        width: 100%;
        max-width: 300px;
    }

    footer {
        font-size: 10px;
        line-height: 1.8;
    }
}
footer {
    width: 100%;
    background-color: rgba(20, 15, 10, 0.95);
    color: #E8AE55;
    text-align: center;
    padding: 15px;
    font-family: Georgia, serif;
    font-size: 13px;
    letter-spacing: 1px;
    border-top: 1px solid #E8AE55;
}


```


## OUTPUT:
![alt text](<aahara/aaharaapp/Screenshot 2026-11-30 110419.png>)
![alt text](<aahara/aaharaapp/Screenshot 2026-11-30 110506.png>)

![alt text](<aahara/aaharaapp/Screenshot 2026-11-30 110534.png>)

![alt text](<aahara/aaharaapp/Screenshot 2026-11-30 110557.png>)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
