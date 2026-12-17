# Baca-app-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BACA APP | BACAMIZA LTD</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f4f6fa;color:#172b45}
header{background:#102746;color:white;padding:18px 6%;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap}
.logo{font-size:27px;font-weight:bold;color:#fff}
.logo span{color:#eab32c}
nav a{color:white;text-decoration:none;margin:8px;font-size:14px}
.hero{background:linear-gradient(120deg,#102746,#24517d);color:white;padding:65px 8%;text-align:center}
.hero h1{font-size:38px;margin-bottom:15px}
.hero p{font-size:17px;line-height:1.6}
.btn{background:#eab32c;border:0;padding:14px 23px;border-radius:7px;font-weight:bold;cursor:pointer;margin-top:12px}
.container{max-width:1100px;margin:auto;padding:35px 18px}
h2{color:#102746}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
.card{background:white;padding:24px;border-radius:12px;box-shadow:0 3px 12px #00000010}
.card h3{color:#102746}
.icon{font-size:32px}
.form{max-width:550px;margin:20px auto;background:white;padding:25px;border-radius:12px}
input,select{width:100%;padding:13px;margin:8px 0 16px;border:1px solid #ccd5df;border-radius:7px}
label{font-weight:bold;font-size:14px}
footer{background:#102746;color:white;text-align:center;padding:30px;margin-top:30px}
footer strong{color:#eab32c}
.small{color:#64748b;font-size:13px;line-height:1.5}
</style>
</head>
<body>

<header>
<div class="logo">BACA<span>APP</span></div>
<nav>
<a href="#home">Home</a>
<a href="#services">Services</a>
<a href="#tickets">Tickets</a>
<a href="#register">Register</a>
</nav>
</header>

<section class="hero" id="home">
<h1>Welcome to BACA APP</h1>
<p>One platform. Multiple organisations.<br>
Payments, ticket booking, fundraising and event management.</p>
<button class="btn" onclick="document.getElementById('services').scrollIntoView()">Explore BACA APP</button>
</section>

<section class="container" id="services">
<h2>Our Services</h2>
<div class="grid">
<div class="card"><div class="icon">🏫</div><h3>Schools</h3><p>School fees and institutional collections.</p></div>
<div class="card"><div class="icon">⛪</div><h3>Churches</h3><p>Offerings, donations and fundraising.</p></div>
<div class="card"><div class="icon">⚽</div><h3>Sports</h3><p>Football matches and sports ticket booking.</p></div>
<div class="card"><div class="icon">🎉</div><h3>Festivals</h3><p>Concerts, festivals and entertainment tickets.</p></div>
<div class="card"><div class="icon">🏃</div><h3>Running Events</h3><p>Race registration and fundraising.</p></div>
<div class="card"><div class="icon">🏢</div><h3>Businesses</h3><p>Manage payments and customer collections.</p></div>
</div>
</section>

<section class="container" id="tickets">
<h2>Ticket Booking</h2>
<div class="form">
<h3>Book Your Event</h3>
<form id="ticketForm">
<label>Event name</label>
<input id="event" required placeholder="Enter event name">
<label>Full name</label>
<input id="name" required placeholder="Your full name">
<label>Phone number</label>
<input id="phone" required type="tel" placeholder="07XXXXXXXX">
<label>Number of tickets</label>
<input id="ticketsCount" type="number" min="1" value="1" required>
<button class="btn" type="submit">Submit Booking Request</button>
</form>
<p id="ticketMessage" class="small"></p>
</div>
</section>

<section class="container" id="register">
<h2>Register Your Organisation</h2>
<div class="form">
<form id="orgForm">
<label>Organisation name</label>
<input id="organisation" required placeholder="Organisation name">
<label>Organisation category</label>
<select id="category" required>
<option value="">Choose category</option>
<option>School</option>
<option>Church</option>
<option>Sports Club</option>
<option>Business</option>
<option>Event Organiser</option>
<option>NGO</option>
<option>Other</option>
</select>
<label>Contact person</label>
<input id="person" required placeholder="Full name">
<label>Mobile number</label>
<input id="mobile" required type="tel" placeholder="07XXXXXXXX">
<label>Email address</label>
<input id="mail" type="email" required placeholder="Email address">
<button class="btn" type="submit">Submit Registration</button>
</form>
<p id="orgMessage" class="small"></p>
</div>
</section>

<section class="container">
<h2>Payment Solutions</h2>
<div class="grid">
<div class="card"><h3>MTN Mobile Money</h3><p>Integration planned.</p></div>
<div class="card"><h3>Airtel Money</h3><p>Integration planned.</p></div>
<div class="card"><h3>Organisation Collections</h3><p>Manage collections and payment records.</p></div>
</div>
<p class="small">Payments are not yet connected. Do not enter payment credentials here.</p>
</section>

<footer>
<h2 style="color:white">BACA<strong>APP</strong></h2>
<p>Powered by BACAMIZA LTD</p>
<p>Your Partner in Development.</p>
<p>© 2026 BACAMIZA LTD. All rights reserved.</p>
</footer>

<script>
document.getElementById("ticketForm").addEventListener("submit",function(e){
e.preventDefault();
document.getElementById("ticketMessage").textContent=
"Booking request demonstrated for "+document.getElementById("name").value+
". No ticket has been issued yet.";
});
document.getElementById("orgForm").addEventListener("submit",function(e){
e.preventDefault();
document.getElementById("orgMessage").textContent=
"Registration demonstration completed for "+document.getElementById("organisation").value+
". No account has been created yet.";
});
</script>
</body>
</html>
