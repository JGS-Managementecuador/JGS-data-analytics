# JGS-data-analytics
plataforma de datos y scouting
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>JGS Data Analytics</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#fff;color:#111}button{border:1px solid #111;background:#111;color:#fff;padding:10px 14px;font-weight:900;text-transform:uppercase;font-size:11px;letter-spacing:.06em;cursor:pointer}button:hover,.btn-light{background:#fff;color:#111}.btn-light:hover{background:#111;color:#fff}input,select,textarea{width:100%;padding:11px;border:1px solid #ddd;margin-bottom:10px}label{font-size:10px;text-transform:uppercase;font-weight:900;letter-spacing:.08em}.app{display:grid;grid-template-columns:260px 1fr;min-height:100vh}.sidebar{background:#111;color:#fff;padding:22px}.logo{width:54px;height:54px;border:1px solid #fff;display:flex;align-items:center;justify-content:center;font-weight:950;margin-bottom:18px}.side-btn{width:100%;text-align:left;margin:8px 0;border:1px solid #333}.content{padding:28px}.topbar{border-bottom:1px solid #ddd;margin-bottom:20px}.topbar h1{font-size:56px;letter-spacing:-.08em;text-transform:uppercase;margin:8px 0}.kpis,.filters{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:20px}.kpi{border:1px solid #ddd;padding:15px}.kpi span{display:block;font-size:10px;color:#666;text-transform:uppercase}.kpi b{font-size:30px}.players-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:20px}.player-card{border:1px solid #ddd}.player-photo,.player-placeholder{width:100%;aspect-ratio:1/1;object-fit:cover;background:#eee;display:flex;align-items:center;justify-content:center;font-size:54px;font-weight:900}.player-body{padding:15px}.player-body h3{text-transform:uppercase;margin:0 0 8px}.mini-stats{display:grid;grid-template-columns:repeat(3,1fr);border-top:1px solid #ddd;border-bottom:1px solid #ddd;margin:12px 0}.mini{text-align:center;padding:8px;border-right:1px solid #ddd}.mini:last-child{border-right:0}.mini span{display:block;font-size:9px;color:#777;text-transform:uppercase}.card-actions{display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px}.modal{display:none;position:fixed;inset:0;background:rgba(255,255,255,.95);z-index:99;padding:24px;overflow:auto}.modal.active{display:block}.modal-card{max-width:1150px;margin:auto;border:1px solid #111;background:#fff;padding:24px}.modal-head{display:flex;justify-content:space-between;border-bottom:1px solid #ddd;margin-bottom:18px}.form-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}.form-grid.two{grid-template-columns:repeat(2,1fr)}.photo-zone{display:grid;grid-template-columns:120px 1fr;gap:14px;background:#f7f7f7;border:1px solid #ddd;padding:14px;margin-bottom:14px}.preview,.preview-placeholder{width:104px;height:104px;object-fit:cover;background:#fff;border:1px solid #ddd;display:flex;align-items:center;justify-content:center;font-weight:900}.canvas-box{border:1px solid #ddd;background:#f7f7f7;padding:12px;margin:14px 0}.canvas-wrap{position:relative;width:100%;aspect-ratio:1.65/1;border:2px solid #111;background:#fff}.pitch-canvas{position:absolute;inset:0;width:100%;height:100%;cursor:crosshair}.map-tabs,.canvas-tools,.row-actions{display:flex;gap:8px;flex-wrap:wrap;margin:10px 0}.map-tab{background:#fff;color:#111}.map-tab.active{background:#111;color:#fff}.point-count{border:1px solid #111;background:#fff;color:#111;font-size:11px;font-weight:900;padding:5px 8px;text-transform:uppercase}.table-box{border:1px solid #ddd;overflow:auto;margin-top:24px}table{border-collapse:collapse;width:100%;font-size:13px}th,td{padding:11px;border-bottom:1px solid #ddd;white-space:nowrap}th{background:#111;color:#fff;font-size:10px;text-transform:uppercase}.score{border:1px solid #111;padding:4px 7px;font-weight:900}.report{padding:8px}.agency-cover{display:grid;grid-template-columns:1.1fr .9fr;gap:34px;border-bottom:1px solid #111;padding-bottom:28px}.agency-kicker{font-size:10px;text-transform:uppercase;letter-spacing:.28em;color:#777;font-weight:900;margin-bottom:18px}.agency-title{font-size:68px;line-height:.86;letter-spacing:-.095em;text-transform:uppercase;margin:0 0 18px}.agency-subtitle{font-size:15px;color:#555;text-transform:uppercase;line-height:1.7}.agency-score{display:inline-flex;align-items:center;justify-content:center;border:2px solid #111;width:118px;height:118px;font-size:46px;font-weight:950;margin-top:24px}.report-photo,.report-placeholder{width:100%;height:360px;object-fit:cover;border:1px solid #111;background:#f4f4f4;display:flex;align-items:center;justify-content:center;font-size:54px;font-weight:900}.agency-meta,.metric-strip{display:grid;grid-template-columns:repeat(3,1fr);border-top:1px solid #111;border-bottom:1px solid #111;margin-top:14px}.metric-strip{grid-template-columns:repeat(6,1fr);margin:28px 0}.agency-meta div,.metric-strip div{padding:12px;border-right:1px solid #111;text-align:center}.agency-meta div:last-child,.metric-strip div:last-child{border-right:0}.agency-meta span,.metric-strip span{display:block;font-size:9px;color:#777;text-transform:uppercase;font-weight:900;letter-spacing:.14em}.metric-strip b{font-size:28px}.agency-section{margin-top:32px}.agency-section-head{display:flex;justify-content:space-between;border-bottom:1px solid #111;margin-bottom:14px}.agency-section-head h2{text-transform:uppercase;margin:0}.chart-area,.donut-grid{display:grid;grid-template-columns:1.2fr .8fr;gap:20px}.donut-grid{grid-template-columns:repeat(3,1fr)}.report-canvas{width:100%;aspect-ratio:1.65/1;border:2px solid #111}.radar-canvas{width:100%;max-width:520px;aspect-ratio:1/1;border:1px solid #111}.bar-row{display:grid;grid-template-columns:110px 1fr 44px;gap:10px;align-items:center;margin-bottom:9px}.bar-label{font-size:10px;text-transform:uppercase;font-weight:900}.track{height:12px;border:1px solid #111}.fill{height:100%;background:#111}.donut-card{border:1px solid #111;padding:16px;text-align:center}.donut{width:130px;height:130px;border-radius:50%;margin:10px auto;background:conic-gradient(#111 0deg,var(--deg),#e8e8e8 var(--deg),360deg);display:flex;align-items:center;justify-content:center}.donut-inner{width:82px;height:82px;border-radius:50%;background:#fff;border:1px solid #111;display:flex;align-items:center;justify-content:center;font-size:20px;font-weight:900}.dot{width:11px;height:11px;border-radius:50%;display:inline-block;margin-right:4px}.blue{background:#2563eb}.orange{background:#f97316}.red{background:#dc2626}.legend-row{display:flex;gap:12px;flex-wrap:wrap;font-size:11px;text-transform:uppercase;font-weight:900;color:#555;margin-top:8px}@media print{body.printing>*:not(#reportModal){display:none!important}body.printing #reportModal{display:block!important;position:static;padding:0;background:#fff}.modal-head{display:flex}body.printing .modal-head{display:none!important}body.printing .modal-card{border:none;margin:0;max-width:none}body.printing button{display:none!important}}@media(max-width:900px){.app,.agency-cover,.form-grid,.form-grid.two,.kpis,.filters,.chart-area,.donut-grid,.metric-strip{display:block}.sidebar{min-height:auto}.content{padding:16px}.topbar h1{font-size:42px}button{width:100%;margin-bottom:6px}}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar">
<div class="logo">JGS</div>
<h1>JGS Data Analytics</h1>
<p>Player Reports</p>
<button class="side-btn" onclick="openPlayerModal()">+ Agregar jugador</button>
<button class="side-btn" onclick="exportCSV()">Exportar CSV</button>
<button class="side-btn" onclick="downloadJSON()">Respaldo JSON</button>
<label class="side-btn" style="display:block;cursor:pointer">Importar JSON<input type="file" accept="application/json" onchange="importJSON(event)" style="display:none"></label>
<button class="side-btn" onclick="clearDatabase()">Borrar datos</button>
</aside>

<main class="content">
<div class="topbar">
<div>
<div class="kicker">Scouting · Heatmap · Radar</div>
<h1>Dashboard</h1>
</div>
<p>Base de datos visual para jugadores, rendimiento por partido y fichas PDF en español o inglés.</p>
</div>

<div class="kpis">
<div class="kpi"><span>Jugadores</span><b id="kpiPlayers">0</b></div>
<div class="kpi"><span>Partidos</span><b id="kpiRecords">0</b></div>
<div class="kpi"><span>Libres</span><b id="kpiFree">0</b></div>
<div class="kpi"><span>Score medio</span><b id="kpiScore">0.0</b></div>
</div>

<div class="filters">
<div><label>Buscar</label><input id="search" oninput="renderAll()" placeholder="Nombre, país, posición, club"></div>
<div><label>Nacionalidad</label><input id="filterNation" oninput="renderAll()"></div>
<div><label>Posición</label><select id="filterPosition" onchange="renderAll()"><option value="">Todas</option><option>Arquero</option><option>Defensa central</option><option>Lateral</option><option>Mediocentro</option><option>Interior</option><option>Extremo</option><option>Delantero</option></select></div>
<div><label>Estado</label><select id="filterStatus" onchange="renderAll()"><option value="">Todos</option><option>Jugador libre</option><option>Con contrato</option><option>A préstamo</option><option>En prueba</option></select></div>
</div>

<div id="playersGrid" class="players-grid"></div>

<div class="table-box">
<table>
<thead><tr><th>Fecha</th><th>Temporada</th><th>Jugador</th><th>Rival</th><th>Resultado</th><th>Score</th><th>Pases C/E</th><th>Peligro</th><th>Asist.</th><th>Fuera/Bloq.</th><th>Al arco</th><th>Gol</th></tr></thead>
<tbody id="recordsTable"></tbody>
</table>
</div>
</main>
</div>

<div id="playerModal" class="modal">
<div class="modal-card">
<div class="modal-head"><div><h2>Agregar jugador</h2><p>Crea una ficha de jugador.</p></div><button class="btn-light" onclick="closeModal('playerModal')">Cerrar</button></div>
<div class="photo-zone"><div id="photoPreview" class="preview-placeholder">JGS</div><div><label>Imagen</label><input type="file" id="photoInput" accept="image/*" onchange="previewPhoto(event)"></div></div>
<div class="form-grid"><div><label>Nombre</label><input id="playerName"></div><div><label>Nacionalidad</label><input id="nationality"></div><div><label>Posición</label><select id="position"><option>Arquero</option><option>Defensa central</option><option>Lateral</option><option>Mediocentro</option><option>Interior</option><option>Extremo</option><option>Delantero</option></select></div><div><label>Estado</label><select id="status"><option>Jugador libre</option><option>Con contrato</option><option>A préstamo</option><option>En prueba</option></select></div></div>
<div class="form-grid two"><div><label>Edad</label><input type="number" id="age"></div><div><label>Club</label><input id="club"></div></div>
<div class="form-grid two"><div><label>Video</label><input id="videoLink" placeholder="https://..."></div><div><label>Transfermarkt</label><input id="tmLink" placeholder="https://..."></div></div>
<label>Notas</label><textarea id="notes"></textarea><br><br>
<button onclick="savePlayer()">Guardar jugador</button>
</div>
</div>

<div id="matchModal" class="modal">
<div class="modal-card">
<div class="modal-head"><div><h2 id="matchTitle">Actualizar partido</h2><p>Carga rendimiento individual por partido.</p></div><button class="btn-light" onclick="closeModal('matchModal')">Cerrar</button></div>

<div class="form-grid"><div><label>Fecha</label><input type="date" id="matchDate"></div><div><label>Temporada</label><input id="season" placeholder="2025/26"></div><div><label>Rival</label><input id="opponent"></div><div><label>Resultado</label><input id="result"></div></div>
<div class="form-grid"><div><label>Minutos</label><input type="number" id="minutes"></div><div><label>Goles</label><input type="number" id="goals" value="0"></div><div><label>Asistencias</label><input type="number" id="assists" value="0"></div><div><label>Remates</label><input type="number" id="shots" value="0"></div></div>
<div class="form-grid"><div><label>Pases completados</label><input type="number" id="passesCompleted" value="0"></div><div><label>Pases errados</label><input type="number" id="passesMissed" value="0"></div><div><label>Recuperaciones</label><input type="number" id="recoveries" value="0"></div><div><label>Tarjetas</label><input type="number" id="cards" value="0"></div></div>
<div class="form-grid"><div><label>Duelos def. ganados</label><input type="number" id="defWon" value="0"></div><div><label>Duelos def. perdidos</label><input type="number" id="defLost" value="0"></div><div><label>Duelos of. ganados</label><input type="number" id="offWon" value="0"></div><div><label>Duelos of. perdidos</label><input type="number" id="offLost" value="0"></div></div>
<div class="form-grid"><div><label>Técnica</label><input type="number" id="technical" min="1" max="10"></div><div><label>Táctica</label><input type="number" id="tactical" min="1" max="10"></div><div><label>Físico</label><input type="number" id="physical" min="1" max="10"></div><div><label>Actitud</label><input type="number" id="attitude" min="1" max="10"></div></div>

<div class="canvas-box">
<label>Mapa Canvas dinámico</label>
<div class="map-tabs">
<button type="button" id="tabHeat" class="map-tab active" onclick="setMapMode('heat')">Mapa de calor</button>
<button type="button" id="tabDanger" class="map-tab" onclick="setMapMode('danger')">Pase de peligro</button>
<button type="button" id="tabAssist" class="map-tab" onclick="setMapMode('assist')">Asistencia</button>
<button type="button" id="tabShot" class="map-tab" onclick="setMapMode('shot')">Tiro fuera/bloqueado</button>
<button type="button" id="tabShotOn" class="map-tab" onclick="setMapMode('shotOn')">Tiro al arco</button>
<button type="button" id="tabGoal" class="map-tab" onclick="setMapMode('goal')">Gol</button>
</div>
<div class="canvas-wrap"><canvas id="heatCanvas" class="pitch-canvas"></canvas></div>
<div class="canvas-tools">
<button type="button" onclick="undoCurrentPoint()">Deshacer</button>
<button type="button" class="btn-light" onclick="clearCurrentPoints()">Limpiar capa</button>
<span class="point-count" id="heatCount">0 calor</span>
<span class="point-count" id="dangerCount">0 peligro</span>
<span class="point-count" id="assistCount">0 asist.</span>
<span class="point-count" id="shotCount">0 tiros</span>
<span class="point-count" id="shotOnCount">0 al arco</span>
<span class="point-count" id="goalCount">0 goles</span>
</div>
<div class="canvas-note">Calor = 1 clic. Acciones = 2 clics: origen y destino.</div>
</div>

<label>Observaciones</label><textarea id="matchNotes"></textarea><br><br>
<button onclick="saveMatch()">Guardar rendimiento</button>
</div>
</div>

<div id="reportModal" class="modal">
<div class="modal-card">
<div class="modal-head"><div><h2 id="reportTitle">Ficha PDF</h2><p>Usa Guardar como PDF en Chrome.</p></div><div class="row-actions"><button onclick="printReport()" id="printBtn">Guardar como PDF</button><button class="btn-light" onclick="closeModal('reportModal')">Cerrar</button></div></div>
<div id="reportContent" class="report"></div>
</div>
</div>

<script>
const PK='jgs_players_final_v1',RK='jgs_records_final_v1';
let players=read(PK),records=read(RK),photo='',selected=null,mapMode='heat';
let heatPoints=[],dangerArrows=[],assistArrows=[],shotArrows=[],shotOnTargetArrows=[],goalArrows=[],pendingArrowStart=null;

const LANG={
es:{report:'Player Report',season:'Temporada',club:'Club',age:'Edad',profile:'Perfil',score:'Performance score',matches:'Partidos',avgMinutes:'Min. prom.',goals:'Goles',assists:'Asist.',completedPasses:'Pases C',missedPasses:'Pases E',recoveries:'Recup.',influence:'Mapa de influencia',actions:'Heatmap + acciones clave',danger:'Pase de peligro',assist:'Asistencia',shot:'Tiro fuera/bloqueado',shotOn:'Tiro al arco',goal:'Gol',performance:'Perfil de rendimiento',averages:'Promedios de temporada',radar:'Radar técnico-táctico',keyIndicators:'Indicadores clave',efficiency:'Eficiencia competitiva',won:'ganados',lost:'perdidos',technique:'Técnica',tactical:'Táctica',physical:'Físico',attitude:'Actitud',passes:'Pases',shots:'Remates',savePdf:'Guardar como PDF'},
en:{report:'Player Report',season:'Season',club:'Club',age:'Age',profile:'Profile',score:'Performance score',matches:'Matches',avgMinutes:'Avg. min.',goals:'Goals',assists:'Assists',completedPasses:'Passes C',missedPasses:'Passes M',recoveries:'Recoveries',influence:'Influence map',actions:'Heatmap + key actions',danger:'Danger pass',assist:'Assist',shot:'Off target / blocked',shotOn:'Shot on target',goal:'Goal',performance:'Performance profile',averages:'Season averages',radar:'Technical-tactical radar',keyIndicators:'Key indicators',efficiency:'Competitive efficiency',won:'won',lost:'lost',technique:'Technique',tactical:'Tactical',physical:'Physical',attitude:'Attitude',passes:'Passes',shots:'Shots',savePdf:'Save as PDF'}
};

function read(k){try{return JSON.parse(localStorage.getItem(k)||'[]')}catch{return[]}}
function save(){localStorage.setItem(PK,JSON.stringify(players));localStorage.setItem(RK,JSON.stringify(records))}
function id(x){return document.getElementById(x)}
function val(x){return id(x)?.value.trim()||''}
function num(x){let n=parseFloat(val(x));return isNaN(n)?0:n}
function esc(s){return String(s??'').replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]))}
function initials(n){return n?n.split(' ').filter(Boolean).slice(0,2).map(w=>w[0].toUpperCase()).join(''):'JGS'}
function seasonFromDate(d){let y=Number(String(d).slice(0,4));return y?`${y}/${String(y+1).slice(-2)}`:'Sin temporada'}
function safeURL(u){try{let x=new URL(String(u||'').trim());return ['http:','https:'].includes(x.protocol)?x.href:''}catch{return''}}

function openPlayerModal(){id('playerModal').classList.add('active')}
function closeModal(m){id(m).classList.remove('active')}

function previewPhoto(e){
const f=e.target.files[0];if(!f)return;
const r=new FileReader();
r.onload=x=>{photo=x.target.result;id('photoPreview').outerHTML=`<img id="photoPreview" class="preview" src="${photo}">`};
r.readAsDataURL(f)
}

function savePlayer(){
if(!val('playerName'))return alert('Nombre requerido');
players.push({id:Date.now(),name:val('playerName'),nationality:val('nationality'),position:val('position'),status:val('status'),age:num('age'),club:val('club'),video:safeURL(val('videoLink')),tm:safeURL(val('tmLink')),notes:val('notes'),photo});
save();clearPlayerForm();closeModal('playerModal');renderAll()
}

function clearPlayerForm(){
['playerName','nationality','age','club','videoLink','tmLink','notes'].forEach(x=>id(x).value='');
id('position').value='Arquero';id('status').value='Jugador libre';photo='';
id('photoPreview').outerHTML='<div id="photoPreview" class="preview-placeholder">JGS</div>'
}

function openMatch(pid){
selected=pid;
const p=players.find(x=>x.id===pid);
id('matchTitle').textContent='Actualizar partido | '+(p?.name||'');
heatPoints=[];dangerArrows=[];assistArrows=[];shotArrows=[];shotOnTargetArrows=[];goalArrows=[];pendingArrowStart=null;mapMode='heat';
id('matchModal').classList.add('active');
setTimeout(()=>{initCanvas();setMapMode('heat')},50)
}

function score(r){
let q=(r.technical+r.tactical+r.physical+r.attitude)/4;
let pass=r.passesCompleted/Math.max(1,r.passesCompleted+r.passesMissed);
let def=r.defWon/Math.max(1,r.defWon+r.defLost);
let off=r.offWon/Math.max(1,r.offWon+r.offLost);
let c=r.goals*.7+r.assists*.5+r.recoveries*.04+r.shots*.03+r.passesCompleted*.008+(pass+def+off)*.7-r.cards*.2;
let m=r.minutes>=60?1:r.minutes/60;
return Math.max(0,Math.min(10,(q*.68+c)*m))
}

function saveMatch(){
const p=players.find(x=>x.id===selected);
if(!p)return alert('Jugador no encontrado');
if(!val('matchDate')||!val('opponent'))return alert('Fecha y rival son obligatorios');
let r={id:Date.now(),playerId:p.id,playerName:p.name,photo:p.photo,position:p.position,nationality:p.nationality,status:p.status,date:val('matchDate'),season:val('season')||seasonFromDate(val('matchDate')),opponent:val('opponent'),result:val('result'),minutes:num('minutes'),goals:num('goals'),assists:num('assists'),shots:num('shots'),passesCompleted:num('passesCompleted'),passesMissed:num('passesMissed'),recoveries:num('recoveries'),cards:num('cards'),defWon:num('defWon'),defLost:num('defLost'),offWon:num('offWon'),offLost:num('offLost'),technical:num('technical'),tactical:num('tactical'),physical:num('physical'),attitude:num('attitude'),heatPoints:[...heatPoints],dangerArrows:copy(dangerArrows),assistArrows:copy(assistArrows),shotArrows:copy(shotArrows),shotOnTargetArrows:copy(shotOnTargetArrows),goalArrows:copy(goalArrows),notes:val('matchNotes')};
r.score=score(r);records.push(r);save();closeModal('matchModal');renderAll()
}
function copy(x){return JSON.parse(JSON.stringify(x))}

function setMapMode(mode){
mapMode=mode;pendingArrowStart=null;
['Heat','Danger','Assist','Shot','ShotOn','Goal'].forEach(x=>id('tab'+x)?.classList.remove('active'));
if(mode==='heat')id('tabHeat').classList.add('active');
if(mode==='danger')id('tabDanger').classList.add('active');
if(mode==='assist')id('tabAssist').classList.add('active');
if(mode==='shot')id('tabShot').classList.add('active');
if(mode==='shotOn')id('tabShotOn').classList.add('active');
if(mode==='goal')id('tabGoal').classList.add('active');
drawEditor()
}

function currentArrowArray(){return mapMode==='danger'?dangerArrows:mapMode==='assist'?assistArrows:mapMode==='shotOn'?shotOnTargetArrows:mapMode==='goal'?goalArrows:shotArrows}

function initCanvas(){
let c=id('heatCanvas');if(!c)return;
resizeCanvas(c);
c.onclick=e=>{
let rect=c.getBoundingClientRect();
let point={x:(e.clientX-rect.left)/rect.width,y:(e.clientY-rect.top)/rect.height};
if(mapMode==='heat')heatPoints.push(point);
else{if(!pendingArrowStart)pendingArrowStart=point;else{currentArrowArray().push({from:pendingArrowStart,to:point});pendingArrowStart=null}}
drawEditor()
};
drawEditor()
}

function resizeCanvas(c){let rect=c.getBoundingClientRect();c.width=Math.max(700,Math.round(rect.width*2));c.height=Math.round(c.width/1.65)}
function undoCurrentPoint(){if(mapMode==='heat')heatPoints.pop();else if(pendingArrowStart)pendingArrowStart=null;else currentArrowArray().pop();drawEditor()}
function clearCurrentPoints(){if(mapMode==='heat')heatPoints=[];else if(mapMode==='danger')dangerArrows=[];else if(mapMode==='assist')assistArrows=[];else if(mapMode==='shot')shotArrows=[];else if(mapMode==='shotOn')shotOnTargetArrows=[];else goalArrows=[];pendingArrowStart=null;drawEditor()}
function updateCounts(){id('heatCount').textContent=heatPoints.length+' calor';id('dangerCount').textContent=dangerArrows.length+' peligro';id('assistCount').textContent=assistArrows.length+' asist.';id('shotCount').textContent=shotArrows.length+' tiros';id('shotOnCount').textContent=shotOnTargetArrows.length+' al arco';id('goalCount').textContent=goalArrows.length+' goles'}

function drawPitchBackground(ctx,w,h){ctx.clearRect(0,0,w,h);ctx.fillStyle='#fff';ctx.fillRect(0,0,w,h)}
function drawPitchLines(ctx,w,h){ctx.strokeStyle='#111';ctx.lineWidth=3;ctx.strokeRect(10,10,w-20,h-20);ctx.beginPath();ctx.moveTo(w/2,10);ctx.lineTo(w/2,h-10);ctx.stroke();ctx.beginPath();ctx.arc(w/2,h/2,h*.14,0,Math.PI*2);ctx.stroke();ctx.strokeRect(10,h*.28,w*.14,h*.44);ctx.strokeRect(w-w*.14-10,h*.28,w*.14,h*.44);ctx.strokeRect(10,h*.39,w*.06,h*.22);ctx.strokeRect(w-w*.06-10,h*.39,w*.06,h*.22)}
function drawHeat(ctx,w,h,points){if(!points||!points.length)return;let off=document.createElement('canvas'),o=off.getContext('2d');off.width=w;off.height=h;points.forEach(p=>{let x=p.x*w,y=p.y*h,r=w*.085,g=o.createRadialGradient(x,y,0,x,y,r);g.addColorStop(0,'rgba(0,0,0,.24)');g.addColorStop(1,'rgba(0,0,0,0)');o.fillStyle=g;o.beginPath();o.arc(x,y,r,0,Math.PI*2);o.fill()});let img=o.getImageData(0,0,w,h),d=img.data;for(let i=0;i<d.length;i+=4){let a=d[i+3]/255;if(a<=0)continue;let col=a<.22?[34,197,94]:a<.45?[250,204,21]:a<.7?[249,115,22]:[220,38,38];d[i]=col[0];d[i+1]=col[1];d[i+2]=col[2];d[i+3]=Math.min(235,Math.round(a*420))}ctx.putImageData(img,0,0)}
function drawArrow(ctx,w,h,a,color,label){if(!a||!a.from||!a.to)return;let x1=a.from.x*w,y1=a.from.y*h,x2=a.to.x*w,y2=a.to.y*h,ang=Math.atan2(y2-y1,x2-x1),head=18;ctx.strokeStyle=color;ctx.fillStyle=color;ctx.lineWidth=5;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.stroke();ctx.beginPath();ctx.moveTo(x2,y2);ctx.lineTo(x2-head*Math.cos(ang-Math.PI/6),y2-head*Math.sin(ang-Math.PI/6));ctx.lineTo(x2-head*Math.cos(ang+Math.PI/6),y2-head*Math.sin(ang+Math.PI/6));ctx.closePath();ctx.fill();ctx.fillStyle='#111';ctx.beginPath();ctx.arc(x1,y1,7,0,Math.PI*2);ctx.fill();ctx.fillStyle=color;ctx.beginPath();ctx.arc(x2,y2,8,0,Math.PI*2);ctx.fill();ctx.fillStyle='#111';ctx.font='bold 18px Arial';ctx.fillText(label,x2+10,y2-10)}
function drawArrows(ctx,w,h,arr,color,label){(arr||[]).forEach(a=>drawArrow(ctx,w,h,a,color,label))}
function drawEditor(){let c=id('heatCanvas');if(!c)return;resizeCanvas(c);let ctx=c.getContext('2d'),w=c.width,h=c.height;drawPitchBackground(ctx,w,h);drawHeat(ctx,w,h,heatPoints);drawArrows(ctx,w,h,dangerArrows,'#2563eb','P');drawArrows(ctx,w,h,assistArrows,'#f97316','A');drawArrows(ctx,w,h,shotArrows,'#dc2626','F');drawArrows(ctx,w,h,shotOnTargetArrows,'#7c3aed','A');drawArrows(ctx,w,h,goalArrows,'#16a34a','G');if(pendingArrowStart){ctx.fillStyle='#111';ctx.beginPath();ctx.arc(pendingArrowStart.x*w,pendingArrowStart.y*h,10,0,Math.PI*2);ctx.fill()}drawPitchLines(ctx,w,h);updateCounts()}

function currentSeason(pid){let rs=records.filter(r=>r.playerId===pid).sort((a,b)=>String(b.date).localeCompare(String(a.date)));return rs[0]?.season||'Sin temporada'}
function summary(pid,season=currentSeason(pid)){let rs=records.filter(r=>r.playerId===pid&&r.season===season);if(!rs.length)return null;let t={minutes:0,goals:0,assists:0,shots:0,passesCompleted:0,passesMissed:0,recoveries:0,defWon:0,defLost:0,offWon:0,offLost:0,technical:0,tactical:0,physical:0,attitude:0,score:0},heat=[],danger=[],assist=[],shot=[],shotOn=[],goal=[];rs.forEach(r=>{Object.keys(t).forEach(k=>t[k]+=Number(r[k])||0);heat=heat.concat(r.heatPoints||[]);danger=danger.concat(r.dangerArrows||[]);assist=assist.concat(r.assistArrows||[]);shot=shot.concat(r.shotArrows||[]);shotOn=shotOn.concat(r.shotOnTargetArrows||[]);goal=goal.concat(r.goalArrows||[])});let n=rs.length;return{season,matches:n,goals:t.goals,assists:t.assists,avgMinutes:t.minutes/n,avgShots:t.shots/n,passCompleted:t.passesCompleted,passMissed:t.passesMissed,avgPasses:t.passesCompleted/n,avgRecoveries:t.recoveries/n,defWon:t.defWon,defLost:t.defLost,offWon:t.offWon,offLost:t.offLost,avgTechnical:t.technical/n,avgTactical:t.tactical/n,avgPhysical:t.physical/n,avgAttitude:t.attitude/n,avgScore:t.score/n,heatPoints:heat,dangerArrows:danger,assistArrows:assist,shotArrows:shot,shotOnTargetArrows:shotOn,goalArrows:goal}}

function filtered(){let q=val('search').toLowerCase(),n=val('filterNation').toLowerCase(),p=val('filterPosition'),s=val('filterStatus');return players.filter(x=>{let c=`${x.name} ${x.nationality} ${x.position} ${x.status} ${x.club}`.toLowerCase();return(!q||c.includes(q))&&(!n||String(x.nationality).toLowerCase().includes(n))&&(!p||x.position===p)&&(!s||x.status===s)})}
function renderCards(){let g=id('playersGrid'),list=filtered();if(!list.length){g.innerHTML='<div>No hay jugadores registrados.</div>';return}g.innerHTML=list.map(p=>{let s=summary(p.id),img=p.photo?`<img class="player-photo" src="${p.photo}">`:`<div class="player-placeholder">${esc(initials(p.name))}</div>`;return`<article class="player-card">${img}<div class="player-body"><h3>${esc(p.name)}</h3><div>${esc(p.position)} · ${esc(p.nationality)}<br>${esc(p.club||'Sin club')}<br><span class="pill">${esc(p.status)}</span></div><div class="mini-stats"><div class="mini"><span>Part.</span><b>${s?s.matches:0}</b></div><div class="mini"><span>Goles</span><b>${s?s.goals:0}</b></div><div class="mini"><span>Score</span><b>${s?s.avgScore.toFixed(1):'0.0'}</b></div></div><div class="card-actions"><button onclick="openMatch(${p.id})">Actualizar</button><button class="btn-light" onclick="openReport(${p.id},'es')">PDF ES</button><button class="btn-light" onclick="openReport(${p.id},'en')">PDF EN</button></div></div></article>`}).join('')}
function renderTables(){id('recordsTable').innerHTML=records.slice().reverse().map(r=>`<tr><td>${esc(r.date)}</td><td>${esc(r.season)}</td><td>${esc(r.playerName)}</td><td>${esc(r.opponent)}</td><td>${esc(r.result)}</td><td><span class="score">${Number(r.score).toFixed(1)}</span></td><td>${r.passesCompleted}/${r.passesMissed}</td><td>${(r.dangerArrows||[]).length}</td><td>${(r.assistArrows||[]).length}</td><td>${(r.shotArrows||[]).length}</td><td>${(r.shotOnTargetArrows||[]).length}</td><td>${(r.goalArrows||[]).length}</td></tr>`).join('')}
function renderKpis(){let avg=records.length?records.reduce((a,r)=>a+Number(r.score||0),0)/records.length:0;id('kpiPlayers').textContent=players.length;id('kpiRecords').textContent=records.length;id('kpiFree').textContent=players.filter(p=>p.status==='Jugador libre').length;id('kpiScore').textContent=avg.toFixed(1)}
function renderAll(){renderCards();renderTables();renderKpis()}

function bar(l,v,max=10){let val=Math.max(0,Math.min(max,Number(v)||0)),pct=max?val/max*100:0;return`<div class="bar-row"><div class="bar-label">${l}</div><div class="track"><div class="fill" style="width:${pct}%"></div></div><b>${val.toFixed(1)}</b></div>`}
function donut(t,w,l,lang){let L=LANG[lang];w=Number(w)||0;l=Number(l)||0;let pct=w+l?Math.round(w/(w+l)*100):0;return`<div class="donut-card"><b>${t}</b><div class="donut" style="--deg:${pct*3.6}deg"><div class="donut-inner">${pct}%</div></div><small>${w} ${L.won} · ${l} ${L.lost}</small></div>`}
function radarData(s,lang){let pass=(s.passCompleted/Math.max(1,s.passCompleted+s.passMissed))*10,def=(s.defWon/Math.max(1,s.defWon+s.defLost))*10,off=(s.offWon/Math.max(1,s.offWon+s.offLost))*10,prod=Math.min(10,(s.goals+s.assists)/Math.max(1,s.matches)*3);return lang==='en'?{Technique:s.avgTechnical,Tactical:s.avgTactical,Physical:s.avgPhysical,Attitude:s.avgAttitude,Passes:pass,Defensive:def,Offensive:off,Production:prod}:{Técnica:s.avgTechnical,Táctica:s.avgTactical,Físico:s.avgPhysical,Actitud:s.avgAttitude,Pases:pass,Defensivo:def,Ofensivo:off,Producción:prod}}
function drawRadar(canvas,data){if(!canvas)return;let rect=canvas.getBoundingClientRect();canvas.width=Math.max(500,Math.round(rect.width*2));canvas.height=canvas.width;let ctx=canvas.getContext('2d'),w=canvas.width,h=canvas.height,cx=w/2,cy=h/2,r=w*.34,labels=Object.keys(data),values=Object.values(data);ctx.clearRect(0,0,w,h);ctx.strokeStyle='#ddd';ctx.lineWidth=2;for(let s=1;s<=5;s++){ctx.beginPath();labels.forEach((_,i)=>{let a=Math.PI*2/labels.length*i-Math.PI/2,x=cx+Math.cos(a)*r*s/5,y=cy+Math.sin(a)*r*s/5;i?ctx.lineTo(x,y):ctx.moveTo(x,y)});ctx.closePath();ctx.stroke()}labels.forEach((lab,i)=>{let a=Math.PI*2/labels.length*i-Math.PI/2;ctx.fillStyle='#111';ctx.font='bold 20px Arial';ctx.textAlign='center';ctx.fillText(lab,cx+Math.cos(a)*(r+48),cy+Math.sin(a)*(r+48))});ctx.beginPath();values.forEach((v,i)=>{let a=Math.PI*2/values.length*i-Math.PI/2,rr=r*Math.max(0,Math.min(10,v))/10,x=cx+Math.cos(a)*rr,y=cy+Math.sin(a)*rr;i?ctx.lineTo(x,y):ctx.moveTo(x,y)});ctx.closePath();ctx.fillStyle='rgba(220,38,38,.35)';ctx.fill();ctx.strokeStyle='#dc2626';ctx.lineWidth=5;ctx.stroke()}

function openReport(pid,lang='es'){let L=LANG[lang],p=players.find(x=>x.id===pid),s=summary(pid);if(!p)return;if(!s){alert('Primero carga al menos un partido.');return}id('printBtn').textContent=L.savePdf;id('reportTitle').textContent=L.report;let photo=p.photo?`<img class="report-photo" src="${p.photo}">`:`<div class="report-placeholder">${esc(initials(p.name))}</div>`;id('reportContent').innerHTML=`<div class="agency-cover"><div><div class="agency-kicker">JGS Data Analytics · ${L.report}</div><h1 class="agency-title">${esc(p.name)}</h1><div class="agency-subtitle">${esc(p.position)} · ${esc(p.nationality)}<br>${L.season} ${esc(s.season)} · ${esc(p.status)}</div><div class="agency-score">${s.avgScore.toFixed(1)}</div><div>${L.score}</div></div><div>${photo}<div class="agency-meta"><div><span>${L.club}</span><b>${esc(p.club||'-')}</b></div><div><span>${L.age}</span><b>${p.age||'-'}</b></div><div><span>${L.profile}</span><b>${esc(p.position||'-')}</b></div></div></div></div><div class="metric-strip"><div><span>${L.matches}</span><b>${s.matches}</b></div><div><span>${L.avgMinutes}</span><b>${s.avgMinutes.toFixed(0)}</b></div><div><span>${L.goals}</span><b>${s.goals}</b></div><div><span>${L.assists}</span><b>${s.assists}</b></div><div><span>${L.completedPasses}</span><b>${s.passCompleted}</b></div><div><span>${L.recoveries}</span><b>${s.avgRecoveries.toFixed(1)}</b></div></div><div class="agency-section"><div class="agency-section-head"><h2>${L.influence}</h2><p>${L.actions}</p></div><canvas id="reportHeatCanvas" class="report-canvas"></canvas><div class="legend-row"><span><i class="dot blue"></i>${L.danger}</span><span><i class="dot orange"></i>${L.assist}</span><span><i class="dot red"></i>${L.shot}</span><span><i class="dot" style="background:#7c3aed"></i>${L.shotOn}</span><span><i class="dot" style="background:#16a34a"></i>${L.goal}</span></div></div><div class="agency-section"><div class="agency-section-head"><h2>${L.performance}</h2><p>${L.averages}</p></div><div class="chart-area"><div><h3>${L.radar}</h3><canvas id="radarChart" class="radar-canvas"></canvas></div><div><h3>${L.keyIndicators}</h3>${bar(L.technique,s.avgTechnical)}${bar(L.tactical,s.avgTactical)}${bar(L.physical,s.avgPhysical)}${bar(L.attitude,s.avgAttitude)}${bar('Score',s.avgScore)}${bar(L.passes,s.avgPasses,Math.max(50,s.avgPasses))}${bar(L.shots,s.avgShots,Math.max(8,s.avgShots))}</div></div></div><div class="agency-section"><div class="agency-section-head"><h2>${L.efficiency}</h2><p>${L.averages}</p></div><div class="donut-grid">${donut(L.completedPasses,s.passCompleted,s.passMissed,lang)}${donut('Defensive duels',s.defWon,s.defLost,lang)}${donut('Offensive duels',s.offWon,s.offLost,lang)}</div></div>`;id('reportModal').classList.add('active');setTimeout(()=>{drawReportHeat(s);drawRadar(id('radarChart'),radarData(s,lang))},80)}
function drawReportHeat(s){let c=id('reportHeatCanvas');if(!c)return;let rect=c.getBoundingClientRect();c.width=Math.max(800,Math.round(rect.width*2));c.height=Math.round(c.width/1.65);let ctx=c.getContext('2d');drawPitchBackground(ctx,c.width,c.height);drawHeat(ctx,c.width,c.height,s.heatPoints||[]);drawArrows(ctx,c.width,c.height,s.dangerArrows||[],'#2563eb','P');drawArrows(ctx,c.width,c.height,s.assistArrows||[],'#f97316','A');drawArrows(ctx,c.width,c.height,s.shotArrows||[],'#dc2626','F');drawArrows(ctx,c.width,c.height,s.shotOnTargetArrows||[],'#7c3aed','A');drawArrows(ctx,c.width,c.height,s.goalArrows||[],'#16a34a','G');drawPitchLines(ctx,c.width,c.height)}
function printReport(){document.body.classList.add('printing');window.print();setTimeout(()=>document.body.classList.remove('printing'),300)}

function exportCSV(){let rows=[['Jugador','Posicion','Nacionalidad','Estado','Temporada','Partidos','Score'],...players.map(p=>{let s=summary(p.id);return[p.name,p.position,p.nationality,p.status,s?.season||'',s?.matches||0,s?.avgScore?.toFixed(1)||0]})];download(rows.map(r=>r.map(v=>`"${String(v).replace(/"/g,'""')}"`).join(',')).join('\n'),'jgs_data_analytics.csv','text/csv')}
function downloadJSON(){download(JSON.stringify({players,records},null,2),'jgs_backup.json','application/json')}
function download(c,n,t){let b=new Blob([c],{type:t}),a=document.createElement('a');a.href=URL.createObjectURL(b);a.download=n;a.click();URL.revokeObjectURL(a.href)}
function importJSON(e){let f=e.target.files[0];if(!f)return;let r=new FileReader();r.onload=x=>{try{let d=JSON.parse(x.target.result);players=Array.isArray(d.players)?d.players:[];records=Array.isArray(d.records)?d.records:[];save();renderAll()}catch{alert('Archivo inválido')}};r.readAsText(f)}
function clearDatabase(){if(confirm('¿Borrar toda la base de datos?')){players=[];records=[];save();renderAll()}}
renderAll();
</script>
</body>
</html>
