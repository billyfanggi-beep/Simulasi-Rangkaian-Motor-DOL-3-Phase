

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulasi Pagar Otomatis DOL 3 Fasa</title>

<style>
:root {
  --bg:#07111f;
  --panel:#101e31;
  --cyan:#42d9ff;
  --green:#35e58a;
  --red:#ff526b;
  --amber:#ffc857;
  --muted:#9db2c9;
  --white:#f4f8ff;
}

* {box-sizing:border-box}

body {
  margin:0;
  background:radial-gradient(circle at 50% -20%,#1b4770,#0b1b30 42%,#050b14);
  color:var(--white);
  font-family:Arial,sans-serif;
}

header {
  padding:22px 16px;
  text-align:center;
}

.eyebrow {
  color:var(--cyan);
  font-size:11px;
  letter-spacing:3px;
  font-weight:bold;
}

h1 {
  font-size:clamp(23px,4vw,38px);
  margin:10px 0;
  text-shadow:0 0 24px #28bfff55;
}

.subtitle {color:var(--muted);font-size:13px}

.wrap {max-width:1250px;margin:auto;padding:0 14px 28px}

.grid {
  display:grid;
  grid-template-columns:1.7fr .8fr;
  gap:14px;
}

.panel {
  background:linear-gradient(145deg,#14263d,#0c192a);
  border:1px solid #2a4969;
  border-radius:17px;
  box-shadow:0 12px 35px #0005;
  overflow:hidden;
}

.panel-head {
  display:flex;
  justify-content:space-between;
  padding:13px 16px;
  border-bottom:1px solid #28415e;
}

.tag {
  color:var(--cyan);
  border:1px solid #2786a7;
  padding:5px 8px;
  border-radius:20px;
  font-size:10px;
}

/* AREA PAGAR */

.scene {
  position:relative;
  height:350px;
  overflow:hidden;
  background:linear-gradient(#65b9e8 0%,#b6e4f4 48%,#638b65 49%,#31543c 100%);
}

.sun {
  position:absolute;
  width:62px;
  height:62px;
  border-radius:50%;
  background:#fff4b0;
  box-shadow:0 0 45px #fff2a8;
  top:28px;
  right:12%;
}

.cloud {
  position:absolute;
  top:65px;
  left:12%;
  width:100px;
  height:25px;
  background:#ffffffa8;
  border-radius:30px;
  animation:cloud 22s linear infinite;
}

.cloud:before,.cloud:after {
  content:"";
  position:absolute;
  background:inherit;
  border-radius:50%;
}

.cloud:before {
  width:38px;height:38px;left:16px;top:-18px;
}

.cloud:after {
  width:48px;height:48px;right:13px;top:-25px;
}

@keyframes cloud {
  from {transform:translateX(-120px)}
  to {transform:translateX(800px)}
}

.house {
  position:absolute;
  right:7%;
  bottom:105px;
  width:34%;
  height:145px;
  background:linear-gradient(90deg,#e5e8e7,#b9c8cc);
  border:4px solid #6c8790;
}

.roof {
  position:absolute;
  left:-15px;
  top:-48px;
  width:calc(100% + 30px);
  height:55px;
  background:#334c63;
  clip-path:polygon(50% 0,100% 100%,0 100%);
}

.window {
  position:absolute;
  top:35px;
  left:12%;
  width:24%;
  height:48px;
  background:#26475b;
  border:5px solid #f4f0d9;
}

.door {
  position:absolute;
  right:12%;
  bottom:0;
  width:23%;
  height:83px;
  background:#5a4236;
  border:5px solid #f1e6ca;
}

.ground {
  position:absolute;
  bottom:0;
  width:100%;
  height:112px;
  background:linear-gradient(165deg,#7d8990,#485b65 50%,#263a43);
  clip-path:polygon(0 20%,100% 0,100% 100%,0 100%);
}

.drive-line {
  position:absolute;
  bottom:36px;
  width:100%;
  border-top:3px dashed #e7e6c4;
}

.wall {
  position:absolute;
  bottom:95px;
  height:112px;
  width:13%;
  background:linear-gradient(90deg,#9eabb0,#dce1df,#7c9299);
  border:4px solid #687e86;
  z-index:2;
}

.wall.left {left:0}
.wall.right {right:0}

.pillar {
  position:absolute;
  bottom:95px;
  width:34px;
  height:155px;
  background:linear-gradient(90deg,#637985,#e3e8e5,#7e9299);
  border:3px solid #536a75;
  z-index:4;
}

.pillar.left {left:10%}
.pillar.right {right:10%}

.lamp {
  position:absolute;
  top:-27px;
  left:5px;
  width:18px;
  height:25px;
  background:#f9dc83;
  border:3px solid #344c5c;
  border-radius:8px;
  box-shadow:0 0 17px #fff0a0;
}

.gate-track {
  position:absolute;
  left:12%;
  bottom:105px;
  width:76%;
  height:13px;
  background:#1c2b35;
  border:2px solid #b6c9d0;
  border-radius:8px;
  z-index:5;
}

.gate {
  position:absolute;
  z-index:6;
  left:12%;
  bottom:118px;
  width:61%;
  height:105px;
  transform:translateX(0);
  transition:transform .09s linear;
  filter:drop-shadow(0 8px 5px #0006);
}

.gate svg {width:100%;height:100%}

.motion-arrow {
  position:absolute;
  right:17%;
  bottom:155px;
  color:white;
  font-size:32px;
  opacity:0;
  z-index:7;
}

.scene.moving-open .motion-arrow {
  opacity:1;
  animation:arrow 1s infinite;
}

.scene.moving-close .motion-arrow {
  opacity:1;
  transform:rotate(180deg);
  animation:arrow 1s infinite;
}

@keyframes arrow {
  50% {translate:12px 0;opacity:.45}
}

.scene-label {
  position:absolute;
  top:14px;
  left:14px;
  padding:8px 11px;
  border-radius:9px;
  background:#071522c9;
  border:1px solid #ffffff55;
  font-size:12px;
  font-weight:bold;
  z-index:8;
}

/* PROGRESS */

.progress-wrap {padding:14px 16px}

.progress-meta {
  display:flex;
  justify-content:space-between;
  color:var(--muted);
  font-size:12px;
  margin-bottom:8px;
}

.progress {
  height:13px;
  background:#07111c;
  border:1px solid #35506b;
  border-radius:20px;
  overflow:hidden;
}

.progress span {
  display:block;
  height:100%;
  width:0;
  background:linear-gradient(90deg,#12b8e8,#35e58a);
  box-shadow:0 0 15px #35e58a88;
}

/* TOMBOL */

.control {padding:15px 16px 17px}

.buttons {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:9px;
}

button {
  border:0;
  border-radius:12px;
  padding:13px 8px;
  color:white;
  font-weight:bold;
  cursor:pointer;
  box-shadow:0 5px 0 #0005;
  transition:.12s;
}

button:active {
  transform:translateY(3px);
}

.btn-open {background:linear-gradient(#27df87,#079b59)}
.btn-stop {background:linear-gradient(#ff7585,#c72c48)}
.btn-close {background:linear-gradient(#ff9d55,#d34c26)}
.btn-auto {background:linear-gradient(#45b9ff,#1769b2)}
.btn-reset {background:linear-gradient(#71849a,#3c526b)}

.small-note {
  font-size:11px;
  color:var(--muted);
  margin-top:12px;
  line-height:1.5;
}

.side {
  display:grid;
  gap:14px;
  align-content:start;
}

/* STATUS */

.status-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:9px;
  padding:13px;
}

.status-card {
  background:#091727;
  border:1px solid #28435f;
  border-radius:12px;
  padding:11px;
}

.status-card small {
  display:block;
  color:var(--muted);
  font-size:10px;
  margin-bottom:7px;
}

.status-card b {font-size:13px}

.dot {
  display:inline-block;
  width:9px;
  height:9px;
  border-radius:50%;
  background:#60758a;
  margin-right:6px;
}

.dot.on {
  background:var(--green);
  box-shadow:0 0 12px var(--green);
}

.dot.trip {
  background:var(--red);
  box-shadow:0 0 12px var(--red);
}

/* MOTOR */

.motor-box {
  padding:15px;
  text-align:center;
}

.motor-icon {
  width:105px;
  height:85px;
  margin:10px auto;
  position:relative;
  border-radius:17px;
  background:linear-gradient(135deg,#37bfff,#07508b);
  border:4px solid #9ce7ff;
  box-shadow:0 0 25px #20a9ff33;
}

.motor-icon:before {
  content:"";
  position:absolute;
  left:-15px;
  top:23px;
  width:18px;
  height:34px;
  background:#b8d9e5;
  border-radius:5px;
}

.motor-icon:after {
  content:"";
  position:absolute;
  right:-18px;
  top:30px;
  width:18px;
  height:20px;
  background:#c8e3ec;
}

.ribs {
  position:absolute;
  inset:8px 14px;
  background:repeating-linear-gradient(
    90deg,transparent 0 8px,#b4edff 9px 11px,transparent 12px 17px
  );
}

.motor-state {
  font-weight:bold;
  color:var(--cyan);
  font-size:13px;
}

/* WIRING */

.wiring {padding:14px}

.wire-row {
  display:flex;
  align-items:center;
  gap:8px;
  margin:8px 0;
  font-size:11px;
  color:var(--muted);
}

.wire {
  height:4px;
  flex:1;
  border-radius:4px;
  background:#41566b;
}

.wire.live {
  background:linear-gradient(90deg,#f04d62,#ffce55,#3baaff);
  box-shadow:0 0 9px #43c8ff66;
}

.log {
  padding:12px 14px;
  max-height:145px;
  overflow:auto;
  font:11px/1.6 monospace;
  color:#b9d0e4;
}

.log div {
  border-bottom:1px solid #ffffff0b;
  padding:3px 0;
}

.footer {
  text-align:center;
  color:#7f96ad;
  font-size:10px;
  padding:18px;
}

@media(max-width:800px) {
  .grid {grid-template-columns:1fr}
  .scene {height:300px}
  .house {width:39%;right:4%}
  .pillar.left {left:7%}
  .pillar.right {right:7%}
  .gate {left:9%;width:68%}
  .gate-track {left:8%;width:84%}
}

@media(max-width:430px) {
  .scene {height:260px}
  .house {height:110px;bottom:95px}
  .gate {height:85px;bottom:108px}
  .gate-track {bottom:95px}
  .pillar {height:125px;bottom:95px}
  .wall {bottom:95px;height:85px}
  .buttons {grid-template-columns:1fr 1fr}
}
</style>
</head>

<body>

<header>
  <div class="eyebrow"></div>
  <h1>SIMULASI PAGAR OTOMATIS</h1>
  <div class="subtitle">
    Motor induksi 3 fasa • DOL Forward / Reverse • Limit switch
  </div>
</header>

<main class="wrap">
<div class="grid">

<section class="panel">
  <div class="panel-head">
    <strong>01 / AREA PAGAR</strong>
    <span class="tag">LIVE SIMULATION</span>
  </div>

  <div class="scene" id="scene">
    <div class="sun"></div>
    <div class="cloud"></div>

    <div class="house">
      <div class="roof"></div>
      <div class="window"></div>
      <div class="door"></div>
    </div>

    <div class="ground">
      <div class="drive-line"></div>
    </div>

    <div class="wall left"></div>
    <div class="wall right"></div>

    <div class="pillar left"><div class="lamp"></div></div>
    <div class="pillar right"><div class="lamp"></div></div>

    <div class="gate-track"></div>

    <div class="gate" id="gate">
      <svg viewBox="0 0 620 120" preserveAspectRatio="none">
        <defs>
          <linearGradient id="metal" x2="0" y2="1">
            <stop stop-color="#d9edf3"/>
            <stop offset=".45" stop-color="#6e8997"/>
            <stop offset="1" stop-color="#263f50"/>
          </linearGradient>
        </defs>

        <rect x="2" y="2" width="616" height="116"
          rx="3" fill="#263b4b" stroke="#e1f4fa" stroke-width="5"/>

        <rect x="10" y="10" width="600" height="100"
          fill="url(#metal)" opacity=".3"/>

        <g stroke="#d8edf4" stroke-width="7">
          <path d="
            M25 12V108 M55 12V108 M85 12V108
            M115 12V108 M145 12V108 M175 12V108
            M205 12V108 M235 12V108 M265 12V108
            M295 12V108 M325 12V108 M355 12V108
            M385 12V108 M415 12V108 M445 12V108
            M475 12V108 M505 12V108 M535 12V108
            M565 12V108 M595 12V108"/>
        </g>

        <path d="M8 27H612 M8 91H612"
          stroke="#20394a" stroke-width="7"/>
      </svg>
    </div>

    <div class="motion-arrow">➜</div>

    <div class="scene-label" id="sceneLabel">
      ● PAGAR TERTUTUP
    </div>
  </div>

  <div class="progress-wrap">
    <div class="progress-meta">
      <span>POSISI PAGAR</span>
      <b id="positionText">0%</b>
    </div>
    <div class="progress">
      <span id="progressBar"></span>
    </div>
  </div>

  <div class="control">
    <div class="buttons">
      <button class="btn-open" id="openBtn">▲ BUKA</button>
      <button class="btn-stop" id="stopBtn">■ STOP</button>
      <button class="btn-close" id="closeBtn">▼ TUTUP</button>
      <button class="btn-auto" id="autoBtn">↻ AUTO</button>
    </div>

    <div style="display:flex;gap:9px;margin-top:10px">
      <button class="btn-reset" id="resetBtn" style="flex:1">
        ⟲ RESET POSISI
      </button>
      <button class="btn-reset" id="tripBtn" style="flex:1">
        ⚡ TEST OVERLOAD
      </button>
    </div>

    <div class="small-note">
      Tekan BUKA atau TUTUP untuk menggerakkan pagar.
      AUTO menjalankan siklus buka, jeda, lalu tutup.
      STOP menghentikan gerakan kapan saja.
    </div>
  </div>
</section>

<aside class="side">

<section class="panel">
  <div class="panel-head">
    <strong>02 / STATUS SISTEM</strong>
    <span class="tag" id="systemTag">READY</span>
  </div>

  <div class="status-grid">
    <div class="status-card">
      <small>KONTAKTOR K1</small>
      <b><i class="dot" id="k1dot"></i><span id="k1text">OFF / BUKA</span></b>
    </div>

    <div class="status-card">
      <small>KONTAKTOR K2</small>
      <b><i class="dot" id="k2dot"></i><span id="k2text">OFF / TUTUP</span></b>
    </div>

    <div class="status-card">
      <small>LIMIT LS1</small>
      <b><i class="dot" id="ls1dot"></i><span id="ls1text">OFF</span></b>
    </div>

    <div class="status-card">
      <small>LIMIT LS2</small>
      <b><i class="dot on" id="ls2dot"></i><span id="ls2text">ON</span></b>
    </div>

    <div class="status-card">
      <small>INTERLOCK</small>
      <b><i class="dot on"></i>AKTIF</b>
    </div>

    <div class="status-card">
      <small>OVERLOAD</small>
      <b><i class="dot on" id="olDot"></i><span id="olText">NORMAL</span></b>
    </div>
  </div>
</section>

<section class="panel">
  <div class="panel-head">
    <strong>03 / MOTOR 3 FASA</strong>
    <span class="tag">DOL</span>
  </div>

  <div class="motor-box">
    <div class="motor-icon">
      <div class="ribs"></div>
    </div>

    <div class="motor-state" id="motorState">
      MOTOR BERHENTI
    </div>

    <p style="font-size:11px;color:#9db2c9">
      Arah putaran:
      <b id="motorDirection" style="color:white">-</b>
    </p>

    <p style="font-size:11px;color:#9db2c9">
      Suplai simulasi: R • S • T / 3~
    </p>
  </div>
</section>

<section class="panel">
  <div class="panel-head">
    <strong>04 / RANGKAIAN DAYA</strong>
    <span class="tag">FWD / REV</span>
  </div>

  <div class="wiring">
    <div class="wire-row">
      <b>R</b><span class="wire" id="wr"></span>
      <b>S</b><span class="wire" id="ws"></span>
      <b>T</b><span class="wire" id="wt"></span>
    </div>

    <div class="wire-row">
      MCB 3P <span class="wire live"></span> OVERLOAD
    </div>

    <div class="wire-row">
      K1 — BUKA <span class="wire" id="wk1"></span>
    </div>

    <div class="wire-row">
      K2 — TUTUP <span class="wire" id="wk2"></span>
    </div>

    <div class="wire-row">
      MOTOR 3 FASA <span class="wire" id="wm"></span>
    </div>

    <p style="font-size:10px;color:#8fa8bf">
      K1 dan K2 menggunakan interlock agar tidak aktif bersamaan.
    </p>
  </div>
</section>

<section class="panel">
  <div class="panel-head">
    <strong>05 / CATATAN OPERASI</strong>
    <span class="tag">EVENT LOG</span>
  </div>
  <div class="log" id="log">
    <div>[SYSTEM] Simulasi siap dijalankan.</div>
    <div>[LIMIT] LS2 aktif — pagar tertutup.</div>
  </div>
</section>

</aside>
</div>

<div class="footer">
  
</div>
</main>

<script>
let position = 0;
let direction = null;
let timer = null;
let tripped = false;
let autoTimer = null;

const $ = id => document.getElementById(id);

function log(message) {
  const d = document.createElement('div');
  d.textContent = '[' +
    new Date().toLocaleTimeString('id-ID') +
    '] ' + message;

  $('log').prepend(d);
}

function render() {
  $('gate').style.transform =
    `translateX(${position * 0.98}%)`;

  $('positionText').textContent =
    Math.round(position) + '%';

  $('progressBar').style.width =
    position + '%';

  const open = position >= 100;
  const closed = position <= 0;

  $('ls1dot').className = 'dot' + (open ? ' on' : '');
  $('ls1text').textContent = open ? 'ON' : 'OFF';

  $('ls2dot').className = 'dot' + (closed ? ' on' : '');
  $('ls2text').textContent = closed ? 'ON' : 'OFF';

  $('sceneLabel').textContent =
    direction === 'open' ? '● PAGAR SEDANG MEMBUKA' :
    direction === 'close' ? '● PAGAR SEDANG MENUTUP' :
    open ? '● PAGAR TERBUKA' :
    closed ? '● PAGAR TERTUTUP' :
    '● PAGAR BERHENTI';

  $('scene').classList.toggle(
    'moving-open', direction === 'open'
  );

  $('scene').classList.toggle(
    'moving-close', direction === 'close'
  );

  $('k1dot').className =
    'dot' + (direction === 'open' ? ' on' : '');

  $('k2dot').className =
    'dot' + (direction === 'close' ? ' on' : '');

  $('k1text').textContent =
    direction === 'open' ? 'ON / BUKA' : 'OFF / BUKA';

  $('k2text').textContent =
    direction === 'close' ? 'ON / TUTUP' : 'OFF / TUTUP';

  $('motorState').textContent =
    direction ? 'MOTOR BERPUTAR' : 'MOTOR BERHENTI';

  $('motorDirection').textContent =
    direction === 'open' ? 'MAJU — BUKA' :
    direction === 'close' ? 'BALIK — TUTUP' : '-';

  $('systemTag').textContent =
    tripped ? 'TRIP' : direction ? 'RUNNING' : 'READY';

  $('olDot').className =
    'dot ' + (tripped ? 'trip' : 'on');

  $('olText').textContent =
    tripped ? 'TRIP' : 'NORMAL';

  ['wk1','wk2','wm','wr','ws','wt'].forEach(id => {
    $(id).classList.toggle(
      'live', !!direction && !tripped
    );
  });
}

function stop(message = 'Motor dihentikan.') {
  if (timer) {
    clearInterval(timer);
    timer = null;
  }

  const was = direction;
  direction = null;
  render();

  if (was) log(message);
}

function start(dir) {
  if (tripped) {
    log('Perintah ditolak: overload trip.');
    return;
  }

  if (direction === dir) return;

  if (
    (dir === 'open' && position >= 100) ||
    (dir === 'close' && position <= 0)
  ) {
    log('Limit switch akhir sudah aktif.');
    return;
  }

  stop('Arah gerak dihentikan sebelum pembalikan.');

  direction = dir;
  render();

  log(
    dir === 'open'
      ? 'K1 ON — motor membuka pagar.'
      : 'K2 ON — motor menutup pagar.'
  );

  timer = setInterval(() => {
    position = Math.max(
      0,
      Math.min(
        100,
        position + (direction === 'open' ? 0.65 : -0.65)
      )
    );

    render();

    if (position >= 100 && direction === 'open') {
      stop('LS1 aktif — pagar terbuka, K1 OFF.');
    }

    if (position <= 0 && direction === 'close') {
      stop('LS2 aktif — pagar tertutup, K2 OFF.');
    }
  }, 35);
}

function cancelAuto() {
  if (autoTimer) {
    clearTimeout(autoTimer);
    autoTimer = null;
  }
}

function autoCycle() {
  if (tripped) return;

  cancelAuto();
  log('Mode AUTO dimulai.');

  if (position >= 100) {
    start('close');
    return;
  }

  start('open');

  const waitOpen = () => {
    if (tripped) return;

    if (position >= 100 && !direction) {
      autoTimer = setTimeout(() => {
        start('close');

        const waitClose = () => {
          if (position <= 0 && !direction) {
            log('Siklus AUTO selesai.');
            cancelAuto();
          } else {
            autoTimer = setTimeout(waitClose, 150);
          }
        };

        waitClose();
      }, 1300);

    } else {
      autoTimer = setTimeout(waitOpen, 150);
    }
  };

  waitOpen();
}

// TOMBOL KONTROL

$('openBtn').onclick = () => {
  cancelAuto();
  start('open');
};

$('closeBtn').onclick = () => {
  cancelAuto();
  start('close');
};

$('stopBtn').onclick = () => {
  cancelAuto();
  stop('STOP ditekan — motor berhenti.');
};

$('autoBtn').onclick = autoCycle;

$('resetBtn').onclick = () => {
  cancelAuto();
  stop('Reset dilakukan.');

  if (tripped) {
    log('Reset posisi ditolak: reset overload terlebih dahulu.');
    return;
  }

  position = 0;
  render();
  log('Posisi kembali ke 0% — LS2 aktif.');
};

$('tripBtn').onclick = () => {
  if (tripped) {
    tripped = false;
    render();
    log('Overload di-reset — proteksi normal.');
    $('tripBtn').textContent = '⚡ TEST OVERLOAD';
  } else {
    cancelAuto();
    tripped = true;
    stop('Overload trip — motor diputus.');
    render();
    log('Proteksi overload aktif!');
    $('tripBtn').textContent = '↻ RESET OVERLOAD';
  }
};

render();
</script>

</body>
</html>
