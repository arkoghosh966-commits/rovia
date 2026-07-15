o<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rovia | Premium Room Decoration</title>

<link rel="stylesheet" href="style.css">

</head>

<body>

<header>

<div class="logo">

<img src="logo.png" alt="Rovia Logo" width="70">

<h2>ROVIA</h2>

</div>

<nav>

<a href="#home">Home</a>

<a href="#about">About</a>

<a href="#products">Products</a>

<a href="#gallery">Gallery</a>

<a href="#contact">Contact</a>

<a href="admin.html" class="admin">Admin</a>

</nav>

</header>

<section class="hero" id="home">

<h1>Premium Room Decoration Items</h1>

<p>Decorate Your Dream Room With Rovia</p>

<a href="#products" class="btn">Shop Now</a>

</section>

<section id="about">

<h2>About Rovia</h2>

<p>
Rovia is a premium room decoration brand offering stylish wall clocks,
LED moon lights, home décor items and unique decorative products.
</p>

</section>

<section id="products">

<h2>Our Products</h2>

<div class="products">

<div class="card">

<img src="37945.jpg">

<h3>Moon Wall Clock</h3>

<p>৳2500</p>

<button>Order Now</button>

</div>

<div class="card">

<img src="37944.jpg">

<h3>Custom Moon Clock</h3>

<p>৳2800</p>

<button>Order Now</button>

</div>

<div class="card">

<img src="37943.jpg">

<h3>LED Moon Light</h3>

<p>৳2300</p>

<button>Order Now</button>

</div>

</div>

</section>

<section id="gallery">

<h2>Gallery</h2>

<p>Beautiful Room Decoration Collection</p>

</section>

<section id="contact">

<h2>Contact Us</h2>

<p>📞 01344746718</p>

<p>💬 WhatsApp: 01344746718</p>

<p>Owner : Srabon</p>

</section>

<footer>

<p>© 2026 Rovia. All Rights Reserved.</p>

</footer>

<script src="script.js"></script>

</body>
</html>
style.css// =========================
// Rovia Premium Script
// =========================

// Smooth scroll
document.querySelectorAll('a[href^="#"]').forEach(link=>{
    link.addEventListener("click",function(e){
        e.preventDefault();

        const target=document.querySelector(this.getAttribute("href"));

        if(target){
            target.scrollIntoView({
                behavior:"smooth"
            });
        }

    });
});

// Product Button

document.querySelectorAll(".card button").forEach(btn=>{

btn.onclick=function(){

alert("Thank you for choosing Rovia.\n\nWhatsApp Order System Coming Soon.");

}

});

// Scroll To Top Button

const topBtn=document.createElement("button");

topBtn.innerHTML="⬆";

document.body.appendChild(topBtn);

topBtn.style.position="fixed";
topBtn.style.right="20px";
topBtn.style.bottom="20px";
topBtn.style.width="55px";
topBtn.style.height="55px";
topBtn.style.borderRadius="50%";
topBtn.style.border="none";
topBtn.style.background="#D4AF37";
topBtn.style.color="#fff";
topBtn.style.fontSize="22px";
topBtn.style.cursor="pointer";
topBtn.style.display="none";
topBtn.style.boxShadow="0 5px 15px rgba(0,0,0,.3)";

window.addEventListener("scroll",()=>{

if(window.scrollY>300){

topBtn.style.display="block";

}else{

topBtn.style.display="none";

}

});

topBtn.onclick=()=>{

window.scrollTo({

top:0,

behavior:"smooth"

});

};

// Welcome Message

window.onload=function(){

console.log("Welcome To Rovia");

};

// Simple Fade Animation

const cards=document.querySelectorAll(".card");

const observer=new IntersectionObserver(entries=>{

entries.forEach(entry=>{

if(entry.isIntersecting){

entry.target.style.opacity="1";
entry.target.style.transform="translateY(0px)";

}

});

});

cards.forEach(card=>{

card.style.opacity="0";
card.style.transform="translateY(50px)";
card.style.transition=".6s";

observer.observe(card);

});<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Rovia Admin Panel</title>

<link rel="stylesheet" href="admin.css">

</head>

<body>

<div class="login-box">

<img src="logo.png" class="logo">

<h1>ROVIA</h1>

<h3>Admin Login</h3>

<form id="loginForm">

<input
type="email"
id="email"
placeholder="Email"
required>

<input
type="password"
id="password"
placeholder="Password"
required>

<button type="submit">
Login
</button>

</form>

<p id="msg"></p>

</div>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>

<script src="firebase.js"></script>

<script src="admin.js"></script>

</body>
</html>*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:linear-gradient(135deg,#ffffff,#f8f1d4,#d4af37);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.login-box{
    width:380px;
    background:#fff;
    padding:35px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 30px rgba(0,0,0,.2);
}

.logo{
    width:90px;
    margin-bottom:15px;
}

h1{
    color:#d4af37;
    margin-bottom:5px;
}

h3{
    color:#444;
    margin-bottom:25px;
}

input{
    width:100%;
    padding:14px;
    margin:10px 0;
    border:2px solid #d4af37;
    border-radius:10px;
    outline:none;
    font-size:16px;
}

button{
    width:100%;
    padding:14px;
    background:#d4af37;
    color:#fff;
    border:none;
    border-radius:10px;
    font-size:17px;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    background:#000;
}

#msg{
    margin-top:15px;
    color:red;
    font-weight:bold;
}

@media(max-width:500px){

.login-box{
    width:92%;
}

}// Firebase Configuration

const firebaseConfig = {

  apiKey: "YOUR_API_KEY",

  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",

  projectId: "YOUR_PROJECT_ID",

  storageBucket: "YOUR_PROJECT_ID.appspot.com",

  messagingSenderId: "YOUR_SENDER_ID",

  appId: "YOUR_APP_ID"

};

// Initialize Firebase

firebase.initializeApp(firebaseConfig);

// Firebase Services

const auth = firebase.auth();

const db = firebase.firestore();// =============================
// Rovia Admin Login
// =============================

const loginForm = document.getElementById("loginForm");
const msg = document.getElementById("msg");

loginForm.addEventListener("submit", function(e){

    e.preventDefault();

    const email = document.getElementById("email").value;
    const password = document.getElementById("password").value;

    auth.signInWithEmailAndPassword(email, password)

    .then((userCredential)=>{

        msg.style.color="green";
        msg.innerHTML="Login Successful...";

        setTimeout(()=>{

            window.location.href="dashboard.html";

        },1000);

    })

    .catch((error)=>{

        msg.style.color="red";
        msg.innerHTML=error.message;

    });

});<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Rovia Admin Dashboard</title>

<link rel="stylesheet" href="dashboard.css">

</head>

<body>

<div class="sidebar">

<h2>ROVIA</h2>

<a href="#">🏠 Dashboard</a>

<a href="#">➕ Add Product</a>

<a href="#">📦 Products</a>

<a href="#">🖼 Gallery</a>

<a href="#">⭐ Reviews</a>

<a href="#">📞 Contact</a>

<a href="#">⚙ Settings</a>

<a href="#" id="logout">🚪 Logout</a>

</div>

<div class="main">

<h1>Welcome To Rovia Admin</h1>

<div class="cards">

<div class="card">
<h2>Total Products</h2>
<p id="totalProducts">0</p>
</div>

<div class="card">
<h2>Total Reviews</h2>
<p>0</p>
</div>

<div class="card">
<h2>Total Visitors</h2>
<p>0</p>
</div>

</div>

<h2>Add Product</h2>
<input type="hidden" id="editId">
<form id="productForm">

<input
type="text"
id="productName"
placeholder="Product Name"
required>

<input
type="number"
id="productPrice"
placeholder="Price"
required>

<input
type="text"
id="productImage"
placeholder="Image URL"
required>

<textarea
id="productDescription"
placeholder="Description"></textarea>

<button type="submit">
Add Product
</button>

</form>

</div>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>

<script src="firebase.js"></script>

<script src="dashboard.js"></script>

</body>
</html>
<h2>Product List</h2>

<table id="productTable">

<thead>

<tr>

<th>Image</th>

<th>Name</th>

<th>Price</th>

<th>Action</th>

</tr>

</thead>

<tbody id="productList">

</tbody>

</table>*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    display:flex;
    background:#f8f8f8;
}

/* Sidebar */

.sidebar{
    width:250px;
    height:100vh;
    background:linear-gradient(180deg,#d4af37,#b8860b);
    padding:20px;
    position:fixed;
    left:0;
    top:0;
}

.sidebar h2{
    color:#fff;
    text-align:center;
    margin-bottom:30px;
}

.sidebar a{
    display:block;
    text-decoration:none;
    color:#fff;
    padding:12px;
    margin:10px 0;
    border-radius:8px;
    transition:.3s;
}

.sidebar a:hover{
    background:#fff;
    color:#d4af37;
}

/* Main */

.main{
    margin-left:270px;
    padding:30px;
    width:100%;
}

.main h1{
    color:#d4af37;
    margin-bottom:20px;
}

/* Cards */

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
    margin-bottom:30px;
}

.card{
    background:#fff;
    padding:25px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,.15);
    text-align:center;
}

.card h2{
    color:#d4af37;
    margin-bottom:10px;
}

.card p{
    font-size:28px;
    font-weight:bold;
}

/* Form */

form{
    background:#fff;
    padding:20px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,.15);
}

input,
textarea{
    width:100%;
    padding:12px;
    margin:10px 0;
    border:2px solid #d4af37;
    border-radius:8px;
    outline:none;
}

textarea{
    height:120px;
    resize:none;
}

button{
    width:100%;
    padding:14px;
    background:#d4af37;
    color:#fff;
    border:none;
    border-radius:8px;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    background:#000;
}

/* Mobile */

@media(max-width:768px){

.sidebar{
    width:100%;
    height:auto;
    position:relative;
}

.main{
    margin-left:0;
}

.cards{
    grid-template-columns:1fr;
}

}
table{
width:100%;
margin-top:30px;
border-collapse:collapse;
background:#fff;
box-shadow:0 5px 15px rgba(0,0,0,.15);
}

table th{
background:#d4af37;
color:#fff;
padding:15px;
}

table td{
padding:15px;
text-align:center;
border-bottom:1px solid #ddd;
}

table img{
width:70px;
height:70px;
object-fit:cover;
border-radius:10px;
}

.deleteBtn{
background:red;
color:#fff;
border:none;
padding:8px 15px;
border-radius:5px;
cursor:pointer;
}

.deleteBtn:hover{
background:#990000;
}// ===============================
// Rovia Dashboard
// ===============================

// Logout

document.getElementById("logout").addEventListener("click", function () {

    auth.signOut().then(() => {

        alert("Logout Successful");

        window.location.href = "admin.html";

    });

});

// Add Product

const form = document.getElementById("productForm");

form.addEventListener("submit", function (e) {

    e.preventDefault();

    const name = document.getElementById("productName").value;

    const price = document.getElementById("productPrice").value;

    const image = document.getElementById("productImage").value;

    const description = document.getElementById("productDescription").value;

    db.collection("products").add({

        name: name,

        price: price,

        image: image,

        description: description,

        createdAt: new Date()

    })

    .then(() => {

        alert("Product Added Successfully!");

        form.reset();

        loadProducts();

    })

    .catch((error) => {

        alert(error.message);

    });

});

// Load Products

function loadProducts() {

    db.collection("products").get()

    .then((snapshot) => {

        document.getElementById("totalProducts").innerHTML = snapshot.size;

    });

}

loadProducts();
function loadProducts(){

const productList=document.getElementById("productList");

productList.innerHTML="";

db.collection("products").get().then(snapshot=>{

document.getElementById("totalProducts").innerHTML=snapshot.size;

snapshot.forEach(doc=>{

const data=doc.data();

productList.innerHTML+=`

<tr>

<td><img src="${data.image}"></td>

<td>${data.name}</td>

<td>৳ ${data.price}</td>

<td>

<button class="deleteBtn"

onclick="deleteProduct('${doc.id}')">

Delete

</button>

</td>

</tr>

`;

});

});

}

function deleteProduct(id){

if(confirm("Delete this product?")){

db.collection("products").doc(id).delete()

.then(()=>{

alert("Product Deleted");

loadProducts();

});

}

}

loadProducts();
// ==========================
// Edit Product
// ==========================

function editProduct(id){

db.collection("products").doc(id).get().then((doc)=>{

const data = doc.data();

document.getElementById("editId").value = id;
document.getElementById("productName").value = data.name;
document.getElementById("productPrice").value = data.price;
document.getElementById("productImage").value = data.image;
document.getElementById("productDescription").value = data.description;

});

}
