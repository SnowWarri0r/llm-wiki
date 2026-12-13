---
name: aux-loss-free-load-balancing
type: concept
sources: [magi-2]
updated: 2026-12-17
---

# 无辅助损失负载均衡 · 给太忙的专家减分，但只在"选谁"时减

## 一句话

每个专家挂一个偏置：最近太忙就调低、太闲就调高；偏置只改 top-k 的排序，不改被选中后的权重，主损失里不加任何均衡项。

## 直觉

MoE 路由器天然偏心，少数专家被挤爆、多数专家闲死，既浪费容量又拖慢并行。老办法是加一个辅助均衡损失，逼路由分布平均——但这个损失的梯度和主任务梯度打架，均衡得越狠，模型本身学得越差。

偏置法像餐厅叫号：哪个窗口排队长，就在大屏上把它的推荐度临时调低一点，客人自然分流到别的窗口；但每个窗口出菜的分量（权重）仍按客人原本的喜好算。偏置不走反向传播，靠统计负载直接更新，所以完全不碰主损失。

## 怎么做的

选择时用带偏置的分数，算权重时用原始分数：

\[ I=\mathrm{TopK}_k\bigl(s_e+b_e\bigr),\qquad p_e=\frac{s_e}{\sum_{e'\in I}s_{e'}}\quad(e\in I) \]

偏置更新（出自 DeepSeek 的原方法，MAGI-2 没公开步长和频率）：

\[ b_e\leftarrow b_e+\gamma\cdot\mathrm{sign}(\bar c-c_e) \]

- \(s_e\)：专家 e 的原始路由分数（MAGI-2 是 sigmoid 输出）。
- \(b_e\)：专家 e 的偏置，不参与梯度。
- \(c_e\)：这一批里专家 e 实际接了多少 token；\(\bar c\)：所有专家的平均。
- \(\gamma\)：每次调整的步长；\(\mathrm{sign}\) 取正负号——忙了减 γ、闲了加 γ。

MAGI-2 的做法：12 个路由头各自一套偏置，负载统计放在单独的 CUDA stream 上异步聚合，不卡主计算。

## 数字例子

4 个专家、top-1、一批 8 个 token，γ=0.1（示意值）。

1. 第一批负载 \(c=(5,1,1,1)\)，平均 \(\bar c=2\)。专家 1 超载：\(b_1=0-0.1=-0.1\)；其余 \(+0.1\)。
2. 下一批某个 token 原始分数 \(s=(0.70,0.62,0.30,0.20)\)。带偏置：\((0.60,0.72,0.40,0.30)\)，top-1 从专家 1 变成专家 2。
3. 它的权重用原始分数：top-1 时 \(p_2=0.62/0.62=1\)，偏置没进权重 ✓。
4. 如果分数差距很大（\(s_1=0.95,s_2=0.30\)），带偏置后 \(0.85\) 仍大于 \(0.40\)，专家 1 照选——偏置只把"差不多"的 token 分流，不会硬拆真正强烈的偏好。

## 动手：拖一拖

下面把同一个路由器训 200 步，左边不加偏置，右边加偏置。先点"从第 0 步播放"：左边会越来越偏，头两个专家越来越忙、其余越来越闲（马太效应）；右边的偏置在前几十步里把忙的专家减分、闲的专家加分，负载很快拉平到平均线附近。读数最下面一行可以看到，权重始终用原始分数算。再换 γ 试试（数字出自这个模拟本身）：γ=0.01 时第 6 步最忙专家就降到平均的 1.3 倍以内；γ=0.002 要到第 27 步，慢，但稳下来后更平（150–200 步平均 1.12 倍）；γ=0.05 第 3 步就拉下来，可偏置每步跳得太大、来回过冲，后段平均还在 1.30 倍。不加偏置那边，第 200 步最忙专家是平均的 3.95 倍，头两个专家几乎接走了全部 token。这个模拟里 token 自带的随机偏好比较强，很多 token 对几个专家的分数本来就差不多，所以每步有约四成 token 因为偏置换了专家；分数差距大的 token 不受影响。

<style>
.lbx{margin:26px 0;padding:20px 22px;background:#fbf9f5;border:1px solid #c4b6a8}
.lbx .cap{display:flex;justify-content:space-between;flex-wrap:wrap;gap:6px;font:600 12px/1.4 'JetBrains Mono',monospace;letter-spacing:1px;color:#7a6c62;border-bottom:1px dashed #c4b6a8;padding-bottom:10px;margin-bottom:10px}
.lbx .cap b{color:#a83b25}
.lbx svg{width:100%;height:auto;display:block}
.lbx svg text{font-family:'Noto Sans SC','JetBrains Mono',sans-serif;fill:#1b1512}
.lbx .ctl{display:flex;flex-wrap:wrap;gap:10px 18px;align-items:center;margin:12px 0 4px;font:500 13px/1.4 'JetBrains Mono','Noto Sans SC',monospace;color:#443832}
.lbx input[type=range]{width:240px;max-width:60vw;accent-color:#4b3f78;vertical-align:middle}
.lbx button{font:600 12px/1.2 'Noto Sans SC',sans-serif;padding:6px 11px;border:1px solid #c4b6a8;background:#fff;color:#443832;cursor:pointer}
.lbx button.on{background:#4b3f78;color:#fff;border-color:#4b3f78}.lbx button.play{border-color:#4b3f78;color:#4b3f78}
.lbx .seg{display:inline-flex;align-items:center}.lbx .seg i{font-style:normal;margin-right:8px;color:#7a6c62}.lbx .seg button+button{border-left:none}
.lbx .ro{border-top:1px dashed #c4b6a8;margin-top:10px;padding-top:8px;font-size:15px}
.lbx .ro .row{display:flex;flex-wrap:wrap;gap:4px 12px;align-items:baseline;padding:3px 0;overflow-x:auto}
.lbx .ro .k{font:600 12px 'Noto Sans SC',sans-serif;color:#7a6c62;min-width:120px}
.lbx .legend{font-size:14px;line-height:1.6;color:#7a6c62;margin:8px 0 0}
</style>
<div class="lbx" id="lbx">
<div class="cap"><span>动手 · 同一个路由器，加不加偏置</span><b>8 个专家 · 每 token 选 2 个 · 每步 512 个 token · 示意模拟</b></div>
<svg id="lb-svg" text-anchor="middle" viewBox="0 0 720 500" role="img" aria-label="负载均衡模拟"></svg>
<div class="ctl"><label>训练步 <input type="range" id="lb-t" min="0" max="200" step="1" value="200"></label><button id="lb-play" class="play">从第 0 步播放</button>
<span class="seg" id="lb-g"><i>步长 γ</i><button data-v="0.002">0.002</button><button data-v="0.01">0.01</button><button data-v="0.05">0.05</button></span></div>
<div class="ro" id="lb-ro"></div>
<p class="legend">模拟的设定：每个专家有一个"受欢迎度"，token 对它的原始分数 = sigmoid(受欢迎度 + 每个 token 自己的随机偏好)。为了模拟"被选得多 → 训得好 → 分数更高"的马太效应，每步按负载给受欢迎度加减一点。左右两边的路由器、token 和马太效应完全相同，唯一区别是右边在挑专家时加上偏置 b，并且每步按 b ← b + γ·sign(平均负载 − 该专家负载) 更新。柱子 = 这一步每个专家（编号 1–8）收到的 token 数，虚线 = 平均 128，超过平均 1.25 倍的柱子标红。</p>
</div>
<script>
(function(){
var NS='http://www.w3.org/2000/svg',E=8,B=512,K=2,T=200,ETA=0.008;
var A0=[0.5,0.35,0.2,0.1,0,-0.1,-0.2,-0.35];
var COL={ink:'#1b1512',ink2:'#443832',muted:'#7a6c62',rule:'#c4b6a8',acc:'#4b3f78',acc2:'#ece9f4',rust:'#a83b25',gold:'#a46c08',green:'#3f7354',green2:'#dfece3'};
function el(t,a,p,x){var e=document.createElementNS(NS,t);for(var k in a)e.setAttribute(k,a[k]);if(x!=null)e.textContent=x;if(p)p.appendChild(e);return e;}
function tex(s){s=s.replace(/@/g,String.fromCharCode(92));return window.katex?katex.renderToString(s,{throwOnError:false}):s;}
function sig(x){return 1/(1+Math.exp(-x));}
function rng(seed){var s=seed|0;return function(){s=s+0x6D2B79F5|0;var t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296;};}
function simulate(gamma,useBias){
var r=rng(7),gau=function(){return Math.sqrt(-2*Math.log(r()+1e-12))*Math.cos(2*Math.PI*r());};
var a=A0.slice(),b=new Array(E).fill(0),hist=[];
for(var t=0;t<=T;t++){
var c=new Array(E).fill(0),flip=0,ex=null;
for(var n=0;n<B;n++){
var s=[],sb=[];for(var e=0;e<E;e++){s.push(sig(a[e]+gau()));sb.push(s[e]+(useBias?b[e]:0));}
var o1=topk(s),o2=topk(sb);if(o1.join()!==o2.join())flip++;
for(var j=0;j<K;j++)c[o2[j]]++;
if(n===0)ex={s:s,b:b.slice(),sel:o2,plain:o1};}
hist.push({c:c,b:b.slice(),flip:flip,ex:ex,ratio:Math.max.apply(null,c)/(B*K/E)});
var avg=B*K/E;
for(var e2=0;e2<E;e2++){a[e2]+=ETA*(c[e2]/avg-1);if(useBias)b[e2]+=gamma*Math.sign(avg-c[e2]);}}
return hist;}
function topk(v){return v.map(function(x,i){return[x,i];}).sort(function(p,q){return q[0]-p[0];}).slice(0,K).map(function(p){return p[1];}).sort(function(x,y){return x-y;});}
var svg=document.getElementById('lb-svg'),sl=document.getElementById('lb-t'),gamma=0.01,H0,H1;
function run(){H0=simulate(gamma,false);H1=simulate(gamma,true);draw();}
function bars(x0,h,title,showB){
el('text',{x:x0+165,y:22,'font-size':16,'font-weight':700},svg,title);
var base=210,sc=150/512,avgY=base-128*sc;
el('line',{x1:x0,y1:base,x2:x0+330,y2:base,stroke:COL.ink2,'stroke-width':1.5},svg);
for(var e=0;e<E;e++){var x=x0+6+e*40.5,hh=h.c[e]*sc,over=h.c[e]>128*1.25;
el('rect',{x:x,y:base-hh,width:32,height:Math.max(1,hh),fill:over?COL.rust:COL.acc},svg);
el('text',{x:x+16,y:base-hh-6,'font-size':14,fill:COL.ink2},svg,String(h.c[e]));
el('text',{x:x+16,y:base+18,'font-size':14,fill:COL.muted},svg,String(e+1));}
el('line',{x1:x0,y1:avgY,x2:x0+330,y2:avgY,stroke:COL.gold,'stroke-dasharray':'5 4','stroke-width':1.5},svg);
if(showB){var zb=282,bs=120;
el('line',{x1:x0,y1:zb,x2:x0+330,y2:zb,stroke:COL.rule},svg);
for(var e3=0;e3<E;e3++){var v=h.b[e3],xx=x0+6+e3*40.5,hb=Math.min(30,Math.abs(v)*bs);
el('rect',{x:xx+6,y:v>=0?zb-hb:zb,width:20,height:Math.max(1,hb),fill:v>=0?COL.green:COL.rust},svg);
el('text',{x:xx+16,y:v>=0?zb+16:zb-6,'font-size':12,fill:COL.ink2},svg,Math.abs(v)<0.005?'0':(v>=0?'+':'')+v.toFixed(2));}
el('text',{x:x0+165,y:340,'font-size':13,fill:COL.muted},svg,'偏置 b：绿 = 加分（太闲）· 红 = 减分（太忙）');}
else{el('text',{x:x0+165,y:282,'font-size':14,fill:COL.muted},svg,'没有偏置：只看原始分数挑');}}
function draw(){
var t=+sl.value,h0=H0[t],h1=H1[t];svg.innerHTML='';
bars(10,h0,'不加偏置',false);bars(380,h1,'加偏置',true);
var px=function(k){return 50+k/T*650;},py=function(r){return 485-(Math.min(r,4)-1)/3*90;};
el('text',{x:10,y:372,'font-size':14,fill:COL.ink2,'text-anchor':'start'},svg,'最忙专家 ÷ 平均负载（越接近 1 越均衡），横轴 = 训练步 0→200');
for(var r=1;r<=4;r++){el('line',{x1:50,y1:py(r),x2:700,y2:py(r),stroke:'#ece6de'},svg);el('text',{x:42,y:py(r)+4,'font-size':12,fill:COL.muted,'text-anchor':'end'},svg,r+'×');}
[{h:H0,c:COL.rust},{h:H1,c:COL.acc}].forEach(function(p){var pts=p.h.map(function(h,k){return px(k)+','+py(h.ratio);}).join(' ');el('polyline',{points:pts,fill:'none',stroke:p.c,'stroke-width':2},svg);});
el('line',{x1:px(t),y1:py(4),x2:px(t),y2:485,stroke:COL.ink2,'stroke-dasharray':'3 3'},svg);
el('text',{x:px(T)-4,y:py(H0[T].ratio)-7,'font-size':13,fill:COL.rust,'text-anchor':'end'},svg,'不加偏置');
el('text',{x:px(T)-4,y:py(H1[T].ratio)-7,'font-size':13,fill:COL.acc,'text-anchor':'end'},svg,'加偏置');
var ex=h1.ex,s=ex.s,b=ex.b,sel=ex.sel,sum=s[sel[0]]+s[sel[1]];
var f=function(x){return x.toFixed(2);},bf=function(x){return(x>=0?'+':'')+x.toFixed(2);};
var changed=ex.plain.join()!==sel.join();
document.getElementById('lb-ro').innerHTML=
'<div class="row"><span class="k">第 '+t+' 步 · 负载</span>最忙 ÷ 平均：不加偏置 <b style="color:'+COL.rust+'">'+h0.ratio.toFixed(2)+'×</b>，加偏置 <b style="color:'+COL.acc+'">'+h1.ratio.toFixed(2)+'×</b>；这一步有 <b>'+h1.flip+'</b> / 512 个 token 因为偏置换了专家</div>'+
'<div class="row"><span class="k">拿一个 token 看</span>'+tex('s=('+s.map(f).join(',@,')+')')+'</div>'+
'<div class="row"><span class="k">加上偏置</span>'+tex('s+b=('+s.map(function(x,i){return f(x+b[i]);}).join(',@,')+')')+'</div>'+
'<div class="row"><span class="k">选谁（用 s+b）</span>'+tex('I=@mathrm{Top2}(s+b)=@{'+(sel[0]+1)+','+(sel[1]+1)+'@}')+'<span style="font-size:13px;color:'+COL.muted+'">'+(changed?'只看原始分数会选 {'+(ex.plain[0]+1)+','+(ex.plain[1]+1)+'}，偏置改了选择':'和只看原始分数选得一样')+'</span></div>'+
'<div class="row"><span class="k">权重（用 s）</span>'+tex('p_{'+(sel[0]+1)+'}='+f(s[sel[0]])+'/('+f(s[sel[0]])+'+'+f(s[sel[1]])+')='+(s[sel[0]]/sum).toFixed(3)+',@quad p_{'+(sel[1]+1)+'}='+(s[sel[1]]/sum).toFixed(3))+'<span style="font-size:13px;color:'+COL.muted+'">偏置没进权重</span></div>';}
sl.addEventListener('input',draw);
var bs=[].slice.call(document.querySelectorAll('#lb-g button'));
function pick(v){gamma=+v;bs.forEach(function(x){x.classList.toggle('on',x.dataset.v===String(v));});run();}
bs.forEach(function(x){x.addEventListener('click',function(){pick(x.dataset.v);});});
var anim=null;document.getElementById('lb-play').addEventListener('click',function(){cancelAnimationFrame(anim);var t0=performance.now();var step=function(tt){var k=Math.min(T,Math.floor((tt-t0)/25));sl.value=k;draw();if(k<T)anim=requestAnimationFrame(step);};anim=requestAnimationFrame(step);});
var tries=0;function boot(){if(!window.katex&&tries++<100){setTimeout(boot,40);return;}pick('0.01');}
boot();
})();
</script>

## 链接

- [[moe]] · 负载不均是 MoE 的老问题
- [[multi-head-latent-moe]] · 每个头一套偏置
- [[magi-2]] · 在 114B 视频 MoE 里使用
