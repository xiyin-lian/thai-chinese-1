# thai-chinese-1
中文学习
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>汉语口语速成 - 第一课数字化学习单</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        :root { --primary: #1e3a8a; --accent: #f59e0b; --bg: #f8fafc; }
        body { font-family: -apple-system, system-ui, sans-serif; background: var(--bg); margin: 0; padding: 15px; color: #334155; }
        h1 { text-align: center; color: var(--primary); font-size: 24px; margin-bottom: 5px; }
        .subtitle { text-align: center; color: var(--accent); font-weight: bold; margin-bottom: 25px; }
        
        /* Tab Navigation */
        .tabs { display: flex; gap: 10px; margin-bottom: 20px; position: sticky; top: 0; background: var(--bg); padding: 10px 0; z-index: 100; }
        .tab-btn { flex: 1; padding: 10px; border: none; border-radius: 8px; background: #e2e8f0; cursor: pointer; font-weight: bold; }
        .tab-btn.active { background: var(--primary); color: white; }
        .content-section { display: none; }
        .content-section.active { display: block; }

        /* Vocabulary Cards */
        .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
        .card { background: white; border-radius: 12px; padding: 15px; text-align: center; box-shadow: 0 2px 4px rgba(0,0,0,0.05); transition: 0.3s; border: 1px solid #edf2f7; }
        .card:active { transform: scale(0.95); background: #fffbeb; }
        .word { font-size: 24px; color: var(--primary); font-weight: bold; }
        .pinyin { font-size: 14px; color: #64748b; margin: 5px 0; }
        .thai { font-size: 16px; color: var(--accent); }

        /* Chat Bubbles */
        .chat-container { display: flex; flex-direction: column; gap: 15px; background: #ebf0f5; padding: 15px; border-radius: 15px; }
        .bubble { max-width: 80%; padding: 12px; border-radius: 15px; position: relative; cursor: pointer; font-size: 18px; }
        .bubble.left { align-self: flex-start; background: white; border-bottom-left-radius: 2px; }
        .bubble.right { align-self: flex-end; background: #95ec69; border-bottom-right-radius: 2px; }
        .bubble-th { font-size: 14px; color: #666; margin-top: 5px; display: none; }

        /* Quiz */
        .quiz-card { background: white; padding: 20px; border-radius: 15px; margin-bottom: 15px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); }
        .options { display: flex; flex-direction: column; gap: 10px; margin-top: 15px; }
        .opt-btn { padding: 12px; border: 2px solid #e2e8f0; border-radius: 8px; text-align: left; background: none; cursor: pointer; font-size: 16px; }
        .opt-btn.correct { background: #dcfce7; border-color: #22c55e; }
        .opt-btn.wrong { background: #fee2e2; border-color: #ef4444; }
        .explanation { margin-top: 10px; padding: 10px; background: #fffbeb; border-radius: 5px; display: none; font-size: 14px; }
    </style>
</head>
<body>

    <h1>第一课：你好</h1>
    <div class="subtitle">Lesson 1: Hello</div>

    <div class="tabs">
        <button class="tab-btn active" onclick="showTab('vocab')">生词</button>
        <button class="tab-btn" onclick="showTab('dialogue')">对话</button>
        <button class="tab-btn" onclick="showTab('quiz')">测试</button>
    </div>

    <section id="vocab" class="content-section active">
        <div class="grid" id="vocab-list"></div>
    </section>

    <section id="dialogue" class="content-section">
        <div class="chat-container" id="chat-list"></div>
    </section>

    <section id="quiz" class="content-section">
        <div id="quiz-list"></div>
    </section>

    <script>
        // --- 数据配置 ---
        const vocabData = [
            {cn: "你好", py: "nǐ hǎo", th: "สวัสดี"},
            {cn: "老师", py: "lǎoshī", th: "คุณครู"},
            {cn: "谢谢", py: "xièxie", th: "ขอบคุณ"},
            {cn: "不客气", py: "bú kèqi", th: "ไม่เป็นไร/ยินดี"},
            {cn: "对不起", py: "duìbuqǐ", th: "ขอโทษ"},
            {cn: "没关系", py: "méi guānxi", th: "ไม่เป็นไร"},
            {cn: "再见", py: "zàijiàn", th: "ลาก่อน"},
            {cn: "请进", py: "qǐng jìn", th: "เชิญเข้า"}
        ];

        const chatData = [
            {role: "left", cn: "老师好！", py: "Lǎoshī hǎo!", th: "สวัสดีครับคุณครู"},
            {role: "right", cn: "你们好！", py: "Nǐmen hǎo!", th: "สวัสดีจ๊ะทุกคน"},
            {role: "left", cn: "谢谢您！", py: "Xièxie nín!", th: "ขอบคุณท่านครับ"},
            {role: "right", cn: "不客气。", py: "Bú kèqi.", th: "ไม่ต้องเกรงใจ"}
        ];

        const quizData = [
            {q: "“ขอโทษ” 的中文是？", options: ["对不起", "没关系"], ans: 0, note: "对不起 (Duìbuqǐ) ใช้สำหรับขอโทษ"},
            {q: "见到老师应该说？", options: ["你好", "老师好"], ans: 1, note: "老师好 (Lǎoshī hǎo) เป็นการทักทายคุณครู"},
            {q: "别人说谢谢，你应该回答？", options: ["再见", "不客气"], ans: 1, note: "不客气 (Bú kèqi) ยินดี/ไม่ต้องเกรงใจ"}
        ];

        // --- 核心逻辑 ---
        function playSound(text) {
            const url = `https://api.pwn.sh/tts?text=${encodeURIComponent(text)}&lang=zh-CN`;
            new Audio(url).play();
        }

        function showTab(id) {
            document.querySelectorAll('.content-section').forEach(s => s.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
            document.getElementById(id).classList.add('active');
            event.currentTarget.classList.add('active');
        }

        // 渲染生词
        const vList = document.getElementById('vocab-list');
        vocabData.forEach(i => {
            vList.innerHTML += `
                <div class="card" onclick="playSound('${i.cn}')">
                    <div class="word">${i.cn}</div>
                    <div class="pinyin">${i.py}</div>
                    <div class="thai">${i.th}</div>
                </div>`;
        });

        // 渲染对话
        const cList = document.getElementById('chat-list');
        chatData.forEach(i => {
            cList.innerHTML += `
                <div class="bubble ${i.role}" onclick="playSound('${i.cn}'); this.querySelector('.bubble-th').style.display='block'">
                    <div><strong>${i.cn}</strong></div>
                    <div style="font-size:12px; color:#666">${i.py}</div>
                    <div class="bubble-th">${i.th}</div>
                </div>`;
        });

        // 渲染测试
        const qList = document.getElementById('quiz-list');
        quizData.forEach((i, idx) => {
            qList.innerHTML += `
                <div class="quiz-card">
                    <div style="font-weight:bold">${idx+1}. ${i.q}</div>
                    <div class="options">
                        ${i.options.map((opt, oIdx) => `<button class="opt-btn" onclick="checkAns(this, ${oIdx}, ${i.ans})">${opt}</button>`).join('')}
                    </div>
                    <div class="explanation">${i.note}</div>
                </div>`;
        });

        function checkAns(btn, selected, correct) {
            const exp = btn.parentElement.nextElementSibling;
            exp.style.display = 'block';
            if(selected === correct) {
                btn.classList.add('correct');
            } else {
                btn.classList.add('wrong');
            }
        }
    </script>
</body>
</html>
