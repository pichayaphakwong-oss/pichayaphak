<html lang="th" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>คณิตศาสตร์การเงิน ป.5</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    body {
      box-sizing: border-box;
      font-family: 'Kanit', sans-serif;
    }
    
    .coin {
      animation: bounce 0.5s ease infinite alternate;
    }
    
    @keyframes bounce {
      from { transform: translateY(0); }
      to { transform: translateY(-5px); }
    }
    
    @keyframes celebrate {
      0% { transform: scale(1) rotate(0deg); }
      25% { transform: scale(1.1) rotate(-5deg); }
      50% { transform: scale(1.2) rotate(5deg); }
      75% { transform: scale(1.1) rotate(-5deg); }
      100% { transform: scale(1) rotate(0deg); }
    }
    
    .celebrate {
      animation: celebrate 0.5s ease;
    }
    
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    .fade-in {
      animation: fadeIn 0.4s ease forwards;
    }
    
    .product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    }
    
    .btn-option:hover {
      transform: scale(1.05);
    }
    
    .btn-option:active {
      transform: scale(0.98);
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full">
  <div id="app" class="h-full overflow-auto" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"><!-- Header -->
   <header class="text-center py-6 px-4">
    <div class="flex justify-center items-center gap-3 mb-2"><span class="text-4xl coin">💰</span>
     <h1 id="main-title" class="text-2xl md:text-3xl font-bold text-white drop-shadow-lg">คณิตศาสตร์การเงิน ป.5</h1><span class="text-4xl coin" style="animation-delay: 0.2s;">🪙</span>
    </div>
    <p class="text-purple-100 text-sm md:text-base">เรียนรู้เรื่องเงินอย่างสนุกสนาน!</p>
   </header><!-- Score Bar -->
   <div class="max-w-2xl mx-auto px-4 mb-4">
    <div class="bg-white/20 backdrop-blur-sm rounded-2xl p-3 flex justify-between items-center">
     <div class="flex items-center gap-2"><span class="text-2xl">⭐</span> <span class="text-white font-semibold">คะแนน: <span id="score">0</span></span>
     </div>
     <div class="flex items-center gap-2"><span class="text-2xl">🎯</span> <span class="text-white font-semibold">ข้อที่: <span id="question-num">1</span>/10</span>
     </div>
     <div class="flex items-center gap-2"><span class="text-2xl">❤️</span> <span class="text-white font-semibold" id="lives">3</span>
     </div>
    </div>
   </div><!-- Main Game Area -->
   <main class="max-w-2xl mx-auto px-4 pb-8"><!-- Menu Screen -->
    <div id="menu-screen" class="bg-white rounded-3xl shadow-2xl p-6 md:p-8 fade-in">
     <h2 class="text-xl md:text-2xl font-bold text-center text-purple-700 mb-6">เลือกบทเรียน</h2>
     <div class="grid gap-4"><button onclick="startGame('shopping')" class="bg-gradient-to-r from-orange-400 to-pink-500 text-white p-4 rounded-2xl flex items-center gap-4 transition-all duration-300 hover:shadow-lg hover:scale-102 btn-option"> <span class="text-4xl">🛒</span>
       <div class="text-left">
        <div class="font-bold text-lg">
         การซื้อของ
        </div>
        <div class="text-sm opacity-90">
         คำนวณราคาสินค้าที่ซื้อ
        </div>
       </div></button> <button onclick="startGame('change')" class="bg-gradient-to-r from-green-400 to-cyan-500 text-white p-4 rounded-2xl flex items-center gap-4 transition-all duration-300 hover:shadow-lg hover:scale-102 btn-option"> <span class="text-4xl">💵</span>
       <div class="text-left">
        <div class="font-bold text-lg">
         การทอนเงิน
        </div>
        <div class="text-sm opacity-90">
         คำนวณเงินทอนที่ได้รับ
        </div>
       </div></button> <button onclick="startGame('discount')" class="bg-gradient-to-r from-purple-400 to-indigo-500 text-white p-4 rounded-2xl flex items-center gap-4 transition-all duration-300 hover:shadow-lg hover:scale-102 btn-option"> <span class="text-4xl">🏷️</span>
       <div class="text-left">
        <div class="font-bold text-lg">
         ส่วนลด
        </div>
        <div class="text-sm opacity-90">
         คำนวณราคาหลังหักส่วนลด
        </div>
       </div></button> <button onclick="startGame('mixed')" class="bg-gradient-to-r from-yellow-400 to-red-500 text-white p-4 rounded-2xl flex items-center gap-4 transition-all duration-300 hover:shadow-lg hover:scale-102 btn-option"> <span class="text-4xl">🎲</span>
       <div class="text-left">
        <div class="font-bold text-lg">
         แบบผสม
        </div>
        <div class="text-sm opacity-90">
         ทดสอบทุกทักษะรวมกัน
        </div>
       </div></button>
     </div>
    </div><!-- Game Screen -->
    <div id="game-screen" class="hidden">
     <div class="bg-white rounded-3xl shadow-2xl p-6 md:p-8 fade-in"><!-- Question Area -->
      <div id="question-area" class="mb-6">
       <div class="flex items-center justify-center gap-2 mb-4"><span id="question-icon" class="text-5xl">🛒</span>
       </div>
       <div id="question-text" class="text-center text-lg md:text-xl text-gray-700 font-medium leading-relaxed"></div><!-- Product Display -->
       <div id="product-display" class="flex flex-wrap justify-center gap-3 mt-4"></div>
      </div><!-- Answer Options -->
      <div id="answer-options" class="grid grid-cols-2 gap-3 mt-6"></div><!-- Feedback -->
      <div id="feedback" class="hidden mt-4 p-4 rounded-2xl text-center font-bold text-lg"></div><!-- Next Button --> <button id="next-btn" onclick="nextQuestion()" class="hidden w-full mt-4 bg-gradient-to-r from-purple-500 to-indigo-600 text-white py-3 px-6 rounded-xl font-bold text-lg transition-all duration-300 hover:shadow-lg hover:scale-102"> ข้อถัดไป ➡️ </button>
     </div>
    </div><!-- Result Screen -->
    <div id="result-screen" class="hidden">
     <div class="bg-white rounded-3xl shadow-2xl p-6 md:p-8 text-center fade-in">
      <div id="result-icon" class="text-7xl mb-4">
       🏆
      </div>
      <h2 id="result-title" class="text-2xl font-bold text-purple-700 mb-2">ยอดเยี่ยม!</h2>
      <p id="result-message" class="text-gray-600 mb-4"></p>
      <div class="bg-gradient-to-r from-yellow-100 to-orange-100 rounded-2xl p-4 mb-6">
       <div class="text-4xl font-bold text-orange-500" id="final-score">
        0
       </div>
       <div class="text-gray-600">
        คะแนน
       </div>
      </div>
      <p id="encouragement" class="text-purple-600 font-medium mb-6">เก่งมาก! ทำต่อไปนะ</p><button onclick="backToMenu()" class="bg-gradient-to-r from-purple-500 to-indigo-600 text-white py-3 px-8 rounded-xl font-bold text-lg transition-all duration-300 hover:shadow-lg hover:scale-102"> 🏠 กลับหน้าหลัก </button>
     </div>
    </div>
   </main>
  </div>
  <script>
    // Default configuration
    const defaultConfig = {
      app_title: 'คณิตศาสตร์การเงิน ป.5',
      encouragement_text: 'เก่งมาก! ทำต่อไปนะ',
      primary_color: '#10b981',
      secondary_color: '#06b6d4',
      text_color: '#374151',
      accent_color: '#f59e0b',
      bg_color: '#ffffff'
    };

    let config = { ...defaultConfig };

    // Game state
    let gameState = {
      mode: '',
      score: 0,
      questionNum: 0,
      lives: 3,
      currentQuestion: null,
      questions: [],
      answered: false
    };

    // Products database
    const products = [
      { name: 'ดินสอ', emoji: '✏️', price: 5 },
      { name: 'ยางลบ', emoji: '🧽', price: 8 },
      { name: 'ไม้บรรทัด', emoji: '📏', price: 15 },
      { name: 'สมุด', emoji: '📓', price: 20 },
      { name: 'ปากกา', emoji: '🖊️', price: 12 },
      { name: 'กล่องดินสอ', emoji: '📦', price: 35 },
      { name: 'กระเป๋า', emoji: '🎒', price: 250 },
      { name: 'ขนมปัง', emoji: '🍞', price: 25 },
      { name: 'นม', emoji: '🥛', price: 15 },
      { name: 'น้ำผลไม้', emoji: '🧃', price: 18 },
      { name: 'ข้าวกล่อง', emoji: '🍱', price: 45 },
      { name: 'ไอศกรีม', emoji: '🍦', price: 20 },
      { name: 'ลูกบอล', emoji: '⚽', price: 150 },
      { name: 'หนังสือ', emoji: '📚', price: 120 },
      { name: 'ตุ๊กตา', emoji: '🧸', price: 199 }
    ];

    // Generate shopping question
    function generateShoppingQuestion() {
      const numItems = Math.floor(Math.random() * 3) + 2; // 2-4 items
      const selectedProducts = [];
      const usedIndices = new Set();
      
      while (selectedProducts.length < numItems) {
        const idx = Math.floor(Math.random() * products.length);
        if (!usedIndices.has(idx)) {
          usedIndices.add(idx);
          selectedProducts.push({ ...products[idx], quantity: Math.floor(Math.random() * 3) + 1 });
        }
      }

      const total = selectedProducts.reduce((sum, p) => sum + (p.price * p.quantity), 0);
      
      return {
        type: 'shopping',
        icon: '🛒',
        text: 'น้องซื้อของต่อไปนี้ ต้องจ่ายเงินทั้งหมดเท่าไร?',
        products: selectedProducts,
        answer: total,
        options: generateOptions(total)
      };
    }

    // Generate change question
    function generateChangeQuestion() {
      const product = products[Math.floor(Math.random() * products.length)];
      const quantity = Math.floor(Math.random() * 2) + 1;
      const totalPrice = product.price * quantity;
      
      // Generate payment amount (round up to nearest 10, 20, 50, 100, 500, 1000)
      const paymentOptions = [20, 50, 100, 500, 1000].filter(p => p >= totalPrice);
      const payment = paymentOptions[Math.floor(Math.random() * Math.min(3, paymentOptions.length))];
      const change = payment - totalPrice;

      return {
        type: 'change',
        icon: '💵',
        text: `น้องซื้อ${product.name} ${quantity} ชิ้น ราคาชิ้นละ ${product.price} บาท จ่ายเงิน ${payment} บาท จะได้เงินทอนเท่าไร?`,
        products: [{ ...product, quantity }],
        answer: change,
        options: generateOptions(change)
      };
    }

    // Generate discount question
    function generateDiscountQuestion() {
      const product = products.filter(p => p.price >= 50)[Math.floor(Math.random() * products.filter(p => p.price >= 50).length)] || products[products.length - 1];
      const discountPercent = [10, 20, 25, 50][Math.floor(Math.random() * 4)];
      const originalPrice = Math.round(product.price / 10) * 10 * (Math.floor(Math.random() * 3) + 1); // Make it a round number
      const discountAmount = (originalPrice * discountPercent) / 100;
      const finalPrice = originalPrice - discountAmount;

      return {
        type: 'discount',
        icon: '🏷️',
        text: `${product.name}ราคา ${originalPrice} บาท ลดราคา ${discountPercent}% จะต้องจ่ายเท่าไร?`,
        products: [{ ...product, quantity: 1, originalPrice }],
        answer: finalPrice,
        options: generateOptions(finalPrice)
      };
    }

    // Generate options
    function generateOptions(correctAnswer) {
      const options = [correctAnswer];
      const variations = [-20, -10, -5, 5, 10, 15, 20, 25];
      
      while (options.length < 4) {
        const variation = variations[Math.floor(Math.random() * variations.length)];
        const newOption = correctAnswer + variation;
        if (newOption > 0 && !options.includes(newOption)) {
          options.push(newOption);
        }
      }
      
      return options.sort(() => Math.random() - 0.5);
    }

    // Start game
    function startGame(mode) {
      gameState = {
        mode,
        score: 0,
        questionNum: 0,
        lives: 3,
        currentQuestion: null,
        questions: [],
        answered: false
      };

      updateUI();
      document.getElementById('menu-screen').classList.add('hidden');
      document.getElementById('game-screen').classList.remove('hidden');
      document.getElementById('game-screen').querySelector('div').classList.add('fade-in');
      
      nextQuestion();
    }

    // Next question
    function nextQuestion() {
      if (gameState.questionNum >= 10 || gameState.lives <= 0) {
        showResults();
        return;
      }

      gameState.questionNum++;
      gameState.answered = false;
      
      // Generate question based on mode
      let question;
      if (gameState.mode === 'mixed') {
        const types = ['shopping', 'change', 'discount'];
        const type = types[Math.floor(Math.random() * types.length)];
        question = type === 'shopping' ? generateShoppingQuestion() :
                   type === 'change' ? generateChangeQuestion() :
                   generateDiscountQuestion();
      } else if (gameState.mode === 'shopping') {
        question = generateShoppingQuestion();
      } else if (gameState.mode === 'change') {
        question = generateChangeQuestion();
      } else {
        question = generateDiscountQuestion();
      }

      gameState.currentQuestion = question;
      displayQuestion(question);
      updateUI();
    }

    // Display question
    function displayQuestion(q) {
      document.getElementById('question-icon').textContent = q.icon;
      document.getElementById('question-text').textContent = q.text;
      
      // Display products
      const productDisplay = document.getElementById('product-display');
      if (q.type === 'shopping') {
        productDisplay.innerHTML = q.products.map(p => `
          <div class="bg-gradient-to-br from-purple-50 to-indigo-50 rounded-xl p-3 text-center product-card transition-all duration-300">
            <div class="text-3xl mb-1">${p.emoji}</div>
            <div class="font-medium text-gray-700">${p.name}</div>
            <div class="text-purple-600 font-bold">${p.price} บาท × ${p.quantity}</div>
          </div>
        `).join('');
      } else {
        productDisplay.innerHTML = '';
      }

      // Display options
      const optionsContainer = document.getElementById('answer-options');
      optionsContainer.innerHTML = q.options.map((opt, idx) => `
        <button onclick="checkAnswer(${opt})" class="bg-gradient-to-r from-blue-400 to-purple-500 text-white py-4 px-6 rounded-xl font-bold text-xl transition-all duration-300 hover:shadow-lg btn-option">
          ${opt} บาท
        </button>
      `).join('');

      // Hide feedback and next button
      document.getElementById('feedback').classList.add('hidden');
      document.getElementById('next-btn').classList.add('hidden');
    }

    // Check answer
    function checkAnswer(selected) {
      if (gameState.answered) return;
      gameState.answered = true;

      const correct = selected === gameState.currentQuestion.answer;
      const feedback = document.getElementById('feedback');
      const buttons = document.querySelectorAll('#answer-options button');

      buttons.forEach(btn => {
        const value = parseInt(btn.textContent);
        if (value === gameState.currentQuestion.answer) {
          btn.classList.remove('from-blue-400', 'to-purple-500');
          btn.classList.add('from-green-400', 'to-green-600', 'celebrate');
        } else if (value === selected && !correct) {
          btn.classList.remove('from-blue-400', 'to-purple-500');
          btn.classList.add('from-red-400', 'to-red-600');
        }
        btn.disabled = true;
      });

      if (correct) {
        gameState.score += 10;
        feedback.textContent = '🎉 ถูกต้อง! เก่งมาก!';
        feedback.className = 'mt-4 p-4 rounded-2xl text-center font-bold text-lg bg-green-100 text-green-700';
      } else {
        gameState.lives--;
        feedback.textContent = `❌ ไม่ถูกต้อง คำตอบคือ ${gameState.currentQuestion.answer} บาท`;
        feedback.className = 'mt-4 p-4 rounded-2xl text-center font-bold text-lg bg-red-100 text-red-700';
      }

      feedback.classList.remove('hidden');
      document.getElementById('next-btn').classList.remove('hidden');
      updateUI();

      if (gameState.lives <= 0) {
        document.getElementById('next-btn').textContent = 'ดูผลคะแนน 📊';
      } else if (gameState.questionNum >= 10) {
        document.getElementById('next-btn').textContent = 'ดูผลคะแนน 📊';
      }
    }

    // Show results
    function showResults() {
      document.getElementById('game-screen').classList.add('hidden');
      document.getElementById('result-screen').classList.remove('hidden');
      document.getElementById('result-screen').querySelector('div').classList.add('fade-in');

      const finalScore = gameState.score;
      document.getElementById('final-score').textContent = finalScore;

      let icon, title, message;
      if (finalScore >= 80) {
        icon = '🏆';
        title = 'ยอดเยี่ยมมาก!';
        message = 'คุณเป็นนักคำนวณเงินตัวยง!';
      } else if (finalScore >= 50) {
        icon = '⭐';
        title = 'ดีมาก!';
        message = 'พัฒนาได้ดีเลย ลองอีกครั้งนะ!';
      } else {
        icon = '💪';
        title = 'พยายามต่อไป!';
        message = 'ฝึกฝนอีกนิด แล้วจะเก่งขึ้นแน่นอน!';
      }

      document.getElementById('result-icon').textContent = icon;
      document.getElementById('result-title').textContent = title;
      document.getElementById('result-message').textContent = message;
      document.getElementById('encouragement').textContent = config.encouragement_text || defaultConfig.encouragement_text;
    }

    // Back to menu
    function backToMenu() {
      document.getElementById('result-screen').classList.add('hidden');
      document.getElementById('game-screen').classList.add('hidden');
      document.getElementById('menu-screen').classList.remove('hidden');
      document.getElementById('menu-screen').classList.add('fade-in');
      
      // Reset state
      gameState = {
        mode: '',
        score: 0,
        questionNum: 0,
        lives: 3,
        currentQuestion: null,
        questions: [],
        answered: false
      };
      updateUI();
    }

    // Update UI
    function updateUI() {
      document.getElementById('score').textContent = gameState.score;
      document.getElementById('question-num').textContent = gameState.questionNum || 1;
      document.getElementById('lives').textContent = gameState.lives;
    }

    // Config change handler
    async function onConfigChange(cfg) {
      config = { ...defaultConfig, ...cfg };
      
      // Update title
      const titleEl = document.getElementById('main-title');
      if (titleEl) {
        titleEl.textContent = config.app_title || defaultConfig.app_title;
      }
      
      // Update encouragement text
      const encouragementEl = document.getElementById('encouragement');
      if (encouragementEl) {
        encouragementEl.textContent = config.encouragement_text || defaultConfig.encouragement_text;
      }

      // Apply colors
      const app = document.getElementById('app');
      if (app) {
        app.style.background = `linear-gradient(135deg, ${config.primary_color} 0%, ${config.secondary_color} 100%)`;
      }
    }

    // Map to capabilities
    function mapToCapabilities(cfg) {
      return {
        recolorables: [
          {
            get: () => cfg.primary_color || defaultConfig.primary_color,
            set: (value) => {
              cfg.primary_color = value;
              window.elementSdk.setConfig({ primary_color: value });
            }
          },
          {
            get: () => cfg.secondary_color || defaultConfig.secondary_color,
            set: (value) => {
              cfg.secondary_color = value;
              window.elementSdk.setConfig({ secondary_color: value });
            }
          },
          {
            get: () => cfg.accent_color || defaultConfig.accent_color,
            set: (value) => {
              cfg.accent_color = value;
              window.elementSdk.setConfig({ accent_color: value });
            }
          }
        ],
        borderables: [],
        fontEditable: undefined,
        fontSizeable: undefined
      };
    }

    // Map to edit panel values
    function mapToEditPanelValues(cfg) {
      return new Map([
        ['app_title', cfg.app_title || defaultConfig.app_title],
        ['encouragement_text', cfg.encouragement_text || defaultConfig.encouragement_text]
      ]);
    }

    // Initialize SDK
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
    }
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9c133d71c1314f5d',t:'MTc2ODk2MTA1Ny4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
