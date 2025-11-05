<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Dino City</title>
  <style>
    html,body{
      height:100%;margin:0;
      font-family:Arial,Helvetica,sans-serif;
      background:linear-gradient(#f7e8b4,#ffffff);
      display:flex;align-items:center;justify-content:center;
    }
    #gameWrap{
      width:900px;max-width:95vw;
      background:linear-gradient(#fff6d1,#ffffff);
      box-shadow:0 8px 30px rgba(0,0,0,0.15);
      border-radius:12px;padding:12px
    }
    canvas{
      display:block;
      background:linear-gradient(#fff8dc,#f2d99b);
      border-radius:8px;width:100%;height:400px
    }
    .hud{display:flex;justify-content:space-between;align-items:center;margin-top:8px}
    button{padding:8px 12px;border-radius:8px;border:none;background:#d49c3d;color:white;font-weight:600}
    .hint{font-size:14px;color:#333;opacity:0.9}
    h1{text-align:center;color:#8a5d1a;margin:6px 0 12px;font-size:22px}
  </style>
</head>
<body>
  <div id="gameWrap">
    <h1>🏙️ Welcome to Dino City!</h1>
    <canvas id="game" width="900" height="400"></canvas>
    <div class="hud">
      <div class="hint">Press space / tap to jump</div>
      <div>
        <span id="score">Score: 0</span>
        <button id="restart">Restart</button>
      </div>
    </div>
  </div>
  <script>
const canvas=document.getElementById('game'),ctx=canvas.getContext('2d');
let W=canvas.width,H=canvas.height,gravity=0.9,gameSpeed=6,running=true,score=0,highScore=0,tick=0;
const scoreEl=document.getElementById('score');
canvas.addEventListener('touchstart',e=>{e.preventDefault();player.jump();});

const player={
  x:90,y:H-110,w:120,h:70,vy:0,onGround:true,frame:0,
  update(){
    this.vy+=gravity;this.y+=this.vy;
    if(this.y+this.h>H-40){this.y=H-40-this.h;this.vy=0;this.onGround=true;}else this.onGround=false;
    this.frame+=0.15;
  },
  jump(){if(this.onGround){this.vy=-18;this.onGround=false;}},
  draw(){
    const g=ctx.createLinearGradient(this.x,this.y,this.x+this.w,this.y+this.h);
    g.addColorStop(0,'#6b8f5c');g.addColorStop(1,'#4b6b3b');
    ctx.beginPath();ctx.ellipse(this.x+this.w/2,this.y+this.h+18,this.w/3,10,0,0,Math.PI*2);
    ctx.fillStyle='rgba(0,0,0,0.12)';ctx.fill();
    roundRect(ctx,this.x,this.y+20,this.w,this.h-10,20,g);ctx.fill();
    ctx.save();ctx.translate(this.x+10,this.y+40);ctx.rotate(-0.45);
    ctx.beginPath();ctx.moveTo(0,0);ctx.quadraticCurveTo(-50,-8,-85,-20);
    ctx.quadraticCurveTo(-70,6,-10,24);ctx.closePath();ctx.fillStyle=g;ctx.fill();ctx.restore();
    ctx.beginPath();ctx.ellipse(this.x+this.w-10,this.y+8,28,20,-0.35,0,Math.PI*2);
    ctx.fillStyle=g;ctx.fill();
    ctx.beginPath();ctx.arc(this.x+this.w-16,this.y+4,5,0,Math.PI*2);
    ctx.fillStyle='#fff';ctx.fill();
    ctx.beginPath();ctx.arc(this.x+this.w-14,this.y+4,2.6,0,Math.PI*2);
    ctx.fillStyle='#111';ctx.fill();
    const legMotion=(Math.sin(this.frame)+1)/2*6;
    ctx.fillStyle='#3f5b33';
    roundRect(ctx,this.x+24,this.y+this.h-6+legMotion,22,28,8);ctx.fill();
    roundRect(ctx,this.x+64,this.y+this.h+4-legMotion,22,28,8);ctx.fill();
  }
};

let obstacles=[],coins=[];
function spawnObstacle(){const h=40+Math.random()*60;obstacles.push({x:W+40,y:H-40-h,w:30+Math.random()*30,h:h,passed:false});}
function spawnCoin(){const y=(H-40)-(60+Math.random()*140);coins.push({x:W+20,y:y,r:10});}
function roundRect(ctx,x,y,w,h,r,fillStyle){if(fillStyle)ctx.fillStyle=fillStyle;
  ctx.beginPath();ctx.moveTo(x+r,y);ctx.arcTo(x+w,y,x+w,y+h,r);
  ctx.arcTo(x+w,y+h,x,y+h,r);ctx.arcTo(x,y+h,x,y,r);
  ctx.arcTo(x,y,x+w,y,r);ctx.closePath();}
function update(){
  if(!running)return;tick++;
  if(tick%600===0)gameSpeed+=0.6;
  if(tick%Math.floor(90-Math.min(50,gameSpeed*2))===0)spawnObstacle();
  if(tick%130===0)spawnCoin();
  player.update();
  for(let i=obstacles.length-1;i>=0;i--){
    const o=obstacles[i];o.x-=gameSpeed;
    if(!o.passed&&o.x+o.w<player.x){score+=1;o.passed=true;}
    if(collides(player,o))crash();
    if(o.x+o.w<-50)obstacles.splice(i,1);
  }
  for(let i=coins.length-1;i>=0;i--){
    const c=coins[i];c.x-=gameSpeed;
    if(dist(c.x,c.y,player.x+player.w/2,player.y+player.h/2)<c.r+30){score+=5;coins.splice(i,1);continue;}
    if(c.x<-30)coins.splice(i,1);
  }
  scoreEl.textContent='Score: '+score;
}
function draw(){
  ctx.clearRect(0,0,W,H);
  ctx.fillStyle='#fce8b2';ctx.fillRect(0,H-120,W,120);
  ctx.fillStyle='#edd18c';ctx.beginPath();ctx.ellipse(200,H-40,260,40,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(700,H-30,200,38,0,0,Math.PI*2);ctx.fill();
  for(const c of coins)drawCoin(c.x,c.y,c.r);
  for(const o of obstacles)drawObstacle(o);
  player.draw();
  ctx.fillStyle='#123';ctx.font='14px Tahoma';ctx.fillText('High: '+highScore,12,20);
}
function drawObstacle(o){
  ctx.save();ctx.translate(o.x,o.y);
  roundRect(ctx,0,0,o.w,o.h,6);ctx.fillStyle='#9b7730';ctx.fill();
  ctx.restore();
}
function drawCoin(x,y,r){
  ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);ctx.fillStyle='gold';ctx.fill();
  ctx.beginPath();ctx.arc(x,y,r*0.6,0,Math.PI*2);ctx.fillStyle='rgba(255,255,255,0.2)';ctx.fill();
}
function collides(a,b){const ax1=a.x,ay1=a.y,ax2=a.x+a.w,ay2=a.y+a.h,bx1=b.x,by1=b.y,bx2=b.x+b.w,by2=b.y+b.h;
  return!(ax2<bx1||ax1>bx2||ay2<by1||ay1>by2);}
function dist(x1,y1,x2,y2){return Math.hypot(x2-x1,y2-y1);}
function crash(){running=false;highScore=Math.max(highScore,score);setTimeout(restart,800);}
function restart(){obstacles=[];coins=[];score=0;gameSpeed=6;running=true;tick=0;player.y=H-110;player.vy=0;}
function loop(){update();draw();requestAnimationFrame(loop);}loop();
window.addEventListener('keydown',e=>{if(e.code==='Space')player.jump();});
document.getElementById('restart').addEventListener('click',restart);
canvas.addEventListener('mousedown',()=>player.jump());
  </script>
</body>
</html>
