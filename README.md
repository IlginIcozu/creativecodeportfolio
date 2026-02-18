<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>One Stream — Continuous Smooth (No Burst) + Randomized Control Order</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <style>
    :root{
      --bg:#ffffff;
      --fg:#000000;
      --item-bg:#ffffff;
      --item-fg:#000000;

      --border:#000000;
      --accent:#000000;

      --font:"Times New Roman", Times, serif;
      --mono:"Times New Roman", Times, serif;

      --text-size:16px;
      --code-size:12px;
      --line-height:1.3;
      --letter-space:0px;

      --border-style:solid;
      --border-width:1px;
      --radius:0px;

      --pad:10px;
      --gap:6px;
      --item-pad-y:8px;
      --item-pad-x:10px;

      --pattern:none;
      --pattern-size:24px;

      --stream-filter:none;
    }

    *{ box-sizing:border-box; }

    html, body{
      height:100%;
      margin:0;
      background: var(--bg);
      color: var(--fg);
      font-family: var(--font);
      font-size: var(--text-size);
      line-height: var(--line-height);
      letter-spacing: var(--letter-space);
      overflow:hidden;
    }

    body{
      background-image: var(--pattern);
      background-size: var(--pattern-size) var(--pattern-size);
      background-repeat: repeat;
    }

    #stream{
      height:100vh;
      overflow:hidden;
      padding: var(--pad);
      border-top: var(--border-width) var(--border-style) var(--border);
      border-bottom: var(--border-width) var(--border-style) var(--border);
      filter: var(--stream-filter);
      position: relative;
    }

    #stack{
      will-change: transform;
      transform: translate3d(0,0,0);
    }

    .item{
      width:100%;
      border: var(--border-width) var(--border-style) var(--border);
      border-radius: var(--radius);
      background: var(--item-bg);
      color: var(--item-fg);
      margin: var(--gap) 0;
      padding: var(--item-pad-y) var(--item-pad-x);
    }

    /* Classic link look (inside items) */
    .item a{
      color:#0000ee;
      text-decoration: underline;
    }
    .item a:visited{
      color:#551a8b;
    }

    .meta{
      font-size: 0.82em;
      margin-bottom: 0.6em;
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      align-items:baseline;
    }
    .meta b{ font-weight:bold; }
    .meta .dim{ opacity:0.72; }

    .widget{
      font-size: 0.92em;
      line-height: 1.25;
    }

    .wideGrid{
      display:grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); /* tighten: 200->180 */
      gap: 10px;
      width:100%;
      align-items:start;
    }

    .tiny{
      font-family: var(--mono);
      font-size: 0.85em;
      opacity:0.9;
    }

    .box{
      border: 1px dashed var(--border);
      border-radius: var(--radius);
      padding: 8px; /* smaller: 8->6 */
      width:100%;
      min-height: 30px;
      overflow:hidden;
      color: inherit;
    }

    input, select, textarea, button{ font: inherit; }

    textarea{
      width:100%;
      min-height: 70px;
      resize: vertical;
    }

    button{
      border: var(--border-width) var(--border-style) var(--border);
      background:#eee;
      padding: 3px 10px;
      cursor:pointer;
    }
    button:active{ background:#ddd; }

    .codeLine{
      font-family: var(--mono);
      font-size: var(--code-size);
      white-space: pre;
      overflow:hidden;
      text-overflow: ellipsis;
    }

    .bannerTitle{
      font-size: clamp(18px, 2.2vw, 30px);
      font-weight: bold;
      letter-spacing: 0.2px;
      margin: 0 0 6px 0;
      text-transform: uppercase;
      /* text-align is randomized per banner instance */
    }

    .previewStrip{
      width:100%;
      height: 14px;
      border: 1px solid var(--border);
      border-radius: var(--radius);
      background: linear-gradient(90deg, transparent, var(--accent), transparent);
      opacity:0.55;
    }

    /* ===========================
       PORTFOLIO ITEM STYLES
       (edit these to redesign)
       =========================== */

    /* Title size = same as bannerTitle (Wheel up/down + Press Space) */
    .portfolioTitle{
      font-size: clamp(18px, 2.2vw, 30px);   /* <- THIS IS THE TITLE SIZE */
      font-weight: bold;
      letter-spacing: 0.2px;
      margin: 0 0 6px 0;
      text-transform: uppercase;
    }

    /* Wrapper gets random alignment (left/center/right) */
    .portfolioWrap{
      width:100%;
      /* text-align is set inline by JS per item */
    }

    .portfolioLinks{
      display:block;
    }

    /* Using block rows (not flex) so text-align can work for right/center too */
    .portfolioRow{
      margin: 2px 0;
      white-space: normal;
      overflow-wrap: anywhere;
    }

    .portfolioKey{
      font-family: var(--mono);
      opacity: 0.9;
    }

    /* entrance: from up */
    .enter{
      opacity: 0;
      transform: translateY(-18px);
      transition:
        opacity 520ms cubic-bezier(.2,.8,.2,1),
        transform 680ms cubic-bezier(.2,.8,.2,1);
    }
    .enter.in{
      opacity: 1;
      transform: translateY(0px);
    }

    body.hideMeta .meta{ display:none; }
  </style>
</head>

<body>
  <div id="stream"><div id="stack"></div></div>

  <script>
    // ============================================================
    // Continuous motion + generation (NO BURST)
    // ============================================================
    let intervalMs = 150;               // wheel changes this
    const MIN_INTERVAL = 35;
    const MAX_INTERVAL = 650;

    const HARD_CAP = 360;
    const CODE_GATE = 0.35;

    const stream = document.getElementById("stream");
    const stack  = document.getElementById("stack");

    // -------------------------
    // Global state
    // -------------------------
    const S = {
      running: true,

      bg: "#ffffff",
      itemBg: "#ffffff",
      border: "#000000",
      accent: "#000000",

      font: '"Times New Roman", Times, serif',
      mono: '"Times New Roman", Times, serif',

      textSize: 16,
      codeSize: 12,
      lineHeight: 1.3,
      letterSpace: 0,

      borderStyle: "solid",
      borderWidth: 1,
      radius: 0,

      pad: 10,
      gap: 6,
      itemPadY: 8,
      itemPadX: 10,

      patternMode: "none",
      patternSize: 24,

      fx: { invert:false, gray:false, blur:0, contrast:1, saturate:1, hue:0 },

      bannerText: "WHEEL DOWN = FASTER / WHEEL UP = SLOWER",
      hideMeta: false,

      wildness: 0.65
    };

    const DEFAULTS = JSON.parse(JSON.stringify(S));

    // -------------------------
    // Presets — localStorage
    // -------------------------
    const PRESET_KEY = "one_stream_saved_preset_v2";
    let savedPreset = null;

    function safeParse(json){ try { return JSON.parse(json); } catch { return null; } }

    function loadPreset(){
      const raw = localStorage.getItem(PRESET_KEY);
      const p = raw ? safeParse(raw) : null;
      if (!p || typeof p !== "object") return null;
      return p;
    }

    function snapshotPreset(){
      return {
        savedAt: Date.now(),
        bg: S.bg, itemBg: S.itemBg, border: S.border, accent: S.accent,
        font: S.font, mono: S.mono,
        textSize: S.textSize, codeSize: S.codeSize, lineHeight: S.lineHeight, letterSpace: S.letterSpace,
        borderStyle: S.borderStyle, borderWidth: S.borderWidth, radius: S.radius,
        pad: S.pad, gap: S.gap, itemPadY: S.itemPadY, itemPadX: S.itemPadX,
        patternMode: S.patternMode, patternSize: S.patternSize,
        fx: JSON.parse(JSON.stringify(S.fx)),
        hideMeta: S.hideMeta,
        wildness: S.wildness,
        bannerText: S.bannerText
      };
    }

    function savePreset(){
      savedPreset = snapshotPreset();
      try { localStorage.setItem(PRESET_KEY, JSON.stringify(savedPreset)); } catch {}
      applyAll();
    }

    function applyPreset(p){
      if (!p) return;
      const keepRunning = S.running;
      Object.assign(S, p);
      S.fx = p.fx ? JSON.parse(JSON.stringify(p.fx)) : JSON.parse(JSON.stringify(DEFAULTS.fx));
      S.running = keepRunning;
      applyAll();
    }

    function randomizePreset(){
      randomizeAll();
      savePreset();
    }

    // -------------------------
    // Utils
    // -------------------------
    function clamp(n,a,b){ return Math.max(a, Math.min(b,n)); }
    function lerp(a,b,t){ return a + (b-a)*t; }
    function randInt(a,b){ return a + Math.floor(Math.random()*(b-a+1)); }
    function pick(arr){ return arr[Math.floor(Math.random()*arr.length)]; }

    function shuffle(arr){
      for (let i = arr.length - 1; i > 0; i--){
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function randAlign(){
      return pick(["left","center","right"]);
    }

    function luminance(hex){
      let r=parseInt(hex.slice(1,3),16)/255, g=parseInt(hex.slice(3,5),16)/255, b=parseInt(hex.slice(5,7),16)/255;
      r = r<=0.03928 ? r/12.92 : Math.pow((r+0.055)/1.055,2.4);
      g = g<=0.03928 ? g/12.92 : Math.pow((g+0.055)/1.055,2.4);
      b = b<=0.03928 ? b/12.92 : Math.pow((b+0.055)/1.055,2.4);
      return 0.2126*r + 0.7152*g + 0.0722*b;
    }

    function bestBW(bgHex){
      const L = luminance(bgHex);
      return (L < 0.45) ? "#ffffff" : "#000000";
    }

    function patternFromMode(mode){
      const o = 0.10;
      if (mode === "none") return "none";
      if (mode === "grid") return `linear-gradient(to right, rgba(0,0,0,${o}) 1px, transparent 1px),
                                  linear-gradient(to bottom, rgba(0,0,0,${o}) 1px, transparent 1px)`;
      if (mode === "scan") return `repeating-linear-gradient(to bottom, rgba(0,0,0,${o}) 0px, rgba(0,0,0,${o}) 1px, transparent 1px, transparent 6px)`;
      if (mode === "dots") return `radial-gradient(rgba(0,0,0,${o+0.04}) 1px, transparent 1px)`;
      if (mode === "diag") return `repeating-linear-gradient(45deg, rgba(0,0,0,${o}) 0px, rgba(0,0,0,${o}) 1px, transparent 1px, transparent 8px)`;
      if (mode === "paper") return `repeating-linear-gradient(0deg, rgba(0,0,0,0.04) 0px, rgba(0,0,0,0.04) 1px, transparent 1px, transparent 3px),
                                   repeating-linear-gradient(90deg, rgba(0,0,0,0.03) 0px, rgba(0,0,0,0.03) 1px, transparent 1px, transparent 11px)`;
      return "none";
    }

    function composeFilter(){
      const p = [];
      if (S.fx.invert) p.push("invert(1)");
      if (S.fx.gray) p.push("grayscale(1)");
      p.push(`blur(${S.fx.blur}px)`);
      p.push(`contrast(${S.fx.contrast})`);
      p.push(`saturate(${S.fx.saturate})`);
      p.push(`hue-rotate(${S.fx.hue}deg)`);
      return p.join(" ");
    }

    function hashToColor(str){
      let h = 2166136261 >>> 0;
      for (let i=0;i<str.length;i++){
        h ^= str.charCodeAt(i);
        h = Math.imul(h, 16777619);
      }
      const r = (h >>> 16) & 255;
      const g = (h >>>  8) & 255;
      const b = (h >>>  0) & 255;
      const toHex = (n)=>n.toString(16).padStart(2,"0");
      return "#" + toHex(r) + toHex(g) + toHex(b);
    }

    function randomHex(){
      return "#" + Math.floor(Math.random()*0xFFFFFF).toString(16).padStart(6,"0");
    }

    // -------------------------
    // Banner message mixing
    // -------------------------
    const BANNER_MESSAGES = [
      "WHEEL DOWN = FASTER / WHEEL UP = SLOWER",
      "PRESS SPACE TO PAUSE/UNPAUSE THE ANIMATION"
    ];

    function maybeRandomizeBannerMessage(){
      if (Math.random() < 0.70) S.bannerText = pick(BANNER_MESSAGES);
    }

    // -------------------------
    // Apply CSS vars
    // -------------------------
    function applyAll(){
      const root = document.documentElement.style;

      const fgPage = bestBW(S.bg);
      const fgItem = bestBW(S.itemBg);

      root.setProperty("--bg", S.bg);
      root.setProperty("--fg", fgPage);
      root.setProperty("--item-bg", S.itemBg);
      root.setProperty("--item-fg", fgItem);

      root.setProperty("--border", S.border);
      root.setProperty("--accent", S.accent);

      root.setProperty("--font", S.font);
      root.setProperty("--mono", S.mono);

      root.setProperty("--text-size", S.textSize + "px");
      root.setProperty("--code-size", S.codeSize + "px");
      root.setProperty("--line-height", String(S.lineHeight));
      root.setProperty("--letter-space", S.letterSpace + "px");

      root.setProperty("--border-style", S.borderStyle);
      root.setProperty("--border-width", S.borderWidth + "px");
      root.setProperty("--radius", S.radius + "px");

      root.setProperty("--pad", S.pad + "px");
      root.setProperty("--gap", S.gap + "px");
      root.setProperty("--item-pad-y", S.itemPadY + "px");
      root.setProperty("--item-pad-x", S.itemPadX + "px");

      root.setProperty("--pattern", patternFromMode(S.patternMode));
      root.setProperty("--pattern-size", S.patternSize + "px");

      root.setProperty("--stream-filter", composeFilter());

      document.body.classList.toggle("hideMeta", !!S.hideMeta);

      // update banner text everywhere, keep each banner's random alignment as-is
      document.querySelectorAll(".bannerTitle").forEach(el => { el.textContent = S.bannerText; });
      document.querySelectorAll(".previewStrip").forEach(el => {
        el.style.background = `linear-gradient(90deg, transparent, ${S.accent}, transparent)`;
      });
      document.querySelectorAll(".bannerSpeed").forEach(el => {
        el.textContent = `speed: ${intervalMs}ms  •  items: ${stack.children.length}`;
      });
      document.querySelectorAll(".pauseBtn").forEach(btn => {
        btn.textContent = S.running ? "Pause" : "Resume";
      });
    }

    // -------------------------
    // Quine-ish source lines
    // -------------------------
    const INITIAL_SNAPSHOT = document.documentElement.outerHTML;
    let lines = [];

    async function getSourceText(){
      try{
        const res = await fetch(window.location.href, { cache: "no-store" });
        if (!res.ok) throw new Error("fetch failed");
        return await res.text();
      } catch {
        return "<!doctype html>\n" + INITIAL_SNAPSHOT;
      }
    }

    function pickLine(){
      if (!lines.length) return "(loading source...)";
      const i = Math.floor(Math.random()*lines.length);
      const line = lines[i].replace(/\s+$/,"");
      return line.length ? line : " ";
    }

    // ============================================================
    // Continuous conveyor motion
    // ============================================================
    let drift = 0;
    let avgBlock = 120;
    let vel = 0;
    let genAccMs = 0;
    let lastT = performance.now();

    function blockHeight(el){
      const r = el.getBoundingClientRect();
      const cs = getComputedStyle(el);
      const mt = parseFloat(cs.marginTop) || 0;
      const mb = parseFloat(cs.marginBottom) || 0;
      return r.height + mt + mb;
    }

    function prependElements(elements){
      if (!elements.length) return;

      const frag = document.createDocumentFragment();
      for (const el of elements){
        el.classList.add("enter");
        frag.appendChild(el);
      }
      stack.insertBefore(frag, stack.firstChild);

      let total = 0;
      for (const el of elements) total += blockHeight(el);

      drift -= total;

      const per = total / elements.length;
      avgBlock = avgBlock * 0.92 + per * 0.08;

      stack.style.transform = `translate3d(0, ${drift}px, 0)`;

      requestAnimationFrame(()=>{
        for (const el of elements) el.classList.add("in");
        setTimeout(()=>{ for (const el of elements) el.classList.remove("enter","in"); }, 900);
      });
    }

    // Smooth deletion: only remove after fully below viewport (+ a little buffer)
    function pruneByBottom(){
      const containerRect = stream.getBoundingClientRect();
      const killLine = containerRect.bottom + 24;
      let guard = 0;

      while (stack.lastElementChild && guard < 220){
        guard++;

        const last = stack.lastElementChild;
        const r = last.getBoundingClientRect();

        if (r.top >= killLine){
          stack.removeChild(last);
          continue;
        }

        if (stack.children.length > HARD_CAP){
          break;
        }

        break;
      }
    }

    // ============================================================
    // UI helpers
    // ============================================================
    function mkSmall(text){
      const d = document.createElement("div");
      d.className = "tiny";
      d.style.opacity = "0.85";
      d.textContent = text;
      return d;
    }

    function mkRange(min,max,step,value,onChange){
      const el = document.createElement("input");
      el.type="range"; el.min=String(min); el.max=String(max); el.step=String(step); el.value=String(value);
      const readout = document.createElement("span");
      readout.className="tiny";
      readout.textContent = String(value);
      el.oninput = ()=>{ readout.textContent = el.value; onChange(parseFloat(el.value)); };
      return { el, readout, val: ()=>parseFloat(el.value) };
    }

    function makeMiniColor(label, value, onChange){
      const box = document.createElement("div");
      box.className = "box";
      const inp = document.createElement("input");
      inp.type="color";
      inp.value = value;
      inp.oninput = ()=>onChange(inp.value);
      const t = document.createElement("span");
      t.className = "tiny";
      t.style.marginLeft = "8px";
      t.textContent = label;
      box.append(inp, t);
      return box;
    }

    function actionBox(btnLabel, hint, fn){
      const box = document.createElement("div");
      box.className = "box";
      const btn = document.createElement("button");
      btn.textContent = btnLabel;
      btn.onclick = (e)=>{ e.stopPropagation(); fn(); };
      box.append(btn, document.createElement("div"), mkSmall(hint));
      return box;
    }

    // ============================================================
    // Randomization helpers
    // ============================================================
    function randomizePalette(){
      S.bg = randomHex();
      S.itemBg = "#ffffff";
      S.border = randomHex();
      S.accent = randomHex();
    }

    function randomizeType(){
      const fonts = [
        '"Times New Roman", Times, serif',
        'Georgia, "Times New Roman", serif',
        'Arial, Helvetica, sans-serif',
        'Verdana, Arial, sans-serif',
        '"Courier New", Courier, monospace'
      ];
      const f = pick(fonts);
      S.font = f;
      S.mono = f;

      const t = S.wildness;
      S.textSize = Math.round(lerp(13, 24, Math.random()*t + (1-t)*0.5));
      S.codeSize = Math.round(lerp(10, 18, Math.random()*t + (1-t)*0.5));
      S.lineHeight = +(lerp(1.1, 1.8, Math.random()*t + (1-t)*0.4)).toFixed(2);
      S.letterSpace = +(lerp(0, 1.6, Math.random()*t)).toFixed(1);
    }

    function randomizeLayout(){
      const t = S.wildness;
      S.borderStyle = pick(["solid","dotted","dashed","double"]);
      S.borderWidth = Math.round(lerp(1, 5, Math.random()*t + (1-t)*0.3));
      S.radius = pick([0,0,0,4,8,12,16,20,24].slice(0, Math.max(4, Math.floor(5 + 4*t))));
      S.pad = Math.round(lerp(6, 24, Math.random()*t + (1-t)*0.3));
      S.gap = Math.round(lerp(2, 14, Math.random()*t + (1-t)*0.3));
      S.itemPadY = Math.round(lerp(6, 18, Math.random()*t + (1-t)*0.3));
      S.itemPadX = Math.round(lerp(8, 24, Math.random()*t + (1-t)*0.3));
    }

    function randomizePattern(){
      S.patternMode = pick(["none","grid","scan","dots","diag","paper"]);
      S.patternSize = Math.round(lerp(16, 36, Math.random()));
    }

    function randomizeFilters(){
      const t = S.wildness;
      S.fx.invert = Math.random() < 0.08*t;
      S.fx.gray = Math.random() < 0.12*t;
      S.fx.blur = +(lerp(0, 2.2, Math.random()*t)).toFixed(1);
      S.fx.contrast = +(lerp(0.75, 1.5, Math.random()*t + (1-t)*0.3)).toFixed(2);
      S.fx.saturate = +(lerp(0.6, 1.7, Math.random()*t + (1-t)*0.3)).toFixed(2);
      S.fx.hue = Math.round(lerp(-35, 35, (Math.random()-0.5)*2*t));
    }

    function randomizeAll(){
      randomizePalette();
      randomizeType();
      randomizeLayout();
      randomizePattern();
      randomizeFilters();
      applyAll();
    }

    // ============================================================
    // Item factory
    // ============================================================
    let tick = 0;

    function baseItem(n, label){
      const item = document.createElement("div");
      item.className = "item";

      const meta = document.createElement("div");
      meta.className = "meta";
      meta.innerHTML = `<b>#${String(n).padStart(6,"0")}</b> <span class="dim">(${label})</span>`;

      const body = document.createElement("div");
      body.className = "widget";

      item.appendChild(meta);
      item.appendChild(body);
      return { item, meta, body };
    }

    function makeBanner(){
      maybeRandomizeBannerMessage();

      const { item, body } = baseItem(++tick, "banner");

      const title = document.createElement("div");
      title.className = "bannerTitle";
      title.textContent = S.bannerText;
      title.style.textAlign = randAlign(); // random left/center/right per banner

      const strip = document.createElement("div");
      strip.className = "previewStrip";

      const speed = document.createElement("div");
      speed.className = "tiny bannerSpeed";

      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const runBox = document.createElement("div");
      runBox.className = "box";
      const pause = document.createElement("button");
      pause.className = "pauseBtn";
      pause.textContent = S.running ? "Pause" : "Resume";
      pause.onclick = (e)=>{ e.stopPropagation(); S.running = !S.running; applyAll(); };
      runBox.append("Run: ", pause, document.createElement("br"), speed, document.createElement("div"),
                    mkSmall("Wheel changes speed. Space toggles run."));

      const quickBox = document.createElement("div");
      quickBox.className = "box";
      const rAll = document.createElement("button");
      rAll.textContent = "Randomize all";
      rAll.onclick = (e)=>{ e.stopPropagation(); randomizeAll(); };
      const rPal = document.createElement("button");
      rPal.textContent = "Palette";
      rPal.style.marginLeft = "8px";
      rPal.onclick = (e)=>{ e.stopPropagation(); randomizePalette(); applyAll(); };
      const rLay = document.createElement("button");
      rLay.textContent = "Layout";
      rLay.style.marginLeft = "8px";
      rLay.onclick = (e)=>{ e.stopPropagation(); randomizeLayout(); applyAll(); };
      const rTyp = document.createElement("button");
      rTyp.textContent = "Type";
      rTyp.style.marginLeft = "8px";
      rTyp.onclick = (e)=>{ e.stopPropagation(); randomizeType(); applyAll(); };
      quickBox.append(rAll, rPal, rLay, rTyp, document.createElement("div"),
                      mkSmall("Quick nudges. No burst, just steady flow."));

      const textBox = document.createElement("div");
      textBox.className = "box";
      const ta = document.createElement("textarea");
      ta.value = S.bannerText;
      ta.oninput = ()=>{ S.bannerText = ta.value; applyAll(); };
      textBox.append("Banner text:", document.createElement("br"), ta);

      shuffle([runBox, quickBox, textBox]).forEach(b => grid.appendChild(b));
      body.append(title, strip, grid);
      return item;
    }

    /* ============================================================
       PORTFOLIO ITEM (alignment randomized for title + links)
       ============================================================ */
    function makePortfolio(){
      const { item, body } = baseItem(++tick, "text: portfolio");

      // Random alignment for the whole block (title + links)
      const align = randAlign();

      const wrap = document.createElement("div");
      wrap.className = "portfolioWrap";
      wrap.style.textAlign = align; // <- THIS MAKES IT LEFT/CENTER/RIGHT RANDOMLY

      const title = document.createElement("div");
      title.className = "portfolioTitle";
      title.textContent = "PORTFOLIO";

      const links = document.createElement("div");
      links.className = "portfolioLinks";

      function row(label, href){
        const r = document.createElement("div");
        r.className = "portfolioRow";

        const k = document.createElement("span");
        k.className = "portfolioKey";
        k.textContent = label + ": ";

        const a = document.createElement("a");
        a.href = href;
        a.textContent = href;
        a.target = "_blank";
        a.rel = "noopener noreferrer";

        r.append(k, a);
        return r;
      }

      links.append(
        row("tezos", "https://store.distcs.xyz/"),
        row("plotter", "https://store.distcs.xyz/printshop"),
        row("generative", "https://www.fxhash.xyz/u/dist.cs")
      );

      wrap.append(title, links);
      body.append(wrap);
      return item;
    }

    function makePresetManager(){
      const { item, body } = baseItem(++tick, "preset: save/apply/randomize");
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const info = document.createElement("div");
      info.className = "box";
      const status = document.createElement("div");
      status.className = "tiny";
      const when = (savedPreset && savedPreset.savedAt) ? new Date(savedPreset.savedAt).toLocaleString() : "none";
      status.textContent = `saved preset: ${savedPreset ? "yes ("+when+")" : "no"}`;
      info.append(status, document.createElement("div"), mkSmall("Stored in localStorage."));

      const saveBox = actionBox("Save the choices as preset", "Store current global state.", ()=>{ savePreset(); });
      const applyBox = actionBox("Apply the last saved preset", "Apply your stored preset.", ()=>{
        if (!savedPreset) savedPreset = loadPreset();
        applyPreset(savedPreset);
      });
      const randBox = actionBox("Randomize preset", "Randomize everything, then save.", ()=>{ randomizePreset(); });

      shuffle([info, saveBox, applyBox, randBox]).forEach(b => grid.appendChild(b));
      body.append(grid);
      return item;
    }

    function makePalette(){
      const variant = pick(["palette: 4 colors", "palette: bg+accent", "palette: border+item"]);
      const { item, body } = baseItem(++tick, variant);
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const bits = [];

      if (variant === "palette: bg+accent"){
        bits.push(
          makeMiniColor("Background", S.bg, v=>{ S.bg=v; applyAll(); }),
          makeMiniColor("Accent", S.accent, v=>{ S.accent=v; applyAll(); })
        );
      } else if (variant === "palette: border+item"){
        bits.push(
          makeMiniColor("Item BG", S.itemBg, v=>{ S.itemBg=v; applyAll(); }),
          makeMiniColor("Border", S.border, v=>{ S.border=v; applyAll(); })
        );
      } else {
        bits.push(
          makeMiniColor("Background", S.bg, v=>{ S.bg=v; applyAll(); }),
          makeMiniColor("Item BG", S.itemBg, v=>{ S.itemBg=v; applyAll(); }),
          makeMiniColor("Border", S.border, v=>{ S.border=v; applyAll(); }),
          makeMiniColor("Accent", S.accent, v=>{ S.accent=v; applyAll(); })
        );
      }

      bits.push(
        actionBox("Randomize palette", "Mutate colors (safe contrast).", ()=>{ randomizePalette(); applyAll(); }),
        actionBox("Derive from banner", "Hash banner into bg/border/accent.", ()=>{
          S.bg = hashToColor(S.bannerText+"bg");
          S.border = hashToColor(S.bannerText+"br");
          S.accent = hashToColor(S.bannerText+"ac");
          applyAll();
        })
      );

      shuffle(bits).forEach(n => grid.appendChild(n));
      body.append(grid);
      return item;
    }

    function makeType(){
      const { item, body } = baseItem(++tick, "type: controls");
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const fBox = document.createElement("div");
      fBox.className = "box";
      const fs = document.createElement("select");
      [
        ["Times",   '"Times New Roman", Times, serif'],
        ["Georgia", 'Georgia, "Times New Roman", serif'],
        ["Arial",   'Arial, Helvetica, sans-serif'],
        ["Verdana", 'Verdana, Arial, sans-serif'],
        ["Courier", '"Courier New", Courier, monospace']
      ].forEach(([name,val])=>{
        const opt=document.createElement("option");
        opt.value=val; opt.textContent=name;
        fs.appendChild(opt);
      });
      fs.value = S.font;
      fs.onchange = ()=>{ S.font = fs.value; S.mono = fs.value; applyAll(); };
      fBox.append("Font: ", fs);

      const ts = mkRange(12, 30, 1, S.textSize, v=>{ S.textSize=v; applyAll(); });
      const cs = mkRange(10, 24, 1, S.codeSize, v=>{ S.codeSize=v; applyAll(); });
      const lh = mkRange(1.0, 2.0, 0.05, S.lineHeight, v=>{ S.lineHeight=v; applyAll(); });
      const ls = mkRange(0, 2.5, 0.1, S.letterSpace, v=>{ S.letterSpace=v; applyAll(); });

      const tsBox = document.createElement("div"); tsBox.className="box"; tsBox.append("Text size: ", ts.el, " ", ts.readout);
      const csBox = document.createElement("div"); csBox.className="box"; csBox.append("Code size: ", cs.el, " ", cs.readout);
      const lhBox = document.createElement("div"); lhBox.className="box"; lhBox.append("Line height: ", lh.el, " ", lh.readout);
      const lsBox = document.createElement("div"); lsBox.className="box"; lsBox.append("Letter spacing: ", ls.el, " ", ls.readout);

      const randBox = actionBox("Randomize type", "Mutate font + rhythm.", ()=>{ randomizeType(); applyAll(); });

      shuffle([fBox, tsBox, csBox, lhBox, lsBox, randBox]).forEach(n => grid.appendChild(n));
      body.append(grid);
      return item;
    }

    function makePattern(){
      const { item, body } = baseItem(++tick, "pattern: mode/scale");
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const pBox = document.createElement("div"); pBox.className="box";
      const sel = document.createElement("select");
      ["none","grid","scan","dots","diag","paper"].forEach(v=>{
        const opt=document.createElement("option");
        opt.value=v; opt.textContent=v;
        sel.appendChild(opt);
      });
      sel.value = S.patternMode;
      sel.onchange = ()=>{ S.patternMode = sel.value; applyAll(); };
      pBox.append("Pattern: ", sel);

      const sBox = document.createElement("div"); sBox.className="box";
      const sc = mkRange(12, 64, 1, S.patternSize, v=>{ S.patternSize=v; applyAll(); });
      sBox.append("Size: ", sc.el, " ", sc.readout);

      const randBox = actionBox("Randomize pattern", "Mode + size.", ()=>{ randomizePattern(); applyAll(); });

      shuffle([pBox, sBox, randBox]).forEach(n => grid.appendChild(n));
      body.append(grid);
      return item;
    }

    function makeFilters(){
      const variant = (Math.random() < 0.55) ? "filters: quick" : "filters: full";
      const { item, body } = baseItem(++tick, variant);
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const toggles = document.createElement("div"); toggles.className="box";
      const inv = document.createElement("input"); inv.type="checkbox"; inv.checked = S.fx.invert;
      const gry = document.createElement("input"); gry.type="checkbox"; gry.checked = S.fx.gray;
      inv.onchange = ()=>{ S.fx.invert = inv.checked; applyAll(); };
      gry.onchange = ()=>{ S.fx.gray = gry.checked; applyAll(); };
      toggles.append(inv," invert",document.createElement("br"),gry," grayscale");

      const nodes = [toggles];

      if (variant === "filters: full"){
        const blur = mkRange(0, 3, 0.1, S.fx.blur, v=>{ S.fx.blur=v; applyAll(); });
        const con  = mkRange(0.6, 1.9, 0.05, S.fx.contrast, v=>{ S.fx.contrast=v; applyAll(); });
        const sat  = mkRange(0, 2.4, 0.05, S.fx.saturate, v=>{ S.fx.saturate=v; applyAll(); });
        const hue  = mkRange(-180, 180, 1, S.fx.hue, v=>{ S.fx.hue=v; applyAll(); });

        const b = document.createElement("div"); b.className="box"; b.append("blur: ", blur.el, " ", blur.readout);
        const c = document.createElement("div"); c.className="box"; c.append("contrast: ", con.el, " ", con.readout);
        const s = document.createElement("div"); s.className="box"; s.append("saturate: ", sat.el, " ", sat.readout);
        const h = document.createElement("div"); h.className="box"; h.append("hue: ", hue.el, " ", hue.readout);
        nodes.push(b,c,s,h);
      } else {
        nodes.push(
          actionBox("Clear filters", "Reset filter knobs only.", ()=>{
            S.fx = { invert:false, gray:false, blur:0, contrast:1, saturate:1, hue:0 };
            applyAll();
          }),
          actionBox("Randomize filters", "Mutate filter knobs.", ()=>{ randomizeFilters(); applyAll(); })
        );
      }

      shuffle(nodes).forEach(n => grid.appendChild(n));
      body.append(grid);
      return item;
    }

    function makeRandom(){
      const { item, body } = baseItem(++tick, "random: mutations");
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const wildBox = document.createElement("div"); wildBox.className="box";
      const w = mkRange(0, 1, 0.01, S.wildness, v=>{ S.wildness=v; });
      wildBox.append("Wildness: ", w.el, " ", w.readout);

      const nodes = [
        wildBox,
        actionBox("Palette", "Randomize colors.", ()=>{ randomizePalette(); applyAll(); }),
        actionBox("Type", "Randomize font + rhythm.", ()=>{ randomizeType(); applyAll(); }),
        actionBox("Layout", "Randomize spacing + borders.", ()=>{ randomizeLayout(); applyAll(); }),
        actionBox("Pattern", "Randomize background pattern.", ()=>{ randomizePattern(); applyAll(); }),
        actionBox("Filters", "Randomize filters.", ()=>{ randomizeFilters(); applyAll(); }),
        actionBox("All", "Randomize everything.", ()=>{ randomizeAll(); })
      ];

      shuffle(nodes).forEach(n => grid.appendChild(n));
      body.append(grid);
      return item;
    }

    function makeLayoutControls(){
      const variant = pick(["layout: borders", "layout: spacing", "layout: mixed"]);
      const { item, body } = baseItem(++tick, variant);
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const nodes = [];

      const styleBox = document.createElement("div");
      styleBox.className = "box";
      const bs = document.createElement("select");
      ["solid","dotted","dashed","double"].forEach(v=>{
        const opt=document.createElement("option");
        opt.value=v; opt.textContent=v;
        bs.appendChild(opt);
      });
      bs.value = S.borderStyle;
      bs.onchange = ()=>{ S.borderStyle = bs.value; applyAll(); };
      styleBox.append("Border style: ", bs);

      const bw = mkRange(1, 6, 1, S.borderWidth, v=>{ S.borderWidth = Math.round(v); applyAll(); });
      const bwBox = document.createElement("div"); bwBox.className="box"; bwBox.append("Border width: ", bw.el, " ", bw.readout);

      const rad = mkRange(0, 28, 1, S.radius, v=>{ S.radius = Math.round(v); applyAll(); });
      const radBox = document.createElement("div"); radBox.className="box"; radBox.append("Radius: ", rad.el, " ", rad.readout);

      const pad = mkRange(4, 30, 1, S.pad, v=>{ S.pad = Math.round(v); applyAll(); });
      const padBox = document.createElement("div"); padBox.className="box"; padBox.append("Page padding: ", pad.el, " ", pad.readout);

      const gap = mkRange(0, 18, 1, S.gap, v=>{ S.gap = Math.round(v); applyAll(); });
      const gapBox = document.createElement("div"); gapBox.className="box"; gapBox.append("Item gap: ", gap.el, " ", gap.readout);

      const ipx = mkRange(6, 30, 1, S.itemPadX, v=>{ S.itemPadX = Math.round(v); applyAll(); });
      const ipxBox = document.createElement("div"); ipxBox.className="box"; ipxBox.append("Item pad X: ", ipx.el, " ", ipx.readout);

      const ipy = mkRange(4, 26, 1, S.itemPadY, v=>{ S.itemPadY = Math.round(v); applyAll(); });
      const ipyBox = document.createElement("div"); ipyBox.className="box"; ipyBox.append("Item pad Y: ", ipy.el, " ", ipy.readout);

      if (variant === "layout: borders") nodes.push(styleBox, bwBox, radBox);
      else if (variant === "layout: spacing") nodes.push(padBox, gapBox, ipxBox, ipyBox);
      else nodes.push(styleBox, bwBox, radBox, padBox, gapBox, ipxBox, ipyBox);

      nodes.push(actionBox("Randomize layout", "Mutate borders + spacing.", ()=>{ randomizeLayout(); applyAll(); }));

      shuffle(nodes).forEach(n => grid.appendChild(n));
      body.append(grid);
      return item;
    }

    function makeMoodSwitches(){
      const { item, body } = baseItem(++tick, "modes: one-click combos");
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      function setMood(m){
        if (m === "newsprint"){
          S.bg="#f7f2e8"; S.itemBg="#ffffff"; S.border="#1a1a1a"; S.accent="#111111";
          S.font='Georgia, "Times New Roman", serif'; S.mono=S.font;
          S.patternMode="paper"; S.patternSize=26;
          S.fx={ invert:false, gray:false, blur:0, contrast:1.08, saturate:0.95, hue:0 };
          S.borderStyle="solid"; S.borderWidth=1; S.radius=0;
          S.letterSpace=0; S.lineHeight=1.35;
        }
        if (m === "terminal"){
          S.bg="#0b0b0b"; S.itemBg="#0f0f0f"; S.border="#2ee66b"; S.accent="#2ee66b";
          S.font='"Courier New", Courier, monospace'; S.mono=S.font;
          S.patternMode="none";
          S.fx={ invert:false, gray:false, blur:0, contrast:1.12, saturate:1.0, hue:0 };
          S.borderStyle="solid"; S.borderWidth=1; S.radius=0;
          S.letterSpace=0.3; S.lineHeight=1.25;
        }
        if (m === "blueprint"){
          S.bg="#0f2a4d"; S.itemBg="#163a66"; S.border="#d7f0ff"; S.accent="#d7f0ff";
          S.font='"Times New Roman", Times, serif'; S.mono=S.font;
          S.patternMode="grid"; S.patternSize=28;
          S.fx={ invert:false, gray:false, blur:0, contrast:1.05, saturate:1.05, hue:0 };
          S.borderStyle="solid"; S.borderWidth=1; S.radius=0;
          S.letterSpace=0.2; S.lineHeight=1.28;
        }
        if (m === "mono"){
          S.bg="#ffffff"; S.itemBg="#ffffff"; S.border="#000000"; S.accent="#000000";
          S.patternMode="none";
          S.fx={ invert:false, gray:false, blur:0, contrast:1, saturate:1, hue:0 };
          S.borderStyle="solid"; S.borderWidth=1; S.radius=0;
        }
        if (m === "reset"){
          const keep = S.running;
          Object.assign(S, JSON.parse(JSON.stringify(DEFAULTS)));
          S.running = keep;
        }
        applyAll();
      }

      const nodes = [
        actionBox("Newsprint", "Paper bg + serif + paper pattern.", ()=>setMood("newsprint")),
        actionBox("Blueprint", "Grid + cyan ink (dark).", ()=>setMood("blueprint")),
        actionBox("Terminal", "Mono green on black.", ()=>setMood("terminal")),
        actionBox("Mono", "Plain classic black/white.", ()=>setMood("mono")),
        actionBox("Toggle meta", "Show/hide item headers.", ()=>{ S.hideMeta=!S.hideMeta; applyAll(); }),
        actionBox("Reset", "Back to defaults.", ()=>setMood("reset"))
      ];

      shuffle(nodes).forEach(n => grid.appendChild(n));
      body.append(grid);
      return item;
    }

    function makeSeedPhrase(){
      const { item, body } = baseItem(++tick, "seed: hash-driven styling");
      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const seedBox = document.createElement("div");
      seedBox.className = "box";
      const inp = document.createElement("input");
      inp.type = "text";
      inp.style.width = "100%";
      inp.value = S.bannerText;
      seedBox.append("Seed: ", document.createElement("br"), inp, document.createElement("div"),
                     mkSmall("Type a phrase. Use buttons to map it into the page."));

      function derivePaletteFrom(s){
        S.bg = hashToColor(s+"bg");
        S.border = hashToColor(s+"br");
        S.accent = hashToColor(s+"ac");
        if (Math.random() < 0.35) S.itemBg = hashToColor(s+"it");
        else S.itemBg = "#ffffff";
      }

      function deriveTypeFrom(s){
        const fontSet = [
          '"Times New Roman", Times, serif',
          'Georgia, "Times New Roman", serif',
          'Arial, Helvetica, sans-serif',
          'Verdana, Arial, sans-serif',
          '"Courier New", Courier, monospace'
        ];
        const idx = (parseInt(hashToColor(s+"f").slice(1,3),16)) % fontSet.length;
        S.font = fontSet[idx];
        S.mono = S.font;

        const n1 = parseInt(hashToColor(s+"a").slice(1,3),16)/255;
        const n2 = parseInt(hashToColor(s+"b").slice(3,5),16)/255;
        const n3 = parseInt(hashToColor(s+"c").slice(5,7),16)/255;

        S.textSize = Math.round(lerp(13, 24, n1));
        S.codeSize = Math.round(lerp(10, 18, n2));
        S.lineHeight = +(lerp(1.1, 1.75, n3)).toFixed(2);
      }

      function deriveLayoutFrom(s){
        const n1 = parseInt(hashToColor(s+"p").slice(1,3),16)/255;
        const n2 = parseInt(hashToColor(s+"q").slice(3,5),16)/255;
        const n3 = parseInt(hashToColor(s+"r").slice(5,7),16)/255;
        S.borderStyle = pick(["solid","dotted","dashed","double"]);
        S.borderWidth = Math.round(lerp(1, 5, n1));
        S.radius = Math.round(lerp(0, 24, n2));
        S.pad = Math.round(lerp(6, 24, n3));
      }

      const btn1 = actionBox("Derive palette", "Map seed → bg/border/accent.", ()=>{
        const s = inp.value || "";
        S.bannerText = s.slice(0,120) || S.bannerText;
        derivePaletteFrom(s);
        applyAll();
      });

      const btn2 = actionBox("Derive type", "Map seed → font/sizes.", ()=>{
        const s = inp.value || "";
        S.bannerText = s.slice(0,120) || S.bannerText;
        deriveTypeFrom(s);
        applyAll();
      });

      const btn3 = actionBox("Derive layout", "Map seed → borders/spacing.", ()=>{
        const s = inp.value || "";
        S.bannerText = s.slice(0,120) || S.bannerText;
        deriveLayoutFrom(s);
        applyAll();
      });

      const btn4 = actionBox("Derive everything", "Palette + type + layout (+ pattern).", ()=>{
        const s = inp.value || "";
        S.bannerText = s.slice(0,120) || S.bannerText;
        derivePaletteFrom(s);
        deriveTypeFrom(s);
        deriveLayoutFrom(s);
        S.patternMode = pick(["none","paper","grid","scan","dots","diag"]);
        S.patternSize = randInt(16, 36);
        applyAll();
      });

      shuffle([seedBox, btn1, btn2, btn3, btn4]).forEach(n => grid.appendChild(n));
      body.append(grid);
      return item;
    }

    function makeCode(){
      const { item, body } = baseItem(++tick, "code: line → actions");
      const line = pickLine();

      const code = document.createElement("div");
      code.className = "codeLine";
      code.textContent = line;

      const grid = document.createElement("div");
      grid.className = "wideGrid";

      const actions = shuffle([
        actionBox("Banner from line", "Use this line as banner.", ()=>{ S.bannerText = line.slice(0,200); applyAll(); }),
        actionBox("BG from line", "Hash line into background.", ()=>{ S.bg = hashToColor(line+"bg"); applyAll(); }),
        actionBox("Palette from line", "Hash line into bg/border/accent.", ()=>{
          S.bg = hashToColor(line+"bg");
          S.border = hashToColor(line+"br");
          S.accent = hashToColor(line+"ac");
          applyAll();
        }),
        actionBox("Type from line", "Use line to pick a font + sizes.", ()=>{
          const s = line;
          const fonts = [
            '"Times New Roman", Times, serif',
            'Georgia, "Times New Roman", serif',
            'Arial, Helvetica, sans-serif',
            'Verdana, Arial, sans-serif',
            '"Courier New", Courier, monospace'
          ];
          const idx = (parseInt(hashToColor(s+"f").slice(1,3),16)) % fonts.length;
          S.font = fonts[idx]; S.mono = S.font;
          const n1 = parseInt(hashToColor(s+"a").slice(1,3),16)/255;
          const n2 = parseInt(hashToColor(s+"b").slice(3,5),16)/255;
          S.textSize = Math.round(lerp(13, 24, n1));
          S.codeSize = Math.round(lerp(10, 18, n2));
          applyAll();
        })
      ]);

      actions.forEach(a => grid.appendChild(a));
      body.append(code, grid);
      return item;
    }

    // ============================================================
    // Sequencing (avoid repetition)
    // ============================================================
    let lastTypes = ["banner","none","none","none"];

    const DECK = [
      { type:"banner",    weight: 10, make: makeBanner },
      { type:"portfolio", weight: 7,  make: makePortfolio },
      { type:"preset",    weight: 10, make: makePresetManager },
      { type:"palette",   weight: 16, make: makePalette },
      { type:"type",      weight: 14, make: makeType },
      { type:"layout",    weight: 14, make: makeLayoutControls },
      { type:"modes",     weight: 10, make: makeMoodSwitches },
      { type:"seed",      weight: 12, make: makeSeedPhrase },
      { type:"filters",   weight: 12, make: makeFilters },
      { type:"pattern",   weight: 10, make: makePattern },
      { type:"random",    weight: 18, make: makeRandom },
      { type:"code",      weight: 10, make: makeCode }
    ];

    function pickFactory(){
      const hardBan = new Set([lastTypes[0], lastTypes[1]]);
      const softBan = new Set([lastTypes[2], lastTypes[3]]);

      let candidates = [];
      for (const f of DECK){
        if (hardBan.has(f.type)) continue;
        if (f.type === "code" && Math.random() > CODE_GATE) continue;
        candidates.push(f);
      }
      if (candidates.length < 4) candidates = DECK.slice();

      let total = 0;
      for (const c of candidates){
        const penalty = softBan.has(c.type) ? 0.55 : 1.0;
        total += c.weight * penalty;
      }
      let r = Math.random() * total;
      for (const c of candidates){
        const penalty = softBan.has(c.type) ? 0.55 : 1.0;
        r -= c.weight * penalty;
        if (r <= 0) return c;
      }
      return candidates[0];
    }

    function addItems(count){
      const els = [];
      for (let i=0;i<count;i++){
        const f = pickFactory();
        const el = f.make();
        lastTypes = [f.type, lastTypes[0], lastTypes[1], lastTypes[2]];
        els.push(el);
      }
      prependElements(els);
    }

    // ============================================================
    // Continuous loop: motion + generation + pruning
    // ============================================================
    let pruneAcc = 0;

    function loop(t){
      const dt = Math.min(0.05, (t - lastT) / 1000);
      lastT = t;

      const targetVel = avgBlock / Math.max(0.04, intervalMs / 1000);
      vel = vel * 0.90 + targetVel * 0.10;

      if (S.running){
        drift += vel * dt;
        genAccMs += dt * 1000;

        while (genAccMs >= intervalMs){
          genAccMs -= intervalMs;
          addItems(1);
        }
      }

      stack.style.transform = `translate3d(0, ${drift}px, 0)`;

      pruneAcc += dt;
      if (pruneAcc > 0.12){
        pruneAcc = 0;
        pruneByBottom();
      }

      requestAnimationFrame(loop);
    }

    // ============================================================
    // Input
    // ============================================================
    function setSpeed(newInterval){
      intervalMs = clamp(Math.round(newInterval), MIN_INTERVAL, MAX_INTERVAL);
      genAccMs = Math.min(genAccMs, intervalMs);
      applyAll();
    }

    // Wheel: down -> faster, up -> slower (no scrolling)
    window.addEventListener("wheel", (e)=>{
      e.preventDefault();
      const dir = Math.sign(e.deltaY || 0);
      if (!dir) return;

      const mag = Math.min(3, Math.max(1, Math.abs(e.deltaY) / 120));
      const step = 10 * mag;

      if (dir > 0) setSpeed(intervalMs - step);
      else setSpeed(intervalMs + step);
    }, { passive:false });

    window.addEventListener("keydown", (e)=>{
      if (e.code === "Space"){
        e.preventDefault();
        S.running = !S.running;
        applyAll();
      }
    });

    // ============================================================
    // Init
    // ============================================================
    (async function init(){
      savedPreset = loadPreset();

      const sourceText = await getSourceText();
      lines = sourceText.split(/\r?\n/);

      const banner = makeBanner();
      banner.classList.add("enter");
      stack.appendChild(banner);
      requestAnimationFrame(()=>banner.classList.add("in"));

      applyAll();

      addItems(10);

      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
