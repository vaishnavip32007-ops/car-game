
<!DOCTYPE html>
<html>
<head>
    <title>Car Racing Game</title>

    <style>
        body {
            background: #17202a;
            color: white;
            text-align: center;
            font-family: Arial;
        }

        canvas {
            background: #444;
            border: 4px solid white;
            display: block;
            margin: auto;
        }

        button {
            padding: 12px 25px;
            background: green;
            color: white;
            border: none;
            font-size: 18px;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <h1>🏎️ Car Racing Game</h1>
    <h2>Score: <span id="score">0</span></h2>

    <canvas id="game" width="400" height="600"></canvas>

    <br>
    <button onclick="startGame()">Start Game</button>

    <script>
        const canvas = document.getElementById("game");
        const ctx = canvas.getContext("2d");

        let car = { x: 175, y: 490, w: 50, h: 85 };
        let enemy = { x: 80, y: -100, w: 50, h: 85 };

        let score = 0;
        let running = false;
        let road = 0;
        let keys = {};

        document.addEventListener("keydown", e => {
            keys[e.key] = true;
        });

        document.addEventListener("keyup", e => {
            keys[e.key] = false;
        });

        function drawCar(x, y, color) {
            ctx.fillStyle = color;
            ctx.fillRect(x, y, 50, 85);

            ctx.fillStyle = "lightblue";
            ctx.fillRect(x + 8, y + 12, 34, 22);

            ctx.fillStyle = "black";
            ctx.fillRect(x - 5, y + 15, 6, 20);
            ctx.fillRect(x + 49, y + 15, 6, 20);
            ctx.fillRect(x - 5, y + 55, 6, 20);
            ctx.fillRect(x + 49, y + 55, 6, 20);
        }

        function drawRoad() {
            ctx.fillStyle = "#444";
            ctx.fillRect(0, 0, 400, 600);

            ctx.fillStyle = "white";
            ctx.fillRect(20, 0, 5, 600);
            ctx.fillRect(375, 0, 5, 600);

            ctx.fillStyle = "yellow";

            for (let i = -60; i < 600; i += 120) {
                ctx.fillRect(130, i + road, 5, 60);
                ctx.fillRect(265, i + road, 5, 60);
            }

            road = (road + 5) % 120;
        }

        function collision(a, b) {
            return (
                a.x < b.x + b.w &&
                a.x + a.w > b.x &&
                a.y < b.y + b.h &&
                a.y + a.h > b.y
            );
        }

        function gameLoop() {
            if (!running) return;

            ctx.clearRect(0, 0, 400, 600);

            drawRoad();

            if (keys["ArrowLeft"]) car.x -= 6;
            if (keys["ArrowRight"]) car.x += 6;

            car.x = Math.max(30, Math.min(320, car.x));

            enemy.y += 5;

            if (enemy.y > 600) {
                enemy.y = -100;
                enemy.x = [80, 175, 270][
                    Math.floor(Math.random() * 3)
                ];
                score++;
                document.getElementById("score").innerText = score;
            }

            drawCar(car.x, car.y, "blue");
            drawCar(enemy.x, enemy.y, "red");

            if (collision(car, enemy)) {
                running = false;
                alert("Game Over! Your Score: " + score);
                return;
            }

            requestAnimationFrame(gameLoop);
        }

        function startGame() {
            car.x = 175;
            enemy.y = -100;
            enemy.x = 80;
            score = 0;
            road = 0;

            document.getElementById("score").innerText = 0;

            if (!running) {
                running = true;
                gameLoop();
            }
        }
    </script>

</body>
</html>
