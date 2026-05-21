<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Daily Stand-up · AI-Powered</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=Geist+Mono:wght@400;500&family=Lora:ital,wght@0,400;1,400&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --indigo:#4F46E5;--green:#059669;--green-soft:#10B981;
  --red:#DC2626;--red-soft:#EF4444;--purple:#7C3AED;
  --bg:#F0F4FF;--fg:#0F172A;--muted:#64748B;--dim:#94A3B8;
  --card:#fff;--cb:rgba(79,70,229,0.1);--cs:0 1px 3px rgba(0,0,0,0.05),0 4px 16px rgba(79,70,229,0.06);
  --fd:'Syne',sans-serif;--fb:'Lora',serif;--fm:'Geist Mono',monospace;
}
html,body{background:var(--bg);color:var(--fg);min-height:100vh;font-family:var(--fd)}
body{background-image:radial-gradient(ellipse 100% 60% at 80% -10%,rgba(79,70,229,0.08),transparent 60%),radial-gradient(ellipse 70% 50% at 0% 100%,rgba(124,58,237,0.06),transparent 60%)}
button{cursor:pointer;font-family:var(--fd);background:none;border:none;color:inherit}
input,textarea{font-family:var(--fd)}
::-webkit-scrollbar{width:5px}::-webkit-scrollbar-thumb{background:rgba(79,70,229,0.2);border-radius:3px}
@keyframes fadeUp{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
@keyframes shimmer{0%{background-position:-200% 0}100%{background-position:200% 0}}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.5;transform:scale(.85)}}
@keyframes blink{0%,100%{opacity:.2;transform:scale(.8)}50%{opacity:1;transform:scale(1.2)}}
.fi1{animation:fadeUp .5s cubic-bezier(.16,1,.3,1) .00s both}
.fi2{animation:fadeUp .5s cubic-bezier(.16,1,.3,1) .07s both}
.fi3{animation:fadeUp .5s cubic-bezier(.16,1,.3,1) .14s both}
.fi4{animation:fadeUp .5s cubic-bezier(.16,1,.3,1) .21s both}
.fi5{animation:fadeUp .5s cubic-bezier(.16,1,.3,1) .28s both}
.landing{min-height:100vh;display:grid;grid-template-columns:1fr 460px}
.l-left{padding:56px 64px;display:flex;flex-direction:column;justify-content:space-between}
.l-right{background:linear-gradient(160deg,rgba(79,70,229,.03),rgba(124,58,237,.05));border-left:1px solid rgba(79,70,229,.1);padding:56px 44px;display:flex;flex-direction:column;justify-content:center;gap:24px}
.topbar{padding:14px 40px;border-bottom:1px solid rgba(79,70,229,.1);background:rgba(255,255,255,.9);backdrop-filter:blur(12px);display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:50}
.mw{max-width:1280px;margin:0 auto;padding:40px}
.card{background:var(--card);border:1px solid var(--cb);box-shadow:var(--cs);transition:all .25s}
.card-h:hover{border-color:rgba(79,70,229,.3);box-shadow:0 4px 20px rgba(79,70,229,.12);transform:translateY(-1px);cursor:pointer}
.ai-panel{border:1.5px solid rgba(124,58,237,.25);background:linear-gradient(145deg,rgba(255,255,255,.98),rgba(245,243,255,.5));box-shadow:0 4px 24px rgba(124,58,237,.12);position:relative;overflow:hidden}
.ai-panel::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,#7C3AED,#4F46E5,#7C3AED);background-size:200% 100%;animation:shimmer 3s linear infinite}
.btn-p{background:linear-gradient(135deg,#4F46E5,#3730A3);color:#fff;font-weight:600;font-size:13px;padding:10px 20px;border:none;cursor:pointer;display:inline-flex;align-items:center;gap:8px;box-shadow:0 4px 16px rgba(79,70,229,.3);transition:all .25s}
.btn-p:hover{box-shadow:0 8px 28px rgba(79,70,229,.45);transform:translateY(-1px)}
.btn-p:disabled{opacity:.4;cursor:not-allowed;transform:none!important}
.btn-g{background:rgba(79,70,229,.05);border:1px solid rgba(79,70,229,.15);color:var(--fg);font-size:13px;font-weight:500;padding:10px 18px;display:inline-flex;align-items:center;gap:8px;transition:all .2s;cursor:pointer}
.btn-g:hover{background:rgba(79,70,229,.1);border-color:rgba(79,70,229,.3);color:#4F46E5}
.btn-ai{background:linear-gradient(135deg,#7C3AED,#4F46E5);color:#fff;font-size:10px;font-weight:600;padding:7px 14px;display:inline-flex;align-items:center;gap:6px;box-shadow:0 2px 12px rgba(124,58,237,.35);cursor:pointer;transition:all .25s;text-transform:uppercase;letter-spacing:.05em;border:none}
.btn-ai:hover{box-shadow:0 6px 24px rgba(124,58,237,.5);transform:translateY(-1px)}
.btn-ai:disabled{opacity:.4;cursor:not-allowed;transform:none!important}
.inp{background:#F8FAFF;border:1px solid rgba(79,70,229,.15);color:var(--fg);padding:10px 12px;font-size:13px;outline:none;transition:all .2s;width:100%}
.inp:focus{border-color:rgba(79,70,229,.5);box-shadow:0 0 0 3px rgba(79,70,229,.08)}
.inp::placeholder{color:var(--dim)}
.dz{border:1.5px dashed rgba(79,70,229,.2);background:rgba(79,70,229,.02);padding:18px 20px;cursor:pointer;transition:all .2s}
.dz:hover,.dz.ov{border-color:rgba(79,70,229,.5);background:rgba(79,70,229,.04)}
.mono{font-family:var(--fm);font-size:10px;text-transform:uppercase;letter-spacing:.2em;color:var(--dim)}
.ai-badge{display:inline-flex;align-items:center;gap:5px;font-family:var(--fm);font-size:9px;text-transform:uppercase;letter-spacing:.1em;color:var(--purple);background:rgba(124,58,237,.1);border:1px solid rgba(124,58,237,.2);padding:3px 8px}
.ai-dot{width:6px;height:6px;border-radius:50%;background:var(--purple);animation:pulse 2s ease-in-out infinite;display:inline-block}
.tdot{width:6px;height:6px;border-radius:50%;background:var(--purple);display:inline-block}
.divider{height:1px;background:linear-gradient(90deg,transparent,rgba(79,70,229,.15),transparent)}
.sg{display:grid;grid-template-columns:8fr 4fr;gap:40px}
.chat-box{height:220px;overflow-y:auto;display:flex;flex-direction:column;gap:10px;background:rgba(79,70,229,.02);border:1px solid rgba(79,70,229,.08);padding:12px;margin-bottom:10px}
.cb-u{background:linear-gradient(135deg,#4F46E5,#3730A3);color:#fff;padding:8px 12px;font-size:12px;line-height:1.6;max-width:88%;align-self:flex-end}
.cb-a{background:#fff;border:1px solid rgba(124,58,237,.25);color:var(--fg);padding:8px 12px;font-size:12px;line-height:1.6;max-width:88%;align-self:flex-start;white-space:pre-wrap}
.pbadge{font-family:var(--fm);font-size:9px;text-transform:uppercase;letter-spacing:.15em;padding:3px 8px;display:inline-flex;align-items:center}
.kpi-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:rgba(79,70,229,.08)}
.kpi{background:#fff;padding:28px 24px}
.admin-ov{position:fixed;inset:0;z-index:200;background:rgba(15,23,42,.65);backdrop-filter:blur(6px);display:flex;align-items:center;justify-content:center}
.admin-pn{position:fixed;top:0;right:0;bottom:0;z-index:150;width:min(640px,90vw);background:#fff;border-left:1px solid rgba(79,70,229,.15);box-shadow:-8px 0 40px rgba(79,70,229,.08);display:flex;flex-direction:column;overflow:hidden}
.atab{padding:13px 22px;font-family:var(--fm);font-size:10px;text-transform:uppercase;letter-spacing:.15em;color:var(--dim);border-bottom:2px solid transparent;transition:all .2s;display:flex;align-items:center;gap:8px;cursor:pointer}
.atab.on{border-bottom-color:var(--indigo);color:var(--indigo)}
.rec{border:1px solid rgba(79,70,229,.1);margin-bottom:8px}
.rh{padding:13px 16px;cursor:pointer;display:flex;align-items:center;justify-content:space-between;background:rgba(79,70,229,.02)}
.rh:hover{background:rgba(79,70,229,.04)}
.rb{padding:13px 16px;border-top:1px solid rgba(79,70,229,.08);display:none}
.rb.open{display:block}
.pseg{height:3px;border-radius:2px;transition:all .4s}
</style>
</head>
<body>
<div id="root"></div>
<script>

// ── HELPERS ──────────────────────────────────────────────────
const TODAY=new Date().toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric'});
const PALETTE=['#D4A574','#7DAB8E','#B89DC9','#7FA3C7','#DEB169','#D87060','#8FB8A4','#C7A0B4'];
const SDATA=[
  {id:1,name:'Priya Sharma',role:'L2 Support Engineer',avatar:'PS',tone:'#D4A574',
    resolved:[{id:'INC0012845',title:'Email server slow response across O365 mailboxes',priority:'P2',closedAt:'Yesterday · 4:32 PM',root:'Throttling rule misconfigured'},{id:'INC0012851',title:'VPN connection timeout for remote users',priority:'P3',closedAt:'Yesterday · 2:15 PM',root:'IKEv2 cert renewal'}],
    pending:[{id:'INC0012901',title:'Database query timeout in Salesforce CRM',priority:'P1',age:2,state:'In Progress',blocker:null,sla:'breach in 4h'},{id:'REQ0008234',title:'New Adobe license for design team (12 seats)',priority:'P4',age:5,state:'Awaiting Approval',blocker:'Finance approval pending',sla:'on track'},{id:'CHG0004521',title:'Quarterly patch deployment to prod web tier',priority:'P2',age:1,state:'Scheduled',blocker:null,sla:'on track'}]},
  {id:2,name:'Marcus Chen',role:'L3 Infrastructure',avatar:'MC',tone:'#7DAB8E',
    resolved:[{id:'INC0012812',title:'Storage volume alerts on prod-db-04',priority:'P1',closedAt:'Yesterday · 6:48 PM',root:'Log retention misconfig'}],
    pending:[{id:'INC0012878',title:'Intermittent 502s from API gateway',priority:'P2',age:3,state:'Investigating',blocker:'Awaiting Cloudflare support reply',sla:'breach in 18h'},{id:'PRB0001245',title:'Recurring memory leak in payments-svc',priority:'P2',age:8,state:'Root Cause Analysis',blocker:null,sla:'no SLA'}]},
  {id:3,name:'Aisha Bello',role:'L2 Support Engineer',avatar:'AB',tone:'#B89DC9',
    resolved:[{id:'INC0012833',title:'Printer offline on 4th floor',priority:'P4',closedAt:'Yesterday · 11:20 AM',root:'Driver update'},{id:'INC0012840',title:'Slack notifications not arriving for 3 users',priority:'P3',closedAt:'Yesterday · 1:55 PM',root:'DND policy override'}],
    pending:[{id:'INC0012895',title:'Two-factor auth failing for contractors',priority:'P2',age:1,state:'In Progress',blocker:null,sla:'on track'}]},
  {id:4,name:'Rajesh Kumar',role:'Network Engineer',avatar:'RK',tone:'#7FA3C7',
    resolved:[],
    pending:[{id:'INC0012760',title:'Branch office WAN packet loss (Bangalore)',priority:'P1',age:6,state:'Vendor Engaged',blocker:'Awaiting ISP RCA',sla:'breached'},{id:'CHG0004510',title:'Firewall rule cleanup — Q2 audit',priority:'P3',age:4,state:'In Review',blocker:null,sla:'on track'}]},
];
function cfn(n){let h=0;for(let i=0;i<n.length;i++)h=((h<<5)-h)+n.charCodeAt(i);return PALETTE[Math.abs(h)%PALETTE.length]}
function ini(n){const p=n.trim().split(/\s+/);return p.length===1?p[0].slice(0,2).toUpperCase():(p[0][0]+p[p.length-1][0]).toUpperCase()}
function fmt(s){return String(Math.floor(s/60)).padStart(2,'0')+':'+String(s%60).padStart(2,'0')}
function pSt(p){if(p==='P1')return{bg:'rgba(216,112,96,0.15)',tx:'#E89788',bd:'rgba(216,112,96,0.3)'};if(p==='P2')return{bg:'rgba(222,177,105,0.15)',tx:'#E5C088',bd:'rgba(222,177,105,0.3)'};if(p==='P3')return{bg:'rgba(125,171,142,0.15)',tx:'#9BC4AB',bd:'rgba(125,171,142,0.3)'};return{bg:'rgba(107,114,128,0.08)',tx:'#6B7280',bd:'rgba(107,114,128,0.2)'};}
function sSt(s){if(!s)return{bg:'rgba(107,114,128,0.08)',tx:'#6B7280',dot:'#9CA3AF'};if(s.includes('breached'))return{bg:'rgba(220,38,38,0.1)',tx:'#DC2626',dot:'#EF4444'};if(s.includes('breach'))return{bg:'rgba(216,112,96,0.2)',tx:'#E89788',dot:'#E89788'};if(s.includes('on track'))return{bg:'rgba(125,171,142,0.15)',tx:'#9BC4AB',dot:'#7DAB8E'};return{bg:'rgba(107,114,128,0.08)',tx:'#6B7280',dot:'#9CA3AF'};}
function tots(team){return{pending:team.reduce((a,p)=>a+p.pending.length,0),resolved:team.reduce((a,p)=>a+p.resolved.length,0),blocked:team.reduce((a,p)=>a+p.pending.filter(t=>t.blocker).length,0),breaching:team.reduce((a,p)=>a+p.pending.filter(t=>t.sla&&t.sla.includes('breach')).length,0)};}
function genpq(person){const q=[];person.pending.forEach(t=>{if(t.blocker)q.push(`${t.id} blocked — "${t.blocker}". Who can help?`);if(t.age>=5)q.push(`${t.id} is ${t.age} days old. Escalate?`);if(t.sla?.includes('breach')&&!t.sla.includes('no'))q.push(`${t.id} SLA: ${t.sla}. Path to closure?`);if(t.priority==='P1'&&!t.blocker)q.push(`${t.id} is P1 — ETA?`);});person.resolved.forEach(t=>{if(['P1','P2'].includes(t.priority))q.push(`${t.id} resolved (${t.root}) — runbook updated?`)});if(!q.length)q.push('Any blockers, or capacity for new work?');return q.slice(0,3);}
function agelbl(ts){const d=Math.floor((Date.now()-ts)/86400000);if(d<=0)return'today';if(d===1)return'yesterday';if(d<7)return`${d} days ago`;return new Date(ts).toLocaleDateString('en-US',{month:'short',day:'numeric'})}
function pcsv(txt){
  function parseRow(line){
    const fields=[];let cur='',inQ=false;
    for(let i=0;i<line.length;i++){
      const c=line[i];
      if(c==='"'){if(inQ&&line[i+1]==='"'){cur+='"';i++;}else inQ=!inQ;}
      else if(c===','&&!inQ){fields.push(cur.trim());cur='';}
      else cur+=c;
    }
    fields.push(cur.trim());
    return fields;
  }
  const l=txt.split(/\r?\n/);if(!l.length)return[];
  const hh=parseRow(l[0]).map(x=>x.replace(/^"|"$/g,'').trim());
  const r=[];
  for(let i=1;i<l.length;i++){
    if(!l[i].trim())continue;
    const v=parseRow(l[i]).map(x=>x.replace(/^"|"$/g,'').trim());
    const row={};hh.forEach((k,j)=>row[k]=v[j]||'');r.push(row);
  }
  return r;
}
function pick(row,...cc){const keys=Object.keys(row);for(const c of cc){const f=keys.find(k=>k.toLowerCase().trim()===c.toLowerCase());if(f&&row[f])return String(row[f]).trim()}return''}
function ppri(v){if(!v)return'P3';const s=String(v).toLowerCase();if(s.startsWith('1')||s.includes('critical'))return'P1';if(s.startsWith('2')||s.includes('high'))return'P2';if(s.startsWith('3')||s.includes('med'))return'P3';if(s.startsWith('4')||s.includes('low'))return'P4';return'P3'}
function agd(ds){if(!ds)return 0;const d=new Date(ds);if(isNaN(d))return 0;return Math.max(0,Math.floor((Date.now()-d)/86400000))}
function fmtcl(ds){if(!ds)return'Recently';const d=new Date(ds);if(isNaN(d))return ds;const now=new Date(),y=new Date(now-86400000),t=d.toLocaleTimeString([],{hour:'numeric',minute:'2-digit'});if(d.toDateString()===now.toDateString())return`Today · ${t}`;if(d.toDateString()===y.toDateString())return`Yesterday · ${t}`;return d.toLocaleDateString([],{month:'short',day:'numeric'})+' · '+t}
function bldteam(pr,rr){const g={};pr.map(r=>({num:pick(r,'number','id','ticket','task'),title:pick(r,'short description','short_description','description','title','summary'),pri:ppri(pick(r,'priority','urgency')),state:pick(r,'state','status','incident state')||'Open',who:pick(r,'assigned to','assigned_to','assignee','owner','assigned'),created:pick(r,'opened','opened_at','sys_created_on','created')})).filter(t=>t.num&&t.who).forEach(t=>{if(!g[t.who])g[t.who]={resolved:[],pending:[]};g[t.who].pending.push({id:t.num,title:t.title||'(no description)',priority:t.pri,age:agd(t.created),state:t.state,blocker:null,sla:t.pri==='P1'?'check SLA':'no SLA'})});rr.map(r=>({num:pick(r,'number','id','ticket','task'),title:pick(r,'short description','short_description','description','title','summary'),pri:ppri(pick(r,'priority','urgency')),state:pick(r,'state','status','incident state')||'Resolved',who:pick(r,'assigned to','assigned_to','assignee','owner','assigned'),closed:pick(r,'closed','closed_at','resolved','resolved_at')})).filter(t=>t.num&&t.who).forEach(t=>{if(!g[t.who])g[t.who]={resolved:[],pending:[]};g[t.who].resolved.push({id:t.num,title:t.title||'(no description)',priority:t.pri,closedAt:fmtcl(t.closed),root:t.state})});return Object.keys(g).sort().map((name,i)=>({id:i+1,name,role:'Team member',avatar:ini(name),tone:cfn(name),resolved:g[name].resolved,pending:g[name].pending}));}
function lsg(k){try{return JSON.parse(localStorage.getItem('sd-'+k)||'[]')}catch{return[]}}
function lss(k,v){try{localStorage.setItem('sd-'+k,JSON.stringify(v))}catch{}}
async function claude(sys,msg){try{const r=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:1000,system:sys,messages:[{role:'user',content:msg}]})});const d=await r.json();return d.content?.map(b=>b.text||'').join('')||'AI unavailable.';}catch{return'AI is unavailable.'}}

// ── DOM BUILDER ───────────────────────────────────────────────
const el=(tag,props,...kids)=>{
  const e=document.createElement(tag);
  if(props)for(const[k,v]of Object.entries(props)){
    if(k==='cls')e.className=v;
    else if(k==='css'&&typeof v==='object')Object.assign(e.style,v);
    else if(k[0]==='o'&&k[1]==='n')e.addEventListener(k.slice(2).toLowerCase(),v);
    else if(k==='disabled'){if(v)e.setAttribute('disabled','');}
    else e.setAttribute(k,v);
  }
  kids.flat(99).forEach(c=>{if(c==null||c===false||c===undefined)return;e.appendChild(typeof c==='string'||typeof c==='number'?document.createTextNode(String(c)):c);});
  return e;
};
const svgi=(d,w,h,attr)=>{const s=document.createElementNS('http://www.w3.org/2000/svg','svg');s.setAttribute('width',w||16);s.setAttribute('height',h||16);s.setAttribute('viewBox','0 0 24 24');s.setAttribute('fill','none');s.setAttribute('stroke','currentColor');s.setAttribute('stroke-width','1.5');if(attr)for(const[k,v]of Object.entries(attr))s.setAttribute(k,v);s.innerHTML=d;return s;};
const zap=()=>el('div',{css:{width:'30px',height:'30px',background:'linear-gradient(135deg,#4F46E5,#7C3AED)',color:'#fff',display:'flex',alignItems:'center',justifyContent:'center',flexShrink:'0',boxShadow:'0 4px 12px rgba(79,70,229,0.35)'}},svgi('<polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/>',15,15));
const aib=()=>el('span',{cls:'ai-badge'},el('span',{cls:'ai-dot'}),' Claude');
const mono=(t,css={})=>el('span',{cls:'mono',css},t);
const tdots=()=>el('span',{css:{display:'inline-flex',alignItems:'center',gap:'4px'}},...[0,1,2].map(i=>el('span',{cls:'tdot',css:{animation:`blink 1.2s ease-in-out infinite`,animationDelay:`${i*0.2}s`}})));
const pbadge=(p)=>{const s=pSt(p);return el('span',{cls:'pbadge',css:{background:s.bg,color:s.tx,border:`1px solid ${s.bd}`,gap:'0'}},p)};
const slabadge=(sla)=>{const s=sSt(sla);return el('span',{cls:'pbadge',css:{background:s.bg,color:s.tx,gap:'5px'}},el('span',{css:{width:'5px',height:'5px',borderRadius:'50%',background:s.dot,display:'inline-block'}}),sla)};
const ava=(av,tone,sz=48)=>el('div',{css:{width:`${sz}px`,height:`${sz}px`,background:tone+'22',color:tone,border:`1px solid ${tone}44`,display:'flex',alignItems:'center',justifyContent:'center',fontWeight:'700',fontSize:`${sz>60?sz*.35:sz*.32}px`,flexShrink:'0',fontFamily:'var(--fd)'}},av);

// ── STATE ─────────────────────────────────────────────────────
const S={screen:'landing',view:'overview',team:[],banner:'',idx:0,actions:[],decisions:[],carryover:lsg('carryover'),timerSecs:0,timerOn:false,timerIv:null,adminOpen:false,pcsv:null,rcsv:null};
function redraw(){document.getElementById('root').replaceChildren(S.screen==='landing'?drawLanding():drawMain())}

// ── LANDING ───────────────────────────────────────────────────
function drawLanding(){
  const errEl=el('div',{css:{border:'1px solid rgba(220,38,38,0.2)',background:'rgba(220,38,38,0.06)',padding:'10px 14px',fontSize:'12px',color:'var(--red)',display:'none'}});
  function mkDZ(type,label,color,opt){
    const dz=el('div',{cls:'dz'},el('div',{css:{display:'flex',alignItems:'center',gap:'10px'}},svgi('<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/>',16,16,{stroke:color}),el('span',{css:{fontSize:'13px',color:'var(--muted)'}},'Drop CSV or click to browse')));
    const fi=el('input',{type:'file',accept:'.csv',css:{display:'none'}});
    function loadf(file){const reader=new FileReader();reader.onload=ev=>{const rows=pcsv(ev.target.result);S[type+'csv']={name:file.name,rows};dz.style.border=`2px solid ${color}`;dz.style.background=color+'08';dz.replaceChildren(el('div',{},el('div',{css:{fontFamily:'var(--fm)',fontSize:'12px',marginBottom:'4px'}},file.name),mono(`${rows.length} rows loaded`,{color})));openBtn.disabled=false;};reader.readAsText(file);}
    dz.addEventListener('click',()=>fi.click());
    dz.addEventListener('dragover',e=>{e.preventDefault();dz.classList.add('ov')});
    dz.addEventListener('dragleave',()=>dz.classList.remove('ov'));
    dz.addEventListener('drop',e=>{e.preventDefault();dz.classList.remove('ov');if(e.dataTransfer.files[0])loadf(e.dataTransfer.files[0])});
    fi.addEventListener('change',()=>{if(fi.files[0])loadf(fi.files[0])});
    return el('div',{},mono(label+(opt?' (optional)':''),{display:'block',marginBottom:'8px'}),dz,fi);
  }
  const openBtn=el('button',{cls:'btn-p',css:{width:'100%',padding:'16px 24px',justifyContent:'space-between'},disabled:''},
    el('div',{},el('div',{css:{fontFamily:'var(--fm)',fontSize:'9px',opacity:'.6',textTransform:'uppercase',letterSpacing:'.2em',marginBottom:'2px'}},'Begin'),el('div',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'18px',letterSpacing:'-.03em'}},'Open dashboard')),
    svgi('<line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/>',22,22)
  );
  openBtn.addEventListener('click',()=>{
    const pr=S.pendingcsv?.rows||[],rr=S.resolvedcsv?.rows||[];
    if(!pr.length&&!rr.length){errEl.textContent='Upload at least one CSV.';errEl.style.display='block';return}
    try{const team=bldteam(pr,rr);if(!team.length){errEl.textContent='No valid rows found.';errEl.style.display='block';return}doLoad(team,'live')}
    catch(e){errEl.textContent='Parse error: '+e.message;errEl.style.display='block'}
  });
  const demoBtn=el('button',{cls:'btn-g',css:{justifyContent:'center',fontSize:'12px'}},'Try sample data');
  demoBtn.addEventListener('click',()=>doLoad(null,'demo'));
  const left=el('div',{cls:'l-left'},
    el('div',{},
      el('div',{cls:'fi1',css:{display:'flex',alignItems:'center',gap:'12px',marginBottom:'64px'}},zap(),mono('Daily Stand-up',{color:'var(--indigo)'}),aib()),
      el('div',{cls:'fi2'},
        mono('— Pre-call brief',{color:'var(--indigo)',display:'block',marginBottom:'20px'}),
        el('h1',{css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'clamp(48px,6vw,80px)',lineHeight:'1',letterSpacing:'-.04em',marginBottom:'28px'}},"Today's",el('br'),el('span',{css:{color:'var(--indigo)'}},el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'fifteen')),' minutes,',el('br'),'with intent.'),
        el('p',{css:{fontFamily:'var(--fb)',fontSize:'16px',lineHeight:'1.75',color:'var(--muted)',maxWidth:'460px',marginBottom:'40px'}},'Upload your ServiceNow exports and let AI surface the right questions, spot ticket patterns, and draft meeting minutes — automatically.')
      ),
      el('div',{cls:'fi3',css:{display:'flex',flexDirection:'column',gap:'10px',maxWidth:'500px'}},
        ...[{i:'✦',t:'AI-generated smart questions per engineer'},{i:'⬡',t:'Live AI assistant with full ticket context'},{i:'⊕',t:'Auto-drafted meeting minutes in one click'}].map(f=>
          el('div',{css:{display:'flex',alignItems:'center',gap:'14px',background:'rgba(79,70,229,0.04)',border:'1px solid rgba(79,70,229,0.1)',padding:'12px 16px'}},
            el('span',{css:{color:'var(--indigo)',fontSize:'16px',flexShrink:'0'}},f.i),
            el('span',{css:{fontSize:'13px',color:'var(--muted)'}},f.t))
        )
      )
    ),
    el('div',{cls:'fi5'},
      el('div',{cls:'divider'}),
      el('div',{css:{marginTop:'28px',display:'grid',gridTemplateColumns:'1fr 1fr',gap:'28px'}},
        ...[{c:'var(--indigo)',t:'Pending tickets',s:['Open Incident module','Filter: Assignment group = team AND Active = true','Right-click → Export → CSV']},
            {c:'var(--green)',t:'Resolved yesterday',s:['Same list view','Filter: Closed >= Yesterday','Export → CSV → upload as File 02']}].map(col=>
          el('div',{},
            el('div',{css:{display:'flex',alignItems:'center',gap:'8px',marginBottom:'10px'}},el('div',{css:{width:'8px',height:'8px',borderRadius:'50%',background:col.c}}),el('span',{css:{fontWeight:'600',fontSize:'13px'}},col.t)),
            el('ol',{css:{listStyle:'none',display:'flex',flexDirection:'column',gap:'5px'}},
              ...col.s.map((s,i)=>el('li',{css:{display:'flex',gap:'10px',fontSize:'12px',color:'var(--muted)',lineHeight:'1.5'}},el('span',{css:{fontFamily:'var(--fm)',color:col.c,flexShrink:'0'}},`0${i+1}`),s))
            )
          )
        )
      )
    )
  );
  const right=el('div',{cls:'l-right fi3'},
    el('div',{},mono('Upload data',{color:'var(--indigo)',display:'block',marginBottom:'8px'}),el('h2',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'26px',letterSpacing:'-.03em'}},'Load your ',el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'tickets'))),
    mkDZ('pending','File 01 · Pending tickets','var(--indigo)',false),
    mkDZ('resolved','File 02 · Resolved yesterday','var(--green)',true),
    errEl,
    el('div',{css:{display:'flex',flexDirection:'column',gap:'10px'}},openBtn,demoBtn)
  );
  return el('div',{cls:'landing'},left,right);
}

// ── TOPBAR ────────────────────────────────────────────────────
function drawTopbar(){
  const w=S.timerSecs>180;
  const timerDiv=el('div',{css:{display:S.timerSecs>0?'flex':'none',alignItems:'center',gap:'10px',padding:'7px 14px',border:`1px solid ${w?'rgba(239,68,68,0.35)':'rgba(79,70,229,0.2)'}`,background:w?'rgba(239,68,68,0.07)':'rgba(79,70,229,0.04)'}},
    svgi('<circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/>',13,13,{stroke:w?'var(--red-soft)':'var(--indigo)'}),
    el('span',{css:{fontFamily:'var(--fm)',fontSize:'14px',color:w?'var(--red-soft)':'var(--fg)',animation:w?'pulse 2.5s ease-in-out infinite':'none'}},fmt(S.timerSecs)),
    (()=>{const b=el('button',{css:{color:'var(--muted)',lineHeight:'0',cursor:'pointer'}},svgi(S.timerOn?'<rect x="6" y="4" width="4" height="16"/><rect x="14" y="4" width="4" height="16"/>':'<polygon points="5 3 19 12 5 21 5 3"/>',12,12));b.onclick=()=>{S.timerOn?stopTimer():startTimer();redraw()};return b})()
  );
  const newBtn=el('button',{cls:'btn-g',css:{fontSize:'11px',padding:'7px 14px'}},svgi('<polyline points="23 4 23 10 17 10"/><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"/>',11,11),'New session');
  newBtn.onclick=resetApp;
  const admBtn=el('button',{css:{fontFamily:'var(--fm)',fontSize:'10px',textTransform:'uppercase',letterSpacing:'.12em',padding:'7px 14px',border:'1px solid rgba(79,70,229,0.2)',color:'var(--muted)',display:'inline-flex',alignItems:'center',gap:'6px',transition:'all .2s',cursor:'pointer'}},svgi('<rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/>',11,11),'Admin');
  admBtn.onmouseenter=()=>{admBtn.style.color='var(--indigo)';admBtn.style.borderColor='rgba(79,70,229,0.4)'};
  admBtn.onmouseleave=()=>{admBtn.style.color='var(--muted)';admBtn.style.borderColor='rgba(79,70,229,0.2)'};
  admBtn.onclick=()=>{S.adminOpen=true;redraw()};
  return el('div',{cls:'topbar'},
    el('div',{css:{display:'flex',alignItems:'center',gap:'14px'}},zap(),el('div',{},mono('Daily Stand-up'),el('div',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'15px',letterSpacing:'-.02em',marginTop:'2px'}},TODAY.split(',')[0])),aib()),
    el('div',{css:{display:'flex',alignItems:'center',gap:'14px'}},newBtn,admBtn,el('div',{css:{textAlign:'right'}},mono(TODAY,{display:'block',marginBottom:'2px'}),mono('9:30 AM · 15 min')),timerDiv)
  );
}

// ── OVERVIEW ──────────────────────────────────────────────────
function drawOverview(){
  const t=tots(S.team);
  const w=el('div',{cls:'mw'});
  if(S.banner)w.appendChild(el('div',{cls:'card fi1',css:{display:'flex',alignItems:'center',gap:'12px',borderLeft:'2px solid #10B981',padding:'12px 16px',marginBottom:'40px'}},svgi('<path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>',14,14,{stroke:'#10B981'}),el('span',{css:{fontSize:'13px'}},S.banner)));
  const sb=el('button',{cls:'btn-p',css:{width:'100%',padding:'20px 28px',justifyContent:'space-between'}},el('div',{css:{textAlign:'left'}},el('div',{css:{fontFamily:'var(--fm)',fontSize:'9px',opacity:'.6',textTransform:'uppercase',letterSpacing:'.2em',marginBottom:'4px'}},'Begin'),el('div',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'24px',letterSpacing:'-.03em'}},'Start the stand-up')),svgi('<line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/>',28,28));
  sb.onclick=startStandup;
  w.appendChild(el('div',{cls:'fi2',css:{display:'grid',gridTemplateColumns:'7fr 5fr',gap:'40px',alignItems:'end',marginBottom:'56px'}},
    el('div',{},mono('— Pre-call brief',{color:'var(--indigo)',display:'block',marginBottom:'20px'}),el('h1',{css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'clamp(48px,7vw,88px)',lineHeight:'1',letterSpacing:'-.04em'}},"Today's",el('br'),el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400',color:'var(--indigo)'}},'fifteen'),' minutes,',el('br'),'with intent.')),
    el('div',{},sb,mono(`${S.team.length} attendees · ~3 min each · AI-assisted`,{display:'block',marginTop:'12px'}))
  ));
  // AI Brief
  const bc=el('div',{});bc.innerHTML='<p style="font-size:13px;color:var(--muted);font-style:italic;font-family:var(--fb)">Click "Generate brief" for AI analysis — risks, wins, and suggested agenda order.</p>';
  const gb=el('button',{cls:'btn-ai'},'Generate brief');
  gb.onclick=async()=>{gb.disabled=true;gb.replaceChildren(tdots());bc.replaceChildren(tdots());
    const ctx=S.team.map(p=>({name:p.name,role:p.role,pending:p.pending.map(t=>`${t.id}[${t.priority}]"${t.title}" ${t.state},${t.age}d,SLA:${t.sla},Blocker:${t.blocker||'none'}`),resolved:p.resolved.map(t=>`${t.id}"${t.title}" ${t.root}`)}));
    const r=await claude('Concise standup facilitator. Write ~150 word pre-call brief: top risks, wins, blockers, suggested agenda order. End with "Suggested order: [names]". Plain text only.',`Today(${TODAY}): ${t.pending} pending,${t.resolved} resolved,${t.blocked} blocked,${t.breaching} SLA risk.\nTeam:\n${JSON.stringify(ctx)}`);
    bc.replaceChildren();r.split('\n').filter(Boolean).forEach(line=>{
      if(line.toLowerCase().startsWith('suggested order')){bc.appendChild(el('div',{css:{marginTop:'14px',paddingTop:'14px',borderTop:'1px solid rgba(124,58,237,0.15)'}},mono('Suggested order',{display:'block',color:'var(--purple)',marginBottom:'4px'}),el('span',{css:{color:'var(--purple)',fontSize:'13px'}},line.replace(/suggested order[:·]?\s*/i,''))));}
      else bc.appendChild(el('p',{css:{fontFamily:'var(--fb)',fontSize:'13px',lineHeight:'1.75',marginBottom:'8px'}},line));
    });gb.disabled=false;gb.textContent='Regenerate';
  };
  w.appendChild(el('div',{cls:'ai-panel fi3',css:{padding:'24px',marginBottom:'48px'}},el('div',{css:{display:'flex',alignItems:'center',justifyContent:'space-between',marginBottom:'16px'}},el('div',{css:{display:'flex',alignItems:'center',gap:'10px'}},svgi('<path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275Z"/>',15,15,{stroke:'var(--purple)'}),el('span',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'15px'}},'AI Pre-call Brief'),aib()),gb),bc));
  // KPIs
  const kg=el('div',{cls:'kpi-grid fi4',css:{marginBottom:'56px'}});
  [{l:'Pending',v:t.pending,s:'across the team',c:'#0F172A'},{l:'Resolved',v:t.resolved,s:'last 24 hours',c:'#7DAB8E'},{l:'Blocked',v:t.blocked,s:'need unblocking',c:'#DEB169'},{l:'SLA risk',v:t.breaching,s:'breaching today',c:'#E89788'}].forEach(k=>kg.appendChild(el('div',{cls:'kpi'},mono(k.l,{display:'block',marginBottom:'12px'}),el('div',{css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'72px',lineHeight:'1',color:k.c,marginBottom:'8px',letterSpacing:'-.05em'}},String(k.v)),el('span',{css:{fontFamily:'var(--fb)',fontStyle:'italic',fontSize:'13px',color:'var(--muted)'}},k.s))));
  w.appendChild(kg);
  w.appendChild(el('div',{cls:'fi5',css:{display:'flex',alignItems:'baseline',justifyContent:'space-between',marginBottom:'20px'}},el('h2',{css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'36px',letterSpacing:'-.04em'}},'The ',el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'team')),mono('Click anyone to spotlight')));
  const tg=el('div',{cls:'fi5',css:{display:'grid',gridTemplateColumns:`repeat(${Math.min(S.team.length,5)},1fr)`,gap:'12px'}});
  S.team.forEach((p,i)=>{
    const c=el('div',{cls:'card card-h',css:{padding:'20px'}},el('div',{css:{display:'flex',alignItems:'flex-start',justifyContent:'space-between',marginBottom:'16px'}},ava(p.avatar,p.tone,44),p.pending.some(t=>t.blocker)?el('span',{css:{animation:'pulse 2.5s ease-in-out infinite',color:'#E89788',fontSize:'18px'}},'⚑'):''),el('div',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'16px',letterSpacing:'-.02em',marginBottom:'2px'}},p.name),el('div',{css:{fontFamily:'var(--fb)',fontStyle:'italic',fontSize:'12px',color:'var(--muted)',marginBottom:'16px'}},p.role),el('div',{css:{display:'flex',gap:'20px',paddingTop:'14px',borderTop:'1px solid rgba(79,70,229,0.08)'}},el('div',{},el('div',{css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'28px',color:'var(--fg)',letterSpacing:'-.04em'}},String(p.pending.length)),mono('open',{marginTop:'2px'})),el('div',{},el('div',{css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'28px',color:'#7DAB8E',letterSpacing:'-.04em'}},String(p.resolved.length)),mono('closed',{marginTop:'2px'}))));
    c.onclick=()=>jumpTo(i);tg.appendChild(c);
  });
  w.appendChild(tg);return w;
}

// ── STANDUP ───────────────────────────────────────────────────
function drawStandup(){
  const person=S.team[S.idx];const w=el('div',{cls:'mw'});
  // Progress
  const segs=el('div',{css:{display:'flex',alignItems:'center',gap:'6px'}});
  S.team.forEach((_,i)=>segs.appendChild(el('div',{cls:'pseg',css:{width:`${i===S.idx?48:24}px`,background:i<=S.idx?'var(--indigo)':'rgba(79,70,229,0.15)'}})));
  segs.appendChild(mono(`${String(S.idx+1).padStart(2,'0')} / ${String(S.team.length).padStart(2,'0')}`,{marginLeft:'12px'}));
  const bb=el('button',{css:{fontFamily:'var(--fm)',fontSize:'10px',textTransform:'uppercase',letterSpacing:'.2em',color:'var(--muted)',transition:'color .2s',cursor:'pointer'}},'← Back to overview');
  bb.onmouseenter=()=>bb.style.color='var(--indigo)';bb.onmouseleave=()=>bb.style.color='var(--muted)';
  bb.onclick=()=>{stopTimer();S.view='overview';redraw()};
  w.appendChild(el('div',{cls:'fi1',css:{display:'flex',alignItems:'center',justifyContent:'space-between',marginBottom:'40px'}},segs,bb));
  // Spotlight
  w.appendChild(el('div',{cls:'fi2',css:{display:'flex',alignItems:'flex-end',gap:'32px',paddingBottom:'32px',marginBottom:'40px',borderBottom:'1px solid rgba(79,70,229,0.1)'}},
    ava(person.avatar,person.tone,108),
    el('div',{css:{flex:'1'}},mono('— Now speaking',{color:'var(--indigo)',display:'block',marginBottom:'10px'}),el('h2',{css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'clamp(40px,5vw,68px)',lineHeight:'1',letterSpacing:'-.04em',marginBottom:'8px'}},person.name),el('span',{css:{fontFamily:'var(--fb)',fontStyle:'italic',fontSize:'16px',color:'var(--muted)'}},person.role)),
    el('div',{css:{textAlign:'right'}},mono('Suggested · 3:00',{display:'block',marginBottom:'8px'}),el('div',{id:'stimer',css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'48px',letterSpacing:'-.05em',color:S.timerSecs>180?'var(--red-soft)':'var(--fg)',animation:S.timerSecs>180?'pulse 2.5s ease-in-out infinite':'none'}},fmt(S.timerSecs)))
  ));
  const grid=el('div',{cls:'sg'});const left=el('div',{css:{display:'flex',flexDirection:'column',gap:'48px'}});const right=el('div',{css:{display:'flex',flexDirection:'column',gap:'18px'}});
  // Carryover
  const myC=S.carryover.filter(i=>i.owner===person.name);
  if(myC.length>0){
    const sec=el('div',{cls:'fi3'});
    sec.appendChild(el('div',{css:{display:'flex',alignItems:'center',justifyContent:'space-between',marginBottom:'20px'}},el('h3',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'22px',display:'flex',alignItems:'center',gap:'10px'}},svgi('<path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275Z"/>',16,16,{stroke:'var(--indigo)'}),'Committed ',el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'previously')),mono(`${myC.length} items`)));
    const list=el('div',{css:{display:'flex',flexDirection:'column',gap:'8px'}});
    myC.forEach(item=>{const db=el('button',{css:{width:'28px',height:'28px',flexShrink:'0',display:'flex',alignItems:'center',justifyContent:'center',border:'1px solid rgba(79,70,229,0.3)',background:'rgba(79,70,229,0.04)',cursor:'pointer'}},svgi('<path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>',12,12,{stroke:'var(--indigo)'}));db.onclick=()=>{const u=S.carryover.filter(x=>x.id!==item.id);S.carryover=u;lss('carryover',u);redraw()};list.appendChild(el('div',{cls:'card',css:{padding:'16px 20px',display:'flex',alignItems:'center',gap:'16px',borderLeft:'2px solid var(--indigo)'}},db,el('div',{},el('div',{css:{fontSize:'14px',lineHeight:'1.6',marginBottom:'4px'}},item.text),el('span',{css:{fontFamily:'var(--fb)',fontStyle:'italic',fontSize:'12px',color:'var(--muted)'}},`from ${agelbl(item.createdAt)} — completed?`))));});
    sec.appendChild(list);left.appendChild(sec);
  }
  // Resolved
  const rs=el('div',{cls:'fi3'});rs.appendChild(el('div',{css:{display:'flex',alignItems:'center',justifyContent:'space-between',marginBottom:'20px'}},el('h3',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'22px',display:'flex',alignItems:'center',gap:'10px'}},svgi('<path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>',16,16,{stroke:'#7DAB8E'}),'Closed ',el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'yesterday')),mono(`${String(person.resolved.length).padStart(2,'0')} tickets`)));
  if(!person.resolved.length)rs.appendChild(el('div',{cls:'card',css:{padding:'20px 24px'}},el('span',{css:{fontFamily:'var(--fb)',fontStyle:'italic',color:'var(--muted)'}},'Nothing closed in the last twenty-four hours.')));
  else{const l=el('div',{css:{display:'flex',flexDirection:'column',gap:'8px'}});person.resolved.forEach(t=>{l.appendChild(el('div',{cls:'card',css:{padding:'16px 20px',display:'flex',alignItems:'flex-start',gap:'16px'}},svgi('<path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>',16,16,{stroke:'#7DAB8E'}),el('div',{css:{flex:'1'}},el('div',{css:{display:'flex',alignItems:'center',gap:'10px',marginBottom:'8px'}},el('span',{css:{fontFamily:'var(--fm)',fontSize:'12px',color:'var(--indigo)'}},t.id),pbadge(t.priority)),el('div',{css:{fontSize:'14px',lineHeight:'1.6',marginBottom:'6px'}},t.title),el('span',{css:{fontSize:'12px',color:'var(--muted)'}},el('span',{css:{color:'var(--green-soft)'}},'State:'),' ',t.root,' · ',t.closedAt))))});rs.appendChild(l);}
  left.appendChild(rs);
  // Pending
  const ps=el('div',{cls:'fi4'});ps.appendChild(el('div',{css:{display:'flex',alignItems:'center',justifyContent:'space-between',marginBottom:'20px'}},el('h3',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'22px',display:'flex',alignItems:'center',gap:'10px'}},svgi('<circle cx="12" cy="12" r="10"/>',16,16,{stroke:'var(--fg)'}),'Currently ',el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'open')),mono(`${String(person.pending.length).padStart(2,'0')} tickets`)));
  if(!person.pending.length)ps.appendChild(el('div',{cls:'card',css:{padding:'20px 24px'}},el('span',{css:{fontFamily:'var(--fb)',fontStyle:'italic',color:'var(--muted)'}},'No open tickets — capacity to take on new work.')));
  else{const l=el('div',{css:{display:'flex',flexDirection:'column',gap:'8px'}});person.pending.forEach(t=>{l.appendChild(el('div',{cls:'card',css:{padding:'16px 20px'}},el('div',{css:{display:'flex',alignItems:'flex-start',gap:'16px'}},svgi('<circle cx="12" cy="12" r="10"/>',16,16,{stroke:'#64748B'}),el('div',{css:{flex:'1'}},el('div',{css:{display:'flex',alignItems:'center',gap:'6px',flexWrap:'wrap',marginBottom:'8px'}},el('span',{css:{fontFamily:'var(--fm)',fontSize:'12px',color:'var(--indigo)'}},t.id),pbadge(t.priority),slabadge(t.sla),el('span',{cls:'pbadge',css:{background:'rgba(107,114,128,0.08)',color:'var(--muted)'}},`${t.age}d`)),el('div',{css:{fontSize:'14px',lineHeight:'1.6',marginBottom:'6px'}},t.title),el('div',{css:{display:'flex',alignItems:'center',gap:'10px',flexWrap:'wrap',fontSize:'12px',color:'var(--muted)'}},'State: ',t.state,...(t.blocker?[el('span',{css:{color:'var(--dim)'}},' · '),el('span',{css:{display:'inline-flex',alignItems:'center',gap:'4px',color:'var(--red-soft)'}},svgi('<polygon points="7.86 2 16.14 2 22 7.86 22 16.14 16.14 22 7.86 22 2 16.14 2 7.86 7.86 2"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>',10,10,{stroke:'var(--red-soft)'}),'Blocked: ',t.blocker)]:[]))))))});ps.appendChild(l);}
  left.appendChild(ps);
  // AI Chat
  const chatBox=el('div',{cls:'chat-box',id:'chatbox'});
  chatBox.appendChild(el('span',{cls:'cb-a',css:{fontStyle:'italic',color:'var(--muted)'}},'AI assistant ready. Click ✦ for smart Qs, or ask about tickets.'));
  function addMsg(role,text,ld=false){const b=el('span',{cls:role==='user'?'cb-u':'cb-a'});if(ld)b.appendChild(tdots());else b.textContent=text;chatBox.appendChild(b);chatBox.scrollTop=chatBox.scrollHeight;return b;}
  const ci=el('input',{cls:'inp',placeholder:'Ask about tickets...',css:{flex:'1',fontSize:'12px',padding:'8px 10px'}});
  const csend=el('button',{css:{background:'linear-gradient(135deg,#7C3AED,#4F46E5)',color:'#fff',padding:'8px 12px',flexShrink:'0',cursor:'pointer'}},svgi('<line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/>',12,12));
  async function doSend(){const v=ci.value.trim();if(!v)return;ci.value='';addMsg('user',v);const lb=addMsg('assistant','',true);const ctx=JSON.stringify(S.team.map(p=>({name:p.name,pending:p.pending.map(t=>`${t.id}[${t.priority}]"${t.title}" Blocker:${t.blocker||'none'}`)})));const r=await claude(`Standup AI. Answer in 2-4 sentences. Current: ${person.name}(${person.role}). Team: ${ctx}`,v);lb.textContent=r;chatBox.scrollTop=chatBox.scrollHeight;}
  csend.onclick=doSend;ci.onkeydown=e=>{if(e.key==='Enter')doSend()};
  const gqb=el('button',{cls:'btn-ai',css:{fontSize:'9px',padding:'5px 10px'}},'✦ Smart Qs');
  gqb.onclick=async()=>{gqb.disabled=true;addMsg('assistant',`Generating questions for ${person.name}...`);
    const r=await claude('Generate 4 numbered standup questions. Use ticket IDs. Specific. Format "1. Question". No preamble.',`Engineer: ${person.name}(${person.role})\nPending:\n${person.pending.map(t=>`- ${t.id}[${t.priority}]"${t.title}" ${t.state},${t.age}d,SLA:${t.sla},Blocker:${t.blocker||'none'}`).join('\n')||'None'}\nResolved:\n${person.resolved.map(t=>`- ${t.id}"${t.title}"—${t.root}`).join('\n')||'None'}`);
    addMsg('assistant',r);gqb.disabled=false;};
  right.appendChild(el('div',{cls:'ai-panel fi2',css:{padding:'16px'}},el('div',{css:{display:'flex',alignItems:'center',justifyContent:'space-between',marginBottom:'12px'}},el('div',{css:{display:'flex',alignItems:'center',gap:'8px'}},svgi('<path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275Z"/>',12,12,{stroke:'var(--purple)'}),mono('AI Assistant',{color:'var(--purple)'}),aib()),gqb),chatBox,el('div',{css:{display:'flex',gap:'8px'}},ci,csend)));
  // Static prompts
  const sqsec=el('div',{cls:'fi3'});sqsec.appendChild(el('div',{css:{display:'flex',alignItems:'center',gap:'8px',marginBottom:'10px'}},svgi('<path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275Z"/>',12,12,{stroke:'var(--indigo)'}),mono('Suggested questions',{color:'var(--indigo)'})));
  const sql=el('div',{css:{display:'flex',flexDirection:'column',gap:'5px'}});
  genpq(person).forEach(q=>{const qi=el('div',{cls:'card',css:{padding:'10px 14px',fontSize:'12px',lineHeight:'1.6',color:'var(--muted)',cursor:'pointer',transition:'all .2s'}},q);qi.onmouseenter=()=>{qi.style.color='var(--fg)';qi.style.borderColor='rgba(79,70,229,0.3)'};qi.onmouseleave=()=>{qi.style.color='var(--muted)';qi.style.borderColor=''};qi.onclick=()=>{ci.value=q;ci.focus()};sql.appendChild(qi);});
  sqsec.appendChild(sql);right.appendChild(sqsec);
  // Capture action
  const ai=el('input',{cls:'inp',placeholder:'Action item, blocker...',css:{flex:'1'}});
  const aab=el('button',{cls:'btn-p',css:{padding:'10px 14px',flexShrink:'0'}},svgi('<line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/>',14,14));
  const al=el('div',{css:{display:'flex',flexDirection:'column',gap:'4px',maxHeight:'140px',overflowY:'auto'}});
  function refAl(){al.replaceChildren();S.actions.forEach(a=>al.appendChild(el('div',{cls:'card',css:{padding:'8px 12px',fontSize:'12px',display:'flex',alignItems:'flex-start',gap:'8px'}},svgi('<rect x="3" y="3" width="18" height="18"/>',8,8,{stroke:'var(--indigo)'}),el('span',{},a.text,' ',el('span',{css:{color:'var(--dim)',fontStyle:'italic'}},'— '+a.owner)))));}
  function addAction(){const v=ai.value.trim();if(!v)return;S.actions.push({id:Date.now()+Math.random(),text:v,owner:S.team[S.idx]?.name||'Team',createdAt:Date.now()});ai.value='';refAl();}
  aab.onclick=addAction;ai.onkeydown=e=>{if(e.key==='Enter')addAction()};refAl();
  right.appendChild(el('div',{cls:'fi4'},el('div',{css:{display:'flex',alignItems:'center',gap:'8px',marginBottom:'10px'}},svgi('<path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>',12,12),mono('Capture an action')),el('div',{css:{display:'flex',gap:'8px',marginBottom:'8px'}},ai,aab),al));
  // Capture decision
  const di=el('input',{cls:'inp',placeholder:'Decision made...',css:{flex:'1'}});
  const dab=el('button',{css:{background:'linear-gradient(135deg,#7DAB8E,#5f8f72)',color:'#fff',padding:'10px 14px',flexShrink:'0',cursor:'pointer'}},svgi('<line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/>',14,14));
  const dl=el('div',{css:{display:'flex',flexDirection:'column',gap:'4px',maxHeight:'100px',overflowY:'auto'}});
  function refDl(){dl.replaceChildren();S.decisions.forEach(d=>dl.appendChild(el('div',{css:{display:'flex',alignItems:'flex-start',gap:'8px',background:'rgba(125,171,142,0.06)',border:'1px solid rgba(125,171,142,0.2)',padding:'7px 12px',fontSize:'11px'}},svgi('<polyline points="20 6 9 17 4 12"/>',8,8,{stroke:'#7DAB8E'}),d.text)));}
  function addDec(){const v=di.value.trim();if(!v)return;S.decisions.push({id:Date.now(),text:v,meetingDate:TODAY,createdAt:Date.now()});di.value='';refDl();}
  dab.onclick=addDec;di.onkeydown=e=>{if(e.key==='Enter')addDec()};refDl();
  right.appendChild(el('div',{cls:'fi5'},el('div',{css:{display:'flex',alignItems:'center',gap:'8px',marginBottom:'10px'}},svgi('<polyline points="20 6 9 17 4 12"/>',12,12,{stroke:'#7DAB8E'}),mono('Log a decision',{color:'#7DAB8E'})),el('div',{css:{display:'flex',gap:'8px',marginBottom:'8px'}},di,dab),dl));
  grid.append(left,right);w.appendChild(grid);
  // Nav
  const pb=el('button',{cls:'btn-g',css:{opacity:S.idx===0?'.3':'1',pointerEvents:S.idx===0?'none':'auto'}},svgi('<polyline points="15 18 9 12 15 6"/>',13,13),'Previous');
  const nb=el('button',{cls:'btn-p',css:{padding:'10px 24px'}},S.idx===S.team.length-1?'Finish standup':'Next person',svgi('<polyline points="9 18 15 12 9 6"/>',13,13));
  pb.onclick=()=>{if(S.idx>0){S.idx--;S.timerSecs=0;startTimer();redraw()}};
  nb.onclick=()=>{if(S.idx<S.team.length-1){S.idx++;S.timerSecs=0;startTimer();redraw()}else{stopTimer();S.view='summary';redraw()}};
  w.appendChild(el('div',{css:{marginTop:'48px',paddingTop:'28px',borderTop:'1px solid rgba(79,70,229,0.1)',display:'flex',alignItems:'center',justifyContent:'space-between'}},pb,mono(S.idx<S.team.length-1?`Up next · ${S.team[S.idx+1].name}`:'Last person'),nb));
  return w;
}

// ── SUMMARY ───────────────────────────────────────────────────
function drawSummary(){
  const t=tots(S.team);const ab=S.team.flatMap(p=>p.pending.filter(ti=>ti.blocker).map(ti=>({...ti,owner:p.name})));
  const w=el('div',{css:{maxWidth:'960px',margin:'0 auto',padding:'64px 40px'}});
  w.appendChild(el('div',{cls:'fi1',css:{marginBottom:'48px'}},mono('— Wrap-up',{color:'var(--indigo)',display:'block',marginBottom:'16px'}),el('h1',{css:{fontFamily:'var(--fd)',fontWeight:'800',fontSize:'clamp(48px,7vw,84px)',lineHeight:'1',letterSpacing:'-.04em',marginBottom:'16px'}},'Standup ',el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'complete.')),el('p',{css:{fontFamily:'var(--fb)',fontSize:'18px',color:'var(--muted)'}},el('b',{css:{fontFamily:'var(--fd)'}},[fmt(S.timerSecs)]),' elapsed · ',el('b',{css:{color:'var(--indigo)'}},[String(S.actions.length)]),' action',S.actions.length!==1?'s':'',' · ',el('b',{css:{color:'var(--indigo)'}},[String(t.blocked)]),' blocker',t.blocked!==1?'s':'')));
  const sg=el('div',{css:{display:'grid',gridTemplateColumns:'1fr 1fr',gap:'40px',marginBottom:'40px'}});
  // Actions
  const ac=el('div',{},el('h3',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'22px',letterSpacing:'-.03em',display:'flex',alignItems:'center',gap:'10px',marginBottom:'20px'}},svgi('<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/>',16,16,{stroke:'var(--indigo)'}),'Action ',el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'items')));
  if(!S.actions.length)ac.appendChild(el('div',{cls:'card',css:{padding:'18px 20px'}},el('span',{css:{fontFamily:'var(--fb)',fontStyle:'italic',color:'var(--muted)',fontSize:'14px'}},'No actions captured.')));
  else{const l=el('div',{css:{display:'flex',flexDirection:'column',gap:'8px'}});S.actions.forEach(a=>l.appendChild(el('div',{cls:'card',css:{padding:'16px 18px'}},el('div',{css:{fontSize:'14px',lineHeight:'1.6',marginBottom:'6px'}},a.text),mono('Owner · '+a.owner))));ac.appendChild(l);}
  // Blockers
  const bc=el('div',{},el('h3',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'22px',letterSpacing:'-.03em',display:'flex',alignItems:'center',gap:'10px',marginBottom:'20px'}},svgi('<polygon points="7.86 2 16.14 2 22 7.86 22 16.14 16.14 22 7.86 22 2 16.14 2 7.86 7.86 2"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>',16,16,{stroke:'var(--red-soft)'}),'Open ',el('em',{css:{fontFamily:'var(--fb)',fontWeight:'400'}},'blockers')));
  if(!ab.length)bc.appendChild(el('div',{cls:'card',css:{padding:'18px 20px'}},el('span',{css:{fontFamily:'var(--fb)',fontStyle:'italic',color:'var(--muted)',fontSize:'14px'}},'No blockers.')));
  else{const l=el('div',{css:{display:'flex',flexDirection:'column',gap:'8px'}});ab.forEach(t=>l.appendChild(el('div',{cls:'card',css:{padding:'16px 18px',borderLeft:'2px solid var(--red)'}},el('div',{css:{display:'flex',alignItems:'center',gap:'8px',marginBottom:'6px'}},el('span',{css:{fontFamily:'var(--fm)',fontSize:'11px',color:'var(--indigo)'}},t.id),mono('· '+t.owner)),el('div',{css:{fontSize:'14px',lineHeight:'1.6',marginBottom:'4px'}},t.title),el('div',{css:{fontSize:'12px',color:'var(--red-soft)'}},t.blocker))));bc.appendChild(l);}
  sg.append(ac,bc);w.appendChild(el('div',{cls:'fi2'},sg));
  let notesVal='';
  const svb=el('button',{cls:'btn-p',css:{padding:'12px 24px'}},svgi('<line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/>',13,13),'Save & reset');
  svb.onclick=()=>finishUp(notesVal);
  const bkb=el('button',{cls:'btn-g'},'Back to overview');bkb.onclick=()=>{S.view='overview';redraw()};
  w.appendChild(el('div',{cls:'fi3',css:{display:'flex',gap:'12px',marginBottom:'40px'}},svb,bkb));
  // AI MoM
  const mc=el('div',{});mc.innerHTML='<p style="font-size:13px;color:var(--muted);font-style:italic;font-family:var(--fb)">Click \"Draft MoM with AI\" to auto-generate minutes from today\'s actions, decisions, and blockers.</p>';
  const ub=el('button',{cls:'btn-g',css:{fontSize:'12px',padding:'7px 14px',display:'none'}},svgi('<polyline points="20 6 9 17 4 12"/>',11,11),'Use this draft');
  let draftTxt='';
  const mb=el('button',{cls:'btn-ai'},'Draft MoM with AI');
  mb.onclick=async()=>{mb.disabled=true;mb.replaceChildren(tdots());mc.replaceChildren(tdots());
    const r=await claude('Write meeting minutes (~120 words). Professional, past tense, plain text only.',`Standup(${TODAY}). Duration:~${fmt(S.timerSecs)}.\nTeam:${S.team.map(p=>p.name+'('+p.role+')').join(', ')}\nActions:${S.actions.map(a=>`${a.text}(${a.owner})`).join(';')||'none'}\nDecisions:${S.decisions.map(d=>d.text).join(';')||'none'}\nBlockers:${ab.map(b=>`${b.id}:${b.blocker}(${b.owner})`).join(';')||'none'}\nStats:${t.resolved} resolved,${t.pending} pending.`);
    draftTxt=r;mc.replaceChildren(el('div',{css:{fontFamily:'var(--fb)',fontSize:'13px',lineHeight:'1.75',color:'var(--muted)',background:'#F8FAFF',border:'1px solid rgba(79,70,229,0.1)',padding:'16px',whiteSpace:'pre-wrap',marginBottom:'12px'}},r));ub.style.display='inline-flex';mb.disabled=false;mb.textContent='Regenerate';};
  w.appendChild(el('div',{cls:'ai-panel fi4',css:{padding:'24px',marginBottom:'32px'}},el('div',{css:{display:'flex',alignItems:'center',justifyContent:'space-between',marginBottom:'16px'}},el('div',{css:{display:'flex',alignItems:'center',gap:'10px'}},svgi('<path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275Z"/>',15,15,{stroke:'var(--purple)'}),'AI-Drafted ',el('em',{css:{fontFamily:'var(--fb)',color:'var(--purple)'}},'Meeting Minutes'),aib()),mb),mc,ub));
  const ta=el('textarea',{cls:'inp',placeholder:"Edit the AI draft or write your own notes...",css:{minHeight:'110px',resize:'vertical',lineHeight:'1.7',fontFamily:'var(--fb)'}});
  ta.oninput=()=>notesVal=ta.value;
  ub.onclick=()=>{ta.value=draftTxt;notesVal=draftTxt;ta.scrollIntoView({behavior:'smooth',block:'center'})};
  const smb=el('button',{cls:'btn-p',css:{padding:'10px 20px'}},svgi('<path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><polyline points="17 21 17 13 7 13 7 21"/><polyline points="7 3 7 8 15 8"/>',13,13),'Save MoM & finish');
  smb.onclick=()=>finishUp(ta.value);
  w.appendChild(el('div',{cls:'fi5',css:{paddingTop:'28px',borderTop:'1px solid rgba(79,70,229,0.1)'}},el('div',{css:{display:'flex',alignItems:'center',gap:'12px',marginBottom:'12px'}},svgi('<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/>',14,14,{stroke:'var(--purple)'}),el('h3',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'17px'}},'Minutes of ',el('em',{css:{fontFamily:'var(--fb)',color:'var(--purple)',fontWeight:'400'}},'meeting')),el('span',{css:{fontFamily:'var(--fm)',fontSize:'9px',letterSpacing:'.1em',textTransform:'uppercase',padding:'3px 8px',background:'rgba(124,58,237,0.08)',color:'var(--purple)',border:'1px solid rgba(124,58,237,0.2)'}},'saved to admin')),el('p',{css:{fontSize:'12px',color:'var(--muted)',marginBottom:'12px'}},'Edit the AI draft or write your own notes.'),ta,el('div',{css:{display:'flex',alignItems:'center',gap:'12px',marginTop:'12px'}},smb,mono('or "Save & reset" above to skip'))));
  return w;
}

// ── ADMIN ─────────────────────────────────────────────────────
function drawAdmin(){
  let tab='actions';
  const ov=el('div',{cls:'admin-ov'});
  function showLogin(){
    ov.replaceChildren();
    const err=el('div',{css:{fontSize:'12px',color:'var(--red)',background:'rgba(220,38,38,0.06)',border:'1px solid rgba(220,38,38,0.15)',padding:'9px 12px',marginBottom:'16px',display:'none'}},'Incorrect credentials. Password is case-sensitive.');
    const ui=el('input',{type:'text',cls:'inp',placeholder:'Username',css:{marginBottom:'10px'}});
    const pi=el('input',{type:'password',cls:'inp',placeholder:'Password'});
    const lb=el('button',{cls:'btn-p',css:{width:'100%',padding:'11px 0',justifyContent:'center'}},'Sign in');
    const cb=el('button',{cls:'btn-g',css:{padding:'11px 18px'}},'Cancel');
    cb.onclick=()=>{S.adminOpen=false;redraw()};
    lb.onclick=()=>{if(ui.value==='admin'&&pi.value==='Admin@2025')showPanel();else{err.style.display='block';pi.value=''}};
    pi.onkeydown=e=>{if(e.key==='Enter')lb.click()};
    ov.appendChild(el('div',{css:{background:'#fff',border:'1px solid var(--cb)',boxShadow:'0 24px 64px rgba(0,0,0,0.15)',padding:'48px',width:'400px'}},
      el('div',{css:{display:'flex',alignItems:'center',gap:'12px',marginBottom:'32px'}},svgi('<rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/>',14,14,{stroke:'var(--indigo)'}),el('div',{},mono('Restricted'),el('div',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'20px',letterSpacing:'-.03em',marginTop:'2px'}},'Admin login'))),
      ui,err,pi,el('div',{css:{display:'flex',gap:'10px',marginTop:'24px'}},lb,cb),
      el('div',{css:{textAlign:'center',marginTop:'16px',fontFamily:'var(--fm)',fontSize:'10px',color:'var(--dim)'}},'admin / Admin@2025')));
  }
  function showPanel(){
    ov.replaceChildren();
    const pn=el('div',{cls:'admin-pn'});
    const logb=el('button',{css:{fontFamily:'var(--fm)',fontSize:'9px',textTransform:'uppercase',letterSpacing:'.1em',padding:'6px 12px',border:'1px solid rgba(79,70,229,0.2)',color:'var(--muted)',cursor:'pointer'}},'Logout');logb.onclick=showLogin;
    const clb=el('button',{css:{color:'var(--muted)',lineHeight:'0',cursor:'pointer'}},svgi('<line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>',18,18));clb.onclick=()=>{S.adminOpen=false;redraw()};
    pn.appendChild(el('div',{css:{padding:'24px 28px',borderBottom:'1px solid rgba(79,70,229,0.1)',flexShrink:'0'}},el('div',{css:{display:'flex',alignItems:'center',justifyContent:'space-between'}},el('div',{},el('div',{css:{fontFamily:'var(--fd)',fontWeight:'700',fontSize:'19px',letterSpacing:'-.03em'}},'Admin panel'),mono('Stand-up history',{marginTop:'4px'})),el('div',{css:{display:'flex',alignItems:'center',gap:'10px'}},logb,clb))));
    const tabs=[{k:'actions',l:'Actions',c:'var(--indigo)'},{k:'decisions',l:'Decisions',c:'var(--green-soft)'},{k:'mom',l:'MoM',c:'var(--purple)'}];
    const tb=el('div',{css:{display:'flex',borderBottom:'1px solid rgba(79,70,229,0.1)',flexShrink:'0'}});
    const body=el('div',{css:{flex:'1',overflowY:'auto',padding:'24px'}});
    function renderBody(){
      body.replaceChildren();const data=lsg(tab);
      const clearb=el('button',{css:{fontFamily:'var(--fm)',fontSize:'9px',textTransform:'uppercase',letterSpacing:'.1em',padding:'5px 12px',border:'1px solid rgba(220,38,38,0.2)',color:'var(--red)',display:'flex',alignItems:'center',gap:'6px',cursor:'pointer'}},svgi('<polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14H6L5 6"/>',9,9),'Clear');
      clearb.onclick=()=>{if(confirm(`Clear all ${tab}?`)){lss(tab,[]);renderBody()}};
      body.appendChild(el('div',{css:{display:'flex',alignItems:'center',justifyContent:'space-between',marginBottom:'14px'}},mono('All '+tab),clearb));
      if(!data.length){body.appendChild(el('div',{css:{textAlign:'center',padding:'48px',color:'var(--dim)',fontFamily:'var(--fb)',fontStyle:'italic'}},`No ${tab} saved yet.`));return}
      if(tab==='mom'){[...data].reverse().forEach((m,i)=>{const rb=el('div',{cls:'rb'});rb.appendChild(el('div',{css:{fontFamily:'var(--fb)',fontSize:'13px',lineHeight:'1.75',color:'var(--muted)',whiteSpace:'pre-wrap'}},m.notes||'No notes.'));const rh=el('div',{cls:'rh'},el('div',{css:{display:'flex',alignItems:'center',gap:'10px'}},el('span',{css:{fontFamily:'var(--fd)',fontWeight:'600',fontSize:'14px'}},m.meetingDate),el('span',{css:{fontFamily:'var(--fm)',fontSize:'9px',textTransform:'uppercase',padding:'2px 8px',background:'rgba(124,58,237,0.08)',color:'var(--purple)'}},`${m.actionCount} actions · ${m.decisionCount} decisions`)),svgi('<polyline points="6 9 12 15 18 9"/>',12,12,{stroke:'var(--muted)'}));rh.onclick=()=>{rb.classList.toggle('open');rh.querySelector('svg').style.transform=rb.classList.contains('open')?'rotate(180deg)':''};const rec=el('div',{cls:'rec'});rec.append(rh,rb);body.appendChild(rec);});}
      else{const g={};data.forEach(i=>{const d=i.meetingDate||'Unassigned';if(!g[d])g[d]=[];g[d].push(i)});Object.entries(g).sort(([a],[b])=>b.localeCompare(a)).forEach(([date,items])=>{const rb=el('div',{cls:'rb'});const il=el('div',{css:{display:'flex',flexDirection:'column',gap:'6px'}});items.forEach(item=>{il.appendChild(tab==='actions'?el('div',{css:{background:'#F8FAFF',border:'1px solid rgba(79,70,229,0.08)',padding:'10px 14px'}},el('div',{css:{fontSize:'13px',lineHeight:'1.6',marginBottom:'4px'}},item.text),mono('Owner · '+item.owner)):el('div',{css:{display:'flex',alignItems:'flex-start',gap:'10px',background:'rgba(16,185,129,0.04)',border:'1px solid rgba(16,185,129,0.15)',padding:'8px 12px',fontSize:'13px'}},svgi('<polyline points="20 6 9 17 4 12"/>',10,10,{stroke:'#10B981'}),item.text))});rb.appendChild(il);const tc=tab==='actions'?'rgba(79,70,229,0.08)':'rgba(16,185,129,0.08)';const tx=tab==='actions'?'var(--indigo)':'var(--green-soft)';const rh=el('div',{cls:'rh'},el('div',{css:{display:'flex',alignItems:'center',gap:'10px'}},el('span',{css:{fontFamily:'var(--fd)',fontWeight:'600',fontSize:'14px'}},date),el('span',{css:{fontFamily:'var(--fm)',fontSize:'9px',textTransform:'uppercase',padding:'2px 8px',background:tc,color:tx}},`${items.length} ${tab==='actions'?'items':'decisions'}`)),svgi('<polyline points="6 9 12 15 18 9"/>',12,12,{stroke:'var(--muted)'}));rh.onclick=()=>{rb.classList.toggle('open');rh.querySelector('svg').style.transform=rb.classList.contains('open')?'rotate(180deg)':''};const rec=el('div',{cls:'rec'});rec.append(rh,rb);body.appendChild(rec);});}
    }
    tabs.forEach(t=>{const tbb=el('button',{cls:'atab'+(tab===t.k?' on':''),css:{color:tab===t.k?t.c:'var(--dim)',borderBottomColor:tab===t.k?t.c:'transparent'}},t.l,el('span',{css:{background:tab===t.k?t.c+'18':'rgba(107,114,128,0.1)',color:tab===t.k?t.c:'var(--dim)',padding:'1px 6px',fontSize:'9px'}},String(lsg(t.k).length)));tbb.onclick=()=>{tab=t.k;showPanel()};tb.appendChild(tbb);});
    pn.append(tb,body);renderBody();ov.appendChild(pn);
  }
  showLogin();return ov;
}

// ── MAIN RENDER ───────────────────────────────────────────────
function drawMain(){
  const w=el('div',{css:{minHeight:'100vh'}});
  w.appendChild(drawTopbar());
  if(S.view==='overview')w.appendChild(drawOverview());
  else if(S.view==='standup')w.appendChild(drawStandup());
  else if(S.view==='summary')w.appendChild(drawSummary());
  if(S.adminOpen)w.appendChild(drawAdmin());
  w.appendChild(el('div',{css:{textAlign:'center',padding:'20px 0',fontFamily:'var(--fm)',fontSize:'10px',textTransform:'uppercase',letterSpacing:'.25em',color:'var(--dim)'}},'AI features active · '+TODAY));
  return w;
}

// ── TIMER ─────────────────────────────────────────────────────
function startTimer(){clearInterval(S.timerIv);S.timerOn=true;S.timerIv=setInterval(()=>{S.timerSecs++;const d=document.getElementById('stimer');if(d){d.textContent=fmt(S.timerSecs);d.style.color=S.timerSecs>180?'var(--red-soft)':'var(--fg)';d.style.animation=S.timerSecs>180?'pulse 2.5s ease-in-out infinite':'none'}},1000);}
function stopTimer(){clearInterval(S.timerIv);S.timerOn=false;}

// ── ACTIONS ───────────────────────────────────────────────────
function doLoad(team,mode){const t=mode==='demo'?JSON.parse(JSON.stringify(SDATA)):team;Object.assign(S,{team:t,screen:'main',view:'overview',idx:0,actions:[],decisions:[],timerSecs:0,timerOn:false,banner:mode==='demo'?'Sample data loaded — upload CSV exports for live tickets':'Live data loaded successfully'});redraw();}
function startStandup(){Object.assign(S,{idx:0,timerSecs:0,actions:[],decisions:[],view:'standup'});redraw();startTimer();}
function jumpTo(idx){Object.assign(S,{idx,timerSecs:0,view:'standup'});redraw();startTimer();}
function resetApp(){stopTimer();Object.assign(S,{screen:'landing',team:[],idx:0,actions:[],decisions:[],timerSecs:0,banner:'',pcsv:null,rcsv:null});redraw();}
function finishUp(notes){
  const sa=lsg('actions');S.actions.forEach(a=>sa.push({...a,meetingDate:TODAY}));lss('actions',sa);
  const sd=lsg('decisions');S.decisions.forEach(d=>sd.push({...d,meetingDate:TODAY}));lss('decisions',sd);
  if(notes){const moms=lsg('mom');moms.push({id:Date.now(),meetingDate:TODAY,notes,actionCount:S.actions.length,decisionCount:S.decisions.length,savedAt:Date.now()});lss('mom',moms)}
  const nc=[...S.carryover,...S.actions.map(a=>({id:a.id,text:a.text,owner:a.owner,createdAt:a.createdAt}))];S.carryover=nc;lss('carryover',nc);
  stopTimer();Object.assign(S,{actions:[],decisions:[],timerSecs:0,banner:'Standup saved! Ready for tomorrow.',view:'overview'});redraw();
}

redraw();

</script>
</body>
</html>
