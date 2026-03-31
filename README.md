<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<title>Maru-Style Gacha</title>
<style>
body{margin:0;font-family:sans-serif;background:#0f172a;color:#fff;text-align:center}
.header{background:linear-gradient(90deg,#ff9a9e,#fad0c4);padding:15px;font-size:22px;color:black}
.container{padding:15px;max-width:600px;margin:auto}
.card{background:#111;padding:10px;margin:10px 0;border-radius:10px}
button{padding:8px 12px;border:none;border-radius:6px;cursor:pointer;margin:4px}
.buy{background:gold;color:black} .roll{background:#0ff;color:black}
.log{height:200px;overflow:auto;background:#000;padding:10px;font-family:monospace;font-size:12px}
.god{color:orange;font-weight:bold} .salt{color:#777} .win{color:#0f0} .topup{color:#0ff}
</style>
</head>
<body>

<div class="header">🛒 Maru-Style Gacha</div>
<div class="container">

<div>💰 พอยท์: <span id="point">100</span></div>
<div>📦 เหลือกล่อง: <span id="box">4200</span></div>

<div class="card">
<h3>📦 ซื้อไอดี</h3>
<div>ธรรมดา (10 พอยท์) <button class="buy" onclick="buy(10)">ซื้อ</button></div>
<div>พรีเมียม (50 พอยท์) <button class="buy" onclick="buy(50)">ซื้อ</button></div>
</div>

<div class="card">
<h3>🎰 สุ่มโบนัส</h3>
<input id="n" type="number" placeholder="จำนวนสุ่ม">
<button class="roll" onclick="roll()">สุ่ม</button>
</div>

<div class="card">
<h3>📜 ประวัติ</h3>
<div class="log" id="history"></div>
</div>

<div class="card">
<h3>💎 รางวัล</h3>
<div class="log" id="rewards"></div>
</div>

<div class="card">
<h3>💳 เติมพอยท์</h3>
<input id="topupAmount" type="number" placeholder="จำนวนพอยท์">
<button onclick="topup()">เติม</button>
</div>

</div>

<script>
let p=100,box=4200,c=0;
let history=JSON.parse(localStorage.getItem("history")||"[]");
let rewards=JSON.parse(localStorage.getItem("rewards")||"[]");
let rewardPos=[100,250,500,730,1450];

function save(){localStorage.setItem("history",JSON.stringify(history));localStorage.setItem("rewards",JSON.stringify(rewards));localStorage.setItem("points",p);localStorage.setItem("box",box);}
function getTime(){return new Date().toLocaleTimeString()}
function u(){
 document.getElementById("point").innerText=p;
 document.getElementById("box").innerText=box;
 document.getElementById("history").innerHTML=history.slice(-50).map(x=>{
  let cls="";if(x.includes("เติม"))cls="topup";else if(x.includes("ซื้อ"))cls="win";else if(x.includes("GOD"))cls="god";else if(x.includes("เกลือ"))cls="salt";
  return `<div class="${cls}">${x}</div>`}).join("");
 document.getElementById("rewards").innerHTML=rewards.map(x=>`<div class="god">${x}</div>`).join("");
 save();
}

function topup(){let n=parseInt(document.getElementById("topupAmount").value);if(!n||n<=0)return alert("ใส่จำนวน");p+=n;history.push(`เติม+${n} [${getTime()}]`);u();}
function buy(price){if(p<price)return alert("พอยท์ไม่พอ");if(box<=0)return alert("หมดแล้ว");p-=price;c++;box--;let id="USER_"+Math.random().toString(36).substring(2,6);history.push(`ซื้อ ${id} [${getTime()}]`);if(rewardPos.includes(c)){if(c==1450)history.push(`⭐ JACKPOT ${c} [${getTime()}]`);else{history.push(`💰 +10 (${c}) [${getTime()}]`);p+=10;}rewards.push(id);}else history.push(`เกลือ ${c} [${getTime()}]`);u();}
function roll(){let n=parseInt(document.getElementById("n").value);if(!n||n<=0)return alert("ใส่จำนวน");if(p<n)return alert("พอยท์ไม่พอ");for(let i=0;i<n;i++){if(box<=0)break;p--;c++;box--;if(rewardPos.includes(c)){if(c==1450)history.push(`⭐ JACKPOT ${c} [${getTime()}]`);else{history.push(`💰 +10 (${c}) [${getTime()}]`);p+=10;}rewards.push("USER_"+Math.random().toString(36).substring(2,6));}else history.push(`เกลือ ${c} [${getTime()}]`);}u();}
if(localStorage.getItem("points"))p=parseInt(localStorage.getItem("points")||100);if(localStorage.getItem("box"))box=parseInt(localStorage.getItem("box")||4200);u();
</script>

</body>
</html>
