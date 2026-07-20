<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Apple Predictor Pro</title>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        
        body {
            background: #090514 linear-gradient(135deg, #090514 0%, #150b2a 100%);
            color: #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .predictor-container {
            width: 100%;
            max-width: 415px;
            height: 100vh;
            background: rgba(15, 10, 32, 0.95);
            border: 1px solid rgba(155, 89, 182, 0.15);
            display: flex;
            flex-direction: column;
            position: relative;
            box-shadow: 0 0 40px rgba(0,0,0,0.8);
        }

        /* شاشة تسجيل الدخول */
        .auth-screen {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: #0f0a20;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 30px;
            z-index: 100;
            transition: all 0.5s ease;
        }

        .auth-logo {
            font-size: 55px;
            margin-bottom: 10px;
            text-shadow: 0 0 20px rgba(155, 89, 182, 0.6);
        }

        .auth-title {
            font-size: 22px;
            font-weight: bold;
            color: #9b59b6;
            margin-bottom: 5px;
            letter-spacing: 1px;
        }

        .auth-subtitle {
            font-size: 13px;
            color: #a29bfe;
            margin-bottom: 35px;
        }

        .input-group {
            width: 100%;
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(155, 89, 182, 0.3);
            border-radius: 12px;
            padding: 12px 20px;
            display: flex;
            flex-direction: column;
            margin-bottom: 20px;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.5);
        }

        .input-group label {
            font-size: 11px;
            color: #9b59b6;
            font-weight: bold;
            margin-bottom: 5px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .input-group input {
            background: none;
            border: none;
            outline: none;
            color: #ffffff;
            font-size: 20px;
            font-weight: bold;
            letter-spacing: 4px;
            text-align: center;
        }

        .btn-purple {
            width: 100%;
            padding: 14px;
            background: linear-gradient(90deg, #8e44ad 0%, #9b59b6 100%);
            border: none;
            border-radius: 12px;
            color: white;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(155, 89, 182, 0.4);
            transition: transform 0.1s;
        }
        .btn-purple:active { transform: scale(0.98); }

        /* شاشة الفحص والشبكة الرئيسية */
        .scanner-header {
            padding: 15px;
            background: rgba(10, 6, 23, 0.9);
            border-bottom: 1px solid rgba(155, 89, 182, 0.2);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .status-badge {
            background: rgba(231, 76, 60, 0.15);
            border: 1px solid rgba(231, 76, 60, 0.4);
            color: #e74c3c;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }
        .status-badge.active {
            background: rgba(46, 204, 113, 0.15);
            border: 1px solid rgba(46, 204, 113, 0.4);
            color: #2ecc71;
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { opacity: 0.6; } 50% { opacity: 1; } 100% { opacity: 0.6; }
        }

        .scan-area {
            flex: 1;
            overflow-y: auto;
            padding: 15px;
            display: flex;
            flex-direction: column-reverse;
            gap: 8px;
            position: relative;
        }

        /* خط أنيميشن الفحص الذكي المستقبلي */
        .scan-laser-line {
            display: none;
            position: absolute;
            left: 0; width: 100%; height: 4px;
            background: linear-gradient(90deg, rgba(155,89,182,0) 0%, #9b59b6 50%, rgba(155,89,182,0) 100%);
            box-shadow: 0 0 15px #9b59b6;
            z-index: 5;
            animation: laserMove 2.5s linear infinite;
        }
        @keyframes laserMove {
            0% { top: 0%; } 50% { top: 100%; } 100% { top: 0%; }
        }

        .scan-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: rgba(255, 255, 255, 0.01);
            border: 1px solid rgba(255, 255, 255, 0.03);
            padding: 5px 8px;
            border-radius: 10px;
        }

        .level-num {
            font-size: 11px;
            color: #8e44ad;
            font-weight: bold;
            min-width: 45px;
            background: rgba(142, 68, 173, 0.1);
            padding: 4px;
            border-radius: 6px;
            text-align: center;
        }

        .slots-wrapper {
            display: flex;
            gap: 8px;
            flex: 1;
            justify-content: flex-end;
        }

        .predict-slot {
            width: 44px;
            height: 44px;
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 18px;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.6);
        }

        /* كشف التفاح المضيء الممتاز */
        .predict-slot.good-radar {
            background: radial-gradient(circle, rgba(46, 204, 113, 0.4) 0%, rgba(46, 204, 113, 0.1) 100%) !important;
            border-color: #2ecc71 !important;
            box-shadow: 0 0 12px rgba(46, 204, 113, 0.6), inset 0 1px 3px rgba(255,255,255,0.3);
        }
        
        .predict-slot.bad-radar {
            background: radial-gradient(circle, rgba(231, 76, 60, 0.15) 0%, rgba(0, 0, 0, 0.3) 100%) !important;
            border-color: rgba(231, 76, 60, 0.3) !important;
            opacity: 0.4;
        }

        .controls-footer {
            padding: 15px;
            background: rgba(10, 6, 23, 0.98);
            border-top: 1px solid rgba(155, 89, 182, 0.2);
        }

        .toast-msg {
            position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
            background: rgba(10, 6, 23, 0.95); color: white; padding: 12px 25px;
            border-radius: 20px; font-size: 14px; z-index: 9999; opacity: 0;
            transition: opacity 0.3s; pointer-events: none; text-align: center;
            border: 1px solid #9b59b6;
        }
        .toast-msg.show { opacity: 1; }
    </style>
</head>
<body>

    <div class="predictor-container">
        
        <div class="auth-screen" id="auth-screen">
            <div class="auth-logo">🔮</div>
            <div class="auth-title">APPLE RADAR PRO</div>
            <div class="auth-subtitle">أدخل معرف اللعبة لبدء الفحص والتحليل الحقيقي</div>
            
            <div class="input-group">
                <label>ENTER GAME ID</label>
                <input type="number" id="game-id-input" placeholder="000000" oninput="if(this.value.length > 6) this.value = this.value.slice(0,6);">
            </div>
            
            <button class="btn-purple" onclick="connectToGameSession()">دخول الجلسة</button>
        </div>

        <div class="scanner-header">
            <div style="font-size: 14px; font-weight: bold; color: #a29bfe;">ID: <span id="connected-id" style="color: #9b59b6;">------</span></div>
            <div class="status-badge" id="scan-status-badge">في انتظار بدء الجيم...</div>
        </div>

        <div class="scan-area">
            <div class="scan-laser-line" id="laser-line"></div>
            <div id="radar-grid-container" style="display: flex; flex-direction: column-reverse; gap: 8px; width: 100%;"></div>
        </div>

        <div class="controls-footer">
            <button class="btn-purple" id="scan-action-btn" onclick="triggerRadarScan()">تشغيل الفحص</button>
        </div>

    </div>

    <div class="toast-msg" id="radar-toast"></div>

    <script>
        // يرجى وضع نفس إعدادات الـ Firebase الخاصة بك هنا للربط المباشر
        const firebaseConfig = {
            apiKey: "AIzaSy...", 
            databaseURL: "https://xpetvip-9450f-default-rtdb.firebaseio.com/"
        };
        firebase.initializeApp(firebaseConfig);
        const database = firebase.database();

        let activeSessionID = "";
        let sessionListener = null;

        const authScreen = document.getElementById('auth-screen');
        const gameIdInput = document.getElementById('game-id-input');
        const connectedIdEl = document.getElementById('connected-id');
        const statusBadge = document.getElementById('scan-status-badge');
        const gridContainer = document.getElementById('radar-grid-container');
        const laserLine = document.getElementById('laser-line');
        const scanActionBtn = document.getElementById('scan-action-btn');
        const toastEl = document.getElementById('radar-toast');

        // بناء الهيكل المبدئي للشبكة فارغاً
        function buildRadarBlankGrid() {
            gridContainer.innerHTML = "";
            for (let lvl = 1; lvl <= 10; lvl++) {
                const row = document.createElement('div');
                row.className = 'scan-row';
                
                const numBadge = document.createElement('div');
                numBadge.className = 'level-num';
                numBadge.innerText = `LVL ${lvl}`;
                row.appendChild(numBadge);
                
                const slotsWrapper = document.createElement('div');
                slotsWrapper.className = 'slots-wrapper';
                
                for (let i = 0; i < 5; i++) {
                    const slot = document.createElement('div');
                    slot.className = 'predict-slot';
                    slotsWrapper.appendChild(slot);
                }
                
                row.appendChild(slotsWrapper);
                gridContainer.appendChild(row);
            }
        }

        // تسجيل الدخول والتحقق من المعرف عبر قاعدة البيانات
        function connectToGameSession() {
            const enteredID = gameIdInput.value.trim();
            if (enteredID.length !== 6) {
                showToast("الرجاء إدخال رقم معرف مكون من 6 أرقام بالكامل.");
                return;
            }

            database.ref('ActiveGames/' + enteredID).once('value', (snapshot) => {
                if (snapshot.exists()) {
                    activeSessionID = enteredID;
                    connectedIdEl.innerText = activeSessionID;
                    authScreen.style.opacity = "0";
                    setTimeout(() => { authScreen.style.display = "none"; }, 500);
                    
                    listenToSessionStatus();
                } else {
                    showToast("رقم المعرف غير صحيح أو لم يبدأ رهان اللعبة بعد!");
                }
            });
        }

        // الاستماع لحالة الجيم الحالية إذا انتهى أو ما زال نشطاً
        function listenToSessionStatus() {
            if (sessionListener) database.ref('ActiveGames/' + activeSessionID).off('value', sessionListener);

            sessionListener = database.ref('ActiveGames/' + activeSessionID).on('value', (snapshot) => {
                if (snapshot.exists()) {
                    const data = snapshot.val();
                    if (data.status === "ended") {
                        statusBadge.innerText = "انتهى الجيم الحالي";
                        statusBadge.className = "status-badge";
                        statusBadge.style.background = "rgba(231, 76, 60, 0.15)";
                        statusBadge.style.color = "#e74c3c";
                        laserLine.style.display = "none";
                        // إعادة تهيئة الواجهة بعد فترة قصيرة ليطلب الفحص من جديد
                        setTimeout(() => {
                            buildRadarBlankGrid();
                        }, 1000);
                    }
                }
            });
        }

        // تشغيل الفحص والتحقق من المصفوفة لعرض الأماكن السليمة والفاسدة فوراً
        function triggerRadarScan() {
            if (!activeSessionID) return;

            database.ref('ActiveGames/' + activeSessionID).once('value', (snapshot) => {
                if (snapshot.exists()) {
                    const data = snapshot.val();
                    
                    if (data.status === "active") {
                        statusBadge.innerText = "VIRAL SCAN ACTIVE";
                        statusBadge.className = "status-badge active";
                        laserLine.style.display = "block";

                        displayPredictedMap(data.map);
                        showToast("تم تحليل خريطة التفاح الحالية بنجاح! 🍏");
                    } else {
                        showToast("لم يبدأ جيم جديد في اللعبة حتى الآن!");
                    }
                }
            });
        }

        // رسم مصفوفة الفحص؛ تفاحة سليمة بلون أخضر مضيء، وتفاحة بايظة بلون أحمر شفاف مطفي
        function displayPredictedMap(mapData) {
            gridContainer.innerHTML = "";
            for (let lvl = 1; lvl <= 10; lvl++) {
                const row = document.createElement('div');
                row.className = 'scan-row';
                
                const numBadge = document.createElement('div');
                numBadge.className = 'level-num';
                numBadge.innerText = `LVL ${lvl}`;
                row.appendChild(numBadge);
                
                const slotsWrapper = document.createElement('div');
                slotsWrapper.className = 'slots-wrapper';
                
                const levelMap = mapData[lvl];
                levelMap.forEach((val) => {
                    const slot = document.createElement('div');
                    slot.className = 'predict-slot';
                    
                    if (val === 1) {
                        // تفاحة مأكولة/فاسدة (أحمر مطفي)
                        slot.classList.add('bad-radar');
                        slot.innerHTML = "🍎";
                    } else {
                        // تفاحة سليمة مضيئة (أخضر رادار)
                        slot.classList.add('good-radar');
                        slot.innerHTML = "🍏";
                    }
                    slotsWrapper.appendChild(slot);
                });
                
                row.appendChild(slotsWrapper);
                gridContainer.appendChild(row);
            }
        }

        function showToast(msg) {
            toastEl.innerText = msg;
            toastEl.className = "toast-msg show";
            setTimeout(() => { toastEl.classList.remove('show'); }, 2000);
        }

        window.onload = buildRadarBlankGrid;
    </script>
</body>
</html>
