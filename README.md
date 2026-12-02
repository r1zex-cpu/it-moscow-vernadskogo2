<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>IT.Москва — Колледж</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:Arial,sans-serif;background:#080d1b;color:white}
header{background:#111b30;padding:20px 7%;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:5}
.logo{font-size:25px;font-weight:bold;color:#54e5ff}
nav{display:flex;gap:25px}
a{color:white;text-decoration:none}
a:hover{color:#54e5ff}
button{cursor:pointer;border:0;border-radius:9px;padding:13px 20px;font-weight:bold;background:#54e5ff;color:#08101c}
button:hover{background:#a1f2ff}
.hero{text-align:center;padding:110px 20px;background:radial-gradient(circle,#174b70,#080d1b 70%)}
.hero h1{font-size:48px;margin-bottom:20px}
.hero p{color:#c4d2e6;font-size:19px;margin-bottom:30px}
section{padding:75px 8%;scroll-margin-top:75px}
h2{text-align:center;font-size:32px;margin-bottom:35px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{background:#15223a;padding:28px;border-radius:15px;border:1px solid #294363}
.card h3{color:#54e5ff;margin-bottom:15px}
.card p{color:#c4d2e6;line-height:1.6}
.about{text-align:center;max-width:750px;margin:auto;color:#c4d2e6;line-height:1.8}
form{max-width:450px;margin:auto;display:grid;gap:15px}
input,select,textarea{padding:14px;border-radius:8px;border:1px solid #344763;background:#15223a;color:white;width:100%}
#message{text-align:center;color:#54e5ff;margin-top:18px}
footer{text-align:center;background:#111b30;padding:30px;color:#b8c5d8}
.menu{display:none}
@media(max-width:700px){
nav{display:none;position:absolute;top:65px;left:0;width:100%;background:#111b30;padding:25px;flex-direction:column}
nav.open{display:flex}
.menu{display:block}
.hero h1{font-size:34px}
}
</style>
</head>
<body>

<header>
<div class="logo">IT.МОСКВА</div>
<button class="menu" onclick="toggleMenu()">☰</button>
<nav id="nav">
<a href="#home">Главная</a>
<a href="#about">О колледже</a>
<a href="#study">Направления</a>
<a href="#contacts">Контакты</a>
</nav>
</header>

<main>
<div class="hero" id="home">
<h1>Твоё будущее начинается здесь</h1>
<p>IT.Москва — колледж современных технологий и профессий</p>
<button onclick="goTo('study')">Выбрать специальность</button>
</div>

<section id="about">
<h2>О колледже</h2>
<div class="about">
<p>IT.Москва — место, где студенты получают современные знания,
развивают навыки и готовятся к востребованным профессиям.
Здесь теория встречается с практикой, а идеи превращаются в проекты.</p>
<br>
<button onclick="goTo('contacts')">Связаться с нами</button>
</div>
</section>

<section id="study">
<h2>Наши направления</h2>
<div class="cards">
<div class="card">
<h3>💻  Программирование</h3>
<p>Создание сайтов, приложений и программного обеспечения.</p>
</div>
<div class="card">
<h3>🎮  Разработка игр</h3>
<p>Создание игровых проектов и изучение игровых технологий.</p>
</div>
<div class="card">
<h3>🔐  Кибербезопасность</h3>
<p>Защита информации и изучение компьютерной безопасности.</p>
</div>
<div class="card">
<h3>🎨  Дизайн</h3>
<p>Разработка интерфейсов, графики и цифровых продуктов.</p>
</div>
</div>
</section>

<section id="contacts">
<h2>Оставить заявку</h2>
<form id="application">
<input type="text" id="name" placeholder="Ваше имя" required>
<input type="tel" id="phone" placeholder="Номер телефона" required>
<select id="direction" required>
<option value="">Выберите направление</option>
<option>Программирование</option>
<option>Разработка игр</option>
<option>Кибербезопасность</option>
<option>Дизайн</option>
</select>
<textarea id="comment" placeholder="Ваш вопрос (необязательно)"></textarea>
<button type="submit">Отправить заявку</button>
</form>
<p id="message"></p>
</section>
</main>

<footer>
<p>© 2026 IT.Москва — Колледж технологий</p>
<p>Образование. Технологии. Будущее.</p>
10:27 AM
<button onclick="goTo('home')" style="margin-top:15px">Наверх ↑</button>
</footer>

<script>
function goTo(id){
document.getElementById(id).scrollIntoView({behavior:'smooth'});
}

function toggleMenu(){
document.getElementById('nav').classList.toggle('open');
}

function closeMenu(){
document.getElementById('nav').classList.remove('open');
}

document.querySelectorAll('nav a').forEach(link=>{
link.addEventListener('click',closeMenu);
});

document.getElementById('application').addEventListener('submit',function(e){
e.preventDefault();
const name=document.getElementById('name').value;
const direction=document.getElementById('direction').value;
document.getElementById('message').textContent=
'Спасибо, '+name+'! Ваша заявка подготовлена. Направление: '+direction+'.';
this.reset();
});
</script>

</body>
</html>
