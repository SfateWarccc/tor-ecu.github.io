<title>
   Эволюция ЭБУ
  </title>
<html lang="ru">
 <head>
  <meta charset="utf-8"/>
  <title>
   Эволюция ЭБУ
  </title>
  <meta content="width=device-width, initial-scale=1, viewport-fit=cover" name="viewport"/>
  <link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@500;600&amp;family=Manrope:wght@400;500;700&amp;display=swap" rel="stylesheet"/>
  <style>
   :root{--bg:#07070b;--card:#0e0e17;--tx:#f2f1f8;--mu:#8d8ba3;--ac:#bba8ff;--ac2:#1a1530;--bd:#25223b;--ok:#5ee3a1;--no:#ff7d8f;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:70px;height:auto}
body{margin:0;background:radial-gradient(900px 500px at 70% -5%,#1e1540,transparent 70%),var(--bg);color:var(--tx);font:16px/1.6 Manrope,system-ui,sans-serif}
.dsp{font-family:Unbounded,Manrope,system-ui,sans-serif;text-transform:uppercase;letter-spacing:.01em}
nav{position:sticky;top:0;z-index:5;background:rgba(7,7,11,.85);backdrop-filter:blur(10px);border-bottom:1px solid var(--bd);display:flex;gap:8px;align-items:center;padding:10px 16px;overflow-x:auto}
nav b{font:600 13px Unbounded,sans-serif;letter-spacing:.12em;margin-right:10px;white-space:nowrap}
button,.b3{font:inherit;cursor:pointer;color:var(--tx)}
.b3{background:linear-gradient(180deg,#2b2450,#1a1532);border:1px solid #3b3366;border-radius:12px;box-shadow:0 5px 0 #0a0716,0 9px 14px rgba(0,0,0,.55),inset 0 1px 0 rgba(255,255,255,.14);transition:transform .08s,box-shadow .08s,filter .15s;text-decoration:none;display:inline-block}
.b3:hover{filter:brightness(1.25);transform:translateY(-1px)}
.b3:active{transform:translateY(4px);box-shadow:0 1px 0 #0a0716,0 2px 5px rgba(0,0,0,.5),inset 0 1px 0 rgba(255,255,255,.1)}
.b3.on{background:linear-gradient(180deg,#d4c7ff,#8f74f0);color:#150d2e;border-color:#cbbcff;box-shadow:0 5px 0 #4a3a96,0 9px 16px rgba(120,90,240,.35),inset 0 1px 0 rgba(255,255,255,.5)}
nav a{padding:6px 14px;font-size:12px;letter-spacing:.06em;text-transform:uppercase;white-space:nowrap;margin-bottom:5px}
header{padding:64px 20px 30px;max-width:980px;margin:auto}
.tag{font:500 11px Unbounded,sans-serif;letter-spacing:.14em;color:var(--mu);text-transform:uppercase;margin:0 0 14px}
h1{font:600 clamp(32px,8vw,68px)/1.05 Unbounded,sans-serif;text-transform:uppercase;margin:0 0 18px}
h1 span{color:var(--ac);display:block}
header p.l{color:var(--mu);max-width:560px;margin:0}
section{max-width:980px;margin:0 auto;padding:42px 20px}
h2{font:600 clamp(20px,4vw,30px)/1.2 Unbounded,sans-serif;text-transform:uppercase;margin:0 0 8px}
.sub{color:var(--mu);margin:0 0 22px}
.card{background:linear-gradient(180deg,#12121d,var(--card));border:1px solid var(--bd);border-radius:18px;padding:22px}
.banner{height:150px;border-radius:12px;overflow:hidden;margin-bottom:16px;border:1px solid var(--bd)}
.art{display:block;width:100%;height:100%}
.eras{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px;margin-bottom:18px}
.ec{text-align:left;padding:0;background:var(--card);border:1px solid var(--bd);border-radius:16px;overflow:hidden;transition:.2s}
.ec:hover{border-color:#4b3f8a;transform:translateY(-3px)}.ec.on{border-color:var(--ac);box-shadow:0 0 0 1px var(--ac),0 10px 30px rgba(130,100,255,.2)}
.ec .im{height:118px;border-bottom:1px solid var(--bd)}.ec .tx{padding:14px 16px 16px}
.ec .m{font:500 10px Unbounded,sans-serif;letter-spacing:.12em;color:var(--mu);text-transform:uppercase}
.ec h3{font:600 14px/1.3 Unbounded,sans-serif;text-transform:uppercase;margin:8px 0 0}
.yr{font:600 40px Unbounded,sans-serif;color:var(--ac);margin:0}
.tl h3{margin:2px 0 8px;font:600 18px Unbounded,sans-serif;text-transform:uppercase}.tl ul{margin:8px 0 0;padding-left:20px;color:var(--mu)}
.bars{display:flex;align-items:flex-end;gap:10px;height:150px;margin-top:26px;padding-top:20px}
.bar{flex:1;background:var(--bd);border-radius:6px 6px 0 0;position:relative;transition:.3s;min-height:6px;cursor:pointer}
.bar.on{background:linear-gradient(180deg,#d4c7ff,#7c5cf0)}.bar span{position:absolute;top:-20px;left:0;right:0;text-align:center;font-size:12px;color:var(--mu)}
.bl{display:flex;gap:10px;margin-top:6px}.bl div{flex:1;text-align:center;font-size:12px;color:var(--mu)}
svg text{fill:var(--tx);font:13px Manrope,sans-serif}
.node{cursor:pointer}.node .sh{fill:#0a0716}.node .tp{fill:#251f45;stroke:#4b3f8a;stroke-width:1.5;transition:.15s}
.node:hover .tp{fill:#35296a}.node.on .tp{fill:#bba8ff}.node.on text{fill:#150d2e}.node:active .g{transform:translateY(4px)}
.info{margin-top:14px;padding:14px 16px;background:var(--ac2);border:1px solid var(--bd);border-radius:12px;min-height:64px;color:#dcd6f5}
.tabs{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px}.tabs .b3{padding:8px 16px;font-size:14px;margin-bottom:5px}
.arch{display:flex;flex-wrap:wrap;gap:8px;padding:16px;background:#0a0a12;border-radius:12px;min-height:150px;align-items:center;justify-content:center;border:1px dashed #352f58}
.ecu{background:var(--ac2);border:1.5px solid #5a4ba8;border-radius:8px;padding:6px 10px;font-size:12px}
.big{background:linear-gradient(180deg,#d4c7ff,#8f74f0);color:#150d2e;font-weight:700;font-size:14px;padding:18px 28px;border-color:#cbbcff}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px}
.flip{height:130px;perspective:600px;border:0;background:none;padding:0}
.fi{position:relative;width:100%;height:100%;transition:transform .5s;transform-style:preserve-3d}.flip.on .fi{transform:rotateY(180deg)}
.fa,.fb{position:absolute;inset:0;backface-visibility:hidden;border-radius:14px;padding:12px;display:flex;align-items:center;justify-content:center;text-align:center;font-size:14px}
.fa{background:linear-gradient(180deg,#2b2450,#1a1532);border:1px solid #3b3366;box-shadow:0 6px 0 #0a0716,0 10px 16px rgba(0,0,0,.5);font:600 16px Unbounded,sans-serif;color:var(--ac);text-transform:uppercase}
.fb{transform:rotateY(180deg);background:var(--ac2);border:1px solid #4b3f8a;color:#dcd6f5}
.q{font-weight:700;margin:0 0 14px;font-size:18px}
.opt{display:block;width:100%;text-align:left;margin:0 0 12px;padding:12px 16px}.opt:disabled{cursor:default;transform:none;filter:none}
.opt.ok{background:linear-gradient(180deg,#5ee3a1,#23a468);color:#06210f;box-shadow:0 5px 0 #11603a}.opt.no{background:linear-gradient(180deg,#ff9aa8,#d6455a);color:#2b050c;box-shadow:0 5px 0 #7d1f2e}
.pri{padding:12px 26px;margin-top:6px;font-weight:700;background:linear-gradient(180deg,#d4c7ff,#8f74f0);color:#150d2e;border-color:#cbbcff;box-shadow:0 5px 0 #4a3a96,0 9px 16px rgba(120,90,240,.35),inset 0 1px 0 rgba(255,255,255,.5)}
.prog{height:6px;background:var(--bd);border-radius:3px;margin-bottom:18px}.prog i{display:block;height:100%;background:var(--ac);border-radius:3px;transition:.3s}
footer{text-align:center;color:var(--mu);font-size:13px;padding:30px 20px 50px}
  </style>
 </head>
 <body>
  <nav>
   <b>
    ECU / EVOLUTION
   </b>
   <a class="b3" href="#intro">
    Что такое ЭБУ
   </a>
   <a class="b3" href="#time">
    Хронология
   </a>
   <a class="b3" href="#scheme">
    Схема
   </a>
   <a class="b3" href="#arch">
    Архитектуры
   </a>
   <a class="b3" href="#terms">
    Термины
   </a>
   <a class="b3" href="#quiz">
    Тест
   </a>
  </nav>
  <header>
   <p class="tag">
    Автоэлектроника · Обзор
   </p>
   <h1>
    Эволюция
    <span>
     блоков управления
    </span>
   </h1>
   <p class="l">
    От нескольких транзисторов до компьютера на колёсах. Читайте, кликайте, проверяйте себя.
   </p>
  </header>
  <section id="intro">
   <p class="tag">
    01 / Основы
   </p>
   <h2>
    Что такое ЭБУ
   </h2>
   <p class="sub">
    Электронный блок управления (ЭБУ, ECU) — «мозг» узла или системы автомобиля.
   </p>
   <div class="card">
    <div class="banner" id="ban">
    </div>
    <p style="margin:0">
     ЭБУ получает сигналы от датчиков, сравнивает их с заложенными алгоритмами и калибровками и подаёт команды исполнительным механизмам: форсункам, катушкам зажигания, клапанам, моторам. Первые блоки были аналоговыми и управляли только подачей топлива. Сегодня это многоядерные процессоры с миллионами строк кода, связанные сетями передачи данных.
    </p>
   </div>
  </section>
  <section id="time">
   <p class="tag">
    02 / История
   </p>
   <h2>
    Хронология развития
   </h2>
   <p class="sub">
    Выберите эпоху: ниже появятся подробности и примерное число ЭБУ в автомобиле.
   </p>
   <div class="eras" id="eras">
   </div>
   <div class="card tl">
    <p class="yr" id="yr">
    </p>
    <h3 id="tt">
    </h3>
    <div id="td">
    </div>
    <div class="bars" id="bars">
    </div>
    <div class="bl" id="bl">
    </div>
   </div>
  </section>
  <section id="scheme">
   <p class="tag">
    03 / Принцип
   </p>
   <h2>
    Как работает ЭБУ
   </h2>
   <p class="sub">
    Нажмите на блок схемы.
   </p>
   <div class="card">
    <svg aria-label="Схема: датчики, ЭБУ, исполнительные механизмы" role="img" viewbox="0 0 640 240" width="100%">
     <defs>
      <marker id="ar" markerheight="7" markerwidth="7" orient="auto" refx="8" refy="5" viewbox="0 0 10 10">
       <path d="M0 0L10 5L0 10z" fill="#8d8ba3">
       </path>
      </marker>
     </defs>
     <g class="node" data-k="s">
      <g class="g">
       <rect class="sh" height="110" rx="14" width="170" x="10" y="66">
       </rect>
       <rect class="tp" height="110" rx="14" width="170" x="10" y="60">
       </rect>
       <text text-anchor="middle" x="95" y="112">
        Датчики
       </text>
       <text text-anchor="middle" x="95" y="132">
        (вход)
       </text>
      </g>
     </g>
     <g class="node" data-k="e">
      <g class="g">
       <rect class="sh" height="150" rx="14" width="170" x="235" y="46">
       </rect>
       <rect class="tp" height="150" rx="14" width="170" x="235" y="40">
       </rect>
       <text text-anchor="middle" x="320" y="112">
        ЭБУ
       </text>
       <text text-anchor="middle" x="320" y="132">
        микроконтроллер + ПО
       </text>
      </g>
     </g>
     <g class="node" data-k="a">
      <g class="g">
       <rect class="sh" height="110" rx="14" width="170" x="460" y="66">
       </rect>
       <rect class="tp" height="110" rx="14" width="170" x="460" y="60">
       </rect>
       <text text-anchor="middle" x="545" y="112">
        Исполнители
       </text>
       <text text-anchor="middle" x="545" y="132">
        (выход)
       </text>
      </g>
     </g>
     <line marker-end="url(#ar)" stroke="#8d8ba3" stroke-width="2" x1="184" x2="231" y1="115" y2="115">
     </line>
     <line marker-end="url(#ar)" stroke="#8d8ba3" stroke-width="2" x1="409" x2="456" y1="115" y2="115">
     </line>
     <path d="M545 184 V225 H95 V184" fill="none" marker-end="url(#ar)" stroke="#8d8ba3" stroke-dasharray="5 4" stroke-width="1.5">
     </path>
     <text style="font-size:12px;fill:#8d8ba3" text-anchor="middle" x="320" y="220">
      обратная связь
     </text>
    </svg>
    <div class="info" id="si">
     Нажмите на блок, чтобы узнать подробности.
    </div>
   </div>
  </section>
  <section id="arch">
   <p class="tag">
    04 / Структура
   </p>
   <h2>
    От распределённой к зональной
   </h2>
   <p class="sub">
    Переключайте и сравнивайте подходы.
   </p>
   <div class="card">
    <div class="tabs">
     <button class="b3 on" data-a="0">
      Распределённая
     </button>
     <button class="b3" data-a="1">
      Доменная
     </button>
     <button class="b3" data-a="2">
      Зональная
     </button>
    </div>
    <div class="arch" id="av">
    </div>
    <div class="info" id="ai">
    </div>
   </div>
  </section>
  <section id="terms">
   <p class="tag">
    05 / Словарь
   </p>
   <h2>
    Карточки терминов
   </h2>
   <p class="sub">
    Нажмите на карточку, чтобы увидеть определение.
   </p>
   <div class="grid" id="fc">
   </div>
  </section>
  <section id="quiz">
   <p class="tag">
    06 / Практика
   </p>
   <h2>
    Проверьте себя
   </h2>
   <p class="sub">
    Шесть вопросов по материалу.
   </p>
   <div class="card" id="qb">
   </div>
  </section>
  <footer>
   Числа ЭБУ в автомобиле приблизительные и зависят от класса и модели.
  </footer>
  <script>
   function art(k,w){var i='',c='#bba8ff',h='';
if(k==0)h='<path d="M0 78 Q25 20 50 78 T100 78 T150 78 T200 78 T250 78" fill="none" stroke="'+c+'" stroke-width="2"/><circle cx="50" cy="78" r="6" fill="'+c+'"/><circle cx="100" cy="78" r="6" fill="#7c5cf0"/><circle cx="150" cy="78" r="6" fill="'+c+'"/>';
if(k==1||k==6){h='<rect x="'+(w?110:70)+'" y="30" width="60" height="50" rx="6" fill="#161228" stroke="'+c+'" stroke-width="2"/><rect x="'+(w?124:84)+'" y="44" width="32" height="22" rx="3" fill="'+c+'" opacity=".8"/>';for(var p=0;p<5;p++){var x=(w?118:78)+p*11;h+='<path d="M'+x+' 30V16M'+x+' 80V94" stroke="'+c+'" stroke-width="2"/>'}if(w)h+='<path d="M110 55H20M110 66H60V90M170 55H260M170 66H220V90" stroke="#7c5cf0" stroke-width="1.5" fill="none"/>'}
if(k==2){h='<path d="M10 40H240M10 60H240M10 80H240" stroke="#3b3366" stroke-width="2"/>';for(var p=0;p<5;p++)h+='<rect x="'+(25+p*45)+'" y="'+(30+(p%3)*20)+'" width="24" height="20" rx="4" fill="'+(p%2?c:'#7c5cf0')+'"/>'}
if(k==3){h='<path d="M60 70L110 30L160 60L200 28M110 30L120 90L160 60M60 70L120 90" stroke="#5a4ba8" stroke-width="1.5" fill="none"/>';[[60,70],[110,30],[160,60],[200,28],[120,90]].forEach(function(n,j){h+='<circle cx="'+n[0]+'" cy="'+n[1]+'" r="'+(j==1?9:6)+'" fill="'+(j==1?c:'#7c5cf0')+'"/>'})}
if(k==4)h='<circle cx="125" cy="95" r="25" fill="none" stroke="#5a4ba8"/><circle cx="125" cy="95" r="50" fill="none" stroke="#5a4ba8"/><circle cx="125" cy="95" r="75" fill="none" stroke="#5a4ba8"/><path d="M125 95L190 45" stroke="'+c+'" stroke-width="2"/><circle cx="170" cy="60" r="5" fill="'+c+'"/><circle cx="85" cy="55" r="4" fill="#7c5cf0"/>';
if(k==5)h='<polygon points="125,22 165,45 165,85 125,108 85,85 85,45" fill="#161228" stroke="'+c+'" stroke-width="2"/><circle cx="125" cy="65" r="12" fill="'+c+'"/><path d="M125 22V5M165 45L185 35M165 85L185 95M125 108V125M85 85L65 95M85 45L65 35" stroke="#7c5cf0" stroke-width="2"/>';
i='g'+k+(w?'w':'');return'<svg class="art" viewBox="0 0 250 110" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><defs><radialGradient id="'+i+'" cx="50%" cy="55%" r="65%"><stop offset="0" stop-color="#5b3fd0" stop-opacity=".75"/><stop offset="1" stop-color="#0a0812"/></radialGradient></defs><rect width="250" height="110" fill="url(#'+i+')"/>'+h+'</svg>'}
document.getElementById('ban').innerHTML = art(6, 1);
var E=[
{y:"1967",t:"Аналоговый впрыск",n:1,l:"1967",d:"Bosch D-Jetronic на транзисторах: давление во впускном коллекторе и обороты задают длительность впрыска. Микропроцессора ещё нет.",p:["Автомобиль Volkswagen 1600","Логика на дискретных компонентах","Только топливоподача"]},
{y:"1979",t:"Цифровая электроника",n:4,l:"1979",d:"Появляется Motronic: один блок на микропроцессоре управляет и впрыском, и зажиганием. Датчик кислорода (лямбда-зонд) позволяет держать состав смеси близким к стехиометрическому.",p:["Ужесточение норм токсичности","Память с калибровочными картами","Электронный ABS у Mercedes-Benz (1978)"]},
{y:"1990",t:"Сети и диагностика",n:15,l:"1990",d:"Блоков становится много, провода — тоже. Bosch разрабатывает шину CAN (представлена в 1986 г.), с начала 1990-х она идёт в серию. Вводится бортовая диагностика OBD.",p:["CAN уменьшает жгуты проводов","OBD-II обязателен в США с 1996 г.","Перепрошивка через флеш-память"]},
{y:"2005",t:"Много блоков, много шин",n:50,l:"2005",d:"Распределённая архитектура: десятки ЭБУ на шинах CAN, LIN и FlexRay. Появляется стандарт ПО AUTOSAR (2003).",p:["LIN для дешёвых узлов (стеклоподъёмники)","FlexRay для шасси","ESP, подушки безопасности, мультимедиа"]},
{y:"2015",t:"ADAS и Ethernet",n:80,l:"2015",d:"Камеры, радары и системы помощи водителю требуют большой пропускной способности. Приходит Automotive Ethernet, обновления «по воздуху» (OTA) становятся реальностью.",p:["Доменные контроллеры","Первые массовые OTA-обновления","Кибербезопасность как требование"]},
{y:"2024",t:"Зоны и центральный компьютер",n:40,l:"2024+",d:"Производители объединяют функции в зональные контроллеры и мощные центральные вычислители. Автомобиль становится «программно-определяемым».",p:["Меньше блоков и проводов","Функции добавляются софтом","Единые SoC для ADAS и инфотейнмента"]}];
var cur=0;
function T(){document.getElementById('eras').innerHTML =E.map(function(e,i){return'<button class="ec'+(i==cur?' on':'')+'" data-i="'+i+'"><div class="im">'+art(i)+'</div><div class="tx"><div class="m">'+e.y+' · Эпоха '+(i+1)+'</div><h3>'+e.t+'</h3></div></button>'}).join('');
document.getElementById('eras').querySelectorAll('.ec').forEach(function(b){b.onclick=function(){cur=+b.dataset.i;T()}});
var e = E[cur];
  document.getElementById('yr').textContent = e.y;
  document.getElementById('tt').textContent = e.t;
  document.getElementById('td').innerHTML ='<p>'+e.d+'</p><ul>'+e.p.map(function(x){return'<li>'+x+'</li>'}).join('')+'</ul>';
document.getElementById('bars').innerHTML = '';
  document.getElementById('bl').innerHTML = '';E.forEach(function(x,i){var d=document.createElement('div');d.className='bar'+(i==cur?' on':'');d.style.height=Math.max(4,x.n/80*110)+'px';d.innerHTML='<span>~'+x.n+'</span>';d.onclick=function(){cur=i;T()};document.getElementById('bars').appendChild(d);var l=document.createElement('div');l.textContent=x.l;document.getElementById('bl').appendChild(l)})}
T();
var S={s:"Датчики измеряют физические величины: положение коленвала, температуру, давление, расход воздуха, содержание кислорода в выхлопе. Они преобразуют их в электрические сигналы.",e:"ЭБУ оцифровывает сигналы, выполняет алгоритмы с калибровочными картами и принимает решение. Внутри: микроконтроллер, память, драйверы выходов, интерфейсы шин.",a:"Исполнительные механизмы выполняют команду: форсунки дозируют топливо, катушки дают искру, клапаны и электромоторы меняют режим работы. Результат снова измеряется датчиками."};
document.querySelectorAll('.node').forEach(function(n){n.onclick=function(){document.querySelectorAll('.node').forEach(function(m){m.classList.remove('on')});n.classList.add('on');document.getElementById('si').textContent = S[n.dataset.k]}});
var A=[{n:[["Двигатель",6],["Трансмиссия",3],["ABS/ESP",3],["Кузов",6],["Мультимедиа",3],["ADAS",4]],i:"Каждая функция — отдельный блок от своего поставщика. Просто добавлять функции, но много проводов, веса и сложная интеграция."},
{n:[["Домен силовой части",1],["Домен шасси",1],["Домен кузова",1],["Домен ADAS",1],["Домен инфотейнмента",1]],i:"Функции собраны в несколько мощных доменных контроллеров. Меньше блоков, проще обновлять ПО."},
{n:[["Центральный компьютер",0],["Зона: перед",1],["Зона: зад",1],["Зона: лево",1],["Зона: право",1]],i:"Центральный компьютер выполняет логику, зональные контроллеры подключают датчики и приводы рядом с ними. Жгуты короче, ПО обновляется «по воздуху»."}];
document.querySelectorAll('[data-a]').forEach(function(b){b.onclick=function(){document.querySelectorAll('[data-a]').forEach(function(x){x.classList.remove('on')});b.classList.add('on');var a=A[b.dataset.a],h='';a.n.forEach(function(p){var c=b.dataset.a==0?p[1]:1;for(var k=0;k<c;k++)h+='<span class="ecu'+(p[1]===0?' big':'')+'">'+p[0]+'</span>'});document.getElementById('av').innerHTML = h;
  document.getElementById('ai').textContent = a.i}});
document.querySelector('[data-a="0"]').click();
var F=[["CAN","Controller Area Network — последовательная шина для обмена между ЭБУ, до 1 Мбит/с."],["OBD","On-Board Diagnostics — бортовая диагностика: коды неисправностей и контроль выбросов."],["Лямбда-зонд","Датчик кислорода в выхлопе, нужен для коррекции состава смеси."],["AUTOSAR","Открытый стандарт архитектуры ПО для автомобильных ЭБУ."],["OTA","Over-the-Air — обновление ПО автомобиля по беспроводной связи."],["Калибровка","Набор настроек и карт (впрыск, зажигание), которые определяют поведение ЭБУ."]];
document.getElementById('fc').innerHTML = F.map(function(f){return'<button class="flip"><div class="fi"><div class="fa">'+f[0]+'</div><div class="fb">'+f[1]+'</div></div></button>'}).join('');
document.querySelectorAll('.flip').forEach(function(b){b.onclick=function(){b.classList.toggle('on')}});
var Q=[["Какой блок 1967 года стал первым серийным электронным впрыском Bosch?",["D-Jetronic","Motronic","Mono-Motronic"],0],
["Что объединил Motronic (1979)?",["Впрыск и зажигание","ABS и ESP","Климат и мультимедиа"],0],
["Зачем создали шину CAN?",["Для ускорения двигателя","Чтобы сократить жгуты проводов и связать блоки","Для питания датчиков"],1],
["Какой датчик помогает держать состав смеси близким к стехиометрическому?",["Датчик скорости","Лямбда-зонд","Датчик дождя"],1],
["Что такое AUTOSAR?",["Тип двигателя","Шина данных","Стандарт архитектуры ПО ЭБУ"],2],
["Чем характерна зональная архитектура?",["Десятки независимых блоков","Центральный компьютер и зональные контроллеры","Полный отказ от ПО"],1]];
var qi=0,sc=0;
function R(){var quiz = document.getElementById('qb'); if(qi>=Q.length){quiz.innerHTML='<p class="q">Результат: '+sc+' из '+Q.length+'</p><p style="color:var(--mu)">'+(sc>=5?'Отлично, тема усвоена!':sc>=3?'Неплохо. Перечитайте хронологию и попробуйте снова.':'Стоит вернуться к разделам выше.')+'</p><button class="b3 pri" id="rs">Пройти снова</button>';document.getElementById('rs').onclick = function(){qi=0;sc=0;R()};return}
var q=Q[qi];quiz.innerHTML='<div class="prog"><i style="width:'+qi/Q.length*100+'%"></i></div><p class="q">'+(qi+1)+'. '+q[0]+'</p>'+q[1].map(function(o,i){return'<button class="b3 opt" data-i="'+i+'">'+o+'</button>'}).join('')+'<div id="fb"></div>';
quiz.querySelectorAll('.opt').forEach(function(b){b.onclick=function(){var i=+b.dataset.i;quiz.querySelectorAll('.opt').forEach(function(x){x.disabled=true});quiz.querySelectorAll('.opt')[q[2]].classList.add('ok');if(i==q[2])sc++;else b.classList.add('no');document.getElementById('fb').innerHTML='<button class="b3 pri" id="nx">'+(qi==Q.length-1?'Результат':'Дальше')+'</button>';document.getElementById('nx').onclick=function(){qi++;R()}}})}
R();
  </script>
 </body>
</html>
