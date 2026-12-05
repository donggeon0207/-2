<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>2D 좀비 생존</title>
    <style>
        body { background: #111; color: white; text-align: center; font-family: sans-serif; }
        canvas { background: #2d4c1e; border: 3px solid #fff; display: block; margin: 10px auto; }
        #ui { font-size: 18px; font-weight: bold; }
        
        .screen {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.85);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 20;
        }
        .screen h1 { color: #ff4d4d; font-size: 40px; margin-bottom: 10px; }
        .rules { 
            background: #222; 
            padding: 20px 40px; 
            border: 2px solid gold; 
            border-radius: 10px; 
            font-size: 18px; 
            line-height: 1.8; 
            text-align: left; 
            margin-bottom: 20px;
        }
        .main-btn {
            background: gold; color: black; font-size: 20px; font-weight: bold;
            padding: 12px 30px; border: none; border-radius: 5px; cursor: pointer; margin: 8px;
            width: 250px;
        }
        .main-btn:hover { background: #ffcc00; }

        #gameOverScreen, #pauseScreen, #settingsScreen { display: none; }

        #weaponSelect {
            display: none;
            position: fixed;
            top: 50%; left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0, 0, 0, 0.95);
            padding: 25px;
            border: 3px solid gold;
            border-radius: 10px;
            z-index: 30;
        }
        #levelUpText { color: gold; font-size: 22px; margin-bottom: 15px; font-weight: bold; }
        .weapon-btn {
            background: #444; color: white; border: 2px solid white;
            padding: 12px 20px; margin: 8px; cursor: pointer; font-size: 16px; display: block; width: 300px;
            border-radius: 5px;
        }
        .weapon-btn:hover { background: #666; border-color: gold; }
    </style>
</head>
<body>

    <div id="startScreen" class="screen">
        <h1>🧟 2D 좀비 생존 게임 🧟</h1>
        <div class="rules">
            <p>안녕하세요 좀비게임입니다</p>
            <p>1. WASD로 움직이고 마우스 좌클릭으로 공격!</p>
            <p>2. 레벨업하면 무기 선택</p>
            <p>3. 100 WAVE 까지 살아남기</p>
        </div>
        <button class="main-btn" onclick="startGame()">게임 시작</button>
    </div>

    <div id="pauseScreen" class="screen">
        <h1>일시정지</h1>
        <button class="main-btn" onclick="resumeGame()">이어서 하기</button>
        <button class="main-btn" onclick="openSettings()">설정</button>
        <button class="main-btn" onclick="goToTitle()">다시 시작</button>
    </div>

    <div id="settingsScreen" class="screen">
        <h1>설정</h1>
        <div class="rules" style="text-align: center;">
            <p><label><input type="checkbox" id="bgmToggle" checked onchange="toggleBGM()"> 배경음악 켜기/끄기</label></p>
            <p>볼륨 조절: <input type="range" id="volumeSlider" min="0" max="1" step="0.1" value="0.5" oninput="changeVolume()"></p>
        </div>
        <button class="main-btn" onclick="closeSettings()">돌아가기</button>
    </div>

    <div id="gameOverScreen" class="screen">
        <h1>아쉽네요</h1>
        <button class="main-btn" onclick="restartGame()">다시 도전!</button>
    </div>

    <h2>2D 좀비 생존 게임</h2>
    <div id="ui">레벨: 1 | 체력: 100/100 | 경험치: 0/5 | 웨이브: 1 (처치: 0/5) | 무기: 기본 권총</div>
    <canvas id="canvas" width="1200" height="700"></canvas>

    <div id="weaponSelect">
        <div id="levelUpText">레벨업! 레벨 2가 되었습니다!</div>
        <p>사용할 무기를 하나 고르세요:</p>
        <button class="weapon-btn" id="btn0" onclick="selectWeapon(0)"></button>
        <button class="weapon-btn" id="btn1" onclick="selectWeapon(1)"></button>
        <button class="weapon-btn" id="btn2" onclick="selectWeapon(2)"></button>
    </div>

    <script>
        const canvas = document.getElementById("canvas");
        const ctx = canvas.getContext("2d");

        let gameStarted = false;
        let isPaused = false;
        let isGameOver = false;

        let audioCtx = null;
        let gainNode = null;
        let isBgmOn = true;

        function initBGM() {
            if (audioCtx) return;
            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            gainNode = audioCtx.createGain();
            gainNode.gain.value = document.getElementById("volumeSlider").value;
            gainNode.connect(audioCtx.destination);
            
            const notes = [110, 123.47, 98.00, 82.41];
            let index = 0;

            setInterval(() => {
                if (!gameStarted || isPaused || isGameOver || !isBgmOn) return;
                let osc = audioCtx.createOscillator();
                let noteGain = audioCtx.createGain();
                
                osc.type = "sawtooth";
                osc.frequency.setValueAtTime(notes[index], audioCtx.currentTime);
                
                noteGain.gain.setValueAtTime(0.05, audioCtx.currentTime);
                noteGain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 1.5);
                
                osc.connect(noteGain);
                noteGain.connect(gainNode);
                
                osc.start();
                osc.stop(audioCtx.currentTime + 1.5);

                index = (index + 1) % notes.length;
            }, 1200);
        }

        function toggleBGM() {
            isBgmOn = document.getElementById("bgmToggle").checked;
        }

        function changeVolume() {
            if (gainNode && audioCtx) {
                gainNode.gain.value = document.getElementById("volumeSlider").value;
            }
        }

        let player = { 
            x: 600, y: 350, size: 20, speed: 3, 
            hp: 100, maxHp: 100, 
            level: 1, exp: 0, maxExp: 5, kills: 0, wave: 1, waveKills: 0,
            weapon: { name: "기본 권총", damage: 1, speed: 7, color: "yellow", fireRate: 15, type: "pistol" }
        };

        function getTargetKills() {
            return player.wave * 5;
        }

        const colors = ["yellow", "orange", "red", "cyan", "purple", "lightblue", "orangered", "gray", "pink", "gold", "lime", "magenta", "white", "brown", "teal"];
        const weaponNames = [
            "기본 권총", "나무 몽둥이", "녹슨 단검", "돌멩이 투척기", "낡은 슬링샷", "연습용 활", "표창", "대나무 창", "헌 권총", "산탄총 초급",
            "기관단총", "화염병", "사냥용 라이플", "석궁", "더블 바럴 샷건", "돌격 소총", "기관총", "유탄 발사기", "레이저 건", "플라즈마 볼",
            "얼음 총", "화염 총", "스파이크 건", "에너지 볼트", "황금 총", "플라즈마 라이플", "펄스 건", "전기 충격기", "중기관총", "화염 방사기",
            "냉동포", "산소 폭탄", "미니개틀링", "플라즈마 캐논", "다이너마이트", "수류탄 발사기", "초음파 총", "레일건", "고속 크로스보우", "독극물 분사기",
            "플라스마 소총", "중력 폭탄기", "자석 총", "플라즈마 샷건", "이온 캐논", "광자포", "반자동 스나이퍼", "연발 석궁", "플라즈마 블래스터", "암흑 에너지 건",
            "빛의 검", "어둠의 단검", "태양의 창", "달빛의 활", "별똥별 총", "유성 폭격기", "블랙홀 건", "화이트홀 포", "초신성 캐논", "은하수 총",
            "타이탄 개틀링", "드래곤 브레스", "피닉스 플레어", "프로스트 바이이트", "블리자드 캐논", "썬더볼트", "라이트닝 스톰", "토네이도 건", "지진파 발생기", "마그마 포",
            "용암 분출기", "독거미 총", "전갈의 침", "상어 이빨 총", "악어 턱 크러셔", "고릴라 펀처", "곰덫 발사기", "독수리 눈", "상급 헌터 건", "엘리트 저격총",
            "마스터 블래스터", "챔피언 소총", "레전드 기관총", "신화의 창", "파괴자의 낫", "심판의 검", "구원자의 빛", "천상의 나팔", "지옥의 횃불", "악마의 뿔",
            "수호자의 방패포", "영웅의 검", "왕의 권총", "제왕의 캐논", "황제의 심판", "신들의 무기", "우주 정복자", "차원 파괴포", "시간 역행기", "절대자의 총"
        ];

        const allWeapons = [];
        for (let i = 0; i < 100; i++) {
            let t = "pistol";
            if (i % 5 === 1) t = "shotgun";
            else if (i % 5 === 2) t = "machinegun";
            else if (i % 5 === 3) t = "laser";
            else if (i % 5 === 4) t = "cannon";

            allWeapons.push({
                name: weaponNames[i],
                damage: parseFloat((1 + i * 0.1).toFixed(1)),
                speed: 5 + (i % 10),
                color: colors[i % colors.length],
                fireRate: Math.max(3, 15 - Math.floor(i / 10)),
                type: t
            });
        }
        allWeapons[0].type = "pistol";

        const scenery = [];
        for (let i = 0; i < 30; i++) {
            scenery.push({
                type: i % 3,
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                size: 15 + Math.random() * 20
            });
        }

        let keys = {};
        let bullets = [];
        let zombies = [];
        let damageTexts = [];
        let isLevelingUp = false;
        let currentChoices = [];
        let isMouseDown = false;
        let mouseX = 0;
        let mouseY = 0;
        let fireCooldown = 0;

        function startGame() {
            document.getElementById("startScreen").style.display = "none";
            gameStarted = true;
            initBGM();
        }

        function restartGame() {
            document.getElementById("gameOverScreen").style.display = "none";
            resetPlayerState();
            gameStarted = true;
        }

        function goToTitle() {
            document.getElementById("pauseScreen").style.display = "none";
            document.getElementById("startScreen").style.display = "flex";
            resetPlayerState();
            gameStarted = false;
        }

        function resumeGame() {
            document.getElementById("pauseScreen").style.display = "none";
            isPaused = false;
        }

        function openSettings() {
            document.getElementById("pauseScreen").style.display = "none";
            document.getElementById("settingsScreen").style.display = "flex";
        }

        function closeSettings() {
            document.getElementById("settingsScreen").style.display = "none";
            document.getElementById("pauseScreen").style.display = "flex";
        }

        function resetPlayerState() {
            player.hp = player.maxHp;
            player.level = 1;
            player.exp = 0;
            player.maxExp = 5;
            player.kills = 0;
            player.wave = 1;
            player.waveKills = 0;
            player.weapon = allWeapons[0];
            player.x = canvas.width / 2;
            player.y = canvas.height / 2;
            zombies = [];
            bullets = [];
            damageTexts = [];
            isGameOver = false;
            isPaused = false;
        }

        window.addEventListener("keydown", (e) => {
            if (e.key === "Escape" && gameStarted && !isGameOver && !isLevelingUp) {
                isPaused = !isPaused;
                document.getElementById("pauseScreen").style.display = isPaused ? "flex" : "none";
            }
            keys[e.key.toLowerCase()] = true;
        });

        window.addEventListener("keyup", (e) => keys[e.key.toLowerCase()] = false);
        
        window.addEventListener("mousedown", (e) => {
            if (e.button === 0) isMouseDown = true;
        });
        window.addEventListener("mouseup", (e) => {
            if (e.button === 0) isMouseDown = false;
        });
        window.addEventListener("mousemove", (e) => {
            let rect = canvas.getBoundingClientRect();
            mouseX = e.clientX - rect.left;
            mouseY = e.clientY - rect.top;
        });

        function shootBullet() {
            let angle = Math.atan2(mouseY - player.y, mouseX - player.x);
            bullets.push({ 
                x: player.x, y: player.y, 
                dx: Math.cos(angle) * player.weapon.speed, 
                dy: Math.sin(angle) * player.weapon.speed,
                damage: player.weapon.damage,
                color: player.weapon.color
            });
        }

        function spawnZombie() {
            if (!gameStarted || isPaused || isGameOver || isLevelingUp) return;
            // 웨이브가 높아질수록 필드에 최대 유지되는 좀비 수 증가 (최대 50마리)
            let maxZombies = Math.min(50, 25 + Math.floor(player.wave * 0.3));
            if (zombies.length < maxZombies) {
                let side = Math.floor(Math.random() * 4);
                let zx, zy;
                if (side === 0) { zx = Math.random() * canvas.width; zy = -20; }
                else if (side === 1) { zx = Math.random() * canvas.width; zy = canvas.height + 20; }
                else if (side === 2) { zx = -20; zy = Math.random() * canvas.height; }
                else { zx = canvas.width + 20; zy = Math.random() * canvas.height; }

                let zombieHp = 5 + (player.wave - 1) * 3;
                zombies.push({ x: zx, y: zy, size: 20, speed: 1.5, hp: zombieHp, maxHp: zombieHp });
            }
        }

        // 웨이브가 높을수록 좀비가 더 자주(빨리) 생성됨
        let spawnInterval = 1000;
        setInterval(() => {
            spawnInterval = Math.max(300, 1000 - (player.wave * 7));
            spawnZombie();
        }, 400);

        setInterval(() => {
            if (gameStarted && !isPaused && !isGameOver && !isLevelingUp && player.hp < player.maxHp) {
                player.hp = Math.min(player.maxHp, player.hp + 1);
            }
        }, 500);

        function triggerLevelUp() {
            isLevelingUp = true;
            document.getElementById("levelUpText").innerText = `레벨업! 레벨 ${player.level}이 되었습니다!`;
            
            currentChoices = [];
            while(currentChoices.length < 3) {
                // 웨이브가 높을수록 인덱스가 큰(더 좋은) 무기가 뽑힐 확률 가중치 부여
                let randomVal = Math.random();
                let weightedIndex;
                let highTierChance = Math.min(0.8, (player.wave - 1) * 0.01); // 웨이브가 높을수록 고티어 확률 증가

                if (randomVal < highTierChance) {
                    // 상위 30% ~ 100% 무기 중 선택
                    let minIdx = Math.floor(allWeapons.length * 0.7);
                    weightedIndex = minIdx + Math.floor(Math.random() * (allWeapons.length - minIdx));
                } else {
                    // 전체 무기 중 랜덤 선택
                    weightedIndex = Math.floor(Math.random() * allWeapons.length);
                }

                let randWeapon = allWeapons[weightedIndex];
                if(!currentChoices.includes(randWeapon)) {
                    currentChoices.push(randWeapon);
                }
            }

            for(let i=0; i<3; i++) {
                document.getElementById("btn" + i).innerText = `${currentChoices[i].name}\n(공격력: ${currentChoices[i].damage}, 속도: ${currentChoices[i].speed})`;
            }
            document.getElementById("weaponSelect").style.display = "block";
        }

        function selectWeapon(index) {
            player.weapon = currentChoices[index];
            document.getElementById("weaponSelect").style.display = "none";
            isLevelingUp = false;
        }

        function update() {
            if (!gameStarted || isPaused || isGameOver || isLevelingUp) return;

            if (isMouseDown) {
                if (fireCooldown <= 0) {
                    shootBullet();
                    fireCooldown = player.weapon.fireRate;
                } else {
                    fireCooldown--;
                }
            } else {
                fireCooldown = 0;
            }

            let margin = player.size;
            if (keys["w"]) {
                player.y -= player.speed;
                if (player.y < margin) player.y = margin + 5;
            }
            if (keys["s"]) {
                player.y += player.speed;
                if (player.y > canvas.height - margin) player.y = canvas.height - margin - 5;
            }
            if (keys["a"]) {
                player.x -= player.speed;
                if (player.x < margin) player.x = margin + 5;
            }
            if (keys["d"]) {
                player.x += player.speed;
                if (player.x > canvas.width - margin) player.x = canvas.width - margin - 5;
            }

            bullets.forEach((b, index) => {
                b.x += b.dx;
                b.y += b.dy;
                if (b.x < 0 || b.x > canvas.width || b.y < 0 || b.y > canvas.height) {
                    bullets.splice(index, 1);
                }
            });

            damageTexts.forEach((dt, index) => {
                dt.y -= 0.5;
                dt.alpha -= 0.02;
                if (dt.alpha <= 0) damageTexts.splice(index, 1);
            });

            zombies.forEach((z, zIndex) => {
                let angle = Math.atan2(player.y - z.y, player.x - z.x);
                z.x += Math.cos(angle) * z.speed;
                z.y += Math.sin(angle) * z.speed;

                let playerDist = Math.hypot(player.x - z.x, player.y - z.y);
                if (playerDist < player.size) {
                    player.hp = Math.max(0, player.hp - 1);
                    if (player.hp === 0) {
                        isGameOver = true;
                        document.getElementById("gameOverScreen").style.display = "flex";
                    }
                }

                bullets.forEach((b, bIndex) => {
                    let dist = Math.hypot(b.x - z.x, b.y - z.y);
                    if (dist < z.size) {
                        z.hp -= b.damage;
                        damageTexts.push({ x: z.x, y: z.y - 25, text: "-" + b.damage, alpha: 1.0 });
                        bullets.splice(bIndex, 1);
                        
                        if (z.hp <= 0) {
                            zombies.splice(zIndex, 1);
                            player.kills++;
                            player.waveKills++;
                            player.exp++;

                            if (player.waveKills >= getTargetKills() && player.wave < 100) {
                                player.wave++;
                                player.waveKills = 0;
                            }

                            if (player.exp >= player.maxExp) {
                                player.level++;
                                player.exp = 0;
                                player.maxExp += 5;
                                triggerLevelUp();
                            }
                        }
                    }
                });
            });

            document.getElementById("ui").innerText = `레벨: ${player.level} | 체력: ${player.hp}/${player.maxHp} | 경험치: ${player.exp}/${player.maxExp} | 웨이브: ${player.wave} (처치: ${player.waveKills}/${getTargetKills()}) | 무기: ${player.weapon.name}`;
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            scenery.forEach(s => {
                if (s.type === 0) {
                    ctx.fillStyle = "#1e3812";
                    ctx.beginPath();
                    ctx.arc(s.x, s.y, s.size * 0.4, 0, Math.PI * 2);
                    ctx.fill();
                } else if (s.type === 1) {
                    ctx.fillStyle = "#5c4033";
                    ctx.fillRect(s.x - 3, s.y, 6, 15);
                    ctx.fillStyle = "#1b300c";
                    ctx.beginPath();
                    ctx.arc(s.x, s.y - 5, s.size * 0.6, 0, Math.PI * 2);
                    ctx.fill();
                } else {
                    ctx.fillStyle = "#4a4a4a";
                    ctx.fillRect(s.x - 10, s.y - 5, 25, 12);
                    ctx.fillStyle = "#333333";
                    ctx.fillRect(s.x - 5, s.y - 10, 15, 8);
                }
            });

            ctx.fillStyle = "blue";
            ctx.beginPath();
            ctx.arc(player.x, player.y - 10, 8, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillRect(player.x - 4, player.y - 2, 8, 14);

            ctx.strokeStyle = "blue";
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.moveTo(player.x - 10, player.y + 2);
            ctx.lineTo(player.x + 10, player.y + 2);
            ctx.moveTo(player.x - 4, player.y + 12);
            ctx.lineTo(player.x - 8, player.y + 22);
            ctx.moveTo(player.x + 4, player.y + 12);
            ctx.lineTo(player.x + 8, player.y + 22);
            ctx.stroke();

            ctx.fillStyle = "red";
            ctx.fillRect(player.x - 15, player.y - 30, 30, 5);
            ctx.fillStyle = "limegreen";
            let playerHpPercent = Math.max(0, player.hp / player.maxHp);
            ctx.fillRect(player.x - 15, player.y - 30, 30 * playerHpPercent, 5);

            ctx.fillStyle = player.weapon.color;
            let wType = player.weapon.type;
            if (wType === "pistol") {
                ctx.fillRect(player.x + 6, player.y, 6, 4);
            } else if (wType === "shotgun") {
                ctx.fillRect(player.x + 6, player.y - 1, 10, 6);
            } else if (wType === "machinegun") {
                ctx.fillRect(player.x + 6, player.y, 12, 4);
                ctx.fillRect(player.x + 10, player.y + 4, 3, 4);
            } else if (wType === "laser") {
                ctx.fillRect(player.x + 6, player.y - 1, 14, 3);
                ctx.fillStyle = "cyan";
                ctx.fillRect(player.x + 12, player.y - 2, 3, 5);
            } else if (wType === "cannon") {
                ctx.fillRect(player.x + 4, player.y - 2, 10, 8);
            } else {
                ctx.fillRect(player.x + 6, player.y, 8, 4);
            }

            bullets.forEach(b => {
                ctx.fillStyle = b.color;
                ctx.beginPath();
                ctx.arc(b.x, b.y, 4, 0, Math.PI * 2);
                ctx.fill();
            });

            zombies.forEach(z => {
                let powerFactor = Math.min(2, z.maxHp / 10);
                let headSize = 8 + powerFactor * 2;
                let bodyWidth = 8 + powerFactor * 2;
                let bodyHeight = 14 + powerFactor * 3;

                ctx.fillStyle = z.maxHp > 15 ? "#0b3d0b" : "#228b22";
                ctx.beginPath();
                ctx.arc(z.x, z.y - 10, headSize, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillRect(z.x - bodyWidth/2, z.y - 2, bodyWidth, bodyHeight);

                ctx.strokeStyle = z.maxHp > 15 ? "#0b3d0b" : "#228b22";
                ctx.lineWidth = 3 + powerFactor;
                ctx.beginPath();
                ctx.moveTo(z.x - 12 - powerFactor, z.y + 2);
                ctx.lineTo(z.x + 12 + powerFactor, z.y + 2);
                ctx.moveTo(z.x - bodyWidth/2, z.y + 12);
                ctx.lineTo(z.x - bodyWidth/2 - 4, z.y + 22);
                ctx.moveTo(z.x + bodyWidth/2, z.y + 12);
                ctx.lineTo(z.x + bodyWidth/2 + 4, z.y + 22);
                ctx.stroke();

                ctx.fillStyle = "red";
                ctx.fillRect(z.x - 15, z.y - 35 - powerFactor * 5, 30, 5);
                ctx.fillStyle = "limegreen";
                let hpPercent = Math.max(0, z.hp / z.maxHp);
                ctx.fillRect(z.x - 15, z.y - 35 - powerFactor * 5, 30 * hpPercent, 5);
            });

            damageTexts.forEach(dt => {
                ctx.fillStyle = `rgba(255, 255, 0, ${dt.alpha})`;
                ctx.font = "bold 14px sans-serif";
                ctx.fillText(dt.text, dt.x, dt.y);
            });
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
