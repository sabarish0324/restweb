# Ex.05 Complex Problem: Restaurant Website
## Date:18/12/2026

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
home.html
```
HTML
<html>
    <head>
        <title>THE HERITAGE GRILL</title>
        <link rel="stylesheet" href="home.css">
    </head>

    <body >
      <div class="container">
        <!-- Navigation Bar -->
        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <div class="heading">
            <h1 >THE HERITAGE GRILL</h1>
            <h2>Experience the best culinary delights in town!</h2>
        </div>
        
        <p class="quot">"Welcome to Foodie's Paradise – Experience the Taste of Happiness!"

        </p>

        <p class="d">
           "" Welcome to our restaurant, We serve freshly prepared dishes with love, bringing you a wonderful dining experience with every bite.""
        </p>

        <div class="gallery">
            <div class="interior">
                <img src="i1.jpeg">
            </div>

            <div class="interiror">
                <img src="i2.jpeg">
            </div>
        </div>
        <div class="footer">
            &copy; Sabarishwarar S.P (26010660)
        </div>


    </body>
    
 
</html>
```
home.css
```
body {
            background-image: url("BA GR.jpeg");
            background-size: 100% 400px;
            background-repeat: no-repeat;
            background-size: cover;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
    
        
        }
        
          

        h1 {
          font-size: 100px;
          color: #a8f0e7;
          text-align: center;
          margin-top: 15px;
          letter-spacing: 4px;
        }

        h2{
            font-size: 42px;
            text-align: center;
            color: white;
            font-style: italic;
        }

        .quot {
             font-size: 23px;
             font-style: italic;
             margin-top: 22px;
             text-align: center;
             color: antiquewhite;
        }
        .d{
            font-size: 22px;
            font-style: italic;
            margin-top: 22px;
            text-align: center;
            color: antiquewhite;
        }
         .nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
           
         
        }

        .nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
        }

       
        .gallery {
            display: flex;
            justify-content: space-around;
            gap: 40px;
            margin: 30px auto;
            width: 90%;
        }

        .interior img, .interiror img {
             width: 100%;
             height: 350px;
            object-fit: cover;
        }


        .footer
        {
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            position: none;
            bottom: 0;
            width: 100%;
        }

```
menu.html
```
HTML

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Admin</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>

   <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
    </div>


    <div class="heading">
            <h1 >MENU</h1>
          
    </div>
    

    <div class="cards">

        <div class="card">
            <img src="bbq.jpeg">
            <h2>BBQ</h2>
            <p>Rs.200</p>
        </div>

        <div class="card">
            <img src="kfc.jpeg">
            <h2>CRISPY CHICKEN</h2>
            <p>Rs.450</p>
        </div>

        <div class="card">
            <img src="bur.jpeg" >
            <h2>BURGER</h2>
            <p>Rs.250</p>
        </div>

        <div class="card">
            <img src="fr.jpeg" >
            <h2>FRENCH FRIES</h2>
            <p>Rs.200</p>
        </div>

        <div class="card">
            <img src="sha.jpeg">
            <h2>SHAWARMA</h2>
            <p>Rs.150</p>
        </div>
       

        <div class="card">
            <img src="taco.jpeg" >
            <h2>TACO</h2>
            <p>Rs.400</p>
        </div>

         <div class="card">
            <img src="waf.jpeg" >
            <h2>WAFFLE</h2>
            <p>Rs.150</p>
        </div>

         <div class="card">
            <img src="wing.jpeg" >
            <h2>CHICKEN WINGS</h2>
            <p>Rs.250</p>
        </div>


       

    </div>

    <div class="footer">
            &copy; Sabarishwarar S.P (26010660)
    </div>

  
</body>
</html>

```
menu.css
```
body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
         }


        body {
            background-image: url("BA GR.jpeg");
            background-size: 100% 400px;
            background-repeat: no-repeat;
            background-size: cover;
        }
          



        .nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
         
        }

       
        .nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
        }

        h1 {
          font-size: 100px;
          color: #a8f0e7;
          text-align: left;
          margin-top: 15px;
          letter-spacing: 4px;
        }

        h2{
            font-style: italic;
        }

        .cards {
           display: grid;
           grid-template-columns: repeat(8, 1fr);
           gap: 12px;
           padding: 0 20px;
        }

        .card {
            background-color: beige;
            border-radius: 12px;
            padding: 20px;
            text-align: center;
            min-width: 0;
        }

        .card img {
              width: 100%;
              height: 190px;
              object-fit: cover;
              border-radius: 10px;
        }

        .card h2 {
            font-size: 24px;
            margin-top: 12px;
            margin-bottom: 15px;
        }

        .card p {
            font-size: 16px;
            margin-bottom: 2px;
        }



        .footer{
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            position: Fixed;
            bottom: 0;
            width: 100%;
        }
```
admin.html
```
<html>
<head>
    <meta charset="UTF-8">
    <title>Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

   <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
    </div>


    
    <h1 >ADMIN</h1>
          
    
  <CENTER>  

    <div class="cards" >

        <div class="card">
            <img src="me.jpeg">
            <h2>OWNER</h2>
          
        </div>

        <div class="card">
            <img src="ak.jpg">
            <h2>FOUNDER</h2>
         
        </div>

        <div class="card">
            <img src="vj.jpg" >
            <h2>CO-FOUNDER</h2>
            
        </div>

        <div class="card">
            <img src="rs.jpg" >
            <h2>MANAGER</h2>
          
        </div>

        <div class="card">
            <img src="sr.jpg">
            <h2>CASHIER</h2>
         
        </div>
       

    </div>
  </CENTER>

    <div class="footer">
            &copy; Sabarishwarar S.P (26010660)
    </div>


</body>
</html>   


```
admin.css
```
 body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }

        
        body {
            background-image: url("BA GR.jpeg");
            background-size: 100% 400px;
            background-repeat: no-repeat;
            background-size: cover;
        }
          

        h1{
          font-size: 100px;
          color: #a8f0e7;
          text-align: left;
          margin-top: 15px;
          letter-spacing: 4px;
        }

        h2{
            font-style: italic;
        }


       .nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
         
        }

       
        .nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
            
        }

        .cards {
           display: grid;
           
           gap: 12px;
           padding: 0 20px;
           align-items: center;
           justify-content: center;
           display: inline-block;
           
        }

        .card {
            background-color: beige;
            border-radius: 12px;
            padding: 20px;
            text-align: center;
            min-width: 0;
            display: inline-block;
            margin: 20px;

        }

        .card img {
              width: 100%;
              height: 190px;
              object-fit: cover;
              border-radius: 10px;
        }

        .card h2 {
            font-size: 24px;
            margin-top: 12px;
            margin-bottom: 15px;
        }

        .card p {
            font-size: 16px;
            margin-bottom: 2px;
        }


        .footer{
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            position: fixed;
            bottom:0;
            width: 100%;
        }
```
contact.html
```
<html>
    <head>
        <title>CONTACT</title>
        <link rel="stylesheet" href="CONTACT.CSS">

    </head>
   
    <body>
         
        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1 class="h1">CONTACT </h1>


        <div class="details">
            <h2>Visit us at:</h2>
            <p>
                Gandhi Nagar,<br>
                Poonamalle,<br>
                Chennai.<br><br>
            </p>

            <h2>Phone:</h2>
            <p>+91 9876543210</p>

            <h2>Email ID:</h2>
            <p>Sabarishwarar123@gmail.com</p>
        </div>

        <div class="footer">
            &copy; Sabarishwarar S.P (26010660)
        </div>

    </body>
</html>
```
contact.css
```
body {
            background-image: url("BA GR.jpeg");
            background-size: 100% 400px;
            background-repeat: no-repeat;
            background-size: cover;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
        
        }
        
          

        h1 {
          font-size: 100px;
          color: #a8f0e7;
          text-align: left;
          margin-top: 15px;
          letter-spacing: 4px;
        }

        h2{
            font-size: 42px;
            text-align: left;
            color: white;
            font-style: italic;
        }
        p
        {
           color: white;
        }

        

        .quot {
             font-size: 23px;
             font-style: italic;
             margin-top: 22px;
             text-align: center;
             color: antiquewhite;
        }
        .d{
            font-size: 22px;
            font-style: italic;
            margin-top: 22px;
            text-align: center;
            color: antiquewhite;
        }
         .nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
           
         
        }

        .nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
        }

       
        .gallery {
            display: flex;
            justify-content: space-around;
            gap: 40px;
            margin: 30px auto;
            width: 90%;
        }

        .interior img, .interiror img {
             width: 100%;
             height: 350px;
            object-fit: cover;
        }


        .footer
        {
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            position: none;
            bottom: 0;
            width: 100%;
        }
```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
