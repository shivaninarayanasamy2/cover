# Ex.06 Book Front Cover Page Design
## Date:03.12.2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<html>
<head>
    <title>Book Front Cover</title>

    <style>
        body {
            background-color: #e6e6e6;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        .book-cover {
            width: 350px;
            height: 550px;
            background: linear-gradient(
                135deg,
                #1b263b,
                #415a77
            );
            color: white;
            text-align: center;
            padding: 20px;
            box-sizing: border-box;
            border: 5px solid #d4af37;
            box-shadow: 8px 8px 15px gray;
            position: relative;
            overflow: hidden;
        }

        .book-cover h3 {
            color: #d4af37;
            letter-spacing: 3px;
            font-size: 13px;
            margin-top: 15px;
        }

        .book-cover h1 {
            font-size: 30px;
            margin-top: 65px;
            text-transform: uppercase;
            line-height: 1.3;
        }

        .book-cover p {
            font-size: 14px;
            font-style: italic;
            line-height: 1.6;
            margin-top: 20px;
        }

        /* Author Photograph */

        .book-cover img {
            position: absolute;
            bottom: 20px;
            left: 20px;

            width: 80px;
            height: auto;
            max-height: 110px;

            object-fit: contain;
            object-position: center;

            border: 3px solid #d4af37;
            border-radius: 5px;

            display: block;
        }

        /* Author Name */

        .author {
            position: absolute;
            bottom: 55px;
            right: 20px;

            font-size: 15px;
            letter-spacing: 1px;
            color: #d4af37;
            font-weight: bold;
        }

    </style>
</head>

<body>

    <div class="book-cover">

        <h3>THE CLASSIC EDITION</h3>

        <h1>The Art of Living</h1>

        <p>
            Discover the beauty of life,
            dreams and imagination.
        </p>

        <img src="photo.jpeg" alt="Author Photograph">

        <div class="author">
            BY SHIVANI N
        </div>

    </div>

</body>
</html>
```
## OUTPUT:
![alt text](<Screenshot (57).png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
