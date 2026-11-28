<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>X32 PREVIEW</title>
<style>
:root{--amb:#ffaa00;--cyn:#00d2ff;--red:#ff2738;--grn:#1fe066;--mag:#ff2ebd;--mono:monospace}
*{box-sizing:border-box;user-select:none;-webkit-user-select:none}
html,body{margin:0;height:100%;overflow:hidden;background:#131519;color:#e8ecf2;font-family:system-ui,sans-serif}
.app{display:flex;flex-direction:column;height:100vh;background:linear-gradient(180deg,#1d2027,#111318)}
.bar{height:46px;background:linear-gradient(180deg,#2b303b,#181b21);border-bottom:2px solid #050608;display:flex;align-items:center;justify-content:space-between;padding:0 8px;gap:5px}
.sub{height:34px;background:#161920;border-bottom:1px solid #07080a;display:flex;align-items:center;justify-content:space-between;padding:0 8px;gap:4px;overflow-x:auto}
.bdg{background:#111318;border:1px solid #495163;border-radius:4px;padding:3px 7px;font-weight:900;font-size:12px}.bdg b{color:var(--amb)}
.row{display:flex;gap:3px;align-items:center}
.btn{background:linear-gradient(180deg,#3c4250,#21252e);border:1px solid #0b0d10;color:#c2cadb;font-size:10px;font-weight:800;border-radius:4px;padding:5px 8px;cursor:pointer;white-space:nowrap}
.btn.c{background:linear-gradient(180deg,#3ae1ff,#0089ad);color:#02141a}.btn.a{background:linear-gradient(180deg,#ffd147,#d48800);color:#1f1200}
.btn.r{background:linear-gradient(180deg,#ff5967,#b80f20);color:#fff}.btn.g{background:linear-gradient(180deg,#3df27f,#129e45);color:#031a0b}.btn.m{background:linear-gradient(180deg,#ff63d2,#b01083);color:#fff}
.main{flex:1;display:flex;overflow:hidden}.sec{display:none;width:100%;height:100%}.sec.on{display:flex}
.mix{display:flex;width:100%;height:100%;padding:5px;gap:5px;background:#0b0d10}
.bank{flex:1;display:grid;grid-template-columns:repeat(8,1fr);gap:4px;min-width:0}.mstr{width:84px;min-width:74px;border-left:2px solid #000;padding-left:5px;display:flex}
.strip{background:linear-gradient(180deg,#2a2f39,#171a20);border:1px solid #383f4d;border-radius:5px;display:flex;flex-direction:column;align-items:center;padding:4px 3px;gap:4px;min-width:0}
.strip.sel{border-color:var(--cyn)}.strip.sof{border-color:#822b6a}.strip.ms{width:100%;background:linear-gradient(180deg,#302429,#1e171a);border-color:#6b3643}
.lcd{width:100%;height:40px;border-radius:4px;border:2px solid #090b0e;display:flex;flex-direction:column;justify-content:space-between;padding:2px 3px;cursor:pointer;overflow:hidden}
.lcd-n{font-size:10px;font-weight:900;text-align:center;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.lcd-d{font-size:8px;font-family:var(--mono);text-align:center;font-weight:800}
.sc-0{background:#16181c;color:#5c6473}.sc-1{background:#cc1f2d;color:#fff}.sc-2{background:#1cb052;color:#fff}.sc-3{background:#e3b200;color:#111}
.sc-4{background:#1c70eb;color:#fff}.sc-5{background:#c423a3;color:#fff}.sc-6{background:#10b8db;color:#04161a}.sc-7{background:#e1e7f0;color:#111}
.fmz{flex:1;width:100%;display:flex;justify-content:center;gap:4px;min-height:100px}
.mtr{width:7px;background:#07080a;border:1px solid #2c313d;border-radius:2px;padding:1px;display:flex;flex-direction:column-reverse;gap:2px}
.seg{flex:1;border-radius:1px;background:#181c22}.seg.g{background:var(--grn)}.seg.y{background:#ffd000}.seg.r{background:var(--red)}
.ft{flex:1;max-width:44px;position:relative;display:flex;justify-content:center;touch-action:none;cursor:ns-resize}
.slot{width:5px;height:calc(100% - 22px);margin-top:11px;background:#040507;border:1px solid #2b313d;position:relative}
.cap{position:absolute;left:50%;transform:translate(-50%,50%);width:26px;height:34px;border-radius:4px;background:linear-gradient(180deg,#8e96a6,#2f343d 48%,#1c1f25 50%,#5d6573);border:1px solid #000;pointer-events:none;display:flex;align-items:center;justify-content:center}
.cap::after{content:'';width:84%;height:2px;background:#fff}.strip.ms .cap{background:linear-gradient(180deg,#cf3c49,#470c11 50%,#992530)}
.chv,.fxv{width:100%;height:100%;padding:8px;display:flex;flex-direction:column;gap:6px;overflow:hidden}
.tft{flex:1;background:#080a0e;border:4px solid #292e39;border-radius:8px;display:flex;flex-direction:column;overflow:hidden}
.cbox{flex:1;min-height:140px;background:#06090d}.cbox canvas{width:100%;height:100%;display:block;touch-action:none}
.deck{background:#171a21;border-top:2px solid #2b313e;padding:6px;display:flex;justify-content:space-around;gap:6px}
.ku{display:flex;flex-direction:column;align-items:center;width:72px}.kl{font-size:9px;color:#9aa3b5;font-weight:800}.kv{font-size:10px;font-family:var(--mono);color:var(--amb);font-weight:800}
.kd{width:42px;height:42px;position:relative;touch-action:none;cursor:ns-resize}.kd svg{width:100%;height:100%}
.kcap{position:absolute;inset:6px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#52596b,#1c1f26);border:1px solid #000;pointer-events:none}
.kcap::after{content:'';position:absolute;top:3px;left:50%;width:2px;height:7px;background:#fff;transform:translateX(-50%)}
.fxbay{display:grid;grid-template-columns:repeat(4,1fr);gap:5px;background:#080a0d;padding:6px;border-radius:6px}
.fxc{background:#1f242d;border:1px solid #353c4a;border-radius:4px;padding:6px;cursor:pointer}.fxc.sel{border-color:var(--amb)}
.rackwrap{flex:1;display:flex;align-items:center;justify-content:center;overflow:auto;background:#0a0c10;border:2px solid #2c323f;border-radius:8px;padding:10px}
.rack{width:100%;max-width:880px;min-height:210px;border-radius:6px;border:2px solid #000;display:flex;overflow:hidden}
.ear{width:22px;background:#252932;display:flex;flex-direction:column;justify-content:space-between;align-items:center;padding:10px 0}.scr{width:10px;height:10px;border-radius:50%;background:#6b7385}
.rbody{flex:1;padding:12px;display:flex;flex-direction:column;justify-content:space-between;gap:8px;min-width:0}
.sk-rev{background:linear-gradient(180deg,#323c4a,#161c26)}.sk-del{background:linear-gradient(180deg,#1b2a2b,#101b1c)}.sk-cmp{background:linear-gradient(180deg,#4b4942,#24231f)}.sk-geq{background:linear-gradient(180deg,#20232a,#121418)}
.vu{width:170px;height:95px;background:linear-gradient(180deg,#ffe7a3,#d49c3b);border:3px solid #16181c;border-radius:5px}
.lednum{background:#06090b;border:2px solid #2d3440;padding:6px 12px;font-family:var(--mono);color:#ff4757;font-size:18px;font-weight:900;border-radius:4px}
.geq{display:grid;grid-template-columns:repeat(31,minmax(18px,1fr));gap:2px;min-width:600px;height:135px;background:#0a0c10;padding:5px;border-radius:4px}
.gc{display:flex;flex-direction:column;align-items:center;height:100%}.gt{flex:1;width:100%;position:relative;display:flex;justify-content:center;cursor:ns-resize;touch-action:none}
.gs{width:4px;height:100%;background:#030405;border:1px solid #272d38;position:relative}.gk{position:absolute;left:50%;transform:translate(-50%,50%);width:13px;height:8px;background:#8a93a6;border:1px solid #000;pointer-events:none}
.gf{font-size:7px;font-family:var(--mono);color:#8c96aa;writing-mode:vertical-rl;transform:rotate(180deg);height:20px}
.mod{position:fixed;inset:0;background:rgba(0,0,0,.78);display:none;align-items:center;justify-content:center;z-index:99}.mod.on{display:flex}
.mcard{background:#1c2028;border:1px solid #3c4454;border-radius:8px;width:90%;max-width:340px;padding:14px;display:flex;flex-direction:column;gap:8px}
select,input{background:#0b0d11;color:var(--amb);border:1px solid #444d5e;border-radius:4px;padding:4px 8px;font-family:var(--mono);font-size:11px}
</style>
</head>
<body>
<div class="app">
<header class="bar">
  <div class="bdg">X<b>32</b></div>
  <div class="row" id="nav"><button class="btn c" data-v="mixer" onclick="go('mixer')">MIXER</button><button class="btn" data-v="eq" onclick="go('eq')">CH / EQ</button><button class="btn" data-v="fx" onclick="go('fx')">FX RACK</button></div>
  <div class="row"><button class="btn" id="clrS" onclick="clrSolo()">CLR</button><button class="btn" id="playBtn" onclick="togPlay()">▶ PLAY</button></div>
</header>
<div class="sub">
  <div class="row" id="layers"><button class="btn a" data-l="ch1" onclick="setL('ch1')">CH 1-8</button><button class="btn" data-l="ch9" onclick="setL('ch9')">CH 9-16</button><button class="btn" data-l="bus1" onclick="setL('bus1')">BUS 1-8</button><button class="btn" data-l="dca" onclick="setL('dca')">DCA</button></div>
  <button class="btn" id="sofBtn" onclick="S.sof=!S.sof;this.classList.toggle('m',S.sof);renderMix()">SOF: BUS 1</button>
</div>
<main class="main">
  <section class="sec on" id="v-mixer"><div class="mix"><div class="bank" id="bank"></div><div class="mstr" id="mstr"></div></div></section>
  <section class="sec" id="v-eq"><div class="chv">
    <div class="row" style="justify-content:space-between"><span id="eqPill" style="padding:4px 10px;border-radius:4px;font-weight:900;font-family:var(--mono)"></span>
      <div class="row"><button class="btn" id="bEq" onclick="cur().eqOn=!cur().eqOn;syncA();renderEQV()">EQ</button><button class="btn" id="bHp" onclick="cur().hp=!cur().hp;syncA();renderEQV()">LCUT</button><button class="btn" onclick="togM(S.sel)">MUTE</button><button class="btn" onclick="togS(S.sel)">SOLO</button></div>
    </div>
    <div class="tft"><div class="cbox"><canvas id="eqC"></canvas></div><div class="deck" id="eqDeck"></div></div>
  </div></section>
  <section class="sec" id="v-fx"><div class="fxv">
    <div class="fxbay" id="fxBay"></div>
    <div class="row" style="justify-content:space-between"><select id="fxSel" onchange="chgFX(this.value)"></select><button class="btn g" id="fxByp" onclick="S.fx[S.selFx].byp=!S.fx[S.selFx].byp;syncA();renderFX()">ACTIVE</button></div>
    <div class="rackwrap" id="rackWrap"></div>
  </div></section>
</main>
</div>
<div class="mod" id="scrMod"><div class="mcard"><b>EDIT LCD</b><input id="edN" maxlength="10"><div style="display:grid;grid-template-columns:repeat(4,1fr);gap:4px" id="edC"></div><button class="btn c" onclick="saveScr()">OK</button></div></div>
<script>
const COLS=[['OFF','#16181c','#555'],['RD','#cc1f2d','#fff'],['GN','#1cb052','#fff'],['YE','#e3b200','#111'],['BL','#1c70eb','#fff'],['MG','#c423a3','#fff'],['CY','#10b8db','#04161a'],['WH','#e1e7f0','#111']];
const GF=['20','25','31','40','50','63','80','100','125','160','200','250','315','400','500','630','800','1k','1.2k','1.6k','2k','2.5k','3.1k','4k','5k','6.3k','8k','10k','12k','16k','20k'];
const FXS=[{id:'hall',n:'Hall Reverb',sk:'sk-rev',p:[['pre','PRE',0,200,24,'ms'],['dec','DECAY',.2,5,2.4,'s'],['size','SIZE',2,100,65,'m']]},{id:'delay',n:'Stereo Delay',sk:'sk-del',p:[['time','TIME',10,2000,254,'ms'],['fb','FEEDBACK',0,95,38,'%']]},{id:'geq',n:'Dual 31-Bd GEQ',sk:'sk-geq',p:[]},{id:'leisure',n:'Leisure Comp',sk:'sk-cmp',p:[['red','REDUCT',0,100,48,''],['gain','GAIN',0,100,54,'']]}];
const PR=[['Kick',1,.78],['Snare',3,.75],['HiHat',3,.65],['Tom1',3,.68],['Tom2',3,.68],['Floor',3,.70],['OH L',6,.65],['OH R',6,.65],['Bass',4,.76],['GtrL',2,.71],['GtrR',2,.71],['KeysL',5,.70],['KeysR',5,.70],['Vox1',7,.78],['Vox2',7,.74],['Vox3',7,.72]];
const f2db=f=>f<=.0005?-Infinity:f>=.5?f*40-30:f>=.25?f*80-50:f>=.0625?f*160-70:f*480-90;
const f2lin=f=>{let d=f2db(f);return isFinite(d)?Math.pow(10,d/20):0},fmtDb=f=>{let d=f2db(f);return isFinite(d)?(d>=0?'+':'')+d.toFixed(1)+'dB':'-∞'};
const n2h=n=>20*Math.pow(1000,n),h2n=h=>Math.log(Math.max(20,Math.min(20000,h))/20)/Math.log(1000);
const S={st:{},L:{ch1:[],ch9:[],bus1:[],dca:[]},curL:'ch1',sel:'ch01',view:'mixer',eqB:0,sof:0,fx:[],selFx:0,play:0,edId:null,edCol:7};
const cur=()=>S.st[S.sel];
function mk(id,num,n,c,t,fad=.75){return{id,num,n,c,t,fad,mute:0,solo:0,pan:0,hp:t==='ch',eqOn:1,eq:[{f:100,g:0,q:1.4,col:'#ff4757'},{f:450,g:0,q:1.6,col:'#ffcc00'},{f:2400,g:0,q:1.6,col:'#1fe066'},{f:8500,g:0,q:1.2,col:'#00d2ff'}],s0:0,mtr:0,hit:0,ph:Math.random()*9};}
for(let i=1;i<=16;i++){let p=('0'+i).slice(-2),id='ch'+p;S.st[id]=mk(id,'Ch'+p,PR[i-1][0],PR[i-1][1],'ch',PR[i-1][2]);S.L[i<=8?'ch1':'ch9'].push(id);}
for(let i=1;i<=8;i++){let id='bus0'+i;S.st[id]=mk(id,'B'+i,'Mon '+i,6,'bus');S.L.bus1.push(id);}
for(let i=1;i<=8;i++){let id='dca'+i;S.st[id]=mk(id,'D'+i,'DCA '+i,7,'dca');S.L.dca.push(id);}
S.st.main=mk('main','LR','MAIN LR',1,'main');
FXS.forEach((d,i)=>{let par={};d.p.forEach(p=>par[p[0]]=p[3]);S.fx.push({slot:i+1,tid:d.id,byp:0,par,geq:Array(31).fill(0)});});

let ac=null,mG=null,dly=null,dFb=null,ach={},sq=null,st=0;
function initA(){
  if(ac)return;ac=new(window.AudioContext||window.webkitAudioContext)();
  mG=ac.createGain();mG.connect(ac.destination);dly=ac.createDelay(2);dFb=ac.createGain();dly.connect(dFb);dFb.connect(dly);dly.connect(mG);
  ['ch01','ch02','ch03','ch09','ch12','ch14'].forEach(id=>{
    let hp=ac.createBiquadFilter();hp.type='highpass';let eq=[0,1,2,3].map(i=>{let f=ac.createBiquadFilter();f.type=i===0?'lowshelf':i===3?'highshelf':'peaking';return f;});
    let g=ac.createGain(),sg=ac.createGain();sg.gain.value=.35;hp.connect(eq[0]);eq[0].connect(eq[1]);eq[1].connect(eq[2]);eq[2].connect(eq[3]);eq[3].connect(g);g.connect(mG);g.connect(sg);sg.connect(dly);
    ach[id]={in:hp,hp,eq,g};
  });syncA();
}
function syncA(){
  if(!ac)return;let t=ac.currentTime,m=S.st.main,any=Object.values(S.st).some(s=>s.solo);
  mG.gain.setTargetAtTime(m.mute?0:f2lin(m.fad)*.55,t,.02);
  let fx2=S.fx[1];dly.delayTime.setTargetAtTime(fx2.par.time/1000,t,.03);dFb.gain.setTargetAtTime(fx2.byp?0:fx2.par.fb/100,t,.03);
  Object.entries(ach).forEach(([id,n])=>{let s=S.st[id],on=!s.mute&&(!any||s.solo);n.g.gain.setTargetAtTime(on?f2lin(s.fad):0,t,.02);n.hp.frequency.setTargetAtTime(s.hp?80:10,t,.02);s.eq.forEach((b,i)=>{n.eq[i].frequency.setTargetAtTime(b.f,t,.02);n.eq[i].Q.setTargetAtTime(b.q,t,.02);n.eq[i].gain.setTargetAtTime(s.eqOn?b.g:0,t,.02);});});
}
function hit(k){
  let t=ac.currentTime+.01,s=k%16;
  if(s===0||s===3||s===8||s===10){let o=ac.createOscillator(),g=ac.createGain();o.frequency.setValueAtTime(135,t);o.frequency.exponentialRampToValueAtTime(42,t+.09);g.gain.setValueAtTime(1,t);g.gain.exponentialRampToValueAtTime(.001,t+.26);o.connect(g);g.connect(ach.ch01.in);o.start(t);o.stop(t+.28);S.st.ch01.hit=.95;}
  if(s===4||s===12){let b=ac.createBuffer(1,ac.sampleRate*.15,ac.sampleRate),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;let n=ac.createBufferSource();n.buffer=b;let g=ac.createGain();g.gain.setValueAtTime(.6,t);g.gain.exponentialRampToValueAtTime(.001,t+.14);n.connect(g);g.connect(ach.ch02.in);n.start(t);S.st.ch02.hit=.9;}
  if(s%2===0){let b=ac.createBuffer(1,ac.sampleRate*.04,ac.sampleRate),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;let n=ac.createBufferSource();n.buffer=b;let hp=ac.createBiquadFilter();hp.type='highpass';hp.frequency.value=7e3;let g=ac.createGain();g.gain.setValueAtTime(.22,t);g.gain.exponentialRampToValueAtTime(.001,t+.04);n.connect(hp);hp.connect(g);g.connect(ach.ch03.in);n.start(t);S.st.ch03.hit=.6;}
  let bn=[55,0,55,0,65.4,0,73.4,0,55,0,82.4,0,73.4,65.4,55,0][s];if(bn){let o=ac.createOscillator(),g=ac.createGain();o.type='sawtooth';o.frequency.setValueAtTime(bn,t);g.gain.setValueAtTime(.35,t);g.gain.exponentialRampToValueAtTime(.001,t+.2);o.connect(g);g.connect(ach.ch09.in);o.start(t);o.stop(t+.22);S.st.ch09.hit=.85;}
  if(s===0||s===8){(s===0?[220,261.6,329.6]:[196,246.9,293.6]).forEach(f=>{let o=ac.createOscillator(),g=ac.createGain();o.type='triangle';o.frequency.setValueAtTime(f,t);g.gain.setValueAtTime(.14,t);g.gain.exponentialRampToValueAtTime(.001,t+.8);o.connect(g);g.connect(ach.ch12.in);o.start(t);o.stop(t+.85);});S.st.ch12.hit=.7;}
  let ln=[440,0,523.2,0,587.3,0,659.2,0,0,587.3,523.2,0,440,0,392,0][s];if(ln){let o=ac.createOscillator(),g=ac.createGain();o.type='sawtooth';o.frequency.setValueAtTime(ln,t);g.gain.setValueAtTime(.25,t);g.gain.exponentialRampToValueAtTime(.001,t+.2);o.connect(g);g.connect(ach.ch14.in);o.start(t);o.stop(t+.22);S.st.ch14.hit=.8;}
}
function togPlay(){initA();if(ac.state==='suspended')ac.resume();let b=document.getElementById('playBtn');S.play=!S.play;if(S.play){syncA();b.className='btn g';b.textContent='❚❚ PAUSE';hit(st++);sq=setInterval(()=>hit(st++),127);}else{clearInterval(sq);b.className='btn';b.textContent='▶ PLAY';}}

function sHTML(s,ms){let sof=S.sof&&!ms&&s.t==='ch',v=sof?s.s0:s.fad;return `<div class="strip ${S.sel===s.id?'sel':''} ${ms?'ms':''} ${sof?'sof':''}"><button class="btn ${S.sel===s.id?'c':''}" style="width:100%" onclick="S.sel='${s.id}';renderMix()">SEL</button><div class="row" style="width:100%"><button class="btn ${s.solo?'a':''}" style="flex:1" onclick="togS('${s.id}')">S</button><button class="btn ${s.mute?'r':''}" style="flex:1" onclick="togM('${s.id}')">M</button></div><div class="lcd sc-${s.c}" onclick="openScr('${s.id}')"><div class="lcd-n">${s.n}</div><div class="lcd-d" id="db-${s.id}">${fmtDb(v)}</div></div><div class="fmz"><div class="mtr" id="m-${s.id}">${'<div class="seg"></div>'.repeat(10)}</div><div class="ft" data-id="${s.id}" ondblclick="setF('${s.id}',.75)"><div class="slot"><div class="cap" id="cap-${s.id}" style="bottom:${v*100}%"></div></div></div></div></div>`;}
function renderMix(){document.getElementById('bank').innerHTML=S.L[S.curL].map(id=>sHTML(S.st[id],0)).join('');document.getElementById('mstr').innerHTML=sHTML(S.st.main,1);document.querySelectorAll('.ft').forEach(el=>{let id=el.dataset.id,dr=0,u=y=>{let r=el.getBoundingClientRect();setF(id,Math.max(0,Math.min(1,1-(y-r.top-12)/(r.height-24))));};el.onpointerdown=e=>{e.preventDefault();dr=1;el.setPointerCapture(e.pointerId);u(e.clientY);};el.onpointermove=e=>{if(dr)u(e.clientY);};el.onpointerup=()=>dr=0;});}
function setF(id,v){let s=S.st[id];if(S.sof&&id!=='main'&&s.t==='ch')s.s0=v;else s.fad=v;let c=document.getElementById('cap-'+id),d=document.getElementById('db-'+id);if(c)c.style.bottom=(v*100)+'%';if(d)d.textContent=fmtDb(v);syncA();}
function togM(id){S.st[id].mute^=1;syncA();renderMix();if(S.view==='eq')renderEQV();}
function togS(id){S.st[id].solo^=1;document.getElementById('clrS').classList.toggle('a',Object.values(S.st).some(x=>x.solo));syncA();renderMix();if(S.view==='eq')renderEQV();}
function clrSolo(){Object.values(S.st).forEach(x=>x.solo=0);document.getElementById('clrS').classList.remove('a');syncA();renderMix();}
function setL(l){S.curL=l;document.querySelectorAll('#layers .btn').forEach(b=>b.classList.toggle('a',b.dataset.l===l));renderMix();}
function go(v){S.view=v;document.querySelectorAll('#nav .btn').forEach(b=>b.classList.toggle('c',b.dataset.v===v));document.querySelectorAll('.sec').forEach(x=>x.classList.remove('on'));document.getElementById('v-'+v).classList.add('on');if(v==='eq')renderEQV();if(v==='fx')renderFX();}

function mkK(d,i,col='#ffaa00'){let n=(d.v-d.mn)/(d.mx-d.mn);return`<div class="ku"><div class="kl">${d.l}</div><div class="kd" data-k="${i}"><svg viewBox="0 0 60 60"><circle cx="30" cy="30" r="24" fill="none" stroke="#0c0e12" stroke-width="4" stroke-dasharray="115 200" transform="rotate(135 30 30)"/><circle class="ka" cx="30" cy="30" r="24" fill="none" stroke="${col}" stroke-width="4" stroke-dasharray="${n*115} 200" transform="rotate(135 30 30)"/></svg><div class="kcap" style="transform:rotate(${-135+n*270}deg)"></div></div><div class="kv">${d.f(d.v)}</div></div>`;}
function bindK(root,defs,cb){root.querySelectorAll('.kd').forEach((el,i)=>{let d=defs[i],sy=0,sv=0,dr=0;el.onpointerdown=e=>{e.preventDefault();dr=1;sy=e.clientY;sv=d.v;el.setPointerCapture(e.pointerId);};el.onpointermove=e=>{if(!dr)return;let nv=Math.max(d.mn,Math.min(d.mx,sv+((sy-e.clientY)/110)*(d.mx-d.mn)));d.v=nv;let n=(nv-d.mn)/(d.mx-d.mn);el.querySelector('.kcap').style.transform=`rotate(${-135+n*270}deg)`;el.querySelector('.ka').setAttribute('stroke-dasharray',`${n*115} 200`);el.parentElement.querySelector('.kv').textContent=d.f(nv);cb(i,nv);};el.onpointerup=()=>dr=0;});}
function renderEQV(){let s=cur(),p=document.getElementById('eqPill');p.className='sc-'+s.c;p.textContent=s.num+' '+s.n;document.getElementById('bEq').className='btn '+(s.eqOn?'c':'');document.getElementById('bHp').className='btn '+(s.hp?'c':'');let b=s.eq[S.eqB],defs=[{l:'GAIN',mn:-15,mx:15,v:b.g,f:v=>v.toFixed(1)+'dB'},{l:'FREQ',mn:0,mx:1,v:h2n(b.f),f:v=>Math.round(n2h(v))+'Hz'},{l:'Q',mn:.3,mx:10,v:b.q,f:v=>v.toFixed(1)}];let dk=document.getElementById('eqDeck');dk.innerHTML=defs.map((d,i)=>mkK(d,i)).join('');bindK(dk,defs,(i,v)=>{if(i===0)b.g=v;if(i===1)b.f=n2h(v);if(i===2)b.q=v;syncA();drawEQ();});requestAnimationFrame(drawEQ);}
function drawEQ(){let c=document.getElementById('eqC');if(!c||S.view!=='eq')return;let r=c.parentElement.getBoundingClientRect(),w=r.width,h=r.height;c.width=w;c.height=h;let x=c.getContext('2d'),s=cur();x.clearRect(0,0,w,h);x.strokeStyle='#2f415c';x.beginPath();x.moveTo(0,h/2);x.lineTo(w,h/2);x.stroke();let ev=hz=>{let g=0;if(s.hp&&hz<110)g-=18*Math.log2(80/Math.max(15,hz));if(s.eqOn)s.eq.forEach(b=>{let o=Math.log2(hz/b.f);g+=b.g*Math.exp(-(o*o)/((1/b.q)**2*.6));});return Math.max(-18,Math.min(18,g));};x.beginPath();for(let px=0;px<=w;px+=4){let py=h/2-(ev(n2h(px/w))/15)*(h/2-14);px?x.lineTo(px,py):x.moveTo(px,py);}x.strokeStyle=s.eqOn?'#00d2ff':'#666';x.lineWidth=2.5;x.stroke();s.eq.forEach((b,i)=>{let bx=h2n(b.f)*w,by=h/2-(b.g/15)*(h/2-14);x.beginPath();x.arc(bx,by,S.eqB===i?9:7,0,7);x.fillStyle=b.col;x.fill();x.strokeStyle=S.eqB===i?'#fff':'#000';x.lineWidth=2;x.stroke();});}
(()=>{let c=document.getElementById('eqC'),di=-1;c.onpointerdown=e=>{let r=c.getBoundingClientRect(),px=e.clientX-r.left,py=e.clientY-r.top;di=-1;cur().eq.forEach((b,i)=>{if(Math.hypot(px-h2n(b.f)*r.width,py-(r.height/2-(b.g/15)*(r.height/2-14)))<26)di=i;});if(di>-1){S.eqB=di;c.setPointerCapture(e.pointerId);renderEQV();}};c.onpointermove=e=>{if(di<0)return;let r=c.getBoundingClientRect(),b=cur().eq[di];b.f=n2h(Math.max(0,Math.min(1,(e.clientX-r.left)/r.width)));b.g=Math.max(-15,Math.min(15,(.5-(e.clientY-r.top)/r.height)*30));syncA();drawEQ();};c.onpointerup=()=>di=-1;})();

function renderFX(){
  document.getElementById('fxBay').innerHTML=S.fx.map((f,i)=>`<div class="fxc ${S.selFx===i?'sel':''}" onclick="S.selFx=${i};renderFX()"><b style="font-size:10px;color:var(--cyn)">FX${f.slot}</b><div style="font-size:11px;font-weight:800">${FXS.find(x=>x.id===f.tid).n}</div></div>`).join('');
  let fx=S.fx[S.selFx],d=FXS.find(x=>x.id===fx.tid);document.getElementById('fxSel').innerHTML=FXS.map(x=>`<option value="${x.id}" ${x.id===fx.tid?'selected':''}>${x.n}</option>`).join('');
  let bp=document.getElementById('fxByp');bp.textContent=fx.byp?'BYPASSED':'ACTIVE';bp.className='btn '+(fx.byp?'r':'g');
  let body='';
  if(fx.tid==='geq'){body=`<div class="row" style="justify-content:space-between"><b>31-BAND GEQ</b><button class="btn" onclick="S.fx[S.selFx].geq.fill(0);renderFX()">FLAT</button></div><div style="overflow-x:auto"><div class="geq">${GF.map((fr,i)=>`<div class="gc"><div class="gt" data-gi="${i}"><div class="gs"><div class="gk" id="gk-${i}" style="bottom:${((fx.geq[i]+15)/30)*100}%"></div></div></div><div class="gf">${fr}</div></div>`).join('')}</div></div>`;}
  else{let defs=d.p.map(p=>({l:p[1],mn:p[2],mx:p[3],v:fx.par[p[0]],f:v=>(p[3]<=10?v.toFixed(1):Math.round(v))+p[5]}));let ex=fx.tid==='leisure'?`<canvas class="vu" id="vuC" width="170" height="95"></canvas>`:fx.tid==='delay'?`<div class="row" style="flex-direction:column"><div class="lednum" id="dlyL">${Math.round(fx.par.time)}ms</div><button class="btn c" onclick="tapD()">TAP</button></div>`:`<div class="lednum">${fx.par.dec.toFixed(1)}s</div>`;body=`<b>${d.n.toUpperCase()}</b><div class="row" style="justify-content:space-around">${ex}<div class="row" id="fxK">${defs.map((k,i)=>mkK(k,i,'#2ee6c5')).join('')}</div></div>`;}
  document.getElementById('rackWrap').innerHTML=`<div class="rack ${d.sk}"><div class="ear"><div class="scr"></div><div class="scr"></div></div><div class="rbody">${body}</div><div class="ear"><div class="scr"></div><div class="scr"></div></div></div>`;
  if(fx.tid==='geq')document.querySelectorAll('.gt').forEach(el=>{let i=+el.dataset.gi,dr=0,u=y=>{let r=el.getBoundingClientRect(),n=Math.max(0,Math.min(1,1-(y-r.top)/r.height));fx.geq[i]=n*30-15;document.getElementById('gk-'+i).style.bottom=(n*100)+'%';};el.onpointerdown=e=>{dr=1;el.setPointerCapture(e.pointerId);u(e.clientY);};el.onpointermove=e=>{if(dr)u(e.clientY);};el.onpointerup=()=>dr=0;});
  else{let defs=d.p.map(p=>({l:p[1],mn:p[2],mx:p[3],v:fx.par[p[0]],f:v=>(p[3]<=10?v.toFixed(1):Math.round(v))+p[5]}));bindK(document.getElementById('fxK'),defs,(i,v)=>{fx.par[d.p[i][0]]=v;syncA();if(fx.tid==='delay'&&i===0)document.getElementById('dlyL').textContent=Math.round(v)+'ms';});}
}
function chgFX(id){let fx=S.fx[S.selFx],d=FXS.find(x=>x.id===id);fx.tid=id;fx.par={};d.p.forEach(p=>fx.par[p[0]]=p[3]);syncA();renderFX();}
let taps=[];function tapD(){let n=performance.now();taps=taps.filter(t=>n-t<2e3);taps.push(n);if(taps.length>1){S.fx[S.selFx].par.time=Math.max(40,Math.min(2000,Math.round((taps[taps.length-1]-taps[0])/(taps.length-1))));syncA();renderFX();}}
function drawVU(gr){let c=document.getElementById('vuC');if(!c)return;let x=c.getContext('2d'),w=c.width,h=c.height;x.clearRect(0,0,w,h);x.strokeStyle='#332510';x.lineWidth=2;x.beginPath();x.arc(w/2,h+12,76,3.9,5.5);x.stroke();let ang=3.95+Math.max(0,Math.min(1,.72-gr*.55))*1.5;x.strokeStyle='#14100a';x.lineWidth=2.5;x.beginPath();x.moveTo(w/2,h+12);x.lineTo(w/2+Math.cos(ang)*80,h+12+Math.sin(ang)*80);x.stroke();}
function openScr(id){S.edId=id;S.edCol=S.st[id].c;document.getElementById('edN').value=S.st[id].n;document.getElementById('edC').innerHTML=COLS.map((c,i)=>`<div onclick="S.edCol=${i};openScr('${id}')" style="height:24px;background:${c[1]};color:${c[2]};display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:900;border:2px solid ${S.edCol===i?'#fff':'transparent'}">${c[0]}</div>`).join('');document.getElementById('scrMod').classList.add('on');}
function saveScr(){let s=S.st[S.edId];s.n=document.getElementById('edN').value||s.num;s.c=S.edCol;document.getElementById('scrMod').classList.remove('on');renderMix();}
function loop(now){
  let t=now*.001,me=0;
  Object.values(S.st).forEach(s=>{if(s.t==='ch'){let r=S.play?(s.hit*=.86):(.25+.4*Math.abs(Math.sin(t*3+s.ph))),o=s.mute?0:r*Math.pow(s.fad,1.2);s.mtr=s.mtr*.65+o*.35;me+=o*.16;}else if(s.t==='bus')s.mtr=s.mute?0:Math.min(1,me*.4*s.fad);});
  S.st.main.mtr=S.st.main.mute?0:Math.min(.98,me*Math.pow(S.st.main.fad,1.2));
  if(S.view==='mixer')[...S.L[S.curL],'main'].forEach(id=>{let el=document.getElementById('m-'+id);if(!el)return;let n=Math.round(S.st[id].mtr*10);for(let k=0;k<10;k++)el.children[k].className='seg'+(k<n?(k>=8?' r':k>=6?' y':' g'):'');});
  if(S.view==='fx'&&S.fx[S.selFx].tid==='leisure')drawVU(S.st.main.mtr*.8);
  requestAnimationFrame(loop);
}
renderMix();requestAnimationFrame(loop);
</script>
</body>
</html>
