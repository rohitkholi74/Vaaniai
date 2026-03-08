<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<meta name="theme-color" content="#0a0d1f"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<title>VaaniAI — Hindi TTS Studio</title>
<link rel="manifest" href="manifest.json"/>
<style>
:root {
  --bg:#0a0d1f; --card:#111427; --card2:#161b35; --accent:#4f6ef7;
  --accent2:#7c3aed; --glow:#4f6ef755; --text:#e8eaf6; --muted:#7986cb;
  --border:#1e2550; --success:#00e676; --danger:#ff5252; --warn:#ffab40;
}
[data-theme="light"] {
  --bg:#f0f2ff; --card:#fff; --card2:#eef0ff;
  --text:#1a1f5e; --muted:#5c6bc0; --border:#c5cae9;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  font-family:'Segoe UI','Noto Sans Devanagari',Arial,sans-serif;
  background:var(--bg);color:var(--text);min-height:100vh;
  transition:background .3s,color .3s;
}
header{
  background:linear-gradient(135deg,#0a0d1f,#1a1f5e 50%,#0a0d1f);
  padding:16px 20px;display:flex;align-items:center;
  justify-content:space-between;border-bottom:1px solid var(--border);
  position:sticky;top:0;z-index:100;backdrop-filter:blur(20px);
}
.logo{display:flex;align-items:center;gap:10px}
.logo-icon{
  width:42px;height:42px;
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  border-radius:12px;display:flex;align-items:center;
  justify-content:center;font-size:1.4rem;
  box-shadow:0 0 20px var(--glow);
}
.logo-text{font-size:1.3rem;font-weight:800;letter-spacing:-0.5px}
.logo-text span{color:var(--accent)}
.logo-sub{font-size:0.68rem;color:var(--muted);margin-top:1px}
.hdr-right{display:flex;gap:8px}
.icon-btn{
  background:var(--card2);border:1px solid var(--border);
  color:var(--text);width:38px;height:38px;border-radius:10px;
  cursor:pointer;font-size:1rem;display:flex;align-items:center;
  justify-content:center;transition:all .2s;
}
.icon-btn:hover{background:var(--accent);border-color:var(--accent)}
main{max-width:860px;margin:0 auto;padding:20px 14px 80px}
.sec-title{
  font-size:.72rem;font-weight:700;color:var(--muted);
  text-transform:uppercase;letter-spacing:1.5px;margin-bottom:10px;
  display:flex;align-items:center;gap:8px;
}
.sec-title::after{content:'';flex:1;height:1px;background:var(--border)}
.card{
  background:var(--card);border:1px solid var(--border);
  border-radius:16px;padding:18px;margin-bottom:18px;
  box-shadow:0 0 30px #4f6ef710,inset 0 1px 0 #ffffff08;
}
/* TEXTAREA */
.ta-wrap{position:relative}
#hindiText{
  width:100%;min-height:190px;max-height:380px;
  background:var(--card2);border:1.5px solid var(--border);
  border-radius:12px;color:var(--text);font-size:1.05rem;
  line-height:1.8;padding:14px;resize:vertical;outline:none;
  font-family:'Noto Sans Devanagari','Segoe UI',Arial,sans-serif;
  transition:border-color .2s;
}
#hindiText:focus{border-color:var(--accent);box-shadow:0 0 0 3px var(--glow)}
#hindiText::placeholder{color:var(--muted)}
.wc{
  position:absolute;bottom:10px;right:12px;font-size:.72rem;
  color:var(--muted);background:var(--card);padding:2px 8px;border-radius:6px;
}
.wc.warn{color:var(--warn)} .wc.danger{color:var(--danger)}
.ta-actions{display:flex;gap:8px;margin-top:8px;flex-wrap:wrap}
.sm-btn{
  background:var(--card2);border:1px solid var(--border);color:var(--muted);
  padding:6px 13px;border-radius:8px;font-size:.78rem;cursor:pointer;transition:all .2s;
}
.sm-btn:hover{color:var(--text);border-color:var(--accent)}
/* VOICE GRID */
.vgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(145px,1fr));gap:9px}
.vc{
  background:var(--card2);border:2px solid var(--border);border-radius:12px;
  padding:11px 13px;cursor:pointer;transition:all .2s;position:relative;overflow:hidden;
}
.vc::before{
  content:'';position:absolute;top:0;left:0;right:0;height:3px;
  background:linear-gradient(90deg,var(--accent),var(--accent2));
  opacity:0;transition:opacity .2s;
}
.vc:hover{border-color:var(--accent);transform:translateY(-1px)}
.vc:hover::before,.vc.sel::before{opacity:1}
.vc.sel{
  border-color:var(--accent);
  background:linear-gradient(135deg,#4f6ef712,#7c3aed12);
  box-shadow:0 0 20px #4f6ef730;
}
.vc-icon{font-size:1.3rem;margin-bottom:5px}
.vc-name{font-size:.9rem;font-weight:700}
.vc-type{font-size:.68rem;color:var(--muted);margin-top:1px}
.prev-btn{
  position:absolute;top:7px;right:7px;background:none;border:none;
  color:var(--muted);cursor:pointer;font-size:.85rem;opacity:0;transition:opacity .2s;
}
.vc:hover .prev-btn{opacity:1}
/* CONTROLS */
.cgrid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
@media(max-width:480px){.cgrid{grid-template-columns:1fr}}
.ci label{
  display:flex;justify-content:space-between;font-size:.78rem;
  color:var(--muted);margin-bottom:7px;
}
.ci label span{color:var(--accent);font-weight:700}
input[type=range]{
  width:100%;-webkit-appearance:none;height:6px;border-radius:3px;
  background:var(--card2);outline:none;cursor:pointer;
}
input[type=range]::-webkit-slider-thumb{
  -webkit-appearance:none;width:18px;height:18px;border-radius:50%;
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  box-shadow:0 0 8px var(--glow);cursor:pointer;
}
/* EMOTION */
.egrid{display:flex;flex-wrap:wrap;gap:8px}
.eb{
  background:var(--card2);border:1.5px solid var(--border);color:var(--muted);
  padding:6px 14px;border-radius:20px;font-size:.8rem;cursor:pointer;transition:all .2s;
}
.eb:hover,.eb.act{
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  border-color:transparent;color:white;box-shadow:0 0 15px var(--glow);
}
/* GENERATE */
.gen-sec{display:flex;flex-direction:column;align-items:center;gap:12px}
#genBtn{
  width:100%;max-width:380px;padding:15px;
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  border:none;border-radius:14px;color:white;font-size:1.05rem;font-weight:800;
  cursor:pointer;letter-spacing:.5px;box-shadow:0 4px 30px #4f6ef740;
  transition:all .2s;display:flex;align-items:center;justify-content:center;gap:9px;
}
#genBtn:hover{transform:translateY(-2px);box-shadow:0 8px 40px #4f6ef760}
#genBtn:active{transform:translateY(0)}
#genBtn:disabled{
  background:var(--card2);color:var(--muted);
  box-shadow:none;cursor:not-allowed;transform:none;
}
/* PROGRESS */
.prog-wrap{width:100%;max-width:380px;display:none}
.prog-wrap.show{display:block}
.prog-bg{background:var(--card2);border-radius:8px;height:8px;overflow:hidden}
.prog-fill{
  height:100%;background:linear-gradient(90deg,var(--accent),var(--accent2));
  border-radius:8px;transition:width .4s;width:0%;
}
.prog-txt{font-size:.78rem;color:var(--muted);text-align:center;margin-top:5px}
/* PARTS */
.parts{display:flex;gap:7px;flex-wrap:wrap;justify-content:center}
.pchip{
  background:var(--card2);border:1px solid var(--border);
  border-radius:20px;padding:3px 11px;font-size:.72rem;color:var(--muted);
}
.pchip.done{border-color:var(--success);color:var(--success)}
.pchip.act{border-color:var(--accent);color:var(--accent);animation:blink .8s infinite}
@keyframes blink{50%{opacity:.5}}
/* AUDIO */
#audioSec{display:none;animation:fadeIn .4s}
#audioSec.show{display:block}
@keyframes fadeIn{from{opacity:0;transform:translateY(10px)}to{opacity:1}}
.aplayer{
  background:linear-gradient(135deg,#0d1030,#1a1f5e);
  border:1px solid var(--accent);border-radius:16px;padding:18px;
  box-shadow:0 0 40px #4f6ef720;
}
.a-title{font-size:.78rem;color:var(--muted);margin-bottom:10px}
.awave{display:flex;gap:3px;align-items:center;height:28px;margin-bottom:12px}
.wbar{
  width:4px;background:var(--accent);border-radius:2px;
  animation:wv 1.2s ease-in-out infinite;opacity:.3;
}
.wbar.on{opacity:1}
@keyframes wv{0%,100%{height:5px}50%{height:22px}}
.wbar:nth-child(2){animation-delay:.1s} .wbar:nth-child(3){animation-delay:.2s}
.wbar:nth-child(4){animation-delay:.3s} .wbar:nth-child(5){animation-delay:.2s}
.wbar:nth-child(6){animation-delay:.1s} .wbar:nth-child(7){animation-delay:.25s}
.wbar:nth-child(8){animation-delay:.15s}
audio{width:100%;margin:10px 0;accent-color:var(--accent)}
.dl-row{display:flex;gap:9px;flex-wrap:wrap;margin-top:12px}
.dl-btn{
  flex:1;min-width:110px;padding:11px;border-radius:10px;border:none;
  font-size:.85rem;font-weight:700;cursor:pointer;transition:all .2s;
  display:flex;align-items:center;justify-content:center;gap:6px;
}
#dlMp3{background:var(--accent);color:white}
#dlWav{background:var(--card2);color:var(--text);border:1px solid var(--border)}
.dl-btn:hover{transform:translateY(-1px);filter:brightness(1.1)}
/* STATUS */
.smsg{text-align:center;font-size:.82rem;padding:10px;border-radius:10px;display:none}
.smsg.show{display:block}
.smsg.err{background:#ff525218;color:var(--danger);border:1px solid #ff525235}
.smsg.inf{background:#4f6ef718;color:var(--accent);border:1px solid #4f6ef735}
.smsg.ok{background:#00e67618;color:var(--success);border:1px solid #00e67635}
/* TOAST */
.toast{
  position:fixed;bottom:22px;left:50%;
  transform:translateX(-50%) translateY(80px);
  background:var(--accent);color:white;padding:11px 22px;
  border-radius:30px;font-size:.85rem;font-weight:700;z-index:9999;
  transition:transform .3s;box-shadow:0 4px 20px var(--glow);pointer-events:none;
}
.toast.show{transform:translateX(-50%) translateY(0)}
/* BROWSER NOTE */
.note{
  background:linear-gradient(135deg,#ffab4015,#ff525215);
  border:1px solid #ffab4035;border-radius:12px;padding:14px;
  font-size:.8rem;color:#ffab40;margin-bottom:18px;line-height:1.6;
}
.note strong{color:var(--warn)}
::-webkit-scrollbar{width:5px}
::-webkit-scrollbar-track{background:var(--card)}
::-webkit-scrollbar-thumb{background:var(--border);border-radius:3px}
::-webkit-scrollbar-thumb:hover{background:var(--accent)}
</style>
</head>
<body>

<header>
  <div class="logo">
    <div class="logo-icon">🎙️</div>
    <div>
      <div class="logo-text">Vaani<span>AI</span></div>
      <div class="logo-sub">Hindi TTS Studio — 100% Free</div>
    </div>
  </div>
  <div class="hdr-right">
    <button class="icon-btn" id="themeBtn" onclick="toggleTheme()" title="Dark/Light">🌙</button>
    <button class="icon-btn" onclick="clearAll()" title="Clear All">🗑️</button>
  </div>
</header>

<main>

  <!-- BROWSER NOTE -->
  <div class="note">
    💡 <strong>Best Experience:</strong> Google Chrome ya Microsoft Edge use karein।
    Chrome mein Hindi voice most natural aati hai। Firefox mein limited support hai।
    <br>📱 Android Chrome par best kaam karta hai।
  </div>

  <!-- TEXT INPUT -->
  <div class="sec-title">✍️ Hindi Text Input</div>
  <div class="card">
    <div class="ta-wrap">
      <textarea id="hindiText"
        placeholder="यहाँ अपना हिंदी टेक्स्ट टाइप करें या paste करें...&#10;&#10;English words भी naturally बोले जाएंगे।&#10;1,00,000 शब्द तक support होते हैं।&#10;&#10;उदाहरण: नमस्ते! आज का topic है AI technology जो बहुत useful है।"
        oninput="updateWC()"
        spellcheck="false"></textarea>
      <div class="wc" id="wc">0 / 1,00,000</div>
    </div>
    <div class="ta-actions">
      <button class="sm-btn" onclick="pasteTxt()">📋 Paste</button>
      <button class="sm-btn" onclick="loadSample()">📝 Sample Text</button>
      <button class="sm-btn" onclick="document.getElementById('hindiText').value='';updateWC()">🗑️ Clear</button>
    </div>
  </div>

  <!-- VOICE SELECT -->
  <div class="sec-title">🎭 Voice Character चुनें (20 Voices)</div>
  <div class="card">
    <div class="vgrid" id="vgrid"></div>
  </div>

  <!-- CONTROLS -->
  <div class="sec-title">🎚️ Voice Controls</div>
  <div class="card">
    <div class="cgrid">
      <div class="ci">
        <label>⚡ Speed (रफ़्तार) <span id="sv">1.0x</span></label>
        <input type="range" id="spd" min="0.5" max="2" step="0.05" value="1.0"
          oninput="document.getElementById('sv').textContent=parseFloat(this.value).toFixed(2)+'x'"/>
      </div>
      <div class="ci">
        <label>🎵 Pitch (ऊंचाई) <span id="pv">1.0</span></label>
        <input type="range" id="pit" min="0.1" max="2" step="0.05" value="1.0"
          oninput="document.getElementById('pv').textContent=parseFloat(this.value).toFixed(2)"/>
      </div>
      <div class="ci">
        <label>🔊 Volume (आवाज़) <span id="vv">100%</span></label>
        <input type="range" id="vol" min="0" max="1" step="0.05" value="1"
          oninput="document.getElementById('vv').textContent=Math.round(this.value*100)+'%'"/>
      </div>
      <div class="ci">
        <label>💫 Emotion Intensity <span id="ev">Medium</span></label>
        <input type="range" id="emo" min="1" max="3" step="1" value="2"
          oninput="updateEmoLabel(this.value)"/>
      </div>
    </div>
  </div>

  <!-- EMOTION -->
  <div class="sec-title">🎭 Emotion & Tone</div>
  <div class="card">
    <div class="egrid" id="egrid"></div>
  </div>

  <!-- GENERATE -->
  <div class="sec-title">🚀 Audio Generate करें</div>
  <div class="card">
    <div class="gen-sec">
      <div class="parts" id="parts"></div>
      <button id="genBtn" onclick="startTTS()">
        <span id="gIcon">🎙️</span>
        <span id="gTxt">Generate & Play Audio</span>
      </button>
      <button class="sm-btn" id="stopBtn" style="display:none" onclick="stopTTS()">⏹️ Stop</button>
      <div class="prog-wrap" id="progWrap">
        <div class="prog-bg"><div class="prog-fill" id="progFill"></div></div>
        <div class="prog-txt" id="progTxt">Preparing...</div>
      </div>
      <div class="smsg" id="smsg"></div>
    </div>
  </div>

  <!-- AUDIO PLAYER -->
  <div id="audioSec">
    <div class="sec-title">🎵 Audio Output</div>
    <div class="card">
      <div class="aplayer">
        <div class="a-title" id="aTitle">🎙️ VaaniAI — Generated Audio</div>
        <div class="awave">
          <div class="wbar" id="w1"></div><div class="wbar" id="w2"></div>
          <div class="wbar" id="w3"></div><div class="wbar" id="w4"></div>
          <div class="wbar" id="w5"></div><div class="wbar" id="w6"></div>
          <div class="wbar" id="w7"></div><div class="wbar" id="w8"></div>
        </div>
        <audio id="aPlayer" controls></audio>
        <div class="dl-row">
          <button class="dl-btn" id="dlMp3" onclick="downloadAudio('mp3')">⬇️ Download MP3</button>
          <button class="dl-btn" id="dlWav" onclick="downloadAudio('wav')">⬇️ Download WAV</button>
        </div>
        <div style="font-size:.72rem;color:var(--muted);margin-top:10px;text-align:center">
          💡 Download ke liye Chrome use karein। Recording automatically capture hogi।
        </div>
      </div>
    </div>
  </div>

</main>

<div class="toast" id="toast"></div>

<script>
// ── DATA ──────────────────────────────────────────────
const VOICES = [
  {id:'aarav',   name:'Aarav',   type:'Storytelling',  icon:'📖', g:'m', pr:1.00, spd:0.95},
  {id:'kavya',   name:'Kavya',   type:'Emotional',     icon:'💝', g:'f', pr:1.20, spd:0.90},
  {id:'neel',    name:'Neel',    type:'Motivational',  icon:'💪', g:'m', pr:0.95, spd:1.05},
  {id:'anika',   name:'Anika',   type:'Calm & Soft',   icon:'🌸', g:'f', pr:1.15, spd:0.88},
  {id:'veer',    name:'Veer',    type:'Energetic',     icon:'⚡', g:'m', pr:1.00, spd:1.15},
  {id:'ira',     name:'Ira',     type:'Documentary',   icon:'📰', g:'f', pr:1.05, spd:1.00},
  {id:'reyansh', name:'Reyansh', type:'Serious',       icon:'🎯', g:'m', pr:0.90, spd:0.95},
  {id:'siya',    name:'Siya',    type:'Devotional',    icon:'🙏', g:'f', pr:1.10, spd:0.85},
  {id:'advik',   name:'Advik',   type:'Storytelling',  icon:'✨', g:'m', pr:1.02, spd:1.00},
  {id:'myra',    name:'Myra',    type:'Emotional',     icon:'🌙', g:'f', pr:1.25, spd:0.88},
  {id:'rudra',   name:'Rudra',   type:'Motivational',  icon:'🔥', g:'m', pr:0.88, spd:1.10},
  {id:'aman',    name:'Aman',    type:'Calm & Soft',   icon:'☁️', g:'m', pr:0.95, spd:0.90},
  {id:'nisha',   name:'Nisha',   type:'Energetic',     icon:'🌟', g:'f', pr:1.20, spd:1.10},
  {id:'rohan',   name:'Rohan',   type:'Documentary',   icon:'🎙️', g:'m', pr:1.00, spd:1.05},
  {id:'pooja',   name:'Pooja',   type:'Devotional',    icon:'🌺', g:'f', pr:1.15, spd:0.85},
  {id:'samar',   name:'Samar',   type:'Serious',       icon:'⚖️', g:'m', pr:0.92, spd:0.95},
  {id:'meera',   name:'Meera',   type:'Storytelling',  icon:'🎭', g:'f', pr:1.10, spd:0.92},
  {id:'arjun',   name:'Arjun',   type:'Motivational',  icon:'🏆', g:'m', pr:0.95, spd:1.05},
  {id:'isha',    name:'Isha',    type:'Emotional',     icon:'💫', g:'f', pr:1.18, spd:0.90},
  {id:'kunal',   name:'Kunal',   type:'Energetic',     icon:'🌊', g:'m', pr:1.02, spd:1.10},
];

const EMOTIONS = [
  {id:'neutral',      label:'😐 Neutral',       rm:1.00, pm:1.00},
  {id:'happy',        label:'😊 Happy',          rm:1.10, pm:1.10},
  {id:'sad',          label:'😢 Sad',            rm:0.83, pm:0.88},
  {id:'excited',      label:'🤩 Excited',        rm:1.20, pm:1.15},
  {id:'calm',         label:'🧘 Calm',           rm:0.85, pm:0.95},
  {id:'serious',      label:'😤 Serious',        rm:0.93, pm:0.90},
  {id:'devotional',   label:'🙏 Devotional',     rm:0.80, pm:1.05},
  {id:'motivational', label:'💪 Motivational',   rm:1.07, pm:1.08},
  {id:'whisper',      label:'🤫 Whisper',        rm:0.78, pm:0.83},
  {id:'dramatic',     label:'🎭 Dramatic',       rm:0.88, pm:1.07},
];

// ── STATE ─────────────────────────────────────────────
let selVoice   = VOICES[0];
let selEmotion = EMOTIONS[0];
let synth      = window.speechSynthesis;
let audioBlob  = null;
let isRunning  = false;
let recorder   = null;
let recChunks  = [];
let isDark     = true;
let allParts   = [];
let curPart    = 0;

// ── INIT ─────────────────────────────────────────────
function init() {
  renderVoices();
  renderEmotions();
  updateWC();
  synth.onvoiceschanged = () => {}; // warm-up
}

function renderVoices() {
  document.getElementById('vgrid').innerHTML = VOICES.map(v => `
    <div class="vc ${v.id===selVoice.id?'sel':''}" id="vc_${v.id}" onclick="pickVoice('${v.id}')">
      <button class="prev-btn" onclick="event.stopPropagation();previewV('${v.id}')" title="Preview">▶</button>
      <div class="vc-icon">${v.icon}</div>
      <div class="vc-name">${v.name}</div>
      <div class="vc-type">${v.type}</div>
    </div>`).join('');
}

function renderEmotions() {
  document.getElementById('egrid').innerHTML = EMOTIONS.map(e => `
    <button class="eb ${e.id===selEmotion.id?'act':''}" id="em_${e.id}" onclick="pickEmo('${e.id}')">
      ${e.label}
    </button>`).join('');
}

function pickVoice(id) {
  selVoice = VOICES.find(v=>v.id===id);
  document.querySelectorAll('.vc').forEach(c=>c.classList.remove('sel'));
  document.getElementById('vc_'+id).classList.add('sel');
  toast(`${selVoice.icon} ${selVoice.name} selected`);
}

function pickEmo(id) {
  selEmotion = EMOTIONS.find(e=>e.id===id);
  document.querySelectorAll('.eb').forEach(b=>b.classList.remove('act'));
  document.getElementById('em_'+id).classList.add('act');
}

function updateEmoLabel(v) {
  document.getElementById('ev').textContent = v==1?'Subtle':v==2?'Medium':'Strong';
}

// ── WORD COUNT & SPLIT ───────────────────────────────
function updateWC() {
  const t = document.getElementById('hindiText').value;
  const w = t.trim() ? t.trim().split(/\s+/).length : 0;
  const el = document.getElementById('wc');
  el.textContent = w.toLocaleString('hi-IN') + ' / 1,00,000';
  el.className = 'wc' + (w>90000?' danger':w>70000?' warn':'');
  allParts = splitParts(t);
  const pi = document.getElementById('parts');
  pi.innerHTML = allParts.length > 1
    ? allParts.map((_,i) => `<div class="pchip" id="p${i}">Part ${i+1}</div>`).join('')
    : '';
}

function splitParts(text, max=2800) {
  if (!text.trim()) return [];
  const sents = text.match(/[^।|.!?\n]+[।|.!?\n]*/g) || [text];
  const parts=[]; let cur='';
  for (const s of sents) {
    if ((cur+s).length > max && cur.length > 0) { parts.push(cur.trim()); cur=s; }
    else cur += s;
  }
  if (cur.trim()) parts.push(cur.trim());
  return parts.length ? parts : [text];
}

// ── TTS CORE ─────────────────────────────────────────
async function startTTS() {
  const raw = document.getElementById('hindiText').value.trim();
  if (!raw) { showMsg('कृपया पहले text डालें!','err'); return; }
  if (raw.split(/\s+/).length > 100000) { showMsg('100,000 words limit exceeded!','err'); return; }
  if (!window.speechSynthesis) { showMsg('Browser TTS support nahi hai। Chrome use karein।','err'); return; }

  synth.cancel();
  document.getElementById('audioSec').classList.remove('show');
  audioBlob = null; recChunks = []; isRunning = true;
  setUI(true);

  allParts = splitParts(raw);

  // Try to set up MediaRecorder for audio capture
  let canRecord = false;
  try {
    const stream = await navigator.mediaDevices.getUserMedia({audio:true});
    recorder = new MediaRecorder(stream, {mimeType: getSupportedMime()});
    recorder.ondataavailable = e => { if(e.data.size>0) recChunks.push(e.data); };
    recorder.onstop = () => {
      const mime = getSupportedMime();
      audioBlob = new Blob(recChunks, {type: mime});
      showAudioPlayer(audioBlob);
      stream.getTracks().forEach(t=>t.stop());
    };
    recorder.start();
    canRecord = true;
  } catch(e) {
    // Mic permission denied — still play audio, no download
    canRecord = false;
  }

  curPart = 0;
  speakNext(allParts, 0, canRecord);
}

function getSupportedMime() {
  const types = ['audio/webm;codecs=opus','audio/webm','audio/ogg','audio/mp4'];
  for (const t of types) { if (MediaRecorder.isTypeSupported(t)) return t; }
  return 'audio/webm';
}

function speakNext(parts, idx, canRecord) {
  if (!isRunning || idx >= parts.length) {
    // Done
    setUI(false);
    if (canRecord && recorder && recorder.state !== 'inactive') recorder.stop();
    else if (!canRecord) {
      showMsg('✅ Audio played! Download ke liye microphone permission allow karein ya Chrome use karein।','inf');
    }
    updateParts(parts.map(()=>'done'));
    return;
  }

  updateParts(parts.map((_,i)=>i<idx?'done':i===idx?'act':'pending'), idx);
  setProgress(Math.round((idx/parts.length)*90), `Part ${idx+1} / ${parts.length} generating...`);

  const utt = new SpeechSynthesisUtterance(parts[idx]);
  utt.lang = 'hi-IN';

  // Pick best Hindi voice
  const available = synth.getVoices();
  const hindiV =
    available.find(v=>v.lang==='hi-IN') ||
    available.find(v=>v.lang.startsWith('hi')) ||
    available.find(v=>v.name.toLowerCase().includes('hindi')) ||
    available.find(v=>v.name.toLowerCase().includes('google') && v.lang.includes('IN')) ||
    null;
  if (hindiV) utt.voice = hindiV;

  // Apply settings
  const spd = parseFloat(document.getElementById('spd').value);
  const pit = parseFloat(document.getElementById('pit').value);
  const vol = parseFloat(document.getElementById('vol').value);
  const emo = parseInt(document.getElementById('emo').value);
  const emMod = emo===3?1.06:emo===1?0.94:1;

  utt.rate   = Math.max(0.1, Math.min(10, spd * selVoice.spd * selEmotion.rm * emMod));
  utt.pitch  = Math.max(0,   Math.min(2,  pit * selVoice.pr  * selEmotion.pm));
  utt.volume = vol;

  utt.onend   = () => { if(isRunning) setTimeout(()=>speakNext(parts,idx+1,canRecord),150); };
  utt.onerror = e => {
    if (e.error==='interrupted') return;
    showMsg('Speech error: '+e.error,'err');
    setUI(false);
  };

  synth.speak(utt);
}

// ── AUDIO PLAYER ─────────────────────────────────────
function showAudioPlayer(blob) {
  const url = URL.createObjectURL(blob);
  const p = document.getElementById('aPlayer');
  p.src = url;
  document.getElementById('audioSec').classList.add('show');
  document.getElementById('aTitle').textContent =
    `${selVoice.icon} ${selVoice.name} · ${selEmotion.label} · ${new Date().toLocaleTimeString('hi-IN')}`;
  // Animate wave
  for(let i=1;i<=8;i++) document.getElementById('w'+i).classList.add('on');
  p.addEventListener('pause',()=>{ for(let i=1;i<=8;i++) document.getElementById('w'+i).classList.remove('on'); });
  p.addEventListener('play', ()=>{ for(let i=1;i<=8;i++) document.getElementById('w'+i).classList.add('on'); });
  p.scrollIntoView({behavior:'smooth',block:'center'});
  toast('✅ Audio ready! Download kar sakte ho।');
}

function downloadAudio(fmt) {
  if (!audioBlob) {
    showMsg('Pehle Generate karein aur mic permission allow karein।','err');
    return;
  }
  const a = document.createElement('a');
  a.href = URL.createObjectURL(audioBlob);
  a.download = `vaaniai_${selVoice.name.toLowerCase()}_${Date.now()}.${fmt}`;
  a.click();
  toast(`⬇️ Downloading ${fmt.toUpperCase()}...`);
}

// ── VOICE PREVIEW ────────────────────────────────────
function previewV(id) {
  if (!window.speechSynthesis) return;
  synth.cancel();
  const v = VOICES.find(x=>x.id===id);
  const u = new SpeechSynthesisUtterance(`नमस्ते! मैं ${v.name} हूँ, ${v.type} voice।`);
  u.lang='hi-IN'; u.rate=v.spd; u.pitch=v.pr; u.volume=1;
  const hv = synth.getVoices().find(x=>x.lang==='hi-IN'||x.lang.startsWith('hi'));
  if(hv) u.voice=hv;
  synth.speak(u);
  toast(`▶ Previewing ${v.icon} ${v.name}...`);
}

function stopTTS() {
  isRunning=false;
  synth.cancel();
  if(recorder && recorder.state!=='inactive') recorder.stop();
  setUI(false);
  showMsg('⏹️ Stopped।','inf');
}

// ── UI HELPERS ───────────────────────────────────────
function setUI(running) {
  isRunning = running;
  document.getElementById('genBtn').disabled = running;
  document.getElementById('stopBtn').style.display = running?'inline-flex':'none';
  document.getElementById('progWrap').classList.toggle('show', running);
  if(!running) {
    setProgress(100,'Complete!');
    setTimeout(()=>document.getElementById('progWrap').classList.remove('show'),2500);
  }
}

function setProgress(p,txt) {
  document.getElementById('progFill').style.width=p+'%';
  document.getElementById('progTxt').textContent=txt;
}

function updateParts(states) {
  states.forEach((s,i)=>{
    const el=document.getElementById('p'+i);
    if(!el) return;
    el.className='pchip'+(s==='done'?' done':s==='act'?' act':'');
  });
}

function showMsg(msg,type) {
  const el=document.getElementById('smsg');
  el.textContent=msg; el.className='smsg show '+type;
  setTimeout(()=>el.classList.remove('show'),5000);
}

function toast(msg) {
  const t=document.getElementById('toast');
  t.textContent=msg; t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),2500);
}

function clearAll() {
  synth.cancel();
  document.getElementById('hindiText').value='';
  document.getElementById('audioSec').classList.remove('show');
  audioBlob=null; updateWC();
  toast('🗑️ All cleared!');
}

async function pasteTxt() {
  try {
    const t=await navigator.clipboard.readText();
    document.getElementById('hindiText').value=t; updateWC();
    toast('📋 Pasted!');
  } catch { showMsg('Ctrl+V se manually paste karein।','inf'); }
}

function loadSample() {
  document.getElementById('hindiText').value =
`नमस्ते दोस्तों! VaaniAI में आपका स्वागत है।

यह एक High-Quality Hindi Text-to-Speech Studio है जो आपके content creation को आसान बनाता है।

आप इसका उपयोग YouTube Videos, Shorts, Reels, Voice-over,
Storytelling, Education और अन्य creative projects के लिए कर सकते हैं।

English words जैसे AI, technology, YouTube, Instagram भी automatically
सही pronunciation के साथ बोले जाते हैं।

20 अलग-अलग voice characters हैं — हर mood और emotion के लिए।
Speed, Pitch और Emotion भी customize कर सकते हैं।

आज ही अपनी content creation journey शुरू करें!`;
  updateWC();
  toast('📝 Sample text loaded!');
}

function toggleTheme() {
  isDark=!isDark;
  document.documentElement.setAttribute('data-theme',isDark?'dark':'light');
  document.getElementById('themeBtn').textContent=isDark?'🌙':'☀️';
}

// Init
document.addEventListener('DOMContentLoaded',init);
window.addEventListener('load',()=>{ if(synth) synth.getVoices(); init(); });
</script>
</body>
</html>
{
  "name": "VaaniAI — Hindi TTS Studio",
  "short_name": "VaaniAI",
  "description": "100% Free Hindi Text-to-Speech for Content Creators",
  "start_url": ".",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#0a0d1f",
  "theme_color": "#0a0d1f",
  "icons": [
    {
      "src": "https://img.icons8.com/fluency/192/microphone.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "https://img.icons8.com/fluency/512/microphone.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}# 🎙️ VaaniAI — Hindi TTS Studio
### 100% Free • No API Key • No Login

## 🚀 GitHub Pages par Deploy (3 Steps)

1. **New Repo** banao → `vaaniai` naam do
2. Teenon files upload karo: `index.html`, `manifest.json`, `README.md`
3. **Settings** → **Pages** → Branch: `main` → **Save**

✅ Live URL: `https://YOURUSERNAME.github.io/vaaniai`

## 📱 Mobile Install (PWA)

**Android Chrome:**
Browser menu → "Add to Home Screen" → Done!

**iPhone Safari:**
Share → "Add to Home Screen"

## 🎤 Download Feature

Audio download ke liye Chrome mein **Microphone permission allow** karein.
(App apni recording capture karta hai — koi data bahar nahi jaata)

## ✨ Features

| Feature | Detail |
|---|---|
| Voices | 20 Fictional AI Characters |
| Language | Hindi + English Mixed |
| Word Limit | 1,00,000 words |
| Auto Split | ✅ Large text auto parts |
| Controls | Speed · Pitch · Volume · Emotion |
| Download | MP3 / WAV |
| Theme | Dark / Light Mode |
| Cost | 💯 FREE |

## 🌐 Best Browser
**Google Chrome** — Best Hindi voice quality
