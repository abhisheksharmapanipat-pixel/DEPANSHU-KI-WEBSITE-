# DEPANSHU-KI-WEBSITE-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Luxury 3D Store</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:linear-gradient(135deg,#0f2027,#203a43,#2c5364);
color:white;
overflow-x:hidden;
}

header{
text-align:center;
padding:20px;
font-size:28px;
font-weight:600;
letter-spacing:2px;
}

.products{
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:30px;
padding:40px;
}

.card{
width:250px;
height:350px;
background:rgba(255,255,255,0.08);
backdrop-filter:blur(20px);
border-radius:20px;
padding:20px;
transition:0.4s;
transform-style:preserve-3d;
}

.card:hover{
transform:rotateY(10deg) rotateX(10deg) scale(1.05);
}

.card img{
width:100%;
border-radius:15px;
}

.card h3{
margin-top:10px;
}

.btn{
margin-top:10px;
display:inline-block;
padding:10px 20px;
background:#00ffcc;
color:black;
border-radius:20px;
text-decoration:none;
font-weight:bold;
}

.form-section{
text-align:center;
margin-top:40px;
}

input{
padding:10px;
margin:10px;
border:none;
border-radius:10px;
width:250px;
}

button{
padding:10px 20px;
border:none;
border-radius:20px;
background:#ffcc00;
font-weight:bold;
cursor:pointer;
}
</style>
</head>

<body>

<header>✨ Ultra Luxury Store ✨</header>

<section class="products">

<div class="card">
<img src="https://i.ibb.co/7Yp9K1m/shoes.jpg">
<h3>Premium Shoes</h3>
<p>₹1999</p>
<a class="btn" href="https://wa.me/9050953173?text=I want Premium Shoes">Buy Now</a>
</div>

<div class="card">
<img src="https://i.ibb.co/3rZ6z9G/watch.jpg">
<h3>Luxury Watch</h3>
<p>₹4999</p>
<a class="btn" href="https://wa.me/9050953173?text=I want Luxury Watch">Buy Now</a>
</div>

<div class="card">
<img src="https://i.ibb.co/1v9nZ3y/jacket.jpg">
<h3>Stylish Jacket</h3>
<p>₹2999</p>
<a class="btn" href="https://wa.me/9050953173?text=I want Jacket">Buy Now</a>
</div>

</section>

<!-- Affiliate Form -->
<div class="form-section">
<h2>💸 Affiliate Partner Form</h2>

<input type="text" id="name" placeholder="Your Name"><br>
<input type="text" id="code" placeholder="Affiliate Code"><br>

<button onclick="submitForm()">Submit</button>

</div>

<script>
function submitForm(){
let name = document.getElementById("name").value;
let code = document.getElementById("code").value;

let msg = `Affiliate Signup:%0AName: ${name}%0ACode: ${code}`;

window.open(`https://wa.me/9050953173?text=${msg}`);
}
</script>

</body>
</html>
