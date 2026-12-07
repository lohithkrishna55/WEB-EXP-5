# Ex.05 Complex Problem: Restaurant Website
## Date: 07/12/2026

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
home.html:

<html>
<head>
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
   <img src="chef.jpg" width="286" height="350" alt="Chef Image">
   <img src="restaurant.jpg" width="286" height="350" alt="Restaurant Image">
">
  </div>

  <div class="footer">&copy; LOHITH KRISHNA S-(26007644)</div>
</body>
</html>

contact.html:

<html>
<head>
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

  <div class="info">
    <h2>Visit us at:</h2>
    <p>Vanga Sapduvom<br>123, teacher's colony,<br>kodungaiyur, chennai-118</p>

    <h2>Phone:</h2>
    <p>+91 7397343738</p>

    <h2>Email ID:</h2>
    <p>sooru123@gmail.com</p>
  </div>

  <div class="footer">&copy; LOHITH KRISHNA S-(26007644)</div>
</body>
</html>

administration.html:

<html>
<head>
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
    <div class="card" align="center"><img src="lohith krishna.jpeg" height="1422" alt="image" src="https://github.com/user-attachments/assets/28974d15-ca92-405c-b84d-3a6f8447f28f" />
" ><h3>LOHITH KRISHNA S</h3><p>FOUNDER</p></div>
    <div class="card" align="center"><img src="c:\Users\acer\Downloads\sheru bhai.jpg" ><h3>SHERU BHAI</h3><p>Manager</p></div>
    <div class="card" align="center"><img src="spidey.jpeg" ><h3>SPIDEY</h3><p>CEO</p></div>
    <div class="card" align="center"><img src="c:\Users\acer\Downloads\kakashi.jpg" ><h3>KAKASHI</h3><p>Executive Chef</p></div>
  </div>

  <div class="footer">&copy; LOHITH KRISHNA S-(26007644)</div>
</body>
</html>

menu.html:

<html>
<head>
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
    <div class="card"><img src="dosa.jpg"><h3>Dosa</h3><p>Rs. 50</p></div>
    <div class="card"><img src="idli.jpg"><h3>Idly</h3><p>Rs. 10</p></div>
    <div class="card"><img src="parotta.jpg"><h3>Parotta</h3><p>Rs. 20</p></div>
    <div class="card"><img src="c:\Users\acer\Downloads\chapati.jpg"><h3>Chapathi</h3><p>Rs. 20</p></div>
    <div class="card"><img src="c:\Users\acer\Downloads\biriyani.jpg"><h3>Chicken Biriyani</h3><p>Rs. 170</p></div>
  </div>

  <div class="footer">&copy; LOHITH KRISHNA S-(26007644)</div>
</body>
</html>

home.css:


body 
{
    margin: 0;
    background-image: url("bg.jpg");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(114, 74, 225); 
}
.nav 
{ 
    background-color: pink; 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    text-align: center; 
    position: fixed; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: coral; 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}


h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 0 0 0 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}

menu.css:


body 
{
    margin: 0;
    background-image: url("bg.jpg");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(26, 42, 189); 
}
.nav 
{ 
    background-color: pink; 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    text-align: center; 
    position: fixed; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: coral; 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}


h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 0 0 0 25px; 
}
p 
{ 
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
    border: 3px rebeccapurple;
}
.card img {
    width: 150px;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}

administration.css:

body 
{
    margin: 0;
    background-image: url(bg.jpg);
    background-size: 300px; 
    background-attachment: fixed;  
    color: rgb(17, 52, 180); 
}
.nav 
{ 
    background-color: pink; 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    text-align: center; 
    position: fixed; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: coral; 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}


h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 0 0 0 25px; 
}
p 
{ 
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
    border: 3px rebeccapurple;
}
.card img {
    width: 150px;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}

.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}


contact.css:


body 
{
    margin: 0;
    background-image: url("bg.jpg");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(18, 11, 209); 
}
.nav 
{ 
    background-color: pink; 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    text-align: center; 
    position: fixed; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: coral; 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}


h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 0 0 0 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}

```


## OUTPUT:

<img width="1920" height="1080" alt="Screenshot 2026-12-07 221600" src="https://github.com/user-attachments/assets/1c959d1d-ed02-4990-b730-c161afbbffda" />
<img width="1920" height="1080" alt="Screenshot 2026-12-07 221612" src="https://github.com/user-attachments/assets/eb97af34-acfa-46f2-ac3b-e81a4da72939" />
<img width="1920" height="1080" alt="Screenshot 2026-12-07 222346" src="https://github.com/user-attachments/assets/45bf503d-921f-42e6-95de-0d861ef2915b" />
<img width="1920" height="1080" alt="Screenshot 2026-12-07 222357" src="https://github.com/user-attachments/assets/701bbeda-414e-4ac0-914f-fbd5511e2c51" />




## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
