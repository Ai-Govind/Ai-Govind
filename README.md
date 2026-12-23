<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Govind Thakur | AI Agent Engineer, Architect of Brytico</title>
<style>
:root{--bg:#050817;--ink:#eef5ff;--dim:#93a6cc;--cy:#5ee7ff;--vi:#9b7bff;--am:#ffb457;--line:#23305a}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ink);font:17px/1.65 "Segoe UI",system-ui,sans-serif;overflow-x:hidden}
canvas{position:fixed;inset:0;width:100%;height:100%;z-index:-1}
main{max-width:1040px;margin:auto;padding:0 22px}
header{min-height:100vh;display:flex;flex-direction:column;justify-content:center}
h1{font-size:clamp(3rem,11vw,7.5rem);line-height:.98;letter-spacing:-.04em;background:linear-gradient(100deg,var(--ink),var(--cy),var(--vi),var(--ink));background-size:300%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 9s linear infinite}
@keyframes shine{to{background-position:300%}}
#type{font-size:clamp(1.15rem,3vw,1.7rem);color:var(--cy);min-height:3.4em;margin:22px 0}
h2{font-size:clamp(1.7rem,4vw,2.6rem);line-height:1.2;margin-bottom:18px}
section{padding:80px 0}
p{max-width:68ch;color:var(--dim)}
nav{display:flex;flex-wrap:wrap;gap:12px}
a{color:var(--cy)}
a:focus-visible,button:focus-visible{outline:2px solid var(--am);outline-offset:3px}
.btn,button{font:inherit;cursor:pointer;text-decoration:none;color:var(--ink);border:1px solid var(--vi);border-radius:8px;padding:10px 20px;background:#0c1230cc;transition:.25s}
.btn:hover,button:hover,button[aria-pressed=true]{border-color:var(--cy);box-shadow:0 0 24px #5ee7ff66}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:18px;margin-top:30px}
.panel{background:linear-gradient(160deg,#111a3fe6,#090e24e6);border:1px solid var(--line);border-radius:14px;padding:24px;transition:transform .15s,border-color .3s}
.panel:hover{border-color:var(--cy)}
.panel h3{margin-bottom:8px}
.panel small{display:block;margin-top:14px;color:var(--am)}
.steps{display:flex;flex-wrap:wrap;gap:10px;margin:24px 0}
#out{border-left:3px solid var(--cy);min-height:130px}
#out strong{font-size:1.4rem;display:block}
footer{text-align:center;padding:90px 0}
footer p{margin:0 auto 24px}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<canvas aria-hidden="true"></canvas>
<main>
<header>
  <h1>Govind<br>Thakur</h1>
  <div id="type">AI agents that understand, verify and act</div>
  <p>AI Engineer, Full-Stack Developer and architect of Brytico, an AI operations layer for customer conversations.</p><br>
  <nav>
    <a class="btn" href="https://www.linkedin.com/in/govind-ai-expert/">Discuss a project</a>
    <a class="btn" href="#architecture">Agent architecture</a>
    <a class="btn" href="#engineering-notes">Engineering notes</a>
    <a class="btn" href="https://brytico.com">Product demo</a>
  </nav>
</header>

<section>
  <h2>What happens after someone clicks your ad?</h2>
  <p>I build the software between that first click and a sale. A visitor asks a question, a sales rep needs context, and someone has to keep the CRM up to date. I connect those steps across websites, messaging apps and internal tools.</p>
  <div class="grid">
    <article class="panel"><h3>Capture demand</h3><p>Web forms and AI agents that qualify inquiries and route leads to sales.</p><small>Measure: qualified leads per visitor</small></article>
    <article class="panel"><h3>Help buyers choose</h3><p>Multilingual assistants that search a catalog by budget, availability and preferences.</p><small>Measure: product inquiries that become orders</small></article>
    <article class="panel"><h3>Improve follow-up</h3><p>CRM updates, reminders and handoffs with conversation summaries.</p><small>Measure: leads awaiting a reply</small></article>
    <article class="panel"><h3>Support a growing team</h3><p>Internal search over company documents and tools for repetitive tasks.</p><small>Measure: time to resolve a request</small></article>
  </div>
</section>

<section id="architecture">
  <h2>Agent architecture, shipped in Brytico</h2>
  <p>General-purpose agents need to understand, check facts, take action, remember and know when to stop. These are the problems I work on in a real product.</p>
  <div class="grid">
    <article class="panel"><h3>Understand context</h3><p>Seven conversation layers read emotion, sales stage, objections, style and culture across Hindi, Nepali, Hinglish and English.</p></article>
    <article class="panel"><h3>Verify before claiming</h3><p>An evidence gate checks business-critical claims such as prices, stock, dates and policies, or sends them to a person.</p></article>
    <article class="panel"><h3>Act, not only chat</h3><p>A conversation can end as a booking, order, qualified lead or business record.</p></article>
    <article class="panel"><h3>Remember across channels</h3><p>Shared memory carries context across WhatsApp, website chat, Instagram and Telegram.</p></article>
    <article class="panel"><h3>Route across models</h3><p>Text, embeddings, vision, speech and voice tasks are routed to supported AI providers by capability.</p></article>
    <article class="panel"><h3>Keep humans in charge</h3><p>Frustration, low confidence and critical actions can pause the AI and alert the owner.</p></article>
  </div>
</section>

<section id="engineering-notes">
  <h2>Follow one request through the system</h2>
  <p>Example: a shopper sends a photo and asks, “Do you have this in blue under ₹1,500?”</p>
  <div class="steps">
    <button>Understand</button><button>Retrieve</button><button>Respond</button><button>Follow through</button>
  </div>
  <div class="panel" id="out" aria-live="polite"></div>
</section>

<section>
  <h2>Experience</h2>
  <h3>AI Automation Engineer</h3>
  <p>Freelance, remote, April 2024 to present</p>
  <p>I build generative AI applications in Python and Node.js. I integrate large language models (LLMs) from OpenAI, Anthropic and Google with business tools through REST APIs and webhooks. My work covers multilingual customer support, lead qualification and CRM automation.</p>
</section>

<section>
  <h2>Technical skills</h2>
  <div class="grid">
    <article class="panel"><h3>Applied AI</h3><p>Retrieval-augmented generation (RAG), semantic search, tool calling, structured outputs and multimodal AI</p></article>
    <article class="panel"><h3>Full-stack development</h3><p>Python, JavaScript, Node.js, React, SQL, PostgreSQL and Docker</p></article>
    <article class="panel"><h3>Integrations</h3><p>WhatsApp Cloud API, CRM systems, Google Calendar and Google Sheets</p></article>
  </div>
</section>

<section>
  <h2>Selected work</h2>
  <div class="grid">
    <article class="panel"><h3><a href="https://brytico.com">Brytico</a></h3><p>An AI operations layer for website scheduling and customer messaging that connects inquiries to Google Calendar, Google Sheets and follow-up records. <a href="https://brytico.com/about">Read the architect profile</a>.</p></article>
    <article class="panel"><h3><a href="https://www.linkedin.com/feed/update/urn:li:activity:7476307047777529856/">How I think about retrieval</a></h3><p>A practical look at grounding AI answers in company data.</p></article>
  </div>
</section>

<footer>
  <h2>Where do customers drop off in your business?</h2>
  <a class="btn" href="https://www.linkedin.com/in/govind-ai-expert/">Tell me on LinkedIn</a>
</footer>
</main>

<script>
const calm = matchMedia('(prefers-reduced-motion: reduce)').matches;

// Neural network background: nodes link up and follow the pointer
const c = document.querySelector('canvas'), x = c.getContext('2d');
let W, H, nodes = [], mouse = {x:-999, y:-999};
function size(){
  W = c.width = innerWidth; H = c.height = innerHeight;
  nodes = Array.from({length: Math.min(110, W*H/11000|0)}, () => ({
    x: Math.random()*W, y: Math.random()*H,
    vx: (Math.random()-.5)*.5, vy: (Math.random()-.5)*.5
  }));
}
function line(a, b, max, rgb){
  const d = Math.hypot(a.x-b.x, a.y-b.y);
  if (d > max) return;
  x.strokeStyle = `rgba(${rgb},${(1-d/max)*.5})`;
  x.beginPath(); x.moveTo(a.x,a.y); x.lineTo(b.x,b.y); x.stroke();
}
function draw(){
  x.clearRect(0,0,W,H);
  nodes.forEach((n,i) => {
    n.x += n.vx; n.y += n.vy;
    if (n.x<0 || n.x>W) n.vx *= -1;
    if (n.y<0 || n.y>H) n.vy *= -1;
    for (let j=i+1; j<nodes.length; j++) line(n, nodes[j], 120, '155,123,255');
    line(n, mouse, 190, '94,231,255');
    x.fillStyle = '#5ee7ff';
    x.fillRect(n.x-1, n.y-1, 2.5, 2.5);
  });
  if (!calm) requestAnimationFrame(draw);
}
addEventListener('resize', () => { size(); if (calm) draw(); });
addEventListener('pointermove', e => mouse = {x:e.clientX, y:e.clientY});
size(); draw();

// Typing headline
const el = document.getElementById('type');
const lines = ['AI agents that understand, verify and act','Grounded answers, real actions','Human oversight built in'];
let l = 0, k = 0, dir = 1;
function type(){
  k += dir;
  el.textContent = lines[l].slice(0,k) + '▍';
  let wait = dir > 0 ? 55 : 25;
  if (k === lines[l].length){ dir = -1; wait = 1800; }
  else if (k === 0){ dir = 1; l = (l+1) % lines.length; }
  setTimeout(type, wait);
}
if (!calm) type();

// Clickable pipeline, auto-advances until the visitor picks a step
const info = [
  ['Understand','Read the image and extract the color and budget as structured fields.'],
  ['Retrieve','Find similar products with semantic search. Apply price and stock filters against the catalog.'],
  ['Respond','Reply with verified options. Ask a clarifying question if the match is uncertain.'],
  ['Follow through','Pass the selected item and constraints to sales so the shopper never has to start over.']
];
const btns = [...document.querySelectorAll('.steps button')], out = document.getElementById('out');
let step = 0;
function show(i){
  step = i;
  btns.forEach((b,j) => b.setAttribute('aria-pressed', i===j));
  out.innerHTML = `<strong>${info[i][0]}</strong><p>${info[i][1]}</p>`;
}
const auto = calm ? 0 : setInterval(() => show((step+1)%4), 3500);
btns.forEach((b,i) => b.onclick = () => { clearInterval(auto); show(i); });
show(0);

// 3D tilt on panels
if (!calm) document.querySelectorAll('.grid .panel').forEach(p => {
  p.onpointermove = e => {
    const r = p.getBoundingClientRect();
    const dx = (e.clientX-r.left)/r.width-.5, dy = (e.clientY-r.top)/r.height-.5;
    p.style.transform = `perspective(700px) rotateY(${dx*10}deg) rotateX(${-dy*10}deg)`;
  };
  p.onpointerleave = () => p.style.transform = '';
});
</script>
</body>
</html>
