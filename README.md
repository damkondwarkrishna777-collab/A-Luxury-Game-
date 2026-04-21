# A-Luxury-Game-
A luxury game with extra effect and smooth edition using html and css
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DODGER — ULTRA LUXURY</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
<style>
* { margin:0; padding:0; box-sizing:border-box; }
body {
  background:#000;
  display:flex; flex-direction:column;
  align-items:center; justify-content:center;
  min-height:100vh; overflow:hidden;
  font-family:'Orbitron',monospace;
}
#c { display:block; cursor:none; touch-action:none; }
.tag {
  color:#ffd70044; font-size:8px; letter-spacing:5px;
  margin-top:8px; text-transform:uppercase;
}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div class="tag">✦ Ultra Luxury Edition ✦</div>
<script>
// ─────────────────────────────────────────────
//  CANVAS
// ─────────────────────────────────────────────
const canvas = document.getElementById('c');
const ctx    = canvas.getContext('2d');
const W = canvas.width  = 700;
const H = canvas.height = 500;

// ─────────────────────────────────────────────
//  UTILITIES
// ─────────────────────────────────────────────
const rng    = (a,b) => Math.random()*(b-a)+a;
const rngInt = (a,b) => Math.floor(rng(a,b+1));
const clamp  = (v,a,b) => Math.max(a,Math.min(b,v));
const dist   = (x1,y1,x2,y2) => Math.hypot(x2-x1,y2-y1);

function roundRect(x,y,w,h,r){
  ctx.beginPath();
  ctx.moveTo(x+r,y);
  ctx.lineTo(x+w-r,y); ctx.quadraticCurveTo(x+w,y,x+w,y+r);
  ctx.lineTo(x+w,y+h-r); ctx.quadraticCurveTo(x+w,y+h,x+w-r,y+h);
  ctx.lineTo(x+r,y+h); ctx.quadraticCurveTo(x,y+h,x,y+h-r);
  ctx.lineTo(x,y+r); ctx.quadraticCurveTo(x,y,x+r,y);
  ctx.closePath();
}

// ─────────────────────────────────────────────
//  AUDIO
// ─────────────────────────────────────────────
let AC = null;
function getAC(){
  if(!AC) AC = new (window.AudioContext||window.webkitAudioContext)();
  return AC;
}
function tone(freq,type,dur,vol=0.25,delay=0){
  try{
    const ac=getAC(), o=ac.createOscillator(), g=ac.createGain();
    o.connect(g); g.connect(ac.destination);
    o.type=type; o.frequency.value=freq;
    const t=ac.currentTime+delay;
    g.gain.setValueAtTime(vol,t);
    g.gain.exponentialRampToValueAtTime(0.001,t+dur);
    o.start(t); o.stop(t+dur);
  }catch(e){}
}
function noise(dur,vol=0.3,freq=300){
  try{
    const ac=getAC();
    const buf=ac.createBuffer(1,ac.sampleRate*dur,ac.sampleRate);
    const d=buf.getChannelData(0);
    for(let i=0;i<d.length;i++) d[i]=Math.random()*2-1;
    const src=ac.createBufferSource();
    const g=ac.createGain(); const f=ac.createBiquadFilter();
    f.type='bandpass'; f.frequency.value=freq;
    src.buffer=buf; src.connect(f); f.connect(g); g.connect(ac.destination);
    g.gain.setValueAtTime(vol,ac.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001,ac.currentTime+dur);
    src.start(); src.stop(ac.currentTime+dur);
  }catch(e){}
}
const SFX={
  hit(){noise(0.25,0.4,200); tone(120,'sawtooth',0.2,0.2);},
  explode(){noise(0.5,0.5,150); tone(80,'sawtooth',0.35,0.25);},
  powerup(){[440,554,659,880].forEach((f,i)=>tone(f,'sine',0.18,0.2,i*0.07));},
  levelup(){[523,659,784,1047].forEach((f,i)=>tone(f,'triangle',0.22,0.22,i*0.09));},
  gameover(){[400,300,200,100].forEach((f,i)=>tone(f,'sawtooth',0.35,0.3,i*0.18));},
  combo(n){tone(300+n*60,'sine',0.15,0.18);},
  dodge(){tone(700,'sine',0.06,0.1); tone(900,'sine',0.06,0.08,0.06);},
};

// ─────────────────────────────────────────────
//  PARTICLES
// ─────────────────────────────────────────────
let particles=[];
function spawnP(x,y,color,count,o={}){
  for(let i=0;i<count;i++){
    const ang = o.ring ? (i/count)*Math.PI*2 : (o.ang!==undefined ? o.ang+rng(-0.4,0.4) : rng(0,Math.PI*2));
    const spd = o.ring ? rng(2,6) : (o.spd||rng(1.5,7));
    particles.push({
      x,y, vx:Math.cos(ang)*spd, vy:Math.sin(ang)*spd-(o.up?rng(0.5,2):0),
      life:1, decay:o.decay||rng(0.025,0.055),
      size:o.size||rng(2.5,7), color, glow:o.glow||false, circle:o.circle||false,
    });
  }
}
function boom(x,y,c1,c2){
  spawnP(x,y,c1,22,{spd:rng(3,9),glow:true,size:rng(3,8),decay:rng(0.03,0.06)});
  spawnP(x,y,'#ffffff',12,{spd:rng(5,13),size:rng(1,3),decay:0.06});
  spawnP(x,y,c2,10,{spd:rng(1.5,4.5),size:rng(4,10),decay:0.02});
  spawnP(x,y,c1,14,{ring:true,circle:true,glow:true,size:4,decay:0.04});
}
function updateP(){
  particles=particles.filter(p=>p.life>0);
  particles.forEach(p=>{
    p.x+=p.vx; p.y+=p.vy; p.vy+=0.09;
    p.life-=p.decay; p.size*=0.975;
  });
}
function drawP(){
  particles.forEach(p=>{
    ctx.save();
    ctx.globalAlpha=Math.max(0,p.life);
    if(p.glow){ctx.shadowColor=p.color; ctx.shadowBlur=12;}
    ctx.fillStyle=p.color;
    if(p.circle){
      ctx.beginPath(); ctx.arc(p.x,p.y,p.size/2,0,Math.PI*2); ctx.fill();
    } else {
      ctx.fillRect(p.x-p.size/2,p.y-p.size/2,p.size,p.size);
    }
    ctx.restore();
  });
}

// ─────────────────────────────────────────────
//  STARS
// ─────────────────────────────────────────────
const STARS=[];
function initStars(){
  for(let i=0;i<220;i++){
    STARS.push({
      x:rng(0,W), y:rng(0,H),
      sz:rng(0.3,2.4), spd:rng(0.15,1.8),
      bright:rng(0.3,1), tw:rng(0,Math.PI*2), tws:rng(0.02,0.09),
      col:['#ffffff','#aae0ff','#ffd700','#ffccff','#ccffff'][rngInt(0,4)],
    });
  }
}
function drawStars(){
  STARS.forEach(s=>{
    s.y+=s.spd*(GS.playing?1:0.25);
    if(s.y>H){s.y=-2; s.x=rng(0,W);}
    s.tw+=s.tws;
    const a=s.bright*(0.65+0.35*Math.sin(s.tw));
    ctx.save(); ctx.globalAlpha=a;
    ctx.fillStyle=s.col;
    if(s.sz>1.4){ctx.shadowColor=s.col; ctx.shadowBlur=4;}
    ctx.beginPath(); ctx.arc(s.x,s.y,s.sz,0,Math.PI*2); ctx.fill();
    ctx.restore();
  });
}

// ─────────────────────────────────────────────
//  NEBULA
// ─────────────────────────────────────────────
const NEBULAS=[
  {x:W*0.15,y:H*0.25,r:200,c:'rgba(70,0,140,'},
  {x:W*0.82,y:H*0.65,r:170,c:'rgba(0,50,140,'},
  {x:W*0.52,y:H*0.05,r:220,c:'rgba(0,90,110,'},
  {x:W*0.35,y:H*0.85,r:140,c:'rgba(80,0,60,'},
];
function drawNebula(){
  ctx.save();
  NEBULAS.forEach(n=>{
    const g=ctx.createRadialGradient(n.x,n.y,0,n.x,n.y,n.r);
    g.addColorStop(0,n.c+'0.14)');
    g.addColorStop(1,n.c+'0)');
    ctx.fillStyle=g; ctx.fillRect(0,0,W,H);
  });
  ctx.restore();
}

// ─────────────────────────────────────────────
//  SCREEN SHAKE
// ─────────────────────────────────────────────
let SH={x:0,y:0,mag:0,dur:0};
function shake(mag,dur){SH.mag=Math.max(SH.mag,mag); SH.dur=Math.max(SH.dur,dur);}
function updateShake(){
  if(SH.dur>0){
    SH.x=rng(-1,1)*SH.mag; SH.y=rng(-1,1)*SH.mag;
    SH.dur--; SH.mag*=0.88;
  } else {SH.x=0;SH.y=0;SH.mag=0;}
}

// ─────────────────────────────────────────────
//  FLOATING TEXTS
// ─────────────────────────────────────────────
let FTEXTS=[];
function ftext(x,y,text,color,size=15){
  FTEXTS.push({x,y,text,color,size,life:1,vy:-1.4});
}
function updateFT(){
  FTEXTS=FTEXTS.filter(t=>t.life>0);
  FTEXTS.forEach(t=>{t.y+=t.vy; t.life-=0.022;});
}
function drawFT(){
  FTEXTS.forEach(t=>{
    ctx.save();
    ctx.globalAlpha=t.life;
    ctx.fillStyle=t.color; ctx.shadowColor=t.color; ctx.shadowBlur=14;
    ctx.font=`900 ${t.size}px 'Orbitron',monospace`;
    ctx.textAlign='center'; ctx.textBaseline='middle';
    ctx.fillText(t.text,t.x,t.y);
    ctx.restore();
  });
}

// ─────────────────────────────────────────────
//  PLAYER
// ─────────────────────────────────────────────
const P={
  x:W/2-22, y:H-85, w:44, h:44, speed:5.5,
  shieldT:0, trail:[],
};
function resetPlayer(){
  P.x=W/2-22; P.y=H-85; P.shieldT=0; P.trail=[];
}
function drawPlayer(){
  const cx=P.x+P.w/2, cy=P.y+P.h/2;
  // Engine trail
  P.trail.unshift({x:cx,y:P.y+P.h});
  if(P.trail.length>22) P.trail.pop();
  P.trail.forEach((t,i)=>{
    const a=0.55*(1-i/P.trail.length);
    const s=10*(1-i/P.trail.length);
    ctx.save(); ctx.globalAlpha=a;
    const g=ctx.createRadialGradient(t.x,t.y+i*2.2,0,t.x,t.y+i*2.2,s);
    g.addColorStop(0,'#ffe060'); g.addColorStop(0.45,'#ff6600'); g.addColorStop(1,'transparent');
    ctx.fillStyle=g;
    ctx.beginPath(); ctx.arc(t.x,t.y+i*2.2,s,0,Math.PI*2); ctx.fill();
    ctx.restore();
  });

  // Shield ring
  if(P.shieldT>0){
    const pa=0.35+0.25*Math.sin(Date.now()*0.012);
    ctx.save();
    ctx.globalAlpha=pa;
    ctx.strokeStyle='#ffd700'; ctx.shadowColor='#ffd700'; ctx.shadowBlur=22; ctx.lineWidth=3;
    ctx.beginPath(); ctx.arc(cx,cy,36,0,Math.PI*2); ctx.stroke();
    ctx.globalAlpha=pa*0.18;
    ctx.fillStyle='#ffd700';
    ctx.beginPath(); ctx.arc(cx,cy,36,0,Math.PI*2); ctx.fill();
    ctx.restore();
  }

  ctx.save();
  ctx.shadowColor='#00f5ff'; ctx.shadowBlur=28;
  // Main hull
  ctx.fillStyle='#00c8dd';
  ctx.beginPath();
  ctx.moveTo(cx, P.y);
  ctx.lineTo(P.x+P.w, P.y+P.h*0.72);
  ctx.lineTo(P.x+P.w*0.66, P.y+P.h*0.58);
  ctx.lineTo(cx, P.y+P.h);
  ctx.lineTo(P.x+P.w*0.34, P.y+P.h*0.58);
  ctx.lineTo(P.x, P.y+P.h*0.72);
  ctx.closePath(); ctx.fill();

  // Wing accents
  ctx.fillStyle='#ffd700'; ctx.shadowColor='#ffd700'; ctx.shadowBlur=8;
  ctx.beginPath();
  ctx.moveTo(P.x+P.w, P.y+P.h*0.72);
  ctx.lineTo(P.x+P.w*0.78, P.y+P.h*0.6);
  ctx.lineTo(P.x+P.w*0.66, P.y+P.h*0.58);
  ctx.closePath(); ctx.fill();
  ctx.beginPath();
  ctx.moveTo(P.x, P.y+P.h*0.72);
  ctx.lineTo(P.x+P.w*0.22, P.y+P.h*0.6);
  ctx.lineTo(P.x+P.w*0.34, P.y+P.h*0.58);
  ctx.closePath(); ctx.fill();

  // Cockpit
  const cg=ctx.createRadialGradient(cx,P.y+P.h*0.28,1,cx,P.y+P.h*0.28,9);
  cg.addColorStop(0,'#ffffff'); cg.addColorStop(0.4,'#aaeeff'); cg.addColorStop(1,'#0088cc');
  ctx.fillStyle=cg; ctx.shadowColor='#aaeeff'; ctx.shadowBlur=16;
  ctx.beginPath(); ctx.arc(cx,P.y+P.h*0.28,9,0,Math.PI*2); ctx.fill();

  // Center spine
  ctx.fillStyle='rgba(0,245,255,0.5)'; ctx.shadowBlur=4;
  ctx.fillRect(cx-1,P.y+8,2,P.h*0.45);

  ctx.restore();

  // Engine glow
  const eg=ctx.createRadialGradient(cx,P.y+P.h,0,cx,P.y+P.h,14);
  eg.addColorStop(0,'rgba(255,210,0,0.95)');
  eg.addColorStop(0.5,'rgba(255,100,0,0.5)');
  eg.addColorStop(1,'transparent');
  ctx.fillStyle=eg;
  ctx.beginPath(); ctx.arc(cx,P.y+P.h,13+3*Math.sin(Date.now()*0.025),0,Math.PI*2); ctx.fill();
}

// ─────────────────────────────────────────────
//  ENEMY TYPES
// ─────────────────────────────────────────────
const ETYPES=[
  { // 0 — Standard (red)
    w:46,h:46, baseSpd:4, col:'#ff1744', acc:'#ff8a00', pts:1,
    draw(e){
      const cx=e.x+e.w/2, cy=e.y+e.h/2, s=e.w/2-3;
      ctx.save(); ctx.translate(cx,cy); ctx.rotate(e.ang);
      ctx.shadowColor='#ff1744'; ctx.shadowBlur=18;
      ctx.fillStyle='#cc0022';
      ctx.fillRect(-s,-s,s*2,s*2);
      ctx.fillStyle='#ff1744';
      ctx.fillRect(-s+3,-s+3,s*2-6,s*2-6);
      ctx.fillStyle='#ff8a00'; ctx.shadowBlur=6;
      ctx.fillRect(-s+5,-s+5,s*2-10,8);
      ctx.fillRect(-s+5,s-13,s*2-10,8);
      ctx.fillStyle='rgba(255,255,255,0.6)';
      ctx.fillRect(-7,-7,14,14);
      ctx.restore();
    }
  },
  { // 1 — Fast (orange diamond)
    w:36,h:36, baseSpd:8, col:'#ff6d00', acc:'#ffea00', pts:2,
    draw(e){
      const cx=e.x+e.w/2, cy=e.y+e.h/2, s=e.w/2;
      ctx.save(); ctx.translate(cx,cy); ctx.rotate(e.ang);
      ctx.shadowColor='#ff6d00'; ctx.shadowBlur=22;
      ctx.fillStyle='#ff6d00';
      ctx.beginPath();
      ctx.moveTo(0,-s); ctx.lineTo(s,0); ctx.lineTo(0,s); ctx.lineTo(-s,0);
      ctx.closePath(); ctx.fill();
      ctx.fillStyle='#ffea00'; ctx.shadowColor='#ffea00'; ctx.shadowBlur=10;
      ctx.beginPath(); ctx.arc(0,0,s*0.38,0,Math.PI*2); ctx.fill();
      ctx.restore();
    }
  },
  { // 2 — Heavy (purple cross)
    w:58,h:58, baseSpd:2.4, col:'#aa00ff', acc:'#ea80fc', pts:3,
    draw(e){
      const cx=e.x+e.w/2, cy=e.y+e.h/2, s=e.w/2, t=16;
      ctx.save(); ctx.translate(cx,cy); ctx.rotate(e.ang);
      ctx.shadowColor='#aa00ff'; ctx.shadowBlur=28;
      ctx.fillStyle='#7700cc';
      ctx.fillRect(-t/2,-s,t,s*2); ctx.fillRect(-s,-t/2,s*2,t);
      ctx.fillStyle='#aa00ff';
      ctx.fillRect(-t/2+2,-s+2,t-4,s*2-4); ctx.fillRect(-s+2,-t/2+2,s*2-4,t-4);
      ctx.fillStyle='#ea80fc'; ctx.shadowColor='#ea80fc'; ctx.shadowBlur=14;
      ctx.beginPath(); ctx.arc(0,0,11,0,Math.PI*2); ctx.fill();
      ctx.restore();
    }
  },
];

// ─────────────────────────────────────────────
//  ENEMIES
// ─────────────────────────────────────────────
let enemies=[];
function spawnEnemy(){
  let ti=0;
  if(GS.score>=12) ti=rngInt(0,1);
  if(GS.score>=30) ti=rngInt(0,2);
  const T=ETYPES[ti];
  const spdMult=1+(GS.level-1)*0.18;
  enemies.push({
    x:rng(0,W-T.w), y:-T.h-rng(0,120),
    w:T.w, h:T.h, type:ti,
    spd:T.baseSpd*spdMult+rng(-0.6,0.6),
    ang:0, angSpd:rng(-0.04,0.04),
    zigzag:ti===1, zt:rng(0,Math.PI*2), zamp:rng(1.2,3.5),
    closeDodge:false,
  });
}
function updateEnemies(){
  const maxE=Math.min(1+Math.floor(GS.level/2),5);
  if(enemies.length<maxE && Math.random()<0.022+GS.level*0.004) spawnEnemy();

  enemies=enemies.filter(e=>{
    const T=ETYPES[e.type];
    e.y+=e.spd; e.ang+=e.angSpd;
    if(e.zigzag){e.zt+=0.055; e.x=clamp(e.x+Math.sin(e.zt)*e.zamp,0,W-e.w);}

    // Track close dodge
    const px=P.x+P.w/2, py=P.y+P.h/2, ex=e.x+e.w/2, ey=e.y+e.h/2;
    const d=dist(px,py,ex,ey);
    if(d<85&&d>42) e.closeDodge=true;

    if(e.y>H+e.h){
      const mul=(GS.multiT>0)?2:1;
      const pts=T.pts*mul;
      GS.score+=pts; GS.totalScore+=pts;
      ftext(ex,py-30,`+${pts}`,mul>1?'#e040fb':'#00f5ff',14+mul*2);

      if(e.closeDodge){
        GS.combo++; GS.comboT=130;
        SFX.combo(GS.combo);
        ftext(ex,py-55,`COMBO ×${GS.combo}!`,'#ffd700',15+GS.combo*1.2);
      }

      const newLvl=1+Math.floor(GS.score/20);
      if(newLvl>GS.level){
        GS.level=newLvl; GS.lvlFlash=95; SFX.levelup();
        for(let i=0;i<35;i++) spawnP(rng(0,W),rng(0,H),'#00f5ff',1,{spd:rng(4,14),ang:Math.PI/2,decay:0.045});
      }
      return false;
    }
    return true;
  });
}

// ─────────────────────────────────────────────
//  POWER-UPS
// ─────────────────────────────────────────────
const PTYPES=[
  {type:'shield', col:'#ffd700', glow:'#ffd700', label:'⬡'},
  {type:'multi',  col:'#e040fb', glow:'#e040fb', label:'×2'},
];
let pups=[];
function spawnPup(){
  const T=PTYPES[rngInt(0,1)];
  pups.push({x:rng(20,W-50),y:-30,w:30,h:30,spd:2.2,ang:0,pulse:rng(0,Math.PI*2),...T});
}
function updatePups(){
  if(Math.random()<0.0035) spawnPup();
  pups=pups.filter(p=>{
    p.y+=p.spd; p.ang+=0.04; p.pulse+=0.1;
    // collect
    if(p.x<P.x+P.w&&p.x+p.w>P.x&&p.y<P.y+P.h&&p.y+p.h>P.y){
      SFX.powerup();
      boom(p.x+p.w/2,p.y+p.h/2,p.col,'#ffffff');
      ftext(p.x+p.w/2,p.y-20,p.type==='shield'?'SHIELD!':'DOUBLE SCORE!',p.col,14);
      if(p.type==='shield') P.shieldT=280;
      if(p.type==='multi') GS.multiT=280;
      return false;
    }
    return p.y<H+30;
  });
}
function drawPups(){
  pups.forEach(p=>{
    const cx=p.x+p.w/2, cy=p.y+p.h/2;
    const sc=1+0.12*Math.sin(p.pulse);
    ctx.save(); ctx.translate(cx,cy); ctx.rotate(p.ang); ctx.scale(sc,sc);
    ctx.shadowColor=p.glow; ctx.shadowBlur=24;
    ctx.strokeStyle=p.col; ctx.lineWidth=2;
    roundRect(-p.w/2,-p.h/2,p.w,p.h,5); ctx.stroke();
    ctx.fillStyle=p.col+'28';
    roundRect(-p.w/2,-p.h/2,p.w,p.h,5); ctx.fill();
    ctx.fillStyle=p.col; ctx.shadowBlur=8;
    ctx.font=`bold 13px 'Orbitron',monospace`;
    ctx.textAlign='center'; ctx.textBaseline='middle';
    ctx.fillText(p.label,0,1);
    ctx.restore();
  });
}

// ─────────────────────────────────────────────
//  GRID FLOOR
// ─────────────────────────────────────────────
let gridOff=0;
function drawGrid(){
  gridOff=(gridOff+0.6)%40;
  ctx.save(); ctx.globalAlpha=0.06;
  ctx.strokeStyle='#00f5ff'; ctx.lineWidth=1;
  for(let x=0;x<W;x+=40){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,H);ctx.stroke();}
  for(let y=-gridOff;y<H;y+=40){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(W,y);ctx.stroke();}
  ctx.restore();
}

// ─────────────────────────────────────────────
//  HUD
// ─────────────────────────────────────────────
function drawHUD(){
  ctx.save();
  // Score
  ctx.fillStyle='#ffd700'; ctx.shadowColor='#ffd700'; ctx.shadowBlur=10;
  ctx.font="bold 15px 'Orbitron',monospace"; ctx.textAlign='left';
  ctx.fillText(`SCORE  ${String(GS.score).padStart(6,'0')}`,16,30);

  // Level
  ctx.textAlign='center'; ctx.fillStyle='#00f5ff'; ctx.shadowColor='#00f5ff';
  ctx.font="bold 11px 'Orbitron',monospace";
  ctx.fillText(`— LVL ${GS.level} —`,W/2,24);

  // Best
  ctx.textAlign='right'; ctx.fillStyle='#ffffff55'; ctx.shadowBlur=0;
  ctx.font="10px 'Orbitron',monospace";
  ctx.fillText(`BEST  ${String(GS.hi).padStart(6,'0')}`,W-14,24);

  // Lives (hearts)
  for(let i=0;i<3;i++){
    ctx.fillStyle=i<GS.lives?'#ff3355':'#333';
    ctx.shadowColor=i<GS.lives?'#ff3355':'transparent';
    ctx.shadowBlur=i<GS.lives?10:0;
    ctx.font='17px sans-serif'; ctx.textAlign='left';
    ctx.fillText('♥',16+i*24,H-16);
  }

  // Shield bar
  if(P.shieldT>0){
    const f=P.shieldT/280;
    ctx.fillStyle='#ffd700'; ctx.shadowColor='#ffd700'; ctx.shadowBlur=8;
    ctx.font="8px 'Orbitron',monospace"; ctx.textAlign='left';
    ctx.fillText('SHIELD',16,H-44);
    ctx.fillStyle='#ffd70022'; ctx.fillRect(16,H-38,88,6);
    ctx.fillStyle='#ffd700'; ctx.fillRect(16,H-38,88*f,6);
  }
  // Multi bar
  if(GS.multiT>0){
    const f=GS.multiT/280, ox=P.shieldT>0?115:16;
    ctx.fillStyle='#e040fb'; ctx.shadowColor='#e040fb'; ctx.shadowBlur=8;
    ctx.font="8px 'Orbitron',monospace"; ctx.textAlign='left';
    ctx.fillText('×2 SCORE',ox,H-44);
    ctx.fillStyle='#e040fb22'; ctx.fillRect(ox,H-38,88,6);
    ctx.fillStyle='#e040fb'; ctx.fillRect(ox,H-38,88*f,6);
  }

  // Combo display
  if(GS.combo>=2&&GS.comboT>0){
    const a=Math.min(1,GS.comboT/40);
    ctx.globalAlpha=a;
    ctx.fillStyle='#ffd700'; ctx.shadowColor='#ffd700'; ctx.shadowBlur=18;
    ctx.font=`900 ${12+GS.combo*1.5}px 'Orbitron',monospace`; ctx.textAlign='center';
    ctx.fillText(`⚡ COMBO ×${GS.combo}`,W/2,H-14);
  }
  ctx.restore();
}

// ─────────────────────────────────────────────
//  LEVEL FLASH
// ─────────────────────────────────────────────
function drawLvlFlash(){
  if(GS.lvlFlash<=0) return;
  const a=GS.lvlFlash/95;
  ctx.save();
  ctx.globalAlpha=a*0.28; ctx.fillStyle='#00f5ff'; ctx.fillRect(0,0,W,H);
  ctx.globalAlpha=a;
  ctx.fillStyle='#00f5ff'; ctx.shadowColor='#00f5ff'; ctx.shadowBlur=35;
  ctx.font="900 40px 'Orbitron',monospace"; ctx.textAlign='center';
  ctx.fillText(`LEVEL ${GS.level}`,W/2,H/2);
  ctx.font="bold 14px 'Orbitron',monospace"; ctx.shadowBlur=10;
  ctx.fillText('SPEED INCREASED',W/2,H/2+32);
  ctx.restore();
  GS.lvlFlash--;
}

// ─────────────────────────────────────────────
//  MENU
// ─────────────────────────────────────────────
let menuAng=0, menuPulse=0;
function drawMenu(){
  menuAng+=0.006; menuPulse+=0.04;
  ctx.save(); ctx.textAlign='center';

  // Outer spinning ring
  for(let i=0;i<12;i++){
    const a=menuAng+(i/12)*Math.PI*2;
    const r=145;
    const px=W/2+Math.cos(a)*r, py=H/2-20+Math.sin(a)*r;
    const sz=2+1.5*(i%3===0?1:0);
    ctx.save();
    ctx.fillStyle=i%3===0?'#ffd700':'#00f5ff44';
    ctx.shadowColor='#ffd700'; ctx.shadowBlur=i%3===0?12:0;
    ctx.beginPath(); ctx.arc(px,py,sz,0,Math.PI*2); ctx.fill();
    ctx.restore();
  }
  // Inner ring
  for(let i=0;i<8;i++){
    const a=-menuAng*1.5+(i/8)*Math.PI*2;
    const r=105;
    const px=W/2+Math.cos(a)*r, py=H/2-20+Math.sin(a)*r;
    ctx.save(); ctx.fillStyle='#aa00ff44'; ctx.shadowBlur=0;
    ctx.beginPath(); ctx.arc(px,py,3,0,Math.PI*2); ctx.fill();
    ctx.restore();
  }

  // Title glow bg
  const tg=ctx.createRadialGradient(W/2,H/2-30,0,W/2,H/2-30,180);
  tg.addColorStop(0,'rgba(0,245,255,0.07)'); tg.addColorStop(1,'transparent');
  ctx.fillStyle=tg; ctx.fillRect(0,0,W,H);

  // DODGER
  const sc=1+0.015*Math.sin(menuPulse);
  ctx.save(); ctx.translate(W/2,H/2-62); ctx.scale(sc,sc);
  ctx.fillStyle='#ffd700'; ctx.shadowColor='#ffd700'; ctx.shadowBlur=50;
  ctx.font="900 54px 'Or
