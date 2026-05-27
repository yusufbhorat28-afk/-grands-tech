```
<!DOCTYPE html>

```
  
```
<html>

```
  
```
<head>

```
  
```
<meta charset="UTF-8">

```
  
```
<title>GRANDS tech</title>

```
  
```
<meta name="viewport" content="width=device-width, initial-scale=1.0">

```
  
```
<style>

```
  
```
body {

```
  
```
  margin: 0;

```
  
```
  font-family: Arial;

```
  
```
  background: #070a0f;

```
  
```
  color: white;

```
  
```
}

```
  
```
/* HEADER */

```
  
```
header {

```
  
```
  background: #0e1522;

```
  
```
  padding: 20px;

```
  
```
  text-align: center;

```
  
```
  font-size: 24px;

```
  
```
  font-weight: bold;

```
  
```
  letter-spacing: 2px;

```
  
```
  color: #d4af37; /* old money gold */

```
  
```
}

```
  
```
/* LAYOUT */

```
  
```
.container {

```
  
```
  padding: 15px;

```
  
```
}

```
  
```
/* PRODUCT CARD */

```
  
```
.product {

```
  
```
  background: #111a2b;

```
  
```
  padding: 15px;

```
  
```
  margin-bottom: 12px;

```
  
```
  border-radius: 14px;

```
  
```
  border: 1px solid #1f2a40;

```
  
```
}

```
  
```
.product h3 {

```
  
```
  margin: 0;

```
  
```
  color: #d4af37;

```
  
```
}

```
  
```
.tag {

```
  
```
  font-size: 12px;

```
  
```
  color: #aaa;

```
  
```
  margin-top: 5px;

```
  
```
}

```
  
```
.price {

```
  
```
  margin: 10px 0;

```
  
```
  font-size: 16px;

```
  
```
}

```
  
```
/* BUTTON */

```
  
```
button {

```
  
```
  width: 100%;

```
  
```
  padding: 12px;

```
  
```
  border: none;

```
  
```
  border-radius: 10px;

```
  
```
  background: #d4af37;

```
  
```
  color: black;

```
  
```
  font-weight: bold;

```
  
```
  cursor: pointer;

```
  
```
}

```
  
```
/* ADMIN PANEL */

```
  
```
.admin {

```
  
```
  margin-top: 25px;

```
  
```
  background: #0e1522;

```
  
```
  padding: 15px;

```
  
```
  border-radius: 14px;

```
  
```
  border: 1px solid #1f2a40;

```
  
```
}

```
  
```
input {

```
  
```
  width: 100%;

```
  
```
  padding: 8px;

```
  
```
  margin-top: 5px;

```
  
```
  margin-bottom: 10px;

```
  
```
  border-radius: 6px;

```
  
```
  border: none;

```
  
```
}

```
  
```
small {

```
  
```
  color: #aaa;

```
  
```
}

```
  
```
</style>

```
  
```
</head>

```
  
```
<body>

```
  
```
<header>

```
  
```
GRANDS tech

```
  
```
</header>

```
  
```
<div class="container">

```
  
```
<h2>🔥 Premium Tech Essentials</h2>

```
  
```
<div id="products"></div>

```
  
```
<!-- ADMIN -->

```
  
```
<div class="admin">

```
  
```
<h3>Admin Panel (Edit Prices & Delivery)</h3>

```
  
```
<small>Change values anytime — auto updates store</small>

```
  
```
<hr>

```
  
```
<label>EcoFlow RIVER 2</label>

```
  
```
<input id="p1" type="number">

```
  
```
<label>Xiaomi Air Compressor 2 Pro</label>

```
  
```
<input id="p2" type="number">

```
  
```
<label>Baseus Magnetic Power Bank</label>

```
  
```
<input id="p3" type="number">

```
  
```
<label>Volkano Power Bank</label>

```
  
```
<input id="p4" type="number">

```
  
```
<label>Anker Fast Charger</label>

```
  
```
<input id="p5" type="number">

```
  
```
<hr>

```
  
```
<h3>Delivery Fees</h3>

```
  
```
<label>Johannesburg</label>

```
  
```
<input id="d1" type="number">

```
  
```
<label>Pretoria</label>

```
  
```
<input id="d2" type="number">

```
  
```
<label>Durban</label>

```
  
```
<input id="d3" type="number">

```
  
```
<button onclick="saveAll()">Save All</button>

```
  
```
</div>

```
  
```
</div>

```
  
```
<script>

```
  
```
let whatsapp = "27800000000"; // CHANGE THIS LATER

```
  
```
let products = [

```
  
```
{

```
  
```
name:"EcoFlow RIVER 2 Portable Power Station",

```
  
```
key:"p1",

```
  
```
tag:"Premium Loadshedding Power"

```
  
```
},

```
  
```
{

```
  
```
name:"Xiaomi Air Compressor 2 Pro",

```
  
```
key:"p2",

```
  
```
tag:"Car Emergency Essential"

```
  
```
},

```
  
```
{

```
  
```
name:"Baseus Magnetic Mini Power Bank",

```
  
```
key:"p3",

```
  
```
tag:"Fast Charging MagSafe Style"

```
  
```
},

```
  
```
{

```
  
```
name:"Volkano Reload Plus Power Bank",

```
  
```
key:"p4",

```
  
```
tag:"Budget Daily Power Backup"

```
  
```
},

```
  
```
{

```
  
```
name:"Anker Fast Charging USB-C Charger",

```
  
```
key:"p5",

```
  
```
tag:"Premium Fast Charger"

```
  
```
}

```
  
```
];

```
  
```
function load(){

```
  
```
let html = "";

```
  
```
products.forEach(p=>{

```
  
```
let price = localStorage.getItem(p.key) || 0;

```
  
```
html += `

```
  
```
<div class="product">

```
  
```
<h3>${p.name}</h3>

```
  
```
<div class="tag">${p.tag}</div>

```
  
```
<div class="price">Price: R${price}</div>

```
  
```
<button onclick="order('${p.name}', ${price})">

```
  
```
Order on WhatsApp

```
  
```
</button>

```
  
```
</div>

```
  
```
`;

```
  
```
});

```
  
```
document.getElementById("products").innerHTML = html;

```
  
```
}

```
  
```
function getDelivery(region){

```
  
```
if(region === "Johannesburg") return localStorage.getItem("d1") || 0;

```
  
```
if(region === "Pretoria") return localStorage.getItem("d2") || 0;

```
  
```
if(region === "Durban") return localStorage.getItem("d3") || 0;

```
  
```
return 100;

```
  
```
}

```
  
```
function order(name, price){

```
  
```
let region = prompt("Enter your region: Johannesburg / Pretoria / Durban");

```
  
```
let delivery = getDelivery(region);

```
  
```
let total = Number(price) + Number(delivery);

```
  
```
let msg =

```
  
```
`Hi GRANDS tech, I want to order:

```
  
```
Product: ${name}

```
  
```
Price: R${price}

```
  
```
Region: ${region}

```
  
```
Delivery: R${delivery}

```
  
```
Total: R${total}`;

```
  
```
let url = `https://wa.me/${whatsapp}?text=${encodeURIComponent(msg)}`;

```
  
```
window.open(url, "_blank");

```
  
```
}

```
  
```
function saveAll(){

```
  
```
localStorage.setItem("p1", document.getElementById("p1").value);

```
  
```
localStorage.setItem("p2", document.getElementById("p2").value);

```
  
```
localStorage.setItem("p3", document.getElementById("p3").value);

```
  
```
localStorage.setItem("p4", document.getElementById("p4").value);

```
  
```
localStorage.setItem("p5", document.getElementById("p5").value);

```
  
```
localStorage.setItem("d1", document.getElementById("d1").value);

```
  
```
localStorage.setItem("d2", document.getElementById("d2").value);

```
  
```
localStorage.setItem("d3", document.getElementById("d3").value);

```
  
```
alert("GRANDS tech updated!");

```
  
```
load();

```
  
```
}

```
  
```
load();

```
  
```
</script>

```
  
```
</body>

```
  
```
</html>

```
