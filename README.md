
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Для тебя ❤️</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  padding: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg,#ffe1ed,#fff1f6,#ffc9df);
  font-family: Georgia,serif;
  color: #85445f;
  overflow-x: hidden;
}

.card {
  width: 100%;
  max-width: 440px;
  padding: 30px 23px;
  border-radius: 27px;
  background: rgba(255,255,255,.92);
  box-shadow: 0 10px 40px #d76b9633;
  text-align: center;
  animation: appear .5s ease;
  position: relative;
  z-index: 1;
}

@keyframes appear {
  from {opacity:0; transform:translateY(12px)}
  to {opacity:1; transform:translateY(0)}
}

.flowers {
  font-size:27px;
  margin-bottom:15px;
}

h1 {color:#dc6795;font-size:27px}
h2 {color:#df6c98;font-size:23px}
p {line-height:1.7}

button {
  width:100%;
  border:0;
  border-radius:17px;
  padding:15px;
  margin-top:12px;
  background:#ed8bb0;
  color:white;
  font-size:16px;
  font-weight:bold;
  cursor:pointer;
  transition: transform .2s, background .2s;
}

button:active {transform:scale(.97)}

.answer {
  background:#fff0f5;
  color:#a54c72;
  border:2px solid #f8d3e1;
  font-weight:normal;
}

.answer.chosen {
  background:#e982a8;
  color:white;
  border-color:#e982a8;
}

.progress {
  height:8px;
  background:#f9dce7;
  border-radius:20px;
  overflow:hidden;
  margin:18px 0;
}

#bar {
  height:100%;
  width:0%;
  background:#e779a2;
  transition:.3s;
}

.counter {
  font-size:13px;
  color:#bd7b96;
}

.hidden {display:none}

.letter {
  background:#fff5f8;
  border:1px solid #f8d8e5;
  padding:20px;
  border-radius:20px;
  text-align:left;
  line-height:1.85;
}

.letter h2 {text-align:center}

.letter p {
  margin: 0 0 16px;
}

.letter .signature {
  text-align:center;
  color:#d75d8d;
  font-weight:bold;
  font-size:20px;
  margin-top:20px;
}

.heart {
  font-size:43px;
  animation: heartbeat 1s infinite;
}

@keyframes heartbeat {
  50% {transform:scale(1.18)}
}

/* ЛЕТАЮЩИЕ СЕРДЕЧКИ ❤️ */

.floating-heart {
  position: fixed;
  bottom: -50px;
  left: 0;
  color: #ff6b9d;
  pointer-events: none;
  z-index: 5;
  opacity: 0;
  user-select: none;
  animation: floatHeart linear forwards;
  will-change: transform, opacity;
}

@keyframes floatHeart {
  0% {
    transform: translate3d(0,0,0) rotate(0deg) scale(.7);
    opacity: 0;
  }

  15% {
    opacity: .8;
  }

  50% {
    transform: translate3d(35px,-50vh,0) rotate(25deg) scale(1.1);
    opacity: .85;
  }

  100% {
    transform: translate3d(-25px,-115vh,0) rotate(-25deg) scale(.8);
    opacity: 0;
  }
}

/* Маленькие сердечки возле текста */

.text-heart {
  display: inline-block;
  color: #ed83a9;
  animation: tinyHeart 2s ease-in-out infinite;
  pointer-events: none;
}

@keyframes tinyHeart {
  0%,100% {transform:translateY(0) scale(1)}
  50% {transform:translateY(-5px) scale(1.2)}
}

@media (prefers-reduced-motion: reduce) {
  .floating-heart,
  .text-heart,
  .heart {
    animation-duration: 0.01ms;
    animation-iteration-count: 1;
  }
}
</style>
</head>

<body>

<div class="card">

<div id="start">
  <div class="flowers">💕 🌷 💕</div>
  <h1>У меня для тебя сюрприз</h1>
  <p>Я приготовил кое-что особенное.</p>
  <p>Но сначала пройди маленький квест ❤️</p>
  <div class="heart">💗</div>
  <h2>Готова солнышко🩷?</h2>
  <button onclick="startQuiz()">Начать ✨</button>
</div>

<div id="quiz" class="hidden">
  <div class="flowers">🌷 ❤️ 🌷</div>
  <div class="counter" id="counter"></div>
  <div class="progress"><div id="bar"></div></div>
  <h2 id="question"></h2>
  <div id="answers"></div>
  <button onclick="nextQuestion()">Далее 💗</button>
</div>

<div id="finish" class="hidden">
  <div class="heart">💌</div>
  <h1>Ты прошла квест!</h1>
  <p>Умничка, моя любимая ❤️</p>
  <p>А теперь самое главное...</p>
  <button onclick="openLetter()">Открыть письмо ❤️</button>
</div>

<div id="letter" class="hidden">
  <div class="flowers">❤️ 🌷 ❤️</div>
  <h1>Моё письмо тебе 💗</h1>

  <div class="letter">

    <p>
      Ты — очень особенный человек. Я хочу, чтобы ты чаще улыбалась и всегда знала, как много значишь.
    </p>

    <p>
      Спасибо за все наши моменты, за твою улыбку и за то, что ты есть. Ты — моё самое прекрасное чудо 🩷
    </p>

    <p>
      Я хочу лишь сказать, что ты просто прекрасна. Мы знаем друг друга немного, но я тебя обожаю и люблю. Я уже не могу просто без тебя жить, постоянно думаю о тебе, постоянно обижаюсь на себя за то, что тебе говорю или если не пишу.
    </p>

    <p>
      Ты просто очаровательная, внимательная, лучшая, любимая. Я так боюсь тебя потерять, я тебя просто обожаю.
    </p>

    <p>
      Спасибо тебе за каждую мелочь, за разговоры, за слова, за подарки. Мне это очень дорого, ну это просто бесценно, по-другому никак не скажешь.
    </p>

    <p>
      Я от тебя без ума, ты лучшая, Аришка ❤️
    </p>

    <div class="signature">С любовью 💕</div>

  </div>

  <div class="heart">💞</div>
</div>

</div>

<script>
const questions = [
{
 q:"Что я чаще всего тебе говорю?",
 a:["Я тебя люблю ❤️","Я тебя обожаю 🥺","Ты самая лучшая 💗","Солнышко❤️"]
},
{
 q:"Что мне больше всего нравится в тебе?",
 a:["Твоя улыбка 😊","Твои глаза 👀","Твой характер 🌷","Абсолютно всё 🥹"]
},
{
 q:"Что я хочу делать с тобой чаще всего?",
 a:["Разговаривать 🤗","Разговаривать🌸","Разговаривать❤️‍🩹","Разговаривать🥹"]
},
{
 q:"Что происходит со мной, когда ты улыбаешься?",
 a:["Я тоже улыбаюсь 😊","Становится тепло на душе❤️‍🔥","Я влюбляюсь ещё сильнее🥹","Я умиляюсь😍"]
},
{
 q:"Что я чувствую, когда мы разговариваем?",
 a:["Счастье ❤️","Спокойствие 🥺","Бабочки в животе 🦋","Всё сразу 💞"]
},
{
 q:"Какой момент с тобой я хочу повторять снова и снова?",
 a:["Тот самый первый разговор до утра❤️","Наши разговоры💗","Как мы смеемся вместе ❤️‍🩹","Твои слова: я люблю тебя🥹"]
},
{
 q:"Чего я больше всего боюсь?",
 a:["Потерять тебя 🥺","Тебя расстроить🙁","Тебя обидеть😖","Не ответить😣"]
},
{
 q:"Чем ты заставляешь меня улыбаться?",
 a:["Ты❤️","Разговор💞","Глазки🥹","Твоя улыбка❤️"]
},
{
 q:"Насколько ты мне дорога?",
 a:["Бесконечно❤️‍🔥","Немного🙁","Сильно🤗","Средне😕"]
},
{
 q:"И самый главный вопрос: кто ты для меня?",
 a:["Моё счастье 💗","Моё чудо 🥹","Моя любимая девочка ❤️","Всё это и даже больше ❤️"]
}
];

let current = 0;
let selected = false;

function show(id) {
 ["start","quiz","finish","letter"].forEach(x =>
 document.getElementById(x).classList.add("hidden"));

 document.getElementById(id).classList.remove("hidden");
}

function startQuiz() {
 current = 0;
 show("quiz");
 render();
}

function render() {
 selected = false;

 document.getElementById("counter").textContent =
 "Вопрос " + (current+1) + " из 10";

 document.getElementById("bar").style.width =
 (current/10*100)+"%";

 document.getElementById("question").textContent =
 questions[current].q;

 const box = document.getElementById("answers");
 box.innerHTML = "";

 questions[current].a.forEach(answer => {
   const b = document.createElement("button");
   b.className = "answer";
   b.textContent = answer;

   b.onclick = () => {
     box.querySelectorAll("button").forEach(x =>
       x.classList.remove("chosen"));

     b.classList.add("chosen");
     selected = true;
   };

   box.appendChild(b);
 });
}

function nextQuestion() {
 if (!selected) {
   alert("Выбери ответ, моя хорошая ❤️");
   return;
 }

 current++;

 if (current < 10) {
   render();
 } else {
   show("finish");
 }
}

function openLetter() {
 show("letter");
 window.scrollTo({top:0,behavior:"smooth"});
}

/* СОЗДАНИЕ ЛЕТАЮЩИХ СЕРДЕЧЕК ❤️ */

function createFloatingHeart() {
 const heart = document.createElement("div");

 heart.className = "floating-heart";

 const hearts = ["❤️","💕","💗","💖","💘","💞","💝"];

 heart.textContent =
 hearts[Math.floor(Math.random() * hearts.length)];

 heart.style.left = Math.random() * 100 + "vw";

 heart.style.fontSize =
 (14 + Math.random() * 20) + "px";

 const duration = 6 + Math.random() * 5;

 heart.style.animationDuration = duration + "s";

 document.body.appendChild(heart);

 setTimeout(() => {
   heart.remove();
 }, duration * 1000);
}

/* Новые сердечки появляются каждые 450 миллисекунд */

setInterval(createFloatingHeart, 450);

/* Несколько сердечек при открытии страницы */

for (let i = 0; i < 5; i++) {
 setTimeout(createFloatingHeart, i * 350);
}

</script>

</body>
</html>
