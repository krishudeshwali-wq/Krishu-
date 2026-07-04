<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Only For Aaluu 🩷</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Poppins,Arial,sans-serif;
}

body{
height:100vh;
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ffd1e8,#ffe9f4,#fff7fb);
}

/* Floating emojis */
.emoji{
position:absolute;
font-size:28px;
animation:float 12s linear infinite;
opacity:.8;
}

@keyframes float{
0%{
transform:translateY(110vh) rotate(0deg);
}
100%{
transform:translateY(-120px) rotate(360deg);
}
}

.card{
width:360px;
padding:35px;
background:rgba(255,255,255,.65);
backdrop-filter:blur(18px);
border-radius:30px;
text-align:center;
box-shadow:0 20px 40px rgba(255,105,180,.25);
animation:updown 3s ease-in-out infinite;
}

@keyframes updown{
50%{
transform:translateY(-10px);
}
}

h1{
font-size:42px;
color:#ff4f9d;
margin-bottom:10px;
}

.name{
font-size:32px;
font-weight:bold;
color:#ff5b8f;
}

.line{
margin:18px 0;
font-size:18px;
color:#555;
line-height:1.7;
}

button{
margin-top:18px;
padding:14px 35px;
font-size:18px;
border:none;
border-radius:50px;
background:#ff5f99;
color:white;
cursor:pointer;
transition:.3s;
}

button:hover{
transform:scale(1.08);
}

#love{
display:none;
margin-top:25px;
font-size:22px;
color:#ff3c84;
animation:pop .7s;
line-height:1.8;
}

@keyframes pop{
from{
opacity:0;
transform:scale(.5);
}
to{
opacity:1;
transform:scale(1);
}
}
</style>
</head>

<body>

<div class="emoji" style="left:8%;animation-delay:0s;">🩷</div>
<div class="emoji" style="left:22%;animation-delay:2s;">🫶🏻</div>
<div class="emoji" style="left:40%;animation-delay:4s;">🫂</div>
<div class="emoji" style="left:60%;animation-delay:1s;">😙</div>
<div class="emoji" style="left:78%;animation-delay:3s;">🩷</div>
<div class="emoji" style="left:92%;animation-delay:5s;">🫶🏻</div>

<div class="card">

<h1>BIG ILYYYYY</h1>

<div class="name">For My Aaluu 🩷</div>

<p class="line">
Every smile of yours feels like my favorite place. 🫂<br>
Every heartbeat whispers your name. 🫶🏻<br>
You are my today, tomorrow and forever. 😙🩷
</p>

<button onclick="surprise()">
Click Me 🫶🏻
</button>

<div id="love">
🩷🫶🏻🫂😙<br><br>
Dear Aaluu,<br><br>

You are the cutest chapter of my life.<br>
Thank you for making every ordinary day feel magical. ✨<br><br>

No matter where life takes us,<br>
I'll always choose YOU. 🫶🏻<br><br>

∞ Forever Yours ∞<br>
❤️
</div>

</div>

<script>
function surprise(){
document.getElementById("love").style.display="block";

for(let i=0;i<80;i++){
const e=document.createElement("div");
const icons=["🩷","🫶🏻","🫂","😙"];
e.innerHTML=icons[Math.floor(Math.random()*icons.length)];
e.style.position="fixed";
e.style.left=Math.random()*100+"vw";
e.style.top="100vh";
e.style.fontSize=(20+Math.random()*25)+"px";
e.style.transition="transform 4s linear, opacity 4s";
document.body.appendChild(e);

setTimeout(()=>{
e.style.transform=`translateY(-120vh) rotate(${Math.random()*720}deg)`;
e.style.opacity="0";
},50);

setTimeout(()=>{
e.remove();
},4000);
}
}
</script>

</body>
</html>
