<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>🎨 Glamour Studio - Game Tata Rias Virtual</title>
    <style>
        * {
            box-sizing: border-box;
            user-select: none; /* mencegah teks terblok saat klik cepat */
        }

        body {
            background: linear-gradient(145deg, #f9eef5 0%, #f5e0ea 100%);
            font-family: 'Poppins', 'Segoe UI', 'Quicksand', system-ui, -apple-system, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }

        /* Container utama game */
        .game-container {
            max-width: 1300px;
            width: 100%;
            background: rgba(255, 248, 245, 0.85);
            backdrop-filter: blur(2px);
            border-radius: 68px;
            box-shadow: 0 25px 45px rgba(0, 0, 0, 0.2), 0 0 0 1px rgba(255, 220, 200, 0.6);
            padding: 25px 30px 35px;
            transition: all 0.2s ease;
        }

        /* Header judul dengan aksen */
        .game-header {
            text-align: center;
            margin-bottom: 25px;
        }
        .game-header h1 {
            font-size: 2.6rem;
            font-weight: 700;
            background: linear-gradient(135deg, #CF6F9E, #A5507A);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
            margin: 0;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.05);
        }
        .game-header p {
            font-size: 1rem;
            color: #b35d84;
            background: #fff0f4;
            display: inline-block;
            padding: 5px 20px;
            border-radius: 40px;
            margin-top: 8px;
            font-weight: 500;
            backdrop-filter: blur(4px);
        }

        /* Layout utama: canvas + control panel */
        .game-layout {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            justify-content: center;
            align-items: flex-start;
        }

        /* Canvas area */
        .canvas-area {
            flex: 2;
            min-width: 300px;
            display: flex;
            justify-content: center;
        }
        canvas {
            background: #FFFCF8;
            border-radius: 58px;
            box-shadow: 0 20px 35px rgba(0, 0, 0, 0.2), inset 0 1px 2px rgba(255,255,255,0.8);
            width: 100%;
            height: auto;
            cursor: pointer;
            transition: transform 0.2s;
            max-width: 600px;
            border: 4px solid #ffe2e8;
        }
        canvas:hover {
            transform: scale(1.01);
        }

        /* Panel kontrol makeup */
        .control-panel {
            flex: 1.2;
            min-width: 260px;
            background: #fff9fc;
            border-radius: 48px;
            padding: 20px 18px;
            box-shadow: 0 15px 25px rgba(121, 63, 79, 0.15);
            backdrop-filter: blur(2px);
            border: 1px solid #ffd9e4;
        }

        /* grup kategori */
        .makeup-group {
            margin-bottom: 28px;
            border-bottom: 2px dashed #ffcddb;
            padding-bottom: 18px;
        }
        .makeup-group:last-child {
            border-bottom: none;
        }
        .group-title {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 700;
            font-size: 1.4rem;
            margin-bottom: 15px;
            color: #7F4A64;
        }
        .group-title span {
            font-size: 1.8rem;
        }
        .swatch-container {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 12px;
        }
        .swatch {
            width: 48px;
            height: 48px;
            border-radius: 60px;
            cursor: pointer;
            transition: all 0.2s cubic-bezier(0.2, 0.9, 0.4, 1.1);
            box-shadow: 0 5px 8px rgba(0,0,0,0.1);
            border: 2px solid white;
        }
        .swatch:hover {
            transform: scale(1.15);
            box-shadow: 0 8px 18px rgba(0,0,0,0.2);
            border-color: #ffb6c7;
        }
        .swatch.active-swatch {
            border: 3px solid #333;
            box-shadow: 0 0 0 2px #ff94b4;
            transform: scale(1.05);
        }
        .info-current {
            font-size: 0.75rem;
            background: #f3e5ea;
            display: inline-block;
            padding: 4px 12px;
            border-radius: 50px;
            color: #a94d73;
            font-weight: 500;
            margin-top: 8px;
        }
        .action-buttons {
            display: flex;
            gap: 15px;
            margin-top: 25px;
            justify-content: center;
        }
        .btn {
            background: #ffe3ec;
            border: none;
            font-family: inherit;
            font-weight: 600;
            font-size: 1rem;
            padding: 10px 20px;
            border-radius: 60px;
            cursor: pointer;
            transition: all 0.2s;
            color: #A14A6E;
            box-shadow: 0 2px 6px rgba(0,0,0,0.05);
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }
        .btn-primary {
            background: #d98cad;
            color: white;
            box-shadow: 0 5px 12px #d98cad60;
        }
        .btn-primary:hover {
            background: #c06e92;
            transform: translateY(-2px);
        }
        .btn:hover {
            transform: translateY(-2px);
            background: #f7cddd;
        }
        .btn:active {
            transform: translateY(1px);
        }
        footer {
            text-align: center;
            font-size: 0.75rem;
            color: #b27b96;
            margin-top: 30px;
            font-weight: 500;
        }
        @media (max-width: 760px) {
            .game-container { padding: 15px; }
            .group-title { font-size: 1.2rem; }
            .swatch { width: 42px; height: 42px; }
        }
    </style>
</head>
<body>

<div class="game-container">
    <div class="game-header">
        <h1>💄 GLAM STUDIO 💋</h1>
        <p>✨ Sentuh warna & riaskan model favoritmu! ✨</p>
    </div>

    <div class="game-layout">
        <!-- Canvas wajah model -->
        <div class="canvas-area">
            <canvas id="faceCanvas" width="600" height="600" style="width:100%; height:auto; max-width:600px; aspect-ratio:1/1"></canvas>
        </div>

        <!-- Panel makeup interaktif -->
        <div class="control-panel">
            <!-- LIPSTICK (Bibir) -->
            <div class="makeup-group">
                <div class="group-title">
                    <span>💋</span> LIPSTICK
                </div>
                <div class="swatch-container" id="lipSwatches"></div>
                <div class="info-current" id="lipCurrent">warna terpilih: --</div>
            </div>

            <!-- EYESHADOW (Kelopak mata) -->
            <div class="makeup-group">
                <div class="group-title">
                    <span>✨</span> EYESHADOW
                </div>
                <div class="swatch-container" id="eyeSwatches"></div>
                <div class="info-current" id="eyeCurrent">warna terpilih: --</div>
            </div>

            <!-- BLUSH ON (Pipi) -->
            <div class="makeup-group">
                <div class="group-title">
                    <span>🌸</span> BLUSH ON
                </div>
                <div class="swatch-container" id="blushSwatches"></div>
                <div class="info-current" id="blushCurrent">warna terpilih: --</div>
            </div>

            <!-- Tombol aksi game -->
            <div class="action-buttons">
                <button class="btn" id="randomBtn">🎲 RANDOM LOOK</button>
                <button class="btn btn-primary" id="resetBtn">🔄 NATURAL FRESH</button>
            </div>
            <footer>
                🌟 Klik warna untuk merias wajah! Mix & match sesuai gaya.
            </footer>
        </div>
    </div>
</div>

<script>
    (function(){
        // ----- PALET WARNA UNTUK GAME -----
        // Lipstick colors (nama dan hex)
        const LIP_PALETTE = [
            { name: "Merah Mewah", code: "#D64545" },
            { name: "Hot Pink", code: "#FF69B4" },
            { name: "Nude Glow", code: "#E8B4B8" },
            { name: "Orange Poppy", code: "#FFA559" },
            { name: "Plum Wine", code: "#9B4B6E" },
            { name: "Cherry Red", code: "#C73D3D" },
            { name: "Rose Velvet", code: "#D98994" }
        ];
        
        // Eyeshadow colors
        const EYE_PALETTE = [
            { name: "Sky Blue", code: "#87CEEB" },
            { name: "Mint Green", code: "#98FB98" },
            { name: "Lavender", code: "#DDA0DD" },
            { name: "Golden Sand", code: "#F4C542" },
            { name: "Silver Pearl", code: "#C0C0C0" },
            { name: "Berry Violet", code: "#B77FBE" },
            { name: "Peachy Bronze", code: "#E6B17E" }
        ];
        
        // Blush colors
        const BLUSH_PALETTE = [
            { name: "Coral Kiss", code: "#FF7F50" },
            { name: "Baby Pink", code: "#FFB6C1" },
            { name: "Peach Fuzz", code: "#FFD1A4" },
            { name: "Rose Petal", code: "#F88379" },
            { name: "Apricot", code: "#FAB57A" },
            { name: "Mauve", code: "#D29193" }
        ];
        
        // DEFAULT LOOK (natural chic)
        const DEFAULT_LIP = "#E6A8D7";    // pink lembut
        const DEFAULT_EYE = "#C9E4FF";    // baby blue pastel
        const DEFAULT_BLUSH = "#FFB6C1";  // baby pink
        
        // State warna aktif
        let currentLipColor = DEFAULT_LIP;
        let currentEyeColor = DEFAULT_EYE;
        let currentBlushColor = DEFAULT_BLUSH;
        
        // Elemen canvas
        const canvas = document.getElementById('faceCanvas');
        const ctx = canvas.getContext('2d');
        
        // ---------------------- GAMBAR WAJAH LENGKAP DENGAN MAKEUP ----------------------
        function drawFace() {
            if (!ctx) return;
            // Bersihkan canvas
            ctx.clearRect(0, 0, 600, 600);
            
            // --- 1. BASE KULIT WAJAH (lingkaran wajah) ---
            ctx.beginPath();
            ctx.arc(300, 300, 150, 0, Math.PI * 2);
            ctx.fillStyle = "#FDDFC0";  // warna kulit natural hangat
            ctx.fill();
            ctx.strokeStyle = "#D89F7A";
            ctx.lineWidth = 1.5;
            ctx.stroke();
            
            // --- 2. BLUSH ON (Pipi) dengan transparansi lembut ---
            // Pipi kiri & kanan
            ctx.save();
            ctx.globalAlpha = 0.55;
            ctx.beginPath();
            ctx.arc(200, 335, 20, 0, Math.PI * 2);
            ctx.fillStyle = currentBlushColor;
            ctx.fill();
            ctx.beginPath();
            ctx.arc(400, 335, 20, 0, Math.PI * 2);
            ctx.fill();
            // tambahan sedikit gradasi agar lebih menyatu (optional layering)
            ctx.beginPath();
            ctx.arc(190, 330, 14, 0, Math.PI * 2);
            ctx.fill();
            ctx.beginPath();
            ctx.arc(410, 330, 14, 0, Math.PI * 2);
            ctx.fill();
            ctx.globalAlpha = 1.0;
            
            // --- 3. EYESHADOW (area kelopak mata atas) bentuk elips natural ---
            // eyeshadow kiri
            ctx.globalAlpha = 0.68;
            ctx.beginPath();
            ctx.ellipse(240, 232, 28, 16, 0, 0, Math.PI * 2);
            ctx.fillStyle = currentEyeColor;
            ctx.fill();
            // eyeshadow kanan
            ctx.beginPath();
            ctx.ellipse(360, 232, 28, 16, 0, 0, Math.PI * 2);
            ctx.fill();
            // sedikit shimmer di sudut (efek sparkling)
            ctx.globalAlpha = 0.3;
            ctx.beginPath();
            ctx.ellipse(240, 226, 18, 10, 0, 0, Math.PI * 2);
            ctx.fillStyle = "#FFF9E0";
            ctx.fill();
            ctx.beginPath();
            ctx.ellipse(360, 226, 18, 10, 0, 0, Math.PI * 2);
            ctx.fill();
            ctx.globalAlpha = 1.0;
            
            // --- 4. MATA (sklera, pupil, highlight) ---
            // Mata kiri
            ctx.beginPath();
            ctx.arc(240, 250, 15, 0, Math.PI * 2);
            ctx.fillStyle = "#FFFFFF";
            ctx.fill();
            ctx.strokeStyle = "#8E6B4F";
            ctx.lineWidth = 1.2;
            ctx.stroke();
            // pupil kiri
            ctx.beginPath();
            ctx.arc(240, 252, 7, 0, Math.PI * 2);
            ctx.fillStyle = "#2E241F";
            ctx.fill();
            // highlight mata kiri
            ctx.beginPath();
            ctx.arc(236, 247, 2.5, 0, Math.PI * 2);
            ctx.fillStyle = "#FFFEF5";
            ctx.fill();
            ctx.beginPath();
            ctx.arc(244, 255, 1.8, 0, Math.PI * 2);
            ctx.fill();
            
            // Mata kanan
            ctx.beginPath();
            ctx.arc(360, 250, 15, 0, Math.PI * 2);
            ctx.fillStyle = "#FFFFFF";
            ctx.fill();
            ctx.stroke();
            ctx.beginPath();
            ctx.arc(360, 252, 7, 0, Math.PI * 2);
            ctx.fillStyle = "#2E241F";
            ctx.fill();
            ctx.beginPath();
            ctx.arc(356, 247, 2.5, 0, Math.PI * 2);
            ctx.fillStyle = "#FFFEF5";
            ctx.fill();
            ctx.beginPath();
            ctx.arc(364, 255, 1.8, 0, Math.PI * 2);
            ctx.fill();
            
            // --- 5. ALIS (lentur & natural) ---
            ctx.beginPath();
            ctx.moveTo(215, 215);
            ctx.quadraticCurveTo(240, 200, 265, 214);
            ctx.lineWidth = 3.2;
            ctx.strokeStyle = "#5C3E2B";
            ctx.stroke();
            ctx.beginPath();
            ctx.moveTo(335, 214);
            ctx.quadraticCurveTo(360, 200, 385, 215);
            ctx.stroke();
            
            // --- 6. HIDUNG (garis halus dan bayangan tipis)---
            ctx.beginPath();
            ctx.moveTo(300, 270);
            ctx.quadraticCurveTo(295, 298, 288, 310);
            ctx.moveTo(300, 270);
            ctx.quadraticCurveTo(305, 298, 312, 310);
            ctx.lineWidth = 1.8;
            ctx.strokeStyle = "#C88D6A";
            ctx.stroke();
            // ujung hidung
            ctx.beginPath();
            ctx.arc(300, 312, 3, 0, Math.PI * 2);
            ctx.fillStyle = "#E9B186";
            ctx.fill();
            
            // --- 7. BIBIR (LIPSTICK) dengan bentuk elegan plus garis tengah ---
            ctx.beginPath();
            ctx.ellipse(300, 392, 46, 23, 0, 0, Math.PI * 2);
            ctx.fillStyle = currentLipColor;
            ctx.fill();
            ctx.strokeStyle = "#B05E73";
            ctx.lineWidth = 1.2;
            ctx.stroke();
            // garis bibir atas/bawah pemisah natural
            ctx.beginPath();
            ctx.moveTo(255, 392);
            ctx.lineTo(345, 392);
            ctx.lineWidth = 1.5;
            ctx.strokeStyle = "#9E4F63";
            ctx.stroke();
            // sedikit highlight bibir bawah
            ctx.beginPath();
            ctx.ellipse(300, 402, 32, 7, 0, 0, Math.PI * 2);
            ctx.fillStyle = "#FFFFFF30";
            ctx.fill();
            
            // --- 8. Aksen garis wajah (rahasia glow) dan bulu mata samar ---
            ctx.beginPath();
            ctx.moveTo(195, 280);
            ctx.quadraticCurveTo(175, 300, 195, 320);
            ctx.moveTo(405, 280);
            ctx.quadraticCurveTo(425, 300, 405, 320);
            ctx.lineWidth = 1.5;
            ctx.strokeStyle = "#CAA182";
            ctx.stroke();
            
            // Tambahan bulu mata minimal
            for(let i = 0; i < 4; i++) {
                ctx.beginPath();
                ctx.moveTo(225 + i*4, 238);
                ctx.lineTo(222 + i*3, 228);
                ctx.lineWidth = 1;
                ctx.strokeStyle = "#60442F";
                ctx.stroke();
                ctx.beginPath();
                ctx.moveTo(345 + i*4, 238);
                ctx.lineTo(348 + i*3, 228);
                ctx.stroke();
            }
            
            // sentuhan akhir: bintik kecil (freckles / pemanis) biar lebih hidup
            ctx.fillStyle = "#D4946E60";
            for(let f=0; f<16; f++) {
                let fx = 250 + Math.random() * 100;
                let fy = 280 + Math.random() * 60;
                if((fx > 190 && fx < 410) && (fy > 260 && fy < 340)) {
                    ctx.beginPath();
                    ctx.arc(fx, fy, 1.2, 0, Math.PI*2);
                    ctx.fill();
                }
            }
        }
        
        // ----- UPDATE TAMPILAN PALET DAN INFO UI -----
        function buildSwatches() {
            const lipContainer = document.getElementById('lipSwatches');
            const eyeContainer = document.getElementById('eyeSwatches');
            const blushContainer = document.getElementById('blushSwatches');
            
            // kosongkan dulu
            lipContainer.innerHTML = '';
            eyeContainer.innerHTML = '';
            blushContainer.innerHTML = '';
            
            // Lipstick swatches
            LIP_PALETTE.forEach(lip => {
                const swatch = document.createElement('div');
                swatch.className = 'swatch';
                swatch.style.backgroundColor = lip.code;
                swatch.title = lip.name;
                swatch.addEventListener('click', () => {
                    currentLipColor = lip.code;
                    updateCurrentInfo();
                    drawFace();
                    highlightActive('lip', lip.code);
                });
                lipContainer.appendChild(swatch);
            });
            
            // Eyeshadow swatches
            EYE_PALETTE.forEach(eye => {
                const swatch = document.createElement('div');
                swatch.className = 'swatch';
                swatch.style.backgroundColor = eye.code;
                swatch.title = eye.name;
                swatch.addEventListener('click', () => {
                    currentEyeColor = eye.code;
                    updateCurrentInfo();
                    drawFace();
                    highlightActive('eye', eye.code);
                });
                eyeContainer.appendChild(swatch);
            });
            
            // Blush swatches
            BLUSH_PALETTE.forEach(blush => {
                const swatch = document.createElement('div');
                swatch.className = 'swatch';
                swatch.style.backgroundColor = blush.code;
                swatch.title = blush.name;
                swatch.addEventListener('click', () => {
                    currentBlushColor = blush.code;
                    updateCurrentInfo();
                    drawFace();
                    highlightActive('blush', blush.code);
                });
                blushContainer.appendChild(swatch);
            });
        }
        
        // highlight aktif di swatch (optional agar terlihat dipilih)
        function highlightActive(category, colorCode) {
            // hapus semua class active
            document.querySelectorAll('.swatch').forEach(s => s.classList.remove('active-swatch'));
            // cari yang warnanya cocok (meskipun hex mungkin berbeda nuansa)
            let swatches = [];
            if(category === 'lip') swatches = document.querySelectorAll('#lipSwatches .swatch');
            else if(category === 'eye') swatches = document.querySelectorAll('#eyeSwatches .swatch');
            else swatches = document.querySelectorAll('#blushSwatches .swatch');
            
            swatches.forEach(sw => {
                if(sw.style.backgroundColor === colorCode || rgbToHex(sw.style.backgroundColor) === colorCode.toLowerCase()) {
                    sw.classList.add('active-swatch');
                }
            });
        }
        
        // Helper konversi rgb ke hex (sederhana untuk akurasi highlight)
        function rgbToHex(rgb) {
            if(!rgb) return '';
            const result = rgb.match(/\d+/g);
            if(!result) return '';
            let r = parseInt(result[0]), g = parseInt(result[1]), b = parseInt(result[2]);
            return "#" + ((1 << 24) + (r << 16) + (g << 8) + b).toString(16).slice(1).toLowerCase();
        }
        
        // Update text info warna di panel
        function updateCurrentInfo() {
            const lipInfo = document.getElementById('lipCurrent');
            const eyeInfo = document.getElementById('eyeCurrent');
            const blushInfo = document.getElementById('blushCurrent');
            
            // cari nama warna berdasarkan hex (untuk display friendly)
            let lipName = findColorName(currentLipColor, LIP_PALETTE);
            let eyeName = findColorName(currentEyeColor, EYE_PALETTE);
            let blushName = findColorName(currentBlushColor, BLUSH_PALETTE);
            
            lipInfo.innerHTML = `💄 aktif: ${lipName} <span style="display:inline-block;width:16px;height:16px;border-radius:50%;background:${currentLipColor};margin-left:6px;vertical-align:middle;"></span>`;
            eyeInfo.innerHTML = `✨ aktif: ${eyeName} <span style="display:inline-block;width:16px;height:16px;border-radius:50%;background:${currentEyeColor};margin-left:6px;vertical-align:middle;"></span>`;
            blushInfo.innerHTML = `🌸 aktif: ${blushName} <span style="display:inline-block;width:16px;height:16px;border-radius:50%;background:${currentBlushColor};margin-left:6px;vertical-align:middle;"></span>`;
        }
        
        function findColorName(hex, palette) {
            let match = palette.find(c => c.code.toLowerCase() === hex.toLowerCase());
            if(match) return match.name;
            if(hex === DEFAULT_LIP) return "Rose Mist (default)";
            if(hex === DEFAULT_EYE) return "Baby Blue Pastel";
            if(hex === DEFAULT_BLUSH) return "Baby Pink";
            return "Custom Look";
        }
        
        // Random look (pilih warna acak dari palette masing-masing kategori)
        function randomMakeup() {
            const randomLip = LIP_PALETTE[Math.floor(Math.random() * LIP_PALETTE.length)].code;
            const randomEye = EYE_PALETTE[Math.floor(Math.random() * EYE_PALETTE.length)].code;
            const randomBlush = BLUSH_PALETTE[Math.floor(Math.random() * BLUSH_PALETTE.length)].code;
            
            currentLipColor = randomLip;
            currentEyeColor = randomEye;
            currentBlushColor = randomBlush;
            
            drawFace();
            updateCurrentInfo();
            // highlight hanya untuk memberi efek (opsional)
            document.querySelectorAll('.swatch').forEach(s => s.classList.remove('active-swatch'));
        }
        
        // reset ke natural fresh
        function resetToNatural() {
            currentLipColor = DEFAULT_LIP;
            currentEyeColor = DEFAULT_EYE;
            currentBlushColor = DEFAULT_BLUSH;
            drawFace();
            updateCurrentInfo();
            document.querySelectorAll('.swatch').forEach(s => s.classList.remove('active-swatch'));
        }
        
        // Inisialisasi event & render pertama
        function initGame() {
            buildSwatches();
            // set default warna
            currentLipColor = DEFAULT_LIP;
            currentEyeColor = DEFAULT_EYE;
            currentBlushColor = DEFAULT_BLUSH;
            drawFace();
            updateCurrentInfo();
            
            // Event tombol random & reset
            const randomBtn = document.getElementById('randomBtn');
            const resetBtn = document.getElementById('resetBtn');
            randomBtn.addEventListener('click', () => {
                randomMakeup();
            });
            resetBtn.addEventListener('click', () => {
                resetToNatural();
            });
        }
        
        // Ekstra: Resize canvas tetap proporsional tapi karena canvas sudah fixed 600x600, tidak masalah
        window.addEventListener('load', initGame);
    })();
</script>
</body>
</html>
