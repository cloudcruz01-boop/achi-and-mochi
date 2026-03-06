<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cloud ♡ Isabela</title>

<style>

/* BODY & BACKGROUND */
body{
margin:0;
background:radial-gradient(circle at top,#0b0b2e,#000);
font-family:Arial, sans-serif;
color:white;
overflow:hidden;
}

/* NAMES */
.names{
position:absolute;
top:20px;
width:100%;
text-align:center;
font-size:clamp(20px,3vw,30px);
letter-spacing:2px;
}

/* TIMER */
.timer{
position:absolute;
top:60px;
width:100%;
text-align:center;
color:#ffcce6;
font-size:clamp(14px,2vw,18px);
}

/* LETTER BOX */
.letter{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
background:#ffb6d5;
padding:30px;
border-radius:20px;
width:min(90%,380px);
color:#4a0033;
text-align:center;
box-shadow:0 0 40px #ff69b4;
}

/* CONFESSION TEXT */
#text{
min-height:140px;
line-height:1.6;
}

/* BUTTONS */
button{
margin-top:10px;
padding:10px 18px;
border:none;
border-radius:10px;
background:#ff69b4;
color:white;
cursor:pointer;
font-size:14px;
}

/* STARS */
.star{
position:absolute;
background:white;
border-radius:50%;
animation:twinkle 2s infinite alternate;
}
@keyframes twinkle{
from{opacity:.3}
to{opacity:1}
}

/* FLOATING LOVE */
.love{
position:absolute;
color:#ff8acb;
font-size:14px;
animation:float 9s linear infinite;
}
@keyframes float{
from{transform:translateY(100vh);opacity:0}
to{transform:translateY(-10vh);opacity:1}
}

/* HEART */
.heart{
position:absolute;
color:#ff69b4;
font-size:18px;
animation:heartpop 1s forwards;
}
@keyframes heartpop{
from{transform:scale(0)}
to{transform:scale(3);opacity:0}
}

/* FINAL QUESTION */
.final{
display:none;
margin-top:15px;
}

/* LOADING SCREEN */
#loading{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:black;
display:flex;
align-items:center;
justify-content:center;
z-index:9999;
}
.loaderText{
color:#ffcce6;
font-size:22px;
animation:pulse 2s infinite;
}
@keyframes pulse{
0%{opacity:0.3}
50%{opacity:1}
100%{opacity:0.3}
}
</style>
</head>

<body>

<!-- LOADING -->
<div id="loading">
  <div class="loaderText">Connecting to Cloud's universe...</div>
</div>

<!-- NAMES -->
<div class="names">Aldred Cloud Cruz ✦ Isabela Vittoria</div>

<!-- TIMER -->
<div class="timer" id="timer"></div>

<!-- LETTER BOX -->
<div class="letter">
<h3>My Confession 💗</h3>
<div id="text"></div>

<button onclick="startLetter()">Read my confession</button><br>
<button onclick="heartExplosion()">Send Love 💞</button><br>
<button onclick="playSong()">Play Our Song 🎵</button>

<div class="final" id="final">
<h3>Will you let me keep loving you?</h3>
<button onclick="loveAnswer()">Always 💗</button>
<button onclick="loveAnswer()">Forever 💗</button>
</div>
</div>

<!-- SONG -->
<audio id="song">
<source src="https://cdn.pixabay.com/audio/2023/03/27/audio_8c2c8c6b61.mp3">
</audio>

<script>

/* LOADING SCREEN */
window.onload=function(){
setTimeout(function(){document.getElementById("loading").style.display="none";},3000);
}

/* TIMER */
const startDate=new Date("December 20, 2025").getTime();
setInterval(()=>{
let now=new Date().getTime();
let diff=now-startDate;
let d=Math.floor(diff/(1000*60*60*24));
let h=Math.floor((diff%(1000*60*60*24))/(1000*60*60));
let m=Math.floor((diff%(1000*60*60))/(1000*60));
let s=Math.floor((diff%(1000*60))/1000);
document.getElementById("timer").innerHTML="Since we started talking: "+d+"d "+h+"h "+m+"m "+s+"s";
},1000);

/* CONFESSION */
const message="Isabela, I just want to confess something honestly. The more I talk to you, the more I realize how special you are. Your smile, your voice, and the way you are makes everything feel brighter. I like you more than I can easily explain. Being able to talk to you is something I appreciate every single day. You are genuinely beautiful inside and out, and if I could choose someone to admire and care for, it would still be you. 💗";
let i=0;
function startLetter(){
shootingStars();
drawName();
let speed=40;
function typing(){
if(i<message.length){
document.getElementById("text").innerHTML+=message.charAt(i);
i++;
setTimeout(typing,speed);
}else{
finalHeartConstellation();
document.getElementById("final").style.display="block";
}
}
typing();
}

/* PLAY SONG */
function playSong(){document.getElementById("song").play();}

/* STARS */
for(let i=0;i<200;i++){
let star=document.createElement("div");
star.className="star";
star.style.width=Math.random()*3+"px";
star.style.height=star.style.width;
star.style.top=Math.random()*100+"%";
star.style.left=Math.random()*100+"%";
document.body.appendChild(star);
}

/* FLOATING LOVE */
const words=["I love you","♡","Cloud","Isabela"];
setInterval(()=>{
let love=document.createElement("div");
love.className="love";
love.innerText=words[Math.floor(Math.random()*words.length)];
love.style.left=Math.random()*100+"%";
document.body.appendChild(love);
setTimeout(()=>love.remove(),9000);
},1200);

/* HEART EXPLOSION */
function heartExplosion(){
for(let i=0;i<40;i++){
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤";
heart.style.left=Math.random()*100+"%";
heart.style.top=Math.random()*100+"%";
document.body.appendChild(heart);
setTimeout(()=>heart.remove(),1000);
}
}

/* FINAL HEARTS */
function loveAnswer(){
for(let i=0;i<100;i++){
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤";
heart.style.left=Math.random()*100+"%";
heart.style.top=Math.random()*100+"%";
document.body.appendChild(heart);
setTimeout(()=>heart.remove(),1200);
}
}

/* SHOOTING STARS */
function shootingStars(){
for(let i=0;i<5;i++){
setTimeout(()=>{
let star=document.createElement("div");
star.style.position="absolute";
star.style.width="3px";
star.style.height="3px";
star.style.background="white";
star.style.top=Math.random()*50+"%";
star.style.left="-10px";
star.style.boxShadow="0 0 10px white";
star.style.transition="2s linear";
document.body.appendChild(star);
setTimeout(()=>{star.style.left="110%";},10);
setTimeout(()=>{star.remove();},2000);
},i*400);
}
}

/* CONSTELLATION NAME */
function drawName(){
let container=document.createElement("div");
container.style.position="absolute";
container.style.top="30%";
container.style.width="100%";
container.style.textAlign="center";
container.style.fontSize="30px";
container.style.color="#ffd6f0";
container.style.opacity="0";
container.innerHTML="ISABELA";
document.body.appendChild(container);
setTimeout(()=>{container.style.transition="2s";container.style.opacity="1";},400);
}

/* SECRET MESSAGE */
document.body.addEventListener("click",function(){
let msg=document.createElement("div");
msg.innerText="Every star reminds me of you";
msg.style.position="absolute";
msg.style.bottom="20px";
msg.style.width="100%";
msg.style.textAlign="center";
msg.style.color="#ffcce6";
document.body.appendChild(msg);
setTimeout(()=>{msg.remove();},3000);
});

/* FINAL HEART CONSTELLATION */
function finalHeartConstellation(){
let heartText="❤ ❤ ❤ ❤ ❤ ❤ ❤ ❤ ❤ ❤";
let container=document.createElement("div");
container.style.position="absolute";
container.style.top="35%";
container.style.width="100%";
container.style.textAlign="center";
container.style.fontSize="24px";
container.style.color="#ff69b4";
container.style.opacity="0";
container.innerHTML=heartText;
document.body.appendChild(container);
setTimeout(()=>{container.style.transition="2s";container.style.opacity="1";},200);
setTimeout(()=>{container.remove();},4000);
}

</script>

</body>
</html>
