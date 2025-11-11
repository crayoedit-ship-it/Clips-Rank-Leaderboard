# Clips-Rank-Leaderboard
Want to see how you´re helping us?😁
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Clips From Everywhere — Leaderboard</title>
<style>
  :root{
    --bg:#ffffff;
    --card:#fafafa;
    --muted:#6b7280;
    --accent:#ef4444;
    --glass: rgba(0,0,0,0.04);
    --shadow: 0 6px 20px rgba(16,24,40,0.06);
    --radius:14px;
  }

  *{box-sizing:border-box}
  body{
    margin:0;
    font-family:Inter, "Poppins", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background:var(--bg);
    color:#111827;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    padding:32px;
    display:flex;
    align-items:flex-start;
    justify-content:center;
  }

  .wrap{
    width:100%;
    max-width:980px;
  }

  header{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:16px;
    margin-bottom:22px;
  }
  .brand{
    display:flex;
    gap:14px;
    align-items:center;
  }
  .logo{
    width:56px;
    height:56px;
    border-radius:12px;
    background:linear-gradient(135deg,var(--accent),#ff7766);
    display:flex;
    align-items:center;
    justify-content:center;
    color:white;
    font-weight:700;
    box-shadow:var(--shadow);
    font-size:18px;
  }
  h1{
    font-size:20px;
    margin:0;
  }
  p.lead{
    margin:4px 0 0 0;
    font-size:13px;
    color:var(--muted);
  }

  .grid{
    display:grid;
    grid-template-columns: 1fr 360px;
    gap:20px;
  }

  /* leaderboard card */
  .card{
    background:var(--card);
    border-radius:var(--radius);
    padding:18px;
    box-shadow:var(--shadow);
    border:1px solid rgba(0,0,0,0.03);
  }

  .controls{
    display:flex;
    gap:8px;
    align-items:center;
    justify-content:flex-end;
    margin-bottom:12px;
  }
  .btn{
    background:#111827;
    color:white;
    padding:8px 12px;
    border-radius:10px;
    font-weight:600;
    text-decoration:none;
    border:none;
    cursor:pointer;
    font-size:13px;
  }
  .btn.ghost{
    background:transparent;
    color:var(--muted);
    border:1px solid rgba(0,0,0,0.06);
  }
  .btn.accent{
    background:var(--accent);
  }

  table{
    width:100%;
    border-collapse:collapse;
    font-size:14px;
  }
  thead th{
    text-align:left;
    color:var(--muted);
    font-weight:600;
    padding:10px 8px;
    font-size:12px;
  }
  tbody td{
    padding:12px 8px;
    border-bottom:1px solid rgba(0,0,0,0.04);
  }

  .rank{
    width:56px;
    font-weight:700;
    color:#374151;
  }
  .usercol{
    display:flex;
    gap:10px;
    align-items:center;
  }
  .avatar{
    width:36px;height:36px;border-radius:8px;background:#111827;color:white;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;
  }
  .small{font-size:12px;color:var(--muted)}

  /* sidebar form */
  aside .card{position:sticky; top:32px;}
  label{display:block;margin:10px 0 6px;font-size:13px;color:#374151}
  input[type="text"], input[type="number"], textarea{
    width:100%;
    padding:10px 12px;
    border-radius:10px;
    border:1px solid rgba(0,0,0,0.06);
    background:transparent;
    color:#111;
    outline:none;
    font-size:14px;
  }
  textarea{min-height:80px;resize:vertical}
  .muted{font-size:12px;color:var(--muted);margin-top:8px}

  .actions{
    display:flex;
    gap:10px;
    margin-top:12px;
  }

  .note{
    margin-top:12px;
    font-size:13px;
    color:var(--muted);
  }

  /* responsive */
  @media (max-width:880px){
    .grid{grid-template-columns:1fr; padding-bottom:60px}
    aside .card{position:relative; top:auto}
  }
</style>
</head>
<body>
<div class="wrap">

  <header>
    <div class="brand">
      <div class="logo">CFE</div>
      <div>
        <h1>Clips From Everywhere</h1>
        <p class="lead">Community Leaderboard — join, score, and climb.</p>
      </div>
    </div>

    <div style="text-align:right">
      <div class="small">Share</div>
      <div style="margin-top:6px">
        <button class="btn ghost" id="exportCsv">Export CSV</button>
        <button class="btn ghost" id="exportJson">Export JSON</button>
      </div>
    </div>
  </header>

  <div class="grid">
    <!-- Leaderboard list -->
    <main>
      <div class="card">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px">
          <div>
            <strong>Top Crew</strong>
            <div class="small">Sorted by points — highest first</div>
          </div>

          <div class="controls">
            <button class="btn ghost" id="refreshBtn">Refresh</button>
            <button class="btn ghost" id="clearBtn">Clear</button>
            <button class="btn accent" id="adminBtn">Admin</button>
          </div>
        </div>

        <table aria-label="Leaderboard">
          <thead>
            <tr>
              <th class="rank">#</th>
              <th>User</th>
              <th>Points</th>
            </tr>
          </thead>
          <tbody id="leaderBody">
            <!-- filled by JS -->
          </tbody>
        </table>

        <div style="margin-top:14px" class="note">Tip: Use Export to save the current leaderboard. You can Import JSON to restore.</div>

        <div style="margin-top:10px;display:flex;gap:8px">
          <input id="importFile" type="file" accept=".json,.csv" style="display:none" />
          <button class="btn ghost" id="importBtn">Import JSON/CSV</button>
          <button class="btn ghost" id="sampleBtn">Load Sample</button>
        </div>
      </div>
    </main>

    <!-- Sidebar: Add / Manage -->
    <aside>
      <div class="card">
        <strong>Add Yourself</strong>
        <div class="small">Add your handle and points (we recommend points = engagement score)</div>

        <form id="addForm" style="margin-top:12px">
          <label for="handle">Handle (eg. @yourname)</label>
          <input id="handle" name="handle" type="text" placeholder="@yourhandle" required />

          <label for="pts">Points</label>
          <input id="pts" name="pts" type="number" placeholder="e.g. 200" required min="0" />

          <label for="note">Short note (optional)</label>
          <textarea id="note" name="note" placeholder="Why should you be featured?"></textarea>

          <div class="actions">
            <button class="btn accent" type="submit">Join Leaderboard</button>
            <button class="btn ghost" type="button" id="quickAdd">Quick +50pts</button>
          </div>

          <div class="muted">Submissions are saved locally. Use Export to save externally.</div>
        </form>

        <hr style="border:none;border-top:1px solid rgba(0,0,0,0.04);margin:16px 0" />

        <strong>Admin Tools</strong>
        <div class="small" style="margin-top:8px">Protect admin area with a simple passcode (local only).</div>

        <label for="adminCode">Set Admin Code</label>
        <input id="adminCode" type="text" placeholder="Set a short code" />

        <div style="display:flex;gap:8px;margin-top:10px">
          <button class="btn" id="setCodeBtn">Save Code</button>
          <button class="btn ghost" id="enterAdminBtn">Enter Admin</button>
        </div>

        <div class="note" id="adminNote">Not in admin mode.</div>
      </div>
    </aside>
  </div>
</div>

<script>
/*
  Simple client-side leaderboard stored in localStorage.
  - Clean minimalist UI
  - Export/import (JSON/CSV)
  - Admin mode (local passcode) to remove entries
  - Meant to be hosted on GitHub Pages or similar
*/

const STORAGE_KEY = 'cfe_leaderboard_v1';
const DEFAULT_SAMPLE = [
  { id: idGen(), handle: '@clipking', points: 540, note: 'Top engager' },
  { id: idGen(), handle: '@trendhunter', points: 480, note: 'Daily sharer' },
  { id: idGen(), handle: '@editszone', points: 420, note: 'Editor pro' },
  { id: idGen(), handle: '@cineverse', points: 360, note: '' },
  { id: idGen(), handle: '@dailyclips', points: 330, note: '' }
];

function idGen(){ return 'id_' + Math.random().toString(36).slice(2,10); }

function loadData(){
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if(!raw) return [];
    return JSON.parse(raw);
  } catch(e){ return []; }
}

function saveData(list){
  localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
  render();
}

function addEntry(entry){
  const list = loadData();
  list.push(entry);
  saveData(list);
}

function removeEntry(id){
  let list = loadData().filter(x => x.id !== id);
  saveData(list);
}

function clearAll(){
  localStorage.removeItem(STORAGE_KEY);
  render();
}

function csvEscape(v){
  if (v == null) return '';
  v = String(v);
  if (v.includes(',') || v.includes('"') || v.includes('\n')) {
    return '"' + v.replace(/"/g, '""') + '"';
  }
  return v;
}

function exportCSV(){
  const list = loadData();
  const header = ['id','handle','points','note'];
  const rows = list.map(r => [r.id, r.handle, r.points, r.note].map(csvEscape).join(','));
  const csv = header.join(',') + '\n' + rows.join('\n');
  downloadFile('leaderboard.csv', csv, 'text/csv');
}

function exportJSON(){
  const list = loadData();
  const json = JSON.stringify(list, null, 2);
  downloadFile('leaderboard.json', json, 'application/json');
}
function downloadFile(filename, content, type){
  const blob = new Blob([content], {type});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = filename;
  document.body.appendChild(a);
  a.click();
  a.remove();
  URL.revokeObjectURL(url);
}

// import JSON or CSV
function handleImportFile(file){
  const reader = new FileReader();
  reader.onload = (e) => {
    const txt = e.target.result;
    // try JSON
    try {
      const parsed = JSON.parse(txt);
      if(Array.isArray(parsed)){
        // ensure items have id
        const normalized = parsed.map(p => ({
          id: p.id || idGen(),
          handle: p.handle || p.username || ('@' + (p.username || 'user')),
          points: Number(p.points || p.score || 0),
          note: p.note || ''
        }));
        saveData(normalized);
        alert('Imported JSON successfully.');
        return;
      }
    } catch(err){}
    // try CSV fallback
    const lines = txt.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
    const header = lines[0].split(',').map(h => h.replace(/(^"|"$)/g,'').trim().toLowerCase());
    const data = [];
    for(let i=1;i<lines.length;i++){
      const cols = parseCsvLine(lines[i]);
      const obj = {};
      header.forEach((h,idx) => obj[h] = cols[idx] || '');
      data.push({
        id: obj.id || idGen(),
        handle: obj.handle || obj.username || ('@' + (obj.username || 'user'+i)),
        points: Number(obj.points || obj.score || 0),
        note: obj.note || ''
      });
    }
    if(data.length) {
      saveData(data);
      alert('Imported CSV successfully.');
    } else {
      alert('Import failed — unknown format.');
    }
  };
  reader.readAsText(file);
}
function parseCsvLine(line){
  // simple CSV parse; supports quoted fields
  const out = [];
  let cur = '';
  let inQuotes = false;
  for(let i=0;i<line.length;i++){
    const ch = line[i];
    if(ch === '"' && line[i+1]==='"'){ cur += '"'; i++; continue; }
    if(ch === '"'){ inQuotes = !inQuotes; continue; }
    if(ch === ',' && !inQuotes){ out.push(cur); cur=''; continue; }
    cur += ch;
  }
  out.push(cur);
  return out;
}

// rendering
function render(){
  const tbody = document.getElementById('leaderBody');
  const list = loadData().slice().sort((a,b) => Number(b.points) - Number(a.points));
  if(!list.length){
    tbody.innerHTML = '<tr><td colspan="3" style="padding:18px;text-align:center;color:var(--muted)">No entries yet — be the first to join!</td></tr>';
    return;
  }
  tbody.innerHTML = list.map((r, idx) => `
    <tr>
      <td class="rank">${idx+1}</td>
      <td>
        <div class="usercol">
          <div class="avatar">${(r.handle||'U').slice(1,3).toUpperCase()}</div>
          <div>
            <div style="font-weight:700">${r.handle}</div>
            <div class="small">${r.note || ''}</div>
          </div>
        </div>
      </td>
      <td style="font-weight:700">${Number(r.points).toLocaleString()}</td>
    </tr>
  `.trim()).join('');
}

// UI bindings
document.getElementById('addForm').addEventListener('submit', (e) => {
  e.preventDefault();
  const handle = document.getElementById('handle').value.trim();
  const pts = Number(document.getElementById('pts').value || 0);
  const note = document.getElementById('note').value.trim();
  if(!handle) { alert('Please enter a handle.'); return; }
  const entry = { id: idGen(), handle, points: pts, note };
  addEntry(entry);
  document.getElementById('addForm').reset();
  alert('Thanks — you were added locally. Share the page so others can join!');
});

document.getElementById('quickAdd').addEventListener('click', () => {
  const handle = prompt('Your handle (eg. @you)');
  if(!handle) return;
  const entry = { id: idGen(), handle, points: 50, note: 'Quick add' };
  addEntry(entry);
  alert('Added +50 pts for ' + handle);
});

document.getElementById('refreshBtn').addEventListener('click', render);
document.getElementById('clearBtn').addEventListener('click', () => {
  if(confirm('Clear all local leaderboard data? This cannot be undone.')) {
    clearAll();
  }
});

document.getElementById('sampleBtn').addEventListener('click', () => {
  if(confirm('Load sample demo entries? This will replace current data.')) {
    saveData(DEFAULT_SAMPLE);
  }
});

document.getElementById('exportCsv').addEventListener('click', exportCSV);
document.getElementById('exportJson').addEventListener('click', exportJSON);

document.getElementById('importBtn').addEventListener('click', () => {
  document.getElementById('importFile').click();
});
document.getElementById('importFile').addEventListener('change', (e) => {
  if(e.target.files && e.target.files[0]) handleImportFile(e.target.files[0]);
  e.target.value = '';
});

// Admin code (local)
let adminCode = localStorage.getItem('cfe_admin_code') || '';
document.getElementById('setCodeBtn').addEventListener('click', () => {
  const val = document.getElementById('adminCode').value.trim();
  if(!val) return alert('Enter a short admin code.');
  localStorage.setItem('cfe_admin_code', val);
  adminCode = val;
  document.getElementById('adminNote').textContent = 'Admin code saved locally.';
});

document.getElementById('enterAdminBtn').addEventListener('click', () => {
  const attempt = prompt('Enter admin code:');
  if(!attempt) return;
  if(attempt === localStorage.getItem('cfe_admin_code')) {
    // enable removal UI
    openAdminPanel();
  } else {
    alert('Wrong code.');
  }
});

function openAdminPanel(){
  const list = loadData();
  const pick = prompt('Admin: type the handle you want to REMOVE (exact, e.g. @user) or type "export" to save JSON');
  if(!pick) return;
  if(pick.toLowerCase() === 'export'){ exportJSON(); return; }
  const target = list.find(x => x.handle.toLowerCase() === pick.toLowerCase());
  if(!target) return alert('User not found');
  if(confirm('Remove ' + target.handle + ' ?')){
    removeEntry(target.id);
    alert('Removed.');
  }
}

// init
if(!localStorage.getItem(STORAGE_KEY)) {
  // create empty default
  saveData([]);
}
render();
</script>
</body>
</html>
