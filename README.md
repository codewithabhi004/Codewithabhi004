<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>⚡ CYBER NEON EDITION • codewithabhi004/README.md</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter, Orbitron & Fira Code -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600;700&family=Inter:wght@400;500;600;700;800;900&family=Orbitron:wght@600;700;800;900&display=swap" rel="stylesheet" />

  <style>
    /* =========================================================================
       EXCLUSIVELY CYBER NEON DESIGN TOKENS (#03050F, #00F0FF, #B026FF, #FF007F)
       ========================================================================= */
    :root {
      --cyber-black: #03050F;
      --cyber-panel: #050816;
      --electric-cyan: #00F0FF;
      --neon-purple: #B026FF;
      --plasma-pink: #FF007F;
      --text-main: #F8FAFC;
      --text-muted: #CBD5E1;
    }

    * {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--cyber-black);
      color: var(--text-main);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      overflow-x: hidden;
      scroll-behavior: smooth;
    }

    .font-cyber {
      font-family: 'Orbitron', sans-serif;
    }

    .font-mono-code {
      font-family: 'Fira Code', monospace;
    }

    /* CRT Scanline Overlay */
    .cyber-scanlines {
      position: fixed;
      inset: 0;
      z-index: 40;
      pointer-events: none;
      background:
        linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.28) 50%),
        linear-gradient(90deg, rgba(255, 0, 127, 0.03), rgba(0, 240, 255, 0.02), rgba(176, 38, 255, 0.03));
      background-size: 100% 3px, 6px 100%;
    }

    /* Electric Neon Text Glows */
    .glow-cyan {
      color: #00F0FF;
      text-shadow: 0 0 12px rgba(0, 240, 255, 0.7), 0 0 28px rgba(0, 240, 255, 0.4);
    }

    .glow-purple {
      color: #B026FF;
      text-shadow: 0 0 12px rgba(176, 38, 255, 0.75), 0 0 28px rgba(176, 38, 255, 0.4);
    }

    .glow-pink {
      color: #FF007F;
      text-shadow: 0 0 12px rgba(255, 0, 127, 0.75), 0 0 28px rgba(255, 0, 127, 0.4);
    }

    /* Grand Cyber Neon HUD Panel */
    .neon-hud-box {
      background: linear-gradient(150deg, rgba(9, 14, 36, 0.94), rgba(3, 5, 15, 0.98));
      border: 1px solid rgba(0, 240, 255, 0.38);
      box-shadow:
        0 0 35px rgba(0, 240, 255, 0.09),
        inset 0 0 28px rgba(176, 38, 255, 0.08);
      backdrop-filter: blur(16px);
      position: relative;
      transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
    }

    .neon-hud-box:hover {
      border-color: rgba(0, 240, 255, 0.75);
      box-shadow:
        0 0 42px rgba(0, 240, 255, 0.18),
        0 0 24px rgba(176, 38, 255, 0.16),
        inset 0 0 28px rgba(0, 240, 255, 0.08);
    }

    /* HUD Corner Brackets */
    .corner-tl {
      position: absolute;
      top: -1px;
      left: -1px;
      width: 22px;
      height: 22px;
      border-top: 3px solid #00F0FF;
      border-left: 3px solid #00F0FF;
      border-top-left-radius: 16px;
      pointer-events: none;
    }

    .corner-tr {
      position: absolute;
      top: -1px;
      right: -1px;
      width: 22px;
      height: 22px;
      border-top: 3px solid #B026FF;
      border-right: 3px solid #B026FF;
      border-top-right-radius: 16px;
      pointer-events: none;
    }

    .corner-bl {
      position: absolute;
      bottom: -1px;
      left: -1px;
      width: 22px;
      height: 22px;
      border-bottom: 3px solid #B026FF;
      border-left: 3px solid #B026FF;
      border-bottom-left-radius: 16px;
      pointer-events: none;
    }

    .corner-br {
      position: absolute;
      bottom: -1px;
      right: -1px;
      width: 22px;
      height: 22px;
      border-bottom: 3px solid #FF007F;
      border-right: 3px solid #FF007F;
      border-bottom-right-radius: 16px;
      pointer-events: none;
    }

    /* Large Featured Project Card */
    .neon-project-card {
      background: linear-gradient(165deg, rgba(11, 18, 44, 0.95), rgba(3, 5, 15, 0.99));
      border: 1px solid rgba(0, 240, 255, 0.34);
      box-shadow: 0 10px 36px rgba(0, 0, 0, 0.65);
      transition: all 0.32s cubic-bezier(0.22, 1, 0.36, 1);
      position: relative;
      overflow: hidden;
    }

    .neon-project-card::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 3px;
      background: linear-gradient(90deg, #00F0FF, #B026FF, #FF007F);
    }

    .neon-project-card:hover {
      transform: translateY(-6px);
      border-color: #FF007F;
      box-shadow:
        0 18px 46px rgba(0, 0, 0, 0.8),
        0 0 32px rgba(255, 0, 127, 0.32),
        0 0 22px rgba(176, 38, 255, 0.25);
    }

    /* Animated Neon Laser Divider Line */
    @keyframes laserSweep {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .cyber-laser-divider {
      height: 3px;
      width: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, transparent, #00F0FF, #B026FF, #FF007F, #00F0FF, transparent);
      background-size: 200% 200%;
      animation: laserSweep 3.5s linear infinite;
      box-shadow: 0 0 18px rgba(0, 240, 255, 0.65), 0 0 28px rgba(176, 38, 255, 0.45);
    }

    /* Pulsing Neon Copy Button */
    @keyframes copyPulse {
      0%, 100% {
        box-shadow:
          0 0 18px rgba(0, 240, 255, 0.65),
          0 0 34px rgba(176, 38, 255, 0.45),
          0 0 46px rgba(255, 0, 127, 0.35);
      }
      50% {
        box-shadow:
          0 0 28px rgba(0, 240, 255, 0.95),
          0 0 48px rgba(176, 38, 255, 0.75),
          0 0 64px rgba(255, 0, 127, 0.6);
      }
    }

    .btn-copy-neon {
      animation: copyPulse 2.2s infinite ease-in-out;
    }

    /* Waving Hand Keyframes */
    @keyframes cyberWaveHand {
      0%, 100% { transform: rotate(0deg); }
      15% { transform: rotate(16deg); }
      30% { transform: rotate(-10deg); }
      45% { transform: rotate(16deg); }
      60% { transform: rotate(-6deg); }
      75% { transform: rotate(12deg); }
    }

    .animate-wave-hand {
      display: inline-block;
      transform-origin: 70% 70%;
      animation: cyberWaveHand 2.2s infinite ease-in-out;
    }

    /* Grand Section Title Banner */
    .cyber-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      padding: 16px 24px;
      border-radius: 18px;
      background: linear-gradient(90deg, rgba(0, 240, 255, 0.14), rgba(176, 38, 255, 0.12), rgba(255, 0, 127, 0.1));
      border: 1px solid rgba(0, 240, 255, 0.42);
      box-shadow: 0 0 28px rgba(0, 240, 255, 0.12);
      margin-bottom: 28px;
    }

    /* Expandable Drawer */
    details.cyber-drawer {
      border: 1px solid rgba(176, 38, 255, 0.55);
      border-radius: 20px;
      background: rgba(5, 8, 22, 0.94);
      overflow: hidden;
      transition: all 0.3s ease;
    }

    details.cyber-drawer:hover {
      border-color: #00F0FF;
      box-shadow: 0 0 30px rgba(0, 240, 255, 0.2);
    }

    details.cyber-drawer summary {
      list-style: none;
      cursor: pointer;
      user-select: none;
    }

    details.cyber-drawer summary::-webkit-details-marker {
      display: none;
    }

    /* Raw Markdown Syntax Highlighting */
    .tok-tag { color: #00F0FF; }
    .tok-attr { color: #B026FF; }
    .tok-str { color: #FF007F; }
    .tok-head { color: #00F0FF; font-weight: 800; text-shadow: 0 0 10px rgba(0, 240, 255, 0.45); }
    .tok-bold { color: #FF007F; font-weight: 700; }
    .tok-comm { color: #64748B; font-style: italic; }
    .tok-quot { color: #C084FC; }

    /* Custom Cyber Scrollbar */
    ::-webkit-scrollbar {
      width: 10px;
      height: 10px;
    }
    ::-webkit-scrollbar-track {
      background: #03050F;
    }
    ::-webkit-scrollbar-thumb {
      background: linear-gradient(180deg, #00F0FF, #B026FF, #FF007F);
      border-radius: 999px;
    }
  </style>
</head>
<body class="min-h-screen relative selection:bg-[#00F0FF] selection:text-[#03050F]">

  <!-- =========================================================================
       FULL-SCREEN HTML5 CANVAS: 3D CYBER-GRID + FLOATING NEON ENERGY WAVES
       ========================================================================= -->
  <canvas id="cyberVoidCanvas" class="fixed inset-0 w-full h-full pointer-events-none z-0"></canvas>

  <!-- CRT Scanline Overlay -->
  <div class="cyber-scanlines"></div>

  <!-- =========================================================================
       1. STICKY CYBER NEON HUD TOP BAR
       ========================================================================= -->
  <header class="sticky top-0 z-50 px-3 sm:px-6 pt-3 pb-2">
    <div class="max-w-7xl mx-auto rounded-2xl border-2 border-[#00F0FF]/50 bg-[#03050F]/90 backdrop-blur-2xl px-4 sm:px-7 py-3.5 shadow-[0_0_40px_rgba(0,240,255,0.22)]">
      <div class="flex flex-col xl:flex-row items-center justify-between gap-4">

        <!-- Glowing Cyber Neon Edition Badge -->
        <div class="flex items-center gap-3.5 text-center sm:text-left">
          <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-[#00F0FF]/25 via-[#B026FF]/25 to-[#FF007F]/25 border border-[#00F0FF]/70 flex items-center justify-center shrink-0 shadow-[0_0_22px_rgba(0,240,255,0.45)]">
            <span class="text-2xl">⚡</span>
          </div>
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-0.5 rounded-full bg-[#B026FF]/20 border border-[#B026FF]/60 mb-1">
              <span class="w-2 h-2 rounded-full bg-[#00F0FF] animate-ping"></span>
              <span class="font-cyber text-[11px] sm:text-xs font-extrabold tracking-widest text-[#00F0FF]">
                CYBER NEON EDITION • codewithabhi004/README.md
              </span>
            </div>
            <h1 class="font-cyber text-sm sm:text-base md:text-lg font-black tracking-wider text-white uppercase">
              ABHISHEK UPADHAYAY <span class="glow-pink">//</span> <span class="glow-cyan">ULTRA PROFILE STUDIO</span>
            </h1>
          </div>
        </div>

        <!-- View Toggle Tabs & Huge Glowing Copy Button -->
        <div class="flex flex-wrap items-center justify-center gap-3 w-full xl:w-auto">
          <div class="inline-flex p-1.5 rounded-xl bg-[#050816] border border-[#00F0FF]/40 shadow-inner">
            <button id="btnTabPreview"
                    onclick="toggleWorkspaceView('preview')"
                    class="px-4 sm:px-6 py-2.5 rounded-lg font-cyber text-xs sm:text-sm font-extrabold tracking-wide transition-all cursor-pointer bg-gradient-to-r from-[#00F0FF]/30 via-[#B026FF]/30 to-[#FF007F]/25 text-[#00F0FF] border border-[#00F0FF]/80 shadow-[0_0_18px_rgba(0,240,255,0.4)]">
              ⚡ Live Cyber Preview
            </button>
            <button id="btnTabRaw"
                    onclick="toggleWorkspaceView('raw')"
                    class="px-4 sm:px-6 py-2.5 rounded-lg font-cyber text-xs sm:text-sm font-extrabold tracking-wide transition-all cursor-pointer text-slate-400 hover:text-[#FF007F]">
              💻 Raw README.md Code
            </button>
          </div>

          <button onclick="copyCyberReadme()"
                  class="btn-copy-neon px-6 sm:px-8 py-3 rounded-xl font-cyber text-xs sm:text-sm font-black tracking-wider uppercase bg-gradient-to-r from-[#00F0FF] via-[#B026FF] to-[#FF007F] text-[#03050F] hover:brightness-110 transition-all cursor-pointer flex items-center gap-2.5">
            <span>📋 Copy README.md</span>
          </button>
        </div>

      </div>
    </div>
  </header>

  <!-- Instant Toast Notification -->
  <div id="neonCopyToast"
       class="fixed bottom-6 right-6 z-50 transform translate-y-32 opacity-0 pointer-events-none transition-all duration-300 max-w-md rounded-2xl border-2 border-[#00F0FF] bg-[#03050F]/95 px-6 py-4 shadow-[0_0_45px_rgba(0,240,255,0.6),0_0_25px_rgba(255,0,127,0.4)] backdrop-blur-xl">
    <div class="flex items-center gap-4">
      <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-[#00F0FF]/25 to-[#FF007F]/25 border border-[#00F0FF] flex items-center justify-center text-2xl shrink-0">
        ⚡
      </div>
      <div>
        <div class="font-cyber text-sm sm:text-base font-black glow-cyan">
          Copied Cyber Neon README.md!
        </div>
        <div class="text-xs font-mono-code text-slate-300 mt-0.5">
          Ready to paste into <span class="text-[#FF007F] font-bold">github.com/codewithabhi004</span>
        </div>
      </div>
    </div>
  </div>

  <!-- =========================================================================
       PANORAMIC MAX-W-7XL STUDIO CONTAINER
       ========================================================================= -->
  <main class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-10">

    <!-- =======================================================================
         VIEW 1: ⚡ LIVE CYBER PREVIEW
         ======================================================================= -->
    <div id="viewLivePreview" class="space-y-10 sm:space-y-14">

      <!-- Main Cyber Repository Frame -->
      <div class="rounded-3xl border-2 border-[#00F0FF]/50 bg-[#050816]/85 backdrop-blur-2xl overflow-hidden shadow-[0_0_75px_rgba(0,240,255,0.16)]">

        <!-- Repo Window Titlebar -->
        <div class="px-6 sm:px-9 py-4 border-b border-[#00F0FF]/35 bg-[#03050F]/95 flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-3 font-mono-code text-sm sm:text-base">
            <div class="flex items-center gap-2 mr-2">
              <span class="w-3.5 h-3.5 rounded-full bg-[#FF007F] shadow-[0_0_12px_#FF007F]"></span>
              <span class="w-3.5 h-3.5 rounded-full bg-[#B026FF] shadow-[0_0_12px_#B026FF]"></span>
              <span class="w-3.5 h-3.5 rounded-full bg-[#00F0FF] shadow-[0_0_12px_#00F0FF]"></span>
            </div>
            <span class="text-slate-400">github.com /</span>
            <span class="text-[#00F0FF] font-bold">codewithabhi004</span>
            <span class="text-slate-400">/</span>
            <span class="text-[#FF007F] font-bold">README.md</span>
          </div>
          <div class="flex items-center gap-2.5">
            <span class="px-3.5 py-1 rounded-full text-xs font-cyber font-bold bg-[#B026FF]/20 text-[#00F0FF] border border-[#00F0FF]/45">
              100% CYBER NEON LOCKED
            </span>
          </div>
        </div>

        <!-- Panoramic Inner Canvas -->
        <div class="p-5 sm:p-9 lg:p-12 space-y-12 sm:space-y-16">

          <!-- =================================================================
               2. MASSIVE ANIMATED HERO BANNER
               ================================================================= -->
          <section class="space-y-7">
            <!-- Full-Width Animated Cyber-Wave & Particle Canvas Behind Capsule-Render Header -->
            <div id="heroBannerFrame" class="relative rounded-3xl overflow-hidden border-2 border-[#00F0FF]/60 bg-[#03050F] shadow-[0_0_55px_rgba(0,240,255,0.28),0_0_35px_rgba(176,38,255,0.25)]">
              <canvas id="heroWaveCanvas" class="absolute inset-0 w-full h-full pointer-events-none"></canvas>
              <div class="relative z-10">
                <img src="https://capsule-render.vercel.app/api?type=waving&color=0:03050F,50:B026FF,100:00F0FF&height=280&section=header&text=Abhishek%20Upadhayay&fontColor=00F0FF&fontSize=56&fontAlignY=38&desc=Full-Stack%20Developer%20%E2%80%A2%20BCA%20Student%20%E2%80%A2%20AI%20Enthusiast&descAlignY=60&descSize=22&animation=twinkling"
                     alt="Abhishek Upadhayay Cyber Neon Waving Header"
                     class="w-full h-auto block"
                     onerror="this.style.display='none'; document.getElementById('heroBannerFallback').style.display='flex';" />
                <div id="heroBannerFallback" class="hidden flex-col items-center justify-center py-20 px-6 text-center">
                  <h2 class="font-cyber text-4xl sm:text-6xl font-black glow-cyan tracking-wider">
                    Abhishek Upadhayay
                  </h2>
                  <p class="font-mono-code text-lg sm:text-2xl glow-pink mt-4 font-bold">
                    Full-Stack Developer • BCA Student • AI Enthusiast
                  </p>
                </div>
              </div>
            </div>

            <!-- Live Animated Typing Terminal Subtitle -->
            <div class="flex flex-col items-center justify-center px-2">
              <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=30&pause=1000&color=00F0FF&center=true&vCenter=true&width=980&height=65&lines=Aspiring+Full-Stack+Developer;Web+Developer+%7C+BCA+Student;AI+%26+Chatbot+Enthusiast;Building+Projects+%26+Learning+Every+Day"
                   alt="Live Typing Terminal Subtitle"
                   class="max-w-full h-auto"
                   onerror="this.style.display='none'; document.getElementById('typingTerminalFallback').style.display='flex';" />
              <div id="typingTerminalFallback" class="hidden items-center gap-2 px-6 py-3 rounded-2xl bg-[#03050F] border border-[#00F0FF]/50 font-mono-code text-lg sm:text-2xl font-bold glow-cyan">
                <span class="text-[#FF007F]">&gt;_</span>
                <span id="jsTypingText">Aspiring Full-Stack Developer</span>
                <span class="animate-pulse text-[#FF007F]">|</span>
              </div>
            </div>

            <!-- Glowing Neon Social & Counter Badges -->
            <div class="flex flex-wrap items-center justify-center gap-3.5 sm:gap-5">
              <a href="https://codewithabhi004.github.io/" target="_blank" rel="noopener"
                 class="transition-transform hover:scale-105 rounded-xl overflow-hidden shadow-[0_0_24px_rgba(0,240,255,0.45)]">
                <img src="https://img.shields.io/badge/LIVE_PORTFOLIO-00F0FF?style=for-the-badge&logo=google-chrome&logoColor=03050F" alt="Live Portfolio" class="h-10 sm:h-11" />
              </a>
              <a href="https://github.com/codewithabhi004" target="_blank" rel="noopener"
                 class="transition-transform hover:scale-105 rounded-xl overflow-hidden shadow-[0_0_24px_rgba(176,38,255,0.45)]">
                <img src="https://img.shields.io/badge/GITHUB-03050F?style=for-the-badge&logo=github&logoColor=00F0FF" alt="GitHub" class="h-10 sm:h-11 border border-[#00F0FF]/60 rounded-xl" />
              </a>
              <a href="https://instagram.com/ig.abhishek21" target="_blank" rel="noopener"
                 class="transition-transform hover:scale-105 rounded-xl overflow-hidden shadow-[0_0_24px_rgba(255,0,127,0.45)]">
                <img src="https://img.shields.io/badge/INSTAGRAM_%40ig.abhishek21-FF007F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram @ig.abhishek21" class="h-10 sm:h-11" />
              </a>
              <div class="rounded-xl overflow-hidden shadow-[0_0_24px_rgba(0,240,255,0.35)]">
                <img src="https://komarev.com/ghpvc/?username=codewithabhi004&label=PROFILE%20VIEWS&color=00F0FF&style=for-the-badge" alt="Profile Views Counter" class="h-10 sm:h-11" />
              </div>
            </div>

            <!-- Animated Neon Laser Divider Line -->
            <div class="cyber-laser-divider"></div>
          </section>

          <!-- =================================================================
               3. GRAND "ABOUT ME" & DEVELOPER TERMINAL SPLIT SECTION
               ============
