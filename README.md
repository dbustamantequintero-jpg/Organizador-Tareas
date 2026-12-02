<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Michibit · Organizador de tareas</title>
<style>
  :root{
    --bg:#f3f4fb; --card:#ffffff; --text:#1f2337; --muted:#697086;
    --accent:#6c5ce7; --accent-soft:#eceafd; --border:#e4e6ef;
    --danger:#e5484d; --danger-soft:#fdecec;
    --warn:#b7791f;  --warn-soft:#fdf3e0;
    --ok:#2f9e6e;    --ok-soft:#e6f6ee;
    --shadow:0 10px 30px rgba(31,35,55,.08); --radius:16px;
  }
  html[data-theme="dark"]{
    color-scheme:dark;
    --bg:#101320; --card:#181c2a; --text:#e9ebf4; --muted:#a0a6ba;
    --accent:#8b7cf7; --accent-soft:#2a2743; --border:#2a2f42;
    --danger:#ff6b6e; --danger-soft:#3a2226;
    --warn:#f2b558;  --warn-soft:#3a2f1d;
    --ok:#5fd39d;    --ok-soft:#1e3329;
    --shadow:0 10px 30px rgba(0,0,0,.45);
  }
  *{box-sizing:border-box}
  body{
    margin:0; font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
    color:var(--text);
    background:radial-gradient(1200px 400px at 50% -200px, rgba(108,92,231,.18), transparent 60%), var(--bg);
    min-height:100vh;
  }
  .wrap{max-width:640px;margin:0 auto;padding:40px 16px 64px;display:flex;flex-direction:column;gap:16px;}

  /* Encabezado */
  .app-header{display:flex;align-items:center;justify-content:space-between}
  .brand{display:flex;align-items:center;gap:14px}
  .logo{
    width:52px;height:52px;border-radius:16px;font-size:26px;
    background:linear-gradient(135deg,var(--accent),#a29bfe);
    display:grid;place-items:center;box-shadow:0 8px 20px rgba(108,92,231,.35);
  }
  .brand h1{font-size:28px;letter-spacing:-.5px;margin:0}
  .brand h1 span{color:var(--accent)}
  .tagline{margin:2px 0 0;color:var(--muted);font-size:14px}
  .icon-btn{
    border:1px solid var(--border);background:var(--card);color:var(--text);
    width:40px;height:40px;border-radius:12px;cursor:pointer;font-size:16px;
    display:inline-grid;place-items:center;transition:.15s;
  }
  .icon-btn:hover{border-color:var(--accent);transform:translateY(-1px)}

  /* Formulario */
  .card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);box-shadow:var(--shadow);padding:14px}
  #taskForm{display:flex;gap:10px;flex-wrap:wrap}
  #taskForm input[type="text"]{flex:1 1 220px;min-width:0}
  input[type="text"],input[type="date"],input[type="search"],select{
    font:inherit;color:inherit;background:var(--bg);
    border:1px solid var(--border);border-radius:12px;padding:11px 14px;outline:none;transition:.15s;
  }
  input:focus,select:focus{border-color:var(--accent);box-shadow:0 0 0 3px rgba(108,92,231,.15)}
  .btn-primary{
    font:inherit;font-weight:600;color:#fff;background:var(--accent);
    border:none;border-radius:12px;padding:11px 20px;cursor:pointer;transition:.15s;
  }
  .btn-primary:hover{filter:brightness(1.08);transform:translateY(-1px)}

  /* Barra de herramientas */
  .toolbar{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
  #searchInput{flex:1 1 180px;min-width:0}
  .filters{display:flex;background:var(--card);border:1px solid var(--border);border-radius:12px;padding:4px;gap:4px}
  .filter{border:none;background:transparent;color:var(--muted);font:inherit;font-size:14px;padding:7px 12px;border-radius:9px;cursor:pointer;transition:.15s}
  .filter.active{background:var(--accent-soft);color:var(--accent);font-weight:600}
  .btn-ghost{
    font:inherit;font-size:14px;color:var(--muted);background:transparent;
    border:1px dashed var(--border);border-radius:12px;padding:8px 14px;cursor:pointer;transition:.15s;
  }
  .btn-ghost:hover:not(:disabled){color:var(--danger);border-color:var(--danger)}
  .btn-ghost:disabled{opacity:.45;cursor:not-allowed}

  .stats{color:var(--muted);font-size:13px;margin:0 4px -6px}

  /* Lista de tareas */
  .task-list{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:10px}
  .task{
    display:flex;align-items:center;gap:12px;
    background:var(--card);border:1px solid var(--border);border-radius:var(--radius);
    padding:14px 16px;box-shadow:var(--shadow);transition:.15s;
  }
  .task:hover{transform:translateY(-1px)}
  .task .toggle{width:20px;height:20px;accent-color:var(--accent);cursor:pointer;flex-shrink:0}
  .task-body{flex:1;min-width:0;display:flex;flex-direction:column;gap:6px}
  .task-text{font-size:15px;word-break:break-word}
  .task.done{opacity:.65}
  .task.done .task-text{text-decoration:line-through;color:var(--muted)}
  .meta{display:flex;gap:6px;flex-wrap:wrap}
  .badge{font-size:11.5px;font-weight:600;padding:3px 9px;border-radius:999px;letter-spacing:.2px}
  .pr-alta{background:var(--danger-soft);color:var(--danger)}
  .pr-media{background:var(--warn-soft);color:var(--warn)}
  .pr-baja{background:var(--ok-soft);color:var(--ok)}
  .badge.due{background:var(--accent-soft);color:var(--accent)}
  .badge.due.overdue{background:var(--danger-soft);color:var(--danger)}
  .actions{display:flex;gap:6px}
  .task .icon-btn{width:34px;height:34px;border-radius:10px;font-size:14px;background:transparent}
  .task .del:hover{color:var(--danger);border-color:var(--danger)}
  .task.editing{border-color:var(--accent)}
  .edit-input{flex:1;font-size:15px}

  /* Estado vacío */
  .empty{text-align:center;padding:44px 16px;color:var(--muted)}
  .empty[hidden]{display:none}
  .empty-icon{font-size:44px;margin-bottom:8px}
  .empty p{font-size:17px;font-weight:600;color:var(--text);margin:0 0 4px}
  .empty small{font-size:13.5px}

  footer{text-align:center;color:var(--muted);font-size:12.5px;margin-top:8px}
</style>
</head>
<body>
<div class="wrap">

  <header class="app-header">
    <div class="brand">
      <div class="logo">🐱</div>
      <div>
        <h1>michi<span>bit</span></h1>
        <p class="tagline">Organiza tus tareas, una por una</p>
      </div>
    </div>
    <button id="themeBtn" class="icon-btn" title="Cambiar tema">🌙</button>
  </header>

  <section class="card">
    <form id="taskForm" autocomplete="off">
      <input id="taskInput" type="text" placeholder="¿Qué necesitas hacer hoy?" maxlength="120" required>
      <select id="prioritySelect" title="Prioridad">
        <option value="baja">Baja</option>
        <option value="media" selected>Media</option>
        <option value="alta">Alta</option>
      </select>
      <input id="dueInput" type="date" title="Fecha límite (opcional)">
      <button type="submit" class="btn-primary">Agregar</button>
    </form>
  </section>

  <section class="toolbar">
    <input id="searchInput" type="search" placeholder="Buscar tareas…">
    <div class="filters" id="filters">
      <button class="filter active" data-filter="all">Todas</button>
      <button class="filter" data-filter="pending">Pendientes</button>
      <button class="filter" data-filter="done">Completadas</button>
    </div>
    <button id="clearDone" class="btn-ghost">Limpiar completadas</button>
  </section>

  <p id="stats" class="stats"></p>

  <ul id="taskList" class="task-list"></ul>

  <div id="emptyState" class="empty" hidden>
    <div class="empty-icon">🐈</div>
    <p id="emptyTitle"></p>
    <small id="emptyHint"></small>
  </div>

  <footer>michibit · tus tareas se guardan en este navegador</footer>
</div>

<script>
(() => {
  const $ = s => document.querySelector(s);
  const list = $('#taskList'), form = $('#taskForm'), taskInput = $('#taskInput'),
        prioritySelect = $('#prioritySelect'), dueInput = $('#dueInput'),
        searchInput = $('#searchInput'), statsEl = $('#stats'),
        emptyEl = $('#emptyState'), emptyTitle = $('#emptyTitle'), emptyHint = $('#emptyHint'),
        clearDoneBtn = $('#clearDone'), filtersEl = $('#filters'), themeBtn = $('#themeBtn');

  const STORAGE_KEY = 'michibit.tasks.v1', THEME_KEY = 'michibit.theme';
  let tasks = load(), filter = 'all', query = '', editingId = null;

  function load(){ try { const a = JSON.parse(localStorage.getItem(STORAGE_KEY)); return Array.isArray(a) ? a : []; } catch { return []; } }
  function save(){ localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks)); }
  function uid(){ return crypto.randomUUID ? crypto.randomUUID() : Date.now() + '-' + Math.random().toString(36).slice(2,9); }
  function esc(s){ return String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
  function todayStr(){ const d = new Date(); return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`; }
  function fmtDate(iso){ const [y,m,d] = iso.split('-').map(Number); return new Date(y, m-1, d).toLocaleDateString('es', {day:'numeric', month:'short'}); }
  const PRIO_LABEL = {alta:'Alta', media:'Media', baja:'Baja'};
  const PRIO_ORDER = {alta:0, media:1, baja:2};

  // Agregar tarea
  form.addEventListener('submit', e => {
    e.preventDefault();
    const text = taskInput.value.trim();
    if (!text) return;
    tasks.unshift({ id: uid(), text, done: false, priority: prioritySelect.value, due: dueInput.value || null, createdAt: Date.now() });
    taskInput.value = ''; dueInput.value = ''; taskInput.focus();
    save(); render();
  });

  // Búsqueda
  searchInput.addEventListener('input', () => { query = searchInput.value.trim().toLowerCase(); render(); });

  // Filtros
  filtersEl.addEventListener('click', e => {
    const btn = e.target.closest('.filter');
    if (!btn) return;
    filter = btn.dataset.filter;
    filtersEl.querySelectorAll('.filter').forEach(b => b.classList.toggle('active', b === btn));
    render();
  });

  // Limpiar completadas
  clearDoneBtn.addEventListener('click', () => {
    if (!tasks.some(t => t.done)) return;
    tasks = tasks.filter(t => !t.done);
    save(); render();
  });

  // Acciones sobre tareas (delegación de eventos)
  list.addEventListener('click', e => {
    const li = e.target.closest('li.task');
    if (!li) return;
    const id = li.dataset.id;
    if (e.target.closest('.del')) {
      tasks = tasks.filter(t => t.id !== id);
      if (editingId === id) editingId = null;
      save(); render();
    } else if (e.target.closest('.edit')) {
      editingId = id; render();
    } else if (e.target.closest('.save')) {
      const input = li.querySelector('.edit-input');
      saveEdit(id, input ? input.value : '');
    } else if (e.target.closest('.cancel')) {
      editingId = null; render();
    }
  });

  // Marcar completada
  list.addEventListener('change', e => {
    if (!e.target.matches('.toggle')) return;
    const t = tasks.find(x => x.id === e.target.closest('li.task').dataset.id);
    if (t) { t.done = e.target.checked; save(); render(); }
  });

  // Edición con teclado: Enter guarda, Esc cancela
  list.addEventListener('keydown', e => {
    if (!e.target.matches('.edit-input')) return;
    const id = e.target.closest('li.task').dataset.id;
    if (e.key === 'Enter') { e.preventDefault(); saveEdit(id, e.target.value); }
    else if (e.key === 'Escape') { editingId = null; render(); }
  });

  function saveEdit(id, value){
    const t = tasks.find(x => x.id === id);
    const text = value.trim();
    if (t && text) t.text = text;
    editingId = null; save(); render();
  }

  function visibleTasks(){
    const out = tasks.filter(t => {
      if (filter === 'pending' && t.done) return false;
      if (filter === 'done' && !t.done) return false;
      if (query && !t.text.toLowerCase().includes(query)) return false;
      return true;
    });
    out.sort((a, b) => {
      if (a.done !== b.done) return a.done ? 1 : -1;               // pendientes primero
      if (a.due && b.due && a.due !== b.due) return a.due < b.due ? -1 : 1; // por fecha
      if (!!a.due !== !!b.due) return a.due ? -1 : 1;
      if (PRIO_ORDER[a.priority] !== PRIO_ORDER[b.priority]) return PRIO_ORDER[a.priority] - PRIO_ORDER[b.priority];
      return b.createdAt - a.createdAt;
    });
    return out;
  }

  function render(){
    const today = todayStr();
    const items = visibleTasks();

    const pending = tasks.filter(t => !t.done).length;
    const done = tasks.length - pending;
    statsEl.textContent = tasks.length
      ? `${pending} pendiente${pending === 1 ? '' : 's'} · ${done} completada${done === 1 ? '' : 's'}` : '';

    list.innerHTML = items.map(t => {
      if (t.id === editingId) {
        return `
        <li class="task editing" data-id="${t.id}">
          <input class="edit-input" type="text" value="${esc(t.text)}" maxlength="120">
          <div class="actions">
            <button class="icon-btn save" title="Guardar (Enter)">✓</button>
            <button class="icon-btn cancel" title="Cancelar (Esc)">✕</button>
          </div>
        </li>`;
      }
      const overdue = t.due && t.due < today && !t.done;
      const dueBadge = t.due
        ? `<span class="badge due ${overdue ? 'overdue' : ''}">${overdue ? '⚠ Vencida · ' : '📅 '}${fmtDate(t.due)}</span>`
        : '';
      return `
      <li class="task ${t.done ? 'done' : ''}" data-id="${t.id}">
        <input class="toggle" type="checkbox" ${t.done ? 'checked' : ''} aria-label="Marcar como completada">
        <div class="task-body">
          <span class="task-text">${esc(t.text)}</span>
          <div class="meta">
            <span class="badge pr-${t.priority}">${PRIO_LABEL[t.priority] || 'Media'}</span>
            ${dueBadge}
          </div>
        </div>
        <div class="actions">
          <button class="icon-btn edit" title="Editar">✏️</button>
          <button class="icon-btn del" title="Eliminar">🗑️</button>
        </div>
      </li>`;
    }).join('');

    // Estado vacío
    emptyEl.hidden = items.length !== 0;
    if (items.length === 0) {
      if (tasks.length === 0) {
        emptyTitle.textContent = 'No hay tareas por aquí';
        emptyHint.textContent = 'Agrega tu primera tarea con el formulario de arriba.';
      } else {
        emptyTitle.textContent = query ? 'Sin resultados' : 'Nada en esta vista';
        emptyHint.textContent = query ? `No encontramos tareas que coincidan con “${query}”.` : 'Prueba con otro filtro.';
      }
    }

    // Foco automático al editar
    const editingInput = list.querySelector('.edit-input');
    if (editingInput) { editingInput.focus(); editingInput.select(); }

    clearDoneBtn.disabled = !tasks.some(t => t.done);
  }

  // Tema claro / oscuro
  function applyTheme(t){
    document.documentElement.dataset.theme = t;
    themeBtn.textContent = t === 'dark' ? '☀️' : '🌙';
    localStorage.setItem(THEME_KEY, t);
  }
  themeBtn.addEventListener('click', () =>
    applyTheme(document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark'));
  applyTheme(localStorage.getItem(THEME_KEY) || 'light');

  render();
})();
</script>
</body>
</html>
