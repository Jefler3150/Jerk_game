[jerk-card-game.html.html](https://github.com/user-attachments/files/36944849/jerk-card-game.html.html)[Uploading jerk-card-gam<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>JERK! card game</title>
<meta name="claude:search" content="JERK! is a trick-taking card game you play against computer opponents. Bid your tricks, follow suit, and use the Big Jerk and Little Jerk to keep or give away tricks.">
<style>
:root{box-sizing:border-box;--bg:#1d1b22;--fg:#fff;--line:#4a4654;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.4 "Arial Narrow",Arial,sans-serif}
main{max-width:720px;margin:auto;padding:12px}
h1{margin:0;font:900 2rem "Arial Black",sans-serif}
.row{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:12px 0}
table{width:100%;border-collapse:collapse}td,th{border-bottom:1px solid var(--line);padding:4px;text-align:left}
button,select{font:inherit;padding:8px 14px;border-radius:6px;border:0;background:#ffe92e;color:#000;cursor:pointer}
.card{width:58px;height:90px;padding:0;position:relative;border-radius:7px;color:#fff;font:900 1.7rem Arial,sans-serif;background:linear-gradient(135deg,#1d1b22 18%,var(--c) 18% 82%,#1d1b22 82%);border:2px solid #fff}
.card small{position:absolute;top:2px;left:4px;font-size:.7rem}
.card.j{color:#000;font-size:.85rem}.card.j small{color:#fff}
.card:disabled{opacity:.35;cursor:default}
.card.shown:disabled{opacity:1}
.play{text-align:center}
#msg{min-height:2.8em;text-align:center;font-size:1.15rem}
label{display:block;margin:10px 0}
:focus-visible{outline:3px solid #7cd4ff}
</style></head><body><main>
<h1>JERK!</h1>
<details><summary>How to play</summary><ul>
<li>54 cards: Red, Green, Purple and Blue, 1 to 13 (13 is high), plus the Big Jerk (14) and Little Jerk (0).</li>
<li>The first hand is 1 card each, then 2, up to the maximum (12 for 3 or 4 players, 10 for 5, 9 for 6, 7 for 7, 6 for 8 or 9, 5 for 10), then back down if that option is on. The deal passes left.</li>
<li>A card is flipped and its color is trump for that hand. If it is a Jerk, the only trump is the other Jerk (when that option is on). If no card is left to flip, it is a No Trump Hand: only the Jerks are trump.</li>
<li>Bidding starts left of the dealer. The dealer bids last and cannot make the bids add up to the number of tricks.</li>
<li>The highest bidder leads; in a tie, the first one left of the dealer.</li>
<li>You must follow the color led if you can. The highest trump wins, or else the highest card of the color led. The Big Jerk is the highest trump and the Little Jerk the lowest.</li>
<li>Trump cannot be led until someone has trumped a trick, unless you hold nothing but trump.</li>
<li>Whoever wins a trick containing a Jerk may keep it or give it away. It counts for the receiver, but the winner leads next.</li>
<li>Take exactly your bid to score 10 plus 1 per trick. Over or under scores 0.</li>
<li>With more than one human, pass the device when asked so nobody sees another hand.</li>
<li>The highest score wins. A tie is settled by more hands, starting at 1 card, then 2, and so on up until one player has the highest score.</li>
</ul></details>
<div id="setup">
<label>Players <select id="n"><option>3</option><option selected>4</option><option>5</option><option>6</option><option>7</option><option>8</option><option>9</option><option>10</option></select></label>
<label>Human players <select id="humans"><option>1</option><option>2</option><option>3</option><option>4</option><option>5</option><option>6</option><option>7</option><option>8</option><option>9</option><option>10</option></select></label>
<div id="names"></div>
<label><input type="checkbox" id="down" checked> Play back down after the largest hand</label>
<label><input type="checkbox" id="one" checked> A Jerk flipped for trump leaves only the other Jerk as trump</label>
<button id="go">Deal the first hand</button>
</div>
<div id="game" hidden>
<div id="info"></div><p><button id="end">End game</button></p><table id="score"></table>
<div class="row" id="table"></div><div id="msg" aria-live="polite"></div>
<div class="row" id="act"></div><div class="row" id="hand"></div>
<h3>Tricks this hand</h3><ol id="log"></ol>
</div>
</main>
<script>
const $=i=>document.getElementById(i),C=['Red','Green','Purple','Blue'],H=['#d9222f','#13823b','#9b2f8f','#2453a6'];
let P,seq,h,trump,trick,leader,called,handNo,dealer,one,broken,noTrump;
let gid=0;
const wait=()=>new Promise(r=>{const g=gid;setTimeout(()=>g===gid&&r(),800)});
const say=t=>$('msg').textContent=t;
const ask=list=>new Promise(r=>{$('act').replaceChildren(...list.map(([t,v])=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>{$('act').replaceChildren();r(v)};return b}))});
function card(c){const b=document.createElement('button'),j=c.s<0;b.className='card'+(j?' j':'');
b.style.setProperty('--c',j?(c.v?'#ffe92e':'#f98a66'):H[c.s]);
b.innerHTML=j?`<small>${c.v}</small>${c.v?'BIG':'LITTLE'}<br>JERK`:`<small>${c.v}<br>${C[c.s]}</small>${c.v}`;
b.setAttribute('aria-label',j?(c.v?'Big Jerk':'Little Jerk'):C[c.s]+' '+c.v);return b}
const isT=c=>c.s<0||c.s===(called??trump);
const cls=c=>isT(c)?'T':c.s;
const legal=p=>{if(!trick.length){const o=broken?p.cards:p.cards.filter(c=>!isT(c));return o.length?o:p.cards}const f=p.cards.filter(c=>cls(c)===cls(trick[0].c));return f.length?f:p.cards};
const power=c=>isT(c)?100+c.v:(trick.length&&c.s===trick[0].c.s?c.v:-1);
const best=()=>trick.reduce((a,b)=>power(b.c)>power(a.c)?b:a);
let me,multi;
async function seat(i){if(!multi)return;me=-1;draw();say(`Pass the device to ${P[i].name}.`);await ask([[`I’m ${P[i].name}, show my cards`,0]]);me=i;draw()}
const hide=()=>{if(multi){me=-1;draw()}};
function draw(play){const mine=me<0?[]:P[me].cards;
$('score').innerHTML='<tr><th>Player<th>Bid<th>Tricks<th>Score</tr>'+P.map((p,i)=>`<tr><td>${p.name}${i===dealer?' (dealer)':''}<td>${p.bid??''}<td>${p.got}<td>${p.score}`).join('');
$('table').replaceChildren(...trick.map(t=>{const d=document.createElement('div'),c=card(t.c);d.className='play';c.disabled=true;c.classList.add('shown');d.append(c,document.createElement('br'),P[t.p].name);return d}));
const ok=play?legal(P[me]):[];
$('hand').replaceChildren(...mine.map(c=>{const b=card(c);if(play){b.disabled=!ok.includes(c);b.onclick=()=>play(c)}else{b.disabled=true;b.classList.add('shown')}return b}))}
function botBid(p){let e=p.cards.filter(c=>c.s<0?c.v:c.s===trump?c.v>7:c.v>11).length;return Math.min(h,e)}
function botCard(p){const l=[...legal(p)].sort((a,b)=>power(a)-power(b)||a.v-b.v),need=p.got<p.bid;
if(!trick.length){l.sort((a,b)=>(isT(a)*20+a.v)-(isT(b)*20+b.v));return need?l.at(-1):l[0]}
const top=power(best().c),win=l.filter(c=>power(c)>top),lose=l.filter(c=>power(c)<=top);
return need?(win[0]||l[0]):(lose.at(-1)||l.at(-1))}
async function hand(){
h=seq[handNo];dealer=handNo%P.length;called=null;trick=[];broken=false;me=multi?-1:0;$('log').replaceChildren();
const d=[{s:-1,v:14},{s:-1,v:0}];for(let s=0;s<4;s++)for(let v=1;v<=13;v++)d.push({s,v});
for(let i=d.length-1;i;i--){const k=Math.random()*(i+1)|0;[d[i],d[k]]=[d[k],d[i]]}
P.forEach(p=>{p.cards=d.splice(0,h).sort((a,b)=>a.s-b.s||a.v-b.v);p.bid=null;p.got=0});
let up=d[0];trump=null;noTrump=!up;
if(up&&up.s<0&&!one)up=d.find(c=>c.s>=0);
if(up&&up.s>=0)trump=up.s;
$('info').textContent=`Hand ${handNo+1} of ${seq.length}: ${h} card${h>1?'s':''} each. Trump: ${trump===null?(noTrump?'No trump hand, only the Jerks':'A Jerk was flipped, so only the other Jerk'):C[trump]}.`;
for(let k=1;k<=P.length;k++){const i=(dealer+k)%P.length,p=P[i];draw();
const sum=P.reduce((a,q)=>a+(q.bid||0),0),bad=i===dealer?h-sum:-1;
if(!p.human){await wait();let b=botBid(p);if(b===bad)b=b?b-1:1;p.bid=b;say(`${p.name} bids ${b}.`)}
else{await seat(i);say((multi?p.name+', how':'How')+' many tricks will you take?'+(bad>=0&&bad<=h?` As dealer you can’t bid ${bad}.`:''));p.bid=await ask([...Array(h+1).keys()].filter(b=>b!==bad).map(b=>[b,b]));hide()}}
leader=(dealer+1)%P.length;
for(let k=2;k<=P.length;k++){const i=(dealer+k)%P.length;if(P[i].bid>P[leader].bid)leader=i}
draw();say(`${P[dealer].name} (dealer) bid ${P[dealer].bid}. ${P[leader].name==='You'?'You have':P[leader].name+' has'} the highest bid and will lead.`);await ask([['Start play',0]]);
for(let t=0;t<h;t++){trick=[];called=null;
for(let k=0;k<P.length;k++){const i=(leader+k)%P.length,p=P[i];let c;
if(!p.human){draw();await wait();c=botCard(p)}
else{await seat(i);say((multi?p.name+': ':'')+(trick.length?'Your turn. Follow suit if you can.':broken?'Your lead.':'Your lead. No trump until someone has trumped a trick, unless trump is all you hold.'));c=await new Promise(draw)}
p.cards.splice(p.cards.indexOf(c),1);trick.push({p:i,c});if(p.human)hide();
if(isT(c)&&cls(trick[0].c)!=='T')broken=true;
draw()}
const w=best().p;let to=w;
if(trick.some(x=>x.c.s<0)){
if(!P[w].human){const o=P.map((_,i)=>i).filter(i=>i!==w);if(P[w].got>=P[w].bid)to=o.sort((a,b)=>P[b].score-P[a].score||(P[b].got>=P[b].bid)-(P[a].got>=P[a].bid))[0]}
else{say((multi?P[w].name+', you':'You')+' won a trick with a Jerk. Who gets it?');to=await ask(P.map((p,i)=>[i===w?'Keep it':'Give to '+p.name,i]))}}
P[to].got++;leader=w;
const li=document.createElement('li');li.textContent=trick.map(x=>`${P[x.p].name}: ${x.c.s<0?(x.c.v?'Big Jerk':'Little Jerk'):C[x.c.s]+' '+x.c.v}`).join(', ')+`. Won by ${P[w].name}, counted for ${P[to].name}.`+(called===null?'':` Called: ${C[called]}.`);$('log').append(li);
say(`${P[w].name} won the trick${to===w?'.':` and gave it to ${P[to].name}.`}`);draw();await ask([['Next',0]])}
trick=[];P.forEach(p=>{if(p.got===p.bid)p.score+=10+p.got});draw();
say('Hand over. Exact bids score 10 plus 1 per trick.');
if(++handNo<seq.length){await ask([['Deal next hand',0]]);hand()}
else{const m=Math.max(...P.map(p=>p.score)),w=P.filter(p=>p.score===m);
if(w.length>1){seq.push((seq.length-seq.base)%seq.max+1);await ask([['Play a tiebreaker hand',0]]);hand()}
else{$('end').hidden=true;say(`Game over. ${w[0].name==='You'?'You win':w[0].name+' wins'} with ${m} points.`);await ask([['New game',0]]);$('game').hidden=true;$('setup').hidden=false}}}
$('end').onclick=async()=>{const b=$('end');
if(b.textContent==='End game'){b.textContent='Tap again to end';setTimeout(()=>b.textContent='End game',4000);return}
gid++;b.hidden=true;b.textContent='End game';$('table').replaceChildren();$('hand').replaceChildren();
const m=Math.max(...P.map(p=>p.score));say(`Game ended early. Top score: ${m} (${P.filter(p=>p.score===m).map(p=>p.name).join(', ')}).`);
await ask([['New game',0]]);$('game').hidden=true;$('setup').hidden=false};
const fields=()=>{const hn=Math.min(+$('humans').value,+$('n').value);$('humans').value=hn;
$('names').replaceChildren(...(hn>1?[...Array(hn).keys()]:[]).map(i=>{const l=document.createElement('label'),x=document.createElement('input');x.id='name'+i;x.maxLength=12;x.placeholder='Player '+(i+1);l.append(`Name ${i+1} `,x);return l}))};
$('humans').onchange=$('n').onchange=fields;
$('go').onclick=()=>{const n=+$('n').value,max=Math.min(12,54/n|0);one=$('one').checked;
seq=[...Array(max).keys()].map(i=>i+1);if($('down').checked)seq.push(...[...seq].reverse());
const hn=Math.min(+$('humans').value,n);multi=hn>1;me=0;
const who=multi?[...Array(hn).keys()].map(i=>($('name'+i).value||'').replace(/[<>&]/g,'').trim()||'Player '+(i+1)):['You'];
const bots=['Jeff','Hazel','Cliff','Joyce','George','Teresa','Skeeter','Jypsy','Pebbles','Jefler'].filter(x=>!who.includes(x)).sort(()=>Math.random()-.5).slice(0,n-hn);
P=[...who,...bots].map((name,i)=>({name,human:i<hn,score:0,got:0,cards:[]}));
$('end').hidden=false;handNo=0;seq.base=seq.length;seq.max=max;$('setup').hidden=true;$('game').hidden=false;hand()};
</script></body></html>
e.html.html…]()
