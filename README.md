<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cyber Survival: Infinite Arena</title>
<style>
    body { margin: 0; overflow: hidden; background: #050505; font-family: 'Segoe UI', sans-serif; user-select: none; }
    #crosshair { position: absolute; top: 50%; left: 50%; width: 20px; height: 20px; transform: translate(-50%, -50%); pointer-events: none; z-index: 5; }
    #crosshair::before, #crosshair::after { content: ''; position: absolute; background: #00ffff; box-shadow: 0 0 8px #00ffff; }
    #crosshair::before { top: 8px; left: -12px; width: 44px; height: 2px; }
    #crosshair::after { top: -12px; left: 8px; width: 2px; height: 44px; }

    #ui { position: absolute; top: 20px; left: 20px; color: #fff; font-size: 18px; pointer-events: none; z-index: 10; text-shadow: 0 2px 6px rgba(0,0,0,0.9); }
    .stat { margin-bottom: 8px; display: flex; align-items: center; }
    #hp-bar-container { width: 220px; height: 18px; background: rgba(255,255,255,0.15); border: 2px solid #ff0055; border-radius: 999px; overflow: hidden; margin-left: 10px; }
    #hp-bar { width: 100%; height: 100%; background: linear-gradient(90deg, #ff0055, #ff4488); transition: width 0.15s; }

    #damage-flash { position: absolute; inset: 0; pointer-events: none; background: transparent; z-index: 20; transition: box-shadow 0.15s; }

    #controls-hint { position: absolute; bottom: 20px; left: 20px; color: #00ffff; font-size: 15px; background: rgba(0,0,0,0.6); padding: 10px 16px; border-radius: 8px; z-index: 10; text-shadow: 0 0 8px #00ffff; line-height: 1.5; }

    #menu { position: absolute; inset: 0; background: rgba(5,5,15,0.97); backdrop-filter: blur(12px); color: #fff; display: flex; flex-direction: column; justify-content: center; align-items: center; z-index: 100; text-align: center; }
    h1 { font-size: 52px; margin: 0; color: #00ffff; text-shadow: 0 0 25px #00ffff; }
    .btn { margin-top: 30px; padding: 18px 60px; font-size: 26px; font-weight: bold; background: linear-gradient(45deg, #00ffff, #ff00ff); border: none; border-radius: 50px; color: white; cursor: pointer; box-shadow: 0 0 30px rgba(0,255,255,0.8); transition: all 0.2s; }
    .btn:hover { transform: scale(1.1); }
    #restart-text { font-size: 32px; color: #ffcc00; margin: 20px 0 10px 0; font-weight: bold; }
</style>
</head>
<body>
<div id="damage-flash"></div>
<div id="ui">
    <div class="stat">血量 HP: <div id="hp-bar-container"><div id="hp-bar"></div></div></div>
    <div class="stat">分數 SCORE: <span id="score">0</span></div>
    <div class="stat">武器等級 LV: <span id="level">1</span></div>
</div>

<div id="controls-hint">
    W / S 前後移動<br>
    A / D 左右移動<br>
    滑鼠左鍵射擊
</div>

<div id="menu">
    <h1 id="menu-title">賽博朋克：無限殺怪生存戰</h1>
    <p id="menu-desc">敵人將從迷霧中湧出，你能活多久？</p>
    <div id="restart-text" style="display:none;">戰魂熄滅 💀</div>
    <button class="btn" id="start-btn">進入戰場</button>
</div>
<div id="crosshair"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r134/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.134.0/examples/js/controls/PointerLockControls.js"></script>

<script>
// ==================== 遊戲核心變數 ====================
let scene, camera, renderer, controls;
let moveForward = false, moveBackward = false, moveLeft = false, moveRight = false;
let isShooting = false, isGameOver = false;
let prevTime = performance.now();

const velocity = new THREE.Vector3();
const direction = new THREE.Vector3();

let playerHp = 100, playerScore = 0, weaponLevel = 1;
let lastShotTime = 0, lastSpawnTime = 0;
let shakeIntensity = 0;

const MAX_BULLETS = 120, MAX_ENEMIES = 35, MAX_PARTICLES = 200;
const bullets = [], enemies = [], particles = [];
const bulletPool = [], enemyPool = [], particlePool = [];

const gunSettings = {
    1: { cooldown: 260, speed: 180, size: 0.18, color: 0xff00ff, damage: 20 },
    2: { cooldown: 160, speed: 210, size: 0.23, color: 0x00ffff, damage: 28 },
    3: { cooldown: 95,  speed: 245, size: 0.27, color: 0xffff00, damage: 38 },
    4: { cooldown: 55,  speed: 280, size: 0.32, color: 0xff2200, damage: 50 }
};

const BOUNDARY = 30;
const OUTSIDE_DAMAGE = 25;

const menu = document.getElementById('menu');
const startBtn = document.getElementById('start-btn');
const hpBar = document.getElementById('hp-bar');
const scoreUi = document.getElementById('score');
const levelUi = document.getElementById('level');
const damageFlash = document.getElementById('damage-flash');
const restartText = document.getElementById('restart-text');

// ==================== 音效 ====================
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

function playShootSound() {
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    const filter = audioCtx.createBiquadFilter();
    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(1200, audioCtx.currentTime);
    filter.type = 'lowpass'; filter.frequency.setValueAtTime(800, audioCtx.currentTime);
    gain.gain.setValueAtTime(0.4, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.15);
    osc.connect(filter).connect(gain).connect(audioCtx.destination);
    osc.start(); osc.stop(audioCtx.currentTime + 0.2);
}

function playExplosionSound(isBig = false) {
    const noise = audioCtx.createBufferSource();
    const buffer = audioCtx.createBuffer(1, audioCtx.sampleRate * 0.6, audioCtx.sampleRate);
    const data = buffer.getChannelData(0);
    for (let i = 0; i < buffer.length; i++) data[i] = Math.random() * 2 - 1;
    noise.buffer = buffer;
    const filter = audioCtx.createBiquadFilter();
    filter.type = 'lowpass';
    filter.frequency.setValueAtTime(isBig ? 600 : 900, audioCtx.currentTime);
    const gain = audioCtx.createGain();
    gain.gain.setValueAtTime(isBig ? 1.2 : 0.8, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + (isBig ? 1.1 : 0.7));
    noise.connect(filter).connect(gain).connect(audioCtx.destination);
    noise.start();
}

// ==================== 初始化 ====================
function init() {
    renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    scene = new THREE.Scene();
    scene.background = new THREE.Color(0x020208);
    scene.fog = new THREE.FogExp2(0x020208, 0.028);

    camera = new THREE.PerspectiveCamera(72, window.innerWidth / window.innerHeight, 0.1, 300);
    camera.position.y = 2;

    controls = new THREE.PointerLockControls(camera, document.body);
    controls.addEventListener('lock', () => menu.style.display = 'none');
    controls.addEventListener('unlock', () => { if (isGameOver) menu.style.display = 'flex'; });
    scene.add(controls.getObject());

    scene.add(new THREE.AmbientLight(0xffffff, 0.3));
    const dirLight = new THREE.DirectionalLight(0xaaccff, 1.2);
    dirLight.position.set(30, 60, 50);
    scene.add(dirLight);

    const floor = new THREE.Mesh(new THREE.PlaneGeometry(200, 200), new THREE.MeshStandardMaterial({ color: 0x0a0a12, roughness: 0.7, metalness: 0.3 }));
    floor.rotation.x = -Math.PI / 2;
    scene.add(floor);
    scene.add(new THREE.GridHelper(200, 60, 0xff00aa, 0x111133));

    document.addEventListener('keydown', onKeyDown);
    document.addEventListener('keyup', onKeyUp);
    document.addEventListener('mousedown', e => { if(e.button === 0 && controls.isLocked) isShooting = true; });
    document.addEventListener('mouseup', () => isShooting = false);

    window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
    });

    startBtn.addEventListener('click', startGame);
}

function startGame() {
    if (isGameOver) {
        resetGame();
    }
    menu.style.display = 'none';
    setTimeout(() => {
        controls.lock();
    }, 50);
}

// ==================== 輸入 ====================
function onKeyDown(e) {
    if(e.code === 'KeyW') moveForward = true;
    if(e.code === 'KeyS') moveBackward = true;
    if(e.code === 'KeyA') moveLeft = true;
    if(e.code === 'KeyD') moveRight = true;
}
function onKeyUp(e) {
    if(e.code === 'KeyW') moveForward = false;
    if(e.code === 'KeyS') moveBackward = false;
    if(e.code === 'KeyA') moveLeft = false;
    if(e.code === 'KeyD') moveRight = false;
}

// ==================== 物件池 ====================
function getBullet() { return bulletPool.length ? bulletPool.pop() : new THREE.Mesh(new THREE.SphereGeometry(0.2, 8, 8), new THREE.MeshBasicMaterial()); }
function getEnemy(isHeavy) {
    const size = isHeavy ? 2.4 : 1.5;
    return enemyPool.length ? enemyPool.pop() : new THREE.Mesh(new THREE.BoxGeometry(size, size, size), new THREE.MeshStandardMaterial());
}
function getParticle() {
    return particlePool.length ? particlePool.pop() : new THREE.Mesh(new THREE.BoxGeometry(0.25, 0.25, 0.25), new THREE.MeshBasicMaterial());
}

// ==================== 遊戲邏輯 ====================
function spawnEnemy() {
    if (enemies.length >= MAX_ENEMIES) return;
    const playerPos = controls.getObject().position;
    const angle = Math.random() * Math.PI * 2;
    const dist = 48 + Math.random() * 18;
    const isHeavy = Math.random() > 0.68;

    const enemy = getEnemy(isHeavy);
    enemy.position.set(playerPos.x + Math.cos(angle)*dist, isHeavy ? 1.2 : 0.75, playerPos.z + Math.sin(angle)*dist);
    enemy.userData = { hp: isHeavy ? 85 : 48, speed: (isHeavy ? 5.5 : 9) + playerScore / 300, isHeavy };
    enemy.material.color.setHex(isHeavy ? 0x9900ff : 0xff3366);
    enemy.material.emissive.setHex(isHeavy ? 0x6600aa : 0xff1122);
    enemy.material.emissiveIntensity = 0.8;

    scene.add(enemy);
    enemies.push(enemy);
}

function shootBullet() {
    if (bullets.length >= MAX_BULLETS) return;
    const setting = gunSettings[weaponLevel];
    const bullet = getBullet();
    bullet.material.color.setHex(setting.color);
    bullet.scale.setScalar(setting.size * 5);

    const playerPos = controls.getObject().position;
    bullet.position.copy(playerPos);
    bullet.position.y += 0.45;

    const dir = new THREE.Vector3();
    camera.getWorldDirection(dir);
    bullet.userData = { direction: dir, speed: setting.speed, aliveTime: 0, damage: setting.damage };

    scene.add(bullet);
    bullets.push(bullet);
    playShootSound();

    camera.position.y = 2.08;
    setTimeout(() => camera.position.y = 2, 45);
}

function createExplosion(pos, color, count = 18) {
    for(let i = 0; i < count && particles.length < MAX_PARTICLES; i++) {
        const p = getParticle();
        p.material.color.setHex(color);
        p.position.copy(pos);
        p.userData = { velocity: new THREE.Vector3((Math.random()-0.5)*22, Math.random()*18+8, (Math.random()-0.5)*22), aliveTime: 0 };
        scene.add(p);
        particles.push(p);
    }
    playExplosionSound(count > 15);
}

function damagePlayer(amount) {
    if (isGameOver) return;
    playerHp -= amount;
    hpBar.style.width = Math.max(0, playerHp) + '%';
    damageFlash.style.boxShadow = 'inset 0 0 140px rgba(255,30,80,0.9)';
    shakeIntensity = Math.max(shakeIntensity, 1);
    setTimeout(() => damageFlash.style.boxShadow = '', 180);
    if (playerHp <= 0) gameOver();
}

function gameOver() {
    isGameOver = true;
    playExplosionSound(true);
    controls.unlock();

    document.getElementById('menu-title').innerHTML = '戰魂熄滅 💀';
    document.getElementById('menu-title').style.color = '#ff0055';
    document.getElementById('menu-desc').innerHTML = `最終得分：${playerScore}<br>最高武器等級：LV ${weaponLevel}`;
    
    restartText.style.display = 'block';
    startBtn.textContent = '重新開始';
    startBtn.style.background = 'linear-gradient(45deg, #ff3366, #ff8800)';
}

function resetGame() {
    // 清除所有物件
    [...bullets, ...enemies, ...particles].forEach(obj => scene.remove(obj));

    bullets.length = enemies.length = particles.length = 0;
    bulletPool.length = enemyPool.length = particlePool.length = 0;

    playerHp = 100;
    playerScore = 0;
    weaponLevel = 1;
    isGameOver = false;
    lastShotTime = lastSpawnTime = 0;
    shakeIntensity = 0;
    isShooting = false;

    hpBar.style.width = '100%';
    scoreUi.textContent = '0';
    levelUi.textContent = '1';

    restartText.style.display = 'none';
    document.getElementById('menu-title').innerHTML = '賽博朋克：無限殺怪生存戰';
    document.getElementById('menu-title').style.color = '#00ffff';
    document.getElementById('menu-desc').innerHTML = '敵人將從迷霧中湧出，你能活多久？';
    startBtn.textContent = '進入戰場';
    startBtn.style.background = '';

    controls.getObject().position.set(0, 2, 0);
    velocity.set(0, 0, 0);
}

// ==================== 主循環 ====================
function animate() {
    requestAnimationFrame(animate);
    const time = performance.now();
    const delta = Math.min((time - prevTime) / 1000, 0.1);
    prevTime = time;

    if (!controls.isLocked || isGameOver) {
        renderer.render(scene, camera);
        return;
    }

    if (shakeIntensity > 0.05) {
        camera.position.x += (Math.random() - 0.5) * shakeIntensity;
        camera.position.y += (Math.random() - 0.5) * shakeIntensity * 0.6;
        camera.position.z += (Math.random() - 0.5) * shakeIntensity;
        shakeIntensity *= 0.82;
    }

    velocity.multiplyScalar(0.85);
    direction.set(Number(moveRight) - Number(moveLeft), 0, Number(moveBackward) - Number(moveForward));
    if (direction.lengthSq() > 0) {
        direction.normalize().multiplyScalar(18 * delta);
        velocity.add(direction);
    }
    controls.moveRight(velocity.x * delta * 8);
    controls.moveForward(velocity.z * delta * 8);

    const pPos = controls.getObject().position;
    if (Math.abs(pPos.x) > BOUNDARY || Math.abs(pPos.z) > BOUNDARY) damagePlayer(OUTSIDE_DAMAGE * delta);
    pPos.x = Math.max(-BOUNDARY, Math.min(BOUNDARY, pPos.x));
    pPos.z = Math.max(-BOUNDARY, Math.min(BOUNDARY, pPos.z));

    const setting = gunSettings[weaponLevel];
    if (isShooting && time - lastShotTime > setting.cooldown) {
        shootBullet();
        lastShotTime = time;
    }

    const spawnRate = Math.max(320, 1400 - playerScore * 1.15);
    if (time - lastSpawnTime > spawnRate) {
        spawnEnemy();
        lastSpawnTime = time;
    }

    // 子彈更新
    for (let i = bullets.length - 1; i >= 0; i--) {
        const b = bullets[i];
        b.userData.aliveTime += delta;
        b.position.addScaledVector(b.userData.direction, b.userData.speed * delta);
        if (b.userData.aliveTime > 3) {
            scene.remove(b); bulletPool.push(b); bullets.splice(i, 1);
        }
    }

    // 敵人更新
    for (let i = enemies.length - 1; i >= 0; i--) {
        const e = enemies[i];
        const dir = new THREE.Vector3().subVectors(pPos, e.position).normalize();
        e.position.addScaledVector(dir, e.userData.speed * delta);

        if (e.position.distanceTo(pPos) < 2.3) {
            damagePlayer(e.userData.isHeavy ? 22 : 14);
            createExplosion(e.position, 0xff3366, 12);
            scene.remove(e); enemyPool.push(e); enemies.splice(i, 1);
            continue;
        }

        for (let j = bullets.length - 1; j >= 0; j--) {
            const b = bullets[j];
            if (b.position.distanceTo(e.position) < 2) {
                e.userData.hp -= b.userData.damage;
                scene.remove(b); bulletPool.push(b); bullets.splice(j, 1);

                if (e.userData.hp <= 0) {
                    playerScore += e.userData.isHeavy ? 25 : 12;
                    scoreUi.textContent = playerScore;
                    createExplosion(e.position, 0xff8800, e.userData.isHeavy ? 28 : 16);

                    if (playerScore > weaponLevel * 180 && weaponLevel < 4) {
                        weaponLevel++;
                        levelUi.textContent = weaponLevel;
                    }
                    scene.remove(e); enemyPool.push(e); enemies.splice(i, 1);
                }
                break;
            }
        }
    }

    // 粒子更新
    for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.userData.aliveTime += delta;
        p.position.addScaledVector(p.userData.velocity, delta);
        p.userData.velocity.y -= 38 * delta;
        p.scale.multiplyScalar(0.95);
        if (p.userData.aliveTime > 1.8 || p.scale.x < 0.05) {
            scene.remove(p); particlePool.push(p); particles.splice(i, 1);
        }
    }

    renderer.render(scene, camera);
}

init();
animate();
</script>
</body>
</html>
