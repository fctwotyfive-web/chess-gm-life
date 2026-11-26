<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Chess Life Simulator · Pre-Alpha 1.0</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js"></script>
<style>
:root{--bg:#0b1020;--panel:#141d32;--panel2:#1a2741;--line:#2b3b5c;--text:#edf3ff;--muted:#9eacc7;--blue:#4b91f1;--gold:#f0c56a;--light:#e7e4d9;--dark:#7790a8}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at top,#1a2a48 0,#0b1020 55%);color:var(--text);font:15px/1.4 system-ui,-apple-system,Segoe UI,sans-serif;min-height:100vh}
button,input,select{font:inherit}button{cursor:pointer;border:1px solid var(--line);background:#213252;color:var(--text);padding:10px 13px;border-radius:11px}button:hover{border-color:#6ba6ff;background:#29416a}button.primary{background:linear-gradient(135deg,#347de0,#2357a8);border:0}button:disabled{opacity:.45;cursor:not-allowed}
header{display:flex;align-items:center;justify-content:space-between;padding:14px 20px;border-bottom:1px solid #273653;background:#0c1426e8;position:sticky;top:0;z-index:5;backdrop-filter:blur(12px)}
.brand{font-weight:900;letter-spacing:.4px;font-size:19px}.brand span{color:#69a7ff}.topstats{display:flex;gap:10px;flex-wrap:wrap}.pill{background:#17243b;border:1px solid var(--line);padding:7px 11px;border-radius:99px;color:#dce8ff;font-size:13px}
.app{max-width:1600px;width:100%;margin:auto;padding:14px;display:grid;grid-template-columns:210px minmax(0,1fr) 265px;gap:14px}
.panel{background:linear-gradient(180deg,#17233a,#111a2d);border:1px solid var(--line);border-radius:17px;padding:15px;box-shadow:0 12px 30px #0002}
nav{display:flex;flex-direction:column;gap:7px;height:max-content;position:sticky;top:82px}nav button{text-align:left;background:transparent;border-color:transparent;color:#b9c8e2}nav button.active{background:#20375d;border-color:#385b8e;color:white}
h2{font-size:18px;margin:0 0 12px}h3{font-size:14px;color:#c8d8f3;margin:14px 0 7px}.muted{color:var(--muted)}.small{font-size:12px}.row{display:flex;align-items:center;justify-content:space-between;gap:10px}.stack{display:flex;flex-direction:column;gap:10px}
.page{display:none}.page.active{display:block}.boardwrap{max-width:min(100%,690px);margin:0 auto}.boardhead{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;gap:8px;flex-wrap:wrap}
.board{position:relative;touch-action:none;width:640px;max-width:none;flex:0 0 auto;aspect-ratio:1;display:grid;grid-template-columns:repeat(8,minmax(0,1fr));grid-template-rows:repeat(8,minmax(0,1fr));border:0;border-radius:3px;overflow:hidden;box-shadow:0 14px 34px #0008;user-select:none}
.square{min-width:0;min-height:0;position:relative;display:flex;align-items:center;justify-content:center;aspect-ratio:1;font-size:clamp(24px,5vw,60px);cursor:pointer;user-select:none;touch-action:none}
.square.light{background:var(--light)}.square.dark{background:var(--dark)}.piece-img{will-change:transform}
.square.selected{box-shadow:inset 0 0 0 4px #f4d35e}
.square.last{background-image:linear-gradient(#f3d45f77,#f3d45f77)}
.square.legal:after{content:"";position:absolute;z-index:1;width:25%;height:25%;border-radius:50%;background:#17264170;pointer-events:none}
.square.legal.haspiece:after{width:88%;height:88%;background:transparent;border:5px solid #17264166}
.square img.piece-img{width:87%;height:87%;object-fit:contain;pointer-events:none;z-index:2;filter:drop-shadow(0 1px 1px #0002)}
.coord{position:absolute;z-index:3;font-size:clamp(8px,1vw,11px);font-weight:800;left:4px;top:2px;opacity:.78;color:#27384a;pointer-events:none}
.dark .coord{color:#f3f5f8}
.chesscontrols{display:flex;gap:7px;flex-wrap:wrap;margin-top:12px;align-items:center}
.chesscontrols button{padding:9px 11px}
.zoom-control{display:flex;align-items:center;gap:8px;flex:1 1 190px;min-width:170px;background:#0d1729;border:1px solid var(--line);border-radius:11px;padding:5px 9px}
.zoom-control input{padding:0;min-width:40px;accent-color:#5599f1}
.zoom-control span{font-size:12px;color:#cbd9ef;min-width:38px;text-align:right}
.platform-banner{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 12px;margin-bottom:14px;border:1px solid #35557e;border-radius:13px;background:linear-gradient(100deg,#1a3152,#14223a)}
.platform-banner strong{font-size:15px}.platform-banner .platform-sub{font-size:12px;color:#b8c9e2;margin-top:2px}
.platform-banner a{white-space:nowrap;color:#dcebff;text-decoration:none;padding:8px 11px;border-radius:9px;background:#2c5285;border:1px solid #4677b3}
.platform-banner a:hover{background:#3766a2}
.handle-row{display:flex;align-items:center;gap:7px}
.handle-row input{min-width:0;flex:1}
.handle-row button{white-space:nowrap;padding:9px 10px}
.setup-overlay{position:fixed;inset:0;z-index:100;background:#070d19eF;display:flex;align-items:center;justify-content:center;padding:16px;overflow:auto}
.setup-overlay.hidden{display:none}
.setup-card{width:min(100%,520px);max-height:94vh;overflow:auto;background:linear-gradient(160deg,#1b2a45,#101a2d);border:1px solid #3b5780;border-radius:20px;padding:22px;box-shadow:0 24px 80px #0009}
.setup-card h2{font-size:23px;margin-bottom:5px}.setup-card .muted{margin-bottom:14px}
.setup-card .field{margin:12px 0}
.setup-card .setup-platform{margin-top:14px;padding:11px;border-radius:12px;background:#102540;border:1px solid #345a86}
.setup-card .setup-actions{display:flex;justify-content:flex-end;margin-top:16px}
.boardwrap:fullscreen{background:#0b1020;padding:16px;display:flex;flex-direction:column;justify-content:center;overflow:auto}
.boardwrap.fullboard{position:fixed;inset:0;z-index:80;background:#0b1020;padding:14px;display:flex;flex-direction:column;justify-content:center;overflow:auto;max-width:none}
@media(max-width:1100px){.app{grid-template-columns:175px minmax(0,1fr)}.rightcol{grid-column:1/-1;display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}.rightcol .panel{height:max-content}}
@media(max-width:720px){.app{display:flex;flex-direction:column;padding:9px;gap:10px}.app>main{overflow:visible}nav{position:static;display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:5px}nav button{text-align:center;padding:8px 4px;font-size:12px}.rightcol{display:flex;flex-direction:column}.panel{padding:11px}.boardhead{align-items:flex-start}.boardhead select{max-width:125px}.square img.piece-img{width:90%;height:90%}.chesscontrols button{padding:8px 9px;font-size:13px}.platform-banner{align-items:flex-start}.platform-banner a{font-size:12px}.setup-card{padding:17px}.setup-card h2{font-size:20px}}
@media(max-width:420px){nav{grid-template-columns:repeat(2,minmax(0,1fr))}.platform-banner{flex-direction:column}.platform-banner a{width:100%;text-align:center}.zoom-control{flex-basis:100%}}
.hint-overlay{position:absolute;inset:0;width:100%;height:100%;z-index:8;pointer-events:none;overflow:visible}
.square.hover{box-shadow:inset 0 0 0 4px #ffffffbb;filter:brightness(1.08)}.square.dragsrc .piece-img{opacity:.18}.drag-ghost{transform:scale(1.08);animation:pieceLift .12s ease-out}@keyframes pieceLift{from{transform:scale(.82);opacity:.65}to{transform:scale(1.08);opacity:1}}
.annotation-mode .board{cursor:crosshair}
.annotation-overlay{position:absolute;inset:0;width:100%;height:100%;z-index:7;pointer-events:none}
.annotation-rect{fill:#ff5b5b22;stroke:#ff6464;stroke-width:7;vector-effect:non-scaling-stroke}
.hint-toggle-on{border-color:#4c95f2;background:#203e68}
.hint-toggle-off{border-color:#7d8799;background:#30394b}
.annotation-active{border-color:#ff7777;background:#63313b}
.future-hints{border:1px solid #465b7d;background:#14243d;border-radius:12px;padding:11px;margin-top:12px}
.face-preview{width:76px;height:76px;border-radius:50%;border:2px solid #79aef5;background:#263b5e;display:grid;place-items:center;overflow:hidden}
.face-preview svg{width:100%;height:100%}
.face-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.opening-locked{opacity:.8}
@media(max-width:600px){.face-grid{grid-template-columns:1fr 1fr}}
body.ui-bw{--bg:#000;--panel:#0a0a0a;--line:#555;--text:#fff;--muted:#aaa;background:#000;color:#fff}
body.ui-bw header{background:#000e;border-color:#444}body.ui-bw .brand span{color:#fff;text-decoration:underline}
body.ui-bw .pill,body.ui-bw .stat,body.ui-bw .card,body.ui-bw .movebox,body.ui-bw input,body.ui-bw select,body.ui-bw textarea,body.ui-bw .zoom-control,body.ui-bw .future-hints{background:#0d0d0d;border-color:#555;color:#fff}
body.ui-bw .panel,body.ui-bw .setup-card{background:#0a0a0a;border-color:#555;box-shadow:none}
body.ui-bw button{background:#111;border-color:#666;color:#fff}body.ui-bw button:hover{background:#222;border-color:#fff}
body.ui-bw button.primary{background:#fff;color:#000;border:0}body.ui-bw #revVideoDl{background:#fff;color:#000!important}
body.ui-bw nav button{color:#ccc}body.ui-bw nav button.active{background:#fff;color:#000;border-color:#fff}
body.ui-bw .notice,body.ui-bw .platform-banner,body.ui-bw .setup-card .setup-platform{background:#141414;border-color:#555;color:#eee}
body.ui-bw .bar,body.ui-bw .progress{background:#333}body.ui-bw .bar i,body.ui-bw .progress span{background:#fff}
body.ui-bw .avatar,body.ui-bw .face-preview{background:#222;border-color:#888}body.ui-bw h3{color:#ddd}body.ui-bw .setup-overlay{background:#000f}
body.ui-bw .hint-toggle-on{background:#333;border-color:#fff}
.toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:#203e68;color:#fff;padding:12px 16px;border-radius:12px;z-index:2000;box-shadow:0 8px 30px #000a;max-width:90vw}body.ui-bw .toast{background:#fff;color:#000}
.stream-layout{display:grid;grid-template-columns:120px 1fr;gap:10px;margin-top:9px}
.stream-face{display:flex;flex-direction:column;align-items:center}
.stream-face .face-preview{width:110px;height:110px;border-radius:14px;border:2px solid #79aef5;background:#1a2741}
.stream-chat{height:150px;overflow:auto;background:#0d1729;border:1px solid var(--line);border-radius:10px;padding:8px;font-size:13px;line-height:1.35}
.stream-chat .msg{margin-bottom:6px}.stream-chat .msg b{color:#7fb2ff}
@media(max-width:600px){.stream-layout{grid-template-columns:1fr}.stream-face .face-preview{width:90px;height:90px;margin:auto}}
</style></head>
<body>
<header><div class="brand">♟ CHESS <span>LIFE</span> SIMULATOR</div><div class="topstats"><span class="pill" id="dayPill">День 1 · 20:00</span><span class="pill" id="eloPill">Elo 250</span><span class="pill" id="cashPill">$ 500</span><span class="pill" id="mindPill">🧠 0</span><span class="pill" id="notifPill" style="cursor:pointer">🔔 0</span></div></header>
<div class="setup-overlay" id="setupOverlay">
 <div class="setup-card">
  <div class="brand">♟ CHESS <span>LIFE</span> SIMULATOR</div>
  <h2 style="margin-top:13px">Создание шахматиста</h2>
  <p class="muted small">Придумай никнеймы для своей карьеры, YouTube и Twitch. Кнопка 🎲 предложит случайный вариант — каждый ник можно изменить вручную.</p>
  <h3>Создай внешность персонажа</h3>
  <div class="row" style="justify-content:flex-start;margin:8px 0 12px"><div class="face-preview" id="setupFacePreview"></div><div class="muted small">Настрой лицо, причёску и цвет глаз. Внешность можно поменять позже.</div></div>
  <div class="face-grid">
   <div class="field"><label>Тон кожи</label><select id="faceSkin"><option value="#f1c7a5">Светлый</option><option value="#d99b72">Средний</option><option value="#986342">Смуглый</option><option value="#613d30">Тёмный</option></select></div>
   <div class="field"><label>Причёска</label><select id="faceHair"><option value="short">Короткая</option><option value="spiky">Ёжик</option><option value="long">Длинная</option><option value="none">Без волос</option></select></div>
   <div class="field"><label>Цвет волос</label><select id="faceHairColor"><option value="#25212a">Чёрный</option><option value="#70452d">Коричневый</option><option value="#d7b66a">Блонд</option><option value="#a9b4c4">Серый</option><option value="#b64b4b">Рыжий</option></select></div>
   <div class="field"><label>Цвет глаз</label><select id="faceEyes"><option value="#4b83b8">Голубые</option><option value="#4d8a56">Зелёные</option><option value="#49332a">Карие</option><option value="#777777">Серые</option></select></div>
  </div>
  <div class="field"><label>Никнейм в приложении</label><div class="handle-row"><input id="setupGameNick" maxlength="22" autocomplete="off" placeholder="Например, BlueKnight27"><button type="button" id="rollSetupGame">🎲</button></div></div>
  <div class="field"><label>Никнейм YouTube</label><div class="handle-row"><input id="setupYoutubeNick" maxlength="22" autocomplete="off" placeholder="Твой YouTube"><button type="button" id="rollSetupYoutube">🎲</button></div></div>
  <div class="field"><label>Никнейм Twitch</label><div class="handle-row"><input id="setupTwitchNick" maxlength="22" autocomplete="off" placeholder="Твой Twitch"><button type="button" id="rollSetupTwitch">🎲</button></div></div>
  <div class="field"><label>Начальный рейтинг</label><select id="setupStartElo"><option value="250">250 Elo</option><option value="400">400 Elo</option></select></div>
  <div class="setup-platform"><b>♟ Основная шахматная платформа: Lichess</b><div class="small muted">Выбрана бесплатная платформа. Платные функции для старта карьеры не нужны.</div></div>
  <div class="setup-actions"><button class="primary" id="startCareer">Начать карьеру →</button></div>
 </div>
</div>
<div class="app">
<nav class="panel">
<button class="active" data-page="home">♟ Шахматы</button><button data-page="career">🏆 Карьера</button><button data-page="review">🎬 Разбор</button><button data-page="notifs">🔔 Уведомления</button><button data-page="training">🧠 Тренировки</button><button data-page="openings">♟ Мои дебюты</button><button data-page="media">📹 Медиа</button><button data-page="room">🏠 Комната</button><button data-page="tournaments">🌍 Турниры</button><button data-page="profile">👤 Персонаж</button><button data-page="settings">⚙️ Настройки</button>
<div class="notice small" style="margin-top:10px">Игровой день длится 20 минут реального времени. Время можно ускорять действиями.</div>
</nav>
<main class="panel">
<section class="page active" id="home">
<div class="platform-banner"><div><strong id="platName"></strong><div class="platform-sub" id="platSub"></div></div><div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center"><select id="platformSelect" style="width:auto"><option value="lichess">Lichess</option><option value="chesscom">Chess.com Pro</option></select><button id="buyPro" class="primary">Купить Pro · 800 $</button></div></div><div class="notice small" id="platNote" style="display:none;margin-bottom:12px"></div>
<div class="boardwrap" id="boardwrap">
<div class="boardhead"><div><h2 id="boardTitle">Быстрая партия</h2><div class="muted small" id="opponent">Соперник · Новичок · 300 Elo</div></div><select id="mode" style="width:auto"><option value="bullet">Bullet 1+0</option><option value="blitz" selected>Blitz 5+0</option><option value="rapid">Rapid 10+0</option><option value="classical">Classical 30+0</option><option value="tournament">🏆 Турнир</option></select></div>
<div class="board-stage" id="boardStage"><div class="board" id="board" aria-label="Шахматная доска"></div></div>
<div class="chesscontrols"><button id="newGame" class="primary">Новая партия</button><button id="hintToggle" class="hint-toggle-on">✨ Подсказки: ВКЛ</button><button id="hintMenuBtn">💡 Что подсказать</button><button id="drawRectBtn">▭ Рисовать прямоугольник</button><button id="clearMarksBtn">Очистить разметку</button><button id="undoBtn">↶ Отменить</button><button id="flipBtn">⇅ Перевернуть</button><button id="fullBoard">⛶ На весь экран</button>
 <div class="zoom-control"><button id="sizeDown" type="button" aria-label="Уменьшить доску">−</button><input id="boardZoom" type="range" min="70" max="115" value="100" aria-label="Размер доски"><span id="zoomLabel">100%</span><button id="sizeUp" type="button" aria-label="Увеличить доску">＋</button></div>
</div>
<div class="card" id="hintPanel" style="display:none;margin-top:10px"><div class="field"><label>Тип подсказки</label><select id="hintKind"><option value="best">Лучший ход</option><option value="opening">Дебют</option><option value="gambit">Гамбит</option></select></div><div class="field" id="hintPickWrap" style="display:none"><label>Что играем</label><select id="hintPick"></select></div><div class="small muted" id="hintInfo"></div><button type="button" class="primary" id="showHintNow" style="margin-top:9px">✨ Показать подсказку</button></div><div class="row" style="margin-top:12px"><span class="muted small" id="turnText">Ваш ход · Белые</span><span class="small" id="statusText">Партия началась</span></div>
<div class="card" id="streamPanel" style="display:none;margin-top:10px">
  <div class="row"><b>🔴 Прямой эфир · Twitch</b><span class="pill" id="streamGamesPill">Партий в стриме: 0/3</span></div>
  <div class="stream-layout">
    <div class="stream-face"><div class="face-preview" id="streamFace"></div><div class="small muted" style="text-align:center;margin-top:6px" id="streamFaceName">Ты в эфире</div></div>
    <div class="stream-chat" id="streamChat"></div>
  </div>
  <div class="small muted" id="streamHint" style="margin-top:8px">Чтобы завершить стрим, сыграй минимум 3 партии. Подписчики и доход начислятся после завершения.</div>
</div>
<div class="notice" id="coachBox" style="display:none;margin-top:10px"></div><div class="card" id="analysisBox" style="display:none;margin-top:10px"></div><div class="movebox" id="moves" style="margin-top:9px">Ходы появятся здесь.</div>
<div class="future-hints"><b>🔒 Две стрелки-подсказки</b><div class="muted small" id="twoHintsStatus">Для открытия нужны 2400 Elo в симуляторе и игровой рейтинг Lichess, собственный дебют/гамбит, 5 турниров и хотя бы одно место в тройке.</div></div><div class="muted small" style="margin-top:8px">Интерфейс доски вдохновлён Lichess. Внутри симулятора соперник пока игровой бот, аккаунт Lichess не подключён.</div>
</div>
</section>
<section class="page" id="career"><h2>🏆 Карьера шахматиста</h2><div class="statgrid"><div class="stat"><span class="muted small">Текущий рейтинг</span><strong id="careerElo">250</strong><span class="small muted">Начальный Elo</span></div><div class="stat"><span class="muted small">Победы</span><strong id="wins">0</strong><span class="small muted">В рейтинговых партиях</span></div><div class="stat"><span class="muted small">Сыграно партий</span><strong id="games">0</strong></div><div class="stat"><span class="muted small">Репутация</span><strong id="rep">0</strong></div></div><h3>Путь к званиям</h3><div class="card"><div class="row"><b id="titleName">Начинающий шахматист</b><b id="titleElo">250 / 1000</b></div><div class="progress" style="margin:10px 0"><span id="titleBar" style="width:25%"></span></div><p class="muted small">Внутриигровые ступени: новичок → любитель → клубный игрок → кандидат в мастера → мастер ФИДЕ → международный мастер → гроссмейстер. Официальные титулы FIDE требуют отдельных норм и турниров, а не только Elo.</p></div><h3>Задания карьеры</h3><div id="careerTasks" class="stack"></div></section>
<section class="page" id="training"><h2>🧠 Тренировочный центр</h2><p class="muted">Тренировки повышают навыки и открывают более качественные подсказки.</p><div id="skills" class="stack"></div><div class="row" style="margin-top:14px"><button class="primary" id="trainBtn">Начать тренировку · 20 $</button><span class="muted small">−2 игровых часа</span></div><div class="notice" id="trainNote" style="margin-top:12px">Выбери направление и тренируйся каждый день.</div><div id="mindShop" class="card" style="margin-top:12px"></div><div class="field"><label>Направление тренировки</label><select id="skillChoice"><option value="tactics">Тактика</option><option value="strategy">Стратегия</option><option value="openings">Дебюты</option><option value="endgame">Эндшпиль</option><option value="calculation">Расчёт вариантов</option></select></div></section>
<section class="page" id="openings"><h2>♟ Конструктор дебютов и гамбитов</h2><div id="openingLock" class="notice">Разблокируется после 20 сыгранных партий или достижения 800 Elo. Сначала набери опыт!</div><div id="openingEditor" class="card opening-locked" style="margin-top:12px"><div class="field"><label>Название твоего дебюта / гамбита</label><input id="openingName" maxlength="40" placeholder="Например, Гамбит синего коня"></div><div class="field"><label>Последовательность ходов в записи SAN</label><textarea id="openingMoves" rows="3" placeholder="1. e4 e5 2. f4 exf4"></textarea></div><div class="muted small">Укажи ходы по порядку, начиная с начальной позиции. Игра проверит, что последовательность легальна.</div><button class="primary" id="saveOpening">Сохранить дебют</button><div id="openingFeedback" class="small muted" style="margin-top:8px"></div></div><h3>Библиотека дебютов и гамбитов</h3><div id="openLib" class="stack"></div><h3>Мои разработки</h3><div id="myOpenings" class="stack"></div></section>
<section class="page" id="media"><h2>📹 Медиа-центр</h2><div class="card"><div class="row"><b id="twitchTitle">Twitch</b><span class="pill">Прямые эфиры</span></div><p class="muted small">Твой игровой аналог стриминговой платформы.</p><div class="statgrid"><div class="stat"><strong id="followers">0</strong><span class="muted small">Подписчики</span></div><div class="stat"><strong id="viewers">0</strong><span class="muted small">Зрители сейчас</span></div></div><button class="primary" id="streamBtn" style="margin-top:12px">🔴 Начать стрим</button></div><div class="card" style="margin-top:12px"><div class="row"><b id="youtubeTitle">YouTube</b><span class="pill">Видео и нарезки</span></div><p class="muted small">Публикуй лучшие моменты, партии и обучающие ролики.</p><button id="videoBtn">Опубликовать нарезку</button><div class="muted small" id="videoResult" style="margin-top:9px">Пока нет опубликованных видео.</div></div><div class="notice" style="margin-top:12px">Чем выше качество игры и интереснее контент, тем быстрее растёт аудитория.</div></section>
<section class="page" id="room"><h2>🏠 Твоя комната</h2><div class="card"><div style="font-size:65px;text-align:center;padding:20px">🛏️ 💻 ♟️</div><h3 id="roomName">Маленькая комната новичка</h3><p class="muted small">Улучшай оборудование, чтобы повышать качество стримов и удобство тренировок.</p><div class="statgrid"><div class="stat"><strong id="pcLevel">1</strong><span class="muted small">Уровень ПК</span></div><div class="stat"><strong id="roomLevel">1</strong><span class="muted small">Уровень комнаты</span></div></div></div><div id="upgrades" class="stack" style="margin-top:12px"></div></section>
<section class="page" id="tournaments"><h2>🌍 Турниры</h2><div class="notice">Турнирные призы выплачиваются игровой валютой. Реальных денежных ставок и платежей нет.</div><div class="card" style="margin-top:12px"><b>Онлайн · Кубок новичков</b><p class="muted small">Для рейтинга 200–800 · 3 партии · виртуальный приз 100 $</p><button class="primary" id="onlineCup">Зарегистрироваться</button></div><div class="card" style="margin-top:10px"><b>Офлайн · Городской открытый турнир</b><p class="muted small">Физический турнир в игровом мире. Требуется рейтинг 600 и взнос 50 $ игровой валюты.</p><button id="offlineCup">Проверить допуск</button></div><div class="card" style="margin-top:10px"><b>Национальный чемпионат</b><p class="muted small">Требуется рейтинг 1600 и квалификация.</p><button disabled>Пока недоступен</button></div><div class="card" style="margin-top:10px"><b>🌍 Мировой турнир</b><p class="muted small">Только для гроссмейстеров от 2500 Elo. Призовой фонд до сотен тысяч $. Раз в 10 игровых дней.</p><button class="primary" id="worldCup">Участвовать</button></div><div id="tournamentResult" class="muted small" style="margin-top:12px"></div></section>
<section class="page" id="profile"><h2>👤 Персонаж и никнеймы</h2><div class="row"><div class="avatar" id="avatarPreview">♟️</div><div style="flex:1"><b id="profileName">Новый игрок</b><div class="muted small" id="profileDetails">Возраст 16 · Россия</div></div></div>
<h3>Внешность персонажа</h3>
<div class="row" style="justify-content:flex-start;margin:6px 0 10px"><div class="face-preview" id="profileFacePreview" style="width:110px;height:110px"></div><div class="muted small">Меняй внешность в любое время — сохранится вместе с карьерой.</div></div>
<div class="face-grid">
 <div class="field"><label>Тон кожи</label><select id="pFaceSkin"><option value="#f1c7a5">Светлый</option><option value="#d99b72">Средний</option><option value="#986342">Смуглый</option><option value="#613d30">Тёмный</option></select></div>
 <div class="field"><label>Причёска</label><select id="pFaceHair"><option value="short">Короткая</option><option value="spiky">Ёжик</option><option value="long">Длинная</option><option value="none">Без волос</option></select></div>
 <div class="field"><label>Цвет волос</label><select id="pFaceHairColor"><option value="#25212a">Чёрный</option><option value="#70452d">Коричневый</option><option value="#d7b66a">Блонд</option><option value="#a9b4c4">Серый</option><option value="#b64b4b">Рыжий</option></select></div>
 <div class="field"><label>Цвет глаз</label><select id="pFaceEyes"><option value="#4b83b8">Голубые</option><option value="#4d8a56">Зелёные</option><option value="#49332a">Карие</option><option value="#777777">Серые</option></select></div>
</div>
<div class="field"><label>Никнейм в приложении</label><div class="handle-row"><input id="playerName" value="Новый игрок" maxlength="22"><button type="button" id="rollGameNick">🎲</button></div></div>
<div class="field"><label>Никнейм YouTube</label><div class="handle-row"><input id="youtubeHandle" maxlength="22"><button type="button" id="rollYoutubeNick">🎲</button></div></div>
<div class="field"><label>Никнейм Twitch</label><div class="handle-row"><input id="twitchHandle" maxlength="22"><button type="button" id="rollTwitchNick">🎲</button></div></div>
<div class="field"><label>Возраст</label><input id="age" type="number" min="6" max="80" value="16"></div><div class="field"><label>Страна</label><select id="country"><option>Россия</option><option>Узбекистан</option><option>США</option><option>Англия</option><option>Индия</option><option>Германия</option><option>Другая</option></select></div><div class="field"><label>Внешность / аватар</label><select id="avatarChoice"><option value="♟️">Шахматист</option><option value="🧑🏻">Персонаж 1</option><option value="🧑🏽">Персонаж 2</option><option value="🧑🏿">Персонаж 3</option><option value="👩🏻">Персонаж 4</option><option value="🧑‍🎓">Ученик</option></select></div><div class="notice small">Никнеймы и внешность можно менять в любой момент. 🎲 генерирует новый случайный вариант.</div><button class="primary" id="saveProfile">Сохранить персонажа</button></section>
<section class="page" id="review"><h2>🎬 Разбор партий</h2>
<div class="field"><label>Партия</label><select id="revGame"></select></div>
<button id="revPgn">⬇ Скачать партию (PGN)</button><div class="card" id="revAnalysis" style="margin-top:10px"></div>
<h3>🎞 Студия (мини-Photoshop)</h3>
<div class="card stack">
<button class="primary" id="revThumb">🖼 Создать превью</button>
<div class="field"><label>Название ролика · 5 вариантов</label><select id="revTitle"></select></div>
<label style="display:flex;gap:8px;align-items:center;color:var(--text);font-size:14px"><input type="checkbox" id="revBest" style="width:auto"> Только лучшие моменты</label>
<canvas id="revCanvas" width="1280" height="720" style="width:100%;border-radius:12px;background:#0d1729"></canvas>
<div class="row" style="gap:8px;flex-wrap:wrap"><button id="revThumbDl" disabled>⬇ Превью PNG</button><button class="primary" id="revRender">🎬 Отрендерить видео</button></div>
<div class="progress"><span id="revProg" style="width:0"></span></div>
<div class="small muted" id="revNote">Сыграй партию, выбери её здесь и сделай превью или видео для YouTube.</div>
<a id="revVideoDl" class="primary" style="display:none;text-align:center;padding:11px;border-radius:11px;color:#fff;text-decoration:none">⬇ Скачать видео (.webm)</a></div></section>
<section class="page" id="notifs"><h2>🔔 Уведомления</h2><div id="notifList" class="stack"></div></section><section class="page" id="settings"><h2>⚙️ Настройки</h2><div class="field"><label>Язык интерфейса</label><select id="language"><option value="ru">Русский</option><option value="en">English</option></select></div><div class="field"><label>Дизайн интерфейса</label><select id="uiTheme"><option value="dark">Тёмно-синий</option><option value="bw">Чёрно-белый</option></select></div>
<div class="field"><label>Цвета доски</label><select id="boardTheme"><option value="platform">По платформе</option><option value="classic">Классическая</option><option value="blue">Сине-серая</option><option value="green">Зелёная</option><option value="bw">Чёрно-белая</option></select></div>
<div class="field"><label>Дизайн фигур</label><select id="pieceSet"><option value="cburnett">Классика (Lichess)</option><option value="merida">Merida</option><option value="alpha">Alpha</option><option value="pixel">Пиксельные</option><option value="fantasy">Fantasy</option><option value="staunty">Staunty</option><option value="celtic">Celtic</option><option value="anarcandy">Anarcandy</option><option value="unicode">Свой стиль (цвета ниже)</option></select></div>
<div class="face-grid"><div class="field"><label>Белые фигуры (свой стиль)</label><input type="color" id="pieceW" style="height:42px;padding:3px"></div><div class="field"><label>Чёрные фигуры (свой стиль)</label><input type="color" id="pieceB" style="height:42px;padding:3px"></div></div><button class="primary" id="saveSettings">Применить настройки</button><h3>Сохранение</h3><p class="muted small">Прогресс автоматически сохраняется в браузере на этом устройстве.</p><button id="reset">Начать новую карьеру</button></section>
</main>
<aside class="rightcol">
<div class="panel"><h2>Профиль</h2><div class="row"><div class="avatar" id="miniAvatar">♟️</div><div style="flex:1"><b id="miniName">Новый игрок</b><div class="muted small" id="miniTitle">Новичок</div></div></div><div class="statgrid" style="margin-top:13px"><div class="stat"><strong id="rightElo">250</strong><span class="muted small">Elo</span></div><div class="stat"><strong id="money">500</strong><span class="muted small">Баланс $</span></div></div></div>
<div class="panel"><h2>Навыки</h2><div id="miniSkills" class="stack"></div></div>
<div class="panel"><h2>Игровое время</h2><div class="row"><b id="clock">08:00</b><span class="muted small" id="dayCount">День 1</span></div><div class="progress" style="margin:10px 0"><span id="dayProgress" style="width:0%"></span></div><button id="advance" style="width:100%">⏩ +1 игровой час</button><p class="muted small">20 минут реального времени = 24 игровых часа.</p></div>
</aside>
</div><footer>Chess Life Simulator · Pre-Alpha 1.0 · Прогресс хранится локально</footer>
<script>
const $=id=>document.getElementById(id);
let state={name:"Новый игрок",age:16,country:"Россия",avatar:"♟️",elo:250,cash:500,day:1,minutes:0,wins:0,games:0,rep:0,followers:0,viewers:0,stream:false,videos:0,pc:1,room:1,lichessElo:250,tournamentsPlayed:0,podiumFinishes:0,hintsEnabled:true,customMarks:[],skills:{tactics:5,strategy:5,openings:5,endgame:5,calculation:5},language:"ru",gameNick:"",youtubeNick:"",twitchNick:"",platform:"lichess",ratings:{lichess:250,chesscom:null},pGames:{lichess:0,chesscom:0},proChess:false,cupDay:0,videoDay:0,videoCount:0,streamDay:0,history:[],mind:0,hintLvl:0,unlockOpen:false,unlockGambit:false,learned:[],plan:null,notifs:[],worldDay:-99,pieceFix:0,ui:"dark",boardTheme:"platform",pieceSet:"cburnett",pieceW:"#ffffff",pieceB:"#111111",setupDone:false,boardZoom:100,face:{skin:"#f1c7a5",hair:"short",hairColor:"#25212a",eyes:"#4b83b8"},customOpenings:[]};
try{state={...state,...JSON.parse(localStorage.getItem("chessLifeSave")||"{}")}}catch(e){}
state.face={skin:"#f1c7a5",hair:"short",hairColor:"#25212a",eyes:"#4b83b8",...(state.face||{})};state.customOpenings=state.customOpenings||[];state.tournamentsPlayed=state.tournamentsPlayed||0;state.podiumFinishes=state.podiumFinishes||0;state.hintLvl=Math.max(0,Math.min(5,state.hintLvl||0));try{if(!JSON.parse(localStorage.getItem("chessLifeSave")||"{}").ratings)state.ratings={lichess:state.elo,chesscom:null}}catch(e){}if(!state.proChess||state.ratings.chesscom==null)state.platform="lichess";state.elo=state.ratings[state.platform];if(!state.pieceFix){state.pieceFix=1;state.pieceSet="unicode"}state.learned=state.learned||[];state.notifs=state.notifs||[];
state.skills={tactics:5,strategy:5,openings:5,endgame:5,calculation:5,...(state.skills||{})};
let boardZoom=Math.max(70,Math.min(115,Number(state.boardZoom)||100));
let annotationMode=false, annotationStart=null, suppressBoardClick=false;
let game=window.Chess?new Chess():null, selected=null, legal=[], flipped=false, boardSize=100, lastMove=null, currentOpponent=300, oppNick="", oppLegend=false, botTimer=null, resolved=false, pendingAnim=null, dragMove=false;
const pieces={w:{k:"♔",q:"♕",r:"♖",b:"♗",n:"♘",p:"♙"},b:{k:"♚",q:"♛",r:"♜",b:"♝",n:"♞",p:"♟"}};
const skillNames={tactics:"Тактика",strategy:"Стратегия",openings:"Дебюты",endgame:"Эндшпиль",calculation:"Расчёт вариантов"};
function generateNickname(){
 const a=["Blue","Rapid","Quiet","Royal","Nova","Pixel","Lucky","Silver","Brave","Frost","Sunny","Shadow","Smart","Turbo","Golden","Neon","Calm","Mighty","Swift","Cosmic"];
 const b=["Knight","Rook","Bishop","Pawn","Check","Mate","Gambit","Castle","Falcon","Comet","Tiger","Wolf","Fox","Dragon","Storm","Orbit","Spark","Ace","Player","Chess"];
 const suffix=Math.random()<.62?String(10+Math.floor(Math.random()*90)):"";
 return a[Math.floor(Math.random()*a.length)]+b[Math.floor(Math.random()*b.length)]+suffix;
}
function setRandomNick(id){const el=$(id);if(el)el.value=generateNickname()}
function cleanNick(v,fallback){v=String(v||"").trim().replace(/^@+/,"").replace(/\s+/g,"");return (v||fallback||generateNickname()).slice(0,22)}
function updateBoardZoom(){
 const stage=$("boardStage"),board=$("board");if(!stage||!board)return;
 const available=Math.max(220,stage.clientWidth-4);
 const heightLimit=Math.max(260,Math.min(window.innerHeight*.74,760));
 const base=Math.min(available,heightLimit);
 const width=Math.round(Math.min(available,860,Math.max(220,base*boardZoom/100)));
 board.style.width=width+"px";board.style.height=width+"px";
 if($("boardZoom"))$("boardZoom").value=boardZoom;
 if($("zoomLabel"))$("zoomLabel").textContent=boardZoom+"%";playAnim();
}
function faceSVG(face=state.face){
 const f={...state.face,...(face||{})};
 const hair = f.hair==='none' ? '' :
  f.hair==='long' ? `<path d="M18 44 Q10 6 50 7 Q90 6 82 44 L80 90 Q70 94 66 84 L64 52 Q50 46 36 52 L34 84 Q30 92 20 88Z" fill="${f.hairColor}"/><path d="M24 40 Q22 16 50 14 Q78 16 76 40" fill="none" stroke="#00000033" stroke-width="2"/><path d="M20 60 Q18 80 22 92" stroke="#00000022" stroke-width="2" fill="none"/>` :
  f.hair==='spiky' ? `<path d="M20 36 L24 12 L34 24 L42 8 L50 22 L58 8 L66 24 L76 12 L80 36 Q50 22 20 36Z" fill="${f.hairColor}"/><path d="M26 30 L30 18 M40 26 L44 14 M56 26 L60 14 M70 30 L74 18" stroke="#00000022" stroke-width="2"/>` :
  `<path d="M19 40 Q14 7 50 8 Q86 7 81 40 Q70 22 50 23 Q30 22 19 40Z" fill="${f.hairColor}"/><path d="M24 34 Q24 14 50 13 Q76 14 76 34" fill="none" stroke="#00000026" stroke-width="2"/>`;
 return `<svg viewBox="0 0 100 100" aria-label="Лицо персонажа">
  <defs>
   <radialGradient id="skinG" cx="42%" cy="32%" r="72%">
    <stop offset="0%" stop-color="${f.skin}"/>
    <stop offset="70%" stop-color="${f.skin}"/>
    <stop offset="100%" stop-color="#00000018"/>
   </radialGradient>
   <radialGradient id="cheekG" cx="50%" cy="50%" r="50%">
    <stop offset="0%" stop-color="#ff8a8a55"/><stop offset="100%" stop-color="#ff8a8a00"/>
   </radialGradient>
  </defs>
  <rect width="100" height="100" fill="#263b5e"/>
  <path d="M18 100 Q20 74 50 74 Q80 74 82 100" fill="#4b83c9"/>
  <path d="M44 74 Q50 80 56 74 L56 82 Q50 87 44 82Z" fill="${f.skin}"/>
  <ellipse cx="20" cy="50" rx="5" ry="7" fill="url(#skinG)" stroke="#00000018"/>
  <ellipse cx="80" cy="50" rx="5" ry="7" fill="url(#skinG)" stroke="#00000018"/>
  <ellipse cx="50" cy="47" rx="29" ry="35" fill="url(#skinG)" stroke="#00000022"/>
  <ellipse cx="32" cy="58" rx="9" ry="6" fill="url(#cheekG)"/>
  <ellipse cx="68" cy="58" rx="9" ry="6" fill="url(#cheekG)"/>
  <path d="M30 41 Q37 36.5 44 41" fill="none" stroke="${f.hairColor}" stroke-width="2.4" stroke-linecap="round"/>
  <path d="M56 41 Q63 36.5 70 41" fill="none" stroke="${f.hairColor}" stroke-width="2.4" stroke-linecap="round"/>
  <ellipse cx="37" cy="50" rx="5" ry="5.8" fill="#fff" stroke="#00000033" stroke-width=".8"/>
  <ellipse cx="63" cy="50" rx="5" ry="5.8" fill="#fff" stroke="#00000033" stroke-width=".8"/>
  <circle cx="37" cy="50" r="3" fill="${f.eyes}"/>
  <circle cx="63" cy="50" r="3" fill="${f.eyes}"/>
  <circle cx="37" cy="50" r="1.3" fill="#000"/>
  <circle cx="63" cy="50" r="1.3" fill="#000"/>
  <circle cx="35.8" cy="48.8" r="1" fill="#fff" opacity=".95"/>
  <circle cx="61.8" cy="48.8" r="1" fill="#fff" opacity=".95"/>
  <path d="M32 45 Q37 43 42 45" fill="none" stroke="#00000030" stroke-width=".8"/>
  <path d="M58 45 Q63 43 68 45" fill="none" stroke="#00000030" stroke-width=".8"/>
  <path d="M50 50 Q52 58 49 61 Q47 63.5 45.5 61.5" fill="none" stroke="#00000030" stroke-width="1.7" stroke-linecap="round"/>
  <circle cx="45" cy="61.5" r="1" fill="#00000030"/>
  <circle cx="33" cy="54" r=".8" fill="#8a5a3a66"/>
  <circle cx="35.5" cy="56" r=".8" fill="#8a5a3a66"/>
  <circle cx="31" cy="56" r=".8" fill="#8a5a3a66"/>
  <circle cx="65" cy="55" r=".8" fill="#8a5a3a66"/>
  <circle cx="67.5" cy="53.5" r=".8" fill="#8a5a3a66"/>
  <circle cx="69" cy="56" r=".8" fill="#8a5a3a66"/>
  <path d="M42 68 Q50 74 58 68" fill="none" stroke="#874d48" stroke-width="2.4" stroke-linecap="round"/>
  <path d="M43 68 Q50 71 57 68" fill="#874d4822"/>
  ${hair}
 </svg>`;
}
function drawFace(el){if(!el)return;el.innerHTML=faceSVG();}
function readFace(){
 state.face={skin:$('faceSkin')?.value||state.face.skin,hair:$('faceHair')?.value||state.face.hair,hairColor:$('faceHairColor')?.value||state.face.hairColor,eyes:$('faceEyes')?.value||state.face.eyes};
 drawFace($('setupFacePreview'));drawFace($('avatarPreview'));drawFace($('miniAvatar'));drawFace($('streamFace'));drawFace($('profileFacePreview'));
}
function updateOpeningAccess(){const ok=state.elo>=2500&&(state.tournamentsPlayed||0)>=5&&(state.podiumFinishes||0)>=1;$('openingEditor').classList.toggle('opening-locked',!ok);$('openingLock').textContent=ok?'Доступ открыт! Создавай собственные дебюты и гамбиты.':`Создание собственного дебюта откроется при выполнении всех условий: 2500 Elo · 5 сыгранных турниров · хотя бы одно место в топ-3. Сейчас: ${state.elo}/2500 Elo · ${state.tournamentsPlayed||0}/5 турниров · ${state.podiumFinishes||0}/1 призовое место.`;$('saveOpening').disabled=!ok;$('myOpenings').innerHTML=(state.customOpenings||[]).map(o=>`<div class="card"><b>${escapeHTML(o.name)}</b><div class="small muted">${escapeHTML(o.moves)}</div></div>`).join('')||'<div class="muted small">Пока нет собственных дебютов.</div>'}
function escapeHTML(v){return String(v).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function showHintArrow(move){let old=$('hintSvg');if(old)old.remove();if(!move||!state.hintsEnabled)return;
 const NS='http://www.w3.org/2000/svg',svg=document.createElementNS(NS,'svg');svg.setAttribute('id','hintSvg');svg.setAttribute('class','hint-overlay');svg.setAttribute('viewBox','0 0 800 800');
 const pos=sq=>{let f=sq.charCodeAt(0)-97,r=8-Number(sq[1]);if(flipped){f=7-f;r=7-r}return{x:f*100+50,y:r*100+50}};
 const a=pos(move.from),b=pos(move.to),dx=b.x-a.x,dy=b.y-a.y,L=Math.hypot(dx,dy)||1,R=34,ex=b.x-dx/L*R,ey=b.y-dy/L*R;
 const mk=(t,at)=>{const e=document.createElementNS(NS,t);for(const k in at)e.setAttribute(k,at[k]);svg.appendChild(e)};
 mk('line',{x1:a.x,y1:a.y,x2:ex,y2:ey,stroke:'#ffad22','stroke-width':6,'stroke-linecap':'round',opacity:.9});
 mk('circle',{cx:b.x,cy:b.y,r:R,fill:'none',stroke:'#ffad22','stroke-width':6,opacity:.9});
 $('board').appendChild(svg)}
function renderAnnotations(){
 let board=$('board'),old=$('annotationSvg');if(old)old.remove();if(!state.customMarks?.length)return;
 let svg=document.createElementNS('http://www.w3.org/2000/svg','svg');svg.id='annotationSvg';svg.setAttribute('class','annotation-overlay');svg.setAttribute('viewBox','0 0 800 800');
 const pos=sq=>{let f=sq.charCodeAt(0)-97,r=8-Number(sq[1]);if(flipped){f=7-f;r=7-r}return{x:f*100,y:r*100}};
 state.customMarks.forEach(m=>{let a=pos(m.from),b=pos(m.to),rect=document.createElementNS(svg.namespaceURI,'rect');rect.setAttribute('x',Math.min(a.x,b.x)+4);rect.setAttribute('y',Math.min(a.y,b.y)+4);rect.setAttribute('width',Math.abs(a.x-b.x)+92);rect.setAttribute('height',Math.abs(a.y-b.y)+92);rect.setAttribute('rx','12');rect.setAttribute('class','annotation-rect');svg.appendChild(rect)});board.appendChild(svg);
}
function saveRectangle(from,to){if(!from||!to||from===to)return;state.customMarks=state.customMarks||[];state.customMarks.push({from,to});if(state.customMarks.length>30)state.customMarks.shift();save();renderAnnotations()}
function refreshHintState(){
 let btn=$('hintToggle');if(btn){btn.textContent=state.hintsEnabled?'✨ Подсказки: ВКЛ':'✨ Подсказки: ВЫКЛ';btn.className=state.hintsEnabled?'hint-toggle-on':'hint-toggle-off'}
 let el=$('twoHintsStatus');if(el)el.textContent=`Уровень подсказок: ${state.hintLvl||0}/5. Собственный дебют: ${state.elo>=2500&&(state.tournamentsPlayed||0)>=5&&(state.podiumFinishes||0)>=1?'доступен':'нужны 2500 Elo, 5 турниров и одно место в топ-3'}.`;
}
function greedyHint(){let moves=game.moves({verbose:true});let value={p:1,n:3,b:3,r:5,q:9};let scored=moves.map(m=>{let score=0;if(m.captured)score+=value[m.captured]*2.2;if(m.flags.includes('c'))score+=1.5;if(m.promotion)score+=8;let toFile=m.to.charCodeAt(0)-97,toRank=Number(m.to[1]);score+=(3.5-Math.abs(3.5-toFile))*.16+(3.5-Math.abs(3.5-toRank))*.16;if(m.piece==='n'||m.piece==='b')score+=.2;return {m,score}}).sort((a,b)=>b.score-a.score);return scored[0]?.m}
function completeSetup(){
 state.gameNick=cleanNick($("setupGameNick").value,generateNickname());
 state.youtubeNick=cleanNick($("setupYoutubeNick").value,generateNickname());
 state.twitchNick=cleanNick($("setupTwitchNick").value,generateNickname());
 state.name=state.gameNick;readFace();state.platform="lichess";if(state.games===0&&state.elo<=400){state.elo=Number($("setupStartElo").value)||250;state.ratings.lichess=state.elo}state.setupDone=true;
 save();$("setupOverlay").classList.add("hidden");populateProfileFields();refresh();updateBoardZoom();updateOpeningAccess();
}
function populateProfileFields(){
 $("faceSkin").value=state.face.skin;$("faceHair").value=state.face.hair;$("faceHairColor").value=state.face.hairColor;$("faceEyes").value=state.face.eyes;drawFace($("setupFacePreview"));
 const pf=$("pFaceSkin");if(pf){pf.value=state.face.skin;$("pFaceHair").value=state.face.hair;$("pFaceHairColor").value=state.face.hairColor;$("pFaceEyes").value=state.face.eyes;drawFace($("profileFacePreview"))}
 $("playerName").value=state.gameNick||state.name;
 $("youtubeHandle").value=state.youtubeNick||"";$("twitchHandle").value=state.twitchNick||"";
 $("age").value=state.age;$("country").value=state.country;$("avatarChoice").value=state.avatar;
 $("setupGameNick").value=state.gameNick||state.name||generateNickname();
 $("setupYoutubeNick").value=state.youtubeNick||generateNickname();$("setupTwitchNick").value=state.twitchNick||generateNickname();
 $("setupStartElo").value=state.elo<=250?"250":"400";
}
function toggleBoardFullscreen(){
 const wrap=$("boardwrap");
 if(document.fullscreenElement){document.exitFullscreen?.();return}
 if(wrap.requestFullscreen){wrap.requestFullscreen().catch(()=>wrap.classList.toggle("fullboard"));}
 else wrap.classList.toggle("fullboard");
 setTimeout(updateBoardZoom,180);
}
function save(){state.boardZoom=boardZoom;localStorage.setItem("chessLifeSave",JSON.stringify(state))}
function title(){let e=state.elo;return e<600?"Начинающий шахматист":e<1000?"Любитель":e<1400?"Клубный игрок":e<1800?"Кандидат в мастера":e<2200?"Мастер-кандидат":e<2300?"Мастер ФИДЕ":e<2400?"Международный мастер":"Гроссмейстер (игровая ступень)"}
function refresh(){renderPlatform();renderMind();renderNotifs();renderLib();
 refreshHintState();
 $("dayPill").textContent=`День ${state.day} · ${String(Math.floor(state.minutes/60)).padStart(2,"0")}:${String(state.minutes%60).padStart(2,"0")}`;
 $("eloPill").textContent="Elo "+state.elo;$("cashPill").textContent="$ "+state.cash;
 $("careerElo").textContent=state.elo;$("rightElo").textContent=state.elo;$("money").textContent=state.cash;$("wins").textContent=state.wins;$("games").textContent=state.games;$("rep").textContent=state.rep;
 $("miniName").textContent=state.gameNick||state.name;$("profileName").textContent=state.gameNick||state.name;$("miniTitle").textContent=title();$("profileDetails").textContent=`Возраст ${state.age} · ${state.country}`;
 $("followers").textContent=state.followers;$("viewers").textContent=state.viewers;
 if($("streamBtn"))$("streamBtn").title="Аккаунт Twitch: @"+(state.twitchNick||"не задан");
 $("twitchTitle").textContent="Twitch · @"+(state.twitchNick||"—");
 $("youtubeTitle").textContent="YouTube · @"+(state.youtubeNick||"—");
 drawFace($("miniAvatar"));drawFace($("avatarPreview"));drawFace($("profileFacePreview"));$("followers").textContent=state.followers;$("viewers").textContent=state.viewers;
 $("pcLevel").textContent=state.pc;$("roomLevel").textContent=state.room;$("miniSkills").innerHTML="";
 Object.entries(state.skills).forEach(([k,v])=>{$("miniSkills").innerHTML+=`<div><div class="row small"><span>${skillNames[k]}</span><b>${v}/100</b></div><div class="bar"><i style="width:${v}%"></i></div></div>`});
 $("skills").innerHTML=Object.entries(state.skills).map(([k,v])=>`<div class="card"><div class="row"><b>${skillNames[k]}</b><b>${v}/100</b></div><div class="bar" style="margin:8px 0"><i style="width:${v}%"></i></div><button onclick="$('skillChoice').value='${k}';$('trainBtn').click()">Тренировать · 20 $</button></div>`).join("");
 $("titleName").textContent=title();let target=state.elo<600?600:state.elo<1000?1000:state.elo<1400?1400:state.elo<1800?1800:state.elo<2200?2200:state.elo<2300?2300:state.elo<2400?2400:2500;$("titleElo").textContent=`${state.elo} / ${target}`;$("titleBar").style.width=Math.min(100,state.elo/target*100)+"%";
 $("clock").textContent=`${String(Math.floor(state.minutes/60)).padStart(2,"0")}:${String(state.minutes%60).padStart(2,"0")}`;$("dayCount").textContent="День "+state.day;$("dayProgress").style.width=(state.minutes/1440*100)+"%";
 $("roomName").textContent=state.room<3?"Маленькая комната новичка":state.room<6?"Уютная игровая комната":"Профессиональная студия";
 $("upgrades").innerHTML=[["Улучшить компьютер", "pc",150],["Обновить комнату","room",250]].map(([n,k,c])=>`<div class="card row"><div><b>${n}</b><div class="muted small">Уровень ${state[k]} · ${c*state[k]} $</div></div><button onclick="upgrade('${k}',${c*state[k]})">Улучшить</button></div>`).join("");
 $("careerTasks").innerHTML=`<div class="card">Сыграть 3 партии <span class="muted small"> · ${Math.min(state.games,3)}/3</span></div><div class="card">Набрать 10 подписчиков <span class="muted small"> · ${Math.min(state.followers,10)}/10</span></div><div class="card">Провести тренировку <span class="muted small"> · см. тренировочный центр</span></div>`;
 $("streamBtn").textContent=state.stream?"⏹ Завершить стрим":"🔴 Начать стрим";updateOpeningAccess();updateStreamUI();
}
const PRO_PRICE=800;
function platName(p){return p==="chesscom"?"Chess.com Pro":"Lichess"}
function addRating(d){let p=state.platform;state.ratings[p]=Math.max(100,(state.ratings[p]||250)+d);state.elo=state.ratings[p]}
function renderPlatform(){let p=state.platform;applyLook();$("platName").textContent="♟ "+platName(p);$("platSub").textContent=(p==="chesscom"?"Про-платформа · призы выше · ":"Бесплатная платформа · ")+"рейтинг: "+state.elo;$("platformSelect").options[1].textContent=state.proChess?"Chess.com Pro":"Chess.com Pro 🔒";$("platformSelect").value=p;$("buyPro").style.display=state.proChess?"none":""}
function platNote(t){let n=$("platNote");n.textContent=t;n.style.display=t?"":"none"}
$("platformSelect").onchange=e=>{let p=e.target.value;if(p==="chesscom"&&!state.proChess){e.target.value=state.platform;platNote(`Chess.com доступен только в Pro-версии: купи её за ${PRO_PRICE} $.`);return}if(p===state.platform)return;platNote("");state.platform=p;if(state.ratings[p]==null)state.ratings[p]=state.ratings.lichess;state.elo=state.ratings[p];save();newGame();refresh()};
$("buyPro").onclick=()=>{if(state.cash<PRO_PRICE){platNote(`Не хватает денег: нужно ${PRO_PRICE} $, у тебя ${state.cash} $.`);return}state.cash-=PRO_PRICE;state.proChess=true;state.ratings.chesscom=state.ratings.lichess;platNote("Chess.com Pro куплен! Теперь платформу можно выбрать в списке.");save();refresh()};
function playAnim(){if(!pendingAnim)return;const {from,to}=pendingAnim;pendingAnim=null;
 const a=document.querySelector(`[data-square="${from}"]`),b=document.querySelector(`[data-square="${to}"]`);if(!a||!b)return;
 const el=b.querySelector(".piece-img")||[...b.children].find(c=>c.tagName==="SPAN"&&!c.classList.contains("coord"));if(!el)return;
 const ra=a.getBoundingClientRect(),rb=b.getBoundingClientRect();
 el.style.transition="none";el.style.zIndex=20;el.style.transform=`translate(${ra.left-rb.left}px,${ra.top-rb.top}px)`;el.getBoundingClientRect();
 el.style.transition="transform .3s cubic-bezier(.22,.8,.25,1)";el.style.transform="translate(0,0)"}
function upgrade(k,c){if(state.cash<c){alert("Не хватает игровой валюты!");return}state.cash-=c;state[k]++;state.rep+=2;save();refresh()}
function renderBoard(){
 if(!game)return;let board=game.board(),el=$("board");el.innerHTML="";
 let files=flipped?["h","g","f","e","d","c","b","a"]:["a","b","c","d","e","f","g","h"];
 let ranks=flipped?[1,2,3,4,5,6,7,8]:[8,7,6,5,4,3,2,1];
 ranks.forEach((r,ri)=>files.forEach((f,fi)=>{
  let sq=f+r,p=board[8-r][f.charCodeAt(0)-97],d=document.createElement("div");
  d.className="square "+(((f.charCodeAt(0)-97+r)%2===1)?"dark":"light");d.dataset.square=sq;
  if(lastMove&&(lastMove.from===sq||lastMove.to===sq))d.classList.add("last");
  if(selected===sq)d.classList.add("selected");if(legal.some(m=>m.to===sq))d.classList.add("legal");if(p)d.classList.add("haspiece");
  if(fi===0){let c=document.createElement("span");c.className="coord";c.textContent=r;d.appendChild(c)}
  if(ri===7){let c=document.createElement("span");c.className="coord";c.style.cssText="left:auto;right:4px;top:auto;bottom:1px";c.textContent=f;d.appendChild(c)}
  if(p){
   const color=p.color==="w"?"w":"b",type=p.type.toUpperCase();
   let img=document.createElement("img");img.className="piece-img";img.alt=(p.color==="w"?"Белая ":"Чёрная ")+({k:"король",q:"ферзь",r:"ладья",b:"слон",n:"конь",p:"пешка"}[p.type]);
   img.draggable=false;
   img.src=pieceSrc(color,type);
   img.onerror=()=>{img.onerror=null;img.src=pieceSrc(color,type,true)};
   d.appendChild(img);
  }
  el.appendChild(d);
 }));
 $("turnText").textContent=game.turn()==="w"?"Ваш ход · Белые":"Ход соперника · Чёрные";
 renderAnnotations();
 if(state.hintsEnabled&&game.turn()==="w"&&!game.game_over()){let autoMove=chooseHintMove();if(autoMove)showHintArrow(autoMove)}else{let hint=$("hintSvg");if(hint)hint.remove()}
 updateBoardZoom();
}
function makePlayerMove(from,to){
 if(!game||game.game_over()||game.turn()!=="w")return false;
 if(!game.moves({square:from,verbose:true}).some(m=>m.to===to)){selected=null;legal=[];renderBoard();return false}
 let mv=game.move({from,to,promotion:"q"});if(!mv)return false;
 lastMove=mv;selected=null;legal=[];let hint=$("hintSvg");if(hint)hint.remove();if(!dragMove)pendingAnim={from:mv.from,to:mv.to};renderBoard();updateMoves();
 if(!game.game_over())botTimer=setTimeout(botMove,550);else finishGame();return true;
}
function clickSquare(sq){if(!game||game.game_over()||game.turn()!=="w")return;let piece=game.get(sq);if(selected&&legal.some(m=>m.to===sq)){makePlayerMove(selected,sq);return}
 if(piece&&piece.color===game.turn()){selected=sq;legal=game.moves({square:sq,verbose:true});}else{selected=null;legal=[]}renderBoard()}
const OPP_TIERS=[
 {min:100,max:500,  name:"Лёгкий бот",    depth:1, smart:0.25, legend:false},
 {min:500,max:1000, name:"Хороший бот",   depth:1, smart:0.50, legend:false},
 {min:1000,max:1700,name:"Улучшенный бот",depth:2, smart:0.75, legend:false},
 {min:1700,max:2000,name:"Сложный бот",   depth:2, smart:0.90, legend:false},
 {min:2000,max:9999,name:"Очень сложный", depth:3, smart:0.97, legend:true}
];
function oppTier(e){for(const t of OPP_TIERS)if(e>=t.min&&e<t.max)return t;return OPP_TIERS[OPP_TIERS.length-1]}
function botMove(){if(!game||game.game_over()||game.turn()!=="b")return;let moves=game.moves({verbose:true});if(!moves.length){finishGame();return}
 const tier=oppTier(currentOpponent);let move;const h=game.history(),pl=state.plan;
 if(pl&&h.length<pl.moves.length&&h.every((x,i)=>x===pl.moves[i])&&Math.random()<Math.max(.15,.6-currentOpponent/6000))move=moves.find(m=>m.san===pl.moves[h.length]);
 if(!move&&Math.random()<tier.smart){try{move=bestMove(game,tier.depth)}catch(e){}}
 if(!move)move=moves[Math.floor(Math.random()*moves.length)];
 lastMove=game.move({from:move.from,to:move.to,promotion:"q"});pendingAnim={from:move.from,to:move.to};renderBoard();updateMoves();if(game.game_over())finishGame()}
function updateMoves(){let h=game.history();let out="";for(let i=0;i<h.length;i+=2)out+=`${Math.floor(i/2)+1}. ${h[i]||""} ${h[i+1]||""}<br>`;$("moves").innerHTML=out||"Ходы появятся здесь.";$("statusText").textContent=game.in_check()?"Шах!":game.game_over()?"Партия завершена":"Игра продолжается"}
function finishGame(){if(resolved)return;resolved=true;const p=state.platform,pn=platName(p),mate=game.in_checkmate(),win=mate&&game.turn()==="b",loss=mate&&!win;
 if(state.stream){state.streamGames=(state.streamGames||0)+1;updateStreamUI();streamChatMsg("system",`Партия #${state.streamGames} завершена.`)}
 const skillBonus=Math.floor(Object.values(state.skills).reduce((a,b)=>a+b,0)/40);
 const tier=oppTier(currentOpponent);
 const diffBonus=oppTier(state.elo)!==tier?6:0;
 const gain=win?(p==="chesscom"?30:22)+(oppLegend?12:0)+Math.floor(Math.random()*8)+skillBonus+diffBonus:0;
 const prize=win?(p==="chesscom"?55:35)+(oppLegend?15:0):0;
 let msg;
 if(win){addRating(gain);state.wins++;state.cash+=prize;state.rep+=2;msg=`Победа! +${gain} Elo (${pn}), +${prize} $`}else msg=loss?"Поражение · рейтинг не меняется":"Ничья · рейтинг не меняется";
 state.pGames[p]=(state.pGames[p]||0)+1;state.games++;state.mind=(state.mind||0)+2;const score=win?1:loss?0:0.5;
 state.history=[{label:`День ${state.day} · ${win?"победа":loss?"поражение":"ничья"} · ${oppNick} ${currentOpponent} · ${pn}`,pgn:game.pgn(),moves:game.history().length,score,opp:currentOpponent,nick:oppNick,legend:oppLegend,d:gain,day:state.day,plat:p},...(state.history||[])].slice(0,20);
 $("statusText").textContent=msg;save();refresh();fillReview();analyzeGame(state.history[0]);maybeEdit(state.history[0],0)}
function newGame(){$("analysisBox").style.display="none";$("coachBox").style.display="none";if(state.plan){state.plan.warned=false;state.plan.done=false}hintCache.fen="";clearTimeout(botTimer);resolved=false;pendingAnim=null;game=new Chess();selected=null;legal=[];lastMove=null;pickOpponent();
 const tierName=oppTier(currentOpponent).name;
 $("opponent").textContent=`Соперник · ${oppNick} · ${currentOpponent} Elo · ${tierName}${oppLegend?" 👑":""} · ${platName(state.platform)}`;$("statusText").textContent="Партия началась";updateMoves();renderBoard();
 if($("mode")&&$("mode").value==="tournament"){$("boardTitle").textContent="🏆 Турнирная партия"}else{$("boardTitle").textContent="Быстрая партия"}}
["faceSkin","faceHair","faceHairColor","faceEyes"].forEach(id=>$(id).addEventListener("change",readFace));
["pFaceSkin","pFaceHair","pFaceHairColor","pFaceEyes"].forEach(id=>{const el=$(id);if(!el)return;el.addEventListener("change",()=>{state.face={...state.face,skin:$("pFaceSkin").value,hair:$("pFaceHair").value,hairColor:$("pFaceHairColor").value,eyes:$("pFaceEyes").value};save();drawFace($("profileFacePreview"));drawFace($("avatarPreview"));drawFace($("miniAvatar"));drawFace($("streamFace"));drawFace($("setupFacePreview"))})});
$("saveOpening").onclick=()=>{if(!(state.elo>=800||state.games>=20))return;let name=$("openingName").value.trim(),pgn=$("openingMoves").value.trim();if(!name||!pgn){$("openingFeedback").textContent="Добавь название и последовательность ходов.";return}let test=new Chess();if(!test.load_pgn(pgn)){ $("openingFeedback").textContent="Не получилось проверить запись. Проверь SAN-ходы и нумерацию.";return}state.customOpenings.push({name,moves:pgn});save();updateOpeningAccess();$("openingFeedback").textContent="Дебют сохранён в твоей коллекции!";$("openingName").value="";$("openingMoves").value=""};
$("newGame").onclick=newGame;$("undoBtn").onclick=()=>{if(game&&!game.game_over()&&game.history().length){clearTimeout(botTimer);game.undo();if(game.turn()==="b")game.undo();lastMove=null;pendingAnim=null;selected=null;legal=[];renderBoard();updateMoves()}};$("flipBtn").onclick=()=>{flipped=!flipped;renderBoard()};
$("sizeUp").onclick=()=>{boardZoom=Math.min(115,boardZoom+5);state.boardZoom=boardZoom;updateBoardZoom();save()};
$("sizeDown").onclick=()=>{boardZoom=Math.max(70,boardZoom-5);state.boardZoom=boardZoom;updateBoardZoom();save()};
$("boardZoom").oninput=e=>{boardZoom=Math.max(70,Math.min(115,+e.target.value||100));state.boardZoom=boardZoom;updateBoardZoom();save()};
$("fullBoard").onclick=toggleBoardFullscreen;
document.addEventListener("fullscreenchange",()=>setTimeout(updateBoardZoom,120));
window.addEventListener("resize",()=>setTimeout(updateBoardZoom,100));
$("hintToggle").onclick=()=>{state.hintsEnabled=!state.hintsEnabled;save();refreshHintState();if(!state.hintsEnabled){let h=$("hintSvg");if(h)h.remove()}else if(game.turn()==="w"){let m=chooseHintMove();if(m)showHintArrow(m)}};
$("drawRectBtn").onclick=()=>{annotationMode=!annotationMode;$("drawRectBtn").classList.toggle("annotation-active",annotationMode);$("drawRectBtn").textContent=annotationMode?"▭ Рисование ВКЛ · проведи по клеткам":"▭ Рисовать прямоугольник";$("board").classList.toggle("annotation-mode",annotationMode)};
$("clearMarksBtn").onclick=()=>{state.customMarks=[];save();renderAnnotations()};
$("trainBtn").onclick=()=>{if(state.cash<20){$("trainNote").textContent="Не хватает денег на тренировку.";return}let k=$("skillChoice").value;state.cash-=20;state.skills[k]=Math.min(100,state.skills[k]+3+Math.floor(Math.random()*3));advanceTime(120);state.rep++;$("trainNote").textContent=`Тренировка завершена! Навык «${skillNames[k]}» улучшен.`;save();refresh()};
function streamChatMsg(who,text){
  const box=$("streamChat");if(!box)return;
  const d=document.createElement("div");d.className="msg";d.innerHTML=`<b>${escapeHTML(who)}</b>: ${escapeHTML(text)}`;
  box.appendChild(d);box.scrollTop=box.scrollHeight;
  while(box.children.length>60)box.removeChild(box.firstChild);
}
const STREAM_FANS=["Kolya_88","ChessFan","Nika_GM","RookLover","PawnStorm","Mixail","Anna_Chess","BishopBoy","DragonQueen","QuietStorm"];
function streamChatBot(){
  if(!state.stream)return;
  streamChatMsg(STREAM_FANS[Math.floor(Math.random()*STREAM_FANS.length)],["Го партию!","Красавчик 🔥","Что за дебют?","+1 зритель","Какой Elo?","Лови лайк 👍","Сыграй блиц!","Удачи!"][Math.floor(Math.random()*8)]);
}
function updateStreamUI(){
  const panel=$("streamPanel");if(!panel)return;
  panel.style.display=state.stream?"block":"none";
  if(state.stream){
    drawFace($("streamFace"));
    if($("streamFaceName"))$("streamFaceName").textContent="@"+(state.twitchNick||"streamer");
    if($("streamGamesPill"))$("streamGamesPill").textContent=`Партий в стриме: ${state.streamGames||0}/3`;
    if($("streamHint"))$("streamHint").textContent=(state.streamGames||0)>=3?"Можно завершать стрим — награда будет начислена.":"Чтобы завершить стрим, сыграй минимум 3 партии.";
  }
}
$("streamBtn").onclick=()=>{
  if(!state.stream){
    state.stream=true;
    state.streamGames=0;
    state.viewers=Math.max(1,Math.floor((state.followers||0)*.08)+Math.floor(Math.random()*5));
    if(state.streamDay!==state.day){state.streamDay=state.day}
    if($("streamChat"))$("streamChat").innerHTML="";
    streamChatMsg("system","🔴 Эфир начался!");
    if(!window._streamChatTimer)window._streamChatTimer=setInterval(streamChatBot,4000);
  } else {
    if((state.streamGames||0)<3){
      if($("streamHint"))$("streamHint").textContent=`Нельзя завершить: сыграно ${state.streamGames||0}/3 партий.`;
      toast(`Чтобы завершить стрим, сыграй ещё ${3-(state.streamGames||0)} партию(и).`);
      return;
    }
    state.stream=false;state.viewers=0;
    const addF=Math.floor((state.pc||1)*2+(state.rep||0)/10+(state.streamGames||0)*3);
    const addC=(state.pc||1)*5+(state.streamGames||0)*4;
    state.followers=(state.followers||0)+addF;
    state.cash=(state.cash||0)+addC;
    toast(`Стрим завершён! +${addF} подписчиков, +${addC} $.`);
    if(window._streamChatTimer){clearInterval(window._streamChatTimer);window._streamChatTimer=null}
    streamChatMsg("system","⏹ Эфир завершён. Спасибо за просмотр!");
  }
  save();refresh();updateStreamUI();
};
$("videoBtn").onclick=()=>{if(state.videoDay!==state.day){state.videoDay=state.day;state.videoCount=0}if(state.videoCount>=2){$("videoResult").textContent="Сегодня уже 2 видео. Новые — завтра.";return}state.videoCount++;state.videos++;maybeEdit((state.history||[]).find(x=>x.score===1),.25);let gain=Math.max(1,Math.floor((state.pc+state.skills.tactics/10)*3));state.followers+=gain;state.cash+=gain*2;$("videoResult").textContent=`Видео опубликовано! +${gain} подписчиков и +${gain*2} $.`;save();refresh()};
$("onlineCup").onclick=()=>{if(state.elo>800){$("tournamentResult").textContent="Этот кубок рассчитан на начинающих игроков. Ищи турнир своего уровня.";return}if(state.cupDay===state.day){$("tournamentResult").textContent="Сегодня ты уже играл турнир. Приходи завтра.";return}state.cupDay=state.day;state.cash+=100;addRating(8);state.games+=3;state.tournamentsPlayed=(state.tournamentsPlayed||0)+1;state.rep+=5;$("tournamentResult").textContent="Ты сыграл виртуальный кубок! Приз +100 $, рейтинг +8 Elo (результат симуляции).";save();refresh()};
$("offlineCup").onclick=()=>{$("tournamentResult").textContent=state.elo>=600&&state.cash>=50?"Допуск получен! В этой демоверсии офлайн-турнир представлен карьерным событием.":"Пока нет допуска: нужно 600 Elo и 50 $.";if(state.elo>=600&&state.cash>=50&&state.cupDay!==state.day){state.cupDay=state.day;state.cash-=50;state.rep+=10;addRating(15);state.tournamentsPlayed=(state.tournamentsPlayed||0)+1;state.podiumFinishes=(state.podiumFinishes||0)+1;$("tournamentResult").textContent+=" Результат: 2-е место, +15 Elo и репутация.";save();refresh()}};
function advanceTime(m){state.minutes+=m;while(state.minutes>=1440){state.minutes-=1440;state.day++;state.stream=false;state.viewers=0}}
$("advance").onclick=()=>{advanceTime(60);save();refresh()};
$("saveProfile").onclick=()=>{state.gameNick=cleanNick($("playerName").value,generateNickname());state.name=state.gameNick;state.youtubeNick=cleanNick($("youtubeHandle").value,generateNickname());state.twitchNick=cleanNick($("twitchHandle").value,generateNickname());state.age=Math.max(6,Math.min(80,+$("age").value||16));state.country=$("country").value;readFace();state.avatar=$("avatarChoice").value;state.setupDone=true;save();refresh();populateProfileFields()};
$("reset").onclick=()=>{if(confirm("Начать новую карьеру? Текущий прогресс будет сброшен.")){localStorage.removeItem("chessLifeSave");location.reload()}};
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>{document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));document.querySelectorAll(".page").forEach(x=>x.classList.remove("active"));b.classList.add("active");$(b.dataset.page).classList.add("active")});
if(!state.gameNick)state.gameNick=state.name&&state.name!=="Новый игрок"?state.name:generateNickname();
if(!state.youtubeNick)state.youtubeNick=generateNickname();if(!state.twitchNick)state.twitchNick=generateNickname();state.name=state.gameNick;
$("language").value=state.language;populateProfileFields();
$("rollSetupGame").onclick=()=>setRandomNick("setupGameNick");$("rollSetupYoutube").onclick=()=>setRandomNick("setupYoutubeNick");$("rollSetupTwitch").onclick=()=>setRandomNick("setupTwitchNick");
$("rollGameNick").onclick=()=>setRandomNick("playerName");$("rollYoutubeNick").onclick=()=>setRandomNick("youtubeHandle");$("rollTwitchNick").onclick=()=>setRandomNick("twitchHandle");
$("startCareer").onclick=completeSetup;
$("setupOverlay").classList.toggle("hidden",!!state.setupDone);
if(!game)$("board").innerHTML="<div class='notice'>Для работы шахматных правил требуется подключение к интернету (загрузка шахматной библиотеки).</div>";
updateBoardZoom();
function updateClock(){const t=`${String(Math.floor(state.minutes/60)).padStart(2,"0")}:${String(state.minutes%60).padStart(2,"0")}`;$("dayPill").textContent=`День ${state.day} · ${t}`;$("clock").textContent=t;$("dayCount").textContent="День "+state.day;$("dayProgress").style.width=(state.minutes/1440*100)+"%"}
let tick=0;setInterval(()=>{const d=state.day;advanceTime(1);if(d!==state.day)refresh();else updateClock();if(++tick%10===0)save()},833);
(function(){const board=$("board");let dr=null;
 const sqAt=(x,y)=>{const e=document.elementFromPoint(x,y),q=e&&e.closest&&e.closest(".square");return q?q.dataset.square:null};
 const sqEl=q=>board.querySelector(`[data-square="${q}"]`);
 const clearHover=()=>board.querySelectorAll(".hover").forEach(x=>x.classList.remove("hover"));
 const markSel=()=>board.querySelectorAll(".square").forEach(d=>{const q=d.dataset.square;d.classList.toggle("selected",q===selected);d.classList.toggle("legal",legal.some(m=>m.to===q))});
 const place=(d,x,y)=>{d.ghost.style.left=(x-d.w/2)+"px";d.ghost.style.top=(y-d.h/2)+"px"};
 function begin(x,y){const s=sqEl(dr.from),el=s&&(s.querySelector(".piece-img")||[...s.children].find(c=>c.tagName==="SPAN"&&!c.classList.contains("coord")));if(!el){dr=null;return}
  const r=el.getBoundingClientRect(),g=el.cloneNode(true);dr.w=r.width*1.15;dr.h=r.height*1.15;
  g.classList.add("drag-ghost");g.style.cssText=`position:fixed;width:${dr.w}px;height:${dr.h}px;margin:0;pointer-events:none;z-index:1000;filter:drop-shadow(0 10px 14px #0009);display:flex;align-items:center;justify-content:center;font-size:${r.height}px;line-height:1;will-change:left,top,transform`;
  document.body.appendChild(g);dr.ghost=g;dr.active=true;s.classList.add("dragsrc");place(dr,x,y)}
 board.addEventListener("pointerdown",e=>{if(e.pointerType==="mouse"&&e.button!==0)return;const sq=sqAt(e.clientX,e.clientY);if(!sq)return;
  if(annotationMode){annotationStart=sq;e.preventDefault();return}
  if(!game||game.game_over()||game.turn()!=="w")return;
  if(selected&&legal.some(m=>m.to===sq)){makePlayerMove(selected,sq);return}
  const p=game.get(sq);
  if(p&&p.color==="w"){selected=sq;legal=game.moves({square:sq,verbose:true});markSel();
   const d=dr={from:sq,sx:e.clientX,sy:e.clientY,type:e.pointerType,armed:e.pointerType==="mouse",active:false};
   if(!d.armed)d.t=setTimeout(()=>{if(dr===d){d.armed=true;navigator.vibrate&&navigator.vibrate(8);begin(d.sx,d.sy)}},140);else e.preventDefault()}
  else{selected=null;legal=[];markSel()}});
 window.addEventListener("pointermove",e=>{if(!dr)return;
  if(!dr.active){const k=Math.hypot(e.clientX-dr.sx,e.clientY-dr.sy);if(dr.type==="mouse"){if(k>3)begin(e.clientX,e.clientY)}else if(!dr.armed&&k>10){clearTimeout(dr.t);dr=null}return}
  place(dr,e.clientX,e.clientY);clearHover();const q=sqAt(e.clientX,e.clientY);if(q&&legal.some(m=>m.to===q)){const el=sqEl(q);el&&el.classList.add("hover")}});
 window.addEventListener("touchmove",e=>{if(dr&&dr.active)e.preventDefault()},{passive:false});
 function end(e,cancel){if(annotationMode&&annotationStart){if(!cancel)saveRectangle(annotationStart,sqAt(e.clientX,e.clientY));annotationStart=null}
  if(!dr)return;const d=dr;dr=null;clearTimeout(d.t);clearHover();if(!d.active)return;
  const to=cancel?null:sqAt(e.clientX,e.clientY),se=sqEl(d.from);
  if(to&&to!==d.from&&legal.some(m=>m.to===to)){d.ghost.remove();dragMove=true;makePlayerMove(d.from,to);dragMove=false;return}
  const r=se&&se.getBoundingClientRect();if(!r){d.ghost.remove();return}
  d.ghost.style.transition="left .22s cubic-bezier(.2,.8,.2,1),top .22s cubic-bezier(.2,.8,.2,1),transform .22s ease";d.ghost.style.transform="scale(.82)";place(d,r.left+r.width/2,r.top+r.height/2);
  setTimeout(()=>{d.ghost.remove();se.classList.remove("dragsrc")},190)}
 window.addEventListener("pointerup",e=>end(e,false));window.addEventListener("pointercancel",e=>end(e,true));
})();
const VAL={p:1,n:3,b:3.2,r:5,q:9,k:0};let analyzing=null;
const CLS={brilliant:["Бриллиантовый ход!!","#26c9c3"],best:["Лучший ход","#4cd37b"],good:["Хороший ход","#9bd36b"],inacc:["Неточность","#f0c56a"],mistake:["Ошибка","#ff9f43"],blunder:["Зевок","#ff6b6b"]};
function evalPos(g){let s=0;const b=g.board();for(let r=0;r<8;r++)for(let f=0;f<8;f++){const p=b[r][f];if(!p)continue;let v=VAL[p.type];if(p.type==="p")v+=(p.color==="w"?7-r:r)*.03;else if(p.type==="n"||p.type==="b")v+=.15-.03*(Math.abs(3.5-f)+Math.abs(3.5-r));s+=p.color==="w"?v:-v}return s}
const capOrd=(x,y)=>(y.captured?VAL[y.captured]*10-VAL[y.piece]:0)-(x.captured?VAL[x.captured]*10-VAL[x.piece]:0);
function qs(g,a,b,d){const e=evalPos(g),st=g.turn()==="w"?e:-e;if(d===0||st>=b)return st;if(st>a)a=st;const ms=g.moves({verbose:true}).filter(m=>m.captured).sort(capOrd);for(const m of ms){g.move(m);const v=-qs(g,-b,-a,d-1);g.undo();if(v>=b)return v;if(v>a)a=v}return a}
function negamax(g,d,a,b){if(g.in_checkmate())return -1000-d;if(g.game_over())return 0;if(d===0)return qs(g,a,b,3);let best=-1e9;const ms=g.moves({verbose:true}).sort(capOrd);for(const m of ms){g.move(m);const v=-negamax(g,d-1,-b,-a);g.undo();if(v>best)best=v;if(best>a)a=best;if(a>=b)break}return best}
function sacrificed(fen,m){const g=new Chess(fen);g.move({from:m.from,to:m.to,promotion:m.promotion});const caps=g.moves({verbose:true}).filter(x=>x.to===m.to);return caps.some(c=>{g.move(c);const rec=g.moves({verbose:true}).some(x=>x.to===m.to);g.undo();return!rec})}
function classify(fen,m){const g=new Chess(fen),ms=g.moves({verbose:true});if(ms.length<2)return{cls:"best",loss:0};ms.sort(capOrd);let B=-1e9,P=-1e9;
 for(const x of ms){const pl=x.from===m.from&&x.to===m.to&&x.promotion===m.promotion;g.move(x);const v=-negamax(g,1,-1e9,pl?1e9:-B);g.undo();if(pl)P=v;if(v>B)B=v}
 const loss=Math.max(0,B-P);let cls=loss>=2?"blunder":loss>=.9?"mistake":loss>=.35?"inacc":loss<=.05?"best":"good";
 if(loss<=.1&&["n","b","r","q"].includes(m.piece)&&!(m.captured&&VAL[m.captured]>=VAL[m.piece]-.5)&&sacrificed(fen,m)&&P>=evalPos(new Chess(fen))-.3)cls="brilliant";
 return{cls,loss}}
function analysisHTML(g){if(!g)return'<span class="muted small">Выбери партию.</span>';if(!g.marks)return analyzing===g?"⏳ Анализирую партию…":'<span class="muted small">Для этой партии анализа нет.</span>';
 const m=g.marks,n=m.length,c=k=>m.filter(x=>x.cls===k).length,good=c("brilliant")+c("best")+c("good");
 return`<b>Хороших ходов: ${good} из ${n}</b> <span class="small" style="color:#8fd3ff">🧠 +${2+(g.mindBonus||0)} очков разума</span><div class="small muted" style="margin:4px 0 6px">💎 бриллиантовых ${c("brilliant")} · ⭐ лучших ${c("best")} · ✅ хороших ${c("good")} · ⚠ неточностей ${c("inacc")} · ❌ ошибок ${c("mistake")} · 💥 зевков ${c("blunder")}</div>`+m.filter(x=>["brilliant","mistake","blunder"].includes(x.cls)).slice(0,10).map(x=>`<div class="small"><span style="color:${CLS[x.cls][1]}">●</span> ${Math.floor(x.i/2)+1}. ${escapeHTML(x.san)} — ${CLS[x.cls][0]}</div>`).join("")}
function showAnalysis(){const b=$("analysisBox");if(resolved&&state.history&&state.history[0]){b.style.display="block";b.innerHTML=analysisHTML(state.history[0])}if($("revAnalysis"))$("revAnalysis").innerHTML=analysisHTML(curRev())}
async function analyzeGame(entry){analyzing=entry;showAnalysis();const c=new Chess();c.load_pgn(entry.pgn);const hs=c.history({verbose:true}),r=new Chess(),marks=[];
 for(let i=0;i<hs.length;i++){const m=hs[i];if(m.color==="w"){try{marks.push({i,san:m.san,...classify(r.fen(),m)})}catch(e){}
  if(resolved&&state.history[0]===entry)$("analysisBox").textContent=`⏳ Анализирую партию… ${i+1}/${hs.length}`;await new Promise(x=>setTimeout(x,0))}r.move(m.san)}
 entry.marks=marks;const gd=marks.filter(x=>["brilliant","best","good"].includes(x.cls)).length,br=marks.filter(x=>x.cls==="brilliant").length;entry.mindBonus=Math.floor(gd/4)+2*br;state.mind=(state.mind||0)+entry.mindBonus;analyzing=null;save();showAnalysis();renderMind()}
function pieceSrc(color,type,force){const set=force?"unicode":(state.pieceSet||"cburnett");if(set==="unicode"){const w=color==="w",g=pieces.b[type.toLowerCase()];return"data:image/svg+xml;charset=utf-8,"+encodeURIComponent(`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><text x="50" y="80" font-size="88" text-anchor="middle" font-family="serif" fill="${w?state.pieceW:state.pieceB}" stroke="${w?state.pieceB:state.pieceW}" stroke-width="3" paint-order="stroke">${g}&#xFE0E;</text></svg>`)}return`https://lichess1.org/assets/piece/${set}/${color}${type}.svg`}
function applyLook(){document.body.classList.toggle("ui-bw",state.ui==="bw");let t=state.boardTheme;if(t==="platform")t=state.ui==="bw"?"bw":state.platform==="chesscom"?"green":"classic";
 const T={classic:["#e7e4d9","#7790a8"],blue:["#d9e2ec","#7188a5"],green:["#eeeed2","#769656"],bw:["#f2f2f2","#4a4a4a"]},[l,d]=T[t]||T.classic;document.documentElement.style.setProperty("--light",l);document.documentElement.style.setProperty("--dark",d)}
$("saveSettings").onclick=()=>{state.language=$("language").value;state.ui=$("uiTheme").value;state.boardTheme=$("boardTheme").value;state.pieceSet=$("pieceSet").value;state.pieceW=$("pieceW").value;state.pieceB=$("pieceB").value;save();applyLook();if(game)renderBoard();alert(state.language==="ru"?"Настройки применены.":"Settings applied.")};
var hintCache={fen:"",lvl:-1,mv:null};
const LEGENDS=[["Magnus_C_Bot",2830],["Hikaru_N_Bot",2790],["Fabi_C_Bot",2770],["Gukesh_D_Bot",2780],["Alireza_F_Bot",2760]];
function pickOpponent(){const tier=oppTier(state.elo);oppLegend=tier.legend;if(oppLegend){const L=LEGENDS[Math.floor(Math.random()*LEGENDS.length)];oppNick=L[0];currentOpponent=Math.max(2000,L[1])}else{const lo=Math.max(100,state.elo-90),hi=state.elo+90;currentOpponent=Math.max(tier.min,Math.min(tier.max,Math.round(lo+Math.random()*(hi-lo))));oppNick=generateNickname()}}
function bestMove(g,d){const ms=g.moves({verbose:true}).sort(capOrd);let best=-1e9,bm=[];for(const m of ms){g.move(m);const v=-negamax(g,d,-1e9,1e9);g.undo();if(v>best+1e-9){best=v;bm=[m]}else if(Math.abs(v-best)<1e-9)bm.push(m)}return bm[Math.floor(Math.random()*bm.length)]}
function botSay(t){const b=$("coachBox");b.style.display="block";b.textContent="🤖 Помощник: "+t}
function planHint(){const pl=state.plan;if(!pl)return null;const h=game.history();let i=0;while(i<h.length&&i<pl.moves.length&&h[i]===pl.moves[i])i++;
 if(i<h.length&&i<pl.moves.length){if(!pl.warned){pl.warned=true;const who=i%2===1?"Соперник":"Ты";botSay(`${who} отклонился от линии «${pl.name}» ходом ${h[i]}. Подсказка дебюта остановлена — дальше выбираем ходы самостоятельно.`)}state.plan=null;return null}
 if(h.length>=pl.moves.length){if(!pl.done){pl.done=true;botSay(`Линия «${pl.name}» полностью разыграна. Дальше выбираем ходы самостоятельно.`)}state.plan=null;return null}
 return game.moves({verbose:true}).find(m=>m.san===pl.moves[h.length])||null}
function chooseHintMove(){const p=planHint();if(p)return p;const fen=game.fen(),lv=Math.max(0,Math.min(5,state.hintLvl||0));if(hintCache.fen===fen&&hintCache.lvl===lv)return hintCache.mv;let mv;try{const depth=[0,1,1,2,2,3][lv];mv=depth===0?greedyHint():bestMove(game,depth)}catch(e){mv=greedyHint()}hintCache={fen,lvl:lv,mv};return mv}
const LIB=[
{n:"Итальянская партия",t:"opening",m:"e4 e5 Nf3 Nc6 Bc4 Bc5 c3 Nf6 d4 exd4 cxd4 Bb4+"},
{n:"Испанская партия",t:"opening",m:"e4 e5 Nf3 Nc6 Bb5 a6 Ba4 Nf6 O-O Be7 Re1 b5 Bb3 d6"},
{n:"Шотландская партия",t:"opening",m:"e4 e5 Nf3 Nc6 d4 exd4 Nxd4 Nf6 Nxc6 bxc6 e5"},
{n:"Английское начало",t:"opening",m:"c4 e5 Nc3 Nf6 Nf3 Nc6 g3 d5 cxd5 Nxd5 Bg2"},
{n:"Система Лондон",t:"opening",m:"d4 d5 Bf4 Nf6 e3 e6 Nf3 Bd6 Bg3 O-O Nbd2 c5 c3"},
{n:"Ферзевый гамбит",t:"gambit",m:"d4 d5 c4 e6 Nc3 Nf6 Bg5 Be7 e3 O-O Nf3"},
{n:"Королевский гамбит",t:"gambit",m:"e4 e5 f4 exf4 Nf3 g5 h4 g4 Ne5 Nf6"},
{n:"Гамбит Эванса",t:"gambit",m:"e4 e5 Nf3 Nc6 Bc4 Bc5 b4 Bxb4 c3 Ba5 d4 exd4 O-O"},
{n:"Венский гамбит",t:"gambit",m:"e4 e5 Nc3 Nf6 f4 d5 fxe5 Nxe4 Nf3 Be7"},
{n:"Гамбит Блэкмара–Димера",t:"gambit",m:"d4 d5 e4 dxe4 Nc3 Nf6 f3 exf3 Nxf3 e6"},
{n:"Датский гамбит",t:"gambit",m:"e4 e5 d4 exd4 c3 dxc3 Bc4 cxb2 Bxb2 d5 Bxd5 Nf6"}];
function allPlans(kind){const lib=LIB.filter(o=>o.t===kind&&(state.learned||[]).includes(o.n)).map(o=>({name:o.n,type:kind,moves:o.m.split(" ")}));
 const cu=(state.customOpenings||[]).map(o=>{try{const c=new Chess();if(!c.load_pgn(o.moves))return null;return{name:o.name,type:/гамбит|gambit/i.test(o.name)?"gambit":"opening",moves:c.history()}}catch(e){return null}}).filter(x=>x&&x.type===kind);return lib.concat(cu)}
function renderLib(){const el=$("openLib");if(!el)return;el.innerHTML=LIB.map((o,i)=>{const L=(state.learned||[]).includes(o.n);return`<div class="card row"><div><b>${o.n}</b> <span class="pill small">${o.t==="gambit"?"гамбит":"дебют"}</span><div class="small muted">${o.m}</div></div>${L?'<span class="small">✓ изучено</span>':`<button onclick="learnOpen(${i})">Изучить · 30 $</button>`}</div>`}).join("")}
function learnOpen(i){const o=LIB[i];if(state.cash<30){alert("Не хватает денег: нужно 30 $.");return}state.cash-=30;state.learned.push(o.n);state.skills.openings=Math.min(100,state.skills.openings+2);advanceTime(90);state.rep++;save();refresh();fillHintPick()}
function fillHintPick(){const k=$("hintKind").value,w=$("hintPickWrap"),info=$("hintInfo");w.style.display="none";
 if(k==="best"){state.plan=null;const descriptions=["Базовая подсказка выбирает перспективный ход.","Уровень II учитывает ответ соперника.","Уровень III глубже просчитывает варианты.","Уровень IV расширяет расчёт вариантов.","Уровень V использует самый глубокий доступный расчёт."];info.textContent=descriptions[Math.max(0,Math.min(4,(state.hintLvl||0)-1))]||"Купи уровни подсказки в тренировочном центре за очки разума.";return}
 if(!(k==="opening"?state.unlockOpen:state.unlockGambit)){state.plan=null;info.textContent="Открой этот тип подсказок в «Тренировках» за очки разума.";return}
 const L=allPlans(k);if(!L.length){state.plan=null;info.textContent="Сначала изучи подходящие дебюты или гамбиты во вкладке «Мои дебюты» — после этого они появятся здесь.";return}
 w.style.display="block";const pk=$("hintPick"),cur=pk.value;pk.innerHTML=L.map(p=>`<option>${escapeHTML(p.name)}</option>`).join("");if(L.some(p=>p.name===cur))pk.value=cur;applyPlan();info.textContent="Выбери линию. Подсказка будет вести по ней, пока партия совпадает с выбранным планом."}
function applyPlan(){const p=allPlans($("hintKind").value).find(x=>x.name===$("hintPick").value);state.plan=p?{...p,warned:false,done:false}:null;hintCache.fen="";save();if(state.plan)$("hintInfo").textContent="Играем по линии: "+state.plan.moves.join(" ");if(game)renderBoard()}
$("hintMenuBtn").onclick=()=>{const p=$("hintPanel");p.style.display=p.style.display==="none"?"block":"none";fillHintPick()};$("hintKind").onchange=fillHintPick;$("hintPick").onchange=applyPlan;
$("showHintNow").onclick=()=>{if(!game||game.game_over()||game.turn()!=="w"){botSay("Подсказка появится, когда будет твой ход.");return}const mv=chooseHintMove();if(!mv){botSay("Для этой позиции пока нет подходящей подсказки.");return}state.hintsEnabled=true;refreshHintState();showHintArrow(mv);const labels={p:"пешка",n:"конь",b:"слон",r:"ладья",q:"ферзь",k:"король"};botSay(`Подсказка: ${labels[mv.piece]} ${mv.from} → ${mv.to}${mv.captured?" — взятие":""}${mv.san.includes("+")?" — шах":""}. Стрелка показывает рекомендуемое направление. Ход остаётся за тобой.`);save()};
const MIND=[
 {n:"Сила подсказки I · базовая оценка ходов",c:4,own:()=>state.hintLvl>=1,buy:()=>state.hintLvl=1},
 {n:"Сила подсказки II · считает ответ соперника",c:8,own:()=>state.hintLvl>=2,req:()=>state.hintLvl>=1,buy:()=>state.hintLvl=2},
 {n:"Сила подсказки III · глубокий расчёт",c:20,own:()=>state.hintLvl>=3,req:()=>state.hintLvl>=2,buy:()=>state.hintLvl=3},
 {n:"Сила подсказки IV · расширенный расчёт",c:30,own:()=>state.hintLvl>=4,req:()=>state.hintLvl>=3,buy:()=>state.hintLvl=4},
 {n:"Сила подсказки V · максимальная точность",c:50,own:()=>state.hintLvl>=5,req:()=>state.hintLvl>=4,buy:()=>state.hintLvl=5},
 {n:"Подсказки дебютов",c:5,own:()=>state.unlockOpen,buy:()=>state.unlockOpen=true},
 {n:"Подсказки гамбитов",c:8,own:()=>state.unlockGambit,buy:()=>state.unlockGambit=true}
];
function renderMind(){$("mindPill").textContent="🧠 "+(state.mind||0);$("mindShop").innerHTML=`<h3 style="margin-top:0">🧠 Очки разума: ${state.mind||0}</h3><div class="small muted">Даются за партии и хорошие ходы. Трать на прокачку подсказок.</div>`+skillRows()+"<h3>Подсказки</h3>"+MIND.map((u,i)=>`<div class="card row" style="margin-top:8px"><b>${u.n}</b>${u.own()?'<span class="small">✓</span>':(u.req&&!u.req())?'<span class="small">🔒</span>':`<button onclick="buyMind(${i})">${u.c} 🧠</button>`}</div>`).join("")}
function skillRows(){return"<h3>Прокачка навыков</h3>"+Object.keys(skillNames).map(k=>`<div class="card row" style="margin-top:8px"><b>${skillNames[k]} · ${state.skills[k]}/100</b>${state.skills[k]>=100?'<span class="small">макс.</span>':`<button onclick="mindSkill('${k}')">+5 · 3 🧠</button>`}</div>`).join("")}
function mindSkill(k){if((state.mind||0)<3||state.skills[k]>=100)return;state.mind-=3;state.skills[k]=Math.min(100,state.skills[k]+5);save();refresh()}
function buyMind(i){const u=MIND[i];if(u.own()||(u.req&&!u.req())||(state.mind||0)<u.c)return;state.mind-=u.c;u.buy();save();refresh();fillHintPick()}
function toast(t){const d=document.createElement("div");d.className="toast";d.textContent=t;document.body.appendChild(d);setTimeout(()=>d.remove(),4500)}
function maybeEdit(e,boost){if(!e||e.score!==1||(state.followers||0)<20)return;const leg=!!e.legend;if(Math.random()>Math.min(.9,(leg?.9:.1)+state.followers/1500+boost))return;
 const fan=generateNickname(),you=state.gameNick||state.name,title=leg?`${you} против ${e.nick}: как это вообще возможно`:`${you} разносит ${e.nick} (${e.opp})`;
 state.notifs.unshift({id:Date.now(),fan,title,game:{label:e.label,pgn:e.pgn,moves:e.moves,score:1,opp:e.opp,nick:e.nick,d:e.d,day:e.day},seen:false});state.notifs=state.notifs.slice(0,20);state.followers+=leg?25:5;toast(`🎞 @${fan} сделал эдит по твоей партии!`);save();refresh()}
function renderNotifs(){const n=state.notifs||[];$("notifPill").textContent="🔔 "+n.filter(x=>!x.seen).length;$("notifList").innerHTML=n.map((x,i)=>`<div class="card row"><div><b>${x.seen?"":"🆕 "}Эдит от @${escapeHTML(x.fan)}</b><div class="small muted">${escapeHTML(x.title)}</div></div><button onclick="playEdit(${i})">▶ Смотреть</button></div>`).join("")||'<div class="muted small">Пока тихо. Станешь популярнее (от 20 подписчиков), и фанаты начнут делать эдиты по твоим победам.</div>'}
async function playEdit(i){const n=state.notifs[i];if(!n)return;editG=n.game;document.querySelector('nav button[data-page="review"]').click();
 const opt=document.createElement("option");opt.textContent=n.title;$("revTitle").prepend(opt);$("revTitle").selectedIndex=0;
 const st=revSteps(editG);if(!st.length){editG=null;return}let sel=st.filter(s=>(s.m.captured&&"qr".includes(s.m.captured))||/[+#]/.test(s.m.san)||s.m.promotion);if(sel.length<3)sel=st.slice(-8);sel=sel.slice(-16);
 const wait=ms=>new Promise(r=>setTimeout(r,ms)),anim=(fen,m,san)=>new Promise(res=>{const t0=performance.now();(function f(t){const k=Math.min(1,(t-t0)/450);drawFrame(fen,m,k,false,san);if(k<1)requestAnimationFrame(f);else res()})(t0)});
 $("revNote").textContent="▶ Эдит от @"+n.fan;drawFrame(new Chess().fen(),null,0,true,"");await wait(1400);
 for(const s of sel){const lab=`${Math.floor(s.i/2)+1}${s.i%2?"...":"."} ${s.m.san}`;await anim(s.fen,s.m,lab);drawFrame(s.after,null,0,false,lab);await wait(350)}
 drawFrame(sel[sel.length-1].after,null,0,true,"");await wait(1500);opt.remove();editG=null;$("revNote").textContent="Эдит закончился."}
document.querySelector('nav button[data-page="notifs"]').addEventListener("click",()=>{(state.notifs||[]).forEach(n=>n.seen=true);save();$("notifPill").textContent="🔔 0"});
$("notifPill").onclick=()=>document.querySelector('nav button[data-page="notifs"]').click();
$("worldCup").onclick=()=>{const r=$("tournamentResult");if(state.elo<2500){r.textContent="Мировой турнир только для гроссмейстеров от 2500 Elo. Сейчас: "+state.elo;return}
 if(state.day-state.worldDay<10){r.textContent="Следующий мировой турнир через "+(10-(state.day-state.worldDay))+" игр. дн.";return}
 state.worldDay=state.day;const x=Math.random(),e=Math.max(0,state.elo-2500),pw=.05+Math.min(.3,e/1500),p3=pw+.15+Math.min(.2,e/2000);let place,prize;
 if(x<pw){place=1;prize=250000+Math.floor(Math.random()*150000)}else if(x<p3){place=2+Math.floor(Math.random()*2);prize=place===2?120000:70000}else{place=4+Math.floor(Math.random()*6);prize=place<=8?20000:5000}
 state.cash+=prize;state.rep+=place<=3?60:15;state.tournamentsPlayed=(state.tournamentsPlayed||0)+1;if(place<=3){state.podiumFinishes=(state.podiumFinishes||0)+1;state.followers+=place===1?500:150;toast("🌍 Ты на подиуме мирового турнира!")}if(place===1)addRating(25);
 r.textContent=`Мировой турнир: ${place}-е место! Приз +${prize.toLocaleString("ru")} $`;save();refresh()};
let editG=null;const curRev=()=>editG||(state.history||[])[+$("revGame").value];
function fillTitles(){const g=curRev(),t=$("revTitle");if(!g){t.innerHTML="";return}const n=Math.ceil(g.moves/2),r=g.score===1?"выиграл":g.score===0?"проиграл":"сыграл вничью";
 t.innerHTML=[`Как я ${r} за ${n} ходов`,`${g.nick||"Соперник"} (${g.opp}): разбор партии`,`Эта партия изменила мой рейтинг (${g.d>0?"+":""}${g.d})`,`Шахматная карьера · День ${g.day}`,`Ты не поверишь, что было на ${Math.max(5,n-3)} ходу!`].map(x=>`<option>${escapeHTML(x)}</option>`).join("")}
function fillReview(){$("revGame").innerHTML=(state.history||[]).map((g,i)=>`<option value="${i}">${escapeHTML(g.label)}</option>`).join("")||'<option value="">Пока нет партий</option>';fillTitles();showAnalysis()}
function dl(blob,name){const a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download=name;a.click();setTimeout(()=>URL.revokeObjectURL(a.href),3000)}
const safeName=()=>($("revTitle").value||"game").replace(/[^\wа-яА-Я -]/g,"").trim()||"game";
function revSteps(g){const c=new Chess();c.load_pgn(g.pgn);const r=new Chess();return c.history({verbose:true}).map((m,i)=>{const fen=r.fen();r.move(m.san);return{fen,m,i,after:r.fen()}})}
function wrapText(c,t,x,y,mw,lh){let l="";for(const w of t.split(" ")){const tt=l?l+" "+w:w;if(c.measureText(tt).width>mw&&l){c.strokeText(l,x,y);c.fillText(l,x,y);l=w;y+=lh}else l=tt}c.strokeText(l,x,y);c.fillText(l,x,y);return y}
function drawFrame(fen,mv,t,thumb,sub){const cv=$("revCanvas"),c=cv.getContext("2d"),g=curRev()||{},S=80,X=40,Y=40,F="abcdefgh";
 const gr=c.createLinearGradient(0,0,1280,720);gr.addColorStop(0,"#0b1020");gr.addColorStop(1,"#1d3a6b");c.fillStyle=gr;c.fillRect(0,0,1280,720);
 const cs=getComputedStyle(document.documentElement),lc=cs.getPropertyValue("--light").trim()||"#e7e4d9",dc=cs.getPropertyValue("--dark").trim()||"#7790a8",b=new Chess(fen).board();
 for(let r=0;r<8;r++)for(let f=0;f<8;f++){c.fillStyle=(f+r)%2===0?lc:dc;c.fillRect(X+f*S,Y+r*S,S,S)}
 c.textAlign="center";c.textBaseline="middle";c.font="66px serif";
 const dp=(p,x,y)=>{c.fillStyle=p.color==="w"?"#fff":"#111";c.strokeStyle=p.color==="w"?"#111":"#fff";c.lineWidth=2;c.strokeText(pieces.b[p.type],x,y);c.fillText(pieces.b[p.type],x,y)};
 let mover=null;
 for(let r=0;r<8;r++)for(let f=0;f<8;f++){const p=b[r][f];if(!p)continue;const q=F[f]+(8-r);if(mv&&q===mv.from){mover=[p,f,r];continue}if(mv&&q===mv.to&&t>.5)continue;dp(p,X+f*S+S/2,Y+r*S+S/2+4)}
 if(mover){const e=1-Math.pow(1-t,3),tf=F.indexOf(mv.to[0]),tr=8-Number(mv.to[1]),f=mover[1]+(tf-mover[1])*e,r=mover[2]+(tr-mover[2])*e;dp(mover[0],X+f*S+S/2,Y+r*S+S/2+4)}
 c.textAlign="left";c.textBaseline="alphabetic";c.lineJoin="round";c.fillStyle="#fff";c.strokeStyle="#000";
 c.font=`bold ${thumb?60:42}px system-ui,sans-serif`;c.lineWidth=thumb?8:5;
 let y=wrapText(c,$("revTitle").value||"Моя партия",720,thumb?150:110,520,thumb?70:50);
 if(thumb){const col=g.score===1?"#4cd37b":g.score===0?"#ff6b6b":"#f0c56a";c.fillStyle=col;c.font="bold 54px system-ui,sans-serif";c.lineWidth=7;const tx=(g.score===1?"ПОБЕДА":g.score===0?"ПОРАЖЕНИЕ":"НИЧЬЯ")+" "+(g.d>0?"+":"")+(g.d??0)+" Elo";c.strokeText(tx,720,y+90);c.fillText(tx,720,y+90)}
 else if(sub){c.lineWidth=0;c.fillStyle="#f0c56a";c.font="bold 40px system-ui,sans-serif";c.fillText(sub,720,y+80)}
 c.lineWidth=0;c.fillStyle="#9eacc7";c.font="22px system-ui,sans-serif";c.fillText("Chess Life Simulator · "+(g.label||""),720,690)}
let thumbMade=false;
$("revGame").onchange=()=>{fillTitles();showAnalysis()};$("revTitle").onchange=()=>{if(thumbMade)$("revThumb").onclick()};
$("revPgn").onclick=()=>{const g=curRev();if(!g)return;dl(new Blob([`[Event "Chess Life Simulator"]\n[Site "${platName(g.plat)}"]\n[Result "${g.score===1?"1-0":g.score===0?"0-1":"1/2-1/2"}"]\n\n${g.pgn}\n`],{type:"application/x-chess-pgn"}),"game.pgn")};
$("revThumb").onclick=()=>{const g=curRev();if(!g){$("revNote").textContent="Сначала сыграй партию.";return}const st=revSteps(g);drawFrame(st.length?st[st.length-1].after:new Chess().fen(),null,0,true,"");thumbMade=true;$("revThumbDl").disabled=false};
$("revThumbDl").onclick=()=>{$("revThumb").onclick();$("revCanvas").toBlob(b=>dl(b,safeName()+".png"))};
$("revRender").onclick=async()=>{const g=curRev(),note=$("revNote"),cv=$("revCanvas");if(!g){note.textContent="Сначала сыграй партию.";return}
 if(!window.MediaRecorder||!cv.captureStream){note.textContent="Этот браузер не умеет записывать видео. Открой игру в Chrome, Edge или Firefox.";return}
 const steps=revSteps(g);let sel=steps;
 if($("revBest").checked){sel=steps.filter(s=>(s.m.captured&&"qr".includes(s.m.captured))||/[+#]/.test(s.m.san)||s.m.promotion);if(sel.length<3)sel=steps.filter(s=>s.m.captured||/[+#]/.test(s.m.san));if(sel.length<3)sel=steps.slice(-6);sel=sel.slice(-20)}
 if(!sel.length){note.textContent="В партии нет ходов.";return}
 const mime=MediaRecorder.isTypeSupported("video/webm;codecs=vp9")?"video/webm;codecs=vp9":"video/webm",rec=new MediaRecorder(cv.captureStream(30),{mimeType:mime,videoBitsPerSecond:4e6}),ch=[];
 rec.ondataavailable=e=>e.data.size&&ch.push(e.data);const done=new Promise(r=>rec.onstop=r);
 $("revRender").disabled=true;$("revVideoDl").style.display="none";$("revProg").style.width="0";note.textContent="Рендер идёт… не сворачивай вкладку.";rec.start();
 const wait=ms=>new Promise(r=>setTimeout(r,ms)),anim=(fen,m,san)=>new Promise(res=>{const t0=performance.now();(function f(n){const t=Math.min(1,(n-t0)/450);drawFrame(fen,m,t,false,san);if(t<1)requestAnimationFrame(f);else res()})(t0)});
 drawFrame(new Chess().fen(),null,0,true,"");await wait(1500);
 for(let k=0;k<sel.length;k++){const s=sel[k],lab=`${Math.floor(s.i/2)+1}${s.i%2?"...":"."} ${s.m.san}`;await anim(s.fen,s.m,lab);drawFrame(s.after,null,0,false,lab);await wait(380);$("revProg").style.width=((k+1)/sel.length*100)+"%"}
 drawFrame(sel[sel.length-1].after,null,0,true,"");await wait(1500);rec.stop();await done;
 const a=$("revVideoDl");a.href=URL.createObjectURL(new Blob(ch,{type:"video/webm"}));a.download=safeName()+".webm";a.style.display="block";
 note.textContent="Готово! Файл .webm можно загрузить на YouTube.";$("revRender").disabled=false};
$("uiTheme").value=state.ui;$("boardTheme").value=state.boardTheme;$("pieceSet").value=state.pieceSet;$("pieceW").value=state.pieceW;$("pieceB").value=state.pieceB;applyLook();fillReview();refresh();if(game){newGame()}
</script></body></html>
