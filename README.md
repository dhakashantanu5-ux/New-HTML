<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Love ❤️</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ff6a88,#ff9966);
overflow:hidden;
}

.card{
background:rgba(255,255,255,.15);
backdrop-filter:blur(12px);
padding:35px;
border-radius:25px;
text-align:center;
width:90%;
max-width:420px;
color:white;
box-shadow:0 10px 30px rgba(0,0,0,.2);
}

h1{
font-size:42px;
margin-bottom:10px;
}

h2{
margin-bottom:25px;
}

button{
padding:14px 35px;
border:none;
border-radius:50px;
font-size:20px;
cursor:pointer;
margin:10px;
transition:.3s;
}

#yes{
background:#ff0066;
color:white;
}

#no{
background:white;
position:absolute;
}

.heart{
position:absolute;
color:white;
font-size:20px;
animation:fall linear infinite;
}

@keyframes fall{
0%{
transform:translateY(-100vh);
opacity:1;
}
100%{
transform:translateY(100vh);
opacity:0;
}
}
</style>
</head>

<body>

<div class="card" id="card">
<h3>From shntnu ❤️</h3>

<h1>Will You Forever Be Mine?</h1>

<h2> nainuu 💖</h2>

<button id="yes">Yes ❤️</button>
<button id="no">No 😢</button>

</div>

<script>

const no=document.getElementById("no");

function moveButton(){
let x=Math.random()*(window.innerWidth-120);
let y=Math.random()*(window.innerHeight-60);

no.style.left=x+"px";
no.style.top=y+"px";
}

no.addEventListener("mouseover",moveButton);
no.addEventListener("click",moveButton);
no.addEventListener("touchstart",moveButton);

document.getElementById("yes").onclick=function(){

document.body.innerHTML=`
<div style="text-align:center;color:white;padding:20px">
<h1 style="font-size:55px;">Yay! ❤️</h1>

<h2>I knew you'd say YES! 🥹</h2>

<p style="font-size:22px;margin:20px;">
You're the most amazing person in my life.<br>
I Love You Forever ❤️
</p>

<img src="https://media.tenor.com/WX8OXOHJ7kUAAAAM/cat-love.gif"
style="width:260px;border-radius:20px;">
</div>

<style>
body{
background:linear-gradient(135deg,#ff6a88,#ff9966);
display:flex;
justify-content:center;
align-items:center;
height:100vh;
overflow:hidden;
}
</style>
`;

for(let i=0;i<80;i++){
let h=document.createElement("div");
h.className="heart";
h.innerHTML="❤️";
h.style.left=Math.random()*100+"vw";
h.style.animationDuration=(Math.random()*3+2)+"s";
h.style.fontSize=(Math.random()*20+15)+"px";
document.body.appendChild(h);
}
}

for(let i=0;i<40;i++){
let h=document.createElement("div");
h.className="heart";
h.innerHTML="❤️";
h.style.left=Math.random()*100+"vw";
h.style.animationDuration=(Math.random()*5+3)+"s";
h.style.fontSize=(Math.random()*20+15)+"px";
document.body.appendChild(h);
}

</script>

</body>
</html>
