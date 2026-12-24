# Chai-baithak
Chai baithak 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CHAI BAITHAK</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f5ead7;color:#422719;font-family:Georgia,serif}
header{background:#492b1c;color:#f7dfb5;text-align:center;padding:35px 15px}
header h1{font-size:36px;letter-spacing:3px;margin:0}
header p{margin:10px 0 0}
main{max-width:430px;margin:25px auto;padding:18px}
.card{background:#fff9ee;border:2px solid #a77b4e;border-radius:18px;padding:24px;text-align:center;box-shadow:0 5px 20px #0001}
h2{margin-top:0}
input{width:100%;padding:13px;margin:8px 0;border:1px solid #b99b78;border-radius:8px;font-size:16px}
button{background:#573521;color:white;border:0;border-radius:9px;padding:13px 20px;font-size:16px;width:100%;margin-top:10px}
.stamps{display:grid;grid-template-columns:repeat(5,1fr);gap:10px;margin:22px 0}
.stamp{border:2px dashed #aa8057;border-radius:50%;aspect-ratio:1;display:grid;place-items:center;font-size:21px}
.small{font-size:13px;color:#795d46}
</style>
</head>
<body>
<header>
<h1>CHAI BAITHAK</h1>
<p>चहा • गप्पा • आठवणी</p>
</header>
<main>
<div class="card">
<h2>Welcome to Chai Baithak ☕</h2>
<p>Your Digital Loyalty Card</p>
<input id="name" placeholder="Your full name">
<input id="phone" placeholder="Mobile number" type="tel">
<button onclick="register()">Create My Loyalty Card</button>
<div id="result" hidden>
<h2 id="welcome"></h2>
<p>Your stamps</p>
<div class="stamps" id="stamps"></div>
<p id="progress"></p>
<p class="small">10 approved stamps = Free any one item!</p>
</div>
</div>
</main>
<script>
function register(){
const name=document.getElementById('name').value.trim();
const phone=document.getElementById('phone').value.trim();
if(!name||!/^[0-9]{10}$/.test(phone)){
alert('Enter your name and valid 10-digit mobile number');
return;
}
document.getElementById('result').hidden=false;
document.getElementById('welcome').textContent='Welcome, '+name+'!';
document.getElementById('stamps').innerHTML=
Array.from({length:10},()=>'<div class="stamp">☕</div>').join('');
document.getElementById('progress').textContent='0 / 10 approved stamps';
}
</script>
</body>
</html>
