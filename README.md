[rush_hour.html](https://github.com/user-attachments/files/26734338/rush_hour.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>塞車時刻 8x8 Pro - HTML5 益智遊戲</title>
    <style>
        :root {
            --grid-size: 8;
            --cell-size: 50px;
            --gap: 6px;
            --bg-color: #1a1a2e;
            --grid-bg: #16213e;
            --accent-color: #e94560; /* 紅色目標車 */
            --truck-color: #f9d371;
            --car-color-1: #4eccaf;
            --car-color-2: #3944f7;
            --car-color-3: #ff8e00;
            --car-color-4: #8d3da1;
        }

        @media (min-width: 600px) {
            :root { --cell-size: 65px; }
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', system-ui, sans-serif;
            background-color: var(--bg-color);
            color: white;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            touch-action: none;
        }

        .header { margin-bottom: 15px; text-align: center; }
        .stats { display: flex; gap: 20px; font-size: 1.1rem; margin-bottom: 10px; color: #00d2ff; }

        .game-container {
            position: relative;
            background-color: var(--grid-bg);
            padding: var(--gap);
            border-radius: 12px;
            box-shadow: 0 15px 50px rgba(0,0,0,0.6);
            border: 3px solid #0f3460;
        }

        .grid-bg {
            display: grid;
            grid-template-columns: repeat(var(--grid-size), var(--cell-size));
            grid-template-rows: repeat(var(--grid-size), var(--cell-size));
            gap: var(--gap);
        }

        .cell { background-color: rgba(255,255,255,0.03); border-radius: 4px; }

        /* 出口標示 (8x8 索引 3) */
        .exit-marker {
            position: absolute;
            right: -35px;
            top: calc(var(--gap) + 3 * (var(--cell-size) + var(--gap)));
            width: 35px;
            height: var(--cell-size);
            background-color: var(--accent-color);
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 0 6px 6px 0;
            clip-path: polygon(0% 20%, 60% 20%, 60% 0%, 100% 50%, 60% 100%, 60% 80%, 0% 80%);
        }

        .exit-label {
            position: absolute;
            right: -55px;
            top: calc(var(--gap) + 3 * (var(--cell-size) + var(--gap)) + 12px);
            transform: rotate(90deg);
            color: var(--accent-color);
            font-weight: bold;
            font-size: 12px;
            letter-spacing: 2px;
        }

        .vehicle {
            position: absolute;
            cursor: grab;
            transition: transform 0.1s, box-shadow 0.2s;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-sizing: border-box;
            box-shadow: 0 3px 0 rgba(0,0,0,0.4);
            user-select: none;
        }

        .vehicle:active { cursor: grabbing; transform: scale(1.02); z-index: 10; box-shadow: 0 8px 20px rgba(0,0,0,0.5); }

        .vehicle-body {
            position: relative;
            width: 88%;
            height: 88%;
            background-color: inherit;
            border-radius: 6px;
            border: 1px solid rgba(255,255,255,0.1);
        }

        .h-vehicle .windows { display: flex; justify-content: space-around; padding: 12% 8%; }
        .h-vehicle .window { width: 28%; height: 8px; background: rgba(255,255,255,0.25); border-radius: 2px; }
        .v-vehicle .windows { display: flex; flex-direction: column; align-items: center; gap: 8px; padding: 8% 12%; }
        .v-vehicle .window { width: 70%; height: 12px; background: rgba(255,255,255,0.25); border-radius: 2px; }

        .lights { position: absolute; display: flex; justify-content: space-between; width: 100%; padding: 0 4px; box-sizing: border-box; }
        .h-vehicle .lights.front { right: 0; flex-direction: column; top: 15%; height: 70%; width: auto; }
        .h-vehicle .lights.back { left: 0; flex-direction: column; top: 15%; height: 70%; width: auto; }
        .v-vehicle .lights.front { top: 0; left: 15%; width: 70%; }
        .v-vehicle .lights.back { bottom: 0; left: 15%; width: 70%; }

        .light { width: 5px; height: 5px; border-radius: 50%; background: #fff; box-shadow: 0 0 4px #fff; }
        .light.red { background: #ff2e63; box-shadow: 0 0 4px #ff2e63; }

        .target { background-color: var(--accent-color) !important; }
        .car { background-color: var(--car-color-1); }
        .truck { background-color: var(--truck-color); }

        .controls { margin-top: 25px; display: flex; gap: 12px; }
        button {
            padding: 10px 20px; font-size: 0.95rem; font-weight: bold; border: none; border-radius: 6px;
            cursor: pointer; transition: all 0.2s; background-color: #0f3460; color: white;
        }
        button:hover { background-color: #16213e; transform: translateY(-1px); }
        button.primary { background-color: var(--accent-color); }
        button.primary:hover { background-color: #ff2e63; }

        #win-modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.85); z-index: 100; flex-direction: column; align-items: center; justify-content: center;
        }
        .modal-content {
            background: #1a1a2e; padding: 40px; border-radius: 15px; text-align: center;
            border: 2px solid var(--accent-color); box-shadow: 0 0 40px rgba(233, 69, 96, 0.3);
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>塞車時刻 8x8 Pro</h1>
        <div class="stats">
            <div>關卡: <span id="level-display">1</span></div>
            <div>步數: <span id="moves-display">0</span></div>
        </div>
    </div>

    <div class="game-container" id="game-container">
        <div class="grid-bg" id="grid-bg"></div>
        <div class="exit-marker"></div>
        <div class="exit-label">EXIT</div>
    </div>

    <div class="controls">
        <button onclick="resetLevel()">重置關卡</button>
        <button class="primary" onclick="nextLevel()">下一關</button>
    </div>

    <div id="win-modal">
        <div class="modal-content">
            <h2 style="color:var(--accent-color); font-size: 2.5rem;">智破難關！</h2>
            <p>步數統計: <span id="final-moves">0</span></p>
            <button class="primary" onclick="closeModal()">進入下一關</button>
        </div>
    </div>

    <script>
        const GRID_SIZE = 8;
        const EXIT_ROW = 3; // 第 4 列
        
        // 8x8 關卡數據 (經過嚴格座標校對，無重疊)
        const levels = [
            // Level 1: 空間感熟悉 (Easy)
            [
                { id: 'target', x: 0, y: 3, len: 2, ori: 'h', type: 'target' },
                { id: 'v1', x: 3, y: 1, len: 3, ori: 'v', type: 'truck' },
                { id: 'v2', x: 4, y: 2, len: 2, ori: 'v', type: 'car' },
                { id: 'h1', x: 5, y: 1, len: 3, ori: 'h', type: 'truck' },
                { id: 'v3', x: 7, y: 3, len: 3, ori: 'v', type: 'truck' },
                { id: 'h2', x: 1, y: 6, len: 3, ori: 'h', type: 'truck' }
            ],
            // Level 2: 垂直牆 (Medium)
            [
                { id: 'target', x: 1, y: 3, len: 2, ori: 'h', type: 'target' },
                { id: 'v1', x: 3, y: 0, len: 3, ori: 'v', type: 'truck' },
                { id: 'v2', x: 4, y: 0, len: 3, ori: 'v', type: 'truck' },
                { id: 'v3', x: 5, y: 0, len: 3, ori: 'v', type: 'truck' },
                { id: 'h1', x: 0, y: 0, len: 2, ori: 'h', type: 'car' },
                { id: 'h2', x: 4, y: 4, len: 3, ori: 'h', type: 'truck' },
                { id: 'v4', x: 7, y: 4, len: 3, ori: 'v', type: 'truck' },
                { id: 'h3', x: 2, y: 7, len: 4, ori: 'h', type: 'truck' }
            ],
            // Level 3: 階梯障礙 (Advanced)
            [
                { id: 'target', x: 0, y: 3, len: 2, ori: 'h', type: 'target' },
                { id: 'v1', x: 2, y: 1, len: 4, ori: 'v', type: 'truck' },
                { id: 'v2', x: 3, y: 2, len: 3, ori: 'v', type: 'truck' },
                { id: 'v3', x: 4, y: 3, len: 3, ori: 'v', type: 'truck' },
                { id: 'h1', x: 5, y: 1, len: 2, ori: 'h', type: 'car' },
                { id: 'h2', x: 5, y: 2, len: 2, ori: 'h', type: 'car' },
                { id: 'v4', x: 7, y: 0, len: 4, ori: 'v', type: 'truck' },
                { id: 'h3', x: 0, y: 5, len: 3, ori: 'h', type: 'truck' },
                { id: 'h4', x: 5, y: 6, len: 3, ori: 'h', type: 'truck' }
            ],
            // Level 4: 迷宮環繞 (Hard)
            [
                { id: 'target', x: 2, y: 3, len: 2, ori: 'h', type: 'target' },
                { id: 'v1', x: 1, y: 1, len: 3, ori: 'v', type: 'truck' },
                { id: 'v2', x: 4, y: 1, len: 3, ori: 'v', type: 'truck' },
                { id: 'h1', x: 2, y: 1, len: 2, ori: 'h', type: 'car' },
                { id: 'v3', x: 5, y: 2, len: 4, ori: 'v', type: 'truck' },
                { id: 'h2', x: 0, y: 5, len: 4, ori: 'h', type: 'truck' },
                { id: 'v4', x: 0, y: 1, len: 3, ori: 'v', type: 'truck' },
                { id: 'h3', x: 6, y: 4, len: 2, ori: 'h', type: 'car' },
                { id: 'v5', x: 7, y: 5, len: 3, ori: 'v', type: 'truck' }
            ],
            // Level 5: 終極調度 (Master)
            [
                { id: 'target', x: 0, y: 3, len: 2, ori: 'h', type: 'target' },
                { id: 'v1', x: 2, y: 0, len: 3, ori: 'v', type: 'truck' },
                { id: 'v2', x: 3, y: 1, len: 3, ori: 'v', type: 'truck' },
                { id: 'v3', x: 4, y: 2, len: 3, ori: 'v', type: 'truck' },
                { id: 'v4', x: 5, y: 3, len: 3, ori: 'v', type: 'truck' },
                { id: 'v5', x: 6, y: 4, len: 3, ori: 'v', type: 'truck' },
                { id: 'v6', x: 7, y: 0, len: 4, ori: 'v', type: 'truck' },
                { id: 'h1', x: 0, y: 0, len: 2, ori: 'h', type: 'car' },
                { id: 'h2', x: 4, y: 0, len: 3, ori: 'h', type: 'truck' },
                { id: 'h3', x: 0, y: 5, len: 4, ori: 'h', type: 'truck' },
                { id: 'h4', x: 0, y: 7, len: 5, ori: 'h', type: 'truck' }
            ]
        ];

        let currentLevelIndex = 0, moves = 0, vehicleElements = {}, gameState = [];
        let isDragging = false, dragVehicleId = null, startPos = { x: 0, y: 0 }, startVehiclePos = { x: 0, y: 0 };
        let cellSize, gapSize;

        function initGrid() {
            const gridBg = document.getElementById('grid-bg');
            gridBg.innerHTML = '';
            for (let i = 0; i < GRID_SIZE * GRID_SIZE; i++) {
                const cell = document.createElement('div');
                cell.className = 'cell';
                gridBg.appendChild(cell);
            }
            updateMeasurements();
        }

        function updateMeasurements() {
            const style = getComputedStyle(document.documentElement);
            cellSize = parseInt(style.getPropertyValue('--cell-size'));
            gapSize = parseInt(style.getPropertyValue('--gap'));
        }

        function loadLevel(index) {
            currentLevelIndex = index % levels.length;
            gameState = JSON.parse(JSON.stringify(levels[currentLevelIndex]));
            moves = 0; updateStats(); renderVehicles();
            document.getElementById('level-display').innerText = currentLevelIndex + 1;
        }

        function renderVehicles() {
            const container = document.getElementById('game-container');
            Object.values(vehicleElements).forEach(el => el.remove());
            vehicleElements = {};

            gameState.forEach(v => {
                const el = document.createElement('div');
                el.className = `vehicle ${v.ori}-vehicle ${v.type}`;
                el.id = v.id;
                
                if (v.ori === 'h') {
                    el.style.width = `calc(${v.len} * var(--cell-size) + (${v.len} - 1) * var(--gap))`;
                    el.style.height = `var(--cell-size)`;
                } else {
                    el.style.width = `var(--cell-size)`;
                    el.style.height = `calc(${v.len} * var(--cell-size) + (${v.len} - 1) * var(--gap))`;
                }

                const winCount = v.len;
                el.innerHTML = `<div class="vehicle-body"><div class="lights front"><div class="light"></div><div class="light"></div></div>
                    <div class="windows">${Array(winCount).fill('<div class="window"></div>').join('')}</div>
                    <div class="lights back"><div class="light red"></div><div class="light red"></div></div></div>`;

                el.addEventListener('mousedown', (e) => startDrag(e, v.id));
                el.addEventListener('touchstart', (e) => startDrag(e, v.id), { passive: false });
                container.appendChild(el);
                vehicleElements[v.id] = el;
                updateVehiclePosition(v.id);
            });
        }

        function updateVehiclePosition(id) {
            const v = gameState.find(item => item.id === id);
            const el = vehicleElements[id];
            el.style.left = `${gapSize + v.x * (cellSize + gapSize)}px`;
            el.style.top = `${gapSize + v.y * (cellSize + gapSize)}px`;
        }

        function startDrag(e, id) {
            e.preventDefault(); isDragging = true; dragVehicleId = id;
            const clientX = e.type === 'touchstart' ? e.touches[0].clientX : e.clientX;
            const clientY = e.type === 'touchstart' ? e.touches[0].clientY : e.clientY;
            startPos = { x: clientX, y: clientY };
            const v = gameState.find(item => item.id === id);
            startVehiclePos = { x: v.x, y: v.y };

            document.addEventListener('mousemove', onDrag);
            document.addEventListener('touchmove', onDrag, { passive: false });
            document.addEventListener('mouseup', endDrag);
            document.addEventListener('touchend', endDrag);
        }

        function onDrag(e) {
            if (!isDragging) return;
            const clientX = e.type === 'touchmove' ? e.touches[0].clientX : e.clientX;
            const clientY = e.type === 'touchmove' ? e.touches[0].clientY : e.clientY;
            const totalCellSize = cellSize + gapSize;
            const v = gameState.find(item => item.id === dragVehicleId);

            if (v.ori === 'h') {
                const targetX = startVehiclePos.x + Math.round((clientX - startPos.x) / totalCellSize);
                if (canMoveTo(v, targetX, v.y)) {
                    if (v.x !== targetX) { v.x = targetX; updateVehiclePosition(v.id); moves++; updateStats(); checkWin(); }
                }
            } else {
                const targetY = startVehiclePos.y + Math.round((clientY - startPos.y) / totalCellSize);
                if (canMoveTo(v, v.x, targetY)) {
                    if (v.y !== targetY) { v.y = targetY; updateVehiclePosition(v.id); moves++; updateStats(); }
                }
            }
        }

        function canMoveTo(v, tx, ty) {
            if (v.ori === 'h') { if (tx < 0 || tx + v.len > GRID_SIZE) return false; }
            else { if (ty < 0 || ty + v.len > GRID_SIZE) return false; }

            // 碰撞與穿透檢查
            const minX = Math.min(v.x, tx), maxX = Math.max(v.x, tx);
            const minY = Math.min(v.y, ty), maxY = Math.max(v.y, ty);

            for (let other of gameState) {
                if (other.id === v.id) continue;
                if (v.ori === 'h') {
                    for (let x = minX; x <= maxX; x++) {
                        for (let i = 0; i < v.len; i++) if (isPointInVehicle(x + i, ty, other)) return false;
                    }
                } else {
                    for (let y = minY; y <= maxY; y++) {
                        for (let i = 0; i < v.len; i++) if (isPointInVehicle(tx, y + i, other)) return false;
                    }
                }
            }
            return true;
        }

        function isPointInVehicle(px, py, v) {
            return v.ori === 'h' ? (py === v.y && px >= v.x && px < v.x + v.len) : (px === v.x && py >= v.y && py < v.y + v.len);
        }

        function endDrag() {
            isDragging = false;
            document.removeEventListener('mousemove', onDrag);
            document.removeEventListener('touchmove', onDrag);
        }

        function checkWin() {
            const target = gameState.find(v => v.type === 'target');
            if (target.x + target.len === GRID_SIZE) {
                document.getElementById('final-moves').innerText = moves;
                document.getElementById('win-modal').style.display = 'flex';
            }
        }

        function updateStats() { document.getElementById('moves-display').innerText = moves; }
        function resetLevel() { loadLevel(currentLevelIndex); }
        function nextLevel() { closeModal(); loadLevel(currentLevelIndex + 1); }
        function closeModal() { document.getElementById('win-modal').style.display = 'none'; }

        window.onload = () => { initGrid(); loadLevel(0); window.addEventListener('resize', () => { updateMeasurements(); renderVehicles(); }); };
    </script>
</body>
</html>
