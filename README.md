<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>SBM Studio</title>
<style>
:root{color-scheme:dark;--bg:#1d1830;--lane:#2c2547;--ink:#f3efff;--dim:#aaa0c9;--rec:#ff5470;--wave:#7ee0c3}
body{margin:0;background:var(--bg);color:var(--ink);font:16px -apple-system,sans-serif;padding:calc(env(safe-area-inset-top) + 12px) 14px 140px}
h1{font-size:1.3rem;margin:0 0 4px}
p{color:var(--dim);margin:6px 0}
button,.file{font:inherit;color:var(--ink);background:var(--lane);border:0;border-radius:10px;padding:12px 16px;min-height:44px}
.file{display:inline-block}
input[type=range]{width:100%;height:36px;accent-color:var(--wave)}
.lane{background:var(--lane);border-radius:12px;padding:10px;margin:10px 0}
.lane button{background:var(--bg)}
canvas{width:100%;height:56px}
footer{position:fixed;left:0;right:0;bottom:0;background:var(--lane);padding:12px 14px calc(env(safe-area-inset-bottom) + 12px);display:flex;gap:10px;align-items:center}
#rec{background:var(--rec);color:#1d1830;font-weight:700;flex:1}
#time{font-variant-numeric:tabular-nums;min-width:52px}
</style>
</head>
<body>
<h1>SBM Studio</h1>
<p id="status">Import a beat or just press Record. Wear headphones.</p>

<div class="lane">
  <label class="file">Import beat<input id="file" type="file" accept="audio/*,.wav,.mp3,.m4a,.aac,.aif,.aiff,.flac" hidden></label>
  <p id="beatName">No beat yet</p>
  <label>Beat volume<input id="beatVol" type="range" min="0" max="1.5" step="0.01" value="0.8"></label>
</div>

<div id="takes"></div>

<label>Timing fix: <span id="lagOut"></span> ms<input id="lag" type="range" min="0" max="400" step="5" value="100"></label>
<p>If your vocals sound late against the beat, slide right. If early, slide left.</p>
<button id="export">Make WAV mix</button>
<button id="share" hidden>Save or share mix</button>

<footer>
  <span id="time">0:00</span>
  <button id="play">Play</button>
  <button id="rec">Record</button>
</footer>

<script>
const $ = id => document.getElementById(id);
const say = t => $("status").textContent = t;
let db, ctx, beat = null, takes = [], sources = [], session = null, playing = false, started = 0, timer, mix, busy = false;

// Storage
const open = () => new Promise((ok, no) => {
  const r = indexedDB.open("sbm", 1);
  r.onupgradeneeded = () => ["kv", "takes", "chunks"].forEach(n => r.result.createObjectStore(n));
  r.onsuccess = () => ok(r.result);
  r.onerror = () => no(r.error);
});
function tx(store, mode, fn) {
  return new Promise((ok, no) => {
    const t = db.transaction(store, mode), r = fn(t.objectStore(store));
    t.oncomplete = () => ok(r.result);
    t.onerror = t.onabort = () => { say("Could not save. Your phone may be low on storage."); no(t.error); };
  });
}
const put = (s, k, v) => tx(s, "readwrite", o => o.put(v, k));
const get = (s, k) => tx(s, "readonly", o => o.get(k));
const range = id => IDBKeyRange.bound([id, 0], [id, Infinity]);
const saveTake = t => put("takes", t.id, { id: t.id, name: t.name, rate: t.rate, vol: t.vol, muted: t.muted });

// Audio setup (must start from a tap)
function audio() {
  if (!ctx) ctx = new (window.AudioContext || window.webkitAudioContext)();
  ctx.resume();
  return ctx;
}

async function loadTake(info) {
  const parts = await tx("chunks", "readonly", o => o.getAll(range(info.id)));
  const length = parts.reduce((n, p) => n + p.length, 0);
  if (!length) return;
  const data = new Float32Array(length);
  let at = 0;
  for (const p of parts) { data.set(p, at); at += p.length; }
  takes.push({ ...info, data });
}

function buffer(c, t) {
  const b = c.createBuffer(1, t.data.length, t.rate);
  b.copyToChannel(t.data, 0);
  return b;
}

// Same routing for playback and export
function schedule(c, when) {
  const list = [];
  const add = (buf, vol, offset) => {
    if (offset >= buf.duration) return;
    const s = c.createBufferSource(), g = c.createGain();
    s.buffer = buf; g.gain.value = vol;
    s.connect(g).connect(c.destination);
    s.start(when, offset);
    list.push({ s, g, end: buf.duration - offset });
  };
  if (beat) add(beat, +$("beatVol").value, 0);
  const lag = $("lag").value / 1000;
  takes.filter(t => !t.muted).forEach(t => add(buffer(c, t), t.vol, lag));
  return list;
}

function tick() {
  const s = Math.max(0, ctx.currentTime - started);
  $("time").textContent = Math.floor(s / 60) + ":" + String(Math.floor(s % 60)).padStart(2, "0");
  if (playing && !session && s > Math.max(0, ...sources.map(x => x.end))) stop();
}

function begin() {
  started = ctx.currentTime + 0.3;
  sources = schedule(ctx, started);
  playing = true;
  timer = setInterval(tick, 200);
}

async function stop() {
  clearInterval(timer);
  sources.forEach(x => x.s.stop());
  sources = []; playing = false;
  $("play").textContent = "Play";
  if (!session) return;
  const s = session; session = null;
  busy = true;
  await new Promise(ok => { s.done = ok; s.node.port.postMessage("flush"); setTimeout(ok, 1000); });
  s.stream.getTracks().forEach(t => t.stop());
  s.source.disconnect(); s.node.disconnect();
  await s.saving;
  await loadTake(s.info);
  busy = false;
  $("rec").textContent = "Record";
  render();
  say("Take saved.");
}

// Recorder: collects raw samples and hands them over about once a second
const worklet = `registerProcessor("cap", class extends AudioWorkletProcessor {
  constructor() { super(); this.clear(); this.port.onmessage = () => { this.send(true); }; }
  clear() { this.buf = new Float32Array(48000); this.n = 0; }
  send(last) {
    this.port.postMessage({ data: this.buf.slice(0, this.n), frame: this.first, last });
    this.clear();
  }
  process(inputs) {
    const x = inputs[0][0] || new Float32Array(128);
    if (!this.n) this.first = currentFrame;
    this.buf.set(x, this.n); this.n += x.length;
    if (this.n + 128 > this.buf.length) this.send(false);
    return true;
  }
});`;
let moduleReady;

async function record() {
  audio();
  if (navigator.audioSession) navigator.audioSession.type = "play-and-record";
  const stream = await navigator.mediaDevices.getUserMedia({
    audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false }
  });
  try {
    moduleReady ||= ctx.audioWorklet.addModule(URL.createObjectURL(new Blob([worklet], { type: "text/javascript" })));
    await moduleReady;
    const info = { id: Date.now(), name: "Take " + (takes.length + 1), rate: ctx.sampleRate, vol: 1, muted: false };
    await saveTake(info);
    const source = ctx.createMediaStreamSource(stream);
    const node = new AudioWorkletNode(ctx, "cap");
    const s = session = { info, stream, source, node, saving: Promise.resolve(), n: 0 };
    source.connect(node).connect(ctx.destination); // node outputs silence
    begin();
    const startFrame = Math.round(started * ctx.sampleRate);
    node.port.onmessage = ({ data: m }) => {
      const data = m.data.subarray(Math.max(0, startFrame - m.frame));
      if (data.length) {
        const key = [info.id, s.n++];
        s.saving = s.saving.then(() => put("chunks", key, data.slice())).catch(() => {});
      }
      if (m.last && s.done) s.done();
    };
    stream.getAudioTracks()[0].onended = () => stop();
    $("rec").textContent = "Stop";
    say("Recording…");
  } catch (e) {
    stream.getTracks().forEach(t => t.stop());
    throw e;
  }
}

function render() {
  $("takes").replaceChildren(...takes.map(t => {
    const d = document.createElement("div");
    d.className = "lane";
    d.innerHTML = `<p></p><canvas width="600" height="56"></canvas><input type="range" min="0" max="2" step="0.01" aria-label="Take volume"><button></button> <button>Delete</button>`;
    d.querySelector("p").textContent = `${t.name}, ${(t.data.length / t.rate).toFixed(1)} seconds`;
    const g = d.querySelector("canvas").getContext("2d"), step = Math.ceil(t.data.length / 600);
    g.fillStyle = "#7ee0c3";
    for (let x = 0; x < 600; x++) {
      let peak = 0;
      for (let i = x * step; i < (x + 1) * step && i < t.data.length; i++) peak = Math.max(peak, Math.abs(t.data[i]));
      g.fillRect(x, 28 - peak * 28, 1, Math.max(1, peak * 56));
    }
    const vol = d.querySelector("input"), [mute, del] = d.querySelectorAll("button");
    vol.value = t.vol;
    vol.onchange = () => { t.vol = +vol.value; saveTake(t); };
    mute.textContent = t.muted ? "Unmute" : "Mute";
    mute.onclick = () => { t.muted = !t.muted; saveTake(t); render(); };
    del.onclick = async () => {
      if (session || !confirm("Delete " + t.name + " for good?")) return;
      await tx("takes", "readwrite", o => o.delete(t.id));
      await tx("chunks", "readwrite", o => o.delete(range(t.id)));
      takes = takes.filter(x => x !== t);
      render();
    };
    return d;
  }));
}

function wav(b) {
  const n = b.length, out = new DataView(new ArrayBuffer(44 + n * 4));
  const text = (at, s) => [...s].forEach((c, i) => out.setUint8(at + i, c.charCodeAt(0)));
  text(0, "RIFF"); out.setUint32(4, 36 + n * 4, true); text(8, "WAVEfmt ");
  out.setUint32(16, 16, true); out.setUint16(20, 1, true); out.setUint16(22, 2, true);
  out.setUint32(24, b.sampleRate, true); out.setUint32(28, b.sampleRate * 4, true);
  out.setUint16(32, 4, true); out.setUint16(34, 16, true); text(36, "data"); out.setUint32(40, n * 4, true);
  const ch = [b.getChannelData(0), b.getChannelData(1)];
  let peak = 1;
  ch.forEach(c => c.forEach(v => peak = Math.max(peak, Math.abs(v))));
  for (let i = 0; i < n; i++) for (let c = 0; c < 2; c++)
    out.setInt16(44 + i * 4 + c * 2, ch[c][i] / peak * 32767, true);
  return new File([out.buffer], "SBM mix.wav", { type: "audio/wav" });
}

$("rec").onclick = async () => {
  if (busy) return;
  if (session) return stop();
  busy = true;
  try { if (playing) await stop(); busy = true; await record(); }
  catch (e) { say("Could not record: " + e.message); }
  busy = false;
};
$("play").onclick = () => {
  if (busy) return;
  if (playing) return stop();
  if (!beat && !takes.length) return say("Nothing to play yet.");
  audio(); begin();
  $("play").textContent = "Stop";
};
$("file").onchange = async e => {
  const f = e.target.files[0];
  if (!f || playing) return;
  try {
    say("Loading beat…");
    beat = await audio().decodeAudioData(await f.arrayBuffer());
    await put("kv", "beat", { file: f, name: f.name });
    $("beatName").textContent = f.name;
    say("Beat saved.");
  } catch (err) { say("Could not load that file. Try WAV, MP3 or M4A."); }
};
$("beatVol").oninput = () => { if (beat && sources[0]) sources[0].g.gain.value = +$("beatVol").value; };
$("beatVol").onchange = () => put("kv", "beatVol", $("beatVol").value);
$("lag").oninput = () => $("lagOut").textContent = $("lag").value;
$("lag").onchange = () => put("kv", "lag", $("lag").value);
$("export").onclick = async () => {
  if (busy || session || (!beat && !takes.length)) return;
  say("Mixing…");
  const rate = 48000, lag = $("lag").value / 1000;
  const length = Math.max(beat ? beat.duration : 0, ...takes.filter(t => !t.muted).map(t => t.data.length / t.rate - lag), 1);
  const off = new OfflineAudioContext(2, Math.ceil(length * rate), rate);
  schedule(off, 0);
  mix = wav(await off.startRendering());
  $("share").hidden = false;
  say("Mix ready.");
};
$("share").onclick = async () => {
  if (navigator.canShare?.({ files: [mix] })) return navigator.share({ files: [mix] }).catch(() => {});
  const a = document.createElement("a");
  a.href = URL.createObjectURL(mix); a.download = mix.name; a.click();
};
document.addEventListener("visibilitychange", () => { if (document.hidden && playing) stop(); });

(async () => {
  db = await open();
  navigator.storage?.persist?.();
  $("lag").value = await get("kv", "lag") ?? 100;
  $("lag").oninput();
  $("beatVol").value = await get("kv", "beatVol") ?? 0.8;
  for (const info of await tx("takes", "readonly", o => o.getAll())) await loadTake(info);
  render();
  const saved = await get("kv", "beat");
  if (saved) {
    const c = new OfflineAudioContext(1, 1, 48000);
    beat = await c.decodeAudioData(await saved.file.arrayBuffer());
    $("beatName").textContent = saved.name;
  }
})().catch(e => say("Could not open your saved project: " + e.message));
</script>
</body>
</html>
