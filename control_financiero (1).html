<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1, user-scalable=no">
<title>Mis Finanzas</title>
<style>
  :root{
    --bg:#122822;
    --bg-alt:#0d201b;
    --paper:#F4EBD3;
    --paper-2:#EDE0BE;
    --gold:#C79A3E;
    --gold-dim:#8f712c;
    --green:#3F7A5D;
    --green-dim:#2c5843;
    --red:#B0473F;
    --red-dim:#7d332d;
    --ink:#23302A;
    --ink-muted:#6c7a71;
    --cream-text:#F3EEDD;
    --shadow: 0 10px 30px rgba(0,0,0,.35);
  }
  *{box-sizing:border-box; -webkit-tap-highlight-color:transparent;}
  html,body{margin:0;padding:0;}
  body{
    background:
      radial-gradient(ellipse at top, #1a3830 0%, var(--bg) 55%, var(--bg-alt) 100%);
    min-height:100vh;
    font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
    color:var(--cream-text);
    display:flex;
    justify-content:center;
    padding:0;
  }
  .frame{
    width:100%;
    max-width:460px;
    min-height:100vh;
    display:flex;
    flex-direction:column;
    position:relative;
    background:transparent;
  }
  /* ---------- Header ---------- */
  header.topbar{
    padding:26px 20px 14px;
    text-align:left;
  }
  header.topbar .eyebrow{
    font-size:11px;
    letter-spacing:.18em;
    text-transform:uppercase;
    color:var(--gold);
    font-weight:600;
    margin-bottom:4px;
  }
  header.topbar h1{
    font-family:Georgia,'Iowan Old Style','Times New Roman',serif;
    font-size:28px;
    margin:0;
    font-weight:700;
    letter-spacing:.01em;
    color:var(--cream-text);
  }
  /* ---------- Month nav ---------- */
  .month-nav{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 20px 16px;
  }
  .month-nav button{
    background:rgba(255,255,255,.06);
    border:1px solid rgba(255,255,255,.12);
    color:var(--cream-text);
    width:34px;height:34px;
    border-radius:50%;
    font-size:16px;
    cursor:pointer;
    display:flex;align-items:center;justify-content:center;
  }
  .month-nav button:active{background:rgba(255,255,255,.16);}
  .month-nav .label{
    font-family:Georgia,serif;
    font-size:16px;
    font-weight:600;
    text-transform:capitalize;
    letter-spacing:.02em;
  }
  /* ---------- Views ---------- */
  main.view{display:none; padding:0 20px 110px;}
  main.view.active{display:block; animation:fadein .25s ease;}
  @keyframes fadein{from{opacity:0; transform:translateY(6px);} to{opacity:1; transform:translateY(0);}}

  /* ---------- Receipt card (signature element) ---------- */
  .receipt{
    background:var(--paper);
    color:var(--ink);
    border-radius:10px 10px 0 0;
    padding:22px 22px 26px;
    box-shadow:var(--shadow);
    position:relative;
    font-family:'SFMono-Regular',ui-monospace,'Courier New',monospace;
  }
  .receipt-perf{
    height:14px;
    background:
      radial-gradient(circle at 8px 0, transparent 7px, var(--paper) 7.5px) repeat-x;
    background-size:16px 14px;
    margin-top:-1px;
    position:relative;
  }
  .receipt-perf::after{
    content:"";
    position:absolute; inset:0;
    background:
      radial-gradient(circle at 8px 14px, transparent 7px, var(--bg) 7.5px) repeat-x;
    background-size:16px 14px;
    opacity:0; /* purely structural spacer */
  }
  .receipt .r-title{
    font-family:Georgia,serif;
    font-size:13px;
    letter-spacing:.14em;
    text-transform:uppercase;
    color:var(--ink-muted);
    text-align:center;
    margin-bottom:14px;
    border-bottom:1px dashed rgba(35,48,42,.3);
    padding-bottom:10px;
  }
  .r-line{
    display:flex; justify-content:space-between;
    font-size:13.5px;
    padding:4px 0;
    color:var(--ink);
  }
  .r-line.muted{color:var(--ink-muted); font-size:12px;}
  .r-line .amt{font-weight:700;}
  .r-total{
    display:flex; justify-content:space-between;
    align-items:baseline;
    border-top:1px dashed rgba(35,48,42,.35);
    margin-top:10px;
    padding-top:12px;
  }
  .r-total .lbl{
    font-family:Georgia,serif;
    font-size:13px;
    letter-spacing:.08em;
    text-transform:uppercase;
    color:var(--ink-muted);
  }
  .r-total .val{
    font-size:26px;
    font-weight:800;
    letter-spacing:-.01em;
  }
  .val.pos{color:var(--green-dim);}
  .val.neg{color:var(--red-dim);}
  .delta{
    font-size:11px;
    font-weight:700;
    padding:2px 7px;
    border-radius:20px;
    margin-left:6px;
  }
  .delta.up{background:rgba(63,122,93,.15); color:var(--green-dim);}
  .delta.down{background:rgba(176,71,63,.15); color:var(--red-dim);}

  /* ---------- Stat chips ---------- */
  .chip-row{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:10px;
    margin-top:16px;
  }
  .chip{
    background:rgba(255,255,255,.05);
    border:1px solid rgba(255,255,255,.09);
    border-radius:12px;
    padding:12px 10px;
    text-align:left;
  }
  .chip .clabel{
    font-size:10px;
    text-transform:uppercase;
    letter-spacing:.06em;
    color:var(--cream-text);
    opacity:.6;
    margin-bottom:6px;
    display:block;
  }
  .chip .cval{
    font-family:ui-monospace,'SFMono-Regular','Courier New',monospace;
    font-size:15px;
    font-weight:700;
    color:var(--cream-text);
  }

  /* ---------- Section headers ---------- */
  .section-head{
    display:flex;
    justify-content:space-between;
    align-items:baseline;
    margin:26px 0 12px;
  }
  .section-head h2{
    font-family:Georgia,serif;
    font-size:15px;
    letter-spacing:.05em;
    text-transform:uppercase;
    color:var(--gold);
    margin:0;
    font-weight:700;
  }
  .section-head .sub{font-size:11px;color:var(--cream-text);opacity:.55;}

  /* ---------- Category bars ---------- */
  .cat-row{margin-bottom:12px;}
  .cat-row .cat-top{
    display:flex; justify-content:space-between;
    font-size:13px; margin-bottom:5px;
  }
  .cat-row .cat-name{color:var(--cream-text); opacity:.9;}
  .cat-row .cat-amt{font-family:ui-monospace,monospace; color:var(--cream-text); font-weight:600;}
  .bar-track{height:7px; border-radius:6px; background:rgba(255,255,255,.08); overflow:hidden;}
  .bar-fill{height:100%; border-radius:6px; background:linear-gradient(90deg,var(--gold),#e0bb63);}
  .bar-fill.gasto{background:linear-gradient(90deg,var(--red),#d1685f);}
  .empty-note{
    color:var(--cream-text); opacity:.5; font-size:13px;
    padding:20px 0; text-align:center;
  }

  /* ---------- Insight card ---------- */
  .insight{
    margin-top:22px;
    background:rgba(199,154,62,.1);
    border:1px solid rgba(199,154,62,.3);
    border-radius:12px;
    padding:14px 16px;
    font-size:13px;
    line-height:1.5;
    color:var(--cream-text);
  }
  .insight b{color:var(--gold);}
  .insight.warn{background:rgba(176,71,63,.12); border-color:rgba(176,71,63,.35);}
  .insight.warn b{color:#e08a83;}

  /* ---------- Form ---------- */
  .field{margin-bottom:16px;}
  .field label{
    display:block; font-size:12px; text-transform:uppercase; letter-spacing:.06em;
    color:var(--gold); margin-bottom:7px; font-weight:600;
  }
  .toggle-group{display:flex; gap:8px;}
  .toggle-btn{
    flex:1; padding:12px; border-radius:10px; text-align:center;
    border:1.5px solid rgba(255,255,255,.14); background:rgba(255,255,255,.04);
    color:var(--cream-text); font-weight:700; font-size:14px; cursor:pointer;
  }
  .toggle-btn.active.ingreso{background:var(--green); border-color:var(--green); color:#fff;}
  .toggle-btn.active.gasto{background:var(--red); border-color:var(--red); color:#fff;}

  select, input[type=text], input[type=number], input[type=date]{
    width:100%; padding:13px 14px; border-radius:10px;
    border:1.5px solid rgba(255,255,255,.14);
    background:rgba(255,255,255,.05); color:var(--cream-text);
    font-size:15px; font-family:inherit;
  }
  select{appearance:none; -webkit-appearance:none;
    background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='14' height='9'><path d='M1 1l6 6 6-6' stroke='%23C79A3E' stroke-width='2' fill='none'/></svg>");
    background-repeat:no-repeat; background-position:right 14px center;
  }
  select option{background:#1a332c; color:var(--cream-text);}
  input::placeholder{color:rgba(243,238,221,.4);}
  input:focus, select:focus{outline:none; border-color:var(--gold);}
  .amount-input-wrap{position:relative;}
  .amount-input-wrap .q-prefix{
    position:absolute; left:14px; top:50%; transform:translateY(-50%);
    color:var(--gold); font-weight:700; font-size:15px; pointer-events:none;
  }
  .amount-input-wrap input{padding-left:32px;}

  .btn-primary{
    width:100%; padding:15px; border-radius:12px; border:none;
    background:var(--gold); color:#1c1508; font-weight:800; font-size:15px;
    letter-spacing:.02em; cursor:pointer; margin-top:6px;
  }
  .btn-primary:active{background:var(--gold-dim);}
  .form-msg{
    text-align:center; font-size:13px; color:var(--green); margin-top:10px; height:16px;
  }

  /* ---------- Historial list ---------- */
  .day-group{margin-bottom:18px;}
  .day-label{
    font-size:11px; text-transform:uppercase; letter-spacing:.08em;
    color:var(--cream-text); opacity:.5; margin-bottom:8px;
  }
  .tx-item{
    display:flex; align-items:center; gap:12px;
    background:rgba(255,255,255,.045);
    border:1px solid rgba(255,255,255,.08);
    border-radius:12px; padding:12px 14px; margin-bottom:8px;
  }
  .tx-dot{width:8px;height:8px;border-radius:50%; flex-shrink:0;}
  .tx-dot.ingreso{background:var(--green);}
  .tx-dot.gasto{background:var(--red);}
  .tx-info{flex:1; min-width:0;}
  .tx-cat{font-size:13.5px; font-weight:600; color:var(--cream-text);}
  .tx-desc{font-size:12px; color:var(--cream-text); opacity:.55; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;}
  .tx-amt{font-family:ui-monospace,monospace; font-weight:700; font-size:14px; white-space:nowrap;}
  .tx-amt.ingreso{color:#7fc9a0;}
  .tx-amt.gasto{color:#e0847c;}
  .tx-del{
    background:none; border:none; color:rgba(243,238,221,.35);
    font-size:16px; padding:4px 2px; cursor:pointer; line-height:1;
  }
  .tx-del:active{color:#e0847c;}

  /* ---------- Bottom nav ---------- */
  nav.bottom-nav{
    position:fixed; bottom:0; left:50%; transform:translateX(-50%);
    width:100%; max-width:460px;
    background:rgba(13,32,27,.92);
    backdrop-filter:blur(10px);
    border-top:1px solid rgba(255,255,255,.08);
    display:flex; padding:10px 14px calc(10px + env(safe-area-inset-bottom));
    z-index:20;
  }
  nav.bottom-nav button{
    flex:1; background:none; border:none; color:var(--cream-text);
    opacity:.5; display:flex; flex-direction:column; align-items:center; gap:4px;
    font-size:10.5px; padding:6px 0; cursor:pointer; font-family:inherit;
    letter-spacing:.02em;
  }
  nav.bottom-nav button.active{opacity:1; color:var(--gold);}
  nav.bottom-nav svg{width:20px;height:20px;}

  .loading-screen{
    display:flex; align-items:center; justify-content:center; min-height:100vh;
    color:var(--cream-text); opacity:.6; font-size:14px; width:100%;
  }
  .reset-link{
    text-align:center; margin-top:30px; font-size:11.5px;
    color:rgba(243,238,221,.35); text-decoration:underline; cursor:pointer;
  }
</style>
</head>
<body>
<div class="frame" id="frame">
  <div class="loading-screen" id="loading">Cargando tus datos…</div>
</div>

<script>
(function(){
  "use strict";

  var INCOME_CATS = ["Salario (trabajo nuevo)", "Ganancias del negocio (mi parte)", "Otro ingreso"];
  var EXPENSE_CATS = ["Comida", "Transporte", "Vivienda", "Servicios (luz, agua, internet)", "Salud", "Entretenimiento", "Educación", "Otro gasto"];
  var STORAGE_KEY = "transactions";
  var MONTHS = ["enero","febrero","marzo","abril","mayo","junio","julio","agosto","septiembre","octubre","noviembre","diciembre"];
  var DAY_MONTHS_SHORT = ["ene","feb","mar","abr","may","jun","jul","ago","sep","oct","nov","dic"];

  var state = {
    transactions: [],
    currentMonth: null, // "YYYY-MM"
    tab: "resumen",
    formType: "ingreso",
    loaded: false
  };

  function pad(n){ return n < 10 ? "0"+n : ""+n; }
  function todayISO(){ var d = new Date(); return d.getFullYear()+"-"+pad(d.getMonth()+1)+"-"+pad(d.getDate()); }
  function monthKeyOf(dateStr){ return dateStr.slice(0,7); }
  function fmtQ(n){
    var neg = n < 0; n = Math.abs(n);
    var s = n.toLocaleString('es-GT', {minimumFractionDigits:2, maximumFractionDigits:2});
    return (neg? "-":"") + "Q" + s;
  }
  function uid(){ return Date.now().toString(36) + Math.random().toString(36).slice(2,7); }

  function shiftMonth(key, delta){
    var y = parseInt(key.slice(0,4),10), m = parseInt(key.slice(5,7),10);
    m += delta;
    while(m > 12){ m -= 12; y++; }
    while(m < 1){ m += 12; y--; }
    return y+"-"+pad(m);
  }
  function monthLabel(key){
    var y = key.slice(0,4), m = parseInt(key.slice(5,7),10);
    return MONTHS[m-1] + " " + y;
  }

  // ---------- Storage (localStorage: works standalone in any browser, incl. Safari) ----------
  async function loadData(){
    try{
      var raw = window.localStorage.getItem(STORAGE_KEY);
      state.transactions = raw ? JSON.parse(raw) : [];
    }catch(e){
      state.transactions = [];
    }
  }
  async function saveData(){
    try{
      window.localStorage.setItem(STORAGE_KEY, JSON.stringify(state.transactions));
      return true;
    }catch(e){
      console.error("Error guardando:", e);
      return false;
    }
  }

  // ---------- Data helpers ----------
  function txForMonth(key){
    return state.transactions.filter(function(t){ return monthKeyOf(t.date) === key; });
  }
  function sumBy(list, type, cat){
    return list.filter(function(t){
      return t.type === type && (cat === undefined || t.category === cat);
    }).reduce(function(a,t){ return a + t.amount; }, 0);
  }

  // ---------- Render: shell ----------
  function renderShell(){
    var frame = document.getElementById('frame');
    frame.innerHTML =
      '<header class="topbar">' +
        '<div class="eyebrow">Control personal</div>' +
        '<h1>Mis Finanzas</h1>' +
      '</header>' +
      '<div class="month-nav" id="monthNav"></div>' +
      '<main class="view" id="view-resumen"></main>' +
      '<main class="view" id="view-registrar"></main>' +
      '<main class="view" id="view-historial"></main>' +
      '<nav class="bottom-nav" id="bottomNav"></nav>';
    renderBottomNav();
    renderMonthNav();
    renderAll();
  }

  function renderBottomNav(){
    var icons = {
      resumen: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="12" width="4" height="8" rx="1"/><rect x="10" y="7" width="4" height="13" rx="1"/><rect x="17" y="3" width="4" height="17" rx="1"/></svg>',
      registrar: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v8M8 12h8"/></svg>',
      historial: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 6h16M4 12h16M4 18h10"/></svg>'
    };
    var labels = { resumen:"Resumen", registrar:"Registrar", historial:"Historial" };
    var nav = document.getElementById('bottomNav');
    nav.innerHTML = "";
    ["resumen","registrar","historial"].forEach(function(key){
      var btn = document.createElement('button');
      btn.className = (state.tab === key ? "active" : "");
      btn.innerHTML = icons[key] + "<span>" + labels[key] + "</span>";
      btn.addEventListener('click', function(){ switchTab(key); });
      nav.appendChild(btn);
    });
  }

  function switchTab(tab){
    state.tab = tab;
    document.querySelectorAll('.view').forEach(function(v){ v.classList.remove('active'); });
    document.getElementById('view-'+tab).classList.add('active');
    document.getElementById('monthNav').style.display = (tab === 'registrar') ? 'none' : 'flex';
    renderBottomNav();
    if(tab === 'resumen') renderResumen();
    if(tab === 'registrar') renderForm();
    if(tab === 'historial') renderHistorial();
  }

  function renderMonthNav(){
    var nav = document.getElementById('monthNav');
    nav.innerHTML =
      '<button id="prevMonth">&#8249;</button>' +
      '<div class="label" id="monthLabel"></div>' +
      '<button id="nextMonth">&#8250;</button>';
    document.getElementById('monthLabel').textContent = monthLabel(state.currentMonth);
    document.getElementById('prevMonth').addEventListener('click', function(){
      state.currentMonth = shiftMonth(state.currentMonth, -1);
      renderMonthNav();
      renderAll();
    });
    document.getElementById('nextMonth').addEventListener('click', function(){
      state.currentMonth = shiftMonth(state.currentMonth, 1);
      renderMonthNav();
      renderAll();
    });
  }

  function renderAll(){
    if(state.tab === 'resumen') renderResumen();
    if(state.tab === 'registrar') renderForm();
    if(state.tab === 'historial') renderHistorial();
  }

  // ---------- Resumen ----------
  function renderResumen(){
    var el = document.getElementById('view-resumen');
    var list = txForMonth(state.currentMonth);
    var prevKey = shiftMonth(state.currentMonth, -1);
    var prevList = txForMonth(prevKey);

    var ingreso = sumBy(list, 'ingreso');
    var gasto = sumBy(list, 'gasto');
    var balance = ingreso - gasto;

    var prevIngreso = sumBy(prevList, 'ingreso');
    var prevGasto = sumBy(prevList, 'gasto');

    var salario = sumBy(list, 'ingreso', INCOME_CATS[0]);
    var negocio = sumBy(list, 'ingreso', INCOME_CATS[1]);
    var otroIngreso = sumBy(list, 'ingreso', INCOME_CATS[2]);

    function deltaHTML(curr, prev){
      if(prev === 0){ return curr > 0 ? '<span class="delta up">nuevo</span>' : ''; }
      var pct = ((curr - prev) / prev) * 100;
      var up = pct >= 0;
      return '<span class="delta '+(up?'up':'down')+'">'+(up?'&#8593;':'&#8595;')+' '+Math.abs(pct).toFixed(0)+'%</span>';
    }

    var html = '';
    html += '<div class="receipt">';
    html += '<div class="r-title">Recibo del mes &middot; ' + monthLabel(state.currentMonth) + '</div>';
    html += '<div class="r-line"><span>Total ingresos</span><span class="amt">' + fmtQ(ingreso) + '</span></div>';
    html += '<div class="r-line"><span>Total gastos</span><span class="amt">-' + fmtQ(gasto) + '</span></div>';
    html += '<div class="r-total"><span class="lbl">Balance neto ' + deltaHTML(balance, prevIngreso-prevGasto) + '</span>';
    html += '<span class="val ' + (balance>=0?'pos':'neg') + '">' + fmtQ(balance) + '</span></div>';
    html += '</div><div class="receipt-perf"></div>';

    html += '<div class="chip-row">';
    html += '<div class="chip"><span class="clabel">Salario</span><span class="cval">' + fmtQ(salario) + '</span></div>';
    html += '<div class="chip"><span class="clabel">Negocio</span><span class="cval">' + fmtQ(negocio) + '</span></div>';
    html += '<div class="chip"><span class="clabel">Otro</span><span class="cval">' + fmtQ(otroIngreso) + '</span></div>';
    html += '</div>';

    // Gastos por categoría
    html += '<div class="section-head"><h2>Gastos por categoría</h2><span class="sub">' + monthLabel(state.currentMonth) + '</span></div>';
    var gastoCats = EXPENSE_CATS.map(function(c){ return {cat:c, amt: sumBy(list,'gasto',c)}; })
      .filter(function(x){ return x.amt > 0; })
      .sort(function(a,b){ return b.amt - a.amt; });
    if(gastoCats.length === 0){
      html += '<div class="empty-note">Sin gastos registrados este mes.</div>';
    }else{
      var maxAmt = gastoCats[0].amt;
      gastoCats.forEach(function(x){
        var pct = Math.round((x.amt / (gasto||1)) * 100);
        var barPct = Math.max(6, Math.round((x.amt / maxAmt) * 100));
        html += '<div class="cat-row">';
        html += '<div class="cat-top"><span class="cat-name">' + x.cat + '</span><span class="cat-amt">' + fmtQ(x.amt) + ' &middot; ' + pct + '%</span></div>';
        html += '<div class="bar-track"><div class="bar-fill gasto" style="width:'+barPct+'%"></div></div>';
        html += '</div>';
      });
    }

    // Ingresos por categoría
    html += '<div class="section-head"><h2>Ingresos por fuente</h2><span class="sub">' + monthLabel(state.currentMonth) + '</span></div>';
    var incCats = INCOME_CATS.map(function(c){ return {cat:c, amt: sumBy(list,'ingreso',c)}; })
      .filter(function(x){ return x.amt > 0; })
      .sort(function(a,b){ return b.amt - a.amt; });
    if(incCats.length === 0){
      html += '<div class="empty-note">Sin ingresos registrados este mes.</div>';
    }else{
      var maxInc = incCats[0].amt;
      incCats.forEach(function(x){
        var pct = Math.round((x.amt / (ingreso||1)) * 100);
        var barPct = Math.max(6, Math.round((x.amt / maxInc) * 100));
        html += '<div class="cat-row">';
        html += '<div class="cat-top"><span class="cat-name">' + x.cat + '</span><span class="cat-amt">' + fmtQ(x.amt) + ' &middot; ' + pct + '%</span></div>';
        html += '<div class="bar-track"><div class="bar-fill" style="width:'+barPct+'%"></div></div>';
        html += '</div>';
      });
    }

    // Insight
    html += renderInsight(ingreso, gasto, balance, gastoCats);

    html += '<div class="reset-link" id="resetLink">Borrar todos mis datos</div>';

    el.innerHTML = html;
    var resetLink = document.getElementById('resetLink');
    if(resetLink){
      resetLink.addEventListener('click', async function(){
        if(confirm('¿Seguro que quieres borrar todos tus movimientos? Esta acción no se puede deshacer.')){
          state.transactions = [];
          await saveData();
          renderAll();
        }
      });
    }
  }

  function renderInsight(ingreso, gasto, balance, gastoCats){
    var msg, warn = false;
    if(ingreso === 0 && gasto === 0){
      msg = "Todavía no has registrado movimientos este mes. Ve a <b>Registrar</b> para anotar tu primer ingreso o gasto.";
    }else if(gasto > ingreso){
      msg = "Este mes tus gastos superan tus ingresos por <b>" + fmtQ(gasto-ingreso) + "</b>. Revisa qué categoría puedes ajustar antes de que termine el mes.";
      warn = true;
    }else{
      var pct = ingreso > 0 ? Math.round((gasto/ingreso)*100) : 0;
      var top = gastoCats.length ? gastoCats[0] : null;
      msg = "Vas gastando el <b>" + pct + "%</b> de tus ingresos este mes";
      if(top){ msg += ", y <b>" + top.cat + "</b> es tu mayor categoría de gasto (" + fmtQ(top.amt) + ")"; }
      msg += ". Te queda un balance de <b>" + fmtQ(balance) + "</b> si nada cambia.";
      if(pct >= 80){ warn = true; }
    }
    return '<div class="insight ' + (warn?'warn':'') + '">' + msg + '</div>';
  }

  // ---------- Registrar (form) ----------
  function renderForm(){
    var el = document.getElementById('view-registrar');
    var cats = state.formType === 'ingreso' ? INCOME_CATS : EXPENSE_CATS;
    var catOptions = cats.map(function(c){ return '<option value="'+c+'">'+c+'</option>'; }).join('');

    el.innerHTML =
      '<div class="section-head" style="margin-top:24px;"><h2>Nuevo movimiento</h2></div>' +
      '<div class="field">' +
        '<label>Tipo</label>' +
        '<div class="toggle-group">' +
          '<div class="toggle-btn '+(state.formType==='ingreso'?'active ingreso':'')+'" id="btnIngreso">Ingreso</div>' +
          '<div class="toggle-btn '+(state.formType==='gasto'?'active gasto':'')+'" id="btnGasto">Gasto</div>' +
        '</div>' +
      '</div>' +
      '<div class="field">' +
        '<label>' + (state.formType==='ingreso' ? 'Fuente' : 'Categoría') + '</label>' +
        '<select id="fCategoria">' + catOptions + '</select>' +
      '</div>' +
      '<div class="field">' +
        '<label>Monto</label>' +
        '<div class="amount-input-wrap"><span class="q-prefix">Q</span>' +
        '<input type="number" id="fMonto" inputmode="decimal" step="0.01" min="0" placeholder="0.00"></div>' +
      '</div>' +
      '<div class="field">' +
        '<label>Descripción (opcional)</label>' +
        '<input type="text" id="fDesc" placeholder="Ej. pago quincena, compra mercado...">' +
      '</div>' +
      '<div class="field">' +
        '<label>Fecha</label>' +
        '<input type="date" id="fFecha" value="' + todayISO() + '">' +
      '</div>' +
      '<button class="btn-primary" id="btnGuardar">Guardar movimiento</button>' +
      '<div class="form-msg" id="formMsg"></div>';

    document.getElementById('btnIngreso').addEventListener('click', function(){ state.formType='ingreso'; renderForm(); });
    document.getElementById('btnGasto').addEventListener('click', function(){ state.formType='gasto'; renderForm(); });

    document.getElementById('btnGuardar').addEventListener('click', async function(){
      var monto = parseFloat(document.getElementById('fMonto').value);
      var fecha = document.getElementById('fFecha').value || todayISO();
      var categoria = document.getElementById('fCategoria').value;
      var desc = document.getElementById('fDesc').value.trim();
      var msgEl = document.getElementById('formMsg');

      if(!monto || monto <= 0){
        msgEl.style.color = '#e0847c';
        msgEl.textContent = 'Ingresa un monto válido.';
        return;
      }
      var tx = { id: uid(), date: fecha, type: state.formType, category: categoria, description: desc, amount: monto };
      state.transactions.push(tx);
      var ok = await saveData();
      if(ok){
        msgEl.style.color = '#7fc9a0';
        msgEl.textContent = 'Guardado ✓';
        document.getElementById('fMonto').value = '';
        document.getElementById('fDesc').value = '';
        state.currentMonth = monthKeyOf(fecha);
        renderMonthNav();
        setTimeout(function(){ msgEl.textContent=''; }, 1800);
      }else{
        msgEl.style.color = '#e0847c';
        msgEl.textContent = 'No se pudo guardar, intenta de nuevo.';
      }
    });
  }

  // ---------- Historial ----------
  function renderHistorial(){
    var el = document.getElementById('view-historial');
    var list = txForMonth(state.currentMonth).slice().sort(function(a,b){
      return b.date.localeCompare(a.date) || 0;
    });

    if(list.length === 0){
      el.innerHTML = '<div class="section-head" style="margin-top:24px;"><h2>Historial</h2></div><div class="empty-note">No hay movimientos en ' + monthLabel(state.currentMonth) + '.</div>';
      return;
    }

    var groups = {};
    var order = [];
    list.forEach(function(t){
      if(!groups[t.date]){ groups[t.date] = []; order.push(t.date); }
      groups[t.date].push(t);
    });

    var html = '<div class="section-head" style="margin-top:24px;"><h2>Historial</h2><span class="sub">' + monthLabel(state.currentMonth) + '</span></div>';
    order.forEach(function(date){
      var d = new Date(date + 'T00:00:00');
      var label = d.getDate() + ' de ' + MONTHS[d.getMonth()];
      html += '<div class="day-group"><div class="day-label">' + label + '</div>';
      groups[date].forEach(function(t){
        html += '<div class="tx-item">' +
          '<div class="tx-dot ' + t.type + '"></div>' +
          '<div class="tx-info"><div class="tx-cat">' + t.category + '</div>' +
          (t.description ? '<div class="tx-desc">' + t.description + '</div>' : '') + '</div>' +
          '<div class="tx-amt ' + t.type + '">' + (t.type==='gasto'?'-':'+') + fmtQ(t.amount) + '</div>' +
          '<button class="tx-del" data-id="' + t.id + '">&#10005;</button>' +
          '</div>';
      });
      html += '</div>';
    });
    el.innerHTML = html;

    el.querySelectorAll('.tx-del').forEach(function(btn){
      btn.addEventListener('click', async function(){
        var id = btn.getAttribute('data-id');
        state.transactions = state.transactions.filter(function(t){ return t.id !== id; });
        await saveData();
        renderHistorial();
      });
    });
  }

  // ---------- Init ----------
  async function init(){
    state.currentMonth = todayISO().slice(0,7);
    await loadData();
    renderShell();
  }

  init();
})();
</script>
</body>
</html>
