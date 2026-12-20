# BIRTHDAYSAVA
<!DOCTYPE html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Маленькая вселенная для лучшего мальчика на свете!! ♡</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0; font-family: Georgia, "Times New Roman", serif;
  color: #49352B; background: #E7F0F4; overflow-x: hidden;
}
header {
  min-height: 100vh; display: flex; flex-direction: column;
  justify-content: center; align-items: center; text-align: center;
  padding: 35px 20px; position: relative;
  background:
  linear-gradient(rgba(0,0,0,0.38), rgba(0,0,0,0.45)),
  url("background.jpg") center / cover no-repeat;
}

h1 { font-size: clamp(2.4rem, 8vw, 4.5rem); margin: 12px 0; color: #405361; }
h1 { font-size: clamp(2.4rem, 8vw, 4.5rem); margin: 12px 0; color: #FFFF; }
h2 { color: #F1F4F5; font-weight: normal; }
p { line-height: 1.8; }
.subtitle {
    font-size: 1.7rem;
    max-width: 850px;
    line-height: 1.8;
}
.eyebrow { letter-spacing: 4px; font: 12px Arial,sans-serif; color: #8097B7; }
button {
  border: 1px solid #E1FDFE; background: #fff; color: #8098B6;
  padding: 12px 19px; border-radius: 24px; cursor: pointer;
  font-size: 15px; margin: 6px; transition: .3.2s;
}
button:hover { background: #C5E1F0; transform: translateY(-2px); }
.primary { background: #E1FDFE; color: #02122F; border-color: #29242F; }
section { max-width: 850px; margin: auto; padding: 65px 20px; text-align: center; }
.panel {
  background: white; border: 1px solid #E8E1D7; border-radius: 18px;
  padding: 22px; margin: 16px auto; max-width: 650px;
  box-shadow: 0 8px 25px rgba(143,92,119,.07);
}
.hidden { display: none; }
.message { color: #29242Fd; font-size: 1.6rem; line-height: 1.8; min-height: 28px; }
.grid { display: flex; flex-wrap: wrap; justify-content: center; gap: 14px; }
.photo {
  width: 220px; min-height: 180px; border-radius: 14px;
  border: 1px dashed #d8a9bf; background: #fff7fa;
  display: flex; align-items: center; justify-content: center;
  overflow: hidden; padding: 8px;
}
.photo img { width: 100%; height: 210px; object-fit: cover; border-radius: 10px; }
.letter { text-align: left; white-space: pre-line; }
footer { text-align: center; padding: 35px 15px; color: #b17e99; }
.heart {
  position: fixed; bottom: -30px; pointer-events: none; z-index: 5;
  color: #d99bb7; animation: floatUp 6s linear forwards;
}
@keyframes floatUp {
  from { transform: translateY(0) rotate(0deg); opacity: .9; }
  to { transform: translateY(-110vh) rotate(35deg); opacity: 0; }
}
a { color: #405361; }
</style>
</head>
<body>

<header>
  <div class="eyebrow">A LITTLE WORLD MADE FOR YOU</div>
  <h1>котя привее:3</h1>
  <p class="subtitle"> у меня есть небольшой подарок.<br>здесь спрятано несколько маленьких сюрпризов!!</p>
  <button class="primary" onclick="document.getElementById('secrets').scrollIntoView({behavior:'smooth'})">начать♡</button>
  <p>♡　𝐒 + 𝐀　♡</p>
</header>

<section id="secrets">
  <div class="eyebrow">01 — LITTLE SECRETS</div>
  <h2>немношка секретикав</h2>
  <p>нажимай на кнопочке. у каждой есть послание для именниника.</p>
  <div class="panel">
    <button onclick="showMessage('ты поднимаешь мое настроение лишь одним сообщением♡')">Секретик 1</button>
    <button onclick="showMessage('я очень люблю твой голосс. особенно когда ты сонный:3 ♡')">Секретик 2</button>
    <button onclick="showMessage('я надеюсь, что сегодня ты почувствуешь себя самым любимым именинником!!')">Секретик 3</button>
    <button onclick="showMessage('спасиба, што ты есть в моей жизни. это действительно много для меня значит☆')">Секретик 4</button>
    <p id="secretMessage" class="message">знай што я навсегда очарована таким невероятно милым, красивым, добрым, спокойным и нежным мальчиком как тии!!..</p>
  </div>
</section>

<section id="memories">
  <div class="eyebrow">02 — OUR LITTLE MOMENTS</div>
  <h2>немношка твоих фоточек которые я обожааю</h2>
  
<div class="grid">

  <div class="photo">
    <img src="photo1.jpg" alt="Наше фото">
    <div class="caption"></div>
  </div>

  <div class="photo">
    <img src="photo2.jpg" alt="Наше фото">
    <div class="caption"></div>
  </div>

  <div class="photo">
    <img src="photo3.jpg" alt="Наше фото">
    <div class="caption"></div>
  </div>

</div>

   <p class="subtitle" style="text-align: center; width: 100%;">☆ ☆ ☆ ты самый самый красивый ☆ ☆ ☆</p>
</section>

<section id="letter">
  <div class="eyebrow">03 — A LETTER FOR YOU</div>
  <h2>письмо, которое я хочу тебе оставить</h2>
  <button class="primary" onclick="document.getElementById('letterText').classList.toggle('hidden');this.innerText=this.innerText.indexOf('прочитать')>=0?'Спрятать письмо':'Открыть письмо ♡'">Открыть письмо ♡</button>
  <div id="letterText" class="panel letter hidden">
        <p>
  С днём рождения, любовь моя!! ♡
  В этот день, 17 лет назад появился ты — чудесный мальчик, а сейчас тебе уже 17, ты уже такооой взрослый. Проведи этот день отлично со своими близкими.
  Я хочу, чтобы ты знал: ты самое прекрасное и любимое, что есть у меня, и твоё появление в моей жизни — лучшее событие в моей жизни.
  Желаю тебе всего самого наилучшего, оставаться таким милым и красивым мальчиком. Не забывай думать о себе, ведь твоё состояние должно быть важнее всего :3
  <br><br>
  Я люблю тебя до луны и обратно, мой котёнок ♡
        </p>
    <p><em>ты мой самый самый лучший</em></p>
  </div>
</section>

<section id="surprise">
  <div class="eyebrow">04 — ONE LAST THING</div>
  <h2>И напоследок...</h2>
  <p>Кажется, здесь осталось ещё кое-что.</p>
  <button class="primary" onclick="document.getElementById('finalMessage').classList.toggle('hidden'); burstHearts();">Нажми, если готов ♡</button>
  <div id="finalMessage" class="panel hidden">
    <h2>мій улюбленний хлопчик:3 ♡</h2>
    <p>с днём рождения, савушка!! я очень тебя ценю</p>
  </div>
</section>

<footer>Сделано с любовью ♡ специально для Савы</footer>

<script>
function showMessage(text) {
  document.getElementById('secretMessage').innerHTML = text;
  burstHearts();
}
function burstHearts() {
  var symbols = ['♡','♥','✧','❤'];
  for (var i = 0; i < 12; i++) {
    var heart = document.createElement('span');
    heart.className = 'heart';
    heart.innerHTML = symbols[Math.floor(Math.random() * symbols.length)];
    heart.style.left = Math.random() * 100 + '%';
    heart.style.fontSize = (16 + Math.random() * 22) + 'px';
    heart.style.animationDuration = (4 + Math.random() * 3) + 's';
    document.body.appendChild
<!DOCTYPE html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Маленькая вселенная для лучшего мальчика на свете!! ♡</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0; font-family: Georgia, "Times New Roman", serif;
  color: #49352B; background: #E7F0F4; overflow-x: hidden;
}
header {
  min-height: 100vh; display: flex; flex-direction: column;
  justify-content: center; align-items: center; text-align: center;
  padding: 35px 20px; position: relative;
  background:
  linear-gradient(rgba(0,0,0,0.38), rgba(0,0,0,0.45)),
  url("background.jpg") center / cover no-repeat;
}

h1 { font-size: clamp(2.4rem, 8vw, 4.5rem); margin: 12px 0; color: #405361; }
h1 { font-size: clamp(2.4rem, 8vw, 4.5rem); margin: 12px 0; color: #FFFF; }
h2 { color: #F1F4F5; font-weight: normal; }
p { line-height: 1.8; }
.subtitle {
    font-size: 1.7rem;
    max-width: 850px;
    line-height: 1.8;
}
.eyebrow { letter-spacing: 4px; font: 12px Arial,sans-serif; color: #8097B7; }
button {
  border: 1px solid #E1FDFE; background: #fff; color: #8098B6;
  padding: 12px 19px; border-radius: 24px; cursor: pointer;
  font-size: 15px; margin: 6px; transition: .3.2s;
}
button:hover { background: #C5E1F0; transform: translateY(-2px); }
.primary { background: #E1FDFE; color: #02122F; border-color: #29242F; }
section { max-width: 850px; margin: auto; padding: 65px 20px; text-align: center; }
.panel {
  background: white; border: 1px solid #E8E1D7; border-radius: 18px;
  padding: 22px; margin: 16px auto; max-width: 650px;
  box-shadow: 0 8px 25px rgba(143,92,119,.07);
}
.hidden { display: none; }
.message { color: #29242Fd; font-size: 1.6rem; line-height: 1.8; min-height: 28px; }
.grid { display: flex; flex-wrap: wrap; justify-content: center; gap: 14px; }
.photo {
  width: 220px; min-height: 180px; border-radius: 14px;
  border: 1px dashed #d8a9bf; background: #fff7fa;
  display: flex; align-items: center; justify-content: center;
  overflow: hidden; padding: 8px;
}
.photo img { width: 100%; height: 210px; object-fit: cover; border-radius: 10px; }
.letter { text-align: left; white-space: pre-line; }
footer { text-align: center; padding: 35px 15px; color: #b17e99; }
.heart {
  position: fixed; bottom: -30px; pointer-events: none; z-index: 5;
  color: #d99bb7; animation: floatUp 6s linear forwards;
}
@keyframes floatUp {
  from { transform: translateY(0) rotate(0deg); opacity: .9; }
  to { transform: translateY(-110vh) rotate(35deg); opacity: 0; }
}
a { color: #405361; }
</style>
</head>
<body>

<header>
  <div class="eyebrow">A LITTLE WORLD MADE FOR YOU</div>
  <h1>котя привее:3</h1>
  <p class="subtitle"> у меня есть небольшой подарок.<br>здесь спрятано несколько маленьких сюрпризов!!</p>
  <button class="primary" onclick="document.getElementById('secrets').scrollIntoView({behavior:'smooth'})">начать♡</button>
  <p>♡　𝐒 + 𝐀　♡</p>
</header>

<section id="secrets">
  <div class="eyebrow">01 — LITTLE SECRETS</div>
  <h2>немношка секретикав</h2>
  <p>нажимай на кнопочке. у каждой есть послание для именниника.</p>
  <div class="panel">
    <button onclick="showMessage('ты поднимаешь мое настроение лишь одним сообщением♡')">Секретик 1</button>
    <button onclick="showMessage('я очень люблю твой голосс. особенно когда ты сонный:3 ♡')">Секретик 2</button>
    <button onclick="showMessage('я надеюсь, что сегодня ты почувствуешь себя самым любимым именинником!!')">Секретик 3</button>
    <button onclick="showMessage('спасиба, што ты есть в моей жизни. это действительно много для меня значит☆')">Секретик 4</button>
    <p id="secretMessage" class="message">знай што я навсегда очарована таким невероятно милым, красивым, добрым, спокойным и нежным мальчиком как тии!!..</p>
  </div>
</section>

<section id="memories">
  <div class="eyebrow">02 — OUR LITTLE MOMENTS</div>
  <h2>немношка твоих фоточек которые я обожааю</h2>
  
<div class="grid">

  <div class="photo">
    <img src="photo1.jpg" alt="Наше фото">
    <div class="caption"></div>
  </div>

  <div class="photo">
    <img src="photo2.jpg" alt="Наше фото">
    <div class="caption"></div>
  </div>

  <div class="photo">
    <img src="photo3.jpg" alt="Наше фото">
    <div class="caption"></div>
  </div>

</div>

   <p class="subtitle" style="text-align: center; width: 100%;">☆ ☆ ☆ ты самый самый красивый ☆ ☆ ☆</p>
</section>

<section id="letter">
  <div class="eyebrow">03 — A LETTER FOR YOU</div>
  <h2>письмо, которое я хочу тебе оставить</h2>
  <button class="primary" onclick="document.getElementById('letterText').classList.toggle('hidden');this.innerText=this.innerText.indexOf('прочитать')>=0?'Спрятать письмо':'Открыть письмо ♡'">Открыть письмо ♡</button>
  <div id="letterText" class="panel letter hidden">
        <p>
  С днём рождения, любовь моя!! ♡
  В этот день, 17 лет назад появился ты — чудесный мальчик, а сейчас тебе уже 17, ты уже такооой взрослый. Проведи этот день отлично со своими близкими.
  Я хочу, чтобы ты знал: ты самое прекрасное и любимое, что есть у меня, и твоё появление в моей жизни — лучшее событие в моей жизни.
  Желаю тебе всего самого наилучшего, оставаться таким милым и красивым мальчиком. Не забывай думать о себе, ведь твоё состояние должно быть важнее всего :3
  <br><br>
  Я люблю тебя до луны и обратно, мой котёнок ♡
        </p>
    <p><em>ты мой самый самый лучший</em></p>
  </div>
</section>

<section id="surprise">
  <div class="eyebrow">04 — ONE LAST THING</div>
  <h2>И напоследок...</h2>
  <p>Кажется, здесь осталось ещё кое-что.</p>
  <button class="primary" onclick="document.getElementById('finalMessage').classList.toggle('hidden'); burstHearts();">Нажми, если готов ♡</button>
  <div id="finalMessage" class="panel hidden">
    <h2>мій улюбленний хлопчик:3 ♡</h2>
    <p>с днём рождения, савушка!! я очень тебя ценю</p>
  </div>
</section>

<footer>Сделано с любовью ♡ специально для Савы</footer>

<script>
function showMessage(text) {
  document.getElementById('secretMessage').innerHTML = text;
  burstHearts();
}
function burstHearts() {
  var symbols = ['♡','♥','✧','❤'];
  for (var i = 0; i < 12; i++) {
    var heart = document.createElement('span');
    heart.className = 'heart';
    heart.innerHTML = symbols[Math.floor(Math.random() * symbols.length)];
    heart.style.left = Math.random() * 100 + '%';
    heart.style.fontSize = (16 + Math.random() * 22) + 'px';
    heart.style.animationDuration = (4 + Math.random() * 3) + 's';
    document.body.appendChild
(heart);
    setTimeout((function(el){ return function(){ if(el.parentNode) el.parentNode.removeChild(el); }; })(heart), 7500);
  }
}
</script>
</body>
</html>(heart);
    setTimeout((function(el){ return function(){ if(el.parentNode) el.parentNode.removeChild(el); }; })(heart), 7500);
  }
}
</script>
</body>
</html>