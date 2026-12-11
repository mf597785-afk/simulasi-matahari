[Uploading index.html…]()
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Menentukan Sudut Matahari</title>
<meta name="claude:search" content="Simulator interaktif untuk menentukan sudut matahari dari data praktikum tiang dan bayangan: adegan 3D dengan tokoh pengukur dan meteran, matahari bergerak di kubah langit, slider jam dan tombol putar. Panel rumus menjelaskan asal setiap rumus (equation of time, deklinasi, sudut jam, altitude, zenit, azimut) dengan angka yang ikut berubah dan menyorot sudutnya di adegan 3D, plus grafik teori vs ukur, tabel data, dan kuis.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
<style>
/* Plan: warm "field notebook meets observatory" — deep navy ink, sun-amber accent, teal for measured data. */
:root{--bg:#F6F1E7;--panel:#FFFDF8;--ink:#14213D;--mute:#5B6478;--line:#E3DCCD;--sun:#F59E0B;--sun2:#FB7A3C;--meas:#0E9F8E;--theo:#F59E0B;--chip:#EFE8DA}
@media (prefers-color-scheme:dark){:root{--bg:#0D1424;--panel:#141D31;--ink:#EEF1F7;--mute:#9AA4BA;--line:#25304A;--chip:#1C2740;--meas:#2DD4BF}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 "Plus Jakarta Sans",system-ui,sans-serif}
.mono{font-family:"JetBrains Mono",ui-monospace,monospace}
button{font:inherit;color:inherit;cursor:pointer}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<style>
header{padding:18px 22px 6px;display:flex;flex-wrap:wrap;gap:10px 20px;align-items:end;justify-content:space-between}
header h1{margin:0;font-size:clamp(22px,3vw,32px);font-weight:800;letter-spacing:-.02em}
header h1 span{color:var(--sun)}
header p{margin:2px 0 0;color:var(--mute);font-size:14px}
.wm{display:inline-block;margin-top:4px;font-size:12px;font-weight:700;letter-spacing:.06em;color:var(--mute);opacity:.75;border:1px dashed var(--line);border-radius:999px;padding:1px 10px}
.hbtn{display:flex;gap:8px;flex-wrap:wrap}
.btn{border:1px solid var(--line);background:var(--panel);padding:8px 14px;border-radius:999px;font-weight:600;font-size:14px}
.btn:hover{border-color:var(--sun)}
.btn.pri{background:var(--ink);color:var(--bg);border-color:var(--ink)}
</style>
<style>
.nav{display:flex;gap:6px;padding:8px 22px 0;flex-wrap:wrap}
.nav a{text-decoration:none;color:var(--mute);font-weight:800;font-size:15px;padding:10px 18px;border-radius:14px 14px 0 0;border:1px solid transparent;border-bottom:0}
.nav a.on{color:var(--ink);background:var(--panel);border-color:var(--line)}
@media (max-width:900px){.nav{padding:8px 12px 0}}
</style>
<header>
  <div>
    <h1>Menentukan <span>Sudut Matahari</span></h1>
    <div class="wm">kelompok6-DTU-2A PTU</div>
    <p id="sub">Lapangan basket Politeknik Negeri Bandung · 6 Oktober 2026 · tiang 212 cm</p>
  </div>
  <div class="hbtn">
    <button class="btn" id="quizBtn">🎯 Kuis audiens</button>
    <button class="btn pri" id="fsBtn">⛶ Mode presentasi</button>
  </div>
</header>

<style>
.wrap{padding:10px 22px 30px;display:grid;gap:16px;grid-template-columns:minmax(0,1.65fr) minmax(300px,1fr)}
@media (max-width:900px){.wrap{grid-template-columns:1fr;padding:8px 12px 24px}}
.card{background:var(--panel);border:1px solid var(--line);border-radius:20px;overflow:hidden}
.scene{position:relative;aspect-ratio:16/10;min-height:300px}
.scene canvas{width:100%;height:100%;display:block;touch-action:none;cursor:grab}
.hint{position:absolute;right:12px;top:10px;font-size:12px;color:#fff;background:#0006;padding:3px 10px;border-radius:999px}
.clock{position:absolute;left:14px;top:12px;color:#fff;text-shadow:0 2px 8px #0007}
.clock b{font-size:clamp(28px,4vw,46px);display:block;line-height:1}
.clock small{opacity:.9;font-size:13px}
.banner{position:absolute;left:50%;bottom:16px;transform:translateX(-50%);background:var(--sun);color:#14213D;font-weight:800;padding:8px 18px;border-radius:999px;opacity:0;transition:opacity .3s;white-space:nowrap}
.banner.on{opacity:1}
.ctrl{display:flex;gap:10px;align-items:center;padding:12px 14px;border-top:1px solid var(--line);flex-wrap:wrap}
.ctrl input[type=range]{flex:1;min-width:180px;accent-color:var(--sun)}
.play{width:44px;height:44px;border-radius:50%;border:0;background:var(--sun);color:#14213D;font-size:18px;font-weight:800}
.ctrl select{background:var(--chip);border:1px solid var(--line);border-radius:10px;padding:6px;color:var(--ink);font:inherit;font-size:13px}
.legend{display:flex;gap:14px;font-size:12px;color:var(--mute);padding:0 14px 12px;flex-wrap:wrap}
.legend i{display:inline-block;width:18px;height:4px;border-radius:2px;vertical-align:middle;margin-right:5px}
</style>
<main class="wrap">
<section>
  <div class="card">
    <div class="scene">
      <canvas id="scene"></canvas>
      <div class="clock"><b class="mono" id="clk">11:40</b><small id="clk2">WIB · AST 11:42</small></div>
      <div class="hint">geser untuk memutar kamera</div>
      <div class="cap" id="cap"></div>
      <div class="banner" id="banner">☀ Matahari hampir di zenit — bayangan nyaris hilang!</div>
    </div>
    <div class="ctrl">
      <button class="play" id="play" aria-label="Putar">▶</button>
      <button class="btn" id="prev" title="Titik data sebelumnya (P)">⟨ data</button>
      <input type="range" id="t" min="600" max="900" step="1" value="700" aria-label="Jam">
      <button class="btn" id="next" title="Titik data berikutnya (N)">data ⟩</button>
      <select id="speed" aria-label="Kecepatan"><option value="10">10 mnt/dtk</option><option value="20" selected>20 mnt/dtk</option><option value="45">45 mnt/dtk</option></select>
    </div>
    <div class="legend">
      <span><i style="background:#3a3a3a"></i>bayangan teori</span>
      <span><i style="background:var(--meas)"></i>bayangan ukur</span>
      <span><i style="background:var(--sun)"></i>sinar matahari</span>
      <span><i style="background:#fff;border:1px dashed #999"></i>lintasan matahari hari ini</span>
    </div>
  </div>

<style>
.chartc{margin-top:16px;padding:14px}
.tabs{display:flex;gap:6px;margin-bottom:8px;flex-wrap:wrap;align-items:center}
.tab{border:1px solid var(--line);background:transparent;border-radius:999px;padding:5px 12px;font-size:13px;font-weight:600}
.tab.on{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.tabs h3{margin:0 auto 0 0;font-size:16px}
#chart{width:100%;height:260px;display:block}
</style>
  <div class="card chartc">
    <div class="tabs">
      <h3>Teori vs ukur</h3>
      <button class="tab on" data-m="beta">Altitude β</button>
      <button class="tab" data-m="shadow">Panjang bayangan</button>
      <button class="tab" data-m="zen">Zenit θ</button>
    </div>
    <canvas id="chart"></canvas>
  </div>
</section>

<style>
aside{display:flex;flex-direction:column;gap:16px}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:1px;background:var(--line)}
.st{background:var(--panel);padding:12px 14px}
.st label{display:block;font-size:12px;color:var(--mute)}
.st b{font-size:22px}
.st em{font-style:normal;font-size:12px;color:var(--mute)}
.st.big{grid-column:span 2;display:flex;gap:18px;align-items:end}
.st.big div{flex:1}
.st .th{color:var(--sun)}
.st .ms{color:var(--meas)}
.chain{padding:12px 14px;font-size:13px;color:var(--mute);border-top:1px solid var(--line)}
.chain .mono{color:var(--ink);font-size:12.5px}
.sum{padding:14px}
.sum h3{margin:0 0 8px;font-size:16px}
.sum ul{margin:0;padding-left:18px}
.sum li{margin:3px 0}
.sum strong{color:var(--sun)}
</style>
<aside>
  <div class="card">
    <div class="stats">
      <div class="st big">
        <div><label>Altitude β (teori)</label><b class="mono th" id="sBt">–</b></div>
        <div><label>Altitude β (ukur)</label><b class="mono ms" id="sBm">–</b><br><em id="sBmn"></em></div>
      </div>
      <div class="st"><label>Azimut φ (dari selatan)</label><b class="mono" id="sPhi">–</b><br><em id="sPhin"></em></div>
      <div class="st"><label>Zenit θ = 90° − β</label><b class="mono" id="sZen">–</b></div>
      <div class="st"><label>Bayangan teori</label><b class="mono" id="sSt">–</b></div>
      <div class="st"><label>Bayangan ukur</label><b class="mono ms" id="sSm">–</b></div>
      <div class="st"><label>Sudut jam H</label><b class="mono" id="sH">–</b><br><em id="sHn"></em></div>
      <div class="st"><label>Deklinasi δ</label><b class="mono" id="sD">–</b><br><em>n = <span id="sN"></span></em></div>
    </div>
  </div>
  <div class="card rumus">
    <div class="rhead">
      <h3>📐 Rumus & asal-usulnya</h3>
      <p>Angka mengikuti jam di slider. Klik kartu atau tekan ◀ ▶ untuk menyorot sudutnya di adegan 3D.</p>
      <div class="cbtn"><button class="btn" id="rPrev">◀</button><button class="btn pri" id="rNext">Rumus berikutnya ▶</button><button class="btn" id="rOff">Tutup sorotan</button></div>
    </div>
    <ol class="steps" id="steps"></ol>
  </div>
  <div class="card sum">
    <h3>Ringkasan hasil</h3>
    <ul id="sumList"></ul>
  </div>
</aside>

<style>
.calc{grid-column:1/-1;padding:16px}
.calc h3{margin:0;font-size:19px}
.calc>p{margin:4px 0 12px;color:var(--mute);font-size:13.5px}
.cin{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
.cin label{font-size:12px;color:var(--mute);display:flex;flex-direction:column;gap:4px}
.cin input,.cin select{background:var(--chip);border:1px solid var(--line);border-radius:10px;padding:8px;color:var(--ink);font:inherit;min-width:0}
.cbtn{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0;align-items:center}
.cbtn .sp{flex:1}
.prog{font-size:13px;color:var(--mute)}
.chk{font-size:13px;display:flex;gap:6px;align-items:center}
.steps{list-style:none;padding:0;margin:0;display:grid;grid-template-columns:repeat(auto-fill,minmax(290px,1fr));gap:12px}
.step{border:1px solid var(--line);border-radius:16px;padding:12px 14px;background:var(--bg);position:relative;transition:opacity .4s,transform .4s,filter .4s;min-width:0}
.step.lock{opacity:.3;filter:blur(4px);transform:scale(.97)}
.step.cur{border-color:var(--sun);box-shadow:0 0 0 3px color-mix(in srgb,var(--sun) 25%,transparent)}
.step .no{position:absolute;right:12px;top:10px;font-weight:800;color:var(--mute);font-size:12px}
.step h4{margin:0 26px 4px 0;font-size:15px}
.step .why{font-size:12.5px;color:var(--mute);margin:0 0 8px}
.step .fm,.step .sb{font-family:"JetBrains Mono",monospace;font-size:12.5px;overflow-x:auto;white-space:nowrap;padding:6px 8px;border-radius:8px}
.step .fm{background:var(--chip)}
.step .sb{color:var(--mute)}
.step .rs{font-family:"JetBrains Mono",monospace;font-size:21px;font-weight:700;color:var(--sun);margin-top:4px}
.step.meas .rs{color:var(--meas)}
.step svg{width:100%;height:auto;display:block;margin-top:8px}
.xtra td{color:#8B5CF6}
.rumus{display:flex;flex-direction:column;max-height:82vh}
.rhead{padding:14px 14px 0}
.rhead h3{margin:0;font-size:16px}
.rhead p{margin:4px 0 0;color:var(--mute);font-size:12.5px}
.rumus .cbtn{margin:10px 0}
.rumus .steps{grid-template-columns:1fr;overflow-y:auto;padding:0 14px 14px}
.rumus .step{cursor:pointer}
.rumus .step svg{max-height:150px}
.rumus .step .fm,.rumus .step .sb{white-space:normal;overflow-wrap:anywhere}
.cap{position:absolute;left:12px;right:12px;bottom:12px;background:#14213De0;color:#fff;padding:10px 14px;border-radius:14px;font-size:14px;line-height:1.4;display:none}
.cap.on{display:block}
.cap b{color:#FBBF24}
.cgrid{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,1fr);gap:14px;align-items:start}
.cgrid .steps{grid-template-columns:1fr}
.c3d{position:sticky;top:10px;border-radius:18px;overflow:hidden;border:1px solid var(--line)}
.c3d .replay{position:absolute;right:12px;top:12px;background:#ffffffe6;color:#14213D}
.cap{position:absolute;left:12px;right:12px;bottom:12px;background:#14213De0;color:#fff;padding:10px 14px;border-radius:14px;font-size:14px;line-height:1.4}
.cap b{color:#FBBF24}
@media (max-width:900px){.cgrid{grid-template-columns:1fr}.c3d{position:relative;top:0}}
.del{border:0;background:transparent;color:#e5484d;font-weight:800}
</style>
<style>
.tablec{grid-column:1/-1;padding:14px;overflow:auto}
.tablec h3{margin:0 0 4px;font-size:16px}
.tablec p{margin:0 0 10px;color:var(--mute);font-size:13px}
table{border-collapse:collapse;width:100%;min-width:720px;font-size:14px}
th,td{padding:7px 10px;text-align:right;border-bottom:1px solid var(--line);white-space:nowrap}
th{font-size:12px;color:var(--mute);font-weight:600;position:sticky;top:0;background:var(--panel)}
th:first-child,td:first-child{text-align:left}
tbody tr{cursor:pointer}
tbody tr:hover{background:var(--chip)}
tr.cur{background:color-mix(in srgb,var(--sun) 18%,transparent)!important}
tr.cloud td{color:var(--mute);font-style:italic}
.ok{color:var(--meas);font-weight:700}
</style>
<div class="card tablec">
  <h3>Tabel pencatatan & perhitungan</h3>
  <p>Klik baris untuk melompat ke jam tersebut. β ukur = arctan(tinggi tiang ÷ bayangan). Jam 12:50 dan 13:00 mendung, jadi tidak ada bayangan.</p>
  <table><thead><tr><th>No</th><th>Jam (WIB)</th><th>Bayangan ukur (cm)</th><th>β ukur</th><th>θ ukur</th><th>β teori</th><th>φ teori</th><th>Bayangan teori (cm)</th><th>Selisih β</th></tr></thead><tbody id="tb"></tbody></table>
</div>
</main>

<style>
.modal{position:fixed;inset:0;background:#0009;display:none;align-items:center;justify-content:center;padding:16px;z-index:9}
.modal.on{display:flex}
.box{background:var(--panel);border-radius:22px;padding:22px;max-width:520px;width:100%;border:1px solid var(--line)}
.box h2{margin:0 0 6px;font-size:22px}
.box p{color:var(--mute);margin:0 0 14px}
.opts{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.opt{padding:14px;border-radius:14px;border:2px solid var(--line);background:var(--chip);font-size:20px;font-weight:800}
.opt.right{border-color:var(--meas);background:color-mix(in srgb,var(--meas) 20%,transparent)}
.opt.wrong{border-color:#e5484d;opacity:.7}
.fld{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.fld label{font-size:12px;color:var(--mute);display:flex;flex-direction:column;gap:4px}
.fld input{background:var(--chip);border:1px solid var(--line);border-radius:10px;padding:8px;color:var(--ink);font:inherit}
.row{display:flex;gap:8px;justify-content:flex-end;margin-top:16px}
</style>
<div class="modal" id="quiz"><div class="box">
  <h2>🎯 Tebak dulu!</h2>
  <p>Pada 6 Oktober 2026 di Polban, jam berapa bayangan tiang paling pendek (hampir hilang)?</p>
  <div class="opts" id="opts"></div>
  <p id="qres" style="margin:14px 0 0"></p>
  <div class="row"><button class="btn" id="qClose">Tutup</button><button class="btn pri" id="qShow">Tunjukkan di simulator</button></div>
</div></div>
<script>
// ---------- data praktikum ----------
const RAW=[["11:10",26],["11:20",17.5],["11:30",9],["11:40",0],["11:50",8],["12:00",16.5],["12:10",27.5],["12:20",35],["12:30",44],["12:40",55],["12:50",null],["13:00",null],["13:10",89],["13:20",97],["13:30",108],["13:40",121],["13:50",133],["14:00",147],["14:10",159]];
const DEF={P:212,date:"2026-10-06",lat:-6.870793,lon:107.571964,lsm:105};
let C={...DEF};
const toMin=s=>{const[h,m]=s.split(":").map(Number);return h*60+m};
const DATA=RAW.map(([t,s])=>({t,m:toMin(t),s}));
const R=Math.PI/180;
const fmtT=m=>{m=((Math.round(m)%1440)+1440)%1440;return String(Math.floor(m/60)).padStart(2,"0")+":"+String(m%60).padStart(2,"0")};
const f=(x,d=1)=>x.toFixed(d).replace(".",",").replace("-","−");

// ---------- teori (rumus modul) ----------
function dayN(ds){const d=new Date(ds+"T00:00:00Z");return Math.round((d-Date.UTC(d.getUTCFullYear(),0,1))/864e5)+1}
function sunAt(min,K=C){
  const n=dayN(K.date),G=(n-1)/365*360*R;
  const ET=2.2918*(0.0075+0.1868*Math.cos(G)-3.2077*Math.sin(G)-1.4615*Math.cos(2*G)-4.089*Math.sin(2*G));
  const dec=23.45*Math.sin(360*(n+284)/365*R);
  const LST=min/60, AST=LST+ET/60+(K.lon-K.lsm)/15, H=15*(AST-12);
  const L=K.lat*R,d=dec*R,h=H*R;
  const sb=Math.cos(L)*Math.cos(d)*Math.cos(h)+Math.sin(L)*Math.sin(d);
  const beta=Math.asin(Math.max(-1,Math.min(1,sb)))/R;
  const E=-Math.cos(d)*Math.sin(h), N=Math.cos(L)*Math.sin(d)-Math.sin(L)*Math.cos(d)*Math.cos(h), U=sb;
  const phi=Math.atan2(-E,-N)/R; // dari selatan, + ke barat (sore)
  const shadow=beta>0.5?K.P/Math.tan(beta*R):Infinity;
  return {n,G:G/R,ET,dec,LST,AST,H,beta,phi,shadow,vec:[E,N,U],sb};
}
function noonLST(){const s=sunAt(720);return (12-s.ET/60-(C.lon-C.lsm)/15)*60}
const betaM=s=>s===0?90:Math.atan(C.P/s)/R;
let EXTRA=[];

const saveExtra=()=>{try{localStorage.setItem("sudutExtra",JSON.stringify(EXTRA))}catch(e){}};
function measAt(min){ // interpolasi linier, tidak melewati data kosong
  if(OVR!==undefined) return OVR;
  const x2=EXTRA.find(d=>Math.abs(d.m-min)<0.5);
  if(x2) return {s:x2.s,exact:true,t:x2.t+" (tambahan)"};
  const v=DATA.filter(d=>d.s!==null);
  const ex=DATA.find(d=>Math.abs(d.m-min)<0.5);
  if(ex) return ex.s===null?{cloud:true,exact:true}:{s:ex.s,exact:true,t:ex.t};
  for(let i=0;i<v.length-1;i++) if(min>v[i].m&&min<v[i+1].m){
    if(v[i+1].m-v[i].m>10) return {cloud:true};
    const p=(min-v[i].m)/(v[i+1].m-v[i].m);return {s:v[i].s+(v[i+1].s-v[i].s)*p,exact:false};
  }
  return null;
}

// ---------- state ----------
const $=id=>document.getElementById(id);
let T=700, playing=false, yaw=-0.55, pitch=0.42, mode="beta";
const slider=$("t");

// ---------- adegan 3D ----------
let cv=$("scene"),cx=cv.getContext("2d");
let OVR,HL="",CUR_KEY="",ANIM0=0;
const eio=p=>p<.5?4*p*p*p:1-Math.pow(-2*p+2,3)/2;
let W=0,Hh=0,DPR=1;
function fit(c){DPR=Math.min(2,devicePixelRatio||1);const r=c.getBoundingClientRect();c.width=r.width*DPR;c.height=r.height*DPR;return [r.width,r.height]}
function proj(x,y,z){
  const cy=Math.cos(yaw),sy=Math.sin(yaw);
  const X=x*cy-y*sy,Y=x*sy+y*cy;
  const cp=Math.cos(pitch),sp=Math.sin(pitch);
  const Z=z*cp+Y*sp,D=Y*cp-z*sp;
  const dist=9,s=Math.min(W,Hh*1.5)*0.95/(dist+D);
  return [W/2+X*s,Hh*0.66-Z*s,s];
}
function line(pts,col,w=2,dash=null){cx.beginPath();pts.forEach((p,i)=>{const q=proj(...p);i?cx.lineTo(q[0],q[1]):cx.moveTo(q[0],q[1])});cx.strokeStyle=col;cx.lineWidth=w;cx.setLineDash(dash||[]);cx.stroke();cx.setLineDash([])}
const DOME=3.4;
function drawScene(){
  [W,Hh]=fit(cv);cx.setTransform(DPR,0,0,DPR,0,0);
  const s=sunAt(T),P=C.P/100;
  // langit
  const k=Math.max(0,Math.min(1,s.beta/90));
  const g=cx.createLinearGradient(0,0,0,Hh);
  g.addColorStop(0,`hsl(${205},${60+20*k}%,${30+35*k}%)`);g.addColorStop(1,`hsl(${35-10*k},${80}%,${72+12*k}%)`);
  cx.fillStyle=g;cx.fillRect(0,0,W,Hh);
  // tanah (lingkaran horizon)
  const ring=[];for(let a=0;a<=360;a+=6)ring.push([DOME*Math.cos(a*R),DOME*Math.sin(a*R),0]);
  cx.beginPath();ring.forEach((p,i)=>{const q=proj(...p);i?cx.lineTo(q[0],q[1]):cx.moveTo(q[0],q[1])});
  cx.fillStyle="#C9A56A";cx.fill();
  // lapangan basket: garis
  cx.save();cx.clip();
  const g2=cx.createRadialGradient(W/2,Hh*.66,10,W/2,Hh*.66,W*.5);g2.addColorStop(0,"#D9B77C");g2.addColorStop(1,"#A9844B");cx.fillStyle=g2;cx.fillRect(0,0,W,Hh);
  for(let i=-4;i<=4;i++){line([[i*.8,-4,0],[i*.8,4,0]],"#ffffff22",1);line([[-4,i*.8,0],[4,i*.8,0]],"#ffffff22",1)}
  cx.restore();
  line(ring,"#ffffff88",2);
  // mata angin
  [["U",0,1],["S",0,-1],["T",1,0],["B",-1,0]].forEach(([l,x,y])=>{const q=proj(x*(DOME+.35),y*(DOME+.35),0);cx.fillStyle="#fff";cx.font="800 16px Plus Jakarta Sans";cx.textAlign="center";cx.fillText(l,q[0],q[1]+6)});
  // lintasan matahari sehari
  const path=[];for(let m=330;m<=1110;m+=5){const v=sunAt(m).vec;if(v[2]>-0.02)path.push([v[0]*DOME,v[1]*DOME,Math.max(0,v[2])*DOME])}
  line(path,"#ffffffaa",2,[4,6]);
  // titik-titik data di lintasan
  DATA.forEach(d=>{if(d.s===null)return;const v=sunAt(d.m).vec;const q=proj(v[0]*DOME,v[1]*DOME,v[2]*DOME);cx.beginPath();cx.arc(q[0],q[1],3,0,7);cx.fillStyle="#ffffffcc";cx.fill()});
  const [E,N,U]=s.vec;
  // bayangan teori
  if(s.beta>0.5){
    const hl=Math.hypot(E,N)||1e-9,L=P/Math.tan(s.beta*R);
    const tip=[-E/hl*L,-N/hl*L,0];
    cx.beginPath();const a=proj(0,0,0),b=proj(...tip);
    const ox=(-N/hl)*0.05,oy=(E/hl)*0.05;
    const p1=proj(ox,oy,0),p2=proj(tip[0]+ox*.4,tip[1]+oy*.4,0),p3=proj(tip[0]-ox*.4,tip[1]-oy*.4,0),p4=proj(-ox,-oy,0);
    cx.moveTo(...p1.slice(0,2));cx.lineTo(...p2.slice(0,2));cx.lineTo(...p3.slice(0,2));cx.lineTo(...p4.slice(0,2));cx.closePath();cx.fillStyle=(measAt(T)||{}).cloud?"#2b2b2b33":"#2b2b2bcc";cx.fill();
    // bayangan ukur
    const m=measAt(T);
    if(m&&m.s!=null){const Lm=m.s/100;line([[0,0,0.004],[-E/hl*Lm,-N/hl*Lm,0.004]],getCss("--meas"),5);
      const q=proj(-E/hl*Lm,-N/hl*Lm,0);cx.beginPath();cx.arc(q[0],q[1],6,0,7);cx.fillStyle=getCss("--meas");cx.fill()}
    // sinar
    const sp=[E*DOME,N*DOME,U*DOME];
    line([sp,[0,0,P],tip],"#FDE68A",2,[8,6]);
    // busur β di ujung bayangan
    const arcPts=[];for(let i=0;i<=20;i++){const a=s.beta*R*i/20,r=.45;arcPts.push([tip[0]+E/hl*r*Math.cos(a),tip[1]+N/hl*r*Math.cos(a),r*Math.sin(a)])}
    if(L>0.3){line(arcPts,"#F59E0B",3);const q=proj(tip[0]+E/hl*.65,tip[1]+N/hl*.65,.25);cx.fillStyle="#fff";cx.font="800 18px Plus Jakarta Sans";cx.fillText("β",q[0],q[1])}
  }
  // tiang
  const b0=proj(0,0,0),b1=proj(0,0,P);
  cx.beginPath();cx.moveTo(b0[0],b0[1]);cx.lineTo(b1[0],b1[1]);cx.strokeStyle="#7C4A1E";cx.lineWidth=Math.max(4,b0[2]*0.07);cx.lineCap="round";cx.stroke();
  cx.beginPath();cx.arc(b1[0],b1[1],5,0,7);cx.fillStyle="#FB7A3C";cx.fill();
  const lb=proj(0,0,P+.25);cx.fillStyle="#fff";cx.font="600 13px Plus Jakarta Sans";cx.fillText(f(C.P,0)+" cm",lb[0],lb[1]);
  drawMeasurer(s);
  // matahari
  if(U>-0.05){const q=proj(E*DOME,N*DOME,U*DOME),rs=Math.max(18,q[2]*0.32);drawSun(q[0],q[1],rs);
    if((measAt(T)||{}).cloud){const tt=performance.now()/1000;cx.fillStyle="#F1F5F9ee";[[-1.3,.3,.9],[-.3,-.2,1.2],[.9,.2,1],[.2,.6,1]].forEach(([dx,dy,r])=>{cx.beginPath();cx.arc(q[0]+dx*rs+Math.sin(tt)*4,q[1]+dy*rs,r*rs,0,7);cx.fill()})}}
  drawOverlay(s);
  if(cv.id==="scene")$("banner").classList.toggle("on",s.beta>88.5);
}
// ---------- tokoh pengukur + meteran ----------
function seg(pts,col,w){cx.beginPath();pts.forEach((p,i)=>i?cx.lineTo(p[0],p[1]):cx.moveTo(p[0],p[1]));cx.strokeStyle=col;cx.lineWidth=w;cx.lineCap="round";cx.lineJoin="round";cx.stroke()}
function rr(x,y,w,h,r){cx.beginPath();cx.moveTo(x+r,y);cx.arcTo(x+w,y,x+w,y+h,r);cx.arcTo(x+w,y+h,x,y+h,r);cx.arcTo(x,y+h,x,y,r);cx.arcTo(x,y,x+w,y,r);cx.closePath()}
function drawMeasurer(s){
  const m=measAt(T),[E,N]=s.vec,hl=Math.hypot(E,N)||1e-9;
  let ux=-E/hl,uy=-N/hl,len,label,kind;
  if(s.beta<=0.5){len=0;label="Matahari sudah terbenam";kind="none"}
  else if(m&&m.cloud){len=0;label="Mendung ☁ bayangan tak terlihat";kind="cloud"}
  else if(m&&m.s!=null){len=m.s/100;kind="meas";label=m.s<0.5?"0 cm! Tepat di zenit ☀":(m.exact?"Terukur "+f(m.s,1)+" cm ✍":"± "+f(m.s,0)+" cm")}
  else {len=s.shadow/100;kind="theo";label="≈ "+f(s.shadow,0)+" cm (teori)"}
  // sisi tegak lurus yang dekat kamera
  let px=-uy,py=ux;const tip=[ux*len,uy*len];
  if(proj(tip[0]+px*.4,tip[1]+py*.4,0)[1]>proj(tip[0]-px*.4,tip[1]-py*.4,0)[1]){px=-px;py=-py}
  // posisi tokoh: di samping ujung bayangan
  const back=len>0.25?0.1:0.0, side=len>0.25?0.62:0.6;
  const feet=proj(tip[0]+px*side+ux*back,tip[1]+py*side+uy*back,0);
  const hand=proj(tip[0]-px*0.05,tip[1]-py*0.05,0.02);
  const k=feet[2], face=Math.sign(hand[0]-feet[0])||1, t=performance.now()/1000, bob=Math.sin(t*2.4)*k*0.012;
  const fx=feet[0],fy=feet[1];
  const hip=[fx,fy-0.42*k+bob],sh=[fx+face*0.14*k,fy-0.9*k+bob],hd=[fx+face*0.22*k,fy-1.08*k+bob];
  // bayangan tokoh
  cx.beginPath();cx.ellipse(fx,fy+2,0.32*k,0.07*k,0,0,7);cx.fillStyle="#0003";cx.fill();
  seg([hip,[fx-face*0.06*k,fy-0.28*k],[fx-face*0.2*k,fy]],"#1E293B",0.11*k);
  seg([hip,[fx+face*0.3*k,fy-0.36*k],[fx+face*0.25*k,fy]],"#14213D",0.12*k);
  [[fx-face*0.2*k,fy],[fx+face*0.25*k,fy]].forEach(p=>{cx.beginPath();cx.ellipse(p[0]+face*0.04*k,p[1],0.08*k,0.04*k,0,0,7);cx.fillStyle="#111";cx.fill()});
  seg([hip,sh],"#0E9F8E",0.27*k);
  // tangan belakang memegang buku catatan
  const nb=[fx+face*0.3*k,fy-0.7*k+bob];
  seg([sh,[fx+face*0.06*k,fy-0.6*k+bob],nb],"#0B8578",0.08*k);
  cx.save();cx.translate(nb[0],nb[1]);cx.rotate(-face*0.3);cx.fillStyle="#fff";cx.fillRect(-0.09*k,-0.12*k,0.18*k,0.22*k);
  cx.strokeStyle="#94A3B8";cx.lineWidth=1;for(let i=0;i<4;i++){cx.beginPath();cx.moveTo(-0.06*k,-0.07*k+i*0.045*k);cx.lineTo(0.06*k,-0.07*k+i*0.045*k);cx.stroke()}cx.restore();
  // tangan depan menahan ujung meteran
  if(kind==="cloud"||kind==="none") seg([sh,[sh[0]+face*0.12*k,sh[1]-0.25*k],[sh[0]+face*0.05*k,sh[1]-0.45*k]],"#0B8578",0.085*k);
  else seg([sh,[(sh[0]+hand[0])/2+face*0.08*k,(sh[1]+hand[1])/2-0.08*k],[hand[0],hand[1]]],"#0B8578",0.085*k);
  const hp=kind==="cloud"||kind==="none"?[sh[0]+face*0.05*k,sh[1]-0.45*k]:[hand[0],hand[1]];
  cx.beginPath();cx.arc(hp[0],hp[1],0.05*k,0,7);cx.fillStyle="#F2C29B";cx.fill();
  // kepala
  cx.beginPath();cx.arc(hd[0],hd[1],0.15*k,0,7);cx.fillStyle="#F2C29B";cx.fill();
  cx.beginPath();cx.arc(hd[0],hd[1]-0.02*k,0.155*k,Math.PI*1.05,Math.PI*1.95);cx.fillStyle="#2B1B12";cx.fill();
  cx.fillStyle="#14213D";cx.beginPath();cx.arc(hd[0]+face*0.07*k,hd[1]+0.02*k,0.022*k,0,7);cx.fill();
  cx.beginPath();cx.arc(hd[0]+face*0.08*k,hd[1]+0.06*k,0.045*k,0.15*Math.PI,0.85*Math.PI);cx.strokeStyle="#14213D";cx.lineWidth=Math.max(1.5,0.015*k);cx.stroke();
  // meteran
  if(len>0.02&&kind!=="cloud"){
    const o=-0.07,a=[px*o,py*o],b=[tip[0]+px*o,tip[1]+py*o];
    const A=proj(a[0],a[1],0.01),B=proj(b[0],b[1],0.01);
    seg([A,B],"#FACC15",Math.max(3,A[2]*0.04));
    for(let d=0.1;d<len;d+=0.1){const q=[px*o+ux*d,py*o+uy*d],q1=proj(q[0],q[1],0.01),q2=proj(q[0]-px*.05,q[1]-py*.05,0.01);seg([q1,q2],"#78350F",1.5);
      if(Math.abs(d*10-Math.round(d*10))<1e-6&&Math.round(d*10)%5===0){const t=proj(q[0]-px*.18,q[1]-py*.18,0);cx.fillStyle="#fff";cx.font="700 11px JetBrains Mono";cx.textAlign="center";cx.fillText(Math.round(d*100),t[0],t[1]+4)}}
    cx.beginPath();cx.arc(A[0],A[1],Math.max(5,A[2]*0.06),0,7);cx.fillStyle="#EAB308";cx.fill();cx.strokeStyle="#78350F";cx.lineWidth=2;cx.stroke();
  }
  // balon teks
  cx.font="800 14px Plus Jakarta Sans";const w=cx.measureText(label).width+22,bx=hd[0]-w/2,by=hd[1]-0.3*k-34;
  rr(bx,by,w,30,15);cx.fillStyle=kind==="meas"?"#0E9F8E":"#ffffff";cx.fill();
  cx.beginPath();cx.moveTo(hd[0]-6,by+29);cx.lineTo(hd[0],by+39);cx.lineTo(hd[0]+6,by+29);cx.fill();
  cx.fillStyle=kind==="meas"?"#fff":"#14213D";cx.textAlign="center";cx.fillText(label,hd[0],by+20);
}
const HINT={meas:"Segitiga hijau: tiang (P), bayangan terukur (s), dan sinar matahari. Sudut di ujung bayangan adalah β.",
n:"Inset kanan atas: posisi Bumi di orbitnya pada hari ke-n.",gamma:"Inset kanan atas: sudut Γ adalah posisi Bumi di orbit, dihitung dari 1 Januari.",
et:"Titik putih adalah tengah hari matahari. Jam matahari tidak sama dengan jam arloji.",dec:"Garis biru adalah khatulistiwa langit. Jarak matahari ke garis itu adalah deklinasi δ.",
dl:"Lokasi di timur meridian zona waktu, jadi matahari lebih dulu sampai di atas kepala.",ast:"Jam arloji diubah menjadi jam menurut posisi matahari sebenarnya.",
h:"Busur oranye: seberapa jauh matahari sudah bergeser dari garis meridian utara–selatan.",beta:"Sudut antara tanah dan sinar matahari.",
zen:"Sudut antara garis tegak lurus ke atas (zenit) dan sinar matahari.",phi:"Arah matahari di tanah, diukur dari arah selatan.",
shadow:"Bayangan gelap adalah hasil hitungan teori.",cmp:"Bandingkan pita meteran (ukur) dengan bayangan gelap (teori)."};
function lbl(x,y,t,bg="#14213D",fg="#fff"){cx.font="800 14px Plus Jakarta Sans";const w=cx.measureText(t).width+18;rr(x-w/2,y-14,w,28,14);cx.fillStyle=bg;cx.fill();cx.fillStyle=fg;cx.textAlign="center";cx.fillText(t,x,y+5)}
function drawOverlay(s){
  if(!HL)return;
  const P=C.P/100,[E,N,U]=s.vec,hl=Math.hypot(E,N)||1e-9,L=C.lat*R,sp=[E*DOME,N*DOME,U*DOME];
  const pulse=0.6+0.4*Math.sin(performance.now()/300);
  if(HL==="n"||HL==="gamma"){
    const bx=W-190,by=16,bw=174,bh=124,ox=bx+bw/2,oy=by+70;
    rr(bx,by,bw,bh,16);cx.fillStyle="#0D1424e6";cx.fill();
    cx.beginPath();cx.ellipse(ox,oy,62,30,0,0,7);cx.strokeStyle="#ffffff66";cx.setLineDash([4,4]);cx.lineWidth=1.5;cx.stroke();cx.setLineDash([]);
    cx.beginPath();cx.arc(ox,oy,11,0,7);cx.fillStyle="#FBBF24";cx.fill();
    const a=s.G*R;if(HL==="gamma"){cx.beginPath();cx.moveTo(ox,oy);cx.lineTo(ox+62,oy);cx.moveTo(ox,oy);cx.lineTo(ox+62*Math.cos(a),oy-30*Math.sin(a));cx.strokeStyle="#FB7A3C";cx.lineWidth=2;cx.stroke();
      cx.beginPath();for(let i=0;i<=30;i++){const b=a*i/30;cx.lineTo(ox+24*Math.cos(b),oy-12*Math.sin(b))}cx.stroke()}
    cx.beginPath();cx.arc(ox+62*Math.cos(a),oy-30*Math.sin(a),8,0,7);cx.fillStyle="#3B82F6";cx.fill();
    cx.fillStyle="#fff";cx.font="800 13px Plus Jakarta Sans";cx.textAlign="center";
    cx.fillText(HL==="n"?`Hari ke-n = ${s.n}`:`Γ = ${f(s.G,1)}°`,ox,by+22);
    cx.font="600 11px Plus Jakarta Sans";cx.fillStyle="#ffffffaa";cx.fillText("1 Jan →",ox+86,oy+4);
  }
  if(HL==="et"||HL==="dl"||HL==="ast"){
    const nm=noonLST(),v=sunAt(nm).vec,q=proj(v[0]*DOME,v[1]*DOME,v[2]*DOME);
    cx.beginPath();cx.arc(q[0],q[1],8+3*pulse,0,7);cx.fillStyle="#fff";cx.fill();
    lbl(q[0],q[1]-26,"tengah hari matahari "+fmtT(nm),"#ffffff","#14213D");
    const dL=(C.lon-C.lsm)*4;
    const t=HL==="et"?`ET = ${s.ET>=0?"+":""}${f(s.ET,2)} menit`:HL==="dl"?`koreksi bujur ${dL>=0?"+":"−"}${f(Math.abs(dL),1)} menit`:`jam arloji ${fmtT(T)} → jam matahari ${fmtT(s.AST*60)}`;
    lbl(W/2,Hh-80,t,"#F59E0B","#14213D");
  }
  if(HL==="dec"){
    const eq=[];for(let h=-95;h<=95;h+=3){const r=h*R,v=[-Math.sin(r),-Math.sin(L)*Math.cos(r),Math.cos(L)*Math.cos(r)];if(v[2]>-0.01)eq.push(v.map(x=>x*DOME))}
    line(eq,"#38BDF8",3,[10,6]);
    const hr=s.H*R,e=[-Math.sin(hr)*DOME,-Math.sin(L)*Math.cos(hr)*DOME,Math.cos(L)*Math.cos(hr)*DOME];
    if(U>0&&e[2]>0){line([e,sp],"#38BDF8",6);const a=proj(...e),b=proj(...sp);lbl((a[0]+b[0])/2+50,(a[1]+b[1])/2,`δ = ${f(s.dec,2)}°`,"#0369A1")}
    const lq=proj(...eq[Math.floor(eq.length*0.2)]);lbl(lq[0],lq[1]+24,"khatulistiwa langit","#0369A1");
  }
  if(HL==="h"){
    const mer=[];for(let a=0;a<=180;a+=4)mer.push([0,-Math.cos(a*R)*DOME,Math.sin(a*R)*DOME]);
    line(mer,"#ffffffcc",2.5,[6,6]);
    const nm=noonLST(),arc=[];const st=T>nm?2:-2;for(let m=nm;st>0?m<=T:m>=T;m+=st){const v=sunAt(m).vec;arc.push([v[0]*DOME,v[1]*DOME,v[2]*DOME])}arc.push(sp);
    if(arc.length>1)line(arc,"#FB7A3C",7);
    const z=proj(0,0,DOME);lbl(z[0],z[1]-22,"meridian (H = 0)","#ffffff","#14213D");
    const q=proj(...sp);lbl(q[0],q[1]+52,`H = ${f(s.H,2)}°`,"#FB7A3C");
  }
  if(["beta","shadow","meas","cmp"].includes(HL)&&s.beta>0.5){
    const m=measAt(T),useM=(HL==="meas"||HL==="cmp")&&m&&m.s!=null,len=useM?m.s/100:P/Math.tan(s.beta*R);
    const tip=[-E/hl*len,-N/hl*len,0],col=useM?"#10B981":"#F59E0B";
    line([[0,0,0],[0,0,P]],col,7);line([[0,0,0],tip],col,7);line([[0,0,P],tip],col,4);
    const a=proj(...tip),b=proj(0,0,P),c=proj(0,0,0);
    const t=HL==="beta"?`β = ${f(s.beta,2)}°`:HL==="shadow"?`s teori = ${f(len*100,1)} cm`:HL==="meas"?`tan β = ${f(C.P,0)} / ${f(m.s,1)}`:`ukur ${f(m.s,1)} cm vs teori ${f(s.shadow,1)} cm`;
    lbl((a[0]+b[0])/2,(a[1]+b[1])/2-24,t,col==="#10B981"?"#047857":"#B45309");
    if(HL!=="beta"){lbl((a[0]+c[0])/2,(a[1]+c[1])/2+30,`s = ${f(len*100,1)} cm`,"#14213D")}
  }
  if(HL==="zen"){
    const top=[0,0,P];line([top,[0,0,DOME*1.02]],"#ffffff",3,[6,6]);
    const th=90-s.beta,pts=[];for(let i=0;i<=24;i++){const a=th*R*i/24,r=0.75;pts.push([E/hl*r*Math.sin(a),N/hl*r*Math.sin(a),P+r*Math.cos(a)])}
    line(pts,"#A78BFA",6);line([top,sp],"#FDE68A",3);
    const z=proj(0,0,DOME*1.02);lbl(z[0],z[1]-20,"zenit (tepat di atas kepala)","#ffffff","#14213D");
    const q=proj(E/hl*.9,N/hl*.9,P+1.1);lbl(q[0]+40,q[1],`θ = ${f(th,2)}°`,"#6D28D9");
  }
  if(HL==="phi"){
    const r=1.7;line([[0,0,0.01],[0,-r,0.01]],"#ffffff",5);line([[0,0,0.01],[E/hl*r,N/hl*r,0.01]],"#FB7A3C",5);
    const ph=s.phi*R,pts=[];for(let i=0;i<=40;i++){const a=ph*i/40;pts.push([-Math.sin(a)*1.1,-Math.cos(a)*1.1,0.01])}
    line(pts,"#38BDF8",6);
    const sq=proj(0,-r-.25,0);lbl(sq[0],sq[1],"Selatan (φ = 0)","#ffffff","#14213D");
    const mq=proj(-Math.sin(ph/2)*1.5,-Math.cos(ph/2)*1.5,0);lbl(mq[0],mq[1],`φ = ${f(s.phi,1)}°`,"#0369A1");
  }
}
function drawSun(x,y,r){
  const t=performance.now()/1000;
  const g=cx.createRadialGradient(x,y,r*.5,x,y,r*3);g.addColorStop(0,"#FDE68A99");g.addColorStop(1,"#FDE68A00");cx.fillStyle=g;cx.beginPath();cx.arc(x,y,r*3,0,7);cx.fill();
  for(let k=0;k<12;k++){const a=k*Math.PI/6+t*.3;cx.beginPath();cx.moveTo(x+r*1.1*Math.cos(a-.15),y+r*1.1*Math.sin(a-.15));cx.lineTo(x+r*1.5*Math.cos(a),y+r*1.5*Math.sin(a));cx.lineTo(x+r*1.1*Math.cos(a+.15),y+r*1.1*Math.sin(a+.15));cx.fillStyle=k%2?"#FB7A3C":"#FBBF24";cx.fill()}
  const b=cx.createRadialGradient(x-r*.3,y-r*.3,r*.1,x,y,r);b.addColorStop(0,"#FEF3C7");b.addColorStop(1,"#F59E0B");cx.fillStyle=b;cx.beginPath();cx.arc(x,y,r,0,7);cx.fill();
  const bl=(t%3.2)<.12?.15:1;cx.fillStyle="#14213D";
  [-1,1].forEach(sd=>{cx.save();cx.translate(x+sd*r*.3,y-r*.1);cx.scale(1,bl);cx.beginPath();cx.arc(0,0,r*.09,0,7);cx.fill();cx.restore()});
  cx.fillStyle="#FB718599";[-1,1].forEach(sd=>{cx.beginPath();cx.arc(x+sd*r*.52,y+r*.18,r*.13,0,7);cx.fill()});
  cx.beginPath();cx.arc(x,y+r*.02,r*.33,.22*Math.PI,.78*Math.PI);cx.strokeStyle="#14213D";cx.lineWidth=r*.07;cx.stroke();
}
const getCss=v=>getComputedStyle(document.documentElement).getPropertyValue(v).trim();

// ---------- grafik ----------
const ch=$("chart"),cc=ch.getContext("2d");
function drawChart(){
  const [w,h]=fit(ch);cc.setTransform(DPR,0,0,DPR,0,0);cc.clearRect(0,0,w,h);
  const ink=getCss("--ink"),mute=getCss("--mute"),ln=getCss("--line"),meas=getCss("--meas"),sun=getCss("--sun");
  const x0=46,x1=w-12,y0=12,y1=h-28,tm0=+slider.min,tm1=+slider.max;
  const val=m=>{const s=sunAt(m);return mode==="beta"?s.beta:mode==="zen"?90-s.beta:s.shadow};
  const mv=d=>mode==="beta"?betaM(d.s):mode==="zen"?90-betaM(d.s):d.s;
  let lo,hi;if(mode==="shadow"){lo=0;hi=Math.max(...DATA.filter(d=>d.s!=null).map(d=>d.s),val(tm0),val(tm1))*1.08}else{const vs=[];for(let m=tm0;m<=tm1;m+=5)vs.push(val(m));DATA.forEach(d=>d.s!=null&&vs.push(mv(d)));lo=Math.floor(Math.min(...vs)/10)*10;hi=Math.min(mode==="beta"?92:90,Math.ceil(Math.max(...vs)/10)*10+2)}
  const X=m=>x0+(m-tm0)/(tm1-tm0)*(x1-x0),Y=v=>y1-(v-lo)/(hi-lo)*(y1-y0);
  cc.font="12px JetBrains Mono";cc.fillStyle=mute;cc.strokeStyle=ln;cc.lineWidth=1;cc.textAlign="right";
  const step=mode==="shadow"?50:10;
  for(let v=Math.ceil(lo/step)*step;v<=hi;v+=step){cc.beginPath();cc.moveTo(x0,Y(v));cc.lineTo(x1,Y(v));cc.stroke();cc.fillText(v+(mode==="shadow"?"":"°"),x0-6,Y(v)+4)}
  cc.textAlign="center";for(let m=Math.ceil(tm0/30)*30;m<=tm1;m+=30){cc.fillText(fmtT(m),X(m),h-8)}
  // pita mendung
  cc.fillStyle=mute+"22";cc.fillRect(X(745),y0,X(785)-X(745),y1-y0);cc.fillStyle=mute;cc.fillText("mendung",X(765),y0+14);
  // teori
  cc.beginPath();for(let m=tm0;m<=tm1;m++){const v=Math.min(val(m),hi);m===tm0?cc.moveTo(X(m),Y(v)):cc.lineTo(X(m),Y(v))}cc.strokeStyle=sun;cc.lineWidth=3;cc.stroke();
  // ukur
  DATA.forEach(d=>{if(d.s==null)return;cc.beginPath();cc.arc(X(d.m),Y(mv(d)),5,0,7);cc.fillStyle=meas;cc.fill()});
  EXTRA.forEach(d=>{const v=mv(d);if(!isFinite(v)||v>hi||v<lo)return;cc.beginPath();cc.arc(X(d.m),Y(v),7,0,7);cc.fillStyle="#8B5CF6";cc.fill();cc.strokeStyle="#fff";cc.lineWidth=2;cc.stroke()});
  if(EXTRA.length){cc.textAlign="left";cc.font="600 12px Plus Jakarta Sans";cc.fillStyle="#8B5CF6";cc.fillText("● tambahan",x0+130,y0+14)}
  // kursor
  cc.strokeStyle=ink;cc.lineWidth=1.5;cc.setLineDash([4,4]);cc.beginPath();cc.moveTo(X(T),y0);cc.lineTo(X(T),y1);cc.stroke();cc.setLineDash([]);
  const v=val(T);if(isFinite(v)&&v<=hi){cc.beginPath();cc.arc(X(T),Y(v),7,0,7);cc.fillStyle=sun;cc.fill();cc.strokeStyle="#fff";cc.lineWidth=2;cc.stroke()}
  cc.textAlign="left";cc.font="600 12px Plus Jakarta Sans";cc.fillStyle=sun;cc.fillText("— teori",x0+8,y0+14);cc.fillStyle=meas;cc.fillText("● ukur",x0+70,y0+14);
}

// ---------- panel angka ----------
function updatePanel(){
  const s=sunAt(T),m=measAt(T);
  $("clk").textContent=fmtT(T);$("clk2").textContent="WIB · AST "+fmtT(s.AST*60);
  $("sBt").textContent=f(s.beta,2)+"°";
  if(m&&m.s!=null){$("sBm").textContent=f(betaM(m.s),2)+"°";$("sBmn").textContent=m.exact?"titik data "+m.t:"interpolasi antardata";$("sSm").textContent=f(m.s,1)+" cm"}
  else{$("sBm").textContent="–";$("sBmn").textContent=m&&m.cloud?"mendung, tidak ada data":"di luar jam pengukuran";$("sSm").textContent="–"}
  $("sPhi").textContent=f(s.phi,1)+"°";
  $("sPhin").textContent=Math.abs(s.phi)>90?"matahari di sisi utara":(s.phi>=0?"condong ke barat":"condong ke timur");
  $("sZen").textContent=f(90-s.beta,2)+"°";
  $("sSt").textContent=isFinite(s.shadow)?f(s.shadow,1)+" cm":"–";
  $("sH").textContent=f(s.H,2)+"°";$("sHn").textContent=Math.abs(s.H)<0.3?"tengah hari":(s.H<0?"pagi (negatif)":"siang/sore (positif)");
  $("sD").textContent=f(s.dec,2)+"°";$("sN").textContent=s.n;
  document.querySelectorAll("#tb tr").forEach(r=>r.classList.toggle("cur",+r.dataset.m===T));
}
function buildTable(){
  let html="",errs=[];
  DATA.forEach((d,i)=>{const s=sunAt(d.m);
    if(d.s==null){html+=`<tr class="cloud" data-m="${d.m}"><td>${i+1}</td><td class="mono">${d.t}</td><td>mendung</td><td>–</td><td>–</td><td class="mono">${f(s.beta,2)}°</td><td class="mono">${f(s.phi,1)}°</td><td class="mono">${f(s.shadow,1)}</td><td>–</td></tr>`;return}
    const bm=betaM(d.s),e=bm-s.beta;errs.push(Math.abs(e));
    html+=`<tr data-m="${d.m}"><td>${i+1}</td><td class="mono">${d.t}</td><td class="mono">${f(d.s,1)}</td><td class="mono ok">${f(bm,2)}°</td><td class="mono">${f(90-bm,2)}°</td><td class="mono">${f(s.beta,2)}°</td><td class="mono">${f(s.phi,1)}°</td><td class="mono">${f(s.shadow,1)}</td><td class="mono">${e>=0?"+":""}${f(e,2)}°</td></tr>`});
  EXTRA.forEach((d,i)=>{const s=sunAt(d.m),bm=betaM(d.s),e=bm-s.beta;
    html+=`<tr class="xtra" data-m="${d.m}"><td>+${i+1} <button class="del" data-i="${i}" title="Hapus">✕</button></td><td class="mono">${d.t}</td><td class="mono">${f(d.s,1)}</td><td class="mono">${f(bm,2)}°</td><td class="mono">${f(90-bm,2)}°</td><td class="mono">${f(s.beta,2)}°</td><td class="mono">${f(s.phi,1)}°</td><td class="mono">${f(s.shadow,1)}</td><td class="mono">${e>=0?"+":""}${f(e,2)}°</td></tr>`});
  $("tb").innerHTML=html;
  document.querySelectorAll("#tb tr").forEach(r=>r.onclick=()=>setT(+r.dataset.m));
  document.querySelectorAll(".del").forEach(b=>b.onclick=e=>{e.stopPropagation();EXTRA.splice(+b.dataset.i,1);saveExtra();buildTable();render()});
  const mae=errs.reduce((a,b)=>a+b,0)/errs.length,s0=sunAt(720),nn=noonLST();
  const bmax=90-Math.abs(C.lat-s0.dec);
  const minRow=DATA.filter(d=>d.s!=null).reduce((a,b)=>b.s<a.s?b:a);
  $("sumList").innerHTML=`<li>Tengah hari matahari (teori): <strong>${fmtT(nn)} WIB</strong>, bukan 12:00.</li>
  <li>Bayangan terpendek (ukur): <strong>${minRow.t} WIB</strong> (${f(minRow.s,1)} cm).</li>
  <li>β maksimum teori = 90° − |L − δ| = <strong>${f(bmax,2)}°</strong>, jadi matahari hampir tepat di zenit.</li>
  <li>Deklinasi hari itu δ = ${f(s0.dec,2)}°, hampir sama dengan lintang Polban (${f(C.lat,2)}°).</li>
  <li>Rata-rata selisih β ukur vs teori: <strong>${f(mae,2)}°</strong> dari ${errs.length} titik data.</li>`;
}

// ---------- kontrol ----------
function ensureRange(m){if(m<+slider.min)slider.min=Math.max(300,Math.floor(m/30)*30);if(m>+slider.max)slider.max=Math.min(1140,Math.ceil(m/30)*30)}
function setT(m){T=Math.max(+slider.min,Math.min(+slider.max,Math.round(m)));slider.value=T;render()}
function render(){drawScene();drawChart();updatePanel()}
slider.oninput=()=>{T=+slider.value;render()};
let last=0,acc=0;
function loop(ts){
  if(playing){const dt=last?(ts-last)/1000:0;acc+=dt*+$("speed").value;if(acc>=1){const k=Math.floor(acc);acc-=k;T+=k;if(T>=+slider.max){T=+slider.max;playing=false;$("play").textContent="▶"}slider.value=T;drawChart();updatePanel()}}
  last=ts;drawScene();requestAnimationFrame(loop);
}
$("play").onclick=()=>{if(T>=+slider.max)T=+slider.min;playing=!playing;$("play").textContent=playing?"❚❚":"▶"};
const dataMins=DATA.map(d=>d.m);
$("next").onclick=()=>{const n=dataMins.find(m=>m>T);if(n!=null)setT(n)};
$("prev").onclick=()=>{const p=[...dataMins].reverse().find(m=>m<T);if(p!=null)setT(p)};
document.addEventListener("keydown",e=>{if(e.target.tagName==="INPUT")return;
  if(e.key==="ArrowRight")setT(T+1);else if(e.key==="ArrowLeft")setT(T-1);
  else if(e.key===" "){e.preventDefault();$("play").click()}else if(e.key.toLowerCase()==="n")$("next").click();else if(e.key.toLowerCase()==="p")$("prev").click()});
document.querySelectorAll(".tab").forEach(b=>b.onclick=()=>{document.querySelectorAll(".tab").forEach(x=>x.classList.remove("on"));b.classList.add("on");mode=b.dataset.m;drawChart()});
// putar kamera
let drag=null;
cv.onpointerdown=e=>{drag=[e.clientX,e.clientY,yaw,pitch];e.currentTarget.setPointerCapture(e.pointerId);e.currentTarget.style.cursor="grabbing"};
cv.onpointermove=e=>{if(!drag)return;yaw=drag[2]+(e.clientX-drag[0])*0.008;pitch=Math.max(0.08,Math.min(1.3,drag[3]+(e.clientY-drag[1])*0.005))};
cv.onpointerup=e=>{drag=null;e.currentTarget.style.cursor="grab"};

$("fsBtn").onclick=()=>{const el=document.documentElement;try{(document.fullscreenElement?document.exitFullscreen():el.requestFullscreen()).catch(()=>{})}catch(e){}};
// kuis
const answer=noonLST();
function openQuiz(){
  const ans=noonLST(),opts=[690,Math.round(ans),720,750].map(fmtT);
  $("opts").innerHTML=opts.map(o=>`<button class="opt mono" data-o="${o}">${o}</button>`).join("");$("qres").textContent="";
  document.querySelectorAll(".opt").forEach(b=>b.onclick=()=>{const right=b.dataset.o===fmtT(Math.round(ans));
    document.querySelectorAll(".opt").forEach(x=>x.classList.toggle("right",x.dataset.o===fmtT(Math.round(ans))));if(!right)b.classList.add("wrong");
    $("qres").innerHTML=right?"✅ Tepat! Tengah hari matahari jatuh sebelum jam 12 karena equation of time dan posisi Bandung di timur meridian 105°.":"Belum tepat. Jawabannya "+fmtT(Math.round(ans))+" WIB, sesuai data ukur (bayangan 0 cm di 11:40)."});
  $("quiz").classList.add("on");
}
$("quizBtn").onclick=openQuiz;$("qClose").onclick=()=>$("quiz").classList.remove("on");
$("qShow").onclick=()=>{$("quiz").classList.remove("on");setT(+slider.min);playing=true;$("play").textContent="❚❚"};
document.querySelectorAll(".modal").forEach(m=>m.onclick=e=>{if(e.target===m)m.classList.remove("on")});
// ---------- kalkulator langkah demi langkah ----------
const fr=(x,d=4)=>f(x,d);
function readCalc(){const m=measAt(T);return {date:C.date,min:T,lat:C.lat,lon:C.lon,lsm:C.lsm,P:C.P,s:m&&m.s!=null?m.s:null,exact:!!(m&&m.exact)}}
function tri(P,s,col){
  if(!(s>=0))return "";
  const W2=300,H2=150,k=s<1?110/P:Math.min(230/s,110/P),x0=270,g=130,top=g-P*k,tip=x0-s*k,b=Math.atan2(P,Math.max(s,1e-6));
  const arc=s<1?"":`<path d="M${tip+34},${g} A34,34 0 0 0 ${tip+34*Math.cos(b)},${g-34*Math.sin(b)}" fill="none" stroke="${col}" stroke-width="3"/><text x="${tip+44}" y="${g-10}" fill="${col}" font-weight="800" font-size="15">β</text>`;
  return `<svg viewBox="0 0 ${W2} ${H2}" role="img" aria-label="Segitiga tiang dan bayangan"><line x1="10" y1="${g}" x2="292" y2="${g}" stroke="currentColor" opacity=".3" stroke-width="2"/>
  <line x1="${tip}" y1="${g}" x2="${x0}" y2="${g}" stroke="${col}" stroke-width="6" stroke-linecap="round"/>
  <line x1="${x0}" y1="${g}" x2="${x0}" y2="${top}" stroke="#7C4A1E" stroke-width="6" stroke-linecap="round"/>
  <line x1="${x0}" y1="${top}" x2="${tip}" y2="${g}" stroke="#F59E0B" stroke-width="2" stroke-dasharray="6 5"/>${arc}
  <text x="${x0-8}" y="${(g+top)/2}" text-anchor="end" font-size="12" fill="currentColor">P = ${f(P,0)} cm</text>
  <text x="${(tip+x0)/2}" y="${g+18}" text-anchor="middle" font-size="12" fill="currentColor">s = ${f(s,1)} cm</text></svg>`;
}
function buildSteps(){
  const K=readCalc(),s=sunAt(K.min,K),L=K.lat,d=s.dec,H=s.H,r=x=>x*R;
  const dL=K.lon-K.lsm,arg=360*(s.n+284)/365;
  const cphi=(Math.cos(r(H))*Math.cos(r(d))*Math.sin(r(L))-Math.sin(r(d))*Math.cos(r(L)))/Math.cos(r(s.beta));
  const tgl=new Date(K.date+"T00:00:00Z").toLocaleDateString("id-ID",{day:"numeric",month:"long",year:"numeric",timeZone:"UTC"});
  const dir=Math.abs(s.phi)>90?"(matahari di sisi utara)":s.phi>=0?"(ke arah barat)":"(ke arah timur)";
  const bmax=90-Math.abs(L-d);
  const S=[];
  if(K.s!=null){const bm=K.s<0.01?90:Math.atan(K.P/K.s)/R;
    S.push({c:"meas",k:"meas",h:K.exact?"Data lapangan → β ukur":"Data lapangan (interpolasi) → β ukur",why:"Tiang tegak dan bayangannya membentuk segitiga siku-siku. Perbandingan tinggi tiang dan panjang bayangan = tangen sudut matahari.",
      fm:"tan β = P / s  →  β = arctan(P / s)",sb:`= arctan(${f(K.P,1)} / ${f(K.s,1)}) = arctan(${K.s<0.01?"∞":f(K.P/K.s,4)})`,rs:`β ukur = ${f(bm,2)}°`,ex:tri(K.P,K.s,"#0E9F8E")});}
  S.push({k:"n",h:"Hari ke-n dalam setahun",why:"Posisi Bumi di orbit ditentukan oleh urutan hari, dihitung dari 1 Januari.",fm:"n = urutan hari sejak 1 Januari",sb:`${tgl}`,rs:`n = ${s.n}`});
  S.push({k:"gamma",h:"Sudut hari Γ",why:"Mengubah urutan hari menjadi sudut perjalanan Bumi mengelilingi matahari.",fm:"Γ = (n − 1) / 365 × 360°",sb:`= (${s.n} − 1) / 365 × 360°`,rs:`Γ = ${f(s.G,2)}°`});
  const G=r(s.G);
  S.push({k:"et",h:"Equation of Time (ET)",why:"Orbit Bumi lonjong dan sumbunya miring, jadi jam matahari bisa lebih cepat atau lebih lambat dari jam arloji.",
    fm:"ET = 2,2918[0,0075 + 0,1868 cos Γ − 3,2077 sin Γ − 1,4615 cos 2Γ − 4,089 sin 2Γ]",
    sb:`= 2,2918[0,0075 + 0,1868(${fr(Math.cos(G),3)}) − 3,2077(${fr(Math.sin(G),3)}) − 1,4615(${fr(Math.cos(2*G),3)}) − 4,089(${fr(Math.sin(2*G),3)})]`,rs:`ET = ${f(s.ET,2)} menit`});
  S.push({k:"dec",h:"Deklinasi δ",why:"Sudut sinar matahari terhadap khatulistiwa pada hari itu, antara −23,45° dan +23,45°.",fm:"δ = 23,45° · sin(360° × (n + 284) / 365)",sb:`= 23,45° · sin(360° × ${s.n+284} / 365) = 23,45° · sin(${f(arg%360,2)}°)`,rs:`δ = ${f(d,2)}°`});
  S.push({k:"dl",h:"Koreksi garis bujur",why:dL>=0?"Lokasi berada di timur meridian zona waktu, jadi tandanya + (4 menit per derajat).":"Lokasi berada di barat meridian zona waktu, jadi tandanya − (4 menit per derajat).",
    fm:"ΔL = LON − LSM ;  koreksi = ΔL / 15 jam",sb:`= ${f(K.lon,4)}° − ${K.lsm}° = ${f(dL,4)}°  →  ${f(dL/15,4)} jam`,rs:`${dL>=0?"+":"−"} ${f(Math.abs(dL*4),2)} menit`});
  S.push({k:"ast",h:"Waktu matahari (AST)",why:"Mengubah jam arloji (LST) menjadi jam menurut posisi matahari sebenarnya.",fm:"AST = LST + ET/60 ± ΔL/15",
    sb:`= ${fr(s.LST)} + ${fr(s.ET/60)} ${dL>=0?"+":"−"} ${fr(Math.abs(dL/15))} = ${fr(s.AST)} jam`,rs:`AST = ${fmtT(s.AST*60)}`});
  S.push({k:"h",h:"Sudut jam H",why:H<0?"Negatif: tengah hari matahari belum tiba, matahari masih di sisi timur.":"Positif: tengah hari matahari sudah lewat, matahari bergeser ke barat. Bumi berputar 15° per jam.",
    fm:"H = 15° × (AST − 12)",sb:`= 15° × (${fr(s.AST)} − 12)`,rs:`H = ${f(H,2)}°`});
  S.push({k:"beta",h:"Sudut altitude β (teori)",why:"Ketinggian matahari di atas horizon. 0° = di horizon, 90° = tepat di atas kepala.",fm:"sin β = cos L·cos δ·cos H + sin L·sin δ",
    sb:`= cos(${f(L,2)}°)·cos(${f(d,2)}°)·cos(${f(H,2)}°) + sin(${f(L,2)}°)·sin(${f(d,2)}°) = ${fr(s.sb,5)}`,rs:`β = ${f(s.beta,2)}°`});
  S.push({k:"zen",h:"Sudut zenit θ & β maksimum",why:"Zenit adalah sudut dari titik tepat di atas kepala. β maksimum adalah tinggi matahari saat tengah hari.",fm:"θ = 90° − β ;  β maks = 90° − |L − δ|",
    sb:`θ = 90° − ${f(s.beta,2)}° ;  β maks = 90° − |${f(L,2)}° − (${f(d,2)}°)|`,rs:`θ = ${f(90-s.beta,2)}° · β maks = ${f(bmax,2)}°`});
  S.push({k:"phi",h:"Sudut azimut φ",why:"Arah matahari diukur dari selatan: + ke barat (siang/sore), − ke timur (pagi).",fm:"cos φ = (cos H·cos δ·sin L − sin δ·cos L) / cos β",
    sb:`= (${fr(Math.cos(r(H)),3)}·${fr(Math.cos(r(d)),3)}·${fr(Math.sin(r(L)),3)} − ${fr(Math.sin(r(d)),3)}·${fr(Math.cos(r(L)),3)}) / ${fr(Math.cos(r(s.beta)),4)} = ${fr(Math.max(-1,Math.min(1,cphi)),4)}`,rs:`φ = ${f(s.phi,1)}° ${dir}`});
  S.push({k:"shadow",h:"Panjang bayangan (teori)",why:"Kebalikan dari langkah pengukuran: dari β teori kita bisa meramal panjang bayangan.",fm:"s = P / tan β",
    sb:s.beta>0.5?`= ${f(K.P,1)} / tan(${f(s.beta,2)}°) = ${f(K.P,1)} / ${fr(Math.tan(r(s.beta)),3)}`:"Matahari di bawah horizon, tidak ada bayangan",rs:s.beta>0.5?`s = ${f(s.shadow,1)} cm`:"–",ex:s.beta>0.5?tri(K.P,s.shadow,"#F59E0B"):""});
  if(K.s!=null){const bm=K.s<0.01?90:Math.atan(K.P/K.s)/R,e=bm-s.beta;
    S.push({c:"meas",k:"cmp",h:"Bandingkan ukur vs teori",why:Math.abs(e)<1.5?"Selisih kecil: pengukuran sesuai teori. Sumber selisih: ujung bayangan kabur, tiang tidak tegak sempurna, atau jam kurang tepat.":"Selisih cukup besar: cek lagi jam pengukuran, ketegakan tiang, atau cara membaca ujung bayangan.",
      fm:"selisih = β ukur − β teori",sb:`= ${f(bm,2)}° − ${f(s.beta,2)}° ;  bayangan: ${f(K.s,1)} vs ${isFinite(s.shadow)?f(s.shadow,1):"–"} cm`,rs:`${e>=0?"+":""}${f(e,2)}° (${f(Math.abs(e)/s.beta*100,2)}%)`});}
  KEYS=S.map(x=>x.k);if(SEL&&!KEYS.includes(SEL))SEL="";
  $("steps").innerHTML=S.map((x,i)=>`<li class="step ${x.c||""} ${x.k===SEL?"cur":""}" data-k="${x.k}"><span class="no">${i+1}/${S.length}</span><h4>${x.h}</h4><p class="why">${x.why}</p><div class="fm">${x.fm}</div><div class="sb">${x.sb}</div><div class="rs">${x.rs}</div>${x.ex||""}</li>`).join("");
  HL=SEL;const cur=S.find(x=>x.k===SEL);
  $("cap").innerHTML=cur?`<b>${cur.h}</b> · ${HINT[SEL]||""}`:"";$("cap").classList.toggle("on",!!cur);
  document.querySelector(".hint").style.display=SEL?"none":"";
}
let SEL="",KEYS=[];
function pick(k,scroll=true){SEL=k;buildSteps();if(!k)return;const el=document.querySelector(`.step[data-k="${k}"]`);
  if(scroll&&el)el.scrollIntoView({behavior:"smooth",block:"nearest"});
  if(innerWidth<900)document.querySelector(".scene").scrollIntoView({behavior:"smooth",block:"start"})}
$("steps").addEventListener("click",e=>{const li=e.target.closest(".step");if(li)pick(li.dataset.k===SEL?"":li.dataset.k,false)});
$("rNext").onclick=()=>{const i=KEYS.indexOf(SEL);pick(KEYS[Math.min(KEYS.length-1,i+1)])};
$("rPrev").onclick=()=>{const i=KEYS.indexOf(SEL);pick(KEYS[Math.max(0,i-1)])};
$("rOff").onclick=()=>pick("");
const _up=updatePanel;updatePanel=function(){_up();buildSteps()};

addEventListener("resize",render);
buildTable();setT(700);requestAnimationFrame(loop);
</script>
</body>
</html>
