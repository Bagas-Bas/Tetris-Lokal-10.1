# Tetris-Lokal-10.1
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>📱 Tetris Mobile</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
    }

    body {
      background: #0a0e1a;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      padding: 8px;
      touch-action: manipulation;
      overflow: hidden;
    }

    .game-wrapper {
      background: linear-gradient(160deg, #141c2e, #0b101f);
      border-radius: 32px;
      padding: 16px 14px 20px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.8), inset 0 1px 2px rgba(255,255,255,0.05);
      border: 1px solid #2a3650;
      max-width: 420px;
      width: 100%;
    }

    /* ===== TOP ROW ===== */
    .top-section {
      display: flex;
      gap: 12px;
      align-items: stretch;
      margin-bottom: 12px;
    }

    /* BOARD */
    .board-wrap {
      flex: 0 0 auto;
      position: relative;
    }

    canvas#board {
      display: block;
      background: #0e121f;
      border-radius: 20px;
      box-shadow: inset 0 0 0 1px #2f3d5a, 0 12px 24px rgba(0,0,0,0.6);
      width: 200px;
      height: 400px;
      image-rendering: crisp-edges;
      touch-action: none;
    }

    /* PANEL INFO */
    .info-panel {
      flex: 1;
      min-width: 0;
      background: #111827;
      border-radius: 20px;
      padding: 12px 10px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      box-shadow: inset 0 2px 6px rgba(0,0,0,0.6), 0 4px 12px rgba(0,0,0,0.4);
      border: 1px solid #26324a;
    }

    .score-box, .highscore-box {
      background: #0b111f;
      border-radius: 14px;
      padding: 4px 8px;
      text-align: center;
    }

    .score-box .label, .highscore-box .label {
      font-size: 9px;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      color: #6a7fa0;
    }

    .score-box span, .highscore-box span {
      display: block;
      font-weight: 700;
      font-size: 22px;
      line-height: 1.2;
    }

    .score-box span {
      color: #d7e6ff;
      text-shadow: 0 0 16px #3f6fff44;
    }

    .highscore-box span {
      color: #fad974;
      text-shadow: 0 0 20px #f7b32b55;
    }

    .highscore-box {
      border: 1px solid #f7c94830;
    }

    /* NEXT */
    .next-wrap {
      background: #0b111f;
      border-radius: 14px;
      padding: 6px 4px;
      display: flex;
      flex-direction: column;
      align-items: center;
      border: 1px solid #1f2c42;
    }

    .next-wrap .label {
      font-size: 9px;
      color: #6a7fa0;
      letter-spacing: 2px;
      text-transform: uppercase;
    }

    canvas#nextCanvas {
      background: #0b111f;
      border-radius: 12px;
      width: 72px;
      height: 72px;
      image-rendering: crisp-edges;
      touch-action: none;
    }

    .status-text {
      font-size: 12px;
      color: #9bb0d6;
      background: #0f172a;
      padding: 3px 10px;
      border-radius: 30px;
      border-left: 3px solid #f7b32b;
      text-align: center;
      margin-top: 2px;
    }

    /* ===== TOUCH CONTROLS ===== */
    .touch-controls {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      margin-top: 10px;
    }

    .touch-btn {
      background: #1a253d;
      border: none;
      border-radius: 16px;
      color: #d2e0ff;
      font-size: 28px;
      font-weight: 700;
      padding: 14px 0;
      box-shadow: 0 5px 0 #080c17, 0 6px 16px rgba(0,0,0,0.5);
      transition: all 0.04s ease;
      border: 1px solid #344669;
      cursor: pointer;
      touch-action: manipulation;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 56px;
      -webkit-touch-callout: none;
      position: relative;
    }

    .touch-btn:active {
      transform: translateY(3px);
      box-shadow: 0 2px 0 #080c17;
    }

    .touch-btn .sub {
      font-size: 10px;
      font-weight: 400;
      letter-spacing: 0.5px;
      opacity: 0.7;
      margin-top: 1px;
    }

    /* Warna khusus */
    .touch-btn.left {
      background: #1a2a44;
      border-color: #3a5a8a;
    }
    .touch-btn.right {
      background: #1a2a44;
      border-color: #3a5a8a;
    }
    .touch-btn.rotate {
      background: #1f3a44;
      border-color: #4a7a8a;
    }
    .touch-btn.down {
      background: #2a2a44;
      border-color: #5a5a8a;
    }
    .touch-btn.drop {
      background: #3a2f1f;
      border-color: #8a7a4f;
      grid-column: span 1;
    }
    .touch-btn.restart {
      background: #2a1f3a;
      border-color: #6a4f8a;
      grid-column: span 1;
      font-size: 20px;
    }

    /* tombol besar untuk drop & restart di bawah */
    .touch-controls-bottom {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-top: 8px;
    }

    .touch-btn.wide {
      grid-column: span 1;
      font-size: 18px;
      padding: 12px 0;
      min-height: 48px;
    }

    .touch-btn.drop-big {
      background: #3a2f1f;
      border-color: #8a7a4f;
    }

    .touch-btn.restart-big {
      background: #2a1f3a;
      border-color: #6a4f8a;
    }

    .touch-btn .icon {
      font-size: 22px;
      line-height: 1;
    }
    .touch-btn .label-btn {
      font-size: 10px;
      font-weight: 400;
      opacity: 0.8;
      letter-spacing: 0.5px;
    }

    /* responsive */
    @media (max-width: 380px) {
      .game-wrapper { padding: 10px 8px 14px; }
      canvas#board { width: 160px; height: 320px; }
      .info-panel { padding: 8px 6px; }
      .score-box span, .highscore-box span { font-size: 18px; }
      canvas#nextCanvas { width: 60px; height: 60px; }
      .touch-btn { font-size: 22px; min-height: 44px; padding: 10px 0; }
      .touch-btn .sub { font-size: 8px; }
      .touch-btn .icon { font-size: 18px; }
    }

    @media (min-width: 600px) {
      .game-wrapper { max-width: 480px; padding: 20px 24px 28px; }
      canvas#board { width: 240px; height: 480px; }
      .info-panel { padding: 16px 14px; }
      .score-box span, .highscore-box span { font-size: 28px; }
      canvas#nextCanvas { width: 84px; height: 84px; }
      .touch-btn { font-size: 32px; min-height: 64px; padding: 16px 0; }
    }
  </style>
</head>
<body>
<div class="game-wrapper">
  <!-- TOP: Board + Info -->
  <div class="top-section">
    <div class="board-wrap">
      <canvas id="board" width="300" height="600"></canvas>
    </div>

    <div class="info-panel">
      <div class="score-box">
        <div class="label">⭐ SKOR</div>
        <span id="scoreDisplay">0</span>
      </div>
      <div class="highscore-box">
        <div class="label">🏆 TERTINGGI</div>
        <span id="highScoreDisplay">0</span>
      </div>
      <div class="next-wrap">
        <div class="label">▶ berikutnya</div>
        <canvas id="nextCanvas" width="120" height="120"></canvas>
      </div>
      <div id="statusMessage" class="status-text">▶ bermain</div>
    </div>
  </div>

  <!-- CONTROLS: 4 tombol utama -->
  <div class="touch-controls">
    <button class="touch-btn left" id="leftBtn">
      <span class="icon">◀</span>
      <span class="sub">kiri</span>
    </button>
    <button class="touch-btn right" id="rightBtn">
      <span class="icon">▶</span>
      <span class="sub">kanan</span>
    </button>
    <button class="touch-btn rotate" id="rotateBtn">
      <span class="icon">↻</span>
      <span class="sub">putar</span>
    </button>
    <button class="touch-btn down" id="downBtn">
      <span class="icon">▼</span>
      <span class="sub">turun</span>
    </button>
  </div>

  <!-- BOTTOM: Drop + Restart -->
  <div class="touch-controls-bottom">
    <button class="touch-btn wide drop-big" id="dropBtn">
      <span class="icon">⬇⬇</span>
      <span class="label-btn">jatuh</span>
    </button>
    <button class="touch-btn wide restart-big" id="restartBtn">
      <span class="icon">⟳</span>
      <span class="label-btn">ulang</span>
    </button>
  </div>
</div>

<script>
  (function() {
    // ---------- KONSTANTA ----------
    const COLS = 10;
    const ROWS = 20;
    const BLOCK_SIZE = 30;

    const COLORS = [
      '#0b101c',
      '#43d9e6', // I
      '#f7d44a', // O
      '#b484e0', // T
      '#5fba7a', // S
      '#e86262', // Z
      '#e9a35c', // L
      '#4f8ae8'  // J
    ];

    const SHAPES = [
      [],
      [[1,1,1,1]],
      [[1,1],[1,1]],
      [[0,1,0],[1,1,1]],
      [[0,1,1],[1,1,0]],
      [[1,1,0],[0,1,1]],
      [[1,0,0],[1,1,1]],
      [[0,0,1],[1,1,1]]
    ];

    // ---------- DOM ----------
    const boardCanvas = document.getElementById('board');
    const ctx = boardCanvas.getContext('2d');
    const nextCanvas = document.getElementById('nextCanvas');
    const nextCtx = nextCanvas.getContext('2d');
    const scoreSpan = document.getElementById('scoreDisplay');
    const highScoreSpan = document.getElementById('highScoreDisplay');
    const statusMsg = document.getElementById('statusMessage');

    // ---------- STATE ----------
    let board = Array(ROWS).fill().map(() => Array(COLS).fill(0));
    let score = 0;
    let highScore = parseInt(localStorage.getItem('tetrisHighScore')) || 0;
    let gameOver = false;
    let gameInterval = null;
    let intervalTime = 400;
    let dropInterval = null; // untuk akselerasi saat tombol down ditekan

    let currentPiece = {
      shapeIdx: 1,
      matrix: [],
      row: 0,
      col: 3,
    };
    let nextShapeIdx = 1;

    // ---------- helper ----------
    function randomShape() {
      return Math.floor(Math.random() * 7) + 1;
    }

    function getMatrix(shapeIdx) {
      return SHAPES[shapeIdx].map(row => [...row]);
    }

    function spawnPiece() {
      if (gameOver) return false;

      const shapeIdx = nextShapeIdx;
      const matrix = getMatrix(shapeIdx);
      currentPiece.shapeIdx = shapeIdx;
      currentPiece.matrix = matrix;
      currentPiece.row = 0;
      currentPiece.col = Math.floor((COLS - matrix[0].length) / 2);

      nextShapeIdx = randomShape();
      drawNext();

      if (collision(currentPiece.matrix, currentPiece.row, currentPiece.col)) {
        gameOver = true;
        clearInterval(gameInterval);
        gameInterval = null;
        statusMsg.innerText = '💀 GAME OVER';
        return false;
      }
      return true;
    }

    function collision(matrix, row, col) {
      for (let r = 0; r < matrix.length; r++) {
        for (let c = 0; c < matrix[0].length; c++) {
          if (matrix[r][c] !== 0) {
            const boardR = row + r;
            const boardC = col + c;
            if (boardR >= ROWS || boardC < 0 || boardC >= COLS || boardR < 0) return true;
            if (boardR >= 0 && board[boardR][boardC] !== 0) return true;
          }
        }
      }
      return false;
    }

    function mergePiece() {
      const { matrix, row, col, shapeIdx } = currentPiece;
      for (let r = 0; r < matrix.length; r++) {
        for (let c = 0; c < matrix[0].length; c++) {
          if (matrix[r][c] !== 0) {
            const boardR = row + r;
            const boardC = col + c;
            if (boardR >= 0 && boardR < ROWS && boardC >= 0 && boardC < COLS) {
              board[boardR][boardC] = shapeIdx;
            }
          }
        }
      }

      let cleared = 0;
      for (let r = ROWS - 1; r >= 0; ) {
        let full = true;
        for (let c = 0; c < COLS; c++) {
          if (board[r][c] === 0) { full = false; break; }
        }
        if (full) {
          for (let r2 = r; r2 > 0; r2--) {
            board[r2] = [...board[r2-1]];
          }
          board[0] = Array(COLS).fill(0);
          cleared++;
        } else {
          r--;
        }
      }

      if (cleared > 0) {
        const points = [0, 100, 300, 600, 1000];
        const addScore = points[Math.min(cleared,4)];
        score += addScore;
        updateScoreUI();
        if (score > highScore) {
          highScore = score;
          localStorage.setItem('tetrisHighScore', highScore.toString());
          highScoreSpan.innerText = highScore;
        }
      }

      const success = spawnPiece();
      if (!success) {
        stopGameLoop();
      }
      drawBoard();
    }

    // ---------- gerakan ----------
    function movePiece(dRow, dCol) {
      if (gameOver) return false;
      const { matrix, row, col } = currentPiece;
      if (!collision(matrix, row + dRow, col + dCol)) {
        currentPiece.row += dRow;
        currentPiece.col += dCol;
        drawBoard();
        return true;
      }
      if (dRow === 1) {
        mergePiece();
        drawBoard();
      }
      return false;
    }

    function rotatePiece() {
      if (gameOver) return;
      const matrix = currentPiece.matrix;
      const rotated = matrix[0].map((_, idx) => matrix.map(row => row[idx]).reverse());
      if (!collision(rotated, currentPiece.row, currentPiece.col)) {
        currentPiece.matrix = rotated;
        drawBoard();
        return;
      }
      if (!collision(rotated, currentPiece.row, currentPiece.col - 1)) {
        currentPiece.matrix = rotated;
        currentPiece.col -= 1;
        drawBoard();
        return;
      }
      if (!collision(rotated, currentPiece.row, currentPiece.col + 1)) {
        currentPiece.matrix = rotated;
        currentPiece.col += 1;
        drawBoard();
        return;
      }
    }

    function hardDrop() {
      if (gameOver) return;
      while (!collision(currentPiece.matrix, currentPiece.row + 1, currentPiece.col)) {
        currentPiece.row += 1;
      }
      mergePiece();
      drawBoard();
    }

    // ---------- UI ----------
    function updateScoreUI() {
      scoreSpan.innerText = score;
      highScoreSpan.innerText = highScore;
    }

    function drawBoard() {
      ctx.clearRect(0, 0, 300, 600);
      for (let r = 0; r < ROWS; r++) {
        for (let c = 0; c < COLS; c++) {
          const val = board[r][c];
          ctx.fillStyle = COLORS[val] || '#1a2338';
          ctx.fillRect(c * BLOCK_SIZE, r * BLOCK_SIZE, BLOCK_SIZE-0.5, BLOCK_SIZE-0.5);
          if (val !== 0) {
            ctx.fillStyle = 'rgba(255,255,255,0.07)';
            ctx.fillRect(c * BLOCK_SIZE, r * BLOCK_SIZE, BLOCK_SIZE-0.5, 3);
          }
        }
      }

      const { matrix, row, col, shapeIdx } = currentPiece;
      if (matrix && !gameOver) {
        for (let r = 0; r < matrix.length; r++) {
          for (let c = 0; c < matrix[0].length; c++) {
            if (matrix[r][c] !== 0) {
              const x = (col + c) * BLOCK_SIZE;
              const y = (row + r) * BLOCK_SIZE;
              ctx.fillStyle = COLORS[shapeIdx];
              ctx.fillRect(x, y, BLOCK_SIZE-0.5, BLOCK_SIZE-0.5);
              ctx.fillStyle = 'rgba(255,255,255,0.13)';
              ctx.fillRect(x, y, BLOCK_SIZE-0.5, 3);
            }
          }
        }
      }

      ctx.strokeStyle = '#1f2a40';
      ctx.lineWidth = 0.5;
      for (let r = 0; r <= ROWS; r++) {
        ctx.beginPath();
        ctx.moveTo(0, r * BLOCK_SIZE);
        ctx.lineTo(300, r * BLOCK_SIZE);
        ctx.stroke();
      }
      for (let c = 0; c <= COLS; c++) {
        ctx.beginPath();
        ctx.moveTo(c * BLOCK_SIZE, 0);
        ctx.lineTo(c * BLOCK_SIZE, 600);
        ctx.stroke();
      }
    }

    function drawNext() {
      nextCtx.clearRect(0, 0, 120, 120);
      const matrix = getMatrix(nextShapeIdx);
      const block = 26;
      const cols = matrix[0].length;
      const rows = matrix.length;
      const offsetX = (120 - cols * block) / 2;
      const offsetY = (120 - rows * block) / 2;

      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          if (matrix[r][c] !== 0) {
            nextCtx.fillStyle = COLORS[nextShapeIdx];
            nextCtx.shadowColor = '#ffffff20';
            nextCtx.shadowBlur = 6;
            nextCtx.fillRect(offsetX + c * block, offsetY + r * block, block-0.5, block-0.5);
            nextCtx.shadowBlur = 0;
          }
        }
      }
    }

    // ---------- game loop ----------
    function gameTick() {
      if (!gameOver) {
        movePiece(1, 0);
      }
    }

    function startGameLoop() {
      if (gameInterval) clearInterval(gameInterval);
      gameInterval = setInterval(gameTick, intervalTime);
    }

    function stopGameLoop() {
      if (gameInterval) {
        clearInterval(gameInterval);
        gameInterval = null;
      }
    }

    // ---------- init / restart ----------
    function initGame() {
      stopGameLoop();
      board = Array(ROWS).fill().map(() => Array(COLS).fill(0));
      score = 0;
      gameOver = false;
      statusMsg.innerText = '▶ bermain';

      highScore = parseInt(localStorage.getItem('tetrisHighScore')) || 0;
      highScoreSpan.innerText = highScore;
      updateScoreUI();

      nextShapeIdx = randomShape();
      drawNext();
      const success = spawnPiece();
      if (!success) {
        gameOver = true;
        statusMsg.innerText = '💀 GAME OVER';
      }
      drawBoard();
      startGameLoop();
    }

    // ---------- event: tombol sentuh (optimasi) ----------
    function setupTouchButton(id, action, repeatable = false) {
      const btn = document.getElementById(id);
      if (!btn) return;

      let holdInterval = null;

      const startAction = (e) => {
        e.preventDefault();
        action();

        if (repeatable) {
          // repeat setiap 120ms saat ditahan
          if (holdInterval) clearInterval(holdInterval);
          holdInterval = setInterval(() => {
            action();
          }, 120);
        }
      };

      const stopAction = (e) => {
        e.preventDefault();
        if (holdInterval) {
          clearInterval(holdInterval);
          holdInterval = null;
        }
      };

      btn.addEventListener('touchstart', startAction, { passive: false });
      btn.addEventListener('touchend', stopAction, { passive: false });
      btn.addEventListener('touchcancel', stopAction, { passive: false });
      btn.addEventListener('mousedown', startAction);
      btn.addEventListener('mouseup', stopAction);
      btn.addEventListener('mouseleave', stopAction);
    }

    // Setup: kiri/kanan/bawah repeatable, sisanya sekali tekan
    setupTouchButton('leftBtn', () => movePiece(0, -1), true);
    setupTouchButton('rightBtn', () => movePiece(0, 1), true);
    setupTouchButton('downBtn', () => movePiece(1, 0), true);
    setupTouchButton('rotateBtn', rotatePiece, false);
    setupTouchButton('dropBtn', hardDrop, false);
    setupTouchButton('restartBtn', initGame, false);

    // ---------- mulai ----------
    highScoreSpan.innerText = highScore;
    initGame();
  })();
</script>
</body>
</html>
