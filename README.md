# kmehj1.1
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PJ5 - Bolas Guerreiros ⚔️</title>
  <style>
    body {
      margin: 0;
      background: linear-gradient(#0f1b0a, #1a2f14);
      font-family: Arial, sans-serif;
      text-align: center;
      color: white;
      overflow: hidden;
    }
    canvas {
      border: 4px solid #4ade80;
      border-radius: 12px;
      box-shadow: 0 0 30px rgba(74, 222, 128, 0.5);
      margin-top: 20px;
      background: #0a1408;
    }
    h1 {
      color: #4ade80;
      text-shadow: 0 0 15px #4ade80;
      margin-top: 20px;
    }
    p {
      font-size: 1.1em;
      margin: 10px 0 20px;
    }
  </style>
</head>
<body>
  <h1>⚔️ Bolas Guerreiros ⚔️</h1>
  <p>Clique na tela para mudar as cores e as espadas!</p>
  <canvas id="canvas" width="800" height="600"></canvas>

  <script>
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');

    // Bolas
    let balls = [
      {
        x: 250,
        y: 300,
        radius: 45,
        vx: 4,
        vy: 3,
        color: '#22d3ee',
        swordType: 0
      },
      {
        x: 550,
        y: 300,
        radius: 45,
        vx: -3.5,
        vy: 4.5,
        color: '#f472b6',
        swordType: 1
      }
    ];

    const swordStyles = [
      { name: "Espada Flamejante", color: "#f59e0b", length: 70 },
      { name: "Espada Gélida", color: "#67e8f9", length: 65 },
      { name: "Espada Venenosa", color: "#22c55e", length: 75 },
      { name: "Espada Dourada", color: "#eab308", length: 80 },
      { name: "Espada Sombria", color: "#8b5cf6", length: 68 },
      { name: "Espada Rubi", color: "#ef4444", length: 72 }
    ];

    function randomSword() {
      return Math.floor(Math.random() * swordStyles.length);
    }

    function changeBalls() {
      balls.forEach(ball => {
        ball.color = `hsl(${Math.random() * 360}, 90%, 60%)`;
        
        let newSword;
        do {
          newSword = randomSword();
        } while (balls.length > 1 && newSword === balls[0].swordType && balls[1].swordType === newSword);
        
        ball.swordType = newSword;
      });
    }

    // Desenhar espada
    function drawSword(ball) {
      const style = swordStyles[ball.swordType];
      const angle = Math.atan2(ball.vy, ball.vx);

      ctx.save();
      ctx.translate(ball.x + ball.radius * 0.7, ball.y);
      ctx.rotate(angle + Math.PI / 2);

      // Cabo da espada
      ctx.fillStyle = "#3f2a1e";
      ctx.fillRect(-7, 10, 14, 35);

      // Lâmina
      ctx.fillStyle = style.color;
      ctx.beginPath();
      ctx.moveTo(0, -style.length);
      ctx.lineTo(10, 10);
      ctx.lineTo(-10, 10);
      ctx.closePath();
      ctx.fill();

      // Brilho na lâmina
      ctx.fillStyle = "rgba(255,255,255,0.7)";
      ctx.beginPath();
      ctx.moveTo(-4, -style.length + 20);
      ctx.lineTo(4, -style.length + 20);
      ctx.lineTo(0, -style.length + 45);
      ctx.fill();

      ctx.restore();
    }

    function drawBall(ball) {
      // Sombra
      ctx.shadowColor = "black";
      ctx.shadowBlur = 20;
      ctx.shadowOffsetX = 5;
      ctx.shadowOffsetY = 10;

      // Bola principal
      ctx.fillStyle = ball.color;
      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
      ctx.fill();

      // Brilho
      ctx.shadowBlur = 0;
      ctx.fillStyle = "rgba(255,255,255,0.35)";
      ctx.beginPath();
      ctx.arc(ball.x - 15, ball.y - 15, 18, 0, Math.PI * 2);
      ctx.fill();

      // Detalhe interno
      ctx.fillStyle = "rgba(0,0,0,0.2)";
      ctx.beginPath();
      ctx.arc(ball.x + 10, ball.y + 10, 12, 0, Math.PI * 2);
      ctx.fill();
    }

    function update() {
      balls.forEach(ball => {
        ball.x += ball.vx;
        ball.y += ball.vy;

        // Colisão com paredes
        if (ball.x + ball.radius > canvas.width || ball.x - ball.radius < 0) {
          ball.vx *= -1;
        }
        if (ball.y + ball.radius > canvas.height || ball.y - ball.radius < 0) {
          ball.vy *= -1;
        }
      });
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      balls.forEach(ball => {
        drawBall(ball);
        drawSword(ball);
      });
    }

    function gameLoop() {
      update();
      draw();
      requestAnimationFrame(gameLoop);
    }

    // Clique para mudar cores e espadas
    canvas.addEventListener('click', () => {
      changeBalls();
    });

    // Iniciar o jogo
    gameLoop();
  </script>
</body>
</html>
