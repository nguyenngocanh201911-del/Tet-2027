
import os, zipfile, textwrap

base="/mnt/data/tet-world-2027"
os.makedirs(base, exist_ok=True)

files = {
"package.json": r'''{
  "name": "tet-world-2027",
  "version": "1.0.0",
  "private": true,
  "scripts": {"start": "node server.js"},
  "dependencies": {
    "express": "^4.21.2",
    "socket.io": "^4.8.1"
  }
}''',
"server.js": r'''const express = require("express");
const http = require("http");
const { Server } = require("socket.io");
const path = require("path");

const app = express();
const server = http.createServer(app);
const io = new Server(server);
const PORT = process.env.PORT || 3000;

app.use(express.static(path.join(__dirname, "public")));

const players = new Map();
const rooms = new Map();
const WORLD = "lang-chung";

function cleanName(value) {
  return String(value || "Khách").trim().replace(/[<>]/g, "").slice(0, 18) || "Khách";
}
function roomFor(id) {
  const p = players.get(id);
  return p ? p.room : null;
}
function roomPlayers(room) {
  return [...players.entries()]
    .filter(([, p]) => p.room === room)
    .map(([id, p]) => ({ id, name: p.name, x: p.x, z: p.z, color: p.color, outfit: p.outfit }));
}
function emitRoom(room, event, data) {
  io.to(room).emit(event, data);
}

io.on("connection", socket => {
  socket.on("join", ({ name, room, color, outfit } = {}) => {
    const wanted = String(room || WORLD).trim().toLowerCase().replace(/[^a-z0-9-]/g, "").slice(0, 20) || WORLD;
    const isPrivate = wanted !== WORLD;
    if (isPrivate && !rooms.has(wanted)) rooms.set(wanted, { created: Date.now() });
    const p = {
      name: cleanName(name),
      room: wanted,
      x: Math.random() * 5 - 2.5,
      z: Math.random() * 5 - 2.5,
      color: /^#[0-9a-f]{6}$/i.test(color) ? color : "#e99eae",
      outfit: String(outfit || "ao-dai").slice(0, 20)
    };
    players.set(socket.id, p);
    socket.join(wanted);
    socket.emit("joined", {
      id: socket.id, room: wanted, world: wanted === WORLD,
      players: roomPlayers(wanted)
    });
    socket.to(wanted).emit("player-joined", { id: socket.id, ...p });
    emitRoom(wanted, "notice", `${p.name} đã vào ${wanted === WORLD ? "làng Tết" : "phòng riêng"}!`);
  });

  socket.on("move", data => {
    const p = players.get(socket.id);
    if (!p) return;
    const x = Number(data?.x), z = Number(data?.z), rot = Number(data?.rot);
    if (!Number.isFinite(x) || !Number.isFinite(z) || !Number.isFinite(rot)) return;
    p.x = Math.max(-45, Math.min(45, x));
    p.z = Math.max(-45, Math.min(45, z));
    p.rot = rot;
    socket.to(p.room).emit("player-moved", {
      id: socket.id, x: p.x, z: p.z, rot: p.rot
    });
  });

  socket.on("chat", message => {
    const p = players.get(socket.id);
    if (!p) return;
    const text = String(message || "").trim().slice(0, 180);
    if (text) emitRoom(p.room, "chat", { name: p.name, text, id: socket.id });
  });

  socket.on("change-look", data => {
    const p = players.get(socket.id);
    if (!p) return;
    if (/^#[0-9a-f]{6}$/i.test(data?.color)) p.color = data.color;
    if (typeof data?.outfit === "string") p.outfit = data.outfit.slice(0, 20);
    socket.to(p.room).emit("player-look", {
      id: socket.id, color: p.color, outfit: p.outfit
    });
  });

  socket.on("interact", place => {
    const p = players.get(socket.id);
    if (!p) return;
    const allowed = ["cho-tet", "nha-minh", "bep", "vuon-hoa"];
    if (!allowed.includes(place)) return;
    emitRoom(p.room, "notice", `${p.name} đang khám phá ${place.replace("-", " ")}.`);
  });

  socket.on("disconnect", () => {
    const p = players.get(socket.id);
    if (!p) return;
    players.delete(socket.id);
    socket.to(p.room).emit("player-left", socket.id);
    emitRoom(p.room, "notice", `${p.name} đã rời đi.`);
  });
});

server.listen(PORT, "0.0.0.0", () => {
  console.log(`Tet World đang chạy tại http://localhost:${PORT}`);
});''',
"public/index.html": r'''<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Tết World 2027</title>
<style>
*{box-sizing:border-box}body{margin:0;overflow:hidden;font-family:system-ui,Arial;background:#b8d6e8;color:#704436}
#game{display:block;width:100vw;height:100vh}
.panel{background:#fff5e9ed;border:1px solid #e6c9a8;border-radius:16px;padding:10px 13px;box-shadow:0 4px 18px #58351d20}
#top{position:fixed;top:10px;left:10px;right:10px;display:flex;justify-content:space-between;align-items:flex-start;gap:8px;pointer-events:none}
#top>*{pointer-events:auto}
h1{font-family:Georgia,serif;font-size:18px;margin:0 0 3px;color:#a43d38}
button{border:0;border-radius:12px;padding:10px 13px;background:#a83c39;color:white;font-weight:700;cursor:pointer}
button.alt{background:#fff0d9;color:#80483a;border:1px solid #e2c39f}
#right{position:fixed;right:10px;top:86px;display:grid;gap:7px}
#bottom{position:fixed;left:10px;right:10px;bottom:10px;display:flex;justify-content:space-between;align-items:end;pointer-events:none}
#bottom>*{pointer-events:auto}
#pad{display:grid;grid-template-columns:45px 45px 45px;gap:5px}
#pad button{height:43px;padding:0;background:#fff1df;color:#81483b;border:1px solid #d8b997;font-size:19px;touch-action:none}
#actions{display:grid;gap:7px}
#status{position:fixed;left:50%;bottom:94px;transform:translateX(-50%);max-width:90vw;text-align:center;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#chatbox{position:fixed;left:10px;top:88px;width:min(270px,60vw);max-height:155px;overflow:auto;font-size:12px;pointer-events:none}
#chatform{position:fixed;left:10px;bottom:166px;display:flex;gap:5px;width:min(290px,75vw)}
#chatform input,#login input{min-width:0;width:100%;border:1px solid #d9b998;border-radius:10px;padding:9px;background:#fffaf3;color:#704436}
#login,#modal{position:fixed;inset:0;background:#432b1f66;display:grid;place-items:center;padding:18px}
#login .panel,#modal .panel{width:min(390px,95vw);text-align:center;padding:22px}
#login input{margin:7px 0}
#modal{display:none}
#modal .panel{text-align:left}
#modal h2{margin-top:0;color:#a43d38}
#modal .row{display:flex;gap:8px;flex-wrap:wrap}
#modal .row button{flex:1}
#modal p{line-height:1.5}
.small{font-size:11px;opacity:.8}
@media(min-width:800px){#chatform{bottom:12px;left:50%;transform:translateX(-50%)}#chatbox{top:90px}}
</style>
</head>
<body>
<canvas id="game"></canvas>

<div id="login">
 <div class="panel">
  <div style="font-size:42px">🧧🌸🏮</div>
  <h1 style="font-size:27px">Tết World 2027</h1>
  <p>Vào làng Tết, gặp bạn bè và chuẩn bị năm mới!</p>
  <input id="name" maxlength="18" placeholder="Tên nhân vật" value="Mai Anh">
  <input id="room" maxlength="20" placeholder="Mã phòng (để trống = thế giới chung)">
  <p class="small">Để vào phòng riêng, tất cả bạn bè nhập cùng một mã phòng.</p>
  <button id="join">Vào chơi 🌷</button>
 </div>
</div>

<div id="top">
 <div class="panel"><h1>🏮 TẾT WORLD 2027</h1><span id="roomLabel">Chưa vào game</span></div>
 <div class="panel">👥 <b id="count">0</b> người</div>
</div>
<div id="right">
 <button class="alt" id="camera">📷 Camera: Theo sau</button>
 <button class="alt" id="wardrobe">👗 Trang phục</button>
 <button class="alt" id="map">🗺️ Địa điểm</button>
</div>
<div id="chatbox" class="panel"></div>
<form id="chatform">
 <input id="chatinput" maxlength="180" placeholder="Nhắn với mọi người...">
 <button>Gửi</button>
</form>
<div id="bottom">
 <div id="pad">
  <span></span><button data-key="w">▲</button><span></span>
  <button data-key="a">◀</button><button data-key="s">▼</button><button data-key="d">▶</button>
 </div>
 <div id="actions"><button id="interact">✨ Tương tác</button></div>
</div>
<div id="status" class="panel">WASD / phím mũi tên để đi lại</div>
<div id="modal"><div class="panel"><h2 id="modalTitle"></h2><div id="modalBody"></div><button id="closeModal">Đóng</button></div></div>

<script src="/socket.io/socket.io.js"></script>
<script type="module" src="/game.js"></script>
</body>
</html>''',
"public/game.js": r'''import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js";

const socket = io();
const canvas = document.querySelector("#game");
const scene = new THREE.Scene();
scene.background = new THREE.Color("#b8d6e8");
scene.fog = new THREE.Fog("#b8d6e8", 45, 105);
const camera = new THREE.PerspectiveCamera(58, innerWidth/innerHeight, .1, 180);
const renderer = new THREE.WebGLRenderer({canvas, antialias:true});
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.outputColorSpace = THREE.SRGBColorSpace;

scene.add(new THREE.HemisphereLight(0xffffff, 0x78936b, 2.1));
const sun = new THREE.DirectionalLight(0xffe6c4, 2.5);
sun.position.set(-15,28,15); sun.castShadow=true; sun.shadow.mapSize.set(2048,2048); scene.add(sun);

const mat = (c, rough=.85) => new THREE.MeshStandardMaterial({color:c, roughness:rough});
const ground = new THREE.Mesh(new THREE.PlaneGeometry(120,120), mat("#a9c98f"));
ground.rotation.x=-Math.PI/2; ground.receiveShadow=true; scene.add(ground);

function box(x,y,z,w,h,d,color,group=scene){
 const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat(color));
 m.position.set(x,y,z);m.castShadow=true;m.receiveShadow=true;group.add(m);return m;
}
function sphere(x,y,z,sx,sy,sz,color,group=scene){
 const m=new THREE.Mesh(new THREE.SphereGeometry(1,20,16),mat(color));
 m.position.set(x,y,z);m.scale.set(sx,sy,sz);m.castShadow=true;group.add(m);return m;
}
// Roads and plaza
box(0,.035,0,8,.07,110,"#e9d2ad");
box(0,.04,0,110,.08,8,"#e9d2ad");
box(0,.045,0,22,.09,22,"#dfc49e");
// Trees and blossom clusters
function tree(x,z,pink=true){
 const g=new THREE.Group();g.position.set(x,0,z);
 const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.18,.27,2,9),mat("#805238"));trunk.position.y=1;g.add(trunk);
 for(let i=0;i<7;i++){
  const a=i*Math.PI*2/7;
  const crown=new THREE.Mesh(new THREE.SphereGeometry(.8,14,12),mat(pink?"#efb3bc":"#f1d17d"));
  crown.position.set(Math.cos(a)*.65,2.4+Math.sin(i*2)*.18,Math.sin(a)*.65);crown.castShadow=true;g.add(crown);
 }
 scene.add(g);
}
for(let i=0;i<26;i++){
 const a=i*Math.PI*2/26;tree(Math.cos(a)*30,Math.sin(a)*30,i%3!==0);
}
// Lanterns
for(let x=-20;x<=20;x+=5){
 const pole=box(x,2.4,-4,.09,4.8,.09,"#805238");
 sphere(x,4.1,-4,.35,.48,.35,"#c93c35");
}
// Buildings
const places=[];
function building(id,name,x,z,wall,roof){
 const g=new THREE.Group();g.position.set(x,0,z);
 box(0,2,0,7,4.1,6,wall,g);
 const r=new THREE.Mesh(new THREE.ConeGeometry(5.2,2.5,4),mat(roof));r.position.y=5.2;r.rotation.y=Math.PI/4;r.castShadow=true;g.add(r);
 box(0,1,3.06,1.25,2,.12,"#79503b",g);
 for(const sx of [-2.7,2.7])sphere(sx,3.2,3.12,.3,.43,.3,"#c83b35",g);
 scene.add(g);places.push({id,name,x,z});
}
building("nha-minh","Nhà mình",-13,-13,"#f1d4b6","#a83b35");
building("cho-tet","Chợ Tết",13,-13,"#f4d7ad","#bd5541");
building("bep","Nhà bếp",13,13,"#efd0b8","#a75d45");
building("vuon-hoa","Vườn hoa",-13,13,"#f1dfc6","#d07b91");

// Avatar with simple stylized 3D proportions
function makeAvatar(color="#e99eae", outfit="ao-dai"){
 const g=new THREE.Group();
 const skin=mat("#ffd2b2"), hair=mat("#49312e"), cloth=mat(color), dark=mat("#35282b");
 sphere(0,1.1,0,.39,.55,.29,color,g);
 sphere(0,2.05,0,.57,.59,.49,"#ffd2b2",g);
 sphere(0,2.28,-.13,.59,.53,.5,"#49312e",g);
 sphere(0,2.55,.02,.56,.25,.45,"#49312e",g);
 sphere(-.2,2.08,.43,.055,.085,.045,"#302329",g);
 sphere(.2,2.08,.43,.055,.085,.045,"#302329",g);
 sphere(-.35,1.94,.39,.09,.045,.025,"#f39b9c",g);
 sphere(.35,1.94,.39,.09,.045,.025,"#f39b9c",g);
 sphere(-.43,1.25,0,.15,.34,.16,"#ffd2b2",g);
 sphere(.43,1.25,0,.15,.34,.16,"#ffd2b2",g);
 const legL=sphere(-.17,.48,0,.16,.37,.17,"#f6e4d7",g);
 const legR=sphere(.17,.48,0,.16,.37,.17,"#f6e4d7",g);
 sphere(-.17,.14,.09,.19,.13,.25,"#9c4843",g);
 sphere(.17,.14,.09,.19,.13,.25,"#9c4843",g);
 sphere(.43,2.53,.08,.14,.1,.1,"#e77c91",g);
 sphere(.57,2.53,.08,.14,.1,.1,"#e77c91",g);
 g.userData.legs=[legL,legR];g.userData.cloth=cloth;g.userData.color=color;
 return g;
}
const myAvatar=makeAvatar();scene.add(myAvatar);
let myId=null, roomCode="lang-chung", joined=false, cameraMode="follow";
const others=new Map(), keys={};
let moving=false, lastSend=0, walkT=0, activePlace=null;

function addOther(p){
 if(p.id===myId)return;
 if(others.has(p.id))return;
 const avatar=makeAvatar(p.color,p.outfit);avatar.position.set(p.x||0,0,p.z||0);
 scene.add(avatar);others.set(p.id,{avatar,target:new THREE.Vector3(p.x||0,0,p.z||0),rot:0,name:p.name});
}
function removeOther(id){const p=others.get(id);if(p){scene.remove(p.avatar);others.delete(id);}}
socket.on("joined",data=>{
 myId=data.id;roomCode=data.room;joined=true;
 document.querySelector("#login").style.display="none";
 document.querySelector("#roomLabel").textContent=data.world?"🌏 Thế giới chung":"🔒 Phòng: "+roomCode;
 data.players.forEach(addOther);updateCount();
 status("Bạn đã vào làng Tết! Hãy khám phá nhé 🌸");
});
socket.on("player-joined",p=>{addOther(p);updateCount();});
socket.on("player-left",id=>{removeOther(id);updateCount();});
socket.on("player-moved",p=>{const o=others.get(p.id);if(o){o.target.set(p.x,0,p.z);o.rot=p.rot;}});
socket.on("player-look",p=>{const o=others.get(p.id);if(o){o.avatar.userData.cloth.color.set(p.color);}});
socket.on("notice",status);
socket.on("chat",m=>addChat(m.name+": "+m.text));
function updateCount(){document.querySelector("#count").textContent=others.size+1;}
function status(t){document.querySelector("#status").textContent=t;}
function addChat(t){const el=document.createElement("div");el.textContent=t;const box=document.querySelector("#chatbox");box.append(el);while(box.children.length>7)box.firstChild.remove();box.scrollTop=box.scrollHeight;}

document.querySelector("#join").onclick=()=>{
 const name=document.querySelector("#name").value.trim()||"Khách";
 const room=document.querySelector("#room").value.trim()||"lang-chung";
 socket.emit("join",{name,room});
};
document.querySelector("#chatform").onsubmit=e=>{
 e.preventDefault();const input=document.querySelector("#chatinput");
 if(input.value.trim())socket.emit("chat",input.value.trim());input.value="";
};
window.addEventListener("keydown",e=>{
 const k=e.key.toLowerCase();
 if(["w","a","s","d","arrowup","arrowdown","arrowleft","arrowright"," "].includes(k))e.preventDefault();
 keys[k]=true;
});
window.addEventListener("keyup",e=>keys[e.key.toLowerCase()]=false);
document.querySelectorAll("[data-key]").forEach(b=>{
 const k=b.dataset.key;
 b.addEventListener("pointerdown",e=>{e.preventDefault();keys[k]=true;b.setPointerCapture(e.pointerId);});
 ["pointerup","pointercancel","lostpointercapture"].forEach(ev=>b.addEventListener(ev,()=>keys[k]=false));
});
document.querySelector("#camera").onclick=()=>{
 cameraMode=cameraMode==="follow"?"overview":"follow";
 document.querySelector("#camera").textContent=cameraMode==="follow"?"📷 Camera: Theo sau":"📷 Camera: Toàn cảnh";
};
function modal(title,html){
 document.querySelector("#modalTitle").textContent=title;
 document.querySelector("#modalBody").innerHTML=html;
 document.querySelector("#modal").style.display="grid";
}
document.querySelector("#closeModal").onclick=()=>document.querySelector("#modal").style.display="none";
document.querySelector("#wardrobe").onclick=()=>modal("👗 Tủ đồ Tết",`
 <p>Chọn màu áo của nhân vật:</p><div class="row">
 <button onclick="changeLook('#e99eae')">Hồng</button>
 <button onclick="changeLook('#a8c5e5')">Xanh</button>
 <button onclick="changeLook('#f0cf78')">Vàng</button>
 <button onclick="changeLook('#b5c89b')">Xanh lá</button></div>`);
window.changeLook=color=>{
 myAvatar.userData.cloth.color.set(color);
 socket.emit("change-look",{color,outfit:"ao-dai"});
 document.querySelector("#modal").style.display="none";
 status("Đã đổi trang phục! 👗");
};
document.querySelector("#map").onclick=()=>modal("🗺️ Địa điểm trong làng",`
 <p>🏡 Nhà mình – phía Tây Bắc</p><p>🏪 Chợ Tết – phía Đông Bắc</p>
 <p>🍳 Nhà bếp – phía Đông Nam</p><p>🌸 Vườn hoa – phía Tây Nam</p>
 <p class="small">Đi đến gần địa điểm rồi nhấn Tương tác.</p>`);
function interact(){
 let best=null,dist=Infinity;
 for(const p of places){const d=Math.hypot(myAvatar.position.x-p.x,myAvatar.position.z-p.z);if(d<dist){dist=d;best=p;}}
 if(best&&dist<9){
  socket.emit("interact",best.id);
  const actions={
   "nha-minh":`<p>🏡 Đây là nhà của bạn. Hãy chuẩn bị trang trí nhà đón Tết!</p><button onclick="status('Tính năng trang trí nhà sẽ được mở rộng ở bản tiếp theo.')">Trang trí nhà</button>`,
   "cho-tet":`<p>🛍️ Chợ Tết đông vui quá! Bạn có thể mua hoa, bánh chưng và mứt Tết.</p><button onclick="status('Bạn đã ghé thăm chợ Tết!')">Mua đồ Tết</button>`,
   "bep":`<p>🍳 Cùng chuẩn bị món ngon ngày Tết nào!</p><button onclick="status('Bếp đã sẵn sàng!')">Nấu ăn</button>`,
   "vuon-hoa":`<p>🌸 Vườn hoa xuân rực rỡ!</p><button onclick="status('Bạn đã ngắm hoa xuân!')">Ngắm hoa</button>`
  };
  modal(best.name,actions[best.id]);
 }else status("Đi đến gần nhà, chợ hoặc vườn hoa để tương tác nhé!");
}
document.querySelector("#interact").onclick=interact;

const clock=new THREE.Clock();
function animate(){
 requestAnimationFrame(animate);
 const dt=Math.min(clock.getDelta(),.05);
 let dx=(keys.d||keys.arrowright?1:0)-(keys.a||keys.arrowleft?1:0);
 let dz=(keys.s||keys.arrowdown?1:0)-(keys.w||keys.arrowup?1:0);
 moving=!!(dx||dz);
 if(moving){
  const len=Math.hypot(dx,dz);dx/=len;dz/=len;
  const speed=7.2;
  myAvatar.position.x=THREE.MathUtils.clamp(myAvatar.position.x+dx*speed*dt,-48,48);
  myAvatar.position.z=THREE.MathUtils.clamp(myAvatar.position.z+dz*speed*dt,-48,48);
  myAvatar.rotation.y=Math.atan2(dx,dz);
  walkT+=dt*11;
  myAvatar.userData.legs[0].rotation.x=Math.sin(walkT)*.55;
  myAvatar.userData.legs[1].rotation.x=-Math.sin(walkT)*.55;
  myAvatar.position.y=Math.abs(Math.sin(walkT))*.035;
 }else{
  myAvatar.userData.legs.forEach(l=>l.rotation.x=THREE.MathUtils.damp(l.rotation.x,0,10,dt));
  myAvatar.position.y=0;
 }
 const now=performance.now();
 if(joined&&now-lastSend>80){
  socket.emit("move",{x:myAvatar.position.x,z:myAvatar.position.z,rot:myAvatar.rotation.y});
  lastSend=now;
 }
 for(const o of others.values()){
  o.avatar.position.lerp(o.target,Math.min(1,dt*12));
  o.avatar.rotation.y=o.rot;
 }
 let desired;
 if(cameraMode==="follow"){
  const behind=new THREE.Vector3(0,5.1,-8.5).applyAxisAngle(new THREE.Vector3(0,1,0),myAvatar.rotation.y);
  desired=myAvatar.position.clone().add(behind);
 }else{
  desired=myAvatar.position.clone().add(new THREE.Vector3(13,19,13));
 }
 camera.position.lerp(desired,1-Math.exp(-dt*5));
 camera.lookAt(myAvatar.position.x,myAvatar.position.y+1.3,myAvatar.position.z);
 renderer.render(scene,camera);
}
camera.position.set(0,7,-9);animate();
window.addEventListener("resize",()=>{
 camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);
});'''
}

for name, content in files.items():
    path=os.path.join(base,name)
    os.makedirs(os.path.dirname(path),exist_ok=True)
    with open(path,"w",encoding="utf-8") as f:
        f.write(content)

zip_path="/mnt/data/tet-world-2027.zip"
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as z:
    for root,dirs,names in os.walk(base):
        for name in names:
            full=os.path.join(root,name)
            z.write(full,os.path.relpath(full,base))
print(zip_path, os.path.getsize(zip_path), "bytes")
