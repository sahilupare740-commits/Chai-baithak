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
header{background:#492b1c;color:#f7dfb5;text-align:center;padding:25px 12px}
header h1{letter-spacing:3px;margin:0;font-size:30px}
main{max-width:460px;margin:22px auto;padding:14px}
.card{background:#fff9ee;border:2px solid #a77b4e;border-radius:18px;padding:20px;text-align:center;margin-bottom:15px}
input{width:100%;padding:13px;margin:7px 0;border:1px solid #b99b78;border-radius:8px;font-size:16px}
button{width:100%;padding:13px;background:#573521;color:white;border:0;border-radius:9px;margin-top:9px;font-size:16px}
button.secondary{background:#9a7654}
button.reject{background:#963e32}
.stamps{display:grid;grid-template-columns:repeat(5,1fr);gap:9px;margin:20px 0}
.stamp{border:2px dashed #aa8057;border-radius:50%;aspect-ratio:1;display:grid;place-items:center;font-size:20px}
small{color:#795d46}
.item{padding:12px;border:1px solid #d7b995;border-radius:9px;margin:10px 0;text-align:left}
#message{white-space:pre-wrap;margin-top:12px}
[hidden]{display:none!important}
</style>
</head>
<body>
<header>
<h1>CHAI BAITHAK</h1>
<p>चहा • गप्पा • आठवणी</p>
</header>
<main>
<div class="card">
<h2>☕ Digital Loyalty Card</h2>

<div id="auth">
<input id="name" placeholder="Full name">
<input id="phone" placeholder="10-digit mobile number">
<input id="email" type="email" placeholder="Email address">
<input id="password" type="password" placeholder="Password (8+ characters)">
<button onclick="signup()">Create Account</button>
<button class="secondary" onclick="login()">Login</button>
</div>

<div id="customer" hidden>
<h3 id="welcome"></h3>
<p>Your approved stamps</p>
<div class="stamps" id="stamps"></div>
<h3 id="progress">0 / 10</h3>
<button onclick="requestStamp()">Request a Stamp</button>
<p><small>Every stamp requires owner approval.</small></p>
<h3>🎁 My Rewards</h3>
<div id="myRewards"></div>
</div>

<div id="admin" hidden>
<h3>Owner Admin Panel</h3>
<h3>Pending Stamp Requests</h3>
<div id="requests"></div>
<h3>Reward Management</h3>
<div id="adminRewards"></div>
</div>

<button id="logoutButton" class="secondary" onclick="logout()" hidden>Logout</button>
<p id="message"></p>
</div>
</main>

<script>
const SUPABASE_URL = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImdpY-WZkcm9ic2pzYm1tanp1Z29uIiwicm9s-ZSI6ImFub24iLCJpYXQiOjE3OTgxMTM4Nz-YsImV4cCI6MjExMzY4OTg3Nn0.3IbQw_N-S5j1dT3JpF31kihTP7smiyuK6vXhTzEhezQ8
";
const SUPABASE_KEY = "[PASTE_YOUR_PUBLISHABLE_KEY](https://giafdrobsjsbmmjzugon.supabase.co/rest/v1/)";

const db = supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
let customerId = null;

function msg(t){
 document.getElementById("message").textContent=t;
}

async function signup(){
 const name=document.getElementById("name").value.trim();
 const phone=document.getElementById("phone").value.trim();
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;

 if(!name || !/^[0-9]{10}$/.test(phone) || password.length<8){
  msg("Enter name, valid 10-digit mobile number and password of 8+ characters.");
  return;
 }

 const {data,error}=await db.auth.signUp({
  email,
  password,
  options:{data:{name,phone}}
 });

 if(error){msg(error.message);return}
 msg("Account created! Please check your email and confirm registration before login.");
}

async function login(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;

 const {error}=await db.auth.signInWithPassword({email,password});
 if(error){msg(error.message);return}
 await loadApp();
}

async function loadApp(){
 msg("Loading...");

 const {data:{user},error:userError}=await db.auth.getUser();
 if(userError || !user){msg("Please login again.");return}

 document.getElementById("auth").hidden=true;
 document.getElementById("logoutButton").hidden=false;

 const {data:adminRecord,error:adminError}=await db
  .from("admins").select("user_id")
  .eq("user_id",user.id).maybeSingle();

 if(adminError){msg(adminError.message);return}

 if(adminRecord){
  document.getElementById("admin").hidden=false;
  document.getElementById("customer").hidden=true;
  await loadAdmin();
  return;
 }

 const {data:profile,error}=await db
  .from("customers").select("*")
  .eq("auth_user_id",user.id).single();

 if(error){msg("Customer profile not found: "+error.message);return}

 customerId=profile.id;
 document.getElementById("customer").hidden=false;
 document.getElementById("admin").hidden=true;
 document.getElementById("welcome").textContent="Welcome, "+profile.name+"!";

 await loadCustomer();
 msg("");
}

async function loadCustomer(){
 const {count,error}=await db
  .from("stamps").select("*",{count:"exact",head:true})
  .eq("customer_id",customerId);

 if(error){msg(error.message);return}

 const total=count||0;
 document.getElementById("progress").textContent=total+" / 10 approved stamps";

 document.getElementById("stamps").innerHTML=
  Array.from({length:10},(_,i)=>
   '<div class="stamp">'+(i<total?'☕':'○')+'</div>'
  ).join("");

 const {data:rewards,error:rewardError}=await db
  .from("rewards").select("*")
  .eq("customer_id",customerId);

 if(rewardError){msg(rewardError.message);return}

 document.getElementById("myRewards").innerHTML=
  rewards.length
  ? rewards.map(r=>'<div class="item">🎁 Free any one item — '+r.status+'</div>').join("")
  : '<small>No rewards available yet.</small>';
}

async function requestStamp(){
 const {data:pending,error:checkError}=await db
  .from("stamp_requests").select("id")
  .eq("customer_id",customerId).eq("status","pending");

 if(checkError){msg(checkError.message);return}
 if(pending.length){msg("You already have a pending request.");return}

 const {error}=await db.from("stamp_requests").insert({
  customer_id:customerId,
  status:"pending"
 });

 msg(error?error.message:"Stamp request sent! Please wait for owner approval.");
}

async function loadAdmin(){
 const {data:requests,error}=await db
  .from("stamp_requests").select("*")
  .eq("status","pending").order("created_at");

 if(error){msg(error.message);return}

 const customerIds=[...new Set(requests.map(r=>r.customer_id))];
 let customers=[];

 if(customerIds.length){
  const result=await db.from("customers").select("id,name,phone")
   .in("id",customerIds);
  if(result.error){msg(result.error.message);return}
  customers=result.data||[];
 }

 const html=requests.map(r=>{
  const c=customers.find(x=>x.id===r.customer_id);
  const name=c?c.name:"Customer";
  const phone=c?c.phone:"";
  return '<div class="item"><b>'+safe(name)+'</b><br>'+safe(phone)+
   '<button onclick="approveRequest(\''+r.id+'\',\''+r.customer_id+'\')">Approve Stamp</button>'+
   '<button class="reject" onclick="rejectRequest(\''+r.id+'\')">Reject</button></div>';
 }).join("");

 document.getElementById("requests").innerHTML=
  html||"<small>No pending requests.</small>";

 const {data:rewards,error:rewardError}=await db
  .from("rewards").select("*").eq("status","available");

 if(rewardError){msg(rewardError.message);return}

 document.getElementById("adminRewards").innerHTML=
  rewards.length?rewards.map(r=>
   '<div class="item">Reward for customer: '+r.customer_id+
   '<button onclick="redeemReward(\''+r.id+'\')">Mark Redeemed</button></div>'
  ).join(""):"<small>No available rewards.</small>";
}

function safe(value){
 return String(value||"").replace(/[&<>"']/g,c=>({
  "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}

async function approveRequest(requestId,custId){
 const {data:request,error:checkError}=await db
  .from("stamp_requests").select("id,status")
  .eq("id",requestId).single();

 if(checkError){msg(checkError.message);return}
 if(request.status!=="pending"){msg("This request is no longer pending.");return}

 const {error:stampError}=await db.from("stamps").insert({
  customer_id:custId,
  request_id:requestId
 });

 if(stampError){msg(stampError.message);return}

 const {error:updateError}=await db.from("stamp_requests")
  .update({status:"approved"}).eq("id",requestId);

 if(updateError){msg("Stamp saved but request update failed: "+updateError.message);return}

 const {count,countError}=await db.from("stamps")
  .select("*",{count:"exact",head:true}).eq("customer_id",custId);

 if(countError){msg(countError.message);return}

 if(count>0 && count%10===0){
  const {error:rewardError}=await db.from("rewards").insert({
   customer_id:custId,
   status:"available"
  });
  if(rewardError){msg("Stamp approved, but reward creation failed: "+rewardError.message);return}
 }

 msg("Stamp approved!");
 await loadAdmin();
}

async function rejectRequest(requestId){
 const {error}=await db.from("stamp_requests")
  .update({status:"rejected"}).eq("id",requestId).eq("status","pending");

 if(error){msg(error.message);return}
 msg("Request rejected.");
 await loadAdmin();
}

async function redeemReward(rewardId){
 const {error}=await db.from("rewards")
  .update({status:"redeemed"}).eq("id",rewardId).eq("status","available");

 if(error){msg(error.message);return}
 msg("Reward marked as redeemed.");
 await loadAdmin();
}

async function logout(){
 await db.auth.signOut();
 location.reload();
}

db.auth.onAuthStateChange((event,session)=>{
 if(event==="SIGNED_IN" && session){
  setTimeout(loadApp,0);
 }
});
</script>
</body>
</html>
