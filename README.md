<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>İyi Ki Doğdun Cemre 😻💞</title>
    <!-- Konfeti Efekti İçin Kütüphane -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #f3e8ff 0%, #e9d5ff 50%, #d8b4fe 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #3b0764;
            padding: 20px;
            position: relative;
            overflow-x: hidden;
        }

        /* Kartın Dışındaki Gizli Kutu Stili */
        .secret-box {
            position: fixed;
            background: rgba(255, 255, 255, 0.85);
            border: 1px solid #c084fc;
            border-radius: 12px;
            padding: 6px 10px;
            font-size: 15px;
            cursor: pointer;
            user-select: none;
            transition: transform 0.2s;
            box-shadow: 0 4px 12px rgba(168, 85, 247, 0.15);
            z-index: 100;
        }

        .secret-box:active {
            transform: scale(0.9);
        }

        .flower-box {
            top: 20px;
            left: 20px;
        }

        .heart-box {
            bottom: 20px;
            right: 20px;
        }

        /* Dışarıdaki Gizli Mesaj Pop-up'ları */
        .flower-msg {
            display: none;
            position: fixed;
            top: 60px;
            left: 20px;
            background: #9333ea;
            color: #ffffff;
            font-size: 12px;
            padding: 6px 12px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            font-weight: 600;
            z-index: 101;
        }

        .secret-msg {
            display: none;
            position: fixed;
            bottom: 60px;
            right: 20px;
            background: #7e22ce;
            color: #ffffff;
            font-size: 12px;
            padding: 6px 12px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            font-weight: 500;
            z-index: 101;
        }

        .card {
            width: 100%;
            max-width: 400px;
            background: rgba(255, 255, 255, 0.92);
            border: 2px solid #c084fc;
            border-radius: 24px;
            padding: 32px 24px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(168, 85, 247, 0.2);
            position: relative;
        }

        .step {
            display: none;
            opacity: 0;
            transition: opacity 0.4s ease-in-out;
        }

        .step.active {
            display: block;
            opacity: 1;
        }

        .top-icon {
            font-size: 42px;
            margin-bottom: 12px;
        }

        h1 {
            font-size: 22px;
            font-weight: 700;
            color: #581c87;
            margin-bottom: 16px;
        }

        p {
            font-size: 15px;
            color: #6b21a8;
            line-height: 1.6;
            margin-bottom: 18px;
            font-weight: 500;
        }

        .btn {
            background: linear-gradient(135deg, #a855f7, #9333ea);
            color: #ffffff;
            border: none;
            padding: 13px 26px;
            font-size: 15px;
            font-weight: 600;
            border-radius: 50px;
            cursor: pointer;
            width: 100%;
            box-shadow: 0 4px 15px rgba(168, 85, 247, 0.3);
            transition: transform 0.2s;
            margin-top: 10px;
        }

        .btn:active {
            transform: scale(0.97);
        }

        /* "bide.." Butonu Stili */
        .btn-bide {
            background: rgba(168, 85, 247, 0.15);
            color: #7e22ce;
            border: 1px dashed #a855f7;
            padding: 8px 18px;
            font-size: 13px;
            font-weight: 600;
            border-radius: 20px;
            cursor: pointer;
            margin-top: 15px;
            transition: background 0.2s, transform 0.2s;
        }

        .btn-bide:active {
            transform: scale(0.95);
            background: rgba(168, 85, 247, 0.25);
        }

        .bide-msg {
            display: none;
            margin-top: 15px;
            padding: 12px;
            background: #f3e8ff;
            border-radius: 12px;
            color: #581c87;
            font-size: 14px;
            line-height: 1.5;
            font-weight: 500;
            border: 1px solid #d8b4fe;
            animation: fadeIn 0.4s ease-in-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Kalp birleşme animasyonu */
        .hearts-wrapper {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 6px;
            font-size: 30px;
            margin-top: 15px;
            height: 40px;
        }

        .heart-left {
            animation: slideFromLeft 0.7s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        .heart-right {
            animation: slideFromRight 0.7s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        @keyframes slideFromLeft {
            0% { transform: translateX(-40px); opacity: 0; }
            100% { transform: translateX(0); opacity: 1; }
        }

        @keyframes slideFromRight {
            0% { transform: translateX(40px); opacity: 0; }
            100% { transform: translateX(0); opacity: 1; }
        }

        .troll-text {
            font-size: 20px;
            font-weight: 700;
            color: #581c87;
            padding: 20px 0;
        }
    </style>
</head>
<body>

    <!-- BEYAZ KARTIN DIŞINDAKİ GİZLİ TUŞLAR -->
    <div class="secret-box flower-box" id="flowerBtn" onclick="toggleFlower()">🌺</div>
    <div class="flower-msg" id="flowerMsg">cuuk tatlisin</div>

    <div class="secret-box heart-box" id="heartBtn" onclick="toggleSecret()">💜</div>
    <div class="secret-msg" id="secretMsg">Seni sebiom tostum</div>

    <!-- ANA KART -->
    <div class="card">

        <!-- ADIM 1 -->
        <div class="step active" id="step1">
            <div class="top-icon">🎂</div>
            <h1>Bugün Senin Günün 😻💞</h1>
            <p>Sohbetinle, o tatlı enerjinle ortamı direkt güzelleştiriyorsun Cemre.</p>
            <p>Bugün iyi ki doğdun demek için sabırsızlanıyordum valla yaa...</p>
            <button class="btn" onclick="nextStep(2)">Devam Et ✨</button>
        </div>

        <!-- ADIM 2 -->
        <div class="step" id="step2">
            <div class="top-icon">✨</div>
            <h1>İyi Ki Varsın Cemre 😻</h1>
            <p>Seninle takılmak, konuşmak cidden çook sarıyor ve baya eğlenceli.</p>
            <p>O pozitif havanla her yeri ayrı bir tatlı yapıyorsun. Sen her şeyin en güzelini hak ediyorsun bence 💞</p>
            <button class="btn" onclick="nextStep(3)">Devam Et 🌸</button>
        </div>

        <!-- ADIM 3 -->
        <div class="step" id="step3">
            <div class="top-icon">💮</div>
            <h1>Son Bir Şey Daha Var...</h1>
            <button class="btn" onclick="triggerTroll()">Tıkla</button>
        </div>

        <!-- TROLL 1 -->
        <div class="step" id="stepTroll1">
            <div class="troll-text">Ne bekliyordun?</div>
        </div>

        <!-- TROLL 2 -->
        <div class="step" id="stepTroll2">
            <div class="troll-text">Şaka şaka... 😄</div>
        </div>

        <!-- ADIM 4 (FINAL) -->
        <div class="step" id="step4">
            <div class="top-icon">🌸</div>
            <h1>Doğum Günün Kutlu Olsunnn 💜😻</h1>
            <p>Yeni yaşın sana kalbin kadar güzel, neşeli ve çook güzel anlar getirsin. Bütün dileklerin birer birer gerçek olsun 💞</p>
            <p>İyi ki doğdun, iyi ki tanışmışız! Her zaman böyle kalmaya devam ettt.</p>
            
            <div class="hearts-wrapper">
                <span class="heart-left">💜</span>
                <span class="heart-right">💛</span>
            </div>

            <!-- "bide.." Butonu ve Mesajı -->
            <button class="btn-bide" onclick="toggleBide()">bide..</button>
            <div class="bide-msg" id="bideMsg">
                seninle tanıştığımdan beri beni sürekli mutlu ediyorsun. İyiki doğmuşsun, doğman sadece sana değil banada bı armağan 😖
            </div>
        </div>

    </div>

    <script>
        function hideSecrets() {
            document.getElementById('flowerBtn').style.display = 'none';
            document.getElementById('heartBtn').style.display = 'none';
            document.getElementById('flowerMsg').style.display = 'none';
            document.getElementById('secretMsg').style.display = 'none';
        }

        function showSecrets() {
            document.getElementById('flowerBtn').style.display = 'block';
            document.getElementById('heartBtn').style.display = 'block';
        }

        function nextStep(step) {
            var current = document.querySelector('.step.active');
            current.style.opacity = '0';
            
            setTimeout(function() {
                current.classList.remove('active');
                var next = document.getElementById('step' + step);
                next.classList.add('active');

                if(step === 3) {
                    hideSecrets();
                }
            }, 300);
        }

        function triggerTroll() {
            var current = document.querySelector('.step.active');
            current.style.opacity = '0';

            setTimeout(function() {
                current.classList.remove('active');
                
                var troll1 = document.getElementById('stepTroll1');
                troll1.classList.add('active');

                setTimeout(function() {
                    troll1.classList.remove('active');
                    var troll2 = document.getElementById('stepTroll2');
                    troll2.classList.add('active');

                    setTimeout(function() {
                        troll2.classList.remove('active');
                        var finalStep = document.getElementById('step4');
                        finalStep.classList.add('active');
                        
                        showSecrets();
                        launchShortConfetti();
                    }, 1200);

                }, 1500);

            }, 300);
        }

        function launchShortConfetti() {
            var duration = 1.2 * 1000;
            var end = Date.now() + duration;

            (function frame() {
                confetti({
                    particleCount: 4,
                    angle: 90,
                    spread: 80,
                    origin: { y: 0 },
                    colors: ['#a855f7', '#e9d5ff', '#facc15', '#ec4899']
                });

                if (Date.now() < end) {
                    requestAnimationFrame(frame);
                }
            })();
        }

        function toggleSecret() {
            var msg = document.getElementById('secretMsg');
            msg.style.display = (msg.style.display === 'block') ? 'none' : 'block';
        }

        function toggleFlower() {
            var msg = document.getElementById('flowerMsg');
            msg.style.display = (msg.style.display === 'block') ? 'none' : 'block';
        }

        function toggleBide() {
            var msg = document.getElementById('bideMsg');
            msg.style.display = (msg.style.display === 'block') ? 'none' : 'block';
        }
    </script>
</body>
</html>
