# Neon-Velocity
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Neon Velocity</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #050505;
            font-family: 'Courier New', Courier, monospace;
            touch-action: none; /* Prevent pull-to-refresh on mobile */
        }

        #gameCanvas {
            display: block;
        }

        #ui-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .hud {
            position: absolute;
            top: 20px;
            left: 20px;
            color: white;
            font-size: 20px;
            font-weight: bold;
            text-shadow: 0 0 5px #0ff;
        }

        .shield-status {
            top: 50px;
            left: 20px;
            color: #ff0;
            font-size: 16px;
            text-shadow: 0 0 5px #ff0;
        }

        .dash-status {
            top: 80px;
            left: 20px;
            color: #fff;
            font-size: 16px;
            text-shadow: 0 0 5px #fff;
        }
        
        .multiplier-status {
            top: 110px;
            left: 20px;
            color: #f0f;
            font-size: 18px;
            text-shadow: 0 0 8px #f0f;
            font-weight: bold;
        }

        .gravity-status {
            top: 140px;
            left: 20px;
            color: #555;
            font-size: 16px;
        }

        .high-score {
            top: 20px;
            right: 20px;
            left: auto;
            text-shadow: 0 0 5px #f0f;
        }

        #start-screen, #game-over-screen, #pause-screen {
            background: rgba(0, 0, 0, 0.7);
            padding: 40px;
            border-radius: 10px;
            border: 2px solid #0ff;
            box-shadow: 0 0 20px #0ff;
            pointer-events: auto;
            transition: opacity 0.3s;
        }

        #pause-screen {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        h1 {
            color: #fff;
            margin: 0 0 20px 0;
            font-size: 40px;
            text-transform: uppercase;
            letter-spacing: 5px;
            text-shadow: 2px 2px 0 #f0f, -2px -2px 0 #0ff;
        }

        p {
            color: #ddd;
            margin-bottom: 30px;
            font-size: 18px;
            line-height: 1.5;
        }

        .controls-hint {
            font-size: 14px;
            color: #aaa;
            margin-top: 20px;
            font-style: italic;
        }

        button {
            background: transparent;
            color: #0ff;
            border: 2px solid #0ff;
            padding: 15px 30px;
            font-size: 18px;
            font-family: inherit;
            font-weight: bold;
            cursor: pointer;
            text-transform: uppercase;
            transition: all 0.2s;
            margin-top: 10px;
        }

        button:hover {
            background: #0ff;
            color: #000;
            box-shadow: 0 0 15px #0ff;
        }

        .btn-secondary {
            border-color: #f03;
            color: #f03;
        }
        
        .btn-secondary:hover {
            background: #f03;
            color: #fff;
            box-shadow: 0 0 15px #f03;
        }

        .hidden {
            display: none !important;
            opacity: 0;
            pointer-events: none;
        }
    </style>
</head>
<body>

    <canvas id="gameCanvas"></canvas>

    <div id="ui-layer">
        <div id="score-display" class="hud hidden">SCORE: 0</div>
        <div id="shield-display" class="hud shield-status hidden">SHIELD: OFF</div>
        <div id="dash-display" class="hud dash-status hidden">DASH: READY</div>
        <div id="multiplier-display" class="hud multiplier-status hidden">x1</div>
        <div id="gravity-display" class="hud gravity-status hidden">GRAVITY: NORMAL</div>
        <div id="high-score-display" class="hud high-score">BEST: 0</div>

        <div id="start-screen">
            <h1>Neon Velocity 2.2</h1>
            <p>
                <strong>JUMP/FLY:</strong> Space / Tap (Tap repeatedly to fly)<br>
                <strong>DASH ATTACK:</strong> Shift / Right-Click / Swipe Right<br>
                <strong>GRAVITY SHIFT:</strong> C / Long Press
            </p>
            <button id="start-btn">Initiate Run</button>
            <p class="controls-hint">Use Gravity Shift to fine-tune your aerial maneuvers!</p>
        </div>

        <div id="pause-screen" class="hidden">
            <h1>PAUSED</h1>
            <button id="resume-btn">Resume</button>
            <button id="home-btn-pause" class="btn-secondary">Quit to Menu</button>
        </div>

        <div id="game-over-screen" class="hidden">
            <h1>CRITICAL FAILURE</h1>
            <p id="final-score">Score: 0</p>
            <button id="restart-btn">Retry</button>
            <button id="home-btn-over" class="btn-secondary">Main Menu</button>
        </div>
    </div>

    <script>
        // --- Configuration & Constants ---
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d', { alpha: false }); 

        // Multiplier Constants
        const MULTIPLIER_DECAY_RATE = 0.005; 
        const MULTIPLIER_DASH_BONUS = 0.5;
        const MULTIPLIER_LASER_BONUS = 3.0;
        const MULTIPLIER_POWERUP_BONUS = 1.0;

        // Gravity Constants
        const GRAVITY_NORMAL = 0.6;
        const GRAVITY_LOW = 0.2;
        const GRAVITY_COOLDOWN_FRAMES = 90;

        let animationId;
        let lastTime = 0;
        let score = 0;
        let highScore = localStorage.getItem('neonVelocityHighScore') || 0;
        let gameSpeed = 5;
        let isGameOver = false;
        let isPlaying = false;
        let isPaused = false;
        let hasShield = false;
        let gridOffset = 0;
        let menuIdling = true; 
        let scoreMultiplier = 1;
        
        // New Mechanics
        let gameHue = 0; // Dynamic color cycle
        let shake = 0;   // Screen shake intensity

        // Adaptive scaling variables
        let width, height;

        // Game Entities
        const player = {
            x: 50,
            y: 0,
            size: 20,
            dy: 0, 
            gravity: GRAVITY_NORMAL,
            jumpStrength: -12,
            color: '#0ff',
            trail: [],
            rotation: 0,
            jumpCount: 0,
            maxJumps: Infinity, 
            isDashing: false,
            dashTimer: 0,
            dashCooldown: 0,
            isFloating: false, // New state for low gravity
            gravityCooldown: 0 // New cooldown
        };

        const obstacles = [];
        const powerups = [];
        const particles = [];
        const stars = []; 

        // DOM Elements
        const startScreen = document.getElementById('start-screen');
        const gameOverScreen = document.getElementById('game-over-screen');
        const pauseScreen = document.getElementById('pause-screen');
        const scoreDisplay = document.getElementById('score-display');
        const shieldDisplay = document.getElementById('shield-display');
        const dashDisplay = document.getElementById('dash-display');
        const multiplierDisplay = document.getElementById('multiplier-display');
        const gravityDisplay = document.getElementById('gravity-display'); // New UI
        const highScoreDisplay = document.getElementById('high-score-display');
        const finalScoreDisplay = document.getElementById('final-score');
        const startBtn = document.getElementById('start-btn');
        const restartBtn = document.getElementById('restart-btn');
        const resumeBtn = document.getElementById('resume-btn');
        const homeBtnPause = document.getElementById('home-btn-pause');
        const homeBtnOver = document.getElementById('home-btn-over');

        // --- Initialization ---
        function resize() {
            width = window.innerWidth;
            height = window.innerHeight;
            canvas.width = width;
            canvas.height = height;
            if(!isPlaying) player.y = height / 2;
        }

        window.addEventListener('resize', resize);
        resize();

        highScoreDisplay.textContent = `BEST: ${Math.floor(highScore)}`;

        // --- Input Handling ---
        let touchStartTimestamp = 0;

        function gravityToggle() {
            if (!isPlaying || isPaused || isGameOver || player.dashCooldown > 0) return;
            
            if (player.gravityCooldown <= 0) {
                player.isFloating = !player.isFloating;
                // Set the correct gravity based on the new state
                player.gravity = player.isFloating ? GRAVITY_LOW : GRAVITY_NORMAL;

                // Only apply cooldown when activating floating mode or switching back to normal
                if (player.isFloating) {
                    player.gravityCooldown = GRAVITY_COOLDOWN_FRAMES; 
                    shake = 2;
                } else {
                    player.gravityCooldown = Math.floor(GRAVITY_COOLDOWN_FRAMES / 3); // Shorter cooldown when turning off
                }
            }
        }

        function handleInput(e) {
            // Pause Toggle
            if (isPlaying && !isGameOver && e.type === 'keydown' && (e.code === 'KeyP' || e.code === 'Escape')) {
                togglePause();
                return;
            }

            // Gravity Toggle
            if (e.type === 'keydown' && e.code === 'KeyC') {
                gravityToggle();
                return;
            }

            // Dash Check (Keys)
            if (e.type === 'keydown' && (e.code === 'ShiftLeft' || e.code === 'ShiftRight' || e.code === 'ArrowRight')) {
                dash();
                return;
            }
            
            // Prevent context menu on right click
            if (e.type === 'contextmenu') {
                e.preventDefault();
                dash();
                return;
            }

            // Filter irrelevant keys (Only Space and Up Arrow pass this point)
            if (e.type === 'keydown' && e.code !== 'Space' && e.code !== 'ArrowUp') return;
            
            if (e.type === 'keydown') e.preventDefault(); 

            if (isPaused) return;

            // Simplified State Logic - Removed strict target checks
            if (menuIdling) {
                startGame();
            } else if (isGameOver) {
                resetGame();
            } else if (isPlaying) {
                jump();
            }
        }

        function togglePause() {
            isPaused = !isPaused;
            if(isPaused) {
                pauseScreen.classList.remove('hidden');
            } else {
                pauseScreen.classList.add('hidden');
            }
        }

        function dash() {
            if (!isPlaying || isPaused || isGameOver) return;
            
            if (player.dashCooldown <= 0) {
                player.isDashing = true;
                player.dashTimer = 15; // Duration in frames approx
                player.dashCooldown = 100; // Cooldown frames
                player.dy = 0; // Float while dashing
                shake = 5;
                
                // Burst particles
                for(let i=0; i<10; i++) {
                     createParticle(player.x, player.y, '#fff', 4);
                }
            }
        }

        function jump() {
            // Since maxJumps is Infinity, this check allows unlimited jumps/flight
            if (player.jumpCount < player.maxJumps) { 
                player.dy = player.jumpStrength;
                player.rotation = 0; // Reset rotation for flip visual
                
                // Visuals 
                const color = '#fff';
                for(let i=0; i<5; i++) {
                    createParticle(player.x, player.y + player.size, color, 2);
                }
            }
        }

        document.addEventListener('keydown', handleInput);
        document.addEventListener('contextmenu', handleInput); // Right click support
        
        // Touch gestures
        let touchstartX = 0;
        let touchstartY = 0;
        
        document.addEventListener('touchstart', (e) => {
            touchstartX = e.changedTouches[0].screenX;
            touchstartY = e.changedTouches[0].screenY;
            touchStartTimestamp = Date.now(); // Record start time
            if(e.target.tagName !== 'BUTTON') handleInput(e); // Treat tap as jump start
        }, {passive: false});

        document.addEventListener('touchend', (e) => {
            let touchendX = e.changedTouches[0].screenX;
            let touchendY = e.changedTouches[0].screenY;
            handleGesture(touchendX, touchendY);
        }, {passive: false});
        
        document.addEventListener('touchcancel', (e) => {
            // Check for long press on touch cancel (simulating tap-and-hold/long press)
            if (Date.now() - touchStartTimestamp > 500 && isPlaying) {
                gravityToggle();
            }
        }, {passive: false});

        function handleGesture(endX, endY) {
            if(!isPlaying) return;
            const duration = Date.now() - touchStartTimestamp;

            if (endX > touchstartX + 50) { // Swipe Right
                dash();
            } 
            // If the tap was held down for a long press
            else if (duration > 500) {
                gravityToggle();
            }
        }

        document.addEventListener('mousedown', (e) => {
             if(e.button === 2) { // Right click
                 dash();
             } else if(e.target.tagName !== 'BUTTON') {
                 handleInput(e);
             }
        });

        startBtn.addEventListener('click', startGame);
        restartBtn.addEventListener('click', resetGame);
        resumeBtn.addEventListener('click', togglePause);
        homeBtnPause.addEventListener('click', goToMenu);
        homeBtnOver.addEventListener('click', goToMenu);

        function goToMenu() {
            isPaused = false;
            isPlaying = false;
            isGameOver = false;
            menuIdling = true;
            
            pauseScreen.classList.add('hidden');
            gameOverScreen.classList.add('hidden');
            scoreDisplay.classList.add('hidden');
            shieldDisplay.classList.add('hidden');
            dashDisplay.classList.add('hidden');
            multiplierDisplay.classList.add('hidden');
            gravityDisplay.classList.add('hidden');
            
            startScreen.classList.remove('hidden');
            
            player.y = height / 2;
            obstacles.length = 0;
            powerups.length = 0;
            particles.length = 0;
            scoreMultiplier = 1;
            player.isFloating = false;
            player.gravity = GRAVITY_NORMAL;
            player.gravityCooldown = 0;
        }

        // --- Game Logic ---

        function createParticle(x, y, color, speedMulti = 1) {
            particles.push({
                x: x,
                y: y,
                vx: (Math.random() - 0.5) * 10 * speedMulti,
                vy: (Math.random() - 0.5) * 10 * speedMulti,
                life: 1.0,
                color: color,
                size: Math.random() * 4 + 1
            });
        }

        function spawnObstacle() {
            // Increased complexity: 10% chance of a Laser Wall after score 100
            const isLaser = Math.random() < 0.1 && score > 100;
            
            if (isLaser) {
                 // Laser wall properties (spans entire screen vertically)
                obstacles.push({
                    x: width,
                    y: 0,
                    w: 15,
                    h: height,
                    type: 'laser',
                    passed: false
                });
                return;
            }

            // Standard Obstacle Logic
            const size = Math.random() * 40 + 20;
            const type = Math.random() > 0.5 ? 'ground' : 'float';
            let yPos;

            if (type === 'ground') {
                // Ground obstacle starts at the floor
                yPos = height - size;
            } else {
                // Floating obstacle anywhere above the floor
                yPos = Math.random() * (height - 200) + 50;
            }

            obstacles.push({
                x: width,
                y: yPos,
                w: size,
                h: size,
                type: 'block', // Renamed type for clarity
                passed: false
            });

            // 20% chance to spawn a powerup above the block
            if (Math.random() > 0.8) {
                spawnPowerup(width + size + 50, yPos - 100);
            }
        }

        function spawnPowerup(x, y) {
            if(y < 50) y = 50;
            if(y > height - 50) y = height - 50;
            
            powerups.push({
                x: x,
                y: y,
                size: 15,
                baseY: y,
                offset: Math.random() * Math.PI * 2
            });
        }

        function initBackground() {
            stars.length = 0;
            for(let i=0; i<60; i++) {
                stars.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    size: Math.random() * 2 + 1,
                    speed: Math.random() * 0.8 + 0.2
                });
            }
        }

        function startGame() {
            startScreen.classList.add('hidden');
            scoreDisplay.classList.remove('hidden');
            shieldDisplay.classList.remove('hidden');
            dashDisplay.classList.remove('hidden');
            multiplierDisplay.classList.remove('hidden');
            gravityDisplay.classList.remove('hidden'); // Show new UI
            
            if(stars.length === 0) initBackground();
            
            player.y = height / 2;
            player.dy = 0;
            player.trail = [];
            player.jumpCount = 0;
            player.dashCooldown = 0;
            player.isDashing = false;
            player.isFloating = false;
            player.gravity = GRAVITY_NORMAL;
            player.gravityCooldown = 0;
            
            score = 0;
            scoreMultiplier = 1;
            gameSpeed = 7; // Faster start
            hasShield = false;
            updateShieldUI();
            obstacles.length = 0;
            powerups.length = 0;
            particles.length = 0;
            
            isPlaying = true;
            isGameOver = false;
            isPaused = false;
            menuIdling = false;
            shake = 0;
        }

        function resetGame() {
            gameOverScreen.classList.add('hidden');
            startGame();
        }

        function updateShieldUI() {
            shieldDisplay.textContent = hasShield ? "SHIELD: ACTIVE" : "SHIELD: OFF";
            shieldDisplay.style.color = hasShield ? "#ff0" : "#777";
            shieldDisplay.style.textShadow = hasShield ? "0 0 10px #ff0" : "none";
        }

        function updateGravityUI() {
            if (player.isFloating) {
                gravityDisplay.textContent = "GRAVITY: FLOAT";
                gravityDisplay.style.color = "#00ffcc";
                gravityDisplay.style.textShadow = "0 0 8px #00ffcc";
            } else if (player.gravityCooldown > 0) {
                const time = Math.ceil(player.gravityCooldown / 10);
                gravityDisplay.textContent = `GRAVITY: COOLDOWN (${time}s)`;
                gravityDisplay.style.color = "#555";
                gravityDisplay.style.textShadow = "none";
            } else {
                gravityDisplay.textContent = "GRAVITY: READY";
                gravityDisplay.style.color = "#fff";
                gravityDisplay.style.textShadow = "0 0 5px #fff";
            }
        }

        function gameOver() {
            isPlaying = false;
            isGameOver = true;
            shieldDisplay.classList.add('hidden');
            dashDisplay.classList.add('hidden');
            multiplierDisplay.classList.add('hidden');
            gravityDisplay.classList.add('hidden');
            shake = 20; // Big impact
            
            // Explosion effect
            for(let i=0; i<50; i++) {
                createParticle(player.x, player.y, `hsl(${gameHue}, 100%, 50%)`, 3);
            }

            if (score > highScore) {
                highScore = score;
                localStorage.setItem('neonVelocityHighScore', highScore);
                highScoreDisplay.textContent = `BEST: ${Math.floor(highScore)}`;
            }

            finalScoreDisplay.textContent = `Score: ${Math.floor(score)}`;
            gameOverScreen.classList.remove('hidden');
            scoreDisplay.classList.add('hidden');
        }

        // --- The Loop ---
        function gameLoop(timestamp) {
            const deltaTime = timestamp - lastTime;
            lastTime = timestamp;

            if (isPaused) {
            } else if (isPlaying) {
                updateGame(deltaTime);
            } else {
                updateMenu(deltaTime);
            }

            draw();
            animationId = requestAnimationFrame(gameLoop);
        }

        function updateMenu(deltaTime) {
            gameHue += 0.5;
            stars.forEach(star => {
                star.x -= star.speed;
                if(star.x < 0) star.x = width;
            });
            gridOffset = (gridOffset - 2) % 100;
            
            if(menuIdling) {
                player.y = (height/2) + Math.sin(Date.now() / 400) * 30;
                player.rotation += 0.02;
            }
            updateParticles();
            shake *= 0.9;
        }

        function updateGame(deltaTime) {
            gameHue += 0.2; // Color cycling
            gameSpeed += 0.002; 
            gridOffset = (gridOffset - gameSpeed) % 100;
            shake *= 0.9; // Shake decay

            // 1. Update Player
            
            // Cooldowns
            if (player.dashCooldown > 0) player.dashCooldown--;
            if (player.gravityCooldown > 0) player.gravityCooldown--;

            // Dash Logic
            if (player.isDashing) {
                player.dashTimer--;
                player.dy = 0;
                gameSpeed += 0.2; // Temporary speed boost feel
                if (player.dashTimer <= 0) {
                    player.isDashing = false;
                    player.dy = -5; // Little pop up after dash
                }
            } else {
                 player.dy += player.gravity; // Use dynamic gravity
                 player.y += player.dy;
            }
            
            // Re-check gravity state if cooldown ends
            if (player.gravityCooldown === 0 && player.gravity !== GRAVITY_NORMAL) {
                 player.isFloating = false;
                 player.gravity = GRAVITY_NORMAL;
            }

            // Update Dash and Gravity UI
            updateDashUI();
            updateGravityUI();


            // Rotation
            if (player.isDashing) {
                player.rotation += 0.5;
            } else if (!isOnGround()) {
                player.rotation += 0.15; // Flip while jumping
            } else {
                // Snap to 0 when on ground
                player.rotation = player.rotation * 0.8;
            }

            // Bounds check
            if (player.y + player.size > height) {
                player.y = height - player.size;
                player.dy = 0;
                player.jumpCount = 0; // Reset jumps on ground
                
                // Dash into floor?
                if(player.isDashing) {
                    player.y = height - player.size - 5; // bounce
                } else {
                    gameOver();
                }
            }
            if (player.y < 0) {
                player.y = 0;
                player.dy = 0;
            }

            // Player Trail
            if (player.isDashing || Math.random() > 0.5 || player.isFloating) {
                let h = player.isFloating ? 180 : gameHue;
                player.trail.push({x: player.x, y: player.y, h: h});
            }
            if (player.trail.length > 20) player.trail.shift();

            // 2. Background
            stars.forEach(star => {
                star.x -= star.speed + (gameSpeed * 0.1);
                if(star.x < 0) star.x = width;
            });

            // 3. Obstacles
            // Spawn logic uses game speed to ensure density remains consistent
            if (obstacles.length === 0 || width - obstacles[obstacles.length - 1].x > (400 - gameSpeed * 5)) {
                spawnObstacle();
            }

            for (let i = obstacles.length - 1; i >= 0; i--) {
                let obs = obstacles[i];
                obs.x -= gameSpeed;

                // Collision Detection
                if (
                    player.x < obs.x + obs.w &&
                    player.x + player.size > obs.x &&
                    player.y < obs.y + obs.h &&
                    player.y + player.size > obs.y
                ) {
                    if (obs.type === 'laser') {
                        if (player.isDashing) {
                            // DASH SMASH - Laser destroyed
                            shake = 15;
                            score += 150 * scoreMultiplier;
                            scoreMultiplier += MULTIPLIER_LASER_BONUS; // Huge multiplier boost for risk
                            // Explosion
                            for(let k=0; k<30; k++) createParticle(obs.x + obs.w/2, obs.y + obs.h/2, '#f0f', 4);
                            obstacles.splice(i, 1);
                            continue; // Obstacle destroyed, move to next check
                        } else {
                            gameOver(); // Instant death from laser
                        }
                    } 
                    else if (obs.type === 'block') {
                        if (player.isDashing) {
                            // DASH SMASH - Standard Block destroyed
                            shake = 10;
                            score += 50 * scoreMultiplier;
                            scoreMultiplier += MULTIPLIER_DASH_BONUS;
                            // Explosion
                            for(let k=0; k<15; k++) createParticle(obs.x + obs.w/2, obs.y + obs.h/2, '#fff', 3);
                            obstacles.splice(i, 1);
                        }
                        else if (hasShield) {
                            hasShield = false;
                            updateShieldUI();
                            shake = 5;
                            for(let k=0; k<10; k++) createParticle(obs.x + obs.w/2, obs.y + obs.h/2, '#f03', 3);
                            obstacles.splice(i, 1);
                        } else {
                            gameOver();
                        }
                    }
                }

                if (obs.x + obs.w < 0) {
                    obstacles.splice(i, 1);
                    score += 10 * scoreMultiplier;
                }
            }

            // 3.5 Powerups
            for (let i = powerups.length - 1; i >= 0; i--) {
                let p = powerups[i];
                p.x -= gameSpeed;
                p.offset += 0.1;
                p.y = p.baseY + Math.sin(p.offset) * 10; 

                const dx = (player.x + player.size/2) - p.x;
                const dy = (player.y + player.size/2) - p.y;
                const dist = Math.sqrt(dx*dx + dy*dy);

                if (dist < player.size + p.size) {
                    hasShield = true;
                    scoreMultiplier += MULTIPLIER_POWERUP_BONUS;
                    updateShieldUI();
                    for(let k=0; k<5; k++) createParticle(p.x, p.y, '#ff0', 2);
                    powerups.splice(i, 1);
                }
                else if (p.x < -20) {
                    powerups.splice(i, 1);
                }
            }

            // 4. Multiplier Decay
            scoreMultiplier = Math.max(1, scoreMultiplier - MULTIPLIER_DECAY_RATE);
            
            updateParticles();
            
            // Score update using multiplier
            score += (gameSpeed * 0.01) * Math.floor(scoreMultiplier);
            scoreDisplay.textContent = `SCORE: ${Math.floor(score)}`;
            multiplierDisplay.textContent = `x${Math.floor(scoreMultiplier)}`;
        }
        
        function updateDashUI() {
            if (player.dashCooldown <= 0) {
                dashDisplay.textContent = "DASH: READY";
                dashDisplay.style.color = "#0f0";
                dashDisplay.style.textShadow = "0 0 10px #0f0";
            } else {
                dashDisplay.textContent = `DASH: ${Math.ceil(player.dashCooldown/10)}s`;
                dashDisplay.style.color = "#555";
                dashDisplay.style.textShadow = "none";
            }
        }


        function isOnGround() {
            return player.y >= height - player.size - 5;
        }
        
        function updateParticles() {
            for (let i = particles.length - 1; i >= 0; i--) {
                let p = particles[i];
                p.x += p.vx;
                p.y += p.vy;
                p.life -= 0.03;
                if (p.life <= 0) particles.splice(i, 1);
            }
        }

        function draw() {
            // Apply screenshake
            ctx.save();
            if (shake > 0.5) {
                const dx = Math.random() * shake - shake / 2;
                const dy = Math.random() * shake - shake / 2;
                ctx.translate(dx, dy);
            }

            // Clear Screen
            ctx.fillStyle = '#050505';
            ctx.fillRect(-10, -10, width+20, height+20); // Oversize for shake

            // Dynamic Grid Color
            const gridColor = `hsla(${gameHue}, 100%, 50%, 0.2)`;
            const playerFloorColor = `hsl(${gameHue}, 100%, 50%)`;

            // Draw Background Grid
            ctx.strokeStyle = gridColor;
            ctx.lineWidth = 2;
            ctx.beginPath();
            for (let x = gridOffset; x < width; x += 100) {
                if(x < 0) continue; 
                ctx.moveTo(x, 0);
                ctx.lineTo(x, height);
            }
            for (let y = 0; y < height; y += 100) {
                ctx.moveTo(0, y);
                ctx.lineTo(width, y);
            }
            ctx.stroke();

            // Draw Stars
            ctx.fillStyle = '#555';
            stars.forEach(star => {
                ctx.beginPath();
                ctx.arc(star.x, star.y, star.size, 0, Math.PI*2);
                ctx.fill();
            });

            // Draw Trail
            if (player.trail.length > 0) {
                ctx.lineWidth = player.size;
                ctx.lineCap = 'round';
                for(let i=0; i<player.trail.length-1; i++) {
                    const p1 = player.trail[i];
                    const p2 = player.trail[i+1];
                    // Trail color logic: Green for float mode, dynamic for normal
                    const trailHue = p1.h === 180 ? 180 : p1.h; 
                    const trailColor = `hsla(${trailHue}, 100%, 50%, ${i/player.trail.length * 0.5})`;
                    ctx.strokeStyle = trailColor;
                    ctx.beginPath();
                    ctx.moveTo(p1.x + player.size/2, p1.y + player.size/2);
                    ctx.lineTo(p2.x + player.size/2, p2.y + player.size/2);
                    ctx.stroke();
                }
            }
            
            // Draw Obstacles
            obstacles.forEach(obs => {
                if (obs.type === 'laser') {
                    // Draw a pulsing laser wall
                    const pulse = 0.6 + Math.sin(Date.now() / 150) * 0.4;
                    ctx.shadowBlur = 40 * pulse;
                    ctx.shadowColor = '#f0f';
                    ctx.fillStyle = `rgba(255, 0, 255, ${0.4 + pulse * 0.2})`;
                    ctx.fillRect(obs.x, 0, obs.w, height);
                    
                    // Draw a stark cross-hatch effect over the laser
                    ctx.strokeStyle = '#ff3333';
                    ctx.lineWidth = 2;
                    ctx.beginPath();
                    ctx.moveTo(obs.x, 0);
                    ctx.lineTo(obs.x + obs.w, height);
                    ctx.moveTo(obs.x + obs.w, 0);
                    ctx.lineTo(obs.x, height);
                    ctx.stroke();

                    ctx.shadowBlur = 0; // Reset for other objects
                } else if (obs.type === 'block') {
                    // Draw standard block
                    ctx.shadowBlur = 10;
                    ctx.shadowColor = '#f03';
                    ctx.fillStyle = '#f03';
                    ctx.fillRect(obs.x, obs.y, obs.w, obs.h);
                }
            });
            
            // Draw Powerups
            ctx.shadowBlur = 15;
            ctx.shadowColor = '#ff0';
            ctx.fillStyle = '#ff0';
            powerups.forEach(p => {
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size/2, 0, Math.PI*2);
                ctx.fill();
            });
            
            // Reset shadow
            ctx.shadowBlur = 0; 


            // Draw Player
            if (!isGameOver || particles.length > 0 || menuIdling) {
                ctx.save();
                ctx.translate(player.x + player.size/2, player.y + player.size/2);
                
                // Shield Aura (Yellow)
                if(hasShield) {
                    ctx.beginPath();
                    ctx.strokeStyle = `rgba(255, 255, 0, ${0.5 + Math.sin(Date.now()/100)*0.3})`;
                    ctx.lineWidth = 2;
                    ctx.arc(0, 0, player.size * 1.5, 0, Math.PI*2);
                    ctx.stroke();
                }

                ctx.rotate(player.rotation);
                
                // Player Color based on state
                let playerFillColor = playerFloorColor;
                let playerGlowColor = playerFloorColor;
                
                if (player.isDashing) {
                    playerFillColor = '#fff';
                    playerGlowColor = '#fff';
                } else if (player.isFloating) {
                    playerFillColor = '#00ffcc'; // Cyan/Green for float
                    playerGlowColor = '#00ffcc';
                }

                ctx.fillStyle = playerFillColor;
                ctx.shadowBlur = 20;
                ctx.shadowColor = playerGlowColor;
                ctx.fillRect(-player.size/2, -player.size/2, player.size, player.size);
                ctx.restore();
            }

            // Draw Floor Line
            ctx.strokeStyle = playerFloorColor;
            ctx.lineWidth = 3;
            ctx.shadowBlur = 10;
            ctx.shadowColor = playerFloorColor;
            ctx.beginPath();
            ctx.moveTo(0, height);
            ctx.lineTo(width, height);
            ctx.stroke();
            ctx.shadowBlur = 0;

            // Draw Particles
            particles.forEach(p => {
                ctx.fillStyle = p.color;
                ctx.globalAlpha = p.life;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size, 0, Math.PI*2);
                ctx.fill();
                ctx.globalAlpha = 1.0;
            });

            ctx.restore(); // Restore shake transform
        }

        // Initial setup
        initBackground();
        requestAnimationFrame(gameLoop); 

    </script>
</body>
</html>
