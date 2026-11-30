<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#f8dce8">
<title>Nuestro diciembre ♡ Majo & Thiaguito</title>
<style>
:root{--pink:#f4c6d8;--deep:#a64f78;--cream:#fffaf5;--ink:#694456;--soft:#fdebf2}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;font-family:Georgia,'Times New Roman',serif;color:var(--ink);background:radial-gradient(circle at 10% 5%,#fff 0 5%,transparent 28%),linear-gradient(145deg,#fff8f4,#fbe4ed 55%,#f7d7e5)}
.wrap{max-width:760px;margin:auto;padding:26px 16px 42px}
.hero{text-align:center;padding:24px 16px 20px}
.eyebrow{font:600 11px/1.4 system-ui,sans-serif;letter-spacing:.22em;text-transform:uppercase;color:#b87996}
h1{font-size:clamp(34px,8vw,56px);line-height:1.02;color:var(--deep);margin:10px 0 8px;font-weight:normal}
.names{font:600 15px system-ui,sans-serif;color:#b36c8d;letter-spacing:.08em}
.sub{font-size:16px;line-height:1.6;max-width:440px;margin:14px auto 0}
.bear{font-size:45px;margin:8px 0}
.note{margin:8px auto 24px;text-align:center;background:#fff9;border:1px solid #f2cbd9;border-radius:18px;padding:13px 15px;max-width:520px;font:13px/1.55 system-ui,sans-serif;color:#94627a}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:11px}
.day{position:relative;min-height:108px;border:1px solid #edbfd0;border-radius:17px;background:linear-gradient(145deg,#fffdfb,#fce8f0);box-shadow:0 5px 13px #a65b7914;color:var(--deep);cursor:pointer;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:5px;transition:transform .15s,box-shadow .15s}
.day:active{transform:scale(.97)}
.day:not(:disabled):hover{transform:translateY(-2px);box-shadow:0 8px 18px #a65b7925}
.day:disabled{opacity:.64;cursor:default;background:linear-gradient(145deg,#f5e8ec,#f0dce4)}
.num{font:700 25px system-ui,sans-serif}
.symbol{font-size:21px}
.state{font:10px system-ui,sans-serif;letter-spacing:.04em}
.day.opened{background:linear-gradient(145deg,#f9dce8,#fff3f6);border-color:#d99bb5}
.day.opened:after{content:"✓";position:absolute;right:9px;top:5px;font:13px system-ui;color:#a65c7d}
.footer{text-align:center;font-size:13px;line-height:1.6;margin:25px auto 0;color:#986c80}
.modal{display:none;position:fixed;inset:0;background:#55304488;z-index:5;padding:18px;align-items:center;justify-content:center}
.modal.show{display:flex}
.paper{width:min(100%,430px);background:#fffaf6;border:2px solid #f1c8d7;border-radius:24px;padding:27px 23px 23px;text-align:center;box-shadow:0 20px 70px #3e1c2d44;position:relative}
.close{position:absolute;right:13px;top:10px;border:0;background:transparent;font-size:25px;color:#a65b7b;cursor:pointer}
.paper .daylabel{font:11px system-ui,sans-serif;letter-spacing:.18em;text-transform:uppercase;color:#b87996}
.paper h2{font-size:29px;font-weight:normal;color:var(--deep);margin:9px 0 14px}
.message{font-size:17px;line-height:1.7;white-space:pre-line}
.signature{font-size:16px;color:#b16c8d;margin-top:20px;font-style:italic}
.progress{font:12px system-ui,sans-serif;color:#a36a82;text-align:center;margin-top:18px}
@media(max-width:430px){.grid{gap:8px}.day{min-height:91px;border-radius:14px}.num{font-size:22px}.symbol{font-size:18px}.state{font-size:9px}}
</style>
</head>
<body>
<main class="wrap">
  <header class="hero">
    <div class="eyebrow">un regalito para cada día</div>
    <div class="bear">🧸🎀</div>
    <h1>Nuestro diciembre</h1>
    <div class="names">MAJO &amp; THIAGUITO</div>
    <p class="sub">24 días, 24 sorpresas y un montón de amor.<br>Un diciembre más cerquita, aunque haya kilómetros de por medio. ♡</p>
  </header>
  <div class="note">Cada día se abre una puertita nueva. Las anteriores quedan disponibles para volver a leerlas, pero las futuras esperan su fecha. 💌</div>
  <section class="grid" id="calendar" aria-label="Calendario de Adviento"></section>
  <div class="progress" id="progress"></div>
  <footer class="footer">Hecho con cariño por Thiaguito para Majo ♡<br>Que la distancia no nos robe la magia de diciembre.</footer>
</main>
<div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
  <article class="paper">
    <button class="close" id="close" aria-label="Cerrar">×</button>
    <div class="daylabel" id="dayLabel">DÍA 1</div>
    <h2 id="modalTitle">Una cartita para vos ♡</h2>
    <div class="message" id="message"></div>
    <div class="signature">Con amor, Thiaguito ♡</div>
  </article>
</div>
<script>
// Podés cambiar los títulos y mensajes de cada día en esta lista.
const surprises = [
["Para empezar", "Majo, quería que diciembre tuviera algo nuestro. Así que preparé estas 24 sorpresitas para acompañarte un ratito cada día. Ojalá te saquen una sonrisa. ♡"],
["Un recordatorio", "Por si hoy necesitabas leerlo: sos una persona muy especial para mí. No hace falta una fecha importante para recordártelo."],
["Un abrazo a distancia", "Te mando un abrazo de esos que duran un montón. Por ahora va en forma de mensajito, pero algún día será en persona. 🧸"],
["Tu sonrisa", "Ojalá hoy encuentres un motivo para sonreír. Y si no aparece, acá va uno: hay alguien que piensa en vos con muchísimo cariño."],
["Una canción", "Hoy te dejo una misión: elegí una canción que te haga pensar en nosotros. Después podemos compartirla y escucharla al mismo tiempo. 🎶"],
["Un deseo", "Mi deseo para vos hoy es sencillo: que tengas un día tranquilo, lindo y lleno de pequeñas cosas que te hagan bien."],
["Un mimo", "Te merecés palabras lindas, paciencia, respeto y mucho cariño. Nunca te conformes con menos."],
["Un recuerdo", "Guardá los momentos lindos como pequeñas lucecitas. Yo quiero seguir sumando recuerdos con vos, de a poquito."],
["Una pregunta", "Si hoy pudiéramos pasar el día juntos, ¿qué sería lo primero que te gustaría hacer? Quiero saberlo. 💗"],
["Un piropo", "Tenés una forma muy tuya de hacer que un día común se vuelva un poquito más lindo. Y eso me encanta."],
["Mitad del camino", "¡Diez días! Gracias por estar del otro lado de la pantalla y hacer que la distancia se sienta un poquito menos grande."],
["Un deseo secreto", "Ojalá se nos cumplan esos planes que todavía viven en conversaciones, audios y sueños. Hay tiempo para hacerlos realidad."],
["Para cuando me extrañes", "Si hoy me extrañás, volvé a esta cartita. Aunque no pueda aparecer mágicamente a tu lado, quiero que sientas todo mi cariño."],
["Un plan pendiente", "Tenemos que guardar un día para hacer algo lindo juntos: una peli, algo rico y cero apuro. Ese plan queda anotadísimo. 🍿"],
["Gracias", "Gracias por compartir conmigo tus días, tus ocurrencias y tus ratitos. Valoro mucho cada momento que nos regalamos."],
["Una promesa chiquita", "Prometo seguir cuidando esto con cariño, escucharte y hablar las cosas. Lo lindo también se construye día a día."],
["Un deseo para vos", "Que nunca te falten motivos para entusiasmarte, personas que te quieran bien y sueños que te den ganas de seguir."],
["Nuestra playlist", "Sumemos una canción más a nuestra banda sonora. Capaz algún día la escuchamos juntos y nos acordamos de este diciembre."],
["Un pensamiento", "Entre tantas cosas del día, a veces aparecés en mi cabeza y me cambiás el humor para bien. Quería que lo supieras."],
["Cuenta regresiva", "Faltan poquitos días para Navidad. Gracias por hacer que este mes tenga un significado más lindo."],
["Un abrazo enorme", "Cerrá los ojos un segundo e imaginá un abrazo calentito, de esos que dicen un montón sin necesitar palabras. Te mando uno. ♡"],
["Lo que viene", "No sé exactamente qué nos espera, pero me gusta la idea de seguir descubriéndolo con vos, paso a paso y con cariño."],
["Casi Navidad", "Mañana llega la última puertita. Ojalá este calendario te haya acompañado y te haya recordado lo importante que sos."],
["Feliz Navidad", "Majo, llegamos al día 24. Este calendario termina, pero todo el cariño con el que lo hice sigue acá. Gracias por ser parte de mis días. Feliz Navidad. Te quiero mucho. ♡"]
];
const start = new Date(2026, 11, 1); // 1 de diciembre de 2026
const today = new Date();
today.setHours(0,0,0,0);
const calendar = document.getElementById('calendar');
let openedCount = 0;
surprises.forEach((item, index) => {
  const day = index + 1;
  const date = new Date(2026, 11, day);
  const available = today >= date;
  const btn = document.createElement('button');
  btn.className = 'day';
  btn.disabled = !available;
  btn.innerHTML = `<span class="symbol">${available ? '💌' : '🔒'}</span><span class="num">${day}</span><span class="state">${available ? 'ABRIR' : 'PRÓXIMAMENTE'}</span>`;
  btn.setAttribute('aria-label', available ? `Abrir día ${day}` : `Día ${day}, todavía cerrado`);
  if (available) {
    btn.addEventListener('click', () => {
      document.getElementById('dayLabel').textContent = `DÍA ${day} · DICIEMBRE`;
      document.getElementById('modalTitle').textContent = item[0];
      document.getElementById('message').textContent = item[1];
      document.getElementById('modal').classList.add('show');
      btn.classList.add('opened');
      btn.querySelector('.symbol').textContent = '💗';
      btn.querySelector('.state').textContent = 'ABIERTO';
    });
  }
  calendar.appendChild(btn);
});
document.getElementById('close').addEventListener('click',()=>document.getElementById('modal').classList.remove('show'));
document.getElementById('modal').addEventListener('click',e=>{if(e.target.id==='modal')e.currentTarget.classList.remove('show')});
document.getElementById('progress').textContent = today < start ? 'La primera sorpresa se abre el 1 de diciembre ♡' : 'Una sorpresa por día, y todas las anteriores siempre disponibles ♡';
</script>
</body>
</html>
