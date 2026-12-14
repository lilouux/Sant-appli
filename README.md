<!doctype html>
<html lang="fr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes"><meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Santé"><meta name="theme-color" content="#C92A63">
<style>:root{padding:env(safe-area-inset-top) env(safe-area-inset-right) 0 env(safe-area-inset-left)}[hidden]{display:none!important}</style>
</head><body>
<title>Santé</title>
<meta name="claude:search" content="Santé, application de suivi pour téléphone, un côté rose et un côté bleu pour deux personnes : tableau de bord, courbe de poids, journal des repas et recettes avec quantités recalculées, eau, sport ou salle avec calories, podcasts YouTube à reprendre ou lien Deezer. Données privées sur le compte. Ressemble à une appli de santé ou de suivi de régime.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap">
<style>
/* Layout: fixed shell (top bar, scrolling page, bottom tabs). One accent colour per person, set by JS in --user. */
:root{
  --user:#C92A63; --on-user:#FFFFFF;
  --bg:#FFFFFF; --surface:#FFFFFF;
  --tint:color-mix(in srgb,var(--user) 5%,#fff); --line:color-mix(in srgb,var(--user) 16%,#fff);
  --ink:color-mix(in srgb,var(--user) 10%,#1E1A1D); --muted:color-mix(in srgb,var(--user) 14%,#68666C);
  --accent:var(--user); --accent-soft:color-mix(in srgb,var(--user) 12%,#fff); --on-accent:var(--on-user);
  --food:#B5571A; --food-soft:#FDEBDC;
  --water:#0E8486; --water-soft:#DDF3F1;
  --sport:#7B3FB8; --sport-soft:#EFE5F9;
  --warn:#B3261E;
  --f:'Manrope',system-ui,-apple-system,'Segoe UI',Roboto,sans-serif;
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:color-mix(in srgb,var(--user) 6%,#120E10); --surface:color-mix(in srgb,var(--user) 8%,#1C1719);
  --tint:color-mix(in srgb,var(--user) 12%,#1C1719); --line:color-mix(in srgb,var(--user) 22%,#1C1719);
  --ink:color-mix(in srgb,var(--user) 8%,#F4F2F4); --muted:color-mix(in srgb,var(--user) 18%,#B4B0B6);
  --accent:color-mix(in srgb,var(--user) 62%,#fff); --accent-soft:color-mix(in srgb,var(--user) 28%,#1C1719); --on-accent:#16110F;
  --food:#FFB070; --food-soft:#43291A;
  --water:#6FD3CF; --water-soft:#14363A;
  --sport:#C99BF2; --sport-soft:#34224A;
  --warn:#FF8F82; color-scheme:dark;}}
:root[data-theme="dark"]{
  --bg:color-mix(in srgb,var(--user) 6%,#120E10); --surface:color-mix(in srgb,var(--user) 8%,#1C1719);
  --tint:color-mix(in srgb,var(--user) 12%,#1C1719); --line:color-mix(in srgb,var(--user) 22%,#1C1719);
  --ink:color-mix(in srgb,var(--user) 8%,#F4F2F4); --muted:color-mix(in srgb,var(--user) 18%,#B4B0B6);
  --accent:color-mix(in srgb,var(--user) 62%,#fff); --accent-soft:color-mix(in srgb,var(--user) 28%,#1C1719); --on-accent:#16110F;
  --food:#FFB070; --food-soft:#43291A;
  --water:#6FD3CF; --water-soft:#14363A;
  --sport:#C99BF2; --sport-soft:#34224A;
  --warn:#FF8F82; color-scheme:dark;}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{overflow:hidden;background:var(--bg);color:var(--ink);font-family:var(--f);font-size:15px;line-height:1.45;-webkit-text-size-adjust:100%;font-variant-numeric:tabular-nums}
body.lock{overflow:hidden}
#shell{height:100%;max-width:520px;margin:0 auto;display:flex;flex-direction:column}
#topbar{flex:none;display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 16px 6px}
#app{flex:1;min-height:0;overflow-y:auto;overscroll-behavior:contain;-webkit-overflow-scrolling:touch;padding:8px 16px 28px}
.who{display:flex;background:var(--surface);border:1px solid var(--line);border-radius:99px;padding:3px;gap:3px;min-width:0}
.who button{display:flex;align-items:center;gap:7px;min-height:36px;padding:0 14px;border-radius:99px;font-weight:700;font-size:14px;color:var(--muted);max-width:150px;min-width:0}
.who button i{width:10px;height:10px;border-radius:50%;background:var(--pc);flex:none}
.who button span{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.who button.on{background:var(--pc);color:var(--pon)}.who button.on i{background:var(--pon)}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;background:none;border:0;padding:0}
h1{font-size:26px;line-height:1.15;margin:0;font-weight:800;letter-spacing:-.02em;text-wrap:balance}
h2{font-size:17px;margin:0;font-weight:700}
h3{font-size:13px;margin:0 0 8px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--muted)}
.top{display:flex;align-items:flex-start;justify-content:space-between;gap:12px;margin-bottom:14px}
.sub{color:var(--muted);font-size:14px;margin-top:2px}.sub::first-letter{text-transform:uppercase}
.gear{width:40px;height:40px;border-radius:12px;background:var(--surface);border:1px solid var(--line);display:grid;place-items:center;flex:none}
.gear svg,.tab svg{width:22px;height:22px;stroke:currentColor;fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.card{background:var(--surface);border:1px solid var(--line);box-shadow:0 1px 0 rgba(0,0,0,.04),0 6px 18px -12px rgba(0,0,0,.12);border-radius:20px;padding:16px;margin-bottom:12px;min-width:0}
.hero{padding:18px 16px}
.big{font-size:44px;font-weight:800;letter-spacing:-.03em;line-height:1}
.big small{font-size:18px;font-weight:600;color:var(--muted);margin-left:4px;letter-spacing:0}
.muted{color:var(--muted)}
.small{font-size:13px}
.row{display:flex;gap:12px;align-items:center;justify-content:space-between;flex-wrap:wrap}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.grid2>*{min-width:0}
.bar{height:10px;border-radius:99px;background:var(--accent-soft);overflow:hidden;margin-top:12px}
.bar>i{display:block;height:100%;background:var(--accent);border-radius:99px;min-width:0}
.bar.food{background:var(--food-soft)}.bar.food>i{background:var(--food)}
.stat b{display:block;font-size:24px;font-weight:800;letter-spacing:-.02em;line-height:1.1}
.stat span{font-size:12.5px;color:var(--muted)}
.tag{display:inline-block;font-size:12px;font-weight:700;padding:3px 9px;border-radius:99px;background:var(--accent-soft);color:var(--accent)}
.tag.sport{background:var(--sport-soft);color:var(--sport)}
.tag.food{background:var(--food-soft);color:var(--food)}
.tag.water{background:var(--water-soft);color:var(--water)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;min-height:44px;padding:0 16px;border-radius:12px;background:var(--accent);color:var(--on-accent);font-weight:700}
.btn.ghost{background:transparent;color:var(--accent);border:1.5px solid var(--line)}
.btn.sport{background:var(--sport);color:#fff}
.btn.water{background:var(--water-soft);color:var(--water)}
.btn.danger{background:transparent;color:var(--warn);border:1.5px solid var(--line)}
.btn.block{width:100%}
.tag{white-space:nowrap;flex:none}
.btn.block{white-space:normal;text-align:center;padding-block:8px}
.hist>div{min-width:0}
.sgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.sgrid>*{min-width:0}
@media (max-width:359px){.sgrid{grid-template-columns:1fr}}
.btn.sm{white-space:nowrap;flex:none;min-height:38px;padding:0 12px;font-size:14px}
:focus-visible{outline:2.5px solid var(--accent);outline-offset:2px}
.in{width:100%;min-height:44px;padding:8px 12px;border-radius:12px;border:1.5px solid var(--line);background:var(--tint);color:var(--ink);min-width:0}
textarea.in{resize:vertical}
.lbl{display:block;font-size:13px;font-weight:600;color:var(--muted);margin:12px 0 5px}
.inwrap{display:flex;align-items:center;gap:8px}.inwrap span{color:var(--muted);font-size:13px;white-space:nowrap}
.form{display:grid;grid-template-columns:1fr 1fr;gap:8px 10px;align-items:end}.form .btn{grid-column:1/-1}
.form .lbl{margin-top:0}
.seg{display:flex;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:3px;gap:3px;margin-bottom:12px}
.seg button{flex:1;min-height:38px;border-radius:11px;font-weight:700;font-size:13.5px;color:var(--muted);min-width:0}
.seg button.on{background:var(--accent);color:var(--on-accent)}
.days{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;margin-bottom:12px}
.days button{padding:8px 0;border-radius:12px;background:var(--surface);border:1px solid var(--line);font-size:13px;font-weight:700;color:var(--muted);display:flex;flex-direction:column;align-items:center;gap:2px}
.days button b{font-size:16px;color:var(--ink)}
.days button.on{background:var(--accent);border-color:var(--accent);color:var(--on-accent)}
.days button.on b{color:var(--on-accent)}
.days button.now:not(.on){border-color:var(--accent)}
.slot{display:grid;grid-template-columns:auto minmax(0,1fr) auto auto;gap:6px 10px;align-items:center;padding:12px 0;border-bottom:1px solid var(--line)}.slot .chk{grid-row:1/3}.slot .slot-lbl{grid-column:2}.slot .slot-k{grid-column:3/5;grid-row:1}.slot select{grid-column:2/4;grid-row:2;margin:0;min-height:42px;font-weight:600}.slot .arrow{grid-column:4;grid-row:2}
.slot:last-child{border-bottom:0}
.slot-lbl{font-size:12px;font-weight:700;letter-spacing:.05em;text-transform:uppercase;color:var(--muted)}
.slot-k{text-align:right;font-weight:800;font-size:17px;line-height:1.1}
.slot-k small{display:block;font-size:11px;font-weight:600;color:var(--muted)}
.chk input{width:26px;height:26px;accent-color:var(--accent);margin:0}
.plan{padding:11px 0;border-bottom:1px solid var(--line)}.plan:last-child{border-bottom:0}.plan select{min-height:42px;font-weight:600}
.arrow{width:34px;height:34px;border-radius:10px;border:1px solid var(--line);display:grid;place-items:center;color:var(--muted);font-size:20px;line-height:1}
.wk{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center}
.wd{display:flex;flex-direction:column;align-items:center;gap:7px;padding:8px 0;border-radius:12px;font-size:12px;font-weight:700;color:var(--muted)}
.wd.today{background:var(--accent-soft);color:var(--accent)}
.wd.fut{opacity:.45}
.dot{width:11px;height:11px;border-radius:50%;border:2px solid var(--line);display:block}
.dot.food.on{background:var(--food);border-color:var(--food)}.dot.food.half{border-color:var(--food)}
.dot.water.on{background:var(--water);border-color:var(--water)}.dot.water.half{border-color:var(--water)}
.dot.sport.on{background:var(--sport);border-color:var(--sport)}
.legend{display:flex;gap:14px;flex-wrap:wrap;margin-top:8px;font-size:12px;color:var(--muted)}
.legend i{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:5px;vertical-align:-1px}
.ring{display:flex;align-items:center;gap:16px}
.ring svg{width:112px;height:112px;flex:none}
.ring .bg{stroke:var(--water-soft)}.ring .fg{stroke:var(--water);transition:stroke-dashoffset .4s}
.wbtns{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.chart{width:100%;height:auto;display:block}
.chart .gl{stroke:var(--line);stroke-width:1}
.chart .ax{fill:var(--muted);font-size:10.5px;font-family:var(--f)}
.chart .plan{stroke:var(--muted);stroke-width:1.6;stroke-dasharray:5 4;fill:none}
.chart .goal{stroke:var(--sport);stroke-width:1.4;stroke-dasharray:2 4}
.chart .real{stroke:var(--accent);stroke-width:2.6;fill:none;stroke-linejoin:round;stroke-linecap:round}
.chart .pt{fill:var(--surface);stroke:var(--accent);stroke-width:2}
.chart .lastpt{fill:var(--accent)}
.chart .vl{fill:var(--ink);font-size:12px;font-weight:800;font-family:var(--f)}
.chart .gt{fill:var(--sport);font-size:10.5px;font-weight:700;font-family:var(--f)}
.lg{display:flex;gap:14px;flex-wrap:wrap;font-size:12px;color:var(--muted);margin-top:6px}
.lg i{display:inline-block;width:16px;height:0;border-top:2.5px solid;vertical-align:3px;margin-right:5px}
.hist{display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--line);gap:10px}
.hist:last-child{border-bottom:0}
.hist b{font-size:17px}
.link{color:var(--muted);font-size:13px;font-weight:600;text-decoration:underline;padding:6px}
.link.warn{color:var(--warn)}
.steps{margin:10px 0 0;padding:0;list-style:none}
.steps li{display:grid;grid-template-columns:52px 1fr;gap:10px;padding:9px 0;border-top:1px solid var(--line)}
.steps li b{font-size:15px}
.steps small{color:var(--muted);display:block}
.mini{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.mini div{background:var(--tint);border-radius:14px;padding:12px;min-width:0}
.mini b{display:block;font-size:20px;font-weight:800;letter-spacing:-.02em}
.mini span{font-size:12px;color:var(--muted)}
.shop{display:grid;grid-template-columns:auto 1fr auto;gap:12px;align-items:center;padding:11px 0;border-bottom:1px solid var(--line)}
.shop:last-child{border-bottom:0}
.shop.done{opacity:.45}.shop.done .nm{text-decoration:line-through}
.shop input{width:24px;height:24px;accent-color:var(--accent);margin:0}
.shop .nm{font-weight:600}.shop small{display:block;color:var(--muted);font-weight:500;font-size:12px}
.shop .qty{text-align:right;font-weight:800}.shop .qty small{font-weight:500}
.rcard{display:flex;justify-content:space-between;gap:12px;align-items:center;width:100%;text-align:left;padding:14px 16px;background:var(--surface);border:1px solid var(--line);border-radius:16px;margin-bottom:10px}
.rcard b{display:block}.rcard small{color:var(--muted)}
.warn{color:var(--warn)}
.notice{background:var(--food-soft);color:var(--food);border-radius:12px;padding:10px 12px;font-size:13.5px;font-weight:600;margin-top:10px}
.empty{color:var(--muted);text-align:center;padding:18px 8px}
/* tab bar */
.bar-nav{flex:none;background:var(--surface);border-top:1px solid var(--line);padding:6px 8px calc(6px + env(safe-area-inset-bottom,0px))}
.bar-nav nav{display:grid;grid-template-columns:repeat(5,1fr);gap:3px}
.tab{display:flex;flex-direction:column;align-items:center;gap:3px;padding:6px 0;border-radius:12px;font-size:11px;font-weight:700;color:var(--muted)}
.tab.on{color:var(--accent);background:var(--accent-soft)}
.tab.on svg{stroke-width:2.3}
/* sheet */
.sheet{position:fixed;inset:0;z-index:50;display:flex;align-items:flex-end;justify-content:center}
.sheet[hidden]{display:none!important}
.sheet-bg{position:absolute;inset:0;background:rgba(5,15,12,.5)}
.sheet-body{position:relative;width:100%;max-width:520px;max-height:90%;overflow:auto;background:var(--surface);border-radius:22px 22px 0 0;padding:10px max(16px,env(safe-area-inset-left,0px)) calc(24px + env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-right,0px));overscroll-behavior:contain}
.grab{width:42px;height:5px;border-radius:9px;background:var(--line);margin:0 auto 10px}
.sh-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:4px}
.x{width:36px;height:36px;border-radius:10px;background:var(--tint);font-size:22px;line-height:1;color:var(--muted)}
.x.sm{width:34px;height:34px;flex:none}
.item{background:var(--tint);border-radius:14px;padding:10px;margin-top:10px}
.item .in{background:var(--surface)}
.item-nums{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:8px 10px;align-items:center;margin-top:8px}
.item-nums .inwrap{grid-column:1}
.item-nums .x{grid-row:1/3;grid-column:2;background:var(--surface)}
.mine{font-size:13.5px;color:var(--muted)}.mine b{color:var(--ink)}
.note{font-size:12px;color:var(--muted);margin-top:4px}
.rtot{margin:14px 0;padding:12px;border-radius:14px;background:var(--accent-soft);color:var(--ink);font-size:14px}
.rtot b{font-size:18px}
.row2{display:grid;grid-template-columns:130px 1fr;gap:12px;align-items:end}
.hint{font-size:12.5px;color:var(--muted)}
details.newing{margin:12px 0;border:1px dashed var(--line);border-radius:14px;padding:10px 12px}
details.newing summary{font-weight:700;cursor:pointer;color:var(--accent)}
.f4{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{min-height:40px;padding:0 14px;border-radius:99px;border:1.5px solid var(--line);background:var(--surface);font-weight:700;font-size:14px;color:var(--ink)}
.chip.on{background:var(--accent);border-color:var(--accent);color:var(--on-accent)}
.vid{padding:14px 0;border-bottom:1px solid var(--line)}.vid:last-child{border-bottom:0}
.vt{font-weight:700;overflow-wrap:anywhere}
.vrow{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-top:10px}
a.btn{text-decoration:none}
.player{aspect-ratio:16/9;margin-top:10px;border-radius:12px;overflow:hidden;background:#000}.player iframe{width:100%;height:100%;border:0;display:block}
.vid.seen{opacity:.55}
.sw{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.sw button{width:34px;height:34px;border-radius:50%;border:2px solid var(--surface);box-shadow:0 0 0 1.5px var(--line)}
.sw input[type=color]{width:46px;height:36px;padding:0;border:1.5px solid var(--line);border-radius:10px;background:var(--surface)}
.banner{display:flex;gap:10px;align-items:center;justify-content:space-between;background:var(--accent-soft);border-radius:16px;padding:12px 14px;margin-bottom:12px;font-weight:600;font-size:14px}
@media (max-width:359px){.form{grid-template-columns:1fr}.top h1{font-size:23px}}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
@media (max-width:360px){.big{font-size:38px}}
</style>

<div id="shell"><header id="topbar"></header><main id="app"></main><div class="bar-nav"><nav id="nav" aria-label="Navigation"></nav></div></div>
<div class="sheet" id="sheet" hidden><div class="sheet-bg" data-act="closesheet"></div><div class="sheet-body" id="sheetBody" role="dialog" aria-modal="true"></div></div>

<script>
/* ---------- helpers ---------- */
const $=s=>document.querySelector(s);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const pad=n=>String(n).padStart(2,'0');
const ds=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
const today=()=>ds(new Date());
const pd=s=>{const [y,m,d]=s.split('-').map(Number);return new Date(y,m-1,d)};
const addD=(s,n)=>{const d=pd(s);d.setDate(d.getDate()+n);return ds(d)};
const diffD=(a,b)=>Math.round((pd(b)-pd(a))/864e5);
const monday=s=>addD(s,-((pd(s).getDay()+6)%7));
const dowOf=s=>(pd(s).getDay()+6)%7;
const fr=(n,d=0)=>Number(n||0).toLocaleString('fr-FR',{minimumFractionDigits:d,maximumFractionDigits:d});
const clamp=(n,a,b)=>Math.min(b,Math.max(a,n));
const MONTHS=['janv','févr','mars','avr','mai','juin','juil','août','sept','oct','nov','déc'];
const DOW=['Lun','Mar','Mer','Jeu','Ven','Sam','Dim'];
const SLOTS=[['pd','Petit-déj'],['midi','Midi'],['coll','Collation'],['soir','Soir']];
const KEY='suivi-minceur-v1';

/* ---------- données de départ ---------- */
const ING0=[
['Lentilles corail (sèches)',358,24,60,2,1,'Poids sec'],
['Riz basmati (cuit)',130,2.7,28,0.3,0.35,'Poids cuit, environ 35 % en cru'],
['Pois chiches (boîte, égouttés)',139,7.8,19,2.9,1,''],
['Haricots rouges (boîte, égouttés)',127,8.7,23,0.5,1,''],
['Pâtes complètes (cuites)',125,5,25,1,0.4,'Poids cuit, environ 40 % en cru'],
['Quinoa (cuit)',120,4.4,21,1.9,0.35,'Poids cuit, environ 35 % en cru'],
["Flocons d'avoine",372,13.5,60,7,1,''],
['Pain complet',250,9,45,3,1,'1 tranche ≈ 40 g'],
['Pomme de terre (cuite)',87,2,20,0.1,1,''],
['Œuf',143,12.6,0.7,9.5,1,'1 œuf ≈ 55 g'],
['Tofu ferme',125,13,2,7.5,1,''],
['Skyr nature',63,11,4,0.2,1,'1 pot ≈ 150 g'],
['Yaourt nature',60,4,5,3,1,'1 pot ≈ 125 g'],
['Cabillaud (cuit)',105,23,0,1,1.25,'Poids cuit, environ 125 % en cru'],
['Oignon',40,1.1,9,0.1,1,''],
['Carotte',41,0.9,9.6,0.2,1,''],
['Courgette',17,1.2,3.1,0.3,1,''],
['Épinards (frais)',23,2.9,3.6,0.4,1,''],
['Champignons',22,3.1,3.3,0.3,1,''],
['Poivron',31,1,6,0.3,1,''],
['Concombre',15,0.7,3.6,0.1,1,''],
['Salade verte',15,1.4,2.2,0.2,1,''],
['Tomates concassées',24,1.2,4,0.2,1,''],
['Soupe de légumes',35,1,6,0.8,1,'Maison ou brique sans crème'],
['Lait de coco léger',70,0.6,2,6.5,1,'Environ 1 g par ml'],
["Huile d'olive",884,0,0,100,1,'1 cuillère à soupe ≈ 10 g'],
['Épices (curry, cumin…)',250,10,40,10,1,'Quantités très faibles'],
['Pomme',52,0.3,14,0.2,1,'1 pomme ≈ 150 g'],
['Banane',89,1.1,23,0.3,1,'1 banane ≈ 120 g']];
const REC0=[
['r1','Skyr, avoine et pomme',50,[['Skyr nature',300],["Flocons d'avoine",100],['Pomme',200]],"Mélange le skyr et les flocons d'avoine, ajoute la pomme coupée en dés. Prêt en 2 min."],
['r2','Yaourt et banane',50,[['Yaourt nature',250],['Banane',200]],'Coupe la banane en rondelles et pose-la sur le yaourt.'],
['r3','Dahl de lentilles corail',40,[['Lentilles corail (sèches)',160],['Oignon',100],['Carotte',150],['Lait de coco léger',200],['Tomates concassées',200],['Épinards (frais)',100],["Huile d'olive",10],['Épices (curry, cumin…)',6],['Riz basmati (cuit)',250]],"Fais revenir l'oignon et les carottes dans l'huile 5 min avec les épices. Ajoute les lentilles rincées, les tomates, le lait de coco et 400 ml d'eau. Cuis 20 min, ajoute les épinards à la fin. Sers sur le riz."],
['r4','Omelette aux légumes',55,[['Œuf',220],['Courgette',200],['Épinards (frais)',100],['Champignons',100],["Huile d'olive",10],['Salade verte',100],['Pomme de terre (cuite)',400]],"Fais revenir la courgette, les champignons et les épinards dans l'huile 5 min. Verse les œufs battus et cuis 3 min. Sers avec la salade et les pommes de terre cuites."],
['r5','Poêlée pois chiches, tomates, épinards',45,[['Pois chiches (boîte, égouttés)',400],['Tomates concassées',300],['Épinards (frais)',200],['Oignon',100],["Huile d'olive",10],['Épices (curry, cumin…)',3],['Œuf',110],['Pain complet',80]],"Fais revenir l'oignon et les épices dans l'huile. Ajoute les tomates, les pois chiches et les épinards, 10 min. Cuis les œufs au plat à part et sers avec le pain."],
['r6','Bowl tofu et quinoa',52,[['Tofu ferme',250],['Quinoa (cuit)',400],['Poivron',150],['Concombre',150],["Huile d'olive",10]],"Fais dorer le tofu en cubes dans l'huile 8 min. Mélange avec le quinoa cuit, le poivron et le concombre coupés."],
['r7','Pâtes, haricots rouges et légumes',55,[['Pâtes complètes (cuites)',300],['Haricots rouges (boîte, égouttés)',200],['Tomates concassées',300],['Courgette',150],['Oignon',80],["Huile d'olive",10]],"Cuis les pâtes. Fais revenir l'oignon et la courgette dans l'huile, ajoute les tomates et les haricots 10 min. Mélange le tout."],
['r8','Cabillaud au four, légumes et riz',55,[['Cabillaud (cuit)',300],['Courgette',200],['Carotte',150],['Riz basmati (cuit)',250],["Huile d'olive",10]],"Four à 200 °C : cabillaud, courgette et carotte en lamelles avec l'huile, 20 min. Sers avec le riz."],
['r9','Soupe, œufs durs et pain',52,[['Soupe de légumes',700],['Œuf',220],['Pain complet',120]],'Chauffe la soupe. Cuis les œufs durs 10 min. Sers avec le pain.']];
const WEEK0=[
 {pd:'r1',midi:'r3',coll:'r2',soir:'r4'},{pd:'r1',midi:'r6',coll:'r2',soir:'r9'},
 {pd:'r1',midi:'r5',coll:'r2',soir:'r8'},{pd:'r1',midi:'r7',coll:'r2',soir:'r9'},
 {pd:'r1',midi:'r3',coll:'r2',soir:'r4'},{pd:'r1',midi:'r6',coll:'r2',soir:'r5'},
 {pd:'r1',midi:'r8',coll:'r2',soir:'r7'}];
/* séances : [étape, minutes, MET, consigne] */
const SES={
 A:{n:'Marche rapide',steps:[['Échauffement',5,3,'Marche tranquille'],['Marche rapide',45,4.3,'Tu peux parler, mais plus chanter'],['Retour au calme',5,3,'Ralentis peu à peu'],['Étirements',5,2.3,'Mollets, cuisses, hanches, 30 s chacun']]},
 B:{n:'Marche et course alternées',steps:[['Échauffement',5,4.3,'Marche rapide, monte doucement'],['Course lente',10,8.3,'10 fois 1 min, à une allure où tu parles encore'],['Marche entre les courses',20,4.3,'10 fois 2 min, marche vite'],['Marche rapide',15,4.3,'Rythme régulier'],['Retour au calme',5,3,'Ralentis peu à peu'],['Étirements',5,2.3,'Mollets, cuisses, hanches, 30 s chacun']]},
 C:{n:'Course continue',steps:[['Échauffement',10,4.3,'Marche rapide, monte doucement'],['Course continue',35,8.3,'Allure lente. Essoufflée ? Marche 1 min puis repars'],['Retour au calme',10,3,'Marche, ralentis peu à peu'],['Étirements',5,2.3,'Mollets, cuisses, hanches, 30 s chacun']]}};
const SEQ={1:['A','A','A','A'],2:['B','B','B','A'],3:['C','C','C','A']};
const FREE=[['Marche rapide',4.3],['Marche tranquille',3],['Course lente',8.3],['Vélo tranquille',6.8],['Natation douce',5.8]];

const SKEY='suivi-minceur-side';
const COL0={a:'#C92A63',b:'#1F67C9'};
const SWATCH=['#C92A63','#E0559A','#8E44AD','#1F67C9','#0E8486','#2E8B57','#D9822B','#4A5568'];
function newPerson(w){const t=today(),a=w==='a';
 const pct={};REC0.forEach(r=>{pct[r[0]]=a?r[2]:100-r[2]});
 return{name:a?'Moi':'Lui',color:COL0[w],configured:a,
  profile:a?{sex:'f',age:21,height:160,weight:60,target:52.5,activity:1.3,kcal:1500,start:t,weeks:16,sessions:4}
           :{sex:'m',age:22,height:178,weight:75,target:75,activity:1.55,kcal:2900,start:t,weeks:16,sessions:4},
  weights:[{d:t,w:a?60:75}],log:{},water:{},sport:{},pct,videos:[],deezer:''}}
function defaultDB(){return{v:3,updatedAt:0,
 shared:{ingredients:ING0.map(([n,k,p,c,l,buy,note])=>({n,k,p,c,l,buy,note})),
  recipes:REC0.map(([id,n,pct,items,steps])=>({id,n,items:items.map(([n,g])=>({n,g})),steps})),
  week:JSON.parse(JSON.stringify(WEEK0)),shop:{}},
 people:{a:newPerson('a'),b:newPerson('b')}}}
let DB,SIDE='a',migrated=false;
try{SIDE=localStorage.getItem(SKEY)==='b'?'b':'a'}catch(e){}
const me=()=>DB.people[SIDE];
const nm=p=>(DB.people[p].name||'').trim()||(p==='a'?'Moi':'Lui');
/* S : accès à la personne affichée (me) et aux données partagées */
const S={};
['name','color','configured','profile','weights','log','water','sport','pct','videos','deezer'].forEach(k=>Object.defineProperty(S,k,{get:()=>me()[k],set:v=>{me()[k]=v}}));
['ingredients','recipes','week','shop'].forEach(k=>Object.defineProperty(S,k,{get:()=>DB.shared[k],set:v=>{DB.shared[k]=v}}));
function fixW(p){if(p&&p.weights&&p.weights.length===1&&p.profile&&p.profile.weight>0&&p.weights[0].w!==p.profile.weight)p.weights[0].w=p.profile.weight}
function fixDB(o){const d=defaultDB();
 o.shared=Object.assign(d.shared,o.shared||{});
 o.people=o.people||{};
 for(const p of['a','b']){const base=newPerson(p),x=o.people[p]||{};x.profile=Object.assign(base.profile,x.profile||{});
  o.people[p]=Object.assign(base,x);o.people[p].pct=Object.assign(base.pct,x.pct||{});fixW(o.people[p])}
 o.v=3;o.updatedAt=o.updatedAt||0;return o}
function fromOld(st){const o=defaultDB(),a=o.people.a;o.updatedAt=st.updatedAt||0;
 if(st.profile)a.profile=Object.assign(a.profile,st.profile);
 if(st.weights&&st.weights.length)a.weights=st.weights;
 ['water','sport','log'].forEach(k=>{if(st[k])a[k]=st[k]});
 ['ingredients','week','shop'].forEach(k=>{if(st[k])o.shared[k]=st[k]});
 if(st.recipes){o.shared.recipes=st.recipes.map(r=>({id:r.id,n:r.n,items:r.items,steps:r.steps}));st.recipes.forEach(r=>{if(typeof r.pct==='number'){a.pct[r.id]=r.pct;o.people.b.pct[r.id]=100-r.pct}})}
 const keep=DB;DB=o;const sd=SIDE;SIDE='a';
 for(const d in (st.eaten||{})){const w=o.shared.week[dowOf(d)];for(const [sl] of SLOTS){if(st.eaten[d][sl]){const r=recById(w[sl]);if(r)(a.log[d]=a.log[d]||[]).push(recEntry(r,1,sl))}}}
 for(const d in (st.extra||{})){if(st.extra[d]>0)(a.log[d]=a.log[d]||[]).push({id:uid(),n:'Autre',k:st.extra[d],p:0,c:0,l:0})}
 SIDE=sd;DB=keep;migrated=true;return o}
function loadDB(raw){if(!raw||typeof raw!=='object')return defaultDB();return raw.v===3?fixDB(raw):fixDB(fromOld(raw))}

/* ---------- état et sauvegarde ---------- */
DB=defaultDB();
const ui={tab:'suivi',day:dowOf(today()),fsub:'jour',add:{tab:'rec',mult:1},armDay:false,sess:null,armW:null,armR:false,armRecipe:false,armV:null,play:null,rid:null,sheet:null,g:{type:'Haut du corps',int:1,min:60,date:'',note:''},deezerEdit:false,vmsg:''};
let docRef=null,saveT=null,writing=false,dirty=false,syncMsg='Sauvegardé sur cet appareil seulement.';
const SYNC_OK='Synchronisé en direct avec les personnes qui ont accès à l\'appli.';
let parts=null,lastSent={c:'',a:'',b:''},pendingRender=false;
const partOf=k=>k==='c'?DB.shared:DB.people[k];
const pj=o=>{const r=Object.assign({},o);delete r.ts;return JSON.stringify(r)};
function setPart(k,v){if(k==='c')DB.shared=Object.assign(defaultDB().shared,v);else{const base=newPerson(k);DB.people[k]=Object.assign(base,v,{profile:Object.assign(base.profile,v.profile||{}),pct:Object.assign(base.pct,v.pct||{})});fixW(DB.people[k])}}
async function pushRemote(){
  if(!parts)return; if(writing){dirty=true;return;} writing=true;
  try{for(const k of['c','a','b']){const o=partOf(k),j=pj(o);if(j!==lastSent[k]){o.ts=Date.now();await parts[k].set({v:1,state:o});lastSent[k]=j}}syncMsg=SYNC_OK;try{localStorage.setItem(KEY,JSON.stringify(DB))}catch(e){}}
  catch(e){syncMsg='Synchronisation impossible pour le moment (accès en lecture seule ou hors ligne). Les données restent sur cet appareil.'}
  writing=false; if(dirty){dirty=false;pushRemote()}
}
function save(){
  DB.updatedAt=Date.now();
  try{localStorage.setItem(KEY,JSON.stringify(DB))}catch(e){}
  clearTimeout(saveT);saveT=setTimeout(pushRemote,300);
}
function softRender(){const ae=document.activeElement;if(ui.play&&ui.tab==='media'){pendingRender=true;return}if(!$('#sheet').hidden||(ae&&/INPUT|TEXTAREA|SELECT/.test(ae.tagName)&&$('#app').contains(ae))){pendingRender=true;return}render()}
function adopt(k,sn){if(!sn||!sn.exists)return;const d=sn.data(),st=d&&d.state;if(!st)return;const cur=partOf(k);
  if((st.ts||0)>(cur.ts||0)){setPart(k,st);const same=pj(st)===pj(partOf(k));lastSent[k]=same?pj(partOf(k)):'';if(!same)setTimeout(pushRemote,50);try{localStorage.setItem(KEY,JSON.stringify(DB))}catch(e){}applyTheme();softRender()}}
document.addEventListener('focusout',()=>{if(!pendingRender)return;setTimeout(()=>{if(!pendingRender)return;const ae=document.activeElement;if((ae&&/INPUT|TEXTAREA|SELECT/.test(ae.tagName))||!$('#sheet').hidden)return;render()},400)});
async function initRemote(){
  try{
    const c=window.claude; if(!c||!c.use)return;
    const user=await c.use('user'); const db=await c.use('db');
    const id=user&&await user.id(); if(!db||!id)return;
    const P={c:db.doc('shared/common'),a:db.doc('shared/a'),b:db.doc('shared/b')};
    const snaps=await Promise.all(['c','a','b'].map(k=>P[k].get()));
    if(!snaps[0].exists&&!snaps[1].exists&&!snaps[2].exists){
      try{const sn=await db.doc('data/users/'+id+'/state').get();const d=sn.exists&&sn.data();if(d&&d.state&&(d.updatedAt||0)>(DB.updatedAt||0)){DB=loadDB(d.state);migrated=false;applyTheme();render()}}catch(e){}
    }
    parts=P;
    ['c','a','b'].forEach((k,i)=>adopt(k,snaps[i]));
    ['c','a','b'].forEach(k=>P[k].onSnapshot(sn=>adopt(k,sn),()=>{}));
    pushRemote();
  }catch(e){}
}

/* ---------- calculs ---------- */
const ingBy=n=>S.ingredients.find(i=>i.n===n);
const recById=id=>S.recipes.find(r=>r.id===id);
const cmp=(a,b)=>String(a).localeCompare(String(b),'fr',{sensitivity:'base'});
const ingSorted=()=>[...S.ingredients].sort((a,b)=>cmp(a.n,b.n));
const recSorted=()=>[...S.recipes].sort((a,b)=>cmp(a.n,b.n));
const pctOf=r=>{const v=S.pct[r.id];return typeof v==='number'?v:50};
function itemM(it,pct){const g=Math.round(Number(it.g||0)*pct/100);const i=ingBy(it.n);if(!i)return{g,k:0,p:0,c:0,l:0,bad:true};const f=g/100;return{g,k:f*i.k,p:f*i.p,c:f*i.c,l:f*i.l}}
function recTot(r){return r.items.reduce((a,it)=>{const m=itemM(it,pctOf(r));a.k+=m.k;a.p+=m.p;a.c+=m.c;a.l+=m.l;a.g+=m.g;return a},{k:0,p:0,c:0,l:0,g:0})}
function recTot2(r){return r.items.reduce((a,it)=>{const i=ingBy(it.n);if(i){const f=Number(it.g||0)/100;a.k+=f*i.k}return a},{k:0})}
const curW=()=>{const ws=[...S.weights].sort((a,b)=>a.d<b.d?-1:1);return ws.length?ws[ws.length-1].w:S.profile.weight};
const sessKcal=(t,w)=>SES[t].steps.reduce((a,s)=>a+s[1]*s[2],0)/60*(w||curW());
const sessMin=t=>SES[t].steps.reduce((a,s)=>a+s[1],0);
const mode=()=>{const P=S.profile;return P.target<P.weight-.4?'loss':P.target>P.weight+.4?'gain':'keep'};
const weekNo=()=>Math.max(1,Math.floor(diffD(S.profile.start,today())/7)+1);
const phaseOf=n=>n<=4?1:n<=8?2:3;
function dayEaten(date){return(S.log[date]||[]).reduce((o,e)=>({k:o.k+e.k,p:o.p+(e.p||0),c:o.c+(e.c||0),l:o.l+(e.l||0),n:o.n+1}),{k:0,p:0,c:0,l:0,n:0})}
const uid=()=>Math.random().toString(36).slice(2,9);
function recEntry(r,m,slot){const t=recTot(r),q=x=>Math.round(x*m*10)/10;return{id:uid(),n:r.n,k:Math.round(t.k*m),p:q(t.p),c:q(t.c),l:q(t.l),r:r.id,s:slot||null,m}}
function logAdd(date,e){(S.log[date]=S.log[date]||[]).push(e);save()}
function dayPlanned(i){const w=S.week[i];let k=0,p=0,c=0,l=0;for(const [s] of SLOTS){const r=recById(w[s]);if(r){const t=recTot(r);k+=t.k;p+=t.p;c+=t.c;l+=t.l}}return{k,p,c,l}}
const sportMin=d=>(S.sport[d]||[]).reduce((a,s)=>a+s.min,0);
const sportKcal=d=>(S.sport[d]||[]).reduce((a,s)=>a+s.kcal,0);
const waterBase=()=>Math.round(33*curW()/50)*50;
const waterGoal=d=>Math.round((33*curW()+sportMin(d)/60*500)/50)*50;
function weekSessions(){const m=monday(today());let n=0;for(let i=0;i<7;i++)n+=(S.sport[addD(m,i)]||[]).length;return n}
function gymAvg(){const l=[];for(const d of Object.keys(S.sport).sort())for(const x of S.sport[d])if(x.t==='gym')l.push(x.kcal);const r=l.slice(-6);return r.length?r.reduce((a,b)=>a+b,0)/r.length:5*curW()}
function calc(){
  const P=S.profile,w=curW(),m=SIDE==='b';
  const bmr=10*w+6.25*P.height-5*P.age+(P.sex==='m'?5:-161),tdee=bmr*P.activity;
  let avg,per,sportDay;
  if(m){avg=gymAvg();per=P.sessions||0;sportDay=per*avg/7}
  else{const seq=SEQ[phaseOf(weekNo())];per=seq.length;avg=seq.reduce((a,t)=>a+sessKcal(t,w),0)/per;sportDay=per*avg/7}
  const deficit=tdee+sportDay-P.kcal;
  const prot=(m?1.6:1.2)*w,fat=P.kcal*.3/9,carb=(P.kcal-prot*4-fat*9)/4;
  return{bmr,tdee,avg,per,sportDay,deficit,perWeek:deficit*7/7700,prot,fat,carb,imc:w/Math.pow(P.height/100,2)}
}
function pace(){
  const ws=[...S.weights].sort((a,b)=>a.d<b.d?-1:1);if(ws.length<2)return null;
  const a=ws[0],b=ws[ws.length-1],days=diffD(a.d,b.d);if(days<7)return null;
  return(a.w-b.w)/(days/7)}

/* ---------- vues ---------- */
const ICONS={
 suivi:'<path d="M5 20V11M12 20V4M19 20v-6"/>',
 poids:'<circle cx="12" cy="12" r="9"/><path d="M12 12l3.5-3.5M7.5 14.5h.01M9 9.5h.01M12 7.5h.01"/>',
 repas:'<path d="M6 3v6a2.5 2.5 0 0 0 5 0V3M8.5 11v10M17 21V3c-2.2 1.2-3.5 3.7-3.5 7v3h3.5"/>',
 sport:'<path d="M3 12h4l3-8 4 16 3-8h4"/>'};
const tabsNow=()=>[['suivi','Suivi'],['poids','Poids'],['repas','Repas'],['sport',SIDE==='a'?'Sport':'Salle'],['media',SIDE==='a'?'Podcasts':'Musique']];
ICONS.mediaa='<rect x="3" y="5" width="18" height="14" rx="3"/><path d="M10 9.5v5l4.2-2.5z"/>';
ICONS.mediab='<path d="M9 18V6l10-2v12"/><circle cx="6.5" cy="18" r="2.5"/><circle cx="16.5" cy="16" r="2.5"/>';
function renderNav(){$('#nav').innerHTML=tabsNow().map(([k,l])=>`<button class="tab ${ui.tab===k?'on':''}" data-tab="${k}" aria-label="${l}" ${ui.tab===k?'aria-current="page"':''}><svg viewBox="0 0 24 24">${ICONS[k==='media'?'media'+SIDE:k]}</svg>${l}</button>`).join('')}
function onColor(h){const m=/^#?([0-9a-f]{6})$/i.exec(h||'');if(!m)return'#FFFFFF';const n=parseInt(m[1],16),r=n>>16,g=n>>8&255,b=n&255;return(.299*r+.587*g+.114*b)/255>.62?'#1A1015':'#FFFFFF'}
const MODES=[['auto','Auto'],['light','Clair'],['dark','Sombre']];
const getMode=()=>{try{const m=localStorage.getItem('sante-mode');return m==='light'||m==='dark'?m:'auto'}catch(e){return'auto'}};
function applyMode(m){const r=document.documentElement;if(m==='auto')r.removeAttribute('data-theme');else r.setAttribute('data-theme',m);try{localStorage.setItem('sante-mode',m)}catch(e){}}
function applyTheme(){const st=document.documentElement.style;st.setProperty('--user',S.color);st.setProperty('--on-user',onColor(S.color))}
function renderTop(){const pill=p=>{const c=DB.people[p].color;return`<button class="${SIDE===p?'on':''}" data-act="side" data-p="${p}" style="--pc:${esc(c)};--pon:${onColor(c)}" aria-pressed="${SIDE===p}"><i></i><span>${esc(nm(p))}</span></button>`};
  $('#topbar').innerHTML=`<div class="who">${pill('a')}${pill('b')}</div><button class="gear" data-act="settings" aria-label="Réglages">${GEAR}</button>`}
const GEAR='<svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.7 1.7 0 0 0 .3 1.8l.1.1a2 2 0 1 1-2.8 2.8l-.1-.1a1.7 1.7 0 0 0-1.8-.3 1.7 1.7 0 0 0-1 1.5V21a2 2 0 1 1-4 0v-.1a1.7 1.7 0 0 0-1.1-1.5 1.7 1.7 0 0 0-1.8.3l-.1.1a2 2 0 1 1-2.8-2.8l.1-.1a1.7 1.7 0 0 0 .3-1.8 1.7 1.7 0 0 0-1.5-1H3a2 2 0 1 1 0-4h.1a1.7 1.7 0 0 0 1.5-1.1 1.7 1.7 0 0 0-.3-1.8l-.1-.1a2 2 0 1 1 2.8-2.8l.1.1a1.7 1.7 0 0 0 1.8.3H9a1.7 1.7 0 0 0 1-1.5V3a2 2 0 1 1 4 0v.1a1.7 1.7 0 0 0 1 1.5 1.7 1.7 0 0 0 1.8-.3l.1-.1a2 2 0 1 1 2.8 2.8l-.1.1a1.7 1.7 0 0 0-.3 1.8V9a1.7 1.7 0 0 0 1.5 1H21a2 2 0 1 1 0 4h-.1a1.7 1.7 0 0 0-1.5 1z"/></svg>';
function head(title,sub){return`<div class="top"><div><h1>${title}</h1><div class="sub">${sub||''}</div></div></div>`}
const dateLong=d=>pd(d).toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long'});
const opts=(list,sel)=>list.map(([v,l])=>`<option value="${esc(v)}" ${String(v)===String(sel)?'selected':''}>${esc(l)}</option>`).join('');

function vSuivi(){
  const P=S.profile,t=today(),w=curW(),md=mode(),chg=w-P.weight,total=Math.max(.1,Math.abs(P.target-P.weight));
  const prog=md==='keep'?clamp(1-Math.abs(w-P.target)/3,0,1):clamp((md==='loss'?-chg:chg)/total,0,1),c=calc(),e=dayEaten(t),wg=waterGoal(t),wm=S.water[t]||0;
  const wn=weekNo(),ph=phaseOf(wn),seq=SEQ[ph],per=c.per,done=weekSessions(),mon=monday(t);
  const phTxt=SIDE==='b'?`Salle : ${per} séances par semaine, à ton rythme`:ph===1?'Marche rapide, 4 séances':ph===2?'3 séances marche et course, 1 marche':'3 séances de course, 1 marche';
  const strip=DOW.map((n,i)=>{const d=addD(mon,i),fut=d>t,en0=dayEaten(d),nf=en0.n?(en0.k>=S.profile.kcal*.6?3:1):0,wl=S.water[d]||0,sp=(S.sport[d]||[]).length;
    return`<div class="wd ${d===t?'today':''} ${fut?'fut':''}"><span>${n}</span><i class="dot food ${nf>=3?'on':nf>0?'half':''}"></i><i class="dot water ${wl>=waterBase()*.9?'on':wl>0?'half':''}"></i><i class="dot sport ${sp?'on':''}"></i></div>`}).join('');
  let kc=0,kn=0;for(let i=0;i<7;i++){const d=addD(mon,i);if(d<=t){const x=dayEaten(d);if(x.n>0){kc+=x.k;kn++}}}
  const ws=[...S.weights].sort((a,b)=>a.d<b.d?-1:1);let wdelta='–';
  const ref=[...ws].reverse().find(x=>diffD(x.d,t)>=7);if(ref)wdelta=(w-ref.w>0?'+':'')+fr(w-ref.w,1)+' kg';
  const toGo=md==='gain'?Math.max(0,P.target-w):md==='loss'?Math.max(0,w-P.target):Math.abs(w-P.target);
  return head('Aujourd’hui',dateLong(t))+(S.configured?'':`<div class="banner"><span>Commence par régler ton profil : poids, taille, âge.</span><button class="btn sm" data-act="settings">Régler</button></div>`)+`
  <div class="card hero">
    <div class="row"><div><div class="muted small">Poids actuel</div><div class="big">${fr(w,1)}<small>kg</small></div></div>
    <div style="text-align:right;margin-left:auto"><div class="tag">${chg>0.049?'+':chg<-0.049?'−':''}${fr(Math.abs(chg),1)} kg depuis le début</div><div class="muted small" style="margin-top:6px">Objectif ${fr(P.target,1)} kg</div></div></div>
    <div class="bar" role="progressbar" aria-valuenow="${Math.round(prog*100)}" aria-valuemin="0" aria-valuemax="100"><i style="width:${prog*100}%"></i></div>
    <div class="row small muted" style="margin-top:8px"><span>${md==='keep'?'Objectif : rester stable':Math.round(prog*100)+' % du chemin'}</span><span>${md==='keep'?'Écart':'Encore'} ${fr(toGo,1)} kg</span></div>
  </div>
  <div class="grid2">
    <button class="card stat" data-tab="repas" style="text-align:left;margin:0 0 12px"><span>Repas du jour</span><b style="color:var(--food)">${fr(e.k)}</b><span>sur ${fr(S.profile.kcal)} kcal</span><div class="bar food"><i style="width:${clamp(e.k/S.profile.kcal*100,0,100)}%"></i></div></button>
    <button class="card stat" data-tab="repas" style="text-align:left;margin:0 0 12px"><span>Eau</span><b style="color:var(--water)">${fr(wm/1000,2)} L</b><span>sur ${fr(wg/1000,2)} L</span><div class="bar" style="background:var(--water-soft)"><i style="width:${clamp(wm/wg*100,0,100)}%;background:var(--water)"></i></div></button>
  </div>
  <div class="card">
    <div class="row"><h3 style="margin:0">Cette semaine</h3><span class="tag sport">Séances ${done} / ${per}</span></div>
    <div class="wk" style="margin-top:10px">${strip}</div>
    <div class="legend"><span><i style="background:var(--food)"></i>Repas</span><span><i style="background:var(--water)"></i>Eau</span><span><i style="background:var(--sport)"></i>Sport</span></div>
  </div>
  <div class="card">
    <h3>Bilan de la semaine</h3>
    <div class="mini">
      <div><b>${wdelta}</b><span>poids sur 7 jours</span></div>
      <div><b>${kn?fr(kc/kn):'–'}</b><span>kcal par jour en moyenne</span></div>
      <div><b>${fr([0,1,2,3,4,5,6].reduce((a,i)=>a+sportKcal(addD(mon,i)),0))}</b><span>kcal brûlées en sport</span></div>
      <div><b>${fr(Math.abs(c.perWeek),2)} kg</b><span>${c.perWeek>=0?'perte':'prise'} estimée par semaine</span></div>
    </div>
  </div>
  <div class="card">
    <div class="row"><h3 style="margin:0">Programme</h3><span class="tag">Semaine ${Math.min(wn,S.profile.weeks)} sur ${S.profile.weeks}</span></div>
    <p style="margin:10px 0 12px">${phTxt}.</p>
    <button class="btn block" data-tab="sport">${SIDE==='b'?'Ajouter une séance':'Voir la séance du jour'}</button>
  </div>`;
}

/* ---- courbe de poids ---- */
function chart(){
  const P=S.profile,ws=[...S.weights].sort((a,b)=>a.d<b.d?-1:a.d>b.d?1:0);
  const x0=ws.length&&ws[0].d<P.start?ws[0].d:P.start;let x1=addD(P.start,P.weeks*7);
  if(ws.length&&ws[ws.length-1].d>x1)x1=ws[ws.length-1].d;
  const span=Math.max(1,diffD(x0,x1));
  const vals=ws.map(w=>w.w).concat([P.target,P.weight]);
  let lo=Math.floor(Math.min(...vals)-.5),hi=Math.ceil(Math.max(...vals)+.5);if(hi-lo<4)hi=lo+4;
  const W=360,H=240,L=38,R=16,T=18,B=30;
  const X=d=>L+diffD(x0,d)/span*(W-L-R),Y=v=>T+(hi-v)/(hi-lo)*(H-T-B);
  const f=n=>n.toFixed(1);let g='';const step=(hi-lo)>10?2:1;
  for(let v=lo;v<=hi;v+=step)g+=`<line class="gl" x1="${L}" x2="${W-R}" y1="${f(Y(v))}" y2="${f(Y(v))}"/><text class="ax" x="${L-7}" y="${f(Y(v)+3.5)}" text-anchor="end">${v}</text>`;
  for(let i=0;i<=4;i++){const d=addD(x0,Math.round(span*i/4)),dd=pd(d);g+=`<text class="ax" x="${f(X(d))}" y="${H-9}" text-anchor="${i==0?'start':i==4?'end':'middle'}">${dd.getDate()} ${MONTHS[dd.getMonth()]}</text>`}
  const end=addD(P.start,P.weeks*7);
  g+=`<line class="goal" x1="${L}" x2="${W-R}" y1="${f(Y(P.target))}" y2="${f(Y(P.target))}"/><text class="gt" x="${L+4}" y="${f(Y(P.target)-5)}">Objectif ${fr(P.target,1)}</text>`;
  g+=`<line class="plan" x1="${f(X(P.start))}" y1="${f(Y(P.weight))}" x2="${f(X(end))}" y2="${f(Y(P.target))}"/>`;
  if(ws.length>1)g+=`<polyline class="real" points="${ws.map(w=>f(X(w.d))+','+f(Y(w.w))).join(' ')}"/>`;
  ws.forEach((w,i)=>{const last=i===ws.length-1;g+=`<circle class="${last?'lastpt':'pt'}" cx="${f(X(w.d))}" cy="${f(Y(w.w))}" r="${last?5:3.5}"/>`});
  if(ws.length){const l=ws[ws.length-1],lx=clamp(X(l.d),L+14,W-R-14);g+=`<text class="vl" x="${f(lx)}" y="${f(Y(l.w)-11)}" text-anchor="middle">${fr(l.w,1)}</text>`}
  return`<svg class="chart" viewBox="0 0 ${W} ${H}" role="img" aria-label="Courbe de poids, ${ws.length} pesées, objectif ${fr(P.target,1)} kilos">${g}</svg>`;
}
function vPoids(){
  const P=S.profile,t=today(),w=curW(),pc=pace(),md=mode();
  const ws=[...S.weights].sort((a,b)=>a.d<b.d?-1:1),hist=[...ws].reverse().slice(0,12);
  let info='';
  if(pc!==null){
    info=`<div class="mini" style="margin-top:12px"><div><b>${pc>=0?'−':'+'}${fr(Math.abs(pc),2)} kg</b><span>par semaine, rythme réel</span></div>`;
    const sp=md==='gain'?-pc:pc,rem=md==='gain'?P.target-w:w-P.target;if(md!=='keep'&&sp>0.05&&rem>0){const days=Math.round(rem/sp*7);info+=`<div><b>${pd(addD(t,days)).getDate()} ${MONTHS[pd(addD(t,days)).getMonth()]}</b><span>objectif atteint à ce rythme</span></div>`}else info+=`<div><b>–</b><span>date d'objectif</span></div>`;
    info+='</div>';
    if(md==='loss'&&pc>1)info+=`<div class="notice">Tu perds vite. Au-delà d'1 kg par semaine, mange un peu plus pour garder tes muscles.</div>`;
  }else info=`<p class="muted small" style="margin:12px 0 0">Ajoute une pesée par semaine. Le rythme réel apparaît après 7 jours.</p>`;
  const imc=w/Math.pow(P.height/100,2);
  return head('Poids',`Une pesée par semaine, le même jour`)+`
  <div class="card"><h3>Nouvelle pesée</h3>
    <div class="form"><div><label class="lbl" for="wv">Poids (kg)</label><input class="in" id="wv" type="number" inputmode="decimal" step="0.1" min="30" max="200" placeholder="${fr(w,1)}"></div>
    <div><label class="lbl" for="wd">Date</label><input class="in" id="wd" type="date" value="${t}"></div>
    <button class="btn" data-act="addw">Ajouter</button></div></div>
  <div class="card"><h3>Courbe</h3>${chart()}
    <div class="lg"><span><i style="border-color:var(--accent)"></i>Mon poids</span><span><i style="border-color:var(--muted);border-top-style:dashed"></i>Trajectoire du programme</span><span><i style="border-color:var(--sport);border-top-style:dotted"></i>Objectif</span></div>${info}</div>
  <div class="card"><div class="mini"><div><b>${w-P.weight>0.049?'+':w-P.weight<-0.049?'−':''}${fr(Math.abs(w-P.weight),1)} kg</b><span>depuis le début</span></div><div><b>${fr(Math.abs(w-P.target),1)} kg</b><span>d'écart avec l'objectif</span></div><div><b>${fr(imc,1)}</b><span>IMC actuel (18,5 à 25 = zone normale)</span></div><div><b>${fr(P.target/Math.pow(P.height/100,2),1)}</b><span>IMC à l'objectif</span></div></div></div>
  <div class="card"><h3>Historique</h3>${hist.map(h=>`<div class="hist"><div><b>${fr(h.w,1)} kg</b><div class="muted small">${dateLong(h.d)}</div></div><button class="link ${ui.armW===h.d?'warn':''}" data-act="delw" data-d="${h.d}">${ui.armW===h.d?'Confirmer':'Supprimer'}</button></div>`).join('')||'<div class="empty">Aucune pesée.</div>'}</div>`;
}

/* ---- repas ---- */
const dayDate=()=>addD(monday(today()),ui.day);
function ringSVG(p){const r=46,c=2*Math.PI*r;return`<svg viewBox="0 0 112 112" role="img" aria-label="Eau bue"><circle class="bg" cx="56" cy="56" r="${r}" fill="none" stroke-width="11"/><circle class="fg" cx="56" cy="56" r="${r}" fill="none" stroke-width="11" stroke-linecap="round" stroke-dasharray="${c.toFixed(1)}" stroke-dashoffset="${(c*(1-clamp(p,0,1))).toFixed(1)}" transform="rotate(-90 56 56)"/><text x="56" y="62" text-anchor="middle" font-size="20" font-weight="800" fill="currentColor" font-family="var(--f)">${Math.round(clamp(p,0,9)*100)}%</text></svg>`}
function vFood(){
  const t=today(),date=dayDate(),dow=ui.day,P=S.profile,sub=ui.fsub;
  const seg=`<div class="seg" role="tablist">${[['jour','Journée'],['semaine','Menu'],['recettes','Recettes'],['courses','Courses']].map(([k,l])=>`<button class="${sub===k?'on':''}" data-act="fsub" data-v="${k}" role="tab" aria-selected="${sub===k}">${l}</button>`).join('')}</div>`;
  const h=head('Repas',sub==='jour'?dateLong(date):sub==='semaine'?'Le menu prévu pour chaque jour':sub==='recettes'?'Touche une recette pour la modifier':'Pour toute la semaine, 2 personnes');
  if(sub==='recettes')return h+seg+vRecipes();
  if(sub==='courses')return h+seg+vShop();
  const days=`<div class="days">${DOW.map((n,i)=>{const d=addD(monday(t),i);return`<button class="${ui.day===i?'on':''} ${d===t?'now':''}" data-act="day" data-i="${i}" aria-label="${n}">${n}<b>${pd(d).getDate()}</b></button>`}).join('')}</div>`;
  const w=S.week[dow];
  if(sub==='semaine'){const pl=dayPlanned(dow);
    return h+seg+days+`<div class="card"><div class="row"><h3 style="margin:0">Menu prévu</h3><span class="tag food">${fr(pl.k)} kcal</span></div>
    ${SLOTS.map(([s,l])=>{const r=recById(w[s]),k=r?recTot(r).k:0;return`<div class="plan"><div class="row"><span class="slot-lbl">${l}</span><b>${fr(k)} kcal</b></div><div style="display:flex;gap:8px;margin-top:6px"><select class="in" data-slot="${s}" aria-label="Recette ${l}">${opts(recSorted().map(x=>[x.id,x.n]),w[s])}</select>${r?`<button class="arrow" data-act="recipe" data-id="${r.id}" aria-label="Voir la recette">›</button>`:''}</div></div>`}).join('')}
    <p class="muted small" style="margin:12px 0 0">Ce menu te propose des idées dans la journée et sert à la liste de courses. Tu n'es pas obligée de le suivre.</p></div>`}
  const en=S.log[date]||[],de=dayEaten(date),c=calc(),left=P.kcal-de.k;
  const entries=en.map(e=>`<div class="hist"><div style="min-width:0"><b>${esc(e.n)}</b>${e.m&&e.m!==1?` <span class="muted small">× ${fr(e.m,1)}</span>`:''}<div class="muted small">${fr(e.k)} kcal${e.p?` · ${fr(e.p)} g prot.`:''}</div></div><button class="link" data-act="delentry" data-id="${e.id}" aria-label="Retirer ${esc(e.n)}">Retirer</button></div>`).join('');
  const sug=SLOTS.map(([sl,l])=>{const r=recById(w[sl]);if(!r)return'';const on=en.some(x=>x.s===sl);return`<label class="shop"><input type="checkbox" data-meal="${sl}" ${on?'checked':''} aria-label="Mangé : ${esc(r.n)}"><span class="nm"><small>${l}</small>${esc(r.n)}</span><span class="qty">${fr(recTot(r).k)} kcal</span></label>`}).join('');
  const wg=waterGoal(date),wm=S.water[date]||0;
  return h+seg+days+`
  ${sug?`<div class="card"><h3>Mon menu du jour</h3><p class="muted small" style="margin:-2px 0 4px">Coche ce que tu as mangé. Décoche si tu t'es trompée.</p>${sug}</div>`:''}
  <div class="card"><div class="row"><h3 style="margin:0">Ce que j'ai mangé</h3><span class="tag food">${fr(de.k)} kcal</span></div>
    <div class="bar food"><i style="width:${clamp(de.k/P.kcal*100,0,100)}%"></i></div>
    <div class="row small" style="margin-top:8px"><span class="muted">cible ${fr(P.kcal)} kcal</span><b>${left>=0?`Il reste ${fr(left)} kcal`:`${fr(-left)} kcal au-dessus`}</b></div>
    <div style="margin-top:6px">${entries||'<div class="empty">Rien d’ajouté pour ce jour.</div>'}</div>
    <button class="btn block" data-act="addopen" style="margin-top:8px">+ Ajouter ce que j’ai mangé</button>
    ${en.length?`<div style="text-align:center;margin-top:6px"><button class="link ${ui.armDay?'warn':''}" data-act="clearday">${ui.armDay?'Confirmer : vider la journée':'Vider la journée'}</button></div>`:''}
  </div>
  ${en.length?`<div class="card"><div class="mini"><div><b>${fr(de.p)} g</b><span>protéines (cible ${fr(c.prot)})</span></div><div><b>${fr(de.c)} g</b><span>glucides (cible ${fr(c.carb)})</span></div></div></div>`:''}
  <div class="card"><h3>Eau</h3>
    <div class="ring"><div style="color:var(--ink)">${ringSVG(wm/wg)}</div><div><div class="big" style="font-size:32px;color:var(--water)">${fr(wm/1000,2)}<small>L</small></div><div class="muted small">sur ${fr(wg/1000,2)} L ce jour${sportMin(date)?`, dont ${fr(sportMin(date)/60*500)} ml pour le sport`:''}</div></div></div>
    <div class="wbtns"><button class="btn water sm" data-act="water" data-ml="250">+ Verre 250 ml</button><button class="btn water sm" data-act="water" data-ml="500">+ 500 ml</button><button class="link" data-act="water" data-ml="-250">Annuler 250 ml</button></div></div>`;
}
function vRecipes(){
  return recSorted().map(r=>{const t=recTot(r);return`<button class="rcard" data-act="recipe" data-id="${r.id}"><span><b>${esc(r.n)}</b><small>${r.items.length} ingrédients · ma part ${fr(pctOf(r))} %</small></span><span class="tag food">${fr(t.k)} kcal</span></button>`}).join('')+`<button class="btn ghost block" data-act="newrecipe">+ Nouvelle recette</button>`}
function vShop(){
  const tot={};for(let d=0;d<7;d++)for(const [s] of SLOTS){const r=recById(S.week[d][s]);if(!r)continue;r.items.forEach(it=>{tot[it.n]=(tot[it.n]||0)+Number(it.g||0)})}
  const list=ingSorted().filter(i=>tot[i.n]);
  if(!list.length)return'<div class="card empty">Aucune recette au menu cette semaine.</div>';
  return`<div class="card">${list.map(i=>{const g=tot[i.n],buy=Math.round(g*(i.buy||1)),done=S.shop[i.n];
   return`<label class="shop ${done?'done':''}"><input type="checkbox" data-shop="${esc(i.n)}" ${done?'checked':''}><span class="nm">${esc(i.n)}${i.buy&&i.buy!==1?`<small>à acheter cru : ${fr(buy)} g</small>`:''}</span><span class="qty">${fr(g)} g</span></label>`}).join('')}
  <div class="row" style="margin-top:12px"><span class="muted small">Quantités pour 2, avec les recettes de la semaine</span><button class="link" data-act="shopreset">Tout décocher</button></div></div>`;
}

/* ---- sport ---- */
function vSport(){return SIDE==='b'?vGym():vSportA()}
function vSportA(){
  const t=today(),w=curW(),wn=weekNo(),ph=phaseOf(wn),seq=SEQ[ph],done=weekSessions(),c=calc();
  const next=done<seq.length?seq[done]:null,sel=ui.sess||next||seq[0],S1=SES[sel],log=S.sport[t]||[];
  const dots=seq.map((_,i)=>`<i class="dot sport ${i<done?'on':''}" style="width:16px;height:16px"></i>`).join('');
  const week=[];for(let i=0;i<7;i++){const d=addD(monday(t),i);(S.sport[d]||[]).forEach((s,j)=>week.push({d,s,j}))}
  return head('Sport',`Semaine ${Math.min(wn,S.profile.weeks)} sur ${S.profile.weeks}`)+`
  <div class="card"><div class="row"><div><h3 style="margin:0 0 6px">Cette semaine</h3><div style="display:flex;gap:8px">${dots}</div></div><div style="text-align:right"><b style="font-size:24px">${done}</b><span class="muted"> / ${seq.length} séances</span></div></div>
    <p class="muted small" style="margin:10px 0 0">${done>=seq.length?'Objectif de la semaine atteint. Repos ou marche tranquille.':`Prochaine séance conseillée : ${SES[next].n}.`}</p></div>
  <div class="card"><div class="row"><h3 style="margin:0">Séance d'1 heure</h3><span class="tag sport">≈ ${fr(sessKcal(sel,w))} kcal</span></div>
    <select class="in" id="sesssel" data-sess style="margin-top:10px;font-weight:700" aria-label="Choisir une séance">${opts(Object.keys(SES).map(k=>[k,`${k} · ${SES[k].n}`]),sel)}</select>
    <ul class="steps">${S1.steps.map(s=>`<li><b>${s[1]} min</b><span>${s[0]}<small>${s[3]}</small></span></li>`).join('')}</ul>
    <button class="btn sport block" data-act="logsess" data-t="${sel}" style="margin-top:12px">J'ai fait cette séance</button></div>
  ${log.length?`<div class="card"><h3>Aujourd'hui</h3>${log.map((s,i)=>`<div class="hist"><div><b>${esc(s.label)}</b><div class="muted small">${s.min} min · ${fr(s.kcal)} kcal</div></div><button class="link" data-act="undosess" data-d="${t}" data-i="${i}">Retirer</button></div>`).join('')}</div>`:''}
  <div class="card"><h3>Autre activité</h3><div class="form">
    <div><label class="lbl" for="ft">Activité</label><select class="in" id="ft">${FREE.map(([n,m])=>`<option value="${m}">${n}</option>`).join('')}</select></div>
    <div><label class="lbl" for="fm">Minutes</label><input class="in" id="fm" type="number" inputmode="numeric" min="5" max="300" value="30"></div>
    <button class="btn" data-act="logfree">Ajouter à aujourd'hui</button></div></div>
  <div class="card"><h3>Ce qu'il me faut</h3>
    <div class="mini">
      <div><b>${fr(c.bmr)}</b><span>kcal de base au repos</span></div>
      <div><b>${fr(c.tdee)}</b><span>kcal dépensées par jour hors sport</span></div>
      <div><b>${fr(S.profile.kcal)}</b><span>kcal à manger par jour</span></div>
      <div><b>${fr(c.deficit)}</b><span>kcal de déficit par jour, sport compris</span></div>
      <div><b>${seq.length} × 60 min</b><span>séances par semaine</span></div>
      <div><b>${fr(c.avg)}</b><span>kcal brûlées par séance</span></div>
      <div><b>${fr(c.prot)} g</b><span>protéines par jour</span></div>
      <div><b>${fr(waterBase()/1000,2)} L</b><span>eau par jour, plus 0,5 L par heure de sport</span></div>
    </div>
    <p class="muted small" style="margin:12px 0 0">À ce rythme, tu perds environ ${fr(c.perWeek,2)} kg par semaine. Les calories brûlées se calculent avec ton poids du moment.</p></div>
  ${week.length?`<div class="card"><h3>Historique de la semaine</h3>${week.map(x=>`<div class="hist"><div><b>${esc(x.s.label)}</b><div class="muted small">${DOW[dowOf(x.d)]} · ${x.s.min} min · ${fr(x.s.kcal)} kcal</div></div></div>`).join('')}</div>`:''}`;
}


/* ---- salle (lui) ---- */
const GTYPES=['Haut du corps','Bas du corps','Full body','Pectoraux','Dos','Bras','Épaules','Jambes','Abdos','Cardio'];
const GINT=['Léger','Modéré','Intense'];
const gymMet=(t,i)=>(t==='Cardio'?[5,7,9]:[3.5,5,6])[i];
const gymKcal=()=>{const g=ui.g;return Math.round(gymMet(g.type,g.int)*curW()*(+g.min||0)/60)};
function gprev(){const el=$('#gprev');if(el)el.innerHTML=`≈ <b>${fr(gymKcal())} kcal</b> dépensées`}
function vGym(){
  const t=today(),g=ui.g,c=calc(),per=c.per,done=weekSessions();if(!g.date)g.date=t;
  const dots=Array.from({length:Math.max(per,done)},(_,i)=>`<i class="dot sport ${i<done?'on':''}" style="width:16px;height:16px"></i>`).join('');
  const rec=[];for(const d of Object.keys(S.sport).sort().reverse())S.sport[d].forEach((x,i)=>rec.push({d,i,x}));
  return head('Salle','Note ta séance, les calories sont calculées')+`
  <div class="card"><div class="row"><div><h3 style="margin:0 0 6px">Cette semaine</h3><div style="display:flex;gap:8px;flex-wrap:wrap">${dots}</div></div><div style="text-align:right"><b style="font-size:24px">${done}</b><span class="muted"> / ${per} séances</span></div></div></div>
  <div class="card"><h3>Nouvelle séance</h3>
    <div class="chips" role="group" aria-label="Type de séance">${GTYPES.map(x=>`<button class="chip ${g.type===x?'on':''}" data-act="gtype" data-v="${esc(x)}" aria-pressed="${g.type===x}">${esc(x)}</button>`).join('')}</div>
    <div class="form" style="margin-top:12px">
      <div><label class="lbl" for="gm">Temps d'effort (min)</label><input class="in" id="gm" type="number" inputmode="numeric" min="5" max="300" value="${esc(g.min)}"></div>
      <div><label class="lbl" for="gi">Intensité</label><select class="in" id="gi">${opts(GINT.map((x,i)=>[i,x]),g.int)}</select></div>
      <div><label class="lbl" for="gd">Date</label><input class="in" id="gd" type="date" value="${esc(g.date)}"></div>
      <div><label class="lbl" for="gn">Note (facultatif)</label><input class="in" id="gn" placeholder="Ex. développé couché" value="${esc(g.note)}"></div>
      <div class="rtot" id="gprev" style="grid-column:1/-1;margin:4px 0"></div>
      <button class="btn sport" data-act="loggym">Enregistrer la séance</button></div></div>
  ${rec.length?`<div class="card"><h3>Dernières séances</h3>${rec.slice(0,10).map(({d,i,x})=>`<div class="hist"><div style="min-width:0"><b>${esc(x.label)}</b><div class="muted small">${DOW[dowOf(d)]} ${pd(d).getDate()} ${MONTHS[pd(d).getMonth()]} · ${x.min} min${x.int?' · '+esc(x.int):''} · ${fr(x.kcal)} kcal${x.note?' · '+esc(x.note):''}</div></div><button class="link" data-act="undosess" data-d="${d}" data-i="${i}">Retirer</button></div>`).join('')}</div>`:''}
  <div class="card"><h3>Autre activité</h3><div class="form">
    <div><label class="lbl" for="ft">Activité</label><select class="in" id="ft">${FREE.map(([n,m])=>`<option value="${m}">${n}</option>`).join('')}</select></div>
    <div><label class="lbl" for="fm">Minutes</label><input class="in" id="fm" type="number" inputmode="numeric" min="5" max="300" value="30"></div>
    <button class="btn" data-act="logfree">Ajouter à aujourd'hui</button></div></div>
  <div class="card"><h3>Ce qu'il me faut</h3><div class="mini">
    <div><b>${fr(c.bmr)}</b><span>kcal de base au repos</span></div>
    <div><b>${fr(c.tdee)}</b><span>kcal dépensées par jour hors sport</span></div>
    <div><b>${fr(S.profile.kcal)}</b><span>kcal à manger par jour</span></div>
    <div><b>${fr(Math.abs(c.deficit))}</b><span>kcal ${c.deficit>=0?'de déficit':'en plus'} par jour, sport compris</span></div>
    <div><b>${fr(c.avg)}</b><span>kcal par séance en moyenne</span></div>
    <div><b>${fr(c.prot)} g</b><span>protéines par jour</span></div>
    <div><b>${fr(waterBase()/1000,2)} L</b><span>eau par jour, plus 0,5 L par heure de sport</span></div>
    <div><b>${per} × sem.</b><span>séances prévues</span></div></div></div>`;
}
/* ---- podcasts / musique ---- */
const ytId=u=>{const m=String(u).match(/(?:youtu\.be\/|[?&]v=|\/shorts\/|\/embed\/|\/live\/)([\w-]{11})(?![\w-])/);return m?m[1]:null};
const ytStart=u=>{const m=String(u).match(/[?&#]t=(\d+)/);return m?+m[1]:0};
const fmtT=x=>{x=Math.max(0,Math.round(x||0));const h=Math.floor(x/3600),m=Math.floor(x%3600/60),r=x%60;return(h?h+':'+pad(m):m)+':'+pad(r)};
const parseT=v=>{v=String(v).trim().replace(',','.');if(!v)return 0;const p=v.split(':').map(Number);if(p.some(isNaN))return null;return p.length===1?Math.round(p[0]*60):p.length===2?p[0]*60+p[1]:p[0]*3600+p[1]*60+p[2]};
const dzOk=u=>{try{const x=new URL(u);return x.protocol==='https:'&&/(^|\.)(deezer\.com|deezer\.page\.link)$/.test(x.hostname)}catch(e){return false}};
const vurl=v=>`https://www.youtube.com/watch?v=${v.yt}${v.pos>0?'&t='+Math.round(v.pos)+'s':''}`;
function vMedia(){return SIDE==='b'?vMusic():vPodcasts()}
function vPodcasts(){
  const vs=[...S.videos].sort((a,b)=>(a.seen-b.seen)||((b.pos>0)-(a.pos>0))||(b.added-a.added));
  return head('Podcasts','Tes vidéos YouTube à regarder plus tard')+`
  <div class="card"><h3>Ajouter une vidéo</h3>
    <label class="lbl" style="margin-top:0" for="vl">Lien YouTube</label><input class="in" id="vl" inputmode="url" placeholder="https://youtu.be/…">
    <div class="form" style="margin-top:8px"><div><label class="lbl" for="vt">Titre</label><input class="in" id="vt" placeholder="Nom du podcast"></div>
    <div><label class="lbl" for="vd">Durée (facultatif)</label><input class="in" id="vd" inputmode="numeric" placeholder="1:12:00"></div>
    <button class="btn" data-act="addvid">Ajouter</button></div>
    <div class="muted small" role="status" style="min-height:20px;margin-top:8px">${esc(ui.vmsg)}</div>
    <a class="btn ghost block" href="https://www.youtube.com/playlist?list=WL" target="_blank" rel="noopener noreferrer">Ouvrir ma liste « À regarder plus tard »</a></div>
  <div class="card"><h3>À regarder</h3>${vs.map(v=>{const pc=v.dur>0?clamp(v.pos/v.dur,0,1):0;return`<div class="vid ${v.seen?'seen':''}"><div class="vt">${esc(v.title||'Vidéo YouTube')}</div>
    <div class="muted small">${v.pos>0?'Arrêtée à '+fmtT(v.pos):'Pas commencée'}${v.dur?' · durée '+fmtT(v.dur):''}</div>
    ${v.dur?`<div class="bar"><i style="width:${pc*100}%"></i></div>`:''}
    ${ui.play===v.id?`<div class="player"><iframe id="ytp" src="https://www.youtube-nocookie.com/embed/${esc(v.yt)}?enablejsapi=1&playsinline=1&rel=0&start=${Math.round(v.pos||0)}" allow="autoplay; encrypted-media; fullscreen; picture-in-picture" allowfullscreen title="Lecteur YouTube"></iframe></div><p class="hint" style="margin:6px 0 0">Ta position est notée toute seule pendant la lecture. Si le lecteur reste noir, utilise le bouton « Ouvrir YouTube ».</p>`:''}
    <div class="vrow"><button class="btn sm" data-act="vplay" data-id="${esc(v.id)}">${ui.play===v.id?'Fermer le lecteur':(v.pos>0?'Reprendre ici':'Regarder ici')}</button><a class="btn ghost sm" href="${esc(vurl(v))}" target="_blank" rel="noopener noreferrer">Ouvrir YouTube</a></div>
    <div class="vrow">
    <input class="in" style="width:92px;min-height:38px" data-vpos="${esc(v.id)}" value="${fmtT(v.pos)}" inputmode="numeric" aria-label="Où tu en es (min:sec)">
    <button class="btn ghost sm" data-act="vplus" data-id="${esc(v.id)}">+5 min</button></div>
    <div class="vrow"><button class="link" data-act="vseen" data-id="${esc(v.id)}">${v.seen?'Remettre à voir':'Marquer comme vu'}</button><button class="link ${ui.armV===v.id?'warn':''}" data-act="vdel" data-id="${esc(v.id)}">${ui.armV===v.id?'Confirmer':'Retirer'}</button></div></div>`}).join('')||'<div class="empty">Aucune vidéo pour l\'instant.</div>'}
    <p class="hint" style="margin:10px 0 0">Le lien ouvre YouTube à l'endroit noté. YouTube ne dit pas à l'appli où tu en es : note ta position ici avant de quitter.</p></div>`}
function vMusic(){
  const has=S.deezer&&!ui.deezerEdit;
  return head('Musique','Tes coups de cœur Deezer')+`<div class="card">`+(has?
   `<a class="btn block" href="${esc(S.deezer)}" target="_blank" rel="noopener noreferrer">Ouvrir mes coups de cœur</a>
    <a class="btn ghost block" style="margin-top:8px" href="https://www.deezer.com/fr/" target="_blank" rel="noopener noreferrer">Ouvrir Deezer</a>
    <div style="text-align:center;margin-top:8px"><button class="link" data-act="dzedit">Changer le lien</button></div>`:
   `<h3>Lien de tes coups de cœur</h3><p class="muted small" style="margin:0 0 8px">Dans Deezer : Ma musique, Coups de cœur, Partager, Copier le lien. Colle-le ici.</p>
    <input class="in" id="dz" inputmode="url" placeholder="https://link.deezer.com/…" value="${esc(S.deezer)}">
    <div class="muted small" role="status" style="min-height:20px;margin-top:6px">${esc(ui.vmsg)}</div>
    <button class="btn block" data-act="dzsave">Enregistrer</button>
    <a class="btn ghost block" style="margin-top:8px" href="https://www.deezer.com/fr/" target="_blank" rel="noopener noreferrer">Ouvrir Deezer</a>`)+`</div>`}

function render(reset){pendingRender=false;const a=$('#app'),st=reset?0:a.scrollTop;
  const v={suivi:vSuivi,poids:vPoids,repas:vFood,sport:vSport,media:vMedia}[ui.tab]();
  a.innerHTML=v;a.scrollTop=st;renderTop();renderNav();gprev();document.title='Santé';bindPlayer()}
function bindPlayer(){const f=$('#ytp');if(!f||ui.tab!=='media')return;
  const hello=()=>{try{f.contentWindow.postMessage(JSON.stringify({event:'listening',id:1,channel:'widget'}),'*')}catch(e){}};
  f.addEventListener('load',()=>{hello();setTimeout(hello,1000);setTimeout(hello,3000)})}
window.addEventListener('message',e=>{
  if(!/(^|\.)youtube(-nocookie)?\.com$/.test((()=>{try{return new URL(e.origin).hostname}catch(x){return''}})()))return;
  let d=e.data;try{if(typeof d==='string')d=JSON.parse(d)}catch(x){return}
  if(!d||d.event!=='infoDelivery'||!d.info||!ui.play)return;
  const v=S.videos.find(x=>x.id===ui.play);if(!v)return;let ch=false;
  if(typeof d.info.duration==='number'&&d.info.duration>0&&!v.dur){v.dur=Math.round(d.info.duration);ch=true}
  if(typeof d.info.currentTime==='number'&&Math.abs(d.info.currentTime-v.pos)>=3){v.pos=Math.round(d.info.currentTime);ch=true;
    const i=document.querySelector('[data-vpos="'+v.id+'"]');if(i)i.value=fmtT(v.pos)}
  if(ch)save()});

/* ---------- fiches (recette, réglages) ---------- */
function openSheet(html,keep){const sb=$('#sheetBody'),st=keep?sb.scrollTop:0;sb.innerHTML=html;$('#sheet').hidden=false;document.body.classList.add('lock');sb.scrollTop=st}
function closeSheet(){$('#sheet').hidden=true;document.body.classList.remove('lock');ui.sheet=null;ui.armRecipe=false;ui.armReset=false;render()}
const ingOpts=sel=>{const l=ingSorted().map(i=>[i.n,i.n]);if(sel&&!ingBy(sel))l.unshift([sel,sel+' (inconnu)']);return opts(l,sel)};
function openAdd(keep){
  ui.sheet='add';const a=ui.add;
  const tabs=`<div class="seg">${[['rec','Recettes'],['ing','Aliment'],['free','Libre']].map(([k,l])=>`<button class="${a.tab===k?'on':''}" data-act="addtab" data-v="${k}">${l}</button>`).join('')}</div>`;
  let body='';
  if(a.tab==='rec'){const ms=[[0.5,'Petite'],[1,'Ma part'],[1.5,'Grande']];
    body=`<div class="seg">${ms.map(([m,l])=>`<button class="${a.mult===m?'on':''}" data-act="addmult" data-m="${m}">${l}</button>`).join('')}</div>`+recSorted().map(r=>`<div class="hist"><div style="min-width:0"><b>${esc(r.n)}</b><div class="muted small">${fr(recTot(r).k*a.mult)} kcal</div></div><button class="btn sm" data-act="addrec" data-id="${r.id}">+ Ajouter</button></div>`).join('')}
  else if(a.tab==='ing'){body=`<label class="lbl" for="ai">Aliment</label><select class="in" id="ai">${ingOpts(ingSorted()[0].n)}</select><label class="lbl" for="ag">Quantité (g)</label><input class="in" id="ag" type="number" inputmode="decimal" min="0" step="5" value="100"><div class="rtot" id="apv"></div><button class="btn block" data-act="additem">Ajouter</button>`}
  else{body=`<label class="lbl" for="fn">Ce que j'ai mangé</label><input class="in" id="fn" placeholder="Ex. Croissant"><div class="grid2"><div><label class="lbl" for="fk">Calories</label><input class="in" id="fk" type="number" inputmode="numeric" min="0" placeholder="kcal"></div><div><label class="lbl" for="fp">Protéines (g), facultatif</label><input class="in" id="fp" type="number" inputmode="decimal" min="0"></div></div><button class="btn block" data-act="addfree" style="margin-top:14px">Ajouter</button>`}
  openSheet(`<div class="grab"></div><div class="sh-head"><h2>Ajouter · ${DOW[ui.day]} ${pd(dayDate()).getDate()}</h2><button class="x" data-act="closesheet" aria-label="Fermer">×</button></div>${tabs}${body}<div id="addmsg" class="muted small" style="min-height:24px;margin:10px 0" role="status"></div><button class="btn ghost block" data-act="closesheet">Terminer</button>`,keep);
  if(a.tab==='ing')ingPreview();
}
function ingPreview(){const i=ingBy($('#ai').value),g=parseFloat($('#ag').value)||0,el=$('#apv');if(!i||!el)return;const f=g/100;
  el.innerHTML=`<b>${fr(f*i.k)} kcal</b><br><span class="muted">${fr(f*i.p,1)} g protéines · ${fr(f*i.c,1)} g glucides · ${fr(f*i.l,1)} g lipides</span>`}
const addMsg=t=>{const m=$('#addmsg');if(m)m.textContent=t};
function openRecipe(id,keep){
  const r=recById(id);if(!r)return;ui.rid=id;ui.sheet='recipe';
  openSheet(`<div class="grab"></div><div class="sh-head"><h2>Recette</h2><button class="x" data-act="closesheet" aria-label="Fermer">×</button></div>
  <label class="lbl" for="rn">Nom</label><input id="rn" class="in" data-r="name" value="${esc(r.n)}">
  <div class="grid2">${['a','b'].map(p=>`<div><label class="lbl" for="rp${p}">Part de ${esc(nm(p))}</label><div class="inwrap"><input id="rp${p}" class="in" type="number" inputmode="decimal" min="0" max="100" step="5" data-r="pct" data-p="${p}" value="${DB.people[p].pct[r.id]??50}"><span>%</span></div></div>`).join('')}</div><div class="hint" style="margin-top:6px">Les quantités en grammes sont pour 2 personnes, chacun prend sa part.</div>
  ${r.items.map((it,i)=>`<div class="item"><select class="in" data-r="ing" data-i="${i}" aria-label="Ingrédient">${ingOpts(it.n)}</select>
    <div class="item-nums"><div class="inwrap"><input class="in" type="number" inputmode="decimal" min="0" step="5" data-r="g" data-i="${i}" value="${it.g}" aria-label="Quantité pour 2 en grammes"><span>g pour 2</span></div>
    <div class="mine">Pour ${esc(nm(SIDE))} : <b id="mg${i}"></b> g · <span id="mk${i}"></span> kcal</div>
    <button class="x sm" data-act="rdel" data-i="${i}" aria-label="Retirer cet ingrédient">×</button></div><div class="note" id="nt${i}"></div></div>`).join('')}
  <button class="btn ghost block" data-act="radd" style="margin-top:10px">+ Ajouter un ingrédient</button>
  <div class="rtot" id="rtot"></div>
  <details class="newing"><summary>Un ingrédient qui n'est pas dans la liste ?</summary>
    <label class="lbl" for="ni-n">Nom</label><input class="in" id="ni-n" placeholder="Ex. Courge butternut">
    <div class="f4"><div><label class="lbl" for="ni-k">kcal</label><input class="in" id="ni-k" type="number" inputmode="decimal" placeholder="100"></div><div><label class="lbl" for="ni-p">Prot.</label><input class="in" id="ni-p" type="number" inputmode="decimal" placeholder="0"></div><div><label class="lbl" for="ni-c">Gluc.</label><input class="in" id="ni-c" type="number" inputmode="decimal" placeholder="0"></div><div><label class="lbl" for="ni-l">Lip.</label><input class="in" id="ni-l" type="number" inputmode="decimal" placeholder="0"></div></div>
    <p class="hint" style="margin:6px 0 10px">Valeurs pour 100 g, à lire sur l'emballage.</p><button class="btn sm" data-act="newing">Ajouter à la recette</button></details>
  <label class="lbl" for="rs">Préparation</label><textarea id="rs" class="in" rows="4" data-r="steps">${esc(r.steps)}</textarea>
  <button class="btn danger block" data-act="rdelete" style="margin-top:14px">${ui.armRecipe?'Confirmer la suppression':'Supprimer la recette'}</button>`,keep);
  recRefresh();
}
function recRefresh(){
  const r=recById(ui.rid);if(!r)return;let T={k:0,p:0,c:0,l:0};
  r.items.forEach((it,i)=>{const m=itemM(it,pctOf(r)),a=$('#mg'+i);if(a){a.textContent=fr(m.g);$('#mk'+i).textContent=fr(m.k);const g=ingBy(it.n);$('#nt'+i).textContent=m.bad?'Ingrédient inconnu':(g&&g.note)||''}T.k+=m.k;T.p+=m.p;T.c+=m.c;T.l+=m.l});
  const t2=recTot2(r),el=$('#rtot');
  if(el)el.innerHTML=`Part de ${esc(nm(SIDE))} : <b>${fr(T.k)} kcal</b><br><span class="muted">${fr(T.p,1)} g protéines · ${fr(T.c,1)} g glucides · ${fr(T.l,1)} g lipides</span><br><span class="muted">Pour 2 : ${fr(t2.k)} kcal</span>`;
}
function openSettings(){
  const P=S.profile,m=SIDE==='b';ui.sheet='settings';
  const fld=(k,l,u,step)=>`<div><label class="lbl" for="s-${k}">${l}</label><div class="inwrap"><input class="in" id="s-${k}" type="number" inputmode="decimal" step="${step||1}" data-set="${k}" value="${P[k]}"><span>${u}</span></div></div>`;
  const sw=p=>`<div class="lbl" style="margin-top:14px">Couleur · ${esc(nm(p))}</div><div class="sw">${SWATCH.map(c=>`<button data-act="swatch" data-p="${p}" data-c="${c}" style="background:${c}" aria-label="Couleur ${c}"></button>`).join('')}<input type="color" data-col="${p}" value="${esc(DB.people[p].color)}" aria-label="Couleur personnalisée de ${esc(nm(p))}"></div>`;
  openSheet(`<div class="grab"></div><div class="sh-head"><h2>Réglages · ${esc(nm(SIDE))}</h2><button class="x" data-act="closesheet" aria-label="Fermer">×</button></div>
  <label class="lbl" for="s-name">Nom affiché</label><input class="in" id="s-name" data-pf="name" value="${esc(S.name)}" maxlength="20">
  <label class="lbl" for="s-sex">Sexe (pour le calcul des calories)</label><select class="in" id="s-sex" data-set="sex">${opts([['f','Femme'],['m','Homme']],P.sex)}</select>
  <div class="sgrid">${fld('age','Âge','ans')}${fld('height','Taille','cm')}${fld('weight','Poids de départ','kg',.1)}${fld('target','Poids visé','kg',.1)}${fld('kcal','Calories par jour','kcal',50)}${m?fld('sessions','Salle par semaine','séances'):fld('weeks','Durée','semaines')}</div>
  <label class="lbl" for="s-activity">Activité hors sport</label>
  <select class="in" id="s-activity" data-set="activity">${opts([[1.2,'Très sédentaire'],[1.3,'Peu active'],[1.375,'Un peu active'],[1.55,'Active']],P.activity)}</select>
  <label class="lbl" for="s-start">Début du programme</label><input class="in" id="s-start" type="date" data-set="start" value="${P.start}">
  <div id="s-warn"></div>
  <h3 style="margin-top:20px">Affichage sur cet appareil</h3>
  <div class="seg" id="modeseg">${MODES.map(([k,l])=>`<button class="${getMode()===k?'on':''}" data-act="mode" data-v="${k}">${l}</button>`).join('')}</div>
  <h3 style="margin-top:20px">Couleurs (valables pour tout le monde)</h3>${sw('a')}${sw('b')}
  <p class="hint" style="margin-top:14px">${esc(syncMsg)}</p>
  <button class="btn danger block" data-act="reset" style="margin-top:10px">${ui.armReset?'Confirmer : effacer les données de '+esc(nm(SIDE)):'Effacer les données de '+esc(nm(SIDE))}</button>`);
  setWarn();
}
function setWarn(){const P=S.profile,el=$('#s-warn');if(!el)return;let m='';const imcT=P.target/Math.pow(P.height/100,2),min=P.sex==='m'?1800:1400;
  if(P.kcal<min)m+=`<div class="notice">Sous ${fr(min)} kcal par jour, le risque de fatigue et de perte de muscle augmente. Je conseille de rester au-dessus.</div>`;
  if(imcT<18.5)m+=`<div class="notice">Cet objectif donne un IMC de ${fr(imcT,1)}, sous la zone normale (18,5). Parles-en à un médecin.</div>`;
  el.innerHTML=m}
function setColor(p,c){DB.people[p].color=c;save();if(p===SIDE)applyTheme();renderTop()}

/* ---------- événements ---------- */
document.addEventListener('click',e=>{
  const tb=e.target.closest('[data-tab]');
  if(tb){ui.tab=tb.dataset.tab;ui.vmsg='';try{location.hash=ui.tab}catch(x){}render(true);return}
  const b=e.target.closest('[data-act]');if(!b)return;const a=b.dataset.act,t=today();
  if(a==='closesheet')return closeSheet();
  if(a==='settings')return openSettings();
  if(a==='mode'){applyMode(b.dataset.v);document.querySelectorAll('#modeseg button').forEach(x=>x.classList.toggle('on',x===b));return}
  if(a==='side'){SIDE=b.dataset.p;try{localStorage.setItem(SKEY,SIDE)}catch(x){};ui.vmsg='';ui.deezerEdit=false;applyTheme();return render(true)}
  if(a==='swatch'){setColor(b.dataset.p,b.dataset.c);const i=document.querySelector('[data-col="'+b.dataset.p+'"]');if(i)i.value=b.dataset.c;return}
  if(a==='gtype'){ui.g.type=b.dataset.v;return render()}
  if(a==='loggym'){const g=ui.g,min=Math.round(+g.min),d=g.date||t;if(!(min>0))return $('#gm').focus();
    (S.sport[d]=S.sport[d]||[]).push({t:'gym',label:g.type,min,kcal:gymKcal(),int:GINT[g.int],note:(g.note||'').trim()});g.note='';save();return render()}
  if(a==='addvid'){const u=$('#vl').value.trim(),id=ytId(u),dur=parseT($('#vd').value);
    if(!id){ui.vmsg='Ce lien YouTube n\'est pas reconnu.';return render()}
    if(dur===null){ui.vmsg='Durée à écrire comme 1:12:00 ou 45:30.';return render()}
    S.videos.push({id:uid(),yt:id,title:$('#vt').value.trim(),dur,pos:ytStart(u),seen:false,added:Date.now()});ui.vmsg='Vidéo ajoutée.';save();return render()}
  if(a==='vplay'){ui.play=ui.play===b.dataset.id?null:b.dataset.id;return render()}
  if(a==='vplus'){const v=S.videos.find(x=>x.id===b.dataset.id);if(v){v.pos=v.dur?Math.min(v.dur,v.pos+300):v.pos+300;save();render()}return}
  if(a==='vseen'){const v=S.videos.find(x=>x.id===b.dataset.id);if(v){v.seen=!v.seen;save();render()}return}
  if(a==='vdel'){if(ui.armV===b.dataset.id){S.videos=S.videos.filter(x=>x.id!==b.dataset.id);ui.armV=null;save()}else ui.armV=b.dataset.id;return render()}
  if(a==='dzsave'){const u=$('#dz').value.trim();if(!dzOk(u)){ui.vmsg='Colle un lien https Deezer (deezer.com ou link.deezer.com).';return render()}S.deezer=u;ui.deezerEdit=false;ui.vmsg='';save();return render()}
  if(a==='dzedit'){ui.deezerEdit=true;return render()}
  if(a==='fsub'){ui.fsub=b.dataset.v;return render()}
  if(a==='day'){ui.day=+b.dataset.i;ui.armDay=false;return render()}
  if(a==='addopen'){ui.add={tab:'rec',mult:1};return openAdd()}
  if(a==='addtab'){ui.add.tab=b.dataset.v;return openAdd()}
  if(a==='addmult'){ui.add.mult=+b.dataset.m;return openAdd(true)}
  if(a==='addrec'){const r=recById(b.dataset.id);if(!r)return;logAdd(dayDate(),recEntry(r,ui.add.mult));render();return addMsg('Ajouté : '+r.n)}
  if(a==='addsug'){const r=recById(S.week[ui.day][b.dataset.s]);if(!r)return;logAdd(dayDate(),recEntry(r,1,b.dataset.s));return render()}
  if(a==='additem'){const i=ingBy($('#ai').value),g=parseFloat($('#ag').value);if(!i||!(g>0))return $('#ag').focus();const f=g/100,q=x=>Math.round(x*f*10)/10;
    logAdd(dayDate(),{id:uid(),n:`${i.n}, ${fr(g)} g`,k:Math.round(f*i.k),p:q(i.p),c:q(i.c),l:q(i.l)});render();return addMsg('Ajouté : '+i.n)}
  if(a==='addfree'){const n=$('#fn').value.trim(),k=Math.round(+$('#fk').value);if(!n)return $('#fn').focus();if(!(k>=0)||$('#fk').value==='')return $('#fk').focus();
    logAdd(dayDate(),{id:uid(),n,k,p:+$('#fp').value||0,c:0,l:0});$('#fn').value='';$('#fk').value='';$('#fp').value='';render();return addMsg('Ajouté : '+n)}
  if(a==='delentry'){const d=dayDate();S.log[d]=(S.log[d]||[]).filter(x=>x.id!==b.dataset.id);save();return render()}
  if(a==='clearday'){if(!ui.armDay){ui.armDay=true;return render()}delete S.log[dayDate()];ui.armDay=false;save();return render()}
  if(a==='addw'){const v=parseFloat($('#wv').value.replace(',','.')),d=$('#wd').value||t;if(!(v>=30&&v<=200))return $('#wv').focus();
    S.weights=S.weights.filter(x=>x.d!==d);S.weights.push({d,w:Math.round(v*10)/10});save();return render()}
  if(a==='delw'){const d=b.dataset.d;if(ui.armW===d){S.weights=S.weights.filter(x=>x.d!==d);ui.armW=null;if(!S.weights.length)S.weights.push({d:t,w:S.profile.weight});save()}else ui.armW=d;return render()}
  if(a==='water'){const d=dayDate();S.water[d]=Math.max(0,(S.water[d]||0)+(+b.dataset.ml));save();return render()}
  if(a==='shopreset'){S.shop={};save();return render()}
  if(a==='recipe')return openRecipe(b.dataset.id);
  if(a==='newrecipe'){const id='r'+Date.now().toString(36);DB.people.a.pct[id]=50;DB.people.b.pct[id]=50;S.recipes.push({id,n:'Nouvelle recette',items:[{n:ingSorted()[0].n,g:100}],steps:''});save();return openRecipe(id)}
  if(a==='radd'){const r=recById(ui.rid);r.items.push({n:ingSorted()[0].n,g:100});save();return openRecipe(ui.rid,true)}
  if(a==='rdel'){const r=recById(ui.rid);r.items.splice(+b.dataset.i,1);save();return openRecipe(ui.rid,true)}
  if(a==='newing'){const n=$('#ni-n').value.trim(),k=+$('#ni-k').value;if(!n||!(k>=0)||ingBy(n))return $('#ni-n').focus();
    S.ingredients.push({n,k,p:+$('#ni-p').value||0,c:+$('#ni-c').value||0,l:+$('#ni-l').value||0,buy:1,note:''});recById(ui.rid).items.push({n,g:100});save();return openRecipe(ui.rid,true)}
  if(a==='rdelete'){if(!ui.armRecipe){ui.armRecipe=true;return openRecipe(ui.rid,true)}
    S.recipes=S.recipes.filter(r=>r.id!==ui.rid);const fb=S.recipes[0]?S.recipes[0].id:'';S.week.forEach(w=>{for(const [s] of SLOTS)if(!recById(w[s]))w[s]=fb});save();return closeSheet()}
  if(a==='logsess'){const k=b.dataset.t;(S.sport[t]=S.sport[t]||[]).push({t:k,label:SES[k].n,min:sessMin(k),kcal:Math.round(sessKcal(k))});ui.sess=null;save();return render()}
  if(a==='undosess'){const d=b.dataset.d;S.sport[d].splice(+b.dataset.i,1);save();return render()}
  if(a==='logfree'){const m=+$('#ft').value,min=Math.round(+$('#fm').value),n=$('#ft').selectedOptions[0].textContent;if(!(min>0))return;
    (S.sport[t]=S.sport[t]||[]).push({t:'free',label:n,min,kcal:Math.round(m*curW()*min/60)});save();return render()}
  if(a==='reset'){if(!ui.armReset){ui.armReset=true;return openSettings()}const o=me(),n=newPerson(SIDE);n.name=o.name;n.color=o.color;DB.people[SIDE]=n;ui.armReset=false;save();applyTheme();return closeSheet()}
});
document.addEventListener('change',e=>{
  const el=e.target;
  if(el.dataset.slot!==undefined){S.week[ui.day][el.dataset.slot]=el.value;save();return render()}
  if(el.dataset.vpos!==undefined){const v=S.videos.find(x=>x.id===el.dataset.vpos),p=parseT(el.value);if(v&&p!==null){v.pos=v.dur?Math.min(v.dur,p):p;save()}return render()}
  if(el.id==='gi'){ui.g.int=+el.value;return gprev()}
  if(el.dataset.meal!==undefined){const d=dayDate(),sl=el.dataset.meal,r=recById(S.week[ui.day][sl]);S.log[d]=(S.log[d]||[]).filter(x=>x.s!==sl);if(el.checked&&r)S.log[d].push(recEntry(r,1,sl));save();return render()}
  if(el.dataset.shop!==undefined){S.shop[el.dataset.shop]=el.checked;save();return render()}
  if(el.dataset.sess!==undefined){ui.sess=el.value;return render()}
});
document.addEventListener('input',e=>{
  const el=e.target;
  if(el.id==='ai'||el.id==='ag')return ingPreview();
  if(el.id==='gm'){ui.g.min=el.value;return gprev()}
  if(el.id==='gd'){ui.g.date=el.value;return}
  if(el.id==='gn'){ui.g.note=el.value;return}
  if(el.dataset.col){setColor(el.dataset.col,el.value);return}
  if(el.dataset.pf){S.name=el.value;save();renderTop();return}
  if(el.dataset.r){const r=recById(ui.rid);if(!r)return;const k=el.dataset.r,i=+el.dataset.i;
    if(k==='name')r.n=el.value;else if(k==='steps')r.steps=el.value;
    else if(k==='pct')DB.people[el.dataset.p].pct[r.id]=clamp(parseFloat(el.value)||0,0,100);
    else if(k==='g')r.items[i].g=Math.max(0,parseFloat(el.value)||0);
    else if(k==='ing')r.items[i].n=el.value;
    save();recRefresh();return}
  if(el.dataset.set){const P=S.profile,k=el.dataset.set;S.configured=true;
    if(k==='sex')P.sex=el.value;else if(k==='start'){if(el.value)P.start=el.value}else{const v=parseFloat(String(el.value).replace(',','.'));if(v>0){P[k]=v;if(k==='weight'){const w0=[...S.weights].sort((a,b)=>a.d<b.d?-1:1)[0];if(w0)w0.w=v}}}
    save();setWarn()}
});
function route(){const h=(location.hash||'').replace('#','');if(['suivi','poids','repas','sport','media'].includes(h)&&h!==ui.tab){ui.tab=h;render()}}
window.addEventListener('hashchange',route);
try{route()}catch(e){}
try{DB=loadDB(JSON.parse(localStorage.getItem(KEY)||'null'))}catch(e){DB=defaultDB()}
if(migrated){migrated=false;save()}
applyMode(getMode());applyTheme();render();gprev();initRemote();
</script>

</body></html>
