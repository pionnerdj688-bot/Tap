<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<title>Control Center</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#0a0720;--card:rgba(255,255,255,.06);--line:rgba(255,255,255,.1);--tx:#eef0ff;--mute:#9a9cc4;--ac:#8b5cf6;--cy:#22d3ee;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%;margin:0}
body{background:radial-gradient(120% 60% at 80% -10%,#2a1466 0,transparent 60%),radial-gradient(100% 50% at 0 100%,#07304a 0,transparent 55%),var(--bg);color:var(--tx);font:15px/1.4 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;display:flex;flex-direction:column;overflow:hidden}
header{padding:14px 18px 6px;display:flex;justify-content:space-between;align-items:baseline}
h1{font-size:20px;margin:0;letter-spacing:.2px}
header small{color:var(--mute)}
main{flex:1;overflow-y:auto;padding:8px 14px 16px}
.pg{display:none}.pg.on{display:block}
.card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:14px;margin-bottom:12px;backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px)}
.card h2{font-size:14px;margin:0 0 10px;color:var(--mute);font-weight:600}
.na{color:var(--mute);font-size:13px}
nav{display:flex;background:rgba(10,7,32,.85);border-top:1px solid var(--line);backdrop-filter:blur(14px);padding-bottom:4px}
nav button{flex:1;background:none;border:0;color:var(--mute);padding:11px 2px;font:600 12px system-ui;border-top:2px solid transparent}
nav button.on{color:var(--tx);border-top-color:var(--cy)}
button.b{background:var(--card);border:1px solid var(--line);color:var(--tx);border-radius:14px;padding:10px 14px;font:600 14px system-ui}
button.b.on,button.b.pri{background:linear-gradient(135deg,var(--ac),#3b82f6);border-color:transparent}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.sp{justify-content:space-between}
input[type=range]{width:100%;accent-color:var(--cy)}
.cover{width:100%;aspect-ratio:1;max-height:260px;border-radius:22px;background:linear-gradient(135deg,var(--ac),#1d4ed8 60%,var(--cy));display:grid;place-items:center;font-size:64px;margin-bottom:12px}
.tt{font-size:19px;font-weight:700;margin:4px 0}
.ctl{display:flex;justify-content:center;gap:14px;align-items:center;margin:10px 0}
.ctl .b{width:52px;height:52px;padding:0;border-radius:50%;font-size:18px}
.ctl .big{width:68px;height:68px;font-size:24px}
.tr{display:flex;justify-content:space-between;align-items:center;padding:10px 4px;border-bottom:1px solid var(--line)}
.tr.cur .n{color:var(--cy)}.tr .n{flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;padding-right:8px}
.tr button{background:none;border:0;color:var(--mute);font-size:18px;padding:4px 8px}
.eq{display:flex;justify-content:space-between;height:190px;margin:6px 0}
.eq div{display:flex;flex-direction:column;align-items:center;flex:1;font-size:10px;color:var(--mute)}
.eq input{writing-mode:vertical-lr;direction:rtl;height:150px;width:26px;margin:0 0 4px}
.sw{display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--line)}
.sw input[type=checkbox]{width:44px;height:24px;accent-color:var(--cy)}
canvas{width:100%;height:240px;border-radius:16px;background:rgba(0,0,0,.3);display:block}
select,input[type=search]{background:var(--card);border:1px solid var(--line);color:var(--tx);border-radius:12px;padding:10px;font:inherit;width:100%}
.dots{display:flex;gap:10px}.dots i{width:34px;height:34px;border-radius:50%;border:2px solid transparent}
.dots i.on{border-color:#fff}
@media(prefers-reduced-motion:no-preference){button{transition:background .2s}}
</style>
</head>
<body>
<header><h1>Control Center</h1><small id="clock"></small></header>
<main>
<section class="pg on" id="p-home">
<div class="card"><h2>Lecture en cours</h2><div class="tt" id="hTitle">Aucun morceau</div><div class="row sp"><span class="na" id="hSub">Ajoute des fichiers dans Lecteur</span><button class="b pri" id="hPlay">Lecture</button></div></div>
<div class="card"><h2>Profils</h2><div class="row" id="profs"></div><p class="na">Un profil règle l’égaliseur, les effets et la couleur.</p></div>
</section>

<section class="pg" id="p-play">
<div class="cover" id="cover">♪</div>
<div class="tt" id="pTitle">Aucun morceau</div>
<input type="range" id="seek" min="0" max="1000" value="0"><div class="row sp na"><span id="cur">0:00</span><span id="dur">0:00</span></div>
<div class="ctl"><button class="b" id="shuf">⇄</button><button class="b" id="prev">⏮</button><button class="b pri big" id="play">▶</button><button class="b" id="next">⏭</button><button class="b" id="rep">↻</button></div>
<div class="row"><span class="na">Volume</span><input type="range" id="vol" min="0" max="1" step=".01" style="flex:1"></div>
<div class="row" style="margin-top:8px"><button class="b" id="bk">−10 s</button><button class="b" id="fw">+10 s</button><select id="spd" style="flex:1"><option value="0.5">Vitesse 0,5×</option><option value="0.75">Vitesse 0,75×</option><option value="1">Vitesse 1×</option><option value="1.25">Vitesse 1,25×</option><option value="1.5">Vitesse 1,5×</option><option value="2">Vitesse 2×</option></select></div>
<div class="row" style="margin:10px 0"><label class="b" style="flex:1;text-align:center">Ajouter des fichiers audio<input type="file" id="files" accept="audio/*" multiple hidden></label>
<select id="timer" style="width:auto"><option value="0">Minuteur</option><option value="15">15 min</option><option value="30">30 min</option><option value="60">60 min</option></select></div>
<input type="search" id="q" placeholder="Rechercher dans la file"><div class="row" style="margin-top:8px"><button class="b" id="fvOnly">Favoris</button><button class="b" id="srt">Trier A–Z</button><button class="b" id="hisB">Historique</button><button class="b" id="clr">Vider</button></div><div class="card" id="hist" style="display:none;margin-top:10px"></div>
<div class="card" style="margin-top:12px;padding:6px 10px"><div id="list"><p class="na">La file est vide. Les fichiers restent sur ton téléphone et ne sont pas envoyés.</p></div></div>
</section>

<section class="pg" id="p-eq">
<div class="card"><h2>Égaliseur 10 bandes</h2><select id="pre"></select><canvas id="curve" width="600" height="120" style="height:90px;margin:10px 0"></canvas><div class="row"><span class="na" style="width:90px">Graves</span><input type="range" id="tb" min="-12" max="12" step=".5" style="flex:1"></div><div class="row"><span class="na" style="width:90px">Médiums</span><input type="range" id="tm" min="-12" max="12" step=".5" style="flex:1"></div><div class="row"><span class="na" style="width:90px">Aigus</span><input type="range" id="tt" min="-12" max="12" step=".5" style="flex:1"></div><div class="eq" id="eq"></div>
<div class="row"><span class="na" style="width:90px">Préampli</span><input type="range" id="preamp" min="-12" max="12" step=".5" style="flex:1"></div>
<div class="row"><span class="na" style="width:90px">Balance</span><input type="range" id="bal" min="-1" max="1" step=".05" style="flex:1"></div>
<button class="b" id="eqReset" style="margin-top:10px">Réinitialiser</button><div class="row" style="margin-top:10px"><input type="search" id="cn" placeholder="Nom de ton préréglage" style="flex:1;width:auto"><button class="b" id="cs">Sauver</button></div></div>
</section>

<section class="pg" id="p-fx">
<div class="card"><h2>Effets audio</h2>
<div class="sw"><span>Bass Boost</span><input type="range" id="bass" min="0" max="12" step=".5" style="width:50%"></div>
<div class="sw"><span>Loudness</span><input type="checkbox" id="loud"></div>
<div class="sw"><span>Élargissement stéréo</span><input type="range" id="width" min="0" max="2" step=".05" style="width:50%"></div>
<div class="sw"><span>Mono</span><input type="checkbox" id="mono"></div>
<div class="sw"><span>Réverbération</span><input type="range" id="rev" min="0" max="1" step=".05" style="width:50%"></div>
<div class="sw"><span>Compresseur</span><input type="checkbox" id="comp"></div>
<div class="sw"><span>Limiteur</span><input type="checkbox" id="lim"></div>
<div class="sw"><span>Mode nuit</span><input type="checkbox" id="night"></div>
<div class="sw"><span>Virtual Surround</span><input type="checkbox" id="surr"></div>
<div class="sw"><span>Écho</span><input type="range" id="echo" min="0" max="1" step=".05" style="width:50%"></div>
<div class="sw"><span>Aigus (clarté)</span><input type="range" id="treb" min="0" max="10" step=".5" style="width:50%"></div>
<div class="sw"><span>Voix (présence)</span><input type="range" id="voice" min="0" max="8" step=".5" style="width:50%"></div>
<div class="sw"><span>Fondu au démarrage</span><input type="checkbox" id="fade"></div>
<p class="na">Le crossfade entre deux morceaux n’est pas encore disponible.</p></div>
</section>

<section class="pg" id="p-viz">
<div class="row" id="vmodes" style="margin-bottom:10px"></div>
<canvas id="cv" width="700" height="480"></canvas>
<p class="na" id="vnote">Lance un morceau : la visualisation lit le son réellement diffusé.</p>
<div class="card"><div class="sw"><span>Sensibilité</span><input type="range" id="vsen" min=".5" max="2.5" step=".1" style="width:50%"></div><div class="sw"><span>Lissage</span><input type="range" id="vsm" min="0" max=".95" step=".05" style="width:50%"></div><div class="sw"><span>Couleurs arc-en-ciel</span><input type="checkbox" id="vrb"></div><div class="row sp" style="margin-top:10px"><button class="b" id="vfs">Plein écran</button><span class="na" id="vdb"></span></div></div>
</section>

<section class="pg" id="p-set">
<div class="card"><h2>Couleur d’accentuation</h2><div class="dots" id="dots"></div></div>
<div class="card"><h2>Profil actuel</h2><div class="row"><select id="saveSel" style="flex:1"></select><button class="b" id="saveProf">Enregistrer</button></div><p class="na">Enregistre l’égaliseur, les effets et la couleur dans le profil choisi.</p></div>
<div class="card"><h2>Apparence</h2><div class="sw"><span>Transparence des cartes</span><input type="range" id="gl" min=".02" max=".3" step=".01" style="width:50%"></div><div class="sw"><span>Taille du texte</span><input type="range" id="fs" min="13" max="19" step="1" style="width:50%"></div><div class="row" style="margin-top:10px"><label class="b" style="flex:1;text-align:center">Fond personnalisé<input type="file" id="bgf" accept="image/*" hidden></label><button class="b" id="bgx">Retirer</button></div><p class="na">Le fond personnalisé n’est gardé que jusqu’à la fermeture de l’app.</p></div>
<div class="card"><h2>Comportement</h2><div class="sw"><span id="wlt">Garder l’écran allumé</span><input type="checkbox" id="wl"></div></div>
<div class="card"><h2>Sauvegarde</h2><textarea id="bk2" rows="4" style="width:100%;background:var(--card);color:var(--tx);border:1px solid var(--line);border-radius:12px;padding:8px"></textarea><div class="row" style="margin-top:8px"><button class="b" id="exp">Exporter</button><button class="b" id="imp">Importer</button></div><p class="na">Exporter remplit la zone avec tes réglages. Colle un export puis touche Importer pour les restaurer.</p></div>
<div class="card"><h2>À propos</h2><p class="na">Les réglages et ta bibliothèque sont gardés sur cet appareil. Pas encore disponibles : RGB, macros, paroles, listes de lecture, import YouTube ou Spotify.</p><button class="b" id="wipe">Réinitialiser l’application</button></div>
</section>
</main>
<nav id="nav"></nav>

<script>
const $=s=>document.querySelector(s),$$=s=>[...document.querySelectorAll(s)];
const BANDS=[31,62,125,250,500,1000,2000,4000,8000,16000];
const PRE={Flat:[0,0,0,0,0,0,0,0,0,0],'Bass Boost':[7,6,5,3,1,0,0,0,0,0],'Deep Bass':[9,8,6,2,0,0,0,0,0,0],Rock:[5,4,2,-1,-2,-1,2,4,5,5],Pop:[-1,1,3,4,3,0,-1,-1,1,2],Jazz:[3,2,1,2,-2,-2,0,1,2,3],Classical:[4,3,2,1,-1,-1,0,2,3,4],Electronic:[5,4,1,0,-2,2,1,3,5,5],Vocal:[-3,-2,-1,2,4,4,3,1,0,-1],Gaming:[3,2,0,-1,0,2,4,4,3,2],Cinema:[6,4,2,0,-1,0,2,3,4,4]};
const DEF={eq:Array(10).fill(0),pre:0,bal:0,bass:0,loud:false,width:1,mono:false,rev:0,comp:false,lim:false,night:false,ac:'#8b5cf6',vol:1,rep:0,shuf:false,fav:[],spd:1,surr:false,echo:0,treb:0,voice:0,fade:false,vsen:1,vsm:.8,vrb:false,gl:.06,fs:15,hist:[],custom:{},profs:{
Gaming:{eq:PRE.Gaming,bass:3,width:1.4,comp:true,ac:'#22d3ee'},Music:{eq:PRE.Pop,bass:2,loud:true,rev:.1,ac:'#8b5cf6'},Cinema:{eq:PRE.Cinema,bass:4,width:1.6,rev:.2,ac:'#3b82f6'},Work:{eq:PRE.Vocal,night:true,comp:true,ac:'#34d399'}}};
let S;try{S=Object.assign({},DEF,JSON.parse(localStorage.getItem('aio')||'{}'))}catch(e){S={...DEF}}
const save=()=>{try{localStorage.setItem('aio',JSON.stringify(S))}catch(e){}};
const audio=new Audio();audio.preload='metadata';
let ctx,N={},tracks=[],idx=-1,tm,fo=false;

function init(){if(ctx)return;ctx=new (window.AudioContext||window.webkitAudioContext)();
const src=ctx.createMediaElementSource(audio);
N.pre=ctx.createGain();
N.f=BANDS.map((f,i)=>{const b=ctx.createBiquadFilter();b.type=i==0?'lowshelf':i==9?'highshelf':'peaking';b.frequency.value=f;b.Q.value=1.1;return b});
N.bass=ctx.createBiquadFilter();N.bass.type='lowshelf';N.bass.frequency.value=100;
N.ll=ctx.createBiquadFilter();N.ll.type='lowshelf';N.ll.frequency.value=80;
N.lh=ctx.createBiquadFilter();N.lh.type='highshelf';N.lh.frequency.value=8000;
N.nt=ctx.createBiquadFilter();N.nt.type='lowshelf';N.nt.frequency.value=120;N.tr=ctx.createBiquadFilter();N.tr.type='highshelf';N.tr.frequency.value=6000;N.vo=ctx.createBiquadFilter();N.vo.type='peaking';N.vo.frequency.value=2500;N.vo.Q.value=1;
const sp=ctx.createChannelSplitter(2),mg=ctx.createChannelMerger(2);
const g=v=>{const x=ctx.createGain();x.gain.value=v;return x};
const mid=g(.5),sL=g(.5),sR=g(-.5),sg=g(1),sn=g(-1);N.side=sg;
sp.connect(mid,0);sp.connect(mid,1);sp.connect(sL,0);sp.connect(sR,1);sL.connect(sg);sR.connect(sg);sg.connect(sn);
mid.connect(mg,0,0);sg.connect(mg,0,0);mid.connect(mg,0,1);sn.connect(mg,0,1);
N.comp=ctx.createDynamicsCompressor();N.lim=ctx.createDynamicsCompressor();
const len=ctx.sampleRate*2,ir=ctx.createBuffer(2,len,ctx.sampleRate);
for(let c=0;c<2;c++){const d=ir.getChannelData(c);for(let i=0;i<len;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/len,3)}
N.conv=ctx.createConvolver();N.conv.buffer=ir;N.dry=ctx.createGain();N.wet=ctx.createGain();
N.dl=ctx.createDelay(1);N.dl.delayTime.value=.32;N.fb=ctx.createGain();N.fb.gain.value=.4;N.ew=ctx.createGain();N.pan=ctx.createStereoPanner();N.out=ctx.createGain();N.an=ctx.createAnalyser();N.an.fftSize=2048;N.an.smoothingTimeConstant=.8;
let p=src;for(const n of [N.pre,...N.f,N.bass,N.ll,N.lh,N.nt,N.tr,N.vo]){p.connect(n);p=n}
p.connect(sp);mg.connect(N.comp);N.comp.connect(N.lim);
N.lim.connect(N.dry);N.lim.connect(N.conv);N.lim.connect(N.dl);N.dl.connect(N.fb);N.fb.connect(N.dl);N.dl.connect(N.ew);N.ew.connect(N.pan);N.conv.connect(N.wet);N.dry.connect(N.pan);N.wet.connect(N.pan);
N.pan.connect(N.out);N.out.connect(N.an);N.an.connect(ctx.destination);apply()}

function apply(){audio.volume=S.vol;audio.defaultPlaybackRate=audio.playbackRate=S.spd;if(!ctx)return;const t=ctx.currentTime;
N.pre.gain.value=Math.pow(10,S.pre/20);N.f.forEach((b,i)=>b.gain.value=S.eq[i]);
N.bass.gain.value=S.bass;N.ll.gain.value=S.loud?6:0;N.lh.gain.value=S.loud?4:0;N.nt.gain.value=S.night?-5:0;
N.side.gain.value=S.mono?0:(S.surr?Math.max(S.width,1.8):S.width);
const c=N.comp;if(S.comp||S.night){c.threshold.value=S.night?-42:-28;c.ratio.value=S.night?10:4;c.knee.value=12}else{c.threshold.value=0;c.ratio.value=1}
const l=N.lim;if(S.lim){l.threshold.value=-2;l.ratio.value=20;l.attack.value=.001;l.knee.value=0}else{l.threshold.value=0;l.ratio.value=1}
const rv=Math.min(1,S.rev+(S.surr?.15:0));N.wet.gain.value=rv;N.dry.gain.value=1-rv*.4;N.ew.gain.value=S.echo;N.tr.gain.value=S.treb;N.vo.gain.value=S.voice;N.pan.pan.value=S.bal}

const fmt=s=>isFinite(s)?Math.floor(s/60)+':'+String(Math.floor(s%60)).padStart(2,'0'):'0:00';
function load(i,go=true){if(i<0||i>=tracks.length)return;idx=i;audio.src=tracks[i].url;const n=tracks[i].name;
['hTitle','pTitle'].forEach(k=>$('#'+k).textContent=n);$('#hSub').textContent='Fichier local';
if('mediaSession'in navigator){navigator.mediaSession.metadata=new MediaMetadata({title:n,artist:'Control Center'})}
if(go){init();ctx.resume();audio.play().catch(()=>{});N.out.gain.cancelScheduledValues(0);N.out.gain.setValueAtTime(S.fade?0:1,ctx.currentTime);if(S.fade)N.out.gain.linearRampToValueAtTime(1,ctx.currentTime+1.5);hist()}render()}
function nextI(d){if(!tracks.length)return -1;if(S.shuf&&d>0)return Math.floor(Math.random()*tracks.length);return (idx+d+tracks.length)%tracks.length}
function toggle(){if(idx<0){if(tracks.length)load(0);else go('play');return}init();ctx.resume();audio.paused?audio.play():audio.pause()}
$('#files').onchange=async e=>{const fl=[...e.target.files];e.target.value='';if(navigator.storage&&navigator.storage.persist)navigator.storage.persist();for(const f of fl){const name=f.name.replace(/\.[^.]+$/,'');const id=await dbAdd(name,f);tracks.push({name,url:URL.createObjectURL(f),id})}
const first=idx<0;render();if(first&&tracks.length)load(0,false);e.target.value=''};
audio.onplay=audio.onpause=()=>{const t=audio.paused?'▶':'⏸';$('#play').textContent=t;$('#hPlay').textContent=audio.paused?'Lecture':'Pause'};
audio.ontimeupdate=()=>{$('#cur').textContent=fmt(audio.currentTime);$('#dur').textContent=fmt(audio.duration);if(audio.duration)$('#seek').value=audio.currentTime/audio.duration*1000};
audio.onended=()=>{if(S.rep==2)return load(idx);const n=nextI(1);if(n===0&&!S.shuf&&S.rep==0&&idx===tracks.length-1)return;load(n)};
audio.onerror=()=>{$('#vnote').textContent='Ce fichier ne peut pas être lu sur cet appareil.'};
$('#seek').oninput=e=>{if(audio.duration)audio.currentTime=e.target.value/1000*audio.duration};
$('#play').onclick=$('#hPlay').onclick=toggle;
$('#next').onclick=()=>load(nextI(1));$('#prev').onclick=()=>audio.currentTime>3?audio.currentTime=0:load(nextI(-1));
$('#shuf').onclick=()=>{S.shuf=!S.shuf;save();ui()};$('#rep').onclick=()=>{S.rep=(S.rep+1)%3;save();ui()};
$('#vol').oninput=e=>{S.vol=+e.target.value;apply();save()};
$('#timer').onchange=e=>{clearTimeout(tm);const m=+e.target.value;if(m)tm=setTimeout(()=>audio.pause(),m*60000)};
if('mediaSession'in navigator){const m=navigator.mediaSession;m.setActionHandler('play',toggle);m.setActionHandler('pause',toggle);m.setActionHandler('nexttrack',()=>load(nextI(1)));m.setActionHandler('previoustrack',()=>load(nextI(-1)))}
$('#q').oninput=render;
function render(){const q=$('#q').value.toLowerCase(),L=$('#list');if(!tracks.length){L.innerHTML='<p class="na">La file est vide. Les fichiers restent sur ton téléphone et ne sont pas envoyés.</p>';return}
L.innerHTML='';tracks.forEach((t,i)=>{if(q&&!t.name.toLowerCase().includes(q))return;if(fo&&!S.fav.includes(t.name))return;const d=document.createElement('div');d.className='tr'+(i==idx?' cur':'');
d.innerHTML='<span class="n"></span><button>'+(S.fav.includes(t.name)?'★':'☆')+'</button><button>✕</button>';d.firstChild.textContent=t.name;
d.firstChild.onclick=()=>load(i);d.lastChild.onclick=()=>{if(i==idx){audio.pause();audio.removeAttribute('src');idx=-1}else if(i<idx)idx--;dbDel(t.id);URL.revokeObjectURL(t.url);tracks.splice(i,1);render()};d.children[1].onclick=()=>{const k=S.fav.indexOf(t.name);k<0?S.fav.push(t.name):S.fav.splice(k,1);save();render()};L.appendChild(d)})}
function ui(){$('#shuf').classList.toggle('on',S.shuf);$('#rep').classList.toggle('on',S.rep>0);$('#rep').textContent=S.rep==2?'↻1':'↻';
$('#vol').value=S.vol;document.documentElement.style.setProperty('--ac',S.ac);document.documentElement.style.setProperty('--card','rgba(255,255,255,'+S.gl+')');document.body.style.fontSize=S.fs+'px';$('#spd').value=S.spd;for(const k of ['gl','fs','vsen','vsm','echo','treb','voice'])$('#'+k).value=S[k];for(const k of ['surr','fade','vrb'])$('#'+k).checked=S[k];const av=(a,b)=>S.eq.slice(a,b).reduce((x,y)=>x+y,0)/(b-a);$('#tb').value=av(0,3);$('#tm').value=av(3,7);$('#tt').value=av(7,10);curve();
S.eq.forEach((v,i)=>{$('#e'+i).value=v});$('#preamp').value=S.pre;$('#bal').value=S.bal;
for(const k of ['bass','width','rev'])$('#'+k).value=S[k];for(const k of ['loud','mono','comp','lim','night'])$('#'+k).checked=S[k];
$$('#dots i').forEach(d=>d.classList.toggle('on',d.dataset.c==S.ac))}

const eqEl=$('#eq');BANDS.forEach((f,i)=>{const d=document.createElement('div');d.innerHTML='<input type="range" id="e'+i+'" min="-12" max="12" step=".5"><span>'+(f>=1000?f/1000+'k':f)+'</span>';eqEl.appendChild(d);
d.firstChild.oninput=e=>{S.eq[i]=+e.target.value;$('#pre').value='';apply();curve();save()}});
function fillPre(){$('#pre').innerHTML='<option value="">Custom</option>'+Object.keys({...PRE,...S.custom}).map(k=>'<option>'+k+'</option>').join('')}fillPre();
$('#pre').onchange=e=>{const P={...PRE,...S.custom}[e.target.value];if(P){S.eq=[...P];apply();save();ui()}};
$('#eqReset').onclick=()=>{S.eq=Array(10).fill(0);S.pre=0;S.bal=0;apply();save();ui()};
$('#preamp').oninput=e=>{S.pre=+e.target.value;apply();save()};$('#bal').oninput=e=>{S.bal=+e.target.value;apply();save()};
for(const k of ['bass','width','rev'])$('#'+k).oninput=e=>{S[k]=+e.target.value;apply();save()};
for(const k of ['loud','mono','comp','lim','night'])$('#'+k).onchange=e=>{S[k]=e.target.checked;apply();save()};

const COL=['#8b5cf6','#22d3ee','#3b82f6','#f472b6','#34d399','#fbbf24'];
$('#dots').innerHTML=COL.map(c=>'<i data-c="'+c+'" style="background:'+c+'"></i>').join('');
$$('#dots i').forEach(d=>d.onclick=()=>{S.ac=d.dataset.c;save();ui()});
function profBtns(){$('#profs').innerHTML='';$('#saveSel').innerHTML='';Object.keys(S.profs).forEach(k=>{const b=document.createElement('button');b.className='b';b.textContent=k;
b.onclick=()=>{const p=S.profs[k];Object.assign(S,{eq:Array(10).fill(0),pre:0,bass:0,loud:false,width:1,mono:false,rev:0,comp:false,lim:false,night:false,surr:false,echo:0,treb:0,voice:0},JSON.parse(JSON.stringify(p)));apply();save();ui();$$('#profs .b').forEach(x=>x.classList.toggle('on',x==b))};
$('#profs').appendChild(b);$('#saveSel').insertAdjacentHTML('beforeend','<option>'+k+'</option>')})}
$('#saveProf').onclick=()=>{const k=$('#saveSel').value,{eq,bass,loud,width,mono,rev,comp,lim,night,ac,pre,surr,echo,treb,voice}=S;S.profs[k]={eq:[...eq],bass,loud,width,mono,rev,comp,lim,night,ac,pre,surr,echo,treb,voice};save();$('#saveProf').textContent='Enregistré';setTimeout(()=>$('#saveProf').textContent='Enregistrer',1200)};
$('#wipe').onclick=()=>{try{localStorage.removeItem('aio')}catch(e){}S=JSON.parse(JSON.stringify(DEF));apply();ui();profBtns()};

const MODES=['Spectre','Cercle','Onde','Oscillo','Basses','Miroir'];let vm=0;
$('#vmodes').innerHTML=MODES.map((m,i)=>'<button class="b'+(i?'':' on')+'">'+m+'</button>').join('');
$$('#vmodes .b').forEach((b,i)=>b.onclick=()=>{vm=i;$$('#vmodes .b').forEach(x=>x.classList.toggle('on',x==b))});
const cv=$('#cv'),g2=cv.getContext('2d');
function draw(){requestAnimationFrame(draw);if(!$('#p-viz').classList.contains('on'))return;const W=cv.width,H=cv.height;g2.clearRect(0,0,W,H);
if(!ctx||audio.paused){g2.fillStyle='#9a9cc4';g2.font='24px system-ui';g2.textAlign='center';g2.fillText('En attente de son',W/2,H/2);return}
const a=N.an,F=new Uint8Array(a.frequencyBinCount),T=new Uint8Array(a.fftSize);a.smoothingTimeConstant=S.vsm;a.getByteFrequencyData(F);a.getByteTimeDomainData(T);for(let i=0;i<F.length;i++)F[i]=Math.min(255,F[i]*S.vsen);let pk=0;for(let i=0;i<T.length;i++)pk=Math.max(pk,Math.abs(T[i]-128));$('#vdb').textContent='Niveau '+(pk?(20*Math.log10(pk/128)).toFixed(0):'-∞')+' dB';
const gr=g2.createLinearGradient(0,H,0,0);if(S.vrb){['#ef4444','#f59e0b','#34d399','#22d3ee','#8b5cf6'].forEach((c,i)=>gr.addColorStop(i/4,c))}else{gr.addColorStop(0,S.ac);gr.addColorStop(1,'#22d3ee')}g2.fillStyle=g2.strokeStyle=gr;g2.lineWidth=3;
if(vm==5){const n=40,w=W/n;for(let i=0;i<n;i++){const v=F[Math.floor(i/n*F.length*.5)]/255*H*.45;g2.beginPath();g2.roundRect(i*w+2,H/2-v,w-4,v*2+2,5);g2.fill()}}else if(vm==0||vm==4){const n=vm?24:48,m=vm?Math.floor(F.length*.04):Math.floor(F.length*.6),w=W/n;for(let i=0;i<n;i++){const v=F[Math.floor(i/n*m)]/255*H*.95;g2.beginPath();g2.roundRect(i*w+2,H-v,w-4,v,5);g2.fill()}}
else if(vm==1){const n=72,r=H*.22;g2.translate(W/2,H/2);for(let i=0;i<n;i++){const v=F[Math.floor(i/n*F.length*.5)]/255*H*.28;g2.rotate(Math.PI*2/n);g2.fillRect(-2,-r-v,4,v+3)}g2.setTransform(1,0,0,1,0,0)}
else{g2.beginPath();for(let i=0;i<T.length;i+=4){const x=i/T.length*W,y=T[i]/255*H;i?g2.lineTo(x,y):g2.moveTo(x,y)}
if(vm==2){g2.lineTo(W,H);g2.lineTo(0,H);g2.globalAlpha=.5;g2.fill();g2.globalAlpha=1}else g2.stroke()}}
draw();

function curve(){const c=$('#curve'),x=c.getContext('2d'),W=c.width,H=c.height,n=120;x.clearRect(0,0,W,H);x.strokeStyle='rgba(255,255,255,.18)';x.lineWidth=1;x.beginPath();x.moveTo(0,H/2);x.lineTo(W,H/2);x.stroke();x.strokeStyle=S.ac;x.lineWidth=3;x.beginPath();for(let i=0;i<n;i++){const b=i/(n-1)*9,lo=Math.floor(b),hi=Math.min(9,lo+1),v=S.eq[lo]+(S.eq[hi]-S.eq[lo])*(b-lo),y=H/2-v/12*(H/2-6);i?x.lineTo(i/(n-1)*W,y):x.moveTo(0,y)}x.stroke()}
const dbp=new Promise(r=>{try{const q=indexedDB.open('aio',1);q.onupgradeneeded=()=>q.result.createObjectStore('t',{keyPath:'id',autoIncrement:true});q.onsuccess=()=>r(q.result);q.onerror=()=>r(null)}catch(e){r(null)}});
async function dbAdd(name,blob){const d=await dbp;if(!d)return null;return new Promise(r=>{try{const q=d.transaction('t','readwrite').objectStore('t').add({name,blob});q.onsuccess=()=>r(q.result);q.onerror=()=>r(null)}catch(e){r(null)}})}
async function dbDel(id){const d=await dbp;if(d&&id!=null)try{d.transaction('t','readwrite').objectStore('t').delete(id)}catch(e){}}
async function dbAll(){const d=await dbp;if(!d)return[];return new Promise(r=>{try{const q=d.transaction('t').objectStore('t').getAll();q.onsuccess=()=>r(q.result);q.onerror=()=>r([])}catch(e){r([])}})}
function hist(){const n=tracks[idx].name;S.hist=[n,...S.hist.filter(h=>h!=n)].slice(0,15);save()}
$('#bk').onclick=()=>{audio.currentTime=Math.max(0,audio.currentTime-10)};$('#fw').onclick=()=>{audio.currentTime=Math.min(audio.duration||0,audio.currentTime+10)};
$('#spd').onchange=e=>{S.spd=+e.target.value;apply();save()};
$('#fvOnly').onclick=e=>{fo=!fo;e.target.classList.toggle('on',fo);render()};
$('#srt').onclick=()=>{const c=tracks[idx];tracks.sort((a,b)=>a.name.localeCompare(b.name,'fr'));idx=tracks.indexOf(c);render()};
$('#clr').onclick=()=>{audio.pause();audio.removeAttribute('src');tracks.forEach(t=>dbDel(t.id));tracks=[];idx=-1;$('#pTitle').textContent=$('#hTitle').textContent='Aucun morceau';render()};
$('#hisB').onclick=()=>{const h=$('#hist');const open=h.style.display=='none';h.style.display=open?'block':'none';if(!open)return;h.innerHTML='<h2>Récemment écoutés</h2>';S.hist.forEach(x=>{const d=document.createElement('div');d.className='tr';d.textContent=x;h.appendChild(d)});if(!S.hist.length)h.insertAdjacentHTML('beforeend','<p class="na">Aucun historique.</p>')};
[['tb',0,3],['tm',3,7],['tt',7,10]].forEach(([id,a,b])=>$('#'+id).oninput=e=>{for(let i=a;i<b;i++)S.eq[i]=+e.target.value;for(let i=0;i<10;i++)$('#e'+i).value=S.eq[i];$('#pre').value='';apply();curve();save()});
$('#cs').onclick=()=>{const n=$('#cn').value.trim();if(!n)return;S.custom[n]=[...S.eq];save();fillPre();$('#pre').value=n;$('#cn').value=''};
for(const k of ['gl','fs','vsen','vsm','echo','treb','voice'])$('#'+k).oninput=e=>{S[k]=+e.target.value;if(k=='gl'||k=='fs')ui();else apply();save()};
for(const k of ['surr','fade','vrb'])$('#'+k).onchange=e=>{S[k]=e.target.checked;apply();save()};
$('#vfs').onclick=()=>{const c=$('#cv');try{const r=c.requestFullscreen?c.requestFullscreen():null;if(r&&r.catch)r.catch(()=>{$('#vnote').textContent='Le plein écran n’est pas autorisé ici.'})}catch(e){}};
$('#bgf').onchange=e=>{const f=e.target.files[0];if(f){document.body.style.backgroundImage='linear-gradient(rgba(10,7,32,.7),rgba(10,7,32,.7)),url('+URL.createObjectURL(f)+')';document.body.style.backgroundSize='cover'}};
$('#bgx').onclick=()=>{document.body.style.backgroundImage='';document.body.style.backgroundSize=''};
let wlk;$('#wl').onchange=async e=>{try{if(e.target.checked)wlk=await navigator.wakeLock.request('screen');else if(wlk){await wlk.release();wlk=null}}catch(err){e.target.checked=false;$('#wlt').textContent='Écran allumé (indisponible ici)'}};
$('#exp').onclick=()=>{$('#bk2').value=JSON.stringify(S)};
$('#imp').onclick=()=>{try{const o=JSON.parse($('#bk2').value);S=Object.assign(JSON.parse(JSON.stringify(DEF)),o);save();apply();ui();profBtns();fillPre()}catch(e){$('#bk2').value='Export invalide. Colle le texte complet exporté.'}};
const TABS=[['home','Accueil'],['play','Lecteur'],['eq','Égaliseur'],['fx','Effets'],['viz','Visuel'],['set','Réglages']];
$('#nav').innerHTML=TABS.map(t=>'<button data-p="'+t[0]+'">'+t[1]+'</button>').join('');
function go(p){$$('.pg').forEach(x=>x.classList.toggle('on',x.id=='p-'+p));$$('#nav button').forEach(b=>b.classList.toggle('on',b.dataset.p==p))}
$$('#nav button').forEach(b=>b.onclick=()=>go(b.dataset.p));
setInterval(()=>$('#clock').textContent=new Date().toLocaleTimeString('fr-FR',{hour:'2-digit',minute:'2-digit'}),1000);
profBtns();ui();go('home');
dbAll().then(a=>{a.forEach(r=>tracks.push({name:r.name,url:URL.createObjectURL(r.blob),id:r.id}));if(tracks.length&&idx<0)load(0,false);render()});
</script>
</body>
</html>
