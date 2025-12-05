<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>आनंद बाबू का पेंटिंग ऐप — Anand Babu Painting App (Pro)</title>
<meta name="author" content="Anand Babu">
<meta name="description" content="Full-featured painting app by Anand Babu — layers, brushes, shapes, export, autosave, PWA-ready">

<!-- Optional: include jsPDF from CDN for PDF export -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
  :root{ --bg:#f7fafc; --card:#fff; --muted:#6b7280; --primary:#2563eb; --accent:#f97316 }
  html,body{height:100%;margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,'Noto Sans',sans-serif;background:var(--bg);color:#0f172a}
  .app { max-width:1200px;margin:18px auto;padding:18px; }
  header{display:flex;align-items:center;justify-content:space-between;gap:12px}
  .title {font-size:20px;font-weight:700}
  .credit {font-size:13px;color:var(--muted)}
  .toolbar { display:flex;flex-wrap:wrap;gap:8px;background:var(--card);padding:10px;border-radius:10px;box-shadow:0 4px 14px rgba(2,6,23,.06);margin-top:12px}
  .controls { display:flex;gap:6px;flex-wrap:wrap;align-items:center }
  button,input,select{font-size:14px;padding:8px;border-radius:8px;border:1px solid #e6e9ef;background:white;cursor:pointer}
  button.primary{background:var(--primary);color:white;border:none}
  .canvas-area { display:flex;gap:12px;margin-top:12px }
  .left { flex:1; min-width:620px; background:var(--card); padding:12px;border-radius:10px; box-shadow:0 6px 18px rgba(2,6,23,.06) }
  .right { width:320px; min-width:280px; background:var(--card); padding:12px;border-radius:10px; box-shadow:0 6px 18px rgba(2,6,23,.06); height:fit-content }
  .layers { max-height:340px; overflow:auto; margin-top:8px }
  .layer-item{display:flex;align-items:center;justify-content:space-between;padding:8px;border-radius:8px;border:1px solid #eef2ff;margin-bottom:8px}
  .stage { position:relative;width:100%;height:600px;background:linear-gradient(180deg,#fff,#f8fafc);border-radius:8px;overflow:hidden;border:1px solid #e6e9ef }
  .stage .layer-canvas{ position:absolute; left:0; top:0; width:100%; height:100%; touch-action:none }
  .status { margin-top:8px;font-size:13px;color:var(--muted) }
  label.small{font-size:12px;color:var(--muted);margin-right:6px}
  .footer { margin-top:12px;font-size:13px;color:var(--muted) }
  .shape-handle{ width:10px;height:10px;background:var(--primary);position:absolute;border-radius:2px; }
  .history-list { max-height:220px; overflow:auto;border:1px dashed #e6edf3;padding:8px;border-radius:8px;margin-top:8px }
  .sticker-row img{ width:50px;height:50px;margin:6px;cursor:pointer;border-radius:6px;border:1px solid #eee }
  .badge{font-size:12px;padding:4px 8px;border-radius:999px;background:#eef2ff;color:var(--primary) }
  .lang-toggle{display:flex;gap:6px}
  /* responsive */
  @media (max-width:980px){ .canvas-area{flex-direction:column} .left{min-width:auto} .right{width:100%} .stage{height:480px} }
</style>
</head>
<body>
<div class="app">
  <header>
    <div>
      <div class="title">आनंद बाबू का पेंटिंग ऐप — Anand Babu Painting App <span class="badge">Creator: Anand Babu</span></div>
      <div class="credit">Designed & built by Anand Babu — Use & modify freely</div>
    </div>
    <div class="lang-toggle">
      <label class="small">Language:</label>
      <button id="langEn" class="badge" onclick="setUI('en')">EN</button>
      <button id="langHi" class="badge" onclick="setUI('hi')">HI</button>
    </div>
  </header>

  <div class="toolbar">
    <div class="controls">
      <!-- tools -->
      <select id="toolSelect" onchange="selectTool(this.value)">
        <option value="pencil">Pencil</option>
        <option value="brush">Brush</option>
        <option value="marker">Marker</option>
        <option value="neon">Neon (Glow)</option>
        <option value="spray">Spray</option>
        <option value="eraser">Eraser</option>
        <option value="bucket">Fill Bucket</option>
        <option value="eyedrop">Eyedropper</option>
        <option value="shape">Shape Tool</option>
        <option value="text">Text</option>
        <option value="sticker">Sticker</option>
        <option value="move">Select / Move</option>
      </select>

      <label class="small">Color</label>
      <input type="color" id="colorPicker" value="#000000">

      <label class="small">Size</label>
      <input type="range" id="sizeRange" min="1" max="80" value="6">

      <label class="small">Eraser Size</label>
      <input type="range" id="eraserSize" min="4" max="120" value="30">

      <label class="small">Opacity</label>
      <input type="range" id="opacityRange" min="0.05" max="1" step="0.05" value="1">

      <button class="primary" onclick="addLayer()">+ Layer</button>
      <button onclick="mergeDown()">Merge Down</button>
      <button onclick="undo()">Undo</button>
      <button onclick="redo()">Redo</button>

    </div>

    <div style="margin-left:auto" class="controls">
      <button onclick="importImage()">Import BG</button>
      <button onclick="exportPNG()">Export PNG</button>
      <button onclick="exportJPEG()">Export JPEG</button>
      <button onclick="exportPDF()">Export PDF</button>
      <button onclick="shareImage()">Share</button>
      <button onclick="clearAll()">Clear</button>
      <button onclick="toggleHistory()">History</button>
    </div>
  </div>

  <div class="canvas-area">
    <div class="left">
      <div class="stage" id="stage">
        <!-- canvases will be injected here as layers -->
      </div>
      <div class="status" id="status">Status: Ready — Autosave ON</div>
      <div class="footer">Creator Credit: <strong>Anand Babu</strong></div>
    </div>

    <aside class="right">
      <h4>Layers</h4>
      <div class="layers" id="layersPanel"></div>

      <h4 style="margin-top:10px">Filters / Effects</h4>
      <div>
        <label class="small">Brightness</label><input id="filterBrightness" type="range" min="0.2" max="2" step="0.05" value="1" onchange="applyFilters()"><br>
        <label class="small">Contrast</label><input id="filterContrast" type="range" min="0.2" max="2" step="0.05" value="1" onchange="applyFilters()"><br>
        <label class="small">Blur (px)</label><input id="filterBlur" type="range" min="0" max="10" step="1" value="0" onchange="applyFilters()"><br>
        <label class="small"><input id="filterGray" type="checkbox" onchange="applyFilters()"> Grayscale</label>
      </div>

      <h4 style="margin-top:10px">Stickers</h4>
      <div class="sticker-row" id="stickersRow"></div>

      <h4 style="margin-top:10px">History (Saved)</h4>
      <div class="history-list" id="historyList"></div>
    </aside>
  </div>
</div>

<script>
/* -------------------------------
  Powerful Painting App — Single File
  Features included:
  - Multi-layer canvases
  - Brushes: pencil, brush, marker, neon, spray
  - Eraser, bucket fill, eyedropper
  - Shapes with move/resize
  - Text tool
  - Stickers
  - Filters (brightness/contrast/blur/grayscale)
  - Undo/Redo (stack)
  - Autosave, history (localStorage)
  - Import background, export PNG/JPEG/PDF, share
  - Creator credit shown
  - Language toggle (EN/HI)
---------------------------------*/

// ---------- Globals ----------
const stage = document.getElementById('stage');
const layersPanel = document.getElementById('layersPanel');
const historyList = document.getElementById('historyList');
const stickersRow = document.getElementById('stickersRow');
const statusEl = document.getElementById('status');

let layers = []; // each: {id, name, canvas, ctx, visible, opacity, blend}
let activeLayer = null;
let uiLang = 'en';
let tool = 'pencil';
let color = '#000000';
let size = 6;
let eraserSize = 30;
let opacity = 1;
let isDrawing = false;
let lastPos = null;
let undoStacks = {}; // per-layer undo
let redoStacks = {};
let autosaveTimer = null;
let historySaved = getSavedDrawings();

// ---------- Utilities ----------
function uid(prefix='L'){ return prefix + Math.random().toString(36).slice(2,9); }
function px(v){ return Math.round(v) + 'px'; }
function setStatus(txt){ statusEl.innerText = 'Status: ' + txt; }

// ---------- Layer Management ----------
function createLayer(name='Layer'){
  const id = uid();
  const canvas = document.createElement('canvas');
  canvas.className = 'layer-canvas';
  canvas.width = stage.clientWidth;
  canvas.height = stage.clientHeight;
  canvas.style.zIndex = layers.length;
  canvas.style.pointerEvents = 'auto';
  canvas.dataset.layerId = id;

  const ctx = canvas.getContext('2d');
  // set white background initially for base layer if first
  // append
  stage.appendChild(canvas);

  const layer = { id, name, canvas, ctx, visible:true, opacity:1, blend:'source-over' };
  layers.push(layer);
  activeLayer = layer;
  undoStacks[id] = [];
  redoStacks[id] = [];
  renderLayersPanel();
  pushUndo(); // save state
  attachCanvasEvents(canvas);
  applyFilters(); // sync filters
  return layer;
}

function addLayer(){
  createLayer('Layer ' + (layers.length+1));
  setStatus('Layer added');
}

// Remove or toggle functions
function toggleLayerVisibility(id){
  const L = layers.find(x=>x.id===id);
  if(!L) return;
  L.visible = !L.visible;
  L.canvas.style.display = L.visible ? 'block' : 'none';
  renderLayersPanel();
}
function deleteLayer(id){
  const idx = layers.findIndex(x=>x.id===id);
  if(idx===-1) return;
  if(!confirm('Delete layer?')) return;
  const L = layers[idx];
  stage.removeChild(L.canvas);
  layers.splice(idx,1);
  delete undoStacks[L.id]; delete redoStacks[L.id];
  activeLayer = layers[layers.length-1] || null;
  renderLayersPanel();
  setStatus('Layer deleted');
}
function renameLayer(id){
  const L = layers.find(x=>x.id===id);
  if(!L) return;
  const n = prompt('Rename layer', L.name);
  if(n) { L.name = n; renderLayersPanel(); }
}
function selectLayer(id){
  const L = layers.find(x=>x.id===id);
  if(!L) return;
  activeLayer = L;
  renderLayersPanel();
  setStatus('Active: ' + L.name);
}

// Merge top active layer down
function mergeDown(){
  if(!activeLayer) return;
  const idx = layers.indexOf(activeLayer);
  if(idx <= 0){ alert('No lower layer to merge into'); return; }
  const lower = layers[idx-1];
  // draw active onto lower
  lower.ctx.globalAlpha = activeLayer.opacity;
  lower.ctx.globalCompositeOperation = activeLayer.blend || 'source-over';
  lower.ctx.drawImage(activeLayer.canvas, 0, 0);
  // remove active
  stage.removeChild(activeLayer.canvas);
  layers.splice(idx,1);
  delete undoStacks[activeLayer.id]; delete redoStacks[activeLayer.id];
  activeLayer = lower;
  renderLayersPanel();
  pushUndo();
  setStatus('Merged down');
}

// Render layers panel UI
function renderLayersPanel(){
  layersPanel.innerHTML = '';
  // show top-to-bottom
  [...layers].reverse().forEach(L=>{
    const row = document.createElement('div'); row.className = 'layer-item';
    row.innerHTML = `
      <div style="display:flex;gap:8px;align-items:center">
        <input type="checkbox" ${L.visible?'checked':''} onchange="toggleLayerVisibility('${L.id}')"/>
        <div style="min-width:110px;cursor:pointer" onclick="selectLayer('${L.id}')">${L.name}${L===activeLayer?' ✅':''}</div>
        <small style="color:${L===activeLayer? '#0f172a':'#6b7280'}">${L.visible? 'Visible':'Hidden'}</small>
      </div>
      <div style="display:flex;gap:6px;">
        <button onclick="renameLayer('${L.id}')">Rename</button>
        <button onclick="deleteLayer('${L.id}')">Delete</button>
      </div>
    `;
    layersPanel.appendChild(row);
  });
}

// ---------- Canvas & Resize ----------
function resizeAll(){
  const w = stage.clientWidth, h = stage.clientHeight;
  layers.forEach(L=>{
    // preserve content
    const tmp = document.createElement('canvas'); tmp.width = L.canvas.width; tmp.height = L.canvas.height;
    tmp.getContext('2d').drawImage(L.canvas,0,0);
    L.canvas.width = w;
    L.canvas.height = h;
    L.canvas.style.width = '100%';
    L.canvas.style.height = '100%';
    L.ctx.drawImage(tmp,0,0, w, h);
  });
}
window.addEventListener('resize', ()=>{ resizeAll(); });

// ---------- Events: draw / move / shapes ----------
function attachCanvasEvents(canvas){
  // support mouse + touch
  canvas.addEventListener('pointerdown', (ev)=>{ pointerDown(ev, canvas); });
  canvas.addEventListener('pointermove', (ev)=>{ pointerMove(ev, canvas); });
  canvas.addEventListener('pointerup', (ev)=>{ pointerUp(ev, canvas); });
  canvas.addEventListener('pointerleave', (ev)=>{ pointerUp(ev, canvas); });
}

function getPointerPos(ev){
  const rect = stage.getBoundingClientRect();
  const x = (ev.clientX - rect.left);
  const y = (ev.clientY - rect.top);
  return {x, y};
}

// Shape storage & interaction
let liveShape = null; // {type,sx,sy,ex,ey,layer}
let selectedShape = null; // pointer to shape object if move selected
let shapes = []; // global list of shapes with layer id etc.

function pointerDown(ev, canvas){
  ev.preventDefault();
  const pos = getPointerPos(ev);
  lastPos = pos;
  const L = activeLayer;
  if(!L) return;
  isDrawing = true;

  if(tool === 'bucket'){
    // flood fill on active layer
    const rgb = hexToRgb(color);
    floodFillOnLayer(L, Math.floor(pos.x), Math.floor(pos.y), rgb);
    pushUndo();
    return;
  }
  if(tool === 'eyedrop'){
    const px = L.ctx.getImageData(Math.floor(pos.x), Math.floor(pos.y),1,1).data;
    color = rgbToHex(px[0],px[1],px[2]);
    document.getElementById('colorPicker').value = color;
    setStatus('Picked color ' + color);
    return;
  }
  if(tool === 'sticker'){
    placeStickerAt(pos.x,pos.y);
    pushUndo();
    return;
  }
  if(tool === 'text'){
    const txt = prompt('Enter text:');
    if(txt){
      L.ctx.save();
      L.ctx.fillStyle = color;
      L.ctx.globalAlpha = opacity;
      L.ctx.font = `${Math.max(12,size*2)}px sans-serif`;
      L.ctx.fillText(txt, pos.x, pos.y);
      L.ctx.restore();
      pushUndo();
    }
    return;
  }
  if(tool === 'shape'){
    liveShape = { type: document.getElementById('toolSelect').value || 'line', sx: pos.x, sy: pos.y, ex: pos.x, ey: pos.y, layer: L.id };
    // snapshot preview by saving dataURL
    previewBackup = L.canvas.toDataURL();
    return;
  }
  if(tool === 'move'){
    // shape/object selection: check shapes array top-down
    for(let i=shapes.length-1;i>=0;i--){
      const s = shapes[i];
      if(s.layer !== L.id) continue;
      if(pointInShape(pos.x,pos.y,s)){
        selectedShape = s;
        selectedShape.offset = { x: pos.x - s.sx, y: pos.y - s.sy };
        setStatus('Shape selected');
        return;
      }
    }
    // else maybe start drawing if not selecting
  }

  // else: free drawing
  L.ctx.beginPath();
  L.ctx.lineCap = 'round';
  L.ctx.lineJoin = 'round';
  L.ctx.strokeStyle = (tool === 'eraser')? '#ffffff': color;
  L.ctx.lineWidth = (tool === 'eraser')? eraserSize : size;
  L.ctx.globalAlpha = opacity;
  L.ctx.moveTo(pos.x, pos.y);
  // special: neon/shadow
  if(tool === 'neon'){ L.ctx.shadowBlur = 18; L.ctx.shadowColor = color; }
  // spray: we will paint in pointerMove
}

function pointerMove(ev, canvas){
  if(!isDrawing) return;
  const pos = getPointerPos(ev);
  const L = activeLayer;
  if(!L) return;

  // live shape preview
  if(liveShape){
    liveShape.ex = pos.x; liveShape.ey = pos.y;
    // draw preview by restoring backup and drawing shape on top
    restorePreviewForLayer(liveShape.layer);
    drawShapePreview(liveShape, true);
    return;
  }

  // moving selected shape
  if(selectedShape){
    // compute dx,dy from last pointer
    const dx = pos.x - lastPos.x;
    const dy = pos.y - lastPos.y;
    selectedShape.sx += dx; selectedShape.sy += dy;
    selectedShape.ex += dx; selectedShape.ey += dy;
    // redraw that layer
    redrawLayerShapes(selectedShape.layer);
    lastPos = pos;
    return;
  }

  // free drawing
  if(tool === 'spray'){
    for(let i=0;i<10;i++){
      const a = Math.random()*Math.PI*2;
      const r = Math.random()*size;
      L.ctx.fillStyle = color;
      L.ctx.fillRect(pos.x + Math.cos(a)*r, pos.y + Math.sin(a)*r, 1.5, 1.5);
    }
  } else {
    L.ctx.lineTo(pos.x, pos.y);
    L.ctx.stroke();
  }
  lastPos = pos;
}

function pointerUp(ev, canvas){
  if(!isDrawing) return;
  isDrawing = false;
  // finalize neon shadow
  if(activeLayer && activeLayer.ctx) activeLayer.ctx.shadowBlur = 0;

  if(liveShape){
    // draw final shape on layer and store shape metadata
    const s = {...liveShape};
    drawShapeFinal(s);
    shapes.push(s);
    liveShape = null;
    pushUndo();
    return;
  }
  if(selectedShape){
    selectedShape = null;
    pushUndo();
    return;
  }
  // push undo for drawing
  pushUndo();
}

/* ---------- Shape helpers ---------- */
function drawShapePreview(shape, isPreview){
  const L = layers.find(x=>x.id===shape.layer);
  if(!L) return;
  const ctx = L.ctx;
  ctx.save();
  ctx.strokeStyle = color;
  ctx.lineWidth = size;
  ctx.setLineDash([6,6]);
  switch(shape.type){
    case 'line': ctx.beginPath(); ctx.moveTo(shape.sx,shape.sy); ctx.lineTo(shape.ex,shape.ey); ctx.stroke(); break;
    case 'rectangle': ctx.strokeRect(shape.sx,shape.sy, shape.ex-shape.sx, shape.ey-shape.sy); break;
    case 'circle': {
      const cx = (shape.sx+shape.ex)/2, cy=(shape.sy+shape.ey)/2;
      const r = Math.hypot(shape.ex-shape.sx, shape.ey-shape.sy)/2;
      ctx.beginPath(); ctx.arc(cx,cy,r,0,Math.PI*2); ctx.stroke(); break;
    }
    case 'triangle': {
      ctx.beginPath(); ctx.moveTo(shape.sx,shape.sy); ctx.lineTo(shape.ex,shape.ey); ctx.lineTo(shape.sx-(shape.ex-shape.sx), shape.ey); ctx.closePath(); ctx.stroke(); break;
    }
  }
  ctx.restore();
}

function drawShapeFinal(shape){
  const L = layers.find(x=>x.id===shape.layer);
  if(!L) return;
  const ctx = L.ctx;
  ctx.save();
  ctx.strokeStyle = color;
  ctx.lineWidth = size;
  ctx.globalAlpha = opacity;
  ctx.setLineDash([]);
  switch(shape.type){
    case 'line': ctx.beginPath(); ctx.moveTo(shape.sx,shape.sy); ctx.lineTo(shape.ex,shape.ey); ctx.stroke(); break;
    case 'rectangle': ctx.strokeRect(shape.sx,shape.sy, shape.ex-shape.sx, shape.ey-shape.sy); break;
    case 'circle': {
      const cx = (shape.sx+shape.ex)/2, cy=(shape.sy+shape.ey)/2;
      const r = Math.hypot(shape.ex-shape.sx, shape.ey-shape.sy)/2;
      ctx.beginPath(); ctx.arc(cx,cy,r,0,Math.PI*2); ctx.stroke(); break;
    }
    case 'triangle': {
      ctx.beginPath(); ctx.moveTo(shape.sx,shape.sy); ctx.lineTo(shape.ex,shape.ey); ctx.lineTo(shape.sx-(shape.ex-shape.sx),shape.ey); ctx.closePath(); ctx.stroke(); break;
    }
  }
  ctx.restore();
}

function pointInShape(x,y,s){
  // simple bounding-box test for selection
  const minX = Math.min(s.sx,s.ex), maxX = Math.max(s.sx,s.ex);
  const minY = Math.min(s.sy,s.ey), maxY = Math.max(s.sy,s.ey);
  return x>=minX && x<=maxX && y>=minY && y<=maxY;
}

function redrawLayerShapes(layerId){
  // clear canvas then draw shapes belonging to layer
  const L = layers.find(x=>x.id===layerId);
  if(!L) return;
  L.ctx.clearRect(0,0,L.canvas.width,L.canvas.height);
  // optionally keep previous raster content (this design treats shapes as drawn objects)
  shapes.filter(s=>s.layer===layerId).forEach(s=> drawShapeFinal(s));
}

// ---------- Undo/Redo ----------
function pushUndo(){
  if(!activeLayer) return;
  const id = activeLayer.id;
  undoStacks[id] = undoStacks[id] || [];
  undoStacks[id].push(activeLayer.canvas.toDataURL());
  if(undoStacks[id].length>60) undoStacks[id].shift();
  // clear redo for that layer
  redoStacks[id] = [];
}
function undo(){
  if(!activeLayer) return;
  const id = activeLayer.id;
  if(!undoStacks[id] || !undoStacks[id].length) return alert('Nothing to undo');
  const prev = undoStacks[id].pop();
  redoStacks[id].push(activeLayer.canvas.toDataURL());
  const img = new Image();
  img.onload = ()=> { activeLayer.ctx.clearRect(0,0,activeLayer.canvas.width,activeLayer.canvas.height); activeLayer.ctx.drawImage(img,0,0); };
  img.src = prev;
}
function redo(){
  if(!activeLayer) return;
  const id = activeLayer.id;
  if(!redoStacks[id] || !redoStacks[id].length) return alert('Nothing to redo');
  const next = redoStacks[id].pop();
  undoStacks[id].push(activeLayer.canvas.toDataURL());
  const img = new Image();
  img.onload = ()=> { activeLayer.ctx.clearRect(0,0,activeLayer.canvas.width,activeLayer.canvas.height); activeLayer.ctx.drawImage(img,0,0); };
  img.src = next;
}

// ---------- Fill Bucket (scanline) ----------
function floodFillOnLayer(L, startX, startY, fillRGB){
  try{
    const w = L.canvas.width, h = L.canvas.height;
    const img = L.ctx.getImageData(0,0,w,h);
    const data = img.data;
    const idx = (Math.floor(startY)*w + Math.floor(startX))*4;
    const target = [data[idx],data[idx+1],data[idx+2],data[idx+3]];
    const fill = [fillRGB.r, fillRGB.g, fillRGB.b, 255];
    if(colorsMatch(target, fill)) return;
    const stack = [[Math.floor(startX),Math.floor(startY)]];
    while(stack.length){
      const [x,y] = stack.pop();
      if(x<0||y<0||x>=w||y>=h) continue;
      const i = (y*w+x)*4;
      if(!colorsMatch([data[i],data[i+1],data[i+2],data[i+3]], target)) continue;
      data[i]=fill[0]; data[i+1]=fill[1]; data[i+2]=fill[2]; data[i+3]=fill[3];
      stack.push([x+1,y]); stack.push([x-1,y]); stack.push([x,y+1]); stack.push([x,y-1]);
    }
    L.ctx.putImageData(img,0,0);
  }catch(e){ console.error('fill error',e); }
}
function colorsMatch(a,b){ return a[0]===b[0]&&a[1]===b[1]&&a[2]===b[2]&&a[3]===b[3]; }

// ---------- Eyedropper helpers ----------
function hexToRgb(hex){
  hex = hex.replace('#','');
  if(hex.length===3) hex = hex.split('').map(ch=>ch+ch).join('');
  return { r: parseInt(hex.slice(0,2),16), g: parseInt(hex.slice(2,4),16), b: parseInt(hex.slice(4,6),16) };
}
function rgbToHex(r,g,b){
  return '#'+[r,g,b].map(v=>v.toString(16).padStart(2,'0')).join('');
}

// ---------- Stickers ----------
const stickerData = [
  '<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120"><polygon points="60,8 73,48 116,48 84,74 94,114 60,92 26,114 36,74 4,48 47,48" fill="#ffd54a" stroke="#f59e0b" stroke-width="4"/></svg>',
  '<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120"><path d="M60 104s-42-26-42-54a24 24 0 0 1 48 0 24 24 0 0 1 48 0c0 28-42 54-42 54z" fill="#f472b6" stroke="#be185d" stroke-width="3"/></svg>'
];
function renderStickers(){
  stickersRow.innerHTML = '';
  stickerData.forEach(s=>{
    const img = new Image();
    img.src = 'data:image/svg+xml;utf8,' + encodeURIComponent(s);
    img.onclick = ()=>{ currentSticker = img; tool = 'sticker'; selectToolInUI('sticker'); setStatus('Sticker selected'); };
    stickersRow.appendChild(img);
  });
}
let currentSticker = null;
function placeStickerAt(x,y){
  if(!currentSticker || !activeLayer) return;
  activeLayer.ctx.drawImage(currentSticker, x-40, y-40, 80,80);
}

// ---------- Filters ----------
function applyFilters(){
  // apply CSS filter to stage (simple)
  const b = parseFloat(document.getElementById('filterBrightness').value||1);
  const c = parseFloat(document.getElementById('filterContrast').value||1);
  const blur = parseInt(document.getElementById('filterBlur').value||0);
  const gray = document.getElementById('filterGray').checked ? 'grayscale(1)' : '';
  stage.style.filter = `${gray} brightness(${b}) contrast(${c}) blur(${blur}px)`;
}

// ---------- History (localStorage) ----------
const LS_KEY = 'anand_painter_history_v1';
function getSavedDrawings(){ try{ return JSON.parse(localStorage.getItem(LS_KEY) || '[]'); }catch(e){return[];} }
function saveToHistory(name='Drawing'){
  const merged = exportMergedDataURL();
  const arr = getSavedDrawings();
  arr.unshift({id:Date.now(), name, data:merged, created: new Date().toISOString()});
  if(arr.length>60) arr.pop();
  localStorage.setItem(LS_KEY, JSON.stringify(arr));
  renderHistoryList();
}
function renderHistoryList(){
  const arr = getSavedDrawings();
  historyList.innerHTML = '';
  if(!arr.length){ historyList.innerHTML = '<div style="color:#6b7280">No saved drawings</div>'; return; }
  arr.forEach(item=>{
    const div = document.createElement('div');
    div.style.display='flex'; div.style.justifyContent='space-between'; div.style.alignItems='center';
    div.style.marginBottom='8px';
    div.innerHTML = `<div style="display:flex;align-items:center;gap:8px">
      <img src="${item.data}" style="width:48px;height:32px;object-fit:cover;border-radius:4px;border:1px solid #eee"/>
      <div><div style="font-size:13px">${item.name}</div><div style="font-size:11px;color:#6b7280">${new Date(item.created).toLocaleString()}</div></div>
    </div>
    <div>
      <button onclick='loadFromHistory("${item.data}")'>Load</button>
      <button onclick='deleteHistory(${item.id||item.created})'>Delete</button>
    </div>`;
    historyList.appendChild(div);
  });
}
function loadFromHistory(dataUrl){
  if(!confirm('Load drawing? Current canvas will be replaced.')) return;
  // put image across base layer
  if(!layers.length) createLayer('Layer 1');
  const base = layers[0];
  const img = new Image();
  img.onload = ()=>{ base.ctx.clearRect(0,0,base.canvas.width, base.canvas.height); base.ctx.drawImage(img,0,0, base.canvas.width, base.canvas.height); pushUndo(); };
  img.src = dataUrl;
}
function deleteHistory(id){
  let arr = getSavedDrawings();
  arr = arr.filter(x=>x.id !== id);
  localStorage.setItem(LS_KEY, JSON.stringify(arr));
  renderHistoryList();
}

// ---------- Export functions ----------
function exportMergedDataURL(){
  // merge all visible layers into a temporary canvas
  const w = stage.clientWidth, h = stage.clientHeight;
  const tmp = document.createElement('canvas');
  tmp.width = w; tmp.height = h;
  const tctx = tmp.getContext('2d');
  tctx.fillStyle = '#ffffff'; tctx.fillRect(0,0,w,h);
  layers.forEach(L=>{
    if(!L.visible) return;
    tctx.globalAlpha = L.opacity;
    tctx.globalCompositeOperation = L.blend || 'source-over';
    tctx.drawImage(L.canvas,0,0);
  });
  return tmp.toDataURL('image/png');
}
function exportPNG(){
  const url = exportMergedDataURL();
  const a = document.createElement('a'); a.href = url; a.download = `AnandBabu_Drawing_${Date.now()}.png`; a.click();
}
function exportJPEG(){
  const url = exportMergedDataURL().replace('image/png','image/jpeg');
  const a = document.createElement('a'); a.href = url; a.download = `AnandBabu_Drawing_${Date.now()}.jpg`; a.click();
}
async function exportPDF(){
  const { jsPDF } = window.jspdf;
  const img = exportMergedDataURL();
  const pdf = new jsPDF({ orientation:'landscape', unit:'px', format:[stage.clientWidth, stage.clientHeight] });
  pdf.addImage(img,'PNG',0,0, stage.clientWidth, stage.clientHeight);
  pdf.save(`AnandBabu_Drawing_${Date.now()}.pdf`);
}
async function shareImage(){
  if(!navigator.canShare){ alert('Share not supported in this browser'); return; }
  const data = exportMergedDataURL();
  const res = await fetch(data);
  const blob = await res.blob();
  const file = new File([blob], `AnandBabu_Drawing_${Date.now()}.png`, { type: blob.type });
  try {
    await navigator.share({ files:[file], title: 'My Drawing', text: 'Made with Anand Babu Painting App' });
  } catch(e){ console.error(e); }
}

// ---------- Import background ----------
function importImage(){
  const inp = document.createElement('input'); inp.type='file'; inp.accept='image/*';
  inp.onchange = (ev)=>{
    const f = ev.target.files[0]; if(!f) return;
    const reader = new FileReader();
    reader.onload = ()=>{ const img = new Image(); img.onload = ()=>{
      // draw into active layer
      if(!activeLayer) createLayer('Layer 1');
      activeLayer.ctx.clearRect(0,0, activeLayer.canvas.width, activeLayer.canvas.height);
      activeLayer.ctx.drawImage(img,0,0, activeLayer.canvas.width, activeLayer.canvas.height);
      pushUndo();
    }; img.src = reader.result; };
    reader.readAsDataURL(f);
  };
  inp.click();
}

// ---------- Autosave ----------
function startAutosave(){
  if(autosaveTimer) clearInterval(autosaveTimer);
  autosaveTimer = setInterval(()=>{
    const merged = exportMergedDataURL();
    localStorage.setItem('anand_autosave', merged);
    setStatus('Autosaved at ' + new Date().toLocaleTimeString());
  }, 5000);
}
function loadAutosave(){
  const data = localStorage.getItem('anand_autosave');
  if(!data) return;
  if(confirm('Load autosaved drawing?')) loadFromHistory(data);
}

// ---------- FloodFill / helpers for hex/rgb ----------
function hexToRgbObj(hex){ hex = hex.replace('#',''); if(hex.length===3) hex = hex.split('').map(x=>x+x).join(''); return { r: parseInt(hex.slice(0,2),16), g: parseInt(hex.slice(2,4),16), b: parseInt(hex.slice(4,6),16) }; }

// ---------- Eye-dropper / color pick from merged view ----------
function pickColorFromMerged(x,y){
  const tmp = document.createElement('canvas');
  tmp.width = stage.clientWidth; tmp.height = stage.clientHeight;
  const tctx = tmp.getContext('2d');
  layers.forEach(L => { if(!L.visible) return; tctx.drawImage(L.canvas,0,0); });
  const px = tctx.getImageData(x,y,1,1).data;
  color = rgbToHex(px[0],px[1],px[2]);
  document.getElementById('colorPicker').value = color;
}

// ---------- Select / UI functions ----------
function selectTool(t){
  tool = t;
}
function selectToolInUI(t){
  document.getElementById('toolSelect').value = t;
  tool = t;
}
function setUI(lang){
  uiLang = lang;
  // minimal: switch some labels (could extend)
  if(lang==='hi'){ document.querySelector('.title').innerHTML = "आनंद बाबू का पेंटिंग ऐप — Anand Babu Painting App <span class='badge'>Creator: Anand Babu</span>"; }
  else { document.querySelector('.title').innerHTML = "Anand Babu Painting App — Creator: Anand Babu <span class='badge'>Creator: Anand Babu</span>"; }
}

// ---------- Misc helpers ----------
function clearAll(){
  if(!confirm('Clear all layers?')) return;
  layers.forEach(L=> L.ctx.clearRect(0,0,L.canvas.width,L.canvas.height));
  shapes = [];
  pushUndo();
  setStatus('Cleared');
}
function loadDefaults(){
  // create a base layer
  if(!layers.length) createLayer('Background');
  renderStickers();
  renderHistoryList();
  startAutosave();
  setStatus('Ready');
}

// ---------- Eye-dropper & flood helper functions used earlier ----------
function rgbToHex(r,g,b){ return '#'+[r,g,b].map(v=>v.toString(16).padStart(2,'0')).join(''); }

// ---------- Restore preview for shape (simple: restore last backup for that layer) ----------
let previewBackup = null;
function restorePreviewForLayer(layerId){
  const L = layers.find(x=>x.id===layerId);
  if(!L || !previewBackup) return;
  const img = new Image(); img.onload = ()=>{ L.ctx.clearRect(0,0,L.canvas.width,L.canvas.height); L.ctx.drawImage(img,0,0); };
  img.src = previewBackup;
}

// ---------- Sticker placement helper -----------
function placeStickerAt(x,y){
  if(!currentSticker) return;
  activeLayer.ctx.drawImage(currentSticker, x-30, y-30, 60, 60);
}

// ---------- Attach initial UI binding ----------
document.getElementById('colorPicker').addEventListener('input', (e)=>{ color = e.target.value; });
document.getElementById('sizeRange').addEventListener('input', (e)=>{ size = parseInt(e.target.value); });
document.getElementById('eraserSize').addEventListener('input', (e)=>{ eraserSize = parseInt(e.target.value); });
document.getElementById('opacityRange').addEventListener('input', (e)=>{ opacity = parseFloat(e.target.value); });

// ---------- Load service worker if present (PWA) ----------
if('serviceWorker' in navigator){
  try { navigator.serviceWorker.register('sw.js').then(()=>console.log('sw registered')).catch(()=>{}); } catch(e){ console.warn('sw fail',e); }
}

// ---------- Keyboard shortcuts ----------
window.addEventListener('keydown', (e)=>{
  if((e.ctrlKey||e.metaKey) && e.key==='z') { undo(); }
  if((e.ctrlKey||e.metaKey) && e.key==='y') { redo(); }
  if(e.key === 'b') selectToolInUI('brush');
  if(e.key === 'e') selectToolInUI('eraser');
});

// ---------- Init app ----------
createLayer('Background');
createLayer('Layer 1');
renderStickers();
renderHistoryList();
startAutosave();
setStatus('App ready — Creator: Anand Babu');

// ---------- Helper functions to expose in global (for inline onclick) ----------
window.addLayer = addLayer;
window.mergeDown = mergeDown;
window.selectTool = selectTool;
window.selectToolInUI = selectToolInUI;
window.setUI = setUI;
window.undo = undo;
window.redo = redo;
window.importImage = importImage;
window.exportPNG = exportPNG;
window.exportJPEG = exportJPEG;
window.exportPDF = exportPDF;
window.shareImage = shareImage;
window.clearAll = clearAll;
window.addText = ()=>{ selectToolInUI('text'); setStatus('Text mode'); };
window.addEmoji = ()=>{ const e = prompt('Emoji char'); if(e) { activeLayer.ctx.font = '40px sans-serif'; activeLayer.ctx.fillStyle = color; activeLayer.ctx.fillText(e, 80,80); pushUndo(); } };
window.placeStickerAt = placeStickerAt;
window.getSavedDrawings = getSavedDrawings;
window.loadFromHistory = loadFromHistory;
window.deleteHistory = deleteHistory;
window.toggleHistory = ()=>{ const el = document.querySelector('.history-list'); el.style.display = el.style.display === 'none' ? 'block' : 'none'; };

/* ---------- Extra utilities (FloodFill and Eyedropper usage) ---------- */
/* Because some drawing complexity exists, this demo provides many features; 
   you can request specific adjustments (layer blending, vector exports, better shape handles) 
   and I'll refine the code further. */
</script>
</body>
</html>
