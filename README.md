<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>陈乾煜《橘子酸》世界巡回演唱会 | Sour Orange World Tour</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Noto+Sans+KR:wght@400;500;700;900&family=Noto+Sans+SC:wght@400;500;700;900&family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            citrus: {
              cream: '#FFF9F0',
              soft: '#FFEED6',
              light: '#FFD59E',
              orange: '#FF7A00',
              tangerine: '#FF9626',
              deep: '#E05A00',
              leaf: '#2E6F40',
              leafLight: '#499F61',
              lemon: '#FFD43B'
            }
          },
          fontFamily: {
            sans: ['"Fredoka"', '"Nunito"', '"Noto Sans SC"', '"Noto Sans KR"', 'sans-serif'],
          },
          boxShadow: {
            'citrus': '0 10px 25px -5px rgba(255, 122, 0, 0.25), 0 8px 10px -6px rgba(255, 122, 0, 0.15)',
            'sticker': '0 4px 0px #2E6F40',
            'sticker-orange': '0 4px 0px #C94A00',
          }
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #FFF9F0;
      background-image: 
        radial-gradient(#FFD59E 1.5px, transparent 1.5px),
        radial-gradient(#FF9626 1px, #FFF9F0 1px);
      background-size: 36px 36px;
      background-position: 0 0, 18px 18px;
      color: #4A2508;
      overflow-x: hidden;
    }

    /* Retro Sticker & Cute Animations */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-10px) rotate(6deg); }
    }
    @keyframes floatReverse {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-8px) rotate(-8deg); }
    }
    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes pulseSparkle {
      0%, 100% { transform: scale(1); opacity: 0.9; }
      50% { transform: scale(1.25); opacity: 1; }
    }
    @keyframes eqBar {
      0%, 100% { height: 6px; }
      50% { height: 22px; }
    }

    .animate-float { animation: floatSlow 4.5s ease-in-out infinite; }
    .animate-float-rev { animation: floatReverse 5s ease-in-out infinite; }
    .animate-spin-slow { animation: spinSlow 24s linear infinite; }
    .animate-sparkle { animation: pulseSparkle 2.2s ease-in-out infinite; }

    .eq-bar-1 { animation: eqBar 0.7s ease-in-out infinite; }
    .eq-bar-2 { animation: eqBar 0.5s ease-in-out infinite 0.15s; }
    .eq-bar-3 { animation: eqBar 0.8s ease-in-out infinite 0.3s; }

    /* Retro Poster Text Stroke Effect */
    .retro-title {
      text-shadow: 3px 3px 0px #2E6F40, 5px 5px 0px rgba(46, 111, 64, 0.2);
    }

    /* Ticket Perforation Edge */
    .ticket-cutout {
      position: relative;
    }
    .ticket-cutout::before, .ticket-cutout::after {
      content: '';
      position: absolute;
      width: 24px;
      height: 24px;
      background-color: #FFF9F0;
      border-radius: 9999px;
      top: 50%;
      transform: translateY(-50%);
      border: 2px solid #FFD59E;
      z-index: 10;
    }
    .ticket-cutout::before { left: -14px; }
    .ticket-cutout::after { right: -14px; }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 10px; }
    ::-webkit-scrollbar-track { background: #FFF9F0; }
    ::-webkit-scrollbar-thumb { background: #FF9626; border-radius: 9999px; border: 2px solid #FFF9F0; }
    ::-webkit-scrollbar-thumb:hover { background: #FF7A00; }
  </style>
</head>
<body class="antialiased selection:bg-citrus-orange selection:text-white">

  <!-- Top Sticky Navigation Bar -->
  <header class="sticky top-0 z-40 bg-citrus-cream/95 backdrop-blur-md border-b-2 border-citrus-light shadow-sm">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 py-2 flex flex-wrap items-center justify-between gap-2">
      <!-- Brand Logo -->
      <a href="#top" class="flex items-center gap-2 group">
        <div class="w-8 h-8 rounded-xl bg-gradient-to-br from-citrus-tangerine to-citrus-orange flex items-center justify-center shadow-sticker-orange border-2 border-citrus-leaf group-hover:scale-105 transition-transform">
          <!-- Cute Orange Slice SVG -->
          <svg class="w-5 h-5 text-white" viewBox="0 0 64 64" fill="none">
            <circle cx="32" cy="32" r="28" fill="#FF7A00" stroke="#FFF9F0" stroke-width="4"/>
            <circle cx="32" cy="32" r="21" fill="#FFA940"/>
            <line x1="32" y1="11" x2="32" y2="53" stroke="#FFF9F0" stroke-width="3" stroke-linecap="round"/>
            <line x1="11" y1="32" x2="53" y2="32" stroke="#FFF9F0" stroke-width="3" stroke-linecap="round"/>
            <line x1="17" y1="17" x2="47" y2="47" stroke="#FFF9F0" stroke-width="3" stroke-linecap="round"/>
            <line x1="47" y1="17" x2="17" y2="47" stroke="#FFF9F0" stroke-width="3" stroke-linecap="round"/>
            <circle cx="32" cy="32" r="4" fill="#FFF9F0"/>
          </svg>
        </div>
        <div>
          <span class="block font-black text-sm sm:text-base leading-none text-citrus-orange tracking-tight" data-i18n="navBrand">陈乾煜 · 橘子酸</span>
          <span class="block text-[9px] font-bold text-citrus-leaf uppercase tracking-wider mt-0.5" data-i18n="navSub">FRESH · SOUR · CITRUS TOUR</span>
        </div>
      </a>

      <!-- Center Nav Links (Desktop) -->
      <nav class="hidden md:flex items-center gap-4 font-bold text-xs text-amber-950">
        <a href="#tour-dates" class="hover:text-citrus-orange transition-colors px-2 py-1 rounded-lg hover:bg-citrus-soft" data-i18n="navDates">巡演日程</a>
        <a href="#concert-intro" class="hover:text-citrus-orange transition-colors px-2 py-1 rounded-lg hover:bg-citrus-soft" data-i18n="navIntro">演出介绍</a>
        <a href="#ticket-tiers" class="hover:text-citrus-orange transition-colors px-2 py-1 rounded-lg hover:bg-citrus-soft" data-i18n="navPrices">票档权益</a>
        <a href="#setlist" class="hover:text-citrus-orange transition-colors px-2 py-1 rounded-lg hover:bg-citrus-soft" data-i18n="navSetlist">官方歌单</a>
      </nav>

      <!-- Right Controls: My Tickets + Compact 4-Language Switcher -->
      <div class="flex items-center gap-1.5 sm:gap-2">
        <button onclick="openMyTicketsModal()" class="flex items-center gap-1 bg-citrus-soft hover:bg-citrus-light text-citrus-deep px-2.5 py-1 rounded-full border border-citrus-tangerine text-[11px] font-extrabold transition-all">
          <span>🎫</span>
          <span class="hidden sm:inline" data-i18n="navMyTickets">我的门票</span>
          <span id="ticketBadgeCount" class="bg-citrus-orange text-white text-[10px] font-black px-1.5 rounded-full">0</span>
        </button>

        <!-- Compact 4-Language Switcher Pill Bar -->
        <div class="flex items-center gap-0.5 bg-white p-0.5 rounded-full border border-citrus-leaf shadow-sm" role="group" aria-label="Language Switcher">
          <button onclick="setLanguage('zh')" id="lang-zh" class="lang-btn px-1.5 sm:px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] font-extrabold transition-all bg-citrus-orange text-white">中文</button>
          <button onclick="setLanguage('ru')" id="lang-ru" class="lang-btn px-1.5 sm:px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] font-extrabold transition-all text-amber-900 hover:bg-citrus-soft">Русский</button>
          <button onclick="setLanguage('en')" id="lang-en" class="lang-btn px-1.5 sm:px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] font-extrabold transition-all text-amber-900 hover:bg-citrus-soft">English</button>
          <button onclick="setLanguage('ko')" id="lang-ko" class="lang-btn px-1.5 sm:px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] font-extrabold transition-all text-amber-900 hover:bg-citrus-soft">한국어</button>
        </div>
      </div>
    </div>
  </header>

  <!-- Floating Decorative Citrus Elements -->
  <div class="pointer-events-none fixed inset-0 overflow-hidden z-0">
    <!-- Top Left Orange Slice -->
    <svg class="w-16 h-16 sm:w-24 sm:h-24 text-citrus-orange/20 absolute top-24 left-4 animate-float" viewBox="0 0 100 100" fill="currentColor">
      <circle cx="50" cy="50" r="45" fill="none" stroke="currentColor" stroke-width="8"/>
      <path d="M50 12 L50 88 M12 50 L88 50 M23 23 L77 77 M77 23 L23 77" stroke="currentColor" stroke-width="6"/>
    </svg>
    <!-- Bottom Right Orange Slice -->
    <svg class="w-20 h-20 sm:w-28 sm:h-28 text-citrus-tangerine/20 absolute bottom-12 right-6 animate-float-rev" viewBox="0 0 100 100" fill="currentColor">
      <circle cx="50" cy="50" r="45" fill="none" stroke="currentColor" stroke-width="8"/>
      <path d="M50 12 L50 88 M12 50 L88 50 M23 23 L77 77 M77 23 L23 77" stroke="currentColor" stroke-width="6"/>
    </svg>
  </div>

  <!-- MAIN CONTENT -->
  <main id="top" class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-4 pb-20 space-y-10">

    <!-- COMPACT TOP TICKETING BANNER (NO POSTER, DIRECT ACCESS) -->
    <section class="bg-gradient-to-r from-[#FFF3DF] via-[#FFE6C2] to-[#FFD8A3] rounded-3xl px-4 py-4 sm:px-6 sm:py-5 border-2 border-citrus-orange shadow-sm">
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3">
        <div class="space-y-1">
          <div class="flex flex-wrap items-center gap-2">
            <span class="inline-flex items-center gap-1 bg-citrus-leaf text-white text-[10px] sm:text-xs font-extrabold px-2.5 py-0.5 rounded-full">
              <span>🍊</span>
              <span data-i18n="heroBadge">2026-2027 全球巡演官方售票</span>
            </span>
            <span class="inline-flex items-center gap-1 bg-white text-citrus-deep text-[10px] sm:text-xs font-extrabold px-2.5 py-0.5 rounded-full border border-citrus-orange">
              <span>✍️</span>
              <span data-i18n="heroHighlightBadge">¥880 至尊席含亲笔签名！</span>
            </span>
          </div>
          <h1 class="text-xl sm:text-2xl lg:text-3xl font-black text-citrus-orange tracking-tight" data-i18n="heroTitle">
            陈乾煜《橘子酸》世界巡回演唱会
          </h1>
        </div>

        <!-- Quick Price Pills Bar -->
        <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
          <span class="text-[11px] font-extrabold text-amber-950/70 mr-1" data-i18n="quickPriceLabel">统一票价:</span>
          <button onclick="openBookingModal('shenzhen', 99)" class="px-2.5 py-1 rounded-xl bg-white hover:bg-citrus-orange text-amber-950 hover:text-white border border-citrus-tangerine text-xs font-black transition-colors">¥99</button>
          <button onclick="openBookingModal('shenzhen', 180)" class="px-2.5 py-1 rounded-xl bg-white hover:bg-citrus-orange text-amber-950 hover:text-white border border-citrus-tangerine text-xs font-black transition-colors">¥180</button>
          <button onclick="openBookingModal('shenzhen', 380)" class="px-2.5 py-1 rounded-xl bg-white hover:bg-citrus-orange text-amber-950 hover:text-white border border-citrus-tangerine text-xs font-black transition-colors">¥380</button>
          <button onclick="openBookingModal('shenzhen', 580)" class="px-2.5 py-1 rounded-xl bg-white hover:bg-citrus-orange text-amber-950 hover:text-white border border-citrus-tangerine text-xs font-black transition-colors">¥580</button>
          <button onclick="openBookingModal('shenzhen', 880)" class="px-3 py-1 rounded-xl bg-citrus-orange hover:bg-citrus-deep text-white border border-citrus-leaf text-xs font-black shadow-sm transition-colors flex items-center gap-1">
            <span>¥880</span>
            <span class="text-[10px] bg-citrus-lemon text-amber-950 px-1.5 rounded-full" data-i18n="autographShortTag">亲笔签名</span>
          </button>
        </div>
      </div>
    </section>

    <!-- 12 TOUR STOPS & QUICK BOOKING SECTION (FIRST PRIORITY) -->
    <section id="tour-dates" class="space-y-5">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 bg-white p-4 sm:p-5 rounded-3xl border-2 border-citrus-light shadow-sm">
        <div class="space-y-0.5">
          <div class="flex items-center gap-2">
            <span class="inline-flex items-center gap-1 bg-citrus-leaf text-white font-extrabold text-[10px] px-2.5 py-0.5 rounded-full" data-i18n="tourTag">12 STOPS WORLDWIDE</span>
            <h2 class="text-lg sm:text-2xl font-black text-amber-950" data-i18n="tourTitle">巡演排期与快捷订票</h2>
          </div>
          <p class="text-xs font-bold text-amber-900/70" data-i18n="tourSubtitle">选择您心仪的城市站点，点击“立即选座购票”锁定橘子席位</p>
        </div>

        <!-- Region Filter -->
        <div class="flex flex-wrap items-center gap-1.5">
          <div class="flex bg-citrus-cream p-1 rounded-2xl border border-citrus-light">
            <button onclick="filterRegion('all')" id="filter-all" class="region-btn px-2.5 py-1 rounded-xl text-[11px] font-extrabold bg-citrus-orange text-white transition-all" data-i18n="filterAll">全部 (12)</button>
            <button onclick="filterRegion('mainland')" id="filter-mainland" class="region-btn px-2.5 py-1 rounded-xl text-[11px] font-extrabold text-amber-900 hover:bg-citrus-soft transition-all" data-i18n="filterMainland">中国内地 (9)</button>
            <button onclick="filterRegion('hkmacau')" id="filter-hkmacau" class="region-btn px-2.5 py-1 rounded-xl text-[11px] font-extrabold text-amber-900 hover:bg-citrus-soft transition-all" data-i18n="filterHkMacau">港澳 (2)</button>
            <button onclick="filterRegion('russia')" id="filter-russia" class="region-btn px-2.5 py-1 rounded-xl text-[11px] font-extrabold text-amber-900 hover:bg-citrus-soft transition-all" data-i18n="filterRussia">俄罗斯 (1)</button>
          </div>
        </div>
      </div>

      <!-- 12 Stops Grid -->
      <div id="stopsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        <!-- Dynamically populated by JS -->
      </div>
    </section>

    <!-- CONCERT INTRODUCTION SECTION (PLACED AFTER BOOKING, COMPACT & SMALLER FONT) -->
    <section id="concert-intro" class="bg-white/95 rounded-3xl p-5 sm:p-6 border-2 border-citrus-light shadow-sm space-y-3">
      <div class="flex flex-wrap items-center justify-between gap-2 border-b border-dashed border-citrus-light pb-2.5">
        <div class="flex items-center gap-2">
          <span class="text-base">🍊</span>
          <h2 class="text-sm sm:text-base font-black text-amber-950" data-i18n="introSectionTitle">关于陈乾煜《橘子酸》世界巡回演唱会</h2>
        </div>
        <span class="text-[11px] font-extrabold text-citrus-leaf bg-citrus-soft px-2.5 py-0.5 rounded-full" data-i18n="heroArtistTag">华语乐坛现象级歌手 · 陈乾煜</span>
      </div>
        <span class="text-[11px] font-extrabold text-citrus-leaf bg-citrus-soft px-2.5 py-0.5 rounded-full" data-i18n="heroArtistTag">华语乐坛现象级天后 · 那艺娜</span>
      </div>

      <p class="text-xs sm:text-[13px] font-medium text-amber-950/80 leading-relaxed" data-i18n="heroDesc">
        酸甜爆汁的复古橘子派对正式开启！跨越中俄12座城市，从深圳春茧到莫斯科VTB体育馆，一起在《爱如火》与《橘子酸》的旋律中释放热泪与欢笑！
      </p>

      <!-- Compact Stats Strip -->
      <div class="grid grid-cols-3 gap-2.5 pt-1">
        <div class="bg-citrus-cream rounded-2xl px-3 py-2 border border-citrus-light flex items-center justify-between">
          <span class="text-[11px] font-bold text-citrus-leaf" data-i18n="statCities">全球巡演场次</span>
          <span class="text-sm sm:text-base font-black text-citrus-orange">12</span>
        </div>
        <div class="bg-citrus-cream rounded-2xl px-3 py-2 border border-citrus-light flex items-center justify-between">
          <span class="text-[11px] font-bold text-citrus-leaf" data-i18n="statTiers">五大甜蜜票档</span>
          <span class="text-sm sm:text-base font-black text-citrus-orange">¥99<span class="text-[10px] font-bold" data-i18n="statPriceFrom">起</span></span>
        </div>
        <div class="bg-citrus-cream rounded-2xl px-3 py-2 border border-citrus-light flex items-center justify-between">
          <span class="text-[11px] font-bold text-citrus-leaf" data-i18n="statSongs">金曲大合唱</span>
          <span class="text-sm sm:text-base font-black text-citrus-orange">11</span>
        </div>
      </div>
    </section>

    <!-- TICKET TIERS & AUTOGRAPH PERK SECTION -->
    <section id="ticket-tiers" class="space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-1">
        <div>
          <span class="inline-block bg-citrus-soft text-citrus-deep font-extrabold text-[10px] px-2.5 py-0.5 rounded-full border border-citrus-tangerine uppercase tracking-wider" data-i18n="tierSectionTag">CITRUS TICKET TIERS</span>
          <h2 class="text-lg sm:text-2xl font-black text-amber-950 mt-1" data-i18n="tierSectionTitle">酸甜票档与专属福利</h2>
        </div>
        <p class="text-xs font-bold text-amber-900/75" data-i18n="tierSectionSub">全档位赠送限定橘子应援棒，购买 ¥880 档位尊享陈乾煜官方亲笔签名照！</p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3.5">
        <!-- Tier cards rendered via JS so every word updates cleanly on language switch -->
        <div id="tierCardsContainer" class="contents"></div>
      </div>
    </section>

    <!-- OFFICIAL 11-SONG SETLIST SECTION -->
    <section id="setlist" class="bg-gradient-to-br from-white to-[#FFF4E2] rounded-[2rem] p-5 sm:p-8 border-2 border-citrus-tangerine shadow-sm">
      <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-4 pb-5 border-b-2 border-dashed border-citrus-light">
        <div class="space-y-1">
          <div class="inline-flex items-center gap-1.5 bg-citrus-orange text-white text-[10px] font-black px-3 py-0.5 rounded-full">
            <span>🎵</span>
            <span data-i18n="setlistBadge">OFFICIAL SETLIST · 11 HITS</span>
          </div>
          <h2 class="text-lg sm:text-2xl font-black text-amber-950" data-i18n="setlistTitle">《橘子酸》巡演官方全歌单</h2>
          <p class="text-xs font-bold text-amber-900/75" data-i18n="setlistSubtitle">点击任意歌曲可体验橘子唱片机律动特效</p>
        </div>

        <!-- Mini Vinyl Disc Visual -->
        <div class="flex items-center gap-2.5 bg-citrus-cream px-3.5 py-2 rounded-2xl border border-citrus-leaf">
          <div id="vinylSpinner" class="w-8 h-8 rounded-full bg-gradient-to-tr from-citrus-deep via-citrus-orange to-citrus-lemon flex items-center justify-center border-2 border-amber-950 animate-spin-slow">
            <div class="w-2.5 h-2.5 rounded-full bg-white border border-amber-950"></div>
          </div>
          <div>
            <div class="text-[10px] font-extrabold text-citrus-leaf" data-i18n="nowPlayingLabel">正在播放律动</div>
            <div id="nowPlayingSong" class="text-xs font-black text-amber-950">橘子酸</div>
          </div>
        </div>
      </div>

      <!-- 11 Songs Grid -->
      <div id="setlistGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 pt-5">
        <!-- Dynamically populated by JS -->
      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer class="bg-amber-950 text-citrus-cream py-10 px-4 border-t-4 border-citrus-orange">
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-left">
      <div class="space-y-1">
        <div class="flex items-center justify-center md:justify-start gap-2 text-xl font-black text-citrus-tangerine">
          <span>🍊</span>
          <span data-i18n="footerBrand">陈乾煜《橘子酸》世界巡回演唱会官方票务</span>
        </div>
        <p class="text-xs text-citrus-light/80 font-medium" data-i18n="footerNote">FRESH · SOUR · CITRUS WORLD TOUR 2026-2027 · 本页面为互动购票展示系统</p>
      </div>
      <div class="flex flex-wrap justify-center gap-4 text-xs font-bold text-citrus-light">
        <a href="#top" class="hover:text-white" data-i18n="footerTop">返回顶部</a>
        <span>•</span>
        <a href="#tour-dates" class="hover:text-white" data-i18n="navDates">巡演日程</a>
        <span>•</span>
        <a href="#setlist" class="hover:text-white" data-i18n="navSetlist">官方歌单</a>
      </div>
    </div>
  </footer>

  <!-- INTERACTIVE BOOKING MODAL -->
  <div id="bookingModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-amber-950/60 backdrop-blur-sm p-4 overflow-y-auto">
    <div class="relative bg-citrus-cream w-full max-w-2xl rounded-[2rem] border-4 border-citrus-orange shadow-2xl overflow-hidden my-auto">
      <!-- Modal Header -->
      <div class="bg-gradient-to-r from-citrus-orange to-citrus-tangerine px-6 py-4 flex items-center justify-between text-white">
        <div class="flex items-center gap-2">
          <span class="text-2xl">🍊</span>
          <div>
            <h3 class="font-black text-lg sm:text-xl leading-tight" data-i18n="modalTitle">选择席位与票档</h3>
            <p id="modalStopSubtitle" class="text-xs font-bold text-amber-100">深圳站 · 2026-12-12</p>
          </div>
        </div>
        <button onclick="closeBookingModal()" class="w-9 h-9 rounded-full bg-white/20 hover:bg-white/30 flex items-center justify-center font-black text-lg transition-colors">✕</button>
      </div>

      <div class="p-6 space-y-5 max-h-[82vh] overflow-y-auto">
        <!-- Venue Summary Card -->
        <div class="bg-white rounded-2xl p-4 border-2 border-citrus-light flex flex-col sm:flex-row sm:items-center justify-between gap-2">
          <div>
            <div class="text-xs font-extrabold text-citrus-leaf" data-i18n="modalVenueLabel">演出场馆</div>
            <div id="modalVenueName" class="font-black text-base text-amber-950">深圳湾体育中心“春茧”体育馆</div>
          </div>
          <div class="sm:text-right">
            <div class="text-xs font-extrabold text-citrus-leaf" data-i18n="modalTimeLabel">开演时间</div>
            <div id="modalShowDate" class="font-black text-sm text-citrus-deep">2026-12-12 19:30</div>
          </div>
        </div>

        <!-- Mini Interactive Stage Map -->
        <div class="bg-white rounded-2xl p-4 border-2 border-citrus-light text-center space-y-2.5">
          <div class="text-xs font-extrabold text-amber-900/70" data-i18n="stageMapHint">点击票档查看对应橘子观演区域</div>
          <div class="w-3/4 mx-auto bg-gradient-to-r from-citrus-leaf to-citrus-leafLight text-white font-black text-xs py-1.5 rounded-b-2xl shadow-sm tracking-widest" data-i18n="stageLabel">
            ✨ 橘子酸主舞台 STAGE ✨
          </div>
          <div class="grid grid-cols-5 gap-1.5 pt-1 text-[11px] font-black">
            <div id="zone-880" class="py-2 rounded-xl border-2 transition-all">¥880<br>VVIP</div>
            <div id="zone-580" class="py-2 rounded-xl border-2 transition-all">¥580<br>VIP</div>
            <div id="zone-380" class="py-2 rounded-xl border-2 transition-all">¥380<br>A区</div>
            <div id="zone-180" class="py-2 rounded-xl border-2 transition-all">¥180<br>B区</div>
            <div id="zone-99" class="py-2 rounded-xl border-2 transition-all">¥99<br>C区</div>
          </div>
        </div>

        <!-- Price Tier Selection -->
        <div class="space-y-2">
          <label class="block text-sm font-black text-amber-950" data-i18n="selectTierLabel">1. 选择票价档位</label>
          <div id="modalTierOptions" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <!-- Populated by JS -->
          </div>
        </div>

        <!-- Autograph Notice Banner (Shown prominently when 880 is selected) -->
        <div id="autographBanner" class="bg-gradient-to-r from-amber-100 to-orange-100 border-2 border-citrus-orange rounded-2xl p-3.5 flex items-center gap-3">
          <span class="text-2xl">✍️</span>
          <div class="text-xs sm:text-sm font-extrabold text-citrus-deep" data-i18n="autographPerkDetail">
            已解锁 ¥880 至尊福利：每张门票附赠陈乾煜《橘子酸》官方亲笔签名海报/明信片一份！
          </div>
        </div>

        <!-- Quantity & Buyer Info -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div class="space-y-1.5">
            <label class="block text-sm font-black text-amber-950" data-i18n="quantityLabel">2. 购买张数 (限购4张)</label>
            <div class="flex items-center gap-3 bg-white p-2 rounded-2xl border-2 border-citrus-light w-fit">
              <button type="button" onclick="changeQty(-1)" class="w-9 h-9 rounded-xl bg-citrus-soft hover:bg-citrus-light font-black text-lg text-citrus-deep">-</button>
              <span id="ticketQtyDisplay" class="w-8 text-center font-black text-lg text-amber-950">1</span>
              <button type="button" onclick="changeQty(1)" class="w-9 h-9 rounded-xl bg-citrus-soft hover:bg-citrus-light font-black text-lg text-citrus-deep">+</button>
            </div>
          </div>

          <div class="space-y-1.5">
            <label for="buyerNameInput" class="block text-sm font-black text-amber-950" data-i18n="buyerNameLabel">3. 观演人姓名</label>
            <input id="buyerNameInput" type="text" class="w-full px-4 py-2.5 rounded-2xl bg-white border-2 border-citrus-light focus:border-citrus-orange focus:outline-none font-bold text-sm" />
          </div>
        </div>

        <!-- Total & Confirm Button -->
        <div class="pt-3 border-t-2 border-dashed border-citrus-light flex flex-col sm:flex-row items-center justify-between gap-4">
          <div>
            <span class="text-xs font-extrabold text-amber-900/70" data-i18n="totalPriceLabel">合计金额</span>
            <div class="text-3xl font-black text-citrus-orange">¥<span id="modalTotalPrice">880</span></div>
          </div>
          <button onclick="confirmPurchase()" class="w-full sm:w-auto px-8 py-3.5 rounded-full bg-gradient-to-r from-citrus-orange to-citrus-tangerine hover:from-citrus-deep hover:to-citrus-orange text-white font-black text-base border-2 border-citrus-leaf shadow-sticker transition-all">
            <span data-i18n="confirmOrderBtn">确认出票 · 生成纪念电子票</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- MY TICKETS / SOUVENIR E-TICKET MODAL -->
  <div id="myTicketsModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-amber-950/60 backdrop-blur-sm p-4 overflow-y-auto">
    <div class="relative bg-citrus-cream w-full max-w-2xl rounded-[2rem] border-4 border-citrus-leaf shadow-2xl overflow-hidden my-auto">
      <div class="bg-citrus-leaf px-6 py-4 flex items-center justify-between text-white">
        <div class="flex items-center gap-2">
          <span class="text-2xl">🎫</span>
          <h3 class="font-black text-lg sm:text-xl" data-i18n="myTicketsTitle">我的《橘子酸》纪念电子票夹</h3>
        </div>
        <button onclick="closeMyTicketsModal()" class="w-9 h-9 rounded-full bg-white/20 hover:bg-white/30 flex items-center justify-center font-black text-lg">✕</button>
      </div>

      <div id="myTicketsList" class="p-6 space-y-4 max-h-[75vh] overflow-y-auto">
        <!-- Rendered by JS -->
      </div>
    </div>
  </div>

  <!-- TOAST NOTIFICATION -->
  <div id="toastBox" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-all duration-300 transform translate-y-4">
    <div class="bg-amber-950 text-white px-6 py-3 rounded-full border-2 border-citrus-orange shadow-xl flex items-center gap-2.5 font-extrabold text-sm">
      <span>🍊</span>
      <span id="toastMessage">购票成功！</span>
    </div>
  </div>

  <script>
    // ==========================================
    // 1. COMPLETE 4-LANGUAGE DICTIONARY (ZH, RU, EN, KO)
    // ==========================================
    const I18N = {
      zh: {
        pageTitle: "陈乾煜《橘子酸》世界巡回演唱会 | 官方购票",
        navBrand: "陈乾煜 · 橘子酸",
        navSub: "FRESH · SOUR · CITRUS TOUR",
        navDates: "巡演日程",
        navIntro: "演出介绍",
        navPrices: "票档权益",
        navSetlist: "官方歌单",
        navMyTickets: "我的门票",
        heroBadge: "2026-2027 全球巡演官方售票",
        heroHighlightBadge: "¥880 至尊席含亲笔签名！",
        quickPriceLabel: "统一票价:",
        autographShortTag: "亲笔签名",
        introSectionTitle: "关于陈乾煜《橘子酸》世界巡回演唱会",
        heroArtistTag: "华语乐坛现象级歌手 · 陈乾煜",
        heroTitle: "陈乾煜《橘子酸》世界巡回演唱会",
        heroDesc: "酸甜爆汁的复古橘子派对正式开启！跨越中俄12座城市，从深圳春茧到莫斯科VTB体育馆，一起在《爱如火》与《橘子酸》的旋律中释放热泪与欢笑！",
        statCities: "全球巡演场次",
        statPriceFrom: "起",
        statTiers: "五大甜蜜票档",
        statSongs: "金曲大合唱",
        tierSectionTag: "CITRUS TICKET TIERS",
        tierSectionTitle: "酸甜票档与专属福利",
        tierSectionSub: "全档位赠送限定橘子应援棒，购买 ¥880 档位尊享陈乾煜官方亲笔签名！",
        autographRibbon: "含亲笔签名",
        selectThisTier: "选择此票档",
        tourTag: "12 STOPS WORLDWIDE",
        tourTitle: "巡演排期与快捷订票",
        tourSubtitle: "选择您心仪的城市站点，点击“立即选座购票”锁定橘子席位",
        filterAll: "全部 (12)",
        filterMainland: "中国内地 (9)",
        filterHkMacau: "港澳 (2)",
        filterRussia: "俄罗斯 (1)",
        bookBtn: "立即选座购票",
        hotTag: "热卖中",
        intlTag: "海外重磅",
        setlistBadge: "OFFICIAL SETLIST · 11 HITS",
        setlistTitle: "《橘子酸》巡演官方全歌单",
        setlistSubtitle: "点击任意歌曲切换橘子黑胶唱片机律动",
        nowPlayingLabel: "当前选中曲目",
        footerBrand: "陈乾煜《橘子酸》世界巡回演唱会官方票务",
        footerNote: "FRESH · SOUR · CITRUS WORLD TOUR 2026-2027 · 酸甜开唱 欢迎光临",
        footerTop: "返回顶部",
        modalTitle: "选择席位与票档",
        modalVenueLabel: "演出场馆",
        modalTimeLabel: "开演时间",
        stageMapHint: "点击下方票档查看对应橘子观演区域",
        stageLabel: "✨ 橘子酸主舞台 STAGE ✨",
        selectTierLabel: "1. 选择票价档位",
        autographPerkDetail: "已解锁 ¥880 至尊福利：每张门票附赠陈乾煜《橘子酸》官方亲笔签名照一份！",
        quantityLabel: "2. 购买张数 (限购4张)",
        buyerNameLabel: "3. 观演人姓名",
        buyerPlaceholder: "请输入您的姓名或昵称",
        defaultGuestName: "橘子甜心观众",
        totalPriceLabel: "合计金额",
        confirmOrderBtn: "确认出票 · 生成纪念电子票",
        myTicketsTitle: "我的《橘子酸》纪念电子票夹",
        emptyTickets: "您还没有购票哦，快去挑选一场橘子派对吧！",
        ticketOrderNo: "电子票编号",
        ticketHolder: "观演人",
        ticketQtyUnit: "张",
        toastBooked: "出票成功！已为您生成专属《橘子酸》纪念电子票！",
        toastSwitchedLang: "已切换为简体中文"
      },
      ru: {
        pageTitle: "Чэнь Цяньюй — Мировой тур «Кислый апельсин» | Билеты",
        navBrand: "Чэнь Цяньюй · Кислый апельсин",
        navSub: "FRESH · SOUR · CITRUS TOUR",
        navDates: "Города тура",
        navIntro: "О концерте",
        navPrices: "Билеты",
        navSetlist: "Сет-лист",
        navMyTickets: "Мои билеты",
        heroBadge: "2026–2027 ОФИЦИАЛЬНЫЕ БИЛЕТЫ",
        heroHighlightBadge: "Билет ¥880 с личным автографом!",
        quickPriceLabel: "Цены:",
        autographShortTag: "Автограф",
        introSectionTitle: "О мировом туре Чэнь Цяньюй «Кислый апельсин»",
        heroArtistTag: "Феномен поп-сцены · Чэнь Цяньюй (Chen Qianyu)",
        heroTitle: "Мировой тур Чэнь Цяньюй «Кислый апельсин»",
        heroDesc: "Сочная цитрусовая вечеринка начинается! 12 городов Китая и России — от Шэньчжэня до ВТБ Арены в Москве. Поём «Любовь как огонь» и «Кислый апельсин» вместе!",
        statCities: "Концертов в туре",
        statPriceFrom: "от",
        statTiers: "Категорий билетов",
        statSongs: "Хитов в программе",
        tierSectionTag: "КАТЕГОРИИ БИЛЕТОВ",
        tierSectionTitle: "Цены и привилегии фанатов",
        tierSectionSub: "Светящийся жезл в подарок ко всем билетам. В тариф ¥880 входит личный автограф Чэнь Цяньюй!",
        autographRibbon: "С автографом!",
        selectThisTier: "Выбрать тариф",
        tourTag: "12 ГОРОДОВ МИРА",
        tourTitle: "Расписание концертов и покупка билетов",
        tourSubtitle: "Выберите город и нажмите «Купить билет», чтобы забронировать места",
        filterAll: "Все (12)",
        filterMainland: "Материковый Китай (9)",
        filterHkMacau: "Гонконг и Макао (2)",
        filterRussia: "Россия (1)",
        bookBtn: "Купить билет",
        hotTag: "В продаже",
        intlTag: "Спецконцерт РФ",
        setlistBadge: "ОФИЦИАЛЬНЫЙ СЕТ-ЛИСТ · 11 ПЕСЕН",
        setlistTitle: "Трек-лист тура «Кислый апельсин»",
        setlistSubtitle: "Нажмите на любую песню, чтобы запустить цитрусовый проигрыватель",
        nowPlayingLabel: "Выбранный трек",
        footerBrand: "Чэнь Цяньюй — Мировой тур «Кислый апельсин»",
        footerNote: "FRESH · SOUR · CITRUS WORLD TOUR 2026–2027 · Официальная билетная касса",
        footerTop: "Наверх",
        modalTitle: "Выбор билетов и зоны",
        modalVenueLabel: "Площадка",
        modalTimeLabel: "Дата и время",
        stageMapHint: "Выберите категорию ниже, чтобы подсветить сектор",
        stageLabel: "✨ ГЛАВНАЯ СЦЕНА SOUR ORANGE ✨",
        selectTierLabel: "1. Выберите категорию билета",
        autographPerkDetail: "Бонус VVIP ¥880: каждый билет включает официальное фото с личным автографом Чэнь Цяньюй!",
        quantityLabel: "2. Количество (макс. 4)",
        buyerNameLabel: "3. Имя зрителя",
        buyerPlaceholder: "Введите ваше имя",
        defaultGuestName: "Фанат Апельсина",
        totalPriceLabel: "Итого к оплате",
        confirmOrderBtn: "Оформить электронный билет",
        myTicketsTitle: "Мои сувенирные электронные билеты",
        emptyTickets: "У вас пока нет билетов. Выберите город тура и присоединяйтесь!",
        ticketOrderNo: "Номер билета",
        ticketHolder: "Зритель",
        ticketQtyUnit: "шт.",
        toastBooked: "Билет оформлен! Ваш электронный билет готов.",
        toastSwitchedLang: "Язык переключён на русский"
      },
      en: {
        pageTitle: "Chen Qianyu 'Sour Orange' World Tour | Official Tickets",
        navBrand: "Chen Qianyu · Sour Orange",
        navSub: "FRESH · SOUR · CITRUS TOUR",
        navDates: "Tour Dates",
        navIntro: "About Tour",
        navPrices: "Ticket Tiers",
        navSetlist: "Setlist",
        navMyTickets: "My Tickets",
        heroBadge: "2026–2027 OFFICIAL BOX OFFICE",
        heroHighlightBadge: "¥880 VVIP Includes Autograph!",
        quickPriceLabel: "Prices:",
        autographShortTag: "Autograph",
        introSectionTitle: "About Chen Qianyu 'Sour Orange' World Tour",
        heroArtistTag: "Viral Pop Icon · Chen Qianyu",
        heroTitle: "Chen Qianyu 'Sour Orange' World Tour",
        heroDesc: "A zesty, retro citrus party across 12 iconic cities! From Shenzhen Bay to Moscow's VTB Arena, sing along to 'Love Like Fire' and 'Sour Orange' live!",
        statCities: "Global Tour Stops",
        statPriceFrom: "+",
        statTiers: "Sweet Ticket Tiers",
        statSongs: "Hit Songs Live",
        tierSectionTag: "CITRUS TICKET TIERS",
        tierSectionTitle: "Ticket Pricing & Exclusive Perks",
        tierSectionSub: "All tiers include a limited citrus lightstick. ¥880 VVIP includes an official hand-signed autograph by Chen Qianyu!",
        autographRibbon: "Autograph Included",
        selectThisTier: "Select Tier",
        tourTag: "12 STOPS WORLDWIDE",
        tourTitle: "Tour Schedule & Quick Ticket Booking",
        tourSubtitle: "Pick your city stop and click 'Book Tickets' to reserve your citrus zone",
        filterAll: "All Stops (12)",
        filterMainland: "Mainland China (9)",
        filterHkMacau: "HK & Macau (2)",
        filterRussia: "Russia (1)",
        bookBtn: "Book Tickets",
        hotTag: "On Sale",
        intlTag: "Russia Special",
        setlistBadge: "OFFICIAL SETLIST · 11 HITS",
        setlistTitle: "'Sour Orange' Official Tour Setlist",
        setlistSubtitle: "Tap any track to spin the citrus vinyl visualizer",
        nowPlayingLabel: "Selected Track",
        footerBrand: "Chen Qianyu 'Sour Orange' World Tour Ticketing",
        footerNote: "FRESH · SOUR · CITRUS WORLD TOUR 2026–2027 · Official Interactive Box Office",
        footerTop: "Back to Top",
        modalTitle: "Select Zone & Tickets",
        modalVenueLabel: "Venue",
        modalTimeLabel: "Showtime",
        stageMapHint: "Select a ticket tier below to highlight your seating zone",
        stageLabel: "✨ SOUR ORANGE MAIN STAGE ✨",
        selectTierLabel: "1. Choose Ticket Tier",
        autographPerkDetail: "¥880 VVIP Perk Unlocked: Each ticket includes an official hand-signed photo by Chen Qianyu!",
        quantityLabel: "2. Quantity (Max 4)",
        buyerNameLabel: "3. Attendee Name",
        buyerPlaceholder: "Enter your name",
        defaultGuestName: "Citrus VIP Guest",
        totalPriceLabel: "Total Amount",
        confirmOrderBtn: "Confirm & Issue E-Ticket",
        myTicketsTitle: "My 'Sour Orange' Souvenir E-Tickets",
        emptyTickets: "No tickets booked yet. Pick a city stop to join the citrus party!",
        ticketOrderNo: "E-Ticket ID",
        ticketHolder: "Guest",
        ticketQtyUnit: "ticket(s)",
        toastBooked: "Booked! Your 'Sour Orange' souvenir e-ticket is ready!",
        toastSwitchedLang: "Switched to English"
      },
      ko: {
        pageTitle: "천첸위(Chen Qianyu) <새콤한 오렌지> 월드 투어 | 공식 예매",
        navBrand: "천첸위 · 새콤한 오렌지",
        navSub: "FRESH · SOUR · CITRUS TOUR",
        navDates: "투어 일정",
        navIntro: "공연 소개",
        navPrices: "티켓 등급",
        navSetlist: "공식 세트리스트",
        navMyTickets: "내 티켓",
        heroBadge: "2026–2027 공식 티켓 예매처",
        heroHighlightBadge: "¥880 VVIP 친필 사인 증정!",
        quickPriceLabel: "티켓 가격:",
        autographShortTag: "친필 사인",
        introSectionTitle: "천첸위 <새콤한 오렌지> 월드 투어 소개",
        heroArtistTag: "화제의 팝 아이콘 · 천첸위 (Chen Qianyu)",
        heroTitle: "천첸위 <새콤한 오렌지> 월드 투어 콘서트",
        heroDesc: "상큼달콤한 레트로 오렌지 파티 개막! 선전부터 모스크바 VTB 아레나까지 전 세계 12개 도시에서 <불같은 사랑>과 <새콤한 오렌지>를 함께 떼창해요!",
        statCities: "글로벌 투어 도시",
        statPriceFrom: "부터",
        statTiers: "5가지 티켓 등급",
        statSongs: "히트곡 라이브",
        tierSectionTag: "CITRUS TICKET TIERS",
        tierSectionTitle: "티켓 가격 및 특별 혜택",
        tierSectionSub: "전 좌석 한정판 오렌지 응원봉 증정! ¥880 등급 구매 시 천첸위 공식 친필 사인이 포함됩니다!",
        autographRibbon: "친필 사인 포함",
        selectThisTier: "등급 선택",
        tourTag: "12 STOPS WORLDWIDE",
        tourTitle: "투어 일정 및 빠른 티켓 예매",
        tourSubtitle: "원하는 도시를 선택하고 '좌석 선택 및 예매'를 눌러주세요",
        filterAll: "전체 (12)",
        filterMainland: "중국 본토 (9)",
        filterHkMacau: "홍콩 · 마카오 (2)",
        filterRussia: "러시아 (1)",
        bookBtn: "좌석 선택 및 예매",
        hotTag: "예매 중",
        intlTag: "러시아 스페셜",
        setlistBadge: "OFFICIAL SETLIST · 11 HITS",
        setlistTitle: "<새콤한 오렌지> 투어 공식 세트리스트",
        setlistSubtitle: "곡을 클릭하면 오렌지 바이닐 플레이어가 회전합니다",
        nowPlayingLabel: "선택된 트랙",
        footerBrand: "천첸위 <새콤한 오렌지> 월드 투어 공식 예매처",
        footerNote: "FRESH · SOUR · CITRUS WORLD TOUR 2026–2027 · 공식 인터랙티브 예매",
        footerTop: "맨 위로",
        modalTitle: "좌석 구역 및 티켓 선택",
        modalVenueLabel: "공연장",
        modalTimeLabel: "공연 일시",
        stageMapHint: "아래 티켓 등급을 선택하면 해당 관람 구역이 표시됩니다",
        stageLabel: "✨ 새콤한 오렌지 메인 스테이지 ✨",
        selectTierLabel: "1. 티켓 가격 등급 선택",
        autographPerkDetail: "¥880 VVIP 특전 적용: 티켓 1매당 천첸위 <새콤한 오렌지> 공식 친필 사인 포토가 증정됩니다!",
        quantityLabel: "2. 예매 매수 (최대 4매)",
        buyerNameLabel: "3. 관람객 성함",
        buyerPlaceholder: "성함 또는 닉네임을 입력하세요",
        defaultGuestName: "오렌지 VIP 관객",
        totalPriceLabel: "총 결제 금액",
        confirmOrderBtn: "예매 확정 · 기념 모바일 티켓 발급",
        myTicketsTitle: "나의 <새콤한 오렌지> 기념 모바일 티켓",
        emptyTickets: "아직 예매한 티켓이 없습니다. 투어 도시를 선택해 예매해 보세요!",
        ticketOrderNo: "티켓 번호",
        ticketHolder: "관람객",
        ticketQtyUnit: "매",
        toastBooked: "예매 완료! 나만의 <새콤한 오렌지> 모바일 티켓이 발급되었습니다!",
        toastSwitchedLang: "한국어로 변경되었습니다"
      }
    };

    // ==========================================
    // 2. TICKET TIERS DATA (99 / 180 / 380 / 580 / 880)
    // ==========================================
    const TICKET_TIERS = [
      {
        price: 99,
        autograph: false,
        color: "bg-amber-50 border-amber-300",
        badgeBg: "bg-amber-200 text-amber-950",
        name: { zh: "橘皮清新看台", ru: "Сектор «Цедра»", en: "Fresh Peel Stand", ko: "오렌지 필 스탠드" },
        perk: { zh: "含限定橘子荧光棒", ru: "Светящийся жезл в подарок", en: "Includes Citrus Lightstick", ko: "오렌지 응원봉 증정" }
      },
      {
        price: 180,
        autograph: false,
        color: "bg-orange-50 border-orange-300",
        badgeBg: "bg-orange-200 text-orange-950",
        name: { zh: "橘肉甜心看台", ru: "Сектор «Мякоть»", en: "Sweet Pulp Stand", ko: "스위트 펄프 스탠드" },
        perk: { zh: "含荧光棒 + 橘子贴纸包", ru: "Жезл + набор стикеров", en: "Lightstick + Sticker Pack", ko: "응원봉 + 오렌지 스티커팩" }
      },
      {
        price: 380,
        autograph: false,
        color: "bg-orange-100/80 border-citrus-tangerine",
        badgeBg: "bg-citrus-tangerine text-white",
        name: { zh: "爆汁派对内场", ru: "Танцпол «Сочный взрыв»", en: "Juicy Burst Floor", ko: "주이시 버스트 플로어" },
        perk: { zh: "内场近距离 + 限定徽章", ru: "Фан-зона + значок тура", en: "Floor Access + Tour Pin", ko: "플로어 구역 + 투어 배지" }
      },
      {
        price: 580,
        autograph: false,
        color: "bg-gradient-to-b from-orange-100 to-amber-100 border-citrus-orange",
        badgeBg: "bg-citrus-orange text-white",
        name: { zh: "鲜榨VIP前排区", ru: "VIP-зона «Фреш»", en: "Fresh Squeezed VIP", ko: "프레시 스퀴즈 VIP" },
        perk: { zh: "VIP前排 + 纪念挂绳礼包", ru: "VIP-места + бейдж фана", en: "VIP Front Zone + Lanyard Kit", ko: "VIP 앞구역 + 랜야드 키트" }
      },
      {
        price: 880,
        autograph: true,
        color: "bg-gradient-to-br from-[#FFE4B5] via-[#FFD08A] to-[#FFB85C] border-citrus-leaf ring-2 ring-citrus-orange/40",
        badgeBg: "bg-citrus-leaf text-white",
        name: { zh: "橘子酸至尊亲签席", ru: "VVIP «Кислый апельсин»", en: "Sour Orange VVIP", ko: "새콤한 오렌지 VVIP" },
        perk: { zh: "✨ 含陈乾煜官方亲笔签名照！", ru: "✨ Личный автограф Чэнь Цяньюй!", en: "✨ Official Hand-Signed Photo!", ko: "✨ 천첸위 공식 친필 사인 포함!" }
      }
    ];

    // ==========================================
    // 3. 12 TOUR STOPS WITH REAL VENUES & DATES
    // ==========================================
    const TOUR_STOPS = [
      {
        id: "shenzhen",
        region: "mainland",
        date: "2026-12-12",
        time: "19:30",
        city: { zh: "深圳站", ru: "Шэньчжэнь", en: "Shenzhen", ko: "선전 (Shenzhen)" },
        venue: {
          zh: "深圳湾体育中心“春茧”体育馆",
          ru: "Спортивный центр залива Шэньчжэнь (Spring Cocoon Arena)",
          en: "Shenzhen Bay Sports Center Gymnasium",
          ko: "선전 베이 스포츠 센터 체육관"
        },
        special: false
      },
      {
        id: "zhongxiang",
        region: "mainland",
        date: "2026-12-19",
        time: "19:30",
        city: { zh: "钟祥站", ru: "Чжунсян", en: "Zhongxiang", ko: "중샹 (Zhongxiang)" },
        venue: {
          zh: "钟祥市体育中心体育馆",
          ru: "Спортивный центр города Чжунсян",
          en: "Zhongxiang Sports Center Gymnasium",
          ko: "중샹시 스포츠 센터 체육관"
        },
        special: false
      },
      {
        id: "chengdu",
        region: "mainland",
        date: "2026-12-26",
        time: "19:30",
        city: { zh: "成都站", ru: "Чэнду", en: "Chengdu", ko: "청두 (Chengdu)" },
        venue: {
          zh: "成都东安湖体育公园多功能体育馆",
          ru: "Многофункциональная арена спортпарка Дунъаньху, Чэнду",
          en: "Dong'an Lake Sports Park Gymnasium",
          ko: "청두 둥안후 스포츠 파크 다목적 체육관"
        },
        special: false
      },
      {
        id: "russia",
        region: "russia",
        date: "2027-01-09",
        time: "20:00",
        city: { zh: "俄罗斯·莫斯科站", ru: "Россия · Москва", en: "Moscow, Russia", ko: "러시아 · 모스크바" },
        venue: {
          zh: "莫斯科 ВТБ Арена (VTB Arena 综合体育馆)",
          ru: "ВТБ Арена — Центральный стадион «Динамо» (Москва)",
          en: "VTB Arena (Moscow)",
          ko: "모스크바 VTB 아레나 (VTB Arena)"
        },
        special: true
      },
      {
        id: "guiyang",
        region: "mainland",
        date: "2027-01-16",
        time: "19:30",
        city: { zh: "贵阳站", ru: "Гуйян", en: "Guiyang", ko: "구이양 (Guiyang)" },
        venue: {
          zh: "贵阳国际会议展览中心一号馆",
          ru: "Международный выставочный центр Гуйяна, Павильон 1",
          en: "Guiyang International Convention & Exhibition Center Hall 1",
          ko: "구이양 국제 컨벤션 전시센터 1호관"
        },
        special: false
      },
      {
        id: "wuxi",
        region: "mainland",
        date: "2027-01-23",
        time: "19:30",
        city: { zh: "无锡站", ru: "Уси", en: "Wuxi", ko: "우시 (Wuxi)" },
        venue: {
          zh: "无锡体育中心体育馆",
          ru: "Спортивный центр города Уси",
          en: "Wuxi Sports Center Gymnasium",
          ko: "우시 스포츠 센터 체육관"
        },
        special: false
      },
      {
        id: "beijing",
        region: "mainland",
        date: "2027-01-30",
        time: "19:30",
        city: { zh: "北京站", ru: "Пекин", en: "Beijing", ko: "베이징 (Beijing)" },
        venue: {
          zh: "华熙LIVE·五棵松·场馆",
          ru: "Арена Хуаси LIVE Укэсун (Wukesong Arena), Пекин",
          en: "Huaxi LIVE Wukesong Arena",
          ko: "화시 LIVE 우커쑹 아레나"
        },
        special: false
      },
      {
        id: "nanjing",
        region: "mainland",
        date: "2027-02-14",
        time: "19:30",
        city: { zh: "南京站", ru: "Нанкин", en: "Nanjing", ko: "난징 (Nanjing)" },
        venue: {
          zh: "南京奥体中心体育馆",
          ru: "Спортивный комплекс Нанкинского олимпийского центра",
          en: "Nanjing Olympic Sports Center Gymnasium",
          ko: "난징 올림픽 스포츠 센터 체육관"
        },
        special: false
      },
      {
        id: "shanghai",
        region: "mainland",
        date: "2027-02-20",
        time: "19:30",
        city: { zh: "上海站", ru: "Шанхай", en: "Shanghai", ko: "상하이 (Shanghai)" },
        venue: {
          zh: "梅赛德斯-奔驰文化中心",
          ru: "Мерседес-Бенц Арена (Mercedes-Benz Arena), Шанхай",
          en: "Mercedes-Benz Arena",
          ko: "메르세데스-벤츠 아레나"
        },
        special: false
      },
      {
        id: "guangzhou",
        region: "mainland",
        date: "2027-02-27",
        time: "19:30",
        city: { zh: "广州站", ru: "Гуанчжоу", en: "Guangzhou", ko: "광저우 (Guangzhou)" },
        venue: {
          zh: "宝能广州国际体育演艺中心",
          ru: "Международная спортивная арена Баонэн, Гуанчжоу",
          en: "Baoneng Guangzhou Arena",
          ko: "바오넝 광저우 국제 스포츠 공연 센터"
        },
        special: false
      },
      {
        id: "hongkong",
        region: "hkmacau",
        date: "2027-03-06",
        time: "20:00",
        city: { zh: "香港站", ru: "Гонконг", en: "Hong Kong", ko: "홍콩 (Hong Kong)" },
        venue: {
          zh: "亚洲国际博览馆 Arena",
          ru: "АзияУорлд-Арена (AsiaWorld-Arena), Гонконг",
          en: "AsiaWorld-Arena",
          ko: "아시아월드 아레나 (AsiaWorld-Arena)"
        },
        special: false
      },
      {
        id: "macau",
        region: "hkmacau",
        date: "2027-03-13",
        time: "20:00",
        city: { zh: "澳门站", ru: "Макао", en: "Macau", ko: "마카오 (Macau)" },
        venue: {
          zh: "银河综艺馆",
          ru: "Гэлакси Арена (Galaxy Arena), Макао",
          en: "Galaxy Arena",
          ko: "갤럭시 아레나 (Galaxy Arena)"
        },
        special: false
      }
    ];

    // ==========================================
    // 4. OFFICIAL 11-SONG SETLIST IN 4 LANGUAGES
    // ==========================================
    const SETLIST_SONGS = [
      {
        no: "01",
        duration: "03:42",
        title: { zh: "谁能给我爱", ru: "Кто подарит мне любовь", en: "Who Can Give Me Love", ko: "누가 나에게 사랑을 줄 수 있을까" }
      },
      {
        no: "02",
        duration: "03:55",
        title: { zh: "恨如冰", ru: "Ненависть как лёд", en: "Hate Like Ice", ko: "얼음 같은 증오" }
      },
      {
        no: "03",
        duration: "04:08",
        title: { zh: "爱如火", ru: "Любовь как огонь", en: "Love Like Fire", ko: "불같은 사랑" }
      },
      {
        no: "04",
        duration: "03:36",
        title: { zh: "三万孤单", ru: "Тридцать тысяч одиночеств", en: "Thirty Thousand Solitudes", ko: "삼만 번의 외로움" }
      },
      {
        no: "05",
        duration: "03:28",
        title: { zh: "橘子酸", ru: "Кислый апельсин", en: "Sour Orange", ko: "새콤한 오렌지" },
        isTitleTrack: true
      },
      {
        no: "06",
        duration: "03:51",
        title: { zh: "坚强笨女人", ru: "Сильная глупая женщина", en: "Strong Silly Woman", ko: "씩씩한 바보 여자" }
      },
      {
        no: "07",
        duration: "03:19",
        title: { zh: "退如票", ru: "Возврат как билет", en: "Refund Like Tickets", ko: "환불 같은 티켓" }
      },
      {
        no: "08",
        duration: "04:15",
        title: { zh: "辛劳一生的爸妈", ru: "Трудолюбивые родители", en: "Hardworking Parents All Their Lives", ko: "평생 고생하신 부모님" }
      },
      {
        no: "09",
        duration: "03:47",
        title: { zh: "苹果香", ru: "Аромат яблок", en: "Apple Fragrance", ko: "사과 향기" }
      },
      {
        no: "10",
        duration: "03:33",
        title: { zh: "窗台上的猫", ru: "Кот на подоконнике", en: "Cat on the Windowsill", ko: "창틀 위의 고양이" }
      },
      {
        no: "11",
        duration: "04:02",
        title: { zh: "伤心剖半", ru: "Разбитое пополам сердце", en: "Heartbreak Cut in Half", ko: "반으로 갈라진 슬픔" }
      }
    ];

    // ==========================================
    // 5. APPLICATION STATE
    // ==========================================
    let currentLang = 'zh';
    let currentRegionFilter = 'all';
    let selectedStopId = 'shenzhen';
    let selectedTierPrice = 880;
    let selectedQty = 1;
    let activeSongIndex = 4; // Default highlight: "橘子酸"
    let purchasedTickets = [];

    // ==========================================
    // 6. FULL-PAGE LANGUAGE SWITCHER
    // ==========================================
    function setLanguage(lang, showNotification = true) {
      currentLang = lang;
      const dict = I18N[lang];
      document.title = dict.pageTitle;
      document.documentElement.lang = lang;

      // Update active language pill styles
      document.querySelectorAll('.lang-btn').forEach(btn => {
        btn.classList.remove('bg-citrus-orange', 'text-white');
        btn.classList.add('text-amber-900', 'hover:bg-citrus-soft');
      });
      const activeBtn = document.getElementById(`lang-${lang}`);
      if (activeBtn) {
        activeBtn.classList.add('bg-citrus-orange', 'text-white');
        activeBtn.classList.remove('text-amber-900', 'hover:bg-citrus-soft');
      }

      // Translate all static [data-i18n] nodes
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (dict[key]) {
          el.textContent = dict[key];
        }
      });

      // Update input placeholders
      const buyerInput = document.getElementById('buyerNameInput');
      if (buyerInput) {
        buyerInput.placeholder = dict.buyerPlaceholder;
      }

      // Re-render dynamic components in the newly chosen language
      renderTicketTiers();
      renderTourStops();
      renderSetlist();
      updateBookingModalContent();
      renderMyTicketsList();

      if (showNotification) {
        showToast(dict.toastSwitchedLang);
      }
    }

    // ==========================================
    // 7. RENDER TICKET TIERS
    // ==========================================
    function renderTicketTiers() {
      const container = document.getElementById('tierCardsContainer');
      const dict = I18N[currentLang];

      container.innerHTML = TICKET_TIERS.map(tier => {
        return `
          <div class="relative rounded-3xl p-5 border-2 ${tier.color} shadow-sm hover:shadow-citrus transition-all flex flex-col justify-between group">
            ${tier.autograph ? `
              <div class="absolute -top-3 right-3 bg-citrus-orange text-white text-[11px] font-black px-3 py-1 rounded-full border-2 border-white shadow-md flex items-center gap-1 animate-bounce">
                <span>✍️</span>
                <span>${dict.autographRibbon}</span>
              </div>
            ` : ''}
            <div class="space-y-2.5">
              <span class="inline-block text-xs font-black px-3 py-1 rounded-full ${tier.badgeBg}">
                ${tier.name[currentLang]}
              </span>
              <div class="text-3xl sm:text-4xl font-black text-amber-950 tracking-tight">
                ¥${tier.price}
              </div>
              <p class="text-xs sm:text-sm font-extrabold ${tier.autograph ? 'text-citrus-deep' : 'text-amber-900/80'} leading-snug">
                ${tier.perk[currentLang]}
              </p>
            </div>
            <button onclick="openBookingModal('shenzhen', ${tier.price})" class="mt-5 w-full py-2.5 rounded-2xl bg-white hover:bg-citrus-orange text-amber-950 hover:text-white font-black text-xs sm:text-sm border-2 border-citrus-orange transition-colors">
              ${dict.selectThisTier}
            </button>
          </div>
        `;
      }).join('');
    }

    // ==========================================
    // 8. RENDER 12 TOUR STOPS
    // ==========================================
    function filterRegion(region) {
      currentRegionFilter = region;
      document.querySelectorAll('.region-btn').forEach(btn => {
        btn.classList.remove('bg-citrus-orange', 'text-white');
        btn.classList.add('text-amber-900', 'hover:bg-citrus-soft');
      });
      const activeFilter = document.getElementById(`filter-${region}`);
      if (activeFilter) {
        activeFilter.classList.add('bg-citrus-orange', 'text-white');
        activeFilter.classList.remove('text-amber-900', 'hover:bg-citrus-soft');
      }
      renderTourStops();
    }

    function renderTourStops() {
      const grid = document.getElementById('stopsGrid');
      const dict = I18N[currentLang];

      const filtered = currentRegionFilter === 'all'
        ? TOUR_STOPS
        : TOUR_STOPS.filter(s => s.region === currentRegionFilter);

      grid.innerHTML = filtered.map(stop => {
        const isRussia = stop.region === 'russia';
        return `
          <div class="bg-white rounded-[2rem] p-5 sm:p-6 border-2 ${isRussia ? 'border-citrus-orange ring-2 ring-citrus-orange/20' : 'border-citrus-light'} hover:border-citrus-orange shadow-sm hover:shadow-citrus transition-all flex flex-col justify-between gap-4 group">
            <div class="space-y-3">
              <!-- Top Row: Date Pill + Status -->
              <div class="flex items-center justify-between gap-2">
                <span class="inline-flex items-center gap-1.5 bg-citrus-soft text-citrus-deep font-black text-xs px-3 py-1 rounded-full">
                  <span>📅</span>
                  <span>${stop.date} · ${stop.time}</span>
                </span>
                <span class="text-[11px] font-black px-2.5 py-0.5 rounded-full ${isRussia ? 'bg-citrus-orange text-white' : 'bg-citrus-leaf/15 text-citrus-leaf'}">
                  ${isRussia ? dict.intlTag : dict.hotTag}
                </span>
              </div>

              <!-- City Title -->
              <div class="flex items-center gap-2">
                <span class="text-2xl">${isRussia ? '🇷🇺' : '🍊'}</span>
                <h3 class="text-xl sm:text-2xl font-black text-amber-950 group-hover:text-citrus-orange transition-colors">
                  ${stop.city[currentLang]}
                </h3>
              </div>

              <!-- Real Venue Name -->
              <div class="bg-citrus-cream rounded-2xl p-3 border border-citrus-light/80 flex items-start gap-2">
                <span class="text-citrus-leaf mt-0.5">📍</span>
                <span class="text-xs sm:text-sm font-bold text-amber-950/90 leading-snug">
                  ${stop.venue[currentLang]}
                </span>
              </div>
            </div>

            <!-- Bottom Price & Action Button -->
            <div class="pt-2 flex items-center justify-between gap-3 border-t border-dashed border-citrus-light">
              <div>
                <span class="text-xs font-extrabold text-amber-900/60">¥99 - ¥880</span>
                <div class="text-[11px] font-black text-citrus-leaf">✍️ ¥880 ${dict.autographRibbon}</div>
              </div>
              <button onclick="openBookingModal('${stop.id}', 880)" class="px-4 py-2.5 rounded-full bg-gradient-to-r from-citrus-orange to-citrus-tangerine hover:from-citrus-deep hover:to-citrus-orange text-white font-black text-xs sm:text-sm shadow-sm transition-all transform group-hover:scale-105">
                ${dict.bookBtn}
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    // ==========================================
    // 9. RENDER OFFICIAL 11-SONG SETLIST
    // ==========================================
    function selectSong(index) {
      activeSongIndex = index;
      renderSetlist();
    }

    function renderSetlist() {
      const grid = document.getElementById('setlistGrid');
      const nowPlayingEl = document.getElementById('nowPlayingSong');
      if (nowPlayingEl && SETLIST_SONGS[activeSongIndex]) {
        nowPlayingEl.textContent = SETLIST_SONGS[activeSongIndex].title[currentLang];
      }

      grid.innerHTML = SETLIST_SONGS.map((song, idx) => {
        const isActive = idx === activeSongIndex;
        return `
          <button onclick="selectSong(${idx})" class="text-left rounded-2xl p-3.5 border-2 transition-all flex items-center justify-between gap-3 ${
            isActive 
              ? 'bg-gradient-to-r from-citrus-orange to-citrus-tangerine text-white border-citrus-leaf shadow-md scale-[1.01]' 
              : 'bg-white hover:bg-citrus-soft text-amber-950 border-citrus-light'
          }">
            <div class="flex items-center gap-3 min-w-0">
              <span class="w-8 h-8 rounded-xl flex items-center justify-center font-black text-xs shrink-0 ${
                isActive ? 'bg-white text-citrus-orange' : 'bg-citrus-soft text-citrus-deep'
              }">
                ${song.no}
              </span>
              <div class="truncate">
                <div class="font-black text-sm sm:text-base truncate">
                  ${song.title[currentLang]}
                </div>
                <div class="text-[11px] font-bold ${isActive ? 'text-amber-100' : 'text-amber-900/60'}">
                  ${song.duration} ${song.isTitleTrack ? '· 🍊 Title Track' : ''}
                </div>
              </div>
            </div>

            <!-- Equalizer or Play Icon -->
            <div class="shrink-0 flex items-end gap-1 h-6 px-1">
              ${isActive ? `
                <span class="w-1 bg-white rounded-full eq-bar-1"></span>
                <span class="w-1 bg-white rounded-full eq-bar-2"></span>
                <span class="w-1 bg-white rounded-full eq-bar-3"></span>
              ` : `
                <span class="text-citrus-orange text-sm font-black">▶</span>
              `}
            </div>
          </button>
        `;
      }).join('');
    }

    // ==========================================
    // 10. BOOKING MODAL & E-TICKET GENERATION
    // ==========================================
    function openBookingModal(stopId, defaultPrice = 880) {
      selectedStopId = stopId;
      selectedTierPrice = defaultPrice;
      selectedQty = 1;

      const buyerInput = document.getElementById('buyerNameInput');
      if (buyerInput && !buyerInput.value.trim()) {
        buyerInput.value = '';
      }

      updateBookingModalContent();
      const modal = document.getElementById('bookingModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeBookingModal() {
      const modal = document.getElementById('bookingModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function selectModalTier(price) {
      selectedTierPrice = price;
      updateBookingModalContent();
    }

    function changeQty(delta) {
      selectedQty = Math.min(4, Math.max(1, selectedQty + delta));
      updateBookingModalContent();
    }

    function updateBookingModalContent() {
      const stop = TOUR_STOPS.find(s => s.id === selectedStopId) || TOUR_STOPS[0];
      const dict = I18N[currentLang];

      document.getElementById('modalStopSubtitle').textContent = `${stop.city[currentLang]} · ${stop.date}`;
      document.getElementById('modalVenueName').textContent = stop.venue[currentLang];
      document.getElementById('modalShowDate').textContent = `${stop.date} ${stop.time}`;
      document.getElementById('ticketQtyDisplay').textContent = selectedQty;
      document.getElementById('modalTotalPrice').textContent = selectedTierPrice * selectedQty;

      // Update mini stage zone highlights
      [880, 580, 380, 180, 99].forEach(p => {
        const z = document.getElementById(`zone-${p}`);
        if (!z) return;
        if (p === selectedTierPrice) {
          z.className = "py-2 rounded-xl border-2 border-citrus-leaf bg-citrus-orange text-white shadow-sm scale-105 transition-all";
        } else {
          z.className = "py-2 rounded-xl border-2 border-citrus-light bg-citrus-cream text-amber-900/70 transition-all";
        }
      });

      // Render modal tier radio buttons
      const optionsContainer = document.getElementById('modalTierOptions');
      optionsContainer.innerHTML = TICKET_TIERS.map(tier => {
        const isSelected = tier.price === selectedTierPrice;
        return `
          <button type="button" onclick="selectModalTier(${tier.price})" class="text-left p-3 rounded-2xl border-2 transition-all flex items-center justify-between gap-2 ${
            isSelected 
              ? 'bg-orange-100 border-citrus-orange ring-2 ring-citrus-orange/30' 
              : 'bg-white border-citrus-light hover:border-citrus-tangerine'
          }">
            <div>
              <div class="font-black text-sm text-amber-950">
                ¥${tier.price} · ${tier.name[currentLang]}
              </div>
              <div class="text-[11px] font-bold ${tier.autograph ? 'text-citrus-deep' : 'text-amber-900/70'}">
                ${tier.perk[currentLang]}
              </div>
            </div>
            <div class="w-5 h-5 rounded-full border-2 flex items-center justify-center shrink-0 ${
              isSelected ? 'border-citrus-orange bg-citrus-orange text-white' : 'border-amber-300'
            }">
              ${isSelected ? '✓' : ''}
            </div>
          </button>
        `;
      }).join('');

      // Show or hide autograph highlight banner
      const autoBanner = document.getElementById('autographBanner');
      if (selectedTierPrice === 880) {
        autoBanner.classList.remove('hidden');
        autoBanner.classList.add('flex');
      } else {
        autoBanner.classList.add('hidden');
        autoBanner.classList.remove('flex');
      }
    }

    function confirmPurchase() {
      const dict = I18N[currentLang];
      const buyerInput = document.getElementById('buyerNameInput');
      const buyerName = (buyerInput && buyerInput.value.trim()) ? buyerInput.value.trim() : dict.defaultGuestName;
      const orderNo = 'SO-' + Math.floor(100000 + Math.random() * 900000);

      purchasedTickets.unshift({
        orderNo,
        stopId: selectedStopId,
        price: selectedTierPrice,
        qty: selectedQty,
        buyerName,
        hasAutograph: selectedTierPrice === 880
      });

      document.getElementById('ticketBadgeCount').textContent = purchasedTickets.length;
      closeBookingModal();
      showToast(dict.toastBooked);
      openMyTicketsModal();
    }

    // ==========================================
    // 11. MY TICKETS / SOUVENIR E-TICKETS MODAL
    // ==========================================
    function openMyTicketsModal() {
      renderMyTicketsList();
      const modal = document.getElementById('myTicketsModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeMyTicketsModal() {
      const modal = document.getElementById('myTicketsModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function renderMyTicketsList() {
      const listEl = document.getElementById('myTicketsList');
      const dict = I18N[currentLang];

      if (purchasedTickets.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-12 space-y-3">
            <div class="text-5xl">🍊</div>
            <p class="font-extrabold text-amber-900/80">${dict.emptyTickets}</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = purchasedTickets.map(ticket => {
        const stop = TOUR_STOPS.find(s => s.id === ticket.stopId) || TOUR_STOPS[0];
        const tier = TICKET_TIERS.find(t => t.price === ticket.price) || TICKET_TIERS[0];

        return `
          <div class="ticket-cutout bg-gradient-to-r from-[#FFF5E4] to-[#FFE4BD] rounded-3xl p-5 border-2 border-citrus-orange shadow-md space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2 border-b-2 border-dashed border-citrus-tangerine pb-3">
              <div>
                <span class="text-[11px] font-black text-citrus-leaf uppercase tracking-wider">${dict.heroTitle}</span>
                <h4 class="text-lg sm:text-xl font-black text-amber-950">${stop.city[currentLang]} · ${stop.date}</h4>
                <p class="text-xs font-bold text-amber-900/80">📍 ${stop.venue[currentLang]}</p>
              </div>
              <div class="text-right">
                <div class="text-2xl font-black text-citrus-orange">¥${ticket.price * ticket.qty}</div>
                <div class="text-xs font-extrabold text-amber-950">${tier.name[currentLang]} × ${ticket.qty} ${dict.ticketQtyUnit}</div>
              </div>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
              <div class="space-y-1 text-xs font-bold text-amber-950">
                <div><span class="text-amber-900/60">${dict.ticketHolder}:</span> ${ticket.buyerName}</div>
                <div><span class="text-amber-900/60">${dict.ticketOrderNo}:</span> <span class="font-mono font-black text-citrus-deep">${ticket.orderNo}</span></div>
              </div>

              ${ticket.hasAutograph ? `
                <span class="inline-flex items-center gap-1.5 bg-citrus-leaf text-white text-xs font-black px-3.5 py-1.5 rounded-full shadow-sm">
                  <span>✍️</span>
                  <span>${dict.autographRibbon}</span>
                </span>
              ` : `
                <span class="inline-flex items-center gap-1 bg-white text-citrus-deep text-xs font-extrabold px-3 py-1 rounded-full border border-citrus-tangerine">
                  <span>🍊</span>
                  <span>FRESH · SOUR · CITRUS</span>
                </span>
              `}
            </div>
          </div>
        `;
      }).join('');
    }

    // ==========================================
    // 12. TOAST HELPER & INITIALIZATION
    // ==========================================
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      const text = document.getElementById('toastMessage');
      text.textContent = msg;
      box.classList.remove('opacity-0', 'translate-y-4');
      box.classList.add('opacity-100', 'translate-y-0');

      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('opacity-0', 'translate-y-4');
        box.classList.remove('opacity-100', 'translate-y-0');
      }, 2800);
    }

    window.addEventListener('DOMContentLoaded', () => {
      setLanguage('zh', false);
    });
  </script>
</body>
</html>
