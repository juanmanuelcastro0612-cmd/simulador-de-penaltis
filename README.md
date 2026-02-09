<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Penalty Pro - Streak Edition</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { background: #000; font-family: 'Arial Black', sans-serif; overflow: hidden; height: 100vh; width: 100vw; }
        #gameCanvas { display: block; width: 100%; height: 100%; }
        
        .panel { position: absolute; color: white; background: rgba(0,0,0,0.8); padding: 15px; border-radius: 10px; z-index: 10; border: 1px solid #444; }
        .score-panel { top: 20px; left: 20px; border-left: 5px solid #00ff88; }
        .streak-panel { top: 100px; left: 20px; border-left: 5px solid #ffae00; min-width: 120px; }
        .ia-panel { top: 20px; right: 20px; color: #00d4ff; text-align: right; }
        
        .streak-val { font-size: 1.5rem; color: #ffae00; text-shadow: 0 0 10px #ffae00; }
        
        .ui-controls { position: absolute; bottom: 30px; right: 30px; display: flex; flex-direction: column; gap: 15px; z-index: 10; }
        .grid-dir { display: grid; grid-template-columns: repeat(3, 65px); gap: 10px; background: rgba(255,255,255,0.1); padding: 12px; border-radius: 20px; backdrop-filter: blur(5px); }
        button { cursor: pointer; border: none; border-radius: 10px; font-weight: bold; transition: 0.1s; }
        .btn-dir { height: 60px; font-size: 24px; background: #eee; color: #222; box-shadow: 0 4px #999; }
        .btn-dir:active { transform: translateY(3px); box-shadow: 0 1px #666; }
        .btn-style { padding: 12px; font-size: 11px; text-transform: uppercase; background: #333; color: white; }
        .btn-style.active { background: #00ff88; color: #000; box-shadow: 0 0 15px #00ff88; }
        .styles-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
        
        #message { position: absolute; top: 22%; width: 100%; text-align: center; font-size: 5rem; font-weight: 900; color: white; pointer-events: none; z-index: 5; text-shadow: 4px 4px 0px #000; font-style: italic; }
    </style>
</head>
<body>

    <div class="panel score-panel">GOLES: <span id="val-goles">0</span></div>
    <div class="panel streak-panel">RACHA: <span id="val-streak" class="streak-val">0</span></div>
    <div class="panel ia-panel">IA: <span id="ia-lvl">1.0</span>x<br><small>Nivel de reflejos</small></div>
    
    <div id="message"></div>
    <canvas id="gameCanvas"></canvas>

    <div class="ui-controls">
        <div class="styles-grid">
            <button class="btn-style active" onclick="setEstilo('normal', this)">Clásico</button>
            <button class="btn-style" onclick="setEstilo('potente', this)">Potente</button>
            <button class="btn-style" onclick="setEstilo('trivela', this)">Trivela</button>
            <button class="btn-style" onclick="setEstilo('efecto', this)">Efecto</button>
        </div>
        <div class="grid-dir">
            <button class="btn-dir" onclick="lanzar(1)">↖</button><button class="btn-dir" onclick="lanzar(2)">↑</button><button class="btn-dir" onclick="lanzar(3)">↗</button>
            <button class="btn-dir" onclick="lanzar(4)">←</button><button class="btn-dir" onclick="lanzar(5)">•</button><button class="btn-dir" onclick="lanzar(6)">→</button>
            <button class="btn-dir" onclick="lanzar(7)">↙</button><button class="btn-dir" onclick="lanzar(8)">↓</button><button class="btn-dir" onclick="lanzar(9)">↘</button>
        </div>
    </div>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const msg = document.getElementById('message');

let ball = { x: 0, y: 0, tX: 0, tY: 0, scale: 1.4, curve: 0 };
let keeper = { x: 0, y: 0, tX: 0, tY: 0, angle: 0, color: "#e74c3c" };
let particles = [];
let animando = false;
let goles = 0;
let racha = 0;
let estilo = 'normal';

function setEstilo(e, btn) {
    estilo = e;
    document.querySelectorAll('.btn-style').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
}

function init() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
    reset();
}

function reset() {
    ball.x = canvas.width / 2; ball.y = canvas.height * 0.85;
    ball.tX = ball.x; ball.tY = ball.y; ball.scale = 1.4; ball.curve = 0;
    keeper.x = canvas.width / 2; keeper.y = canvas.height * 0.48;
    keeper.tX = keeper.x; keeper.tY = keeper.y; keeper.angle = 0;
    msg.innerText = "";
    animando = false;
}

function createConfetti() {
    for(let i=0; i<80; i++) {
        particles.push({
            x: canvas.width / 2, y: canvas.height * 0.3,
            vx: (Math.random() - 0.5) * 20, vy: (Math.random() - 0.5) * 20 - 5,
            size: Math.random() * 10 + 2,
            color: `hsl(${Math.random() * 360}, 100%, 50%)`, life: 1
        });
    }
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    
    // Césped
    ctx.fillStyle = "#111"; ctx.fillRect(0, 0, canvas.width, canvas.height * 0.4);
    for(let i=0; i<10; i++) {
        ctx.fillStyle = i % 2 === 0 ? "#2d8a2d" : "#34a334";
        ctx.fillRect(0, canvas.height * 0.4 + (i * (canvas.height * 0.6 / 10)), canvas.width, canvas.height * 0.6 / 10);
    }

    // Arco
    const pW = canvas.width * 0.75, pH = canvas.height * 0.45;
    const pX = (canvas.width - pW)/2, pY = canvas.height * 0.15;
    ctx.strokeStyle = "white"; ctx.lineWidth = 15; ctx.strokeRect(pX, pY, pW, pH);

    // Portero (Cuerpo completo)
    let time = Date.now() / 150;
    let swingY = animando ? 0 : Math.sin(time) * 5;
    let swingX = animando ? 0 : Math.cos(time) * 10;
    keeper.x += (keeper.tX - keeper.x) * 0.12;
    keeper.y += (keeper.tY - keeper.y) * 0.12;

    ctx.save();
    ctx.translate(keeper.x + swingX, keeper.y + swingY);
    ctx.rotate(keeper.angle);
    
    // Piernas
    ctx.strokeStyle = "#222"; ctx.lineWidth = 14;
    let lM = animando ? 0 : Math.sin(time) * 12;
    ctx.beginPath(); ctx.moveTo(-12, 30); ctx.lineTo(-20, 70 + lM); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(12, 30); ctx.lineTo(20, 70 - lM); ctx.stroke();
    
    // Tronco y Cabeza
    ctx.fillStyle = keeper.color; ctx.fillRect(-20, -35, 40, 65);
    ctx.fillStyle = "#ffcc99"; ctx.beginPath(); ctx.arc(0, -50, 18, 0, Math.PI*2); ctx.fill();
    
    // Brazos
    ctx.strokeStyle = keeper.color; ctx.lineWidth = 14;
    let aM = animando ? 40 : Math.cos(time) * 15;
    ctx.beginPath(); ctx.moveTo(-20, -25); ctx.lineTo(-60, -20 - aM); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(20, -25); ctx.lineTo(60, -20 + aM); ctx.stroke();
    ctx.restore();

    // Confeti
    particles.forEach((p, i) => {
        ctx.fillStyle = p.color; ctx.globalAlpha = p.life;
        ctx.fillRect(p.x, p.y, p.size, p.size);
        p.x += p.vx; p.y += p.vy; p.vy += 0.25; p.life -= 0.015;
        if(p.life <= 0) particles.splice(i, 1);
    });
    ctx.globalAlpha = 1;

    // Balón
    if(animando) {
        let curve = Math.sin((ball.y / canvas.height) * Math.PI) * ball.curve;
        ball.x += (ball.tX + curve - ball.x) * 0.1;
        ball.y += (ball.tY - ball.y) * 0.1;
        ball.scale -= 0.015;
    }
    ctx.save();
    ctx.translate(ball.x, ball.y); ctx.scale(ball.scale, ball.scale);
    ctx.beginPath(); ctx.arc(0, 0, 20, 0, Math.PI*2); ctx.fillStyle = "white"; ctx.fill();
    ctx.strokeStyle = "#444"; ctx.lineWidth = 2; ctx.stroke();
    ctx.restore();

    requestAnimationFrame(draw);
}

function lanzar(id) {
    if(animando) return;
    animando = true;
    const pW = canvas.width * 0.75, pH = canvas.height * 0.45;
    const pX = (canvas.width - pW)/2, pY = canvas.height * 0.15;
    
    const col = (id-1)%3, row = Math.floor((id-1)/3);
    ball.tX = pX + 60 + (col * (pW - 120)/2);
    ball.tY = pY + 60 + (row * (pH - 120)/2);
    if(id >= 7) ball.tY = canvas.height * 0.58;

    ball.curve = (estilo === 'trivela') ? -350 : (estilo === 'efecto' ? 350 : 0);
    let diff = 1 + (goles * 0.3);
    document.getElementById('ia-lvl').innerText = diff.toFixed(1);
    
    setTimeout(() => {
        if(Math.random() < Math.min(0.25 + (diff * 0.1), 0.92)) {
            keeper.tX = ball.tX + (ball.curve * 0.5); keeper.tY = ball.tY;
            keeper.angle = (keeper.tX < canvas.width/2) ? -0.5 : 0.5;
        } else {
            keeper.tX = canvas.width/2 + (Math.random()-0.5)*400;
        }
    }, 80);

    setTimeout(() => {
        const dist = Math.hypot(ball.x - keeper.x, ball.y - keeper.y);
        const dentro = ball.x > pX && ball.x < pX + pW && ball.y > pY && ball.y < pY + pH + 30;

        if (dist < 120) {
            msg.innerText = "¡ATAJADA!"; msg.style.color = "#ff4757";
            racha = 0;
            ball.tY += 150; ball.tX += (Math.random()-0.5)*300;
        } else if (dentro) {
            msg.innerText = "¡GOLAZO!"; msg.style.color = "#00ff88";
            goles++; racha++;
            createConfetti();
        } else {
            msg.innerText = "¡AFUERA!"; msg.style.color = "#aaa";
            racha = 0; ball.tY -= 80;
        }
        
        document.getElementById('val-goles').innerText = goles;
        document.getElementById('val-streak').innerText = racha;
        setTimeout(reset, 1600);
    }, 550);
}

window.addEventListener('resize', init);
init(); draw();
</script>
</body>
</html>
