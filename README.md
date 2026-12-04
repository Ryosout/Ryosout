<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mini tir 3D</title>
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#f3efff;--ink:#2a2347;--soft:#6b6390;--card:#fff;--c1:#ff8f7a;--c2:#6cc3ff;--c3:#7fe0a6;--c4:#ffd45e;--on:#2a2347;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1d1838;--ink:#f1edff;--soft:#a79fd0;--card:#2b2552;--c1:#d9644f;--c2:#3a8fcf;--c3:#3fa872;--c4:#d9aa2a;--on:#fff;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#1d1838;--ink:#f1edff;--soft:#a79fd0;--card:#2b2552;--c1:#d9644f;--c2:#3a8fcf;--c3:#3fa872;--c4:#d9aa2a;--on:#fff;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Fredoka","Trebuchet MS",system-ui,sans-serif;min-height:100vh;-webkit-tap-highlight-color:transparent;touch-action:manipulation}
main{max-width:480px;margin:0 auto;padding:20px 16px 32px}
h1{font-size:2.2rem;margin:8px 0 4px;font-weight:700}
.sub{color:var(--soft);margin:0 0 22px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.tile{border:0;border-radius:26px;padding:18px 12px;color:var(--on);font:inherit;text-align:left;cursor:pointer;min-height:150px;display:flex;flex-direction:column;justify-content:space-between}
.tile:nth-child(1){background:var(--c1);border-radius:34px 18px 26px 18px}
.tile:nth-child(2){background:var(--c2);border-radius:18px 34px 18px 26px}
.tile:nth-child(3){background:var(--c3);border-radius:26px 18px 34px 18px}
.tile:nth-child(4){background:var(--c4);border-radius:18px 26px 18px 34px}
.tile .e{font-size:2.6rem;line-height:1}
.tile b{font-size:1.25rem;display:block}
.tile small{font-size:.85rem;opacity:.85}
.tile:active{transform:scale(.97)}
.bar{display:flex;align-items:center;gap:12px;margin-bottom:18px}
.back{border:0;background:var(--card);color:var(--ink);font:inherit;font-weight:600;border-radius:999px;padding:10px 16px;cursor:pointer}
.bar h2{margin:0;font-size:1.4rem;flex:1}
#info{color:var(--soft);font-size:.95rem}
.msg{text-align:center;font-size:1.2rem;font-weight:600;min-height:1.6em;margin:0 0 14px}
.btn{display:block;margin:18px auto 0;border:0;border-radius:999px;background:var(--ink);color:var(--bg);font:inherit;font-weight:600;font-size:1.1rem;padding:14px 30px;cursor:pointer}
button:focus-visible{outline:3px solid var(--c2);outline-offset:3px}
.ttt{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.ttt button{aspect-ratio:1;border:0;border-radius:20px;background:var(--card);color:var(--ink);font:inherit;font-size:3rem;font-weight:700;cursor:pointer}
.ttt button:disabled{color:var(--ink);opacity:1}
.mem{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.mem button{aspect-ratio:1;border:0;border-radius:18px;background:var(--c2);color:var(--ink);font:inherit;font-size:2rem;cursor:pointer}
.mem button.up{background:var(--card)}
.mem button.ok{background:var(--c3)}
.holes{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.holes button{aspect-ratio:1;border:0;border-radius:50%;background:var(--card);box-shadow:inset 0 -10px 0 rgba(0,0,0,.18);font-size:2.6rem;cursor:pointer}
.react{width:100%;height:300px;border:0;border-radius:30px;font:inherit;font-size:1.6rem;font-weight:700;color:#fff;background:var(--c2);cursor:pointer}
.react.wait{background:var(--c1)}
.react.go{background:#2fb86b}
.tile:nth-child(5){background:var(--c2);border-radius:30px 18px 18px 30px}
.tile:nth-child(6){background:var(--c1);border-radius:18px 30px 30px 18px}
.cv{position:relative;height:min(72vh,560px);border-radius:24px;overflow:hidden;background:#8fd3ff;touch-action:none;user-select:none;-webkit-user-select:none}
.cv canvas{display:block;touch-action:none}
.hud{position:absolute;top:10px;left:0;right:0;text-align:center;color:#fff;font-weight:700;font-size:1.2rem;text-shadow:0 2px 6px rgba(0,0,0,.6);pointer-events:none}
.stick{position:absolute;left:14px;bottom:14px;width:130px;height:130px;border-radius:50%;background:rgba(255,255,255,.28);touch-action:none}
.stick i{position:absolute;left:50%;top:50%;width:52px;height:52px;margin:-26px 0 0 -26px;border-radius:50%;background:rgba(255,255,255,.85)}
.acts{position:absolute;right:14px;bottom:14px}
.acts button{margin-left:6px;width:68px;height:68px;border-radius:50%;border:0;background:var(--c1);color:var(--on);font:inherit;font-weight:700;font-size:.9rem;touch-action:none}
.ch{position:absolute;left:50%;top:50%;width:16px;height:16px;margin:-8px 0 0 -8px;border:2px solid #fff;border-radius:50%;pointer-events:none}
.bst{position:absolute;left:50%;top:46px;transform:translateX(-50%);display:flex;gap:8px;align-items:center;color:#fff;font-weight:700;pointer-events:none;text-shadow:0 2px 6px rgba(0,0,0,.6)}
.bst span{display:block;width:120px;height:12px;border-radius:6px;background:rgba(0,0,0,.4);overflow:hidden}
.bst i{display:block;height:100%;width:40%;background:linear-gradient(90deg,#ff9f1c,#ffe066)}
.lb{position:absolute;top:40px;left:8px;border:0;border-radius:999px;padding:6px 12px;background:rgba(0,0,0,.4);color:#fff;font:inherit;font-size:.85rem;cursor:pointer}
.lb.rr{left:auto;right:8px}
.tile:nth-child(7){background:var(--c4)}.tile:nth-child(8){background:var(--c3)}.tile:nth-child(9){background:var(--c1)}.tile:nth-child(10){background:var(--c2)}.tile:nth-child(11){background:var(--c4)}
.pad{display:flex;flex-direction:column;align-items:center;gap:6px;margin-top:12px}.pad div{display:flex;gap:46px}.pad button{width:56px;height:56px;border:0;border-radius:16px;background:var(--card);color:var(--ink);font-size:1.3rem;cursor:pointer}
.g48{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;background:var(--card);padding:8px;border-radius:20px;touch-action:none}
.g48 div{aspect-ratio:1;border-radius:12px;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:1.5rem;color:#2a2347;background:rgba(127,127,160,.18)}
.p4{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;background:#2d6cff;padding:8px;border-radius:20px}
.p4 button{aspect-ratio:1;border:0;border-radius:50%;background:var(--bg);cursor:pointer}.p4 button.a{background:#ffd45e}.p4 button.b{background:#ff6a3d}
.vs{display:flex;justify-content:space-around;font-size:4.5rem;margin:20px 0}
.ch3{display:flex;gap:12px}.ch3 button{flex:1;border:0;border-radius:22px;background:var(--card);font-size:2.6rem;padding:16px 0;cursor:pointer}
.tile:nth-child(12){background:var(--c3)}.tile:nth-child(13){background:var(--c1)}.tile:nth-child(14){background:var(--c2)}.tile:nth-child(15){background:var(--c4)}.tile:nth-child(16){background:var(--c3)}
.sim{display:grid;grid-template-columns:1fr 1fr;gap:12px}.sim button{aspect-ratio:1;border:0;border-radius:26px;opacity:.55;cursor:pointer;transition:opacity .1s}.sim button.lit{opacity:1;transform:scale(1.03)}
.mn{display:grid;grid-template-columns:repeat(8,1fr);gap:4px}.mn button{aspect-ratio:1;border:0;border-radius:8px;background:var(--card);color:var(--ink);font:inherit;font-weight:700;font-size:1.1rem;cursor:pointer;padding:0}.mn button.o{background:rgba(127,127,160,.2)}
.tq{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.tq button{aspect-ratio:1;border:0;border-radius:18px;background:var(--c2);color:var(--on);font:inherit;font-size:2.2rem;font-weight:700;cursor:pointer}.tq button.e{background:transparent}
.vg{position:absolute;inset:0;pointer-events:none;background:radial-gradient(transparent 55%,rgba(220,30,30,.7));opacity:0}
.hm{position:absolute;left:50%;top:50%;width:24px;height:24px;margin:-12px 0 0 -12px;pointer-events:none;opacity:0;color:#fff;background:linear-gradient(45deg,transparent 45%,currentColor 45% 55%,transparent 55%),linear-gradient(-45deg,transparent 45%,currentColor 45% 55%,transparent 55%)}
.cm{position:absolute;left:0;right:0;top:26%;text-align:center;color:#fff;font-weight:700;font-size:1.4rem;text-shadow:0 2px 8px rgba(0,0,0,.7);pointer-events:none;padding:0 12px}
.fh{position:absolute;top:44px;left:10px;right:10px;display:flex;justify-content:space-between;align-items:center;color:#fff;font-weight:700;pointer-events:none;text-shadow:0 2px 6px rgba(0,0,0,.7);font-size:.95rem}
.fh .hb{display:inline-block;width:100px;height:10px;border-radius:5px;background:rgba(0,0,0,.45);overflow:hidden;vertical-align:middle;margin-left:6px}
.fh .hb i{display:block;height:100%;width:100%;background:linear-gradient(90deg,#e23b3b,#5ee08a)}
.rd{position:absolute;right:10px;top:72px;width:80px;height:80px;border-radius:50%;background:rgba(0,0,0,.35);pointer-events:none}
.sco{position:absolute;inset:0;pointer-events:none;display:none;background:radial-gradient(circle at center,transparent 26%,#000 27%)}
.sz{display:flex;gap:8px;margin-bottom:16px}.sz button{flex:1;border:0;border-radius:16px;padding:12px 0;font:inherit;font-weight:700;font-size:1.1rem;background:var(--card);color:var(--ink);cursor:pointer}.sz button.on{background:var(--ink);color:var(--bg)}
.lob{display:grid;gap:12px}
.lob button{border:0;border-radius:24px;padding:18px;font:inherit;font-size:1.25rem;font-weight:600;color:var(--on);text-align:left;display:flex;gap:14px;align-items:center;cursor:pointer}
.lob button span:first-child{font-size:2rem}
.lob small{display:block;font-size:.85rem;font-weight:400;opacity:.85}
.lob button:nth-child(1){background:var(--c3)}.lob button:nth-child(2){background:var(--c4)}.lob button:nth-child(3){background:var(--c1)}.lob button:nth-child(4){background:var(--c2)}
@media (prefers-reduced-motion:reduce){.tile:active{transform:none}}
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>
<main id="app"></main>
<script>
// Mini tir 3D : jeu complet dans un seul fichier (nécessite internet pour charger three.js)
let stop=()=>{};
const store=(k,v)=>{try{if(v===undefined)return localStorage.getItem(k);localStorage.setItem(k,v)}catch(e){return null}};

function mk3(st,btns,sky){
 st.innerHTML='<div class="cv" id="cv"><div class="hud" id="hud"></div><div class="stick" id="sk"><i></i></div><div class="acts" id="ac"></div></div>';
 const cv=st.querySelector('#cv'),sk=st.querySelector('#sk'),kn=sk.firstChild,ac=st.querySelector('#ac');
 if(!window.THREE){cv.innerHTML='<p class="msg" style="padding:20px">Impossible de charger la 3D. Vérifie ta connexion.</p>';return null}
 const r=new THREE.WebGLRenderer({antialias:true});
 r.setPixelRatio(Math.min(window.devicePixelRatio||1,2));
 cv.prepend(r.domElement);
 const sc=new THREE.Scene();sc.background=new THREE.Color(sky);
 sc.add(new THREE.AmbientLight(0xffffff,.75));
 const sun=new THREE.DirectionalLight(0xffffff,.8);sun.position.set(10,30,10);sc.add(sun);
 const cam=new THREE.PerspectiveCamera(65,1,.1,300);
 const v={x:0,y:0},k={},b={};let on=0,raf,fn;
 const size=()=>{const w=cv.clientWidth,h=cv.clientHeight;r.setSize(w,h);cam.aspect=w/h;cam.updateProjectionMatrix()};
 size();
 const mv=e=>{const q=sk.getBoundingClientRect(),R=q.width/2;let dx=(e.clientX-q.left-R)/R,dy=(e.clientY-q.top-R)/R;const l=Math.hypot(dx,dy);if(l>1){dx/=l;dy/=l}v.x=dx;v.y=-dy;kn.style.transform='translate('+dx*R*.6+'px,'+dy*R*.6+'px)'};
 sk.onpointerdown=e=>{on=1;sk.setPointerCapture(e.pointerId);mv(e)};
 sk.onpointermove=e=>{if(on)mv(e)};
 sk.onpointerup=sk.onpointercancel=()=>{on=0;v.x=v.y=0;kn.style.transform=''};
 btns.forEach(n=>{const x=document.createElement('button');x.textContent=n;x.onpointerdown=e=>{e.preventDefault();x.setPointerCapture(e.pointerId);b[n]=1};x.onpointerup=x.onpointercancel=()=>{b[n]=0};ac.appendChild(x)});
 const kd=e=>{k[e.key.toLowerCase()]=1},ku=e=>{k[e.key.toLowerCase()]=0};
 addEventListener('keydown',kd);addEventListener('keyup',ku);addEventListener('resize',size);
 const cl=n=>Math.max(-1,Math.min(1,n));
 const inp=()=>({x:cl(v.x+(k.d||k.arrowright?1:0)-(k.a||k.q||k.arrowleft?1:0)),y:cl(v.y+(k.w||k.z||k.arrowup?1:0)-(k.s||k.arrowdown?1:0)),a:!!(b[btns[0]]||k[' '])});
 const ck=new THREE.Clock();
 const loop=()=>{raf=requestAnimationFrame(loop);fn(Math.min(.05,ck.getDelta()),inp());r.render(sc,cam)};
 const o={sc,cam,r,cv,b,k,hud:cv.querySelector('#hud'),run(f){fn=f;loop()},stop(){cancelAnimationFrame(raf);removeEventListener('keydown',kd);removeEventListener('keyup',ku);removeEventListener('resize',size);r.dispose()}};
 stop=o.stop;
 return o;
}

function tir(st,info){
 const g=mk3(st,['Tir','Rech','Arme','Vis\u00e9e','Gren'],0x9db4d8);if(!g)return;
 const {sc,cam,hud,r,cv}=g,T=THREE;
 const ac0=cv.querySelector('.acts');ac0.style.cssText='display:grid;grid-template-columns:repeat(3,64px);gap:6px;right:10px;bottom:10px';ac0.querySelectorAll('button').forEach(b=>{b.style.cssText='width:64px;height:64px;margin:0;font-size:.8rem'});
 sc.children.filter(o=>o.isLight).forEach(o=>sc.remove(o));
 r.shadowMap.enabled=true;r.shadowMap.type=T.PCFSoftShadowMap;
 sc.fog=new T.Fog(0x9db4d8,20,75);
 sc.add(new T.HemisphereLight(0xdfeaff,0x4a4f5c,.95));
 const sun=new T.DirectionalLight(0xffffff,.75);sun.position.set(18,40,12);sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);
 const sh=sun.shadow.camera;sh.left=sh.bottom=-36;sh.right=sh.top=36;sh.near=5;sh.far=100;sc.add(sun);
 const mat=(c,m=.1,ro=.8)=>new T.MeshStandardMaterial({color:c,metalness:m,roughness:ro});
 const box=(w,h,d,m,x,y,z,s)=>{const o=new T.Mesh(new T.BoxGeometry(w,h,d),m);o.position.set(x,y,z);o.castShadow=!!s;o.receiveShadow=true;sc.add(o);return o};
 const cl=(n,a,b)=>Math.max(a,Math.min(b,n));
 const tc=document.createElement('canvas');tc.width=tc.height=64;const tx=tc.getContext('2d');
 tx.fillStyle='#6a707c';tx.fillRect(0,0,64,64);for(let i=0;i<300;i++){tx.fillStyle='rgba(0,0,0,'+Math.random()*.12+')';tx.fillRect(Math.random()*64,Math.random()*64,2,2)}
 tx.strokeStyle='rgba(0,0,0,.3)';tx.strokeRect(0,0,64,64);
 const tex=new T.CanvasTexture(tc);tex.wrapS=tex.wrapT=T.RepeatWrapping;tex.repeat.set(15,15);
 const blk=[],obs=[];
 const fl=new T.Mesh(new T.PlaneGeometry(60,60),new T.MeshStandardMaterial({map:tex,roughness:.95}));fl.rotation.x=-Math.PI/2;fl.receiveShadow=true;sc.add(fl);blk.push(fl);
 [[0,-30.5,62,1],[0,30.5,62,1],[-30.5,0,1,62],[30.5,0,1,62]].forEach(([x,z,w,d])=>blk.push(box(w,6,d,mat(0x4b5566),x,3,z)));
 [[8,6,3,3,2.4],[-9,8,4,2,2.4],[12,-10,3,3,3],[-12,-9,3,3,2.4],[0,14,6,2,2.4],[0,-15,2,6,2.4],[-20,0,2,8,3],[20,3,2,8,3],[16,18,3,3,2.4],[-17,18,3,3,2.4],[-6,-3,2,2,2],[6,-5,2,2,2]].forEach(([x,z,w,d,h],i)=>{
  blk.push(box(w,h,d,mat(i%2?0x5d6b7a:0x8a6a3f,.15,.7),x,h/2,z,1));obs.push({x,z,hw:w/2,hd:d/2})});
 const sk=document.createElement('canvas');sk.width=32;sk.height=128;const sx2=sk.getContext('2d');sx2.fillStyle='#39425a';sx2.fillRect(0,0,32,128);
 for(let y=4;y<124;y+=8)for(let x=3;x<30;x+=7){sx2.fillStyle=Math.random()<.4?'#ffe9a8':'#2a3147';sx2.fillRect(x,y,3,4)}
 const smat=new T.MeshBasicMaterial({map:new T.CanvasTexture(sk)});
 for(let i=0;i<28;i++){const a=i/28*6.283,R2=50+Math.random()*10,h=14+Math.random()*26,w=7+Math.random()*6,b=new T.Mesh(new T.BoxGeometry(w,h,w),smat);b.position.set(Math.sin(a)*R2,h/2,Math.cos(a)*R2);b.rotation.y=a;sc.add(b)}
 const dc=[],dgeo=new T.CircleGeometry(.09,8),dmat=new T.MeshBasicMaterial({color:0x111111,transparent:true,opacity:.7,side:T.DoubleSide});
 const decal=h=>{if(!h.face)return;const n=h.face.normal.clone().transformDirection(h.object.matrixWorld),m=new T.Mesh(dgeo,dmat);m.position.copy(h.point).addScaledVector(n,.02);m.lookAt(h.point.clone().add(n));sc.add(m);dc.push(m);if(dc.length>50)sc.remove(dc.shift())};
 const BP=[[4,-8],[-4,10],[14,8],[-14,-14],[9,-20],[-22,-6]],barrels=[];
 const rmB=b=>{sc.remove(b.m);const i=blk.indexOf(b.m);if(i>=0)blk.splice(i,1);const j=obs.indexOf(b.o);if(j>=0)obs.splice(j,1)};
 const mkBarrels=()=>{barrels.forEach(rmB);barrels.length=0;BP.forEach(([x,z])=>{const m=new T.Mesh(new T.CylinderGeometry(.55,.55,1.2,14),mat(0xc0392b,.3,.5));m.position.set(x,.6,z);m.castShadow=true;m.userData.barrel=1;sc.add(m);blk.push(m);const o={x,z,hw:.55,hd:.55};obs.push(o);barrels.push({m,o})})};
 mkBarrels();
 const push=(p,rad)=>{obs.forEach(o=>{const dx=p.x-o.x,dz=p.z-o.z,ox=o.hw+rad-Math.abs(dx),oz=o.hd+rad-Math.abs(dz);if(ox>0&&oz>0){if(ox<oz)p.x+=Math.sign(dx||1)*ox;else p.z+=Math.sign(dz||1)*oz}})};
 let ac;const snd=(f,d,tp,v)=>{try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();const n=ac.currentTime,o=ac.createOscillator(),gn=ac.createGain();o.type=tp;o.frequency.setValueAtTime(f,n);o.frequency.exponentialRampToValueAtTime(Math.max(30,f*.3),n+d);gn.gain.setValueAtTime(v,n);gn.gain.exponentialRampToValueAtTime(.001,n+d);o.connect(gn);gn.connect(ac.destination);o.start();o.stop(n+d)}catch(e){}};
 const s0=stop;stop=()=>{s0();try{ac&&ac.close()}catch(e){}};
 cam.rotation.order='YXZ';sc.add(cam);
 const gun=new T.Group();gun.position.set(.28,-.26,-.6);cam.add(gun);
 const flash=new T.Mesh(new T.SphereGeometry(.07,8,6),new T.MeshBasicMaterial({color:0xffe08a}));flash.visible=false;gun.add(flash);
 const fL=new T.PointLight(0xffd27a,0,10);gun.add(fL);
 const buildGun=w=>{gun.children.filter(o=>o.userData.part).forEach(o=>gun.remove(o));
  const add=(a,b,c,x,y,z,col)=>{const o=new T.Mesh(new T.BoxGeometry(a,b,c),mat(col||0x2a2f3a,.5,.4));o.position.set(x,y,z);o.userData.part=1;gun.add(o)};
  add(.09,.11,w.len,0,0,-w.len/2);add(.035,.035,w.len*.6,0,.02,-w.len*1.3);add(.07,.16,.09,0,-.12,-.08);
  if(w.n==='Sniper')add(.06,.06,.25,0,.1,-.3,0x111111);
  if(w.n==='Fusil')add(.06,.14,.08,0,-.12,-.3,0x3a4150);
  flash.position.set(0,.02,-w.len*1.65);fL.position.copy(flash.position)};
 const WP=[{n:'Pistolet',dmg:28,rate:.26,mag:12,res:1e9,spr:.012,auto:0,rl:1.1,pel:1,len:.45,rec:.02,fo:70},
  {n:'Fusil',dmg:17,rate:.09,mag:30,res:90,spr:.03,auto:1,rl:1.7,pel:1,len:.8,rec:.012,fo:80},
  {n:'Pompe',dmg:13,rate:.75,mag:6,res:24,spr:.085,auto:0,rl:2.1,pel:8,len:.7,rec:.07,fo:18},
  {n:'Sniper',dmg:110,rate:1.05,mag:5,res:15,spr:0,auto:0,rl:2.3,pel:1,len:1.05,rec:.08,fo:1e9},
  {n:'Roquette',dmg:0,rate:1.1,mag:1,res:5,spr:0,auto:0,rl:2.2,pel:0,len:.9,rec:.09,fo:1e9,rk:1}];
 WP.forEach(w=>{w.r0=w.res});
 const TY={grunt:{hp:60,sp:3.2,col:0x4f6f4f,sc:1,rng:12,dmg:7,rate:1.4,pts:100},runner:{hp:38,sp:6.2,col:0xb8512f,sc:.95,rng:0,dmg:0,rate:0,pts:80},
  tank:{hp:240,sp:2.3,col:0x3b3f4a,sc:1.35,rng:14,dmg:12,rate:1.7,pts:300},boss:{hp:900,sp:2.6,col:0x7a1f2b,sc:1.9,rng:18,dmg:14,rate:.8,pts:1500},sniper:{hp:50,sp:2.4,col:0x2a3a5a,sc:1,rng:24,dmg:18,rate:2.6,pts:200}};
 const mkE=k=>{const ty=TY[k],gr=new T.Group(),cm=mat(ty.col,.1,.8),sk=mat(0xe2b48a,0,.8),dk=mat(0x22262e,.3,.6);gr.rotation.order='YXZ';
  const part=(w,h,d,m,x,y,z,hd)=>{const o=new T.Mesh(new T.BoxGeometry(w,h,d),m);o.position.set(x,y,z);o.castShadow=true;if(hd)o.userData.head=1;return o};
  gr.add(part(.7,.85,.4,cm,0,1.2,0));
  const hd=new T.Mesh(new T.SphereGeometry(.23,12,10),sk);hd.position.y=1.85;hd.castShadow=true;hd.userData.head=1;gr.add(hd);
  gr.add(part(.5,.16,.5,dk,0,2.02,0,1));
  const legs=[-.18,.18].map(x=>{const l=new T.Group();l.position.set(x,.8,0);l.add(part(.26,.8,.26,dk,0,-.4,0));gr.add(l);return l});
  const arms=[-1,1].map(s=>{const a=new T.Group();a.position.set(s*.47,1.55,0);a.add(part(.2,.7,.2,cm,0,-.3,0));a.rotation.x=ty.rng?-1.25:0;gr.add(a);return a});
  if(ty.rng)gr.add(part(.1,.12,.8,dk,.2,1.3,.5));
  const bg=new T.Mesh(new T.PlaneGeometry(1,.1),new T.MeshBasicMaterial({color:0x000000,transparent:true,opacity:.5}));bg.position.y=2.45;bg.raycast=()=>{};gr.add(bg);
  const fg=new T.Mesh(new T.PlaneGeometry(1,.1).translate(.5,0,0),new T.MeshBasicMaterial({color:0xe23b3b}));fg.position.set(-.5,2.45,.01);fg.raycast=()=>{};gr.add(fg);
  gr.scale.setScalar(ty.sc);
  gr.userData={ty,hp:ty.hp,max:ty.hp,legs,arms,fg,cm,cd:Math.random()*1.5,ph:Math.random()*6,fl:0,str:Math.random()<.5?1:-1};return gr};
 const pg=new T.SphereGeometry(.06,4,3),pm={s:new T.MeshBasicMaterial({color:0xffd060}),b:new T.MeshBasicMaterial({color:0xc42222})},ps=[],fx=[],gl=[],rk=[];
 const burst=(p,k,n)=>{if(ps.length>150)return;for(let i=0;i<n;i++){const m=new T.Mesh(pg,pm[k]);m.position.copy(p);sc.add(m);ps.push({m,v:new T.Vector3((Math.random()-.5)*4,Math.random()*3,(Math.random()-.5)*4),t:.45})}};
 const trs=[];const tracer=(a,b,col)=>{const l=new T.Line(new T.BufferGeometry().setFromPoints([a,b]),new T.LineBasicMaterial({color:col}));sc.add(l);trs.push({l,t:.07})};
 cv.insertAdjacentHTML('beforeend','<div class="sco"></div><div class="vg"></div><div class="ch"></div><div class="hm"></div><div class="cm"></div><div class="fh"><div>\u2764 <b id="hn">100</b><span class="hb"><i id="hf"></i></span></div><div id="am"></div></div><canvas class="rd" id="rd" width="80" height="80"></canvas>');
 const $=s=>cv.querySelector(s),vg=$('.vg'),sco=$('.sco'),ch=$('.ch'),hm=$('.hm'),cm=$('.cm'),hn=$('#hn'),hf=$('#hf'),am=$('#am'),rx=$('#rd').getContext('2d');
 const en=[],dying=[],pk=[],rc=new T.Raycaster(),P={x:0,z:0};
 let yaw=0,pitch=0,kick=0,gk=0,shake=0,hurt=0,hmT=0,fT=0,php=100,score=0,kills=0,wv=0,q=[],spT=0,inter=2.5,over=0,pw=1,cd=0,rt=0,pa=0,pb=0,pr=0,t=0,cmT=0,ks=0,kt=0,gn=3,gt=0,pg2=0,pv=0,ads=0,adsK=0,noh=0,best=+store('fps_s')||0;
 const say=(s,n)=>{cm.textContent=s;cmT=n};
 const setW=n=>{pw=n;rt=0;cd=.25;buildGun(WP[n]);snd(400,.05,'triangle',.08)};
 const reload=()=>{const w=WP[pw];if(rt>0||w.a>=w.mag||w.rs<=0)return;rt=w.rl;snd(500,.1,'triangle',.1)};
 const hurtP=a=>{if(over)return;noh=0;php=Math.max(0,php-a);hurt=Math.min(1,hurt+a*.04);shake=Math.min(1,shake+a*.03);
  if(php<=0){over=.001;say('\u00c9limin\u00e9 \u00b7 Score '+score+' \u00b7 Tir pour rejouer',999);if(score>best){best=score;store('fps_s',best);info('Record : '+best+' pts')}}};
 const drop=p=>{const x=Math.random();if(x>.45)return;const h=x<.2,m=new T.Mesh(new T.BoxGeometry(.5,.5,.5),new T.MeshStandardMaterial({color:h?0x35d36b:0xffc233,emissive:h?0x0d5a28:0x6a4a00}));m.position.set(p.x,.6,p.z);m.castShadow=true;sc.add(m);pk.push({m,h,t:18})};
 const spawn=k=>{const gr=mkE(k);let x,z,n=0;do{const a=Math.random()*6.283;x=Math.sin(a)*26;z=Math.cos(a)*26;n++}while(n<12&&Math.hypot(x-P.x,z-P.z)<16);gr.position.set(cl(x,-27,27),0,cl(z,-27,27));sc.add(gr);en.push(gr)};
 const kill=(o,head)=>{en.splice(en.indexOf(o),1);dying.push({g:o,t:0});score+=o.userData.ty.pts+(head?50:0);kills++;ks=kt>0?ks+1:1;kt=3;if(ks>=2){score+=ks*25;say(ks>4?'S\u00e9rie x'+ks+' !':['','','Double !','Triple !','Quadruple !'][ks],1)}drop(o.position);snd(180,.2,'square',.12);if(head)say('Headshot !',.8)};
 const hitE=(o,d,head,pt)=>{const u=o.userData;u.hp-=d;u.fl=.1;burst(pt,'b',head?6:3);hmT=.12;hm.style.color=head?'#ffd24a':'#fff';snd(head?1300:900,.05,'square',.08);if(u.hp<=0)kill(o,head)};
 const boom=(p,rad,dmg)=>{burst(p,'s',26);burst(p,'b',2);snd(90,.5,'sawtooth',.3);
  const rg=new T.Mesh(new T.SphereGeometry(1,12,10),new T.MeshBasicMaterial({color:0xffa030,transparent:true,opacity:.7}));rg.position.copy(p);sc.add(rg);fx.push({m:rg,t:.35,rad});
  en.slice().forEach(e=>{const d=Math.hypot(e.position.x-p.x,e.position.z-p.z);if(d<rad)hitE(e,dmg*(1-d/(rad+1)),false,new T.Vector3(e.position.x,1.2,e.position.z))});
  const dp=Math.hypot(P.x-p.x,P.z-p.z);if(dp<rad)hurtP(dmg*.35*(1-dp/(rad+1)));shake=Math.min(1,shake+Math.max(0,1-dp/20));
  barrels.forEach(b=>{if(b.fuse===undefined&&Math.hypot(b.m.position.x-p.x,b.m.position.z-p.z)<rad)b.fuse=.25})};
 const boomB=o=>{const b=barrels.find(x=>x.m===o);if(!b)return;barrels.splice(barrels.indexOf(b),1);rmB(b);boom(o.position.clone(),7,170)};
 const throwG=()=>{if(gn<=0||gt>0||over)return;gn--;gt=.8;const d=new T.Vector3(0,0,-1).applyQuaternion(cam.quaternion),m=new T.Mesh(new T.SphereGeometry(.14,8,6),mat(0x2f3a2f,.4,.5));m.position.set(P.x,1.5,P.z).addScaledVector(d,.6);m.castShadow=true;sc.add(m);gl.push({m,v:d.multiplyScalar(15).add(new T.Vector3(0,4.5,0)),t:1.7});snd(300,.1,'triangle',.1)};
 const launch=mp=>{const d=new T.Vector3(0,0,-1).applyQuaternion(cam.quaternion),m=new T.Mesh(new T.BoxGeometry(.14,.14,.55),mat(0x888f99,.5,.4));m.position.copy(mp);m.lookAt(mp.clone().add(d));sc.add(m);rk.push({m,v:d.multiplyScalar(42),t:3});snd(150,.3,'sawtooth',.2)};
 const fire=mv=>{const w=WP[pw];if(rt>0||cd>0)return;if(w.a<=0){reload();return}
  w.a--;cd=w.rate;kick+=w.rec*.6;pitch=cl(pitch+w.rec*.4,-1.2,1.2);yaw+=(Math.random()-.5)*w.rec*.5;gk=.06;fT=.05;snd(260+pw*60,.13,'sawtooth',.14);
  cam.updateMatrixWorld(true);const mp=gun.localToWorld(flash.position.clone()),sp=(w.spr+(mv>.5?.012:0))*(ads?.4:1);if(w.rk){launch(mp);if(w.a<=0)reload();return}
  for(let p=0;p<w.pel;p++){rc.setFromCamera(new T.Vector2((Math.random()-.5)*2*sp,(Math.random()-.5)*2*sp),cam);
   const hs=rc.intersectObjects(en.concat(blk),true);if(!hs.length)continue;const h=hs[0];let o=h.object;while(o.parent!==sc)o=o.parent;
   tracer(mp,h.point,0xffe9a0);
   if(o.userData.hp!==undefined){const hd=!!h.object.userData.head;hitE(o,w.dmg*cl(1.15-h.distance/w.fo,.25,1)*(hd?2.5:1),hd,h.point)}else if(o.userData.barrel)boomB(o);else{burst(h.point,'s',3);decal(h)}}
  if(w.a<=0)reload()};
 const efire=(e,d)=>{const ty=e.userData.ty,from=new T.Vector3(e.position.x,1.4*ty.sc,e.position.z),eye=new T.Vector3(P.x,1.5,P.z),dir=eye.clone().sub(from).normalize();
  rc.set(from,dir);rc.far=d;const bl=rc.intersectObjects(blk,true).length>0;rc.far=Infinity;if(bl)return;
  const hit=Math.random()<cl(.6-d*.016,.12,.6);
  tracer(from,hit?eye:eye.clone().add(new T.Vector3((Math.random()-.5)*4,(Math.random()-.5)*2,(Math.random()-.5)*4)),0xff7a4a);snd(220,.08,'sawtooth',.05);
  if(hit){hurtP(ty.dmg*(1+wv*.04));snd(120,.2,'sawtooth',.2)}};
 const nextWave=()=>{wv++;q=[];const n=Math.min(26,4+wv*2);for(let i=0;i<n;i++){let k='grunt';if(wv>=2&&Math.random()<Math.min(.4,.12+wv*.04))k='runner';if(wv>=4&&Math.random()<Math.min(.3,.05*wv))k='tank';if(wv>=6&&Math.random()<.12)k='sniper';q.push(k)}if(wv%5===0)q.push('boss');say('Vague '+wv+(wv%5===0?' \u00b7 BOSS':''),2.2)};
 const reset=()=>{en.concat(dying.map(d=>d.g)).forEach(e=>sc.remove(e));en.length=0;dying.length=0;pk.forEach(p=>sc.remove(p.m));pk.length=0;
  wv=0;q=[];score=0;kills=0;php=100;over=0;gn=3;ks=0;noh=0;ads=0;adsK=0;gl.forEach(o=>sc.remove(o.m));gl.length=0;rk.forEach(o=>sc.remove(o.m));rk.length=0;dc.forEach(m=>sc.remove(m));dc.length=0;mkBarrels();P.x=P.z=0;yaw=pitch=0;WP.forEach(w=>{w.a=w.mag;w.rs=w.r0});rt=0;inter=2.5;say('Pr\u00e9pare-toi\u2026',2);setW(1)};
 const cvs=r.domElement;let lid=null,lx=0,ly=0;
 cvs.onpointerdown=e=>{lid=e.pointerId;cvs.setPointerCapture(lid);lx=e.clientX;ly=e.clientY};
 cvs.onpointermove=e=>{if(e.pointerId===lid){const sn=cam.fov/65;yaw-=(e.clientX-lx)*.006*sn;pitch=cl(pitch-(e.clientY-ly)*.006*sn,-1.2,1.2);lx=e.clientX;ly=e.clientY}};
 cvs.onpointerup=cvs.onpointercancel=()=>{lid=null};
 info(best?'Record : '+best+' pts':'Glisse pour viser');
 reset();
 g.run((dt,i)=>{
  t+=dt;const mv=Math.hypot(i.x,i.y);
  if(over>0){over+=dt;if(i.a&&over>1.2)reset()}
  else{
   const spd=((mv>.92||g.k.shift)?8.2:5.8)*(ads?.6:1);
   P.x+=(-Math.sin(yaw)*i.y+Math.cos(yaw)*i.x)*spd*dt;P.z+=(-Math.cos(yaw)*i.y-Math.sin(yaw)*i.x)*spd*dt;
   push(P,.5);P.x=cl(P.x,-28.6,28.6);P.z=cl(P.z,-28.6,28.6);
   const sw=!!(g.b.Arme||g.k.e);if(sw&&!pb)setW((pw+1)%5);pb=sw;
   [1,2,3,4,5].forEach(n=>{if(g.k[''+n]&&pw!==n-1)setW(n-1)});
   const rl=!!(g.b.Rech||g.k.r);if(rl&&!pr)reload();pr=rl;const gb=!!(g.b.Gren||g.k.g);if(gb&&!pg2)throwG();pg2=gb;const vb=!!(g.b['Vis\u00e9e']||g.k.v);if(vb&&!pv)ads=1-ads;pv=vb;
   cd-=dt;const w=WP[pw];
   if(rt>0){rt-=dt;if(rt<=0){const k=Math.min(w.mag-w.a,w.rs);w.a+=k;w.rs-=k}}
   if(i.a&&(w.auto||!pa))fire(mv);pa=i.a;
   if(inter>0){inter-=dt;if(inter<=0)nextWave()}
   else{
    spT-=dt;if(q.length&&en.length<10&&spT<=0){spawn(q.shift());spT=Math.max(.5,1.6-wv*.06)}
    if(!q.length&&!en.length){inter=4;score+=wv*100;php=Math.min(100,php+25);gn=Math.min(5,gn+1);WP.forEach(x=>{if(x.rs<1e8)x.rs=Math.min(x.r0*2,x.rs+Math.ceil(x.mag/2))});say('Vague termin\u00e9e ! +'+wv*100,2.5)}
   }
   en.forEach(e=>{const u=e.userData,ty=u.ty,p=e.position,dx=P.x-p.x,dz=P.z-p.z,d=Math.hypot(dx,dz)||1;let mx=0,mz=0;
    e.rotation.y=Math.atan2(dx,dz);
    if(ty.rng){if(d>ty.rng+2){mx=dx/d;mz=dz/d}else if(d<ty.rng-4){mx=-dx/d*.6;mz=-dz/d*.6}mx+=dz/d*u.str*.45;mz+=-dx/d*u.str*.45}
    else if(d>1.3){mx=dx/d;mz=dz/d}
    p.x+=mx*ty.sp*dt;p.z+=mz*ty.sp*dt;push(p,.5*ty.sc);
    en.forEach(o=>{if(o!==e){const ox=p.x-o.position.x,oz=p.z-o.position.z,dd=Math.hypot(ox,oz);if(dd<1.1&&dd>.01){p.x+=ox/dd*(1.1-dd)*.5;p.z+=oz/dd*(1.1-dd)*.5}}});
    p.x=cl(p.x,-28.8,28.8);p.z=cl(p.z,-28.8,28.8);
    if(Math.hypot(mx,mz)>.1)u.ph+=dt*ty.sp*2.2;
    u.legs[0].rotation.x=Math.sin(u.ph)*.7;u.legs[1].rotation.x=-Math.sin(u.ph)*.7;
    if(!ty.rng){u.arms[0].rotation.x=-Math.sin(u.ph)*.8;u.arms[1].rotation.x=Math.sin(u.ph)*.8}
    u.cd-=dt;
    if(ty.rng){if(u.cd<=0&&d<30){u.cd=ty.rate*(.8+Math.random()*.5);efire(e,d)}}
    else if(d<1.7){hurtP((16+wv)*dt)}
    u.fl-=dt;u.cm.emissive.setHex(u.fl>0?0xff2222:0);u.fg.scale.x=Math.max(.001,u.hp/u.max);
   });
   pk.forEach((k,j)=>{k.t-=dt;k.m.rotation.y+=dt*2;k.m.position.y=.6+Math.sin(t*3+j)*.1;
    if(Math.hypot(k.m.position.x-P.x,k.m.position.z-P.z)<1.6&&(!k.h||php<100)){
     if(k.h)php=Math.min(100,php+30);else WP.forEach(x=>{if(x.rs<1e8)x.rs=Math.min(x.r0*2,x.rs+x.mag)});
     snd(900,.15,'sine',.1);k.t=0}
    if(k.t<=0)sc.remove(k.m)});
   for(let j=pk.length-1;j>=0;j--)if(pk[j].t<=0)pk.splice(j,1);
  }
  kt-=dt;gt-=dt;noh+=dt;if(noh>6&&php<100&&!over)php=Math.min(100,php+6*dt);
  for(let j=gl.length-1;j>=0;j--){const o=gl[j],p=o.m.position;o.v.y-=20*dt;p.addScaledVector(o.v,dt);
   if(p.y<.14){p.y=.14;o.v.y*=-.4;o.v.x*=.7;o.v.z*=.7}
   if(Math.abs(p.x)>29){p.x=Math.sign(p.x)*29;o.v.x*=-.5}if(Math.abs(p.z)>29){p.z=Math.sign(p.z)*29;o.v.z*=-.5}
   push(p,.14);o.t-=dt;if(o.t<=0){boom(p.clone(),7,160);sc.remove(o.m);gl.splice(j,1)}}
  for(let j=rk.length-1;j>=0;j--){const o=rk[j],p=o.m.position;p.addScaledVector(o.v,dt);o.t-=dt;
   let hit=o.t<=0||p.y<.2||Math.abs(p.x)>29.5||Math.abs(p.z)>29.5||p.y>8;
   if(!hit)hit=obs.some(b=>Math.abs(p.x-b.x)<b.hw+.15&&Math.abs(p.z-b.z)<b.hd+.15&&p.y<3.2);
   if(!hit)hit=en.some(e=>Math.hypot(e.position.x-p.x,e.position.z-p.z)<1.1&&p.y<2.4);
   if(hit){boom(p.clone(),7,160);sc.remove(o.m);rk.splice(j,1)}else if(Math.random()<.6)burst(p,'s',1)}
  for(let j=fx.length-1;j>=0;j--){const o=fx[j];o.t-=dt;const k=1-o.t/.35;o.m.scale.setScalar(Math.max(.1,o.rad*k));o.m.material.opacity=.7*(1-k);if(o.t<=0){sc.remove(o.m);fx.splice(j,1)}}
  barrels.slice().forEach(b=>{if(b.fuse!==undefined){b.fuse-=dt;if(b.fuse<=0)boomB(b.m)}});
  adsK+=(ads-adsK)*Math.min(1,12*dt);
  const tf=65-adsK*(pw===3?43:14);if(Math.abs(cam.fov-tf)>.05){cam.fov=tf;cam.updateProjectionMatrix()}
  const sn=pw===3&&adsK>.8;sco.style.display=sn?'block':'none';gun.visible=!sn;ch.style.display=sn?'none':'block';
  dying.forEach(d=>{d.t+=dt;d.g.rotation.x=-Math.min(1.5,d.t*5);if(d.t>1.2)d.g.position.y-=dt*.6;if(d.t>2.2)sc.remove(d.g)});
  while(dying.length&&dying[0].t>2.2)dying.shift();
  for(let j=ps.length-1;j>=0;j--){const p=ps[j];p.v.y-=12*dt;p.m.position.addScaledVector(p.v,dt);p.t-=dt;if(p.t<=0){sc.remove(p.m);ps.splice(j,1)}}
  for(let j=trs.length-1;j>=0;j--){const x=trs[j];x.t-=dt;if(x.t<=0){sc.remove(x.l);x.l.geometry.dispose();trs.splice(j,1)}}
  shake*=1-5*dt;hurt*=1-2.2*dt;kick*=1-9*dt;gk*=1-14*dt;fT-=dt;hmT-=dt;cmT-=dt;if(cmT<=0&&!over)cm.textContent='';
  const w=WP[pw];
  cam.position.set(P.x,1.6+Math.sin(t*10)*.03*Math.min(1,mv),P.z);
  cam.rotation.set(pitch+kick+(Math.random()-.5)*shake*.05,yaw+(Math.random()-.5)*shake*.05,0);
  gun.position.set(.28*(1-adsK)+Math.sin(t*5)*.004*mv,-.26+.07*adsK+Math.abs(Math.sin(t*10))*.01*mv,-.6+gk*2);
  gun.rotation.x=rt>0?-.7*Math.sin(Math.PI*(1-rt/w.rl)):gk*3;
  flash.visible=fT>0;fL.intensity=fT>0?2:0;
  const cs=16+w.spr*300+mv*10+Math.abs(kick)*200;ch.style.width=ch.style.height=cs+'px';ch.style.margin=(-cs/2)+'px 0 0 '+(-cs/2)+'px';
  vg.style.opacity=hurt;hm.style.opacity=hmT>0?1:0;
  hud.textContent='Vague '+wv+' \u00b7 Score '+score+(en.length+q.length?' \u00b7 Reste '+(en.length+q.length):'');
  hn.textContent=Math.ceil(php);hf.style.width=php+'%';
  am.textContent='💣'+gn+' \u00b7 '+w.n+' '+w.a+'/'+(w.rs>1e8?'\u221e':w.rs)+(rt>0?' \u27f3':'');
  rx.clearRect(0,0,80,80);rx.fillStyle='#5ee08a';rx.fillRect(38,38,4,4);
  en.forEach(e=>{const dx=e.position.x-P.x,dz=e.position.z-P.z,sx=dx*Math.cos(yaw)-dz*Math.sin(yaw),sy=-dx*Math.sin(yaw)-dz*Math.cos(yaw);
   if(Math.hypot(sx,sy)<30){rx.fillStyle=e.userData.ty.rng?'#ff6a3d':'#ffd24a';rx.fillRect(40+sx*1.3-2,40-sy*1.3-2,4,4)}});
 });
}


tir(document.getElementById('app'),()=>{});
</script>
</body>
</html>
