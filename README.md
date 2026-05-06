<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Blue Night Message</title>

<style>
body {
  margin: 0;
  overflow: hidden;
  font-family: Arial, sans-serif;
  background: radial-gradient(circle at center, #0a1a3a, #020611);
  color: #9fd3ff;
}

canvas {
  position: absolute;
  top: 0;
  left: 0;
}

.center-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  cursor: pointer;
  text-shadow: 0 0 10px #4fc3ff, 0 0 20px #2196f3;
}

.hidden-text {
  display: none;
  max-width: 85%;
  margin-top: 20px;
  font-size: 18px;
  line-height: 1.7;
  white-space: pre-line;
}

.controls {
  position: absolute;
  bottom: 20px;
  width: 100%;
  text-align: center;
}

textarea {
  width: 80%;
  height: 80px;
  background: rgba(0,0,0,0.4);
  color: #9fd3ff;
  border: 1px solid #4fc3ff;
  border-radius: 10px;
  padding: 10px;
}

button {
  margin-top: 10px;
  padding: 8px 15px;
  border: none;
  border-radius: 8px;
  background: #2196f3;
  color: white;
  cursor: pointer;
}

.link-box {
  margin-top: 8px;
  font-size: 12px;
  word-break: break-all;
}
</style>
</head>

<body>

<canvas id="space"></canvas>

<div class="center-text" onclick="startExperience(event)">
  <h2>ketuk untuk menampilkan teks</h2>
  <div class="hidden-text" id="text"></div>
</div>

<div class="controls">
  <textarea id="msgInput" placeholder="Tulis pesanmu di sini..."></textarea><br>
  <button onclick="generateLink()">Buat Link</button>
  <div class="link-box" id="linkOutput"></div>
</div>

<script>
const canvas = document.getElementById("space");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

// ⭐ Stars
let stars = Array.from({length:150}, () => ({
  x: Math.random()*canvas.width,
  y: Math.random()*canvas.height,
  r: Math.random()*1.5,
  a: Math.random()
}));

// ☄️ Meteors
let meteors = [];
setInterval(() => {
  meteors.push({
    x: Math.random()*canvas.width,
    y: 0,
    len: Math.random()*80+50,
    speed: Math.random()*4+3,
    o:1
  });
}, 2000);

// ✨ Particles
let particles = [];
function createParticles(x,y){
  for(let i=0;i<30;i++){
    particles.push({
      x,y,
      dx:(Math.random()-0.5)*4,
      dy:(Math.random()-0.5)*4,
      life:1
    });
  }
}

// 🎬 Draw loop
function draw(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  stars.forEach(s=>{
    ctx.beginPath();
    ctx.arc(s.x,s.y,s.r,0,Math.PI*2);
    ctx.fillStyle=`rgba(159,211,255,${s.a})`;
    ctx.fill();
    s.a += (Math.random()-0.5)*0.05;
    s.a = Math.max(0.2, Math.min(1,s.a));
  });

  meteors.forEach((m,i)=>{
    ctx.beginPath();
    ctx.moveTo(m.x,m.y);
    ctx.lineTo(m.x-m.len,m.y+m.len);
    ctx.strokeStyle=`rgba(173,216,230,${m.o})`;
    ctx.lineWidth=2;
    ctx.stroke();
    m.x+=m.speed; m.y+=m.speed; m.o-=0.01;
    if(m.o<=0) meteors.splice(i,1);
  });

  particles.forEach((p,i)=>{
    ctx.beginPath();
    ctx.arc(p.x,p.y,2,0,Math.PI*2);
    ctx.fillStyle=`rgba(100,200,255,${p.life})`;
    ctx.fill();
    p.x+=p.dx; p.y+=p.dy; p.life-=0.02;
    if(p.life<=0) particles.splice(i,1);
  });

  requestAnimationFrame(draw);
}
draw();

// ⌨️ Typewriter
function typeWriter(text, el, speed=35){
  el.innerHTML="";
  let i=0;
  function typing(){
    if(i<text.length){
      el.innerHTML += text.charAt(i);
      i++;
      setTimeout(typing, speed);
    }
  }
  typing();
}

// 🚀 Start
function startExperience(e){
  const textEl = document.getElementById("text");
  textEl.style.display = "block";

  let msg = getMessageFromURL() || 
'maaf fatir soal yg kemarin sy tarik ulang kata kataku `;

  typeWriter(msg, textEl);
  createParticles(e.clientX, e.clientY);
}

// 🔗 Generate share link
function generateLink(){
  const msg = document.getElementById("msgInput").value;
  const encoded = btoa(unescape(encodeURIComponent(msg)));
  const url = location.origin + location.pathname + "#" + encoded;
  document.getElementById("linkOutput").innerText = url;
}

// 📩 Read message from URL
function getMessageFromURL(){
  if(location.hash.length > 1){
    try{
      return decodeURIComponent(escape(atob(location.hash.substring(1))));
    }catch(e){
      return null;
    }
  }
  return null;
}

// Resize fix
window.addEventListener("resize",()=>{
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
});
</script>

</body>
</html><!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Blue Night Message</title>

<style>
body {
  margin: 0;
  overflow: hidden;
  font-family: Arial, sans-serif;
  background: radial-gradient(circle at center, #0a1a3a, #020611);
  color: #9fd3ff;
}

canvas {
  position: absolute;
  top: 0;
  left: 0;
}

.center-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  cursor: pointer;
  text-shadow: 0 0 10px #4fc3ff, 0 0 20px #2196f3;
}

.hidden-text {
  display: none;
  max-width: 85%;
  margin-top: 20px;
  font-size: 18px;
  line-height: 1.7;
  white-space: pre-line;
}

.controls {
  position: absolute;
  bottom: 20px;
  width: 100%;
  text-align: center;
}

textarea {
  width: 80%;
  height: 80px;
  background: rgba(0,0,0,0.4);
  color: #9fd3ff;
  border: 1px solid #4fc3ff;
  border-radius: 10px;
  padding: 10px;
}

button {
  margin-top: 10px;
  padding: 8px 15px;
  border: none;
  border-radius: 8px;
  background: #2196f3;
  color: white;
  cursor: pointer;
}

.link-box {
  margin-top: 8px;
  font-size: 12px;
  word-break: break-all;
}
</style>
</head>

<body>

<canvas id="space"></canvas>

<div class="center-text" onclick="startExperience(event)">
  <h2>ketuk untuk menampilkan teks</h2>
  <div class="hidden-text" id="text"></div>
</div>

<div class="controls">
  <textarea id="msgInput" placeholder="Tulis pesanmu di sini..."></textarea><br>
  <button onclick="generateLink()">Buat Link</button>
  <div class="link-box" id="linkOutput"></div>
</div>

<script>
const canvas = document.getElementById("space");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

// ⭐ Stars
let stars = Array.from({length:150}, () => ({
  x: Math.random()*canvas.width,
  y: Math.random()*canvas.height,
  r: Math.random()*1.5,
  a: Math.random()
}));

// ☄️ Meteors
let meteors = [];
setInterval(() => {
  meteors.push({
    x: Math.random()*canvas.width,
    y: 0,
    len: Math.random()*80+50,
    speed: Math.random()*4+3,
    o:1
  });
}, 2000);

// ✨ Particles
let particles = [];
function createParticles(x,y){
  for(let i=0;i<30;i++){
    particles.push({
      x,y,
      dx:(Math.random()-0.5)*4,
      dy:(Math.random()-0.5)*4,
      life:1
    });
  }
}

// 🎬 Draw loop
function draw(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  stars.forEach(s=>{
    ctx.beginPath();
    ctx.arc(s.x,s.y,s.r,0,Math.PI*2);
    ctx.fillStyle=`rgba(159,211,255,${s.a})`;
    ctx.fill();
    s.a += (Math.random()-0.5)*0.05;
    s.a = Math.max(0.2, Math.min(1,s.a));
  });

  meteors.forEach((m,i)=>{
    ctx.beginPath();
    ctx.moveTo(m.x,m.y);
    ctx.lineTo(m.x-m.len,m.y+m.len);
    ctx.strokeStyle=`rgba(173,216,230,${m.o})`;
    ctx.lineWidth=2;
    ctx.stroke();
    m.x+=m.speed; m.y+=m.speed; m.o-=0.01;
    if(m.o<=0) meteors.splice(i,1);
  });

  particles.forEach((p,i)=>{
    ctx.beginPath();
    ctx.arc(p.x,p.y,2,0,Math.PI*2);
    ctx.fillStyle=`rgba(100,200,255,${p.life})`;
    ctx.fill();
    p.x+=p.dx; p.y+=p.dy; p.life-=0.02;
    if(p.life<=0) particles.splice(i,1);
  });

  requestAnimationFrame(draw);
}
draw();

// ⌨️ Typewriter
function typeWriter(text, el, speed=35){
  el.innerHTML="";
  let i=0;
  function typing(){
    if(i<text.length){
      el.innerHTML += text.charAt(i);
      i++;
      setTimeout(typing, speed);
    }
  }
  typing();
}

// 🚀 Start
function startExperience(e){
  const textEl = document.getElementById("text");
  textEl.style.display = "block";

  let msg = getMessageFromURL() || 
`Fatir sy minta maaf,sy tarik ulang kata kata 
kataku yg kemarin, maaf fatir seharusnya sy 
tdk besar besarkan itu masalah padahal itu 
cuma masalah keciil.

sy mau perbaiki semuanya,sy mau jadi teman mu
kalau kw mau,jadi teman ku lagi.

sy tarik ulang kata kata ku yg kemarin ,🙏🙏`;

  typeWriter(msg, textEl);
  createParticles(e.clientX, e.clientY);
}

// 🔗 Generate share link
function generateLink(){
  const msg = document.getElementById("msgInput").value;
  const encoded = btoa(unescape(encodeURIComponent(msg)));
  const url = location.origin + location.pathname + "#" + encoded;
  document.getElementById("linkOutput").innerText = url;
}

// 📩 Read message from URL
function getMessageFromURL(){
  if(location.hash.length > 1){
    try{
      return decodeURIComponent(escape(atob(location.hash.substring(1))));
    }catch(e){
      return null;
    }
  }
  return null;
}

// Resize fix
window.addEventListener("resize",()=>{
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
});
</script>

</body>
</html>
