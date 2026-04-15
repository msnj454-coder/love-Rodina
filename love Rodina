<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>إلى أغلى إنسانة في حياتي</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&family=Lateef&display=swap');

        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #fff0f3;
            font-family: 'Cairo', sans-serif;
            overflow: hidden;
            text-align: center;
        }

        /* كارت الرسالة */
        .card {
            background: white;
            padding: 40px 25px;
            border-radius: 30px;
            box-shadow: 0 20px 50px rgba(255, 77, 109, 0.15);
            max-width: 85%;
            z-index: 10;
            border: 2px solid #ffccd5;
            animation: slideUp 1.5s ease;
        }

        h1 { color: #ff4d6d; font-size: 1.8rem; margin-bottom: 15px; }
        
        /* الكلام اللي عدلناه */
        .love-text {
            color: #590d22;
            font-size: 1.5rem;
            line-height: 1.7;
            font-family: 'Lateef', serif;
            margin-bottom: 30px;
        }

        /* الزرار */
        .btn-love {
            background: #ff4d6d;
            color: white;
            border: none;
            padding: 18px 45px;
            font-size: 1.3rem;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 10px 20px rgba(255, 77, 109, 0.3);
            transition: 0.3s all;
            font-weight: bold;
        }

        .btn-love:hover { transform: scale(1.05); background: #ff758f; }

        /* حركة القلوب */
        .heart {
            position: fixed;
            bottom: -10vh;
            pointer-events: none;
            animation: moveUp 3.5s linear forwards;
            z-index: 5;
        }

        @keyframes moveUp {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; }
            100% { transform: translateY(-115vh) rotate(360deg); opacity: 0; }
        }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <audio id="loveSong">
        <source src="https://files.catbox.moe/t7itxc.mp4" type="audio/mpeg">
    </audio>

    <div class="card">
        <h1>يا أغلى من عمري.. ❤️</h1>
        
        <div class="love-text">
            كل ثانية وإنتي معايا هي أحلى لحظة في حياتي.. <br>
            وجودك هو اللي بينور دنيتي، وضحتك هي اللي بتخليني <br>
            أعرف يعني إيه سعادة بجد. <br>
            <b>إنتي مش بس حبيبتي.. إنتي العمر كله!</b>
        </div>

        <button class="btn-love" onclick="startSurprise()">دوسي هنا وشوفي ❤️✨</button>
    </div>

    <script>
        function startSurprise() {
            // تشغيل الصوت اللي إنت هتحطه
            var audio = document.getElementById("loveSong");
            audio.play().catch(e => console.log("ضيف رابط الأغنية أولاً"));

            // انفجار القلوب والورود
            for (let i = 0; i < 60; i++) {
                setTimeout(() => {
                    const heart = document.createElement('div');
                    heart.className = 'heart';
                    // تشكيلة إيموجيز رومانسية
                    const shapes = ['❤️', '💖', '🌸', '✨', '💕'];
                    heart.innerHTML = shapes[Math.floor(Math.random() * shapes.length)];
                    
                    heart.style.left = Math.random() * 100 + 'vw';
                    heart.style.fontSize = (Math.random() * 20 + 20) + 'px';
                    heart.style.animationDuration = (Math.random() * 2 + 2) + 's';
                    
                    document.body.appendChild(heart);
                    setTimeout(() => heart.remove(), 4000);
                }, i * 100);
            }
        }
    </script>
</body>
</html>
