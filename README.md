<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>เกมวิเคราะห์นิสัยจากพฤติกรรมการกิน</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            max-width: 800px;
            width: 100%;
            padding: 40px;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        h1 {
            color: #667eea;
            text-align: center;
            margin-bottom: 10px;
            font-size: 2em;
        }

        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
            font-size: 1.1em;
        }

        .question-section {
            margin-bottom: 30px;
        }

        .question {
            font-size: 1.3em;
            color: #333;
            margin-bottom: 20px;
            font-weight: 600;
            line-height: 1.4;
        }

        .scenario-box {
            background: linear-gradient(135deg, #f5f7fa 0%, #e3e7f0 100%);
            border-left: 5px solid #667eea;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 25px;
            font-size: 1.05em;
            line-height: 1.6;
            color: #444;
        }

        .options-container {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .option-card {
            background: linear-gradient(135deg, #ffffff 0%, #f8f9fa 100%);
            border: 3px solid #e0e0e0;
            border-radius: 15px;
            padding: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
        }

        .option-card:hover {
            transform: translateX(5px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.15);
            border-color: #667eea;
        }

        .option-card.selected {
            border-color: #667eea;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .option-label {
            font-weight: 600;
            font-size: 1.1em;
            margin-bottom: 8px;
        }

        .option-desc {
            font-size: 0.95em;
            opacity: 0.9;
            line-height: 1.4;
        }

        .slider-container {
            margin: 30px 0;
        }

        .slider-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            font-size: 0.95em;
            color: #666;
        }

        .slider-wrapper {
            position: relative;
            padding: 20px 0;
        }

        .slider {
            width: 100%;
            height: 8px;
            border-radius: 10px;
            background: linear-gradient(90deg, #ff6b6b 0%, #ffd93d 50%, #6bcf7f 100%);
            outline: none;
            -webkit-appearance: none;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 25px;
            height: 25px;
            border-radius: 50%;
            background: white;
            border: 4px solid #667eea;
            cursor: pointer;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }

        .slider::-moz-range-thumb {
            width: 25px;
            height: 25px;
            border-radius: 50%;
            background: white;
            border: 4px solid #667eea;
            cursor: pointer;
        }

        .slider-value {
            text-align: center;
            margin-top: 10px;
            font-size: 1.2em;
            font-weight: 600;
            color: #667eea;
        }

        .checkbox-group {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 12px;
            margin: 20px 0;
        }

        .checkbox-item {
            display: flex;
            align-items: center;
            padding: 12px 15px;
            background: #f8f9fa;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }

        .checkbox-item:hover {
            background: #e9ecef;
        }

        .checkbox-item.checked {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-color: #667eea;
        }

        .checkbox-item input[type="checkbox"] {
            display: none;
        }

        .checkbox-label {
            margin-left: 10px;
            font-weight: 500;
        }

        .checkbox-icon {
            font-size: 1.3em;
        }

        .text-input-container {
            margin: 20px 0;
        }

        .text-input {
            width: 100%;
            padding: 15px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1em;
            font-family: inherit;
            transition: all 0.3s ease;
        }

        .text-input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .rating-container {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin: 25px 0;
        }

        .rating-star {
            font-size: 3em;
            cursor: pointer;
            transition: all 0.2s ease;
            opacity: 0.3;
        }

        .rating-star.active {
            opacity: 1;
            transform: scale(1.1);
        }

        .rating-star:hover {
            transform: scale(1.2);
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 50px;
            font-size: 1.1em;
            cursor: pointer;
            width: 100%;
            font-weight: 600;
            transition: all 0.3s ease;
            margin-top: 20px;
        }

        .btn:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .progress-bar {
            background: #e0e0e0;
            height: 8px;
            border-radius: 10px;
            margin: 20px 0;
            overflow: hidden;
        }

        .progress-fill {
            background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
            height: 100%;
            transition: width 0.5s ease;
            border-radius: 10px;
        }

        .question-counter {
            text-align: center;
            color: #667eea;
            font-weight: 600;
            margin-bottom: 20px;
            font-size: 1.1em;
        }

        .result-section {
            animation: slideIn 0.5s ease;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }

        .personality-header {
            text-align: center;
            padding: 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 15px;
            color: white;
            margin-bottom: 30px;
        }

        .personality-icon {
            font-size: 5em;
            margin-bottom: 15px;
        }

        .personality-title {
            font-size: 2.2em;
            margin-bottom: 10px;
            font-weight: 700;
        }

        .personality-subtitle {
            font-size: 1.2em;
            opacity: 0.9;
        }

        .traits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin: 25px 0;
        }

        .trait-card {
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            padding: 20px;
            border-radius: 12px;
            text-align: center;
        }

        .trait-icon {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .trait-label {
            font-weight: 600;
            color: #333;
            margin-bottom: 5px;
        }

        .trait-value {
            color: #667eea;
            font-weight: 700;
            font-size: 1.1em;
        }

        .description-card {
            background: white;
            border: 2px solid #e0e0e0;
            border-radius: 15px;
            padding: 25px;
            margin: 20px 0;
        }

        .description-title {
            font-size: 1.4em;
            color: #667eea;
            margin-bottom: 15px;
            font-weight: 700;
        }

        .description-text {
            line-height: 1.8;
            color: #555;
            font-size: 1.05em;
        }

        .nutrition-section {
            background: linear-gradient(135deg, #fff5e6 0%, #ffe0b3 100%);
            border-radius: 15px;
            padding: 30px;
            margin: 25px 0;
        }

        .nutrition-header {
            text-align: center;
            margin-bottom: 25px;
        }

        .nutrition-title {
            font-size: 1.8em;
            color: #d35400;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .nutrition-subtitle {
            color: #666;
            font-size: 1.1em;
        }

        .nutrition-cards {
            display: grid;
            gap: 15px;
        }

        .nutrition-card {
            background: white;
            border-radius: 12px;
            padding: 20px;
            border-left: 5px solid #ff9800;
        }

        .nutrition-card-title {
            font-size: 1.2em;
            color: #d35400;
            font-weight: 700;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .nutrition-card-content {
            color: #555;
            line-height: 1.7;
        }

        .recommendations-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
            margin: 25px 0;
        }

        .recommendation-card {
            background: linear-gradient(135deg, #e8f5e9 0%, #c8e6c9 100%);
            padding: 20px;
            border-radius: 12px;
        }

        .recommendation-icon {
            font-size: 2em;
            margin-bottom: 10px;
        }

        .recommendation-title {
            font-weight: 700;
            color: #2e7d32;
            margin-bottom: 8px;
            font-size: 1.1em;
        }

        .recommendation-text {
            color: #555;
            line-height: 1.6;
            font-size: 0.95em;
        }

        .hidden {
            display: none;
        }

        .time-picker {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin: 20px 0;
        }

        .time-slot {
            padding: 15px;
            background: #f8f9fa;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .time-slot:hover {
            background: #e9ecef;
        }

        .time-slot.selected {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-color: #667eea;
        }

        .time-icon {
            font-size: 1.5em;
            margin-bottom: 5px;
        }

        .time-label {
            font-weight: 600;
            font-size: 0.9em;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🧬 วิเคราะห์นิสัยจากพฤติกรรมการกิน</h1>
        <p class="subtitle">ตอบคำถามเชิงลึกเพื่อค้นพบบุคลิกและรับคำแนะนำโภชนาการส่วนตัว</p>

        <div class="progress-bar">
            <div class="progress-fill" id="progressBar"></div>
        </div>

        <div id="quizSection">
            <div class="question-counter" id="questionCounter"></div>
            <div class="question-section" id="questionSection"></div>
            <button class="btn" id="nextBtn" onclick="nextQuestion()">คำถามถัดไป</button>
        </div>

        <div id="resultSection" class="hidden result-section">
            <!-- Results will be populated here -->
        </div>
    </div>

    <script>
        const questions = [
            {
                type: 'scenario',
                question: 'เมื่อคุณรู้สึกเครียดหรือไม่มีความสุข คุณมักจะทำอย่างไร?',
                scenario: 'วันนี้งานของคุณล้นมือ เพื่อนร่วมงานทำผิดพลาด และหัวหน้าวิจารณ์โปรเจกต์ที่คุณทุ่มเทมา คุณรู้สึกหงุดหงิดและเหนื่อยล้า...',
                options: [
                    { label: 'กินอาหารที่ชอบเพื่อปลอบใจตัวเอง', value: 'emotional', desc: 'หาความสุขจากอาหาร ช่วยให้รู้สึกดีขึ้นชั่วคราว' },
                    { label: 'ไม่มีอารมณ์อยากกินอะไร ข้ามมื้อไป', value: 'stress', desc: 'เครียดจนไม่อยากกิน ความอยากอาหารหายไป' },
                    { label: 'กินเหมือนเดิม ไม่ให้อารมณ์มาแทรกแซง', value: 'disciplined', desc: 'รักษาระเบียบการกินแม้จะเครียด มีวินัยสูง' },
                    { label: 'ออกกำลังกายหรือทำกิจกรรมอื่นแทน', value: 'healthy', desc: 'จัดการความเครียดด้วยวิธีอื่นที่ดีต่อสุขภาพ' }
                ]
            },
            {
                type: 'slider',
                question: 'คุณใส่ใจเรื่องโภชนาการและสุขภาพมากน้อยแค่ไหน?',
                min: 0,
                max: 100,
                labels: ['ไม่สนใจเลย', 'สนใจมาก'],
                dimension: 'health_consciousness'
            },
            {
                type: 'checkbox',
                question: 'ปัจจัยอะไรที่มีผลต่อการเลือกกินของคุณมากที่สุด? (เลือกได้หลายข้อ)',
                options: [
                    { icon: '😋', label: 'รสชาติอร่อย', value: 'taste' },
                    { icon: '💰', label: 'ราคา', value: 'price' },
                    { icon: '⚡', label: 'ความสะดวกรวดเร็ว', value: 'convenience' },
                    { icon: '💪', label: 'คุณค่าทางโภชนาการ', value: 'nutrition' },
                    { icon: '🌍', label: 'ผลกระทบสิ่งแวดล้อม', value: 'environment' },
                    { icon: '❤️', label: 'ความทรงจำ/อารมณ์', value: 'emotion' },
                    { icon: '📱', label: 'เทรนด์โซเชียล', value: 'social' },
                    { icon: '🏋️', label: 'เป้าหมายสุขภาพ', value: 'fitness' }
                ],
                dimension: 'food_motivations'
            },
            {
                type: 'time',
                question: 'คุณมักจะหิวหรืออยากกินอาหารมากที่สุดช่วงไหน?',
                slots: [
                    { icon: '🌅', label: 'เช้า (6-9 โมง)', value: 'morning' },
                    { icon: '☀️', label: 'สาย (9-12 โมง)', value: 'late_morning' },
                    { icon: '🌤️', label: 'บ่าย (12-15 โมง)', value: 'afternoon' },
                    { icon: '🌆', label: 'เย็น (15-18 โมง)', value: 'evening' },
                    { icon: '🌃', label: 'ค่ำ (18-21 โมง)', value: 'night' },
                    { icon: '🌙', label: 'ดึก (21-00 โมง)', value: 'late_night' },
                    { icon: '🌌', label: 'ดึกมาก (หลัง 00)', value: 'midnight' },
                    { icon: '🔄', label: 'ไม่แน่นอน', value: 'irregular' }
                ],
                dimension: 'eating_time'
            },
            {
                type: 'scenario',
                question: 'ในงานเลี้ยงบุฟเฟต์ที่มีอาหารหลากหลาย คุณจะทำอย่างไร?',
                scenario: 'คุณเข้าร่วมงานเลี้ยงบุฟเฟต์ที่มีอาหารให้เลือกกว่า 50 เมนู ตั้งแต่สลัดผัก ซีฟู้ด เนื้อย่าง พาสต้า ซูชิ ไปจนถึงของหวานนานาชนิด',
                options: [
                    { label: 'ตักทุกอย่างที่น่าสนใจ ลองให้ครบ', value: 'explorer', desc: 'อยากลองทุกอย่าง ไม่พลาดเมนูใหม่' },
                    { label: 'เลือกแต่เมนูที่ชอบและคุ้นเคย', value: 'conservative', desc: 'เล่นในโซนความปลอดภัย เลือกที่ชอบแน่ๆ' },
                    { label: 'สำรวจก่อน แล้วเลือกที่ดูดีที่สุด', value: 'strategic', desc: 'วางแผนก่อนตัก ประเมินคุณภาพ' },
                    { label: 'กินแค่พอดี ไม่ให้มากเกินไป', value: 'mindful', desc: 'ควบคุมปริมาณ ไม่กินมากเพราะฟรี' }
                ]
            },
            {
                type: 'rating',
                question: 'คุณให้ความสำคัญกับการอ่านฉลากโภชนาการมากน้อยแค่ไหน?',
                dimension: 'label_reading'
            },
            {
                type: 'checkbox',
                question: 'คุณเคยพยายามควบคุมการกินด้วยวิธีใดบ้าง? (เลือกได้หลายข้อ)',
                options: [
                    { icon: '📊', label: 'นับแคลอรี่', value: 'calorie' },
                    { icon: '⏰', label: 'Intermittent Fasting', value: 'fasting' },
                    { icon: '🥗', label: 'กินคลีน/ดีท็อกซ์', value: 'clean' },
                    { icon: '🥩', label: 'ลดคาร์โบ/คีโต', value: 'lowcarb' },
                    { icon: '🌱', label: 'มังสวิรัติ/วีแกน', value: 'plantbased' },
                    { icon: '📏', label: 'ควบคุมปริมาณ', value: 'portion' },
                    { icon: '🚫', label: 'งดอาหารบางอย่าง', value: 'elimination' },
                    { icon: '❌', label: 'ไม่เคยควบคุม', value: 'none' }
                ],
                dimension: 'diet_history'
            },
            {
                type: 'slider',
                question: 'เมื่อไปร้านอาหาร คุณชอบสั่งเมนูเดิมหรือลองเมนูใหม่?',
                min: 0,
                max: 100,
                labels: ['สั่งเมนูเดิมเสมอ', 'ลองเมนูใหม่ทุกครั้ง'],
                dimension: 'food_adventurousness'
            },
            {
                type: 'scenario',
                question: 'คุณรู้สึกอย่างไรกับการทำอาหารเอง?',
                options: [
                    { label: 'ชอบมาก เป็นงานอดิเรก', value: 'chef', desc: 'ทำอาหารเป็นความสุข ชอบทดลองสูตรใหม่' },
                    { label: 'ทำได้ แต่ไม่ค่อยอยากทำ', value: 'capable', desc: 'ทำเป็นแต่เห็นเป็นภาระ ต้องใช้เวลา' },
                    { label: 'ทำไม่เป็น หรือทำได้แค่เมนูง่ายๆ', value: 'basic', desc: 'ทักษะจำกัด ทำได้แค่ไข่ดาวหรือต้มกึ่งสำเร็จ' },
                    { label: 'หลีกเลี่ยงเท่าที่จะหลีกเลี่ยงได้', value: 'avoider', desc: 'ไม่ชอบเข้าครัว ซื้อสำเร็จรูปหรือสั่งเดลิเวอรี่' }
                ]
            },
            {
                type: 'checkbox',
                question: 'อาการหรือปัญหาสุขภาพใดที่คุณกังวลหรือประสบอยู่? (เลือกได้หลายข้อ)',
                options: [
                    { icon: '⚖️', label: 'น้ำหนักเกิน/อ้วน', value: 'weight' },
                    { icon: '💤', label: 'นอนไม่หลับ', value: 'sleep' },
                    { icon: '😫', label: 'เครียด/วิตกกังวล', value: 'stress' },
                    { icon: '🔋', label: 'เหนื่อยง่าย/เพลีย', value: 'energy' },
                    { icon: '🤕', label: 'ปวดท้อง/ท้องผูก', value: 'digestive' },
                    { icon: '🩺', label: 'ความดันสูง/เบาหวาน', value: 'chronic' },
                    { icon: '🦴', label: 'ปวดข้อ/กระดูก', value: 'joint' },
                    { icon: '✅', label: 'ไม่มีปัญหา', value: 'healthy' }
                ],
                dimension: 'health_concerns'
            },
            {
                type: 'slider',
                question: 'คุณกินอาหารตามความรู้สึกหิว หรือตามเวลามื้ออาหาร?',
                min: 0,
                max: 100,
                labels: ['ตามความหิว 100%', 'ตามเวลามื้อ 100%'],
                dimension: 'eating_pattern'
            }
        ];

        const personalityTypes = {
            emotional_eater: {
                icon: '❤️',
                title: 'Emotional Eater',
                subtitle: 'ผู้ใช้อาหารสร้างความสุข',
                traits: [
                    { icon: '💭', label: 'อารมณ์', value: 'สูง' },
                    { icon: '🎯', label: 'การควบคุม', value: 'ปานกลาง' },
                    { icon: '🧘', label: 'ความตระหนักรู้', value: 'พัฒนาได้' },
                    { icon: '❤️', label: 'ความสุข', value: 'จากอาหาร' }
                ],
                description: 'คุณมีความสัมพันธ์ที่ลึกซึ้งกับอาหาร โดยมักใช้อาหารเป็นเครื่องมือในการจัดการอารมณ์ เมื่อมีความสุข เศร้า เครียด หรือเบื่อ คุณมักจะหันไปหาอาหารเพื่อปลอบใจ ไม่ใช่เพราะหิวจริงๆ แต่เพราะต้องการความอบอุ่นทางจิตใจ อาหารสำหรับคุณเชื่อมโยงกับความทรงจำ ความสัมพันธ์ และช่วงเวลาพิเศษ คุณอาจสังเกตว่าบางครั้งกินไปโดยไม่รู้ตัว หรือกินจนรู้สึกผิดในภายหลัง',
                nutritionAdvice: [
                    {
                        title: '🧠 เข้าใจวงจรอารมณ์-อาหาร',
                        content: 'การกินเพื่อคลายอารมณ์เกิดจากการที่ส
