(function () {
  /* ---------- Collection ---------- */
  var products = [
    { id: 1, tag: "Slip dress", name: "Midnight Charmeuse", fabric: "19 momme charmeuse", price: 285, c: ["#071c33", "#14406b", "#9fc3e8"] , image: "https://images.unsplash.com/photo-1595777457583-95e059d581b8?auto=format&fit=crop&w=900&q=85"},
    { id: 2, tag: "Shirt", name: "Ivory Habotai", fabric: "12 momme habotai", price: 190, c: ["#d8cdb8", "#efe6d3", "#fffaf0"] , image: "https://images.unsplash.com/photo-1598554747436-c9293d6a588f?auto=format&fit=crop&w=900&q=85"},
    { id: 3, tag: "Blouse", name: "Garnet Wrap", fabric: "16 momme crepe de chine", price: 215, c: ["#4a0c1c", "#8a1f36", "#e08a9a"] , image: "https://images.unsplash.com/photo-1564257577-0a9a4b9f4b3a?auto=format&fit=crop&w=900&q=85"},
    { id: 4, tag: "Trouser", name: "Saffron Wide-leg", fabric: "22 momme twill", price: 240, c: ["#7a4a05", "#c98a12", "#f6d37a"] , image: "https://images.unsplash.com/photo-1509631179647-0177331693ae?auto=format&fit=crop&w=900&q=85"},
    { id: 5, tag: "Robe", name: "Sage Kimono", fabric: "19 momme charmeuse", price: 320, c: ["#27382c", "#566f58", "#b9d0b4"] , image: "https://images.unsplash.com/photo-1551163943-3f6a855d1153?auto=format&fit=crop&w=900&q=85"},
    { id: 6, tag: "Scarf", name: "Ink Square", fabric: "14 momme twill, 90 x 90 cm, hand-rolled hem", price: 120, c: ["#0d0b1c", "#2a2150", "#8d82d1"] , image: "https://images.unsplash.com/photo-1601924994987-69e26d50dc26?auto=format&fit=crop&w=900&q=85"}
  ];
  var grid = document.getElementById("grid");
  var bag = {};
  var countEl = document.getElementById("bagCount");

  products.forEach(function (p) {
    var el = document.createElement("article");
    el.className = "card";
    el.innerHTML =
      '<div class="swatch" style="--a:' + p.c[0] + ";--b:" + p.c[1] + ";--c:" + p.c[2] + '"><img src="' + p.image + '" alt="' + p.name + '" loading="lazy" onerror="this.style.display=\'none\'"></div>' +
      '<div class="card-body">' +
        '<span class="tag">' + p.tag + "</span>" +
        "<h3>" + p.name + "</h3>" +
        '<span class="meta">' + p.fabric + "</span>" +
        '<div class="buy"><span class="price">$' + p.price + '</span>' +
        '<button class="add" type="button" aria-pressed="false" data-id="' + p.id + '">Add to bag</button></div>' +
      "</div>";
    grid.appendChild(el);
  });

  grid.addEventListener("click", function (e) {
    var btn = e.target.closest(".add");
    if (!btn) return;
    var id = btn.getAttribute("data-id");
    if (bag[id]) { delete bag[id]; btn.setAttribute("aria-pressed", "false"); btn.textContent = "Add to bag"; }
    else { bag[id] = true; btn.setAttribute("aria-pressed", "true"); btn.textContent = "In bag"; }
    countEl.textContent = Object.keys(bag).length;
  });

  /* ---------- Copy address ---------- */
  var note = document.getElementById("copyNote");
  document.getElementById("copyMail").addEventListener("click", function () {
    var text = document.getElementById("mail").textContent;
    function fallback() {
      var r = document.createRange();
      r.selectNodeContents(document.getElementById("mail"));
      var s = window.getSelection(); s.removeAllRanges(); s.addRange(r);
      note.textContent = "Address selected. Press copy on your keyboard.";
    }
    try {
      navigator.clipboard.writeText(text).then(function () { note.textContent = "Address copied."; }, fallback);
    } catch (err) { fallback(); }
  });

  /* ---------- Hint text for touch ---------- */
  try {
    if (window.matchMedia("(hover: none)").matches) {
      document.getElementById("hintText").textContent = "Drag a finger across the silk";
    }
  } catch (e) {}

  /* ---------- Silk shader ---------- */
  var canvas = document.getElementById("silk");
  var gl = null;
  try { gl = canvas.getContext("webgl", { antialias: false, alpha: false, powerPreference: "high-performance" }); } catch (e) {}
  if (!gl) { document.documentElement.classList.add("no-gl"); canvas.style.display = "none"; return; }

  function compile(type, src) {
    var s = gl.createShader(type);
    gl.shaderSource(s, src);
    gl.compileShader(s);
    return gl.getShaderParameter(s, gl.COMPILE_STATUS) ? s : null;
  }
  var vs = compile(gl.VERTEX_SHADER, document.getElementById("vs").textContent);
  var fs = compile(gl.FRAGMENT_SHADER, document.getElementById("fs").textContent);
  if (!vs || !fs) { document.documentElement.classList.add("no-gl"); canvas.style.display = "none"; return; }

  var prog = gl.createProgram();
  gl.attachShader(prog, vs); gl.attachShader(prog, fs); gl.linkProgram(prog);
  if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) { document.documentElement.classList.add("no-gl"); canvas.style.display = "none"; return; }
  gl.useProgram(prog);

  var buf = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, buf);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 3, -1, -1, 3]), gl.STATIC_DRAW);
  var loc = gl.getAttribLocation(prog, "aPos");
  gl.enableVertexAttribArray(loc);
  gl.vertexAttribPointer(loc, 2, gl.FLOAT, false, 0, 0);

  var U = {};
  ["uRes", "uTime", "uAmbient", "uMouse", "uSpeed", "uTrail"].forEach(function (n) { U[n] = gl.getUniformLocation(prog, n); });

  var W = 1, H = 1;
  function resize() {
    var dpr = Math.min(window.devicePixelRatio || 1, 1.25);
    W = window.innerWidth; H = window.innerHeight;
    canvas.width = Math.max(1, Math.round(W * dpr));
    canvas.height = Math.max(1, Math.round(H * dpr));
    gl.viewport(0, 0, canvas.width, canvas.height);
    gl.uniform2f(U.uRes, canvas.width, canvas.height);
  }
  resize();
  window.addEventListener("resize", resize);

  var reduce = window.matchMedia("(prefers-reduced-motion: reduce)");
  var trail = new Float32Array(48);
  for (var i = 0; i < 16; i++) trail[i * 3 + 2] = -100;
  var tIdx = 0, lastX = 99, lastY = 99, lastT = 0;
  var target = [9, 9], mouse = [9, 9], prev = [9, 9], speed = 0, seen = false;
  var t0 = performance.now();

  function toWorld(cx, cy) { return [(cx - W / 2) / H * 2, -(cy - H / 2) / H * 2]; }
  function onMove(cx, cy) {
    var w = toWorld(cx, cy);
    target = w;
    if (!seen) { mouse = w.slice(); prev = w.slice(); seen = true; }
    var now = (performance.now() - t0) / 1000;
    if (!reduce.matches && (Math.hypot(w[0] - lastX, w[1] - lastY) > 0.07 || now - lastT > 0.25)) {
      if (Math.hypot(w[0] - lastX, w[1] - lastY) > 0.02) {
        trail[tIdx * 3] = w[0]; trail[tIdx * 3 + 1] = w[1]; trail[tIdx * 3 + 2] = now;
        tIdx = (tIdx + 1) % 16;
        lastX = w[0]; lastY = w[1]; lastT = now;
      }
    }
  }
  window.addEventListener("pointermove", function (e) { onMove(e.clientX, e.clientY); }, { passive: true });
  window.addEventListener("touchmove", function (e) { if (e.touches[0]) onMove(e.touches[0].clientX, e.touches[0].clientY); }, { passive: true });
  window.addEventListener("touchstart", function (e) { if (e.touches[0]) onMove(e.touches[0].clientX, e.touches[0].clientY); }, { passive: true });
  document.addEventListener("mouseleave", function () { target = [9, 9]; });

  function frame() {
    var now = (performance.now() - t0) / 1000;
    mouse[0] += (target[0] - mouse[0]) * 0.12;
    mouse[1] += (target[1] - mouse[1]) * 0.12;
    var v = Math.min(Math.hypot(mouse[0] - prev[0], mouse[1] - prev[1]) * 40, 1);
    speed += (v - speed) * 0.1;
    prev[0] = mouse[0]; prev[1] = mouse[1];

    gl.uniform1f(U.uTime, now);
    gl.uniform1f(U.uAmbient, reduce.matches ? 0 : now);
    gl.uniform2f(U.uMouse, mouse[0], mouse[1]);
    gl.uniform1f(U.uSpeed, speed);
    gl.uniform3fv(U.uTrail, trail);
    gl.drawArrays(gl.TRIANGLES, 0, 3);
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
})();
