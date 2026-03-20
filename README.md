<!DOCTYPE html>

<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>X投稿ジェネレーター — 7DAYS</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@300;400;700;900&family=Bebas+Neue&display=swap');

:root {
–bg: #080808;
–surface: #111;
–border: #222;
–white: #f0ede8;
–muted: #555;
–accent-mon: #e8ff00;
–accent-tue: #ff6b35;
–accent-wed: #00d4ff;
–accent-thu: #c084fc;
–accent-fri: #34d399;
–accent-sat: #fbbf24;
–accent-sun: #f87171;
}

- { margin: 0; padding: 0; box-sizing: border-box; }

body {
background: var(–bg);
color: var(–white);
font-family: ‘Noto Sans JP’, sans-serif;
min-height: 100vh;
padding: 0;
overflow-x: hidden;
}

/* ── TOP HEADER ── */
.top-header {
padding: 40px 24px 0;
max-width: 640px;
margin: 0 auto;
animation: fadeDown 0.5s ease both;
}

.app-title {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 13px;
letter-spacing: 5px;
color: var(–muted);
margin-bottom: 8px;
}

.app-headline {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 52px;
line-height: 1;
letter-spacing: 1px;
color: var(–white);
}

.app-headline span {
color: var(–accent-mon);
}

/* ── DAY TABS ── */
.tabs-wrapper {
max-width: 640px;
margin: 32px auto 0;
padding: 0 24px;
animation: fadeDown 0.5s 0.1s ease both;
}

.tabs {
display: flex;
gap: 6px;
overflow-x: auto;
scrollbar-width: none;
padding-bottom: 4px;
}
.tabs::-webkit-scrollbar { display: none; }

.tab {
flex-shrink: 0;
display: flex;
flex-direction: column;
align-items: center;
gap: 3px;
padding: 10px 14px;
background: var(–surface);
border: 1px solid var(–border);
border-radius: 3px;
cursor: pointer;
transition: all 0.2s;
}

.tab:hover { border-color: #444; }

.tab.active {
background: var(–surface);
}

.tab-day {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 16px;
letter-spacing: 1px;
color: var(–muted);
transition: color 0.2s;
}

.tab.active .tab-day { color: var(–white); }

.tab-dot {
width: 4px;
height: 4px;
border-radius: 50%;
background: var(–muted);
transition: background 0.2s;
}

.tab.active .tab-dot { background: var(–accent); }
.tab[data-day=“0”].active .tab-dot { background: var(–accent-mon); }
.tab[data-day=“1”].active .tab-dot { background: var(–accent-tue); }
.tab[data-day=“2”].active .tab-dot { background: var(–accent-wed); }
.tab[data-day=“3”].active .tab-dot { background: var(–accent-thu); }
.tab[data-day=“4”].active .tab-dot { background: var(–accent-fri); }
.tab[data-day=“5”].active .tab-dot { background: var(–accent-sat); }
.tab[data-day=“6”].active .tab-dot { background: var(–accent-sun); }

.tab[data-day=“0”].active { border-color: var(–accent-mon); }
.tab[data-day=“1”].active { border-color: var(–accent-tue); }
.tab[data-day=“2”].active { border-color: var(–accent-wed); }
.tab[data-day=“3”].active { border-color: var(–accent-thu); }
.tab[data-day=“4”].active { border-color: var(–accent-fri); }
.tab[data-day=“5”].active { border-color: var(–accent-sat); }
.tab[data-day=“6”].active { border-color: var(–accent-sun); }

/* ── PANEL ── */
.panel-wrapper {
max-width: 640px;
margin: 24px auto 60px;
padding: 0 24px;
}

.panel { display: none; animation: fadeUp 0.35s ease both; }
.panel.active { display: block; }

/* Day badge */
.day-badge {
display: flex;
align-items: baseline;
gap: 16px;
margin-bottom: 24px;
}

.day-name-en {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 56px;
line-height: 1;
}

.day-theme {
font-size: 12px;
font-weight: 300;
letter-spacing: 3px;
color: var(–muted);
text-transform: uppercase;
padding-bottom: 4px;
}

/* Form */
.form-card {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 3px;
padding: 28px;
margin-bottom: 20px;
}

.field { margin-bottom: 20px; }
.field:last-child { margin-bottom: 0; }

.field-label {
display: flex;
align-items: center;
justify-content: space-between;
margin-bottom: 10px;
}

.field-label span {
font-size: 10px;
font-weight: 700;
letter-spacing: 3px;
text-transform: uppercase;
color: var(–muted);
}

/* Mic button */
.mic-btn {
display: flex;
align-items: center;
gap: 5px;
background: transparent;
border: 1px solid var(–border);
border-radius: 2px;
color: var(–muted);
font-family: ‘Noto Sans JP’, sans-serif;
font-size: 10px;
letter-spacing: 1px;
padding: 4px 10px;
cursor: pointer;
transition: all 0.2s;
}

.mic-btn:hover { border-color: #444; color: var(–white); }
.mic-btn.recording { border-color: #ff4444; color: #ff4444; animation: pulse 1s infinite; }
.mic-btn svg { width: 12px; height: 12px; }

@keyframes pulse {
0%, 100% { opacity: 1; }
50% { opacity: 0.5; }
}

textarea, input[type=“text”] {
width: 100%;
background: var(–bg);
border: 1px solid var(–border);
border-radius: 2px;
color: var(–white);
font-family: ‘Noto Sans JP’, sans-serif;
font-size: 14px;
font-weight: 300;
padding: 13px 15px;
resize: none;
outline: none;
transition: border-color 0.2s;
line-height: 1.7;
}

textarea:focus, input:focus { border-color: #444; }

textarea::placeholder, input::placeholder { color: #333; font-size: 13px; }

/* Generate button */
.gen-btn {
width: 100%;
border: none;
border-radius: 2px;
font-family: ‘Bebas Neue’, sans-serif;
font-size: 18px;
letter-spacing: 3px;
padding: 16px;
cursor: pointer;
transition: all 0.15s;
margin-top: 10px;
}

.gen-btn:hover { filter: brightness(1.1); transform: translateY(-1px); }
.gen-btn:active { transform: none; }
.gen-btn:disabled { filter: brightness(0.4); cursor: not-allowed; transform: none; }

/* Output */
.output-label {
font-size: 10px;
font-weight: 700;
letter-spacing: 3px;
text-transform: uppercase;
color: var(–muted);
margin-bottom: 12px;
display: flex;
align-items: center;
gap: 12px;
}
.output-label::after { content: ‘’; flex: 1; height: 1px; background: var(–border); }

.output-box {
background: var(–surface);
border-radius: 3px;
padding: 22px;
min-height: 110px;
font-size: 14px;
font-weight: 300;
line-height: 1.9;
white-space: pre-wrap;
word-break: break-all;
}

.output-box.empty { color: var(–muted); font-size: 13px; display: flex; align-items: center; justify-content: center; }

.output-footer {
display: flex;
justify-content: space-between;
align-items: center;
margin-top: 12px;
}

.char-wrap { display: flex; align-items: baseline; gap: 4px; }
.char-num { font-family: ‘Bebas Neue’, sans-serif; font-size: 32px; line-height: 1; }
.char-num.ok { color: var(–white); }
.char-num.warn { color: #fbbf24; }
.char-num.over { color: #f87171; }
.char-denom { font-size: 11px; color: var(–muted); }

.copy-btn {
background: transparent;
border: 1px solid var(–border);
color: var(–muted);
border-radius: 2px;
padding: 8px 20px;
font-family: ‘Noto Sans JP’, sans-serif;
font-size: 11px;
letter-spacing: 2px;
cursor: pointer;
transition: all 0.15s;
}
.copy-btn:hover { border-color: #555; color: var(–white); }
.copy-btn.done { border-color: #34d399; color: #34d399; }

/* Day accent colors for gen-btn */
.panel[data-day=“0”] .gen-btn { background: var(–accent-mon); color: #000; }
.panel[data-day=“1”] .gen-btn { background: var(–accent-tue); color: #fff; }
.panel[data-day=“2”] .gen-btn { background: var(–accent-wed); color: #000; }
.panel[data-day=“3”] .gen-btn { background: var(–accent-thu); color: #fff; }
.panel[data-day=“4”] .gen-btn { background: var(–accent-fri); color: #000; }
.panel[data-day=“5”] .gen-btn { background: var(–accent-sat); color: #000; }
.panel[data-day=“6”] .gen-btn { background: var(–accent-sun); color: #fff; }

/* Day accent for day-name */
.panel[data-day=“0”] .day-name-en { color: var(–accent-mon); }
.panel[data-day=“1”] .day-name-en { color: var(–accent-tue); }
.panel[data-day=“2”] .day-name-en { color: var(–accent-wed); }
.panel[data-day=“3”] .day-name-en { color: var(–accent-thu); }
.panel[data-day=“4”] .day-name-en { color: var(–accent-fri); }
.panel[data-day=“5”] .day-name-en { color: var(–accent-sat); }
.panel[data-day=“6”] .day-name-en { color: var(–accent-sun); }

/* Output border accent */
.panel[data-day=“0”] .output-box { border: 1px solid #e8ff0030; }
.panel[data-day=“1”] .output-box { border: 1px solid #ff6b3530; }
.panel[data-day=“2”] .output-box { border: 1px solid #00d4ff30; }
.panel[data-day=“3”] .output-box { border: 1px solid #c084fc30; }
.panel[data-day=“4”] .output-box { border: 1px solid #34d39930; }
.panel[data-day=“5”] .output-box { border: 1px solid #fbbf2430; }
.panel[data-day=“6”] .output-box { border: 1px solid #f8717130; }

/* Voice status bar */
.voice-status {
font-size: 11px;
color: #ff4444;
letter-spacing: 1px;
margin-top: 6px;
min-height: 16px;
}

@keyframes fadeDown {
from { opacity: 0; transform: translateY(-12px); }
to { opacity: 1; transform: translateY(0); }
}
@keyframes fadeUp {
from { opacity: 0; transform: translateY(10px); }
to { opacity: 1; transform: translateY(0); }
}
</style>

</head>
<body>

<div class="top-header">
  <div class="app-title">X POST GENERATOR</div>
  <div class="app-headline">7<span>DAYS</span></div>
</div>

<div class="tabs-wrapper">
  <div class="tabs" id="tabs"></div>
</div>

<div class="panel-wrapper" id="panels"></div>

<script>
const DAYS = [
  {
    en: 'MONDAY', ja: '月', theme: '朝活記録',
    color: '#e8ff00',
    fields: [
      { id: 'goal', label: '今週の目標', placeholder: '例：体脂肪率15%に向けて有酸素の質を上げる', rows: 2 },
      { id: 'quote', label: '今週の一言', placeholder: '例：結果は設計で決まる', rows: 1 },
    ],
    template: `【朝活記録】\n\n今週の方針：\n{{goal}}\n\n一言：\n{{quote}}\n\n#朝活 #有酸素 #ボディメイク`,
    prompt: (vals) => `あなたはXの投稿プロです。以下テンプレートと入力をもとに140文字以内のX投稿を作成してください。改行・ハッシュタグはテンプレートのまま使用。説明不要、投稿文のみ出力。

テンプレート:
【朝活記録】
今週の方針：（目標を自然に）
一言：（一言を自然に）
#朝活 #有酸素 #ボディメイク

入力:
今週の目標: ${vals.goal}
一言: ${vals.quote}`
  },
  {
    en: 'TUESDAY', ja: '火', theme: '食事・栄養管理',
    color: '#ff6b35',
    fields: [
      { id: 'meal', label: '今日の食事方針', placeholder: '例：タンパク質中心に摂る、糖質を夜は控える', rows: 2 },
      { id: 'tip', label: '栄養の気づき・意識していること', placeholder: '例：食後の血糖値の上がり方を意識し始めた', rows: 2 },
    ],
    prompt: (vals) => `あなたはXの投稿プロです。ボディメイク系アカウントの火曜「食事・栄養管理」投稿を140文字以内で作成してください。絵文字は1〜2個。ハッシュタグは末尾に2〜3個。説明不要、投稿文のみ出力。

食事方針: ${vals.meal}
気づき: ${vals.tip}`
  },
  {
    en: 'WEDNESDAY', ja: '水', theme: 'トレーニング記録',
    color: '#00d4ff',
    fields: [
      { id: 'exercise', label: '今日の種目・内容', placeholder: '例：ベンチプレス60kg×10rep×3set、インクラインDB', rows: 2 },
      { id: 'memo', label: '気づき・感覚', placeholder: '例：左の可動域が広がってきた感覚がある', rows: 2 },
    ],
    prompt: (vals) => `あなたはXの投稿プロです。ボディメイク系アカウントの水曜「トレーニング記録」投稿を140文字以内で作成してください。数字があればそのまま使用。ハッシュタグは末尾に2〜3個。説明不要、投稿文のみ出力。

種目・内容: ${vals.exercise}
気づき: ${vals.memo}`
  },
  {
    en: 'THURSDAY', ja: '木', theme: 'メンタル・マインドセット',
    color: '#c084fc',
    fields: [
      { id: 'mind', label: '今週の気づき・学び', placeholder: '例：継続できない日こそ、仕組みを見直すチャンス', rows: 2 },
      { id: 'word', label: '座右の銘・好きな言葉（任意）', placeholder: '例：規律が自由をつくる', rows: 1 },
    ],
    prompt: (vals) => `あなたはXの投稿プロです。ボディメイク系アカウントの木曜「メンタル・マインドセット」投稿を140文字以内で作成してください。思考の深さが伝わる文体に。ハッシュタグは末尾に2〜3個。説明不要、投稿文のみ出力。

気づき: ${vals.mind}
言葉: ${vals.word || 'なし'}`
  },
  {
    en: 'FRIDAY', ja: '金', theme: '週の振り返り',
    color: '#34d399',
    fields: [
      { id: 'good', label: 'できたこと・よかった点', placeholder: '例：有酸素を週4回達成、食事管理も崩れなかった', rows: 2 },
      { id: 'improve', label: '改善点・来週への課題', placeholder: '例：睡眠が短い日があった。22時就寝を徹底する', rows: 2 },
    ],
    prompt: (vals) => `あなたはXの投稿プロです。ボディメイク系アカウントの金曜「週の振り返り」投稿を140文字以内で作成してください。正直さと前向きさを両立した文体に。ハッシュタグは末尾に2〜3個。説明不要、投稿文のみ出力。

できたこと: ${vals.good}
改善点: ${vals.improve}`
  },
  {
    en: 'SATURDAY', ja: '土', theme: '学びのシェア',
    color: '#fbbf24',
    fields: [
      { id: 'learn', label: '読んだ本・記事・学んだこと', placeholder: '例：「超回復」について本で読んだ。筋肉は休息中に成長する', rows: 2 },
      { id: 'action', label: '明日から試すこと', placeholder: '例：就寝前のストレッチを15分に増やす', rows: 2 },
    ],
    prompt: (vals) => `あなたはXの投稿プロです。ボディメイク系アカウントの土曜「学びのシェア」投稿を140文字以内で作成してください。読んだ人が得した気分になる内容に。ハッシュタグは末尾に2〜3個。説明不要、投稿文のみ出力。

学んだこと: ${vals.learn}
アクション: ${vals.action}`
  },
  {
    en: 'SUNDAY', ja: '日', theme: '休息・リセット',
    color: '#f87171',
    fields: [
      { id: 'rest', label: '今日の回復・過ごし方', placeholder: '例：サウナでリカバリー、11時間睡眠でしっかり回復', rows: 2 },
      { id: 'next', label: '来週への意気込み', placeholder: '例：来週は強度を一段上げる。楽しみしかない', rows: 1 },
    ],
    prompt: (vals) => `あなたはXの投稿プロです。ボディメイク系アカウントの日曜「休息・リセット」投稿を140文字以内で作成してください。ゆったりしつつ来週への意欲が伝わる文体に。ハッシュタグは末尾に2〜3個。説明不要、投稿文のみ出力。

今日の回復: ${vals.rest}
来週への意気込み: ${vals.next}`
  },
];

// State per day
const state = DAYS.map(() => ({ output: '', chars: 0 }));
let activeRecording = null; // { recognition, fieldId, dayIdx }

// Build tabs
const tabsEl = document.getElementById('tabs');
const panelsEl = document.getElementById('panels');

DAYS.forEach((day, i) => {
  // Tab
  const tab = document.createElement('div');
  tab.className = 'tab' + (i === 0 ? ' active' : '');
  tab.dataset.day = i;
  tab.innerHTML = `<div class="tab-day">${day.ja}</div><div class="tab-dot"></div>`;
  tab.onclick = () => switchDay(i);
  tabsEl.appendChild(tab);

  // Panel
  const panel = document.createElement('div');
  panel.className = 'panel' + (i === 0 ? ' active' : '');
  panel.id = `panel-${i}`;
  panel.dataset.day = i;

  // Fields HTML
  const fieldsHTML = day.fields.map(f => `
    <div class="field">
      <div class="field-label">
        <span>${f.label}</span>
        <button class="mic-btn" id="mic-${i}-${f.id}" onclick="toggleVoice(${i},'${f.id}',this)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="9" y="2" width="6" height="12" rx="3"/>
            <path d="M5 10a7 7 0 0 0 14 0"/>
            <line x1="12" y1="17" x2="12" y2="22"/>
            <line x1="8" y1="22" x2="16" y2="22"/>
          </svg>
          音声入力
        </button>
      </div>
      ${f.rows > 1
        ? `<textarea id="field-${i}-${f.id}" rows="${f.rows}" placeholder="${f.placeholder}"></textarea>`

```
    : `<input type="text" id="field-${i}-${f.id}" placeholder="${f.placeholder}">`
  }
  <div class="voice-status" id="vstatus-${i}-${f.id}"></div>
</div>
```

`).join(’’);

panel.innerHTML = `<div class="day-badge"> <div class="day-name-en">${day.en}</div> <div class="day-theme">${day.theme}</div> </div> <div class="form-card"> ${fieldsHTML} <button class="gen-btn" id="genbtn-${i}" onclick="generate(${i})">GENERATE POST</button> </div> <div class="output-label">生成された投稿</div> <div class="output-box empty" id="out-${i}">まだ投稿が生成されていません</div> <div class="output-footer"> <div class="char-wrap"> <div class="char-num" id="chars-${i}">—</div> <div class="char-denom">/ 140</div> </div> <button class="copy-btn" id="copybtn-${i}" onclick="copyPost(${i})">コピー</button> </div>`;

panelsEl.appendChild(panel);
});

function switchDay(i) {
document.querySelectorAll(’.tab’).forEach((t, idx) => t.classList.toggle(‘active’, idx === i));
document.querySelectorAll(’.panel’).forEach((p, idx) => p.classList.toggle(‘active’, idx === i));
}

// ── Voice Input ──
function toggleVoice(dayIdx, fieldId, btn) {
if (!(‘webkitSpeechRecognition’ in window) && !(‘SpeechRecognition’ in window)) {
alert(‘このブラウザは音声入力に対応していません。Chromeをお使いください。’);
return;
}

// Stop if already recording same field
if (activeRecording && activeRecording.dayIdx === dayIdx && activeRecording.fieldId === fieldId) {
activeRecording.recognition.stop();
return;
}
// Stop any other recording
if (activeRecording) activeRecording.recognition.stop();

const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
const recognition = new SpeechRecognition();
recognition.lang = ‘ja-JP’;
recognition.interimResults = true;
recognition.continuous = false;

const statusEl = document.getElementById(`vstatus-${dayIdx}-${fieldId}`);
const inputEl = document.getElementById(`field-${dayIdx}-${fieldId}`);
const originalValue = inputEl.value;

btn.classList.add(‘recording’);
btn.querySelector(‘svg’).style.stroke = ‘#ff4444’;
statusEl.textContent = ‘● 録音中…’;
activeRecording = { recognition, dayIdx, fieldId };

recognition.onresult = (e) => {
let interim = ‘’;
let final = ‘’;
for (let r of e.results) {
if (r.isFinal) final += r[0].transcript;
else interim += r[0].transcript;
}
inputEl.value = originalValue + final + interim;
};

recognition.onend = () => {
btn.classList.remove(‘recording’);
btn.querySelector(‘svg’).style.stroke = ‘’;
statusEl.textContent = ‘’;
activeRecording = null;
};

recognition.onerror = (e) => {
statusEl.textContent = ’音声認識エラー: ’ + e.error;
btn.classList.remove(‘recording’);
btn.querySelector(‘svg’).style.stroke = ‘’;
activeRecording = null;
};

recognition.start();
}

// ── Generate ──
async function generate(i) {
const day = DAYS[i];
const vals = {};
let missing = false;

day.fields.forEach(f => {
const el = document.getElementById(`field-${i}-${f.id}`);
vals[f.id] = el.value.trim();
if (!vals[f.id]) missing = true;
});

if (missing) { alert(‘すべての項目を入力してください’); return; }

const btn = document.getElementById(`genbtn-${i}`);
const outEl = document.getElementById(`out-${i}`);
const charsEl = document.getElementById(`chars-${i}`);

btn.disabled = true;
btn.textContent = ‘生成中…’;
outEl.className = ‘output-box empty’;
outEl.textContent = ‘生成中…’;
charsEl.textContent = ‘—’;
charsEl.className = ‘char-num’;

try {
const res = await fetch(“https://api.anthropic.com/v1/messages”, {
method: “POST”,
headers: { “Content-Type”: “application/json” },
body: JSON.stringify({
model: “claude-sonnet-4-20250514”,
max_tokens: 300,
messages: [{ role: “user”, content: day.prompt(vals) }]
})
});

```
const data = await res.json();
const text = data.content?.map(b => b.text || '').join('').trim();

outEl.className = 'output-box';
outEl.textContent = text;
state[i].output = text;

const len = [...text].length;
state[i].chars = len;
charsEl.textContent = len;
charsEl.className = 'char-num ' + (len > 140 ? 'over' : len > 120 ? 'warn' : 'ok');
```

} catch (e) {
outEl.className = ‘output-box empty’;
outEl.textContent = ‘エラーが発生しました。もう一度お試しください。’;
}

btn.disabled = false;
btn.textContent = ‘GENERATE POST’;
}

// ── Copy ──
function copyPost(i) {
const text = state[i].output;
if (!text) return;
navigator.clipboard.writeText(text).then(() => {
const btn = document.getElementById(`copybtn-${i}`);
btn.textContent = ‘コピー完了！’;
btn.classList.add(‘done’);
setTimeout(() => { btn.textContent = ‘コピー’; btn.classList.remove(‘done’); }, 2000);
});
}
</script>

</body>
</html>