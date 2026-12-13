<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no">
<title>아이패드 그림판</title>
<style>
/* Deliberately simple CSS: compatible with iOS 9 Safari. */
html, body { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #e9edf1; font-family: Helvetica, Arial, sans-serif; -webkit-user-select: none; -webkit-touch-callout: none; }
#bar { box-sizing: border-box; width: 100%; padding: 8px 10px 6px; background: #34495e; color: #fff; }
#tools { white-space: nowrap; overflow: hidden; }
.tool, #clear { display: inline-block; box-sizing: border-box; min-width: 92px; height: 44px; margin: 0 5px 6px 0; padding: 0 12px; border: 2px solid #bdc3c7; border-radius: 7px; background: #fff; color: #243342; font-size: 18px; font-weight: bold; line-height: 40px; text-align: center; vertical-align: middle; }
.tool.selected { border-color: #f1c40f; background: #fdf2ba; color: #17212b; }
#clear { float: right; min-width: 76px; border-color: #e74c3c; color: #c0392b; }
#palette { clear: both; padding-top: 1px; }
.color { display: inline-block; box-sizing: border-box; width: 31px; height: 31px; margin: 0 5px 0 0; border: 3px solid #fff; border-radius: 16px; vertical-align: middle; }
.color.selected { border-color: #f1c40f; box-shadow: 0 0 0 2px #17212b; }
#canvasWrap { box-sizing: border-box; width: 100%; background: #fff; }
#paper { display: block; background: #fff; }
#hint { position: absolute; right: 11px; top: 61px; color: #dfe6e9; font-size: 13px; }
</style>
</head>
<body>
<div id="bar">
  <div id="tools">
    <button type="button" class="tool selected" id="pencil">연필</button>
    <button type="button" class="tool" id="marker">싸인펜</button>
    <button type="button" class="tool" id="eraser">지우개</button>
    <button type="button" id="clear">지우기</button>
  </div>
  <div id="palette"></div>
  <span id="hint">색을 고르세요</span>
</div>
<div id="canvasWrap"><canvas id="paper">이 그림판을 사용하려면 HTML5 Canvas를 지원하는 브라우저가 필요합니다.</canvas></div>

<script type="text/javascript">
(function () {
  var canvas = document.getElementById('paper');
  var wrap = document.getElementById('canvasWrap');
  var ctx = canvas.getContext('2d');
  var bar = document.getElementById('bar');
  var palette = document.getElementById('palette');
  var tool = 'pencil';
  var color = '#000000';
  var drawing = false;
  var lastX = 0, lastY = 0;
  var colors = [
    '#000000','#555555','#aaaaaa','#ffffff','#7f0000','#e61919',
    '#ff7f00','#ffd11a','#ffff00','#8cc63f','#00a651','#00a99d',
    '#00aeef','#0071bc','#3f51b5','#662d91','#92278f','#ed1e79',
    '#8b5a2b','#c69c6d','#f5d0a9','#7a4a21','#4b2e1f','#6b6b2b'
  ];

  function stopEvent(e) { if (e && e.preventDefault) { e.preventDefault(); } }
  function setTool(name) {
    tool = name;
    document.getElementById('pencil').className = 'tool' + (name === 'pencil' ? ' selected' : '');
    document.getElementById('marker').className = 'tool' + (name === 'marker' ? ' selected' : '');
    document.getElementById('eraser').className = 'tool' + (name === 'eraser' ? ' selected' : '');
  }
  function setColor(value, el) {
    color = value;
    var buttons = palette.getElementsByTagName('button');
    var i;
    for (i = 0; i < buttons.length; i++) { buttons[i].className = 'color'; }
    el.className = 'color selected';
  }
  function makePalette() {
    var i, b;
    for (i = 0; i < colors.length; i++) {
      b = document.createElement('button');
      b.type = 'button'; b.className = 'color' + (i === 0 ? ' selected' : '');
      b.style.backgroundColor = colors[i]; b.title = '색상 ' + (i + 1);
      b.setAttribute('data-color', colors[i]);
      b.onclick = function () { setColor(this.getAttribute('data-color'), this); };
      palette.appendChild(b);
    }
  }
  function resizeCanvas() {
    var old = document.createElement('canvas');
    old.width = canvas.width; old.height = canvas.height;
    if (old.width && old.height) { old.getContext('2d').drawImage(canvas, 0, 0); }
    var h = window.innerHeight - bar.offsetHeight;
    if (h < 100) { h = 100; }
    canvas.width = window.innerWidth;
    canvas.height = h;
    wrap.style.height = h + 'px';
    ctx.fillStyle = '#ffffff'; ctx.fillRect(0, 0, canvas.width, canvas.height);
    if (old.width && old.height) { ctx.drawImage(old, 0, 0); }
  }
  function point(e) {
    var touch = e.touches && e.touches.length ? e.touches[0] : e;
    var rect = canvas.getBoundingClientRect();
    return { x: touch.clientX - rect.left, y: touch.clientY - rect.top };
  }
  function prepareStroke() {
    ctx.lineCap = 'round'; ctx.lineJoin = 'round';
    if (tool === 'eraser') { ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 28; }
    else if (tool === 'marker') { ctx.strokeStyle = color; ctx.lineWidth = 14; }
    else { ctx.strokeStyle = color; ctx.lineWidth = 3; }
  }
  function start(e) {
    stopEvent(e); var p = point(e); drawing = true; lastX = p.x; lastY = p.y; prepareStroke();
    ctx.beginPath(); ctx.arc(lastX, lastY, ctx.lineWidth / 2, 0, Math.PI * 2, false); ctx.fillStyle = ctx.strokeStyle; ctx.fill();
  }
  function move(e) {
    if (!drawing) { return; } stopEvent(e); var p = point(e); ctx.beginPath(); ctx.moveTo(lastX, lastY); ctx.lineTo(p.x, p.y); ctx.stroke(); lastX = p.x; lastY = p.y;
  }
  function end(e) { if (drawing) { stopEvent(e); } drawing = false; }
  function clearPaper() { if (window.confirm('그림을 모두 지울까요?')) { ctx.fillStyle = '#ffffff'; ctx.fillRect(0, 0, canvas.width, canvas.height); } }

  makePalette(); resizeCanvas();
  document.getElementById('pencil').onclick = function () { setTool('pencil'); };
  document.getElementById('marker').onclick = function () { setTool('marker'); };
  document.getElementById('eraser').onclick = function () { setTool('eraser'); };
  document.getElementById('clear').onclick = clearPaper;
  canvas.addEventListener('touchstart', start, false);
  canvas.addEventListener('touchmove', move, false);
  canvas.addEventListener('touchend', end, false);
  canvas.addEventListener('touchcancel', end, false);
  canvas.addEventListener('mousedown', start, false);
  canvas.addEventListener('mousemove', move, false);
  canvas.addEventListener('mouseup', end, false);
  canvas.addEventListener('mouseout', end, false);
  document.addEventListener('touchmove', function (e) { if (drawing) { stopEvent(e); } }, false);
  window.addEventListener('orientationchange', function () { window.setTimeout(resizeCanvas, 300); }, false);
  window.addEventListener('resize', resizeCanvas, false);
}());
</script>
</body>
</html>
