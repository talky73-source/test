[벽돌깨기.html](https://github.com/user-attachments/files/36943153/default.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>벽돌깨기</title>
<meta name="claude:search" content="벽돌깨기(브레이크아웃, 블록깨기) 게임입니다. 터치, 마우스, 방향키로 패들을 움직여 공을 튕기고 아이템을 받으며 스테이지를 깨 나갑니다. 어두운 배경에 알록달록한 벽돌이 있습니다.">
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;background:#10142a;color:#fff;font-family:system-ui,-apple-system,"Apple SD Gothic Neo","Noto Sans KR",sans-serif;overflow:hidden;overscroll-behavior:none}
body{display:flex;flex-direction:column;align-items:center;padding:env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
header{width:100%;max-width:480px;display:flex;justify-content:space-between;align-items:center;gap:8px;padding:8px 12px;font-size:14px}
header b{font-size:17px;font-variant-numeric:tabular-nums}
button{font:inherit;border:0;border-radius:10px;background:#2a3158;color:#fff;padding:7px 11px;cursor:pointer}
main{flex:1;min-height:0;width:100%;display:flex;align-items:center;justify-content:center}
canvas{display:block;background:#181d3a;border-radius:12px;touch-action:none}
footer{font-size:11px;opacity:.5;padding:5px}
</style>
</head>
<body>
<header>
<span>점수 <b id="score">0</b></span><span>최고 <b id="best">0</b></span><span>단계 <b id="level">1</b></span><span id="lives"></span>
<span><button id="pause" aria-label="일시정지">⏸</button> <button id="sound" aria-label="소리">🔊</button></span>
</header>
<main><canvas id="c" aria-label="벽돌깨기 게임 화면"></canvas></main>
<footer>v1.0 (build 1)</footer>
<script>
const W=480,H=680,cv=document.getElementById('c'),g=cv.getContext('2d'),$=id=>document.getElementById(id);
const COLORS=['#ff5d73','#ff9f43','#ffd93d','#4cd97b','#38bdf8','#a78bfa'];
const PY=H-44,R=8;
let S,best=0,muted=false,ac,keys={},last=0,acc=0;
try{best=+localStorage.getItem('brick-best')||0}catch(e){}

function beep(f,d=.06){
  if(muted||!ac)return;
  const o=ac.createOscillator(),v=ac.createGain();
  o.type='square';o.frequency.value=f;v.gain.setValueAtTime(.05,ac.currentTime);
  v.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);
  o.connect(v).connect(ac.destination);o.start();o.stop(ac.currentTime+d);
}
function makeBricks(lv){
  const out=[],rows=Math.min(4+lv,9),cols=8,w=(W-20)/cols;
  for(let r=0;r<rows;r++)for(let c=0;c<cols;c++){
    const p=(lv-1)%4;
    if(p===1&&(r+c)%2)continue;                       // 체크무늬
    if(p===2&&(c<r%4||c>=cols-r%4))continue;          // 계단
    if(p===3&&(c===2||c===5)&&r>0)continue;           // 기둥
    const hp=lv>1&&r<Math.min(lv-1,3)?2:1;
    out.push({x:10+c*w+2,y:60+r*26,w:w-4,h:22,hp,col:COLORS[r%COLORS.length]});
  }
  return out;
}
const speed=()=>Math.min(5.6+S.level*.45,9);
const stuckBall=()=>({x:S.px,y:PY-R-1,vx:0,vy:0,stuck:true});
function reset(){
  S={score:0,level:1,lives:3,px:W/2,mode:'ready',items:[],wide:0,balls:[],bricks:makeBricks(1)};
  S.balls=[stuckBall()];hud();
}
function hud(){
  if(S.score>best){best=S.score;try{localStorage.setItem('brick-best',best)}catch(e){}}
  $('score').textContent=S.score;$('best').textContent=best;$('level').textContent=S.level;
  $('lives').textContent='❤️'.repeat(S.lives);
}
const pw=()=>S.wide>0?132:88;
function launch(){
  let n=false;
  for(const b of S.balls)if(b.stuck){
    const a=(Math.random()*.8-.4);b.vx=Math.sin(a)*speed();b.vy=-Math.cos(a)*speed();b.stuck=false;n=true;
  }
  if(n)beep(520);
}
function action(){
  if(!ac){try{ac=new (window.AudioContext||window.webkitAudioContext)()}catch(e){}}
  ac&&ac.resume&&ac.resume();
  if(S.mode==='over'){reset();S.mode='play';return}
  if(S.mode==='clear'){
    S.level++;S.bricks=makeBricks(S.level);S.items=[];S.wide=0;S.balls=[stuckBall()];S.mode='play';hud();return;
  }
  if(S.mode!=='play'){S.mode='play';return}
  launch();
}
function step(){
  if(keys.ArrowLeft||keys.a)S.px-=8;
  if(keys.ArrowRight||keys.d)S.px+=8;
  S.px=Math.max(pw()/2,Math.min(W-pw()/2,S.px));
  if(S.wide>0)S.wide--;
  for(const b of S.balls){
    if(b.stuck){b.x=S.px;b.y=PY-R-1;continue}
    // 두 번에 나눠 이동해 벽돌 통과를 막음
    for(let k=0;k<2;k++){
      b.x+=b.vx/2;b.y+=b.vy/2;
      if(b.x<R){b.x=R;b.vx=Math.abs(b.vx);beep(300)}
      if(b.x>W-R){b.x=W-R;b.vx=-Math.abs(b.vx);beep(300)}
      if(b.y<R){b.y=R;b.vy=Math.abs(b.vy);beep(300)}
      if(b.vy>0&&b.y+R>=PY&&b.y<PY+12&&Math.abs(b.x-S.px)<=pw()/2+R){
        const a=Math.max(-1,Math.min(1,(b.x-S.px)/(pw()/2)))*1.1;
        b.vx=Math.sin(a)*speed();b.vy=-Math.cos(a)*speed();b.y=PY-R;beep(440);
      }
      for(let i=0;i<S.bricks.length;i++){
        const t=S.bricks[i];
        const dx=b.x-Math.max(t.x,Math.min(b.x,t.x+t.w)),dy=b.y-Math.max(t.y,Math.min(b.y,t.y+t.h));
        if(dx*dx+dy*dy>R*R)continue;
        if(Math.abs(dx)>Math.abs(dy))b.vx=Math.sign(dx)*Math.abs(b.vx);
        else b.vy=(Math.sign(dy)||-Math.sign(b.vy))*Math.abs(b.vy);
        t.hp--;beep(660+Math.random()*200);
        if(t.hp<=0){
          S.bricks.splice(i,1);S.score+=10*S.level;
          if(Math.random()<.14)S.items.push({x:t.x+t.w/2,y:t.y,type:['wide','multi','life'][Math.random()<.1?2:Math.random()<.5?0:1]});
        }else S.score+=5;
        hud();break;
      }
    }
  }
  S.balls=S.balls.filter(b=>b.y<H+R);
  for(const it of S.items){
    it.y+=2.6;
    if(it.y>PY-10&&it.y<PY+16&&Math.abs(it.x-S.px)<pw()/2+12){
      it.done=true;beep(880,.15);
      if(it.type==='wide')S.wide=600;
      if(it.type==='life')S.lives=Math.min(5,S.lives+1);
      if(it.type==='multi'){
        const src=S.balls.find(b=>!b.stuck)||S.balls[0];
        if(src)for(const a of[-.6,.6])if(S.balls.length<8)S.balls.push({x:src.x,y:src.y,vx:Math.sin(a)*speed(),vy:-Math.cos(a)*speed(),stuck:false});
      }
      hud();
    }
  }
  S.items=S.items.filter(it=>!it.done&&it.y<H+20);
  if(!S.bricks.length){S.mode='clear';beep(990,.4);return}
  if(!S.balls.length){
    S.lives--;S.wide=0;S.items=[];beep(150,.3);
    if(S.lives<=0)S.mode='over';else S.balls=[stuckBall()];
    hud();
  }
}
function box(x,y,w,h,r,c){g.fillStyle=c;g.beginPath();g.roundRect?g.roundRect(x,y,w,h,r):g.rect(x,y,w,h);g.fill()}
function text(s,y,size,c='#fff'){g.fillStyle=c;g.font=`700 ${size}px system-ui,sans-serif`;g.textAlign='center';g.textBaseline='middle';g.fillText(s,W/2,y)}
function draw(){
  g.clearRect(0,0,W,H);
  for(const t of S.bricks){
    box(t.x,t.y,t.w,t.h,5,t.col);
    if(t.hp>1){g.strokeStyle='#fff';g.lineWidth=3;g.strokeRect(t.x+3,t.y+3,t.w-6,t.h-6)}
  }
  box(S.px-pw()/2,PY,pw(),13,7,S.wide>0?'#4cd97b':'#e8ecff');
  g.fillStyle='#fff';
  for(const b of S.balls){g.beginPath();g.arc(b.x,b.y,R,0,7);g.fill()}
  for(const it of S.items){
    const m={wide:['↔','#4cd97b'],multi:['×3','#38bdf8'],life:['♥','#ff5d73']}[it.type];
    box(it.x-17,it.y-10,34,20,10,m[1]);g.fillStyle='#10142a';g.font='700 14px system-ui';g.textAlign='center';g.textBaseline='middle';g.fillText(m[0],it.x,it.y+1);
  }
  const msg={ready:['벽돌깨기','화면을 누르면 시작'],pause:['일시정지','눌러서 계속하기'],over:['게임 오버',`점수 ${S.score} · 눌러서 다시 하기`],clear:[`${S.level}단계 성공!`,'눌러서 다음 단계']}[S.mode];
  if(msg){box(0,0,W,H,0,'rgba(10,13,30,.72)');text(msg[0],H/2-20,44,'#ffd93d');text(msg[1],H/2+30,20);
    if(S.mode==='ready')text('좌우로 끌기 · 마우스 · ← → 키',H/2+68,16,'#aab3e0')}
  else if(S.balls.some(b=>b.stuck))text('손을 떼거나 스페이스를 누르면 발사',H-130,17,'#aab3e0');
}
function loop(t){
  acc+=Math.min(t-last,100);last=t;
  while(acc>=1000/60){if(S.mode==='play')step();acc-=1000/60}
  draw();requestAnimationFrame(loop);
}
function resize(){
  const m=cv.parentElement,k=Math.min((m.clientWidth-12)/W,m.clientHeight/H),d=window.devicePixelRatio||1;
  cv.style.width=W*k+'px';cv.style.height=H*k+'px';cv.width=W*k*d;cv.height=H*k*d;g.setTransform(k*d,0,0,k*d,0,0);
}
function moveTo(e){
  if(S.mode!=='play')return;
  const r=cv.getBoundingClientRect();
  S.px=Math.max(pw()/2,Math.min(W-pw()/2,(e.clientX-r.left)/r.width*W));
}
let resumed=false;
cv.addEventListener('pointerdown',e=>{
  cv.setPointerCapture(e.pointerId);
  resumed=S.mode!=='play';          // 시작·계속 누름은 발사하지 않음
  if(resumed)action();
  moveTo(e);
});
cv.addEventListener('pointermove',moveTo);
cv.addEventListener('pointerup',()=>{if(!resumed&&S.mode==='play')launch()});
addEventListener('keydown',e=>{
  const k=e.key;
  if(['ArrowLeft','ArrowRight',' '].includes(k))e.preventDefault();
  keys[k]=true;
  if(!e.repeat&&(k===' '||k==='Enter')){e.preventDefault();action()}
  if(!e.repeat&&(k==='p'||k==='Escape'))togglePause();
});
addEventListener('keyup',e=>keys[e.key]=false);
function togglePause(){if(S.mode==='play')S.mode='pause';else if(S.mode==='pause')S.mode='play'}
$('pause').onclick=e=>{togglePause();e.currentTarget.blur()};
$('sound').onclick=e=>{muted=!muted;e.currentTarget.textContent=muted?'🔇':'🔊';e.currentTarget.blur()};
document.addEventListener('visibilitychange',()=>{if(document.hidden&&S.mode==='play')S.mode='pause'});
addEventListener('blur',()=>keys={});
addEventListener('resize',resize);

function start(data){
  reset();
  if(data&&data.bricks){S=data;if(S.mode==='play')S.mode='pause';hud()}
  resize();last=performance.now();requestAnimationFrame(loop);
}
window.claude?.hot?.snapshot(()=>S);
window.claude?.hot?.ready?window.claude.hot.ready(start):start(window.claude?.hot?.data);
</script>
</body>
</html>
