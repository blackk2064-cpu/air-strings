<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>أوتار الهواء</title>
<style>
:root{color-scheme:light dark;--bg:#f4f1fb;--fg:#1d1638}
@media (prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#141028;--fg:#f4efff}}
html,body{margin:0;height:100%;overflow:hidden;background:var(--bg);color:var(--fg);font-family:system-ui,sans-serif}
video{position:fixed;width:1px;height:1px;opacity:0}
canvas{position:fixed;inset:0;width:100%;height:100%}
#start{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;padding:24px;text-align:center;background:var(--bg)}
h1{margin:0;font-size:2.4rem}
p{max-width:320px;line-height:1.9;margin:0}
button{font:inherit;font-weight:700;border:0;border-radius:99px;padding:14px 32px;background:#ffc94d;color:#241a02}
#clear{position:fixed;left:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));display:none}
</style>
</head>
<body>
<video id="v" playsinline muted></video>
<canvas id="c"></canvas>
<button id="clear">مسح الأوتار</button>
<div id="start">
  <h1>أوتار الهواء</h1>
  <p>ضع الهاتف أمامك. اضمم الإبهام والسبابة والوسطى، اسحب يدك ثم أفلت لترسم وتراً. مرّر إصبعك على الوتر لتعزف.</p>
  <p>وتر أطول = صوت أغلظ. أمسك طرف الوتر واسحبه لتثني النغمة.</p>
  <button id="go">شغّل الكاميرا</button>
  <p id="msg" role="status"></p>
</div>
<script type="module">
const LIB = "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14";
const MODEL = "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task";
const $ = id => document.getElementById(id);
const video = $("v"), canvas = $("c"), g = canvas.getContext("2d");
const COLORS = ["#ff7ab6","#ffd166","#6fe3f2","#a8f59a","#c6a0ff"];
const CHAINS = [[0,1,2,3,4],[0,5,6,7,8],[0,9,10,11,12],[0,13,14,15,16],[0,17,18,19,20]];
const NOTES = [];
for (let o = 3; o <= 5; o++)
  [["C",0],["D",2],["E",4],["G",7],["A",9]].forEach(([n,s]) =>
    NOTES.push({name: n + o, f: 130.81 * 2 ** (o - 3 + s / 12)}));

let ac, out, tracker, strings = [], hands = {}, lastTime = -1;
const cache = {};
const dist = (a, b) => Math.hypot(a.x - b.x, a.y - b.y);
const side = (a, b, c) => (b.x - a.x) * (c.y - a.y) - (b.y - a.y) * (c.x - a.x);
const crosses = (p, q, a, b) => side(a,b,p) * side(a,b,q) < 0 && side(p,q,a) * side(p,q,b) < 0;

// صوت وتر مُولّد بطريقة Karplus-Strong
function buffer(i) {
  if (cache[i]) return cache[i];
  const sr = ac.sampleRate, N = Math.round(sr / NOTES[i].f), len = Math.floor(sr * 2.5);
  const buf = ac.createBuffer(1, len, sr), d = buf.getChannelData(0);
  let prev = 0;
  for (let n = 0; n < N; n++) d[n] = prev = (prev + Math.random() * 2 - 1) / 2;
  for (let n = N; n < len; n++) d[n] = 0.498 * (d[n - N] + d[Math.max(0, n - N - 1)]);
  return cache[i] = buf;
}
function pluck(s, vol) {
  const src = ac.createBufferSource(), gain = ac.createGain();
  src.buffer = buffer(s.note);
  gain.gain.value = vol;
  src.connect(gain).connect(out);
  src.start();
  s.src = src;
  s.len0 = dist(s.a, s.b);
  s.amp = 5 + vol * 12;
}
function noteFor(s) {
  const max = Math.max(canvas.width, canvas.height) * 0.8;
  const t = Math.min(1, Math.max(0, (dist(s.a, s.b) - 60) / (max - 60)));
  return Math.round((1 - t) * (NOTES.length - 1));
}

function startGrab(h, pos) {
  h.open = 0;
  for (const s of strings)
    for (const end of ["a","b"])
      if (dist(s[end], pos) < 40) { h.grab = {s, end}; return; }
  const s = {a: {...pos}, b: {...pos}, note: 0, amp: 0};
  strings.push(s);
  if (strings.length > 10) strings.shift();
  h.grab = {s, end: "b"};
}
function moveGrab(h, pos) {
  const {s, end} = h.grab;
  s[end] = pos;
  s.note = noteFor(s);
  if (s.src) s.src.playbackRate.value = Math.min(2, Math.max(0.5, s.len0 / Math.max(1, dist(s.a, s.b))));
}
function endGrab(h) {
  const grab = h.grab;
  if (!grab) return;
  h.grab = null;
  if (dist(grab.s.a, grab.s.b) < 50) strings = strings.filter(s => s !== grab.s);
}
function checkPluck(h, t, p, now) {
  const prev = h.tips[t];
  h.tips[t] = {x: p.x, y: p.y, time: now};
  if (!prev) return;
  const speed = dist(prev, p) / Math.max(1, now - prev.time);
  for (const s of strings) {
    if (now - (s.hit || 0) < 140 || !crosses(prev, p, s.a, s.b)) continue;
    s.hit = now;
    pluck(s, Math.min(1.2, 0.3 + speed * 0.6));
  }
}

function track(res, now, box) {
  const seen = new Set();
  res.landmarks.forEach((lm, i) => {
    let key = (res.handednesses || res.handedness)?.[i]?.[0]?.categoryName || "h" + i;
    if (seen.has(key)) key += "2";
    seen.add(key);
    const h = hands[key] ||= {tips: {}, open: 0};
    const p = lm.map(q => ({x: box.x + (1 - q.x) * box.w, y: box.y + q.y * box.h}));
    h.p = p;
    h.miss = 0;
    const size = dist(p[0], p[9]) || 1;
    const spread = Math.max(dist(p[4], p[8]), dist(p[4], p[12])) / size;
    const pos = {x: (p[4].x + p[8].x + p[12].x) / 3, y: (p[4].y + p[8].y + p[12].y) / 3};
    if (!h.grab) {
      if (spread < 0.45) startGrab(h, pos);
    } else {
      h.open = spread > 0.7 ? h.open + 1 : 0;
      if (h.open >= 3) endGrab(h); else moveGrab(h, pos);
    }
    if (h.grab) h.tips = {};
    else [8,12,16,20].forEach(t => checkPluck(h, t, p[t], now));
  });
  for (const k in hands) {
    if (seen.has(k)) continue;
    const h = hands[k];
    h.p = null;
    h.tips = {};
    if ((h.miss = (h.miss || 0) + 1) > 8) { endGrab(h); delete hands[k]; }
  }
}

function frame(now) {
  requestAnimationFrame(frame);
  if (canvas.width !== innerWidth || canvas.height !== innerHeight) {
    canvas.width = innerWidth;
    canvas.height = innerHeight;
  }
  if (!video.videoWidth) return;
  const k = Math.max(canvas.width / video.videoWidth, canvas.height / video.videoHeight);
  const w = video.videoWidth * k, hgt = video.videoHeight * k;
  const box = {w, h: hgt, x: (canvas.width - w) / 2, y: (canvas.height - hgt) / 2};
  if (video.currentTime !== lastTime) {
    lastTime = video.currentTime;
    track(tracker.detectForVideo(video, now), now, box);
  }
  g.save();
  g.translate(canvas.width, 0);
  g.scale(-1, 1);
  g.drawImage(video, box.x, box.y, box.w, box.h);
  g.restore();
  g.fillStyle = "rgba(20,16,40,.45)";
  g.fillRect(0, 0, canvas.width, canvas.height);

  g.lineCap = "round";
  g.lineWidth = 3;
  for (const h of Object.values(hands)) {
    if (!h.p) continue;
    CHAINS.forEach((chain, i) => {
      g.strokeStyle = COLORS[i];
      g.beginPath();
      chain.forEach((j, n) => n ? g.lineTo(h.p[j].x, h.p[j].y) : g.moveTo(h.p[j].x, h.p[j].y));
      g.stroke();
    });
  }
  g.font = "bold 18px serif";
  g.textAlign = "center";
  for (const s of strings) {
    s.amp *= 0.95;
    const dx = s.b.x - s.a.x, dy = s.b.y - s.a.y, L = Math.hypot(dx, dy) || 1;
    const off = Math.sin(now * 0.09) * s.amp * 2;
    const mx = (s.a.x + s.b.x) / 2, my = (s.a.y + s.b.y) / 2;
    g.strokeStyle = s.amp > 1 ? "#ffd166" : "#fff";
    g.shadowColor = "#ffc94d";
    g.shadowBlur = 12;
    g.beginPath();
    g.moveTo(s.a.x, s.a.y);
    g.quadraticCurveTo(mx - dy / L * off, my + dx / L * off, s.b.x, s.b.y);
    g.stroke();
    g.shadowBlur = 0;
    g.fillStyle = "#fff";
    for (const e of [s.a, s.b]) {
      g.beginPath();
      g.arc(e.x, e.y, 7, 0, 7);
      g.fill();
    }
    g.fillText(NOTES[s.note].name, mx, my - 14);
  }
}

$("go").onclick = async () => {
  const msg = $("msg");
  $("go").disabled = true;
  try {
    if (!navigator.mediaDevices?.getUserMedia)
      throw new Error("الكاميرا لا تعمل هنا. افتح الصفحة من رابط https في Chrome أو Safari.");
    ac ||= new (window.AudioContext || window.webkitAudioContext)();
    ac.resume();
    out = ac.createDynamicsCompressor();
    out.connect(ac.destination);
    msg.textContent = "جارٍ التحميل... أول مرة قد تأخذ دقيقة";
    video.srcObject = await navigator.mediaDevices.getUserMedia({
      video: {facingMode: "user", width: {ideal: 640}, height: {ideal: 480}}, audio: false
    });
    await video.play();
    const {HandLandmarker, FilesetResolver} = await import(LIB + "/vision_bundle.mjs");
    const files = await FilesetResolver.forVisionTasks(LIB + "/wasm");
    const make = delegate => HandLandmarker.createFromOptions(files, {
      baseOptions: {modelAssetPath: MODEL, delegate}, runningMode: "VIDEO", numHands: 2
    });
    tracker = await make("GPU").catch(() => make("CPU"));
    $("start").style.display = "none";
    $("clear").style.display = "block";
    requestAnimationFrame(frame);
  } catch (e) {
    msg.textContent = "تعذّر التشغيل: " + e.message;
    $("go").disabled = false;
  }
};
$("clear").onclick = () => { strings = []; hands = {}; };
</script>
</body>
</html>
