---
name: motion-edit
description: Edit a raw video (talking head, voiceover, documentary or explainer footage) into a premium motion-graphics YouTube video or Short with kinetic typography, floating image cards, lower thirds, animated infographics, collages, pixel-art accents, transitions, film grain and synced sound effects. Use this whenever the user sends a raw video and asks to edit it, "make it like my style / the reference", add motion graphics, captions, animations or B-roll, even if they just send a video and say "edit kar do".
---

# Motion Edit

## First step: unpack the bundled code
This skill is a single file. Before anything else, run this with the path of this SKILL.md, then use the output folder as `$SKILL`:

```bash
python3 - /path/to/SKILL.md /tmp/motion-edit <<'PY'
import sys,re,pathlib
t=pathlib.Path(sys.argv[1]).read_text(encoding='utf-8')
for name,body in re.findall(r'^<!-- file: (\S+) -->\n~~~~\w*\n(.*?)^~~~~$',t,re.M|re.S):
    p=pathlib.Path(sys.argv[2])/name;p.parent.mkdir(parents=True,exist_ok=True);p.write_text(body,encoding='utf-8');print(p)
PY
```


Turn raw footage into an art-directed editorial video. The original narration and meaning stay; visuals serve the sentence being spoken. Reply in the user's language.

Priority when in doubt: storytelling > effects, composition > presets, sync > random timing.

Read the "Design system and motion rules" section below before planning (design system, motion values, shot choice, QA).

## What you need from the user
- **Raw video** (required).
- **Script or SRT with timings.** You cannot hear audio. Run `analyze.py --transcribe`; if no speech model is installed, ask for the SRT/script. Never invent what was said. With a script but no timings, map sentences onto the `speech` segments in analysis.json and tell the user the sync is approximate. If they want an edit anyway with neither, make only meaning-neutral changes (tighten, colour, push-ins) and say so.
- **Images** (posters, portraits, manga covers, screenshots). Use only files the user supplies or has rights to. Without them, use typography, shapes and the footage itself. Never fake a screenshot, article or statistic.
- **Reference video** (optional): extract frames (`ffmpeg -vf fps=2,scale=480:-2,tile=5x6`) and view them. Copy its editing language, not its content or assets.
- Music (optional).

## Workflow
Requirements: ffmpeg, Python with numpy and playwright (Chromium). No internet or npm needed. `$SKILL` = this folder.

1. `python $SKILL/scripts/analyze.py raw.mp4 --work work [--tighten] [--transcribe]`
   Then view `work/contact.jpg` (one tile per `contact_step` seconds) to learn framing and where the face is. With `--tighten`, use `work/tight.mp4` as source from then on; all timings refer to it, so an SRT made for the raw file must be redone or skip tightening.
2. Break the narration into beats (one idea each). For each: message, asset, scene type, entrance, transition. Put facts that appear on screen only if the narration or user's material states them.
3. Write `timeline.json` next to the assets.
4. `python $SKILL/scripts/render.py timeline.json --stills 1.2,4.8,...` with one time per scene after entrances finish, plus one mid-transition. View them all. Fix clipped text, covered faces, wrong images.
5. `... render.py timeline.json --preview -o preview.mp4`, then full quality: `-o final.mp4`. A long render prints `PARTIAL`: run the identical command again until `DONE`. A shell limit of 300 s fits the default `--budget 270`. For long videos, render speed is roughly 5x video length or slower; warn the user first.
6. Run the QA list, deliver the file, and say what is approximate or missing.

## timeline.json
```json
{"source":"work/tight.mp4","width":1920,"height":1080,"fps":30,"grain":0.05,
 "music":"assets/bed.mp3","music_volume":0.12,"auto_sfx":true,
 "sfx":[{"type":"riser","at":11.1}],
 "scenes":[{"type":"talking","start":0,"end":3.2,"keyword":"BIG IDEA","keywordAt":1.4}]}
```
Use 1080x1920 for Shorts. Scenes must be contiguous from 0 to the video's end. Paths are relative to the JSON. Any scene may have `transition` (cut, push, whip, zoom, circle, wipe, blur) and `subtitle`. Times inside a scene (`at`, `keywordAt`, `punch`) are seconds from that scene's start: set them to the moment the word is spoken.

| type | fields |
|---|---|
| talking | zoom [from,to], punch, fx, fy (face position 0-1), keyword, keywordAt |
| title | kicker, lines[], at[] per line, accent (line index) |
| cards | heading, bg, items[{image, label, badge, crown, gray, at}] (2-4) |
| lowerthird | name, role, image, gray (reuse the same layout for every person) |
| bignumber | value, prefix, suffix, decimals, label, source, countFor |
| stacks | heading, items[{label, value, display, color}], source (2-5, same unit) |
| montage | images[] (6-12), bg |
| image | src, gray, framed, caption, magnify{x,y,at} |
| year | year, image (else footage), caption, gray |
| versus | left{label,image}, right{label,image} |

Colours are names (teal, bright, yellow, red, ink, grey, bg, pink) or hex.

For word-by-word captions, split consecutive talking scenes with transition cut, or add a scene type.

## New visual ideas
The templates are a base, not the limit. For ladders, coins, 2D characters, device mockups, timelines and so on, add a function to `S` in `assets/engine.js` (copy the skill to a writable folder first). Draw from `(g,t,scene,T)` only, using `tw()` for motion, so every frame is repeatable. Never use CSS transitions or timers. Vary layouts between neighbouring beats.

If the user's machine already has Remotion and prefers it, port the same design system and timing values; it is optional.

## Limits to state honestly
No background removal or speaker cutout, no real 3D camera or true motion blur (blur is approximated), no video-clip B-roll inside scenes (stills only; cut clips in with ffmpeg beforehand if needed), synthesised SFX are simple. Output is a close recreation of an editing language, not an After Effects frame match.

# Design system and motion rules

## Look
Editorial magazine + documentary + kinetic type + retro pixel + collage + infographics + talking head.
Colours: bg #F7F7F4, teal #007F79, bright #00A69A, yellow #F5C542, red #E74C3C, ink #252525, grey #E5E5E5. Pink only for a montage burst. At most 3 accents on screen; red only for contrast.
Type: heavy condensed display (Anton/Bebas/Oswald, falls back to Roboto Condensed) for headlines and numbers; small spaced uppercase sans for labels. Always at least 2 clearly different sizes. Keep generous intentional space. Non-Latin scripts (Urdu, Hindi): check stills for shaping and missing glyphs, and supply a suitable font.

## Motion values (built into the engine)
- Headline: rises from a mask with skew and blur, 0.55 s ease-out-expo, lines 0.22 s apart.
- Cards: stagger 0.18 s, never together; enter from below with perspective turn, overshoot, small alternating rotation, gentle float, soft deep shadow; some static elements contrast them.
- Badges, pills, crowns: pop with overshoot 0.4 s, after their parent lands.
- Lower third: stripe then banner slide 0.55 s, name 0.2 s later, leaves in 0.35 s.
- Numbers count up with ease-out and are held at least 1 s after landing.
- Stacks: each layer drops separately, 0.06 s apart; contact shadow underneath.
- Footage: slow push 1.00 to 1.06; hard punch-in 1.14 on a key word, then back to original framing.
- Pixel clouds drift in steps. Film grain 0.05.
- Transitions 0.3-0.5 s. Match direction to the previous movement.

## Choosing a shot
- Hook: talking head, one keyword. Then title reveal.
- New person: lowerthird. Several things named: cards. "Many / all of them": montage.
- Money or one statistic: bignumber. Comparison of amounts: stacks. Two sides: versus.
- Era or date: year. Article, page, website: image with magnify.
- Personal opinion or emotion: stay on the face. Returning to the presenter is usually a hard cut.

## Pacing
A meaningful change per new idea, usually every 2-5 s; energetic lines shorter, explanations longer. Roughly half presenter, half graphics. Most cuts are hard cuts; never the same fancy transition twice in a row. Not every element moves.

## Sound
Voice stays primary. auto_sfx adds whoosh/pop/click/impact; turn it off or hand-place `sfx` if it gets busy (no more than about one accent per 2 s). Music sits under the voice and ducks.

## QA before delivery
- Every scene's still viewed: no clipped, overlapping or unreadable text; face not covered.
- Spoken word and on-screen text match, spelled correctly.
- Every number and name supported by the material.
- No stretched faces, mismatched images, empty frames or gaps.
- Final file duration matches the source, audio present, no clipping.

# Bundled code

<!-- file: assets/engine.html -->
~~~~
<!doctype html><html><head><meta charset="utf-8"><style>
*{margin:0;padding:0;box-sizing:border-box}
body{overflow:hidden;background:#000}
#stage{position:relative;overflow:hidden;background:#F7F7F4;font-family:Inter,Montserrat,Poppins,sans-serif;color:#252525}
.layer,.full{position:absolute;inset:0;overflow:hidden}
.abs{position:absolute;white-space:nowrap}
.disp{font-family:Anton,"Bebas Neue",Oswald,"Roboto Condensed",Roboto,sans-serif;font-weight:900;font-stretch:75%;text-transform:uppercase;line-height:.98}
.label{font-weight:700;text-transform:uppercase;letter-spacing:.22em}
img.cover{width:100%;height:100%;object-fit:cover;display:block}
</style></head><body><div id="stage"></div><script src="engine.js"></script></body></html>
~~~~

<!-- file: assets/engine.js -->
~~~~
/* Deterministic motion engine: every visual is a pure function of time.
   setup(project) once, then `await seek(t)` for each frame. No CSS transitions. */
const C={bg:'#F7F7F4',teal:'#007F79',bright:'#00A69A',yellow:'#F5C542',red:'#E74C3C',ink:'#252525',grey:'#E5E5E5',white:'#fff',pink:'#FF5C9A'};
let P,W,H,u,stage,live=[];
const clamp=(x,a=0,b=1)=>Math.min(b,Math.max(a,x)), lerp=(a,b,p)=>a+(b-a)*p;
const E={out:p=>1-Math.pow(1-p,3),expo:p=>p>=1?1:1-Math.pow(2,-10*p),inOut:p=>p<.5?4*p*p*p:1-Math.pow(-2*p+2,3)/2,
 back:p=>1+2.7*Math.pow(p-1,3)+1.7*Math.pow(p-1,2),in:p=>p*p*p};
const tw=(t,start,dur,ease=E.out)=>ease(clamp((t-start)/dur));
const rnd=i=>{const x=Math.sin(i*127.1+311.7)*43758.5453;return x-Math.floor(x)};
const col=c=>C[c]||c;
function el(parent,cls,css,html){const d=document.createElement('div');d.className=cls||'abs';Object.assign(d.style,css||{});if(html!=null)d.textContent=html;parent.appendChild(d);return d}
const px=v=>v*u+'px';
function box(parent,x,y,w,h,css){return el(parent,'abs',Object.assign({left:x*W+'px',top:y*H+'px',width:w*W+'px',height:h*H+'px'},css))}
function text(parent,s,x,y,size,css,cls){return el(parent,'abs '+(cls||'disp'),Object.assign({left:x*W+'px',top:y*H+'px',fontSize:px(size)},css),s)}
/* centre a node on (x,y) with transform extras */
const at=(n,extra)=>{n.style.transform='translate(-50%,-50%) '+(extra||'')};
const fit=(n,maxW)=>{const w=n.offsetWidth;if(w>maxW*W)n.style.fontSize=parseFloat(n.style.fontSize)*maxW*W/w+'px'};
function img(parent,src,css){const i=document.createElement('img');i.className='cover';i.src=src;Object.assign(i.style,css||{});parent.appendChild(i);return i}
function pixel(parent,rows,size,color){const s=size*u,h=rows.length,w=rows[0].length;
 const r=rows.flatMap((row,y)=>[...row].map((c,x)=>c=='#'?`<rect x="${x}" y="${y}" width="1.03" height="1.03"/>`:'')).join('');
 const d=el(parent,'abs');d.innerHTML=`<svg width="${w*s}" height="${h*s}" viewBox="0 0 ${w} ${h}" fill="${color}" shape-rendering="crispEdges">${r}</svg>`;return d}
const CLOUD=['....###.....','..#######...','.#########..','.##########.','############','.##########.'];
const CROWN=['#...#...#','##.###.##','#########','#########','.#######.'];
function clouds(g,t,color){[[.10,.17,13],[.88,.12,10],[.84,.80,8]].forEach((c,i)=>{const d=pixel(g,CLOUD,c[2],color||C.bright);
 d.style.left=c[0]*W+'px';d.style.top=c[1]*H+'px';
 /* stepped drift keeps the 8-bit feel */
 at(d,`translateX(${Math.round(Math.sin(t*.8+i*2)*6)*3*u}px) scale(${tw(t,.15+i*.1,.45,E.back)})`)})}
function ground(g,t,color){const p=tw(t,0,.6,E.expo);[[.80,.30,C.grey],[.87,.16,color||'#d6d6d2']].forEach((s,i)=>
 box(g,-.1,s[0]+(1-p)*.3+i*.02,1.2,.4,{background:s[2],transform:`rotate(${i?3:-4}deg) translateX(${Math.sin(t*.35+i)*14*u}px)`}))}
function paper(g,color){box(g,0,0,1,1,{background:color||C.bg});
 box(g,0,0,1,1,{backgroundImage:'radial-gradient(rgba(0,0,0,.07) 1.2px,transparent 1.3px)',backgroundSize:`${px(26)} ${px(26)}`})}
function pill(parent,s,x,y,size,bg,fg,p){const n=text(parent,s,x,y,size,{background:col(bg),color:col(fg),padding:`${px(size*.35)} ${px(size*.8)}`,borderRadius:'999px',boxShadow:`0 ${px(8)} ${px(18)} rgba(0,0,0,.18)`},'label');at(n,`scale(${p})`);return n}
/* footage layer: frame chosen by absolute time, with push-in / reframe */
function footage(g,T,o={}){const w=box(g,0,0,1,1,{overflow:'hidden'});const n=clamp(Math.floor(T*P.fps)+1,1,P.nframes);
 const i=img(w,P.frames+'/'+String(n).padStart(6,'0')+'.jpg');
 i.style.transformOrigin=`${(o.fx??.5)*100}% ${(o.fy??.38)*100}%`;i.style.transform=`scale(${o.scale||1})`;
 i.style.filter=`contrast(1.07) saturate(${o.sat??1.08}) brightness(${o.bright??1.01}) blur(${(o.blur||0)*u}px)`;return w}

/* ---------- scene templates: (group, localTime, scene, absoluteTime) ---------- */
const S={
 talking(g,t,s,T){const z=s.zoom||[1,1.06];let sc=lerp(z[0],z[1],E.inOut(clamp(t/(s.end-s.start))));
  if(s.punch!=null&&t>=s.punch)sc*=1.14;               /* hard punch-in on an emphatic word */
  footage(g,T,{scale:sc,fx:s.fx,fy:s.fy});
  box(g,0,0,1,1,{background:'radial-gradient(ellipse at 50% 42%,transparent 55%,rgba(0,0,0,.32))'});
  if(s.keyword){const p=tw(t,s.keywordAt||.2,.4,E.back);const k=text(g,s.keyword,.5,.82,104,{color:C.ink,background:C.yellow,padding:`0 ${px(28)}`,boxShadow:`${px(10)} ${px(10)} 0 ${C.teal}`});fit(k,.84);at(k,`rotate(-2deg) scale(${p})`)}},

 title(g,t,s){paper(g);ground(g,t);clouds(g,t);
  if(s.kicker){const k=text(g,s.kicker,.5,.28,30,{color:C.teal},'label');fit(k,.85);k.style.opacity=tw(t,.05,.3);at(k,`translateY(${(1-tw(t,.05,.45))*30*u}px)`)}
  const lines=s.lines,n=lines.length;lines.forEach((ln,i)=>{const d=(s.at&&s.at[i]!=null)?s.at[i]:.2+i*.22,p=tw(t,d,.55,E.expo);
   /* mask reveal: line rises out of a clipped box */
   const y=.5+(i-(n-1)/2)*(W>H?.19:.11);const m=box(g,0,y-.11,1,.22,{overflow:'hidden'});
   const tx=el(m,'abs disp',{left:W/2+'px',top:.11*H+'px',fontSize:px(i==s.accent?210:150),color:i==s.accent?C.teal:C.ink},ln);fit(tx,.86);
   at(tx,`translateY(${(1-p)*125}%) skewY(${(1-p)*6}deg)`);tx.style.filter=`blur(${(1-p)*8*u}px)`});
  box(g,.5-.09*tw(t,.6,.5),.76,.18*tw(t,.6,.5),.012,{background:C.yellow})},

 cards(g,t,s){paper(g,s.bg&&col(s.bg));ground(g,t);clouds(g,t,C.grey);
  const n=s.items.length,wide=W>H,cols=wide?n:Math.min(2,n),rows=Math.ceil(n/cols);
  if(s.heading){const h=text(g,s.heading,.5,.13,96,{});fit(h,.86);h.style.opacity=tw(t,0,.25);at(h,`translateY(${(1-tw(t,0,.5,E.back))*-60*u}px)`)}
  s.items.forEach((it,i)=>{const d=it.at??.15+i*.18,p=tw(t,d,.6,E.back),o=tw(t,d,.2);
   const inRow=Math.min(cols,n-Math.floor(i/cols)*cols);
   const cx=.5+((i%cols)-(inRow-1)/2)*(.9/cols), cy=(rows>1?.36+Math.floor(i/cols)*.33:.52)+(i%2?.045:-.02);
   const cw=Math.min(.82/cols*W,(rows>1?.27:.5)*H*.7),ch=cw*1.42,rot=(i%2?1:-1)*(3+rnd(i)*3);
   const c=el(g,'abs',{left:cx*W+'px',top:cy*H+(1-p)*.5*H+Math.sin(t*1.4+i*1.7)*7*u+'px',width:cw+'px',height:ch+'px',background:'#fff',padding:px(10),boxShadow:`0 ${px(26)} ${px(44)} rgba(0,0,0,.28)`,opacity:o});
   at(c,`perspective(${px(1400)}) rotateY(${(i%2?-1:1)*(7+(1-p)*40)}deg) rotate(${rot*p}deg) scale(${lerp(.75,1,p)})`);
   if(it.image)img(c,it.image,{filter:it.gray?'grayscale(1)':'none'});else{c.style.background=[C.teal,C.ink,C.red,C.bright][i%4];const x=el(c,'abs disp',{left:'50%',top:'50%',fontSize:cw*.22+'px',color:'#fff',whiteSpace:'normal',width:'86%',textAlign:'center'},it.label||'');at(x)}
   if(it.image&&it.label)pill(g,it.label,cx,cy+ch/2/H+.02,24,'yellow','ink',tw(t,d+.3,.4,E.back));
   if(it.badge!=null)pill(g,String(it.badge),cx-cw/2/W+.01,cy-ch/2/H,40,'teal','white',tw(t,d+.4,.4,E.back));
   if(it.crown){const k=pixel(g,CROWN,7,C.yellow);k.style.left=cx*W+'px';k.style.top=cy*H-ch/2-(40-Math.sin(t*4)*6)*u+'px';at(k,`rotate(-8deg) scale(${tw(t,d+.45,.4,E.back)})`)}})},

 /* name banner over footage. Reuse for every creator; only the data changes. */
 lowerthird(g,t,s,T){const left=s.end-s.start-t,out=1-tw(left,0,.35);footage(g,T,{scale:lerp(1,1.05,clamp(t/(s.end-s.start)))});
  const wide=W>H,y=wide?.72:.70,p=tw(t,.1,.55,E.expo)*(1-E.in(out)),dx=(p-1)*W;
  box(g,0,y-.012,.78,.012,{background:C.yellow,transform:`translateX(${(tw(t,.2,.6,E.expo)*(1-E.in(out))-1)*W}px)`});
  const b=box(g,0,y,wide?.66:.92,wide?.17:.11,{background:`linear-gradient(90deg,${C.teal},${C.bright})`,transform:`translateX(${dx}px)`,boxShadow:`0 ${px(20)} ${px(40)} rgba(0,0,0,.35)`,overflow:'hidden'});
  for(let i=0;i<4;i++)el(b,'abs',{right:px(20+i*34-((t*40)%34)),top:'-20%',width:px(14),height:'140%',background:'rgba(255,255,255,.22)',transform:'skewX(-24deg)'});
  const nx=s.image?(wide?.20:.34):.05,nm=text(g,s.name,nx,y+.012,92,{color:'#fff',transform:`translateX(${(tw(t,.3,.5,E.expo)-1)*120*u+dx}px)`,opacity:tw(t,.3,.25)});fit(nm,(wide?.66:.92)-nx-.03);
  if(s.role)text(g,s.role,nx,y+(wide?.118:.075),26,{color:C.ink,background:C.yellow,padding:`${px(5)} ${px(14)}`,transform:`translateX(${dx}px)`,opacity:tw(t,.5,.25)},'label');
  if(s.image){const h=wide?.36:.2,w=h*H*.82/W,c=box(g,.02,y+(wide?.17:.11)-h,w,h,{border:`${px(8)} solid #fff`,boxShadow:`0 ${px(16)} ${px(30)} rgba(0,0,0,.4)`,transform:`translateY(${(1-tw(t,.2,.6,E.back)+E.in(out))*.6*H}px) rotate(-3deg)`});img(c,s.image,{filter:s.gray?'grayscale(1)':'none'})}},

 bignumber(g,t,s){paper(g);ground(g,t);clouds(g,t,C.yellow);
  for(let i=0;i<18;i++)box(g,.5,.45,.0035,.9,{background:'rgba(0,166,154,.13)',transformOrigin:'50% 0',transform:`rotate(${i*20+t*9}deg) scaleY(${tw(t,0,.8)})`});
  box(g,.5,.45,0,0,{width:px(700),height:px(700),borderRadius:'50%',border:`${px(14)} solid ${C.yellow}`,transform:`translate(-50%,-50%) scale(${tw(t,.05,.6,E.back)})`,background:C.bg});
  const v=s.value*tw(t,.15,s.countFor||1.1,E.expo),str=(s.prefix||'')+v.toLocaleString('en-US',{minimumFractionDigits:s.decimals||0,maximumFractionDigits:s.decimals||0})+(s.suffix||'');
  const n=text(g,str,.5,.45,230,{color:C.teal,textShadow:`${px(8)} ${px(8)} 0 rgba(0,0,0,.12)`});fit(n,.8);at(n,`scale(${lerp(.6,1,tw(t,.1,.5,E.back))})`);
  if(s.label)pill(g,s.label,.5,.68,34,'ink','white',tw(t,.55,.45,E.back));
  if(s.source){const q=text(g,'Source: '+s.source,.5,.94,20,{color:'#666'},'label');at(q)}},

 /* layered book stacks: each slab drops and settles separately */
 stacks(g,t,s){paper(g,C.white);const h=text(g,s.heading||'',.5,.12,100,{});fit(h,.88);at(h,`translateY(${(1-tw(t,0,.5,E.back))*-80*u}px)`);
  const base=.80;box(g,-.05,base+(1-tw(t,0,.5,E.expo))*.3,1.1,.3,{background:C.teal});
  const max=Math.max(...s.items.map(i=>i.value)),n=s.items.length,cols=[C.yellow,C.red,C.bright,C.ink,C.pink];
  s.items.forEach((it,i)=>{const x=(i+.5)/n*.84+.08,bw=Math.min(.6/n,.17)*W,slabs=Math.max(1,Math.round(it.value/max*12)),sh=.043*H,d=.3+i*.25,c=col(it.color||cols[i%5]);
   el(g,'abs',{left:x*W-bw*.65+'px',top:base*H-10*u+'px',width:bw*1.3+'px',height:px(30),borderRadius:'50%',background:'rgba(0,0,0,.28)',filter:`blur(${px(8)})`,opacity:tw(t,d,.4)});
   for(let k=0;k<slabs;k++){const p=tw(t,d+k*.06,.35,E.back);if(t<d+k*.06)break;
    const y=base*H-(k+1)*sh-(1-p)*240*u,off=(rnd(i*31+k)-.5)*18*u;
    const b=el(g,'abs',{left:x*W-bw/2+off+'px',top:y+'px',width:bw+'px',height:sh+'px',background:c,borderBottom:`${px(5)} solid rgba(0,0,0,.28)`});
    el(b,'abs',{left:px(14),top:'26%',width:'55%',height:px(4),background:'rgba(255,255,255,.55)'});
    el(b,'abs',{left:'100%',top:px(-8),width:px(26),height:'100%',background:c,filter:'brightness(.7)',transform:'skewY(-32deg)',transformOrigin:'0 0'});
    if(k==slabs-1)el(b,'abs',{left:0,top:px(-16),width:'100%',height:px(16),background:c,filter:'brightness(1.18)',transform:'skewX(-55deg)',transformOrigin:'0 100%'})}
   const done=d+slabs*.06,val=Math.round(it.value*tw(t,d,slabs*.06+.3)*10)/10;
   const v=text(g,(it.display&&t>done+.3)?it.display:val.toLocaleString('en-US'),x,(base*H-slabs*sh-70*u)/H,64,{color:C.ink,opacity:tw(t,d,.2)});at(v);
   pill(g,it.label,x,base+.075,24,'white','ink',tw(t,done,.4,E.back))});
  if(s.source){const q=text(g,'Source: '+s.source,.5,.97,18,{color:'#fff'},'label');at(q)}},

 montage(g,t,s){box(g,0,0,1,1,{background:col(s.bg||'pink')});
  const n=s.images.length,cols=Math.ceil(Math.sqrt(n*(W/H))),rows=Math.ceil(n/cols);
  const wrap=box(g,0,0,1,1,{transform:`rotate(-4deg) scale(${lerp(1.12,1.22,clamp(t/(s.end-s.start)))})`});
  s.images.forEach((src,i)=>{const d=.05+rnd(i)*.1+i*.07,p=tw(t,d,.4,E.back),drift=(Math.floor(i%cols)%2?1:-1)*t*14*u;
   const c=box(wrap,(i%cols)/cols+.012,Math.floor(i/cols)/rows+.015,1/cols-.024,1/rows-.03,{border:`${px(7)} solid #fff`,boxShadow:`0 ${px(14)} ${px(26)} rgba(0,0,0,.3)`,transform:`translateY(${drift}px) scale(${p}) rotate(${(rnd(i+9)-.5)*7}deg)`,opacity:t>d?1:0});img(c,src)})},

 /* full-bleed still (magazine page, screenshot, article) with slow move + optional magnifier */
 image(g,t,s){const p=clamp(t/(s.end-s.start));box(g,0,0,1,1,{background:col(s.bg||'ink')});
  if(!s.framed){const w=box(g,0,0,1,1,{overflow:'hidden'});img(w,s.src,{filter:`${s.gray?'grayscale(1)':'none'} blur(${px(26)}) brightness(.55)`,transform:'scale(1.15)'})}
  const c=box(g,.08,.08,.84,.84,{transform:`perspective(${px(1800)}) rotateY(${lerp(-5,4,E.inOut(p))}deg) scale(${lerp(.95,1.06,p)})`});
  const i=img(c,s.src,{objectFit:'contain',filter:`${s.gray?'grayscale(1)':'none'} drop-shadow(0 ${px(20)} ${px(30)} rgba(0,0,0,.45))`});
  if(s.magnify){const m=s.magnify,q=tw(t,m.at??.5,.6,E.back),R=170*u;
   const l=el(g,'abs',{left:lerp(-.2,m.x,q)*W+'px',top:m.y*H+'px',width:2*R+'px',height:2*R+'px',borderRadius:'50%',border:`${px(16)} solid ${C.yellow}`,overflow:'hidden',boxShadow:`0 ${px(20)} ${px(40)} rgba(0,0,0,.5)`,opacity:t>(m.at??.5)?1:0});at(l);
   el(l,'abs',{inset:0,backgroundImage:`url("${s.src}")`,backgroundSize:'220%',backgroundPosition:`${m.x*100}% ${m.y*100}%`})}
  if(s.caption)pill(g,s.caption,.5,.92,30,'yellow','ink',tw(t,.4,.45,E.back))},

 year(g,t,s,T){paper(g,C.teal);
  for(let i=0;i<9;i++)box(g,i*.13-.1+((t*.015)%.13),0,.04,1,{background:'rgba(255,255,255,.05)',transform:'skewX(-12deg)'});
  const y=text(g,String(s.year),.2,.5,W>H?340:300,{color:C.bg,opacity:tw(t,0,.2)});at(y,`rotate(-90deg) translateX(${(1-tw(t,0,.6,E.expo))*-500*u}px)`);fit(y,.8*H/W);
  const c=box(g,.4,.18,.52,.64,{border:`${px(12)} solid #fff`,boxShadow:`0 ${px(30)} ${px(50)} rgba(0,0,0,.4)`,background:C.ink,overflow:'hidden',transform:`translateX(${(1-tw(t,.15,.65,E.expo))*W}px) rotate(2.5deg)`});
  if(s.image)img(c,s.image,{transform:`scale(${1+t*.02})`,filter:s.gray?'grayscale(1)':'none'});else footage(c,T,{});
  if(s.caption)pill(g,s.caption,.66,.86,28,'yellow','ink',tw(t,.6,.45,E.back))},

 versus(g,t,s){const p=tw(t,0,.55,E.expo);[[s.left,0,C.red],[s.right,1,C.bg]].forEach(([d,i,bg])=>{
   const half=box(g,i*.5,(i?1:-1)*(1-p),.5,1,{background:bg,overflow:'hidden'});
   if(d.image){const c=el(half,'abs',{left:'50%',top:'45%',width:'68%',height:'56%',border:`${px(10)} solid #fff`,boxShadow:`0 ${px(24)} ${px(40)} rgba(0,0,0,.35)`});at(c,`rotate(${i?3:-3}deg) scale(${tw(t,.3+i*.15,.5,E.back)})`);img(c,d.image)}
   const n=el(half,'abs disp',{left:'50%',top:d.image?'83%':'50%',fontSize:px(96),color:i?C.ink:'#fff'},d.label);
   const w=n.offsetWidth;if(w>.44*W)n.style.fontSize=96*u*.44*W/w+'px';at(n,`translateY(${(1-tw(t,.45+i*.15,.5,E.back))*80*u}px)`);n.style.opacity=tw(t,.45+i*.15,.2)});
  pill(g,'VS',.5,.45,60,'yellow','ink',tw(t,.6,.45,E.back))}
};

/* ---------- transitions: how the incoming scene covers the outgoing one ---------- */
function transition(g,type,p){const q=E.inOut(p),b=(1-Math.abs(2*p-1))*14*u;
 if(type=='push'){g.style.transform=`translateX(${(1-q)*100}%)`;g.style.filter=`blur(${b*.5}px)`}
 else if(type=='whip'){g.style.transform=`translateX(${(1-E.expo(p))*100}%) skewX(${(1-p)*-8}deg)`;g.style.filter=`blur(${b*1.6}px)`}
 else if(type=='zoom'){g.style.transform=`scale(${lerp(1.35,1,q)})`;g.style.opacity=clamp(p*2);g.style.filter=`blur(${(1-p)*14*u}px)`}
 else if(type=='circle')g.style.clipPath=`circle(${q*75}% at 50% 50%)`;
 else if(type=='wipe')g.style.clipPath=`polygon(0 0,${q*130}% 0,${q*130-30}% 100%,0 100%)`;
 else if(type=='blur'){g.style.opacity=q;g.style.filter=`blur(${(1-p)*22*u}px)`}}
const DUR={cut:0,push:.45,whip:.32,zoom:.4,circle:.5,wipe:.5,blur:.4};

window.setup=async p=>{P=p;W=p.width;H=p.height;u=Math.min(W,H)/1080;stage=document.getElementById('stage');stage.style.width=W+'px';stage.style.height=H+'px';
 P.scenes.forEach(s=>{if(!S[s.type])throw new Error('unknown scene type '+s.type)});await document.fonts.ready};
window.seek=async T=>{stage.innerHTML='';
 let i=P.scenes.findIndex(s=>T>=s.start&&T<s.end);if(i<0)i=P.scenes.reduce((a,s,k)=>s.start<=T?k:a,0);
 const s=P.scenes[i],d=DUR[s.transition||'cut']||0,t=T-s.start,list=[];
 if(i>0&&t<d)list.push([P.scenes[i-1],null]);list.push([s,d&&t<d?t/d:null]);
 for(const [sc,p] of list){const g=el(stage,'layer');S[sc.type](g,T-sc.start,sc,T);if(p!=null&&i>0)transition(g,sc.transition,p)}
 if(s.subtitle){const n=text(stage,s.subtitle,.5,.945,30,{color:'#fff',background:'rgba(20,20,20,.82)',padding:`${px(8)} ${px(20)}`,borderRadius:px(8),fontWeight:600},'');fit(n,.9);at(n)}
 /* film grain, reseeded each frame */
 if(P.grain!==0){const n=Math.floor(T*P.fps);box(stage,0,0,1,1,{backgroundImage:`url("${window.noise}")`,backgroundPosition:`${Math.floor(rnd(n)*256)}px ${Math.floor(rnd(n+1)*256)}px`,opacity:P.grain??.05,mixBlendMode:'overlay'})}
 await Promise.all([...stage.querySelectorAll('img')].map(i=>i.decode().catch(()=>{throw new Error('cannot load '+i.src)})))};
(()=>{const c=document.createElement('canvas');c.width=c.height=256;const x=c.getContext('2d'),d=x.createImageData(256,256);
 for(let i=0;i<d.data.length;i+=4){const v=rnd(i)*255;d.data[i]=d.data[i+1]=d.data[i+2]=v;d.data[i+3]=255}x.putImageData(d,0,0);window.noise=c.toDataURL()})();
~~~~

<!-- file: scripts/analyze.py -->
~~~~
#!/usr/bin/env python3
"""analyze.py VIDEO --work DIR [--tighten] [--transcribe]
Writes analysis.json (size, duration, pauses) and contact.jpg.
--tighten removes long pauses -> tight.mp4 (do this BEFORE writing the timeline).
--transcribe uses faster-whisper or whisper if installed."""
import argparse,json,os,re,subprocess as sp,math
ap=argparse.ArgumentParser();ap.add_argument('video');ap.add_argument('--work',required=True)
ap.add_argument('--tighten',action='store_true');ap.add_argument('--transcribe',action='store_true')
ap.add_argument('--noise',default='-32dB');ap.add_argument('--min-pause',type=float,default=.6);a=ap.parse_args()
os.makedirs(a.work,exist_ok=True)
def probe(v):
    j=json.loads(sp.check_output(['ffprobe','-v','error','-print_format','json','-show_streams','-show_format',v]))
    s=next(x for x in j['streams'] if x['codec_type']=='video')
    w,h=s['width'],s['height']
    rot=next((d.get('rotation',0) for d in s.get('side_data_list',[]) if 'rotation' in d),0)
    if abs(int(rot))%180==90: w,h=h,w
    n,d=map(int,s['r_frame_rate'].split('/'))
    return dict(width=w,height=h,fps=round(n/d,3),duration=float(j['format']['duration']),
                audio=any(x['codec_type']=='audio' for x in j['streams']))
def pauses(v):
    r=sp.run(['ffmpeg','-i',v,'-vn','-af',f'silencedetect=noise={a.noise}:d={a.min_pause}','-f','null','-'],capture_output=True,text=True).stderr
    s=[float(x) for x in re.findall(r'silence_start: (-?[\d.]+)',r)];e=[float(x) for x in re.findall(r'silence_end: ([\d.]+)',r)]
    e+=[probe(v)['duration']]*(len(s)-len(e));return [[max(0,x),y] for x,y in zip(s,e)]
src=a.video;info=probe(src);ps=pauses(src) if info['audio'] else []
if a.tighten and ps:
    keep=[];cur=0
    for s,e in ps:
        if s+.15>cur: keep.append((cur,s+.15))
        cur=max(cur,e-.15)
    if info['duration']-cur>.1: keep.append((cur,info['duration']))
    f=''.join(f'[0:v]trim={s}:{e},setpts=PTS-STARTPTS[v{i}];[0:a]atrim={s}:{e},asetpts=PTS-STARTPTS,afade=t=in:d=0.015[a{i}];' for i,(s,e) in enumerate(keep))
    f+=''.join(f'[v{i}][a{i}]' for i in range(len(keep)))+f'concat=n={len(keep)}:v=1:a=1[v][a]'
    src=os.path.join(a.work,'tight.mp4')
    sp.run(['ffmpeg','-y','-v','error','-i',a.video,'-filter_complex',f,'-map','[v]','-map','[a]','-c:v','libx264','-crf','16','-preset','veryfast','-c:a','aac','-b:a','192k',src],check=True)
    info=probe(src);ps=pauses(src)
step=max(info['duration']/30,.5);rows=math.ceil(info['duration']/step/5)
sp.run(['ffmpeg','-y','-v','error','-i',src,'-vf',f'fps=1/{step},scale=384:-2,tile=5x{rows}','-frames:v','1',os.path.join(a.work,'contact.jpg')],check=True)
speech=[];cur=0
for s,e in ps+[[info['duration']]*2]:
    if s-cur>.2: speech.append([round(cur,2),round(s,2)])
    cur=e
out=dict(source=os.path.abspath(src),**info,contact_step=step,pauses=ps,speech=speech)
if a.transcribe:
    try:
        from faster_whisper import WhisperModel
        segs,_=WhisperModel('small',compute_type='int8').transcribe(src,word_timestamps=True)
        out['words']=[[round(w.start,2),round(w.end,2),w.word.strip()] for s in segs for w in s.words]
    except Exception as e1:
        try:
            import whisper
            r=whisper.load_model('small').transcribe(src,word_timestamps=True)
            out['words']=[[round(w['start'],2),round(w['end'],2),w['word'].strip()] for s in r['segments'] for w in s['words']]
        except Exception as e2: out['transcribe_error']=f'{e1} | {e2}'
json.dump(out,open(os.path.join(a.work,'analysis.json'),'w'),ensure_ascii=False,indent=1)
print(json.dumps({k:v for k,v in out.items() if k!='words'},ensure_ascii=False));print('words:',len(out.get('words',[])))
~~~~

<!-- file: scripts/render.py -->
~~~~
#!/usr/bin/env python3
"""render.py timeline.json [--stills 1.2,5] [--preview] [--budget 270] -o out.mp4
Resumable: stops before --budget seconds; run the same command again until it prints DONE."""
import argparse,json,os,subprocess as sp,sys,time,pathlib,hashlib,glob,shutil
ap=argparse.ArgumentParser();ap.add_argument('timeline');ap.add_argument('-o',default='edited.mp4')
ap.add_argument('--stills');ap.add_argument('--preview',action='store_true');ap.add_argument('--budget',type=float,default=270)
a=ap.parse_args();T0=time.time()
tl=pathlib.Path(a.timeline).resolve();base=tl.parent;p=json.loads(tl.read_text())
def path(s):
    q=(base/s).resolve()
    if not q.is_file(): sys.exit(f'missing asset: {s}')
    return q
src=path(p['source'])
dur=float(sp.check_output(['ffprobe','-v','error','-show_entries','format=duration','-of','csv=p=0',str(src)]))
W,H=p.get('width',1920),p.get('height',1080);fps=p.get('fps',30)
if a.preview: W,H,fps=W//2,H//2,15
sc=p['scenes']
if not sc or sc[0]['start']>0.001: sys.exit('first scene must start at 0')
for x,y in zip(sc,sc[1:]):
    if abs(x['end']-y['start'])>.002: sys.exit(f"gap/overlap between scenes at {x['end']} / {y['start']}")
if abs(sc[-1]['end']-dur)>.25: sys.exit(f"last scene ends {sc[-1]['end']} but video is {dur:.2f}s")
def uri(o):
    if isinstance(o,dict): return {k:(path(v).as_uri() if k in('image','src') and isinstance(v,str) else [path(i).as_uri() for i in v] if k=='images' else uri(v)) for k,v in o.items()}
    if isinstance(o,list): return [uri(i) for i in o]
    return o
def sig(*x): return hashlib.md5(json.dumps(x,sort_keys=True).encode()).hexdigest()[:10]
work=base/'_render';frames=work/f'src_{sig(str(src),src.stat().st_mtime,W,H,fps)}'
if not (frames/'ok').exists():
    shutil.rmtree(frames,ignore_errors=True);frames.mkdir(parents=True)
    sp.run(['ffmpeg','-v','error','-i',str(src),'-vf',f'fps={fps},scale={W}:{H}:force_original_aspect_ratio=increase,crop={W}:{H}','-q:v','3',str(frames/'%06d.jpg')],check=True)
    (frames/'ok').touch()
n=len(glob.glob(str(frames/'*.jpg')));total=round(dur*fps)
engine=pathlib.Path(__file__).resolve().parent.parent/'assets'/'engine.html'
data=uri(p);data.update(width=W,height=H,fps=fps,frames=frames.as_uri(),nframes=n)
out=work/f'out_{sig(p,W,H,fps,(engine.parent/"engine.js").read_text(),frames.name)}';out.mkdir(parents=True,exist_ok=True)
from playwright.sync_api import sync_playwright
with sync_playwright() as pw:
    br=pw.chromium.launch(args=['--allow-file-access-from-files']);pg=br.new_page(viewport=dict(width=W,height=H))
    pg.goto(engine.as_uri());pg.evaluate('p=>setup(p)',data)
    if a.stills:
        for t in map(float,a.stills.split(',')):
            pg.evaluate('t=>seek(t)',t);pg.screenshot(path=str(base/f'still_{t:g}.jpg'),type='jpeg',quality=85);print(base/f'still_{t:g}.jpg')
        sys.exit()
    for i in range(total):
        f=out/f'{i:06d}.jpg'
        if f.exists(): continue
        if time.time()-T0>a.budget: print(f'PARTIAL {len(list(out.glob("*.jpg")))}/{total} - run again');sys.exit()
        pg.evaluate('t=>seek(t)',i/fps);tmp=out/'tmp.part';pg.screenshot(path=str(tmp),type='jpeg',quality=92);tmp.rename(f)
    br.close()
if time.time()-T0>a.budget-60: print('frames complete - run again to encode');sys.exit()
silent=work/'video.mp4'
sp.run(['ffmpeg','-y','-v','error','-framerate',str(fps),'-i',str(out/'%06d.jpg'),'-c:v','libx264','-pix_fmt','yuv420p','-crf','18','-preset','veryfast',str(silent)],check=True)
sp.run([sys.executable,str(pathlib.Path(__file__).parent/'audio.py'),str(tl),str(silent),str(pathlib.Path(a.o).resolve())],check=True)
print('DONE',a.o)
~~~~

<!-- file: scripts/audio.py -->
~~~~
#!/usr/bin/env python3
"""audio.py timeline.json silent_video out.mp4 : original voice + synthesised SFX + optional ducked music."""
import json,sys,subprocess as sp,wave,pathlib,numpy as np
tl=pathlib.Path(sys.argv[1]);p=json.loads(tl.read_text());base=tl.parent;SR=48000
src=str(base/p['source']);video,out=sys.argv[2],sys.argv[3]
dur=p['scenes'][-1]['end'];mix=np.zeros(int(dur*SR)+SR);rng=np.random.default_rng(7)
def tone(f,d): return np.sin(2*np.pi*np.cumsum(f)/SR)
def sfx(k):
    def t(d): return np.arange(int(d*SR))/SR
    if k=='whoosh':
        x=t(.45);y=rng.standard_normal(len(x));w=np.linspace(60,6,len(x)).astype(int)
        c=np.concatenate([[0],np.cumsum(y)]);i=np.arange(len(x));lo=np.maximum(0,i-w)
        return (c[i+1]-c[lo])/(i+1-lo)*np.sin(np.pi*x/.45)**2*1.6
    if k=='pop': x=t(.12);return tone(np.linspace(650,250,len(x)),.12)*np.exp(-x*35)
    if k=='click': x=t(.03);return rng.standard_normal(len(x))*np.exp(-x*220)*.6
    if k=='impact': x=t(.6);return tone(np.linspace(110,38,len(x)),.6)*np.exp(-x*7)*1.4
    if k=='riser': x=t(.9);return tone(np.linspace(200,1300,len(x)),.9)*(x/.9)**2*np.clip((.9-x)*30,0,1)*.6
    raise SystemExit('unknown sfx '+k)
def add(k,at,g=.16):
    s=sfx(k)*g;i=int(max(0,at)*SR);s=s[:max(0,len(mix)-i)];mix[i:i+len(s)]+=s
AUTO={'cards':'pop','stacks':'click','bignumber':'impact','montage':'click','title':'impact'}
if p.get('auto_sfx',True):
    for s in p['scenes']:
        if s.get('transition','cut')!='cut': add('whoosh',s['start']-.08,.14)
        if s['type'] in AUTO: add(AUTO[s['type']],s['start']+.18,.13)
for e in p.get('sfx',[]): add(e['type'],e['at'],e.get('gain',.16))
wav=str(pathlib.Path(video).with_suffix('.sfx.wav'))
with wave.open(wav,'wb') as w:
    w.setnchannels(1);w.setsampwidth(2);w.setframerate(SR);w.writeframes((np.clip(mix,-1,1)*32767).astype('<i2').tobytes())
has=bool(sp.check_output(['ffprobe','-v','error','-select_streams','a','-show_entries','stream=index','-of','csv=p=0',src]).strip())
inp=['-i',video,'-i',wav];labels=['[1:a]'];f=''
if has: inp+=['-i',src];f+='[2:a]aresample=48000,asplit=2[voice][key];';labels.append('[voice]')
if p.get('music'):
    idx=inp.count('-i');inp+=['-stream_loop','-1','-i',str(base/p['music'])]
    f+=f'[{idx}:a]aresample=48000,volume={p.get("music_volume",.12)}[m];'
    if has: f+='[m][key]sidechaincompress=threshold=0.03:ratio=6:release=400[duck];';labels.append('[duck]')
    else: labels.append('[m]')
elif has: f+='[key]anullsink;'
f+=''.join(labels)+f'amix=inputs={len(labels)}:duration=longest:normalize=0,alimiter=limit=0.95[a]'
sp.run(['ffmpeg','-y','-v','error',*inp,'-filter_complex',f,'-map','0:v','-map','[a]','-c:v','copy','-c:a','aac','-b:a','192k','-t',str(dur),out],check=True)
~~~~
