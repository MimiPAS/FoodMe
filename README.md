<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>เกมทายนิสัยจากอาหารที่ชอบ</title>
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
            max-width: 700px;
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
        }

        .food-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .food-option {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            border: 3px solid transparent;
            border-radius: 15px;
            padding: 20px 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: center;
        }

        .food-option:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }

        .food-option.selected {
            border-color: #667eea;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .food-icon {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .food-name {
            font-weight: 600;
            font-size: 0.95em;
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

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .result-section {
            text-align: center;
            animation: slideIn 0.5s ease;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }

        .personality-icon {
            font-size: 5em;
            margin: 20px 0;
        }

        .personality-title {
            font-size: 2em;
            color: #667eea;
            margin-bottom: 15px;
            font-weight: 700;
        }

        .personality-desc {
            color: #555;
            line-height: 1.8;
            margin-bottom: 25px;
            font-size: 1.1em;
        }

        .nutrition-info {
            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
            border-radius: 15px;
            padding: 25px;
            margin-top: 25px;
            text-align: left;
        }

        .nutrition-title {
            color: #d35400;
            font-size: 1.4em;
            margin-bottom: 15px;
            font-weight: 700;
            text-align: center;
        }

        .nutrition-item {
            margin-bottom: 15px;
            padding: 12px;
            background: rgba(255,255,255,0.6);
            border-radius: 10px;
        }

        .nutrition-item strong {
            color: #d35400;
            display: block;
            margin-bottom: 5px;
            font-size: 1.05em;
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

        .hidden {
            display: none;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin: 25px 0;
        }

        .stat-card {
            background: rgba(255,255,255,0.6);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
        }

        .stat-icon {
            font-size: 2em;
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 5px;
        }

        .stat-value {
            font-size: 1.3em;
            font-weight: 700;
            color: #d35400;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🍽️ ทายนิสัยจากอาหาร</h1>
        <p class="subtitle">เลือกอาหารที่ชอบแล้วค้นพบตัวตนของคุณ!</p>

        <div class="progress-bar">
            <div class="progress-fill" id="progressBar"></div>
        </div>

        <div id="quizSection">
            <div class="question-counter" id="questionCounter"></div>
            <div class="question-section">
                <div class="question" id="questionText"></div>
                <div class="food-grid" id="foodGrid"></div>
            </div>
            <button class="btn" id="nextBtn" onclick="nextQuestion()" disabled>คำถามถัดไป</button>
        </div>

        <div id="resultSection" class="hidden result-section">
            <div class="personality-icon" id="personalityIcon"></div>
            <h2 class="personality-title" id="personalityTitle"></h2>
            <p class="personality-desc" id="personalityDesc"></p>
            
            <div class="stats-grid" id="statsGrid"></div>

            <div class="nutrition-info">
                <div class="nutrition-title">💡 ความรู้โภชนาการสำหรับคุณ</div>
                <div id="nutritionContent"></div>
            </div>

            <button class="btn" onclick="resetQuiz()">เล่นอีกครั้ง</button>
        </div>
    </div>

    <script>
        const questions = [
            {
                question: "เมื่อหิวข้าว คุณอยากกินอะไร?",
                options: [
                    { icon: "🍕", name: "พิซซ่า", value: "adventurous" },
                    { icon: "🥗", name: "สลัด", value: "mindful" },
                    { icon: "🍜", name: "ราเมง", value: "creative" },
                    { icon: "🍱", name: "เบนโตะ", value: "analytical" },
                    { icon: "🌮", name: "ทาโก้", value: "spontaneous" },
                    { icon: "🍛", name: "แกงกะหรี่", value: "traditional" }
                ]
            },
            {
                question: "ของหวานที่ชอบที่สุด?",
                options: [
                    { icon: "🍰", name: "เค้ก", value: "adventurous" },
                    { icon: "🍎", name: "ผลไม้สด", value: "mindful" },
                    { icon: "🍫", name: "ช็อกโกแลต", value: "creative" },
                    { icon: "🍮", name: "พุดดิ้ง", value: "analytical" },
                    { icon: "🍩", name: "โดนัท", value: "spontaneous" },
                    { icon: "🍡", name: "ขนมไทย", value: "traditional" }
                ]
            },
            {
                question: "เครื่องดื่มที่ดื่มบ่อยที่สุด?",
                options: [
                    { icon: "☕", name: "กาแฟ", value: "adventurous" },
                    { icon: "🥤", name: "น้ำผลไม้", value: "mindful" },
                    { icon: "🧋", name: "ชานมไข่มุก", value: "creative" },
                    { icon: "🍵", name: "ชาเขียว", value: "analytical" },
                    { icon: "🥛", name: "นมสด", value: "traditional" },
                    { icon: "🧃", name: "สมูทตี้", value: "spontaneous" }
                ]
            },
            {
                question: "อาหารว่างที่เลือกตอนดูหนัง?",
                options: [
                    { icon: "🍿", name: "ป๊อปคอร์น", value: "adventurous" },
                    { icon: "🥜", name: "ถั่ว", value: "mindful" },
                    { icon: "🍪", name: "คุกกี้", value: "creative" },
                    { icon: "🍙", name: "โอนิงิริ", value: "analytical" },
                    { icon: "🌽", name: "ข้าวโพดต้ม", value: "traditional" },
                    { icon: "🥨", name: "เพรทเซล", value: "spontaneous" }
                ]
            },
            {
                question: "อาหารเช้าในวันหยุด?",
                options: [
                    { icon: "🥞", name: "แพนเค้ก", value: "adventurous" },
                    { icon: "🥣", name: "โอ๊ตมีล", value: "mindful" },
                    { icon: "🍳", name: "ไข่กระทะ", value: "creative" },
                    { icon: "🥐", name: "ครัวซองต์", value: "analytical" },
                    { icon: "🍚", name: "ข้าวต้ม", value: "traditional" },
                    { icon: "🥪", name: "แซนด์วิช", value: "spontaneous" }
                ]
            },
            {
                question: "รสชาติที่ชอบที่สุด?",
                options: [
                    { icon: "🌶️", name: "เผ็ด", value: "adventurous" },
                    { icon: "🥬", name: "จืด/ธรรมชาติ", value: "mindful" },
                    { icon: "🍋", name: "เปรี้ยว", value: "creative" },
                    { icon: "🧂", name: "เค็ม", value: "analytical" },
                    { icon: "🍯", name: "หวาน", value: "traditional" },
                    { icon: "🌿", name: "ขม", value: "spontaneous" }
                ]
            },
            {
                question: "เมนูโปรดตอนสั่งเดลิเวอรี่?",
                options: [
                    { icon: "🍔", name: "เบอร์เกอร์", value: "adventurous" },
                    { icon: "🥙", name: "พิตา/แร็พ", value: "mindful" },
                    { icon: "🍝", name: "พาสต้า", value: "creative" },
                    { icon: "🍣", name: "ซูชิ", value: "analytical" },
                    { icon: "🍲", name: "ข้าวราดแกง", value: "traditional" },
                    { icon: "🌭", name: "ฮอทดอก", value: "spontaneous" }
                ]
            },
            {
                question: "เมนูที่สั่งในร้านอาหารใหม่?",
                options: [
                    { icon: "🦞", name: "เมนูพิเศษ", value: "adventurous" },
                    { icon: "🐟", name: "เมนูย่าง/นึ่ง", value: "mindful" },
                    { icon: "🍴", name: "เมนูฟิวชั่น", value: "creative" },
                    { icon: "📋", name: "เมนูแนะนำ", value: "analytical" },
                    { icon: "🥘", name: "เมนูคลาสสิก", value: "traditional" },
                    { icon: "🎲", name: "สุ่มเลย", value: "spontaneous" }
                ]
            }
        ];

        const personalities = {
            adventurous: {
                icon: "🌟",
                title: "นักผจญภัยรสชาติ",
                desc: "คุณเป็นคนที่กล้าลองของใหม่ ชอบความตื่นเต้น และมองหาประสบการณ์ที่แปลกใหม่ตลอดเวลา คุณไม่กลัวที่จะออกจาก comfort zone และมักจะเป็นคนแรกที่ลองร้านอาหารใหม่ๆ บุคลิกของคุณสดใสและเปิดกว้าง พร้อมรับสิ่งใหม่เสมอ",
                nutrition: [
                    { title: "🔥 พลังงานและการเผาผลาญ", desc: "อาหารเผ็ดที่คุณชอบช่วยเพิ่มการเผาผลาญได้จริง แคปไซซินในพริกช่วยเผาผลาญไขมันและลดความอยากอาหาร แต่ระวังกระเพาะอาหารอักเสบถ้ากินบ่อยเกินไป" },
                    { title: "⚠️ ข้อควรระวัง", desc: "การลองอาหารใหม่บ่อยอาจทำให้ได้รับสารอาหารไม่สมดุล ควรติดตามว่าได้รับโปรตีน ผัก และธัญพืชเต็มเมล็ดเพียงพอทุกวัน" },
                    { title: "💊 วิตามินที่สำคัญ", desc: "เน้นวิตามิน B Complex สำหรับพลังงานและระบบประสาท และวิตามิน C เพื่อเสริมภูมิคุ้มกันจากการกินอาหารหลากหลาย" },
                    { title: "🎯 คำแนะนำ", desc: "ลองทดลองทำอาหารเองที่บ้าน จะควบคุมส่วนผสมและความสะอาดได้ดีกว่า พร้อมประหยัดค่าใช้จ่าย" }
                ],
                stats: [
                    { icon: "🔥", label: "เผาผลาญ", value: "สูง" },
                    { icon: "🌈", label: "ความหลากหลาย", value: "มาก" },
                    { icon: "⚖️", label: "ความสมดุล", value: "ปานกลาง" },
                    { icon: "💪", label: "พลังงาน", value: "สูง" }
                ]
            },
            mindful: {
                icon: "🧘",
                title: "นักกินมีสติ",
                desc: "คุณเป็นคนที่ใส่ใจทุกรายละเอียดของอาหารที่กิน ตระหนักถึงผลกระทบต่อสุขภาพและสิ่งแวดล้อม คุณอ่านฉลากโภชนาการ เลือกวัตถุดิบคุณภาพ และรับประทานอาหารอย่างช้าๆ เพื่อให้ร่างกายย่อยได้ดี คุณเป็นแบบอย่างที่ดีในการดูแลสุขภาพ",
                nutrition: [
                    { title: "🥗 สารอาหารครบถ้วน", desc: "คุณได้รับเส้นใย วิตามิน แร่ธาตุครบถ้วนจากผักผลไม้ เส้นใยช่วยระบบขับถ่าย ลดคอเลสเตอรอล และควบคุมระดับน้ำตาลในเลือด" },
                    { title: "⚡ โปรตีนที่จำเป็น", desc: "อย่าลืมโปรตีนจากพืช (ถั่ว ถั่วเหลือง) หรือสัตว์ (ปลา ไข่ไก่) สำหรับซ่อมแซมกล้ามเนื้อและสร้างฮอร์โมน ควรได้ 0.8-1 กรัมต่อน้ำหนักตัว 1 กิโลกรัม" },
                    { title: "🦴 แคลเซียมและวิตามิน D", desc: "ถ้ากินผักเป็นหลัก ระวังขาดแคลเซียม ควรดื่มนมถั่วเหลืองเสริมแคลเซียม กินผักใบเขียว และออกแดดเช้าเพื่อวิตามิน D" },
                    { title: "🌟 จุดแข็ง", desc: "พฤติกรรมการกินของคุณเป็นเลิศ! รับประทานช้าๆ ช่วยให้อิ่มเร็วขึ้นและย่อยอาหารได้ดี ลดโอกาสกินมากเกินไป" }
                ],
                stats: [
                    { icon: "🥬", label: "เส้นใย", value: "สูงมาก" },
                    { icon: "🧪", label: "สารต้านอนุมูลอิสระ", value: "สูง" },
                    { icon: "💚", label: "สุขภาพหัวใจ", value: "ดีเลิศ" },
                    { icon: "⚖️", label: "น้ำหนัก", value: "ควบคุมได้ดี" }
                ]
            },
            creative: {
                icon: "🎨",
                title: "ศิลปินแห่งรสชาติ",
                desc: "คุณเป็นคนที่มองอาหารเป็นศิลปะ ชอบทดลอง ผสมผสาน และสร้างสรรค์เมนูใหม่ๆ คุณไม่ตามสูตรตายตัว แต่ปรับแต่งให้เข้ากับรสนิยมของตัวเอง อาหารสำหรับคุณคือการแสดงออกถึงความคิดสร้างสรรค์และจินตนาการ คุณมักเป็นคนที่ทำให้มื้ออาหารสนุกและน่าจดจำ",
                nutrition: [
                    { title: "🌈 ความหลากหลายของสี", desc: "การผสมผสานอาหารหลายสีหมายถึงได้รับไฟโตนิวเทรียนต์หลากหลาย แต่ละสีมีสารอาหารต่างกัน - แดง (ไลโคปีน) เขียว (คลอโรฟิลล์) ม่วง (แอนโธไซยานิน)" },
                    { title: "🔬 การผสมผสานอาหาร", desc: "ระวังการผสมที่ไม่เหมาะสม เช่น แคลเซียม+เหล็ก หรือโปรตีน+น้ำตาลมากเกินไป แต่การผสมวิตามิน C กับเหล็กช่วยดูดซึมได้ดีขึ้น" },
                    { title: "🍽️ ขนาดส่วน", desc: "ความคิดสร้างสรรค์อาจทำให้ลืมควบคุมปริมาณ ใช้จานเล็กลง กินช้าๆ และฟังสัญญาณความอิ่มจากร่างกาย" },
                    { title: "📚 ทดลองเมนูใหม่", desc: "ลองเมนู Fusion Healthy เช่น ซูชิโรลผักใบเขียว พาสต้าซอสอโวคาโด้ หรือสลัดควินัวโปรตีนสูง" }
                ],
                stats: [
                    { icon: "🎭", label: "ความหลากหลาย", value: "สูงมาก" },
                    { icon: "🧠", label: "สารบำรุงสมอง", value: "ดี" },
                    { icon: "⚖️", label: "ความสมดุล", value: "ปรับได้" },
                    { icon: "✨", label: "ความสนุก", value: "สูงสุด" }
                ]
            },
            analytical: {
                icon: "🔍",
                title: "นักวิเคราะห์โภชนาการ",
                desc: "คุณเป็นคนที่รับประทานอาหารด้วยเหตุผล วิเคราะห์สารอาหาร อ่านงานวิจัย และวางแผนมื้อกินอย่างรอบคอบ คุณรู้ว่าร่างกายต้องการอะไร และจัดสรรอาหารให้ตรงเป้าหมาย ไม่ว่าจะเป็นการสร้างกล้ามเนื้อ ลดน้ำหนัก หรือเพิ่มพลังงาน คุณใช้ข้อมูลในการตัดสินใจ",
                nutrition: [
                    { title: "📊 การนับแคลอรี่", desc: "คุณทำได้ดี! แต่อย่าลืมว่าคุณภาพสำคัญกว่าปริมาณ 200 แคลอรี่จากอัลมอนด์ต่างจาก 200 แคลอรี่จากคุกกี้ มาก เน้น Whole Foods มากกว่า Processed" },
                    { title: "⚗️ สัดส่วน Macronutrients", desc: "สูตรพื้นฐาน: โปรตีน 25-35%, ไขมันดี 25-35%, คาร์โบไฮเดรต 30-45% ปรับตามกิจกรรมและเป้าหมาย ออกกำลังกายหนักต้องการคาร์โบไฮเดรตมากขึ้น" },
                    { title: "🧪 Micronutrients สำคัญ", desc: "อย่าลืมวิตามิน B12 (เนื้อสัตว์ นม ไข่), วิตามิน D (แดด ปลาแซลมอน), ธาตุเหล็ก (เนื้อแดง ผักโขม), โอเมก้า-3 (ปลาทะเล ถั่ววอลนัท)" },
                    { title: "⏰ Meal Timing", desc: "การกินเป็นเวลาช่วยควบคุมฮอร์โมนหิว (Ghrelin & Leptin) และเพิ่มประสิทธิภาพการเผาผลาญ ลอง Intermittent Fasting 16:8 หรือกิน 3 มื้อเป็นเวลา" }
                ],
                stats: [
                    { icon: "📈", label: "การวางแผน", value: "เป็นเลิศ" },
                    { icon: "🎯", label: "ความแม่นยำ", value: "สูง" },
                    { icon: "💯", label: "ความรู้โภชนาการ", value: "เชี่ยวชาญ" },
                    { icon: "🏆", label: "ผลลัพธ์", value: "ยอดเยี่ยม" }
                ]
            },
            traditional: {
                icon: "🏡",
                title: "นักรักษาวัฒนธรรม",
                desc: "คุณเป็นคนที่ชื่นชอบอาหารพื้นบ้าน สูตรตำรับโบราณ และรสชาติที่คุ้นเคย อาหารสำหรับคุณเชื่อมโยงกับความทรงจำ ครอบครัว และวัฒนธรรม คุณเชื่อในภูมิปัญญาของบรรพบุรุษและมูลค่าของการทำอาหารเอง คุณเป็นผู้รักษามรดกทางอาหารให้คงอยู่",
                nutrition: [
                    { title: "🌾 อาหารพื้นบ้านไทย", desc: "อาหารไทยมีสมุนไพรและเครื่องเทศที่ดีต่อสุขภาพ - ขมิ้น (ลดการอักเสบ), ข่า (ฆ่าเชื้อ), ตะไคร้ (ระบบย่อย), ใบมะกรูด (วิตามิน C) พริกไทย (ช่วยดูดซึมสารอาหาร)" },
                    { title: "⚠️ น้ำตาลและโซเดียม", desc: "อาหารไทยบางเมนูมีน้ำตาลและเก
