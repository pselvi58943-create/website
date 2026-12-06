# Ex.05 Restaurant Website
# Date:24/10/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```<!DOCTYPE html>
<html>
<head>
<title>Restaurant</title>
<style>
body{text-align:center;font-family:Arial;background:#fff3e0}
.card{display:inline-block;width:220px;background:white;margin:10px;padding:10px;border-radius:15px}
img{width:100%;height:140px;border-radius:10px}
button{background:orange;color:white;border:none;padding:8px 20px;border-radius:20px;cursor:pointer}
</style>
</head>
<body>
<h1>🍽️ Amma Restaurant</h1>
<p>Best Food in Chennai</p>

<div class="card">
<img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=500">
<h3>Chicken Biryani</h3><p>Rs.180</p>
<button onclick="order('Chicken Biryani')">Order</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?w=500">
<h3>Dosa</h3><p>Rs.70</p>
<button onclick="order('Dosa')">Order</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=500">
<h3>Meals</h3><p>Rs.120</p>
<button onclick="order('Meals')">Order</button>
</div>

<script>
function order(item){
  alert(item + " Ordered Successfully!");
}
</script>
</body>
</html>
```
# OUTPUT:

<img width="1365" height="724" alt="Screenshot 2026-12-06 150457" src="https://github.com/user-attachments/assets/11ca26b3-30a4-45f4-bf2c-58df833057ce" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
