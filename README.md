<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>6 國 100 天慢旅行分享會｜Liz</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- QRCode.js CDN -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet" />

  <style>
    :root {
      --glass-bg: rgba(15, 23, 42, 0.72);
      --glass-border: rgba(148, 163, 184, 0.22);
      --text-primary: #f8fafc;
      --text-secondary: #cbd5e1;
      --accent: #38bdf8;
    }

    html {
      scroll-behavior: smooth;
      font-family: 'Inter', 'Noto Sans TC', sans-serif;
      background-color: #020617;
      color: var(--text-primary);
    }

    body {
      margin: 0;
      min-height: 100vh;
      overflow-x: hidden;
      background: #020617;
    }

    /* 投影模式樣式：放大字體並提升對比與邊框清晰度 */
    body.projector-mode {
      font-size: 1.18rem;
      --glass-bg: rgba(10, 15, 30, 0.88);
      --glass-border: rgba(226, 232, 240, 0.55);
      --text-primary: #ffffff;
      --text-secondary: #f1f5f9;
    }

    body.projector-mode h1 {
      font-size: clamp(2.6rem, 6vw, 4.5rem) !important;
    }

    body.projector-mode h2 {
      font-size: clamp(1.9rem, 3.5vw, 2.75rem) !important;
    }

    body.projector-mode .glass-card {
      border-width: 1.5px;
      box-shadow: 0 12px 40px rgba(0, 0, 0, 0.65);
    }

    /* 全螢幕極夜星空 Canvas 背景 */
    #starfield {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    /* 深色毛玻璃卡片 */
    .glass-card {
      background: var(--glass-bg);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid var(--glass-border);
      box-shadow: 0 8px 32px rgba(2, 6, 23, 0.45);
    }

    .glass-nav {
      background: rgba(2, 6, 23, 0.78);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(148, 163, 184, 0.18);
    }

    /* 自訂捲軸 */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #020617;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(148, 163, 184, 0.35);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(148, 163, 184, 0.55);
    }

    /* 彈窗動畫 */
    .modal-backdrop {
      background: rgba(2, 6, 23, 0.75);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
    }
  </style>
</head>
<body class="antialiased selection:bg-sky-500/30 selection:text-sky-200">

  <!-- 極夜星空動態背景 -->
  <canvas id="starfield"></canvas>

  <!-- 內容主層 -->
  <div class="relative z-10 flex flex-col min-h-screen">

    <!-- 頂部導覽列 -->
    <header class="glass-nav sticky top-0 z-40">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2">
        <a href="#top" class="flex items-center gap-2.5 text-slate-100 font-bold tracking-wide text-sm sm:text-base hover:text-sky-300 transition shrink-0">
          <span class="inline-flex h-8 w-8 items-center justify-center rounded-xl bg-sky-500/20 border border-sky-400/40 text-sky-300">✦</span>
          <span class="hidden sm:inline">6 國 100 天慢旅行分享會</span>
          <span class="sm:hidden">100 天慢旅行</span>
        </a>

        <div class="flex items-center gap-2 sm:gap-2.5">
          <button
            id="btn-open-qr-top"
            type="button"
            class="px-3 py-1.5 sm:px-4 sm:py-2 rounded-xl bg-gradient-to-r from-sky-500 to-indigo-500 hover:from-sky-400 hover:to-indigo-400 text-white font-semibold text-xs sm:text-sm shadow-lg shadow-sky-900/40 transition flex items-center gap-1.5 whitespace-nowrap cursor-pointer"
          >
            <span>📱</span>
            <span class="hidden sm:inline">觀眾掃碼提問</span>
            <span class="sm:hidden">掃碼提問</span>
          </button>

          <button
            id="btn-toggle-projector"
            type="button"
            class="px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl bg-slate-800/80 hover:bg-slate-700/80 border border-slate-600/60 text-slate-200 text-xs sm:text-sm font-medium transition flex items-center gap-1.5 whitespace-nowrap cursor-pointer"
            aria-pressed="false"
          >
            <span id="projector-indicator" class="w-2 h-2 rounded-full bg-slate-500"></span>
            <span class="hidden md:inline">投影模式</span>
            <span class="md:hidden">投影</span>
          </button>

          <button
            id="btn-toggle-speaker"
            type="button"
            class="px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl bg-slate-800/80 hover:bg-slate-700/80 border border-slate-600/60 text-slate-200 text-xs sm:text-sm font-medium transition flex items-center gap-1.5 whitespace-nowrap cursor-pointer"
            aria-pressed="false"
          >
            <span id="speaker-indicator" class="w-2 h-2 rounded-full bg-slate-500"></span>
            <span class="hidden md:inline">講者模式</span>
            <span class="md:hidden">講者</span>
          </button>
        </div>
      </div>
    </header>

    <!-- 講者模式狀態與 Firebase 提示條（僅講者模式顯示） -->
    <div id="speaker-banner" class="hidden max-w-7xl mx-auto w-full px-4 sm:px-6 lg:px-8 pt-4">
      <div class="glass-card rounded-2xl px-4 py-3 flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-amber-400/40 bg-amber-950/30">
        <div class="flex flex-wrap items-center gap-2 text-xs sm:text-sm text-amber-100">
          <span class="px-2 py-0.5 rounded-lg bg-amber-500/25 border border-amber-400/50 font-semibold text-amber-200">講者模式已啟用</span>
          <span id="firebase-status-text" class="text-amber-200/90">正在偵測資料同步狀態...</span>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button
            id="btn-reset-diaries"
            type="button"
            class="px-3 py-1.5 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-slate-500/60 text-slate-200 text-xs font-medium transition cursor-pointer"
          >
            恢復預設 6 國日記資料
          </button>
          <button
            id="btn-exit-speaker"
            type="button"
            class="px-3 py-1.5 rounded-xl bg-amber-500/20 hover:bg-amber-500/30 border border-amber-400/50 text-amber-100 text-xs font-medium transition cursor-pointer"
          >
            退出講者模式
          </button>
        </div>
      </div>
    </div>

    <!-- 主內容區 -->
    <main id="top" class="flex-1 max-w-7xl mx-auto w-full px-4 sm:px-6 lg:px-8 py-10 sm:py-16 space-y-20">

      <!-- 1. Hero Section -->
      <section class="text-center max-w-4xl mx-auto space-y-8 pt-4 sm:pt-8">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full glass-card text-sky-300 text-xs sm:text-sm font-medium border-sky-400/30">
          <span>✦</span>
          <span>跨越歐亞大陸的 100 天慢旅紀實</span>
        </div>

        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white leading-tight">
          6 國 100 天<br class="sm:hidden" />
          <span class="bg-gradient-to-r from-sky-300 via-cyan-200 to-indigo-300 bg-clip-text text-transparent">慢旅行分享會</span>
        </h1>

        <p class="text-base sm:text-lg text-slate-300 max-w-2xl mx-auto leading-relaxed">
          從東南亞的夜市暖風、喜馬拉雅山腳的晨霧、土耳其的熱氣球與古城，到巴爾幹半島的河流、德國與瑞士的阿爾卑斯雪山。放下趕路，用一百天重新感受時間的重量。
        </p>

        <!-- 活動資訊卡片 -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-3xl mx-auto text-left">
          <div class="glass-card rounded-2xl p-4 sm:p-5">
            <div class="text-xs text-sky-300/90 font-medium mb-1">分享會時間</div>
            <div class="text-sm sm:text-base font-semibold text-white">2026 年 12 月 27 日</div>
          </div>
          <div class="glass-card rounded-2xl p-4 sm:p-5">
            <div class="text-xs text-sky-300/90 font-medium mb-1">分享會地點</div>
            <div class="text-sm sm:text-base font-semibold text-white">離騷 Bar &amp; Bistro（忠孝新生站旁）</div>
          </div>
          <div class="glass-card rounded-2xl p-4 sm:p-5">
            <div class="text-xs text-sky-300/90 font-medium mb-1">講者簡介</div>
            <div class="text-sm sm:text-base font-semibold text-white">Liz</div>
            <div class="text-xs text-slate-300 mt-1 leading-relaxed">台大森林所碩士生，完成 100 天歐亞 6 國慢旅行與 Workaway 志工體驗</div>
          </div>
        </div>

        <!-- 快速導覽按鈕 -->
        <div class="flex flex-wrap items-center justify-center gap-3 sm:gap-4 pt-2">
          <a
            href="#timeline"
            class="px-6 py-3 rounded-2xl bg-white text-slate-950 font-semibold text-sm sm:text-base hover:bg-sky-100 transition shadow-lg shadow-white/10"
          >
            瀏覽旅行日記時間軸
          </a>
          <a
            href="#qa-wall"
            class="px-6 py-3 rounded-2xl glass-card text-white font-semibold text-sm sm:text-base hover:bg-slate-800/80 transition border-slate-400/40"
          >
            前往觀眾提問牆
          </a>
        </div>
      </section>

      <!-- 2. 路線總覽（僅限 6 國） -->
      <section aria-labelledby="route-heading" class="space-y-6">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2">
          <div>
            <h2 id="route-heading" class="text-2xl sm:text-3xl font-bold text-white">6 國慢旅行路線總覽</h2>
            <p class="text-sm text-slate-300 mt-1">點擊任一國家即可快速篩選下方對應的旅行日記</p>
          </div>
          <span class="text-xs sm:text-sm text-sky-300 font-medium">總天數：100 天 · 6 個國家</span>
        </div>

        <div id="route-overview-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 sm:gap-4">
          <!-- 由 JS 動態渲染 6 國路線卡 -->
        </div>
      </section>

      <!-- 3. 互動式旅行日記時間軸 -->
      <section id="timeline" class="space-y-6 scroll-mt-24">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
          <div>
            <h2 class="text-2xl sm:text-3xl font-bold text-white">互動式旅行日記時間軸</h2>
            <p class="text-sm text-slate-300 mt-1">點擊日記卡片展開完整故事與感悟，並可直接針對該站發問</p>
          </div>

          <div class="flex items-center gap-2">
            <button
              id="btn-add-diary"
              type="button"
              class="hidden px-4 py-2 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 font-semibold text-sm transition cursor-pointer"
            >
              + 新增日記
            </button>
          </div>
        </div>

        <!-- 國家篩選列 -->
        <div id="diary-country-filters" class="flex flex-wrap gap-2">
          <!-- 由 JS 動態渲染「全部」與 6 國按鈕 -->
        </div>

        <!-- 日記卡片網格 -->
        <div id="diary-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
          <!-- 由 JS 動態渲染 -->
        </div>
      </section>

      <!-- 4. 觀眾提問與反饋牆 -->
      <section id="qa-wall" class="space-y-8 scroll-mt-24">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl sm:text-3xl font-bold text-white">觀眾提問與反饋牆</h2>
            <p class="text-sm text-slate-300 mt-1">歡迎寫下你的問題或心得反饋，現場即時同步更新</p>
          </div>
          <button
            id="btn-open-qr-qa"
            type="button"
            class="self-start sm:self-auto px-4 py-2.5 rounded-2xl bg-gradient-to-r from-sky-500 to-indigo-500 hover:from-sky-400 hover:to-indigo-400 text-white font-semibold text-sm shadow-lg shadow-sky-900/40 transition flex items-center gap-2 cursor-pointer"
          >
            <span>📱</span>
            <span>觀眾掃碼提問</span>
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <!-- 左側：送出表單 -->
          <div class="lg:col-span-4 glass-card rounded-3xl p-5 sm:p-6 lg:sticky lg:top-24">
            <h3 class="text-lg font-bold text-white mb-4">留下你的提問或反饋</h3>
            <form id="question-form" class="space-y-4">
              <div>
                <label for="q-nickname" class="block text-xs font-medium text-slate-300 mb-1.5">暱稱（選填，預設匿名旅人）</label>
                <input
                  id="q-nickname"
                  type="text"
                  maxlength="24"
                  placeholder="例如：阿明"
                  class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/80 border border-slate-600/60 text-white placeholder-slate-400 text-sm focus:outline-none focus:ring-2 focus:ring-sky-400"
                />
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label for="q-category" class="block text-xs font-medium text-slate-300 mb-1.5">類別</label>
                  <select
                    id="q-category"
                    class="w-full px-3 py-2.5 rounded-xl bg-slate-900/80 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-sky-400"
                  >
                    <option value="提問">提問</option>
                    <option value="心得反饋">心得反饋</option>
                  </select>
                </div>

                <div>
                  <label for="q-station" class="block text-xs font-medium text-slate-300 mb-1.5">關聯站點</label>
                  <select
                    id="q-station"
                    class="w-full px-3 py-2.5 rounded-xl bg-slate-900/80 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-sky-400"
                  >
                    <option value="整體行程">整體行程</option>
                    <option value="泰國">泰國</option>
                    <option value="尼泊爾">尼泊爾</option>
                    <option value="土耳其">土耳其</option>
                    <option value="波士尼亞與赫塞哥維納">波士尼亞與赫塞哥維納</option>
                    <option value="德國">德國</option>
                    <option value="瑞士">瑞士</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="q-content" class="block text-xs font-medium text-slate-300 mb-1.5">內容 <span class="text-rose-400">*</span></label>
                <textarea
                  id="q-content"
                  rows="4"
                  required
                  maxlength="500"
                  placeholder="想問 Liz 關於這段旅程的什麼問題？或分享你的聽講心得..."
                  class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/80 border border-slate-600/60 text-white placeholder-slate-400 text-sm focus:outline-none focus:ring-2 focus:ring-sky-400 resize-none"
                ></textarea>
              </div>

              <button
                id="btn-submit-question"
                type="submit"
                class="w-full py-3 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold text-sm transition shadow-lg shadow-sky-900/30 cursor-pointer"
              >
                送出留言
              </button>
            </form>
          </div>

          <!-- 右側：篩選、排序與留言列表 -->
          <div class="lg:col-span-8 space-y-4">
            <!-- 篩選與排序列 -->
            <div class="glass-card rounded-2xl p-3 sm:p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="flex flex-wrap items-center gap-2">
                <button type="button" data-qfilter="全部" class="q-filter-btn px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-sky-500 text-slate-950 transition cursor-pointer">全部</button>
                <button type="button" data-qfilter="提問" class="q-filter-btn px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-800/80 text-slate-200 hover:bg-slate-700 transition cursor-pointer">提問</button>
                <button type="button" data-qfilter="心得反饋" class="q-filter-btn px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-800/80 text-slate-200 hover:bg-slate-700 transition cursor-pointer">心得反饋</button>

                <label class="inline-flex items-center gap-1.5 ml-1 text-xs sm:text-sm text-slate-200 cursor-pointer select-none">
                  <input id="q-only-unanswered" type="checkbox" class="rounded border-slate-500 bg-slate-800 text-sky-500 focus:ring-sky-400" />
                  <span>只看未回答</span>
                </label>
              </div>

              <div class="flex items-center gap-2 shrink-0">
                <span class="text-xs text-slate-400">排序：</span>
                <select
                  id="q-sort"
                  class="px-2.5 py-1.5 rounded-xl bg-slate-900/90 border border-slate-600/60 text-white text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-sky-400"
                >
                  <option value="popular">高人氣（讚數高到低）</option>
                  <option value="latest">最新發布</option>
                </select>
              </div>
            </div>

            <!-- 留言列表容器 -->
            <div id="questions-list" class="space-y-4">
              <!-- 由 JS 動態渲染 -->
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 頁尾 -->
    <footer class="border-t border-slate-800/80 mt-20 py-8 text-center text-xs sm:text-sm text-slate-400 px-4">
      <p>6 國 100 天慢旅行分享會 · 2026 年 12 月 27 日 · 離騷 Bar &amp; Bistro（忠孝新生站旁） · 講者 Liz</p>
    </footer>
  </div>

  <!-- ========== 彈窗區 ========== -->

  <!-- 1. 日記詳細內容彈窗 -->
  <div id="diary-detail-modal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="glass-card rounded-3xl max-w-2xl w-full max-h-[90vh] overflow-y-auto p-6 sm:p-8 relative border-slate-500/40">
      <button
        id="btn-close-diary-detail"
        type="button"
        class="absolute top-4 right-4 w-9 h-9 rounded-full bg-slate-800/90 hover:bg-slate-700 text-slate-200 flex items-center justify-center transition cursor-pointer"
        aria-label="關閉"
      >
        ✕
      </button>

      <div id="diary-detail-body" class="space-y-5 pr-4">
        <!-- 由 JS 動態填入 -->
      </div>
    </div>
  </div>

  <!-- 2. 新增／編輯日記彈窗（講者模式） -->
  <div id="diary-form-modal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="glass-card rounded-3xl max-w-xl w-full max-h-[90vh] overflow-y-auto p-6 sm:p-8 relative border-slate-500/40">
      <button
        id="btn-close-diary-form"
        type="button"
        class="absolute top-4 right-4 w-9 h-9 rounded-full bg-slate-800/90 hover:bg-slate-700 text-slate-200 flex items-center justify-center transition cursor-pointer"
        aria-label="關閉"
      >
        ✕
      </button>

      <h3 id="diary-form-title" class="text-xl font-bold text-white mb-5">新增日記</h3>
      <form id="diary-editor-form" class="space-y-4">
        <input type="hidden" id="edit-diary-id" />

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="edit-diary-dayRange" class="block text-xs font-medium text-slate-300 mb-1">天數區間</label>
            <input id="edit-diary-dayRange" type="text" required placeholder="例如：Day 1–16" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/90 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-sky-400" />
          </div>
          <div>
            <label for="edit-diary-country" class="block text-xs font-medium text-slate-300 mb-1">國家</label>
            <select id="edit-diary-country" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/90 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-sky-400">
              <option value="泰國">泰國</option>
              <option value="尼泊爾">尼泊爾</option>
              <option value="土耳其">土耳其</option>
              <option value="波士尼亞與赫塞哥維納">波士尼亞與赫塞哥維納</option>
              <option value="德國">德國</option>
              <option value="瑞士">瑞士</option>
            </select>
          </div>
        </div>

        <div>
          <label for="edit-diary-city" class="block text-xs font-medium text-slate-300 mb-1">城市</label>
          <input id="edit-diary-city" type="text" required placeholder="例如：清邁・拜縣" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/90 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-sky-400" />
        </div>

        <div>
          <label for="edit-diary-title" class="block text-xs font-medium text-slate-300 mb-1">日記標題</label>
          <input id="edit-diary-title" type="text" required placeholder="輸入這段旅程的標題" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/90 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-sky-400" />
        </div>

        <div>
          <label for="edit-diary-content" class="block text-xs font-medium text-slate-300 mb-1">完整故事內文</label>
          <textarea id="edit-diary-content" rows="5" required placeholder="記錄這段旅程的故事與細節..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/90 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-sky-400 resize-none"></textarea>
        </div>

        <div>
          <label for="edit-diary-reflection" class="block text-xs font-medium text-slate-300 mb-1">一句旅行感悟</label>
          <input id="edit-diary-reflection" type="text" required placeholder="例如：慢下來，才會聽見風經過山谷的聲音。" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/90 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-sky-400" />
        </div>

        <div class="flex items-center justify-end gap-3 pt-2">
          <button id="btn-cancel-diary-form" type="button" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-sm font-medium transition cursor-pointer">取消</button>
          <button type="submit" class="px-5 py-2 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 text-sm font-bold transition cursor-pointer">儲存日記</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 3. 講者密碼驗證彈窗 -->
  <div id="speaker-auth-modal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="glass-card rounded-3xl max-w-sm w-full p-6 sm:p-7 relative border-slate-500/40">
      <button
        id="btn-close-speaker-auth"
        type="button"
        class="absolute top-4 right-4 w-8 h-8 rounded-full bg-slate-800/90 hover:bg-slate-700 text-slate-200 flex items-center justify-center transition cursor-pointer"
        aria-label="關閉"
      >
        ✕
      </button>

      <h3 class="text-lg font-bold text-white mb-2">解鎖講者模式</h3>
      <p class="text-xs sm:text-sm text-slate-300 mb-4">請輸入 4 位數講者密碼（預設：1234）以啟用日記編輯、標記已回答與留言管理功能。</p>

      <form id="speaker-auth-form" class="space-y-4">
        <input
          id="speaker-pin-input"
          type="password"
          inputmode="numeric"
          maxlength="4"
          placeholder="••••"
          required
          class="w-full px-4 py-3 rounded-xl bg-slate-900/90 border border-slate-600/60 text-white text-center text-2xl tracking-[0.5em] focus:outline-none focus:ring-2 focus:ring-sky-400"
        />
        <p id="speaker-auth-error" class="hidden text-xs text-rose-400 text-center">密碼錯誤，請重新輸入。</p>
        <button type="submit" class="w-full py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-sm transition cursor-pointer">
          確認解鎖
        </button>
      </form>
    </div>
  </div>

  <!-- 4. QR Code 掃碼提問彈窗（高對比白底黑碼） -->
  <div id="qr-modal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="bg-white text-slate-900 rounded-3xl max-w-sm w-full p-6 sm:p-8 relative shadow-2xl text-center space-y-5">
      <button
        id="btn-close-qr"
        type="button"
        class="absolute top-4 right-4 w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center transition cursor-pointer font-bold"
        aria-label="關閉"
      >
        ✕
      </button>

      <div>
        <div class="text-xs font-bold uppercase tracking-wider text-sky-600 mb-1">Live Q&amp;A</div>
        <h3 class="text-xl font-bold text-slate-900">手機掃碼即時提問</h3>
        <p class="text-xs sm:text-sm text-slate-600 mt-1">歡迎掃描 QR Code 留言給 Liz，一起參與現場交流</p>
      </div>

      <div class="bg-white p-4 rounded-2xl border-2 border-slate-200 inline-flex items-center justify-center mx-auto">
        <div id="qrcode-container"></div>
      </div>

      <div class="space-y-2">
        <p id="qr-url-preview" class="text-xs text-slate-500 break-all bg-slate-100 px-3 py-2 rounded-xl font-mono"></p>
        <button
          id="btn-copy-link"
          type="button"
          class="w-full py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition cursor-pointer"
        >
          一鍵複製連結
        </button>
      </div>
    </div>
  </div>

  <!-- 輕量通知 Toast -->
  <div id="toast" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-[60] px-5 py-2.5 rounded-full bg-slate-900/95 border border-sky-400/50 text-white text-sm font-medium shadow-2xl transition"></div>

  <!-- 極夜星空 Canvas 動畫腳本 -->
  <script>
    (function () {
      const canvas = document.getElementById('starfield');
      const ctx = canvas.getContext('2d');
      let width = 0;
      let height = 0;
      let stars = [];
      let meteors = [];
      let animId = null;

      function resize() {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
        // 依據螢幕大小調整星星數量，兼顧手機效能
        const count = Math.min(180, Math.floor((width * height) / 7500));
        stars = Array.from({ length: count }, () => ({
          x: Math.random() * width,
          y: Math.random() * height,
          r: Math.random() * 1.6 + 0.4,
          alpha: Math.random() * 0.7 + 0.2,
          speed: Math.random() * 0.015 + 0.004,
          phase: Math.random() * Math.PI * 2,
          tint: ['#ffffff', '#dbeafe', '#cffafe', '#e9d5ff'][Math.floor(Math.random() * 4)]
        }));
      }

      function spawnMeteor() {
        if (meteors.length > 1 || Math.random() > 0.006) return;
        meteors.push({
          x: Math.random() * width * 0.8 + width * 0.1,
          y: Math.random() * height * 0.35,
          len: Math.random() * 90 + 60,
          speed: Math.random() * 8 + 7,
          angle: Math.PI / 4 + (Math.random() - 0.5) * 0.2,
          alpha: 1
        });
      }

      function drawNebula() {
        // 深藍 / 紫 / 青色柔和星雲光暈
        const g1 = ctx.createRadialGradient(width * 0.2, height * 0.18, 10, width * 0.2, height * 0.18, Math.max(width, height) * 0.45);
        g1.addColorStop(0, 'rgba(30, 58, 138, 0.26)');
        g1.addColorStop(1, 'rgba(2, 6, 23, 0)');
        ctx.fillStyle = g1;
        ctx.fillRect(0, 0, width, height);

        const g2 = ctx.createRadialGradient(width * 0.82, height * 0.32, 10, width * 0.82, height * 0.32, Math.max(width, height) * 0.42);
        g2.addColorStop(0, 'rgba(88, 28, 135, 0.20)');
        g2.addColorStop(1, 'rgba(2, 6, 23, 0)');
        ctx.fillStyle = g2;
        ctx.fillRect(0, 0, width, height);

        const g3 = ctx.createRadialGradient(width * 0.5, height * 0.85, 10, width * 0.5, height * 0.85, Math.max(width, height) * 0.4);
        g3.addColorStop(0, 'rgba(14, 116, 144, 0.16)');
        g3.addColorStop(1, 'rgba(2, 6, 23, 0)');
        ctx.fillStyle = g3;
        ctx.fillRect(0, 0, width, height);
      }

      function render(time) {
        ctx.fillStyle = '#020617';
        ctx.fillRect(0, 0, width, height);

        drawNebula();

        // 繪製閃爍繁星
        for (let i = 0; i < stars.length; i++) {
          const s = stars[i];
          const twinkle = 0.5 + 0.5 * Math.sin(time * s.speed * 0.1 + s.phase);
          ctx.globalAlpha = s.alpha * (0.45 + 0.55 * twinkle);
          ctx.fillStyle = s.tint;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.globalAlpha = 1;

        // 偶爾劃過的流星
        spawnMeteor();
        for (let i = meteors.length - 1; i >= 0; i--) {
          const m = meteors[i];
          const dx = Math.cos(m.angle) * m.len;
          const dy = Math.sin(m.angle) * m.len;
          const grad = ctx.createLinearGradient(m.x, m.y, m.x - dx, m.y - dy);
          grad.addColorStop(0, `rgba(224, 242, 254, ${m.alpha})`);
          grad.addColorStop(1, 'rgba(224, 242, 254, 0)');

          ctx.strokeStyle = grad;
          ctx.lineWidth = 1.8;
          ctx.beginPath();
          ctx.moveTo(m.x, m.y);
          ctx.lineTo(m.x - dx, m.y - dy);
          ctx.stroke();

          m.x += Math.cos(m.angle) * m.speed;
          m.y += Math.sin(m.angle) * m.speed;
          m.alpha -= 0.018;

          if (m.alpha <= 0 || m.x > width + m.len || m.y > height + m.len) {
            meteors.splice(i, 1);
          }
        }

        animId = requestAnimationFrame(render);
      }

      window.addEventListener('resize', resize);
      window.addEventListener('load', () => {
        resize();
        if (animId) cancelAnimationFrame(animId);
        animId = requestAnimationFrame(render);
      });
    })();
  </script>

  <!-- 主應用程式與 Firebase Firestore 即時同步模組 -->
  <script type="module">
    // =========================================================
    // Firebase Firestore 設定區塊（已填入真實專案金鑰）
    // =========================================================
    const firebaseConfig = {
      apiKey: "AIzaSyB1hwXlO9Yswka-djP9STV5DuTaUgvEjNo",
      authDomain: "travel-94309.firebaseapp.com",
      projectId: "travel-94309",
      storageBucket: "travel-94309.firebasestorage.app",
      messagingSenderId: "832653658245",
      appId: "1:832653658245:web:db9d927c9913324f2e81ec",
      measurementId: "G-XRJFVT1JJY"
    };

    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import {
      getFirestore,
      collection,
      doc,
      onSnapshot,
      addDoc,
      setDoc,
      updateDoc,
      deleteDoc,
      getDocs,
      increment,
      writeBatch
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

    // =========================================================
    // 常數與預設資料（嚴格僅限 6 國）
    // =========================================================
    const COUNTRIES = [
      { name: "泰國", days: "Day 1–16", emoji: "🇹🇭" },
      { name: "尼泊爾", days: "Day 17–34", emoji: "🇳🇵" },
      { name: "土耳其", days: "Day 35–55", emoji: "🇹🇷" },
      { name: "波士尼亞與赫塞哥維納", days: "Day 56–70", emoji: "🇧🇦" },
      { name: "德國", days: "Day 71–85", emoji: "🇩🇪" },
      { name: "瑞士", days: "Day 86–100", emoji: "🇨🇭" }
    ];

    const DEFAULT_DIARIES = [
      {
        id: "d-thailand",
        order: 1,
        dayRange: "Day 1–16",
        country: "泰國",
        city: "清邁・拜縣・曼谷",
        title: "在泰北山城的咖啡香裡學會把節奏放慢",
        content: "一百天的慢旅行從熟悉的泰國啟程。前幾天在曼谷的河岸與夜市之間重新調整時差與心境，接著搭上夜間火車一路向北抵達清邁。在古城裡沒有排滿打卡行程，每天早上散步去巷口喝一杯手沖咖啡，下午坐在寺廟旁看雲影移動。後來騎車前往拜縣，山路彎彎繞繞，卻也讓我第一次真正感受到：旅行不是把清單打勾，而是允許自己多停一天。",
        reflection: "慢旅行的第一課，是學會把「來得及」從行事曆裡刪掉。"
      },
      {
        id: "d-nepal",
        order: 2,
        dayRange: "Day 17–34",
        country: "尼泊爾",
        city: "加德滿都・波卡拉・安娜普納",
        title: "喜馬拉雅山腳下，呼吸變得非常純粹",
        content: "飛抵加德滿都時，街道上的喇叭聲與廟宇的香氣讓人瞬間清醒。幾日後搭上顛簸的長途巴士前往波卡拉，清晨推開旅館窗戶，魚尾峰就靜靜倒映在費瓦湖上。在安娜普納山區的健行日子裡，沒有穩定訊號，每天唯一要做的事就是跟著自己的呼吸一步一步往上走，在山屋和來自世界各地的旅人圍著暖爐喝薑茶。",
        reflection: "當你走得夠慢，連風經過經幡的聲音都像在安慰你。"
      },
      {
        id: "d-turkey",
        order: 3,
        dayRange: "Day 35–55",
        country: "土耳其",
        city: "伊斯坦堡・卡帕多奇亞・棉花堡",
        title: "跨越歐亞的邊界，看熱氣球升起在奇幻谷地",
        content: "在伊斯坦堡的日子總是伴隨著海鷗聲與宣禮塔的喚拜。搭乘渡輪橫越博斯普魯斯海峽，一頓簡單的芝麻圈配紅茶就能坐上整個下午。轉往卡帕多奇亞後，凌晨四點多在微冷的空氣裡看著上百顆熱氣球緩緩升空，金色晨光灑在精靈煙囪上的那一刻，整座山谷安靜得只剩快門聲與驚嘆。",
        reflection: "有些風景值得早起，但也有些黃昏只適合靜靜坐在海邊發呆。"
      },
      {
        id: "d-bosnia",
        order: 4,
        dayRange: "Day 56–70",
        country: "波士尼亞與赫塞哥維納",
        city: "塞拉耶佛・莫斯塔爾",
        title: "在巴爾幹的河流與石橋之間，讀懂溫柔與韌性",
        content: "走進塞拉耶佛的老城區，東方的市集與西方的建築只隔著一條街，歷史在這裡層層疊疊。傍晚坐在街角的銅壺咖啡館喝一杯波士尼亞咖啡，聽當地人聊起這座城市的過去與現在。來到莫斯塔爾時，碧綠的內雷特瓦河從古橋下流過，陽光斜照在石板路上，這座曾經經歷傷痛的地方，如今散發著一種令人動容的平靜。",
        reflection: "真正深刻的城市，往往不是最華麗的，而是最懂得擁抱故事的。"
      },
      {
        id: "d-germany",
        order: 5,
        dayRange: "Day 71–85",
        country: "德國",
        city: "慕尼黑・黑森林・柏林",
        title: "火車窗外的森林與秩序，給了長途旅人一場喘息",
        content: "進入中歐後，氣溫明顯轉涼。在德國的兩週，我大多靠著慢火車穿梭於城鎮之間。慕尼黑的英國花園裡人們在草地上曬太陽，黑森林的小鎮寧靜得像翻開一頁舊童話，而柏林則充滿了自由、藝術與不設限的實驗感。這段旅程也讓我有機會好好整理前面七十天拍下的照片與筆記。",
        reflection: "長途旅行需要的不只是冒險，也需要像回家一樣可以喘口氣的節奏。"
      },
      {
        id: "d-switzerland",
        order: 6,
        dayRange: "Day 86–100",
        country: "瑞士",
        city: "格林德瓦・琉森・策馬特",
        title: "第一百天，在阿爾卑斯雪山前與自己好好道別",
        content: "最後的十五天留給了瑞士的群山與湖泊。沿著山間步道看著冰川與牛鈴聲相伴，在琉森湖邊靜靜寫下這趟旅程的最後幾頁日記。來到第 100 天的早晨，站在策馬特望向馬特洪峰的日出，心裡並沒有「結束了」的失落，反而有一種踏實而豐盈的平靜。這趟慢旅行沒有改變世界，卻悄悄改變了我回望生活的方式。",
        reflection: "100 天的終點不是回到原點，而是帶著更寬闊的眼睛重新開始。"
      }
    ];

    const DEFAULT_QUESTIONS = [
      {
        id: "q-seed-1",
        nickname: "小芸",
        category: "提問",
        station: "尼泊爾",
        content: "在尼泊爾健行時如果沒有網路，會不會很容易感到焦慮？行李大概怎麼精簡？",
        likes: 12,
        answered: false,
        reply: "",
        createdAt: Date.now() - 1000 * 60 * 60 * 3
      },
      {
        id: "q-seed-2",
        nickname: "匿名旅人",
        category: "心得反饋",
        station: "整體行程",
        content: "好喜歡「慢旅行不是把清單打勾」這句話！聽完分享好想立刻請假去散心。",
        likes: 9,
        answered: true,
        reply: "謝謝你！哪怕只是週末找一個沒去過的小鎮慢慢走，也是一種很棒的慢旅行。",
        createdAt: Date.now() - 1000 * 60 * 60 * 2
      },
      {
        id: "q-seed-3",
        nickname: "Kevin",
        category: "提問",
        station: "波士尼亞與赫塞哥維納",
        content: "波士尼亞與赫塞哥維納的交通方便嗎？一個女生獨旅會不會有安全上的考量？",
        likes: 7,
        answered: false,
        reply: "",
        createdAt: Date.now() - 1000 * 60 * 30
      }
    ];

    // =========================================================
    // 狀態管理與 localStorage Key
    // =========================================================
    const LS_KEYS = {
      DIARIES: "slowtravel_diaries_v1",
      QUESTIONS: "slowtravel_questions_v1",
      LIKED_IDS: "slowtravel_liked_ids_v1",
      SPEAKER_MODE: "slowtravel_speaker_mode_v1"
    };

    const isFirebasePlaceholder =
      !firebaseConfig.apiKey ||
      firebaseConfig.apiKey === "YOUR_API_KEY" ||
      firebaseConfig.projectId === "YOUR_PROJECT_ID";

    let useFirebase = false;
    let db = null;
    let diaries = [];
    let questions = [];
    let activeCountryFilter = "全部";
    let activeQFilter = "全部";
    let onlyUnanswered = false;
    let qSort = "popular";
    let isSpeakerMode = false;
    let isProjectorMode = false;
    let pendingDeleteId = null;
    let editingReplyId = null;
    let qrInstance = null;

    // 檢查網址 ?speaker=1 或既有狀態
    const urlParams = new URLSearchParams(window.location.search);
    if (urlParams.get("speaker") === "1") {
      isSpeakerMode = true;
    } else if (localStorage.getItem(LS_KEYS.SPEAKER_MODE) === "1") {
      isSpeakerMode = true;
    }

    // 工具函式
    function escapeHtml(str) {
      if (typeof str !== "string") return "";
      return str
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function showToast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.remove("hidden");
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        el.classList.add("hidden");
      }, 2600);
    }

    function getLikedIds() {
      try {
        return JSON.parse(localStorage.getItem(LS_KEYS.LIKED_IDS) || "[]");
      } catch {
        return [];
      }
    }

    function addLikedId(id) {
      const set = new Set(getLikedIds());
      set.add(id);
      localStorage.setItem(LS_KEYS.LIKED_IDS, JSON.stringify([...set]));
    }

    function loadLocalDiaries() {
      try {
        const raw = localStorage.getItem(LS_KEYS.DIARIES);
        if (raw) return JSON.parse(raw);
      } catch {}
      localStorage.setItem(LS_KEYS.DIARIES, JSON.stringify(DEFAULT_DIARIES));
      return JSON.parse(JSON.stringify(DEFAULT_DIARIES));
    }

    function saveLocalDiaries(list) {
      localStorage.setItem(LS_KEYS.DIARIES, JSON.stringify(list));
    }

    function loadLocalQuestions() {
      try {
        const raw = localStorage.getItem(LS_KEYS.QUESTIONS);
        if (raw) return JSON.parse(raw);
      } catch {}
      localStorage.setItem(LS_KEYS.QUESTIONS, JSON.stringify(DEFAULT_QUESTIONS));
      return JSON.parse(JSON.stringify(DEFAULT_QUESTIONS));
    }

    function saveLocalQuestions(list) {
      localStorage.setItem(LS_KEYS.QUESTIONS, JSON.stringify(list));
    }

    function formatTime(ts) {
      if (!ts) return "";
      const d = new Date(ts);
      const hh = String(d.getHours()).padStart(2, "0");
      const mm = String(d.getMinutes()).padStart(2, "0");
      return `${d.getMonth() + 1}/${d.getDate()} ${hh}:${mm}`;
    }

    // =========================================================
    // 初始化資料來源（Firebase 或 localStorage 備援）
    // =========================================================
    async function initDataLayer() {
      if (!isFirebasePlaceholder) {
        try {
          const app = initializeApp(firebaseConfig);
          db = getFirestore(app);
          useFirebase = true;
          updateSpeakerUI();

          // 監聽 diaries 集合
          onSnapshot(
            collection(db, "diaries"),
            async (snap) => {
              if (snap.empty) {
                // 若資料庫為空，自動種入預設 6 國日記
                const batch = writeBatch(db);
                DEFAULT_DIARIES.forEach((d) => {
                  batch.set(doc(db, "diaries", d.id), d);
                });
                await batch.commit();
                return;
              }
              diaries = snap.docs
                .map((d) => ({ id: d.id, ...d.data() }))
                .sort((a, b) => (a.order ?? 999) - (b.order ?? 999));
              renderDiaries();
            },
            (err) => {
              console.error("Firestore diaries snapshot error:", err);
              showToast("無法連線至 Firestore，已切換為本機模式");
              fallbackToLocal();
            }
          );

          // 監聽 questions 集合
          onSnapshot(
            collection(db, "questions"),
            (snap) => {
              questions = snap.docs.map((d) => ({ id: d.id, ...d.data() }));
              renderQuestions();
            },
            (err) => {
              console.error("Firestore questions snapshot error:", err);
            }
          );
          return;
        } catch (err) {
          console.error("Firebase init failed:", err);
        }
      }
      fallbackToLocal();
    }

    function fallbackToLocal() {
      useFirebase = false;
      diaries = loadLocalDiaries();
      questions = loadLocalQuestions();
      updateSpeakerUI();
      renderDiaries();
      renderQuestions();
    }

    // =========================================================
    // 渲染路線總覽與篩選按鈕
    // =========================================================
    function renderRouteOverview() {
      const container = document.getElementById("route-overview-grid");
      container.innerHTML = COUNTRIES.map((c) => {
        const isActive = activeCountryFilter === c.name;
        return `
          <button
            type="button"
            data-country="${escapeHtml(c.name)}"
            class="route-country-card glass-card rounded-2xl p-4 text-left transition hover:-translate-y-0.5 hover:border-sky-400/60 cursor-pointer ${
              isActive ? "ring-2 ring-sky-400 border-sky-400/70 bg-sky-950/40" : ""
            }"
          >
            <div class="text-2xl mb-2">${c.emoji}</div>
            <div class="font-bold text-white text-sm leading-snug">${escapeHtml(c.name)}</div>
            <div class="text-xs text-sky-300/90 mt-1">${escapeHtml(c.days)}</div>
          </button>
        `;
      }).join("");

      container.querySelectorAll(".route-country-card").forEach((btn) => {
        btn.addEventListener("click", () => {
          activeCountryFilter = btn.dataset.country;
          renderRouteOverview();
          renderDiaryFilters();
          renderDiaries();
          document.getElementById("timeline").scrollIntoView({ behavior: "smooth" });
        });
      });
    }

    function renderDiaryFilters() {
      const container = document.getElementById("diary-country-filters");
      const items = ["全部", ...COUNTRIES.map((c) => c.name)];
      container.innerHTML = items
        .map((name) => {
          const active = activeCountryFilter === name;
          return `
            <button
              type="button"
              data-filter="${escapeHtml(name)}"
              class="diary-filter-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition cursor-pointer ${
                active
                  ? "bg-sky-500 text-slate-950 shadow-md shadow-sky-900/40"
                  : "glass-card text-slate-200 hover:bg-slate-800/80"
              }"
            >
              ${escapeHtml(name)}
            </button>
          `;
        })
        .join("");

      container.querySelectorAll(".diary-filter-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          activeCountryFilter = btn.dataset.filter;
          renderRouteOverview();
          renderDiaryFilters();
          renderDiaries();
        });
      });
    }

    // =========================================================
    // 渲染旅行日記卡片（完全不含任何標籤欄位）
    // =========================================================
    function renderDiaries() {
      const grid = document.getElementById("diary-grid");
      const filtered =
        activeCountryFilter === "全部"
          ? diaries
          : diaries.filter((d) => d.country === activeCountryFilter);

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full glass-card rounded-3xl p-10 text-center text-slate-300">
            目前沒有符合篩選條件的日記。
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered
        .map((d) => {
          return `
            <article
              class="glass-card rounded-3xl p-6 flex flex-col justify-between gap-4 hover:border-sky-400/50 transition cursor-pointer group"
              data-diary-id="${escapeHtml(d.id)}"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between gap-2">
                  <span class="text-xs font-bold tracking-wider text-sky-300 uppercase">${escapeHtml(d.dayRange)}</span>
                  <span class="text-xs text-slate-300">${escapeHtml(d.country)} · ${escapeHtml(d.city)}</span>
                </div>

                <h3 class="text-lg font-bold text-white group-hover:text-sky-200 transition leading-snug">
                  ${escapeHtml(d.title)}
                </h3>

                <p class="text-sm text-slate-300 line-clamp-3 leading-relaxed">
                  ${escapeHtml(d.content)}
                </p>
              </div>

              <div class="pt-4 border-t border-slate-700/60 space-y-3">
                <blockquote class="text-xs sm:text-sm italic text-sky-200/90 leading-relaxed">
                  「${escapeHtml(d.reflection)}」
                </blockquote>

                <div class="flex items-center justify-between gap-2">
                  <span class="text-xs font-medium text-sky-300 group-hover:underline">閱讀完整故事 →</span>
                  ${
                    isSpeakerMode
                      ? `<button type="button" data-edit-diary="${escapeHtml(d.id)}" class="btn-edit-diary px-3 py-1 rounded-lg bg-amber-500/20 hover:bg-amber-500/35 border border-amber-400/40 text-amber-200 text-xs font-medium transition cursor-pointer">編輯日記</button>`
                      : ""
                  }
                </div>
              </div>
            </article>
          `;
        })
        .join("");

      grid.querySelectorAll("article[data-diary-id]").forEach((card) => {
        card.addEventListener("click", (e) => {
          if (e.target.closest(".btn-edit-diary")) return;
          openDiaryDetail(card.dataset.diaryId);
        });
      });

      grid.querySelectorAll(".btn-edit-diary").forEach((btn) => {
        btn.addEventListener("click", (e) => {
          e.stopPropagation();
          openDiaryEditor(btn.dataset.editDiary);
        });
      });
    }

    function openDiaryDetail(id) {
      const d = diaries.find((item) => item.id === id);
      if (!d) return;
      const body = document.getElementById("diary-detail-body");
      body.innerHTML = `
        <div class="flex flex-wrap items-center gap-2 text-xs sm:text-sm">
          <span class="font-bold text-sky-300">${escapeHtml(d.dayRange)}</span>
          <span class="text-slate-400">•</span>
          <span class="text-slate-200 font-medium">${escapeHtml(d.country)} · ${escapeHtml(d.city)}</span>
        </div>

        <h3 class="text-2xl sm:text-3xl font-bold text-white leading-snug">${escapeHtml(d.title)}</h3>

        <div class="text-sm sm:text-base text-slate-200 leading-8 whitespace-pre-line">
          ${escapeHtml(d.content)}
        </div>

        <div class="rounded-2xl bg-sky-950/50 border border-sky-400/30 p-4 sm:p-5">
          <div class="text-xs text-sky-300 font-semibold mb-1">旅行感悟</div>
          <p class="text-sm sm:text-base italic text-white leading-relaxed">「${escapeHtml(d.reflection)}」</p>
        </div>

        <div class="flex flex-wrap items-center justify-end gap-3 pt-2">
          ${
            isSpeakerMode
              ? `<button id="btn-detail-edit-diary" type="button" class="px-4 py-2.5 rounded-xl bg-amber-500/20 hover:bg-amber-500/35 border border-amber-400/40 text-amber-200 font-semibold text-sm transition cursor-pointer">編輯這篇日記</button>`
              : ""
          }
          <button id="btn-ask-this-station" type="button" class="px-5 py-2.5 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold text-sm transition shadow-lg shadow-sky-900/30 cursor-pointer">
            針對這站發問
          </button>
        </div>
      `;

      document.getElementById("diary-detail-modal").classList.remove("hidden");

      document.getElementById("btn-ask-this-station").addEventListener("click", () => {
        closeModal("diary-detail-modal");
        const stationSelect = document.getElementById("q-station");
        stationSelect.value = d.country;
        document.getElementById("qa-wall").scrollIntoView({ behavior: "smooth" });
        setTimeout(() => {
          document.getElementById("q-content").focus();
        }, 450);
        showToast(`已將「${d.country}」帶入關聯站點`);
      });

      const editBtn = document.getElementById("btn-detail-edit-diary");
      if (editBtn) {
        editBtn.addEventListener("click", () => {
          closeModal("diary-detail-modal");
          openDiaryEditor(d.id);
        });
      }
    }

    function openDiaryEditor(id = null) {
      const form = document.getElementById("diary-editor-form");
      form.reset();
      const titleEl = document.getElementById("diary-form-title");
      document.getElementById("edit-diary-id").value = id || "";

      if (id) {
        const d = diaries.find((item) => item.id === id);
        if (!d) return;
        titleEl.textContent = "編輯日記";
        document.getElementById("edit-diary-dayRange").value = d.dayRange || "";
        document.getElementById("edit-diary-country").value = d.country || "泰國";
        document.getElementById("edit-diary-city").value = d.city || "";
        document.getElementById("edit-diary-title").value = d.title || "";
        document.getElementById("edit-diary-content").value = d.content || "";
        document.getElementById("edit-diary-reflection").value = d.reflection || "";
      } else {
        titleEl.textContent = "新增日記";
      }

      document.getElementById("diary-form-modal").classList.remove("hidden");
    }

    document.getElementById("diary-editor-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      const id = document.getElementById("edit-diary-id").value.trim();
      const payload = {
        dayRange: document.getElementById("edit-diary-dayRange").value.trim(),
        country: document.getElementById("edit-diary-country").value,
        city: document.getElementById("edit-diary-city").value.trim(),
        title: document.getElementById("edit-diary-title").value.trim(),
        content: document.getElementById("edit-diary-content").value.trim(),
        reflection: document.getElementById("edit-diary-reflection").value.trim()
      };

      if (useFirebase && db) {
        try {
          if (id) {
            await updateDoc(doc(db, "diaries", id), payload);
          } else {
            const newId = "d-" + Date.now();
            await setDoc(doc(db, "diaries", newId), {
              ...payload,
              id: newId,
              order: diaries.length + 1
            });
          }
          showToast(id ? "已更新日記並同步" : "已新增日記並同步");
        } catch (err) {
          console.error(err);
          showToast("儲存失敗，請確認 Firestore 權限設定");
        }
      } else {
        if (id) {
          diaries = diaries.map((d) => (d.id === id ? { ...d, ...payload } : d));
        } else {
          diaries.push({
            id: "d-" + Date.now(),
            order: diaries.length + 1,
            ...payload
          });
        }
        saveLocalDiaries(diaries);
        renderDiaries();
        showToast(id ? "已更新日記（本機模式）" : "已新增日記（本機模式）");
      }

      closeModal("diary-form-modal");
    });

    // 恢復預設 6 國日記資料
    document.getElementById("btn-reset-diaries").addEventListener("click", async () => {
      if (useFirebase && db) {
        try {
          const snap = await getDocs(collection(db, "diaries"));
          const batch = writeBatch(db);
          snap.forEach((docSnap) => {
            batch.delete(docSnap.ref);
          });
          DEFAULT_DIARIES.forEach((d) => {
            batch.set(doc(db, "diaries", d.id), d);
          });
          await batch.commit();
          showToast("已恢復預設 6 國日記資料（雲端已同步）");
        } catch (err) {
          console.error(err);
          showToast("重置失敗，請檢查 Firestore 連線");
        }
      } else {
        diaries = JSON.parse(JSON.stringify(DEFAULT_DIARIES));
        saveLocalDiaries(diaries);
        renderDiaries();
        showToast("已恢復預設 6 國日記資料（本機模式）");
      }
    });

    // =========================================================
    // 觀眾提問與反饋牆渲染與互動
    // =========================================================
    function renderQuestions() {
      const listEl = document.getElementById("questions-list");
      const likedIds = new Set(getLikedIds());

      let filtered = questions.filter((q) => {
        if (activeQFilter !== "全部" && q.category !== activeQFilter) return false;
        if (onlyUnanswered && q.answered) return false;
        return true;
      });

      if (qSort === "popular") {
        filtered.sort((a, b) => (b.likes || 0) - (a.likes || 0) || (b.createdAt || 0) - (a.createdAt || 0));
      } else {
        filtered.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
      }

      if (filtered.length === 0) {
        listEl.innerHTML = `
          <div class="glass-card rounded-3xl p-10 text-center text-slate-300 text-sm">
            目前還沒有符合條件的留言，快來成為第一個提問或分享心得的旅人吧！
          </div>
        `;
        return;
      }

      listEl.innerHTML = filtered
        .map((q) => {
          const isLiked = likedIds.has(q.id);
          const isConfirmingDelete = pendingDeleteId === q.id;
          const isEditingReply = editingReplyId === q.id;
          const badgeClass =
            q.category === "提問"
              ? "bg-sky-500/20 text-sky-300 border-sky-400/40"
              : "bg-violet-500/20 text-violet-300 border-violet-400/40";

          return `
            <div class="glass-card rounded-3xl p-5 sm:p-6 space-y-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-bold text-white text-sm sm:text-base">${escapeHtml(q.nickname || "匿名旅人")}</span>
                  <span class="px-2.5 py-0.5 rounded-lg text-xs font-semibold border ${badgeClass}">${escapeHtml(q.category)}</span>
                  <span class="px-2.5 py-0.5 rounded-lg text-xs font-medium bg-slate-800/90 text-slate-300 border border-slate-600/50">${escapeHtml(q.station || "整體行程")}</span>
                  ${
                    q.answered
                      ? `<span class="px-2.5 py-0.5 rounded-lg text-xs font-semibold bg-emerald-500/20 text-emerald-300 border border-emerald-400/40">✓ 已回答</span>`
                      : ""
                  }
                </div>
                <span class="text-xs text-slate-400">${formatTime(q.createdAt)}</span>
              </div>

              <p class="text-sm sm:text-base text-slate-100 leading-relaxed whitespace-pre-line">${escapeHtml(q.content)}</p>

              <!-- 講者回覆顯示 -->
              ${
                q.reply && !isEditingReply
                  ? `
                    <div class="rounded-2xl bg-slate-900/70 border border-amber-400/30 p-3.5 sm:p-4 space-y-1">
                      <div class="text-xs font-semibold text-amber-300">講者 Liz 回覆：</div>
                      <p class="text-sm text-slate-200 leading-relaxed whitespace-pre-line">${escapeHtml(q.reply)}</p>
                    </div>
                  `
                  : ""
              }

              <!-- 講者回覆編輯表單 -->
              ${
                isSpeakerMode && isEditingReply
                  ? `
                    <div class="rounded-2xl bg-slate-900/90 border border-amber-400/40 p-3.5 space-y-2.5">
                      <textarea id="reply-input-${escapeHtml(q.id)}" rows="2" placeholder="輸入講者回覆..." class="w-full px-3 py-2 rounded-xl bg-slate-950 border border-slate-600/60 text-white text-sm focus:outline-none focus:ring-2 focus:ring-amber-400 resize-none">${escapeHtml(q.reply || "")}</textarea>
                      <div class="flex items-center justify-end gap-2">
                        <button type="button" data-action="cancel-reply" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-medium cursor-pointer">取消</button>
                        <button type="button" data-action="save-reply" data-id="${escapeHtml(q.id)}" class="px-3.5 py-1.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-bold cursor-pointer">儲存回覆</button>
                      </div>
                    </div>
                  `
                  : ""
              }

              <!-- 底部互動與管理列 -->
              <div class="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-slate-700/50">
                <button
                  type="button"
                  data-action="like"
                  data-id="${escapeHtml(q.id)}"
                  class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-semibold border transition cursor-pointer ${
                    isLiked
                      ? "bg-sky-500/25 border-sky-400/60 text-sky-200"
                      : "bg-slate-800/80 border-slate-600/60 text-slate-200 hover:border-sky-400/50 hover:text-sky-200"
                  }"
                  ${isLiked ? "disabled" : ""}
                >
                  <span>👍</span>
                  <span>${isLiked ? "已按讚" : "+1"}</span>
                  <span class="ml-0.5 font-mono">${q.likes || 0}</span>
                </button>

                ${
                  isSpeakerMode
                    ? `
                      <div class="flex flex-wrap items-center gap-2">
                        <button type="button" data-action="toggle-answered" data-id="${escapeHtml(q.id)}" class="px-3 py-1.5 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-400/40 text-emerald-200 text-xs font-medium transition cursor-pointer">
                          ${q.answered ? "取消已回答" : "標記已回答"}
                        </button>
                        <button type="button" data-action="edit-reply" data-id="${escapeHtml(q.id)}" class="px-3 py-1.5 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/40 text-amber-200 text-xs font-medium transition cursor-pointer">
                          ${q.reply ? "編輯回覆" : "講者回覆"}
                        </button>

                        ${
                          isConfirmingDelete
                            ? `
                              <div class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-xl bg-rose-950/80 border border-rose-500/60 text-xs">
                                <span class="text-rose-200 font-medium">確定刪除？</span>
                                <button type="button" data-action="confirm-delete" data-id="${escapeHtml(q.id)}" class="px-2 py-0.5 rounded-lg bg-rose-600 hover:bg-rose-500 text-white font-bold cursor-pointer">確認</button>
                                <button type="button" data-action="cancel-delete" class="px-2 py-0.5 rounded-lg bg-slate-700 hover:bg-slate-600 text-slate-200 cursor-pointer">取消</button>
                              </div>
                            `
                            : `
                              <button type="button" data-action="request-delete" data-id="${escapeHtml(q.id)}" class="px-3 py-1.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/30 border border-rose-400/40 text-rose-200 text-xs font-medium transition cursor-pointer">
                                刪除
                              </button>
                            `
                        }
                      </div>
                    `
                    : ""
                }
              </div>
            </div>
          `;
        })
        .join("");

      // 綁定卡片內按鈕事件
      listEl.querySelectorAll("button[data-action]").forEach((btn) => {
        btn.addEventListener("click", async () => {
          const action = btn.dataset.action;
          const id = btn.dataset.id;

          if (action === "like") {
            await handleLikeQuestion(id);
          } else if (action === "toggle-answered") {
            await handleToggleAnswered(id);
          } else if (action === "edit-reply") {
            editingReplyId = id;
            renderQuestions();
          } else if (action === "cancel-reply") {
            editingReplyId = null;
            renderQuestions();
          } else if (action === "save-reply") {
            const val = document.getElementById(`reply-input-${id}`).value.trim();
            await handleSaveReply(id, val);
          } else if (action === "request-delete") {
            pendingDeleteId = id;
            renderQuestions();
          } else if (action === "cancel-delete") {
            pendingDeleteId = null;
            renderQuestions();
          } else if (action === "confirm-delete") {
            await handleDeleteQuestion(id);
          }
        });
      });
    }

    // 送出新提問
    document.getElementById("question-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      const nickname = document.getElementById("q-nickname").value.trim() || "匿名旅人";
      const category = document.getElementById("q-category").value;
      const station = document.getElementById("q-station").value;
      const content = document.getElementById("q-content").value.trim();
      if (!content) return;

      const submitBtn = document.getElementById("btn-submit-question");
      submitBtn.disabled = true;

      const newQ = {
        nickname,
        category,
        station,
        content,
        likes: 0,
        answered: false,
        reply: "",
        createdAt: Date.now()
      };

      if (useFirebase && db) {
        try {
          await addDoc(collection(db, "questions"), newQ);
          showToast("留言已即時送出！");
        } catch (err) {
          console.error(err);
          showToast("送出失敗，請檢查 Firestore 權限設定");
        }
      } else {
        questions.unshift({ id: "q-" + Date.now(), ...newQ });
        saveLocalQuestions(questions);
        renderQuestions();
        showToast("留言已送出（本機模式）");
      }

      document.getElementById("q-content").value = "";
      submitBtn.disabled = false;
    });

    async function handleLikeQuestion(id) {
      const liked = new Set(getLikedIds());
      if (liked.has(id)) return;
      addLikedId(id);

      if (useFirebase && db) {
        try {
          await updateDoc(doc(db, "questions", id), { likes: increment(1) });
        } catch (err) {
          console.error(err);
        }
      } else {
        questions = questions.map((q) =>
          q.id === id ? { ...q, likes: (q.likes || 0) + 1 } : q
        );
        saveLocalQuestions(questions);
        renderQuestions();
      }
    }

    async function handleToggleAnswered(id) {
      const target = questions.find((q) => q.id === id);
      if (!target) return;
      const next = !target.answered;

      if (useFirebase && db) {
        try {
          await updateDoc(doc(db, "questions", id), { answered: next });
        } catch (err) {
          console.error(err);
        }
      } else {
        questions = questions.map((q) => (q.id === id ? { ...q, answered: next } : q));
        saveLocalQuestions(questions);
        renderQuestions();
      }
    }

    async function handleSaveReply(id, replyText) {
      editingReplyId = null;
      if (useFirebase && db) {
        try {
          await updateDoc(doc(db, "questions", id), {
            reply: replyText,
            answered: replyText ? true : undefined
          });
          showToast("講者回覆已同步");
        } catch (err) {
          console.error(err);
        }
      } else {
        questions = questions.map((q) =>
          q.id === id
            ? { ...q, reply: replyText, answered: replyText ? true : q.answered }
            : q
        );
        saveLocalQuestions(questions);
        renderQuestions();
        showToast("講者回覆已儲存（本機模式）");
      }
    }

    async function handleDeleteQuestion(id) {
      pendingDeleteId = null;
      if (useFirebase && db) {
        try {
          await deleteDoc(doc(db, "questions", id));
          showToast("已刪除留言");
        } catch (err) {
          console.error(err);
        }
      } else {
        questions = questions.filter((q) => q.id !== id);
        saveLocalQuestions(questions);
        renderQuestions();
        showToast("已刪除留言（本機模式）");
      }
    }

    // 提問牆篩選與排序事件
    document.querySelectorAll(".q-filter-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        activeQFilter = btn.dataset.qfilter;
        document.querySelectorAll(".q-filter-btn").forEach((b) => {
          const active = b.dataset.qfilter === activeQFilter;
          b.className = `q-filter-btn px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition cursor-pointer ${
            active
              ? "bg-sky-500 text-slate-950"
              : "bg-slate-800/80 text-slate-200 hover:bg-slate-700"
          }`;
        });
        renderQuestions();
      });
    });

    document.getElementById("q-only-unanswered").addEventListener("change", (e) => {
      onlyUnanswered = e.target.checked;
      renderQuestions();
    });

    document.getElementById("q-sort").addEventListener("change", (e) => {
      qSort = e.target.value;
      renderQuestions();
    });

    // =========================================================
    // 投影模式 & 講者模式
    // =========================================================
    document.getElementById("btn-toggle-projector").addEventListener("click", () => {
      isProjectorMode = !isProjectorMode;
      document.body.classList.toggle("projector-mode", isProjectorMode);
      const indicator = document.getElementById("projector-indicator");
      indicator.className = isProjectorMode
        ? "w-2 h-2 rounded-full bg-sky-400 shadow-[0_0_8px_#38bdf8]"
        : "w-2 h-2 rounded-full bg-slate-500";
      document.getElementById("btn-toggle-projector").setAttribute("aria-pressed", String(isProjectorMode));
      showToast(isProjectorMode ? "已開啟投影模式（大字高對比）" : "已關閉投影模式");
    });

    function updateSpeakerUI() {
      const banner = document.getElementById("speaker-banner");
      const indicator = document.getElementById("speaker-indicator");
      const addDiaryBtn = document.getElementById("btn-add-diary");
      const statusText = document.getElementById("firebase-status-text");

      banner.classList.toggle("hidden", !isSpeakerMode);
      addDiaryBtn.classList.toggle("hidden", !isSpeakerMode);
      indicator.className = isSpeakerMode
        ? "w-2 h-2 rounded-full bg-amber-400 shadow-[0_0_8px_#fbbf24]"
        : "w-2 h-2 rounded-full bg-slate-500";
      document.getElementById("btn-toggle-speaker").setAttribute("aria-pressed", String(isSpeakerMode));

      if (useFirebase) {
        statusText.textContent = "☁️ Firebase Firestore 即時同步連線中";
      } else {
        statusText.textContent = "⚠️ 尚未設定 Firebase 金鑰，目前為本機展示模式（localStorage 暫存）";
      }
    }

    document.getElementById("btn-toggle-speaker").addEventListener("click", () => {
      if (isSpeakerMode) {
        isSpeakerMode = false;
        localStorage.removeItem(LS_KEYS.SPEAKER_MODE);
        pendingDeleteId = null;
        editingReplyId = null;
        updateSpeakerUI();
        renderDiaries();
        renderQuestions();
        showToast("已退出講者模式");
      } else {
        document.getElementById("speaker-pin-input").value = "";
        document.getElementById("speaker-auth-error").classList.add("hidden");
        document.getElementById("speaker-auth-modal").classList.remove("hidden");
        setTimeout(() => document.getElementById("speaker-pin-input").focus(), 100);
      }
    });

    document.getElementById("btn-exit-speaker").addEventListener("click", () => {
      isSpeakerMode = false;
      localStorage.removeItem(LS_KEYS.SPEAKER_MODE);
      pendingDeleteId = null;
      editingReplyId = null;
      updateSpeakerUI();
      renderDiaries();
      renderQuestions();
      showToast("已退出講者模式");
    });

    document.getElementById("speaker-auth-form").addEventListener("submit", (e) => {
      e.preventDefault();
      const pin = document.getElementById("speaker-pin-input").value.trim();
      if (pin === "1234") {
        isSpeakerMode = true;
        localStorage.setItem(LS_KEYS.SPEAKER_MODE, "1");
        closeModal("speaker-auth-modal");
        updateSpeakerUI();
        renderDiaries();
        renderQuestions();
        showToast("講者模式已解鎖");
      } else {
        document.getElementById("speaker-auth-error").classList.remove("hidden");
      }
    });

    document.getElementById("btn-add-diary").addEventListener("click", () => openDiaryEditor(null));

    // =========================================================
    // QR Code 彈窗與一鍵複製連結
    // =========================================================
    function openQrModal() {
      const modal = document.getElementById("qr-modal");
      const container = document.getElementById("qrcode-container");
      const urlText = window.location.href;
      document.getElementById("qr-url-preview").textContent = urlText;

      container.innerHTML = "";
      if (typeof QRCode !== "undefined") {
        qrInstance = new QRCode(container, {
          text: urlText,
          width: 220,
          height: 220,
          colorDark: "#000000",
          colorLight: "#ffffff",
          correctLevel: QRCode.CorrectLevel.H
        });
      } else {
        container.innerHTML = `<p class="text-xs text-slate-500 p-4">無法載入 QR Code 元件，請直接複製下方連結。</p>`;
      }

      modal.classList.remove("hidden");
    }

    document.getElementById("btn-open-qr-top").addEventListener("click", openQrModal);
    document.getElementById("btn-open-qr-qa").addEventListener("click", openQrModal);

    document.getElementById("btn-copy-link").addEventListener("click", () => {
      const url = window.location.href;
      const temp = document.createElement("textarea");
      temp.value = url;
      temp.style.position = "fixed";
      temp.style.opacity = "0";
      document.body.appendChild(temp);
      temp.select();
      try {
        document.execCommand("copy");
        showToast("已複製網址連結！");
      } catch {
        showToast("複製失敗，請手動選取網址");
      }
      document.body.removeChild(temp);
    });

    // =========================================================
    // 彈窗關閉邏輯
    // =========================================================
    function closeModal(id) {
      document.getElementById(id).classList.add("hidden");
    }

    document.getElementById("btn-close-diary-detail").addEventListener("click", () => closeModal("diary-detail-modal"));
    document.getElementById("btn-close-diary-form").addEventListener("click", () => closeModal("diary-form-modal"));
    document.getElementById("btn-cancel-diary-form").addEventListener("click", () => closeModal("diary-form-modal"));
    document.getElementById("btn-close-speaker-auth").addEventListener("click", () => closeModal("speaker-auth-modal"));
    document.getElementById("btn-close-qr").addEventListener("click", () => closeModal("qr-modal"));

    ["diary-detail-modal", "diary-form-modal", "speaker-auth-modal", "qr-modal"].forEach((id) => {
      document.getElementById(id).addEventListener("click", (e) => {
        if (e.target.id === id) closeModal(id);
      });
    });

    // =========================================================
    // 啟動頁面
    // =========================================================
    renderRouteOverview();
    renderDiaryFilters();
    updateSpeakerUI();
    initDataLayer();
  </script>
</body>
</html>
