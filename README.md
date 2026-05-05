
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Gemini Clone</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/lucide@latest"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
<style>
  body { font-family: 'Google Sans','Inter',system-ui,sans-serif; color:#1f1f1f; background:#fff; }
  .gem-grad-text { background:linear-gradient(90deg,#4285F4 0%,#9B72CB 35%,#D96570 70%,#F2A83B 100%);
                   -webkit-background-clip:text; background-clip:text; -webkit-text-fill-color:transparent; }
  .gem-grad-bg { background:linear-gradient(135deg,#4285F4,#9B72CB,#D96570,#F2A83B); }
  .scrollbar-thin::-webkit-scrollbar { width:8px; }
  .scrollbar-thin::-webkit-scrollbar-thumb { background:#c7ced8; border-radius:999px; }
  ::selection { background:#d3e3fd; color:#0b57d0; }
  @keyframes dotBounce { 0%,80%,100%{ transform:translateY(0); opacity:.4 } 40%{ transform:translateY(-4px); opacity:1 } }
  .dot { animation:dotBounce 1.2s infinite ease-in-out; }
  textarea { font-family:inherit; }
  pre.code { background:#0b1020; color:#e6edf3; border-radius:12px; padding:14px;
             overflow-x:auto; font-family:'JetBrains Mono',Menlo,monospace; font-size:13px; line-height:1.6; }
  .hidden-real { display:none !important; }
</style>
</head>
<body class="h-screen overflow-hidden">

<div class="flex w-full h-screen">

  <!-- SIDEBAR -->
  <aside id="sidebar" class="bg-[#f0f4f9] flex flex-col transition-[width] duration-200" style="width:260px;">
    <div class="flex items-center justify-between h-16 px-3">
      <button id="toggleSidebar" class="w-10 h-10 rounded-full hover:bg-[#e1e7ef] flex items-center justify-center">
        <i data-lucide="menu" class="w-5 h-5"></i>
      </button>
    </div>
    <div class="px-3">
      <button id="newChatBtn" class="flex items-center gap-3 rounded-full bg-[#dde3ea] hover:bg-[#d2dae3] text-sm font-medium px-4 h-10 w-full">
        <i data-lucide="pen-square" class="w-[18px] h-[18px]"></i>
        <span class="label">New chat</span>
      </button>
    </div>
    <nav class="px-3 mt-2 space-y-1" id="navList">
      <button data-tab="chat" class="nav-item flex items-center gap-3 px-3 h-10 rounded-full w-full text-sm bg-[#d3e3fd] text-[#0b57d0]">
        <i data-lucide="messages-square" class="w-[18px] h-[18px]"></i><span class="label">Chat</span>
      </button>
      <button data-tab="gems" class="nav-item flex items-center gap-3 px-3 h-10 rounded-full w-full text-sm hover:bg-[#e9eef6]">
        <i data-lucide="sparkles" class="w-[18px] h-[18px]"></i><span class="label">Explore Gems</span>
      </button>
      <button data-tab="humanizer" class="nav-item flex items-center gap-3 px-3 h-10 rounded-full w-full text-sm hover:bg-[#e9eef6]">
        <i data-lucide="wand-2" class="w-[18px] h-[18px]"></i><span class="label">Humanizer</span>
      </button>
      <button data-tab="detector" class="nav-item flex items-center gap-3 px-3 h-10 rounded-full w-full text-sm hover:bg-[#e9eef6]">
        <i data-lucide="scan-search" class="w-[18px] h-[18px]"></i><span class="label">AI Detector</span>
      </button>
    </nav>

    <div id="recentList" class="flex-1 overflow-y-auto mt-3 px-3 pb-4 scrollbar-thin">
      <div class="px-3 py-2 text-xs font-medium text-[#444746] label">Recent</div>
      <div id="recentItems" class="space-y-0.5"></div>
    </div>

    <div class="px-3 py-3 border-t border-[#e1e7ef]">
      <button class="nav-item flex items-center gap-3 px-3 h-10 rounded-full w-full text-sm hover:bg-[#e9eef6]">
        <i data-lucide="settings" class="w-[18px] h-[18px]"></i><span class="label">Settings & help</span>
      </button>
    </div>
  </aside>

  <!-- MAIN -->
  <main class="flex-1 min-w-0 flex flex-col">
    <!-- TOPBAR -->
    <div class="flex items-center justify-between h-16 px-4 bg-white">
      <div class="relative">
        <button id="modelBtn" class="flex items-center gap-1 px-3 h-10 rounded-lg hover:bg-[#f1f3f4] text-[#444746]">
          <span class="text-lg font-medium">Gemini</span>
          <span id="modelLabel" class="text-lg text-[#5f6368]">2.5 Flash</span>
          <i data-lucide="chevron-down" class="w-4 h-4"></i>
        </button>
        <div id="modelMenu" class="hidden absolute left-0 mt-2 w-80 bg-white border border-[#e1e7ef] rounded-xl shadow-lg z-20 p-2">
          <div class="px-3 py-2 text-xs text-[#5f6368] font-medium">Choose your model</div>
          <button data-model="2.5 Flash" class="model-opt w-full text-left px-3 py-2 rounded-lg hover:bg-[#f1f3f4]">
            <div class="text-sm font-medium">2.5 Flash</div>
            <div class="text-xs text-[#5f6368]">Fast all-around help</div>
          </button>
          <button data-model="2.5 Pro" class="model-opt w-full text-left px-3 py-2 rounded-lg hover:bg-[#f1f3f4]">
            <div class="text-sm font-medium flex items-center gap-2">2.5 Pro
              <span class="text-[10px] px-1.5 py-0.5 rounded bg-amber-100 text-amber-700 font-semibold">PRO</span></div>
            <div class="text-xs text-[#5f6368]">Reasoning, math and code</div>
          </button>
          <button data-model="2.0 Flash" class="model-opt w-full text-left px-3 py-2 rounded-lg hover:bg-[#f1f3f4]">
            <div class="text-sm font-medium">2.0 Flash</div>
            <div class="text-xs text-[#5f6368]">Legacy balanced model</div>
          </button>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <button class="hidden sm:flex items-center gap-2 px-3 h-9 rounded-full text-xs border border-[#e1e7ef] hover:bg-[#f1f3f4] text-[#0b57d0] font-medium">
          <span class="w-[18px] h-[18px] rounded-sm gem-grad-bg"></span> Try Gemini Advanced
        </button>
        <button class="w-10 h-10 rounded-full hover:bg-[#f1f3f4] flex items-center justify-center text-[#444746]">
          <i data-lucide="sliders-horizontal" class="w-5 h-5"></i>
        </button>
        <div class="w-9 h-9 rounded-full flex items-center justify-center text-white text-sm font-medium" style="background:#1f6feb;">A</div>
      </div>
    </div>

    <!-- CHAT TAB -->
    <section data-pane="chat" class="flex-1 flex flex-col overflow-hidden">
      <div id="chatScroll" class="flex-1 overflow-y-auto">
        <div id="hero" class="max-w-3xl mx-auto w-full px-4 pt-16 pb-10">
          <h1 class="text-5xl sm:text-6xl leading-tight font-medium tracking-tight gem-grad-text">Hello, Alex</h1>
          <p class="text-2xl text-[#9aa0a6] mt-1">How can I help you today?</p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mt-10" id="suggestCards"></div>
        </div>
        <div id="messages" class="max-w-3xl w-full mx-auto px-4 pt-6 pb-8 hidden-real"></div>
      </div>

      <!-- PROMPT -->
      <div class="pb-4 pt-2 bg-white">
        <div class="w-full max-w-3xl mx-auto px-4">
          <div class="rounded-3xl bg-[#f0f4f9] focus-within:bg-[#eaeff6] px-4 pt-3 pb-2">
            <textarea id="prompt" rows="1" placeholder="Ask Gemini"
              class="w-full resize-none bg-transparent outline-none text-[15px] placeholder:text-[#5f6368] leading-6 max-h-[220px]"></textarea>
            <div class="flex items-center justify-between mt-1">
              <div class="flex items-center gap-1">
                <button class="w-10 h-10 rounded-full hover:bg-[#dde3ea] flex items-center justify-center text-[#444746]"><i data-lucide="plus" class="w-5 h-5"></i></button>
                <button class="hidden sm:flex items-center gap-2 px-3 h-9 rounded-full text-xs border border-[#dadce0] text-[#444746] hover:bg-[#dde3ea]"><i data-lucide="telescope" class="w-4 h-4"></i>Deep Research</button>
                <button class="hidden sm:flex items-center gap-2 px-3 h-9 rounded-full text-xs border border-[#dadce0] text-[#444746] hover:bg-[#dde3ea]"><i data-lucide="image" class="w-4 h-4"></i>Canvas</button>
              </div>
              <div class="flex items-center gap-1">
                <button class="w-10 h-10 rounded-full hover:bg-[#dde3ea] flex items-center justify-center text-[#444746]"><i data-lucide="mic" class="w-5 h-5"></i></button>
                <button id="sendBtn" disabled class="w-10 h-10 rounded-full bg-[#dde3ea] text-[#9aa0a6] flex items-center justify-center cursor-not-allowed">
                  <i data-lucide="audio-lines" class="w-5 h-5" id="sendIcon"></i>
                </button>
              </div>
            </div>
          </div>
          <p class="text-xs text-[#5f6368] text-center mt-2">Gemini can make mistakes, so double-check it</p>
        </div>
      </div>
    </section>

    <!-- HUMANIZER TAB -->
    <section data-pane="humanizer" class="flex-1 overflow-y-auto hidden-real">
      <div class="max-w-5xl mx-auto px-6 pt-10 pb-16">
        <div class="flex items-center gap-3 mb-2">
          <span class="w-10 h-10 rounded-xl flex items-center justify-center text-white" style="background:linear-gradient(135deg,#4285F4,#9B72CB);"><i data-lucide="wand-2" class="w-5 h-5"></i></span>
          <h1 class="text-2xl font-medium">Humanizer</h1>
        </div>
        <p class="text-sm text-[#5f6368] mb-6">Rewrite AI-sounding text into something natural and human.</p>
        <div class="flex flex-wrap gap-2 mb-4" id="toneRow">
          <button data-tone="Natural" class="tone px-3 h-8 rounded-full text-xs bg-[#0b57d0] text-white">Natural</button>
          <button data-tone="Casual" class="tone px-3 h-8 rounded-full text-xs border border-[#dadce0] hover:bg-[#f1f3f4]">Casual</button>
          <button data-tone="Confident" class="tone px-3 h-8 rounded-full text-xs border border-[#dadce0] hover:bg-[#f1f3f4]">Confident</button>
          <button data-tone="Friendly" class="tone px-3 h-8 rounded-full text-xs border border-[#dadce0] hover:bg-[#f1f3f4]">Friendly</button>
          <button data-tone="Academic" class="tone px-3 h-8 rounded-full text-xs border border-[#dadce0] hover:bg-[#f1f3f4]">Academic</button>
        </div>
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <div class="rounded-2xl border border-[#e1e7ef]">
            <div class="flex items-center justify-between px-4 h-11 border-b border-[#eef1f4]"><span class="text-xs text-[#5f6368]">Original</span></div>
            <textarea id="humInput" placeholder="Paste AI-generated text..." class="w-full min-h-[300px] p-4 text-sm leading-7 outline-none resize-y bg-transparent"></textarea>
          </div>
          <div class="rounded-2xl border border-[#e1e7ef] bg-[#fafbfc]">
            <div class="flex items-center justify-between px-4 h-11 border-b border-[#eef1f4]"><span class="text-xs text-[#5f6368]">Humanized</span></div>
            <div id="humOutput" class="p-4 min-h-[300px] text-sm leading-7 whitespace-pre-wrap text-[#9aa0a6]">Your humanized text will appear here.</div>
          </div>
        </div>
        <div class="flex justify-end mt-5">
          <button id="humBtn" class="flex items-center gap-2 px-5 h-11 rounded-full bg-[#0b57d0] text-white text-sm font-medium hover:bg-[#0a4dba]">
            <i data-lucide="wand-2" class="w-4 h-4"></i>Humanize
          </button>
        </div>
      </div>
    </section>

    <!-- DETECTOR TAB -->
    <section data-pane="detector" class="flex-1 overflow-y-auto hidden-real">
      <div class="max-w-5xl mx-auto px-6 pt-10 pb-16">
        <div class="flex items-center gap-3 mb-2">
          <span class="w-10 h-10 rounded-xl flex items-center justify-center text-white" style="background:linear-gradient(135deg,#0b57d0,#9B72CB);"><i data-lucide="scan-search" class="w-5 h-5"></i></span>
          <h1 class="text-2xl font-medium">AI Detector</h1>
        </div>
        <p class="text-sm text-[#5f6368] mb-6">Estimate how AI-generated a piece of text sounds. Best with 60+ words.</p>
        <div class="grid grid-cols-1 lg:grid-cols-[1fr_320px] gap-4">
          <div class="rounded-2xl border border-[#e1e7ef]">
            <div class="px-4 h-11 border-b border-[#eef1f4] flex items-center text-xs text-[#5f6368]">Text to analyze</div>
            <textarea id="detInput" placeholder="Paste an article, essay, or message..." class="w-full min-h-[340px] p-4 text-sm leading-7 outline-none resize-y bg-transparent"></textarea>
            <div class="flex justify-end px-4 pb-4">
              <button id="detBtn" class="flex items-center gap-2 px-5 h-11 rounded-full bg-[#0b57d0] text-white text-sm font-medium hover:bg-[#0a4dba]">
                <i data-lucide="bot" class="w-4 h-4"></i>Analyze
              </button>
            </div>
          </div>
          <div class="rounded-2xl border border-[#e1e7ef] bg-[#fafbfc] p-5">
            <div class="text-xs text-[#5f6368] mb-4">Detection result</div>
            <div class="flex items-center justify-center my-4">
              <div class="relative w-[140px] h-[140px]">
                <svg width="140" height="140" viewBox="0 0 140 140">
                  <circle cx="70" cy="70" r="56" stroke="#eceff3" stroke-width="10" fill="none"/>
                  <circle id="ring" cx="70" cy="70" r="56" stroke="#16a34a" stroke-width="10" fill="none"
                          stroke-dasharray="351.86" stroke-dashoffset="351.86" stroke-linecap="round"
                          transform="rotate(-90 70 70)" style="transition:stroke-dashoffset .7s, stroke .3s;"/>
                </svg>
                <div class="absolute inset-0 flex flex-col items-center justify-center">
                  <div id="scoreNum" class="text-3xl font-medium">0%</div>
                  <div class="text-[11px] text-[#5f6368]">AI likelihood</div>
                </div>
              </div>
            </div>
            <div id="verdict" class="text-center text-xs text-[#9aa0a6] mb-4">Run analysis to see verdict</div>
          </div>
        </div>
      </div>
    </section>

    <!-- GEMS TAB -->
    <section data-pane="gems" class="flex-1 overflow-y-auto hidden-real">
      <div class="max-w-5xl mx-auto px-6 pt-10 pb-16">
        <div class="flex items-center gap-2 mb-2"><i data-lucide="sparkles" class="w-5 h-5 text-[#0b57d0]"></i>
          <h1 class="text-2xl font-medium">Explore Gems</h1></div>
        <p class="text-sm text-[#5f6368] mb-6">Pre-made experts for common tasks.</p>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4" id="gemsGrid"></div>
      </div>
    </section>
  </main>
</div>

<script>
  // ---------- DATA ----------
  const SUGGESTIONS = [
    { icon:'sparkles', color:'text-blue-500', text:'Suggest beautiful walks in Kyoto, Japan during cherry blossom season' },
    { icon:'code-2', color:'text-emerald-500', text:'Write a Python script that organizes my downloads folder by file type' },
    { icon:'graduation-cap', color:'text-amber-500', text:'Explain quantum entanglement to a curious 10-year-old' },
    { icon:'pen-line', color:'text-rose-500', text:'Draft a heartfelt thank-you note to my mentor' },
  ];
  const RECENT = [
    'Weekend trip itinerary in Kyoto','Refactor React useEffect into a custom hook',
    'Birthday message for my sister','Ideas for a coffee shop logo','Compare lithium-ion vs solid state',
  ];
  const GEMS = [
    {name:'Brainstormer', color:'#f59e0b', icon:'lightbulb'},
    {name:'Career guide', color:'#3b82f6', icon:'briefcase'},
    {name:'Coding partner', color:'#10b981', icon:'code-2'},
    {name:'Writing editor', color:'#ec4899', icon:'pen-line'},
  ];

  // ---------- HELPERS ----------
  const $ = (s, p=document) => p.querySelector(s);
  const $$ = (s, p=document) => Array.from(p.querySelectorAll(s));

  // ---------- INIT LISTS ----------
  const sCards = $('#suggestCards');
  SUGGESTIONS.forEach(s => {
    const b = document.createElement('button');
    b.className = 'text-left bg-[#f0f4f9] hover:bg-[#e9eef6] rounded-2xl p-4 h-[140px] flex flex-col justify-between';
    b.innerHTML = `<span class="text-sm leading-5">${s.text}</span>
      <span class="flex justify-end"><span class="w-9 h-9 rounded-full bg-white flex items-center justify-center">
      <i data-lucide="${s.icon}" class="w-[18px] h-[18px] ${s.color}"></i></span></span>`;
    b.onclick = () => sendPrompt(s.text);
    sCards.appendChild(b);
  });

  const recentItems = $('#recentItems');
  RECENT.forEach(t => {
    const d = document.createElement('div');
    d.className = 'pl-3 pr-1 h-9 rounded-full text-sm hover:bg-[#e9eef6] cursor-pointer flex items-center truncate label';
    d.textContent = t;
    recentItems.appendChild(d);
  });

  const gemsGrid = $('#gemsGrid');
  gemsGrid.innerHTML = `<button class="rounded-2xl border-2 border-dashed border-[#dadce0] hover:bg-[#f8fafc] p-5 h-[150px] flex flex-col justify-between text-left">
    <span class="w-10 h-10 rounded-full bg-[#f0f4f9] flex items-center justify-center"><i data-lucide="plus" class="w-5 h-5 text-[#0b57d0]"></i></span>
    <div><div class="text-sm font-medium">New Gem</div><div class="text-xs text-[#5f6368]">Build your own custom expert</div></div></button>`;
  GEMS.forEach(g => {
    const d = document.createElement('div');
    d.className = 'rounded-2xl bg-[#f0f4f9] hover:bg-[#e9eef6] p-5 h-[150px] flex flex-col justify-between cursor-pointer';
    d.innerHTML = `<span class="w-10 h-10 rounded-full flex items-center justify-center text-white" style="background:${g.color}"><i data-lucide="${g.icon}" class="w-5 h-5"></i></span>
      <div><div class="text-sm font-medium">${g.name}</div><div class="text-xs text-[#5f6368]">Tap to start a focused chat</div></div>`;
    gemsGrid.appendChild(d);
  });

  // ---------- SIDEBAR TOGGLE ----------
  let collapsed = false;
  $('#toggleSidebar').onclick = () => {
    collapsed = !collapsed;
    $('#sidebar').style.width = collapsed ? '72px' : '260px';
    $$('.label').forEach(el => el.classList.toggle('hidden-real', collapsed));
  };

  // ---------- TAB SWITCH ----------
  $$('#navList .nav-item').forEach(btn => {
    btn.onclick = () => {
      $$('#navList .nav-item').forEach(b => b.classList.remove('bg-[#d3e3fd]','text-[#0b57d0]'));
      $$('#navList .nav-item').forEach(b => b.classList.add('hover:bg-[#e9eef6]'));
      btn.classList.add('bg-[#d3e3fd]','text-[#0b57d0]');
      const tab = btn.dataset.tab;
      $$('section[data-pane]').forEach(s => s.classList.toggle('hidden-real', s.dataset.pane !== tab));
    };
  });

  // ---------- MODEL PICKER ----------
  $('#modelBtn').onclick = e => { e.stopPropagation(); $('#modelMenu').classList.toggle('hidden'); };
  document.addEventListener('click', () => $('#modelMenu').classList.add('hidden'));
  $$('.model-opt').forEach(b => b.onclick = e => {
    e.stopPropagation();
    $('#modelLabel').textContent = b.dataset.model;
    $('#modelMenu').classList.add('hidden');
  });

  // ---------- CHAT ----------
  const ta = $('#prompt');
  const sendBtn = $('#sendBtn');
  ta.addEventListener('input', () => {
    ta.style.height = 'auto';
    ta.style.height = Math.min(ta.scrollHeight, 220) + 'px';
    const has = ta.value.trim().length > 0;
    sendBtn.disabled = !has;
    sendBtn.className = has
      ? 'w-10 h-10 rounded-full bg-[#0b57d0] text-white hover:bg-[#0a4dba] flex items-center justify-center'
      : 'w-10 h-10 rounded-full bg-[#dde3ea] text-[#9aa0a6] flex items-center justify-center cursor-not-allowed';
    $('#sendIcon').setAttribute('data-lucide', has ? 'arrow-up' : 'audio-lines');
    lucide.createIcons();
  });
  ta.addEventListener('keydown', e => {
    if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); sendPrompt(ta.value); }
  });
  sendBtn.onclick = () => sendPrompt(ta.value);

  function mockReply(p) {
    const t = p.toLowerCase();
    if (/code|python|react|js|javascript/.test(t))
      return "Here is a quick approach:\n\n```\nfunction handle(){ console.log('working') }\nhandle();\n```\n\nWant me to expand?";
    if (/plan|trip|itinerary/.test(t))
      return "Sounds great. Starting plan:\n\n**Day 1** — arrival, light walk, local dinner.\n**Day 2** — main attractions, museum stop, evening view.\n**Day 3** — hidden gems and a relaxed cafe morning.";
    return `Thanks for asking. Here's a thoughtful take on "${p}":\n\nThis is a mocked response — wire up a real model to make it live.`;
  }

  function renderMd(text) {
    // code blocks
    let html = text.replace(/```([\s\S]*?)```/g, (_,c) => `<pre class="code">${c.replace(/^[a-z]+\n/i,'')}</pre>`);
    // bold
    html = html.replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>');
    // newlines
    return html.split(/\n/).map(l => l.trim() === '' ? '<br/>' : `<div>${l}</div>`).join('');
  }

  function sendPrompt(text) {
    const v = (text||'').trim(); if (!v) return;
    $('#hero').classList.add('hidden-real');
    $('#messages').classList.remove('hidden-real');
    const msgs = $('#messages');

    const u = document.createElement('div');
    u.className = 'mb-8 flex justify-end';
    u.innerHTML = `<div class="flex items-start gap-3 max-w-[85%]">
      <div class="bg-[#e8f0fe] px-4 py-3 rounded-3xl text-[15px] leading-7 whitespace-pre-wrap">${v}</div>
      <div class="w-8 h-8 rounded-full text-white text-sm flex items-center justify-center" style="background:#1f6feb;">A</div></div>`;
    msgs.appendChild(u);

    const loader = document.createElement('div');
    loader.className = 'mb-8 flex items-start gap-3';
    loader.innerHTML = `<div class="shrink-0 mt-0.5 w-7 h-7 rounded-full gem-grad-bg"></div>
      <div class="flex gap-1 mt-3"><span class="w-2 h-2 rounded-full bg-[#9aa0a6] dot"></span>
      <span class="w-2 h-2 rounded-full bg-[#9aa0a6] dot" style="animation-delay:.15s"></span>
      <span class="w-2 h-2 rounded-full bg-[#9aa0a6] dot" style="animation-delay:.3s"></span></div>`;
    msgs.appendChild(loader);
    $('#chatScroll').scrollTop = $('#chatScroll').scrollHeight;

    ta.value=''; ta.dispatchEvent(new Event('input'));

    setTimeout(() => {
      loader.remove();
      const r = document.createElement('div');
      r.className = 'mb-8 flex items-start gap-3';
      r.innerHTML = `<div class="shrink-0 mt-0.5 w-7 h-7 rounded-full gem-grad-bg"></div>
        <div class="flex-1 min-w-0 text-[15px] leading-7">${renderMd(mockReply(v))}</div>`;
      msgs.appendChild(r);
      $('#chatScroll').scrollTop = $('#chatScroll').scrollHeight;
    }, 800 + Math.random()*500);
  }

  $('#newChatBtn').onclick = () => {
    $('#messages').innerHTML = '';
    $('#messages').classList.add('hidden-real');
    $('#hero').classList.remove('hidden-real');
  };

  // ---------- HUMANIZER ----------
  $$('#toneRow .tone').forEach(b => b.onclick = () => {
    $$('#toneRow .tone').forEach(x => x.className = 'tone px-3 h-8 rounded-full text-xs border border-[#dadce0] hover:bg-[#f1f3f4]');
    b.className = 'tone px-3 h-8 rounded-full text-xs bg-[#0b57d0] text-white';
  });
  $('#humBtn').onclick = () => {
    const v = $('#humInput').value;
    if (!v.trim()) return;
    const out = v
      .replace(/Furthermore,?\s*/gi,'').replace(/Moreover,?\s*/gi,'')
      .replace(/it is important to note that\s*/gi,'').replace(/in order to/gi,'to')
      .replace(/utilize/gi,'use').replace(/numerous/gi,'many').replace(/leverage/gi,'use')
      .replace(/facilitate/gi,'help').replace(/demonstrate/gi,'show').replace(/approximately/gi,'about')
      .replace(/\s+/g,' ').trim();
    const o = $('#humOutput'); o.classList.remove('text-[#9aa0a6]'); o.textContent = out;
  };

  // ---------- DETECTOR ----------
  $('#detBtn').onclick = () => {
    const v = $('#detInput').value;
    if (v.trim().length < 20) return;
    const t = v.toLowerCase();
    const markers = ['furthermore','moreover','in conclusion','it is important','delve','tapestry','realm','leverage','utilize','comprehensive','unparalleled'];
    let hits = 0; markers.forEach(m => { if (t.includes(m)) hits++; });
    const sents = v.split(/[.!?]+/).filter(Boolean);
    const avg = sents.reduce((a,s)=>a + s.trim().split(/\s+/).length, 0) / Math.max(1, sents.length);
    let score = Math.min(98, Math.round(hits*12 + (avg>22?25:avg>16?12:4) + 8));
    const verdict = score>75 ? 'Likely AI generated' : score>45 ? 'Mixed signals' : 'Likely human written';
    const color = score<45 ? '#16a34a' : score<75 ? '#f59e0b' : '#dc2626';
    const c = 2*Math.PI*56;
    $('#ring').setAttribute('stroke', color);
    $('#ring').setAttribute('stroke-dashoffset', c - (score/100)*c);
    $('#scoreNum').textContent = score + '%';
    const vEl = $('#verdict');
    vEl.textContent = verdict;
    vEl.className = 'text-center text-sm font-medium mb-4';
    vEl.style.color = color;
  };

  // ---------- ICONS ----------
  lucide.createIcons();
</script>
</body>
</html>
What you get in this single file
Sidebar (collapsible) with Chat / Explore Gems / Humanizer / AI Detector / Recent / Settings
Top bar with working model picker dropdown (2.5 Flash / 2.5 Pro / 2.0 Flash) and Try Gemini Advanced pill
Hero "Hello, Alex" with the Google gradient + 4 suggestion cards (clickable)
Prompt input with auto-grow, Enter-to-send, send button that switches between mic and arrow icon
Mocked chat with code-block + bold rendering and a typing-dot loader
Humanizer — Grammarly-style two pane editor with tone chips and a working text rewrite
AI Detector — animated SVG score ring (color-coded green/amber/red) with verdict
Explore Gems grid
Just open it in any browser — no install, no server. Replies are MOCKED; if you'd like me to wire it to a real Gemini model later inside the React app, let me know.

May 4, 09:00 PM

Rollback


Agent is waiting...
