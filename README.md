[Thám Hiểm Đảo Kho Báu (1).html](https://github.com/user-attachments/files/36637867/Tham.Hi.m.D.o.Kho.Bau.1.html)
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Thám Hiểm Đảo Kho Báu</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@600;700;800;900&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: 'Nunito', sans-serif;
      background: #1a6ea8;
      touch-action: none;
    }

    #gameCanvas {
      display: block;
      width: 100%;
      height: 100%;
      cursor: crosshair;
    }

    /* HUD phía trên */
    #hud {
      position: fixed;
      top: 12px;
      left: 12px;
      right: 12px;
      display: none;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      z-index: 20;
    }

    .hud-left {
      display: flex;
      flex-direction: column;
      gap: 8px;
      pointer-events: auto;
    }

    .hud-row {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .pill {
      background: rgba(255, 252, 240, 0.92);
      backdrop-filter: blur(6px);
      border: 3px solid #795548;
      border-radius: 999px;
      padding: 5px 14px;
      font-weight: 900;
      font-size: 15px;
      color: #3e2723;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
    }

    .pill.relic-pill {
      border-color: #d89b00;
      color: #8d4f00;
      background: linear-gradient(135deg, #fffde7, #ffe082);
    }

    .pill.gold-pill {
      border-color: #f57c00;
      color: #bf360c;
    }

    .icon-btn {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      border: 3px solid #795548;
      background: rgba(255, 252, 240, 0.94);
      font-size: 19px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.25);
      transition: transform 0.12s ease, background 0.12s ease;
      pointer-events: auto;
    }

    .icon-btn:active {
      transform: scale(0.92);
    }

    .icon-btn.active {
      background: #ffe082;
      border-color: #ef6c00;
    }

    /* Minimap góc trên bên phải */
    #minimap-wrap {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 6px;
      pointer-events: auto;
    }

    #minimapCanvas {
      width: 124px;
      height: 124px;
      border-radius: 16px;
      border: 3px solid #ffe0b2;
      background: #145a8a;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.35);
    }

    /* Banner thông báo khu vực mới */
    #biomeBanner {
      position: fixed;
      top: -90px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, rgba(62, 39, 35, 0.92), rgba(93, 64, 55, 0.92));
      border: 3px solid #ffca28;
      color: #fff8e1;
      padding: 10px 26px;
      border-radius: 999px;
      font-size: 17px;
      font-weight: 900;
      letter-spacing: 0.4px;
      box-shadow: 0 10px 26px rgba(0, 0, 0, 0.35);
      z-index: 30;
      transition: top 0.45s cubic-bezier(0.22, 1.25, 0.36, 1);
      pointer-events: none;
      white-space: nowrap;
    }

    #biomeBanner.show {
      top: 18px;
    }

    /* Gợi ý phím trên máy tính */
    #pcHint {
      position: fixed;
      bottom: 12px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(20, 20, 20, 0.55);
      color: #fff8e1;
      padding: 6px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      z-index: 15;
      pointer-events: none;
      backdrop-filter: blur(4px);
    }

    /* Điều khiển cảm ứng (D-pad + Nút hành động) */
    #touchControls {
      position: fixed;
      bottom: 18px;
      left: 16px;
      right: 16px;
      display: none;
      justify-content: space-between;
      align-items: flex-end;
      pointer-events: none;
      z-index: 25;
    }

    .dpad {
      position: relative;
      width: 144px;
      height: 144px;
      pointer-events: auto;
    }

    .dpad-btn {
      position: absolute;
      width: 48px;
      height: 48px;
      border-radius: 14px;
      border: 2px solid rgba(255, 255, 255, 0.75);
      background: rgba(40, 30, 20, 0.52);
      color: #fff;
      font-size: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }

    .dpad-btn:active, .dpad-btn.pressed {
      background: rgba(255, 202, 40, 0.85);
      color: #3e2723;
    }

    .dpad-up { top: 0; left: 48px; }
    .dpad-down { bottom: 0; left: 48px; }
    .dpad-left { top: 48px; left: 0; }
    .dpad-right { top: 48px; right: 0; }

    .action-btns {
      display: flex;
      gap: 12px;
      align-items: flex-end;
      pointer-events: auto;
    }

    .act-btn {
      width: 68px;
      height: 68px;
      border-radius: 50%;
      border: 3px solid rgba(255, 255, 255, 0.85);
      background: rgba(230, 81, 0, 0.82);
      color: #fff;
      font-size: 13px;
      font-weight: 900;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.3);
      backdrop-filter: blur(4px);
    }

    .act-btn.dash-btn {
      width: 58px;
      height: 58px;
      background: rgba(2, 136, 209, 0.82);
    }

    .act-btn:active {
      transform: scale(0.92);
    }

    /* Overlay Bắt đầu & Chiến thắng / Game Over */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(10, 42, 66, 0.58);
      backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
      transition: opacity 0.25s ease;
    }

    .overlay.hidden {
      opacity: 0;
      pointer-events: none;
    }

    .card {
      background: linear-gradient(180deg, #fffdf5 0%, #ffefc2 100%);
      border: 5px solid #8d6e63;
      border-radius: 30px;
      padding: 28px 24px;
      width: 100%;
      max-width: 460px;
      text-align: center;
      box-shadow: 0 22px 55px rgba(0, 0, 0, 0.45);
      animation: popCard 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .game-title {
      margin: 0 0 6px;
      font-size: clamp(28px, 6vw, 38px);
      font-weight: 900;
      line-height: 1.15;
      color: #5d4037;
      text-shadow: 0 2px 0 #fff;
    }

    .subtitle {
      margin: 0 0 18px;
      font-size: 14.5px;
      font-weight: 700;
      color: #6d4c41;
    }

    .feature-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-bottom: 20px;
      text-align: left;
    }

    .feature-item {
      background: rgba(255, 255, 255, 0.85);
      border: 2px solid #d7ccc8;
      border-radius: 14px;
      padding: 8px 10px;
      font-size: 12.5px;
      font-weight: 800;
      color: #4e342e;
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .btn-start {
      width: 100%;
      padding: 15px 24px;
      border: none;
      border-radius: 999px;
      background: linear-gradient(180deg, #ff9800 0%, #e65100 100%);
      color: #fff;
      font-family: inherit;
      font-size: 20px;
      font-weight: 900;
      letter-spacing: 0.4px;
      cursor: pointer;
      box-shadow: 0 6px 0 #9a3000, 0 12px 24px rgba(230, 81, 0, 0.35);
      transition: transform 0.12s ease;
    }

    .btn-start:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #9a3000;
    }

    .stats-row {
      display: flex;
      gap: 10px;
      margin: 14px 0 18px;
    }

    .stat-box {
      flex: 1;
      background: #fff;
      border: 2px solid #d7ccc8;
      border-radius: 18px;
      padding: 12px 8px;
    }

    .stat-label {
      font-size: 12px;
      font-weight: 800;
      color: #8d6e63;
      text-transform: uppercase;
    }

    .stat-value {
      font-size: 24px;
      font-weight: 900;
      color: #e65100;
    }

    @keyframes popCard {
      0% { transform: scale(0.75); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }

    @media (max-width: 600px) {
      #minimapCanvas { width: 96px; height: 96px; }
      .pill { padding: 4px 10px; font-size: 13px; }
      .icon-btn { width: 38px; height: 38px; font-size: 17px; }
      #pcHint { display: none; }
    }
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>

  <!-- Banner khu vực -->
  <div id="biomeBanner">🏝️ Bãi Cát Vàng</div>

  <!-- HUD -->
  <div id="hud">
    <div class="hud-left">
      <div class="hud-row">
        <div class="pill" id="heartsPill">❤️❤️❤️❤️❤️</div>
        <div class="pill relic-pill">💎 <span id="relicText">0</span>/5</div>
        <div class="pill gold-pill">🪙 <span id="goldText">0</span></div>
      </div>
      <div class="hud-row">
        <button class="icon-btn active" id="compassBtn" title="Bật/Tắt La bàn chỉ hướng cổ vật">🧭</button>
        <button class="icon-btn" id="soundBtn" title="Bật/Tắt âm thanh">🔊</button>
        <button class="icon-btn" id="regenBtn" title="Tạo đảo mới">🔄</button>
      </div>
    </div>

    <div id="minimap-wrap">
      <canvas id="minimapCanvas" width="124" height="124"></canvas>
    </div>
  </div>

  <div id="pcHint">WASD / Mũi tên: Di chuyển • Space: Vung gậy / Mở rương • Shift: Lướt nhanh • 🧭: La bàn</div>

  <!-- Điều khiển cảm ứng -->
  <div id="touchControls">
    <div class="dpad">
      <div class="dpad-btn dpad-up" data-dir="up">▲</div>
      <div class="dpad-btn dpad-down" data-dir="down">▼</div>
      <div class="dpad-btn dpad-left" data-dir="left">◀</div>
      <div class="dpad-btn dpad-right" data-dir="right">▶</div>
    </div>
    <div class="action-btns">
      <div class="act-btn dash-btn" id="touchDash"><span>💨</span><span>Lướt</span></div>
      <div class="act-btn" id="touchAction"><span>🪵</span><span>Đánh</span></div>
    </div>
  </div>

  <!-- Màn hình bắt đầu -->
  <div id="startScreen" class="overlay">
    <div class="card">
      <div style="font-size: 48px; margin-bottom: 4px;">🧭🏝️💎</div>
      <h1 class="game-title">Thám Hiểm<br>Đảo Kho Báu</h1>
      <p class="subtitle">Khám phá 4 vùng đất bí ẩn, xua đuổi quái vật, mở sương mù và tìm đủ 5 Cổ Vật để mở Kho Báu Cuối Cùng!</p>

      <div class="feature-grid">
        <div class="feature-item"><span>🏖️</span><span>Bãi Cát &amp; Cua biển</span></div>
        <div class="feature-item"><span>🌿</span><span>Đồng Cỏ &amp; Hòm gỗ</span></div>
        <div class="feature-item"><span>🌲</span><span>Rừng Cổ Thụ &amp; Slime</span></div>
        <div class="feature-item"><span>🏛️</span><span>Phế Tích Đá Cổ</span></div>
      </div>

      <button class="btn-start" id="startBtn">BẮT ĐẦU KHÁM PHÁ 🚀</button>
    </div>
  </div>

  <!-- Màn hình Chiến thắng -->
  <div id="winScreen" class="overlay hidden">
    <div class="card">
      <div style="font-size: 52px; margin-bottom: 4px;">🏆👑🎉</div>
      <h2 class="game-title">Kho Báu Đã Mở!</h2>
      <p class="subtitle">Chúc mừng nhà thám hiểm đại tài đã tìm đủ 5 Cổ Vật và chinh phục Hòn Đảo Bí Ẩn!</p>

      <div class="stats-row">
        <div class="stat-box">
          <div class="stat-label">Tổng vàng</div>
          <div class="stat-value" id="winGold">0</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">Thời gian</div>
          <div class="stat-value" id="winTime" style="color: #0277bd;">0s</div>
        </div>
      </div>

      <button class="btn-start" id="playAgainWinBtn">KHÁM PHÁ ĐẢO MỚI 🗺️</button>
    </div>
  </div>

  <!-- Màn hình Hết máu -->
  <div id="gameOverScreen" class="overlay hidden">
    <div class="card">
      <div style="font-size: 50px; margin-bottom: 4px;">😵‍💫🧭</div>
      <h2 class="game-title">Chuyến Đi Tạm Dừng</h2>
      <p class="subtitle">Bạn đã hết thể lực rồi! Hãy ăn táo hoặc nấm trên đảo để hồi máu và thử lại nhé.</p>

      <div class="stats-row">
        <div class="stat-box">
          <div class="stat-label">Cổ vật</div>
          <div class="stat-value" id="overRelic">0/5</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">Vàng nhặt được</div>
          <div class="stat-value" id="overGold" style="color: #0277bd;">0</div>
        </div>
      </div>

      <button class="btn-start" id="playAgainOverBtn">THỬ LẠI 🔄</button>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. HỆ THỐNG ÂM THANH (WEB AUDIO API)
       ========================================================================= */
    const SoundFX = {
      ctx: null,
      enabled: true,

      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume();
      },

      toggle() {
        this.enabled = !this.enabled;
        return this.enabled;
      },

      tone(f1, f2, dur, type = 'sine', vol = 0.14) {
        if (!this.enabled || !this.ctx) return;
        try {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(f1, this.ctx.currentTime);
          if (f2 !== null) osc.frequency.exponentialRampToValueAtTime(f2, this.ctx.currentTime + dur);
          gain.gain.setValueAtTime(vol, this.ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + dur);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start();
          osc.stop(this.ctx.currentTime + dur);
        } catch (e) {}
      },

      step() { this.tone(130, 80, 0.05, 'triangle', 0.045); },
      swing() { this.tone(360, 140, 0.1, 'triangle', 0.11); },
      bushCut() { this.tone(240, 95, 0.09, 'sawtooth', 0.09); },
      dash() { this.tone(280, 620, 0.14, 'sine', 0.11); },
      coin() {
        this.tone(880, 1320, 0.08, 'sine', 0.13);
        setTimeout(() => this.tone(1320, 1760, 0.12, 'triangle', 0.1), 55);
      },
      heal() {
        this.tone(523, 659, 0.1, 'sine', 0.12);
        setTimeout(() => this.tone(659, 1046, 0.18, 'sine', 0.12), 70);
      },
      chest() {
        this.tone(523, 659, 0.11, 'triangle', 0.15);
        setTimeout(() => this.tone(659, 784, 0.11, 'triangle', 0.15), 85);
        setTimeout(() => this.tone(784, 1046, 0.25, 'triangle', 0.16), 170);
      },
      relic() {
        [523, 659, 784, 1046, 1318].forEach((n, i) => {
          setTimeout(() => this.tone(n, n * 1.04, 0.22, 'triangle', 0.15), i * 85);
        });
      },
      biome() {
        this.tone(440, 554, 0.18, 'sine', 0.09);
        setTimeout(() => this.tone(554, 659, 0.28, 'sine', 0.09), 140);
      },
      hurt() {
        this.tone(190, 65, 0.24, 'sawtooth', 0.18);
      },
      enemyHit() {
        this.tone(300, 110, 0.11, 'square', 0.1);
      },
      win() {
        [523, 659, 784, 1046, 784, 1046, 1318].forEach((n, i) => {
          setTimeout(() => this.tone(n, null, 0.24, 'triangle', 0.16), i * 110);
        });
      }
    };

    /* =========================================================================
       2. CẤU HÌNH THẾ GIỚI & BIẾN TRẠNG THÁI
       ========================================================================= */
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const miniCanvas = document.getElementById('minimapCanvas');
    const miniCtx = miniCanvas.getContext('2d');

    const TILE = 48;
    const MAP_W = 50; // 2400px
    const MAP_H = 50; // 2400px
    const WORLD_W = MAP_W * TILE;
    const WORLD_H = MAP_H * TILE;

    // 0: Biển, 1: Bãi cát, 2: Đồng cỏ, 3: Rừng cổ thụ, 4: Phế tích đá cổ
    const BIOME_INFO = {
      0: { name: 'Vùng Biển Sâu', icon: '🌊' },
      1: { name: 'Bãi Cát Vàng', icon: '🏖️' },
      2: { name: 'Đồng Cỏ Xanh', icon: '🌿' },
      3: { name: 'Khu Rừng Cổ Thụ', icon: '🌲' },
      4: { name: 'Phế Tích Đá Cổ', icon: '🏛️' }
    };

    let tiles = [];        // 2D array biome id
    let fog = [];          // 2D array 0 (ẩn), 1 (đã mở)
    let obstacles = [];    // cây, đá, bụi rậm, hòm gỗ, lửa trại, biển chỉ dẫn
    let pickups = [];      // vàng, ngọc, táo, nấm, cổ vật
    let chests = [];       // rương kho báu thường & rương cuối
    let enemies = [];      // slime, cua biển
    let particles = [];
    let floatTexts = [];
    let fireflies = [];

    const camera = { x: 0, y: 0, shake: 0 };

    const player = {
      x: WORLD_W / 2,
      y: WORLD_H / 2,
      r: 16,
      vx: 0,
      vy: 0,
      angle: Math.PI / 2,
      speed: 225,
      hp: 5,
      maxHp: 5,
      gold: 0,
      relics: 0,
      totalRelics: 5,
      walkPhase: 0,
      stepTimer: 0,
      invuln: 0,
      attackTimer: 0,
      attackCooldown: 0,
      dashTimer: 0,
      dashCooldown: 0,
      currentBiome: 1
    };

    let gameState = 'start'; // start | playing | win | gameover
    let compassOn = true;
    let timePlayed = 0;
    let lastTimestamp = 0;
    let elapsed = 0;
    let bannerTimer = null;

    // Điều khiển
    const keys = { up: false, down: false, left: false, right: false };

    /* =========================================================================
       3. THAM CHIẾU DOM
       ========================================================================= */
    const hud = document.getElementById('hud');
    const heartsPill = document.getElementById('heartsPill');
    const relicText = document.getElementById('relicText');
    const goldText = document.getElementById('goldText');
    const compassBtn = document.getElementById('compassBtn');
    const soundBtn = document.getElementById('soundBtn');
    const regenBtn = document.getElementById('regenBtn');
    const biomeBanner = document.getElementById('biomeBanner');
    const touchControls = document.getElementById('touchControls');
    const startScreen = document.getElementById('startScreen');
    const winScreen = document.getElementById('winScreen');
    const gameOverScreen = document.getElementById('gameOverScreen');

    /* =========================================================================
       4. TẠO BẢN ĐỒ ĐẢO KHO BÁU NGẪU NHIÊN
       ========================================================================= */
    function isSolidTile(tx, ty) {
      if (tx < 0 || ty < 0 || tx >= MAP_W || ty >= MAP_H) return true;
      return tiles[ty][tx] === 0;
    }

    function dist(ax, ay, bx, by) {
      return Math.hypot(ax - bx, ay - by);
    }

    function generateWorld() {
      tiles = Array.from({ length: MAP_H }, () => Array(MAP_W).fill(0));
      fog = Array.from({ length: MAP_H }, () => Array(MAP_W).fill(0));
      obstacles = [];
      pickups = [];
      chests = [];
      enemies = [];
      particles = [];
      floatTexts = [];
      fireflies = [];

      const cx = MAP_W / 2;
      const cy = MAP_H / 2;
      const seedA = Math.random() * 10;
      const seedB = Math.random() * 10;

      // 1) Sinh địa hình đảo với 4 biomes liền mạch
      for (let y = 0; y < MAP_H; y++) {
        for (let x = 0; x < MAP_W; x++) {
          const dx = (x - cx) / (MAP_W * 0.44);
          const dy = (y - cy) / (MAP_H * 0.44);
          const d = Math.hypot(dx, dy);
          const wobble = Math.sin(x * 0.25 + seedA) * 0.08 + Math.cos(y * 0.23 + seedB) * 0.08;
          const elevation = 1 - d + wobble;

          if (elevation < 0.08) {
            tiles[y][x] = 0; // Biển
          } else if (elevation < 0.26) {
            tiles[y][x] = 1; // Bãi cát vàng
          } else {
            // Phân vùng sinh thái theo góc & khoảng cách
            const isRuins = x > MAP_W * 0.56 && y < MAP_H * 0.44 && elevation > 0.34;
            const isForest = x < MAP_W * 0.46 && y < MAP_H * 0.56 && elevation > 0.32;
            if (isRuins) tiles[y][x] = 4;
            else if (isForest) tiles[y][x] = 3;
            else tiles[y][x] = 2; // Đồng cỏ
          }
        }
      }

      // 2) Đặt điểm xuất phát ở bãi cát phía Nam
      let startX = Math.floor(cx);
      let startY = MAP_H - 9;
      while (startY > 10 && tiles[startY][startX] !== 1 && tiles[startY][startX] !== 2) startY--;
      player.x = startX * TILE + TILE / 2;
      player.y = startY * TILE + TILE / 2;
      player.hp = player.maxHp;
      player.gold = 0;
      player.relics = 0;
      player.invuln = 0;
      player.attackTimer = 0;
      player.dashTimer = 0;
      player.currentBiome = tiles[startY][startX];
      timePlayed = 0;

      // Đặt đống lửa trại & biển chỉ dẫn gần nơi bắt đầu
      obstacles.push({ type: 'campfire', x: player.x + 76, y: player.y - 26, r: 18, solid: true, hp: 999 });
      obstacles.push({ type: 'sign', x: player.x - 68, y: player.y - 24, r: 14, solid: true, hp: 999 });

      // 3) Đặt Kho Báu Cuối Cùng ở trung tâm Phế Tích Đá Cổ
      const ruinsCandidates = [];
      for (let y = 4; y < MAP_H - 4; y++) {
        for (let x = 4; x < MAP_W - 4; x++) {
          if (tiles[y][x] === 4) ruinsCandidates.push({ x, y });
        }
      }
      const grandTile = ruinsCandidates.length > 0
        ? ruinsCandidates[Math.floor(ruinsCandidates.length * 0.5)]
        : { x: Math.floor(cx + 8), y: Math.floor(cy - 8) };
      chests.push({
        x: grandTile.x * TILE + TILE / 2,
        y: grandTile.y * TILE + TILE / 2,
        isGrand: true,
        opened: false,
        r: 22
      });

      // 4) Đặt 5 Cổ Vật rải đều ở các khu vực khác nhau
      const findSpot = (allowedBiomes, minDistFromPlayer = 320, minDistOthers = 360) => {
        for (let tries = 0; tries < 400; tries++) {
          const tx = 4 + Math.floor(Math.random() * (MAP_W - 8));
          const ty = 4 + Math.floor(Math.random() * (MAP_H - 8));
          if (!allowedBiomes.includes(tiles[ty][tx])) continue;
          const wx = tx * TILE + TILE / 2;
          const wy = ty * TILE + TILE / 2;
          if (dist(wx, wy, player.x, player.y) < minDistFromPlayer) continue;
          if (chests.some(c => dist(wx, wy, c.x, c.y) < 120)) continue;
          if (pickups.some(p => p.type === 'relic' && dist(wx, wy, p.x, p.y) < minDistOthers)) continue;
          return { x: wx, y: wy };
        }
        return null;
      };

      const relicBiomes = [[1], [2], [3], [3, 2], [4]];
      relicBiomes.forEach((bList, idx) => {
        const spot = findSpot(bList, 280, 320) || findSpot([1, 2, 3, 4], 200, 180);
        if (spot) {
          pickups.push({
            type: 'relic',
            x: spot.x,
            y: spot.y,
            r: 18,
            bob: Math.random() * Math.PI * 2,
            id: idx
          });
        }
      });

      // 5) Đặt rương kho báu thường (8 rương)
      for (let i = 0; i < 8; i++) {
        const spot = findSpot([1, 2, 3, 4], 180, 140);
        if (spot && !chests.some(c => dist(spot.x, spot.y, c.x, c.y) < 180)) {
          chests.push({ x: spot.x, y: spot.y, isGrand: false, opened: false, r: 18 });
        }
      }

      // 6) Rải cây cổ thụ, đá lớn, bụi rậm & hòm gỗ
      for (let y = 3; y < MAP_H - 3; y++) {
        for (let x = 3; x < MAP_W - 3; x++) {
          const b = tiles[y][x];
          if (b === 0) continue;
          const wx = x * TILE + TILE / 2 + (Math.random() - 0.5) * 14;
          const wy = y * TILE + TILE / 2 + (Math.random() - 0.5) * 14;

          if (dist(wx, wy, player.x, player.y) < 120) continue;
          if (chests.some(c => dist(wx, wy, c.x, c.y) < 76)) continue;
          if (pickups.some(p => p.type === 'relic' && dist(wx, wy, p.x, p.y) < 72)) continue;

          const r = Math.random();
          if (b === 1) {
            if (r < 0.04) obstacles.push({ type: 'palm', x: wx, y: wy, r: 16, solid: true, hp: 999 });
            else if (r < 0.075) obstacles.push({ type: 'rock', x: wx, y: wy, r: 16, solid: true, hp: 999 });
            else if (r < 0.105) obstacles.push({ type: 'crate', x: wx, y: wy, r: 16, solid: true, hp: 1 });
          } else if (b === 2) {
            if (r < 0.06) obstacles.push({ type: 'tree', x: wx, y: wy, r: 18, solid: true, hp: 999 });
            else if (r < 0.13) obstacles.push({ type: 'bush', x: wx, y: wy, r: 16, solid: true, hp: 1 });
            else if (r < 0.155) obstacles.push({ type: 'crate', x: wx, y: wy, r: 16, solid: true, hp: 1 });
            else if (r < 0.17) pickups.push({ type: 'coin', x: wx, y: wy, r: 12, bob: Math.random() * 6 });
            else if (r < 0.185) pickups.push({ type: 'apple', x: wx, y: wy, r: 13, bob: Math.random() * 6 });
          } else if (b === 3) {
            if (r < 0.16) obstacles.push({ type: 'pine', x: wx, y: wy, r: 18, solid: true, hp: 999 });
            else if (r < 0.23) obstacles.push({ type: 'bush', x: wx, y: wy, r: 16, solid: true, hp: 1 });
            else if (r < 0.25) obstacles.push({ type: 'rock', x: wx, y: wy, r: 17, solid: true, hp: 999 });
            else if (r < 0.268) pickups.push({ type: 'mushroom', x: wx, y: wy, r: 13, bob: Math.random() * 6 });
          } else if (b === 4) {
            if (r < 0.07) obstacles.push({ type: 'pillar', x: wx, y: wy, r: 17, solid: true, hp: 999 });
            else if (r < 0.105) obstacles.push({ type: 'crate', x: wx, y: wy, r: 16, solid: true, hp: 1 });
            else if (r < 0.13) pickups.push({ type: 'gem', x: wx, y: wy, r: 13, bob: Math.random() * 6 });
          }
        }
      }

      // 7) Sinh Slime & Cua biển đi tuần
      for (let i = 0; i < 16; i++) {
        const spot = findSpot([1, 2, 3, 4], 260, 0);
        if (!spot) continue;
        const tx = Math.floor(spot.x / TILE);
        const ty = Math.floor(spot.y / TILE);
        const isCrab = tiles[ty][tx] === 1;
        enemies.push({
          type: isCrab ? 'crab' : 'slime',
          x: spot.x,
          y: spot.y,
          homeX: spot.x,
          homeY: spot.y,
          r: 15,
          hp: 2,
          dir: Math.random() * Math.PI * 2,
          speed: isCrab ? 78 : 62,
          timer: 1 + Math.random() * 2,
          hurtTimer: 0,
          knockVx: 0,
          knockVy: 0
        });
      }

      // 8) Sinh đom đóm lung linh
      for (let i = 0; i < 45; i++) {
        fireflies.push({
          x: Math.random() * WORLD_W,
          y: Math.random() * WORLD_H,
          phase: Math.random() * Math.PI * 2,
          speedX: (Math.random() - 0.5) * 20,
          speedY: (Math.random() - 0.5) * 20
        });
      }

      revealFog(player.x, player.y, 4.6);
      updateHUD();
    }

    function revealFog(wx, wy, radiusTiles = 4.2) {
      const cx = Math.floor(wx / TILE);
      const cy = Math.floor(wy / TILE);
      const r = Math.ceil(radiusTiles);
      for (let dy = -r; dy <= r; dy++) {
        for (let dx = -r; dx <= r; dx++) {
          if (dx * dx + dy * dy <= radiusTiles * radiusTiles) {
            const tx = cx + dx;
            const ty = cy + dy;
            if (tx >= 0 && ty >= 0 && tx < MAP_W && ty < MAP_H) {
              fog[ty][tx] = 1;
            }
          }
        }
      }
    }

    /* =========================================================================
       5. HIỆU ỨNG & GIAO DIỆN
       ========================================================================= */
    function showBiomeBanner(biomeId) {
      const info = BIOME_INFO[biomeId];
      if (!info || biomeId === 0) return;
      biomeBanner.textContent = `${info.icon} Bạn đã đến ${info.name}!`;
      biomeBanner.classList.add('show');
      SoundFX.biome();
      if (bannerTimer) clearTimeout(bannerTimer);
      bannerTimer = setTimeout(() => biomeBanner.classList.remove('show'), 2600);
    }

    function spawnParticles(x, y, color, count = 10) {
      for (let i = 0; i < count; i++) {
        const a = Math.random() * Math.PI * 2;
        const spd = 40 + Math.random() * 140;
        particles.push({
          x, y,
          vx: Math.cos(a) * spd,
          vy: Math.sin(a) * spd - 20,
          size: 3 + Math.random() * 5,
          color,
          life: 0.4 + Math.random() * 0.3,
          maxLife: 0.7
        });
      }
    }

    function spawnFloatText(x, y, text, color = '#ffe082', size = 18) {
      floatTexts.push({ x, y, text, color, size, life: 1.0, maxLife: 1.0 });
    }

    function updateHUD() {
      let hearts = '';
      for (let i = 0; i < player.maxHp; i++) {
        hearts += i < player.hp ? '❤️' : '🤍';
      }
      heartsPill.textContent = hearts;
      relicText.textContent = player.relics;
      goldText.textContent = player.gold;
    }

    /* =========================================================================
       6. HÀNH ĐỘNG (VUNG GẬY, LƯỚT NHANH, MỞ RƯƠNG)
       ========================================================================= */
    function performAction() {
      if (gameState !== 'playing') return;
      SoundFX.init();

      // Mở rương gần nhất trước
      for (const c of chests) {
        if (!c.opened && dist(player.x, player.y, c.x, c.y) < 58) {
          tryOpenChest(c);
          return;
        }
      }

      if (player.attackCooldown > 0) return;
      player.attackTimer = 0.22;
      player.attackCooldown = 0.3;
      SoundFX.swing();

      const hitX = player.x + Math.cos(player.angle) * 34;
      const hitY = player.y + Math.sin(player.angle) * 34;

      // Chặt bụi rậm / đập hòm gỗ
      for (let i = obstacles.length - 1; i >= 0; i--) {
        const o = obstacles[i];
        if (o.type !== 'bush' && o.type !== 'crate') continue;
        if (dist(hitX, hitY, o.x, o.y) < 34) {
          SoundFX.bushCut();
          spawnParticles(o.x, o.y, o.type === 'bush' ? '#66bb6a' : '#a1887f', 12);
          // Rơi vàng hoặc táo ngẫu nhiên
          const roll = Math.random();
          if (roll < 0.45) {
            pickups.push({ type: 'coin', x: o.x, y: o.y, r: 12, bob: 0 });
          } else if (roll < 0.62) {
            pickups.push({ type: 'apple', x: o.x, y: o.y, r: 13, bob: 0 });
          }
          obstacles.splice(i, 1);
        }
      }

      // Đánh quái
      for (let i = enemies.length - 1; i >= 0; i--) {
        const e = enemies[i];
        if (dist(hitX, hitY, e.x, e.y) < 38) {
          e.hp--;
          e.hurtTimer = 0.25;
          const a = Math.atan2(e.y - player.y, e.x - player.x);
          e.knockVx = Math.cos(a) * 260;
          e.knockVy = Math.sin(a) * 260;
          SoundFX.enemyHit();
          spawnParticles(e.x, e.y, '#ffffff', 8);

          if (e.hp <= 0) {
            spawnParticles(e.x, e.y, e.type === 'crab' ? '#ff7043' : '#69f0ae', 16);
            pickups.push({ type: 'coin', x: e.x, y: e.y, r: 12, bob: 0 });
            spawnFloatText(e.x, e.y - 16, '+15đ!', '#ffe082', 18);
            player.gold += 15;
            updateHUD();
            enemies.splice(i, 1);
          }
        }
      }
    }

    function performDash() {
      if (gameState !== 'playing' || player.dashCooldown > 0) return;
      SoundFX.init();
      SoundFX.dash();
      player.dashTimer = 0.16;
      player.dashCooldown = 0.75;
      spawnParticles(player.x, player.y + 10, '#fff9c4', 8);
    }

    function tryOpenChest(c) {
      if (c.opened) return;
      if (c.isGrand) {
        if (player.relics < player.totalRelics) {
          spawnFloatText(c.x, c.y - 26, `Cần đủ 5 Cổ Vật! (${player.relics}/5)`, '#ffab91', 16);
          return;
        }
        c.opened = true;
        SoundFX.win();
        spawnParticles(c.x, c.y, '#ffd700', 40);
        spawnParticles(c.x, c.y, '#ff4081', 25);
        player.gold += 500;
        updateHUD();
        gameState = 'win';
        document.getElementById('winGold').textContent = player.gold;
        document.getElementById('winTime').textContent = `${Math.floor(timePlayed)}s`;
        winScreen.classList.remove('hidden');
        return;
      }

      c.opened = true;
      SoundFX.chest();
      const reward = 40 + Math.floor(Math.random() * 40);
      player.gold += reward;
      spawnParticles(c.x, c.y, '#ffd54f', 18);
      spawnFloatText(c.x, c.y - 20, `+${reward} Vàng!`, '#ffeb3b', 20);
      updateHUD();
    }

    /* =========================================================================
       7. CẬP NHẬT (UPDATE LOOP)
       ========================================================================= */
    function resolveCollision(entity, nx, ny) {
      let x = nx;
      let y = ny;

      // Không cho đi xuống biển sâu
      const tx = Math.floor(x / TILE);
      const ty = Math.floor(entity.y / TILE);
      if (isSolidTile(tx, ty)) x = entity.x;

      const tx2 = Math.floor(x / TILE);
      const ty2 = Math.floor(y / TILE);
      if (isSolidTile(tx2, ty2)) y = entity.y;

      // Va chạm với vật cản cứng
      for (const o of obstacles) {
        if (!o.solid) continue;
        const dx = x - o.x;
        const dy = y - o.y;
        const minDist = entity.r + o.r;
        const d = Math.hypot(dx, dy);
        if (d < minDist && d > 0.001) {
          const push = minDist - d;
          x += (dx / d) * push;
          y += (dy / d) * push;
        }
      }

      entity.x = Math.max(TILE, Math.min(WORLD_W - TILE, x));
      entity.y = Math.max(TILE, Math.min(WORLD_H - TILE, y));
    }

    function update(dt) {
      elapsed += dt;
      if (gameState !== 'playing') return;
      timePlayed += dt;

      // Giảm cooldown
      player.invuln = Math.max(0, player.invuln - dt);
      player.attackTimer = Math.max(0, player.attackTimer - dt);
      player.attackCooldown = Math.max(0, player.attackCooldown - dt);
      player.dashTimer = Math.max(0, player.dashTimer - dt);
      player.dashCooldown = Math.max(0, player.dashCooldown - dt);
      camera.shake = Math.max(0, camera.shake - dt);

      // Di chuyển nhân vật
      let ix = 0, iy = 0;
      if (keys.left) ix -= 1;
      if (keys.right) ix += 1;
      if (keys.up) iy -= 1;
      if (keys.down) iy += 1;

      if (ix !== 0 || iy !== 0) {
        const len = Math.hypot(ix, iy);
        ix /= len;
        iy /= len;
        player.angle = Math.atan2(iy, ix);
        player.walkPhase += dt * 12;
        player.stepTimer -= dt;
        if (player.stepTimer <= 0 && player.dashTimer <= 0) {
          SoundFX.step();
          player.stepTimer = 0.28;
        }
      } else {
        player.walkPhase = 0;
      }

      const spd = player.dashTimer > 0 ? player.speed * 2.5 : player.speed;
      if (player.dashTimer > 0) {
        spawnParticles(player.x, player.y + 8, '#fff8e1', 1);
      }

      const nx = player.x + (ix !== 0 || iy !== 0 ? ix : Math.cos(player.angle) * (player.dashTimer > 0 ? 1 : 0)) * spd * dt;
      const ny = player.y + (ix !== 0 || iy !== 0 ? iy : Math.sin(player.angle) * (player.dashTimer > 0 ? 1 : 0)) * spd * dt;
      resolveCollision(player, nx, ny);

      // Mở sương mù khám phá
      revealFog(player.x, player.y, 4.4);

      // Kiểm tra chuyển khu vực (biome)
      const btx = Math.floor(player.x / TILE);
      const bty = Math.floor(player.y / TILE);
      if (btx >= 0 && bty >= 0 && btx < MAP_W && bty < MAP_H) {
        const b = tiles[bty][btx];
        if (b !== 0 && b !== player.currentBiome) {
          player.currentBiome = b;
          showBiomeBanner(b);
        }
      }

      // Tự động mở rương khi chạm gần
      for (const c of chests) {
        if (!c.opened && dist(player.x, player.y, c.x, c.y) < 42) {
          tryOpenChest(c);
        }
      }

      // Nhặt vật phẩm
      for (let i = pickups.length - 1; i >= 0; i--) {
        const p = pickups[i];
        p.bob += dt * 4;
        if (dist(player.x, player.y, p.x, p.y) < player.r + p.r + 8) {
          if (p.type === 'coin') {
            SoundFX.coin();
            player.gold += 10;
            spawnParticles(p.x, p.y, '#ffd700', 7);
            spawnFloatText(p.x, p.y - 12, '+10', '#ffe082', 16);
          } else if (p.type === 'gem') {
            SoundFX.coin();
            player.gold += 35;
            spawnParticles(p.x, p.y, '#40c4ff', 10);
            spawnFloatText(p.x, p.y - 12, '+35 💎', '#80d8ff', 18);
          } else if (p.type === 'apple' || p.type === 'mushroom') {
            SoundFX.heal();
            if (player.hp < player.maxHp) {
              player.hp++;
              spawnFloatText(p.x, p.y - 12, '+1 ❤️', '#ff80ab', 18);
            } else {
              player.gold += 15;
              spawnFloatText(p.x, p.y - 12, '+15 Vàng', '#ffe082', 16);
            }
            spawnParticles(p.x, p.y, '#ff5252', 8);
          } else if (p.type === 'relic') {
            SoundFX.relic();
            player.relics++;
            player.gold += 100;
            spawnParticles(p.x, p.y, '#ffd700', 24);
            spawnParticles(p.x, p.y, '#ea80fc', 16);
            spawnFloatText(p.x, p.y - 24, `TÌM THẤY CỔ VẬT (${player.relics}/5)!`, '#ffd740', 22);
          }
          pickups.splice(i, 1);
          updateHUD();
        }
      }

      // Cập nhật quái đi tuần
      for (const e of enemies) {
        e.hurtTimer = Math.max(0, e.hurtTimer - dt);
        e.timer -= dt;
        if (e.timer <= 0) {
          e.timer = 1.4 + Math.random() * 1.8;
          // Đôi khi quay về gần điểm gốc
          if (dist(e.x, e.y, e.homeX, e.homeY) > 180) {
            e.dir = Math.atan2(e.homeY - e.y, e.homeX - e.x);
          } else {
            e.dir = Math.random() * Math.PI * 2;
          }
        }

        const vx = Math.cos(e.dir) * e.speed + e.knockVx;
        const vy = Math.sin(e.dir) * e.speed + e.knockVy;
        e.knockVx *= 0.85;
        e.knockVy *= 0.85;
        resolveCollision(e, e.x + vx * dt, e.y + vy * dt);

        // Chạm người chơi
        if (player.invuln <= 0 && dist(player.x, player.y, e.x, e.y) < player.r + e.r) {
          player.hp--;
          player.invuln = 1.2;
          camera.shake = 0.25;
          SoundFX.hurt();
          spawnParticles(player.x, player.y, '#ff5252', 12);
          spawnFloatText(player.x, player.y - 24, '-1 ❤️', '#ff5252', 20);
          updateHUD();

          if (player.hp <= 0) {
            gameState = 'gameover';
            document.getElementById('overRelic').textContent = `${player.relics}/5`;
            document.getElementById('overGold').textContent = player.gold;
            gameOverScreen.classList.remove('hidden');
          }
        }
      }

      // Cập nhật đom đóm
      for (const f of fireflies) {
        f.phase += dt * 3;
        f.x += f.speedX * dt;
        f.y += f.speedY * dt;
        if (f.x < 0 || f.x > WORLD_W) f.speedX *= -1;
        if (f.y < 0 || f.y > WORLD_H) f.speedY *= -1;
      }

      // Hạt & chữ bay
      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.life -= dt;
        p.x += p.vx * dt;
        p.y += p.vy * dt;
        p.vy += 180 * dt;
        if (p.life <= 0) particles.splice(i, 1);
      }

      for (let i = floatTexts.length - 1; i >= 0; i--) {
        const ft = floatTexts[i];
        ft.life -= dt;
        ft.y -= 38 * dt;
        if (ft.life <= 0) floatTexts.splice(i, 1);
      }

      // Camera mượt mà bám theo người chơi
      const targetCamX = player.x - canvas.width / 2;
      const targetCamY = player.y - canvas.height / 2;
      camera.x += (targetCamX - camera.x) * Math.min(1, dt * 8);
      camera.y += (targetCamY - camera.y) * Math.min(1, dt * 8);
      camera.x = Math.max(0, Math.min(WORLD_W - canvas.width, camera.x));
      camera.y = Math.max(0, Math.min(WORLD_H - canvas.height, camera.y));
    }

    /* =========================================================================
       8. VẼ THẾ GIỚI & MINIMAP
       ========================================================================= */
    function render() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      const shakeX = camera.shake > 0 ? (Math.random() - 0.5) * 10 : 0;
      const shakeY = camera.shake > 0 ? (Math.random() - 0.5) * 10 : 0;

      ctx.save();
      ctx.translate(-Math.floor(camera.x + shakeX), -Math.floor(camera.y + shakeY));

      const startTX = Math.max(0, Math.floor(camera.x / TILE) - 1);
      const endTX = Math.min(MAP_W - 1, Math.ceil((camera.x + canvas.width) / TILE) + 1);
      const startTY = Math.max(0, Math.floor(camera.y / TILE) - 1);
      const endTY = Math.min(MAP_H - 1, Math.ceil((camera.y + canvas.height) / TILE) + 1);

      // 1) Vẽ nền địa hình
      for (let y = startTY; y <= endTY; y++) {
        for (let x = startTX; x <= endTX; x++) {
          const b = tiles[y][x];
          const px = x * TILE;
          const py = y * TILE;

          if (b === 0) {
            const wave = Math.sin(elapsed * 2.5 + x * 0.7 + y * 0.5) * 6;
            ctx.fillStyle = wave > 2 ? '#1e88e5' : '#1976d2';
            ctx.fillRect(px, py, TILE + 1, TILE + 1);
            if ((x + y) % 3 === 0) {
              ctx.fillStyle = 'rgba(255,255,255,0.22)';
              ctx.fillRect(px + 8 + wave * 0.5, py + 18, 18, 3);
            }
          } else if (b === 1) {
            ctx.fillStyle = (x + y) % 2 === 0 ? '#ffe082' : '#ffd54f';
            ctx.fillRect(px, py, TILE + 1, TILE + 1);
          } else if (b === 2) {
            ctx.fillStyle = (x + y) % 2 === 0 ? '#7cb342' : '#8bc34a';
            ctx.fillRect(px, py, TILE + 1, TILE + 1);
            if ((x * 7 + y * 13) % 11 === 0) {
              ctx.fillStyle = '#fff59d';
              ctx.beginPath();
              ctx.arc(px + 20, py + 24, 3, 0, Math.PI * 2);
              ctx.fill();
            }
          } else if (b === 3) {
            ctx.fillStyle = (x + y) % 2 === 0 ? '#2e7d32' : '#388e3c';
            ctx.fillRect(px, py, TILE + 1, TILE + 1);
          } else if (b === 4) {
            ctx.fillStyle = (x + y) % 2 === 0 ? '#90a4ae' : '#a1b0b8';
            ctx.fillRect(px, py, TILE + 1, TILE + 1);
            ctx.strokeStyle = 'rgba(69, 90, 100, 0.35)';
            ctx.strokeRect(px + 2, py + 2, TILE - 4, TILE - 4);
          }
        }
      }

      // 2) Vẽ rương kho báu
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      for (const c of chests) {
        if (c.x < camera.x - 60 || c.x > camera.x + canvas.width + 60) continue;
        if (c.y < camera.y - 60 || c.y > camera.y + canvas.height + 60) continue;

        ctx.fillStyle = c.isGrand ? 'rgba(255, 215, 0, 0.28)' : 'rgba(0,0,0,0.22)';
        ctx.beginPath();
        ctx.ellipse(c.x, c.y + 14, c.isGrand ? 24 : 18, 9, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.font = `${c.isGrand ? 38 : 30}px sans-serif`;
        ctx.fillText(c.opened ? '📭' : (c.isGrand ? '👑' : '🎁'), c.x, c.y);
      }

      // 3) Vẽ vật phẩm nhặt
      for (const p of pickups) {
        const by = p.y + Math.sin(p.bob) * 4;
        if (p.type === 'relic') {
          ctx.fillStyle = 'rgba(255, 215, 0, 0.38)';
          ctx.beginPath();
          ctx.arc(p.x, by, 24 + Math.sin(elapsed * 5) * 4, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.font = `${p.type === 'relic' ? 30 : 22}px sans-serif`;
        const icon = p.type === 'coin' ? '🪙' : p.type === 'gem' ? '🔷' : p.type === 'apple' ? '🍎' : p.type === 'mushroom' ? '🍄' : '💎';
        ctx.fillText(icon, p.x, by);
      }

      // 4) Vẽ vật cản (cây, đá, bụi rậm, hòm gỗ, lửa trại)
      for (const o of obstacles) {
        if (o.x < camera.x - 60 || o.x > camera.x + canvas.width + 60) continue;
        if (o.y < camera.y - 60 || o.y > camera.y + canvas.height + 60) continue;

        ctx.fillStyle = 'rgba(0,0,0,0.2)';
        ctx.beginPath();
        ctx.ellipse(o.x, o.y + 14, o.r, 8, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.font = o.type === 'tree' || o.type === 'pine' || o.type === 'palm' ? '40px sans-serif' : '30px sans-serif';
        const ico =
          o.type === 'tree' ? '🌳' :
          o.type === 'pine' ? '🌲' :
          o.type === 'palm' ? '🌴' :
          o.type === 'rock' ? '🪨' :
          o.type === 'bush' ? '🌿' :
          o.type === 'crate' ? '📦' :
          o.type === 'pillar' ? '🗿' :
          o.type === 'campfire' ? '🔥' : '🪧';
        ctx.fillText(ico, o.x, o.y);
      }

      // 5) Vẽ quái vật (Slime & Cua biển)
      for (const e of enemies) {
        const bounce = Math.abs(Math.sin(elapsed * 6 + e.homeX)) * 4;
        ctx.fillStyle = 'rgba(0,0,0,0.22)';
        ctx.beginPath();
        ctx.ellipse(e.x, e.y + 14, 14, 6, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.font = '28px sans-serif';
        ctx.globalAlpha = e.hurtTimer > 0 ? 0.5 : 1;
        ctx.fillText(e.type === 'crab' ? '🦀' : '🟢', e.x, e.y - bounce);
        ctx.globalAlpha = 1;
      }

      // 6) Vẽ nhân vật nhà thám hiểm
      drawPlayer();

      // 7) Vẽ đom đóm bay lượn
      for (const f of fireflies) {
        if (f.x < camera.x || f.x > camera.x + canvas.width || f.y < camera.y || f.y > camera.y + canvas.height) continue;
        const alpha = 0.25 + 0.55 * (0.5 + 0.5 * Math.sin(f.phase));
        ctx.fillStyle = `rgba(255, 241, 118, ${alpha})`;
        ctx.beginPath();
        ctx.arc(f.x, f.y, 3, 0, Math.PI * 2);
        ctx.fill();
      }

      // 8) Vẽ sương mù khám phá (Fog of War)
      for (let y = startTY; y <= endTY; y++) {
        for (let x = startTX; x <= endTX; x++) {
          if (fog[y][x] === 0) {
            ctx.fillStyle = 'rgba(18, 36, 48, 0.84)';
            ctx.fillRect(x * TILE, y * TILE, TILE + 1, TILE + 1);
          }
        }
      }

      // 9) Vẽ hạt & chữ bay
      for (const p of particles) {
        ctx.globalAlpha = Math.max(0, p.life / p.maxLife);
        ctx.fillStyle = p.color;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.globalAlpha = 1;

      for (const ft of floatTexts) {
        ctx.globalAlpha = Math.max(0, ft.life / ft.maxLife);
        ctx.font = `900 ${ft.size}px 'Nunito', sans-serif`;
        ctx.lineWidth = 4;
        ctx.strokeStyle = '#3e2723';
        ctx.strokeText(ft.text, ft.x, ft.y);
        ctx.fillStyle = ft.color;
        ctx.fillText(ft.text, ft.x, ft.y);
      }
      ctx.globalAlpha = 1;

      ctx.restore();

      // 10) La bàn mũi tên dẫn tới Cổ Vật gần nhất (hoặc Kho Báu Cuối Cùng)
      if (compassOn && gameState === 'playing') {
        drawCompassArrow();
      }

      renderMinimap();
    }

    function drawPlayer() {
      const bob = Math.sin(player.walkPhase) * 3;
      ctx.save();
      ctx.translate(player.x, player.y);

      if (player.invuln > 0 && Math.floor(elapsed * 16) % 2 === 0) {
        ctx.globalAlpha = 0.45;
      }

      // Bóng đổ
      ctx.fillStyle = 'rgba(0,0,0,0.26)';
      ctx.beginPath();
      ctx.ellipse(0, 15, 14, 6, 0, 0, Math.PI * 2);
      ctx.fill();

      // Hiệu ứng vung gậy
      if (player.attackTimer > 0) {
        ctx.save();
        ctx.rotate(player.angle);
        ctx.strokeStyle = 'rgba(255, 248, 225, 0.85)';
        ctx.lineWidth = 7;
        ctx.beginPath();
        ctx.arc(0, 0, 34, -0.9, 0.9);
        ctx.stroke();
        ctx.restore();
      }

      // Ba lô thám hiểm
      ctx.fillStyle = '#795548';
      ctx.beginPath();
      ctx.roundRect(-13, -6 + bob, 26, 16, 6);
      ctx.fill();

      // Thân áo
      ctx.fillStyle = '#ff7043';
      ctx.beginPath();
      ctx.arc(0, 2 + bob, 12, 0, Math.PI * 2);
      ctx.fill();

      // Mũ tai bèo
      ctx.fillStyle = '#d7ccc8';
      ctx.beginPath();
      ctx.ellipse(0, -10 + bob, 16, 6, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#8d6e63';
      ctx.beginPath();
      ctx.arc(0, -12 + bob, 10, Math.PI, 0);
      ctx.fill();

      // Mắt hướng theo mặt
      const ex = Math.cos(player.angle) * 4;
      const ey = Math.sin(player.angle) * 2;
      ctx.fillStyle = '#3e2723';
      ctx.beginPath();
      ctx.arc(-3 + ex, -3 + bob + ey, 2, 0, Math.PI * 2);
      ctx.arc(4 + ex, -3 + bob + ey, 2, 0, Math.PI * 2);
      ctx.fill();

      ctx.restore();
    }

    function drawCompassArrow() {
      let target = null;
      let bestDist = Infinity;

      for (const p of pickups) {
        if (p.type === 'relic') {
          const d = dist(player.x, player.y, p.x, p.y);
          if (d < bestDist) { bestDist = d; target = p; }
        }
      }
      if (!target) {
        target = chests.find(c => c.isGrand && !c.opened);
      }
      if (!target) return;

      const angle = Math.atan2(target.y - player.y, target.x - player.x);
      const sx = player.x - camera.x + Math.cos(angle) * 46;
      const sy = player.y - camera.y + Math.sin(angle) * 46;

      ctx.save();
      ctx.translate(sx, sy);
      ctx.rotate(angle);
      ctx.fillStyle = player.relics >= player.totalRelics ? '#ffd700' : '#ffca28';
      ctx.strokeStyle = '#5d4037';
      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.moveTo(10, 0);
      ctx.lineTo(-7, -7);
      ctx.lineTo(-3, 0);
      ctx.lineTo(-7, 7);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();
      ctx.restore();
    }

    function renderMinimap() {
      const mw = miniCanvas.width;
      const mh = miniCanvas.height;
      const sx = mw / MAP_W;
      const sy = mh / MAP_H;

      miniCtx.clearRect(0, 0, mw, mh);

      for (let y = 0; y < MAP_H; y++) {
        for (let x = 0; x < MAP_W; x++) {
          if (fog[y][x] === 0) {
            miniCtx.fillStyle = '#1b3140';
          } else {
            const b = tiles[y][x];
            miniCtx.fillStyle =
              b === 0 ? '#1976d2' :
              b === 1 ? '#ffd54f' :
              b === 2 ? '#8bc34a' :
              b === 3 ? '#2e7d32' : '#90a4ae';
          }
          miniCtx.fillRect(x * sx, y * sy, sx + 0.5, sy + 0.5);
        }
      }

      // Chấm cổ vật trên minimap (hiển thị khi bật la bàn)
      if (compassOn) {
        for (const p of pickups) {
          if (p.type === 'relic') {
            miniCtx.fillStyle = '#ffeb3b';
            miniCtx.beginPath();
            miniCtx.arc((p.x / TILE) * sx, (p.y / TILE) * sy, 3.2, 0, Math.PI * 2);
            miniCtx.fill();
          }
        }
      }

      // Kho báu cuối cùng
      const grand = chests.find(c => c.isGrand && !c.opened);
      if (grand && (fog[Math.floor(grand.y / TILE)][Math.floor(grand.x / TILE)] === 1 || player.relics >= player.totalRelics)) {
        miniCtx.fillStyle = '#ff4081';
        miniCtx.beginPath();
        miniCtx.arc((grand.x / TILE) * sx, (grand.y / TILE) * sy, 4, 0, Math.PI * 2);
        miniCtx.fill();
      }

      // Vị trí người chơi
      miniCtx.fillStyle = '#ffffff';
      miniCtx.beginPath();
      miniCtx.arc((player.x / TILE) * sx, (player.y / TILE) * sy, 3.6, 0, Math.PI * 2);
      miniCtx.fill();
    }

    /* =========================================================================
       9. VÒNG LẶP & SỰ KIỆN
       ========================================================================= */
    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    function loop(ts) {
      if (!lastTimestamp) lastTimestamp = ts;
      const dt = Math.min(0.05, (ts - lastTimestamp) / 1000);
      lastTimestamp = ts;

      update(dt);
      render();
      requestAnimationFrame(loop);
    }

    // Phím máy tính
    window.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowUp' || e.key === 'w' || e.key === 'W') keys.up = true;
      if (e.key === 'ArrowDown' || e.key === 's' || e.key === 'S') keys.down = true;
      if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') keys.left = true;
      if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') keys.right = true;
      if (e.key === ' ') { e.preventDefault(); performAction(); }
      if (e.key === 'Shift') performDash();
    });
    window.addEventListener('keyup', (e) => {
      if (e.key === 'ArrowUp' || e.key === 'w' || e.key === 'W') keys.up = false;
      if (e.key === 'ArrowDown' || e.key === 's' || e.key === 'S') keys.down = false;
      if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') keys.left = false;
      if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') keys.right = false;
    });

    // Cảm ứng D-pad
    document.querySelectorAll('.dpad-btn').forEach(btn => {
      const dir = btn.dataset.dir;
      const on = (e) => { e.preventDefault(); keys[dir] = true; btn.classList.add('pressed'); };
      const off = (e) => { e.preventDefault(); keys[dir] = false; btn.classList.remove('pressed'); };
      btn.addEventListener('touchstart', on, { passive: false });
      btn.addEventListener('touchend', off, { passive: false });
      btn.addEventListener('mousedown', on);
      btn.addEventListener('mouseup', off);
      btn.addEventListener('mouseleave', off);
    });

    document.getElementById('touchAction').addEventListener('touchstart', (e) => { e.preventDefault(); performAction(); }, { passive: false });
    document.getElementById('touchDash').addEventListener('touchstart', (e) => { e.preventDefault(); performDash(); }, { passive: false });

    function startNewGame() {
      SoundFX.init();
      generateWorld();
      gameState = 'playing';
      hud.style.display = 'flex';
      startScreen.classList.add('hidden');
      winScreen.classList.add('hidden');
      gameOverScreen.classList.add('hidden');
      if (window.matchMedia('(pointer: coarse)').matches) {
        touchControls.style.display = 'flex';
      }
      showBiomeBanner(player.currentBiome);
    }

    document.getElementById('startBtn').addEventListener('click', startNewGame);
    document.getElementById('playAgainWinBtn').addEventListener('click', startNewGame);
    document.getElementById('playAgainOverBtn').addEventListener('click', startNewGame);
    regenBtn.addEventListener('click', startNewGame);

    compassBtn.addEventListener('click', () => {
      compassOn = !compassOn;
      compassBtn.classList.toggle('active', compassOn);
    });

    soundBtn.addEventListener('click', () => {
      SoundFX.init();
      const on = SoundFX.toggle();
      soundBtn.textContent = on ? '🔊' : '🔇';
    });

    // Khởi tạo sẵn một bản đồ làm nền
    generateWorld();
    requestAnimationFrame(loop);
  </script>
</body>
</html>
