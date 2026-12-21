<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>苗栗小五郎羽球排點</title>
<style>
*{box-sizing:border-box;font-family:system-ui,sans-serif;margin:0;padding:0;}
body{background:#f4f8fa;padding:12px;color:#222;}
h1{text-align:center;margin-bottom:16px;font-size:22px;color:#0f4c3a;}
.container{display:grid;grid-template-columns:1fr 1.6fr 1fr;gap:12px;max-width:1300px;margin:0 auto;}
.panel{background:#fff;border-radius:10px;padding:12px;box-shadow:0 2px 8px #0002;}
.panel h2{font-size:16px;margin-bottom:10px;border-bottom:1px solid #eee;padding-bottom:6px;}
.player-item{padding:8px;background:#e8f5f2;border-radius:6px;margin:6px 0;cursor:grab;user-select:none;}
.player-item:active{cursor:grabbing;}
.player-item.on-court{background:#d1fae5;}
.court-wrap{margin-bottom:12px;border:1px solid #ddd;border-radius:8px;padding:10px;}
.court-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;}
.team{padding:8px;margin:6px 0;border-radius:6px;background:#f0f7ff;}
.team h4{font-size:14px;margin-bottom:4px;}
.timer{font-weight:bold;color:#b91c1c;margin:0 8px;}
.btn{padding:6px 10px;border:none;border-radius:6px;background:#059669;color:#fff;cursor:pointer;margin:3px;font-size:13px;}
.btn.secondary{background:#64748b;}
.btn.danger{background:#dc2626;}
input[type="text"]{padding:7px;border:1px solid #ccc;border-radius:6px;width:calc(100% - 80px);margin-right:4px;}
.record-row{font-size:14px;padding:4px 0;border-bottom:1px solid #eee;}
.drag-over{outline:2px dashed #22c55e;}
.ctrl-row{margin-bottom:10px;}
</style>
</head>
<body>
<h1>苗栗小五郎羽球排點</h1>
<div class="container">
  <!-- 左：報名 / 球員 -->
  <div class="panel">
    <h2>報名 & 預選</h2>
    <div class="ctrl-row">
      <input id="newPlayerInput" placeholder="輸入球員名">
      <button class="btn" onclick="addPlayer()">新增</button>
    </div>
    <div>
      <label>場地數：</label>
      <input type="number" id="courtCount" min="1" max="10" value="3" style="width:50px">
      <button class="btn secondary" onclick="renderAll()">套用</button>
    </div>
    <div id="playerList"></div>
  </div>

  <!-- 中：場地排點 -->
  <div class="panel">
    <h2>上場排點</h2>
    <div id="courtArea"></div>
  </div>

  <!-- 右：紀錄統計 -->
  <div class="panel">
    <h2>紀錄 & 場次統計</h2>
    <div id="statArea"></div>
    <hr style="margin:10px 0;">
    <button class="btn danger" onclick="clearAllData()">清除全部資料</button>
  </div>
</div>

<script>
let state = JSON.parse(localStorage.getItem('badmintonState')) || {
  players: [],
  courts: [],
  courtCount: 3
};

function save(){
  localStorage.setItem('badmintonState', JSON.stringify(state));
}

function addPlayer(){
  const name = document.getElementById('newPlayerInput').value.trim();
  if(!name) return;
  if(state.players.find(p=>p.name === name)) return;
  state.players.push({name, played:0});
  document.getElementById('newPlayerInput').value='';
  save(); renderAll();
}

function setCourtCount(){
  const n = Number(document.getElementById('courtCount').value) || 1;
  state.courtCount = Math.max(1, Math.min(10, n));
  save(); renderAll();
}

function initCourts(){
  state.courts = [];
  for(let i=0;i<state.courtCount;i++){
    state.courts.push({
      id:i,
      teamA:[null,null],
      teamB:[null,null],
      startedAt: null,
      elapsed: 0,
      timerRef: null
    });
  }
}

function renderAll(){
  setCourtCount();
  if(state.courts.length !== state.courtCount) initCourts();
  renderPlayerList();
  renderCourts();
  renderStats();
}

function renderPlayerList(){
  const el = document.getElementById('playerList');
  el.innerHTML = '';
  state.players.forEach(p=>{
    const div = document.createElement('div');
    div.className = 'player-item';
    div.draggable = true;
    div.dataset.name = p.name;
    div.textContent = `${p.name} (已打:${p.played})`;
    div.ondragstart = e=>e.dataTransfer.setData('name', p.name);
    el.appendChild(div);
  })
}

function renderCourts(){
  const wrap = document.getElementById('courtArea');
  wrap.innerHTML = '';
  state.courts.forEach((court, idx)=>{
    const d = document.createElement('div');
    d.className = 'court-wrap';
    d.innerHTML = `
      <div class="court-head">
        <span><b>場地 ${idx+1}</b></span>
        <span class="timer" id="timer-${idx}">${formatTime(court.elapsed)}</span>
        <div>
          <button class="btn" onclick="startCourt(${idx})">開始</button>
          <button class="btn" onclick="endCourt(${idx})">結束本場</button>
        </div>
      </div>
      <div class="team" data-court="${idx}" data-side="A" data-slot="0" class="drop-slot">A1：${court.teamA[0] || '空'}</div>
      <div class="team" data-court="${idx}" data-side="A" data-slot="1" class="drop-slot">A2：${court.teamA[1] || '空'}</div>
      <div class="team" data-court="${idx}" data-side="B" data-slot="0" class="drop-slot">B1：${court.teamB[0] || '空'}</div>
      <div class="team" data-court="${idx}" data-side="B" data-slot="1" class="drop-slot">B2：${court.teamB[1] || '空'}</div>
    `;
    wrap.appendChild(d);
  })

  // 綁定拖放
  document.querySelectorAll('.drop-slot').forEach(slot=>{
    slot.ondragover = e=>{e.preventDefault(); slot.classList.add('drag-over');};
    slot.ondragleave = ()=>slot.classList.remove('drag-over');
    slot.ondrop = e=>{
      e.preventDefault(); slot.classList.remove('drag-over');
      const name = e.dataTransfer.getData('name');
      const cIdx = Number(slot.dataset.court);
      const side = slot.dataset.side;
      const sIdx = Number(slot.dataset.slot);
      placePlayer(cIdx, side, sIdx, name);
    }
  })
}

function placePlayer(courtIdx, side, slotIdx, playerName){
  const court = state.courts[courtIdx];
  // 先把這個位置原本的人釋放回球員池（資料結構上不移除球員，只是離場）
  if(side === 'A'){
    const old = court.teamA[slotIdx];
    if(old) court.teamA[slotIdx] = null;
    court.teamA[slotIdx] = playerName;
  }else{
    const old = court.teamB[slotIdx];
    if(old) court.teamB[slotIdx] = null;
    court.teamB[slotIdx] = playerName;
  }
  save(); renderAll();
}

function startCourt(idx){
  const c = state.courts[idx];
  if(c.startedAt) return;
  c.startedAt = Date.now();
  c.timerRef = setInterval(()=>{
    c.elapsed = Math.floor((Date.now() - c.startedAt)/1000);
    document.getElementById(`timer-${idx}`).textContent = formatTime(c.elapsed);
  }, 1000);
  save();
}

function endCourt(idx){
  const c = state.courts[idx];
  if(!c.startedAt) return;
  clearInterval(c.timerRef);
  // 結束才計場次
  [...c.teamA, ...c.teamB].forEach(name=>{
    if(name){
      const p = state.players.find(x=>x.name === name);
      if(p) p.played += 1;
    }
  })
  c.startedAt = null;
  c.elapsed = 0;
  c.timerRef = null;
  save(); renderAll();
}

function renderStats(){
  const el = document.getElementById('statArea');
  el.innerHTML = state.players
    .sort((a,b)=>b.played - a.played)
    .map(p=>`<div class="record-row">${p.name}｜已打完：${p.played} 場</div>`)
    .join('');
}

function formatTime(sec){
  const m = String(Math.floor(sec/60)).padStart(2,'0');
  const s = String(sec%60).padStart(2,'0');
  return `${m}:${s}`;
}

function clearAllData(){
  if(!confirm('確定清除全部資料？')) return;
  localStorage.removeItem('badmintonState');
  state = {players:[], courts:[], courtCount:3};
  initCourts(); save(); renderAll();
}

renderAll();
</script>
</body>
</html>
