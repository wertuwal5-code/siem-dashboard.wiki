Welcome to the siem-dashboard wiki!
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Dashboard</title>
<style>
:root{color-scheme:dark;--bg:#080913;--app:#0f1124;--card:#171a35;--line:#262a4d;--text:#e6e7f5;--muted:#7d82ab;--pink:#d36bdc;--cyan:#19e3d6;--blue:#4f7cf0;--pur:#a259f7;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box;margin:0}
html,body{height:100%}
body{background:radial-gradient(circle at 20% 0,#1b1d3d,#080913 60%);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;padding:14px}
.app{display:flex;height:100%;background:var(--app);border-radius:26px;overflow:hidden;border:1px solid var(--line)}
aside{width:240px;background:#0c0e1d;padding:26px 0 16px;display:flex;flex-direction:column;flex-shrink:0;overflow-y:auto}
.logo{font-weight:600;font-size:18px;padding:0 24px 18px}
.sec{padding:14px 24px 6px;color:var(--pink);font-size:12px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;border-top:1px solid #1a1d38}
.sec:before{content:"◆ ";font-size:10px}
nav a{display:flex;align-items:center;padding:10px 24px 10px 40px;font-size:13px;cursor:pointer;color:#cfd1ea;position:relative}
nav a:hover{background:#15183300;background:#151833}
nav a.on{background:linear-gradient(90deg,#4a2a7a,#2a1f50);color:#fff}
nav a.on:before{content:"";position:absolute;left:0;top:0;bottom:0;width:14px;background:#b06be8;clip-path:polygon(0 0,100% 50%,0 100%)}
.new{margin-left:auto;background:var(--pink);color:#fff;border-radius:10px;font-size:11px;padding:1px 10px}
.rep{margin-top:auto;padding:16px 20px 0;font-size:12px}
.rep small{display:block;color:var(--muted);margin:4px 0 10px}
.btn{display:block;width:100%;border:0;border-radius:14px;padding:8px;background:linear-gradient(90deg,#c06cf0,#8f6bf5);color:#fff;font-size:12px;cursor:pointer}
main{flex:1;min-width:0;overflow-y:auto;padding:3cm 28px 28px}
h1{font-size:28px;font-weight:600}
h1 span{background:linear-gradient(90deg,var(--pink),var(--cyan));-webkit-background-clip:text;background-clip:text;color:transparent;cursor:pointer}
.date{color:var(--muted);margin:6px 0 24px;font-size:14px}
.grid{display:grid;grid-template-columns:repeat(12,1fr);gap:18px}
.p{background:var(--card);border-radius:18px;padding:20px;min-width:0}
.p h3{font-size:13px;font-weight:600;margin-bottom:14px}
.gc{grid-column:span 3;border-radius:18px;padding:20px;color:#fff;min-height:120px;display:flex;flex-direction:column;justify-content:space-between}
.g1{background:linear-gradient(135deg,#d46cf0,#8f5cf5)}
.g2{background:linear-gradient(135deg,#1ee6d8,#5a7df0)}
.gc .lb{font-size:13px;opacity:.9}
.gc .big{font-size:36px;font-weight:700}
.gc .big small{font-size:13px;font-weight:400;margin-left:4px}
.smw{grid-column:span 3;display:grid;gap:12px;grid-template-rows:1fr 1fr}
.sm{background:var(--card);border-radius:18px;padding:12px 16px;display:flex;align-items:center;gap:12px;font-size:13px;cursor:pointer}
.sm:hover{background:#1d2142}
.gc,.sm,.p{transition:transform .25s ease,box-shadow .25s ease,background .25s}
.gc:hover,.sm:hover,.p:hover{transform:translateY(-6px);box-shadow:0 14px 28px rgba(0,0,0,.45)}
.g1:hover{box-shadow:0 14px 30px rgba(160,92,245,.4)}
.g2:hover{box-shadow:0 14px 30px rgba(30,230,216,.3)}
.p:hover{background:#1b1f3f}
.ic{width:34px;height:34px;border-radius:50%;display:grid;place-items:center;font-weight:700;font-size:13px;color:#fff;flex-shrink:0}
.pill{margin-left:auto;border-radius:8px;padding:2px 10px;font-size:11px;background:#16494f;color:#2fe0cc}
.pill.n{background:#4b2a49;color:#e58bb0}
.a{grid-column:span 3;grid-row:span 2}
.line{grid-column:span 9}
.d1{grid-column:span 4}.d2{grid-column:span 5}
.b{grid-column:span 3}
svg{display:block;width:100%;height:auto}
.leg{display:flex;flex-direction:column;gap:10px;font-size:12px}
.leg i{display:inline-block;width:12px;height:12px;border-radius:50%;margin-right:8px;vertical-align:-2px}
.row{display:flex;align-items:center;justify-content:space-around;gap:10px;flex-wrap:wrap}
.bars{display:flex;align-items:flex-end;gap:10px;height:170px;padding:0 4px;background:repeating-linear-gradient(#262a4d 0 1px,transparent 1px 34px)}
.bars div{flex:1;border-radius:3px 3px 0 0;background:linear-gradient(#19e3d6,#7a5ff0)}
.bl{display:flex;gap:10px;padding:6px 4px 0;font-size:11px;color:var(--muted)}
.bl span{flex:1;text-align:center}
.stm{margin-top:10px;background:#20254a;border-radius:6px;padding:10px 12px;font-size:12px;display:flex;justify-content:space-between;cursor:pointer}
.stm b{color:#3aa8ff}
.panel{display:none;background:var(--card);border-radius:18px;padding:22px}
.panel h2{font-size:18px;margin-bottom:12px}
table{width:100%;border-collapse:collapse;font-size:13px;min-width:520px}
th{text-align:left;color:var(--muted);font-weight:500;padding:10px 12px;border-bottom:1px solid var(--line)}
td{padding:11px 12px;border-bottom:1px solid #1f2342}
tr:last-child td{border-bottom:0}
.tag{padding:2px 10px;border-radius:10px;font-size:12px}
.ok{background:#16494f;color:#2fe0cc}.bad{background:#4b2a49;color:#e58bb0}
.sum{margin-top:14px;color:var(--muted);font-size:13px}.sum b{color:var(--text)}
.auth{position:fixed;inset:0;z-index:50;display:flex;align-items:center;justify-content:center;padding:20px;background:radial-gradient(circle at 20% 0,#1b1d3d,#080913 60%)}
.ab{width:100%;max-width:380px;background:var(--card);border:1px solid var(--line);border-radius:22px;padding:30px 26px}
.ab h2{font-size:22px;text-align:center}
.ab .sub{color:var(--muted);font-size:13px;text-align:center;margin:6px 0 18px}
.tabs{display:flex;background:#0f1124;border-radius:12px;padding:4px;margin-bottom:16px}
.tabs a{flex:1;text-align:center;padding:9px;border-radius:9px;font-size:13px;cursor:pointer;color:var(--muted)}
.tabs a.on{background:linear-gradient(90deg,#c06cf0,#8f6bf5);color:#fff}
.ab label{display:block;font-size:12px;color:var(--muted);margin:12px 0 5px}
.ab input{width:100%;background:#0f1124;border:1px solid var(--line);border-radius:10px;padding:11px 12px;color:var(--text);font-size:14px;outline:none}
.ab input:focus{border-color:var(--pur)}
.err{color:#e58bb0;font-size:12px;min-height:16px;margin-top:10px}
.ab .btn{padding:11px;font-size:14px;margin-top:8px}
.ab .note{color:var(--muted);font-size:11px;text-align:center;margin-top:14px}
#out{color:#e58bb0}
@media(max-width:900px){
 body{padding:0}.app{border-radius:0;flex-direction:column;height:auto;min-height:100%}
 aside{width:100%;flex-direction:row;padding:10px;overflow-x:auto;align-items:center}
 .logo{padding:0 12px;white-space:nowrap}.sec,.rep{display:none}
 nav{display:flex}nav a{padding:8px 12px;white-space:nowrap}nav a.on:before{display:none}
 main{padding:1.5cm 16px 24px;overflow:visible}
 .gc,.smw,.a,.line,.d1,.d2,.b{grid-column:1/-1;grid-row:auto}
}
</style>
</head>
<body>
<div class="auth" id="auth"><div class="ab">
 <h2>Bilim Markazi CRM</h2><div class="sub">Hisobingizga kiring</div>
 <div class="tabs"><a id="t1" class="on">Kirish</a><a id="t2">Ro'yxatdan o'tish</a></div>
 <div id="fn" style="display:none"><label>Ismingiz</label><input id="an" placeholder="Masalan: Aziz" autocomplete="name"></div>
 <label>Login</label><input id="al" placeholder="login" autocomplete="username">
 <label>Parol</label><input id="ap" type="password" placeholder="kamida 6 ta belgi" autocomplete="current-password">
 <div class="err" id="ae"></div>
 <button class="btn" id="ab">Kirish</button>
 <div class="note">Demo: ma'lumotlar faqat shu brauzerda saqlanadi</div>
</div></div>
<div class="app" id="app" style="display:none">
<aside>
 <div class="logo">Bilim Markazi CRM</div>
 <nav id="nav">
  <div class="sec">Asosiy</div>
  <a data-p="Dashboard" class="on">Dashboard</a>
  <a data-p="Guruhlar">Guruhlar</a>
  <a data-p="Kurslar">Kurslar</a>
  <div class="sec">Odamlar</div>
  <a data-p="O'quvchilar">O'quvchilar</a>
  <a data-p="O'qituvchilar">O'qituvchilar</a>
  <div class="sec">Moliya</div>
  <a data-p="To'lovlar">To'lovlar</a>
  <a data-p="Qarzdorlik">Qarzdorlik<span class="new">new</span></a>
  <div class="sec">Tizim</div>
  <a data-p="Sozlamalar">Sozlamalar</a>
  <a id="out">Chiqish</a>
 </nav>
 <div class="rep"><b>To'liq hisobot</b><small>Hisobotni yuklab olish</small><button class="btn" onclick="go('To\'lovlar')">Yuklab olish</button></div>
</aside>
<main>
 <h1>Xayrli kun, <span id="name" title="Ismni o'zgartirish">Foydalanuvchi</span></h1>
 <div class="date" id="date"></div>
 <div class="grid" id="dash">
  <div class="gc g1"><div class="lb">O'quvchilar jami</div><div class="big" id="c3"></div></div>
  <div class="gc g2"><div class="lb">Oylik tushum</div><div class="big"><span id="c4"></span><small>so'm</small></div></div>
  <div class="smw">
   <div class="sm" data-p="Guruhlar"><div class="ic" style="background:linear-gradient(135deg,#f58bd0,#b45cf0)">G</div>Guruhlar <b id="c1"></b><span class="pill">+12%</span></div>
   <div class="sm" data-p="Kurslar"><div class="ic" style="background:linear-gradient(135deg,#19e3d6,#4f7cf0)">K</div>Kurslar <b id="c2"></b><span class="pill">+8%</span></div>
  </div>
  <div class="p a"><h3>Haftalik davomat (%)</h3><div id="ar"></div><div class="stm" data-p="Guruhlar"><span>To'liq ko'rish</span><b>•••</b></div></div>
  <div class="p line"><h3>Yangi o'quvchilar va bitiruvchilar</h3><div id="ln"></div></div>
  <div class="p d1"><h3>Kurslar bo'yicha o'quvchilar</h3><div class="row"><div id="dn1" style="width:150px"></div><div class="leg" id="lg1"></div></div></div>
  <div class="p d2"><h3>To'langan va qarzdorlik</h3><div class="row"><div id="dn2" style="width:150px"></div><div class="leg" id="lg2"></div></div></div>
  <div class="p b"><h3>Hafta kunlari bo'yicha darslar</h3><div class="bars" id="br"></div><div class="bl" id="bl"></div></div>
 </div>
 <div class="panel" id="panel"><h2 id="ph"></h2><div id="pb" style="overflow-x:auto"></div></div>
</main>
</div>
<script>
var M=["yanvar","fevral","mart","aprel","may","iyun","iyul","avgust","sentabr","oktabr","noyabr","dekabr"];
var DN=["Yakshanba","Dushanba","Seshanba","Chorshanba","Payshanba","Juma","Shanba"];
var d=new Date();
document.getElementById("date").textContent=DN[d.getDay()]+", "+d.getDate()+"-"+M[d.getMonth()]+" "+d.getFullYear();
var nm=document.getElementById("name");
try{var s0=localStorage.getItem("dash_name");if(s0)nm.textContent=s0}catch(e){}
nm.onclick=function(){var v=prompt("Ismingiz:",nm.textContent);if(v&&v.trim()){nm.textContent=v.trim();try{localStorage.setItem("dash_name",v.trim())}catch(e){}}};
var G=[["EN-A1","Ingliz tili","Dilnoza Karimova","Du-Chor-Ju 09:00",14],["EN-B1","Ingliz tili","Dilnoza Karimova","Se-Pay-Sha 11:00",12],["RU-A1","Rus tili","Malika Yusupova","Du-Chor-Ju 14:00",15],["MAT-1","Matematika","Bobur Rahimov","Se-Pay-Sha 15:00",18],["MAT-2","Matematika","Bobur Rahimov","Du-Chor-Ju 10:00",16],["IT-1","Dasturlash","Jasur Toshmatov","Du-Chor-Ju 16:00",10],["IT-2","Dasturlash","Jasur Toshmatov","Se-Pay-Sha 18:00",11],["IELTS-1","IELTS","Nodira Aliyeva","Du-Chor-Ju 18:00",9]];
var K=[["Ingliz tili","6 oy",350000,2,26],["Rus tili","5 oy",300000,1,15],["Matematika","8 oy",280000,2,34],["Dasturlash","10 oy",500000,2,21],["IELTS","4 oy",600000,1,9]];
var T=[["Dilnoza Karimova","Ingliz tili","+998 90 123 45 67",2],["Malika Yusupova","Rus tili","+998 91 234 56 78",1],["Bobur Rahimov","Matematika","+998 93 345 67 89",2],["Jasur Toshmatov","Dasturlash","+998 94 456 78 90",2],["Nodira Aliyeva","IELTS","+998 97 567 89 01",1]];
var S=[["Aziz Karimov","EN-A1","+998 90 111 22 33",0],["Madina Saidova","EN-A1","+998 91 222 33 44",350000],["Sardor Ergashev","EN-B1","+998 93 333 44 55",0],["Zilola Qodirova","RU-A1","+998 94 444 55 66",300000],["Otabek Nazarov","MAT-1","+998 97 555 66 77",0],["Shahnoza Ismoilova","MAT-1","+998 90 666 77 88",0],["Javohir Abdullayev","IT-1","+998 91 777 88 99",500000],["Dildora Rustamova","IT-2","+998 93 888 99 00",0],["Bekzod Umarov","IELTS-1","+998 94 999 00 11",600000],["Nilufar Tursunova","IELTS-1","+998 97 101 20 30",0],["Ulugbek Mirzayev","MAT-2","+998 90 202 30 40",280000],["Gulnora Hasanova","RU-A1","+998 91 303 40 50",0],["Rustam Sodiqov","IT-1","+998 93 404 50 60",0],["Feruza Normatova","EN-B1","+998 94 505 60 70",0],["Doniyor Yoqubov","MAT-2","+998 97 606 70 80",0]];
var P=[["Aziz Karimov",350000,"02.11.2026","Naqd"],["Sardor Ergashev",350000,"03.11.2026","Karta"],["Otabek Nazarov",280000,"04.11.2026","Click"],["Dildora Rustamova",500000,"05.11.2026","Payme"],["Nilufar Tursunova",600000,"06.11.2026","Karta"],["Gulnora Hasanova",300000,"08.11.2026","Naqd"],["Rustam Sodiqov",500000,"09.11.2026","Click"],["Feruza Normatova",350000,"10.11.2026","Payme"],["Doniyor Yoqubov",280000,"11.11.2026","Naqd"],["Shahnoza Ismoilova",280000,"12.11.2026","Karta"]];
var D=S.filter(function(x){return x[3]>0});
function sm(a,i){return a.reduce(function(t,x){return t+x[i]},0)}
function f(n){return Number(n).toLocaleString("ru-RU")}
function tbl(h,r){return "<table><tr>"+h.map(function(x){return "<th>"+x+"</th>"}).join("")+"</tr>"+r.map(function(x){return "<tr>"+x.map(function(c){return "<td>"+c+"</td>"}).join("")+"</tr>"}).join("")+"</table>"}
function render(p){
 if(p==="Guruhlar")return tbl(["Guruh","Kurs","O'qituvchi","Dars vaqti","O'quvchilar"],G)+"<div class='sum'>Jami guruhlar: <b>"+G.length+"</b></div>";
 if(p==="Kurslar")return tbl(["Kurs","Davomiyligi","Narxi (oyiga)","Guruhlar","O'quvchilar"],K.map(function(x){return [x[0],x[1],f(x[2])+" so'm",x[3],x[4]]}));
 if(p==="O'quvchilar")return tbl(["Ism","Guruh","Telefon","Holat"],S.map(function(x){return [x[0],x[1],x[2],x[3]>0?"<span class='tag bad'>Qarzdor</span>":"<span class='tag ok'>To'lagan</span>"]}))+"<div class='sum'>Jami: <b>"+sm(G,4)+"</b> o'quvchi (oxirgi "+S.length+" tasi ko'rsatilgan)</div>";
 if(p==="O'qituvchilar")return tbl(["Ism","Fan","Telefon","Guruhlar"],T);
 if(p==="To'lovlar")return tbl(["O'quvchi","Summa","Sana","Usul"],P.map(function(x){return [x[0],f(x[1])+" so'm",x[2],x[3]]}))+"<div class='sum'>Jami tushum: <b>"+f(sm(P,1))+" so'm</b></div>";
 if(p==="Qarzdorlik")return tbl(["O'quvchi","Guruh","Telefon","Qarz"],D.map(function(x){return [x[0],x[1],x[2],"<span class='tag bad'>"+f(x[3])+" so'm</span>"]}))+"<div class='sum'>Umumiy qarzdorlik: <b>"+f(sm(D,3))+" so'm</b> ("+D.length+" kishi)</div>";
 return tbl(["Sozlama","Qiymat"],[["Markaz nomi","Bilim Markazi"],["Til","O'zbekcha"],["Valyuta","so'm"],["Telefon","+998 71 200 00 00"],["Manzil","Toshkent sh."]]);
}
function sp(q){var s="M"+q[0][0]+","+q[0][1];for(var i=0;i<q.length-1;i++){var a=q[i-1]||q[i],b=q[i],c=q[i+1],e=q[i+2]||c;s+=" C"+(b[0]+(c[0]-a[0])/6)+","+(b[1]+(c[1]-a[1])/6)+" "+(c[0]-(e[0]-b[0])/6)+","+(c[1]-(e[1]-b[1])/6)+" "+c[0]+","+c[1]}return s}
function pts(v,w,h,mx,l,t,b){return v.map(function(x,i){return [l+i*(w-l-10)/(v.length-1),h-b-(x/mx)*(h-t-b)]})}
function tip(x,y,txt,col){return "<circle cx='"+x+"' cy='"+y+"' r='9' fill='"+col+"' opacity='.3'/><circle cx='"+x+"' cy='"+y+"' r='4' fill='"+col+"'/><rect x='"+(x-38)+"' y='"+(y-38)+"' width='76' height='22' rx='4' fill='"+col+"'/><text x='"+x+"' y='"+(y-23)+"' fill='#fff' font-size='11' text-anchor='middle'>"+txt+"</text>"}
function lineChart(){
 var W=620,H=230,L=34,mo=["May","Iyun","Iyul","Avg","Sen","Okt","Noy"],a=[12,18,15,22,19,28,24],b=[8,11,10,15,13,17,16],mx=30,g="";
 for(var i=0;i<=3;i++){var y=H-30-i*(H-50)/3;g+="<line x1='"+L+"' x2='"+(W-10)+"' y1='"+y+"' y2='"+y+"' stroke='#262a4d'/><text x='4' y='"+(y+4)+"' fill='#7d82ab' font-size='10'>"+(i*10)+"</text>"}
 var pa=pts(a,W,H,mx,L,20,30),pb=pts(b,W,H,mx,L,20,30);
 mo.forEach(function(m,i){g+="<line y1='20' y2='"+(H-30)+"' x1='"+pa[i][0]+"' x2='"+pa[i][0]+"' stroke='#262a4d'/><text x='"+pa[i][0]+"' y='"+(H-12)+"' fill='#7d82ab' font-size='10' text-anchor='middle'>"+m+"</text>"});
 g+="<path d='"+sp(pa)+"' fill='none' stroke='#5cb8ff' stroke-width='2'/><path d='"+sp(pb)+"' fill='none' stroke='#b66cf5' stroke-width='2' stroke-dasharray='3 4'/>"+tip(pa[5][0],pa[5][1],"Max = 28","#b66cf5");
 document.getElementById("ln").innerHTML="<svg viewBox='0 0 "+W+" "+H+"'>"+g+"</svg>";
}
function areaChart(){
 var W=260,H=170,v=[82,88,85,91,87,93,90],p=pts(v.map(function(x){return x-70}),W,H,25,0,40,20),
 u=pts(v.map(function(x){return x-74}),W,H,25,0,40,20);
 var s="<defs><linearGradient id='ag' x1='0' y1='0' x2='0' y2='1'><stop offset='0' stop-color='#7a5ff0' stop-opacity='.7'/><stop offset='1' stop-color='#19e3d6' stop-opacity='.05'/></linearGradient></defs>";
 s+="<path d='"+sp(p)+" L"+W+","+H+" L0,"+H+"Z' fill='url(#ag)'/><path d='"+sp(p)+"' fill='none' stroke='#5cb8ff' stroke-width='2'/><path d='"+sp(u)+"' fill='none' stroke='#8f6bf5' stroke-width='2' opacity='.7'/>"+tip(p[5][0],p[5][1]+0,"93%","#19e3d6");
 document.getElementById("ar").innerHTML="<svg viewBox='0 0 "+W+" "+H+"'>"+s+"</svg>";
}
function donut(id,lg,vals,cols,names,center,sub){
 var C=2*Math.PI*60,tot=vals.reduce(function(a,b){return a+b},0),off=0,s="",l="";
 vals.forEach(function(v,i){var L=v/tot*C;s+="<circle cx='80' cy='80' r='60' fill='none' stroke='"+cols[i]+"' stroke-width='22' stroke-dasharray='"+(L-3)+" "+(C-L+3)+"' stroke-dashoffset='"+(-off)+"' transform='rotate(-90 80 80)'/>";off+=L;l+="<div><i style='background:"+cols[i]+"'></i>"+names[i]+" ("+Math.round(v/tot*100)+"%)</div>"});
 s+="<text x='80' y='78' fill='#e6e7f5' font-size='15' font-weight='600' text-anchor='middle'>"+center+"</text><text x='80' y='94' fill='#7d82ab' font-size='9' text-anchor='middle'>"+sub+"</text>";
 document.getElementById(id).innerHTML="<svg viewBox='0 0 160 160'>"+s+"</svg>";document.getElementById(lg).innerHTML=l;
}
function bars(){
 var v=[18,6,20,9,26,14],n=["Du","Se","Chor","Pay","Ju","Sha"];
 document.getElementById("br").innerHTML=v.map(function(x){return "<div style='height:"+(x/26*100)+"%'></div>"}).join("");
 document.getElementById("bl").innerHTML=n.map(function(x){return "<span>"+x+"</span>"}).join("");
}
document.getElementById("c1").textContent=G.length;document.getElementById("c2").textContent=K.length;document.getElementById("c3").textContent=sm(G,4);document.getElementById("c4").textContent=f(sm(P,1));
lineChart();areaChart();bars();
donut("dn1","lg1",K.map(function(x){return x[4]}),["#19e3d6","#1a8fb0","#2f7bf0","#7a5ff0","#d36bdc"],K.map(function(x){return x[0]}),sm(K,4),"o'quvchi");
donut("dn2","lg2",[sm(P,1),sm(D,3)],["#b100e8","#e0189c"],["To'langan","Qarzdorlik"],f(sm(P,1)+sm(D,3)),"jami, so'm");
function go(p){
 document.querySelectorAll("#nav a").forEach(function(a){a.classList.toggle("on",a.dataset.p===p)});
 var dh=p==="Dashboard";
 document.getElementById("dash").style.display=dh?"":"none";
 document.getElementById("panel").style.display=dh?"none":"block";
 if(!dh){document.getElementById("ph").textContent=p;document.getElementById("pb").innerHTML=render(p)}
}
document.querySelectorAll("[data-p]").forEach(function(e){e.addEventListener("click",function(){go(e.dataset.p)})});
var mem={},mode="in",au=document.getElementById("auth"),ap=document.getElementById("app"),ae=document.getElementById("ae");
function ld(k){try{return localStorage.getItem(k)}catch(e){return mem[k]||null}}
function sv(k,v){try{localStorage.setItem(k,v)}catch(e){mem[k]=v}}
function rm(k){try{localStorage.removeItem(k)}catch(e){delete mem[k]}}
function users(){try{return JSON.parse(ld("dash_users")||"{}")}catch(e){return {}}}
function hs(s){if(window.crypto&&crypto.subtle&&window.TextEncoder){return crypto.subtle.digest("SHA-256",new TextEncoder().encode("dash:"+s)).then(function(b){return Array.from(new Uint8Array(b)).map(function(x){return x.toString(16).padStart(2,"0")}).join("")})}return Promise.resolve("p"+btoa(unescape(encodeURIComponent(s))))}
function setMode(m){mode=m;document.getElementById("t1").classList.toggle("on",m==="in");document.getElementById("t2").classList.toggle("on",m==="up");document.getElementById("fn").style.display=m==="up"?"block":"none";document.getElementById("ab").textContent=m==="in"?"Kirish":"Ro'yxatdan o'tish";document.querySelector(".ab .sub").textContent=m==="in"?"Hisobingizga kiring":"Yangi hisob yarating";ae.textContent=""}
function enter(login){var u=users()[login];if(!u)return;nm.textContent=u.name;sv("dash_session",login);au.style.display="none";ap.style.display="flex";go("Dashboard")}
function submit(){
 var l=document.getElementById("al").value.trim().toLowerCase(),p=document.getElementById("ap").value,n=document.getElementById("an").value.trim();
 if(l.length<3){ae.textContent="Login kamida 3 ta belgi bo'lsin";return}
 if(p.length<6){ae.textContent="Parol kamida 6 ta belgi bo'lsin";return}
 if(mode==="up"&&!n){ae.textContent="Ismingizni yozing";return}
 hs(p).then(function(h){var us=users();
  if(mode==="up"){if(us[l]){ae.textContent="Bu login band";return}us[l]={name:n,h:h};sv("dash_users",JSON.stringify(us));enter(l)}
  else{if(!us[l]||us[l].h!==h){ae.textContent="Login yoki parol noto'g'ri";return}enter(l)}
 });
}
document.getElementById("t1").onclick=function(){setMode("in")};
document.getElementById("t2").onclick=function(){setMode("up")};
document.getElementById("ab").onclick=submit;
["al","ap","an"].forEach(function(i){document.getElementById(i).addEventListener("keydown",function(e){if(e.key==="Enter")submit()})});
document.getElementById("out").onclick=function(){rm("dash_session");ap.style.display="none";au.style.display="flex";document.getElementById("ap").value="";setMode("in")};
nm.onclick=function(){var ses=ld("dash_session"),us=users();if(!ses||!us[ses])return;var v=prompt("Ismingiz:",us[ses].name);if(v&&v.trim()){us[ses].name=v.trim();sv("dash_users",JSON.stringify(us));nm.textContent=v.trim()}};
var ss=ld("dash_session");if(ss&&users()[ss])enter(ss);
</script>
</body>
</html>
