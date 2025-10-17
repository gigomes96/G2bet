<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>G2bet — Protótipo</title>
<style>
  :root{
    --blue:#0B63FF; --green:#00E676; --dark:#0F1723; --bg:#0B0F15;
    --muted:#9AA7B7; --light:#E6EEF8; --card:#08111A;
    --radius:10px; --glass: rgba(255,255,255,0.03);
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;font-family:system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;background:linear-gradient(180deg,#04070a 0%, #07101a 100%);color:var(--light);-webkit-font-smoothing:antialiased}
  header{display:flex;align-items:center;justify-content:space-between;padding:18px 28px;background:transparent}
  .brand{display:flex;gap:12px;align-items:center}
  .logo{
    width:44px;height:44px;background:linear-gradient(135deg,var(--blue),#0060ff);border-radius:10px;display:flex;align-items:center;justify-content:center;font-weight:700;
    box-shadow:0 6px 20px rgba(11,99,255,0.18);
  }
  .logo span{font-size:18px}
  .nav{display:flex;gap:12px;align-items:center}
  .btn{background:var(--blue);color:white;padding:10px 14px;border-radius:8px;border:none;cursor:pointer;font-weight:600}
  .ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px 12px;border-radius:8px;color:var(--light)}
  main{display:grid;grid-template-columns: 1fr 360px;gap:20px;padding:20px;max-width:1200px;margin:20px auto}
  /* left column */
  .left{padding:12px}
  .hero{background:linear-gradient(90deg, rgba(11,99,255,0.12), rgba(0,230,118,0.06));padding:18px;border-radius:14px;margin-bottom:16px}
  .sports-filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px}
  .sport-chip{background:var(--glass);padding:8px 12px;border-radius:999px;cursor:pointer;border:1px solid rgba(255,255,255,0.03)}
  .sport-chip.active{outline:2px solid rgba(0,230,118,0.15)}
  .event-list{display:flex;flex-direction:column;gap:12px}
  .event-card{display:flex;justify-content:space-between;padding:12px;border-radius:10px;background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);border:1px solid rgba(255,255,255,0.03)}
  .teams{display:flex;flex-direction:column;gap:6px}
  .team{display:flex;gap:8px;align-items:center}
  .odds{display:flex;gap:8px;align-items:center}
  .odd{background:rgba(255,255,255,0.03);padding:8px 12px;border-radius:8px;cursor:pointer;min-width:74px;text-align:center;font-weight:700}
  .odd:hover{transform:translateY(-3px);box-shadow:0 8px 20px rgba(2,6,23,0.6)}
  /* bet slip */
  .bet-slip{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);border-radius:12px;padding:16px;min-height:120px;border:1px solid rgba(255,255,255,0.04)}
  .slip-title{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
  .selection{display:flex;justify-content:space-between;gap:10px;padding:8px;border-radius:8px;background:rgba(255,255,255,0.01);margin-bottom:8px}
  .stake{display:flex;gap:8px;align-items:center;margin-top:8px}
  input[type=number]{width:120px;padding:8px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--light)}
  .cta{margin-top:12px}
  .muted{color:var(--muted);font-size:13px}
  footer{max-width:1200px;margin:20px auto;color:var(--muted);text-align:center;padding-bottom:40px}
  /* mobile */
  @media(max-width:900px){
    main{grid-template-columns:1fr; padding:12px}
    .bet-slip{position:fixed;bottom:0;left:0;right:0;border-radius:12px 12px 0 0;z-index:40;padding:16px}
  }
</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="logo" aria-hidden="true"><span>G2</span></div>
    <div>
      <div style="font-weight:700">G2bet</div>
      <div style="font-size:12px;color:var(--muted)">Aposta certa. Jogue com responsabilidade.</div>
    </div>
  </div>
  <nav class="nav" aria-label="main navigation">
    <button class="ghost" onclick="openCasino()">Cassino</button>
    <button class="ghost" onclick="openSports()">Esportes</button>
    <button class="btn" onclick="alert('Simulação: fazer login')">Entrar</button>
  </nav>
</header>

<main>
  <section class="left" aria-labelledby="sports-heading">
    <div class="hero" role="region" aria-label="promoção">
      <strong style="font-size:18px">Bônus de Boas-vindas</strong>
      <div class="muted" style="margin-top:6px">Cadastre-se e ganhe fichas demo para experimentar o cassino e o sportsbook.</div>
    </div>

    <div class="sports-filters" id="filters" role="tablist" aria-label="Esportes">
      <!-- chips -->
    </div>

    <div class="event-list" id="events" aria-live="polite">
      <!-- eventos serão injetados -->
    </div>
  </section>

  <aside class="bet-slip" aria-label="Bet Slip" id="betslip">
    <div class="slip-title">
      <div><strong>Bet Slip</strong></div>
      <div class="muted" id="slip-count">0 seleções</div>
    </div>

    <div id="selections"></div>

    <div class="stake">
      <label for="stake" class="muted">Valor (R$)</label>
      <input type="number" id="stake" min="1" step="1" value="10" />
    </div>

    <div style="display:flex;justify-content:space-between;margin-top:10px">
      <div class="muted">Retorno possível</div>
      <div id="possible" style="font-weight:700">R$ 0,00</div>
    </div>

    <div class="cta">
      <button class="btn" id="place" onclick="placeBet()">Confirmar Aposta (Simulação)</button>
      <div style="margin-top:8px;font-size:12px;color:#ffeb3b">Simulação: Sem transações reais.</div>
    </div>
  </aside>
</main>

<footer>
  © G2bet — Protótipo de interface • Jogue com responsabilidade
</footer>

<script>
/* Dados simulados */
const sports = [
  { id:'fut', name:'Futebol'},
  { id:'basq', name:'Basquete'},
  { id:'ten', name:'Tênis'},
  { id:'esport', name:'e-Sports'},
  { id:'ao', name:'Ao Vivo'}
];

const eventsData = [
  { id:1, sport:'fut', league:'Campeonato BR', teams:['Flamengo','Palmeiras'], starts:'19:00', odds:[1.95,3.40,3.20]},
  { id:2, sport:'fut', league:'LaLiga', teams:['Real Madrid','Barcelona'], starts:'16:30', odds:[2.10,3.30,3.10]},
  { id:3, sport:'basq', league:'NBA', teams:['Lakers','Warriors'], starts:'22:00', odds:[1.60,4.10,2.35]},
  { id:4, sport:'ten', league:'ATP', teams:['N. Djokovic','R. Nadal'], starts:'13:00', odds:[1.80,2.00]},
  { id:5, sport:'esport', league:'LoL', teams:['T1','G2'], starts:'20:00', odds:[1.55,2.60]},
];

/* state */
let selections = [];

/* render filters */
const filtersEl = document.getElementById('filters');
sports.forEach(s=>{
  const btn = document.createElement('button');
  btn.className = 'sport-chip';
  btn.innerText = s.name;
  btn.onclick = () => { document.querySelectorAll('.sport-chip').forEach(n=>n.classList.remove('active')); btn.classList.add('active'); renderEvents(s.id); }
  filtersEl.appendChild(btn);
});
filtersEl.firstChild.classList.add('active');

/* render events */
function renderEvents(sportId='fut'){
  const container = document.getElementById('events');
  container.innerHTML = '';
  const filtered = eventsData.filter(e=>e.sport===sportId);
  filtered.forEach(ev=>{
    const card = document.createElement('div'); card.className='event-card';
    const left = document.createElement('div');
    left.className='teams';
    left.innerHTML = `<div class="muted" style="font-size:12px">${ev.league} • ${ev.starts}</div>
                      <div class="team"><strong>${ev.teams[0]}</strong> <span style="color:var(--muted);margin-left:8px">vs</span> <strong style="margin-left:8px">${ev.teams[1] || ''}</strong></div>`;
    const right = document.createElement('div'); right.className='odds';
    ev.odds.forEach((o,i)=>{
      const oBtn = document.createElement('div');
      oBtn.className='odd';
      oBtn.tabIndex=0;
      oBtn.innerText = (o).toFixed(2);
      oBtn.title = ev.teams[i] || (i===1? 'Empate':'');
      oBtn.onclick = ()=> addSelection({eventId:ev.id, label: (i===0?ev.teams[0]: (i===1 && ev.teams[1]? ev.teams[1] : 'Empate')), odd: o});
      right.appendChild(oBtn);
    });
    card.appendChild(left); card.appendChild(right);
    container.appendChild(card);
  });
}

/* bet slip functions */
function addSelection(sel){
  // avoid duplicates same event & label
  if(selections.some(s=>s.eventId===sel.eventId && s.label===sel.label)) return;
  selections.push(sel);
  renderSlip();
}
function removeSelection(idx){
  selections.splice(idx,1);
  renderSlip();
}
function renderSlip(){
  const selEl = document.getElementById('selections');
  selEl.innerHTML='';
  selections.forEach((s,i)=>{
    const div = document.createElement('div'); div.className='selection';
    div.innerHTML = `<div>
      <div style="font-size:14px">${s.label}</div>
      <div class="muted" style="font-size:12px">Odd ${s.odd.toFixed(2)}</div>
    </div>
    <div style="text-align:right">
      <div><button aria-label="Remover" style="background:transparent;border:none;color:var(--muted);cursor:pointer" onclick="removeSelection(${i})">✕</button></div>
    </div>`;
    selEl.appendChild(div);
  });
  document.getElementById('slip-count').innerText = `${selections.length} seleção${selections.length!==1?'s':''}`;
  calculatePossible();
}
function calculatePossible(){
  const stake = Number(document.getElementById('stake').value) || 0;
  if(selections.length===0){ document.getElementById('possible').innerText = `R$ 0,00`; return; }
  const totalOdd = selections.reduce((acc,s)=> acc * s.odd, 1);
  const payout = stake * totalOdd;
  document.getElementById('possible').innerText = `R$ ${payout.toFixed(2)}`;
}
document.getElementById('stake').addEventListener('input', calculatePossible);

function placeBet(){
  if(selections.length===0){ alert('Adicione ao menos uma seleção.'); return; }
  const stake = Number(document.getElementById('stake').value);
  if(!stake || stake<=0){ alert('Insira um valor válido.'); return; }
  // simulate placing
  alert(`Aposta simulada confirmada!\nSeleções: ${selections.map(s=>s.label).join(', ')}\nValor: R$ ${stake.toFixed(2)}\nRetorno possível: ${document.getElementById('possible').innerText}`);
  // add to history (for demo we just clear)
  selections = [];
  renderSlip();
}

function openCasino(){ alert('Abrir Cassino (modo demo) — funcionalidade do protótipo.'); }
function openSports(){ /* focus sports */ window.scrollTo({top:0,behavior:'smooth'}) }

/* initial render */
renderEvents('fut');
renderSlip();
</script>
</body>
</html>
