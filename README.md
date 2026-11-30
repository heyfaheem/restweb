# Ex.05 Complex Problem: Restaurant Website
## Date:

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

##home.html
~~~
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Home</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="administration.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>VANGA SAPDUVOM</h1>
  <h2>Sooru than Mukkiyam!</h2>
  <p class="quote"><b>EAT HEALTHY, STAY HEALTHY!!!</b></p>
  <p>One who knows hunger knows the value of a handful of rice; do not waste food.</p>

  <div class="pics">
    <img src="c:\Users
\acer\Downloads\images (1).jpg" alt="Food picture 1">
    <img src="c:\Users\acer\Downloads\59fee38f-9b5d-412a-919f-865eb1044897_image139d8b7a3361484fc9804abc19e70505ac.avif" alt="Food picture 2">
  </div>
<div class="footer">&copy; FAHEEM-26007484</div>
</body>
</html>
~~~
# home.css
~~~
body {
    margin: 0;
    padding-bottom: 50px;
    background-color: #222;
    background-image: url("ok.jpeg");
    background-size: cover;
    background-attachment: fixed;
    color: gold;
    font-family: Arial, sans-serif;
}
.nav {
    background-color: pink;
    width: 100%;
    padding: 10px 0;
    text-align: center;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 10;
}
.nav a {
    color: darkblue;
    margin: 0 20px;
    text-decoration: none;
    font-weight: bold;
}
.footer {
    background-color: coral;
    color: black;
    width: 100%;
    text-align: center;
    padding: 3px 0;
    position: fixed;
    bottom: 0;
    left: 0;
}
h1 {
    color: whitesmoke;
    font-size: 80px;
    margin: 80px 0 0 20px;
}
h2 {
    font-weight: normal;
    font-size: 35px;
    margin: 0 0 0 25px;
}
p {
    text-align: center;
    font-size: 18px;
}
.pics {
    text-align: center;
}
.pics img {
    width: 400px;
    height: 200px;
    object-fit: cover;
    margin: 20px;
}
~~~
## menu.html
~~~
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Menu</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="administration.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>MENU</h1>

  <div class="cards">
    <div class="card"><img src="https://www.awesomecuisine.com/wp-content/uploads/2009/06/Plain-Dosa.jpg" alt="Dosa"><h3>Dosa</h3><p>Rs. 50</p></div>
    <div class="card"><img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSkqGNafvCSKd94aVXqoMMbzKpQVV9MQNO6OBRX_1DaTA&s=10" alt="Idly"><h3>Idly</h3><p>Rs. 10</p></div>
    <div class="card"><img src="https://th.bing.com/th/id/OIP.Q382i9jLNu_WEa3IwC_LWQHaFj?w=246&h=186&c=7&r=0&o=7&dpr=1.5&pid=1.7&rm=3" alt="Parotta"><h3>Parotta</h3><p>Rs. 20</p></div>
    <div class="card"><img src="data:image/jpeg;base64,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"><h3>Chapathi</h3><p>Rs. 20</p></div>
    <div class="card"><img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRrHFbujL2Xf5blKayJyYiDoDXDcL7bdocM4pWPHbc6qg&s=10"><h3>Chicken Biriyani</h3><p>Rs. 170</p></div>
  </div>

  <div class="footer">&copy; FAHEEM 26007484</div>
</body>
</html>
~~~
##menu.css
~~~
body {
    margin: 0;
    padding-bottom: 50px;
    background-color: #222;
    background-image: url("ok.jpeg");
    background-size: cover;
    background-attachment: fixed;
    color: gold;
    font-family: Arial, sans-serif;
}
.nav {
    background-color: pink;
    width: 100%;
    padding: 10px 0;
    text-align: center;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 10;
}
.nav a {
    color: darkblue;
    margin: 0 20px;
    text-decoration: none;
    font-weight: bold;
}
.footer {
    background-color: coral;
    color: black;
    width: 100%;
    text-align: center;
    padding: 3px 0;
    position: fixed;
    bottom: 0;
    left: 0;
}
h1 {
    color: whitesmoke;
    font-size: 80px;
    margin: 80px 0 0 20px;
}
h2 {
    font-weight: normal;
    font-size: 35px;
    margin: 0 0 0 25px;
}
p {
    text-align: center;
    font-size: 18px;
}
.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
    padding-bottom: 60px;
}
.card {
    background: blueviolet;
    text-align: center;
    font-size: 18px;
    border-radius: 10px;
    padding: 20px;
    width: 150px;
    border: 3px solid rebeccapurple;
}
.card img {
    width: 150px;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}
~~~
## contact html
~~~
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Contact</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="administration.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>CONTACT</h1>

  <table class="contact-table">
    <tr>
      <th>Visit us at</th>
      <td>Sooru Mukkiyam, Saveetha Nagar, Thandalam, Chennai</td>
    </tr>
    <tr>
      <th>Phone</th>
      <td>+91 9092114116</td>
    </tr>
    <tr>
      <th>Email ID</th>
      <td>sooru123@gmail.com</td>
    </tr>
  </table>

  <div class="footer">&copy; FAHEEM - 26007484</div>
</body>
</html>
~~~
## contact css
~~~
body {
    margin: 0;
    padding-bottom: 50px;
    background-color: #222;
    background-image: url("ok.jpeg");
    background-size: cover;
    background-attachment: fixed;
    color: gold;
    font-family: Arial, sans-serif;
}
.nav {
    background-color: pink;
    width: 100%;
    padding: 10px 0;
    text-align: center;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 10;
}
.nav a {
    color: darkblue;
    margin: 0 20px;
    text-decoration: none;
    font-weight: bold;
}
.footer {
    background-color: coral;
    color: black;
    width: 100%;
    text-align: center;
    padding: 3px 0;
    position: fixed;
    bottom: 0;
    left: 0;
}
h1 {
    color: whitesmoke;
    font-size: 80px;
    margin: 80px 0 0 20px;
}
h2 {
    font-weight: normal;
    font-size: 35px;
    margin: 0 0 0 25px;
}
p {
    text-align: center;
    font-size: 18px;
}
.contact-table {
    margin: 30px auto 80px;
    width: 90%;
    max-width: 700px;
    border-collapse: collapse;
    background: blueviolet;
    color: gold;
    font-size: 20px;
}
.contact-table th,
.contact-table td {
    border: 3px solid rebeccapurple;
    padding: 15px 20px;
    text-align: left;
}
.contact-table th {
    width: 35%;
    color: whitesmoke;
}
~~~
~~~
## adminirstration.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Administration</title>
  <link rel="stylesheet" href="administration.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="administration.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>ADMINISTRATION TEAM</h1>

  <div class="cards">
    <div class="card"><img src="c:\Users\acer\AppData\Local\Packages\5319275A.WhatsAppDesktop_cv1g1gvanyjgm\LocalState\sessions\E34EA5E253971B0B427358CC7F7BD54306E1EEB3\transfers\2026-48\WhatsApp Image 2026-11-30 at 6.11.11 PM.jpeg" alt="FAHEEM"><h3>FAHEEM</h3><p>FOUNDER</p></div>
    <div class="card"><img src="c:\Users\acer\Downloads\WhatsApp Image 2026-11-30 at 6.13.15 PM.jpeg" alt="HARI"><h3>HARI</h3><p>Manager</p></div>
    <div class="card"><img src="1" alt="ELON MUSK"><h3>ELON MUSK</h3><p>CEO</p></div>
    <div class="card"><img src="wdearfe" alt="Jack ma"0><h3>Jack ma</h3><p>Executive Chef</p></div>
  </div>

  <div class="footer">&copy; FAHEEM-26007484</div>
</body>
</html>

## administration.css

body {
    margin: 0;
    padding-bottom: 50px;
    background-color: #222;
    background-image: url("ok.jpeg");
    background-size: 300px;
    background-attachment: fixed;
    color: gold;
    font-family: Arial, sans-serif;
}
.nav {
    background-color: pink;
    width: 100%;
    padding: 10px 0;
    text-align: center;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 10;
}
.nav a {
    color: darkblue;
    margin: 0 20px;
    text-decoration: none;
    font-weight: bold;
}
.footer {
    background-color: coral;
    color: black;
    width: 100%;
    text-align: center;
    padding: 3px 0;
    position: fixed;
    bottom: 0;
    left: 0;
~~~

## OUTPUT:
<img width="949" height="443" alt="image" src="https://github.com/user-attachments/assets/9208c893-8c4e-414e-8a36-052ddfaf349d" />

<img width="941" height="437" alt="image" src="https://github.com/user-attachments/assets/b43f3b6f-81bc-4292-8520-59ed793a667a" />


<img width="948" height="438" alt="image" src="https://github.com/user-attachments/assets/b03c63a4-8097-4cb5-ae14-0451b8b5cf15" />
<img width="959" height="434" alt="image" src="https://github.com/user-attachments/assets/61d82d74-7637-4052-9827-23c06fb7c509" />






## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
