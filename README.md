<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>XO Game – Tic Tac Toe</title>
  <style>
    :root {
      --bg: #f7f8fb;
      --card: #fff;
      --accent: #222;
      --x: #e53935;
      --o: #1e88e5;
    }
    body {
      margin: 0;
      background: var(--bg);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, 'Noto Sans', sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      padding: 20px;
    }
    .wrap {
      width: 100%;
      max-width: 420px;
      background: var(--card);
      padding: 18px;
      border-radius: 14px;
      box-shadow: 0 10px 30px rgba(10,10,20,0.08);
    }
    h1 {
      margin: 0 0 8px;
      font-size: 20px;
      text-align: center;
    }
    .meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }
    .turn {
      font-weight: 600;
    }
    .board {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      background: transparent;
    }
    .cell {
      aspect-ratio: 1/1;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #f0f3ff;
      border-radius: 10px;
      font-size: 48px;
      font-weight: 800;
      color: var(--accent);
      user-select: none;
      touch-action: manipulation;
    }
    .cell.x { color: var(--x); }
    .cell.o { color: var(--o); }
    .controls {
      display: flex;
      gap: 8px;
      justify-content: center;
      margin-top: 12px;
    }
    button {
      padding: 8px 12px;
      border-radius: 10px;
      border: none;
      background: var(--accent);
      color: #fff;
      font-weight: 600;
      cursor: pointer;
    }
    .score {
      display: flex;
      gap: 10px;
      justify-content: center;
      margin-top: 8px;
    }
    .score div {
      background: #f6f7fb;
      padding: 6px 10px;
      border-radius: 8px;
    }
    .message {
      margin-top: 10px;
      text-align: center;
      font-weight: 600;
    }
    @media (max-width: 420px) {
      .cell { font-size: 38px; }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>เกม XO (Tic Tac Toe)</h1>
    <div class="meta">
      <div class="turn">ตา: <span id="current">X</span></div>
      <button id="modeBtn">โหมด: 2 ผู้เล่น</button>
    </div>

    <div class="board" id="board"></div>

    <div class="controls">
      <button id="reset">เริ่มใหม่</button>
      <button id="undo">ย้อนกลับ</button>
    </div>

    <div class="score">
      <div>X: <span id="scoreX">0</span></div>
      <div>เสมอ: <span id="scoreT">0</span></div>
      <div>O: <span id="scoreO">0</span></div>
    </div>

    <div class="message" id="message"></div>
  </div>

  <script>
    const boardEl = document.getElementById('board');
    const currentEl = document.getElementById('current');
    const messageEl = document.getElementById('message');
    const modeBtn = document.getElementById('modeBtn');
    const resetBtn = document.getElementById('reset');
    const undoBtn = document.getElementById('undo');
    const scoreX = document.getElementById('scoreX');
    const scoreO = document.getElementById('scoreO');
    const scoreT = document.getElementById('scoreT');

    let board = Array(9).fill('');
    let current = 'X';
    let history = [];
    let scores = { X: 0, O: 0, T: 0 };
    let gameOver = false;
    let singlePlayer = false; // false = 2 ผู้เล่น, true = vs AI

    function renderBoard() {
      boardEl.innerHTML = '';
      board.forEach((val, i) => {
        const cell = document.createElement('div');
        cell.className = 'cell' + (val ? ' ' + val.toLowerCase() : '');
        cell.dataset.index = i;
        cell.textContent = val;
        cell.addEventListener('click', onCellClick);
        boardEl.appendChild(cell);
      });
      currentEl.textContent = current;
    }

    function onCellClick(e) {
      const i = Number(e.currentTarget.dataset.index);
      if (gameOver || board[i]) return;
      makeMove(i, current);
      if (singlePlayer && !gameOver) {
        setTimeout(() => {
          const aiMove = computeBestMove(board, 'O');
          if (aiMove !== null) makeMove(aiMove, 'O');
        }, 300);
      }
    }

    function makeMove(i, player) {
      history.push(board.slice());
      board[i] = player;
      checkResult();
      if (!gameOver) {
        current = (player === 'X') ? 'O' : 'X';
      }
      renderBoard();
    }

    function checkResult() {
      const wins = [
        [0, 1, 2], [3, 4, 5], [6, 7, 8],
        [0, 3, 6], [1, 4, 7], [2, 5, 8],
        [0, 4, 8], [2, 4, 6]
      ];
      for (const w of wins) {
        const [a, b, c] = w;
        if (board[a] && board[a] === board[b] && board[b] === board[c]) {
          gameOver = true;
          messageEl.textContent = board[a] + ' ชนะ!';
          scores[board[a]]++;
          updateScore();
          highlightWin(w);
          return;
        }
      }
      if (board.every(v => v !== '')) {
        gameOver = true;
        messageEl.textContent = 'เสมอ!';
        scores.T++;
        updateScore();
      }
    }

    function highlightWin(win) {
      win.forEach(idx => {
        const cell = boardEl.querySelector(`[data-index="${idx}"]`);
        if (cell) cell.style.boxShadow = '0 6px 18px rgba(0,0,0,0.12) inset';
      });
    }

    function updateScore() {
      scoreX.textContent = scores.X;
      scoreO.textContent = scores.O;
      scoreT.textContent = scores.T;
    }

    resetBtn.addEventListener('click', () => {
      board = Array(9).fill('');
      history = [];
      current = 'X';
      gameOver = false;
      messageEl.textContent = '';
      renderBoard();
    });

    undoBtn.addEventListener('click', () => {
      if (history.length === 0 || gameOver) return;
      board = history.pop();
      current = (current === 'X') ? 'O' : 'X';
      messageEl.textContent = '';
      renderBoard();
    });

    modeBtn.addEventListener('click', () => {
      singlePlayer = !singlePlayer;
      modeBtn.textContent = singlePlayer ? 'โหมด: vs AI' : 'โหมด: 2 ผู้เล่น';
      resetBtn.click();
    });

    function computeBestMove(state, aiPlayer) {
      const huPlayer = aiPlayer === 'O' ? 'X' : 'O';
      const avail = state.map((v, i) => v === '' ? i : null).filter(v => v !== null);
      if (avail.length === 0) return null;

      function minimax(newBoard, player) {
        const availSpots = newBoard.map((v, i) => v === '' ? i : null).filter(v => v !== null);
        const winner = checkWinnerForMinimax(newBoard);
        if (winner === huPlayer) return { score: -10 };
        else if (winner === aiPlayer) return { score: 10 };
        else if (availSpots.length === 0) return { score: 0 };

        const moves = [];
        for (let i of availSpots) {
          const move = { index: i };
          newBoard[i] = player;
          if (player === aiPlayer) {
            const result = minimax(newBoard, huPlayer);
            move.score = result.score;
          } else {
            const result = minimax(newBoard, aiPlayer);
            move.score = result.score;
          }
          newBoard[i] = '';
          moves.push(move);
        }

        let bestMove;
        if (player === aiPlayer) {
          let bestScore = -Infinity;
          for (const m of moves) if (m.score > bestScore) { bestScore = m.score; bestMove = m; }
        } else {
          let bestScore = Infinity;
          for (const m of moves) if (m.score < bestScore) { bestScore = m.score; bestMove = m; }
        }
        return bestMove;
      }

      const boardCopy = state.slice();
      const best = minimax(boardCopy, aiPlayer);
      return best.index;
    }

    function checkWinnerForMinimax(b) {
      const wins = [
        [0, 1, 2], [3, 4, 5], [6, 7, 8],
        [0, 3, 6], [1, 4, 7], [2, 5, 8],
        [0, 4, 8], [2, 4, 6]
      ];
      for (const w of wins) {
        const [a, b, c] = w;
        if (b[a] && b[a] === b[b] && b[b] === b[c]) return b[a];
      }
      if (b.every(v => v !== '')) return 'T';
      return null;
    }

    renderBoard();
  </script>
</body>
</html>
