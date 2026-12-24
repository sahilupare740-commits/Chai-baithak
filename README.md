# Chai-baithak
Chai baithak 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CHAI BAITHAK Loyalty</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f4ead9;color:#422719;font-family:Georgia,serif}
header{background:#492b1c;color:#f7dfb5;text-align:center;padding:30px 12px}
header h1{letter-spacing:3px;margin:0;font-size:32px}
main{max-width:440px;margin:24px auto;padding:14px}
.card{background:#fff9ee;border:2px solid #a77b4e;border-radius:18px;padding:22px;text-align:center}
input{width:100%;padding:13px;margin:8px 0;border:1px solid #b99b78;border-radius:8px;font-size:16px}
button{width:100%;padding:13px;background:#573521;color:white;border:0;border-radius:9px;margin-top:9px;font-size:16px}
.stamps{display:grid;grid-template-columns:repeat(5,1fr);gap:9px;margin:20px 0}
.stamp{border:2px dashed #aa8057;border-radius:50%;aspect-ratio:1;display:grid;place-items:center}
small{color:#795d46}
#message{white-space:pre-wrap;margin-top:12px}
</style>
</head>
<body>
<header><h1>CHAI BAITHAK</h1><p>चहा • गप्पा • आठवणी</p></header>
<main>
<div class="card">
<h2>☕ Digital Loyalty Card</h2>
<div id="auth">
<input id="name" placeholder="Full name">
<input id="phone" placeholder="10-digit mobile number">
<input id="email" type="email" placeholder="Email address">
<input id="password" type="password" placeholder="Password (minimum 8 characters)">
<button onclick="signup()">Create Account</button>
<button onclick="login()">Login</button>
</div>
<div id="loyalty" hidden>
<h3 id="welcome"></h3>
<p>Your approved stamps</p>
<div class="stamps" id="stamps"></div>
<h3 id="progress">0 / 10</h3>
<button onclick="requestStamp()">Request a Stamp</button>
<button onclick="logout()">Logout</button>
<small>10 approved stamps = Free any one item!</small>
</div>
<p id="message"></p>
</div>
</main>
<script>
const SUPABASE_URL = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImdpYWZkcm9ic2pzYm1tanp1Z29uIiwicm9sZSI6ImFub24iLCJpYXQiOjE3OTgxMTM4NzYsImV4cCI6MjExMzY4OTg3Nn0.3IbQw_NS5j1dT3JpF31kihTP7smiyuK6vXhTzEhezQ8";
const SUPABASE_KEY = "[PASTE_YOUR_PUBLISHABLE_KEY](https://giafdrobsjsbmmjzugon.supabase.co/rest/v1/)";
const db = supabase.createClient(SUPABASE_URL,SUPABASE_KEY);

let customerId = null;

function msg(t){document.getElementById("message").textContent=t}

async function signup(){
async function signup(){
 const name=document.getElementById("name").value.trim();
 const phone=document.getElementById("phone").value.trim();
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;

 if(!name || !/^[0-9]{10}$/.test(phone) || password.length<8){
  msg("Enter name, valid mobile number and password of 8+ characters.");
  return;
 }

 const {data,error}=await db.auth.signUp({
  email,
  password,
  options:{
   data:{name,phone}
  }
 });

 if(error){
  msg(error.message);
  return;
 }

 msg("Account created! Check your email to confirm registration.");
}
 }
 const {data,error}=await db.auth.signUp({email,password});
 if(error){msg(error.message);return}
 if(!data.user){msg("Please check your email to confirm registration.");return}
 const {error:profileError}=await db.from("customers").insert({
  name,phone,auth_user_id:data.user.id
 });
 if(profileError){msg("Account created. Profile setup needs attention: "+profileError.message);return}
 msg("Account created! Check your email if confirmation is required.");
}

async function login(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;
 const {error}=await db.auth.signInWithPassword({email,password});
 if(error){msg(error.message);return}
 await loadCard();
}

async function loadCard(){
 const {data:{user}}=await db.auth.getUser();
 if(!user)return;
 const {data:profile,error}=await db.from("customers").select("*").eq("auth_user_id",user.id).single();
 if(error){msg("Profile not found: "+error.message);return}
 customerId=profile.id;
 const {count}=await db.from("stamps").select("*",{count:"exact",head:true}).eq("customer_id",customerId);
 const total=count||0;
 document.getElementById("auth").hidden=true;
 document.getElementById("loyalty").hidden=false;
 document.getElementById("welcome").textContent="Welcome, "+profile.name+"!";
 document.getElementById("progress").textContent=total+" / 10 approved stamps";
 document.getElementById("stamps").innerHTML=Array.from({length:10},(_,i)=>'<div class="stamp">'+(i<total?'☕':'○')+'</div>').join("");
}
async function requestStamp(){
 const {error}=await db.from("stamp_requests").insert({customer_id:customerId,status:"pending"});
 msg(error?error.message:"Stamp request sent! Please wait for owner approval.");
}
async function logout(){
 await db.auth.signOut();
 location.reload();
}
db.auth.onAuthStateChange((event,session)=>{
 if(session)setTimeout(loadCard,0);
});
</script>
</body>
</html>
