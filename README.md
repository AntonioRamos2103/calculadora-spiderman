<!DOCTYPE html>
<html lang="es">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Calculadora Spiderman vs Venom</title>

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet"/>

<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Nunito:wght@400;700;900&display=swap" rel="stylesheet"/>

<style>

/* ===== FONDO GENERAL ===== */

body {

  background-image:
  url('https://www.cinemascomics.com/wp-content/uploads/2026/02/spider-man-brand-new-day.jpg');

  background-size: cover;

  background-position: center;

  background-attachment: fixed;

  font-family: 'Nunito', sans-serif;

  min-height: 100vh;

  display: flex;

  align-items: center;

  justify-content: center;

  margin: 0;
}

/* ===== CALCULADORA CON IMAGEN ===== */

.calc-card {

  background-image:
  linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.7)),
  url('https://i0.wp.com/codigoespagueti.com/wp-content/uploads/2021/07/Marvel-Por-que-se-celebra-el-Spider-Man-day-el-1-de-agosto-compressed.jpg?fit=1280%2C720&ssl=1');

  background-size: cover;

  background-position: center;

  border: 3px solid #ff003c;

  border-radius: 28px;

  padding: 25px;

  width: 340px;

  box-shadow:
  0 0 25px rgba(255,0,60,0.6),
  0 0 50px rgba(0,140,255,0.5);
}

/* ===== TITULO ===== */

.calc-header {

  font-family: 'Share Tech Mono', monospace;

  color: #ff003c;

  font-size: 1rem;

  text-align: center;

  letter-spacing: 4px;

  margin-bottom: 20px;

  text-transform: uppercase;

  text-shadow: 0 0 15px #ff003c;
}

/* ===== PANTALLA ===== */

.display-box {

  background: rgba(0,0,0,0.8);

  border: 2px solid #00c3ff;

  border-radius: 18px;

  padding: 15px;

  margin-bottom: 20px;

  text-align: right;

  box-shadow: 0 0 20px rgba(0,195,255,0.4);
}

#expresion {

  font-family: 'Share Tech Mono', monospace;

  font-size: 0.8rem;

  color: #ff4d6d;

  min-height: 20px;
}

#pantalla {

  font-family: 'Share Tech Mono', monospace;

  font-size: 2.5rem;

  color: #00f5ff;

  word-wrap: break-word;

  text-shadow: 0 0 15px rgba(0,245,255,0.8);
}

/* ===== TECLADO ===== */

.grid-teclado {

  display: grid;

  grid-template-columns: repeat(4, 1fr);

  gap: 12px;
}

/* ===== BOTONES ===== */

.btn-calc {

  height: 60px;

  border-radius: 16px;

  border: none;

  font-size: 1.2rem;

  font-weight: 900;

  display: flex;

  align-items: center;

  justify-content: center;

  cursor: pointer;

  transition: 0.2s;

  user-select: none;
}

.btn-calc:hover {

  transform: scale(1.05);
}

/* ===== BOTONES NUMEROS ===== */

.btn-num {

  background: #d6001c;

  color: white;

  border: 2px solid #ff4d6d;

  box-shadow: 0 5px 0 #8b0000;
}

.btn-num:active {

  transform: translateY(3px);

  box-shadow: 0 2px 0 #8b0000;
}

/* ===== BOTONES OPERACIONES ===== */

.btn-op {

  background: #003b8b;

  color: white;

  border: 2px solid #00c3ff;

  box-shadow: 0 5px 0 #001f4d;
}

.btn-op:active {

  transform: translateY(3px);

  box-shadow: 0 2px 0 #001f4d;
}

/* ===== BOTON C ===== */

.btn-c {

  background: #ff003c;

  color: white;

  box-shadow: 0 5px 0 #8b0000;
}

/* ===== BOTON IGUAL ===== */

.btn-igual {

  background: #00c3ff;

  color: white;

  grid-column: span 2;

  box-shadow: 0 5px 0 #006b8b;
}

.btn-igual:active {

  transform: translateY(3px);

  box-shadow: 0 2px 0 #006b8b;
}

/* ===== BOTON NUMERO PAR ===== */

.btn-primo {

  grid-column: span 4;

  background-image:
  url('https://wallpapercave.com/wp/wp5128415.jpg');

  background-size: cover;

  background-position: center;

  color: white;

  border: 2px solid #ff003c;

  font-size: 1rem;

  font-weight: bold;

  height: 55px;

  text-shadow: 0 0 10px black;

  box-shadow: 0 5px 0 #0c0c20;
}

/* ===== FOOTER ===== */

.info-footer {

  font-size: 0.8rem;

  text-align: center;

  margin-top: 15px;

  color: #ffffff;
}

</style>

</head>

<body>

<div class="calc-card">

<div class="calc-header">

🕷️ SPIDERMAN VS VENOM 🕷️

</div>

<div class="display-box">

<div id="expresion"></div>

<div id="pantalla">0</div>

</div>

<div class="grid-teclado">

<button class="btn-calc btn-c" onclick="limpiar()">C</button>

<button class="btn-calc btn-op" onclick="borrar()">⌫</button>

<button class="btn-calc btn-op" onclick="setOp('%')">%</button>

<button class="btn-calc btn-op" onclick="setOp('/')">÷</button>

<button class="btn-calc btn-num" onclick="num('7')">7</button>

<button class="btn-calc btn-num" onclick="num('8')">8</button>

<button class="btn-calc btn-num" onclick="num('9')">9</button>

<button class="btn-calc btn-op" onclick="setOp('*')">×</button>

<button class="btn-calc btn-num" onclick="num('4')">4</button>

<button class="btn-calc btn-num" onclick="num('5')">5</button>

<button class="btn-calc btn-num" onclick="num('6')">6</button>

<button class="btn-calc btn-op" onclick="setOp('-')">−</button>

<button class="btn-calc btn-num" onclick="num('1')">1</button>

<button class="btn-calc btn-num" onclick="num('2')">2</button>

<button class="btn-calc btn-num" onclick="num('3')">3</button>

<button class="btn-calc btn-op" onclick="setOp('+')">+</button>

<button class="btn-calc btn-num" style="grid-column: span 2;" onclick="num('0')">0</button>

<button class="btn-calc btn-num" onclick="punto()">.</button>

<button class="btn-calc btn-igual" onclick="igual()">=</button>

<button class="btn-calc btn-primo" onclick="numerosPares()">

🔥 VERIFICAR NÚMERO PAR 🔥

</button>

</div>

<div class="info-footer">

🔥 Spider-Man & Venom Edition 🔥

</div>

</div>

<script>

let a = '', b = '', op = '', reset = false;

const p = document.getElementById('pantalla');

const e = document.getElementById('expresion');

function render() {

  p.innerText = (op === '' ? a : b) || '0';

  e.innerText = op === '' ? '' : `${a} ${op} ${b}`;
}

function num(n) {

  if(reset) {

    a = '';

    b = '';

    op = '';

    reset = false;
  }

  if(op === '') a += n;

  else b += n;

  render();
}

function punto() {

  if(op === '') {

    if(!a.includes('.'))
      a += (a==='' ? '0.' : '.');
  }

  else {

    if(!b.includes('.'))
      b += (b==='' ? '0.' : '.');
  }

  render();
}

function setOp(o) {

  if(a === '') a = '0';

  if(b !== '') igual();

  op = o;

  reset = false;

  render();
}

function igual() {

  if(a === '' || b === '' || op === '') return;

  let res = 0;

  let n1 = parseFloat(a);

  let n2 = parseFloat(b);

  switch(op) {

    case '+': res = n1 + n2; break;

    case '-': res = n1 - n2; break;

    case '*': res = n1 * n2; break;

    case '/': res = n2 !== 0 ? n1 / n2 : 'Error'; break;

    case '%': res = n1 % n2; break;
  }

  a = String(res);

  b = '';

  op = '';

  reset = true;

  render();
}

function limpiar() {

  a = '';

  b = '';

  op = '';

  reset = false;

  render();
}

function borrar() {

  if(op === '')
    a = a.slice(0,-1);

  else
    b = b.slice(0,-1);

  render();
}

/* ===== NUMEROS PARES ===== */

function numerosPares() {

  let n = parseInt(p.innerText);

  if(isNaN(n)) {

    alert("Ingresa un número");

    return;
  }

  if(n % 2 === 0) {

    alert("✅ " + n + " ES un número PAR");
  }

  else {

    alert("❌ " + n + " NO es un número PAR");
  }
}

</script>

</body>
</html>
