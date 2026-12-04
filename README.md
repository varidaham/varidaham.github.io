html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TIMMY | Game QA Tester, Moderator & Beginner Dev</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600;700&family=Outfit:wght@600;700;800;900&display=swap" rel="stylesheet" />

  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>

  <!-- Firebase SDK (Compat CDN for single-file HTML) -->
  <script src="https://www.gstatic.com/firebasejs/13.4.0/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/13.4.0/firebase-auth-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/13.4.0/firebase-firestore-compat.js"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Inter"', 'sans-serif'],
            display: ['"Outfit"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            obsidian: {
              950: '#05070a',
              900: '#0a0e16',
              850: '#0f1521',
              800: '#161e2e',
              700: '#222d42',
            },
            slime: {
              400: '#4ade80',
              500: '#22c55e',
              neon: '#39ff7a',
            }
          }
        }
      }
    }
  </script>

  <style>
    body { background-color: #05070a; overflow-x: hidden; }
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: #05070a; }
    ::-webkit-scrollbar-thumb { background: linear-gradient(180deg, #22c55e, #06b6d4); border-radius: 999px; }

    .bg-cyber-grid {
      background-image:
        linear-gradient(to right, rgba(57, 255, 122, 0.04) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(6, 182, 212, 0.04) 1px, transparent 1px);
      background-size: 48px 48px;
    }

    .pro-card {
      position: relative;
      background: rgba(13, 18, 29, 0.82);
      border: 1px solid rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(14px);
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.3s ease, box-shadow 0.3s ease;
      transform-style: preserve-3d;
      overflow: hidden;
    }
    .pro-card::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(460px circle at var(--mouse-x, 50%) var(--mouse-y, 50%), rgba(57, 255, 122, 0.14), transparent 45%);
      opacity: 0;
      transition: opacity 0.3s ease;
      pointer-events: none;
      z-index: 1;
    }
    .pro-card:hover::before { opacity: 1; }
    .pro-card:hover {
      border-color: rgba(57, 255, 122, 0.45);
      box-shadow: 0 20px 45px -15px rgba(0, 0, 0, 0.75), 0 0 28px -8px rgba(57, 255, 122, 0.22);
    }

    .btn-shine { position: relative; overflow: hidden; }
    .btn-shine::after {
      content: "";
      position: absolute;
      top: -50%; left: -75%; width: 50%; height: 200%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
      transform: rotate(25deg);
      transition: left 0.6s ease;
    }
    .btn-shine:hover::after { left: 130%; }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-10px) rotate(1deg); }
    }
    .animate-float { animation: floatSlow 5.5s ease-in-out infinite; }

    @keyframes pulseRing {
      0%, 100% { transform: scale(0.95); opacity: 0.65; }
      50% { transform: scale(1.06); opacity: 0.3; }
    }
    .animate-pulse-ring { animation: pulseRing 4s ease-in-out infinite; }

    @keyframes eqBar { 0%, 100% { height: 4px; } 50% { height: 14px; } }
    .eq-active .eq-bar-1 { animation: eqBar 0.7s ease-in-out infinite; }
    .eq-active .eq-bar-2 { animation: eqBar 0.55s ease-in-out 0.15s infinite; }
    .eq-active .eq-bar-3 { animation: eqBar 0.8s ease-in-out 0.3s infinite; }

    .reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.65s ease, transform 0.65s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }

    .caret-blink { animation: blink 0.9s step-end infinite; }
    @keyframes blink { 50% { opacity: 0; } }

    @media (prefers-reduced-motion: reduce) {
      .animate-float, .animate-pulse-ring, .reveal { animation: none !important; transition: none !important; opacity: 1 !important; transform: none !important; }
    }
  </style>
</head>

<body class="text-gray-200 font-sans antialiased selection:bg-slime-500 selection:text-obsidian-950 relative">

  <div id="scrollProgress" class="fixed top-0 left-0 h-[3px] w-0 bg-gradient-to-r from-slime-400 via-cyan-400 to-violet-500 z-[60] shadow-[0_0_12px_rgba(57,255,122,0.8)]"></div>
  <canvas id="bgParticles" class="fixed inset-0 pointer-events-none -z-20 opacity-70"></canvas>
  <div class="fixed inset-0 bg-cyber-grid pointer-events-none -z-20"></div>

  <div class="fixed -top-24 -left-24 w-[28rem] h-[28rem] bg-slime-500/15 rounded-full blur-[120px] pointer-events-none -z-10"></div>
  <div class="fixed top-1/3 -right-24 w-[32rem] h-[32rem] bg-cyan-500/12 rounded-full blur-[130px] pointer-events-none -z-10"></div>
  <div class="fixed bottom-0 left-1/3 w-[26rem] h-[26rem] bg-violet-600/10 rounded-full blur-[120px] pointer-events-none -z-10"></div>

  <!-- ==================== NAVIGATION ==================== -->
  <header class="sticky top-0 z-50 backdrop-blur-xl bg-obsidian-950/80 border-b border-white/[0.07]">
    <div class="max-w-7xl mx-auto px-5 sm:px-6 h-20 flex items-center justify-between gap-3">
      <a href="#" class="flex items-center gap-3 group sfx-hover sfx-click">
        <div class="relative w-12 h-10 rounded-xl bg-obsidian-850 border border-slime-500/35 p-1 flex items-center justify-center overflow-hidden shadow-lg shadow-slime-500/15 group-hover:border-slime-400 transition-colors">
          <img id="navLogoImg" src="timmy-logo.png" alt="Timmy Logo" class="w-full h-full object-contain group-hover:scale-110 transition-transform duration-300" />
          <svg id="navLogoFallback" class="hidden w-full h-full" viewBox="0 0 64 40" xmlns="http://www.w3.org/2000/svg">
            <rect width="64" height="40" rx="8" fill="#0d1a12"/>
            <text x="50%" y="56%" dominant-baseline="middle" text-anchor="middle" fill="#4ade80" font-family="Outfit, sans-serif" font-weight="900" font-size="16">TIMMY</text>
          </svg>
        </div>
        <div class="leading-tight">
          <span class="font-display text-xl font-black tracking-tight text-white block">TIMMY<span class="text-slime-400">.</span></span>
          <span class="font-mono text-[10px] uppercase tracking-widest text-gray-400 block">QA &bull; Mod &bull; Beginner Dev</span>
        </div>
      </a>

      <nav class="hidden lg:flex items-center gap-6 text-sm font-medium text-gray-300">
        <a href="#announcements" class="hover:text-slime-400 transition-colors sfx-hover">Announcements</a>
        <a href="#featured-game" class="hover:text-slime-400 transition-colors sfx-hover flex items-center gap-1.5">
          <span class="w-1.5 h-1.5 rounded-full bg-slime-400 animate-pulse"></span> Featured Game
        </a>
        <a href="#qa-moderation" class="hover:text-slime-400 transition-colors sfx-hover">QA &amp; Mod Games</a>
        <a href="#about" class="hover:text-slime-400 transition-colors sfx-hover">About</a>
        <a href="#contact" class="hover:text-slime-400 transition-colors sfx-hover">Contact</a>
      </nav>

      <div class="flex items-center gap-2">
        <button id="musicToggle" type="button" title="Toggle Wholesome Background Music"
                class="flex items-center gap-1.5 px-3 py-2 rounded-full bg-obsidian-850 border border-white/10 hover:border-cyan-400/50 text-[11px] font-mono text-gray-300 transition-all cursor-pointer">
          <i data-lucide="music" class="w-3.5 h-3.5 text-cyan-400"></i>
          <span id="musicLabel" class="hidden sm:inline">Music: Click to Play</span>
        </button>

        <button id="soundToggle" type="button" aria-label="Toggle Sound Effects"
                class="eq-active flex items-center gap-1.5 px-3 py-2 rounded-full bg-obsidian-850 border border-white/10 hover:border-slime-400/50 text-[11px] font-mono text-gray-300 transition-all cursor-pointer">
          <div class="flex items-end gap-[2px] h-3.5">
            <span class="eq-bar-1 w-[3px] h-2 bg-slime-400 rounded-full"></span>
            <span class="eq-bar-2 w-[3px] h-3.5 bg-cyan-400 rounded-full"></span>
            <span class="eq-bar-3 w-[3px] h-2.5 bg-slime-400 rounded-full"></span>
          </div>
          <span id="soundLabel" class="hidden sm:inline">SFX: ON</span>
        </button>

        <button id="openAdminNav" type="button" title="Admin Portal"
                class="relative p-2.5 rounded-full bg-obsidian-850 border border-white/10 hover:border-slime-400/60 text-gray-300 hover:text-slime-400 transition-all cursor-pointer sfx-click">
          <i data-lucide="lock" class="w-4 h-4"></i>
          <span id="unreadNavDot" class="hidden absolute top-1 right-1 w-2 h-2 rounded-full bg-slime-400 animate-ping"></span>
        </button>

        <button id="mobileMenuBtn" class="lg:hidden text-gray-300 hover:text-white p-2 rounded-lg bg-obsidian-850 border border-white/10 sfx-click" aria-label="Toggle Menu">
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
      </div>
    </div>

    <div id="mobileMenu" class="hidden lg:hidden bg-obsidian-900/95 backdrop-blur-xl border-b border-white/10 px-6 py-5 space-y-3">
      <a href="#announcements" class="mobile-link block text-gray-200 hover:text-slime-400 font-medium sfx-click">Announcements</a>
      <a href="#featured-game" class="mobile-link block text-slime-400 font-semibold sfx-click">Featured Game (Daily)</a>
      <a href="#qa-moderation" class="mobile-link block text-gray-200 hover:text-slime-400 font-medium sfx-click">QA &amp; Mod Games</a>
      <a href="#about" class="mobile-link block text-gray-200 hover:text-slime-400 font-medium sfx-click">About</a>
      <a href="#contact" class="mobile-link block text-gray-200 hover:text-slime-400 font-medium sfx-click">Contact &amp; Live Avatar</a>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-5 sm:px-6 space-y-24 py-10 sm:py-14">

    <!-- ==================== ANNOUNCEMENTS FEED ==================== -->
    <section id="announcements" class="scroll-mt-24">
      <div class="pro-card rounded-2xl border border-cyan-400/25 bg-gradient-to-r from-obsidian-900/95 via-obsidian-850/90 to-slime-950/20 p-5 sm:p-6">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div class="flex items-center gap-2.5">
            <span class="w-8 h-8 rounded-xl bg-cyan-500/15 border border-cyan-400/35 text-cyan-300 flex items-center justify-center">
              <i data-lucide="megaphone" class="w-4 h-4"></i>
            </span>
            <div>
              <h2 class="font-display text-lg font-bold text-white leading-tight">Timmy's Announcements</h2>
              <p id="syncModeSubtitle" class="font-mono text-[11px] text-gray-400">Loading live updates...</p>
            </div>
          </div>
          <span id="announcementCountBadge" class="font-mono text-[11px] px-2.5 py-1 rounded-full bg-obsidian-800 border border-white/10 text-cyan-300">0 Updates</span>
        </div>
        <div id="publicAnnouncementsList" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
      </div>
    </section>

    <!-- ==================== HERO SECTION ==================== -->
    <section class="min-h-[72vh] grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
      <div class="lg:col-span-6 space-y-6 order-2 lg:order-1">
        <div class="inline-flex flex-wrap items-center gap-2.5 px-4 py-1.5 rounded-full bg-slime-500/10 border border-slime-400/30 text-slime-400 text-xs font-mono font-semibold">
          <span class="w-2 h-2 rounded-full bg-slime-400 animate-ping"></span>
          OPEN FOR QA TESTING &amp; MODERATION &bull; NOT FOR DEV HIRE
        </div>

        <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-black tracking-tight text-white leading-[1.06]">
          Keeping games safe, fair &amp;
          <span class="bg-gradient-to-r from-slime-400 via-cyan-300 to-emerald-400 bg-clip-text text-transparent">
            bug-free.
          </span>
        </h1>

        <div class="flex items-center gap-2 text-lg sm:text-xl font-mono text-cyan-300">
          <span class="text-gray-500">&gt;</span>
          <span>Timmy &mdash;</span>
          <span id="typedRole" class="text-white font-semibold"></span><span class="caret-blink text-slime-400 font-bold">_</span>
        </div>

        <p class="text-base sm:text-lg text-gray-400 max-w-xl leading-relaxed">
          Active <strong class="text-white">Game QA Tester</strong> and <strong class="text-white">Roblox Moderator</strong> protecting top communities, plus a <strong class="text-cyan-300">beginner developer</strong> learning for fun (not looking for dev hiring).
        </p>

        <div class="pt-2 flex flex-wrap gap-4 items-center">
          <a href="#qa-moderation" class="px-7 py-3.5 rounded-xl font-display font-bold bg-gradient-to-r from-slime-500 to-cyan-500 text-obsidian-950 shadow-[0_0_30px_rgba(57,255,122,0.3)] hover:scale-[1.03] active:scale-95 transition-all flex items-center gap-2 btn-shine sfx-hover sfx-click">
            <span>See My Games &amp; Live CCU</span>
            <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </a>
          <a href="#contact" class="px-7 py-3.5 rounded-xl font-display font-semibold pro-card text-white hover:text-slime-400 hover:scale-[1.03] active:scale-95 transition-all flex items-center gap-2 sfx-hover sfx-click">
            <i data-lucide="radio" class="w-4 h-4 text-slime-400"></i>
            <span>See Live Roblox Avatar</span>
          </a>
        </div>
      </div>

      <!-- TIMMY LOGO HERO SHOWCASE -->
      <div class="lg:col-span-6 order-1 lg:order-2 flex justify-center">
        <div class="relative w-full max-w-xl group">
          <div class="absolute -inset-6 rounded-full bg-gradient-to-tr from-slime-500/30 via-cyan-400/20 to-emerald-400/25 blur-3xl animate-pulse-ring pointer-events-none"></div>
          <div class="relative pro-card rounded-3xl p-6 sm:p-8 border border-slime-400/35 bg-gradient-to-b from-obsidian-850/95 to-obsidian-950/95 shadow-2xl sfx-hover">
            <div class="flex items-center justify-between mb-4 pb-3 border-b border-white/[0.07]">
              <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full bg-slime-400 shadow-[0_0_8px_#4ade80]"></span>
                <span class="font-mono text-[11px] uppercase tracking-widest text-slime-400">Official Timmy Mascot</span>
              </div>
              <span class="font-mono text-[11px] text-cyan-300 bg-cyan-500/10 px-2.5 py-0.5 rounded-full border border-cyan-500/25">ROBLOX STAFF</span>
            </div>

            <div class="relative flex items-center justify-center py-4 sm:py-6 rounded-2xl">
              <img id="heroLogoImg" src="timmy-logo.png" alt="TIMMY Official Logo"
                   class="w-full max-w-[440px] h-auto object-contain rounded-2xl animate-float drop-shadow-[0_18px_35px_rgba(57,255,122,0.35)] transition-transform duration-300 group-hover:scale-[1.04]" />
              <div id="heroLogoFallback" class="hidden flex-col items-center justify-center py-6 text-center w-full">
                <svg viewBox="0 0 420 150" class="w-full max-w-[380px] animate-float drop-shadow-[0_14px_28px_rgba(57,255,122,0.45)]" xmlns="http://www.w3.org/2000/svg">
                  <defs>
                    <linearGradient id="slimeGrad" x1="0" y1="0" x2="1" y2="1">
                      <stop offset="0%" stop-color="#4ade80"/>
                      <stop offset="100%" stop-color="#06b6d4"/>
                    </linearGradient>
                  </defs>
                  <path d="M32 76 C14 42, 62 12, 118 28 C165 10, 255 10, 305 26 C362 12, 408 48, 392 84 C405 118, 355 142, 300 126 C248 142, 170 140, 118 128 C64 144, 16 116, 32 76 Z" fill="#16a34a" opacity="0.28" stroke="#4ade80" stroke-width="3"/>
                  <text x="50%" y="56%" dominant-baseline="middle" text-anchor="middle" fill="url(#slimeGrad)" stroke="#052e16" stroke-width="6" paint-order="stroke" font-family="Outfit, sans-serif" font-weight="900" font-size="74" letter-spacing="4">TIMMY</text>
                </svg>
                <p class="font-mono text-[11px] text-gray-400 mt-2">Upload your logo in <span class="text-cyan-400">Admin</span> to show it to everyone!</p>
              </div>
            </div>

            <div class="mt-4 grid grid-cols-3 gap-2.5 pt-4 border-t border-white/[0.07]">
              <div class="bg-obsidian-900/90 rounded-xl p-2.5 text-center border border-white/[0.05]">
                <div class="font-display font-bold text-white text-sm">Moderator</div>
                <div class="font-mono text-[10px] text-slime-400">3 Roblox Games</div>
              </div>
              <div class="bg-obsidian-900/90 rounded-xl p-2.5 text-center border border-white/[0.05]">
                <div class="font-display font-bold text-white text-sm">QA Tester</div>
                <div class="font-mono text-[10px] text-cyan-400">5+ Titles Tested</div>
              </div>
              <div class="bg-obsidian-900/90 rounded-xl p-2.5 text-center border border-white/[0.05]">
                <div class="font-display font-bold text-white text-sm">Beginner Dev</div>
                <div class="font-mono text-[10px] text-amber-300">Not For Hire</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== FEATURED GAME (ROTATES DAILY) ==================== -->
    <section id="featured-game" class="scroll-mt-24 reveal">
      <div class="mb-7 flex flex-col sm:flex-row sm:items-end justify-between gap-4">
        <div>
          <div class="inline-flex items-center gap-2 font-mono text-xs font-bold uppercase tracking-widest text-slime-400 mb-2">
            <i data-lucide="sparkles" class="w-4 h-4"></i> Changes Every Day &bull; <span id="rotationCountdown">Next in --:--:--</span>
          </div>
          <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
            Featured Game
          </h2>
        </div>
        <a id="featPlayBtn" href="#" target="_blank" rel="noopener"
           class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-slime-500 text-obsidian-950 font-display font-bold text-sm hover:bg-slime-400 transition-all shadow-lg shadow-slime-500/25 btn-shine sfx-hover sfx-click w-fit">
          <i data-lucide="play" class="w-4 h-4 fill-current"></i>
          <span>Play Featured Game</span>
          <i data-lucide="external-link" class="w-3.5 h-3.5"></i>
        </a>
      </div>

      <div class="pro-card rounded-3xl border border-slime-400/30 bg-gradient-to-br from-obsidian-850/95 via-obsidian-900/95 to-slime-950/20 p-6 sm:p-8 shadow-2xl">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
          <div class="lg:col-span-6 relative group">
            <div class="relative rounded-2xl overflow-hidden border border-white/10 aspect-video bg-obsidian-950 shadow-xl">
              <img id="featBanner" src="" alt="Featured Game" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500 hidden" />
              <div id="featFallback" class="w-full h-full bg-gradient-to-br from-emerald-950 via-obsidian-900 to-cyan-950 flex flex-col items-center justify-center p-6">
                <i data-lucide="gamepad-2" class="w-12 h-12 text-slime-400 mb-2"></i>
                <span id="featFallbackTitle" class="font-display text-2xl sm:text-3xl font-black text-white text-center">FEATURED GAME</span>
              </div>
              <div class="absolute top-3 left-3 flex items-center gap-2 bg-obsidian-950/85 backdrop-blur-md px-3 py-1.5 rounded-full border border-slime-400/40">
                <span class="w-2 h-2 rounded-full bg-slime-400 animate-ping"></span>
                <span id="featRoleBadge" class="font-mono text-[11px] font-bold text-slime-400">DAILY SPOTLIGHT</span>
              </div>
              <img id="featIcon" src="" alt="Featured Icon" class="hidden absolute bottom-3 left-3 w-14 h-14 rounded-xl border-2 border-slime-400 shadow-lg object-cover bg-obsidian-900" />
            </div>
          </div>

          <div class="lg:col-span-6 space-y-5">
            <div>
              <span class="font-mono text-xs text-cyan-400 uppercase tracking-wider">Today's Spotlight</span>
              <h3 id="featTitle" class="font-display text-3xl font-black text-white mt-1">Loading...</h3>
            </div>
            <p id="featDesc" class="text-gray-300 leading-relaxed"></p>
            <div class="grid grid-cols-3 gap-3">
              <div class="bg-obsidian-950/80 border border-white/[0.07] rounded-xl p-3.5">
                <div class="font-mono text-[10px] uppercase text-gray-400">Live CCU</div>
                <div id="featCCU" class="font-display text-xl font-bold text-slime-400 mt-0.5">--</div>
              </div>
              <div class="bg-obsidian-950/80 border border-white/[0.07] rounded-xl p-3.5">
                <div class="font-mono text-[10px] uppercase text-gray-400">Total Visits</div>
                <div id="featVisits" class="font-display text-xl font-bold text-white mt-0.5">--</div>
              </div>
              <div class="bg-obsidian-950/80 border border-white/[0.07] rounded-xl p-3.5">
                <div class="font-mono text-[10px] uppercase text-gray-400">My Role</div>
                <div id="featRoleText" class="font-display text-base font-bold text-cyan-400 mt-1">--</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== GAME TESTING & MODERATION PORTFOLIO ==================== -->
    <section id="qa-moderation" class="scroll-mt-24 space-y-8 reveal">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
        <div>
          <div class="font-mono text-slime-400 text-xs font-bold uppercase tracking-widest">// Game Roster</div>
          <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-white tracking-tight mt-1">
            Moderation &amp; QA Testing Portfolio
          </h2>
          <p class="text-gray-400 mt-2 max-w-xl text-sm sm:text-base">
            Thumbnails, <strong class="text-slime-400">live CCU</strong>, and <strong class="text-cyan-300">total visits</strong> are pulled directly from each game's Roblox link.
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-3">
          <button id="syncGamesBtn" type="button" class="px-3.5 py-2 rounded-xl bg-obsidian-850 border border-white/10 hover:border-slime-400/50 text-xs font-mono text-slime-400 flex items-center gap-1.5 cursor-pointer sfx-click">
            <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i> Sync Live CCU
          </button>
          <div class="flex flex-wrap gap-2 bg-obsidian-900/90 p-1.5 rounded-2xl border border-white/10 w-fit">
            <button data-filter="all" class="filter-btn active px-4 py-2 rounded-xl text-xs font-mono font-bold bg-slime-500 text-obsidian-950 transition-all cursor-pointer sfx-click">All</button>
            <button data-filter="moderator" class="filter-btn px-4 py-2 rounded-xl text-xs font-mono font-bold text-gray-300 hover:text-white transition-all cursor-pointer sfx-click">Moderator</button>
            <button data-filter="tester" class="filter-btn px-4 py-2 rounded-xl text-xs font-mono font-bold text-gray-300 hover:text-white transition-all cursor-pointer sfx-click">QA Tester</button>
          </div>
        </div>
      </div>

      <div id="qaGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
    </section>

    <!-- ==================== ABOUT & BEGINNER DEV NOTICE ==================== -->
    <section id="about" class="scroll-mt-24 reveal">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
        <div class="lg:col-span-6 space-y-5">
          <div class="font-mono text-slime-400 text-xs font-bold uppercase tracking-widest">// About Timmy</div>
          <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
            Focused on QA testing &amp; safe, fun communities.
          </h2>
          <p class="text-gray-400 leading-relaxed">
            My main strength is helping Roblox studios keep their games clean, balanced, and bug-free through active <strong class="text-white">QA Testing</strong> and <strong class="text-white">Game Moderation</strong>.
          </p>
          <div class="p-4 rounded-2xl bg-amber-500/10 border border-amber-400/30 flex items-start gap-3">
            <i data-lucide="info" class="w-5 h-5 text-amber-300 shrink-0 mt-0.5"></i>
            <p class="text-sm text-amber-100/90 leading-relaxed">
              <strong class="text-amber-300">Note for Developers:</strong> I am a <strong>beginner developer</strong> learning coding as a hobby and <strong>do not need hiring</strong> for development work. Reach out to me for QA testing or moderation!
            </p>
          </div>

          <div class="grid grid-cols-3 gap-4 pt-2">
            <div class="pro-card p-5 rounded-2xl text-center sfx-hover">
              <div class="font-display text-2xl sm:text-3xl font-black text-white"><span id="totalLiveCCU">--</span></div>
              <p class="font-mono text-[11px] text-slime-400 mt-1 uppercase">Total Live CCU</p>
            </div>
            <div class="pro-card p-5 rounded-2xl text-center sfx-hover">
              <div class="font-display text-2xl sm:text-3xl font-black text-cyan-400"><span id="totalVisitsStat">--</span></div>
              <p class="font-mono text-[11px] text-gray-400 mt-1 uppercase">Combined Visits</p>
            </div>
            <div class="pro-card p-5 rounded-2xl text-center sfx-hover">
              <div class="font-display text-2xl sm:text-3xl font-black text-slime-400"><span id="gamesCountStat">7</span></div>
              <p class="font-mono text-[11px] text-gray-400 mt-1 uppercase">Games Staffed</p>
            </div>
          </div>
        </div>

        <div class="lg:col-span-6">
          <div class="pro-card p-7 rounded-3xl border border-slime-500/20 bg-obsidian-900/90 shadow-2xl sfx-hover">
            <div class="flex items-center justify-between pb-4 mb-5 border-b border-white/10">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full bg-red-500/80"></span>
                <span class="w-3 h-3 rounded-full bg-yellow-500/80"></span>
                <span class="w-3 h-3 rounded-full bg-slime-400"></span>
                <span class="font-mono text-xs text-gray-400 ml-2">timmy.profile.json</span>
              </div>
              <span class="font-mono text-[11px] text-slime-400 bg-slime-500/10 px-2.5 py-0.5 rounded-md">VERIFIED</span>
            </div>
            <div class="space-y-2.5 font-mono text-sm leading-relaxed">
              <p><span class="text-cyan-400">const</span> <span class="text-slime-400">timmy</span> = {</p>
              <p class="pl-5 text-gray-300">discord: <span class="text-amber-300">"vm1th"</span>,</p>
              <p class="pl-5 text-gray-300">robloxId: <span class="text-cyan-300">1214487291</span>,</p>
              <p class="pl-5 text-gray-300">primaryRoles: [<span class="text-amber-300">"Moderator"</span>, <span class="text-amber-300">"QA Tester"</span>],</p>
              <p class="pl-5 text-gray-300">devLevel: <span class="text-amber-300">"Beginner (Hobby Only)"</span>,</p>
              <p class="pl-5 text-gray-300">openForDevHire: <span class="text-rose-400">false</span>,</p>
              <p class="pl-5 text-gray-300">openForQAAndMod: <span class="text-slime-400">true</span></p>
              <p>};</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== CONTACT & LIVE ROBLOX AVATAR ==================== -->
    <section id="contact" class="scroll-mt-24 reveal">
      <div class="pro-card rounded-3xl p-7 sm:p-12 border border-slime-500/25 bg-obsidian-900/90">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
          <div class="lg:col-span-5 space-y-5">
            <div>
              <span class="font-mono text-slime-400 text-xs font-bold uppercase tracking-widest">// Get In Touch</span>
              <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-white tracking-tight mt-1">Contact Timmy</h2>
              <p class="text-gray-400 text-sm leading-relaxed mt-2">
                Need a reliable QA tester or moderator for your Roblox game? Spot my live avatar below so you always know it's me in-game!
              </p>
            </div>

            <div class="rounded-2xl bg-obsidian-950/90 border border-slime-400/30 p-4 space-y-4 shadow-lg shadow-slime-500/10">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-2">
                  <span id="rbxPresenceDot" class="w-2.5 h-2.5 rounded-full bg-gray-500"></span>
                  <span id="rbxPresenceText" class="font-mono text-[11px] uppercase tracking-wider text-gray-300">Syncing Live Avatar...</span>
                </div>
                <button id="refreshAvatarBtn" type="button" class="flex items-center gap-1 px-2.5 py-1 rounded-lg bg-obsidian-800 hover:bg-obsidian-700 border border-white/10 text-[11px] font-mono text-slime-400 transition-colors cursor-pointer sfx-click">
                  <i data-lucide="refresh-cw" class="w-3 h-3"></i> Sync Live
                </button>
              </div>

              <div class="flex items-center gap-4">
                <div class="relative w-24 h-24 sm:w-28 sm:h-28 rounded-2xl bg-gradient-to-b from-slime-500/15 to-obsidian-900 border border-slime-400/40 overflow-hidden shrink-0 flex items-center justify-center">
                  <img id="rbxFullAvatar" src="" alt="Timmy Live Roblox Avatar" class="w-full h-full object-contain hidden" />
                  <div id="rbxAvatarFallback" class="flex flex-col items-center text-center p-2">
                    <i data-lucide="user" class="w-8 h-8 text-slime-400"></i>
                    <span class="font-mono text-[9px] text-gray-400 mt-1">ID: 1214487291</span>
                  </div>
                </div>

                <div class="flex-1 min-w-0 space-y-2">
                  <div class="flex items-center gap-2.5">
                    <img id="rbxHeadshot" src="" alt="Headshot" class="w-9 h-9 rounded-full border border-slime-400/60 bg-obsidian-800 hidden object-cover" />
                    <div class="min-w-0">
                      <div id="rbxDisplayName" class="font-display font-bold text-white text-lg truncate">Timmy</div>
                      <div id="rbxHandle" class="font-mono text-xs text-cyan-400 truncate">User #1214487291</div>
                    </div>
                  </div>
                  <p class="text-[11px] text-gray-400 leading-snug">Live concurrent Roblox avatar &mdash; auto-updates with my current outfit.</p>
                  <a href="https://www.roblox.com/users/1214487291/profile" target="_blank" rel="noopener"
                     class="inline-flex items-center gap-1.5 text-xs font-mono font-semibold text-slime-400 hover:underline sfx-click">
                    <span>View Roblox Profile</span>
                    <i data-lucide="external-link" class="w-3 h-3"></i>
                  </a>
                </div>
              </div>
              <div id="rbxLastSynced" class="font-mono text-[10px] text-gray-500 text-right">Auto-syncs every 45s</div>
            </div>

            <button type="button" id="copyDiscordBtn" class="w-full text-left flex items-center justify-between p-4 rounded-xl bg-obsidian-850/90 hover:bg-slime-950/30 border border-white/[0.06] hover:border-slime-400/40 transition-colors cursor-pointer sfx-hover sfx-click">
              <div class="flex items-center gap-3">
                <i data-lucide="message-square" class="w-5 h-5 text-slime-400"></i>
                <div>
                  <div class="font-mono text-[11px] text-gray-400">Discord (Click to Copy)</div>
                  <div class="text-base font-bold text-white">vm1th</div>
                </div>
              </div>
              <span id="discordCopiedBadge" class="font-mono text-[11px] text-slime-400 opacity-0 transition-opacity">COPIED!</span>
            </button>
          </div>

          <div class="lg:col-span-7 flex flex-col justify-center">
            <form id="contactForm" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label class="block font-mono text-xs text-gray-400 mb-1.5">Your Name / Studio</label>
                  <input id="msgSender" type="text" required placeholder="Studio or Player Name" class="w-full bg-obsidian-850 border border-white/10 rounded-xl px-4 py-3 text-white placeholder-gray-500 text-sm focus:outline-none focus:border-slime-400 transition-colors" />
                </div>
                <div>
                  <label class="block font-mono text-xs text-gray-400 mb-1.5">Your Discord or Email</label>
                  <input id="msgContact" type="text" required placeholder="username or email@example.com" class="w-full bg-obsidian-850 border border-white/10 rounded-xl px-4 py-3 text-white placeholder-gray-500 text-sm focus:outline-none focus:border-slime-400 transition-colors" />
                </div>
              </div>

              <div>
                <label class="block font-mono text-xs text-gray-400 mb-1.5">Inquiry Type (Not open for Dev Hiring)</label>
                <select id="msgType" class="w-full bg-obsidian-850 border border-white/10 rounded-xl px-4 py-3 text-white text-sm focus:outline-none focus:border-slime-400 transition-colors">
                  <option>Game QA / Testing Role</option>
                  <option>Game / Community Moderation</option>
                  <option>Report a Player or Bug</option>
                  <option>General Hello / Question</option>
                </select>
              </div>

              <div>
                <label class="block font-mono text-xs text-gray-400 mb-1.5">Message</label>
                <textarea id="msgBody" rows="5" required placeholder="Tell Timmy about your Roblox game, testing schedule, or moderation needs..." class="w-full bg-obsidian-850 border border-white/10 rounded-xl px-4 py-3 text-white placeholder-gray-500 text-sm focus:outline-none focus:border-slime-400 transition-colors"></textarea>
              </div>

              <button id="contactSubmitBtn" type="submit" class="w-full py-4 rounded-xl font-display font-bold bg-gradient-to-r from-slime-500 to-cyan-500 text-obsidian-950 shadow-lg shadow-slime-500/25 hover:scale-[1.01] active:scale-[0.99] transition-all flex items-center justify-center gap-2 cursor-pointer btn-shine sfx-hover">
                <span>Send Message to Timmy</span>
                <i data-lucide="send" class="w-4 h-4"></i>
              </button>
              <p id="formSuccessMsg" class="hidden font-mono text-xs text-slime-400 text-center pt-1">
                Message sent! Timmy can view it in the Admin Portal.
              </p>
            </form>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER ==================== -->
  <footer class="border-t border-white/[0.07] bg-obsidian-950 py-10 mt-10">
    <div class="max-w-7xl mx-auto px-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs font-mono text-gray-400">
      <div class="flex items-center gap-2.5">
        <span class="w-2 h-2 rounded-full bg-slime-400"></span>
        <p>&copy; 2026 TIMMY &bull; Discord: vm1th</p>
      </div>
      <div class="flex items-center gap-6">
        <a href="#announcements" class="hover:text-slime-400 transition-colors sfx-hover">Announcements</a>
        <a href="#featured-game" class="hover:text-slime-400 transition-colors sfx-hover">Featured Game</a>
        <a href="#qa-moderation" class="hover:text-slime-400 transition-colors sfx-hover">Games</a>
        <a href="https://www.roblox.com/users/1214487291/profile" target="_blank" rel="noopener" class="hover:text-slime-400 transition-colors sfx-hover">Roblox</a>
        <button id="openAdminFooter" type="button" class="text-gray-400 hover:text-slime-400 transition-colors flex items-center gap-1 cursor-pointer sfx-click">
          <i data-lucide="lock" class="w-3 h-3"></i> Admin
        </button>
      </div>
    </div>
  </footer>

  <!-- ==================== ADMIN MODAL ==================== -->
  <div id="adminModal" class="hidden fixed inset-0 z-[80] bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
    <div class="w-full max-w-3xl max-h-[90vh] overflow-y-auto rounded-3xl bg-obsidian-900 border border-slime-400/35 shadow-2xl p-6 sm:p-8 space-y-6">

      <div class="flex items-center justify-between border-b border-white/10 pb-4">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-slime-500/15 border border-slime-400/40 flex items-center justify-center text-slime-400">
            <i data-lucide="shield-alert" class="w-5 h-5"></i>
          </div>
          <div>
            <h3 class="font-display text-xl font-bold text-white">Timmy Admin Portal</h3>
            <p id="adminSyncBadge" class="font-mono text-[11px] text-gray-400">Checking sync mode...</p>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <button id="adminSignOutBtn" type="button" class="hidden px-3 py-1.5 rounded-xl bg-obsidian-800 hover:bg-obsidian-700 text-xs font-mono text-rose-300 cursor-pointer">
            Sign Out
          </button>
          <button id="closeAdminBtn" type="button" class="p-2 rounded-xl bg-obsidian-800 hover:bg-obsidian-700 text-gray-300 cursor-pointer sfx-click">
            <i data-lucide="x" class="w-5 h-5"></i>
          </button>
        </div>
      </div>

      <!-- Cloud Setup Warning (shown only if Firebase is not configured yet) -->
      <div id="localModeNotice" class="hidden rounded-2xl bg-amber-500/10 border border-amber-400/35 p-4 text-xs text-amber-100 space-y-1.5">
        <div class="font-mono font-bold text-amber-300 flex items-center gap-1.5">
          <i data-lucide="alert-triangle" class="w-4 h-4"></i> LOCAL MODE ONLY (Not visible to other visitors yet)
        </div>
        <p class="text-amber-100/85 leading-relaxed">
          To make announcements, your logo, and messages show up for <strong>everyone</strong>, paste your free Firebase config into <code class="text-cyan-300">TIMMY_CONFIG.firebase</code> inside the HTML file.
        </p>
      </div>

      <!-- Login Gate -->
      <form id="adminLoginForm" class="space-y-4 py-2">
        <div id="adminEmailWrap" class="hidden">
          <label class="block font-mono text-xs text-gray-300 mb-1.5">Admin Email (Firebase Auth)</label>
          <input id="adminEmailInput" type="email" placeholder="timmy@example.com"
                 class="w-full bg-obsidian-950 border border-white/15 rounded-xl px-4 py-3 text-white text-sm focus:outline-none focus:border-slime-400" />
        </div>
        <div>
          <label class="block font-mono text-xs text-gray-300 mb-1.5">Admin Password</label>
          <div class="flex gap-3">
            <input id="adminPasswordInput" type="password" required placeholder="Enter password..."
                   class="flex-1 bg-obsidian-950 border border-white/15 rounded-xl px-4 py-3 text-white text-sm focus:outline-none focus:border-slime-400" />
            <button type="submit" class="px-6 py-3 rounded-xl font-display font-bold bg-slime-500 text-obsidian-950 hover:bg-slime-400 transition-colors cursor-pointer">
              Unlock
            </button>
          </div>
        </div>
        <p id="adminErrorMsg" class="hidden font-mono text-xs text-rose-400">Incorrect credentials. Access denied.</p>
      </form>

      <!-- Unlocked Dashboard -->
      <div id="adminDashboard" class="hidden space-y-6">
        <div id="adminStatusBanner" class="hidden rounded-xl px-4 py-2.5 font-mono text-xs bg-slime-500/15 border border-slime-400/35 text-slime-300"></div>

        <!-- Admin Tabs -->
        <div class="flex flex-wrap gap-2 border-b border-white/10 pb-3">
          <button data-admin-tab="announcementsTab" class="admin-tab-btn px-4 py-2 rounded-xl bg-slime-500 text-obsidian-950 font-mono text-xs font-bold cursor-pointer">Announcements</button>
          <button data-admin-tab="inboxTab" class="admin-tab-btn px-4 py-2 rounded-xl bg-obsidian-800 text-gray-300 font-mono text-xs font-bold cursor-pointer">Messages Inbox</button>
          <button data-admin-tab="gamesLogoTab" class="admin-tab-btn px-4 py-2 rounded-xl bg-obsidian-800 text-gray-300 font-mono text-xs font-bold cursor-pointer">Game Links &amp; Logo</button>
        </div>

        <!-- TAB 1: ANNOUNCEMENTS -->
        <div id="announcementsTab" class="admin-tab-panel space-y-5">
          <form id="announcementForm" class="rounded-2xl bg-obsidian-950/90 border border-cyan-400/30 p-4 space-y-3">
            <h4 class="font-display font-bold text-white text-sm">Post a New Announcement (Visible to Everyone)</h4>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <input id="annTitle" type="text" required placeholder="Announcement title..." class="sm:col-span-2 bg-obsidian-900 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-slime-400" />
              <select id="annTag" class="bg-obsidian-900 border border-white/10 rounded-xl px-3 py-2.5 text-sm text-white focus:outline-none focus:border-slime-400">
                <option value="Update">Update</option>
                <option value="QA Status">QA Status</option>
                <option value="Moderation">Moderation</option>
                <option value="Important">Important</option>
              </select>
            </div>
            <textarea id="annBody" rows="3" required placeholder="Write your announcement message..." class="w-full bg-obsidian-900 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-slime-400"></textarea>
            <div class="flex flex-wrap items-center justify-between gap-3">
              <label class="flex items-center gap-2 text-xs font-mono text-gray-300 cursor-pointer">
                <input id="annPinned" type="checkbox" class="accent-slime-400" /> Pin to top
              </label>
              <button type="submit" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-slime-500 to-cyan-500 text-obsidian-950 font-display font-bold text-xs cursor-pointer">
                Publish Announcement
              </button>
            </div>
          </form>
          <div id="adminAnnouncementsList" class="space-y-2.5"></div>
        </div>

        <!-- TAB 2: MESSAGES INBOX -->
        <div id="inboxTab" class="admin-tab-panel hidden space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-2">
              <button data-inbox-filter="all" class="inbox-filter-btn px-3 py-1.5 rounded-lg bg-slime-500 text-obsidian-950 font-mono text-xs font-bold cursor-pointer">All</button>
              <button data-inbox-filter="unread" class="inbox-filter-btn px-3 py-1.5 rounded-lg bg-obsidian-800 text-gray-300 font-mono text-xs font-bold cursor-pointer">Unread</button>
            </div>
            <div class="flex items-center gap-2">
              <input id="inboxSearch" type="text" placeholder="Search messages..." class="bg-obsidian-950 border border-white/10 rounded-lg px-3 py-1.5 text-xs text-white focus:outline-none focus:border-slime-400" />
              <button id="exportMsgsBtn" type="button" class="px-3 py-1.5 rounded-lg bg-obsidian-800 hover:bg-obsidian-700 text-cyan-300 font-mono text-xs cursor-pointer">Export JSON</button>
              <button id="clearMsgsBtn" type="button" class="px-3 py-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 text-rose-300 font-mono text-xs cursor-pointer">Clear All</button>
            </div>
          </div>
          <div id="adminMessagesList" class="space-y-3"></div>
        </div>

        <!-- TAB 3: GAME LINKS, LOGO & WEBHOOK -->
        <div id="gamesLogoTab" class="admin-tab-panel hidden space-y-5">
          <!-- Logo Uploader -->
          <div class="rounded-2xl bg-obsidian-950/90 border border-white/10 p-4 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-3">
              <div>
                <h4 class="font-display font-bold text-white text-sm">Website Logo (Synced Globally for Everyone)</h4>
                <p class="text-xs text-gray-400">Upload an image (auto-compressed) or paste an image URL.</p>
              </div>
              <div class="flex items-center gap-2">
                <label class="px-3.5 py-2 rounded-xl bg-slime-500 text-obsidian-950 font-mono text-xs font-bold cursor-pointer">
                  Upload Image <input id="logoFileInput" type="file" accept="image/*" class="hidden" />
                </label>
                <button id="resetLogoBtn" type="button" class="px-3 py-2 rounded-xl bg-obsidian-800 text-gray-300 font-mono text-xs cursor-pointer">Reset</button>
              </div>
            </div>
            <div class="flex gap-2">
              <input id="logoUrlInput" type="url" placeholder="Or paste direct image URL (https://...)" class="flex-1 bg-obsidian-900 border border-white/10 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-slime-400" />
              <button id="saveLogoUrlBtn" type="button" class="px-4 py-2 rounded-xl bg-cyan-500 text-obsidian-950 font-mono text-xs font-bold cursor-pointer">Set URL</button>
            </div>
          </div>

          <!-- Discord Webhook (Admin-only local preference for announcements) -->
          <div class="rounded-2xl bg-obsidian-950/90 border border-white/10 p-4 space-y-2">
            <h4 class="font-display font-bold text-white text-sm">Discord Webhook URL (Admin Browser Only)</h4>
            <p class="text-xs text-gray-400">Optional: automatically mirrors your Admin Announcements to a Discord channel (kept private in your browser).</p>
            <div class="flex gap-2">
              <input id="webhookInput" type="url" placeholder="https://discord.com/api/webhooks/..." class="flex-1 bg-obsidian-900 border border-white/10 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-cyan-400" />
              <button id="saveWebhookBtn" type="button" class="px-4 py-2 rounded-xl bg-cyan-500 text-obsidian-950 font-mono text-xs font-bold cursor-pointer">Save</button>
            </div>
          </div>

          <!-- Edit Game Links -->
          <div class="rounded-2xl bg-obsidian-950/90 border border-white/10 p-4 space-y-3">
            <div class="flex items-center justify-between">
              <div>
                <h4 class="font-display font-bold text-white text-sm">Game Links (Auto-Fetch Thumbnails, CCU &amp; Visits)</h4>
                <p class="text-xs text-gray-400">Paste any Roblox game URL and save so everyone sees it.</p>
              </div>
              <button id="resetGamesBtn" type="button" class="px-3 py-1.5 rounded-lg bg-obsidian-800 text-gray-300 font-mono text-[11px] cursor-pointer">Reset Defaults</button>
            </div>
            <div id="adminGamesEditor" class="space-y-2.5"></div>
          </div>
        </div>
      </div>

    </div>
  </div>

  <!-- ==================== SCRIPTS ==================== -->
  <script>
    const TIMMY_CONFIG = {
      robloxUserId: 1214487291,
      discordTag: "vm1th",

      // STEP 1: Paste your Firebase Web App config here so announcements, logo, games & inbox work for EVERYONE!
      firebase: {
        apiKey: "",
        authDomain: "",
        projectId: "",
        storageBucket: "",
        messagingSenderId: "",
        appId: ""
      },

      // Used ONLY while firebase.apiKey is empty (Local Mode)
      localFallbackPass: "thebestboy1979A"
    };

    const DEFAULT_GAMES = [
      {
        id: "jump-for-cases",
        title: "Jump for Cases",
        url: "https://www.roblox.com/games/93545804988403/Jump-for-Cases",
        roles: ["moderator"],
        roleLabel: "Moderator",
        desc: "Enforcing fair play, assisting players, and keeping public lobbies clean and exploiter-free.",
        accent: "slime"
      },
      {
        id: "break-a-brainrot-egg",
        title: "Break a Brainrot Egg",
        url: "https://www.roblox.com/games/119271610514030/Break-a-Brainrot-Egg",
        roles: ["moderator"],
        roleLabel: "Moderator",
        desc: "Handling player reports, moderating community chat, and stopping exploiters to protect the community.",
        accent: "violet"
      },
      {
        id: "tap-breakers",
        title: "Tap Breakers",
        url: "https://www.roblox.com/games/98336468276527/Tap-Breakers",
        roles: ["moderator", "tester"],
        roleLabel: "Mod & QA Tester",
        desc: "Dual role testing new updates and mechanics before release while actively moderating players.",
        accent: "slime"
      },
      {
        id: "rob-it",
        title: "ROB IT",
        url: "https://www.roblox.com/games/96168869671905/ROB-IT",
        roles: ["tester"],
        roleLabel: "QA Tester",
        desc: "Testing core gameplay loops, inventory verification, exploit checks, and economy balance.",
        accent: "cyan"
      },
      {
        id: "anime-rider",
        title: "Anime Rider",
        url: "https://www.roblox.com/games/79732892657409/Anime-Rider",
        roles: ["tester"],
        roleLabel: "QA Tester",
        desc: "Testing ride mechanics, combat loops, cross-platform UI scaling, and reporting hitbox/latency issues.",
        accent: "rose"
      },
      {
        id: "jump-for-animals",
        title: "Jump for Animals",
        url: "https://www.roblox.com/games/126870639873289/Jump-for-Animals",
        roles: ["tester"],
        roleLabel: "QA Tester",
        desc: "Active regression and mechanic testing, catching physics anomalies, progression bugs, and pre-deploy issues.",
        accent: "emerald"
      },
      {
        id: "speed-folk-escape",
        title: "+1 Speed Folk Escape",
        url: "",
        roles: ["tester"],
        roleLabel: "QA Tester (Completed)",
        desc: "Audited speed scaling balance, obstacle collision hitboxes, and leaderboard sync speed.",
        accent: "indigo"
      }
    ];

    const GAMES_KEY = 'timmy_games_v2';
    const ANN_KEY = 'timmy_announcements_v1';
    const MSG_KEY = 'timmy_admin_messages_v1';
    const LOGO_KEY = 'timmy_custom_logo';
    const WEBHOOK_KEY = 'timmy_discord_webhook';

    // Shared in-memory state (populated by Firestore in Cloud Mode, or localStorage in Local Mode)
    const siteState = {
      announcements: JSON.parse(localStorage.getItem(ANN_KEY) || '[]'),
      customLogo: localStorage.getItem(LOGO_KEY) || '',
      games: JSON.parse(localStorage.getItem(GAMES_KEY) || 'null') || structuredClone(DEFAULT_GAMES),
      messages: JSON.parse(localStorage.getItem(MSG_KEY) || '[]')
    };

    const isCloudEnabled = Boolean(
      TIMMY_CONFIG.firebase &&
      TIMMY_CONFIG.firebase.apiKey &&
      TIMMY_CONFIG.firebase.projectId &&
      typeof firebase !== 'undefined'
    );

    let auth = null;
    let db = null;
    let isAdminLoggedIn = false;
    let unsubMessages = null;

    if (isCloudEnabled) {
      firebase.initializeApp(TIMMY_CONFIG.firebase);
      auth = firebase.auth();
      db = firebase.firestore();
    }

    const getGames = () => siteState.games;
    const getAnns = () => siteState.announcements;
    const getMsgs = () => siteState.messages;

    const extractPlaceId = (url) => {
      if (!url) return null;
      const m = String(url).match(/roblox\.com\/games\/(\d+)/i) || String(url).match(/^(\d{6,})$/);
      return m ? m[1] : null;
    };

    const formatCompact = (num) => {
      if (num == null || isNaN(num)) return '--';
      if (num >= 1e9) return (num / 1e9).toFixed(1) + 'B+';
      if (num >= 1e6) return (num / 1e6).toFixed(1) + 'M+';
      if (num >= 1e3) return (num / 1e3).toFixed(1) + 'K';
      return num.toLocaleString();
    };

    const escapeHtml = str => String(str).replace(/[&<>"']/g, s => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[s]));

    function showAdminStatus(msg, isError = false) {
      const el = document.getElementById('adminStatusBanner');
      if (!el) return;
      el.textContent = msg;
      el.className = isError
        ? 'rounded-xl px-4 py-2.5 font-mono text-xs bg-rose-500/15 border border-rose-400/35 text-rose-300'
        : 'rounded-xl px-4 py-2.5 font-mono text-xs bg-slime-500/15 border border-slime-400/35 text-slime-300';
      el.classList.remove('hidden');
      clearTimeout(showAdminStatus._t);
      showAdminStatus._t = setTimeout(() => el.classList.add('hidden'), 3500);
    }

    async function savePublicSiteData(partial) {
      if ('announcements' in partial) {
        siteState.announcements = partial.announcements;
        localStorage.setItem(ANN_KEY, JSON.stringify(siteState.announcements));
      }
      if ('customLogo' in partial) {
        siteState.customLogo = partial.customLogo || '';
        siteState.customLogo ? localStorage.setItem(LOGO_KEY, siteState.customLogo) : localStorage.removeItem(LOGO_KEY);
      }
      if ('games' in partial) {
        siteState.games = partial.games;
        localStorage.setItem(GAMES_KEY, JSON.stringify(siteState.games));
      }

      if (isCloudEnabled && db) {
        try {
          await db.collection('site').doc('public').set({
            announcements: siteState.announcements,
            logoDataUrl: siteState.customLogo || '',
            games: siteState.games,
            updatedAt: Date.now()
          }, { merge: true });
          showAdminStatus('Published live! Everyone visiting the site can now see this update.');
        } catch (err) {
          console.error(err);
          showAdminStatus('Cloud save failed: ' + (err.message || 'Check Firestore rules & login.'), true);
        }
      } else {
        showAdminStatus('Saved locally (Local Mode — add Firebase config to sync for everyone).');
      }
    }

    lucide.createIcons();

    // =========================================================================
    // 1. LOGO LOADER + IMAGE COMPRESSION
    // =========================================================================
    function applyLogoImages() {
      const src = siteState.customLogo || 'timmy-logo.png';
      const navImg = document.getElementById('navLogoImg');
      const navFb = document.getElementById('navLogoFallback');
      const heroImg = document.getElementById('heroLogoImg');
      const heroFb = document.getElementById('heroLogoFallback');

      navImg.src = src;
      heroImg.src = src;
      navImg.onload = () => { navImg.classList.remove('hidden'); navFb.classList.add('hidden'); };
      navImg.onerror = () => { navImg.classList.add('hidden'); navFb.classList.remove('hidden'); };
      heroImg.onload = () => { heroImg.classList.remove('hidden'); heroFb.classList.add('hidden'); heroFb.classList.remove('flex'); };
      heroImg.onerror = () => { heroImg.classList.add('hidden'); heroFb.classList.remove('hidden'); heroFb.classList.add('flex'); };
    }
    applyLogoImages();

    function compressImageToDataUrl(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onerror = () => reject(new Error('Could not read image file'));
        reader.onload = ev => {
          const img = new Image();
          img.onerror = () => reject(new Error('Invalid image format'));
          img.onload = () => {
            const renderScaled = (maxDim, quality) => {
              const scale = Math.min(1, maxDim / Math.max(img.width, img.height));
              const w = Math.max(1, Math.round(img.width * scale));
              const h = Math.max(1, Math.round(img.height * scale));
              const canvas = document.createElement('canvas');
              canvas.width = w;
              canvas.height = h;
              const ctx = canvas.getContext('2d');
              ctx.clearRect(0, 0, w, h);
              ctx.drawImage(img, 0, 0, w, h);
              const webp = canvas.toDataURL('image/webp', quality);
              return webp.startsWith('data:image/webp') ? webp : canvas.toDataURL('image/png');
            };
            let out = renderScaled(520, 0.85);
            if (out.length > 350000) out = renderScaled(340, 0.72);
            resolve(out);
          };
          img.src = ev.target.result;
        };
        reader.readAsDataURL(file);
      });
    }

    // =========================================================================
    // 2. SOUND FX & WHOLESOME BACKGROUND MUSIC
    // =========================================================================
    const AudioEngine = (() => {
      let ctx = null, sfxOn = true, musicOn = false, startedOnce = false, timer = null, step = 0;
      const chords = [
        [349.23, 440.00, 523.25, 659.25],
        [392.00, 493.88, 587.33, 659.25],
        [329.63, 392.00, 493.88, 587.33],
        [440.00, 523.25, 659.25, 987.77]
      ];

      function ensureCtx() {
        if (!ctx && (window.AudioContext || window.webkitAudioContext)) ctx = new (window.AudioContext || window.webkitAudioContext)();
        if (ctx && ctx.state === 'suspended') ctx.resume();
        return ctx;
      }

      function playTone(freq, dur, type = 'sine', vol = 0.045, slideTo = null) {
        if (!sfxOn) return;
        const c = ensureCtx(); if (!c) return;
        const now = c.currentTime, osc = c.createOscillator(), g = c.createGain();
        osc.type = type; osc.frequency.setValueAtTime(freq, now);
        if (slideTo) osc.frequency.exponentialRampToValueAtTime(slideTo, now + dur);
        g.gain.setValueAtTime(0.0001, now);
        g.gain.linearRampToValueAtTime(vol, now + 0.01);
        g.gain.exponentialRampToValueAtTime(0.0001, now + dur);
        osc.connect(g); g.connect(c.destination);
        osc.start(now); osc.stop(now + dur + 0.02);
      }

      function playCozy(freq, dur, vol = 0.02) {
        const c = ensureCtx(); if (!c || !musicOn) return;
        const now = c.currentTime, osc = c.createOscillator(), f = c.createBiquadFilter(), g = c.createGain();
        osc.type = 'triangle'; osc.frequency.setValueAtTime(freq, now);
        f.type = 'lowpass'; f.frequency.setValueAtTime(950, now);
        g.gain.setValueAtTime(0.0001, now);
        g.gain.linearRampToValueAtTime(vol, now + 0.08);
        g.gain.exponentialRampToValueAtTime(0.0001, now + dur);
        osc.connect(f); f.connect(g); g.connect(c.destination);
        osc.start(now); osc.stop(now + dur + 0.05);
      }

      function tick() {
        if (!musicOn) return;
        const chord = chords[Math.floor(step / 4) % chords.length];
        if (step % 4 === 0) playCozy(chord[0] / 2, 2.2, 0.024);
        playCozy(chord[step % 4], 1.15, 0.018);
        step++;
      }

      function startMusic() {
        ensureCtx(); if (musicOn) return;
        musicOn = true; startedOnce = true;
        tick(); timer = setInterval(tick, 480);
        document.getElementById('musicLabel').textContent = 'Music: ON';
      }
      function stopMusic() {
        musicOn = false; clearInterval(timer);
        document.getElementById('musicLabel').textContent = 'Music: OFF';
      }

      window.addEventListener('pointerdown', () => { if (!startedOnce) startMusic(); }, { once: true });

      return {
        toggleSfx() { sfxOn = !sfxOn; if (sfxOn) this.chime(); return sfxOn; },
        toggleMusic() { musicOn ? stopMusic() : startMusic(); },
        hover() { playTone(620, 0.045, 'sine', 0.018, 760); },
        click() { playTone(440, 0.065, 'triangle', 0.045, 220); },
        chime() {
          playTone(523.25, 0.14, 'sine', 0.04);
          setTimeout(() => playTone(659.25, 0.14, 'sine', 0.04), 75);
          setTimeout(() => playTone(783.99, 0.22, 'sine', 0.045), 150);
        }
      };
    })();

    document.getElementById('musicToggle').addEventListener('click', () => AudioEngine.toggleMusic());
    document.getElementById('soundToggle').addEventListener('click', () => {
      const on = AudioEngine.toggleSfx();
      document.getElementById('soundToggle').classList.toggle('eq-active', on);
      document.getElementById('soundLabel').textContent = on ? 'SFX: ON' : 'SFX: OFF';
    });

    // =========================================================================
    // 3. DAILY FEATURED GAME + LIVE GAME THUMBNAILS, CCU & VISITS
    // =========================================================================
    const liveStatsCache = {};
    let currentFilter = 'all';

    function getDailyFeaturedGame(games) {
      const linked = games.filter(g => extractPlaceId(g.url));
      const pool = linked.length ? linked : games;
      const now = new Date();
      const localDay = Math.floor(new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime() / 86400000);
      return pool[localDay % pool.length];
    }

    function updateCountdown() {
      const now = new Date();
      const tomorrow = new Date(now.getFullYear(), now.getMonth(), now.getDate() + 1);
      const diff = Math.max(0, Math.floor((tomorrow - now) / 1000));
      const h = String(Math.floor(diff / 3600)).padStart(2, '0');
      const m = String(Math.floor((diff % 3600) / 60)).padStart(2, '0');
      const s = String(diff % 60).padStart(2, '0');
      document.getElementById('rotationCountdown').textContent = `Next in ${h}h ${m}m ${s}s`;
    }
    setInterval(updateCountdown, 1000);
    updateCountdown();

    function renderGamesAndFeatured() {
      const games = getGames();
      document.getElementById('gamesCountStat').textContent = games.length;

      const feat = getDailyFeaturedGame(games);
      const featPid = extractPlaceId(feat.url);
      const featStats = featPid ? liveStatsCache[featPid] : null;

      document.getElementById('featTitle').textContent = feat.title;
      document.getElementById('featFallbackTitle').textContent = feat.title.toUpperCase();
      document.getElementById('featDesc').textContent = feat.desc;
      document.getElementById('featRoleBadge').textContent = feat.roleLabel.toUpperCase();
      document.getElementById('featRoleText').textContent = feat.roleLabel;
      document.getElementById('featPlayBtn').href = feat.url || '#qa-moderation';

      const featBanner = document.getElementById('featBanner');
      const featFallback = document.getElementById('featFallback');
      const featIcon = document.getElementById('featIcon');

      if (featStats?.thumbUrl) {
        featBanner.src = featStats.thumbUrl;
        featBanner.classList.remove('hidden');
        featFallback.classList.add('hidden');
      } else {
        featBanner.classList.add('hidden');
        featFallback.classList.remove('hidden');
      }
      if (featStats?.iconUrl) {
        featIcon.src = featStats.iconUrl;
        featIcon.classList.remove('hidden');
      } else {
        featIcon.classList.add('hidden');
      }

      document.getElementById('featCCU').textContent = featStats?.playing != null ? featStats.playing.toLocaleString() : 'Syncing...';
      document.getElementById('featVisits').textContent = featStats?.visits != null ? formatCompact(featStats.visits) : '--';

      const grid = document.getElementById('qaGrid');
      const filtered = games.filter(g => currentFilter === 'all' || g.roles.includes(currentFilter));

      grid.innerHTML = filtered.map(g => {
        const pid = extractPlaceId(g.url);
        const st = pid ? liveStatsCache[pid] : null;
        const ccuText = st?.playing != null ? st.playing.toLocaleString() + ' CCU' : (pid ? 'Syncing CCU...' : 'Link Needed');
        const visitsText = st?.visits != null ? formatCompact(st.visits) + ' Visits' : (pid ? '-- Visits' : 'Add link in Admin');

        return `
          <div class="qa-card pro-card rounded-2xl flex flex-col justify-between sfx-hover">
            <div>
              <div class="h-44 relative overflow-hidden bg-gradient-to-br from-obsidian-850 via-obsidian-900 to-slime-950/40 flex items-center justify-center border-b border-white/[0.06]">
                ${st?.thumbUrl
                  ? `<img src="${escapeHtml(st.thumbUrl)}" alt="${escapeHtml(g.title)}" class="w-full h-full object-cover" />`
                  : `<div class="flex flex-col items-center text-center px-4">
                       <i data-lucide="gamepad-2" class="w-10 h-10 text-slime-400 mb-1"></i>
                       <span class="font-display font-black text-lg text-white">${escapeHtml(g.title.toUpperCase())}</span>
                     </div>`
                }
                <span class="absolute top-3 left-3 px-2.5 py-1 rounded-md text-[11px] font-mono font-bold bg-obsidian-950/85 text-slime-400 border border-slime-400/40 backdrop-blur-md">
                  ${escapeHtml(g.roleLabel)}
                </span>
                ${st?.iconUrl ? `<img src="${escapeHtml(st.iconUrl)}" alt="" class="absolute bottom-2.5 left-3 w-11 h-11 rounded-xl border border-slime-400/60 bg-obsidian-900 object-cover shadow-md" />` : ''}
              </div>
              <div class="p-6">
                <h3 class="font-display text-xl font-bold text-white mb-2">${escapeHtml(g.title)}</h3>
                <p class="text-gray-400 text-sm leading-relaxed mb-4">${escapeHtml(g.desc)}</p>
                <div class="grid grid-cols-2 gap-2">
                  <div class="bg-obsidian-950/80 border border-white/[0.06] rounded-xl px-3 py-2 flex items-center gap-1.5">
                    <span class="w-2 h-2 rounded-full bg-slime-400 animate-pulse shrink-0"></span>
                    <span class="font-mono text-xs text-slime-400 font-semibold truncate">${ccuText}</span>
                  </div>
                  <div class="bg-obsidian-950/80 border border-white/[0.06] rounded-xl px-3 py-2 flex items-center gap-1.5">
                    <i data-lucide="eye" class="w-3.5 h-3.5 text-cyan-400 shrink-0"></i>
                    <span class="font-mono text-xs text-gray-200 truncate">${visitsText}</span>
                  </div>
                </div>
              </div>
            </div>
            <div class="px-6 py-4 border-t border-white/[0.06] flex items-center justify-between text-xs font-mono">
              <span class="text-gray-400">${pid ? 'Place #' + pid : 'No Roblox Link Yet'}</span>
              ${g.url
                ? `<a href="${escapeHtml(g.url)}" target="_blank" rel="noopener" class="text-cyan-400 hover:underline flex items-center gap-1 sfx-click">Play Game <i data-lucide="external-link" class="w-3 h-3"></i></a>`
                : `<span class="text-amber-300">Add URL in Admin</span>`
              }
            </div>
          </div>
        `;
      }).join('');

      lucide.createIcons();
      bindCardFX();
    }

    async function syncAllRobloxGames() {
      const games = getGames();
      const placeIds = [...new Set(games.map(g => extractPlaceId(g.url)).filter(Boolean))];
      if (!placeIds.length) { renderGamesAndFeatured(); return; }

      try {
        const iconRes = await fetch(`https://thumbnails.roproxy.com/v1/places/gameicons?placeIds=${placeIds.join(',')}&returnPolicy=PlaceHolder&size=512x512&format=Png&isCircular=false`);
        const iconJson = await iconRes.json();
        (iconJson?.data || []).forEach(item => {
          const pid = String(item.targetId);
          liveStatsCache[pid] = { ...(liveStatsCache[pid] || {}), iconUrl: item.imageUrl };
          if (!liveStatsCache[pid].thumbUrl) liveStatsCache[pid].thumbUrl = item.imageUrl;
        });
      } catch {}

      const universeMap = {};
      await Promise.all(placeIds.map(async pid => {
        try {
          const res = await fetch(`https://apis.roproxy.com/universes/v1/places/${pid}/universe`);
          const data = await res.json();
          if (data?.universeId) universeMap[data.universeId] = pid;
        } catch {}
      }));

      const universeIds = Object.keys(universeMap);
      if (universeIds.length) {
        try {
          const [statsRes, thumbRes] = await Promise.all([
            fetch(`https://games.roproxy.com/v1/games?universeIds=${universeIds.join(',')}`),
            fetch(`https://thumbnails.roproxy.com/v1/games/multiget/thumbnails?universeIds=${universeIds.join(',')}&countPerUniverse=1&defaults=true&size=768x432&format=Png&isCircular=false`)
          ]);
          const statsJson = await statsRes.json();
          const thumbJson = await thumbRes.json();

          let sumCCU = 0, sumVisits = 0;
          (statsJson?.data || []).forEach(game => {
            const pid = universeMap[game.id];
            if (!pid) return;
            sumCCU += game.playing || 0;
            sumVisits += game.visits || 0;
            liveStatsCache[pid] = { ...(liveStatsCache[pid] || {}), playing: game.playing, visits: game.visits };
          });

          (thumbJson?.data || []).forEach(entry => {
            const pid = universeMap[entry.universeId];
            const url = entry?.thumbnails?.[0]?.imageUrl;
            if (pid && url) liveStatsCache[pid] = { ...(liveStatsCache[pid] || {}), thumbUrl: url };
          });

          document.getElementById('totalLiveCCU').textContent = sumCCU.toLocaleString();
          document.getElementById('totalVisitsStat').textContent = formatCompact(sumVisits);
        } catch {}
      }

      renderGamesAndFeatured();
    }

    document.getElementById('syncGamesBtn').addEventListener('click', () => {
      syncAllRobloxGames();
      AudioEngine.chime();
    });

    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-btn').forEach(b => {
          b.classList.remove('active', 'bg-slime-500', 'text-obsidian-950');
          b.classList.add('text-gray-300');
        });
        btn.classList.add('active', 'bg-slime-500', 'text-obsidian-950');
        btn.classList.remove('text-gray-300');
        currentFilter = btn.dataset.filter;
        renderGamesAndFeatured();
      });
    });

    // =========================================================================
    // 4. ANNOUNCEMENTS SYSTEM (SHARED CLOUD SYNC + REALTIME)
    // =========================================================================
    function renderAnnouncements() {
      const list = [...getAnns()].sort((a, b) => (b.pinned ? 1 : 0) - (a.pinned ? 1 : 0));
      document.getElementById('announcementCountBadge').textContent = `${list.length} Update${list.length === 1 ? '' : 's'}`;
      const pub = document.getElementById('publicAnnouncementsList');

      if (!list.length) {
        pub.innerHTML = `<div class="md:col-span-2 text-xs font-mono text-gray-400 bg-obsidian-950/60 border border-white/[0.05] rounded-xl p-4">No announcements yet. Check back soon!</div>`;
      } else {
        pub.innerHTML = list.map(a => `
          <div class="p-4 rounded-xl border ${a.pinned ? 'bg-slime-950/20 border-slime-400/40' : 'bg-obsidian-950/75 border-white/10'} space-y-1.5">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                ${a.pinned ? '<span class="px-2 py-0.5 rounded bg-slime-500 text-obsidian-950 font-mono text-[10px] font-bold">PINNED</span>' : ''}
                <span class="px-2 py-0.5 rounded bg-cyan-500/15 text-cyan-300 font-mono text-[10px] font-semibold">${escapeHtml(a.tag)}</span>
                <span class="font-display font-bold text-white text-sm">${escapeHtml(a.title)}</span>
              </div>
              <span class="font-mono text-[10px] text-gray-500">${escapeHtml(a.date)}</span>
            </div>
            <p class="text-xs sm:text-sm text-gray-300 leading-relaxed whitespace-pre-wrap">${escapeHtml(a.body)}</p>
          </div>
        `).join('');
      }

      const adm = document.getElementById('adminAnnouncementsList');
      if (adm) {
        adm.innerHTML = list.length ? list.map(a => `
          <div class="p-3.5 rounded-xl bg-obsidian-950/80 border border-white/10 flex items-start justify-between gap-3">
            <div class="space-y-1 min-w-0">
              <div class="flex items-center gap-2">
                <span class="font-mono text-[10px] text-cyan-300">[${escapeHtml(a.tag)}]</span>
                <span class="font-display font-bold text-white text-sm truncate">${escapeHtml(a.title)}</span>
                ${a.pinned ? '<span class="font-mono text-[10px] text-slime-400">(Pinned)</span>' : ''}
              </div>
              <p class="text-xs text-gray-400">${escapeHtml(a.body)}</p>
            </div>
            <div class="flex gap-1.5 shrink-0">
              <button onclick="togglePinAnn('${a.id}')" class="px-2.5 py-1 rounded-lg bg-obsidian-800 font-mono text-[10px] text-gray-300 cursor-pointer">${a.pinned ? 'Unpin' : 'Pin'}</button>
              <button onclick="deleteAnn('${a.id}')" class="px-2.5 py-1 rounded-lg bg-rose-500/20 font-mono text-[10px] text-rose-300 cursor-pointer">Delete</button>
            </div>
          </div>
        `).join('') : `<p class="font-mono text-xs text-gray-500 text-center py-3">No announcements posted yet.</p>`;
      }
    }

    window.togglePinAnn = async id => {
      const updated = getAnns().map(a => String(a.id) === String(id) ? { ...a, pinned: !a.pinned } : a);
      await savePublicSiteData({ announcements: updated });
      renderAnnouncements();
    };
    window.deleteAnn = async id => {
      const updated = getAnns().filter(a => String(a.id) !== String(id));
      await savePublicSiteData({ announcements: updated });
      renderAnnouncements();
    };

    document.getElementById('announcementForm').addEventListener('submit', async e => {
      e.preventDefault();
      const item = {
        id: String(Date.now()),
        title: document.getElementById('annTitle').value.trim(),
        tag: document.getElementById('annTag').value,
        body: document.getElementById('annBody').value.trim(),
        pinned: document.getElementById('annPinned').checked,
        date: new Date().toLocaleString()
      };
      const updated = [item, ...getAnns()];
      await savePublicSiteData({ announcements: updated });
      renderAnnouncements();

      const webhook = localStorage.getItem(WEBHOOK_KEY);
      if (webhook) {
        fetch(webhook, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            embeds: [{ title: `📢 [${item.tag}] ${item.title}`, description: item.body, color: 4906624, footer: { text: `Posted by Timmy • ${item.date}` } }]
          })
        }).catch(() => {});
      }

      AudioEngine.chime();
      e.target.reset();
    });

    // =========================================================================
    // 5. LIVE ROBLOX AVATAR (1214487291)
    // =========================================================================
    async function syncLiveRobloxAvatar() {
      const uid = TIMMY_CONFIG.robloxUserId;
      try {
        const bust = `&t=${Date.now()}`;
        const [uRes, hRes, bRes, pRes] = await Promise.all([
          fetch(`https://users.roproxy.com/v1/users/${uid}`),
          fetch(`https://thumbnails.roproxy.com/v1/users/avatar-headshot?userIds=${uid}&size=150x150&format=Png&isCircular=true${bust}`),
          fetch(`https://thumbnails.roproxy.com/v1/users/avatar?userIds=${uid}&size=352x352&format=Png&isCircular=false${bust}`),
          fetch('https://presence.roproxy.com/v1/presence/users', {
            method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ userIds: [uid] })
          })
        ]);
        const [u, h, b, p] = await Promise.all([uRes.json(), hRes.json(), bRes.json(), pRes.json()]);
        if (u?.name) {
          document.getElementById('rbxDisplayName').textContent = u.displayName || u.name;
          document.getElementById('rbxHandle').textContent = '@' + u.name;
        }
        if (h?.data?.[0]?.imageUrl) {
          const el = document.getElementById('rbxHeadshot'); el.src = h.data[0].imageUrl; el.classList.remove('hidden');
        }
        if (b?.data?.[0]?.imageUrl) {
          const el = document.getElementById('rbxFullAvatar'); el.src = b.data[0].imageUrl; el.classList.remove('hidden');
          document.getElementById('rbxAvatarFallback').classList.add('hidden');
        }
        const pType = p?.userPresences?.[0]?.userPresenceType ?? 0;
        const map = {
          0: { t: 'Offline on Roblox', c: 'bg-gray-500' },
          1: { t: 'Online on Roblox', c: 'bg-cyan-400 animate-pulse' },
          2: { t: 'In-Game Right Now', c: 'bg-slime-400 animate-ping' },
          3: { t: 'In Roblox Studio', c: 'bg-violet-400 animate-pulse' }
        };
        const st = map[pType] || map[0];
        document.getElementById('rbxPresenceText').textContent = st.t;
        document.getElementById('rbxPresenceDot').className = `w-2.5 h-2.5 rounded-full ${st.c}`;
        document.getElementById('rbxLastSynced').textContent = 'Synced ' + new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
      } catch {
        document.getElementById('rbxPresenceText').textContent = 'Roblox Profile #1214487291';
      }
    }
    document.getElementById('refreshAvatarBtn').addEventListener('click', () => { syncLiveRobloxAvatar(); AudioEngine.chime(); });

    // =========================================================================
    // 6. CONTACT INBOX, ADMIN PORTAL & CLOUD SYNC
    // =========================================================================
    function updateUnreadBadge() {
      document.getElementById('unreadNavDot').classList.toggle('hidden', !getMsgs().some(m => !m.read));
    }
    updateUnreadBadge();

    document.getElementById('copyDiscordBtn').addEventListener('click', () => {
      navigator.clipboard?.writeText(TIMMY_CONFIG.discordTag);
      const badge = document.getElementById('discordCopiedBadge');
      badge.classList.remove('opacity-0');
      AudioEngine.chime();
      setTimeout(() => badge.classList.add('opacity-0'), 1800);
    });

    document.getElementById('contactForm').addEventListener('submit', async e => {
      e.preventDefault();
      const btn = document.getElementById('contactSubmitBtn');
      btn.disabled = true;

      const newMsg = {
        sender: document.getElementById('msgSender').value.trim(),
        contact: document.getElementById('msgContact').value.trim(),
        type: document.getElementById('msgType').value,
        body: document.getElementById('msgBody').value.trim(),
        date: new Date().toLocaleString(),
        createdAt: Date.now(),
        read: false
      };

      try {
        if (isCloudEnabled && db) {
          await db.collection('messages').add(newMsg);
        } else {
          const localMsg = { id: String(Date.now()), ...newMsg };
          siteState.messages = [localMsg, ...getMsgs()];
          localStorage.setItem(MSG_KEY, JSON.stringify(siteState.messages));
          updateUnreadBadge();
        }
        AudioEngine.chime();
        document.getElementById('formSuccessMsg').classList.remove('hidden');
        e.target.reset();
      } catch (err) {
        alert('Could not send message: ' + (err.message || 'Check connection'));
      } finally {
        btn.disabled = false;
      }
    });

    // Admin UI
    const adminModal = document.getElementById('adminModal');
    const adminLoginForm = document.getElementById('adminLoginForm');
    const adminDash = document.getElementById('adminDashboard');
    const adminErr = document.getElementById('adminErrorMsg');
    const adminEmailWrap = document.getElementById('adminEmailWrap');
    const adminSignOutBtn = document.getElementById('adminSignOutBtn');
    let inboxFilter = 'all';

    if (isCloudEnabled) {
      document.getElementById('syncModeSubtitle').textContent = 'Live Cloud Sync • Updates for everyone in real time';
      document.getElementById('adminSyncBadge').textContent = 'Cloud Sync Active • Updates visible to everyone';
      adminEmailWrap.classList.remove('hidden');
      document.getElementById('adminEmailInput').required = true;
    } else {
      document.getElementById('syncModeSubtitle').textContent = 'Local Preview Mode • Configure Firebase to sync globally';
      document.getElementById('adminSyncBadge').textContent = 'Local Mode • Announcements • Inbox • Logo';
      document.getElementById('localModeNotice').classList.remove('hidden');
    }

    function unlockAdminDashboard() {
      isAdminLoggedIn = true;
      adminLoginForm.classList.add('hidden');
      adminDash.classList.remove('hidden');
      adminErr.classList.add('hidden');
      if (isCloudEnabled) adminSignOutBtn.classList.remove('hidden');
      document.getElementById('webhookInput').value = localStorage.getItem(WEBHOOK_KEY) || '';
      document.getElementById('logoUrlInput').value = siteState.customLogo && !siteState.customLogo.startsWith('data:') ? siteState.customLogo : '';
      renderAnnouncements();
      renderInbox();
      renderAdminGamesEditor();

      if (isCloudEnabled && db && !unsubMessages) {
        unsubMessages = db.collection('messages').orderBy('createdAt', 'desc').onSnapshot(snap => {
          siteState.messages = snap.docs.map(d => ({ id: d.id, ...d.data() }));
          updateUnreadBadge();
          renderInbox();
        }, err => {
          console.error('Messages listener error:', err);
        });
      }
    }

    function lockAdminDashboard() {
      isAdminLoggedIn = false;
      adminLoginForm.classList.remove('hidden');
      adminDash.classList.add('hidden');
      adminSignOutBtn.classList.add('hidden');
      if (unsubMessages) { unsubMessages(); unsubMessages = null; }
    }

    if (isCloudEnabled && auth) {
      auth.onAuthStateChanged(user => {
        if (user) unlockAdminDashboard();
        else lockAdminDashboard();
      });
    }

    const openAdmin = () => { adminModal.classList.remove('hidden'); (isCloudEnabled ? document.getElementById('adminEmailInput') : document.getElementById('adminPasswordInput')).focus(); };
    const closeAdmin = () => { adminModal.classList.add('hidden'); adminErr.classList.add('hidden'); };

    document.getElementById('openAdminNav').addEventListener('click', openAdmin);
    document.getElementById('openAdminFooter').addEventListener('click', openAdmin);
    document.getElementById('closeAdminBtn').addEventListener('click', closeAdmin);
    window.addEventListener('keydown', e => { if (e.ctrlKey && e.shiftKey && e.key.toLowerCase() === 'a') openAdmin(); });

    adminSignOutBtn.addEventListener('click', async () => {
      if (auth) await auth.signOut();
      lockAdminDashboard();
    });

    adminLoginForm.addEventListener('submit', async e => {
      e.preventDefault();
      adminErr.classList.add('hidden');
      const pass = document.getElementById('adminPasswordInput').value;

      if (isCloudEnabled && auth) {
        const email = document.getElementById('adminEmailInput').value.trim();
        try {
          await auth.signInWithEmailAndPassword(email, pass);
          AudioEngine.chime();
          unlockAdminDashboard();
        } catch (err) {
          adminErr.textContent = err.message || 'Invalid email or password.';
          adminErr.classList.remove('hidden');
          AudioEngine.click();
        }
      } else {
        if (pass === TIMMY_CONFIG.localFallbackPass) {
          AudioEngine.chime();
          unlockAdminDashboard();
        } else {
          adminErr.textContent = 'Incorrect password. Access denied.';
          adminErr.classList.remove('hidden');
          AudioEngine.click();
        }
      }
    });

    document.querySelectorAll('.admin-tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.admin-tab-btn').forEach(b => {
          b.className = 'admin-tab-btn px-4 py-2 rounded-xl bg-obsidian-800 text-gray-300 font-mono text-xs font-bold cursor-pointer';
        });
        btn.className = 'admin-tab-btn px-4 py-2 rounded-xl bg-slime-500 text-obsidian-950 font-mono text-xs font-bold cursor-pointer';
        document.querySelectorAll('.admin-tab-panel').forEach(p => p.classList.add('hidden'));
        document.getElementById(btn.dataset.adminTab).classList.remove('hidden');
      });
    });

    function renderAdminGamesEditor() {
      const games = getGames();
      document.getElementById('adminGamesEditor').innerHTML = games.map((g, i) => `
        <div class="flex flex-col sm:flex-row sm:items-center gap-2 bg-obsidian-900 border border-white/10 rounded-xl p-2.5">
          <span class="font-display font-bold text-xs text-white sm:w-44 truncate">${escapeHtml(g.title)}</span>
          <input type="url" value="${escapeHtml(g.url)}" placeholder="https://www.roblox.com/games/..." data-game-idx="${i}"
                 class="admin-game-url flex-1 bg-obsidian-950 border border-white/10 rounded-lg px-3 py-1.5 text-xs text-white focus:outline-none focus:border-slime-400" />
          <button type="button" onclick="saveSingleGameUrl(${i})" class="px-3 py-1.5 rounded-lg bg-slime-500 text-obsidian-950 font-mono text-[11px] font-bold cursor-pointer">Save &amp; Sync</button>
        </div>
      `).join('');
    }

    window.saveSingleGameUrl = async idx => {
      const input = document.querySelector(`.admin-game-url[data-game-idx="${idx}"]`);
      const games = structuredClone(getGames());
      games[idx].url = input.value.trim();
      await savePublicSiteData({ games });
      syncAllRobloxGames();
      AudioEngine.chime();
    };

    document.getElementById('resetGamesBtn').addEventListener('click', async () => {
      await savePublicSiteData({ games: structuredClone(DEFAULT_GAMES) });
      renderAdminGamesEditor();
      syncAllRobloxGames();
    });

    // Logo upload (compressed) & URL setter
    document.getElementById('logoFileInput').addEventListener('change', async e => {
      const file = e.target.files?.[0];
      if (!file) return;
      try {
        showAdminStatus('Compressing & uploading logo...');
        const compressedUrl = await compressImageToDataUrl(file);
        await savePublicSiteData({ customLogo: compressedUrl });
        applyLogoImages();
        AudioEngine.chime();
      } catch (err) {
        showAdminStatus('Logo upload failed: ' + err.message, true);
      }
      e.target.value = '';
    });

    document.getElementById('saveLogoUrlBtn').addEventListener('click', async () => {
      const url = document.getElementById('logoUrlInput').value.trim();
      await savePublicSiteData({ customLogo: url });
      applyLogoImages();
      AudioEngine.chime();
    });

    document.getElementById('resetLogoBtn').addEventListener('click', async () => {
      document.getElementById('logoUrlInput').value = '';
      await savePublicSiteData({ customLogo: '' });
      applyLogoImages();
    });

    document.getElementById('saveWebhookBtn').addEventListener('click', () => {
      const url = document.getElementById('webhookInput').value.trim();
      url ? localStorage.setItem(WEBHOOK_KEY, url) : localStorage.removeItem(WEBHOOK_KEY);
      showAdminStatus('Discord webhook saved to your browser.');
      AudioEngine.chime();
    });

    // Inbox filters & actions
    document.querySelectorAll('.inbox-filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        inboxFilter = btn.dataset.inboxFilter;
        document.querySelectorAll('.inbox-filter-btn').forEach(b => b.className = 'inbox-filter-btn px-3 py-1.5 rounded-lg bg-obsidian-800 text-gray-300 font-mono text-xs font-bold cursor-pointer');
        btn.className = 'inbox-filter-btn px-3 py-1.5 rounded-lg bg-slime-500 text-obsidian-950 font-mono text-xs font-bold cursor-pointer';
        renderInbox();
      });
    });
    document.getElementById('inboxSearch').addEventListener('input', renderInbox);
    document.getElementById('exportMsgsBtn').addEventListener('click', () => {
      const blob = new Blob([JSON.stringify(getMsgs(), null, 2)], { type: 'application/json' });
      const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = 'timmy-messages.json'; a.click();
    });
    document.getElementById('clearMsgsBtn').addEventListener('click', async () => {
      if (!confirm('Delete all messages?')) return;
      if (isCloudEnabled && db) {
        const batch = db.batch();
        getMsgs().forEach(m => batch.delete(db.collection('messages').doc(String(m.id))));
        await batch.commit();
      } else {
        siteState.messages = [];
        localStorage.setItem(MSG_KEY, '[]');
        updateUnreadBadge();
        renderInbox();
      }
    });

    function renderInbox() {
      const container = document.getElementById('adminMessagesList');
      if (!container) return;
      const q = document.getElementById('inboxSearch').value.toLowerCase();
      let list = getMsgs();
      if (inboxFilter === 'unread') list = list.filter(m => !m.read);
      if (q) list = list.filter(m => (m.sender + m.contact + m.body + m.type).toLowerCase().includes(q));
      container.innerHTML = list.length ? list.map(m => `
        <div class="p-4 rounded-2xl border ${m.read ? 'bg-obsidian-950/60 border-white/10' : 'bg-slime-950/20 border-slime-400/40'} space-y-2">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              ${!m.read ? '<span class="px-2 py-0.5 rounded bg-slime-500 text-obsidian-950 font-mono text-[10px] font-bold">NEW</span>' : ''}
              <span class="font-display font-bold text-white">${escapeHtml(m.sender)}</span>
              <span class="font-mono text-xs text-cyan-400">(${escapeHtml(m.contact)})</span>
            </div>
            <span class="font-mono text-[10px] text-gray-500">${escapeHtml(m.date)}</span>
          </div>
          <div class="font-mono text-[11px] text-slime-400">${escapeHtml(m.type)}</div>
          <p class="text-sm text-gray-200 whitespace-pre-wrap">${escapeHtml(m.body)}</p>
          <div class="flex justify-end gap-2 pt-1">
            <button onclick="toggleReadMsg('${m.id}')" class="px-2.5 py-1 rounded-lg bg-obsidian-800 font-mono text-[11px] text-gray-300 cursor-pointer">${m.read ? 'Mark Unread' : 'Mark Read'}</button>
            <button onclick="deleteMsg('${m.id}')" class="px-2.5 py-1 rounded-lg bg-rose-500/20 font-mono text-[11px] text-rose-300 cursor-pointer">Delete</button>
          </div>
        </div>
      `).join('') : `<div class="text-center py-8 text-xs font-mono text-gray-500 border border-dashed border-white/10 rounded-2xl">No messages found.</div>`;
    }

    window.toggleReadMsg = async id => {
      const target = getMsgs().find(m => String(m.id) === String(id));
      if (!target) return;
      if (isCloudEnabled && db) {
        await db.collection('messages').doc(String(id)).update({ read: !target.read });
      } else {
        siteState.messages = getMsgs().map(m => String(m.id) === String(id) ? { ...m, read: !m.read } : m);
        localStorage.setItem(MSG_KEY, JSON.stringify(siteState.messages));
        updateUnreadBadge();
        renderInbox();
      }
    };

    window.deleteMsg = async id => {
      if (isCloudEnabled && db) {
        await db.collection('messages').doc(String(id)).delete();
      } else {
        siteState.messages = getMsgs().filter(m => String(m.id) !== String(id));
        localStorage.setItem(MSG_KEY, JSON.stringify(siteState.messages));
        updateUnreadBadge();
        renderInbox();
      }
    };

    // Real-time public listener (runs for ALL visitors!)
    function startCloudPublicListener() {
      if (!isCloudEnabled || !db) return;
      let lastPlaceSig = getGames().map(g => g.url).join('|');

      db.collection('site').doc('public').onSnapshot(doc => {
        if (!doc.exists) return;
        const data = doc.data() || {};

        if (Array.isArray(data.announcements)) {
          siteState.announcements = data.announcements;
          localStorage.setItem(ANN_KEY, JSON.stringify(siteState.announcements));
          renderAnnouncements();
        }
        if (typeof data.logoDataUrl === 'string') {
          siteState.customLogo = data.logoDataUrl;
          siteState.customLogo ? localStorage.setItem(LOGO_KEY, siteState.customLogo) : localStorage.removeItem(LOGO_KEY);
          applyLogoImages();
        }
        if (Array.isArray(data.games) && data.games.length) {
          siteState.games = data.games;
          localStorage.setItem(GAMES_KEY, JSON.stringify(siteState.games));
          const newSig = siteState.games.map(g => g.url).join('|');
          if (newSig !== lastPlaceSig) {
            lastPlaceSig = newSig;
            syncAllRobloxGames();
          } else {
            renderGamesAndFeatured();
          }
          if (isAdminLoggedIn) renderAdminGamesEditor();
        }
      }, err => {
        console.error('Public cloud sync error:', err);
      });
    }

    // =========================================================================
    // 7. VISUAL EFFECTS, TYPING, SCROLL, PARTICLES
    // =========================================================================
    function bindCardFX() {
      let lastHover = 0;
      document.querySelectorAll('.pro-card').forEach(card => {
        if (card.dataset.fxBound) return;
        card.dataset.fxBound = '1';
        card.addEventListener('mousemove', e => {
          const r = card.getBoundingClientRect();
          const x = e.clientX - r.left, y = e.clientY - r.top;
          card.style.setProperty('--mouse-x', `${x}px`);
          card.style.setProperty('--mouse-y', `${y}px`);
          card.style.transform = `perspective(900px) rotateX(${((y / r.height) - 0.5) * -5}deg) rotateY(${((x / r.width) - 0.5) * 5}deg) translateY(-3px)`;
        });
        card.addEventListener('mouseleave', () => { card.style.transform = ''; });
      });
      document.querySelectorAll('.sfx-hover').forEach(el => {
        if (el.dataset.sfxH) return; el.dataset.sfxH = '1';
        el.addEventListener('mouseenter', () => { if (Date.now() - lastHover > 65) { AudioEngine.hover(); lastHover = Date.now(); } });
      });
      document.querySelectorAll('.sfx-click').forEach(el => {
        if (el.dataset.sfxC) return; el.dataset.sfxC = '1';
        el.addEventListener('click', () => AudioEngine.click());
      });
    }
    bindCardFX();

    document.getElementById('mobileMenuBtn').addEventListener('click', () => document.getElementById('mobileMenu').classList.toggle('hidden'));
    document.querySelectorAll('.mobile-link').forEach(l => l.addEventListener('click', () => document.getElementById('mobileMenu').classList.add('hidden')));
    window.addEventListener('scroll', () => {
      const h = document.documentElement.scrollHeight - window.innerHeight;
      document.getElementById('scrollProgress').style.width = (h > 0 ? (window.scrollY / h) * 100 : 0) + '%';
    });

    const roles = ['Game Moderator', 'Game QA Tester', 'Beginner Dev (Not For Hire)', 'Exploit Spotter'];
    const typedEl = document.getElementById('typedRole');
    let rIdx = 0, cIdx = 0, del = false;
    (function typeLoop() {
      const cur = roles[rIdx];
      typedEl.textContent = del ? cur.slice(0, cIdx--) : cur.slice(0, cIdx++);
      let wait = del ? 40 : 75;
      if (!del && cIdx > cur.length) { del = true; wait = 1550; }
      else if (del && cIdx < 0) { del = false; rIdx = (rIdx + 1) % roles.length; cIdx = 0; wait = 350; }
      setTimeout(typeLoop, wait);
    })();

    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => { if (entry.isIntersecting) entry.target.classList.add('visible'); });
    }, { threshold: 0.1 });
    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

    const canvas = document.getElementById('bgParticles'), c = canvas.getContext('2d');
    const resize = () => { canvas.width = window.innerWidth; canvas.height = window.innerHeight; };
    window.addEventListener('resize', resize); resize();
    const particles = Array.from({ length: Math.min(50, Math.floor(window.innerWidth / 28)) }, (_, i) => ({
      x: Math.random() * canvas.width, y: Math.random() * canvas.height,
      vx: (Math.random() - 0.5) * 0.45, vy: (Math.random() - 0.5) * 0.45,
      r: Math.random() * 1.8 + 0.7, color: i % 2 === 0 ? 'rgba(57, 255, 122, 0.55)' : 'rgba(6, 182, 212, 0.5)'
    }));
    (function draw() {
      c.clearRect(0, 0, canvas.width, canvas.height);
      particles.forEach((p, idx) => {
        p.x += p.vx; p.y += p.vy;
        if (p.x < 0 || p.x > canvas.width) p.vx *= -1;
        if (p.y < 0 || p.y > canvas.height) p.vy *= -1;
        c.beginPath(); c.arc(p.x, p.y, p.r, 0, Math.PI * 2); c.fillStyle = p.color; c.fill();
        for (let j = idx + 1; j < particles.length; j++) {
          const p2 = particles[j], d = Math.hypot(p.x - p2.x, p.y - p2.y);
          if (d < 120) {
            c.beginPath(); c.strokeStyle = `rgba(57, 255, 122, ${(1 - d / 120) * 0.12})`;
            c.lineWidth = 0.7; c.moveTo(p.x, p.y); c.lineTo(p2.x, p2.y); c.stroke();
          }
        }
      });
      requestAnimationFrame(draw);
    })();

    // Initial Load
    startCloudPublicListener();
    renderAnnouncements();
    renderGamesAndFeatured();
    syncAllRobloxGames();
    syncLiveRobloxAvatar();
    setInterval(syncAllRobloxGames, 60000);
    setInterval(syncLiveRobloxAvatar, 45000);
  </script>
</body>
</html>
```

---

### How to turn on Global Sync (2-minute free setup)

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a free project (no credit card needed).
2. Click **Add app (`</>`)** to register a Web App, then copy the `firebaseConfig` values (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`) into `TIMMY_CONFIG.firebase` in the HTML file.
3. In Firebase Console:
   - Go to **Authentication → Sign-in method** → enable **Email/Password**, then go to **Users → Add user** and create your admin login email & password. *(Keep public self-signup disabled or lock the rule to your email below.)*
   - Go to **Firestore Database → Create database** (Production mode).
4. Open **Firestore Database → Rules** and paste these rules (replace `YOUR_ADMIN_EMAIL` with the email you just created so nobody else can ever write to your announcements/logo or read your inbox):

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /site/public {
      allow read: if true;
      allow write: if request.auth != null && request.auth.token.email == "YOUR_ADMIN_EMAIL";
    }
    match /messages/{msgId} {
      allow create: if true;
      allow read, update, delete: if request.auth != null && request.auth.token.email == "YOUR_ADMIN_EMAIL";
    }
  }
}
