<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<meta name="theme-color" content="#161D1A" />
<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-title" content="Day Console" />
<title>Day Console</title>
<style>
  :root{
    --paper:#F4F5F2; --card:#FFFFFF; --ink:#161D1A; --ink-soft:#5C6B66;
    --line:#E5E8E3; --line-strong:#CFD4CE;
    --teal:#0E7C6B; --green:#2F7D4F; --amber:#B9791B; --red:#BE4138; --slate:#647772;
    --teal-bg:#E2F1EE; --green-bg:#E4F0E8; --amber-bg:#F7ECDA; --red-bg:#F7E4E2; --slate-bg:#EBEEEC;
    --sans:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,system-ui,sans-serif;
    --mono:"SF Mono",ui-monospace,"Cascadia Code","Roboto Mono",Menlo,Consolas,monospace;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;}
  body{font-family:var(--sans);color:var(--ink);background:var(--paper);
    -webkit-font-smoothing:antialiased;min-height:100vh;}
  button{font-family:inherit;cursor:pointer;}
  .wrap{max-width:1040px;margin:0 auto;padding:20px;}
  .icn{display:inline-flex;width:1em;height:1em;vertical-align:-.12em;}
  .icn svg{width:100%;height:100%;}

  /* header */
  .head{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:16px;}
  .brand{display:flex;align-items:center;gap:11px;}
  .logo{width:34px;height:34px;border-radius:9px;display:grid;place-items:center;background:var(--ink);color:#EAF3F0;flex:none;font-size:18px;}
  .title{font-size:15px;font-weight:800;letter-spacing:.14em;}
  .sub{font-size:12.5px;color:var(--ink-soft);margin-top:1px;}
  .head-act{display:flex;align-items:center;gap:7px;}
  .add{display:inline-flex;align-items:center;gap:6px;background:var(--ink);color:#EAF3F0;border:none;border-radius:9px;padding:10px 14px;font-size:13px;font-weight:650;transition:transform .12s,background .15s;}
  .add:hover{background:#0c1411;}
  .add:active{transform:scale(.97);}
  .add.sm{padding:8px 13px;margin-top:6px;}
  .menu-btn{width:38px;height:38px;border-radius:9px;border:1px solid var(--line);background:var(--card);color:var(--ink-soft);display:grid;place-items:center;font-size:17px;transition:all .14s;}
  .menu-btn:hover{border-color:var(--line-strong);color:var(--ink);}
  .menu-wrap{position:relative;}
  .menu{position:absolute;right:0;top:44px;background:var(--card);border:1px solid var(--line-strong);border-radius:11px;box-shadow:0 12px 32px rgba(18,24,21,.16);padding:5px;min-width:182px;z-index:20;display:none;}
  .menu.open{display:block;animation:pop .14s ease;}
  .menu button{display:flex;align-items:center;gap:9px;width:100%;background:none;border:none;border-radius:7px;padding:9px 11px;font-size:13px;color:var(--ink);text-align:left;}
  .menu button:hover{background:var(--paper);}
  .menu button.danger{color:var(--red);}
  .menu hr{border:none;border-top:1px solid var(--line);margin:4px 6px;}

  /* meter */
  .meter{background:var(--card);border:1px solid var(--line);border-radius:13px;padding:15px 17px;margin-bottom:12px;}
  .meter-top{display:flex;align-items:baseline;gap:9px;margin-bottom:11px;}
  .meter-read{font-family:var(--mono);font-size:23px;font-weight:700;letter-spacing:-.02em;}
  .meter-slash{color:var(--line-strong);margin:0 1px;}
  .meter-cap{font-size:12px;color:var(--ink-soft);letter-spacing:.04em;text-transform:uppercase;}
  .meter-pct{margin-left:auto;font-family:var(--mono);font-size:23px;font-weight:700;color:var(--teal);}
  .meter-pctsign{font-size:14px;margin-left:1px;}
  .strip{display:flex;gap:3px;height:26px;}
  .tick{flex:1 1 0;min-width:0;border-radius:3px;transition:opacity .2s;}
  .tick:hover{opacity:.6;}
  .strip-empty{flex:1;border-radius:5px;background:repeating-linear-gradient(90deg,var(--line) 0 14px,transparent 14px 22px);opacity:.6;}

  /* alert */
  .alert{display:flex;align-items:center;gap:9px;background:var(--amber-bg);color:#7a4f0f;border:1px solid #ecd6ad;border-radius:11px;padding:10px 14px;margin-bottom:12px;font-size:13px;}
  .alert b{font-family:var(--mono);}
  .alert-red{color:var(--red);font-weight:600;}
  .alert-go{margin-left:auto;background:#fff;border:1px solid #e2c896;color:#7a4f0f;border-radius:7px;padding:5px 12px;font-size:12px;font-weight:650;}
  .alert-go:hover{background:#fffaf1;}

  /* grid */
  .grid{display:grid;grid-template-columns:268px 1fr;gap:12px;align-items:start;}
  .rail{display:flex;flex-direction:column;gap:12px;}
  .tiles{display:grid;grid-template-columns:1fr 1fr;gap:8px;}
  .tile{background:var(--card);border:1px solid var(--line);border-radius:11px;padding:11px 12px;display:flex;flex-direction:column;align-items:flex-start;gap:1px;text-align:left;transition:border-color .15s,box-shadow .15s;position:relative;overflow:hidden;}
  .tile::before{content:"";position:absolute;left:0;top:0;bottom:0;width:3px;background:var(--tc);opacity:0;transition:opacity .15s;}
  .tile:hover{border-color:var(--line-strong);}
  .tile.on{box-shadow:0 0 0 1px var(--tc) inset;border-color:var(--tc);}
  .tile.on::before{opacity:1;}
  .tile-ico{margin-bottom:3px;font-size:13px;}
  .tile-n{font-family:var(--mono);font-size:22px;font-weight:700;line-height:1;}
  .tile-l{font-size:11.5px;color:var(--ink-soft);letter-spacing:.03em;text-transform:uppercase;}

  .card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:13px 14px;}
  .card-h{font-size:11.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--ink-soft);margin-bottom:8px;}
  .card-empty{font-size:12.5px;color:var(--ink-soft);padding:14px 0;text-align:center;}
  .donut{display:flex;flex-direction:column;gap:8px;align-items:center;}
  .donut svg{display:block;}
  .legend{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:5px;width:100%;}
  .legend li{display:flex;align-items:center;gap:7px;font-size:12.5px;}
  .legend b{margin-left:auto;font-family:var(--mono);font-weight:600;}
  .dot{width:9px;height:9px;border-radius:3px;flex:none;}

  .week{display:flex;gap:6px;align-items:flex-end;height:84px;padding-top:4px;}
  .wk-col{flex:1;display:flex;flex-direction:column;align-items:center;gap:5px;height:100%;}
  .wk-wrap{flex:1;width:100%;display:flex;align-items:flex-end;justify-content:center;}
  .wk-bar{width:60%;min-height:3px;background:var(--teal);border-radius:4px 4px 2px 2px;position:relative;display:flex;justify-content:center;transition:height .3s;opacity:.55;}
  .wk-bar.today{opacity:1;}
  .wk-n{position:absolute;top:-15px;font-family:var(--mono);font-size:10.5px;color:var(--ink-soft);}
  .wk-lab{font-size:10.5px;color:var(--ink-soft);text-transform:uppercase;}
  .wk-lab.today{color:var(--teal);font-weight:700;}

  /* main */
  .main{min-width:0;}
  .filters{display:flex;gap:6px;margin-bottom:11px;overflow-x:auto;padding-bottom:2px;}
  .fbtn{flex:none;background:var(--card);border:1px solid var(--line);border-radius:8px;padding:7px 12px;font-size:12.5px;font-weight:600;color:var(--ink-soft);display:inline-flex;align-items:center;gap:6px;transition:all .14s;}
  .fbtn:hover{border-color:var(--line-strong);color:var(--ink);}
  .fbtn.on{background:var(--ink);color:#EAF3F0;border-color:var(--ink);}
  .fbtn-n{font-family:var(--mono);font-size:11px;opacity:.7;}

  .list{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:8px;}
  .row{background:var(--card);border:1px solid var(--line);border-radius:12px;transition:border-color .15s,box-shadow .15s;}
  .row:hover{border-color:var(--line-strong);box-shadow:0 2px 10px rgba(20,30,25,.04);}
  .row.done{opacity:.62;}
  .row-main{display:flex;align-items:flex-start;gap:11px;padding:13px;}
  .check{flex:none;width:26px;height:26px;border-radius:8px;border:1.6px solid var(--line-strong);background:var(--card);display:grid;place-items:center;color:#fff;margin-top:1px;transition:all .15s;}
  .check:hover{border-color:var(--sc);}
  .row.done .check{background:var(--green);border-color:var(--green);}
  .led{width:9px;height:9px;border-radius:50%;}
  .row-body{flex:1;min-width:0;cursor:pointer;}
  .row-title{font-size:14px;font-weight:600;line-height:1.3;word-break:break-word;}
  .row.done .row-title{text-decoration:line-through;text-decoration-color:var(--line-strong);}
  .note-flag{color:var(--ink-soft);font-weight:700;margin-left:5px;}
  .row-meta{display:flex;align-items:center;gap:7px;margin-top:6px;flex-wrap:wrap;}
  .chip{font-size:11px;font-weight:700;padding:3px 8px;border-radius:6px;}
  .due{display:inline-flex;align-items:center;gap:3px;font-size:11.5px;color:var(--ink-soft);font-family:var(--mono);}
  .due.late{color:var(--red);font-weight:600;}
  .due.soon{color:var(--amber);font-weight:600;}
  .pct{font-family:var(--mono);font-size:11.5px;color:var(--ink-soft);}
  .prog{height:4px;background:var(--line);border-radius:3px;margin-top:9px;overflow:hidden;}
  .prog-fill{height:100%;border-radius:3px;transition:width .25s;}
  .row-act{display:flex;gap:1px;flex:none;}
  .iconb{width:30px;height:30px;border-radius:7px;border:none;background:transparent;color:var(--ink-soft);display:grid;place-items:center;transition:all .14s;font-size:14px;}
  .iconb:hover{background:var(--paper);color:var(--ink);}

  .exp{border-top:1px solid var(--line);padding:13px;display:flex;flex-direction:column;gap:11px;}
  .slide{display:flex;flex-direction:column;gap:7px;}
  .slide-lab{font-size:12px;color:var(--ink-soft);}
  .slide-lab b{color:var(--ink);font-family:var(--mono);}
  input[type=range]{width:100%;}
  .notes{display:flex;flex-direction:column;gap:0;}
  .notes .empty{color:var(--ink-soft);font-style:italic;font-size:13px;margin:0 0 2px;}
  .nlog{list-style:none;margin:0 0 4px;padding:0;display:flex;flex-direction:column;}
  .nitem{display:flex;gap:9px;padding:8px 0;border-bottom:1px solid var(--line);position:relative;}
  .nitem:last-child{border-bottom:none;}
  .nitem-rail{flex:none;width:9px;display:flex;flex-direction:column;align-items:center;padding-top:4px;}
  .nitem-dot{width:7px;height:7px;border-radius:50%;background:var(--teal);flex:none;}
  .nitem-line{flex:1;width:1.5px;background:var(--line);margin-top:3px;}
  .nitem:last-child .nitem-line{display:none;}
  .nitem-body{flex:1;min-width:0;}
  .nitem-txt{font-size:13px;line-height:1.5;white-space:pre-wrap;word-break:break-word;}
  .nitem-time{font-family:var(--mono);font-size:10.5px;color:var(--ink-soft);margin-top:3px;letter-spacing:.02em;}
  .nitem-del{flex:none;width:24px;height:24px;border:none;background:transparent;color:transparent;border-radius:6px;display:grid;place-items:center;font-size:12px;transition:all .14s;}
  .nitem:hover .nitem-del{color:var(--ink-soft);}
  .nitem-del:hover{background:var(--paper);color:var(--red)!important;}
  .naddr{display:flex;gap:7px;margin-top:6px;}
  .naddr input{flex:1;font-family:inherit;font-size:13px;color:var(--ink);background:var(--paper);border:1.5px solid var(--line);border-radius:8px;padding:8px 11px;outline:none;transition:border-color .14s;}
  .naddr input:focus{border-color:var(--teal);}
  .naddr button{flex:none;background:var(--ink);color:#EAF3F0;border:none;border-radius:8px;padding:0 14px;font-size:12.5px;font-weight:650;display:inline-flex;align-items:center;gap:5px;transition:background .14s;}
  .naddr button:hover{background:#0c1411;}
  .nhead{font-size:11px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--ink-soft);margin-bottom:2px;display:flex;align-items:center;gap:6px;}
  .nhead .nc{font-family:var(--mono);background:var(--paper);border-radius:5px;padding:1px 6px;font-size:10.5px;}
  .exp-act{display:flex;gap:14px;}
  .lnk{background:none;border:none;color:var(--ink-soft);font-size:12.5px;font-weight:600;display:inline-flex;align-items:center;gap:5px;padding:0;transition:color .14s;}
  .lnk:hover{color:var(--ink);}
  .lnk.danger:hover{color:var(--red);}

  .empty{background:var(--card);border:1px dashed var(--line-strong);border-radius:13px;padding:38px 20px;text-align:center;display:flex;flex-direction:column;align-items:center;gap:5px;}
  .empty-ico{width:48px;height:48px;border-radius:13px;background:var(--paper);color:var(--ink-soft);display:grid;place-items:center;margin-bottom:6px;font-size:22px;}
  .empty p{margin:0;font-size:14.5px;font-weight:650;}
  .empty-sub{font-size:13px;color:var(--ink-soft);}

  .foot{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-top:14px;padding-top:13px;border-top:1px solid var(--line);}
  .save{font-size:12px;color:var(--ink-soft);display:inline-flex;align-items:center;gap:6px;}
  .save::before{content:"";width:7px;height:7px;border-radius:50%;background:var(--green);}
  .foot-r{font-size:11.5px;color:var(--ink-soft);}

  /* nav */
  .nav{display:flex;gap:6px;margin-bottom:14px;}
  .nav-b{display:inline-flex;align-items:center;gap:7px;background:var(--card);border:1px solid var(--line);border-radius:9px;padding:9px 15px;font-size:13px;font-weight:650;color:var(--ink-soft);transition:all .14s;}
  .nav-b .icn{font-size:15px;}
  .nav-b:hover{border-color:var(--line-strong);color:var(--ink);}
  .nav-b.on{background:var(--ink);color:#EAF3F0;border-color:var(--ink);}

  /* notes view */
  .memo-bar{display:flex;gap:9px;margin-bottom:12px;}
  .memo-search{flex:1;display:flex;align-items:center;gap:8px;background:var(--card);border:1px solid var(--line);border-radius:10px;padding:0 12px;color:var(--ink-soft);transition:border-color .14s;}
  .memo-search:focus-within{border-color:var(--teal);}
  .memo-search .icn{font-size:15px;flex:none;}
  .memo-search input{flex:1;border:none;background:none;outline:none;font-family:inherit;font-size:13.5px;color:var(--ink);padding:11px 0;}
  .memo-list{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:1fr 1fr;gap:10px;}
  .memo-card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px;cursor:pointer;transition:border-color .15s,box-shadow .15s;display:flex;flex-direction:column;gap:7px;}
  .memo-card:hover{border-color:var(--line-strong);box-shadow:0 3px 14px rgba(20,30,25,.05);}
  .memo-top{display:flex;align-items:center;gap:8px;}
  .memo-top .chip{display:inline-flex;align-items:center;gap:4px;}
  .memo-top .chip .icn{font-size:12px;}
  .memo-date{font-family:var(--mono);font-size:11px;color:var(--ink-soft);display:inline-flex;align-items:center;gap:4px;}
  .memo-date .icn{font-size:12px;}
  .memo-del{margin-left:auto;color:transparent;}
  .memo-card:hover .memo-del{color:var(--ink-soft);}
  .memo-del:hover{color:var(--red)!important;background:var(--paper);}
  .memo-title{font-size:15px;font-weight:700;line-height:1.3;word-break:break-word;}
  .memo-att{font-size:12px;color:var(--ink-soft);display:flex;align-items:center;gap:5px;}
  .memo-att .icn{font-size:13px;flex:none;}
  .memo-snip{font-size:12.5px;line-height:1.5;color:var(--ink-soft);white-space:pre-wrap;}
  .memo-snip.empty{font-style:italic;opacity:.7;}
  @media (max-width:640px){.memo-list{grid-template-columns:1fr;}}

  /* modal */
  .modal-bg{position:fixed;inset:0;background:rgba(18,24,21,.42);display:grid;place-items:center;padding:18px;z-index:50;animation:fade .15s;}
  .modal{background:var(--card);border-radius:16px;width:100%;max-width:440px;padding:20px;box-shadow:0 24px 60px rgba(18,24,21,.28);animation:pop .18s cubic-bezier(.2,.9,.3,1.1);max-height:90vh;overflow:auto;}
  .modal-h{display:flex;align-items:center;justify-content:space-between;font-size:15px;font-weight:750;margin-bottom:15px;}
  .field{display:flex;flex-direction:column;gap:6px;margin-bottom:13px;}
  .field>label{font-size:12px;font-weight:600;color:var(--ink-soft);}
  .field-row{display:grid;grid-template-columns:1fr 1fr;gap:11px;}
  .inp{font-family:inherit;font-size:14px;color:var(--ink);background:var(--paper);border:1.5px solid var(--line);border-radius:9px;padding:10px 12px;outline:none;transition:border-color .14s;width:100%;}
  .inp:focus{border-color:var(--teal);}
  textarea.inp{resize:vertical;line-height:1.5;}
  .seg{display:flex;background:var(--paper);border:1.5px solid var(--line);border-radius:9px;padding:2px;gap:2px;}
  .seg-b{flex:1;border:none;background:transparent;border-radius:7px;padding:7px 4px;font-size:12px;font-weight:600;color:var(--ink-soft);transition:all .14s;}
  .seg-b.on{background:var(--card);color:var(--ink);box-shadow:0 1px 3px rgba(0,0,0,.08);}
  .modal-f{display:flex;gap:9px;justify-content:flex-end;margin-top:6px;}
  .btn{background:var(--ink);color:#EAF3F0;border:none;border-radius:9px;padding:10px 18px;font-size:13px;font-weight:650;transition:all .14s;}
  .btn:hover{background:#0c1411;}
  .btn:disabled{opacity:.4;cursor:not-allowed;}
  .btn.ghost{background:transparent;color:var(--ink-soft);}
  .btn.ghost:hover{background:var(--paper);color:var(--ink);}

  @keyframes fade{from{opacity:0}to{opacity:1}}
  @keyframes pop{from{opacity:0;transform:translateY(8px) scale(.98)}to{opacity:1;transform:none}}

  @media (max-width:760px){
    .wrap{padding:14px;}
    .grid{grid-template-columns:1fr;}
    .tiles{grid-template-columns:repeat(4,1fr);}
    .tile{align-items:center;text-align:center;}
    .tile::before{display:none;}
    .meter-read,.meter-pct{font-size:20px;}
  }
  @media (max-width:440px){
    .tiles{grid-template-columns:1fr 1fr;}
    .field-row{grid-template-columns:1fr;}
  }
  @media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;}}
  button:focus-visible,.inp:focus-visible{outline:2px solid var(--teal);outline-offset:2px;}
</style>
</head>
<body>
<div class="wrap" id="app"></div>
<input type="file" id="importFile" accept="application/json" style="display:none" />

<script>
"use strict";

/* ---------- icons (inline SVG) ---------- */
const I = {
  list:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="m3 17 2 2 4-4"/><path d="m3 7 2 2 4-4"/><path d="M13 6h8M13 12h8M13 18h8"/></svg>',
  note:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 3v4a1 1 0 0 0 1 1h4"/><path d="M17 21H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h7l5 5v11a2 2 0 0 1-2 2Z"/><path d="M9 9h1M9 13h6M9 17h6"/></svg>',
  search:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="7"/><path d="m21 21-4.3-4.3"/></svg>',
  cal:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="17" rx="2"/><path d="M3 9h18M8 2v4M16 2v4"/></svg>',
  users:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.9M16 3.1a4 4 0 0 1 0 7.8"/></svg>',
  plus:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>',
  check:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>',
  x:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12"/></svg>',
  clock:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg>',
  alert:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M10.3 3.9 1.8 18a2 2 0 0 0 1.7 3h17a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0Z"/><path d="M12 9v4M12 17h.01"/></svg>',
  trash:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/></svg>',
  pencil:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>',
  down:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="m6 9 6 6 6-6"/></svg>',
  right:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="m9 6 6 6-6 6"/></svg>',
  circle:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><circle cx="12" cy="12" r="9"/></svg>',
  check2:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="m9 12 2 2 4-4"/></svg>',
  rotate:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 1 0 3-6.7L3 8"/><path d="M3 3v5h5"/></svg>',
  dots:'<svg viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="5" r="1.7"/><circle cx="12" cy="12" r="1.7"/><circle cx="12" cy="19" r="1.7"/></svg>',
  download:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M7 10l5 5 5-5M12 15V3"/></svg>',
  upload:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M7 8l5-5 5 5M12 3v12"/></svg>',
  sheet:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2"/><path d="M3 9h18M3 15h18M9 3v18M15 3v18"/></svg>',
};
const ic = (n) => `<span class="icn">${I[n]}</span>`;

/* ---------- date helpers ---------- */
const pad = n => String(n).padStart(2,"0");
const toKey = d => `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;
const todayKey = () => toKey(new Date());
function fmtDue(key){
  if(!key) return "No date";
  const [y,m,d]=key.split("-").map(Number);
  const dt=new Date(y,m-1,d), t=new Date();
  const t0=new Date(t.getFullYear(),t.getMonth(),t.getDate());
  const diff=Math.round((dt-t0)/864e5);
  const lab=dt.toLocaleDateString(undefined,{day:"numeric",month:"short"});
  if(diff===0) return "Today";
  if(diff===1) return "Tomorrow";
  if(diff===-1) return "Yesterday";
  if(diff<0) return `${lab} · ${Math.abs(diff)}d late`;
  if(diff<=6) return `${lab} · in ${diff}d`;
  return lab;
}
const longDate = d => d.toLocaleDateString(undefined,{weekday:"long",day:"numeric",month:"long"});
function fmtStamp(ts){
  if(!ts) return "";
  const d=new Date(ts), now=new Date();
  const sameDay=d.toDateString()===now.toDateString();
  const time=d.toLocaleTimeString(undefined,{hour:"numeric",minute:"2-digit"});
  if(sameDay) return `Today · ${time}`;
  const y=new Date(now.getFullYear(),now.getMonth(),now.getDate()-1);
  if(d.toDateString()===y.toDateString()) return `Yesterday · ${time}`;
  return d.toLocaleDateString(undefined,{day:"numeric",month:"short"})+` · ${time}`;
}
const uid = () => Math.random().toString(36).slice(2,9)+Date.now().toString(36).slice(-4);
const esc = s => (s||"").replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));

/* ---------- status model ---------- */
const META = {
  overdue:{label:"Overdue",color:"var(--red)",bg:"var(--red-bg)",ico:"alert"},
  today:{label:"Due today",color:"var(--amber)",bg:"var(--amber-bg)",ico:"clock"},
  in_progress:{label:"In progress",color:"var(--teal)",bg:"var(--teal-bg)",ico:"circle"},
  planned:{label:"Planned",color:"var(--slate)",bg:"var(--slate-bg)",ico:"circle"},
  done:{label:"Done",color:"var(--green)",bg:"var(--green-bg)",ico:"check2"},
};
function dStatus(t){
  if(t.status==="done") return "done";
  const tk=todayKey();
  if(t.due){ if(t.due<tk) return "overdue"; if(t.due===tk) return "today"; }
  return t.status==="in_progress" ? "in_progress" : "planned";
}

/* ---------- state ---------- */
const KEY="dayConsole.v1";
let tasks=[];
let memos=[];
let view="tasks";
let filter="all";
let memoSearch="";
let expanded=new Set();
let menuOpen=false;
let focusSearch=false;

function load(){ try{const r=localStorage.getItem(KEY); const d=r?JSON.parse(r):{}; tasks=d.tasks||[]; memos=d.memos||[];}catch(e){tasks=[];memos=[];} migrate(); }
function migrate(){
  tasks.forEach(t=>{
    if(typeof t.notes==="string"){
      const txt=t.notes.trim();
      t.notes = txt ? [{id:uid(),text:txt,ts:t.createdAt||Date.now()}] : [];
    } else if(!Array.isArray(t.notes)){
      t.notes = [];
    }
  });
}
function persist(){ try{localStorage.setItem(KEY,JSON.stringify({tasks,memos}));}catch(e){} }

/* ---------- mutations ---------- */
function upsert(t){
  const i=tasks.findIndex(x=>x.id===t.id);
  if(i===-1) tasks.push(t); else tasks[i]=t;
  persist(); render();
}
function removeTask(id){ tasks=tasks.filter(t=>t.id!==id); persist(); render(); }
function toggleDone(id){
  const t=tasks.find(x=>x.id===id); if(!t) return;
  if(t.status==="done"){ t.status=t.progress>0?"in_progress":"planned"; if(t.progress>=100)t.progress=90; t.completedAt=null; }
  else{ t.status="done"; t.progress=100; t.completedAt=todayKey(); }
  persist(); render();
}
function commitProgress(id,v){
  const t=tasks.find(x=>x.id===id); if(!t) return;
  v=Math.max(0,Math.min(100,v));
  if(v>=100){ t.progress=100; t.status="done"; t.completedAt=t.completedAt||todayKey(); }
  else{ t.progress=v; t.status=v>0?"in_progress":"planned"; t.completedAt=null; }
  persist(); render();
}
let focusNote=null;
function addNote(id,text){
  text=(text||"").trim(); if(!text) return;
  const t=tasks.find(x=>x.id===id); if(!t) return;
  if(!Array.isArray(t.notes)) t.notes=[];
  t.notes.push({id:uid(),text,ts:Date.now()});
  focusNote=id; persist(); render();
}
function deleteNote(id,noteId){
  const t=tasks.find(x=>x.id===id); if(!t||!Array.isArray(t.notes)) return;
  t.notes=t.notes.filter(n=>n.id!==noteId);
  persist(); render();
}
function upsertMemo(m){
  const i=memos.findIndex(x=>x.id===m.id);
  if(i===-1) memos.push(m); else memos[i]=m;
  persist(); render();
}
function removeMemo(id){ memos=memos.filter(m=>m.id!==id); persist(); render(); }

/* ---------- derived ---------- */
function getCounts(){
  const c={overdue:0,today:0,in_progress:0,planned:0,done:0,total:tasks.length};
  tasks.forEach(t=>c[dStatus(t)]++);
  return c;
}
function getSorted(){
  const rank={overdue:0,today:1,in_progress:2,planned:3,done:4};
  return tasks.slice().sort((a,b)=>{
    const ra=rank[dStatus(a)],rb=rank[dStatus(b)];
    if(ra!==rb) return ra-rb;
    const da=a.due||"9999",db=b.due||"9999";
    if(da!==db) return da<db?-1:1;
    return (a.createdAt||0)-(b.createdAt||0);
  });
}

/* ---------- donut SVG ---------- */
function donutSVG(segs){
  const r=44, c=2*Math.PI*r, cx=58, cy=58;
  const total=segs.reduce((s,x)=>s+x.value,0)||1;
  let off=0;
  let arcs="";
  segs.forEach(s=>{
    const frac=s.value/total, len=frac*c;
    arcs+=`<circle cx="${cx}" cy="${cy}" r="${r}" fill="none" stroke="${s.color}" stroke-width="16"
      stroke-dasharray="${len} ${c-len}" stroke-dashoffset="${-off}"
      transform="rotate(-90 ${cx} ${cy})"/>`;
    off+=len;
  });
  return `<svg width="116" height="116" viewBox="0 0 116 116">${arcs}
    <text x="${cx}" y="${cy-2}" text-anchor="middle" font-family="var(--mono)" font-size="22" font-weight="700" fill="var(--ink)">${total>0?Math.round((segs.find(s=>s.k==="done")?.value||0)/total*100):0}%</text>
    <text x="${cx}" y="${cy+15}" text-anchor="middle" font-size="10" fill="var(--ink-soft)" letter-spacing="1">DONE</text></svg>`;
}

/* ---------- render ---------- */
function render(){
  const c=getCounts(), sorted=getSorted();
  const focus=c.overdue+c.today;
  const donePct=c.total?Math.round((c.done/c.total)*100):0;

  // week
  const week=[]; const base=new Date();
  for(let i=6;i>=0;i--){
    const d=new Date(base.getFullYear(),base.getMonth(),base.getDate()-i);
    const k=toKey(d);
    week.push({k,lab:d.toLocaleDateString(undefined,{weekday:"short"}).slice(0,1),full:d.toLocaleDateString(undefined,{weekday:"short"}),n:tasks.filter(t=>t.completedAt===k).length,today:k===todayKey()});
  }
  const wkMax=Math.max(1,...week.map(d=>d.n));

  const segs=["overdue","today","in_progress","planned","done"].map(k=>({k,value:c[k],color:META[k].color,label:META[k].label})).filter(s=>s.value>0);

  const filters=[["all","All",c.total],["focus","Focus",focus],["in_progress","Active",c.in_progress],["planned","Planned",c.planned],["done","Done",c.done]];

  let visible=sorted;
  if(filter==="focus") visible=sorted.filter(t=>["overdue","today"].includes(dStatus(t)));
  else if(filter!=="all") visible=sorted.filter(t=>dStatus(t)===filter);

  const app=document.getElementById("app");
  app.innerHTML=`
    <header class="head">
      <div class="brand">
        <span class="logo">${ic("list")}</span>
        <div><div class="title">DAY CONSOLE</div><div class="sub">${longDate(new Date())}</div></div>
      </div>
      <div class="head-act">
        <button class="add" data-act="${view==="tasks"?"new":"new-memo"}">${ic("plus")} ${view==="tasks"?"New task":"New note"}</button>
        <div class="menu-wrap">
          <button class="menu-btn" data-act="menu" aria-label="More">${ic("dots")}</button>
          <div class="menu ${menuOpen?"open":""}">
            <button data-act="export-json">${ic("download")} Backup (JSON)</button>
            <button data-act="export-csv">${ic("sheet")} Export CSV</button>
            <button data-act="import-json">${ic("upload")} Restore backup</button>
            <hr/>
            <button class="danger" data-act="clear">${ic("rotate")} Clear all</button>
          </div>
        </div>
      </div>
    </header>

    <nav class="nav">
      <button class="nav-b ${view==="tasks"?"on":""}" data-act="view" data-v="tasks">${ic("list")} Tasks</button>
      <button class="nav-b ${view==="notes"?"on":""}" data-act="view" data-v="notes">${ic("note")} Notes &amp; Minutes</button>
    </nav>

    ${view==="tasks"?`
    <section class="meter">
      <div class="meter-top">
        <span class="meter-read">${c.done}<span class="meter-slash">/</span>${c.total}</span>
        <span class="meter-cap">tasks cleared</span>
        <span class="meter-pct">${donePct}<span class="meter-pctsign">%</span></span>
      </div>
      <div class="strip">
        ${c.total===0?'<div class="strip-empty"></div>':
          sorted.slice(0,48).map(t=>`<span class="tick" style="background:${META[dStatus(t)].color}" title="${esc(t.title)}"></span>`).join("")}
      </div>
    </section>

    ${focus>0?`<div class="alert">${ic("alert")}<span><b>${focus}</b> ${focus===1?"task needs":"tasks need"} attention today${c.overdue>0?` — <span class="alert-red">${c.overdue} overdue</span>`:""}</span><button class="alert-go" data-act="filter" data-f="focus">View</button></div>`:""}

    <div class="grid">
      <aside class="rail">
        <div class="tiles">
          ${tile("overdue","Overdue",c.overdue)}
          ${tile("today","Today",c.today)}
          ${tile("in_progress","Active",c.in_progress)}
          ${tile("done","Done",c.done)}
        </div>
        <div class="card">
          <div class="card-h">Status mix</div>
          ${segs.length===0?'<div class="card-empty">No tasks yet</div>':
            `<div class="donut">${donutSVG(segs)}<ul class="legend">${segs.map(s=>`<li><span class="dot" style="background:${s.color}"></span>${s.label}<b>${s.value}</b></li>`).join("")}</ul></div>`}
        </div>
        <div class="card">
          <div class="card-h">Cleared this week</div>
          <div class="week">
            ${week.map(d=>`<div class="wk-col" title="${d.full}: ${d.n}">
              <div class="wk-wrap"><div class="wk-bar ${d.today?"today":""}" style="height:${(d.n/wkMax)*100}%">${d.n>0?`<span class="wk-n">${d.n}</span>`:""}</div></div>
              <span class="wk-lab ${d.today?"today":""}">${d.lab}</span></div>`).join("")}
          </div>
        </div>
      </aside>

      <main class="main">
        <div class="filters">
          ${filters.map(([k,l,n])=>`<button class="fbtn ${filter===k?"on":""}" data-act="filter" data-f="${k}">${l}<span class="fbtn-n">${n}</span></button>`).join("")}
        </div>
        ${visible.length===0?emptyState():`<ul class="list">${visible.map(rowHTML).join("")}</ul>`}
      </main>
    </div>`:renderNotes()}

    <footer class="foot">
      <span class="save">Saved to this device automatically</span>
      <span class="foot-r">${view==="tasks"?`${c.total} ${c.total===1?"task":"tasks"} tracked`:`${memos.length} ${memos.length===1?"note":"notes"} saved`}</span>
    </footer>`;

  if(focusNote){
    const inp=app.querySelector(`[data-noteinput="${focusNote}"]`);
    if(inp){ inp.focus(); }
    focusNote=null;
  }
  if(focusSearch){
    const s=app.querySelector("[data-memosearch]");
    if(s){ s.focus(); const v=s.value; s.value=""; s.value=v; }
    focusSearch=false;
  }
}

function tile(k,label,n){
  const m=META[k];
  return `<button class="tile ${filter===k?"on":""}" data-act="filter" data-f="${k}" style="--tc:${m.color}">
    <span class="tile-ico" style="color:${m.color}">${ic(m.ico)}</span>
    <span class="tile-n">${n}</span><span class="tile-l">${label}</span></button>`;
}

function rowHTML(t){
  const ds=dStatus(t), m=META[ds], done=t.status==="done", open=expanded.has(t.id);
  return `<li class="row ${done?"done":""}" data-id="${t.id}">
    <div class="row-main">
      <button class="check" data-act="toggle" data-id="${t.id}" style="--sc:${m.color}" aria-label="Toggle done">
        ${done?ic("check"):`<span class="led" style="background:${m.color}"></span>`}
      </button>
      <div class="row-body" data-act="open" data-id="${t.id}">
        <div class="row-title">${esc(t.title)}${(t.notes&&t.notes.length)?`<span class="note-flag" title="${t.notes.length} note${t.notes.length>1?"s":""}">›</span>`:""}</div>
        <div class="row-meta">
          <span class="chip" style="color:${m.color};background:${m.bg}">${m.label}</span>
          ${t.due?`<span class="due ${ds==="overdue"?"late":ds==="today"?"soon":""}">${ic("clock")} ${fmtDue(t.due)}</span>`:""}
          ${!done&&t.progress>0?`<span class="pct">${t.progress}%</span>`:""}
        </div>
        ${!done?`<div class="prog"><div class="prog-fill" style="width:${t.progress}%;background:${m.color}"></div></div>`:""}
      </div>
      <div class="row-act">
        <button class="iconb" data-act="edit" data-id="${t.id}" aria-label="Edit">${ic("pencil")}</button>
        <button class="iconb" data-act="open" data-id="${t.id}" aria-label="Expand">${open?ic("down"):ic("right")}</button>
      </div>
    </div>
    ${open?`<div class="exp">
      ${!done?`<div class="slide"><label class="slide-lab">Progress <b>${t.progress}%</b></label>
        <input type="range" min="0" max="100" step="5" value="${t.progress}" data-range="${t.id}" style="accent-color:${m.color}"></div>`:""}
      <div class="notes">
        <div class="nhead">Notes ${(t.notes&&t.notes.length)?`<span class="nc">${t.notes.length}</span>`:""}</div>
        ${(t.notes&&t.notes.length)?
          `<ul class="nlog">${t.notes.map(n=>`<li class="nitem">
            <div class="nitem-rail"><span class="nitem-dot"></span><span class="nitem-line"></span></div>
            <div class="nitem-body"><div class="nitem-txt">${esc(n.text)}</div><div class="nitem-time">${fmtStamp(n.ts)}</div></div>
            <button class="nitem-del" data-act="delnote" data-id="${t.id}" data-note="${n.id}" aria-label="Delete note">${ic("trash")}</button>
          </li>`).join("")}</ul>`
          :`<p class="empty">No notes yet. Add the first one below.</p>`}
        <div class="naddr">
          <input type="text" placeholder="Add a note…" data-noteinput="${t.id}">
          <button data-act="addnote" data-id="${t.id}">${ic("plus")} Add</button>
        </div>
      </div>
      <div class="exp-act"><button class="lnk" data-act="edit" data-id="${t.id}">${ic("pencil")} Edit task</button>
        <button class="lnk danger" data-act="del" data-id="${t.id}">${ic("trash")} Delete task</button></div>
    </div>`:""}
  </li>`;
}

function emptyState(){
  if(filter!=="all") return `<div class="empty"><div class="empty-ico">${ic("check")}</div><p>Nothing in this view.</p><button class="lnk" data-act="filter" data-f="all">Show all tasks</button></div>`;
  return `<div class="empty"><div class="empty-ico">${ic("list")}</div><p>Nothing tracked yet.</p><span class="empty-sub">Add your first task to start the day.</span><button class="add sm" data-act="new">${ic("plus")} New task</button></div>`;
}

/* ---------- notes & minutes view ---------- */
function memoKind(k){
  return k==="meeting"
    ? {label:"Meeting",color:"var(--teal)",bg:"var(--teal-bg)",ico:"users"}
    : {label:"Note",color:"var(--slate)",bg:"var(--slate-bg)",ico:"note"};
}
function fmtMemoDate(key){
  if(!key) return "";
  const [y,m,d]=key.split("-").map(Number);
  return new Date(y,m-1,d).toLocaleDateString(undefined,{weekday:"short",day:"numeric",month:"short",year:"numeric"});
}
function snippet(s,n){ s=(s||"").replace(/\s+/g," ").trim(); return s.length>n?esc(s.slice(0,n))+"…":esc(s); }

function renderNotes(){
  const q=memoSearch.trim().toLowerCase();
  let list=memos.slice().sort((a,b)=>{
    const da=a.date||"",db=b.date||"";
    if(da!==db) return da<db?1:-1;          // newest date first
    return (b.updatedAt||0)-(a.updatedAt||0);
  });
  if(q) list=list.filter(m=>(`${m.title} ${m.body||""} ${m.attendees||""}`).toLowerCase().includes(q));

  const bar=`<div class="memo-bar"><div class="memo-search">${ic("search")}
    <input type="text" placeholder="Search notes & minutes…" data-memosearch value="${esc(memoSearch)}"></div></div>`;

  let body;
  if(memos.length===0){
    body=`<div class="empty"><div class="empty-ico">${ic("note")}</div><p>No notes yet.</p>
      <span class="empty-sub">Capture meeting minutes or any standalone note.</span>
      <button class="add sm" data-act="new-memo">${ic("plus")} New note</button></div>`;
  } else if(list.length===0){
    body=`<div class="empty"><div class="empty-ico">${ic("search")}</div><p>No notes match “${esc(memoSearch)}”.</p>
      <button class="lnk" data-act="memo-clearsearch">Clear search</button></div>`;
  } else {
    body=`<ul class="memo-list">${list.map(memoCard).join("")}</ul>`;
  }
  return bar+body;
}

function memoCard(m){
  const k=memoKind(m.kind);
  return `<li class="memo-card" data-act="edit-memo" data-id="${m.id}">
    <div class="memo-top">
      <span class="chip" style="color:${k.color};background:${k.bg}">${ic(k.ico)} ${k.label}</span>
      <span class="memo-date">${ic("cal")} ${fmtMemoDate(m.date)||"No date"}</span>
      <button class="iconb memo-del" data-act="del-memo" data-id="${m.id}" aria-label="Delete note">${ic("trash")}</button>
    </div>
    <div class="memo-title">${esc(m.title||"Untitled")}</div>
    ${m.attendees?`<div class="memo-att">${ic("users")} ${esc(m.attendees)}</div>`:""}
    ${m.body?`<div class="memo-snip">${snippet(m.body,220)}</div>`:`<div class="memo-snip empty">No details</div>`}
  </li>`;
}

function openMemoEditor(initial){
  const data=initial?{...initial}:{kind:"meeting",title:"",date:todayKey(),attendees:"",body:""};
  const bg=document.createElement("div"); bg.className="modal-bg";
  bg.innerHTML=`<div class="modal">
    <div class="modal-h"><span>${initial?"Edit note":"New note"}</span><button class="iconb" data-x>${ic("x")}</button></div>
    <div class="field"><label>Type</label><div class="seg" id="k-seg">
      ${[["meeting","Meeting minutes"],["note","Note"]].map(([k,l])=>`<button class="seg-b ${data.kind===k?"on":""}" data-k="${k}">${l}</button>`).join("")}
    </div></div>
    <div class="field-row">
      <div class="field"><label>Title</label><input class="inp" id="k-title" placeholder="e.g. TRUE weekly sync" value="${esc(data.title)}"></div>
      <div class="field"><label>Date</label><input type="date" class="inp" id="k-date" value="${data.date||""}"></div>
    </div>
    <div class="field" id="k-attwrap" ${data.kind==="note"?'style="display:none"':""}><label>Attendees / present</label><input class="inp" id="k-att" placeholder="Names, separated by commas" value="${esc(data.attendees)}"></div>
    <div class="field"><label id="k-blab">${data.kind==="meeting"?"Minutes":"Details"}</label><textarea class="inp" id="k-body" rows="8" placeholder="Discussion points, decisions, action items…">${esc(data.body)}</textarea></div>
    <div class="modal-f">
      ${initial?`<button class="btn ghost" id="k-del" style="color:var(--red);margin-right:auto">${ic("trash")} Delete</button>`:""}
      <button class="btn ghost" data-x>Cancel</button><button class="btn" id="k-save">${initial?"Save":"Add note"}</button>
    </div>
  </div>`;
  document.body.appendChild(bg);
  const $=s=>bg.querySelector(s);
  let kind=data.kind;
  const close=()=>{ bg.remove(); document.removeEventListener("keydown",onKey); };
  const onKey=e=>{ if(e.key==="Escape") close(); };
  document.addEventListener("keydown",onKey);
  bg.addEventListener("mousedown",e=>{ if(e.target===bg) close(); });
  bg.querySelectorAll("[data-x]").forEach(b=>b.onclick=close);
  $("#k-seg").addEventListener("click",e=>{
    const b=e.target.closest("[data-k]"); if(!b) return;
    kind=b.dataset.k;
    $("#k-seg").querySelectorAll(".seg-b").forEach(x=>x.classList.toggle("on",x.dataset.k===kind));
    $("#k-attwrap").style.display=kind==="note"?"none":"";
    $("#k-blab").textContent=kind==="meeting"?"Minutes":"Details";
  });
  $("#k-title").focus();
  if(initial) $("#k-del").onclick=()=>{ if(confirm("Delete this note?")){ removeMemo(initial.id); close(); } };
  $("#k-save").onclick=()=>{
    const title=$("#k-title").value.trim(), body=$("#k-body").value.trim();
    if(!title && !body) return;
    upsertMemo({id:data.id||uid(),kind,title:title||"Untitled",date:$("#k-date").value||"",
      attendees:kind==="meeting"?$("#k-att").value.trim():"",body,
      createdAt:data.createdAt||Date.now(),updatedAt:Date.now()});
    close();
  };
}

/* ---------- modal editor ---------- */
function openEditor(initial){
  const data=initial?{...initial}:{title:"",due:"",status:"planned",progress:0,notes:""};
  const bg=document.createElement("div");
  bg.className="modal-bg";
  bg.innerHTML=`<div class="modal">
    <div class="modal-h"><span>${initial?"Edit task":"New task"}</span><button class="iconb" data-x>${ic("x")}</button></div>
    <div class="field"><label>Task</label><input class="inp" id="m-title" placeholder="What needs doing?" value="${esc(data.title)}"></div>
    <div class="field-row">
      <div class="field"><label>Due date</label><input type="date" class="inp" id="m-due" value="${data.due||""}"></div>
      <div class="field"><label>Status</label><div class="seg" id="m-seg">
        ${[["planned","Planned"],["in_progress","Active"],["done","Done"]].map(([k,l])=>`<button class="seg-b ${data.status===k?"on":""}" data-st="${k}">${l}</button>`).join("")}
      </div></div>
    </div>
    <div class="field" id="m-progwrap" ${data.status==="done"?'style="display:none"':""}><label>Progress <b style="color:var(--teal)" id="m-pv">${data.progress}%</b></label>
      <input type="range" min="0" max="100" step="5" value="${data.progress}" id="m-prog" style="accent-color:var(--teal)"></div>
    <div class="field"><label>${initial?"Add a note":"First note"} <span style="font-weight:400;text-transform:none;letter-spacing:0">(optional)</span></label><textarea class="inp" id="m-notes" rows="2" placeholder="Details, blockers, or comments…"></textarea></div>
    <div class="modal-f"><button class="btn ghost" data-x>Cancel</button><button class="btn" id="m-save">${initial?"Save changes":"Add task"}</button></div>
  </div>`;
  document.body.appendChild(bg);
  const $=s=>bg.querySelector(s);
  let status=data.status;
  const close=()=>{ bg.remove(); document.removeEventListener("keydown",onKey); };
  const onKey=e=>{ if(e.key==="Escape") close(); };
  document.addEventListener("keydown",onKey);
  bg.addEventListener("mousedown",e=>{ if(e.target===bg) close(); });
  bg.querySelectorAll("[data-x]").forEach(b=>b.onclick=close);
  $("#m-seg").addEventListener("click",e=>{
    const b=e.target.closest("[data-st]"); if(!b) return;
    status=b.dataset.st;
    $("#m-seg").querySelectorAll(".seg-b").forEach(x=>x.classList.toggle("on",x.dataset.st===status));
    $("#m-progwrap").style.display = status==="done"?"none":"";
  });
  $("#m-prog").addEventListener("input",e=>{ $("#m-pv").textContent=e.target.value+"%"; });
  $("#m-title").focus();
  const save=()=>{
    const title=$("#m-title").value.trim(); if(!title) return;
    let st=status, pr=Number($("#m-prog").value), comp=data.completedAt||null;
    if(st==="done"){ pr=100; comp=comp||todayKey(); }
    else { if(pr>=100) pr=95; if(pr>0&&st==="planned") st="in_progress"; comp=null; }
    const notes=Array.isArray(data.notes)?data.notes.slice():[];
    const newNote=$("#m-notes").value.trim();
    if(newNote) notes.push({id:uid(),text:newNote,ts:Date.now()});
    upsert({id:data.id||uid(),title,due:$("#m-due").value||null,status:st,progress:pr,notes,createdAt:data.createdAt||Date.now(),completedAt:comp});
    close();
  };
  $("#m-save").onclick=save;
  $("#m-title").addEventListener("keydown",e=>{ if(e.key==="Enter") save(); });
}

/* ---------- export / import ---------- */
function downloadBlob(text,name,type){
  const b=new Blob([text],{type}); const u=URL.createObjectURL(b);
  const a=document.createElement("a"); a.href=u; a.download=name; a.click();
  setTimeout(()=>URL.revokeObjectURL(u),1500);
}
function exportJSON(){ downloadBlob(JSON.stringify({tasks},null,2),`day-console-${todayKey()}.json`,"application/json"); }
function exportCSV(){
  const q=s=>`"${String(s==null?"":s).replace(/"/g,'""')}"`;
  const rows=[["Title","Status","Due","Progress","Completed","Notes"]];
  getSorted().forEach(t=>{
    const notesText=Array.isArray(t.notes)?t.notes.map(n=>n.text).join(" | "):(t.notes||"");
    rows.push([t.title,META[dStatus(t)].label,t.due||"",t.progress+"%",t.completedAt||"",notesText]);
  });
  downloadBlob(rows.map(r=>r.map(q).join(",")).join("\r\n"),`day-console-${todayKey()}.csv`,"text/csv");
}
function importJSON(){ document.getElementById("importFile").click(); }
document.getElementById("importFile").addEventListener("change",e=>{
  const f=e.target.files[0]; if(!f) return;
  const r=new FileReader();
  r.onload=()=>{ try{
    const d=JSON.parse(r.result);
    if(!d||!Array.isArray(d.tasks)) throw 0;
    const nMemos=Array.isArray(d.memos)?d.memos.length:0;
    if(confirm(`Restore ${d.tasks.length} tasks and ${nMemos} notes? This replaces what's here now.`)){ tasks=d.tasks; memos=Array.isArray(d.memos)?d.memos:[]; migrate(); persist(); render(); }
  }catch(err){ alert("That file couldn't be read as a Day Console backup."); } e.target.value=""; };
  r.readAsText(f);
});

/* ---------- events ---------- */
document.getElementById("app").addEventListener("click",e=>{
  const el=e.target.closest("[data-act]"); 
  if(!el){ if(menuOpen){menuOpen=false;render();} return; }
  const act=el.dataset.act, id=el.dataset.id;
  if(act!=="menu" && menuOpen){ menuOpen=false; }
  switch(act){
    case "new": openEditor(null); break;
    case "new-memo": openMemoEditor(null); break;
    case "view": view=el.dataset.v; menuOpen=false; render(); break;
    case "menu": menuOpen=!menuOpen; render(); return;
    case "filter": view="tasks"; filter=el.dataset.f; render(); break;
    case "toggle": toggleDone(id); break;
    case "open": expanded.has(id)?expanded.delete(id):expanded.add(id); render(); break;
    case "edit": openEditor(tasks.find(t=>t.id===id)); break;
    case "del": removeTask(id); break;
    case "edit-memo": openMemoEditor(memos.find(m=>m.id===id)); break;
    case "del-memo": if(confirm("Delete this note?")) removeMemo(id); break;
    case "memo-clearsearch": memoSearch=""; render(); break;
    case "addnote": {
      const inp=document.querySelector(`[data-noteinput="${id}"]`);
      if(inp&&inp.value.trim()) addNote(id,inp.value);
      break;
    }
    case "delnote": deleteNote(id,el.dataset.note); break;
    case "export-json": exportJSON(); render(); break;
    case "export-csv": exportCSV(); render(); break;
    case "import-json": importJSON(); render(); break;
    case "clear":
      if(view==="tasks"){ if(confirm("Clear all tasks? This can't be undone.")){ tasks=[]; persist(); } }
      else { if(confirm("Clear all notes? This can't be undone.")){ memos=[]; persist(); } }
      render(); break;
  }
});
// progress slider in expanded rows: live preview + commit
document.getElementById("app").addEventListener("input",e=>{
  const ms=e.target.closest("[data-memosearch]");
  if(ms){ memoSearch=ms.value; focusSearch=true; render(); return; }
  const r=e.target.closest("[data-range]"); if(!r) return;
  const row=r.closest(".row"); 
  const fill=row.querySelector(".prog-fill"); if(fill) fill.style.width=r.value+"%";
  const lab=r.previousElementSibling?.querySelector("b"); if(lab) lab.textContent=r.value+"%";
});
document.getElementById("app").addEventListener("change",e=>{
  const r=e.target.closest("[data-range]"); if(!r) return;
  commitProgress(r.dataset.range,Number(r.value));
});
// Enter key in the inline note input adds the note
document.getElementById("app").addEventListener("keydown",e=>{
  const inp=e.target.closest("[data-noteinput]");
  if(inp && e.key==="Enter"){ e.preventDefault(); if(inp.value.trim()) addNote(inp.dataset.noteinput,inp.value); }
});

/* ---------- boot ---------- */
load(); render();
</script>
</body>
</html>
