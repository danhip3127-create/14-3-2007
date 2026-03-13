<!DOCTYPE html>

<html lang="vi">

<head>

&#x20;   <meta charset="UTF-8">

&#x20;   <meta name="viewport" content="width=device-width, initial-scale=1.0">

&#x20;   <title>Happy Birthday Trụ!</title>

&#x20;   <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

&#x20;   <style>

&#x20;       @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700\&family=Nunito:wght@400;700;900\&display=swap');



&#x20;       body {

&#x20;           margin: 0; padding: 0;

&#x20;           background-color: #0d0d1a;

&#x20;           color: white;

&#x20;           font-family: 'Nunito', sans-serif;

&#x20;           overflow: hidden; /\* Vô hiệu hóa cuộn chuột để làm slide \*/

&#x20;       }



&#x20;       /\* --- CẤU TRÚC SLIDE --- \*/

&#x20;       .slide {

&#x20;           display: none; 

&#x20;           flex-direction: column;

&#x20;           justify-content: center;

&#x20;           align-items: center;

&#x20;           height: 100vh;

&#x20;           width: 100vw;

&#x20;           text-align: center;

&#x20;           padding: 20px;

&#x20;           box-sizing: border-box;

&#x20;           animation: fadeIn 0.8s ease-in-out;

&#x20;           position: absolute; 

&#x20;           top: 0; left: 0;

&#x20;       }

&#x20;       

&#x20;       .slide.active { display: flex; z-index: 10; }



&#x20;       @keyframes fadeIn { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: scale(1); } }



&#x20;       /\* --- NÚT BẤM CHUYỂN SLIDE --- \*/

&#x20;       .btn-next {

&#x20;           margin-top: 30px;

&#x20;           padding: 12px 30px;

&#x20;           font-size: 1.2rem;

&#x20;           font-weight: bold;

&#x20;           color: #fff;

&#x20;           background: linear-gradient(45deg, #ff00de, #3333ff);

&#x20;           border: none;

&#x20;           border-radius: 50px;

&#x20;           cursor: pointer;

&#x20;           box-shadow: 0 0 15px rgba(255, 0, 222, 0.5);

&#x20;           transition: transform 0.2s;

&#x20;           z-index: 50;

&#x20;       }

&#x20;       .btn-next:hover { transform: scale(1.1); box-shadow: 0 0 25px rgba(255, 0, 222, 0.8); }



&#x20;       /\* --- MÀN 1 \& 2: KHÓA VÀ MẬT KHẨU --- \*/

&#x20;       .lock-icon { font-size: 80px; cursor: pointer; animation: pulse 1.5s infinite; filter: drop-shadow(0 0 15px #0fa); }

&#x20;       .sys-msg { color: #0fa; margin-top: 20px; font-family: monospace; font-size: 1.2rem; }

&#x20;       .pass-container { background: #1a1a3a; padding: 40px; border-radius: 15px; border: 2px solid #0fa; box-shadow: 0 0 20px rgba(0, 255, 170, 0.4); }

&#x20;       .pass-input { font-size: 3rem; text-align: center; letter-spacing: 15px; width: 200px; background: transparent; color: white; border: none; border-bottom: 3px solid #0fa; outline: none; font-family: monospace; font-weight: bold; }

&#x20;       .hint { color: #ff99cc; font-style: italic; margin-top: 15px; font-size: 0.95rem;}

&#x20;       .shake { animation: shakeError 0.4s; border-color: red !important; box-shadow: 0 0 20px red !important; }

&#x20;       @keyframes shakeError { 0%, 100% { transform: translateX(0); } 25% { transform: translateX(-10px); } 50% { transform: translateX(10px); } 75% { transform: translateX(-10px); } }



&#x20;       /\* --- SLIDE NGÔN NGỮ (Trượt xuống) --- \*/

&#x20;       #slide-languages { background-color: #0d0d1a; overflow: hidden; justify-content: flex-start; padding-top: 50px;}

&#x20;       #language-list {

&#x20;           margin: 0; padding: 0; list-style: none; display: flex; flex-direction: column; align-items: center;

&#x20;           animation: slideDownList 18s linear infinite; 

&#x20;       }

&#x20;       #language-list li { font-size: 2rem; font-weight: bold; margin-bottom: 25px; color: #fff; text-shadow: 0 0 5px #ff00de, 0 0 15px #0fa; }

&#x20;       @keyframes slideDownList { from { transform: translateY(100vh); } to { transform: translateY(-100%); } }



&#x20;       /\* --- SLIDE 1: CHỈ TEXT --- \*/

&#x20;       .neon-text { font-family: 'Dancing Script', cursive; font-size: 4.5rem; color: #fff; text-shadow: 0 0 10px #ff00de, 0 0 20px #ff00de, 0 0 40px #ff00de; margin-bottom: 20px; }

&#x20;       .wish-text { font-size: 1.4rem; line-height: 1.8; max-width: 800px; color: #e0e0e0; }

&#x20;       .highlight { color: #0fa; font-weight: bold; }



&#x20;       /\* --- SLIDE 2: ALBUM HÌNH ẢNH --- \*/

&#x20;       .image-grid { 

&#x20;           display: flex; flex-wrap: wrap; gap: 15px; justify-content: center; 

&#x20;           margin-bottom: 20px; max-width: 900px;

&#x20;       }

&#x20;       .image-grid img { 

&#x20;           width: 260px; height: 180px; object-fit: cover; border-radius: 8px; 

&#x20;           border: 4px solid #fff; box-shadow: 0 8px 15px rgba(0,0,0,0.6); 

&#x20;           transition: transform 0.3s;

&#x20;       }

&#x20;       /\* Làm các ảnh nghiêng ngẫu nhiên cho tự nhiên \*/

&#x20;       .image-grid img:nth-child(1) { transform: rotate(-3deg); }

&#x20;       .image-grid img:nth-child(2) { transform: rotate(2deg); }

&#x20;       .image-grid img:nth-child(3) { transform: rotate(-1deg); }

&#x20;       .image-grid img:nth-child(4) { transform: rotate(4deg); }

&#x20;       .image-grid img:nth-child(5) { transform: rotate(-2deg); }

&#x20;       .image-grid img:nth-child(6) { transform: rotate(1deg); }

&#x20;       

&#x20;       .image-grid img:hover { transform: scale(1.2) rotate(0deg); z-index: 20; box-shadow: 0 15px 30px #0fa; }

&#x20;       .gratitude-text { font-size: 1.2rem; line-height: 1.6; max-width: 800px; font-style: italic; color: #ffdd99; margin-top: 10px; }



&#x20;       /\* --- SLIDE 3: VIDEO --- \*/

&#x20;       .video-container { margin-bottom: 20px; border-radius: 15px; overflow: hidden; border: 3px solid #0fa; box-shadow: 0 0 30px rgba(0, 255, 170, 0.4); }

&#x20;       .video-container video { width: 700px; max-width: 90vw; height: auto; display: block; }

&#x20;       .love-text { font-size: 1.3rem; line-height: 1.6; max-width: 800px; color: #ff99cc; font-weight: bold; }



&#x20;       /\* --- SLIDE CUỐI: KHÉP RÈM --- \*/

&#x20;       #slide-curtain { background: #000; overflow: hidden; display: none; }

&#x20;       #curtain-top, #curtain-bottom {

&#x20;           position: absolute; left: 0; width: 100vw; height: 50vh; background: #660000; /\* Màu đỏ đô sang trọng \*/

&#x20;           box-shadow: 0 0 50px rgba(0,0,0,0.9); z-index: 20;

&#x20;           transition: transform 1.5s ease-out;

&#x20;       }

&#x20;       #curtain-top { top: -50vh; border-bottom: 5px solid #d4af37; }

&#x20;       #curtain-bottom { bottom: -50vh; border-top: 5px solid #d4af37; }

&#x20;       

&#x20;       #slide-curtain.closed #curtain-top { transform: translateY(50vh); }

&#x20;       #slide-curtain.closed #curtain-bottom { transform: translateY(-50vh); }



&#x20;       #final-wishes { z-index: 25; text-align: center; color: #fff; position: relative; opacity: 0; transition: opacity 1s 1.5s; max-width: 800px; }

&#x20;       #slide-curtain.closed #final-wishes { opacity: 1; }



&#x20;       .final-title { font-family: 'Dancing Script', cursive; font-size: 5rem; text-shadow: 0 0 10px #0fa, 0 0 30px #0fa; color: #fff; margin-bottom: 20px; }

&#x20;       .final-msg { font-size: 1.6rem; font-weight: bold; line-height: 1.8; color: #ffdd99; }

&#x20;       .highlight-wishes { color: #0fa; font-weight: bold; text-transform: uppercase; font-size: 2rem;}



&#x20;       @keyframes pulse { 0% { transform: scale(1); } 50% { transform: scale(1.1); } 100% { transform: scale(1); } }

&#x20;   </style>

</head>

<body>



&#x20;   <div id="slide-lock" class="slide active">

&#x20;       <div class="lock-icon" onclick="goToSlide('slide-pass')">📦</div>

&#x20;       <p class="sys-msg">Hệ thống an ninh phát hiện một kho tàng vô giá!<br>Nhấn vào Hộp Ký Ức để nhập mã xác minh...</p>

&#x20;   </div>



&#x20;   <div id="slide-pass" class="slide">

&#x20;       <div class="pass-container" id="pass-box">

&#x20;           <h2 style="margin-top:0;">Xác nhận danh tính</h2>

&#x20;           <input type="password" id="pass-input" class="pass-input" maxlength="4" placeholder="••••" autocomplete="off">

&#x20;           <p class="hint">(Gợi ý: Mật khẩu 4 số, ngày mà Trụ đăng nhập server Việt Nam - định dạng DDMM)</p>

&#x20;       </div>

&#x20;   </div>



&#x20;   <div id="slide-languages" class="slide">

&#x20;       <ul id="language-list">

&#x20;           <li>Happy Birthday</li>

&#x20;           <li>Joyeux anniversaire</li>

&#x20;           <li>¡Feliz cumpleaños!</li>

&#x20;           <li>Buon compleanno!</li>

&#x20;           <li>Alles Gute zum Geburtstag!</li>

&#x20;           <li>Feliz aniversário!</li>

&#x20;           <li>С днем рождения! (S dnem rozhdeniya!)</li>

&#x20;           <li>祝你生日快乐 (Zhù nǐ shēngrì kuàilè)</li>

&#x20;           <li>祝你生日快樂 (Zhù nǐ shēngrì kuàilè)</li>

&#x20;           <li>Fijne verjaardag!</li>

&#x20;           <li>생일 축하해 (Saeng-il chuk-ha-hae)</li>

&#x20;           <li>יום הולדת שמח (Yom Huledet Same’ach)</li>

&#x20;           <li>عيد ميلاد سعيد (Eid milad sa’id)</li>

&#x20;           <li>जन्मदिन मुबारक (Janmadin mubarak)</li>

&#x20;           <li>Doğum günün kutlu olsun!</li>

&#x20;           <li>Χρόνια Πολλά (Chronia Polla)</li>

&#x20;           <li>Tillykke med fødselsdagen!</li>

&#x20;           <li>สุขสันต์วันเกิด (Suk-san wan-goet)</li>

&#x20;           <li>Wszystkiego najlepszego z okazji urodzin!</li>

&#x20;       </ul>

&#x20;       <button class="btn-next" style="position: absolute; bottom: 40px;" onclick="goToSlide('slide-1')">Bắt đầu Trải nghiệm ➡️</button>

&#x20;   </div>



&#x20;   <div id="slide-1" class="slide">

&#x20;       <h1 class="neon-text">Chúc Mừng Sinh Nhật Trụ! 🎉</h1>

&#x20;       <p class="wish-text">

&#x20;           Tuổi mới chúc Trụ luôn giữ vững phong độ, làm việc gì cũng đạt được sự cân bằng hoàn hảo giữa <span class="highlight">'hiệu năng'</span> (efficiency) và <span class="highlight">'hiệu quả'</span> (effectiveness) nhé. <br><br>

&#x20;           Chúc Trụ gặp thật nhiều may mắn trong tuổi mới! Chúc mọi kế hoạch đều thành công tốt đẹp! Chúc tuổi mới thật rực rỡ và vững vàng, học đỉnh và mãi là homies xịn sò! <span class="highlight">Trụ</span> chúc <span class="highlight">Trụ</span> một tuổi mới vẹn tròn!

&#x20;       </p>

&#x20;       <button class="btn-next" onclick="goToSlide('slide-2')">Xem khoảnh khắc 2 ➡️</button>

&#x20;   </div>



&#x20;   <div id="slide-2" class="slide">

&#x20;       <div class="image-grid">

&#x20;           <img src="5fead8d6-78e1-4dc7-8a07-557dce393f4a.jpg" alt="Ảnh 1">

&#x20;           <img src="gen-h-z7617989530019\_c65e4895db47af093719fe35a065cba8.jpg" alt="Ảnh 2">

&#x20;           <img src="gen-h-z7618053858685\_a35a3668ce709ef01fcf0a71e7634bfb.jpg" alt="Ảnh 3">

&#x20;           <img src="gen-h-z7618053859525\_b9d4c41bfc703331820898dba0d8caf6.jpg" alt="Ảnh 4">

&#x20;           <img src="gen-h-z7618053866735\_f9bc03d7cdc7e6e7727667b8967716f1.jpg" alt="Ảnh 5">

&#x20;           <img src="gen-h-z7618053867056\_d967bb2afa9d39f0e86bd538b1eb09ef.jpg" alt="Ảnh 6">

&#x20;       </div>

&#x20;       <p class="gratitude-text">

&#x20;           "Tri ân những tháng ngày cắp sách lên giảng đường. Đi học thì ít mà tấu hài, tụ tập nói chuyện trên trời dưới đất thì nhiều. Cảm ơn Trụ vì đã luôn là một người anh em chí cốt, sẵn sàng lắng nghe và cùng tụi này tạo nên một thời thanh xuân rực rỡ và đáng nhớ nhất."

&#x20;       </p>

&#x20;       <button class="btn-next" onclick="goToSlide('slide-3')">Xem khoảnh khắc 3 ➡️</button>

&#x20;   </div>



&#x20;   <div id="slide-3" class="slide">

&#x20;       <div class="video-container">

&#x20;           <video id="vid-moment" src="2026-01-08-123727-2064938978\_bdpaxuGE\_3dd1bdd20ab30d64737a2f370512aa20b68dcd9c.mp4" loop autoplay muted playsinline controls></video>

&#x20;       </div>

&#x20;       <p class="love-text">

&#x20;           "Những lúc gác lại bài vở để hóa thân thành 'gánh xiếc trung ương' đi quậy phá cùng nhau. Dù lầy lội, vô tri nhưng lại là những kỷ niệm vô giá. Yêu thương lắm cái đội hình bất ổn này! Chúc Trụ tuổi mới có thêm hàng vạn chuyến phiêu lưu và những nụ cười bất tận bên homies nhé!"

&#x20;       </p>

&#x20;       <button class="btn-next" onclick="goToSlide('slide-curtain')">Kết thúc trải nghiệm... 🎁</button>

&#x20;   </div>



&#x20;   <div id="slide-curtain" class="slide">

&#x20;       <div id="curtain-top"></div>

&#x20;       <div id="curtain-bottom"></div>

&#x20;       <div id="final-wishes">

&#x20;           <h1 class="final-title">CHÚC MỪNG SINH NHẬT!</h1>

&#x20;           <p class="final-msg">Chúc <span class="highlight-wishes">TRỤ</span> gặp nhiều may mắn trong tuổi mới!</p>

&#x20;           <p class="final-msg" style="font-size: 1.3rem; margin-top: 15px;">Chúc tuổi mới thật rực rỡ và vững vàng, học đỉnh và mãi là homies xịn sò! <br>Trụ chúc Trụ một tuổi mới vẹn tròn!</p>

&#x20;       </div>

&#x20;   </div>



&#x20;   <script>

&#x20;       function goToSlide(slideId) {

&#x20;           // Dừng video nếu đang rời khỏi slide 3

&#x20;           if(slideId !== 'slide-3') {

&#x20;               const vid = document.getElementById('vid-moment');

&#x20;               if(vid) vid.pause();

&#x20;           }



&#x20;           const slides = document.querySelectorAll('.slide');

&#x20;           slides.forEach(slide => slide.classList.remove('active'));

&#x20;           

&#x20;           const nextSlide = document.getElementById(slideId);

&#x20;           nextSlide.classList.add('active');



&#x20;           // Ẩn rèm nếu quay lại từ đầu

&#x20;           if(slideId === 'slide-languages') {

&#x20;               document.getElementById('slide-curtain').style.display = 'none';

&#x20;           }



&#x20;           // Slide 1 -> Bắn pháo hoa

&#x20;           if(slideId === 'slide-1') {

&#x20;               shootConfetti();

&#x20;           }



&#x20;           // Slide 3 -> Tự động phát video

&#x20;           if(slideId === 'slide-3') {

&#x20;               document.getElementById('vid-moment').play();

&#x20;           }



&#x20;           // Slide cuối -> Gọi hiệu ứng đóng rèm

&#x20;           if(slideId === 'slide-curtain') {

&#x20;               nextSlide.style.display = 'block';

&#x20;               setTimeout(() => {

&#x20;                   nextSlide.classList.add('closed');

&#x20;                   // Bắn thêm đợt pháo hoa cuối cùng cho hoành tráng

&#x20;                   setTimeout(shootConfetti, 1500); 

&#x20;               }, 100);

&#x20;           } else {

&#x20;               const curtain = document.getElementById('slide-curtain');

&#x20;               curtain.classList.remove('closed');

&#x20;               curtain.style.display = 'none';

&#x20;           }

&#x20;       }



&#x20;       // Xử lý Mật khẩu

&#x20;       document.getElementById('pass-input').addEventListener('keyup', function(e) {

&#x20;           if (this.value.length === 4) {

&#x20;               if (this.value === '1403') {

&#x20;                   // Pass đúng

&#x20;                   var passBox = document.getElementById('pass-box');

&#x20;                   passBox.style.borderColor = '#0fa';

&#x20;                   setTimeout(() => {

&#x20;                       goToSlide('slide-languages');

&#x20;                   }, 500);

&#x20;               } else {

&#x20;                   // Pass sai

&#x20;                   var passBox = document.getElementById('pass-box');

&#x20;                   passBox.classList.add('shake');

&#x20;                   setTimeout(() => {

&#x20;                       alert("Cảnh báo! Sai pass! Ủa alo Trụ? Quên luôn ngày đăng nhập server Việt Nam của mình rồi hả? Nhập lại lẹ lên!");

&#x20;                       passBox.classList.remove('shake');

&#x20;                       this.value = '';

&#x20;                   }, 400);

&#x20;               }

&#x20;           }

&#x20;       });



&#x20;       // Hàm bắn pháo hoa

&#x20;       function shootConfetti() {

&#x20;           var duration = 4 \* 1000;

&#x20;           var animationEnd = Date.now() + duration;

&#x20;           var defaults = { startVelocity: 30, spread: 360, ticks: 60, zIndex: 100 };

&#x20;           function randomInRange(min, max) { return Math.random() \* (max - min) + min; }

&#x20;           var interval = setInterval(function() {

&#x20;               var timeLeft = animationEnd - Date.now();

&#x20;               if (timeLeft <= 0) return clearInterval(interval);

&#x20;               var particleCount = 50 \* (timeLeft / duration);

&#x20;               confetti(Object.assign({}, defaults, { particleCount, origin: { x: randomInRange(0.1, 0.3), y: Math.random() - 0.2 } }));

&#x20;               confetti(Object.assign({}, defaults, { particleCount, origin: { x: randomInRange(0.7, 0.9), y: Math.random() - 0.2 } }));

&#x20;           }, 250);

&#x20;       }

&#x20;   </script>

</body>

</html>

