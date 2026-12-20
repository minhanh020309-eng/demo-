# demo-<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ATELIER NOIR — Thiết kế, Stylist & Tạp chí Thời trang</title>
  <style>
    :root {
      --bg: #f7f4ef;
      --paper: #fffdf9;
      --ink: #171514;
      --muted: #66605a;
      --line: #e4ddd3;
      --accent: #8f2d42;
      --accent-soft: #f5e7ea;
      --gold: #a67c37;
      --radius: 14px;
      --shadow: 0 10px 30px rgba(23, 21, 20, 0.06);
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: "Inter", "Segoe UI", system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.55;
    }

    /* Header */
    header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: rgba(255, 253, 249, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--line);
    }
    .nav-wrap {
      max-width: 1240px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      align-items: center;
      justify-content: space-between;
    }
    .brand {
      display: flex;
      align-items: baseline;
      gap: 10px;
    }
    .brand h1 {
      margin: 0;
      font-family: Georgia, "Times New Roman", serif;
      font-size: 1.45rem;
      letter-spacing: 0.14em;
      font-weight: 600;
    }
    .brand span {
      font-size: 0.78rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.08em;
    }
    nav {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }
    .tab-btn {
      border: 1px solid var(--line);
      background: var(--paper);
      color: var(--ink);
      padding: 9px 16px;
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.9rem;
      font-weight: 500;
      transition: all 0.2s ease;
    }
    .tab-btn:hover { border-color: var(--ink); }
    .tab-btn.active {
      background: var(--ink);
      color: var(--paper);
      border-color: var(--ink);
    }

    /* Layout */
    main {
      max-width: 1240px;
      margin: 24px auto 64px;
      padding: 0 20px;
    }
    section.module { display: none; }
    section.module.active { display: block; animation: fadeIn 0.25s ease; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 340px 1fr;
      gap: 22px;
      align-items: start;
    }
    @media (max-width: 940px) {
      .grid-2 { grid-template-columns: 1fr; }
    }

    .card {
      background: var(--paper);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 18px;
      box-shadow: var(--shadow);
    }
    .card h2, .card h3 {
      margin: 0 0 10px;
      font-family: Georgia, "Times New Roman", serif;
      font-weight: 600;
    }
    .muted { color: var(--muted); font-size: 0.9rem; }

    /* Controls */
    .field { margin-bottom: 14px; }
    .field label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--muted);
      margin-bottom: 6px;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }
    select, input[type="range"], input[type="text"], textarea {
      width: 100%;
      padding: 9px 11px;
      border-radius: 10px;
      border: 1px solid var(--line);
      background: #fff;
      color: var(--ink);
      font-size: 0.92rem;
    }
    .swatches {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }
    .swatch {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      border: 2px solid transparent;
      cursor: pointer;
      box-shadow: inset 0 0 0 1px rgba(0,0,0,0.15);
    }
    .swatch.active {
      border-color: var(--ink);
      transform: scale(1.1);
    }
    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }
    button.btn {
      border: 1px solid var(--ink);
      background: var(--ink);
      color: var(--paper);
      padding: 9px 14px;
      border-radius: 10px;
      cursor: pointer;
      font-size: 0.88rem;
      font-weight: 500;
    }
    button.btn.secondary {
      background: transparent;
      color: var(--ink);
      border-color: var(--line);
    }
    button.btn.secondary:hover { border-color: var(--ink); }
    button.btn.accent {
      background: var(--accent);
      border-color: var(--accent);
    }

    /* Atelier Canvas */
    .canvas-stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
    }
    #atelierCanvas {
      width: 100%;
      max-width: 540px;
      height: auto;
      aspect-ratio: 3 / 4;
      background: #ffffff;
      border: 1px solid var(--line);
      border-radius: 12px;
      cursor: crosshair;
      touch-action: none;
    }
    .tool-strip {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      width: 100%;
      max-width: 540px;
      justify-content: space-between;
      align-items: center;
    }

    /* Stylist */
    .outfit-results {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
    }
    .outfit-card {
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 16px;
      background: #fff;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }
    .score-pill {
      display: inline-block;
      background: var(--accent-soft);
      color: var(--accent);
      font-weight: 700;
      font-size: 0.82rem;
      padding: 4px 10px;
      border-radius: 999px;
    }
    .piece-list {
      margin: 8px 0 0;
      padding-left: 18px;
      font-size: 0.92rem;
    }
    .piece-list li { margin-bottom: 4px; }

    /* Magazine */
    .mag-hero {
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 24px;
      align-items: center;
      margin-bottom: 24px;
    }
    @media (max-width: 820px) {
      .mag-hero { grid-template-columns: 1fr; }
    }
    .cover-box {
      border-radius: 14px;
      min-height: 310px;
      padding: 28px;
      color: #fff;
      background: linear-gradient(135deg, #241318 0%, #8f2d42 60%, #c68b59 100%);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
      overflow: hidden;
    }
    .cover-box img.custom-cover {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0.35;
    }
    .cover-box > * { position: relative; z-index: 1; }
    .mag-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
      gap: 16px;
    }
    .article-card {
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
    }
    .tag {
      display: inline-block;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--gold);
      font-weight: 700;
    }
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 16px;
    }
    .chip {
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid var(--line);
      background: #fff;
      font-size: 0.84rem;
      cursor: pointer;
    }
    .chip.active {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }

    /* Modal */
    dialog {
      border: 1px solid var(--line);
      border-radius: 16px;
      max-width: 640px;
      width: calc(100% - 32px);
      padding: 24px;
      background: var(--paper);
      box-shadow: 0 24px 60px rgba(0,0,0,0.22);
    }
    dialog::backdrop { background: rgba(0,0,0,0.45); }

    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: var(--ink);
      color: var(--paper);
      padding: 11px 16px;
      border-radius: 10px;
      font-size: 0.88rem;
      opacity: 0;
      transform: translateY(10px);
      transition: all 0.25s ease;
      pointer-events: none;
      z-index: 99;
    }
    .toast.show { opacity: 1; transform: translateY(0); }
  </style>
</head>
<body>
  <header>
    <div class="nav-wrap">
      <div class="brand">
        <h1>ATELIER NOIR</h1>
        <span>Design · Stylist · Editorial</span>
      </div>
      <nav aria-label="Điều hướng chính">
        <button class="tab-btn active" data-tab="atelier">1. Thiết kế trang phục</button>
        <button class="tab-btn" data-tab="stylist">2. Tư vấn Outfit Nữ</button>
        <button class="tab-btn" data-tab="magazine">3. Tạp chí Thời trang</button>
      </nav>
    </div>
  </header>

  <main>
    <!-- MODULE 1: ATELIER -->
    <section id="atelier" class="module active">
      <div class="grid-2">
        <aside class="card">
          <h3>Bảng thông số thiết kế</h3>
          <p class="muted">Chọn phom dáng, chất liệu/họa tiết rồi phác thảo trực tiếp lên vải.</p>

          <div class="field">
            <label for="silhouetteSelect">Phom dáng cơ bản</label>
            <select id="silhouetteSelect">
              <option value="aline">Đầm chữ A cổ vuông</option>
              <option value="blazer">Blazer chiết eo + chân váy</option>
              <option value="aodai">Áo dài cách tân tay lỡ</option>
              <option value="evening">Đầm dạ hội xẻ tà</option>
            </select>
          </div>

          <div class="field">
            <label for="patternSelect">Họa tiết vải</label>
            <select id="patternSelect">
              <option value="solid">Trơn mịn (Satin / Lụa)</option>
              <option value="rose">Hoa hồng nhung (Motif)</option>
              <option value="clover">Cỏ 4 lá tối giản</option>
              <option value="stripe">Sọc mảnh cổ điển</option>
            </select>
          </div>

          <div class="field">
            <label>Màu vải chủ đạo</label>
            <div class="swatches" id="fabricSwatches"></div>
          </div>

          <div class="field">
            <label for="brushColor">Màu bút phác thảo</label>
            <input type="color" id="brushColor" value="#171514" />
          </div>

          <div class="field">
            <label for="brushSize">Độ dày nét vẽ: <span id="brushSizeVal">4</span>px</label>
            <input type="range" id="brushSize" min="1" max="24" value="4" />
          </div>

          <div class="btn-row">
            <button class="btn secondary" id="toggleEraserBtn">Tẩy: Tắt</button>
            <button class="btn secondary" id="clearCanvasBtn">Xóa nét vẽ</button>
          </div>
          <div class="btn-row">
            <button class="btn" id="exportPngBtn">Tải PNG</button>
            <button class="btn accent" id="sendToMagBtn">Đưa lên bìa Tạp chí</button>
          </div>
        </aside>

        <div class="card canvas-stage">
          <canvas id="atelierCanvas" width="600" height="800"></canvas>
          <div class="tool-strip">
            <span class="muted" id="designNote">Đang xem: Đầm chữ A cổ vuông · Satin trơn</span>
            <input type="text" id="designTitle" placeholder="Tên bản phác thảo (vd: Hồng Nhung 01)" style="max-width:240px;" />
          </div>
        </div>
      </div>
    </section>

    <!-- MODULE 2: STYLIST -->
    <section id="stylist" class="module">
      <div class="grid-2">
        <aside class="card">
          <h3>Bộ lọc Stylist Nữ</h3>
          <p class="muted">Gợi ý công thức phối đồ cân bằng phom dáng, màu sắc và phụ kiện.</p>

          <div class="field">
            <label for="occasionSelect">Hoàn cảnh / Dịp</label>
            <select id="occasionSelect">
              <option value="school">Đi học / Chụp kỉ yếu</option>
              <option value="street">Dạo phố / Cà phê cuối tuần</option>
              <option value="date">Hẹn hò / Chiều mưa</option>
              <option value="event">Tiệc tối / Triển lãm</option>
            </select>
          </div>

          <div class="field">
            <label for="bodySelect">Cân đối tỉ lệ dáng</label>
            <select id="bodySelect">
              <option value="petite">Dáng nhỏ nhắn (ưu tiên hack chân)</option>
              <option value="hourglass">Đồng hồ cát (nhấn eo)</option>
              <option value="pear">Dáng quả lê (sáng phần trên)</option>
              <option value="tall">Dáng cao ráo (thoải mái layering)</option>
            </select>
          </div>

          <div class="field">
            <label for="weatherSelect">Thời tiết</label>
            <select id="weatherSelect">
              <option value="cool">Se lạnh Hà Nội (18–22°C)</option>
              <option value="mild">Mát mẻ / Có gió</option>
              <option value="warm">Nắng nhẹ</option>
            </select>
          </div>

          <div class="field">
            <label for="paletteSelect">Bảng màu ưu tiên</label>
            <select id="paletteSelect">
              <option value="all">Tất cả bảng màu</option>
              <option value="romantic">Đỏ rượu · Kem · Hồng nhạt</option>
              <option value="minimal">Trắng ngà · Than · Xám chì</option>
              <option value="botanical">Xanh rêu · Be · Nâu gỗ</option>
            </select>
          </div>

          <button class="btn" id="generateOutfitsBtn" style="width:100%;">Tạo gợi ý phối đồ</button>
        </aside>

        <div class="card">
          <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;margin-bottom:14px;">
            <h2 style="margin:0;">Công thức đề xuất</h2>
            <span class="muted" id="savedCount">Đã lưu: 0 outfit</span>
          </div>
          <div class="outfit-results" id="outfitResults"></div>

          <hr style="border:none;border-top:1px solid var(--line);margin:24px 0 16px;" />
          <h3>Tủ đồ đã lưu</h3>
          <div id="savedOutfits" class="muted">Chưa có outfit nào được lưu.</div>
        </div>
      </div>
    </section>

    <!-- MODULE 3: MAGAZINE -->
    <section id="magazine" class="module">
      <div class="mag-hero">
        <div class="cover-box" id="magCover">
          <img class="custom-cover" id="customCoverImg" alt="" style="display:none;" />
          <div>
            <div class="tag" style="color:#f5d6dc;">Số đặc biệt · Đông 2026</div>
            <h2 id="coverTitle" style="font-size:2rem;margin:8px 0 6px;color:#fff;">Cấu trúc &amp; Lụa</h2>
            <p id="coverSubtitle" style="margin:0;color:rgba(255,255,255,0.88);max-width:42ch;">
              Khi đường cắt may tối giản gặp gỡ sắc đỏ trầm, hoa nhài và nhịp sống sáng tạo.
            </p>
          </div>
          <div style="display:flex;gap:10px;flex-wrap:wrap;align-items:center;">
            <button class="btn" style="background:#fff;color:var(--ink);border-color:#fff;" id="openFeaturedBtn">Đọc bài tiêu điểm</button>
            <button class="btn secondary" style="color:#fff;border-color:rgba(255,255,255,0.45);" id="resetCoverBtn">Đặt lại bìa</button>
          </div>
        </div>

        <div class="card">
          <h3>Ghi chú biên tập</h3>
          <p class="muted">
            Mỗi thiết kế bạn phác thảo ở mục <strong>Thiết kế trang phục</strong> có thể gửi trực tiếp làm ảnh nền bìa số này để kiểm thử moodboard.
          </p>
          <div class="field">
            <label for="readerNote">Lưu ý phối đồ / Cảm hứng cá nhân</label>
            <textarea id="readerNote" rows="4" placeholder="Ví dụ: Thử phối áo sơ mi voan trắng với chân váy xếp li cho buổi chụp ảnh..."></textarea>
          </div>
          <button class="btn secondary" id="saveNoteBtn">Lưu ghi chú</button>
        </div>
      </div>

      <div class="filter-bar" id="magFilters">
        <button class="chip active" data-cat="all">Tất cả</button>
        <button class="chip" data-cat="Xu hướng">Xu hướng</button>
        <button class="chip" data-cat="Kỹ thuật may">Kỹ thuật may</button>
        <button class="chip" data-cat="Đô thị & Văn hóa">Đô thị &amp; Văn hóa</button>
      </div>

      <div class="mag-grid" id="magGrid"></div>
    </section>
  </main>

  <dialog id="articleModal">
    <span class="tag" id="modalCat"></span>
    <h2 id="modalTitle" style="margin:6px 0 12px;"></h2>
    <div id="modalBody" style="white-space:pre-line;color:var(--ink);"></div>
    <div class="btn-row" style="margin-top:20px;justify-content:flex-end;">
      <button class="btn secondary" id="closeModalBtn">Đóng</button>
    </div>
  </dialog>

  <div class="toast" id="toast"></div>

  <script>
    // --- Navigation ---
    const tabs = document.querySelectorAll(".tab-btn");
    const modules = document.querySelectorAll("section.module");
    tabs.forEach(btn => {
      btn.addEventListener("click", () => {
        tabs.forEach(b => b.classList.remove("active"));
        modules.forEach(m => m.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab).classList.add("active");
      });
    });

    const toastEl = document.getElementById("toast");
    function showToast(msg) {
      toastEl.textContent = msg;
      toastEl.classList.add("show");
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => toastEl.classList.remove("show"), 2400);
    }

    // --- Module 1: Atelier Studio ---
    const canvas = document.getElementById("atelierCanvas");
    const ctx = canvas.getContext("2d");
    const silhouetteSelect = document.getElementById("silhouetteSelect");
    const patternSelect = document.getElementById("patternSelect");
    const brushColorInput = document.getElementById("brushColor");
    const brushSizeInput = document.getElementById("brushSize");
    const brushSizeVal = document.getElementById("brushSizeVal");
    const toggleEraserBtn = document.getElementById("toggleEraserBtn");
    const designNote = document.getElementById("designNote");

    const colors = ["#e8d8c8", "#8f2d42", "#1f2430", "#3a5a40", "#d4a373", "#f2e9e4", "#5c4d7d"];
    let selectedFabricColor = colors[0];
    let isEraser = false;
    let drawing = false;

    // Sketch layer (offscreen so changing fabric/pattern preserves strokes)
    const sketchCanvas = document.createElement("canvas");
    sketchCanvas.width = canvas.width;
    sketchCanvas.height = canvas.height;
    const sctx = sketchCanvas.getContext("2d");

    const swatchesWrap = document.getElementById("fabricSwatches");
    colors.forEach((hex, idx) => {
      const el = document.createElement("button");
      el.type = "button";
      el.className = "swatch" + (idx === 0 ? " active" : "");
      el.style.background = hex;
      el.title = hex;
      el.addEventListener("click", () => {
        document.querySelectorAll(".swatch").forEach(s => s.classList.remove("active"));
        el.classList.add("active");
        selectedFabricColor = hex;
        renderAtelier();
      });
      swatchesWrap.appendChild(el);
    });

    function createPattern(type, baseColor) {
      const pCanvas = document.createElement("canvas");
      pCanvas.width = 64;
      pCanvas.height = 64;
      const pctx = pCanvas.getContext("2d");
      pctx.fillStyle = baseColor;
      pctx.fillRect(0, 0, 64, 64);

      if (type === "stripe") {
        pctx.strokeStyle = "rgba(255,255,255,0.45)";
        pctx.lineWidth = 3;
        for (let x = 0; x < 64; x += 12) {
          pctx.beginPath();
          pctx.moveTo(x, 0);
          pctx.lineTo(x, 64);
          pctx.stroke();
        }
      } else if (type === "rose") {
        pctx.fillStyle = "rgba(143, 45, 66, 0.28)";
        [[18, 18], [48, 44]].forEach(([x, y]) => {
          pctx.beginPath();
          pctx.arc(x, y, 8, 0, Math.PI * 2);
          pctx.fill();
        });
      } else if (type === "clover") {
        pctx.fillStyle = "rgba(45, 90, 60, 0.25)";
        const drawClover = (cx, cy) => {
          [[-4,0],[4,0],[0,-4],[0,4]].forEach(([dx,dy]) => {
            pctx.beginPath();
            pctx.arc(cx + dx, cy + dy, 3.5, 0, Math.PI * 2);
            pctx.fill();
          });
        };
        drawClover(20, 20);
        drawClover(46, 46);
      }
      return ctx.createPattern(pCanvas, "repeat");
    }

    function traceGarmentPath(targetCtx, silhouette) {
      targetCtx.beginPath();
      if (silhouette === "aline") {
        targetCtx.moveTo(230, 150);
        targetCtx.lineTo(370, 150);
        targetCtx.lineTo(410, 260);
        targetCtx.lineTo(345, 360);
        targetCtx.lineTo(485, 680);
        targetCtx.lineTo(115, 680);
        targetCtx.lineTo(255, 360);
        targetCtx.lineTo(190, 260);
        targetCtx.closePath();
      } else if (silhouette === "blazer") {
        targetCtx.moveTo(215, 145);
        targetCtx.lineTo(385, 145);
        targetCtx.lineTo(435, 250);
        targetCtx.lineTo(405, 440);
        targetCtx.lineTo(430, 690);
        targetCtx.lineTo(170, 690);
        targetCtx.lineTo(195, 440);
        targetCtx.lineTo(165, 250);
        targetCtx.closePath();
      } else if (silhouette === "aodai") {
        targetCtx.moveTo(245, 130);
        targetCtx.lineTo(355, 130);
        targetCtx.lineTo(420, 230);
        targetCtx.lineTo(360, 370);
        targetCtx.lineTo(430, 710);
        targetCtx.lineTo(325, 710);
        targetCtx.lineTo(300, 520);
        targetCtx.lineTo(275, 710);
        targetCtx.lineTo(170, 710);
        targetCtx.lineTo(240, 370);
        targetCtx.lineTo(180, 230);
        targetCtx.closePath();
      } else {
        targetCtx.moveTo(240, 165);
        targetCtx.quadraticCurveTo(300, 200, 360, 165);
        targetCtx.lineTo(345, 355);
        targetCtx.quadraticCurveTo(465, 540, 445, 725);
        targetCtx.lineTo(155, 725);
        targetCtx.quadraticCurveTo(185, 520, 255, 355);
        targetCtx.closePath();
      }
    }

    function renderAtelier() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "#faf8f5";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // Subtle guide lines
      ctx.strokeStyle = "#ece6dd";
      ctx.lineWidth = 1;
      [200, 360, 520, 680].forEach(y => {
        ctx.beginPath();
        ctx.moveTo(60, y);
        ctx.lineTo(540, y);
        ctx.stroke();
      });

      // Dress silhouette fill
      ctx.save();
      traceGarmentPath(ctx, silhouetteSelect.value);
      ctx.fillStyle = createPattern(patternSelect.value, selectedFabricColor);
      ctx.fill();
      ctx.lineWidth = 2.5;
      ctx.strokeStyle = "#2b2623";
      ctx.stroke();
      ctx.restore();

      // Overlay user sketch
      ctx.drawImage(sketchCanvas, 0, 0);

      const silText = silhouetteSelect.options[silhouetteSelect.selectedIndex].text;
      const patText = patternSelect.options[patternSelect.selectedIndex].text;
      designNote.textContent = `Đang xem: ${silText} · ${patText}`;
    }

    function getPos(e) {
      const rect = canvas.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return {
        x: ((clientX - rect.left) / rect.width) * canvas.width,
        y: ((clientY - rect.top) / rect.height) * canvas.height
      };
    }

    function startDraw(e) {
      drawing = true;
      const p = getPos(e);
      sctx.beginPath();
      sctx.moveTo(p.x, p.y);
    }
    function moveDraw(e) {
      if (!drawing) return;
      e.preventDefault();
      const p = getPos(e);
      sctx.globalCompositeOperation = isEraser ? "destination-out" : "source-over";
      sctx.strokeStyle = brushColorInput.value;
      sctx.lineWidth = Number(brushSizeInput.value);
      sctx.lineCap = "round";
      sctx.lineJoin = "round";
      sctx.lineTo(p.x, p.y);
      sctx.stroke();
      renderAtelier();
    }
    function endDraw() { drawing = false; }

    canvas.addEventListener("mousedown", startDraw);
    canvas.addEventListener("mousemove", moveDraw);
    window.addEventListener("mouseup", endDraw);
    canvas.addEventListener("touchstart", startDraw, { passive: false });
    canvas.addEventListener("touchmove", moveDraw, { passive: false });
    window.addEventListener("touchend", endDraw);

    [silhouetteSelect, patternSelect].forEach(el => el.addEventListener("change", renderAtelier));
    brushSizeInput.addEventListener("input", () => brushSizeVal.textContent = brushSizeInput.value);

    toggleEraserBtn.addEventListener("click", () => {
      isEraser = !isEraser;
      toggleEraserBtn.textContent = `Tẩy: ${isEraser ? "Bật" : "Tắt"}`;
    });
    document.getElementById("clearCanvasBtn").addEventListener("click", () => {
      sctx.clearRect(0, 0, sketchCanvas.width, sketchCanvas.height);
      renderAtelier();
      showToast("Đã xóa nét vẽ tay");
    });
    document.getElementById("exportPngBtn").addEventListener("click", () => {
      const link = document.createElement("a");
      const name = (document.getElementById("designTitle").value || "thiet-ke-trang-phuc").trim();
      link.download = `${name}.png`;
      link.href = canvas.toDataURL("image/png");
      link.click();
      showToast("Đã xuất ảnh PNG");
    });
    document.getElementById("sendToMagBtn").addEventListener("click", () => {
      const dataUrl = canvas.toDataURL("image/png");
      const img = document.getElementById("customCoverImg");
      img.src = dataUrl;
      img.style.display = "block";
      const title = document.getElementById("designTitle").value.trim();
      if (title) document.getElementById("coverTitle").textContent = title;
      document.querySelector('[data-tab="magazine"]').click();
      showToast("Đã đưa bản thiết kế lên bìa Tạp chí");
    });

    renderAtelier();

    // --- Module 2: Outfit Stylist ---
    const outfitBank = [
      {
        title: "Thanh lịch học đường hiện đại",
        occasion: "school",
        palette: "minimal",
        score: "9.4 / 10",
        pieces: ["Áo sơ mi poplin trắng form vừa", "Chân váy chữ A xếp li dài qua gối", "Cardigan mỏng khoác vai", "Mary Jane đế thấp"],
        tip: "Sơ vin gọn và chọn thắt lưng mảnh để giữ tỉ lệ phần thân trên cân đối."
      },
      {
        title: "Nàng thơ chiều mưa",
        occasion: "date",
        palette: "romantic",
        score: "9.6 / 10",
        pieces: ["Đầm lụa cổ đổ màu đỏ rượu", "Áo khoác trench coat ngắn màu kem", "Bông tai ngọc trai nhỏ", "Giày slingback mũi nhọn"],
        tip: "Tương phản độ bóng của lụa với bề mặt lì của trench coat tạo chiều sâu."
      },
      {
        title: "Tối giản phố Hà Nội",
        occasion: "street",
        palette: "botanical",
        score: "9.1 / 10",
        pieces: ["Áo thun cotton gân xanh rêu", "Quần ống suông cạp cao màu be", "Túi tote vải canvas", "Sneaker da trắng"],
        tip: "Giữ tối đa 3 sắc độ trên toàn bộ set để tổng thể sạch sẽ, dễ ứng dụng."
      },
      {
        title: "Dạ tiệc cấu trúc",
        occasion: "event",
        palette: "romantic",
        score: "9.5 / 10",
        pieces: ["Blazer cúp ngực nhung đen", "Quần tây ống rộng có ly", "Vòng cổ choker mảnh", "Giày cao gót quai ngang"],
        tip: "Tập trung điểm nhấn ở cổ và vai, lược bỏ túi cầm tay rườm rà."
      }
    ];

    const savedOutfits = [];
    const outfitResultsEl = document.getElementById("outfitResults");
    const savedOutfitsEl = document.getElementById("savedOutfits");
    const savedCountEl = document.getElementById("savedCount");

    function renderSavedOutfits() {
      savedCountEl.textContent = `Đã lưu: ${savedOutfits.length} outfit`;
      if (!savedOutfits.length) {
        savedOutfitsEl.innerHTML = `<span class="muted">Chưa có outfit nào được lưu.</span>`;
        return;
      }
      savedOutfitsEl.innerHTML = savedOutfits.map((item, i) => `
        <div style="padding:10px 12px;border:1px solid var(--line);border-radius:10px;background:#fff;margin-bottom:8px;display:flex;justify-content:space-between;align-items:center;gap:8px;">
          <div><strong>${i + 1}. ${item.title}</strong> <span class="muted">(${item.score})</span></div>
          <span class="muted">${item.pieces[0]}</span>
        </div>
      `).join("");
    }

    function generateOutfits() {
      const occ = document.getElementById("occasionSelect").value;
      const body = document.getElementById("bodySelect").value;
      const weather = document.getElementById("weatherSelect").value;
      const pal = document.getElementById("paletteSelect").value;

      const sorted = [...outfitBank].sort((a, b) => {
        const scoreA = (a.occasion === occ ? 2 : 0) + (pal === "all" || a.palette === pal ? 1 : 0);
        const scoreB = (b.occasion === occ ? 2 : 0) + (pal === "all" || b.palette === pal ? 1 : 0);
        return scoreB - scoreA;
      });

      const bodyNote = {
        petite: "Ưu tiên cạp cao và độ dài gọn để kéo dài chân.",
        hourglass: "Nhấn thắt eo mềm mại, tránh layer quá dày ở hông.",
        pear: "Tăng độ sáng/chi tiết ở phần vai và cổ áo.",
        tall: "Phù hợp phom dáng dài rộng và layering đa tầng."
      }[body];

      const weatherNote = {
        cool: "Thêm lớp áo khoác giữ ấm nhẹ dễ cởi khi vào phòng.",
        mild: "Ưu tiên vải thoáng khí có độ rũ.",
        warm: "Chọn sợi tự nhiên mỏng nhẹ, hạn chế lớp lót dày."
      }[weather];

      outfitResultsEl.innerHTML = sorted.slice(0, 3).map((o, idx) => `
        <article class="outfit-card">
          <div>
            <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;">
              <strong>${o.title}</strong>
              <span class="score-pill">${o.score}</span>
            </div>
            <ul class="piece-list">
              ${o.pieces.map(p => `<li>${p}</li>`).join("")}
            </ul>
            <p class="muted" style="margin:10px 0 0;">${o.tip} ${bodyNote} ${weatherNote}</p>
          </div>
          <button class="btn secondary" onclick="saveOutfit(${idx})">Lưu vào tủ đồ</button>
        </article>
      `).join("");
    }

    window.saveOutfit = function(idx) {
      const occ = document.getElementById("occasionSelect").value;
      const pal = document.getElementById("paletteSelect").value;
      const sorted = [...outfitBank].sort((a, b) => {
        const scoreA = (a.occasion === occ ? 2 : 0) + (pal === "all" || a.palette === pal ? 1 : 0);
        const scoreB = (b.occasion === occ ? 2 : 0) + (pal === "all" || b.palette === pal ? 1 : 0);
        return scoreB - scoreA;
      });
      savedOutfits.push(sorted[idx]);
      renderSavedOutfits();
      showToast("Đã lưu outfit vào tủ đồ");
    };

    document.getElementById("generateOutfitsBtn").addEventListener("click", generateOutfits);
    generateOutfits();

    // --- Module 3: Editorial Magazine ---
    const articles = [
      {
        id: "featured",
        cat: "Xu hướng",
        title: "Cấu trúc & Lụa: Khi đường may tối giản lên ngôi",
        summary: "Thay vì phụ thuộc vào chi tiết đính kết, các nhà thiết kế tập trung vào độ rủ, đường chiết ly và tỷ lệ.",
        body: "Mùa mốt năm nay chứng kiến sự quay trở lại của những đường cắt dứt khoát đi cùng chất liệu có độ chuyển động.\n\nKhi thiết kế trang phục, việc thử nghiệm 2–3 biến thể cổ áo (cổ vuông, cổ đổ, ve áo nhọn) trên cùng một phom váy giúp đánh giá chính xác tỷ lệ khuôn mặt và cầu vai trước khi dựng rập."
      },
      {
        id: "a2",
        cat: "Kỹ thuật may",
        title: "Đọc họa tiết hoa & motif trên bản vẽ 2D",
        summary: "Cách phân bổ mật độ họa tiết để không làm vỡ nhịp dáng người mặc.",
        body: "Họa tiết lớn nên đặt ở vùng ít gấp nếp như thân váy dưới hoặc tay áo loe. Với các vùng chiết eo hay xếp li, họa tiết nhỏ hoặc nền trơn sẽ giữ đường may sắc nét hơn."
      },
      {
        id: "a3",
        cat: "Đô thị & Văn hóa",
        title: "Bảng màu sáng tạo lấy cảm hứng từ phố cổ",
        summary: "Đỏ gạch, rêu non, kem ngà và xám đá tạo nên tủ đồ dễ ứng dụng quanh năm.",
        body: "Những gam màu trung tính ấm rất ăn ảnh dưới ánh sáng tự nhiên buổi sớm lẫn chiều muộn, đặc biệt phù hợp cho các bộ ảnh kỉ yếu hoặc dạo phố."
      }
    ];

    const magGrid = document.getElementById("magGrid");
    const modal = document.getElementById("articleModal");

    function openArticle(art) {
      document.getElementById("modalCat").textContent = art.cat;
      document.getElementById("modalTitle").textContent = art.title;
      document.getElementById("modalBody").textContent = art.body;
      modal.showModal();
    }

    function renderMagazine(filter = "all") {
      const list = filter === "all" ? articles.slice(1) : articles.filter(a => a.cat === filter);
      magGrid.innerHTML = list.map(a => `
        <article class="article-card">
          <div>
            <span class="tag">${a.cat}</span>
            <h3 style="margin:6px 0 8px;">${a.title}</h3>
            <p class="muted" style="margin:0;">${a.summary}</p>
          </div>
          <button class="btn secondary" data-id="${a.id}">Đọc tiếp</button>
        </article>
      `).join("");

      magGrid.querySelectorAll("button[data-id]").forEach(btn => {
        btn.addEventListener("click", () => {
          const art = articles.find(x => x.id === btn.dataset.id);
          if (art) openArticle(art);
        });
      });
    }

    document.querySelectorAll("#magFilters .chip").forEach(chip => {
      chip.addEventListener("click", () => {
        document.querySelectorAll("#magFilters .chip").forEach(c => c.classList.remove("active"));
        chip.classList.add("active");
        renderMagazine(chip.dataset.cat);
      });
    });

    document.getElementById("openFeaturedBtn").addEventListener("click", () => openArticle(articles[0]));
    document.getElementById("closeModalBtn").addEventListener("click", () => modal.close());

    document.getElementById("resetCoverBtn").addEventListener("click", () => {
      document.getElementById("customCoverImg").style.display = "none";
      document.getElementById("coverTitle").textContent = "Cấu trúc & Lụa";
      showToast("Đã khôi phục bìa mặc định");
    });

    const noteInput = document.getElementById("readerNote");
    noteInput.value = localStorage.getItem("atelier_note") || "";
    document.getElementById("saveNoteBtn").addEventListener("click", () => {
      localStorage.setItem("atelier_note", noteInput.value);
      showToast("Đã lưu ghi chú biên tập");
    });

    renderMagazine();
  </script>
</body>
</html>
