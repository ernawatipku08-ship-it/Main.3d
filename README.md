<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Poppy Playtime 2D - 80 Levels</title>
    <style>
        /* Desain tampilan dasar game */
        body {
            margin: 0;
            padding: 0;
            background-color: #050505;
            color: #fff;
            font-family: 'Arial Black', Gadget, sans-serif;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            touch-action: none;
        }

        #game-container {
            position: relative;
            border: 5px solid #222;
            background-color: #000;
            box-shadow: 0 0 50px rgba(255, 20, 147, 0.1);
        }

        canvas {
            display: block;
        }

        /* Interface bagian atas (Skor & Level) */
        #ui-top {
            position: absolute;
            top: 10px;
            left: 0;
            width: 100%;
            display: flex;
            justify-content: space-around;
            pointer-events: none;
            font-size: 14px;
            text-shadow: 2px 2px #000;
            z-index: 10;
        }

        #freeze-timer {
            color: #ff3333;
            font-weight: bold;
            display: none;
            position: absolute;
            top: 50px;
            width: 100%;
            text-align: center;
            font-size: 20px;
            animation: pulse 0.5s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        /* Layar Overlay (Menu & Game Over) */
        .overlay {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0, 0, 0, 0.95);
            padding: 30px;
            border: 3px solid #ff1493;
            border-radius: 20px;
            text-align: center;
            width: 80%;
            max-width: 400px;
            z-index: 100;
        }

        h1 { color: #ff1493; margin: 0 0 10px; font-size: 24px; }
        p { font-family: sans-serif; font-size: 14px; color: #ccc; }

        button {
            background: #ff1493;
            color: #000;
            border: none;
            padding: 15px 30px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            margin-top: 20px;
            text-transform: uppercase;
            transition: 0.2s;
        }

        button:hover { background: #fff; }

        #level-up-text {
            position: absolute;
            top: 30%;
            width: 100%;
            text-align: center;
            font-size: 50px;
            color: #00ffff;
            display: none;
            pointer-events: none;
            z-index: 50;
            -webkit-text-stroke: 2px #000;
        }
    </style>
</head>
<body>

    <div id="game-container">
        <canvas id="gameCanvas"></canvas>
        <div id="ui-top">
            <div>LEVEL: <span id="level-val">1</span> / 80</div>
            <div>BONEKA: <span id="score-val">0</span> / <span id="target-val">3</span></div>
        </div>
        <div id="freeze-timer">MOMMY TERHENTI: <span id="timer-sec">5</span>s</div>
        <div id="level-up-text">LEVEL UP!</div>

        <!-- Start Screen -->
        <div id="start-screen" class="overlay">
            <h1>POPPY PLAYTIME 2D</h1>
            <p>Selesaikan 80 Level untuk selamat!</p>
            <p>Gunakan Panah/WASD atau Swipe Layar.</p>
            <p>Ambil <b style="color:#ff3333">BONEKA MERAH</b> untuk menghentikan Mommy selama 5 detik.</p>
            <button onclick="startGame()">MAIN SEKARANG</button>
        </div>

        <!-- Game Over -->
        <div id="game-over" class="overlay" style="display: none;">
            <h1 id="status-h">TERTANGKAP!</h1>
            <p>Gagal di Level: <span id="final-level">1</span></p>
            <button onclick="startGame()">ULANG LAGI</button>
        </div>
    </div>

    <script>
        /**
         * LOGIKA GAME
         */
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const levelVal = document.getElementById('level-val');
        const scoreVal = document.getElementById('score-val');
        const targetVal = document.getElementById('target-val');
        const timerSec = document.getElementById('timer-sec');
        const freezeUI = document.getElementById('freeze-timer');
        const levelText = document.getElementById('level-up-text');

        let gameActive = false;
        let level = 1;
        let score = 0;
        let targetScore = 3;
        let isFrozen = false;
        let freezeTimeLeft = 0;

        // Penyesuaian ukuran layar
        const canvasWidth = Math.min(window.innerWidth - 20, 800);
        const canvasHeight = Math.min(window.innerHeight - 100, 500);
        canvas.width = canvasWidth;
        canvas.height = canvasHeight;

        // Objek Karakter Pemain
        const player = {
            x: 50, y: 50,
            radius: 12,
            speed: 5
        };

        // Objek Musuh (Mommy Long Legs)
        const enemy = {
            x: canvasWidth - 50, y: canvasHeight - 50,
            speed: 2.8,
            color: '#ff1493'
        };

        let yellowToys = [];
        let redToy = null;

        // Input Keyboard
        const keys = {};
        window.addEventListener('keydown', e => keys[e.code] = true);
        window.addEventListener('keyup', e => keys[e.code] = false);

        // Input Sentuh (Mobile)
        let touchActive = false;
        let touchTargetX = 0;
        let touchTargetY = 0;

        canvas.addEventListener('touchstart', handleTouch);
        canvas.addEventListener('touchmove', handleTouch);
        canvas.addEventListener('touchend', () => touchActive = false);

        function handleTouch(e) {
            e.preventDefault();
            touchActive = true;
            touchTargetX = e.touches[0].clientX - canvas.getBoundingClientRect().left;
            touchTargetY = e.touches[0].clientY - canvas.getBoundingClientRect().top;
        }

        // Fungsi membuat boneka secara acak
        function createToy(isRed = false) {
            return {
                x: Math.random() * (canvas.width - 60) + 30,
                y: Math.random() * (canvas.height - 60) + 30,
                radius: 12,
                isRed: isRed
            };
        }

        // Fungsi Memulai Game
        function startGame() {
            level = 1;
            score = 0;
            targetScore = 3;
            isFrozen = false;
            freezeTimeLeft = 0;
            gameActive = true;
            
            player.x = 50; player.y = 50;
            player.speed = 5;
            enemy.x = canvas.width - 50; enemy.y = canvas.height - 50;
            enemy.speed = 2.8;

            initLevel();
            document.getElementById('start-screen').style.display = 'none';
            document.getElementById('game-over').style.display = 'none';
            requestAnimationFrame(gameLoop);
        }

        // Inisialisasi setiap naik level
        function initLevel() {
            score = 0;
            targetScore = 3 + Math.floor(level / 2); 
            yellowToys = [createToy()];
            
            // Peluang muncul boneka merah bertambah seiring level
            redToy = (level > 2 && Math.random() > 0.4) ? createToy(true) : null;
            
            // Kecepatan musuh meningkat tiap level
            player.speed = 5 + (level * 0.1);
            enemy.speed = 2.8 + (level * 0.15);
            
            updateUI();
        }

        function updateUI() {
            levelVal.innerText = level;
            scoreVal.innerText = score;
            targetVal.innerText = targetScore;
            freezeUI.style.display = isFrozen ? 'block' : 'none';
        }

        // Loop utama permainan
        function gameLoop() {
            if (!gameActive) return;

            // Membersihkan layar
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Gerakan - Keyboard
            if (keys['ArrowUp'] || keys['KeyW']) player.y -= player.speed;
            if (keys['ArrowDown'] || keys['KeyS']) player.y += player.speed;
            if (keys['ArrowLeft'] || keys['KeyA']) player.x -= player.speed;
            if (keys['ArrowRight'] || keys['KeyD']) player.x += player.speed;

            // Gerakan - Mobile (Menuju titik sentuh)
            if (touchActive) {
                const angle = Math.atan2(touchTargetY - player.y, touchTargetX - player.x);
                const dist = Math.hypot(touchTargetX - player.x, touchTargetY - player.y);
                if (dist > 5) {
                    player.x += Math.cos(angle) * player.speed;
                    player.y += Math.sin(angle) * player.speed;
                }
            }

            // Batas layar agar pemain tidak keluar
            player.x = Math.max(player.radius, Math.min(canvas.width - player.radius, player.x));
            player.y = Math.max(player.radius, Math.min(canvas.height - player.radius, player.y));

            // Logika Musuh
            if (!isFrozen) {
                const angle = Math.atan2(player.y - enemy.y, player.x - enemy.x);
                enemy.x += Math.cos(angle) * enemy.speed;
                enemy.y += Math.sin(angle) * enemy.speed;
            } else {
                freezeTimeLeft -= 1/60;
                timerSec.innerText = Math.ceil(freezeTimeLeft);
                if (freezeTimeLeft <= 0) {
                    isFrozen = false;
                    updateUI();
                }
            }

            // Gambar Boneka Kuning
            yellowToys.forEach((toy, index) => {
                ctx.fillStyle = '#f1c40f';
                ctx.beginPath();
                ctx.arc(toy.x, toy.y, toy.radius, 0, Math.PI * 2);
                ctx.fill();
                
                // Deteksi Tabrakan
                if (Math.hypot(player.x - toy.x, player.y - toy.y) < player.radius + toy.radius) {
                    yellowToys.splice(index, 1);
                    score++;
                    updateUI();
                    if (score < targetScore) {
                        yellowToys.push(createToy());
                    } else {
                        if (level < 80) {
                            level++;
                            levelText.style.display = 'block';
                            setTimeout(() => levelText.style.display = 'none', 1000);
                            initLevel();
                        } else {
                            winGame();
                        }
                    }
                }
            });

            // Gambar Boneka Merah (Item Pembeku)
            if (redToy) {
                ctx.fillStyle = '#ff3333';
                ctx.beginPath();
                ctx.arc(redToy.x, redToy.y, redToy.radius, 0, Math.PI * 2);
                ctx.fill();
                if (Math.hypot(player.x - redToy.x, player.y - redToy.y) < player.radius + redToy.radius) {
                    redToy = null;
                    isFrozen = true;
                    freezeTimeLeft = 5;
                    updateUI();
                }
            }

            // Gambar Pemain (Bola Biru)
            ctx.fillStyle = '#3498db';
            ctx.beginPath();
            ctx.arc(player.x, player.y, player.radius, 0, Math.PI * 2);
            ctx.fill();
            ctx.strokeStyle = '#fff';
            ctx.stroke();

            // Gambar Musuh
            drawMommy();

            // Cek Kematian (Jika kena Mommy)
            const distEnemy = Math.hypot(player.x - enemy.x, player.y - enemy.y);
            if (distEnemy < player.radius + 15) {
                endGame();
                return;
            }

            requestAnimationFrame(gameLoop);
        }

        // Fungsi menggambar visual Mommy Long Legs
        function drawMommy() {
            ctx.save();
            ctx.translate(enemy.x, enemy.y);
            
            ctx.strokeStyle = enemy.color;
            ctx.lineWidth = 3;
            const walk = isFrozen ? 0 : Date.now() * 0.01;
            for(let i=0; i<8; i++) {
                ctx.beginPath();
                ctx.moveTo(0,0);
                const a = (i/8) * Math.PI * 2 + Math.sin(walk + i) * 0.4;
                ctx.lineTo(Math.cos(a) * 45, Math.sin(a) * 45);
                ctx.stroke();
            }

            ctx.fillStyle = isFrozen ? '#444' : enemy.color;
            ctx.beginPath();
            ctx.arc(0, 0, 18, 0, Math.PI * 2);
            ctx.fill();

            ctx.fillStyle = isFrozen ? '#666' : 'white';
            ctx.beginPath();
            ctx.arc(-6, -4, 4, 0, Math.PI * 2);
            ctx.arc(6, -4, 4, 0, Math.PI * 2);
            ctx.fill();

            ctx.restore();
        }

        function endGame() {
            gameActive = false;
            document.getElementById('game-over').style.display = 'block';
            document.getElementById('status-h').innerText = "TERTANGKAP!";
            document.getElementById('final-level').innerText = level;
        }

        function winGame() {
            gameActive = false;
            document.getElementById('game-over').style.display = 'block';
            document.getElementById('status-h').innerText = "KAMU SELAMAT!";
            document.getElementById('status-h').style.color = "#00ff00";
            document.getElementById('final-level').innerText = "80 (TAMAT)";
        }

        window.addEventListener('resize', () => {
            canvas.width = Math.min(window.innerWidth - 20, 800);
            canvas.height = Math.min(window.innerHeight - 100, 500);
        });

    </script>
</body>
</html>
