<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MIRROR LAB</title>
<style>
*{box-sizing:border-box}
body{overflow-x:hidden}
body{margin:0;font-family:Inter,Segoe UI,Arial,sans-serif;background:#07182b;color:#edf7ff}
header{height:70px;padding:0 42px;display:flex;align-items:center;background:#061421;border-bottom:1px solid #19334a}
.brand{font-size:13px;font-weight:800;letter-spacing:3px}.brand span{display:block;font-size:9px;color:#8fb0c7;margin-top:4px;letter-spacing:2px}
.hero{max-width:1180px;margin:auto;padding:44px 20px 20px}.hero h1{font-size:52px;line-height:.98;margin:0 0 12px;letter-spacing:-2px}.hero p{color:#7f9bb2;margin:0}
.lab-grid{display:grid;grid-template-columns:minmax(0,1.55fr) 360px;gap:22px;margin-top:28px}
.card{background:#10243a;border:1px solid #1d3a53;border-radius:14px}
.canvas-card{overflow:hidden}.card-head{height:64px;padding:0 22px;display:flex;align-items:center;justify-content:space-between;color:#a9bdd0;font-size:12px}.card-head strong{color:#e8f5ff}
canvas{display:block;width:100%;height:420px;background:#081a2d}
.controls{padding:18px}.controls h2{margin:0 0 18px;font-size:17px}.control{margin:18px 0}.control label{display:flex;justify-content:space-between;font-size:13px;color:#b0c1d0}.control label b{color:#ffd166;font-size:16px}
input[type=range]{width:100%;height:5px;margin-top:12px;accent-color:#74e3ef}
.meter-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.meter{border:1px solid #274359;border-radius:10px;padding:14px}.meter small{color:#88a5ba}.meter b{display:block;font-size:28px;margin-top:6px}.meter.gold b{color:#ffd166}.meter.cyan b{color:#66dfeb}.match{margin-top:12px;padding:12px;border:1px solid #305269;border-radius:9px;color:#78e1ec;font-size:12px}
.toggles{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:14px}.toggles button,.record-btn{border:1px solid #2c4e64;background:#183149;color:#cbd9e5;border-radius:8px;padding:10px;cursor:pointer}.toggles button.active{border-color:#70d7e1;color:#70d7e1}
section{max-width:1180px;margin:40px auto 0;padding:0 20px}.section-title{margin:0 0 16px;font-size:24px}.eyebrow{font-size:10px;font-weight:800;letter-spacing:2px;color:#80c5d3;margin-bottom:8px}
.info-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}.info-card{background:#10243a;border:1px solid #1d3a53;border-radius:12px;padding:22px}.info-card h3{margin:0 0 12px}.info-card p{color:#91aabd;font-size:13px;line-height:1.7}.formula{display:flex;gap:16px;margin-top:14px}.formula div{flex:1;padding:14px;background:#0c1c2e;border-radius:8px}.formula b{color:#ffd166}.formula div:last-child b{color:#66dfeb}
.activities{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.activity{background:#10243a;border:1px solid #1d3a53;border-radius:12px;padding:20px}.activity small{color:#7dc8d4;font-weight:800}.activity h3{font-size:14px}.activity p{font-size:12px;line-height:1.6;color:#91aabd}.activity button{margin-top:10px;border:0;background:none;color:#7ddae5;padding:0;cursor:pointer}
.log-card{margin-top:18px;background:#10243a;border:1px solid #1d3a53;border-radius:12px;padding:20px}.log-head{display:flex;justify-content:space-between;align-items:center}.record-btn{background:#ffd166;border-color:#ffd166;color:#182336;font-weight:800}.clear-btn{background:none;border:0;color:#97b0c1;cursor:pointer}table{width:100%;border-collapse:collapse;margin-top:18px;font-size:12px}th{text-align:left;color:#7895aa;padding:12px;border-bottom:1px solid #29455b}td{padding:14px 12px;border-bottom:1px solid #1d3549;color:#bfd0dc}input.note{width:100%;border:0;outline:0;background:transparent;color:#eef7ff}
footer{max-width:1180px;margin:28px auto;padding:0 20px 26px;color:#728da1;font-size:10px;display:flex;justify-content:space-between}
@media(max-width:900px){.lab-grid{grid-template-columns:1fr}.hero h1{font-size:42px}.info-grid{grid-template-columns:1fr}.activities{grid-template-columns:1fr}.hero{padding-top:28px}}
@media(max-width:600px){header{padding:0 18px}.hero h1{font-size:34px}.meter-grid{grid-template-columns:1fr}.toggles{grid-template-columns:1fr}canvas{height:320px}}
</style>
</head>
<body>
<header><div class="brand">MIRROR LAB<span>A SMALL PHYSICS LAB</span></div></header>
<main>
<div class="hero">
<h1>See reflection<br>from every angle.</h1>
<p>Move the mirror. Change the ray. Notice what stays the same.</p>
<div class="lab-grid">
<div class="card canvas-card">
<div class="card-head"><strong>LIVE SIMULATION</strong><span>Plane mirror ray diagram</span></div>
<canvas id="scene"></canvas>
</div>
<aside class="card controls">
<h2>Your measurements</h2>
<div class="control"><label>Angle of incidence <b id="iLabel">40°</b></label><input id="incidence" type="range" min="5" max="80" value="40"></div>
<div class="meter-grid">
<div class="meter gold"><small>ANGLE OF INCIDENCE</small><b id="iValue">40°</b></div>
<div class="meter cyan"><small>ANGLE OF REFLECTION</small><b id="rValue">40°</b></div>
</div>
<div class="match">✓ Angles match: θᵢ = θᵣ</div>
<div class="control"><label>Mirror rotation <b id="mLabel">0°</b></label><input id="rotation" type="range" min="-35" max="35" value="0"></div>
<div class="toggles"><button id="normalBtn" class="active">● Show normal</button><button id="labelBtn" class="active">● Show labels</button></div>
</aside>
</div>
</div>
<section>
<div class="eyebrow">THE IDEA BEHIND THE DIAGRAM</div><h2 class="section-title">A quick reflection refresher</h2>
<div class="info-grid">
<div class="info-card"><h3>What happens at a plane mirror?</h3><p>When light reaches a smooth, flat mirror, it bounces back in a predictable direction. The point where the ray touches the mirror is the point of incidence.</p></div>
<div class="info-card"><h3>Two rays, one reference</h3><p>The incident ray travels toward the mirror. The reflected ray travels away from it. The normal is an imaginary line at 90° to the mirror, drawn through P.</p><div class="formula"><div><b>θᵢ</b><br><small>Angle of incidence</small></div><div><b>θᵣ</b><br><small>Angle of reflection</small></div></div></div>
</div>
</section>
<section>
<div class="eyebrow">TRY IT YOURSELF</div><h2 class="section-title">Three quick investigations</h2>
<div class="activities">
<div class="activity"><small>ACTIVITY 01</small><h3>Test three angles</h3><p>Try 20°, 40°, and 60°. Compare the incoming and reflected readings.</p><button onclick="setAngle(20)">Start with 20° →</button></div>
<div class="activity"><small>ACTIVITY 02</small><h3>Turn the mirror</h3><p>Rotate the mirror and watch how both rays change together.</p><button onclick="setMirror(20)">Rotate the mirror →</button></div>
<div class="activity"><small>ACTIVITY 03</small><h3>Hide the normal</h3><p>Hide the normal. How still can you tell where each angle is measured?</p><button onclick="toggleNormal()">Hide the normal →</button></div>
</div>
</section>
<section>
<div class="eyebrow">YOUR EXPERIMENT LOG</div><h2 class="section-title">Record what you find</h2>
<div class="log-card">
<div class="log-head"><strong>Results table · 5 readings</strong><div><button class="clear-btn" onclick="clearTable()">Clear table</button> <button class="record-btn" onclick="addReading()">＋ Record this reading</button></div></div>
<table><thead><tr><th>TRIAL</th><th>ANGLE OF INCIDENCE (°)</th><th>ANGLE OF REFLECTION (°)</th><th>OBSERVATION / NOTES</th></tr></thead><tbody id="tableBody"></tbody></table>
</div>
</section>
</main>
<footer><span>MIRROR LAB · A student-friendly reflection experiment</span><span>One mirror. One rule. Keep exploring.</span></footer>
<script>
const canvas=document.getElementById('scene'),ctx=canvas.getContext('2d');
const incidence=document.getElementById('incidence'),rotation=document.getElementById('rotation');
let showNormal=true,showLabels=true,rows=[];
function line(x1,y1,x2,y2,c,w=2,d=[]){ctx.beginPath();ctx.setLineDash(d);ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.strokeStyle=c;ctx.lineWidth=w;ctx.stroke();ctx.setLineDash([])}
function arrow(x1,y1,x2,y2,c){line(x1,y1,x2,y2,c,4);let a=Math.atan2(y2-y1,x2-x1);ctx.beginPath();ctx.moveTo(x2,y2);ctx.lineTo(x2-13*Math.cos(a-.42),y2-13*Math.sin(a-.42));ctx.lineTo(x2-13*Math.cos(a+.42),y2-13*Math.sin(a+.42));ctx.fillStyle=c;ctx.fill()}
function text(t,x,y,c,s=12){ctx.fillStyle=c;ctx.font=`600 ${s}px Arial`;ctx.fillText(t,x,y)}
function draw(){
const w=Math.max(320,canvas.clientWidth),h=Math.max(280,canvas.clientHeight);canvas.width=w*devicePixelRatio;canvas.height=h*devicePixelRatio;ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);
ctx.fillStyle='#081a2d';ctx.fillRect(0,0,w,h);
for(let x=20;x<w;x+=38)for(let y=20;y<h;y+=38){ctx.fillStyle='#d7ecff12';ctx.fillRect(x,y,1,1)}
const cx=w*.47,cy=h*.69,tilt=rotation.value*Math.PI/180,angle=incidence.value*Math.PI/180;
const tx=Math.cos(tilt),ty=Math.sin(tilt),nx=Math.sin(tilt),ny=-Math.cos(tilt),half=Math.min(210,w*.28);
line(cx-half*tx,cy-half*ty,cx+half*tx,cy+half*ty,'#bffaff',5);
let inX=tx*Math.sin(angle)-nx*Math.cos(angle),inY=ty*Math.sin(angle)-ny*Math.cos(angle);
let outX=tx*Math.sin(angle)+nx*Math.cos(angle),outY=ty*Math.sin(angle)+ny*Math.cos(angle);
let sx=cx-inX*230,sy=cy-inY*230;
arrow(sx,sy,cx,cy,'#ffd166');arrow(cx,cy,cx+outX*220,cy+outY*220,'#69dfe8');
ctx.beginPath();ctx.arc(sx,sy,8,0,7);ctx.fillStyle='#ffd166';ctx.fill();
ctx.beginPath();ctx.arc(cx,cy,5,0,7);ctx.fillStyle='#fff';ctx.fill();
if(showNormal)line(cx-nx*180,cy-ny*180,cx+nx*180,cy+ny*180,'#7f9bd0',2,[7,6]);
if(showLabels){text('LIGHT SOURCE',sx-45,sy-18,'#ffd166',11);text('INCIDENT RAY',sx+35,sy+30,'#ffd166',11);text('REFLECTED RAY',cx+outX*120-30,cy+outY*120-15,'#69dfe8',11);text('NORMAL',cx+nx*160+8,cy+ny*160,'#93a9d0',10);text('P',cx+10,cy+30,'#fff',11)}
ctx.beginPath();ctx.arc(cx,cy,48,Math.atan2(-inY,-inX),Math.atan2(ny,nx));ctx.strokeStyle='#ffd166';ctx.lineWidth=2;ctx.stroke();
ctx.beginPath();ctx.arc(cx,cy,62,Math.atan2(ny,nx),Math.atan2(outY,outX));ctx.strokeStyle='#69dfe8';ctx.lineWidth=2;ctx.stroke();
if(showLabels){text('θᵢ',cx-55,cy-25,'#ffd166',18);text('θᵣ',cx+48,cy-25,'#69dfe8',18)}
document.getElementById('iLabel').textContent=incidence.value+'°';document.getElementById('iValue').textContent=incidence.value+'°';document.getElementById('rValue').textContent=incidence.value+'°';document.getElementById('mLabel').textContent=rotation.value+'°';
}
incidence.oninput=draw;rotation.oninput=draw;
document.getElementById('normalBtn').onclick=function(){showNormal=!showNormal;this.classList.toggle('active',showNormal);draw()};
document.getElementById('labelBtn').onclick=function(){showLabels=!showLabels;this.classList.toggle('active',showLabels);draw()};
function setAngle(n){incidence.value=n;draw()}function setMirror(n){rotation.value=n;draw()}function toggleNormal(){showNormal=!showNormal;document.getElementById('normalBtn').classList.toggle('active',showNormal);draw()}
function addReading(){rows.push({i:incidence.value,r:incidence.value,n:''});renderTable()}
function clearTable(){rows=[];renderTable()}
function renderTable(){
  const b=document.getElementById('tableBody');
  b.innerHTML='';
  rows.forEach((r,n)=>{
    const tr=document.createElement('tr');
    tr.innerHTML=`<td>Trial ${n+1}</td><td>${r.i}°</td><td>${r.r}°</td><td></td>`;
    const note=document.createElement('input');
    note.className='note';
    note.placeholder='Add a note…';
    note.value=r.n || '';
    note.addEventListener('input',()=>{rows[n].n=note.value});
    tr.lastElementChild.appendChild(note);
    b.appendChild(tr);
  });
  document.querySelector('.log-head strong').textContent=`Results table · ${rows.length} reading${rows.length===1?'':'s'}`;
  if(!rows.length){
    const tr=document.createElement('tr');
    const td=document.createElement('td');
    td.colSpan=4;
    td.textContent='No readings yet. Adjust the angle, then select “Record this reading.”';
    td.style.textAlign='center';
    td.style.color='#91aabd';
    tr.appendChild(td);
    b.appendChild(tr);
  }
}
window.addEventListener('resize',draw);renderTable();draw();
</script>
</body>
</html>
