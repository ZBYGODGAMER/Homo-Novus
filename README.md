<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HOMO NOVUS — Laboratorio de Evolución Intelectual</title>
<link rel="preconnect" href="https://cdnjs.cloudflare.com" crossorigin>
<link rel="preload" as="script" href="https://cdnjs.cloudflare.com/ajax/libs/three.js/0.160.0/three.min.js">
<style>
:root {
  --bg-0: #0a0e13;
  --bg-1: #0f151d;
  --bg-2: #141c26;
  --bg-panel: rgba(18, 25, 34, 0.86);
  --bg-panel-solid: #121922;
  --border: rgba(88, 166, 200, 0.16);
  --border-strong: rgba(56, 189, 248, 0.34);
  --text: #e6eef5;
  --muted: #8b9bb0;
  --dim: #5d6e82;
  --cyan: #38bdf8;
  --teal: #2dd4bf;
  --electric: #60a5fa;
  --ok: #34d399;
  --warn: #fbbf24;
  --err: #f87171;
  --radius: 12px;
  --shadow: 0 12px 32px rgba(0, 0, 0, 0.38);
  --glow-intensity: 1;
}
body[data-intensity="low"] { --glow-intensity: 0.35; }
body[data-intensity="medium"] { --glow-intensity: 1; }
body[data-intensity="high"] { --glow-intensity: 1.5; }
body.no-anim *, body.no-anim *::before, body.no-anim *::after {
  animation-duration: 0.001ms !important;
  transition-duration: 0.001ms !important;
}

* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  background:
    radial-gradient(ellipse at 18% 0%, rgba(56, 189, 248, 0.08), transparent 46%),
    radial-gradient(ellipse at 85% 100%, rgba(45, 212, 191, 0.06), transparent 44%),
    linear-gradient(160deg, var(--bg-0), var(--bg-1) 55%, #0c1219);
  color: var(--text);
  font-family: "Segoe UI", system-ui, -apple-system, Roboto, Arial, sans-serif;
  line-height: 1.5;
  overflow-x: hidden;
}

/* Scrollbar */
::-webkit-scrollbar { width: 8px; height: 8px; }
::-webkit-scrollbar-track { background: var(--bg-0); }
::-webkit-scrollbar-thumb { background: #263547; border-radius: 99px; }
::-webkit-scrollbar-thumb:hover { background: #364b64; }

.app { display: flex; min-height: 100vh; }

/* Sidebar */
.sidebar {
  width: 256px;
  background: rgba(12, 17, 24, 0.94);
  border-right: 1px solid var(--border);
  padding: 24px 14px;
  display: flex;
  flex-direction: column;
  position: sticky;
  top: 0;
  height: 100vh;
  z-index: 30;
  backdrop-filter: blur(12px);
}
.brand { padding: 0 10px 26px; border-bottom: 1px solid var(--border); margin-bottom: 20px; }
.logo {
  display: flex; align-items: center; gap: 10px;
  color: var(--cyan); font-size: 18px; font-weight: 700; letter-spacing: 3px;
}
.logo-mark {
  width: 28px; height: 28px; border-radius: 8px;
  background: linear-gradient(135deg, rgba(56,189,248,.22), rgba(45,212,191,.18));
  border: 1px solid var(--border-strong);
  display: grid; place-items: center;
  box-shadow: 0 0 calc(14px * var(--glow-intensity)) rgba(56,189,248,.2);
}
.logo-subtitle { color: var(--dim); font-size: 10px; letter-spacing: 2px; margin-top: 6px; padding-left: 38px; }
.nav-group-title { color: var(--dim); font-size: 10px; letter-spacing: 2px; padding: 0 12px; margin: 12px 0 8px; }
.nav-button {
  width: 100%; display: flex; align-items: center; gap: 12px;
  padding: 11px 12px; margin-bottom: 4px;
  background: transparent; border: 1px solid transparent; border-radius: 8px;
  color: var(--muted); font: inherit; font-size: 13.5px; font-weight: 500;
  cursor: pointer; text-align: left;
  transition: background .18s, color .18s, border-color .18s;
}
.nav-button:hover { background: rgba(56, 189, 248, 0.06); color: var(--text); }
.nav-button.active {
  background: linear-gradient(90deg, rgba(56, 189, 248, 0.14), rgba(45, 212, 191, 0.06));
  border-color: rgba(56, 189, 248, 0.28);
  color: #bfe9ff;
}
.nav-icon { width: 18px; height: 18px; flex-shrink: 0; opacity: 0.9; }
.nav-badge {
  margin-left: auto; font-size: 10px; font-weight: 700;
  padding: 2px 7px; border-radius: 99px;
  background: rgba(45, 212, 191, 0.14); color: var(--teal);
}
.sidebar-bottom {
  margin-top: auto; padding: 14px 12px 4px; border-top: 1px solid var(--border);
  font-size: 11px; color: var(--dim); line-height: 1.5;
}
.sidebar-rank { color: var(--teal); font-weight: 600; letter-spacing: 1px; font-size: 10px; }

/* Main */
.main { flex: 1; min-width: 0; display: flex; flex-direction: column; }
header {
  height: 66px; padding: 0 32px;
  display: flex; justify-content: space-between; align-items: center; gap: 16px;
  border-bottom: 1px solid var(--border);
  background: rgba(10, 14, 19, 0.72); backdrop-filter: blur(10px);
  position: sticky; top: 0; z-index: 20;
}
.header-left { display: flex; align-items: center; gap: 14px; }
.page-name { font-size: 14px; font-weight: 600; letter-spacing: 0.6px; color: var(--text); }
.header-right { display: flex; align-items: center; gap: 14px; }
.hud-pill {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 6px 12px; border-radius: 99px;
  background: rgba(20, 28, 38, 0.9); border: 1px solid var(--border);
  font-size: 12px; color: var(--muted);
}
.hud-pill strong { color: var(--cyan); font-weight: 700; }
.status-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--ok); box-shadow: 0 0 8px var(--ok); }

.content-wrap { width: 100%; max-width: 1220px; margin: 0 auto; padding: 30px 32px 60px; }
.module-content { display: none; animation: fadeUp .25s ease; }
.module-content.active { display: block; }
@keyframes fadeUp { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

.section-header { margin-bottom: 24px; }
.eyebrow { color: var(--cyan); font-size: 11px; letter-spacing: 2.2px; text-transform: uppercase; font-weight: 600; margin-bottom: 6px; }
h1 { font-size: 28px; font-weight: 600; margin: 0 0 6px; letter-spacing: -0.3px; }
.subtitle { color: var(--muted); font-size: 14px; margin: 0; }

/* Grid & Panels */
.grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px; }
.grid-3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 18px; }
.grid-4 { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; }
.span-2 { grid-column: span 2; }
.panel {
  background: var(--bg-panel);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 22px;
  box-shadow: var(--shadow);
  position: relative;
}
.panel h2 { font-size: 16px; font-weight: 600; margin: 0 0 6px; }
.panel h3 { font-size: 14px; font-weight: 600; margin: 0 0 10px; color: var(--text); }
.panel p { color: var(--muted); font-size: 13.5px; margin: 0 0 12px; }
.tag {
  display: inline-block; font-size: 10px; font-weight: 700; letter-spacing: 1.4px;
  text-transform: uppercase; padding: 4px 9px; border-radius: 5px; margin-bottom: 12px;
  background: rgba(56, 189, 248, 0.12); color: var(--cyan); border: 1px solid rgba(56, 189, 248, 0.22);
}
.tag.teal { background: rgba(45, 212, 191, 0.12); color: var(--teal); border-color: rgba(45, 212, 191, 0.22); }
.tag.ok { background: rgba(52, 211, 153, 0.12); color: var(--ok); border-color: rgba(52, 211, 153, 0.22); }
.tag.warn { background: rgba(251, 191, 36, 0.12); color: var(--warn); border-color: rgba(251, 191, 36, 0.22); }

/* Stat Cards */
.kpi-value { font-size: 28px; font-weight: 700; color: var(--text); letter-spacing: -0.5px; }
.kpi-value.accent { color: var(--cyan); }
.kpi-value.teal { color: var(--teal); }
.kpi-label { font-size: 10.5px; color: var(--dim); letter-spacing: 1.5px; text-transform: uppercase; margin-bottom: 6px; }
.kpi-sub { font-size: 12px; color: var(--muted); margin-top: 6px; }

/* Progress */
.progress-track { height: 7px; border-radius: 99px; background: rgba(255,255,255,0.06); overflow: hidden; margin-top: 10px; }
.progress-fill {
  height: 100%; border-radius: 99px;
  background: linear-gradient(90deg, var(--electric), var(--cyan), var(--teal));
  box-shadow: 0 0 calc(10px * var(--glow-intensity)) rgba(56, 189, 248, 0.45);
  transition: width 0.45s ease;
}

/* Buttons */
.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 8px;
  padding: 10px 16px; border-radius: 8px;
  font: inherit; font-size: 13px; font-weight: 600;
  cursor: pointer; border: 1px solid transparent;
  transition: transform .12s, background .18s, border-color .18s, opacity .18s;
}
.btn:active { transform: translateY(1px); }
.btn:disabled { opacity: 0.45; cursor: not-allowed; }
.btn-primary {
  background: linear-gradient(135deg, var(--cyan), var(--teal));
  color: #071219;
}
.btn-primary:hover:not(:disabled) { filter: brightness(1.08); }
.btn-secondary {
  background: rgba(255,255,255,0.04); color: var(--text); border-color: var(--border-strong);
}
.btn-secondary:hover:not(:disabled) { background: rgba(56, 189, 248, 0.1); }
.btn-danger {
  background: rgba(248, 113, 113, 0.12); color: var(--err); border-color: rgba(248, 113, 113, 0.35);
}
.btn-danger:hover:not(:disabled) { background: rgba(248, 113, 113, 0.22); }
.btn-sm { padding: 7px 12px; font-size: 12px; }
.btn-row { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }

/* Inputs */
.field { margin-bottom: 14px; }
.field label { display: block; font-size: 12px; color: var(--muted); margin-bottom: 6px; font-weight: 500; }
input[type="text"], input[type="number"], select, textarea {
  width: 100%; background: var(--bg-0); color: var(--text);
  border: 1px solid var(--border); border-radius: 8px;
  padding: 10px 12px; font: inherit; font-size: 13.5px;
  transition: border-color .15s;
}
input:focus, select:focus, textarea:focus { outline: none; border-color: var(--cyan); }
textarea { resize: vertical; min-height: 96px; }

/* Training Hub Tabs & Cards */
.tabs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 20px; }
.tab-btn {
  padding: 8px 15px; border-radius: 8px; font: inherit; font-size: 13px; font-weight: 600;
  background: rgba(255,255,255,0.03); color: var(--muted); border: 1px solid var(--border);
  cursor: pointer; transition: all .16s;
}
.tab-btn:hover { color: var(--text); border-color: var(--border-strong); }
.tab-btn.active { background: rgba(56, 189, 248, 0.14); color: var(--cyan); border-color: var(--cyan); }

.activity-card {
  background: var(--bg-2); border: 1px solid var(--border); border-radius: 10px;
  padding: 18px; display: flex; flex-direction: column; gap: 10px;
  transition: border-color .18s, transform .18s;
}
.activity-card:hover { border-color: var(--border-strong); transform: translateY(-2px); }
.activity-card.completed { border-color: rgba(52, 211, 153, 0.35); }
.activity-meta { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.diff-badge { font-size: 10px; letter-spacing: 1px; text-transform: uppercase; font-weight: 700; padding: 3px 8px; border-radius: 4px; }
.diff-easy { background: rgba(52, 211, 153, 0.12); color: var(--ok); }
.diff-med { background: rgba(56, 189, 248, 0.12); color: var(--cyan); }
.diff-hard { background: rgba(251, 191, 36, 0.12); color: var(--warn); }

/* Lists */
.list-stack { display: flex; flex-direction: column; gap: 10px; }
.list-row {
  display: flex; justify-content: space-between; align-items: center; gap: 14px; flex-wrap: wrap;
  padding: 14px 16px; border-radius: 10px;
  background: rgba(10, 14, 19, 0.55); border: 1px solid var(--border);
}
.list-row.done { border-color: rgba(52, 211, 153, 0.32); }
.list-row-title { font-weight: 600; font-size: 14px; color: var(--text); }
.list-row-desc { font-size: 12.5px; color: var(--muted); margin-top: 2px; }

/* Achievements */
.ach-card {
  display: flex; gap: 14px; align-items: flex-start;
  padding: 16px; border-radius: 10px;
  background: rgba(10, 14, 19, 0.5); border: 1px solid var(--border);
  opacity: 0.58; transition: opacity .2s, border-color .2s;
}
.ach-card.unlocked { opacity: 1; border-color: rgba(45, 212, 191, 0.4); background: rgba(45, 212, 191, 0.05); }
.ach-icon {
  width: 40px; height: 40px; flex-shrink: 0; border-radius: 10px;
  display: grid; place-items: center;
  background: rgba(255,255,255,0.04); border: 1px solid var(--border); color: var(--dim);
}
.ach-card.unlocked .ach-icon { color: var(--teal); border-color: rgba(45, 212, 191, 0.45); background: rgba(45, 212, 191, 0.12); }

/* DNA 3D Stage (preserved & styled) */
.dna-stage {
  position: relative; min-height: 360px; height: clamp(360px, 48vh, 490px);
  display: grid; place-items: center; overflow: hidden;
  margin: 14px 0 20px; border: 1px solid var(--border-strong); border-radius: 14px;
  background:
    radial-gradient(ellipse at 50% 50%, rgba(56,189,248,.16), transparent 50%),
    radial-gradient(ellipse at 50% 50%, rgba(45,212,191,.09), transparent 68%),
    linear-gradient(rgba(56,189,248,.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(56,189,248,.04) 1px, transparent 1px),
    linear-gradient(145deg, #0d1520, #090e14);
  background-size: auto, auto, 28px 28px, 28px 28px, auto;
  box-shadow: inset 0 0 70px rgba(0,0,0,.42), 0 12px 38px rgba(0,0,0,.28);
  perspective: 1200px; cursor: grab; touch-action: none;
}
.dna-stage:active, .dna-stage.dragging { cursor: grabbing; }
.dna-canvas-mount { position: absolute; inset: 0; z-index: 1; }
.dna-canvas-mount canvas { display: block; width: 100%; height: 100%; }
.dna-frame-line { position: absolute; z-index: 2; pointer-events: none; left: 7%; right: 7%; height: 1px; background: linear-gradient(90deg, transparent, rgba(56,189,248,.22), transparent); }
.dna-frame-line.top { top: 52px; }
.dna-frame-line.bottom { bottom: 52px; }
.dna-corner { position: absolute; z-index: 2; width: 16px; height: 16px; border-color: rgba(56,189,248,.55); border-style: solid; pointer-events: none; }
.dna-corner.tl { top: 12px; left: 12px; border-width: 1px 0 0 1px; }
.dna-corner.tr { top: 12px; right: 12px; border-width: 1px 1px 0 0; }
.dna-corner.bl { bottom: 12px; left: 12px; border-width: 0 0 1px 1px; }
.dna-corner.br { bottom: 12px; right: 12px; border-width: 0 1px 1px 0; }
.dna-overlay-top { position: absolute; top: 16px; left: 20px; right: 20px; display: flex; justify-content: space-between; align-items: center; color: #7e9ab2; font-size: 9px; letter-spacing: 2px; pointer-events: none; z-index: 4; }
.dna-controls { display: flex; align-items: center; gap: 8px; pointer-events: auto; }
.dna-btn {
  border: 1px solid rgba(56,189,248,.35); background: rgba(12,18,26,.82); color: #bfe9ff;
  border-radius: 6px; padding: 6px 10px; font: inherit; font-size: 9px; letter-spacing: 1px;
  cursor: pointer; backdrop-filter: blur(8px); transition: background .2s, border-color .2s;
}
.dna-btn:hover { background: rgba(56,189,248,.16); border-color: var(--cyan); }
.dna-live { color: var(--teal); display: flex; align-items: center; gap: 6px; }
.dna-live i { display: inline-block; width: 6px; height: 6px; border-radius: 50%; background: var(--teal); box-shadow: 0 0 8px var(--teal); animation: pulse 1.8s infinite; }
@keyframes pulse { 50% { opacity: .35; } }
.dna-readout { position: absolute; left: 20px; top: 50%; transform: translateY(-50%); z-index: 4; pointer-events: none; color: #7890a8; font-size: 9px; letter-spacing: 1.5px; line-height: 2; }
.dna-readout div { display: flex; justify-content: space-between; gap: 14px; min-width: 132px; border-bottom: 1px solid rgba(56,189,248,.1); }
.dna-readout b { color: var(--cyan); font-weight: 600; }
.dna-zoom { position: absolute; right: 20px; top: 50%; transform: translateY(-50%); z-index: 4; display: flex; flex-direction: column; align-items: center; gap: 6px; pointer-events: auto; }
.dna-zoom .dna-btn { width: 32px; height: 32px; padding: 0; display: grid; place-items: center; font-size: 15px; }
.dna-zoom-level { color: #8ca6be; font-size: 9px; letter-spacing: 1px; }
.dna-caption { position: absolute; bottom: 16px; left: 20px; color: #677b90; font-size: 9px; letter-spacing: 1.8px; pointer-events: none; z-index: 3; }
.dna-evolution-hud {
  position: absolute; z-index: 4; bottom: 14px; left: 50%; transform: translateX(-50%);
  width: min(350px, 46%); padding: 9px 12px 10px;
  border: 1px solid rgba(56,189,248,.25); border-radius: 8px;
  background: rgba(10,15,22,.82); backdrop-filter: blur(8px); pointer-events: none;
}
.dna-evolution-head { display: flex; justify-content: space-between; align-items: center; color: #8aa5bd; font-size: 8.5px; letter-spacing: 1.5px; }
.dna-evolution-head strong { color: var(--cyan); font-size: 10.5px; }
.dna-evolution-track { height: 4px; margin-top: 7px; border-radius: 99px; background: rgba(56,189,248,.14); overflow: hidden; }
.dna-evolution-fill { height: 100%; width: 0%; border-radius: 99px; background: linear-gradient(90deg, var(--electric), var(--cyan), var(--teal)); transition: width .5s ease; }
.dna-evolution-foot { display: flex; justify-content: space-between; margin-top: 5px; color: #71879d; font-size: 8.5px; }
.dna-loader {
  position: absolute; inset: 0; z-index: 6; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 12px;
  background: rgba(9, 14, 20, 0.96); color: #8aa5bd; font-size: 9px; letter-spacing: 2px;
  transition: opacity .6s ease, visibility .6s;
}
.dna-loader.done { opacity: 0; visibility: hidden; pointer-events: none; }
.dna-loader-ring { width: 32px; height: 32px; border-radius: 50%; border: 2px solid rgba(56,189,248,.18); border-top-color: var(--cyan); animation: spin 1s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
.dna-loader-bar { width: 170px; height: 2px; background: rgba(56,189,248,.16); overflow: hidden; border-radius: 2px; }
.dna-loader-bar i { display: block; height: 100%; width: 0; background: var(--cyan); transition: width .25s ease; }
.dna-stage:fullscreen { width: 100vw; height: 100vh; min-height: 100vh; margin: 0; border-radius: 0; border: 0; }

/* Modal */
.modal-backdrop {
  position: fixed; inset: 0; z-index: 100;
  background: rgba(5, 9, 14, 0.8); backdrop-filter: blur(6px);
  display: none; place-items: center; padding: 20px;
}
.modal-backdrop.open { display: grid; }
.modal {
  width: 100%; max-width: 680px; max-height: 90vh; overflow-y: auto;
  background: var(--bg-panel-solid); border: 1px solid var(--border-strong);
  border-radius: 14px; padding: 26px; box-shadow: 0 24px 64px rgba(0,0,0,.6);
}
.modal-header { display: flex; justify-content: space-between; align-items: flex-start; gap: 16px; margin-bottom: 18px; }
.modal-close {
  background: rgba(255,255,255,0.05); border: 1px solid var(--border); color: var(--muted);
  width: 34px; height: 34px; border-radius: 8px; cursor: pointer; font-size: 18px; line-height: 1;
}
.modal-close:hover { color: var(--text); border-color: var(--border-strong); }

.option-btn {
  width: 100%; text-align: left; padding: 12px 14px; margin-bottom: 8px;
  border-radius: 8px; border: 1px solid var(--border);
  background: rgba(255,255,255,0.03); color: var(--text);
  font: inherit; font-size: 13.5px; cursor: pointer; transition: all .15s;
}
.option-btn:hover { border-color: var(--cyan); background: rgba(56,189,248,.08); }
.option-btn.selected { border-color: var(--cyan); background: rgba(56,189,248,.16); }
.option-btn.correct { border-color: var(--ok); background: rgba(52,211,153,.14); color: #d1fae5; }
.option-btn.wrong { border-color: var(--err); background: rgba(248,113,113,.14); color: #fee2e2; }

/* Memory Grid */
.mem-grid {
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px;
  max-width: 300px; margin: 18px auto;
}
.mem-cell {
  aspect-ratio: 1; border-radius: 10px;
  background: #172230; border: 1px solid var(--border);
  cursor: pointer; transition: background .15s, box-shadow .15s, transform .1s;
}
.mem-cell:hover { border-color: var(--border-strong); }
.mem-cell.lit {
  background: linear-gradient(135deg, var(--cyan), var(--teal));
  box-shadow: 0 0 22px rgba(56,189,248,.7);
  border-color: #fff;
  transform: scale(0.97);
}
.mem-cell.ok { background: rgba(52,211,153,.4); border-color: var(--ok); }
.mem-cell.err { background: rgba(248,113,113,.4); border-color: var(--err); }

/* Toasts */
.toast-container {
  position: fixed; bottom: 22px; right: 22px; z-index: 200;
  display: flex; flex-direction: column; gap: 10px; max-width: 360px; pointer-events: none;
}
.toast {
  pointer-events: auto;
  background: rgba(15, 22, 32, 0.96); border: 1px solid var(--border-strong);
  border-left: 3px solid var(--cyan); border-radius: 10px;
  padding: 12px 16px; box-shadow: 0 12px 30px rgba(0,0,0,.45);
  font-size: 13px; color: var(--text);
  animation: toastIn .25s ease;
}
.toast.ok { border-left-color: var(--ok); }
.toast.warn { border-left-color: var(--warn); }
.toast.err { border-left-color: var(--err); }
.toast-title { font-weight: 700; font-size: 12px; letter-spacing: 0.6px; color: var(--cyan); margin-bottom: 2px; }
.toast.ok .toast-title { color: var(--ok); }
.toast.warn .toast-title { color: var(--warn); }
.toast.err .toast-title { color: var(--err); }
@keyframes toastIn { from { opacity: 0; transform: translateX(20px); } to { opacity: 1; transform: translateX(0); } }

/* Switch */
.toggle-row {
  display: flex; justify-content: space-between; align-items: center; gap: 16px;
  padding: 14px 0; border-bottom: 1px solid var(--border);
}
.toggle-row:last-child { border-bottom: 0; }
.switch { position: relative; width: 44px; height: 24px; flex-shrink: 0; }
.switch input { opacity: 0; width: 0; height: 0; }
.slider {
  position: absolute; inset: 0; background: #263547; border-radius: 99px; cursor: pointer; transition: .2s;
}
.slider::before {
  content: ""; position: absolute; width: 18px; height: 18px; left: 3px; top: 3px;
  border-radius: 50%; background: #e6eef5; transition: .2s;
}
.switch input:checked + .slider { background: var(--cyan); }
.switch input:checked + .slider::before { transform: translateX(20px); background: #071219; }

.empty-state {
  text-align: center; padding: 34px 20px; color: var(--dim); font-size: 13.5px;
  border: 1px dashed var(--border); border-radius: 10px;
}
.feedback-box {
  margin-top: 14px; padding: 14px; border-radius: 8px;
  border: 1px solid var(--border); background: rgba(255,255,255,0.03); font-size: 13px; line-height: 1.55;
}
.feedback-box.ok { border-color: rgba(52,211,153,.4); background: rgba(52,211,153,.08); }
.feedback-box.err { border-color: rgba(248,113,113,.4); background: rgba(248,113,113,.08); }


/* DNA archive and Knowledge Core research library */
.dna-tier-gallery{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;margin-top:14px}
.dna-tier-card{position:relative;overflow:hidden;border:1px solid var(--border);border-radius:10px;padding:12px;background:linear-gradient(145deg,rgba(56,189,248,.07),rgba(15,22,32,.6));min-height:84px}
.dna-tier-card.unlocked{border-color:rgba(45,212,191,.45);box-shadow:inset 0 0 18px rgba(45,212,191,.04)}
.dna-tier-card.current{border-color:var(--cyan);background:linear-gradient(145deg,rgba(56,189,248,.16),rgba(124,58,237,.09));box-shadow:0 0 18px rgba(56,189,248,.12)}
.dna-tier-card .tier-num{font-size:10px;letter-spacing:1px;color:var(--muted)}.dna-tier-card strong{display:block;font-size:11px;letter-spacing:.5px;margin:6px 0}.dna-tier-card small{color:var(--dim);font-size:10px}
.research-toolbar{display:grid;grid-template-columns:2fr 1fr 1fr;gap:10px;margin-bottom:14px}
.research-input,.research-select{width:100%;background:var(--bg-panel-solid);border:1px solid var(--border-strong);border-radius:9px;color:var(--text);padding:12px;font:inherit;font-size:13px;outline:none}
.research-input:focus,.research-select:focus{border-color:var(--cyan);box-shadow:0 0 0 2px rgba(56,189,248,.12)}
.research-meta{display:flex;justify-content:space-between;gap:12px;color:var(--muted);font-size:12px;margin:12px 2px}
.research-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.research-card{border:1px solid var(--border);background:linear-gradient(145deg,rgba(255,255,255,.035),rgba(10,14,19,.55));border-radius:12px;padding:15px;display:flex;flex-direction:column;gap:8px;min-height:150px;transition:transform .15s,border-color .15s}
.research-card:hover{transform:translateY(-2px);border-color:var(--cyan)}.research-card .research-tag{font-size:10px;color:var(--teal);letter-spacing:1px;text-transform:uppercase}.research-card h3{font-size:14px;margin:0}.research-card p{font-size:12px;color:var(--muted);line-height:1.5;margin:0;flex:1}.research-card button{align-self:flex-start}
.research-detail{margin-top:16px;scroll-margin-top:20px}.research-detail h2{margin:8px 0}.research-detail p{line-height:1.65;color:var(--muted)}.research-detail .concept-list{display:flex;flex-wrap:wrap;gap:7px;margin:10px 0}.concept-chip{border:1px solid var(--border);border-radius:20px;padding:5px 9px;font-size:11px;color:var(--teal)}
@media(max-width:1024px){.dna-tier-gallery{grid-template-columns:repeat(3,minmax(0,1fr))}.research-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:780px){.research-toolbar{grid-template-columns:1fr}.dna-tier-gallery,.research-grid{grid-template-columns:1fr 1fr}}
@media(max-width:480px){.dna-tier-gallery,.research-grid{grid-template-columns:1fr}}

/* Responsive */
@media (max-width: 1024px) {
  .grid-4 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .grid-3 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 780px) {
  .sidebar { width: 70px; padding: 18px 8px; }
  .logo-text, .logo-subtitle, .nav-group-title, .nav-label, .nav-badge, .sidebar-bottom { display: none; }
  .brand { padding: 0 0 18px; display: flex; justify-content: center; }
  .nav-button { justify-content: center; padding: 12px; }
  header { padding: 0 16px; }
  .content-wrap { padding: 20px 16px 50px; }
  .grid-2, .grid-3 { grid-template-columns: 1fr; }
  .span-2 { grid-column: auto; }
  .dna-readout { display: none; }
  .hud-pill.hide-sm { display: none; }
}
@media (max-width: 480px) {
  .grid-4 { grid-template-columns: 1fr; }
  .dna-evolution-hud { width: 64%; }
}
</style>
</head>
<body data-intensity="medium">
<div class="app">
  <!-- SIDEBAR -->
  <aside class="sidebar">
    <div class="brand">
      <div class="logo">
        <span class="logo-mark" aria-hidden="true">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg>
        </span>
        <span class="logo-text">HOMO NOVUS</span>
      </div>
      <div class="logo-subtitle">EVOLUTION LAB</div>
    </div>

    <div class="nav-group-title">SISTEMA</div>
    <button class="nav-button active" data-module="dashboard">
      <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/></svg>
      <span class="nav-label">Command Center</span>
    </button>
    <button class="nav-button" data-module="training">
      <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 3"/></svg>
      <span class="nav-label">Training Hub</span>
    </button>
    <button class="nav-button" data-module="evolution">
      <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M6 3c0 9 12 9 12 18"/><path d="M18 3c0 9-12 9-12 18"/><line x1="8" y1="7" x2="16" y2="7"/><line x1="7" y1="12" x2="17" y2="12"/><line x1="8" y1="17" x2="16" y2="17"/></svg>
      <span class="nav-label">Evolution Core</span>
    </button>
    <button class="nav-button" data-module="research">
      <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="10.5" cy="10.5" r="6.5"/><path d="m16 16 5 5M8 10h5M10.5 7.5v5"/></svg>
      <span class="nav-label">Knowledge Core</span>
    </button>

    <div class="nav-group-title">PROGRESO</div>
    <button class="nav-button" data-module="missions">
      <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 01-2 2H5a2 2 0 01-2-2V5a2 2 0 012-2h11"/></svg>
      <span class="nav-label">Misiones y Logros</span>
      <span class="nav-badge" id="navMissionBadge">0</span>
    </button>
    <button class="nav-button" data-module="stats">
      <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>
      <span class="nav-label">Estadísticas</span>
    </button>
    <button class="nav-button" data-module="settings">
      <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 01-2.83 2.83l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-4 0v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83-2.83l.06-.06a1.65 1.65 0 00.33-1.82 1.65 1.65 0 00-1.51-1H3a2 2 0 010-4h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 012.83-2.83l.06.06a1.65 1.65 0 001.82.33H9a1.65 1.65 0 001-1.51V3a2 2 0 014 0v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 2.83l-.06.06a1.65 1.65 0 00-.33 1.82V9a1.65 1.65 0 001.51 1H21a2 2 0 010 4h-.09a1.65 1.65 0 00-1.51 1z"/></svg>
      <span class="nav-label">Configuración</span>
    </button>

    <div class="sidebar-bottom">
      <div class="sidebar-rank" id="sidebarRank">NOVICE</div>
      <div>HOMO NOVUS v2.0 LOCAL</div>
    </div>
  </aside>

  <!-- MAIN -->
  <div class="main">
    <header>
      <div class="header-left">
        <div class="page-name" id="pageName">Command Center</div>
      </div>
      <div class="header-right">
        <div class="hud-pill hide-sm"><span>RANGO</span><strong id="hdrRank">NOVICE</strong></div>
        <div class="hud-pill"><span>LV.</span><strong id="hdrLevel">01</strong></div>
        <div class="hud-pill"><span>XP</span><strong id="hdrXp">0</strong></div>
        <div class="hud-pill hide-sm"><span class="status-dot"></span><span>ONLINE</span></div>
      </div>
    </header>

    <div class="content-wrap">
      <!-- 1. COMMAND CENTER -->
      <section class="module-content active" id="dashboard">
        <div class="section-header">
          <div class="eyebrow">COMMAND CENTER</div>
          <h1>Tu evolución continúa.</h1>
          <p class="subtitle">Plataforma de entrenamiento intelectual en ciencia, lógica, memoria e ingeniería.</p>
        </div>

        <div class="grid-4" style="margin-bottom:18px;">
          <div class="panel">
            <div class="kpi-label">Nivel Actual</div>
            <div class="kpi-value accent" id="dashLevel">LV. 01</div>
            <div class="kpi-sub" id="dashRank">NOVICE</div>
          </div>
          <div class="panel">
            <div class="kpi-label">Experiencia Total</div>
            <div class="kpi-value" id="dashXp">0 XP</div>
            <div class="kpi-sub" id="dashNextXp">Faltan 150 XP para LV. 02</div>
          </div>
          <div class="panel">
            <div class="kpi-label">Racha Actual</div>
            <div class="kpi-value teal" id="dashStreak">0 días</div>
            <div class="kpi-sub" id="dashBestStreak">Récord: 0 días</div>
          </div>
          <div class="panel">
            <div class="kpi-label">Actividades Completadas</div>
            <div class="kpi-value" id="dashCompleted">0</div>
            <div class="kpi-sub" id="dashAccuracy">Precisión: —</div>
          </div>
        </div>

        <div class="panel" style="margin-bottom:18px;">
          <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;">
            <div>
              <div class="kpi-label">Progreso de Evolución</div>
              <div style="font-size:15px;font-weight:600;" id="dashProgLabel">0 / 150 XP hacia el siguiente nivel</div>
            </div>
            <button class="btn btn-primary btn-sm" onclick="app.navigate('training')">Ir al Training Hub</button>
          </div>
          <div class="progress-track"><div class="progress-fill" id="dashBar" style="width:0%"></div></div>
        </div>

        <div class="grid-2">
          <div class="panel">
            <div class="tag teal">Entrenamiento Recomendado</div>
            <h2 id="recTitle">Cargando recomendación…</h2>
            <p id="recDesc">Inicia tu entrenamiento intelectual para desbloquear XP y evolucionar tu ADN.</p>
            <div class="btn-row">
              <button class="btn btn-primary" id="recBtn">Iniciar ahora</button>
              <button class="btn btn-secondary" onclick="app.navigate('evolution')">Ver ADN 3D</button>
            </div>
          </div>

          <div class="panel">
            <div class="tag">Misiones Diarias</div>
            <div class="list-stack" id="dashMissions"></div>
            <div style="margin-top:12px;">
              <button class="btn btn-secondary btn-sm" onclick="app.navigate('missions')">Ver todas las misiones y logros</button>
            </div>
          </div>
        </div>

        <div class="grid-2" style="margin-top:18px;">
          <div class="panel">
            <div class="tag">Resumen de ADN</div>
            <h2 id="dashDnaTier">BASE GENOME</h2>
            <p id="dashDnaInfo">Nivel evolutivo 01. Cada actividad completada impulsa la transformación cromática y energética de la doble hélice.</p>
            <button class="btn btn-secondary btn-sm" onclick="app.navigate('evolution')">Abrir Evolution Core</button>
          </div>
          <div class="panel">
            <div class="tag ok">Logros Recientes</div>
            <div id="dashRecentAch"></div>
          </div>
        </div>
      </section>

      <!-- 2. TRAINING HUB -->
      <section class="module-content" id="training">
        <div class="section-header">
          <div class="eyebrow">TRAINING HUB</div>
          <h1>Centro de Entrenamiento Intelectual</h1>
          <p class="subtitle">Completa desafíos interactivos para ganar XP real. Cada actividad otorga XP completo una sola vez; puedes repetirla para practicar.</p>
        </div>

        <div class="tabs" id="trainingTabs">
          <button class="tab-btn active" data-cat="science">Science</button>
          <button class="tab-btn" data-cat="logic">Logic</button>
          <button class="tab-btn" data-cat="memory">Memory</button>
          <button class="tab-btn" data-cat="engineering">Engineering</button>
          <button class="tab-btn" data-cat="knowledge">Knowledge</button>
        </div>

        <div id="trainingGrid" class="grid-3"></div>
      </section>

      <!-- 3. EVOLUTION CORE -->
      <section class="module-content" id="evolution">
        <div class="section-header">
          <div class="eyebrow">EVOLUTION CORE</div>
          <h1>Doble Hélice Evolutiva 3D</h1>
          <p class="subtitle">Estructura genética interactiva conectada directamente a tu nivel y XP global.</p>
        </div>

        <div class="panel">
          <div class="dna-stage" id="dnaStage" aria-label="ADN 3D animado e interactivo">
            <div id="dnaCanvasMount" class="dna-canvas-mount"></div>
            <div class="dna-frame-line top"></div>
            <div class="dna-frame-line bottom"></div>
            <span class="dna-corner tl"></span><span class="dna-corner tr"></span>
            <span class="dna-corner bl"></span><span class="dna-corner br"></span>
            <div class="dna-overlay-top">
              <span>GENETIC SEQUENCE // DOUBLE HELIX</span>
              <div class="dna-controls">
                <span class="dna-live"><i></i> LIVE · 3D</span>
                <button type="button" id="dnaPauseBtn" class="dna-btn">PAUSAR</button>
                <button type="button" id="dnaFullscreenBtn" class="dna-btn">FULLSCREEN</button>
              </div>
            </div>
            <div class="dna-readout" aria-hidden="true">
              <div><span>BASE PAIRS</span><b id="dnaBpRead">150</b></div>
              <div><span>GC CONTENT</span><b id="dnaGcRead">--</b></div>
              <div><span>HELIX TURNS</span><b>3.25</b></div>
              <div><span>ROTATION</span><b id="dnaRotRead">000°</b></div>
              <div><span>TIER</span><b id="dnaTierRead">01</b></div>
            </div>
            <div class="dna-zoom">
              <button type="button" id="dnaZoomIn" class="dna-btn" title="Acercar">+</button>
              <span class="dna-zoom-level" id="dnaZoomLevel">100%</span>
              <button type="button" id="dnaZoomOut" class="dna-btn" title="Alejar">−</button>
              <button type="button" id="dnaZoomReset" class="dna-btn" title="Restablecer">⟲</button>
            </div>
            <div class="dna-caption" id="dnaCaption">DRAG TO ROTATE · WHEEL TO ZOOM IN FULLSCREEN</div>
            <div class="dna-evolution-hud">
              <div class="dna-evolution-head"><span>DNA EVOLUTION</span><strong id="dnaEvolutionLevel">LV. 01</strong></div>
              <div class="dna-evolution-track"><div class="dna-evolution-fill" id="dnaEvolutionFill"></div></div>
              <div class="dna-evolution-foot"><span id="dnaEvolutionXp">0 XP · BASE GENOME</span><span id="dnaEvolutionPct">0% TO NEXT</span></div>
            </div>
            <div class="dna-loader" id="dnaLoader">
              <div class="dna-loader-ring"></div>
              <div id="dnaLoaderText">PREPARANDO SECUENCIA GENÉTICA</div>
              <div class="dna-loader-bar"><i id="dnaLoaderBar"></i></div>
            </div>
          </div>

          <div class="grid-3">
            <div class="panel" style="padding:16px;background:rgba(10,14,19,.5);">
              <div class="kpi-label">Estado Evolutivo</div>
              <div class="kpi-value accent" id="evoStateName">BASE GENOME</div>
              <div class="kpi-sub">Cambia cada 3 niveles</div>
            </div>
            <div class="panel" style="padding:16px;background:rgba(10,14,19,.5);">
              <div class="kpi-label">XP Evolutivo Total</div>
              <div class="kpi-value" id="evoTotalXp">0 XP</div>
              <div class="kpi-sub" id="evoToNext">150 XP para siguiente nivel</div>
            </div>
            <div class="panel" style="padding:16px;background:rgba(10,14,19,.5);">
              <div class="kpi-label">Rango Actual</div>
              <div class="kpi-value teal" id="evoRank">NOVICE</div>
              <div class="kpi-sub" id="evoRankNext">Siguiente: INITIATE</div>
            </div>
          </div>
        </div>

        <div class="panel" style="margin-top:18px;">
          <div class="tag teal">Escala de Rangos</div>
          <div class="grid-4" id="rankGrid"></div>
        </div>
        <div class="panel" style="margin-top:18px;">
          <div class="tag teal">DNA TIER ARCHIVE · 33 FASES</div>
          <h2>Galería de Evolución</h2>
          <p class="subtitle">Cada fase se desbloquea al alcanzar un nuevo umbral de nivel. Las fases futuras aparecen como secuencias bloqueadas.</p>
          <div class="dna-tier-gallery" id="dnaTierGallery"></div>
        </div>
      </section>

      <!-- KNOWLEDGE CORE -->
      <section class="module-content" id="research">
        <div class="section-header">
          <div class="eyebrow">KNOWLEDGE CORE · RESEARCH DATABASE</div>
          <h1>Biblioteca de Investigación</h1>
          <p class="subtitle">Un mapa de temas para explorar ciencia, ingeniería, matemáticas y pensamiento crítico. Selecciona un tema para abrir su ficha de investigación.</p>
        </div>
        <div class="panel research-toolbar">
          <input id="researchSearch" class="research-input" type="search" placeholder="Buscar tema, disciplina o concepto…" aria-label="Buscar temas de investigación">
          <select id="researchCategory" class="research-select" aria-label="Filtrar por categoría"><option value="all">Todas las disciplinas</option></select>
          <select id="researchDifficulty" class="research-select" aria-label="Filtrar por dificultad"><option value="all">Todas las dificultades</option><option value="intro">Introductorio</option><option value="intermediate">Intermedio</option><option value="advanced">Avanzado</option></select>
        </div>
        <div class="research-meta"><span id="researchCount">0 temas</span><span>Temas sugeridos · fichas orientativas</span></div>
        <div id="researchGrid" class="research-grid"></div>
        <div class="panel research-detail" id="researchDetail"><div class="tag teal">RESEARCH NOTE</div><h2>Selecciona un tema</h2><p>Elige una tarjeta para ver una pregunta guía, conceptos clave y una ruta sugerida de estudio.</p></div>
      </section>

      <!-- 4. MISSIONS & ACHIEVEMENTS -->
      <section class="module-content" id="missions">
        <div class="section-header">
          <div class="eyebrow">PROGRESSION</div>
          <h1>Misiones Diarias y Logros</h1>
          <p class="subtitle">Objetivos renovados cada día y recompensas permanentes por tus hitos intelectuales.</p>
        </div>

        <div class="panel" style="margin-bottom:20px;">
          <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;margin-bottom:14px;">
            <div>
              <div class="tag">Misiones de Hoy</div>
              <p style="margin:0;" id="missionDateLabel">Se renuevan automáticamente al cambiar de día.</p>
            </div>
          </div>
          <div class="list-stack" id="missionsList"></div>
        </div>

        <div class="panel">
          <div class="tag ok">Logros Desbloqueables</div>
          <div class="grid-2" id="achievementsGrid"></div>
        </div>
      </section>

      <!-- 5. STATISTICS -->
      <section class="module-content" id="stats">
        <div class="section-header">
          <div class="eyebrow">ANALYTICS</div>
          <h1>Estadísticas de Rendimiento</h1>
          <p class="subtitle">Todos los datos mostrados se calculan en tiempo real a partir de tu actividad registrada.</p>
        </div>

        <div class="grid-4" style="margin-bottom:18px;">
          <div class="panel"><div class="kpi-label">XP Total</div><div class="kpi-value accent" id="stXp">0</div></div>
          <div class="panel"><div class="kpi-label">Precisión General</div><div class="kpi-value teal" id="stAcc">—</div></div>
          <div class="panel"><div class="kpi-label">Mejor Categoría</div><div class="kpi-value" id="stBestCat" style="font-size:20px;">—</div></div>
          <div class="panel"><div class="kpi-label">Tiempo Entrenado</div><div class="kpi-value" id="stTime">0 min</div></div>
        </div>

        <div class="grid-2">
          <div class="panel">
            <h3>Progreso por Categoría</h3>
            <div id="stCatBars" class="list-stack"></div>
          </div>
          <div class="panel">
            <h3>Historial de Actividades</h3>
            <div id="stHistory" class="list-stack" style="max-height:360px;overflow-y:auto;"></div>
          </div>
        </div>
      </section>

      <!-- 6. SETTINGS -->
      <section class="module-content" id="settings">
        <div class="section-header">
          <div class="eyebrow">CONFIGURATION</div>
          <h1>Configuración del Sistema</h1>
          <p class="subtitle">Personaliza tu entorno de laboratorio y respalda tu progreso local.</p>
        </div>

        <div class="grid-2">
          <div class="panel">
            <h3>Preferencias</h3>
            <div class="toggle-row">
              <div><div style="font-weight:600;font-size:14px;">Efectos de sonido</div><div style="font-size:12px;color:var(--muted);">Tonos sutiles al acertar, completar o subir de nivel.</div></div>
              <label class="switch"><input type="checkbox" id="cfgSound"><span class="slider"></span></label>
            </div>
            <div class="toggle-row">
              <div><div style="font-weight:600;font-size:14px;">Animaciones de interfaz</div><div style="font-size:12px;color:var(--muted);">Transiciones suaves y efectos visuales.</div></div>
              <label class="switch"><input type="checkbox" id="cfgAnim"><span class="slider"></span></label>
            </div>
            <div class="toggle-row">
              <div><div style="font-weight:600;font-size:14px;">Intensidad visual</div><div style="font-size:12px;color:var(--muted);">Nivel de iluminación cian en paneles y barras.</div></div>
              <select id="cfgIntensity" style="width:140px;">
                <option value="low">Baja</option>
                <option value="medium">Media</option>
                <option value="high">Alta</option>
              </select>
            </div>
            <div class="toggle-row">
              <div><div style="font-weight:600;font-size:14px;">Dificultad preferida</div><div style="font-size:12px;color:var(--muted);">Destaca actividades recomendadas según tu nivel.</div></div>
              <select id="cfgDiff" style="width:140px;">
                <option value="easy">Básica</option>
                <option value="med">Intermedia</option>
                <option value="hard">Avanzada</option>
              </select>
            </div>
          </div>

          <div class="panel">
            <h3>Respaldo y Datos Locales</h3>
            <p>Tu progreso se guarda automáticamente en el almacenamiento local del navegador (<code>localStorage</code>). Exporta un archivo JSON para respaldar tu evolución.</p>
            <div class="btn-row" style="margin-bottom:16px;">
              <button class="btn btn-secondary" id="btnExport">Exportar JSON</button>
              <button class="btn btn-secondary" id="btnImport">Importar JSON</button>
              <input type="file" id="importFile" accept="application/json,.json" hidden>
            </div>
            <div style="border-top:1px solid var(--border);padding-top:16px;margin-top:8px;">
              <div style="font-weight:600;font-size:13px;color:var(--err);margin-bottom:6px;">Zona de reinicio</div>
              <p style="font-size:12.5px;">Borra permanentemente XP, nivel, misiones, logros e historial en este navegador.</p>
              <button class="btn btn-danger btn-sm" id="btnReset">Reiniciar todo el progreso</button>
            </div>
            <div style="margin-top:20px;font-size:11.5px;color:var(--dim);">
              HOMO NOVUS · Versión 2.0.0 Local · Motor 3D: Three.js r160
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</div>

<!-- ACTIVITY MODAL -->
<div class="modal-backdrop" id="activityModal" role="dialog" aria-modal="true">
  <div class="modal">
    <div class="modal-header">
      <div>
        <div class="tag" id="modTag">SCIENCE</div>
        <h2 id="modTitle" style="margin:0;font-size:20px;">Actividad</h2>
        <div style="font-size:12px;color:var(--muted);margin-top:4px;" id="modMeta"></div>
      </div>
      <button class="modal-close" id="modClose" aria-label="Cerrar">×</button>
    </div>
    <div id="modBody"></div>
  </div>
</div>

<!-- TOASTS -->
<div class="toast-container" id="toasts"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/0.160.0/three.min.js"></script>
<script>
(() => {
  'use strict';

  /* =========================================================
     1. CATALOGO DE ACTIVIDADES (Science, Logic, Memory, Eng, Knowledge)
     ========================================================= */
  const ACTIVITIES = [
    // SCIENCE
    { id:'sci-1', cat:'science', diff:'easy', xp:25, type:'mcq', title:'Segunda Ley de Newton',
      prompt:'Si duplicas la fuerza neta aplicada a un objeto manteniendo su masa constante, ¿qué ocurre con su aceleración?',
      options:['Se reduce a la mitad','Se duplica','Permanece igual','Se cuadruplica'], answer:1,
      explain:'Según F = m·a, la aceleración es directamente proporcional a la fuerza neta (a = F/m).' },
    { id:'sci-2', cat:'science', diff:'easy', xp:25, type:'mcq', title:'Enlaces Químicos',
      prompt:'¿Qué tipo de enlace se forma principalmente cuando dos átomos comparten pares de electrones?',
      options:['Enlace iónico','Enlace covalente','Enlace metálico','Puente de hidrógeno'], answer:1,
      explain:'El enlace covalente implica compartir uno o más pares de electrones entre átomos no metálicos.' },
    { id:'sci-3', cat:'science', diff:'med', xp:40, type:'input', title:'Cálculo de Velocidad',
      prompt:'Un pulso luminoso recorre 900,000 km en el vacío en 3 segundos. ¿Cuál es su velocidad aproximada en km/s? (solo el número)',
      answer:['300000','300,000'], numeric:true,
      explain:'v = d / t = 900,000 km / 3 s = 300,000 km/s (aproximadamente c).' },
    { id:'sci-4', cat:'science', diff:'med', xp:40, type:'mcq', title:'Replicación del ADN',
      prompt:'¿Qué enzima es la principal encargada de sintetizar las nuevas cadenas de ADN durante la replicación?',
      options:['ARN polimerasa','ADN polimerasa','Helicasa','Ligasa'], answer:1,
      explain:'La ADN polimerasa añade nucleótidos complementarios a la cadena molde y corrige errores de lectura.' },
    { id:'sci-5', cat:'science', diff:'hard', xp:60, type:'mcq', title:'Horizonte de Sucesos',
      prompt:'En astrofísica, ¿qué define el radio de Schwarzschild de un agujero negro no rotatorio?',
      options:['La distancia donde la gravedad es nula','El radio del horizonte de sucesos donde la velocidad de escape iguala c','El tamaño del disco de acreción','La órbita estable más lejana'], answer:1,
      explain:'Dentro del radio de Schwarzschild, ni siquiera la luz puede escapar porque la velocidad de escape supera c.' },

    // LOGIC
    { id:'log-1', cat:'logic', diff:'easy', xp:25, type:'input', title:'Serie Numérica I',
      prompt:'¿Qué número continúa la secuencia: 2, 6, 12, 20, 30, ___ ?',
      answer:['42'], numeric:true,
      explain:'Las diferencias aumentan de 2 en 2: +4, +6, +8, +10, +12 → 30 + 12 = 42.' },
    { id:'log-2', cat:'logic', diff:'easy', xp:25, type:'mcq', title:'Silogismo Deductivo',
      prompt:'Todos los módulos críticos tienen respaldo. El núcleo energético es un módulo crítico. Por lo tanto:',
      options:['Algunos respaldos son núcleos','El núcleo energético tiene respaldo','Ningún respaldo falla','Todo módulo tiene núcleo'], answer:1,
      explain:'Por deducción válida (modus ponens), si A⊂B y x∈A, entonces necesariamente x∈B.' },
    { id:'log-3', cat:'logic', diff:'med', xp:40, type:'input', title:'Serie de Fibonacci Avanzada',
      prompt:'Observa: 3, 5, 8, 13, 21, 34, ___ . Escribe el siguiente término.',
      answer:['55'], numeric:true,
      explain:'Cada término es la suma de los dos anteriores: 21 + 34 = 55.' },
    { id:'log-4', cat:'logic', diff:'med', xp:40, type:'mcq', title:'Acertijo de los Tres Interruptores',
      prompt:'Tienes 3 interruptores fuera de una sala cerrada con 1 bombilla adentro. Solo puedes entrar una vez. ¿Cómo identificas el interruptor correcto?',
      options:['Encender los tres al mismo tiempo','Encender uno unos minutos, apagarlo, encender otro y entrar','Es imposible sin una cámara','Encender y apagar el primero 10 veces'], answer:1,
      explain:'Usas temperatura y luz: encendida = segundo interruptor; apagada pero caliente = primero; apagada y fría = tercero.' },
    { id:'log-5', cat:'logic', diff:'hard', xp:60, type:'input', title:'Patrón de Potencias',
      prompt:'Encuentra el número faltante: 1, 4, 27, 256, ___ .',
      answer:['3125'], numeric:true,
      explain:'La regla es nⁿ: 1¹=1, 2²=4, 3³=27, 4⁴=256, 5⁵=3125.' },

    // MEMORY
    { id:'mem-1', cat:'memory', diff:'easy', xp:30, type:'memory', length:4, title:'Secuencia Sináptica I',
      prompt:'Observa la secuencia de 4 nodos iluminados y repítela exactamente en el mismo orden.' },
    { id:'mem-2', cat:'memory', diff:'med', xp:45, type:'memory', length:6, title:'Secuencia Sináptica II',
      prompt:'Memoriza y reproduce una secuencia de 6 nodos activos. Concentración total.' },
    { id:'mem-3', cat:'memory', diff:'hard', xp:65, type:'memory', length:8, title:'Secuencia Sináptica III',
      prompt:'Nivel avanzado: retén y reproduce 8 activaciones consecutivas en la matriz 3×3.' },

    // ENGINEERING
    { id:'eng-1', cat:'engineering', diff:'easy', xp:25, type:'mcq', title:'Estabilidad Estructural',
      prompt:'¿Qué forma geométrica básica es intrínsecamente rígida y evita deformarse bajo carga sin añadir barras extra?',
      options:['Cuadrado','Triángulo','Pentágono','Hexágono'], answer:1,
      explain:'El triángulo es la única figura plana rígida determinada únicamente por las longitudes de sus lados; por eso domina en celosías y puentes.' },
    { id:'eng-2', cat:'engineering', diff:'med', xp:40, type:'mcq', title:'Disipación Térmica',
      prompt:'¿Por qué los disipadores de procesadores tienen múltiples aletas delgadas en lugar de un bloque sólido?',
      options:['Para pesar menos únicamente','Para maximizar el área superficial en contacto con el aire','Para reducir la conductividad eléctrica','Para bloquear el flujo de aire'], answer:1,
      explain:'Mayor área superficial aumenta la transferencia de calor por convección hacia el fluido circundante.' },
    { id:'eng-3', cat:'engineering', diff:'med', xp:40, type:'mcq', title:'Redundancia en Sistemas',
      prompt:'Un satélite tiene dos fuentes de energía en paralelo. Si la probabilidad de fallo de cada una es independiente, ¿qué mejora principalmente?',
      options:['La velocidad de transmisión','La fiabilidad y tolerancia a fallos','El tamaño físico','El consumo de combustible'], answer:1,
      explain:'La redundancia en paralelo evita que un único punto de fallo (single point of failure) detenga todo el sistema.' },
    { id:'eng-4', cat:'engineering', diff:'hard', xp:60, type:'mcq', title:'Control PID',
      prompt:'En un sistema de control PID, ¿qué componente reacciona a la tasa de cambio del error para anticipar y amortiguar oscilaciones?',
      options:['Proporcional (P)','Integral (I)','Derivativo (D)','Lineal (L)'], answer:2,
      explain:'El término derivativo (D) evalúa la pendiente del error, actuando como amortiguador predictivo.' },

    // KNOWLEDGE
    { id:'kno-1', cat:'knowledge', diff:'easy', xp:20, type:'read', title:'Método Científico',
      summary:'Base del pensamiento riguroso.',
      body:'El método científico estructura la adquisición de conocimiento mediante observación, formulación de hipótesis falsables, experimentación controlada, análisis de datos y reproducibilidad. Una hipótesis útil no es la que parece obvia, sino la que puede ser puesta a prueba y refutada.' },
    { id:'kno-2', cat:'knowledge', diff:'med', xp:30, type:'read', title:'Entropía y Segunda Ley',
      summary:'Por qué el tiempo tiene dirección.',
      body:'En un sistema aislado, la entropía —entendida como el número de microestados accesibles o la dispersión de energía— tiende a aumentar. Esta ley no prohíbe el orden local (como un ser vivo o un laboratorio), siempre que se exporte más desorden al entorno.' },
    { id:'kno-3', cat:'knowledge', diff:'med', xp:30, type:'read', title:'Neuroplasticidad',
      summary:'El fundamento biológico de HOMO NOVUS.',
      body:'El cerebro adulto reorganiza continuamente sus conexiones sinápticas en respuesta a la práctica deliberada, la novedad y el esfuerzo cognitivo. Aprender con recuperación activa (recordar sin mirar) fortalece las rutas neuronales mucho más que la relectura pasiva.' }
  ];

  const RANKS = [
    { name:'NOVICE', minLv:1 }, { name:'INITIATE', minLv:2 },
    { name:'EXPLORER', minLv:4 }, { name:'ANALYST', minLv:6 },
    { name:'SPECIALIST', minLv:8 }, { name:'ADVANCED', minLv:11 },
    { name:'MASTER', minLv:14 }, { name:'NOVUS', minLv:18 }
  ];

  const DNA_TIERS = [
    { name:'BASE GENOME', colors:{ a:0x38bdf8, b:0x94a3b8, ea:0x0c4a6e, eb:0x1e293b } },
    { name:'ADAPTIVE STRAND', colors:{ a:0x2dd4bf, b:0x60a5fa, ea:0x115e59, eb:0x1e3a8a } },
    { name:'ADVANCED SEQUENCE', colors:{ a:0x60a5fa, b:0xa78bfa, ea:0x1d4ed8, eb:0x4c1d95 } },
    { name:'NOVUS SYNTHESIS', colors:{ a:0xc084fc, b:0x38bdf8, ea:0x6b21a8, eb:0x0369a1 } },
    { name:'ASCENDED GENOME', colors:{ a:0xfbbf24, b:0x2dd4bf, ea:0x92400e, eb:0x115e59 } },
    { name:'QUANTUM HELIX', colors:{ a:0x22d3ee, b:0x818cf8, ea:0x155e75, eb:0x3730a3 } },
    { name:'NEURAL CHROMATIN', colors:{ a:0x34d399, b:0x38bdf8, ea:0x065f46, eb:0x075985 } },
    { name:'CORTEX MATRIX', colors:{ a:0xa3e635, b:0x2dd4bf, ea:0x3f6212, eb:0x115e59 } },
    { name:'SINGULARITY CODE', colors:{ a:0xf472b6, b:0x818cf8, ea:0x9d174d, eb:0x3730a3 } },
    { name:'PRIME SEQUENCE', colors:{ a:0xfb7185, b:0xfbbf24, ea:0x9f1239, eb:0x92400e } },
    { name:'AETHER GENOME', colors:{ a:0x67e8f9, b:0xc4b5fd, ea:0x155e75, eb:0x5b21b6 } },
    { name:'NEXUS STRAND', colors:{ a:0x60a5fa, b:0x34d399, ea:0x1e40af, eb:0x065f46 } },
    { name:'COSMIC CHROMATIN', colors:{ a:0xc084fc, b:0xf0abfc, ea:0x6b21a8, eb:0x86198f } },
    { name:'SPECTRAL HELIX', colors:{ a:0xfde047, b:0x67e8f9, ea:0x854d0e, eb:0x155e75 } },
    { name:'ORBITAL GENOME', colors:{ a:0x93c5fd, b:0xf0abfc, ea:0x1d4ed8, eb:0x86198f } },
    { name:'RESONANCE CORE', colors:{ a:0x2dd4bf, b:0xf472b6, ea:0x115e59, eb:0x9d174d } },
    { name:'LUMINOUS SEQUENCE', colors:{ a:0xa7f3d0, b:0x93c5fd, ea:0x047857, eb:0x1d4ed8 } },
    { name:'EON STRAND', colors:{ a:0xe879f9, b:0x67e8f9, ea:0x86198f, eb:0x155e75 } },
    { name:'INFINITE CHROMATIN', colors:{ a:0xfda4af, b:0xc4b5fd, ea:0x9f1239, eb:0x5b21b6 } },
    { name:'APEX HELIX', colors:{ a:0xfacc15, b:0x818cf8, ea:0x854d0e, eb:0x3730a3 } },
    { name:'TRANSCENDENT CODE', colors:{ a:0x5eead4, b:0xf0abfc, ea:0x0f766e, eb:0x86198f } },
    { name:'STELLAR GENOME', colors:{ a:0x7dd3fc, b:0xfde68a, ea:0x0369a1, eb:0x92400e } },
    { name:'OMNISCIENT STRAND', colors:{ a:0xc4b5fd, b:0x86efac, ea:0x5b21b6, eb:0x166534 } },
    { name:'ECLIPSE MATRIX', colors:{ a:0xf9a8d4, b:0x93c5fd, ea:0x9d174d, eb:0x1d4ed8 } },
    { name:'HYPER NOVUS', colors:{ a:0x38bdf8, b:0xf0abfc, ea:0x0369a1, eb:0x86198f } },
    { name:'CELESTIAL SEQUENCE', colors:{ a:0xfef08a, b:0x67e8f9, ea:0x854d0e, eb:0x155e75 } },
    { name:'ULTRA GENOME', colors:{ a:0x86efac, b:0xc4b5fd, ea:0x166534, eb:0x5b21b6 } },
    { name:'ETERNAL HELIX', colors:{ a:0xf0abfc, b:0x5eead4, ea:0x86198f, eb:0x0f766e } },
    { name:'SYNTHETIC ASCENSION', colors:{ a:0xffd166, b:0x80ffdb, ea:0x92400e, eb:0x115e59 } },
    { name:'INFINITY CORE', colors:{ a:0x7c3aed, b:0x22d3ee, ea:0x4c1d95, eb:0x155e75 } },
    { name:'OMEGA SEQUENCE', colors:{ a:0xff6bcb, b:0x6ee7b7, ea:0x9d174d, eb:0x065f46 } },
    { name:'ULTIMA GENOME', colors:{ a:0xffd700, b:0x00e5ff, ea:0x854d0e, eb:0x155e75 } },
    { name:'HOMO NOVUS ULTIMATE', colors:{ a:0xffffff, b:0x7c3aed, ea:0x6d28d9, eb:0x0891b2 } }
  ];
  const ACHIEVEMENTS = [
    { id:'first-act', title:'Primer Entrenamiento', desc:'Completa tu primera actividad.', check: s => s.totalCompleted >= 1 },
    { id:'lv-2', title:'Primera Evolución', desc:'Alcanza el nivel 02.', check: s => getLevelInfo(s.xp).level >= 2 },
    { id:'ten-act', title:'Disciplina Activa', desc:'Completa 10 actividades.', check: s => s.totalCompleted >= 10 },
    { id:'xp-100', title:'Centenario', desc:'Acumula 100 XP totales.', check: s => s.xp >= 100 },
    { id:'xp-500', title:'Mente en Expansión', desc:'Acumula 500 XP totales.', check: s => s.xp >= 500 },
    { id:'cat-sci', title:'Espíritu Científico', desc:'Completa una actividad de Science.', check: s => (s.catCounts.science || 0) >= 1 },
    { id:'cat-log', title:'Razonador', desc:'Completa una actividad de Logic.', check: s => (s.catCounts.logic || 0) >= 1 },
    { id:'cat-mem', title:'Retención Neural', desc:'Completa una actividad de Memory.', check: s => (s.catCounts.memory || 0) >= 1 },
    { id:'cat-eng', title:'Pensamiento Ingenieril', desc:'Completa una actividad de Engineering.', check: s => (s.catCounts.engineering || 0) >= 1 },
    { id:'streak-3', title:'Racha de 3 Días', desc:'Entrena 3 días consecutivos.', check: s => s.bestStreak >= 3 },
    { id:'streak-7', title:'Racha de 7 Días', desc:'Entrena 7 días consecutivos.', check: s => s.bestStreak >= 7 }
  ];

  /* =========================================================
     2. ESTADO, PERSISTENCIA Y UTILIDADES
     ========================================================= */
  const STORE_KEY = 'homoNovus.final.v2';
  const todayStr = () => {
    const d = new Date();
    return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
  };

  function defaultState() {
    return {
      xp: 0,
      completedIds: {},        // id -> { count, bestCorrect, lastAt }
      totalCompleted: 0,
      correctCount: 0,
      attemptCount: 0,
      timeSec: 0,
      catCounts: { science:0, logic:0, memory:0, engineering:0, knowledge:0 },
      streak: 0,
      bestStreak: 0,
      lastTrainDay: null,
      history: [],             // { id, title, cat, correct, xp, at, sec }
      achievements: {},        // id -> timestamp
      missions: { day: null, items: [] },
      settings: { sound: true, anim: true, intensity: 'medium', diff: 'easy' }
    };
  }

  let state = loadState();
  function loadState() {
    try {
      const raw = localStorage.getItem(STORE_KEY);
      if (!raw) return defaultState();
      const parsed = JSON.parse(raw);
      return { ...defaultState(), ...parsed,
        catCounts: { ...defaultState().catCounts, ...(parsed.catCounts || {}) },
        settings: { ...defaultState().settings, ...(parsed.settings || {}) }
      };
    } catch { return defaultState(); }
  }
  function saveState() {
    try { localStorage.setItem(STORE_KEY, JSON.stringify(state)); }
    catch { notify('Error de guardado', 'El almacenamiento local está lleno o bloqueado.', 'err'); }
  }

  function xpForLevel(lv) {
    // LV1->0, LV2->150, LV3->350, LV4->600, progresion equilibrada
    if (lv <= 1) return 0;
    return Math.round(100 * (lv - 1) + 50 * (lv - 1) * (lv - 2) / 2);
  }
  function getLevelInfo(xp) {
    let level = 1;
    while (xp >= xpForLevel(level + 1) && level < 99) level++;
    const lo = xpForLevel(level), hi = xpForLevel(level + 1);
    const pct = Math.max(0, Math.min(100, ((xp - lo) / (hi - lo)) * 100));
    const rankObj = [...RANKS].reverse().find(r => level >= r.minLv) || RANKS[0];
    const nextRank = RANKS.find(r => r.minLv > level) || null;
    const dnaTierIdx = Math.min(DNA_TIERS.length - 1, Math.floor((level - 1) / 3));
    return { level, lo, hi, pct, toNext: hi - xp, rank: rankObj.name, nextRank, dnaTierIdx, dnaTier: DNA_TIERS[dnaTierIdx] };
  }

  /* =========================================================
     3. AUDIO SINTETIZADO & NOTIFICACIONES
     ========================================================= */
  let audioCtx = null;
  function playTone(freq, dur = 0.12, type = 'sine', vol = 0.06) {
    if (!state.settings.sound) return;
    try {
      audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
      const osc = audioCtx.createOscillator(), g = audioCtx.createGain();
      osc.type = type; osc.frequency.value = freq;
      g.gain.setValueAtTime(vol, audioCtx.currentTime);
      g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + dur);
      osc.connect(g); g.connect(audioCtx.destination);
      osc.start(); osc.stop(audioCtx.currentTime + dur);
    } catch {}
  }

  function notify(title, msg, kind = '') {
    const box = document.getElementById('toasts');
    if (!box) return;
    const el = document.createElement('div');
    el.className = 'toast ' + kind;
    el.innerHTML = `<div class="toast-title">${esc(title)}</div><div>${esc(msg)}</div>`;
    box.appendChild(el);
    setTimeout(() => { el.style.opacity = '0'; el.style.transition = 'opacity .3s'; setTimeout(() => el.remove(), 320); }, 4200);
  }
  const esc = s => String(s).replace(/[&<>"']/g, c => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[c]));

  /* =========================================================
     4. MISIONES DIARIAS & LOGROS
     ========================================================= */
  function ensureDailyMissions() {
    const today = todayStr();
    if (state.missions && state.missions.day === today && state.missions.items.length) return;
    state.missions = {
      day: today,
      items: [
        { id:'m-logic', title:'Entrenamiento Lógico', desc:'Completa 2 desafíos de Logic.', target:2, progress:0, reward:40, claimed:false, cat:'logic' },
        { id:'m-sci', title:'Exploración Científica', desc:'Completa 1 actividad de Science.', target:1, progress:0, reward:30, claimed:false, cat:'science' },
        { id:'m-mem', title:'Agilidad Mental', desc:'Completa 1 ejercicio de Memory.', target:1, progress:0, reward:35, claimed:false, cat:'memory' },
        { id:'m-xp', title:'Energía Evolutiva', desc:'Obtén 50 XP en actividades de hoy.', target:50, progress:0, reward:45, claimed:false, cat:'any' }
      ]
    };
    saveState();
  }

  function updateMissions(cat, xpEarned) {
    ensureDailyMissions();
    state.missions.items.forEach(m => {
      if (m.claimed) return;
      if (m.id === 'm-xp') m.progress = Math.min(m.target, m.progress + xpEarned);
      else if (m.cat === cat) m.progress = Math.min(m.target, m.progress + 1);
      if (m.progress >= m.target && !m.claimed) {
        m.claimed = true;
        state.xp += m.reward;
        notify('Misión completada', `${m.title}: +${m.reward} XP`, 'ok');
        playTone(660, 0.14); setTimeout(() => playTone(880, 0.18), 110);
      }
    });
  }

  function checkAchievements() {
    const newly = [];
    ACHIEVEMENTS.forEach(a => {
      if (!state.achievements[a.id] && a.check(state)) {
        state.achievements[a.id] = Date.now();
        newly.push(a);
      }
    });
    newly.forEach(a => {
      notify('Logro desbloqueado', a.title, 'ok');
      playTone(523.25, 0.12); setTimeout(() => playTone(783.99, 0.2), 120);
    });
  }

  function updateStreak() {
    const today = todayStr();
    if (state.lastTrainDay === today) return;
    const yesterday = new Date(); yesterday.setDate(yesterday.getDate() - 1);
    const yStr = yesterday.getFullYear() + '-' + String(yesterday.getMonth() + 1).padStart(2, '0') + '-' + String(yesterday.getDate()).padStart(2, '0');
    state.streak = state.lastTrainDay === yStr ? state.streak + 1 : 1;
    state.bestStreak = Math.max(state.bestStreak, state.streak);
    state.lastTrainDay = today;
  }

  function recordActivityResult(act, isCorrect, elapsedSec) {
    const prevInfo = getLevelInfo(state.xp);
    const alreadyDone = !!state.completedIds[act.id];
    const xpEarned = isCorrect ? (alreadyDone ? 0 : act.xp) : 0;

    state.attemptCount++;
    state.timeSec += Math.max(1, Math.round(elapsedSec));
    if (isCorrect) {
      state.correctCount++;
      if (!alreadyDone) {
        state.totalCompleted++;
        state.catCounts[act.cat] = (state.catCounts[act.cat] || 0) + 1;
        state.completedIds[act.id] = { count: 1, lastAt: Date.now() };
      } else {
        state.completedIds[act.id].count++;
        state.completedIds[act.id].lastAt = Date.now();
      }
      state.xp += xpEarned;
      updateStreak();
      updateMissions(act.cat, xpEarned);
      playTone(520, 0.1); setTimeout(() => playTone(720, 0.14), 80);
    } else {
      playTone(210, 0.18, 'sawtooth', 0.04);
    }

    state.history.unshift({
      id: act.id, title: act.title, cat: act.cat,
      correct: isCorrect, xp: xpEarned, at: Date.now(), sec: Math.max(1, Math.round(elapsedSec))
    });
    if (state.history.length > 60) state.history.length = 60;

    checkAchievements();
    saveState();

    const newInfo = getLevelInfo(state.xp);
    if (xpEarned > 0) notify('XP Obtenido', `+${xpEarned} XP por completar "${act.title}".`, 'ok');
    if (newInfo.level > prevInfo.level) {
      notify('¡Subida de Nivel!', `Has alcanzado el LV. ${String(newInfo.level).padStart(2,'0')} (${newInfo.rank}).`, 'ok');
      playTone(523.25, 0.12); setTimeout(() => playTone(659.25, 0.12), 100); setTimeout(() => playTone(1046.5, 0.28), 220);
    }
    if (newInfo.dnaTierIdx > prevInfo.dnaTierIdx) {
      notify('Evolución del ADN', `Secuencia actualizada a ${newInfo.dnaTier.name}.`, 'ok');
    }

    renderAll();
  }

  /* =========================================================
     5. INTERACCION DE ACTIVIDADES (MODAL)
     ========================================================= */
  let currentCat = 'science';
  let activeActStart = 0;

  function openActivity(id) {
    const act = ACTIVITIES.find(a => a.id === id);
    if (!act) return;
    activeActStart = Date.now();
    const done = !!state.completedIds[act.id];
    document.getElementById('modTag').textContent = act.cat.toUpperCase();
    document.getElementById('modTitle').textContent = act.title;
    document.getElementById('modMeta').textContent =
      `Dificultad: ${act.diff.toUpperCase()} · Recompensa: ${done ? 'Práctica (XP ya reclamado)' : '+' + act.xp + ' XP'}`;
    const body = document.getElementById('modBody');

    if (act.type === 'mcq') {
      body.innerHTML = `<p style="font-size:15px;color:var(--text);margin-bottom:16px;">${esc(act.prompt)}</p>
        <div id="mcqOpts">${act.options.map((o, i) => `<button class="option-btn" data-idx="${i}">${esc(o)}</button>`).join('')}</div>
        <div id="modFeedback"></div>
        <div class="btn-row" style="margin-top:16px;">
          <button class="btn btn-primary" id="mcqSubmit">Evaluar respuesta</button>
          <button class="btn btn-secondary" onclick="app.closeModal()">Volver</button>
        </div>`;
      let selected = -1;
      body.querySelectorAll('.option-btn').forEach(b => b.addEventListener('click', () => {
        body.querySelectorAll('.option-btn').forEach(x => x.classList.remove('selected'));
        b.classList.add('selected'); selected = Number(b.dataset.idx);
      }));
      document.getElementById('mcqSubmit').addEventListener('click', () => {
        if (selected === -1) return notify('Selecciona una opción', 'Debes elegir una respuesta antes de evaluar.', 'warn');
        const ok = selected === act.answer;
        body.querySelectorAll('.option-btn').forEach((b, i) => {
          b.disabled = true;
          if (i === act.answer) b.classList.add('correct');
          else if (i === selected) b.classList.add('wrong');
        });
        document.getElementById('mcqSubmit').disabled = true;
        document.getElementById('modFeedback').innerHTML = `<div class="feedback-box ${ok ? 'ok' : 'err'}"><strong>${ok ? 'Respuesta correcta.' : 'Respuesta incorrecta.'}</strong> ${esc(act.explain)}</div>`;
        recordActivityResult(act, ok, (Date.now() - activeActStart) / 1000);
      });
    } else if (act.type === 'input') {
      body.innerHTML = `<p style="font-size:15px;color:var(--text);margin-bottom:14px;">${esc(act.prompt)}</p>
        <div class="field"><label for="ansInput">Tu respuesta</label><input id="ansInput" type="text" placeholder="Escribe tu resultado…" autocomplete="off"></div>
        <div id="modFeedback"></div>
        <div class="btn-row" style="margin-top:14px;">
          <button class="btn btn-primary" id="inpSubmit">Evaluar</button>
          <button class="btn btn-secondary" onclick="app.closeModal()">Volver</button>
        </div>`;
      const submit = () => {
        const val = document.getElementById('ansInput').value.trim().toLowerCase().replace(/\s+/g,'');
        if (!val) return notify('Campo vacío', 'Introduce una respuesta antes de evaluar.', 'warn');
        const ok = act.answer.some(a => a.toLowerCase().replace(/\s+/g,'') === val);
        document.getElementById('inpSubmit').disabled = true;
        document.getElementById('ansInput').disabled = true;
        document.getElementById('modFeedback').innerHTML = `<div class="feedback-box ${ok ? 'ok' : 'err'}"><strong>${ok ? 'Correcto.' : 'Incorrecto.'}</strong> ${esc(act.explain)}</div>`;
        recordActivityResult(act, ok, (Date.now() - activeActStart) / 1000);
      };
      document.getElementById('inpSubmit').addEventListener('click', submit);
      document.getElementById('ansInput').addEventListener('keydown', e => { if (e.key === 'Enter') submit(); });
    } else if (act.type === 'read') {
      body.innerHTML = `<p style="color:var(--cyan);font-size:13px;margin-bottom:10px;">${esc(act.summary)}</p>
        <p style="font-size:15px;line-height:1.7;color:var(--text);background:rgba(255,255,255,.03);padding:16px;border-radius:10px;border:1px solid var(--border);">${esc(act.body)}</p>
        <div class="btn-row" style="margin-top:16px;">
          <button class="btn btn-primary" id="readDoneBtn">${done ? 'Cerrar lectura' : 'Marcar como aprendido (+' + act.xp + ' XP)'}</button>
        </div>`;
      document.getElementById('readDoneBtn').addEventListener('click', () => {
        if (!done) recordActivityResult(act, true, (Date.now() - activeActStart) / 1000);
        closeModal();
      });
    } else if (act.type === 'memory') {
      body.innerHTML = `<p style="font-size:14.5px;color:var(--muted);margin-bottom:8px;">${esc(act.prompt)}</p>
        <div id="memStatus" style="text-align:center;font-weight:600;color:var(--cyan);font-size:13px;margin-bottom:6px;">Pulsa "Mostrar secuencia" para comenzar</div>
        <div class="mem-grid" id="memGrid">${Array.from({length:9},(_,i)=>`<div class="mem-cell" data-i="${i}"></div>`).join('')}</div>
        <div id="modFeedback"></div>
        <div class="btn-row" style="justify-content:center;margin-top:14px;">
          <button class="btn btn-primary" id="memStartBtn">Mostrar secuencia</button>
          <button class="btn btn-secondary" onclick="app.closeModal()">Volver</button>
        </div>`;
      let seq = [], userIdx = 0, accepting = false;
      const cells = [...body.querySelectorAll('.mem-cell')];
      const status = document.getElementById('memStatus');
      const startBtn = document.getElementById('memStartBtn');

      const flash = (idx, cls = 'lit', ms = 380) => new Promise(res => {
        const c = cells[idx]; c.classList.add(cls); playTone(320 + idx * 45, 0.12);
        setTimeout(() => { c.classList.remove(cls); setTimeout(res, 150); }, ms);
      });

      startBtn.addEventListener('click', async () => {
        startBtn.disabled = true; accepting = false; userIdx = 0;
        document.getElementById('modFeedback').innerHTML = '';
        seq = Array.from({length: act.length}, () => Math.floor(Math.random() * 9));
        status.textContent = 'Observa atentamente…';
        for (const i of seq) await flash(i, 'lit', 380);
        status.textContent = `Tu turno: repite los ${seq.length} nodos.`;
        accepting = true;
      });

      cells.forEach(c => c.addEventListener('click', async () => {
        if (!accepting) return;
        const i = Number(c.dataset.i);
        if (i === seq[userIdx]) {
          userIdx++;
          await flash(i, 'ok', 180);
          if (userIdx === seq.length) {
            accepting = false;
            status.textContent = '¡Secuencia completada!';
            document.getElementById('modFeedback').innerHTML = `<div class="feedback-box ok"><strong>Excelente retención.</strong> Reprodujiste los ${seq.length} nodos correctamente.</div>`;
            recordActivityResult(act, true, (Date.now() - activeActStart) / 1000);
          }
        } else {
          accepting = false;
          await flash(i, 'err', 300);
          status.textContent = 'Secuencia incorrecta.';
          document.getElementById('modFeedback').innerHTML = `<div class="feedback-box err"><strong>Fallo en el nodo ${userIdx + 1}.</strong> Puedes intentarlo de nuevo para practicar.</div>`;
          recordActivityResult(act, false, (Date.now() - activeActStart) / 1000);
          startBtn.disabled = false;
          startBtn.textContent = 'Reintentar';
        }
      }));
    }

    document.getElementById('activityModal').classList.add('open');
  }

  function closeModal() {
    document.getElementById('activityModal').classList.remove('open');
  }

  /* =========================================================
     6. RENDERIZADO DE MODULOS
     ========================================================= */
  function renderAll() {
    ensureDailyMissions();
    const info = getLevelInfo(state.xp);
    const pad2 = n => String(n).padStart(2, '0');

    // Header & Sidebar
    document.getElementById('hdrRank').textContent = info.rank;
    document.getElementById('hdrLevel').textContent = pad2(info.level);
    document.getElementById('hdrXp').textContent = state.xp.toLocaleString('es-MX');
    document.getElementById('sidebarRank').textContent = info.rank;

    const pendingMissions = state.missions.items.filter(m => !m.claimed).length;
    document.getElementById('navMissionBadge').textContent = pendingMissions;

    // Dashboard
    document.getElementById('dashLevel').textContent = 'LV. ' + pad2(info.level);
    document.getElementById('dashRank').textContent = info.rank;
    document.getElementById('dashXp').textContent = state.xp.toLocaleString('es-MX') + ' XP';
    document.getElementById('dashNextXp').textContent = `Faltan ${info.toNext} XP para LV. ${pad2(info.level + 1)}`;
    document.getElementById('dashStreak').textContent = state.streak + (state.streak === 1 ? ' día' : ' días');
    document.getElementById('dashBestStreak').textContent = `Récord: ${state.bestStreak} días`;
    document.getElementById('dashCompleted').textContent = state.totalCompleted;
    const acc = state.attemptCount ? Math.round((state.correctCount / state.attemptCount) * 100) + '%' : '—';
    document.getElementById('dashAccuracy').textContent = 'Precisión: ' + acc;
    document.getElementById('dashProgLabel').textContent = `${state.xp - info.lo} / ${info.hi - info.lo} XP hacia LV. ${pad2(info.level + 1)}`;
    document.getElementById('dashBar').style.width = info.pct.toFixed(1) + '%';

    // Recommended activity
    const rec = ACTIVITIES.find(a => !state.completedIds[a.id] && a.diff === state.settings.diff)
             || ACTIVITIES.find(a => !state.completedIds[a.id])
             || ACTIVITIES[0];
    document.getElementById('recTitle').textContent = rec.title;
    document.getElementById('recDesc').textContent = `${rec.cat.toUpperCase()} · Dificultad ${rec.diff.toUpperCase()} · +${rec.xp} XP`;
    document.getElementById('recBtn').onclick = () => openActivity(rec.id);

    // Dashboard Missions Preview
    document.getElementById('dashMissions').innerHTML = state.missions.items.slice(0, 3).map(m => `
      <div class="list-row ${m.claimed ? 'done' : ''}">
        <div>
          <div class="list-row-title">${esc(m.title)}</div>
          <div class="list-row-desc">${m.progress}/${m.target} · +${m.reward} XP</div>
        </div>
        <span class="tag ${m.claimed ? 'ok' : ''}" style="margin:0;">${m.claimed ? 'COMPLETADA' : 'ACTIVA'}</span>
      </div>`).join('');

    // DNA Summary
    document.getElementById('dashDnaTier').textContent = info.dnaTier.name;
    document.getElementById('dashDnaInfo').textContent = `Nivel evolutivo ${pad2(info.level)}. Fase cromática ${info.dnaTierIdx + 1} de ${DNA_TIERS.length}.`;

    // Recent Achievements
    const unlockedIds = Object.keys(state.achievements).sort((a,b) => state.achievements[b] - state.achievements[a]).slice(0, 3);
    document.getElementById('dashRecentAch').innerHTML = unlockedIds.length
      ? `<div class="list-stack">${unlockedIds.map(id => {
          const a = ACHIEVEMENTS.find(x => x.id === id);
          return `<div class="list-row done"><div><div class="list-row-title">${esc(a.title)}</div><div class="list-row-desc">${esc(a.desc)}</div></div><span class="tag ok" style="margin:0;">OK</span></div>`;
        }).join('')}</div>`
      : `<div class="empty-state">Aún no has desbloqueado logros. Completa tu primera actividad.</div>`;

    // Training Grid
    renderTrainingGrid(currentCat);

    // Evolution Stats & Ranks
    document.getElementById('evoStateName').textContent = info.dnaTier.name;
    document.getElementById('evoTotalXp').textContent = state.xp.toLocaleString('es-MX') + ' XP';
    document.getElementById('evoToNext').textContent = `${info.toNext} XP para LV. ${pad2(info.level + 1)}`;
    document.getElementById('evoRank').textContent = info.rank;
    document.getElementById('evoRankNext').textContent = info.nextRank ? `Siguiente: ${info.nextRank.name} (LV. ${info.nextRank.minLv})` : 'Rango máximo alcanzado';
    renderDNATierGallery(info);
    document.getElementById('dnaTierRead').textContent = pad2(info.dnaTierIdx + 1);
    document.getElementById('rankGrid').innerHTML = RANKS.map(r => {
      const active = info.level >= r.minLv;
      return `<div class="panel" style="padding:14px;background:${active ? 'rgba(45,212,191,.07)' : 'rgba(10,14,19,.4)'};border-color:${active ? 'rgba(45,212,191,.4)' : 'var(--border)'};opacity:${active ? 1 : 0.55};">
        <div style="font-weight:700;font-size:13px;color:${active ? 'var(--teal)' : 'var(--muted)'};">${r.name}</div>
        <div style="font-size:11px;color:var(--dim);margin-top:4px;">Nivel ${pad2(r.minLv)}+</div>
      </div>`;
    }).join('');

    // Sync DNA 3D
    if (typeof window.updateDNAEvolution === 'function') {
      window.updateDNAEvolution(info.level, state.xp, info.pct);
    }

    // Missions Page
    document.getElementById('missionDateLabel').textContent = `Fecha local: ${state.missions.day} · Se renuevan automáticamente cada día.`;
    document.getElementById('missionsList').innerHTML = state.missions.items.map(m => `
      <div class="list-row ${m.claimed ? 'done' : ''}">
        <div style="flex:1;min-width:200px;">
          <div class="list-row-title">${esc(m.title)}</div>
          <div class="list-row-desc">${esc(m.desc)} (${m.progress}/${m.target})</div>
          <div class="progress-track" style="max-width:260px;"><div class="progress-fill" style="width:${(m.progress/m.target)*100}%"></div></div>
        </div>
        <div class="btn-row">
          <span class="tag ${m.claimed ? 'ok' : 'teal'}" style="margin:0;">+${m.reward} XP</span>
          ${m.claimed ? '' : `<button class="btn btn-secondary btn-sm" onclick="app.goTraining('${m.cat === 'any' ? 'science' : m.cat}')">Entrenar</button>`}
        </div>
      </div>`).join('');

    // Achievements Page
    document.getElementById('achievementsGrid').innerHTML = ACHIEVEMENTS.map(a => {
      const ts = state.achievements[a.id];
      const unlocked = !!ts;
      const dateStr = unlocked ? new Date(ts).toLocaleDateString('es-MX') : '';
      return `<div class="ach-card ${unlocked ? 'unlocked' : ''}">
        <div class="ach-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">${unlocked ? '<path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>' : '<rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0110 0v4"/>'}</svg>
        </div>
        <div>
          <div style="font-weight:600;font-size:14px;">${esc(a.title)}</div>
          <div style="font-size:12.5px;color:var(--muted);margin-top:2px;">${esc(a.desc)}</div>
          <div style="font-size:11px;color:${unlocked ? 'var(--teal)' : 'var(--dim)'};margin-top:5px;">${unlocked ? 'Desbloqueado el ' + dateStr : 'Bloqueado'}</div>
        </div>
      </div>`;
    }).join('');

    // Stats Page
    document.getElementById('stXp').textContent = state.xp.toLocaleString('es-MX');
    document.getElementById('stAcc').textContent = acc;
    document.getElementById('stTime').textContent = Math.max(0, Math.round(state.timeSec / 60)) + ' min';
    const cats = ['science','logic','memory','engineering','knowledge'];
    const best = [...cats].sort((a,b) => (state.catCounts[b]||0) - (state.catCounts[a]||0))[0];
    document.getElementById('stBestCat').textContent = (state.catCounts[best]||0) > 0 ? best.toUpperCase() : '—';

    document.getElementById('stCatBars').innerHTML = cats.map(c => {
      const total = ACTIVITIES.filter(a => a.cat === c).length;
      const doneCount = ACTIVITIES.filter(a => a.cat === c && state.completedIds[a.id]).length;
      const pct = total ? Math.round((doneCount / total) * 100) : 0;
      return `<div>
        <div style="display:flex;justify-content:space-between;font-size:12.5px;">
          <span style="text-transform:uppercase;letter-spacing:1px;font-weight:600;">${c}</span>
          <span style="color:var(--muted);">${doneCount} / ${total} (${pct}%)</span>
        </div>
        <div class="progress-track"><div class="progress-fill" style="width:${pct}%"></div></div>
      </div>`;
    }).join('');

    document.getElementById('stHistory').innerHTML = state.history.length
      ? state.history.slice(0, 20).map(h => `
          <div class="list-row">
            <div>
              <div class="list-row-title">${esc(h.title)}</div>
              <div class="list-row-desc">${h.cat.toUpperCase()} · ${new Date(h.at).toLocaleString('es-MX',{dateStyle:'short',timeStyle:'short'})} · ${h.sec}s</div>
            </div>
            <span class="tag ${h.correct ? 'ok' : 'warn'}" style="margin:0;">${h.correct ? (h.xp ? '+' + h.xp + ' XP' : 'PRÁCTICA') : 'FALLO'}</span>
          </div>`).join('')
      : `<div class="empty-state">Todavía no hay historial de actividades.</div>`;

    // Settings
    document.getElementById('cfgSound').checked = !!state.settings.sound;
    document.getElementById('cfgAnim').checked = !!state.settings.anim;
    document.getElementById('cfgIntensity').value = state.settings.intensity;
    document.getElementById('cfgDiff').value = state.settings.diff;
    document.body.dataset.intensity = state.settings.intensity;
    document.body.classList.toggle('no-anim', !state.settings.anim);
  }

  function renderTrainingGrid(cat) {
    currentCat = cat;
    const list = ACTIVITIES.filter(a => a.cat === cat);
    document.getElementById('trainingGrid').innerHTML = list.map(a => {
      const done = !!state.completedIds[a.id];
      const diffCls = a.diff === 'easy' ? 'diff-easy' : a.diff === 'med' ? 'diff-med' : 'diff-hard';
      return `<div class="activity-card ${done ? 'completed' : ''}">
        <div class="activity-meta">
          <span class="diff-badge ${diffCls}">${a.diff === 'easy' ? 'Básica' : a.diff === 'med' ? 'Intermedia' : 'Avanzada'}</span>
          <span style="font-size:12px;font-weight:700;color:${done ? 'var(--ok)' : 'var(--cyan)'};">${done ? 'COMPLETADA' : '+' + a.xp + ' XP'}</span>
        </div>
        <h3 style="margin:0;font-size:16px;">${esc(a.title)}</h3>
        <p style="margin:0;font-size:13px;color:var(--muted);flex:1;">${esc(a.prompt || a.summary || '')}</p>
        <button class="btn ${done ? 'btn-secondary' : 'btn-primary'} btn-sm" onclick="app.openActivity('${a.id}')">${done ? 'Practicar de nuevo' : 'Iniciar actividad'}</button>
      </div>`;
    }).join('');
  }

  function navigate(moduleId) {
    document.querySelectorAll('.module-content').forEach(s => s.classList.remove('active'));
    const target = document.getElementById(moduleId);
    if (target) target.classList.add('active');
    document.querySelectorAll('.nav-button').forEach(b => b.classList.toggle('active', b.dataset.module === moduleId));
    const names = { dashboard:'Command Center', training:'Training Hub', evolution:'Evolution Core', research:'Knowledge Core', missions:'Misiones y Logros', stats:'Estadísticas', settings:'Configuración' };
    document.getElementById('pageName').textContent = names[moduleId] || 'HOMO NOVUS';
    if (moduleId === 'evolution') requestAnimationFrame(() => { initDNA3D(); resizeDNA(); });
  }

  /* =========================================================
     7. MOTOR 3D DEL ADN (Three.js r160 - conservado y conectado)
     ========================================================= */
  let dnaScene, dnaCamera, dnaRenderer, dnaGroup, dnaInitStarted = false, dnaPaused = false;
  let dnaPointerX = 0, dnaPointerY = 0, dnaDragActive = false, dnaLastX = 0, dnaLastY = 0;
  let dnaTargetYaw = 0, dnaTargetPitch = 0, dnaYaw = 0, dnaPitch = 0;
  let dnaZoomTarget = 8.4, dnaZoom = 8.4, dnaZoomIsDefault = true;
  let dnaTierIdx = 0;
  const DNA_ZOOM_MIN = 3.4, DNA_ZOOM_MAX = 18;

  window.updateDNAEvolution = (level, xp, pct) => {
    dnaTierIdx = Math.min(DNA_TIERS.length - 1, Math.floor((Math.max(1, level) - 1) / 3));
    const lvEl = document.getElementById('dnaEvolutionLevel');
    const xpEl = document.getElementById('dnaEvolutionXp');
    const pctEl = document.getElementById('dnaEvolutionPct');
    const fill = document.getElementById('dnaEvolutionFill');
    if (lvEl) lvEl.textContent = 'LV. ' + String(level).padStart(2, '0');
    if (xpEl) xpEl.textContent = xp.toLocaleString('es-MX') + ' XP · ' + DNA_TIERS[dnaTierIdx].name;
    if (pctEl) pctEl.textContent = Math.round(pct) + '% TO NEXT';
    if (fill) fill.style.width = pct + '%';
  };

  function dnaDefaultZoom() {
    const stage = document.getElementById('dnaStage');
    const aspect = stage && stage.clientHeight ? stage.clientWidth / stage.clientHeight : 2;
    const base = document.fullscreenElement === stage ? 7.0 : 8.4;
    return Math.min(DNA_ZOOM_MAX, Math.max(DNA_ZOOM_MIN, Math.max(base, 17 / aspect)));
  }

  function resizeDNA() {
    const stage = document.getElementById('dnaStage');
    if (!dnaRenderer || !dnaCamera || !stage || stage.clientWidth === 0) return;
    dnaCamera.aspect = stage.clientWidth / stage.clientHeight;
    dnaCamera.updateProjectionMatrix();
    dnaRenderer.setSize(stage.clientWidth, stage.clientHeight, false);
  }

  async function initDNA3D() {
    if (dnaInitStarted) return;
    const bar = document.getElementById('dnaLoaderBar'), txt = document.getElementById('dnaLoaderText');
    const setLoad = (p, m) => { if (bar) bar.style.width = (p * 100) + '%'; if (txt) txt.textContent = m; };
    if (typeof THREE === 'undefined') { setLoad(0, 'THREE.JS NO DISPONIBLE (SIN CONEXIÓN)'); return; }
    const stage = document.getElementById('dnaStage'), mount = document.getElementById('dnaCanvasMount');
    if (!stage || !mount) return;
    dnaInitStarted = true;
    const tick = () => new Promise(r => requestAnimationFrame(() => setTimeout(r, 0)));

    try {
      setLoad(0.15, 'INICIALIZANDO RENDER 3D');
      const W = stage.clientWidth || 900, H = stage.clientHeight || 420;
      dnaScene = new THREE.Scene();
      dnaScene.fog = new THREE.Fog(0x0b1118, 6, 16);
      dnaCamera = new THREE.PerspectiveCamera(36, W / H, 0.1, 100);
      dnaZoom = dnaZoomTarget = dnaDefaultZoom();
      dnaCamera.position.set(0, 0, dnaZoom);

      dnaRenderer = new THREE.WebGLRenderer({ antialias: true, alpha: true, powerPreference: 'high-performance' });
      dnaRenderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
      dnaRenderer.setSize(W, H, false);
      dnaRenderer.setClearColor(0x000000, 0);
      mount.appendChild(dnaRenderer.domElement);

      dnaScene.add(new THREE.HemisphereLight(0xbfe9ff, 0x0f172a, 1.0));
      const keyLight = new THREE.PointLight(0x38bdf8, 28, 22); dnaScene.add(keyLight);
      const rimLight = new THREE.PointLight(0x2dd4bf, 20, 18); rimLight.position.set(0, 3.2, -4.5); dnaScene.add(rimLight);

      dnaGroup = new THREE.Group(); dnaScene.add(dnaGroup);
      const axisGroup = new THREE.Group(); axisGroup.rotation.z = -Math.PI / 2; dnaGroup.add(axisGroup);
      const spinGroup = new THREE.Group(); axisGroup.add(spinGroup);

      const matA = new THREE.MeshPhysicalMaterial({ color: 0x38bdf8, metalness: 0.65, roughness: 0.25, emissive: 0x0c4a6e, emissiveIntensity: 0.45 });
      const matB = new THREE.MeshPhysicalMaterial({ color: 0x94a3b8, metalness: 0.65, roughness: 0.28, emissive: 0x1e293b, emissiveIntensity: 0.45 });
      const nodeMatA = new THREE.MeshStandardMaterial({ color: 0x7dd3fc, emissive: 0x0284c7, emissiveIntensity: 0.85, metalness: 0.4, roughness: 0.2 });
      const nodeMatB = new THREE.MeshStandardMaterial({ color: 0xcbd5e1, emissive: 0x334155, emissiveIntensity: 0.6, metalness: 0.45, roughness: 0.25 });
      const rungMat = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, metalness: 0.45, roughness: 0.3, emissive: 0x0f2a38, emissiveIntensity: 0.45 });

      const turns = 3.25, height = 8.6, radius = 1.26, P = 120, TAU = Math.PI * 2;
      const pt = (t, off) => { const a = t * TAU * turns + off; return new THREE.Vector3(Math.cos(a) * radius, (t - 0.5) * height, Math.sin(a) * radius); };
      class HelixCurve extends THREE.Curve {
        constructor(off) { super(); this.off = off; }
        getPoint(t, target = new THREE.Vector3()) { const a = t * TAU * turns + this.off; return target.set(Math.cos(a) * radius, (t - 0.5) * height, Math.sin(a) * radius); }
      }
      await tick();

      setLoad(0.5, 'CONSTRUYENDO DOBLE HÉLICE');
      spinGroup.add(new THREE.Mesh(new THREE.TubeGeometry(new HelixCurve(0), 480, 0.052, 12, false), matA));
      spinGroup.add(new THREE.Mesh(new THREE.TubeGeometry(new HelixCurve(Math.PI), 480, 0.052, 12, false), matB));

      const dummy = new THREE.Object3D(), UP = new THREE.Vector3(0, 1, 0);
      const halfGeo = new THREE.CylinderGeometry(0.022, 0.022, 1, 8);
      const halfA = new THREE.InstancedMesh(halfGeo, rungMat, P);
      const halfB = new THREE.InstancedMesh(halfGeo, rungMat, P);
      const nodeA = new THREE.InstancedMesh(new THREE.SphereGeometry(0.075, 14, 12), nodeMatA, P);
      const nodeB = new THREE.InstancedMesh(new THREE.SphereGeometry(0.075, 14, 12), nodeMatB, P);
      spinGroup.add(halfA, halfB, nodeA, nodeB);

      const setSeg = (m, i, p, q) => {
        const d = new THREE.Vector3().subVectors(q, p), len = d.length();
        dummy.position.copy(p).addScaledVector(d, 0.5); dummy.quaternion.setFromUnitVectors(UP, d.normalize());
        dummy.scale.set(1, len, 1); dummy.updateMatrix(); m.setMatrixAt(i, dummy.matrix);
      };
      let gcCount = 0;
      for (let i = 0; i < P; i++) {
        const t = i / (P - 1), a = pt(t, 0), b = pt(t, Math.PI), mid = a.clone().add(b).multiplyScalar(0.5);
        if (((i * 7) % 5) < 2) gcCount++;
        setSeg(halfA, i, a, a.clone().lerp(mid, 0.85)); setSeg(halfB, i, b, b.clone().lerp(mid, 0.85));
        dummy.position.copy(a); dummy.quaternion.identity(); dummy.scale.setScalar(1); dummy.updateMatrix(); nodeA.setMatrixAt(i, dummy.matrix);
        dummy.position.copy(b); dummy.updateMatrix(); nodeB.setMatrixAt(i, dummy.matrix);
      }
      document.getElementById('dnaBpRead').textContent = P;
      document.getElementById('dnaGcRead').textContent = Math.round((gcCount / P) * 100) + '%';

      setLoad(0.85, 'AÑADIENDO PARTÍCULAS');
      const pos = new Float32Array(700 * 3);
      for (let i = 0; i < 700; i++) {
        pos[i*3] = (Math.random() - 0.5) * 13;
        pos[i*3+1] = (Math.random() - 0.5) * 5.2;
        pos[i*3+2] = (Math.random() - 0.5) * 6;
      }
      const dustGeo = new THREE.BufferGeometry();
      dustGeo.setAttribute('position', new THREE.BufferAttribute(pos, 3));
      const dust = new THREE.Points(dustGeo, new THREE.PointsMaterial({ color: 0x38bdf8, size: 0.045, transparent: true, opacity: 0.55 }));
      dnaScene.add(dust);

      const scanRing = new THREE.Mesh(new THREE.TorusGeometry(1.9, 0.009, 8, 96), new THREE.MeshBasicMaterial({ color: 0x2dd4bf, transparent: true, opacity: 0.35 }));
      scanRing.rotation.x = Math.PI / 2;
      axisGroup.add(scanRing);
      // Anillos de arquitectura evolutiva: se activan progresivamente por fase.
      const evolutionRings = [];
      for (let i = 0; i < 16; i++) {
        const ringMat = new THREE.MeshStandardMaterial({ color: 0x38bdf8, emissive: 0x0369a1, emissiveIntensity: 0.75, metalness: 0.7, roughness: 0.22, transparent: true, opacity: 0.62 });
        const ring = new THREE.Mesh(new THREE.TorusGeometry(1.52 + (i % 4) * 0.13, 0.012 + (i % 3) * 0.004, 10, 96), ringMat);
        ring.rotation.x = Math.PI / 2;
        ring.position.y = (i - 7.5) * 0.48;
        ring.visible = false;
        axisGroup.add(ring);
        evolutionRings.push(ring);
      }
      const evolutionCore = new THREE.Mesh(new THREE.IcosahedronGeometry(0.34, 2), new THREE.MeshPhysicalMaterial({ color: 0x7c3aed, emissive: 0x4c1d95, emissiveIntensity: 1.2, metalness: 0.65, roughness: 0.18, transparent: true, opacity: 0.88 }));
      evolutionCore.visible = false;
      axisGroup.add(evolutionCore);

      // Interacción
      stage.addEventListener('pointerdown', e => {
        if (e.target.closest('button')) return;
        dnaDragActive = true; dnaLastX = e.clientX; dnaLastY = e.clientY;
        stage.classList.add('dragging'); stage.setPointerCapture?.(e.pointerId);
      });
      stage.addEventListener('pointermove', e => {
        const r = stage.getBoundingClientRect();
        dnaPointerX = ((e.clientX - r.left) / r.width - 0.5) * 2;
        dnaPointerY = ((e.clientY - r.top) / r.height - 0.5) * 2;
        if (!dnaDragActive) return;
        dnaTargetYaw += (e.clientX - dnaLastX) * 0.008;
        dnaTargetPitch = Math.max(-1.3, Math.min(1.3, dnaTargetPitch + (e.clientY - dnaLastY) * 0.008));
        dnaLastX = e.clientX; dnaLastY = e.clientY;
      });
      const stopDrag = () => { dnaDragActive = false; stage.classList.remove('dragging'); };
      stage.addEventListener('pointerup', stopDrag);
      stage.addEventListener('pointercancel', stopDrag);
      stage.addEventListener('wheel', e => {
        if (document.fullscreenElement !== stage) return;
        e.preventDefault(); dnaZoomTarget = Math.min(DNA_ZOOM_MAX, Math.max(DNA_ZOOM_MIN, dnaZoomTarget * Math.exp(e.deltaY * 0.0012))); dnaZoomIsDefault = false;
      }, { passive: false });

      document.getElementById('dnaZoomIn').addEventListener('click', () => { dnaZoomTarget = Math.max(DNA_ZOOM_MIN, dnaZoomTarget * 0.82); dnaZoomIsDefault = false; });
      document.getElementById('dnaZoomOut').addEventListener('click', () => { dnaZoomTarget = Math.min(DNA_ZOOM_MAX, dnaZoomTarget * 1.22); dnaZoomIsDefault = false; });
      document.getElementById('dnaZoomReset').addEventListener('click', () => { dnaTargetYaw = 0; dnaTargetPitch = 0; dnaZoomTarget = dnaDefaultZoom(); dnaZoomIsDefault = true; });
      document.getElementById('dnaPauseBtn').addEventListener('click', e => { dnaPaused = !dnaPaused; e.target.textContent = dnaPaused ? 'REANUDAR' : 'PAUSAR'; });
      document.getElementById('dnaFullscreenBtn').addEventListener('click', async () => {
        try { if (!document.fullscreenElement) await stage.requestFullscreen(); else await document.exitFullscreen(); } catch {}
      });
      document.addEventListener('fullscreenchange', () => {
        document.getElementById('dnaFullscreenBtn').textContent = document.fullscreenElement === stage ? 'SALIR' : 'FULLSCREEN';
        resizeDNA();
      });
      window.addEventListener('resize', resizeDNA);

      const clock = new THREE.Clock();
      let time = 0, spin = 0;
      const zoomEl = document.getElementById('dnaZoomLevel'), rotEl = document.getElementById('dnaRotRead');

      function animate() {
        requestAnimationFrame(animate);
        const dt = Math.min(clock.getDelta(), 0.05);
        if (stage.clientWidth === 0) return;
        if (!dnaPaused && state.settings.anim) { time += dt; spin += dt * 0.28; }
        dnaYaw += (dnaTargetYaw - dnaYaw) * 0.12;
        dnaPitch += (dnaTargetPitch - dnaPitch) * 0.12;
        dnaGroup.rotation.y = dnaYaw + dnaPointerX * 0.08;
        dnaGroup.rotation.x = dnaPitch + dnaPointerY * 0.04;
        spinGroup.rotation.y = spin;
        scanRing.position.y = Math.sin(time * 0.4) * (height / 2 - 0.3);
        dust.rotation.y = time * 0.03;
        keyLight.position.set(Math.cos(time * 0.45) * 4, 2.5, 4);

        const pal = DNA_TIERS[dnaTierIdx].colors;
        evolutionRings.forEach((ring, i) => {
          ring.visible = dnaTierIdx >= Math.min(31, 3 + i * 2);
          ring.material.color.lerp(new THREE.Color(pal.a), 0.045);
          ring.material.emissive.lerp(new THREE.Color(pal.ea), 0.045);
          ring.rotation.z = Math.sin(time * 0.22 + i * 0.4) * 0.14;
        });
        evolutionCore.visible = dnaTierIdx >= 24;
        evolutionCore.material.color.lerp(new THREE.Color(pal.b), 0.04);
        evolutionCore.material.emissive.lerp(new THREE.Color(pal.eb), 0.04);
        evolutionCore.rotation.x = time * 0.24;
        evolutionCore.rotation.y = time * 0.32;
        evolutionCore.scale.setScalar(1 + Math.sin(time * 1.7) * 0.08);
        matA.color.lerp(new THREE.Color(pal.a), 0.04);
        matB.color.lerp(new THREE.Color(pal.b), 0.04);
        matA.emissive.lerp(new THREE.Color(pal.ea), 0.04);
        matB.emissive.lerp(new THREE.Color(pal.eb), 0.04);
        nodeMatA.color.lerp(new THREE.Color(pal.a), 0.04);

        if (dnaZoomIsDefault) dnaZoomTarget = dnaDefaultZoom();
        dnaZoom += (dnaZoomTarget - dnaZoom) * 0.12;
        dnaCamera.position.z = dnaZoom;
        if (zoomEl) zoomEl.textContent = Math.round((dnaDefaultZoom() / dnaZoom) * 100) + '%';
        if (rotEl) rotEl.textContent = String(Math.floor(((spin * 180 / Math.PI) % 360 + 360) % 360)).padStart(3, '0') + '°';

        dnaRenderer.render(dnaScene, dnaCamera);
      }
      setLoad(1, 'SECUENCIA LISTA');
      document.getElementById('dnaLoader').classList.add('done');
      animate();
    } catch (err) {
      console.error('Error 3D DNA:', err);
      setLoad(0, 'ERROR AL INICIAR EL ADN 3D');
    }
  }

  /* =========================================================
     KNOWLEDGE CORE · catálogo de temas científicos sugeridos
     ========================================================= */
  const RESEARCH_TOPICS = [
    ['Física','Mecánica clásica: leyes de Newton','intro','Fuerza, masa, aceleración y movimiento.','¿Cómo se predice el movimiento de un objeto?',['Fuerza neta','Inercia','Aceleración','Leyes de Newton'],'Cinemática → dinámica → energía y momentum'],
    ['Física','Trabajo, energía y conservación','intro','La energía cambia de forma, pero en un sistema aislado se conserva.','¿Cómo se relacionan trabajo, energía y movimiento?',['Trabajo mecánico','Energía cinética','Energía potencial','Conservación'],'Fuerzas → trabajo → energía'],
    ['Física','Ondas, sonido y resonancia','intro','Estudia cómo se propagan perturbaciones y cómo interactúan con sistemas.','¿Por qué algunos objetos vibran con amplitud grande?',['Frecuencia','Longitud de onda','Amplitud','Resonancia'],'Oscilaciones → ondas → interferencia'],
    ['Física','Electricidad y circuitos','intro','Conceptos básicos de carga, corriente, voltaje y resistencia.','¿Qué determina la corriente en un circuito simple?',['Carga','Voltaje','Resistencia','Ley de Ohm'],'Carga → circuitos → electromagnetismo'],
    ['Física','Magnetismo y electromagnetismo','intermediate','Campos eléctricos y magnéticos y su vínculo con cargas en movimiento.','¿Cómo puede la electricidad producir magnetismo?',['Campo magnético','Inducción','Flujo','Fuerza de Lorentz'],'Circuitos → campos → inducción'],
    ['Física','Termodinámica y entropía','intermediate','Analiza calor, trabajo, energía interna y procesos irreversibles.','¿Qué significa que la entropía de un sistema aislado no disminuya?',['Temperatura','Calor','Entropía','Energía interna'],'Energía → gases → leyes termodinámicas'],
    ['Física','Relatividad especial: espacio y tiempo','advanced','Describe el espacio-tiempo cuando las velocidades son comparables a la luz.','¿Por qué mediciones de tiempo pueden depender del observador?',['Postulados','Dilatación temporal','Simultaneidad','Espacio-tiempo'],'Ondas → velocidad de la luz → relatividad'],
    ['Física','Fundamentos de mecánica cuántica','advanced','Introducción a estados cuánticos, medición y probabilidades.','¿Qué representa una función de onda?',['Superposición','Estado','Probabilidad','Medición'],'Ondas → experimentos → formalismo cuántico'],
    ['Física','Física de partículas y modelo estándar','advanced','Mapa de partículas elementales y sus interacciones conocidas.','¿Cómo organiza el modelo estándar las partículas?',['Quarks','Leptones','Bosones','Interacciones'],'Átomos → campos → partículas'],
    ['Química','Estructura atómica y tabla periódica','intro','Relaciona protones, neutrones, electrones y propiedades periódicas.','¿Qué explica que elementos de una misma familia se parezcan?',['Número atómico','Electrones de valencia','Periodos','Grupos'],'Átomo → electrones → periodicidad'],
    ['Química','Enlaces químicos y moléculas','intro','Explica cómo los átomos forman estructuras estables.','¿Qué diferencia un enlace iónico de uno covalente?',['Electronegatividad','Iones','Compartición','Polaridad'],'Átomos → valencia → enlaces'],
    ['Química','Reacciones químicas y estequiometría','intro','Representa transformaciones químicas y relaciones cuantitativas.','¿Cómo se conserva la materia en una reacción?',['Reactivos','Productos','Balanceo','Mol'],'Símbolos → ecuaciones → cantidades'],
    ['Química','Ácidos, bases y pH','intro','Explora acidez, basicidad y escala de pH.','¿Qué informa el pH de una solución?',['H⁺','OH⁻','Indicadores','Neutralización'],'Soluciones → iones → pH'],
    ['Química','Química orgánica y grupos funcionales','intermediate','Estudia compuestos de carbono y sus estructuras.','¿Cómo influye un grupo funcional en las propiedades de una molécula?',['Carbono','Hidrocarburos','Alcoholes','Isomería'],'Enlaces → carbono → funciones'],
    ['Química','Electroquímica y baterías','intermediate','Vincula reacciones redox con corriente eléctrica.','¿Cómo transforma una batería energía química en eléctrica?',['Oxidación','Reducción','Electrodos','Potencial'],'Redox → celdas → baterías'],
    ['Química','Polímeros y materiales','intermediate','Examina macromoléculas y materiales como plásticos y fibras.','¿Cómo cambia una propiedad al variar la estructura de un polímero?',['Monómeros','Cadena','Termoplástico','Elastómero'],'Moléculas → polímeros → materiales'],
    ['Biología','La célula: estructura y funciones','intro','La célula es una unidad básica de organización de los seres vivos.','¿Cómo cooperan los organelos para mantener una célula?',['Membrana','Núcleo','Mitocondria','Ribosomas'],'Microscopía → organelos → metabolismo'],
    ['Biología','ADN, ARN y síntesis de proteínas','intro','Describe el flujo de información genética en sistemas celulares.','¿Cómo se convierte información del ADN en una proteína?',['ADN','Transcripción','ARN','Traducción'],'Células → genética → expresión génica'],
    ['Biología','Genética y herencia','intro','Estudia la transmisión de rasgos y la variación heredable.','¿Cómo se relacionan genes, alelos y rasgos?',['Genes','Alelos','Genotipo','Fenotipo'],'ADN → cromosomas → herencia'],
    ['Biología','Evolución y selección natural','intro','Explica cambios poblacionales a través de generaciones.','¿Cómo puede una variación heredable cambiar su frecuencia?',['Variación','Selección','Adaptación','Población'],'Herencia → variación → selección'],
    ['Biología','Ecología y redes tróficas','intro','Analiza relaciones entre organismos y entorno.','¿Qué consecuencias puede tener alterar una especie clave?',['Ecosistema','Nicho','Energía','Biodiversidad'],'Organismos → poblaciones → ecosistemas'],
    ['Biología','Microbiología y microorganismos','intermediate','Explora bacterias, arqueas, hongos microscópicos y virus desde una perspectiva científica.','¿Qué condiciones influyen en el crecimiento microbiano?',['Microbios','Cultivo','Metabolismo','Microscopía'],'Células → diversidad → microbiología'],
    ['Biología','Sistema nervioso y neuronas','intermediate','Estudia cómo neuronas y redes transmiten y procesan señales.','¿Cómo se comunica una neurona con otra?',['Potencial de acción','Sinapsis','Neurotransmisor','Red neuronal'],'Células → electricidad → neurobiología'],
    ['Astronomía','Sistema solar y formación planetaria','intro','Panorama de planetas, lunas y cuerpos menores.','¿Qué evidencias explican la formación del sistema solar?',['Nebulosa','Órbitas','Planetesimales','Gravedad'],'Tierra → planetas → formación'],
    ['Astronomía','Estrellas: nacimiento, vida y evolución','intermediate','Las estrellas cambian según masa, composición y etapa evolutiva.','¿Por qué la masa inicial influye tanto en el destino estelar?',['Fusión','Secuencia principal','Supernova','Enana blanca'],'Gravedad → fusión → evolución estelar'],
    ['Astronomía','Galaxias y estructura del universo','intermediate','Investiga galaxias y organización a gran escala del cosmos.','¿Qué evidencia permite inferir la estructura de una galaxia?',['Estrellas','Materia interestelar','Galaxias','Cúmulos'],'Estrellas → galaxias → cosmología'],
    ['Astronomía','Exoplanetas y búsqueda de vida','intermediate','Métodos para detectar planetas fuera del sistema solar.','¿Qué puede y qué no puede decir la zona habitable?',['Tránsito','Velocidad radial','Atmósfera','Habitabilidad'],'Planetas → detección → astrobiología'],
    ['Astronomía','Big Bang y expansión cósmica','advanced','Modelo cosmológico que explica la expansión y evolución temprana.','¿Qué observaciones apoyan la expansión del universo?',['Corrimiento al rojo','CMB','Expansión','Nucleosíntesis'],'Relatividad → observaciones → cosmología'],
    ['Matemáticas','Álgebra y funciones','intro','Representa relaciones mediante expresiones, variables y funciones.','¿Cómo describir una relación entre dos cantidades?',['Variables','Ecuaciones','Funciones','Gráficas'],'Aritmética → álgebra → funciones'],
    ['Matemáticas','Geometría, simetría y transformaciones','intro','Estudia formas, relaciones espaciales y cambios geométricos.','¿Qué transformaciones conservan distancias o ángulos?',['Polígonos','Simetría','Rotación','Traslación'],'Figuras → coordenadas → transformaciones'],
    ['Matemáticas','Probabilidad y estadística','intro','Herramientas para cuantificar incertidumbre y analizar datos.','¿Cómo distinguir una tendencia real de variación aleatoria?',['Muestra','Media','Distribución','Probabilidad'],'Datos → resumen → inferencia'],
    ['Matemáticas','Lógica formal y demostraciones','intermediate','Estudia argumentos válidos, proposiciones y pruebas.','¿Qué hace que una conclusión se siga necesariamente de premisas?',['Proposición','Implicación','Cuantificadores','Demostración'],'Argumentos → lógica → pruebas'],
    ['Matemáticas','Cálculo: límites y derivadas','advanced','Analiza cambio instantáneo y comportamiento de funciones.','¿Cómo se define matemáticamente una tasa de cambio instantánea?',['Límite','Continuidad','Derivada','Pendiente'],'Funciones → límites → derivadas'],
    ['Matemáticas','Fractales y sistemas dinámicos','advanced','Patrones iterativos y comportamientos que emergen de reglas simples.','¿Cómo puede una regla sencilla producir un patrón complejo?',['Iteración','Autosimilitud','Caos','Atractores'],'Funciones → recurrencia → dinámica'],
    ['Ingeniería','Diseño de mecanismos y engranajes','intro','Estudia transmisión y transformación del movimiento mecánico.','¿Cómo cambian velocidad y torque en un tren de engranajes?',['Relación de transmisión','Torque','Ejes','Mecanismo'],'Movimiento → máquinas simples → mecanismos'],
    ['Ingeniería','Arduino y sistemas electrónicos','intro','Introducción a sensores, actuadores, entradas y salidas.','¿Cómo convierte un microcontrolador una lectura en una acción?',['GPIO','Sensor','Actuador','Programa'],'Circuitos → lógica → prototipos'],
    ['Ingeniería','Robótica: sensores y control','intermediate','Integra percepción, movimiento y control de robots.','¿Cómo corrige un robot su movimiento usando retroalimentación?',['Sensores','Actuadores','Control','Feedback'],'Electrónica → programación → control'],
    ['Ingeniería','CAD y diseño 3D','intro','Modelado digital de piezas y ensamblajes para fabricación.','¿Qué restricciones hacen que un modelo sea imprimible y funcional?',['Sketch','Extrusión','Tolerancia','Ensamblaje'],'Geometría → CAD → prototipado'],
    ['Ingeniería','Impresión 3D y fabricación aditiva','intro','Construye objetos capa a capa a partir de modelos digitales.','¿Cómo influyen orientación, material y geometría en una pieza?',['Slicer','Capas','Infill','Soportes'],'CAD → materiales → fabricación'],
    ['Ingeniería','Materiales: resistencia y propiedades','intermediate','Relaciona microestructura con comportamiento mecánico.','¿Por qué dos materiales pueden responder distinto a la misma carga?',['Tensión','Deformación','Dureza','Fatiga'],'Estructura → propiedades → ensayos'],
    ['Computación','Fundamentos de programación','intro','Diseña instrucciones, variables, condiciones y ciclos.','¿Cómo dividir un problema en pasos que una computadora ejecute?',['Variables','Condiciones','Bucles','Funciones'],'Algoritmos → pseudocódigo → código'],
    ['Computación','Algoritmos y estructuras de datos','intermediate','Organiza información y compara estrategias de resolución.','¿Cómo influye una estructura de datos en eficiencia y claridad?',['Listas','Árboles','Grafos','Complejidad'],'Programación → estructuras → análisis'],
    ['Computación','Inteligencia artificial y aprendizaje automático','intermediate','Modelos que identifican patrones a partir de datos.','¿Qué diferencia entrenamiento, validación y prueba?',['Datos','Modelo','Sesgo','Generalización'],'Programación → estadística → ML'],
    ['Computación','Ciberseguridad defensiva y privacidad','intermediate','Principios para proteger sistemas, cuentas y datos.','¿Qué prácticas reducen riesgos digitales comunes?',['Autenticación','Cifrado','Actualizaciones','Amenazas'],'Redes → seguridad → defensa'],
    ['Computación','Computación cuántica: conceptos básicos','advanced','Introducción a qubits, medición y puertas cuánticas.','¿En qué se diferencia un qubit de un bit clásico?',['Qubit','Superposición','Entrelazamiento','Puertas'],'Álgebra lineal → cuántica → circuitos'],
    ['Neurociencia','Memoria, atención y aprendizaje','intro','Investiga procesos cognitivos de codificación y recuperación.','¿Qué estrategias favorecen recordar lo aprendido a largo plazo?',['Atención','Codificación','Recuperación','Práctica espaciada'],'Cerebro → cognición → aprendizaje'],
    ['Neurociencia','Plasticidad cerebral','intermediate','Cambios funcionales y estructurales en redes neuronales.','¿Cómo se modifican conexiones con experiencia y práctica?',['Sinapsis','Plasticidad','Experiencia','Consolidación'],'Neuronas → redes → plasticidad'],
    ['Ciencias de la Tierra','Tectónica de placas y geología','intro','Explica la dinámica de la litosfera y procesos geológicos.','¿Qué evidencia apoya que las placas se desplazan?',['Placas','Convección','Sismos','Volcanes'],'Minerales → rocas → tectónica'],
    ['Ciencias de la Tierra','Clima, atmósfera y cambio climático','intermediate','Estudia balance energético, atmósfera y variaciones del clima.','¿Cómo se evalúa la influencia de distintos factores en el clima?',['Radiación','Gases de efecto invernadero','Ciclo del carbono','Modelos'],'Tiempo atmosférico → clima → sistema terrestre'],
    ['Filosofía científica','Método científico y diseño experimental','intro','Formulación de preguntas, hipótesis, pruebas y análisis.','¿Qué vuelve comprobable una hipótesis?',['Hipótesis','Variables','Control','Reproducibilidad'],'Observación → hipótesis → experimentación'],
    ['Filosofía científica','Pensamiento crítico y falacias','intro','Evalúa argumentos y detecta errores comunes de razonamiento.','¿Cómo separar evidencia, interpretación y opinión?',['Premisas','Conclusión','Falacias','Evidencia'],'Lógica → argumentos → evaluación'],
    ['Ciencia de frontera','Materia oscura: evidencias y preguntas abiertas','advanced','Tema activo: hay evidencias gravitacionales, pero su naturaleza sigue sin determinarse.','¿Qué observaciones motivan la hipótesis de materia oscura?',['Curvas de rotación','Lentes gravitacionales','Cosmología','Hipótesis'],'Gravedad → galaxias → investigación actual'],
    ['Ciencia de frontera','Fusión nuclear: fundamentos y retos','advanced','Investiga procesos de fusión y desafíos para obtener energía útil.','¿Qué condiciones físicas requiere sostener la fusión?',['Plasma','Confinamiento','Temperatura','Balance energético'],'Núcleos → plasma → energía'],
    ['Ciencia de frontera','Bioética y límites de la biotecnología','intermediate','Analiza implicaciones sociales, éticas y científicas de la biotecnología.','¿Cómo se equilibran beneficios, riesgos, equidad y consentimiento?',['Ética','Riesgo','Consentimiento','Equidad'],'Biología → evidencia → deliberación ética']
  ];

  function renderResearch() {
    const search = (document.getElementById('researchSearch')?.value || '').trim().toLowerCase();
    const category = document.getElementById('researchCategory')?.value || 'all';
    const difficulty = document.getElementById('researchDifficulty')?.value || 'all';
    const filtered = RESEARCH_TOPICS.filter(t => (category === 'all' || t[0] === category) && (difficulty === 'all' || t[2] === difficulty) && t.slice(0,4).join(' ').toLowerCase().includes(search));
    const grid = document.getElementById('researchGrid'); if (!grid) return;
    document.getElementById('researchCount').textContent = filtered.length + (filtered.length === 1 ? ' tema' : ' temas');
    grid.innerHTML = filtered.map(t => { const idx=RESEARCH_TOPICS.indexOf(t); return `<article class="research-card"><div class="research-tag">${esc(t[0])} · ${t[2]==='intro'?'INTRO':t[2]==='intermediate'?'INTERMEDIO':'AVANZADO'}</div><h3>${esc(t[1])}</h3><p>${esc(t[3])}</p><button class="btn btn-secondary btn-sm" onclick="app.openResearchTopic(${idx})">Abrir ficha</button></article>`; }).join('') || '<div class="empty-state" style="grid-column:1/-1;">No se encontraron temas con esos filtros. Prueba otra búsqueda.</div>';
  }

  function renderResearchCategories() {
    const sel=document.getElementById('researchCategory'); if(!sel) return;
    const categories=[...new Set(RESEARCH_TOPICS.map(t=>t[0]))].sort((a,b)=>a.localeCompare(b,'es'));
    sel.innerHTML='<option value="all">Todas las disciplinas</option>'+categories.map(c=>`<option value="${esc(c)}">${esc(c)}</option>`).join('');
  }

  function openResearchTopic(index) {
    const t=RESEARCH_TOPICS[index]; if(!t) return;
    const detail=document.getElementById('researchDetail');
    detail.innerHTML=`<div class="tag teal">${esc(t[0])} · RESEARCH NOTE</div><h2>${esc(t[1])}</h2><p>${esc(t[3])}</p><h3>Pregunta guía</h3><p>${esc(t[4])}</p><h3>Conceptos clave</h3><div class="concept-list">${t[5].map(c=>`<span class="concept-chip">${esc(c)}</span>`).join('')}</div><h3>Ruta sugerida</h3><p>${esc(t[6])}</p><p style="font-size:11px;opacity:.8">Esta ficha es una guía inicial de estudio, no una fuente científica primaria. Para una investigación formal, contrasta con libros de texto y fuentes académicas confiables.</p>`;
    detail.scrollIntoView({behavior:'smooth',block:'start'});
  }

  function renderDNATierGallery(info) {
    const grid=document.getElementById('dnaTierGallery'); if(!grid) return;
    const current=info.dnaTierIdx;
    grid.innerHTML=DNA_TIERS.map((tier,i)=>{const unlocked=i<=current;const requiredLevel=1+i*3;return `<div class="dna-tier-card ${unlocked?'unlocked':'locked'} ${i===current?'current':''}"><div class="tier-num">PHASE ${String(i+1).padStart(2,'0')} / 33</div><strong>${esc(tier.name)}</strong><small>${unlocked?(i===current?'FASE ACTUAL · ':'DESBLOQUEADA · ')+'LV. '+String(requiredLevel).padStart(2,'0'):'BLOQUEADA · LV. '+String(requiredLevel).padStart(2,'0')}</small></div>`}).join('');
  }

  /* =========================================================
     8. EVENTOS & EXPORT/IMPORT/RESET
     ========================================================= */
  function wire() {
    document.querySelectorAll('.nav-button').forEach(btn => {
      btn.addEventListener('click', () => navigate(btn.dataset.module));
    });
    document.querySelectorAll('#trainingTabs .tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('#trainingTabs .tab-btn').forEach(x => x.classList.remove('active'));
        btn.classList.add('active');
        renderTrainingGrid(btn.dataset.cat);
      });
    });
    renderResearchCategories();
    renderResearch();
    document.getElementById('researchSearch').addEventListener('input', renderResearch);
    document.getElementById('researchCategory').addEventListener('change', renderResearch);
    document.getElementById('researchDifficulty').addEventListener('change', renderResearch);
    document.getElementById('modClose').addEventListener('click', closeModal);
    document.getElementById('activityModal').addEventListener('click', e => { if (e.target.id === 'activityModal') closeModal(); });
    document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModal(); });

    // Settings
    document.getElementById('cfgSound').addEventListener('change', e => { state.settings.sound = e.target.checked; saveState(); });
    document.getElementById('cfgAnim').addEventListener('change', e => { state.settings.anim = e.target.checked; saveState(); renderAll(); });
    document.getElementById('cfgIntensity').addEventListener('change', e => { state.settings.intensity = e.target.value; saveState(); renderAll(); });
    document.getElementById('cfgDiff').addEventListener('change', e => { state.settings.diff = e.target.value; saveState(); renderAll(); });

    document.getElementById('btnExport').addEventListener('click', () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `homo-novus-backup-${todayStr()}.json`;
      a.click();
      setTimeout(() => URL.revokeObjectURL(a.href), 1500);
      notify('Respaldo exportado', 'Archivo JSON descargado correctamente.', 'ok');
    });

    document.getElementById('btnImport').addEventListener('click', () => document.getElementById('importFile').click());
    document.getElementById('importFile').addEventListener('change', e => {
      const file = e.target.files[0]; if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const data = JSON.parse(String(reader.result));
          if (typeof data.xp !== 'number' || !data.completedIds) throw new Error('Formato inválido');
          state = { ...defaultState(), ...data, settings: { ...defaultState().settings, ...(data.settings || {}) } };
          saveState(); renderAll();
          notify('Respaldo importado', 'Tu progreso ha sido restaurado.', 'ok');
        } catch {
          notify('Error al importar', 'El archivo no es un respaldo JSON válido de HOMO NOVUS.', 'err');
        }
      };
      reader.readAsText(file);
      e.target.value = '';
    });

    document.getElementById('btnReset').addEventListener('click', () => {
      if (!confirm('¿Estás seguro de que deseas borrar TODO tu progreso de HOMO NOVUS? Esta acción no se puede deshacer.')) return;
      state = defaultState(); saveState(); renderAll();
      notify('Progreso reiniciado', 'El sistema ha vuelto al estado inicial.', 'warn');
    });
  }

  window.app = {
    navigate,
    openActivity,
    openResearchTopic,
    closeModal,
    goTraining: cat => {
      navigate('training');
      document.querySelectorAll('#trainingTabs .tab-btn').forEach(b => b.classList.toggle('active', b.dataset.cat === cat));
      renderTrainingGrid(cat);
    }
  };

  wire();
  renderAll();
})();
</script>
</body>
</html>
