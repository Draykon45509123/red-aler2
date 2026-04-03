# red-aler2
<!DOCTYPE html>
<html>
<head>
  <title>RTS Pro Nivel 5</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      background: #000;
      font-family: Arial;
      color: white;
      text-align: center;
    }

    canvas {
      background: #111;
      display: block;
      margin: auto;
    }

    .ui {
      position: fixed;
      bottom: 10px;
      width: 100%;
    }

    button {
      padding: 10px 20px;
      margin: 5px;
      font-size: 16px;
      border: none;
      border-radius: 10px;
      background: #333;
      color: white;
    }

    button:active {
      background: #666;
    }
  </style>
</head>
<body>

<canvas id="game"></canvas>

<div class="ui">
  <button onclick="createUnit()">Crear Unidad (50)</button>
  <button onclick="build()">Construir (100)</button>
  <button onclick="saveGame()">Guardar 💾</button>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

// Estado
let gold = 150;
let base = { x: 100, y: 200, hp: 500 };
let enemyBase = { x: canvas.width - 100, y: 200, hp: 500 };

let units = [];
let enemies = [];
let buildings = [];
let bullets = [];

let selectedUnit = null;
let gameOver = false;

// Cargar progreso
function loadGame() {
  let data = localStorage.getItem("rts_save");
  if (data) {
    let save = JSON.parse(data);
    gold = save.gold;
    base.hp = save.baseHP;
  }
}
loadGame();

// Guardar
function saveGame() {
  localStorage.setItem("rts_save", JSON.stringify({
    gold: gold,
    baseHP: base.hp
  }));
  alert("💾 Guardado!");
}

// Crear unidad
function createUnit() {
  if (gold >= 50) {
    units.push({
      x: base.x + 40,
      y: base.y,
      targetX: base.x + 40,
      targetY: base.y,
      hp: 100
    });
    gold -= 50;
  }
}

// Construir
function build() {
  if (gold >= 100) {
    buildings.push({
      x: base.x + Math.random()*80,
      y: base.y + Math.random()*80
    });
    gold -= 100;
  }
}

// Click táctil / mouse
canvas.addEventListener("click", (e) => {
  const mx = e.clientX;
  const my = e.clientY;

  selectedUnit = null;

  units.forEach(u => {
    if (Math.abs(mx - u.x) < 20 && Math.abs(my - u.y) < 20) {
      selectedUnit = u;
    }
  });

  if (selectedUnit) return;

  units.forEach(u => {
    u.targetX = mx;
    u.targetY = my;
  });
});

// IA enemigo
function spawnEnemy() {
  enemies.push({
    x: enemyBase.x - 40,
    y: enemyBase.y,
    hp: 100
  });
}

function distance(a, b) {
  return Math.hypot(a.x - b.x, a.y - b.y);
}

function shoot(from, to) {
  bullets.push({ x: from.x, y: from.y, target: to });
}

// Loop
function update() {
  if (gameOver) return;

  gold += 0.05;

  units.forEach(u => {
    u.x += (u.targetX - u.x) * 0.05;
    u.y += (u.targetY - u.y) * 0.05;
  });

  enemies.forEach(e => {
    e.x += (base.x - e.x) * 0.01;
    e.y += (base.y - e.y) * 0.01;
  });

  units.forEach(u => {
    enemies.forEach(e => {
      if (distance(u, e) < 120) shoot(u, e);
    });

    if (distance(u, enemyBase) < 120) {
      enemyBase.hp -= 0.1;
    }
  });

  enemies.forEach(e => {
    if (distance(e, base) < 80) base.hp -= 0.2;
  });

  bullets.forEach(b => {
    b.x += (b.target.x - b.x) * 0.2;
    b.y += (b.target.y - b.y) * 0.2;

    if (distance(b, b.target) < 10) {
      b.target.hp -= 10;
      b.hit = true;
    }
  });

  bullets = bullets.filter(b => !b.hit);

  units = units.filter(u => u.hp > 0);
  enemies = enemies.filter(e => e.hp > 0);

  if (Math.random() < 0.02) spawnEnemy();

  if (base.hp <= 0) {
    gameOver = true;
    alert("💀 Perdiste");
  }

  if (enemyBase.hp <= 0) {
    gameOver = true;
    alert("🏆 Ganaste");
  }
}

// Dibujar
function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Base
  ctx.fillStyle = "blue";
  ctx.fillRect(base.x - 25, base.y - 25, 50, 50);

  // Base enemiga
  ctx.fillStyle = "purple";
  ctx.fillRect(enemyBase.x - 25, enemyBase.y - 25, 50, 50);

  // Unidades
  units.forEach(u => {
    ctx.fillStyle = "lime";
    ctx.fillRect(u.x - 10, u.y - 10, 20, 20);
  });

  // Enemigos
  enemies.forEach(e => {
    ctx.fillStyle = "red";
    ctx.fillRect(e.x - 10, e.y - 10, 20, 20);
  });

  // UI
  ctx.fillStyle = "white";
  ctx.fillText("Gold: " + Math.floor(gold), 20, 30);
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html>
