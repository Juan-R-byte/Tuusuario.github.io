# Tuusuario.github.io

<!DOCTYPE html>
<html lang="es" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>shopandes-dashboard</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root, [data-theme="light"] {
      --text-xs: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);
      --text-sm: clamp(0.875rem, 0.8rem + 0.35vw, 1rem);
      --text-base: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
      --text-lg: clamp(1.125rem, 1rem + 0.75vw, 1.5rem);
      --text-xl: clamp(1.5rem, 1.2rem + 1.25vw, 2.25rem);
      --space-1: .25rem; --space-2: .5rem; --space-3: .75rem; --space-4: 1rem; --space-5: 1.25rem; --space-6: 1.5rem; --space-8: 2rem; --space-10: 2.5rem; --space-12: 3rem;
      --color-bg:#f7f6f2; --color-surface:#f9f8f5; --color-surface-2:#fbfbf9; --color-surface-offset:#f3f0ec; --color-border:#d4d1ca;
      --color-text:#28251d; --color-text-muted:#7a7974; --color-text-faint:#bab9b4; --color-primary:#01696f; --color-primary-hover:#0c4e54;
      --color-success:#437a22; --color-error:#a12c7b; --color-orange:#da7101; --shadow-sm:0 1px 2px rgba(40,37,29,.06); --shadow-md:0 10px 28px rgba(40,37,29,.08); --radius-md:.75rem; --radius-lg:1rem; --radius-xl:1.25rem;
    }
    [data-theme="dark"] {
      --color-bg:#171614; --color-surface:#1c1b19; --color-surface-2:#201f1d; --color-surface-offset:#1d1c1a; --color-border:#393836;
      --color-text:#cdccca; --color-text-muted:#9b9a96; --color-text-faint:#5a5957; --color-primary:#4f98a3; --color-primary-hover:#227f8b;
      --color-success:#6daa45; --color-error:#d163a7; --color-orange:#fdab43; --shadow-sm:0 1px 2px rgba(0,0,0,.2); --shadow-md:0 14px 34px rgba(0,0,0,.35);
    }
    *{box-sizing:border-box;margin:0;padding:0}
    html,body{height:100%;overflow:hidden;font-family:'Inter',sans-serif;background:var(--color-bg);color:var(--color-text)}
    body{font-size:var(--text-base);line-height:1.5}
    button,input,select{font:inherit}
    .dashboard{display:grid;grid-template-columns:280px 1fr;grid-template-rows:72px 1fr;height:100dvh}
    .sidebar{grid-row:1/-1;background:var(--color-surface);border-right:1px solid var(--color-border);padding:var(--space-6);overflow-y:auto}
    .header{grid-column:2;display:flex;align-items:center;justify-content:space-between;padding:0 var(--space-6);border-bottom:1px solid var(--color-border);background:color-mix(in oklab, var(--color-surface) 92%, transparent);backdrop-filter:blur(10px);position:sticky;top:0;z-index:20}
    .main{grid-column:2;overflow-y:auto;overscroll-behavior:contain;padding:var(--space-6)}
    .brand{display:flex;gap:var(--space-3);align-items:center;margin-bottom:var(--space-8)}
    .logo{width:42px;height:42px;border-radius:12px;background:linear-gradient(135deg,var(--color-primary),color-mix(in oklab,var(--color-primary) 50%, white));display:grid;place-items:center;color:white;box-shadow:var(--shadow-sm)}
    .brand h1{font-size:var(--text-lg);font-weight:800;line-height:1.1}
    .brand p,.muted{color:var(--color-text-muted);font-size:var(--text-sm)}
    .nav-group{margin-top:var(--space-8)} .nav-group h3{font-size:var(--text-xs);text-transform:uppercase;letter-spacing:.08em;color:var(--color-text-muted);margin-bottom:var(--space-3)}
    .nav-btn{width:100%;text-align:left;padding:.85rem 1rem;border:none;background:transparent;border-radius:12px;color:var(--color-text);display:flex;justify-content:space-between;align-items:center;cursor:pointer}
    .nav-btn.active,.nav-btn:hover{background:var(--color-surface-offset)}
    .toolbar{display:flex;gap:var(--space-3);align-items:center;flex-wrap:wrap}
    .chip,.theme-toggle,.filter{border:1px solid var(--color-border);background:var(--color-surface);color:var(--color-text);border-radius:999px;padding:.7rem 1rem}
    .theme-toggle{cursor:pointer;min-width:44px;min-height:44px}
    .hero{display:grid;grid-template-columns:1.4fr .9fr;gap:var(--space-6);margin-bottom:var(--space-6)}
    .panel{background:var(--color-surface);border:1px solid color-mix(in oklab,var(--color-border) 85%, transparent);border-radius:var(--radius-xl);box-shadow:var(--shadow-sm)}
    .panel-pad{padding:var(--space-6)}
    .hero-card{padding:var(--space-8);position:relative;overflow:hidden;background:linear-gradient(135deg,color-mix(in oklab,var(--color-primary) 10%, var(--color-surface)),var(--color-surface))}
    .hero-card::after{content:"";position:absolute;inset:auto -60px -60px auto;width:220px;height:220px;border-radius:50%;background:color-mix(in oklab,var(--color-primary) 16%, transparent);filter:blur(10px)}
    .eyebrow{font-size:var(--text-xs);text-transform:uppercase;letter-spacing:.08em;color:var(--color-text-muted);margin-bottom:var(--space-3)}
    .hero-card h2{font-size:var(--text-xl);font-weight:800;max-width:16ch;margin-bottom:var(--space-4)}
    .hero-card p{max-width:60ch;color:var(--color-text-muted)}
    .insight-list{display:grid;gap:var(--space-4)}
    .insight{padding:var(--space-4);border-radius:var(--radius-lg);background:var(--color-surface-offset)}
    .insight strong{display:block;font-size:var(--text-sm);margin-bottom:.25rem}
    .kpi-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:var(--space-4);margin-bottom:var(--space-6)}
    .kpi{padding:var(--space-5);position:relative;overflow:hidden}
    .kpi .label{font-size:var(--text-xs);text-transform:uppercase;letter-spacing:.06em;color:var(--color-text-muted);margin-bottom:var(--space-2)}
    .kpi .value{font-size:var(--text-xl);font-weight:800;font-variant-numeric:tabular-nums lining-nums}
    .delta{display:inline-flex;align-items:center;gap:.35rem;margin-top:var(--space-3);font-size:var(--text-sm);font-weight:600}
    .delta.up{color:var(--color-success)} .delta.down{color:var(--color-error)} .delta.warn{color:var(--color-orange)}
    .grid-2{display:grid;grid-template-columns:1.2fr .8fr;gap:var(--space-6);margin-bottom:var(--space-6)}
    .grid-3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:var(--space-6);margin-bottom:var(--space-6)}
    .panel h3{font-size:var(--text-lg);font-weight:700;margin-bottom:var(--space-2)}
    .panel-head{padding:var(--space-6) var(--space-6) 0}
    .panel-head p{color:var(--color-text-muted);font-size:var(--text-sm)}
    .chart-wrap{padding:var(--space-4) var(--space-6) var(--space-6);height:340px}
    .chart-wrap.tall{height:380px}
    .table-wrap{padding:var(--space-4) var(--space-6) var(--space-6);overflow:auto}
    table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums lining-nums}
    th,td{padding:.9rem .7rem;border-bottom:1px solid var(--color-border);text-align:left;font-size:var(--text-sm)}
    th{font-size:var(--text-xs);text-transform:uppercase;letter-spacing:.05em;color:var(--color-text-muted);position:sticky;top:0;background:var(--color-surface)}
    .status{display:inline-flex;padding:.25rem .55rem;border-radius:999px;font-size:var(--text-xs);font-weight:700}
    .status.critical{background:color-mix(in oklab,var(--color-error) 14%, transparent);color:var(--color-error)}
    .status.watch{background:color-mix(in oklab,var(--color-orange) 16%, transparent);color:var(--color-orange)}
    .status.ok{background:color-mix(in oklab,var(--color-success) 14%, transparent);color:var(--color-success)}
    .recommendation{padding:var(--space-5);border-top:1px solid var(--color-border)}
    .recommendation:first-of-type{border-top:none}
    .recommendation h4{font-size:var(--text-base);margin-bottom:var(--space-2)}
    .recommendation p{font-size:var(--text-sm);color:var(--color-text-muted);margin-bottom:var(--space-2)}
    .mini-meta{display:flex;gap:var(--space-3);flex-wrap:wrap;font-size:var(--text-xs);color:var(--color-text-muted)}
    .legend-row{display:flex;gap:var(--space-4);flex-wrap:wrap;padding:0 var(--space-6) var(--space-4)}
    .legend-item{display:flex;align-items:center;gap:.45rem;font-size:var(--text-xs);color:var(--color-text-muted)}
    .dot{width:10px;height:10px;border-radius:50%}
    .section{display:none}.section.active{display:block}
    @media (max-width:1024px){.dashboard{grid-template-columns:86px 1fr}.sidebar .brand p,.sidebar .nav-btn span:last-child,.sidebar .nav-group h3,.sidebar .team-note{display:none}.hero,.grid-2,.grid-3,.kpi-grid{grid-template-columns:1fr}.brand h1{display:none}}
    @media (max-width:768px){html,body{overflow:auto}.dashboard{display:block;height:auto}.sidebar{position:sticky;top:0;z-index:30;display:flex;gap:.5rem;overflow-x:auto;white-space:nowrap;padding:var(--space-4)}.sidebar .brand,.sidebar .nav-group{display:flex;gap:.5rem;align-items:center;margin:0}.nav-btn{width:auto;padding:.7rem .9rem;background:var(--color-surface-offset)}.header{position:sticky;top:72px}.main{padding:var(--space-4)}.chart-wrap,.chart-wrap.tall{height:300px}}
  </style>
</head>
<body>
<div class="dashboard">
  <aside class="sidebar">
    <div class="brand">
      <div class="logo" aria-hidden="true">
        <svg viewBox="0 0 48 48" width="24" height="24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Logo ShopAndes">
          <path d="M10 31L24 10L38 31" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M16 31H32" stroke="currentColor" stroke-width="4" stroke-linecap="round"/>
        </svg>
      </div>
      <div>
        <h1>ShopAndes</h1>
        <p>Dashboard ejecutivo</p>
      </div>
    </div>
    <div class="team-note muted">Caso e-commerce · enero–abril 2026</div>
    <div class="nav-group">
      <h3>Vistas</h3>
      <button class="nav-btn active" data-target="overview"><span>Resumen</span><span>01</span></button>
      <button class="nav-btn" data-target="funnel"><span>Embudo</span><span>02</span></button>
      <button class="nav-btn" data-target="categories"><span>Categorías</span><span>03</span></button>
      <button class="nav-btn" data-target="actions"><span>Acciones</span><span>04</span></button>
    </div>
  </aside>
  <header class="header">
    <div>
      <div class="eyebrow">Caso ShopAndes</div>
      <div style="font-weight:700">Diagnóstico interactivo para pitch ejecutivo</div>
    </div>
    <div class="toolbar">
      <div class="chip">Caída ventas: 23%</div>
      <div class="chip">Abandono carrito: 78%</div>
      <button class="theme-toggle" data-theme-toggle aria-label="Cambiar tema">☾</button>
    </div>
  </header>
  <main class="main">
    <section id="overview" class="section active">
      <div class="hero">
        <article class="panel hero-card">
          <div class="eyebrow">Hallazgo principal</div>
          <h2>La crisis no viene solo del tráfico: el quiebre está en la conversión.</h2>
          <p>El negocio pierde ingresos, clientes recurrentes y eficiencia comercial al mismo tiempo. Las visitas bajan, pero las compras caen mucho más fuerte, y el deterioro se intensifica en las últimas ocho semanas del período.</p>
        </article>
        <article class="panel panel-pad">
          <div class="eyebrow">Lectura ejecutiva</div>
          <div class="insight-list">
            <div class="insight"><strong>Dónde duele más</strong><span>Moda Mujer y Calzado concentran el mayor volumen y el deterioro más visible.</span></div>
            <div class="insight"><strong>Qué se rompió</strong><span>La brecha entre add-to-cart y compra final se abrió semana tras semana.</span></div>
            <div class="insight"><strong>Qué decidir</strong><span>Priorizar checkout, devoluciones y protección de clientes de valor.</span></div>
          </div>
        </article>
      </div>
      <div class="kpi-grid" id="kpis"></div>
      <div class="grid-2">
        <article class="panel">
          <div class="panel-head">
            <h3>Embudo semanal</h3>
            <p>La caída de compras es más pronunciada que la caída de visitas.</p>
          </div>
          <div class="chart-wrap tall"><canvas id="funnelTrend"></canvas></div>
        </article>
        <article class="panel">
          <div class="panel-head">
            <h3>Caída por categoría</h3>
            <p>Comparativo enero vs abril 2026 en ingreso neto.</p>
          </div>
          <div class="chart-wrap"><canvas id="categoryDrop"></canvas></div>
        </article>
      </div>
      <div class="grid-3">
        <article class="panel">
          <div class="panel-head"><h3>Semanas críticas</h3><p>Momento donde se consolida el deterioro.</p></div>
          <div class="table-wrap"><table><thead><tr><th>Semana</th><th>Conversión</th><th>Abandono</th><th>Estado</th></tr></thead><tbody id="criticalWeeks"></tbody></table></div>
        </article>
        <article class="panel">
          <div class="panel-head"><h3>Causa raíz</h3><p>Síntesis cruzando datos cuantitativos y cualitativos.</p></div>
          <div class="recommendation"><h4>Fricción en checkout y app</h4><p>Las compras completadas caen cerca de 50% entre la semana 1 y la 26, mientras abandono sube de 64% a 78%.</p><div class="mini-meta"><span>Tecnología</span><span>Conversión final</span></div></div>
          <div class="recommendation"><h4>Devoluciones en categorías críticas</h4><p>Moda Mujer y Calzado concentran volumen y deterioro; las devoluciones golpean el ingreso neto.</p><div class="mini-meta"><span>Producto + Ops</span><span>Impacto en margen</span></div></div>
          <div class="recommendation"><h4>Email menos efectivo</h4><p>El canal sigue rentable, pero pierde capacidad de cierre y se siente saturado.</p><div class="mini-meta"><span>CRM</span><span>Fatiga de canal</span></div></div>
        </article>
        <article class="panel">
          <div class="panel-head"><h3>Proyección sin intervención</h3><p>Qué pasa si no se corrige el problema.</p></div>
          <div class="recommendation"><h4>Más pérdida de ingresos</h4><p>La tendencia semanal proyecta más presión sobre ventas si la conversión sigue cerca de 2%.</p></div>
          <div class="recommendation"><h4>Mayor churn recurrente</h4><p>La pérdida del 15% de clientes recurrentes puede acelerarse en segmentos de mayor valor.</p></div>
          <div class="recommendation"><h4>CAC y ROAS en deterioro</h4><p>Más inversión con menor cierre empuja al negocio a un loop de ineficiencia.</p></div>
        </article>
      </div>
    </section>

    <section id="funnel" class="section">
      <div class="grid-2">
        <article class="panel">
          <div class="panel-head"><h3>Visitas, carritos y compras</h3><p>Explora cómo se abre la brecha del embudo en 26 semanas.</p></div>
          <div class="legend-row">
            <div class="legend-item"><span class="dot" style="background:#01696f"></span>Visitas</div>
            <div class="legend-item"><span class="dot" style="background:#da7101"></span>Add to cart</div>
            <div class="legend-item"><span class="dot" style="background:#a12c7b"></span>Compra completada</div>
          </div>
          <div class="chart-wrap tall"><canvas id="funnelCombo"></canvas></div>
        </article>
        <article class="panel">
          <div class="panel-head"><h3>Conversión vs abandono</h3><p>La conversión cae mientras el abandono escala de forma sostenida.</p></div>
          <div class="chart-wrap tall"><canvas id="convAbandon"></canvas></div>
        </article>
      </div>
      <article class="panel">
        <div class="panel-head"><h3>Detalle de semanas</h3><p>Ordenado para identificar el punto de quiebre.</p></div>
        <div class="table-wrap"><table><thead><tr><th>Semana</th><th>Visitas</th><th>Add to cart</th><th>Compra</th><th>Conversión</th><th>Abandono</th></tr></thead><tbody id="funnelRows"></tbody></table></div>
      </article>
    </section>

    <section id="categories" class="section">
      <div class="grid-2">
        <article class="panel">
          <div class="panel-head"><h3>Ingreso neto mensual</h3><p>Comparación de categorías entre oct-25 y abr-26.</p></div>
          <div class="chart-wrap tall"><canvas id="monthlyCategories"></canvas></div>
        </article>
        <article class="panel">
          <div class="panel-head"><h3>Participación en la caída</h3><p>Qué categoría explica más del deterioro entre enero y abril 2026.</p></div>
          <div class="chart-wrap"><canvas id="dropShare"></canvas></div>
        </article>
      </div>
      <article class="panel">
        <div class="panel-head"><h3>Lectura por categoría</h3><p>Resumen ejecutivo para defender en exposición.</p></div>
        <div class="table-wrap"><table><thead><tr><th>Categoría</th><th>Ene-26</th><th>Abr-26</th><th>Caída abs.</th><th>Caída %</th><th>Prioridad</th></tr></thead><tbody id="categoryRows"></tbody></table></div>
      </article>
    </section>

    <section id="actions" class="section">
      <div class="grid-3">
        <article class="panel panel-pad">
          <div class="eyebrow">Recomendación 1</div>
          <h3>Reparar checkout y app</h3>
          <p class="muted">Quick win para cortar la fuga final del embudo.</p>
          <div class="delta up">Meta: bajar abandono de 78% a 68%</div>
          <div class="mini-meta" style="margin-top:1rem"><span>Dueño: Tech + CX</span><span>Plazo: 60 días</span></div>
        </article>
        <article class="panel panel-pad">
          <div class="eyebrow">Recomendación 2</div>
          <h3>Corregir fichas y devoluciones</h3>
          <p class="muted">Atacar Calzado y Moda Mujer para recuperar ingreso neto.</p>
          <div class="delta up">Meta: reducir devoluciones en 20%</div>
          <div class="mini-meta" style="margin-top:1rem"><span>Dueño: Producto + Ops</span><span>Plazo: 90 días</span></div>
        </article>
        <article class="panel panel-pad">
          <div class="eyebrow">Recomendación 3</div>
          <h3>Depurar email y cuidar recurrentes</h3>
          <p class="muted">Proteger la base valiosa y evitar fatiga del canal.</p>
          <div class="delta up">Meta: +10% en conversión de CRM</div>
          <div class="mini-meta" style="margin-top:1rem"><span>Dueño: Marketing + CRM</span><span>Plazo: 60 días</span></div>
        </article>
      </div>
      <article class="panel">
        <div class="panel-head"><h3>Matriz de prioridad</h3><p>Balance entre impacto y esfuerzo para decidir qué firmar primero.</p></div>
        <div class="chart-wrap tall"><canvas id="priorityChart"></canvas></div>
      </article>
    </section>
  </main>
</div>
<script>
const dashboardData = {
  monthlyCategories: {
    labels:['Oct-25','Nov-25','Dic-25','Ene-26','Feb-26','Mar-26','Abr-26'],
    categories:{
      'Moda Mujer':[127599351,324652492,323054427,312870840,235528587,227038084,106433697],
      'Moda Hombre':[94508254,241616477,248953663,244558560,194466967,199439330,98924627],
      'Calzado':[93670002,240295214,243046913,224740201,165799445,154820099,71638683],
      'Accesorios':[29893692,76219499,76857255,80428767,68675714,67519613,34013073],
      'Infantil':[24970575,63804209,65747281,64263741,53927070,54111850,26702458]
    }
  },
  funnel: [
    ['S01',54269,7576,1821,3.4,64.3],['S02',49801,7902,1435,2.9,64.3],['S03',49180,8534,1464,3.0,67.3],['S04',55842,7787,1881,3.4,65.3],['S05',52887,7197,1605,3.0,65.3],['S06',53946,8369,1621,3.0,64.5],['S07',49808,7607,1578,3.2,63.5],['S08',48445,7674,1603,3.3,67.6],['S09',50381,7598,1613,3.2,63.5],['S10',50925,7674,1465,2.9,65.9],['S11',50603,8201,1564,3.1,64.0],['S12',52643,7023,1589,3.0,63.9],['S13',49814,7179,1607,3.2,65.8],['S14',47348,6787,1532,3.2,66.0],['S15',45724,7356,1378,3.0,65.9],['S16',45533,5976,1238,2.7,69.4],['S17',47641,7794,1351,2.8,70.2],['S18',43557,6921,1180,2.7,70.5],['S19',45780,7646,1165,2.5,72.6],['S20',46460,7363,1171,2.5,72.2],['S21',48431,6918,1287,2.7,74.2],['S22',46202,7787,1179,2.6,75.2],['S23',44251,6198,913,2.1,76.6],['S24',46205,6899,950,2.1,78.1],['S25',41191,6714,787,1.9,78.4],['S26',42516,6002,912,2.2,78.3]
  ]
};
const colors = { teal:'#01696f', orange:'#da7101', magenta:'#a12c7b', blue:'#006494', gold:'#d19900', green:'#437a22', slate:'#7a7974' };
const themeToggle = document.querySelector('[data-theme-toggle]');
let theme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
document.documentElement.setAttribute('data-theme', theme);
themeToggle.textContent = theme === 'dark' ? '☀' : '☾';
themeToggle.addEventListener('click', () => { theme = theme === 'dark' ? 'light' : 'dark'; document.documentElement.setAttribute('data-theme', theme); themeToggle.textContent = theme === 'dark' ? '☀' : '☾'; renderAllCharts(); });

const formatCOP = n => new Intl.NumberFormat('es-CO',{style:'currency',currency:'COP',maximumFractionDigits:0}).format(n);
const formatNum = n => new Intl.NumberFormat('es-CO').format(n);
const categoryOrder = ['Moda Mujer','Moda Hombre','Calzado','Accesorios','Infantil'];
const jan = categoryOrder.map(c => dashboardData.monthlyCategories.categories[c][3]);
const apr = categoryOrder.map(c => dashboardData.monthlyCategories.categories[c][6]);
const drops = jan.map((v,i)=>v-apr[i]);
const dropPct = jan.map((v,i)=>((apr[i]-v)/v)*100);
const totalJan = jan.reduce((a,b)=>a+b,0);
const totalApr = apr.reduce((a,b)=>a+b,0);
const salesDropPct = ((totalApr-totalJan)/totalJan)*100;
const firstWeek = dashboardData.funnel[0], lastWeek = dashboardData.funnel[dashboardData.funnel.length-1];
const purchasesDropPct = ((lastWeek[3]-firstWeek[3])/firstWeek[3])*100;
const visitsDropPct = ((lastWeek[1]-firstWeek[1])/firstWeek[1])*100;
const abandonmentRise = lastWeek[5]-firstWeek[5];

const kpis = [
  {label:'Ingreso neto ene-26', value:formatCOP(totalJan), delta:'Base de comparación', cls:'warn'},
  {label:'Ingreso neto abr-26', value:formatCOP(totalApr), delta:`${salesDropPct.toFixed(1)}% vs enero`, cls:'down'},
  {label:'Compras completas', value:formatNum(lastWeek[3]), delta:`${purchasesDropPct.toFixed(1)}% vs S01`, cls:'down'},
  {label:'Abandono carrito', value:lastWeek[5].toFixed(1)+'%', delta:`+${abandonmentRise.toFixed(1)} pts`, cls:'warn'}
];

document.getElementById('kpis').innerHTML = kpis.map(k => `<article class="panel kpi"><div class="label">${k.label}</div><div class="value">${k.value}</div><div class="delta ${k.cls}">${k.delta}</div></article>`).join('');

document.getElementById('criticalWeeks').innerHTML = dashboardData.funnel.slice(-6).map(r => `<tr><td>${r[0]}-2026</td><td>${r[4].toFixed(1)}%</td><td>${r[5].toFixed(1)}%</td><td><span class="status ${r[5] >= 76 ? 'critical' : 'watch'}">${r[5] >= 76 ? 'Crítico' : 'Vigilancia'}</span></td></tr>`).join('');

document.getElementById('funnelRows').innerHTML = dashboardData.funnel.map(r => `<tr><td>${r[0]}-2026</td><td>${formatNum(r[1])}</td><td>${formatNum(r[2])}</td><td>${formatNum(r[3])}</td><td>${r[4].toFixed(1)}%</td><td>${r[5].toFixed(1)}%</td></tr>`).join('');

document.getElementById('categoryRows').innerHTML = categoryOrder.map((c,i)=>{
  const priority = i===0 || c==='Calzado' ? 'critical' : (i===1 ? 'watch' : 'ok');
  const label = priority==='critical' ? 'Alta' : priority==='watch' ? 'Media' : 'Control';
  return `<tr><td>${c}</td><td>${formatCOP(jan[i])}</td><td>${formatCOP(apr[i])}</td><td>${formatCOP(drops[i])}</td><td>${dropPct[i].toFixed(1)}%</td><td><span class="status ${priority}">${label}</span></td></tr>`;
}).join('');

let chartRefs = [];
function destroyCharts(){ chartRefs.forEach(c=>c.destroy()); chartRefs=[]; }
function chartDefaults(){ return {
  color:getComputedStyle(document.documentElement).getPropertyValue('--color-text-muted').trim(),
  grid:getComputedStyle(document.documentElement).getPropertyValue('--color-border').trim(),
  text:getComputedStyle(document.documentElement).getPropertyValue('--color-text').trim(),
  surface:getComputedStyle(document.documentElement).getPropertyValue('--color-surface').trim()
}; }
function makeChart(id, config){ const ctx = document.getElementById(id); if(!ctx) return; const chart = new Chart(ctx, config); chartRefs.push(chart); }
function renderAllCharts(){ destroyCharts(); const t=chartDefaults(); Chart.defaults.color=t.color; Chart.defaults.font.family='Inter'; Chart.defaults.plugins.legend.labels.usePointStyle=true; Chart.defaults.plugins.legend.labels.boxWidth=10;
  makeChart('funnelTrend',{type:'line',data:{labels:dashboardData.funnel.map(r=>r[0]),datasets:[{label:'Visitas',data:dashboardData.funnel.map(r=>r[1]),borderColor:colors.teal,backgroundColor:'transparent',tension:.35,borderWidth:3,pointRadius:0},{label:'Compras',data:dashboardData.funnel.map(r=>r[3]),borderColor:colors.magenta,backgroundColor:'transparent',tension:.35,borderWidth:3,pointRadius:0}]},options:{responsive:true,maintainAspectRatio:false,interaction:{mode:'index',intersect:false},plugins:{legend:{position:'bottom'}},scales:{x:{grid:{display:false}},y:{grid:{color:t.grid}}}}});
  makeChart('categoryDrop',{type:'bar',data:{labels:categoryOrder,datasets:[{label:'Caída abs. ene→abr',data:drops,backgroundColor:[colors.magenta,colors.blue,colors.orange,'#7a7974','#437a22'],borderRadius:8}]},options:{responsive:true,maintainAspectRatio:false,indexAxis:'y',plugins:{legend:{display:false},tooltip:{callbacks:{label:(ctx)=>formatCOP(ctx.raw)}}},scales:{x:{grid:{color:t.grid},ticks:{callback:v=> new Intl.NumberFormat('es-CO',{notation:'compact',maximumFractionDigits:1}).format(v)}},y:{grid:{display:false}}}}});
  makeChart('funnelCombo',{type:'bar',data:{labels:dashboardData.funnel.map(r=>r[0]),datasets:[{type:'line',label:'Visitas',data:dashboardData.funnel.map(r=>r[1]),borderColor:colors.teal,backgroundColor:'transparent',yAxisID:'y',tension:.3,borderWidth:2.5},{type:'bar',label:'Add to cart',data:dashboardData.funnel.map(r=>r[2]),backgroundColor:'rgba(218,113,1,.55)',borderRadius:6,yAxisID:'y1'},{type:'bar',label:'Compra',data:dashboardData.funnel.map(r=>r[3]),backgroundColor:'rgba(161,44,123,.75)',borderRadius:6,yAxisID:'y1'}]},options:{responsive:true,maintainAspectRatio:false,interaction:{mode:'index',intersect:false},plugins:{legend:{position:'bottom'}},scales:{x:{stacked:false,grid:{display:false}},y:{position:'left',grid:{color:t.grid}},y1:{position:'right',grid:{display:false}}}}});
  makeChart('convAbandon',{type:'line',data:{labels:dashboardData.funnel.map(r=>r[0]),datasets:[{label:'Conversión %',data:dashboardData.funnel.map(r=>r[4]),borderColor:colors.teal,backgroundColor:'rgba(1,105,111,.12)',fill:true,tension:.35,borderWidth:3},{label:'Abandono %',data:dashboardData.funnel.map(r=>r[5]),borderColor:colors.orange,backgroundColor:'rgba(218,113,1,.08)',fill:true,tension:.35,borderWidth:3}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:'bottom'}},scales:{x:{grid:{display:false}},y:{grid:{color:t.grid},ticks:{callback:v=>v+'%'}}}}});
  makeChart('monthlyCategories',{type:'line',data:{labels:dashboardData.monthlyCategories.labels,datasets:categoryOrder.map((c,i)=>({label:c,data:dashboardData.monthlyCategories.categories[c],borderColor:[colors.magenta,colors.blue,colors.orange,'#8a8a82',colors.green][i],backgroundColor:'transparent',tension:.3,borderWidth:2.5}))},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:'bottom'}},scales:{x:{grid:{display:false}},y:{grid:{color:t.grid},ticks:{callback:v=> new Intl.NumberFormat('es-CO',{notation:'compact',maximumFractionDigits:1}).format(v)}}}}});
  makeChart('dropShare',{type:'doughnut',data:{labels:categoryOrder,datasets:[{data:drops,backgroundColor:[colors.magenta,colors.blue,colors.orange,'#b7b3ad',colors.green],borderWidth:0}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:'bottom'},tooltip:{callbacks:{label:(ctx)=> `${ctx.label}: ${formatCOP(ctx.raw)}`}}},cutout:'62%'}});
  makeChart('priorityChart',{type:'scatter',data:{datasets:[{label:'Quick win · Checkout',data:[{x:3,y:9}],backgroundColor:colors.teal,pointRadius:12},{label:'Big bet · Devoluciones',data:[{x:7,y:8}],backgroundColor:colors.orange,pointRadius:12},{label:'CRM · Recurrentes',data:[{x:4,y:7}],backgroundColor:colors.magenta,pointRadius:12}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:'bottom'},tooltip:{callbacks:{label:(ctx)=> `${ctx.dataset.label}`}}},scales:{x:{min:0,max:10,title:{display:true,text:'Esfuerzo'},grid:{color:t.grid}},y:{min:0,max:10,title:{display:true,text:'Impacto'},grid:{color:t.grid}}}}});
}
renderAllCharts();

document.querySelectorAll('.nav-btn').forEach(btn=>btn.addEventListener('click',()=>{
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  const target=btn.dataset.target;
  document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
  document.getElementById(target).classList.add('active');
}));
</script>
</body>
</html>

