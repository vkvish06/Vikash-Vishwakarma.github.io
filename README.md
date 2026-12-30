# Vikash-Vishwakarma.github.io
<!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Vikash Vishwakarma | Digital Compute-in-Memory &amp; Edge AI Hardware</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'ui-monospace', 'monospace']
          }
        }
      }
    };
  </script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap');
    body { font-family: 'Inter', system-ui, sans-serif; }
    .circuit-bg {
      background-image: radial-gradient(circle at 1px 1px, rgba(34, 211, 238, 0.14) 1px, transparent 0);
      background-size: 28px 28px;
    }
    .bus-flow {
      stroke-dasharray: 8 6;
      animation: flowDash 0.85s linear infinite;
    }
    @keyframes flowDash {
      to { stroke-dashoffset: -28; }
    }
    @media print {
      .no-print { display: none !important; }
      body { background: #fff !important; color: #000 !important; }
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 antialiased selection:bg-cyan-500/30">

  <!-- Navigation -->
  <header class="sticky top-0 z-50 backdrop-blur-md bg-slate-950/90 border-b border-slate-800/80 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
      <a href="#top" class="flex items-center gap-2.5 font-bold tracking-tight text-white">
        <span class="w-8 h-8 rounded-lg bg-gradient-to-br from-cyan-400 to-blue-600 flex items-center justify-center text-slate-950 font-extrabold text-sm">VV</span>
        <span>Vikash Vishwakarma</span>
      </a>
      <nav class="hidden lg:flex items-center gap-6 text-sm text-slate-300">
        <a href="#simulator" class="hover:text-cyan-400 transition">SoC Simulator</a>
        <a href="#videos" class="hover:text-cyan-400 transition">SoC Videos</a>
        <a href="#learn-cim" class="hover:text-cyan-400 transition font-semibold text-cyan-300">CIM Academy</a>
        <a href="#architectures" class="hover:text-cyan-400 transition">Architectures</a>
        <a href="#publications" class="hover:text-cyan-400 transition">Publications</a>
        <a href="#contact" class="hover:text-cyan-400 transition">Contact</a>
      </nav>
      <div class="flex items-center gap-2">
        <button onclick="VoiceStudio.test()" class="px-3 py-1.5 rounded-lg bg-cyan-500/15 hover:bg-cyan-500/25 border border-cyan-500/40 text-cyan-300 text-xs font-semibold">
          Test Voice
        </button>
        <button onclick="exportFullSiteHTML()" class="px-3 py-1.5 rounded-lg bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-xs font-bold">
          Export index.html
        </button>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <section id="top" class="relative circuit-bg border-b border-slate-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-14 md:py-20">
      <div class="max-w-4xl">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-500/10 border border-cyan-500/30 text-cyan-300 text-xs font-semibold mb-5">
          NSDCS Lab • Department of Electrical Engineering • IIT Indore
        </div>
        <h1 class="text-4xl md:text-5xl font-extrabold tracking-tight text-white leading-tight">
          SRAM-Based Digital Compute-in-Memory &amp; Edge AI SoC Architectures
        </h1>
        <p class="mt-4 text-slate-300 text-base md:text-lg leading-relaxed">
          PhD Research Portfolio &amp; Interactive Hardware Platform. Explore complete 10-cycle SoC dataflows, live image inference with quantization and sparsity telemetry, 60fps architecture walkthroughs, and a narrated Analog &amp; Digital CIM Academy.
        </p>
        <div class="mt-7 flex flex-wrap gap-3">
          <a href="#simulator" class="px-5 py-2.5 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold text-sm transition">Launch SoC Simulator</a>
          <a href="#learn-cim" class="px-5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white font-semibold text-sm transition">Open CIM Academy</a>
          <a href="#videos" class="px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-700 text-cyan-300 font-semibold text-sm transition">Watch SoC Videos</a>
        </div>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mt-12">
        <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
          <div class="text-2xl font-extrabold text-cyan-400">4</div>
          <div class="text-xs text-slate-400 mt-1">DCIM SoC Architectures</div>
        </div>
        <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
          <div class="text-2xl font-extrabold text-cyan-400">T0 to T9</div>
          <div class="text-xs text-slate-400 mt-1">Complete Cycle-Exact Dataflow</div>
        </div>
        <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
          <div class="text-2xl font-extrabold text-cyan-400">65nm / 180nm</div>
          <div class="text-xs text-slate-400 mt-1">TSMC &amp; SCL Tapeout Flow</div>
        </div>
        <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
          <div class="text-2xl font-extrabold text-cyan-400">7+</div>
          <div class="text-xs text-slate-400 mt-1">IEEE Papers &amp; Patent</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Global Clear Voice Studio Bar -->
  <section class="max-w-7xl mx-auto px-4 sm:px-6 pt-6 no-print">
    <div id="voice-studio-bar" class="flex flex-wrap items-center gap-3 p-3.5 rounded-2xl bg-slate-900/95 border border-cyan-500/35 text-xs text-slate-200 shadow-lg">
      <div class="flex items-center gap-2">
        <span class="w-2.5 h-2.5 rounded-full bg-cyan-400" id="vs-status-dot"></span>
        <span class="font-bold text-cyan-300 uppercase tracking-wider">Clear Voice Studio</span>
      </div>

      <select id="vs-voice-select" class="bg-slate-800 border border-slate-700 rounded-lg px-2.5 py-1.5 text-slate-100 max-w-[260px]" title="Select Narrator Voice">
        <option value="">Loading natural voices...</option>
      </select>

      <label class="flex items-center gap-1.5">
        <span class="text-slate-400">Speed</span>
        <input id="vs-rate" type="range" min="0.75" max="1.30" step="0.05" value="0.95" class="w-20 accent-cyan-400" />
        <span id="vs-rate-val" class="font-mono text-cyan-300 w-9">0.95x</span>
      </label>

      <label class="flex items-center gap-1.5">
        <span class="text-slate-400">Vol</span>
        <input id="vs-vol" type="range" min="0.2" max="1.0" step="0.1" value="1.0" class="w-16 accent-cyan-400" />
      </label>

      <button id="vs-pause-btn" onclick="VoiceStudio.togglePause()" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 font-semibold">Pause</button>
      <button onclick="VoiceStudio.stop()" class="px-2.5 py-1.5 rounded-lg bg-rose-950/70 hover:bg-rose-900 border border-rose-500/40 text-rose-200 font-semibold">Stop</button>
      <button onclick="VoiceStudio.test()" class="px-2.5 py-1.5 rounded-lg bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold">Test Voice</button>

      <div id="vs-live-caption" class="w-full mt-1 px-3 py-2 rounded-xl bg-slate-950/90 border border-slate-800 text-slate-300 text-sm min-h-[38px]">
        Ready for clear narration. Click Play on any SoC video, lecture, or PPT slide.
      </div>
    </div>
  </section>

  <!-- SECTION 1: COMPLETE 10-CYCLE SOC DATAFLOW & IMAGE INFERENCE SIMULATOR -->
  <section id="simulator" class="max-w-7xl mx-auto px-4 sm:px-6 py-14 border-b border-slate-800/80">
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
      <div>
        <span class="text-xs font-bold uppercase tracking-widest text-cyan-400">Interactive Hardware Engine</span>
        <h2 class="text-3xl font-extrabold text-white mt-1">Complete SoC-Level DCIM Dataflow &amp; Image Inference Simulator</h2>
        <p class="text-slate-400 text-sm mt-1">Full 4-phase, 10-cycle (T0 to T9) execution from RISC-V CSR setup and LPDDR/DMA weight loading to SRAM bitcell compute, VPU post-processing, and writeback IRQ.</p>
      </div>
      <div class="flex flex-wrap gap-2 no-print">
        <button onclick="selectArch('HierCIM')" id="btn-arch-HierCIM" class="arch-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-cyan-500 text-slate-950">HierCIM</button>
        <button onclick="selectArch('SAGE-CIM')" id="btn-arch-SAGE-CIM" class="arch-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 border border-slate-700">SAGE-CIM</button>
        <button onclick="selectArch('ATOM-CIM')" id="btn-arch-ATOM-CIM" class="arch-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 border border-slate-700">ATOM-CIM</button>
        <button onclick="selectArch('DBIM-CIM')" id="btn-arch-DBIM-CIM" class="arch-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 border border-slate-700">DBIM-CIM</button>
      </div>
    </div>

    <!-- Cycle Controls -->
    <div class="flex flex-wrap items-center justify-between gap-3 p-4 rounded-2xl bg-slate-900 border border-slate-800 mb-5 no-print">
      <div class="flex flex-wrap items-center gap-2">
        <button id="sim-play-btn" onclick="toggleSimPlay()" class="px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-xs">Pause Flow</button>
        <button onclick="stepCycle(-1)" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Prev Cycle</button>
        <button onclick="stepCycle(1)" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Next Cycle</button>
        <button onclick="narrateCurrentCycle()" class="px-3 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-500/40 text-cyan-300 text-xs font-semibold">Narrate Cycle</button>
      </div>
      <div class="flex flex-wrap items-center gap-2 text-xs">
        <span class="text-slate-400">Jump Phase:</span>
        <button onclick="setCycle(0)" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700">P1: Setup/Load (T0–T2)</button>
        <button onclick="setCycle(3)" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700">P2: Act Fetch (T3–T4)</button>
        <button onclick="setCycle(5)" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700">P3: CIM MAC (T5–T6)</button>
        <button onclick="setCycle(7)" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700">P4: VPU/WB (T7–T9)</button>
      </div>
    </div>

    <!-- Main SoC Schematic + Bitcell Grid -->
    <div class="grid lg:grid-cols-3 gap-5">
      <div class="lg:col-span-2 p-4 rounded-2xl bg-slate-900 border border-slate-800">
        <div class="flex items-center justify-between mb-3">
          <div>
            <span id="sim-arch-badge" class="px-2.5 py-1 rounded-lg bg-cyan-500/20 text-cyan-300 font-mono text-xs font-bold">HierCIM</span>
            <span id="sim-cycle-title" class="ml-2 text-sm font-bold text-white">T0: Host RISC-V CSR Configuration</span>
          </div>
          <span id="sim-phase-badge" class="text-xs font-mono text-emerald-400">PHASE 1 / 4</span>
        </div>

        <!-- Complete SoC SVG -->
        <svg id="soc-svg" viewBox="0 0 860 410" class="w-full h-auto rounded-xl bg-slate-950 border border-slate-800">
          <rect x="12" y="12" width="215" height="386" rx="10" fill="#0f172a" stroke="#1e293b" />
          <text x="24" y="32" fill="#94a3b8" font-size="11" font-weight="700">1. SYSTEM &amp; HOST DOMAIN</text>

          <rect x="240" y="12" width="205" height="386" rx="10" fill="#0f172a" stroke="#1e293b" />
          <text x="252" y="32" fill="#94a3b8" font-size="11" font-weight="700">2. GLOBAL CONTROL &amp; SRAM</text>

          <rect x="458" y="12" width="390" height="386" rx="10" fill="#0f172a" stroke="#1e293b" />
          <text x="470" y="32" fill="#94a3b8" font-size="11" font-weight="700">3. CIRCUIT-LEVEL CIM MACRO &amp; VPU</text>

          <g id="blk-cpu">
            <rect x="28" y="50" width="182" height="62" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="40" y="74" fill="#f8fafc" font-size="12" font-weight="700">RISC-V Host CPU</text>
            <text x="40" y="94" fill="#94a3b8" font-size="10">CSRs • AXI4-Lite • IRQ</text>
          </g>

          <g id="blk-dram">
            <rect x="28" y="135" width="182" height="68" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="40" y="160" fill="#f8fafc" font-size="12" font-weight="700">Off-Chip LPDDR DRAM</text>
            <text x="40" y="180" fill="#94a3b8" font-size="10">Weights (W) • Input (X) • Out (Y)</text>
          </g>

          <g id="blk-dma">
            <rect x="28" y="226" width="182" height="72" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="40" y="250" fill="#f8fafc" font-size="12" font-weight="700">Multi-Channel DMA</text>
            <text x="40" y="268" fill="#94a3b8" font-size="10">Ch0: W Write • Ch1: X Read</text>
            <text x="40" y="284" fill="#94a3b8" font-size="10">Ch2: Y Writeback</text>
          </g>

          <g id="blk-axi">
            <rect x="28" y="320" width="182" height="58" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="40" y="344" fill="#f8fafc" font-size="12" font-weight="700">AXI4 128-bit Interconnect</text>
            <text x="40" y="362" fill="#94a3b8" font-size="10">ARADDR / RDATA / WDATA</text>
          </g>

          <g id="blk-fsm">
            <rect x="256" y="50" width="172" height="68" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="268" y="74" fill="#f8fafc" font-size="12" font-weight="700">Master FSM &amp; CGU</text>
            <text x="268" y="94" fill="#94a3b8" font-size="10">T0..T9 • Clock/Power Gate</text>
          </g>

          <g id="blk-actsram">
            <rect x="256" y="142" width="172" height="92" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="268" y="168" fill="#f8fafc" font-size="12" font-weight="700">Ping-Pong Act-SRAM</text>
            <text x="268" y="188" fill="#94a3b8" font-size="10">Bit-Serial Serializer</text>
            <text x="268" y="206" fill="#22d3ee" font-size="10">INT4 / INT8 Stream</text>
          </g>

          <g id="blk-outsram">
            <rect x="256" y="262" width="172" height="116" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="268" y="288" fill="#f8fafc" font-size="12" font-weight="700">Global Out-SRAM</text>
            <text x="268" y="308" fill="#94a3b8" font-size="10">Partial-Sum Buffer</text>
            <text x="268" y="328" fill="#34d399" font-size="10">Golden Match: Ready</text>
          </g>

          <g id="blk-decoder">
            <rect x="476" y="50" width="354" height="54" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="490" y="72" fill="#f8fafc" font-size="12" font-weight="700">Row Decoder (WWL[0:3]) &amp; Write Driver (BL / BLB)</text>
            <text x="490" y="90" fill="#94a3b8" font-size="10">Programs stationary weights into SRAM bitcell latches</text>
          </g>

          <g id="blk-array">
            <rect x="476" y="122" width="354" height="96" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="490" y="146" fill="#f8fafc" font-size="12" font-weight="700">SRAM Compute Bitcell Array (64×4 Bank Macro)</text>
            <text x="490" y="166" fill="#22d3ee" font-size="11" id="svg-array-mode">HierCIM: 8T/10T Parallel Bitwise AND/NOR Compute</text>
            <text x="490" y="186" fill="#94a3b8" font-size="10">RWL/CWL Drivers • Bit-Serial X × Stationary W</text>
          </g>

          <g id="blk-adder">
            <rect x="476" y="236" width="354" height="66" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="490" y="260" fill="#f8fafc" font-size="12" font-weight="700" id="svg-adder-title">Hierarchical 4:3 Compressor &amp; Adder Tree</text>
            <text x="490" y="280" fill="#94a3b8" font-size="10" id="svg-adder-sub">Logarithmic partial-sum reduction &amp; shift-accumulate</text>
          </g>

          <g id="blk-vpu">
            <rect x="476" y="320" width="354" height="58" rx="8" fill="#1e293b" stroke="#334155" stroke-width="2"/>
            <text x="490" y="344" fill="#f8fafc" font-size="12" font-weight="700">Vector Processing Unit (VPU)</text>
            <text x="490" y="362" fill="#94a3b8" font-size="10">+Bias • ReLU • Re-Quantize • Out-SRAM Write</text>
          </g>

          <!-- Animated Dataflow Buses -->
          <path id="bus-1" d="M 210 80 L 256 80" stroke="#334155" stroke-width="3" fill="none"/>
          <path id="bus-2" d="M 210 170 L 232 170 L 232 260 L 210 260" stroke="#334155" stroke-width="3" fill="none"/>
          <path id="bus-3" d="M 210 348 L 446 348 L 446 76 L 476 76" stroke="#334155" stroke-width="3" fill="none"/>
          <path id="bus-4" d="M 428 188 L 476 170" stroke="#334155" stroke-width="3" fill="none"/>
          <path id="bus-5" d="M 653 218 L 653 236" stroke="#334155" stroke-width="3" fill="none"/>
          <path id="bus-6" d="M 653 302 L 653 320" stroke="#334155" stroke-width="3" fill="none"/>
          <path id="bus-7" d="M 476 348 L 428 330" stroke="#334155" stroke-width="3" fill="none"/>
        </svg>

        <!-- Clickable 10-Cycle Timing Waveform -->
        <div class="mt-4">
          <div class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">Interactive 10-Cycle Timing Waveform (Click any cycle T0 to T9)</div>
          <div id="waveform-grid" class="grid grid-cols-10 gap-1.5 font-mono text-[11px]"></div>
        </div>
      </div>

      <!-- Right Panel: Live 4x4 SRAM Bitcell Array + Golden Verification -->
      <div class="space-y-4">
        <div class="p-4 rounded-2xl bg-slate-900 border border-slate-800">
          <div class="flex items-center justify-between mb-2">
            <h3 class="text-sm font-bold text-white">Live 4×4 SRAM Bitcell Array</h3>
            <span id="bitcell-state-tag" class="text-[11px] font-mono px-2 py-0.5 rounded bg-slate-800 text-cyan-300">IDLE</span>
          </div>
          <div id="sram-grid" class="grid grid-cols-4 gap-1.5 font-mono text-xs"></div>
          <p id="sim-cycle-desc" class="mt-3 text-xs text-slate-300 leading-relaxed"></p>
        </div>

        <div class="p-4 rounded-2xl bg-slate-900 border border-slate-800">
          <h3 class="text-sm font-bold text-white mb-2">Golden Reference Verification</h3>
          <div class="grid grid-cols-2 gap-2 text-xs font-mono">
            <div class="p-2.5 rounded-xl bg-slate-950 border border-slate-800">
              <div class="text-slate-400">Input X</div>
              <div class="text-cyan-300 font-bold mt-0.5">[3, 0, 5, 2]</div>
            </div>
            <div class="p-2.5 rounded-xl bg-slate-950 border border-slate-800">
              <div class="text-slate-400">Weight W</div>
              <div class="text-amber-300 font-bold mt-0.5">[2, 4, 1, 3]</div>
            </div>
          </div>
          <div class="mt-2.5 p-2.5 rounded-xl bg-emerald-950/40 border border-emerald-500/30 text-xs font-mono flex items-center justify-between">
            <span class="text-emerald-300">Y_CIM == X × W = 17</span>
            <span class="px-2 py-0.5 rounded bg-emerald-500 text-slate-950 font-bold">PASS</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Image Upload & Live Inference Telemetry -->
    <div class="mt-6 p-5 rounded-2xl bg-slate-900 border border-slate-800">
      <div class="flex flex-wrap items-center justify-between gap-4 mb-4">
        <div>
          <h3 class="text-lg font-bold text-white">Live Image Upload &amp; CIM Inference Telemetry</h3>
          <p class="text-xs text-slate-400">Upload any PNG/JPG image or use a built-in sample tensor. Adjust precision and sparsity to inspect hardware metrics and export a report.</p>
        </div>
        <div class="flex flex-wrap items-center gap-2 no-print">
          <label class="px-3.5 py-2 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold text-xs cursor-pointer">
            Upload Image
            <input type="file" id="img-upload" accept="image/*" class="hidden" onchange="handleImageUpload(event)" />
          </label>
          <button onclick="loadSampleTensor('digits')" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Sample: Digit</button>
          <button onclick="loadSampleTensor('edges')" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Sample: Edge Map</button>
          <button onclick="window.print()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Print PDF</button>
          <button onclick="downloadReportPNG()" class="px-3 py-2 rounded-xl bg-indigo-500 hover:bg-indigo-400 text-white text-xs font-bold">Download Report PNG</button>
        </div>
      </div>

      <div class="grid md:grid-cols-4 gap-4 items-center mb-4 no-print">
        <label class="text-xs text-slate-300">
          Precision:
          <select id="inf-prec" onchange="runImageInference()" class="ml-2 bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-white">
            <option value="4">INT4</option>
            <option value="8" selected>INT8</option>
            <option value="16">INT16</option>
          </select>
        </label>
        <label class="text-xs text-slate-300 md:col-span-2 flex items-center gap-2">
          Sparsity Threshold:
          <input id="inf-sparsity" type="range" min="0" max="80" value="35" oninput="runImageInference()" class="w-40 accent-cyan-400" />
          <span id="inf-sparsity-val" class="font-mono text-cyan-300">35%</span>
        </label>
        <div class="text-xs text-slate-400 font-mono">Active SoC: <span id="inf-arch-name" class="text-cyan-300 font-bold">HierCIM</span></div>
      </div>

      <div class="grid md:grid-cols-3 gap-4">
        <div class="p-3 rounded-xl bg-slate-950 border border-slate-800 text-center">
          <div class="text-xs font-semibold text-slate-400 mb-2">1. Original Input Tensor</div>
          <canvas id="cv-orig" width="220" height="160" class="mx-auto rounded-lg border border-slate-800 bg-black"></canvas>
        </div>
        <div class="p-3 rounded-xl bg-slate-950 border border-slate-800 text-center">
          <div class="text-xs font-semibold text-slate-400 mb-2">2. Quantized &amp; Pruned Input</div>
          <canvas id="cv-quant" width="220" height="160" class="mx-auto rounded-lg border border-slate-800 bg-black"></canvas>
        </div>
        <div class="p-3 rounded-xl bg-slate-950 border border-slate-800 text-center">
          <div class="text-xs font-semibold text-slate-400 mb-2">3. CIM Output Feature Map</div>
          <canvas id="cv-out" width="220" height="160" class="mx-auto rounded-lg border border-slate-800 bg-black"></canvas>
        </div>
      </div>

      <div id="inf-metrics" class="grid grid-cols-2 md:grid-cols-6 gap-3 mt-4 text-xs font-mono"></div>
    </div>
  </section>

  <!-- SECTION 2: 60FPS SOC VIDEO WALKTHROUGH PLAYER -->
  <section id="videos" class="max-w-7xl mx-auto px-4 sm:px-6 py-14 border-b border-slate-800/80">
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
      <div>
        <span class="text-xs font-bold uppercase tracking-widest text-cyan-400">Animated HD Walkthroughs</span>
        <h2 class="text-3xl font-extrabold text-white mt-1">SoC Architecture Video Player</h2>
        <p class="text-slate-400 text-sm mt-1">60fps animated dataflow walkthroughs with synchronized mini-waveforms, Clear Voice Studio narration, and .webm export.</p>
      </div>
      <div class="flex flex-wrap gap-2 no-print">
        <button onclick="selectVideoArch('HierCIM')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-bold">HierCIM</button>
        <button onclick="selectVideoArch('SAGE-CIM')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-bold">SAGE-CIM</button>
        <button onclick="selectVideoArch('ATOM-CIM')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-bold">ATOM-CIM</button>
        <button onclick="selectVideoArch('DBIM-CIM')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-bold">DBIM-CIM</button>
      </div>
    </div>

    <div class="p-4 rounded-2xl bg-slate-900 border border-slate-800">
      <canvas id="video-canvas" width="960" height="440" class="w-full rounded-xl bg-slate-950 border border-slate-800"></canvas>
      <div class="flex flex-wrap items-center justify-between gap-3 mt-4 no-print">
        <div class="flex flex-wrap items-center gap-2">
          <button id="vid-play-btn" onclick="toggleVideoPlay()" class="px-4 py-2 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold text-xs">Play Walkthrough + Voice</button>
          <button onclick="restartVideo()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Restart</button>
          <button onclick="exportCanvasWebm('video-canvas', 'soc-walkthrough.webm')" class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold">Export .webm (5s)</button>
        </div>
        <div class="text-xs font-mono text-cyan-300" id="vid-status">HierCIM • Ready</div>
      </div>
    </div>
  </section>

  <!-- SECTION 3: LEARN COMPUTE-IN-MEMORY ACADEMY -->
  <section id="learn-cim" class="max-w-7xl mx-auto px-4 sm:px-6 py-14 border-b border-slate-800/80">
    <div class="mb-6">
      <span class="text-xs font-bold uppercase tracking-widest text-cyan-400">Educational Platform</span>
      <h2 class="text-3xl font-extrabold text-white mt-1">Learn Compute in Memory: Analog &amp; Digital CIM Academy</h2>
      <p class="text-slate-400 text-sm mt-1">Narrated video lectures, a dash-free 10-slide interactive PPT deck with Clear Voice Studio notes, an Analog vs. Digital sandbox, and an 8-step design checklist.</p>
    </div>

    <!-- Academy Tabs -->
    <div class="flex flex-wrap gap-2 mb-6 no-print">
      <button onclick="switchAcademyTab('ppt')" id="tab-ppt" class="acad-tab px-4 py-2 rounded-xl text-xs font-bold bg-cyan-500 text-slate-950">10-Slide PPT + Clear Voice</button>
      <button onclick="switchAcademyTab('lectures')" id="tab-lectures" class="acad-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 border border-slate-700">Narrated Video Lectures</button>
      <button onclick="switchAcademyTab('sandbox')" id="tab-sandbox" class="acad-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 border border-slate-700">Analog vs Digital Sandbox</button>
      <button onclick="switchAcademyTab('checklist')" id="tab-checklist" class="acad-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 border border-slate-700">8-Step Design Checklist</button>
    </div>

    <!-- TAB 1: DASH-FREE 10-SLIDE INTERACTIVE PPT -->
    <div id="panel-ppt" class="acad-panel p-6 rounded-2xl bg-slate-900 border border-slate-800">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-4 no-print">
        <div class="flex items-center gap-2">
          <button onclick="changeSlide(-1)" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Previous</button>
          <span id="ppt-counter" class="text-xs font-mono text-cyan-300 px-2">Slide 01 of 10</span>
          <button onclick="changeSlide(1)" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Next</button>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button onclick="playCurrentSlideVoice()" class="px-4 py-1.5 rounded-lg bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-xs">Play Clear Voice Note</button>
          <label class="flex items-center gap-1.5 text-xs text-slate-300 ml-2">
            <input type="checkbox" id="ppt-auto-adv" class="accent-cyan-400" /> Auto Advance
          </label>
          <button onclick="window.print()" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-semibold">Print Slides</button>
        </div>
      </div>

      <!-- Slide Stage -->
      <div class="p-6 md:p-8 rounded-2xl bg-gradient-to-br from-slate-950 via-slate-900 to-slate-950 border border-cyan-500/30 min-h-[360px]">
        <div id="ppt-tag" class="text-xs font-mono font-bold uppercase tracking-widest text-cyan-400"></div>
        <h3 id="ppt-title" class="text-2xl md:text-3xl font-extrabold text-white mt-2"></h3>
        <p id="ppt-subtitle" class="text-sm text-cyan-200/80 mt-1"></p>

        <div class="grid md:grid-cols-2 gap-6 mt-6">
          <ul id="ppt-bullets" class="space-y-3 text-sm text-slate-200 leading-relaxed list-disc pl-5"></ul>
          <div class="overflow-x-auto">
            <table id="ppt-table" class="w-full text-xs text-left border-collapse rounded-xl overflow-hidden"></table>
          </div>
        </div>

        <details class="mt-6 p-3 rounded-xl bg-slate-900/90 border border-slate-800 text-xs text-slate-300">
          <summary class="cursor-pointer font-semibold text-cyan-300">Show Voice Note Transcript</summary>
          <p id="ppt-transcript" class="mt-2 leading-relaxed"></p>
        </details>
      </div>
    </div>

    <!-- TAB 2: NARRATED VIDEO LECTURES -->
    <div id="panel-lectures" class="acad-panel hidden p-6 rounded-2xl bg-slate-900 border border-slate-800">
      <div class="grid md:grid-cols-4 gap-3 mb-4 no-print">
        <button onclick="selectLecture(0)" class="p-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-left text-xs font-semibold">1. Analog vs Digital CIM</button>
        <button onclick="selectLecture(1)" class="p-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-left text-xs font-semibold">2. Matrix Multiplication in SRAM</button>
        <button onclick="selectLecture(2)" class="p-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-left text-xs font-semibold">3. CNN Layer Wise Mapping</button>
        <button onclick="selectLecture(3)" class="p-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-left text-xs font-semibold">4. End to End DCIM Design</button>
      </div>
      <canvas id="lec-canvas" width="960" height="360" class="w-full rounded-xl bg-slate-950 border border-slate-800"></canvas>
      <div class="flex flex-wrap items-center justify-between gap-3 mt-4 no-print">
        <div class="flex gap-2">
          <button onclick="playLectureVoice()" class="px-4 py-2 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold text-xs">Play Lecture Narration</button>
          <button onclick="exportCanvasWebm('lec-canvas', 'cim-lecture.webm')" class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold">Export .webm (5s)</button>
        </div>
        <div id="lec-title" class="text-xs font-mono text-cyan-300">Lecture 1: Analog vs Digital CIM</div>
      </div>
    </div>

    <!-- TAB 3: ANALOG VS DIGITAL SANDBOX -->
    <div id="panel-sandbox" class="acad-panel hidden p-6 rounded-2xl bg-slate-900 border border-slate-800">
      <div class="grid md:grid-cols-3 gap-5">
        <div class="space-y-4 text-xs">
          <label class="block">
            <span class="text-slate-300 font-semibold">PVT &amp; Thermal Noise Level: <span id="sb-noise-val" class="text-cyan-300 font-mono">15%</span></span>
            <input id="sb-noise" type="range" min="0" max="50" value="15" oninput="updateSandbox()" class="w-full mt-1 accent-cyan-400" />
          </label>
          <label class="block">
            <span class="text-slate-300 font-semibold">Analog ADC Resolution: <span id="sb-adc-val" class="text-cyan-300 font-mono">6-bit</span></span>
            <input id="sb-adc" type="range" min="3" max="8" value="6" oninput="updateSandbox()" class="w-full mt-1 accent-cyan-400" />
          </label>
          <button onclick="VoiceStudio.speak('In this sandbox, increasing process voltage and temperature noise degrades analog compute accuracy, while digital compute in memory remains bit exact with zero ADC overhead.')" class="px-3.5 py-2 rounded-xl bg-cyan-500/20 border border-cyan-500/40 text-cyan-300 font-semibold">Explain Comparison</button>
        </div>
        <div class="p-4 rounded-xl bg-slate-950 border border-amber-500/30">
          <div class="text-sm font-bold text-amber-300">Analog CIM (AIMC)</div>
          <div id="sb-analog-acc" class="text-3xl font-extrabold text-white mt-2">84.2%</div>
          <div class="text-xs text-slate-400 mt-1">Estimated CIFAR-10 Accuracy</div>
          <div id="sb-analog-pwr" class="text-xs font-mono text-amber-200 mt-3">ADC Overhead: 62% of macro power</div>
        </div>
        <div class="p-4 rounded-xl bg-slate-950 border border-emerald-500/30">
          <div class="text-sm font-bold text-emerald-300">Digital CIM (DCIM)</div>
          <div class="text-3xl font-extrabold text-white mt-2">92.4%</div>
          <div class="text-xs text-slate-400 mt-1">Bit-Exact Digital Accuracy</div>
          <div class="text-xs font-mono text-emerald-200 mt-3">ADC Overhead: 0% (Rail-to-Rail Logic)</div>
        </div>
      </div>
    </div>

    <!-- TAB 4: 8-STEP DESIGN CHECKLIST -->
    <div id="panel-checklist" class="acad-panel hidden p-6 rounded-2xl bg-slate-900 border border-slate-800">
      <div class="flex items-center justify-between mb-4">
        <div class="text-sm font-bold text-white">8-Step SRAM DCIM Compute Engine Design Roadmap</div>
        <button onclick="downloadStudyNotes()" class="px-3.5 py-1.5 rounded-lg bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold text-xs">Download Study Notes (.txt)</button>
      </div>
      <div id="design-checklist" class="grid md:grid-cols-2 gap-3 text-xs"></div>
    </div>
  </section>

  <!-- SECTION 4: RESEARCH ARCHITECTURES -->
  <section id="architectures" class="max-w-7xl mx-auto px-4 sm:px-6 py-14 border-b border-slate-800/80">
    <h2 class="text-3xl font-extrabold text-white mb-6">Research Architectures</h2>
    <div class="grid md:grid-cols-2 gap-5">
      <div class="p-5 rounded-2xl bg-slate-900 border border-slate-800">
        <div class="flex items-center justify-between">
          <h3 class="text-lg font-bold text-white">HierCIM</h3>
          <span class="text-[11px] font-mono px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300">IEEE TVLSI 2026</span>
        </div>
        <p class="text-sm text-slate-300 mt-2">16-Kb SRAM-based Digital CIM macro with hierarchical 4:3 compressor and adder-tree accumulation for edge CNN inference.</p>
        <button onclick="selectArch('HierCIM'); location.href='#simulator'" class="mt-4 px-3.5 py-1.5 rounded-lg bg-cyan-500/15 border border-cyan-500/40 text-cyan-300 text-xs font-bold">Simulate This SoC</button>
      </div>

      <div class="p-5 rounded-2xl bg-slate-900 border border-slate-800">
        <div class="flex items-center justify-between">
          <h3 class="text-lg font-bold text-white">SAGE-CIM</h3>
          <span class="text-[11px] font-mono px-2 py-0.5 rounded bg-amber-500/20 text-amber-300">IEEE TCAS-I (Under Review)</span>
        </div>
        <p class="text-sm text-slate-300 mt-2">All-digital SRAM CIM macro with signed arithmetic, dual zero-skipping sparsity awareness, and pairwise delayed correction.</p>
        <button onclick="selectArch('SAGE-CIM'); location.href='#simulator'" class="mt-4 px-3.5 py-1.5 rounded-lg bg-cyan-500/15 border border-cyan-500/40 text-cyan-300 text-xs font-bold">Simulate This SoC</button>
      </div>

      <div class="p-5 rounded-2xl bg-slate-900 border border-slate-800">
        <div class="flex items-center justify-between">
          <h3 class="text-lg font-bold text-white">ATOM-CIM</h3>
          <span class="text-[11px] font-mono px-2 py-0.5 rounded bg-indigo-500/20 text-indigo-300">Runtime Tile-Adaptive</span>
        </div>
        <p class="text-sm text-slate-300 mt-2">4×4 16-tile 10T NOR DCIM fabric supporting dynamic INT4, INT8, and INT16 SIMD reconfiguration at runtime.</p>
        <button onclick="selectArch('ATOM-CIM'); location.href='#simulator'" class="mt-4 px-3.5 py-1.5 rounded-lg bg-cyan-500/15 border border-cyan-500/40 text-cyan-300 text-xs font-bold">Simulate This SoC</button>
      </div>

      <div class="p-5 rounded-2xl bg-slate-900 border border-slate-800">
        <div class="flex items-center justify-between">
          <h3 class="text-lg font-bold text-white">DBIM-CIM</h3>
          <span class="text-[11px] font-mono px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300">Indian Patent 202621070613</span>
        </div>
        <p class="text-sm text-slate-300 mt-2">Dynamic Bitline Computation-in-Memory using Selective-Bypass MAC to skip redundant reduction stages and cut switching power.</p>
        <button onclick="selectArch('DBIM-CIM'); location.href='#simulator'" class="mt-4 px-3.5 py-1.5 rounded-lg bg-cyan-500/15 border border-cyan-500/40 text-cyan-300 text-xs font-bold">Simulate This SoC</button>
      </div>
    </div>
  </section>

  <!-- SECTION 5: PUBLICATIONS -->
  <section id="publications" class="max-w-7xl mx-auto px-4 sm:px-6 py-14 border-b border-slate-800/80">
    <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
      <h2 class="text-3xl font-extrabold text-white">Publications &amp; Patent</h2>
      <div class="flex gap-2 text-xs no-print">
        <button onclick="filterPubs('all')" class="px-3 py-1.5 rounded-lg bg-cyan-500 text-slate-950 font-bold">All</button>
        <button onclick="filterPubs('journal')" class="px-3 py-1.5 rounded-lg bg-slate-800 text-slate-300">Journals</button>
        <button onclick="filterPubs('conference')" class="px-3 py-1.5 rounded-lg bg-slate-800 text-slate-300">Conferences</button>
        <button onclick="filterPubs('patent')" class="px-3 py-1.5 rounded-lg bg-slate-800 text-slate-300">Patent</button>
      </div>
    </div>
    <div id="pub-list" class="space-y-3"></div>
  </section>

  <!-- SECTION 6: CONTACT (PRIVACY COMPLIANT) -->
  <section id="contact" class="max-w-7xl mx-auto px-4 sm:px-6 py-14">
    <div class="p-6 rounded-2xl bg-slate-900 border border-slate-800 flex flex-col md:flex-row md:items-center justify-between gap-6">
      <div>
        <h2 class="text-2xl font-extrabold text-white">Research Collaboration &amp; Inquiries</h2>
        <p class="text-sm text-slate-400 mt-1">Vikash Vishwakarma • PhD Scholar, NSDCS Lab, Department of Electrical Engineering, IIT Indore, India.</p>
      </div>
      <div class="text-xs text-slate-400">
        EDA &amp; PDK Stack: Cadence Virtuoso, Spectre, Genus, Innovus • TSMC 65nm, SCL 180nm, GF 22FDX • Verilog-A / RTL / PyTorch
      </div>
    </div>
  </section>

  <script>
    // =========================================================================
    // 0. ONE-CLICK DOWNLOAD OF COMPLETE index.html FILE
    // =========================================================================
    function exportFullSiteHTML() {
      const htmlContent = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
      const blob = new Blob([htmlContent], { type: "text/html;charset=utf-8" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "index.html";
      a.click();
    }

    // =========================================================================
    // 1. CLEAR VOICE STUDIO (Neural/Natural Auto-Ranking + Sentence Chunking)
    // =========================================================================
    const VoiceStudio = (() => {
      const synth = window.speechSynthesis;
      let voices = [];
      let selectedVoice = null;
      let queue = [];
      let currentIndex = 0;
      let isSpeaking = false;
      let isPaused = false;
      let activeTimer = null;
      let onCompleteCallback = null;

      const PRONUNCIATION_MAP = [
        [/\bDCIM\b/g, "digital compute in memory"],
        [/\bAIMC\b/g, "analog in memory computing"],
        [/\bCIM\b/g, "compute in memory"],
        [/\bSRAM\b/g, "S ram"],
        [/\bDRAM\b/g, "D ram"],
        [/\bLPDDR\b/g, "low power D D R"],
        [/\bMACs\b/g, "multiply accumulate operations"],
        [/\bMAC\b/g, "multiply accumulate"],
        [/\bSoC\b/g, "system on chip"],
        [/\bCNNs\b/g, "convolutional neural networks"],
        [/\bCNN\b/g, "convolutional neural network"],
        [/\bADCs\b/g, "analog to digital converters"],
        [/\bADC\b/g, "analog to digital converter"],
        [/\bPVT\b/g, "process, voltage, and temperature"],
        [/\bTOPS\/W\b/g, "tera operations per watt"],
        [/\bINT4\b/g, "four bit integer"],
        [/\bINT8\b/g, "eight bit integer"],
        [/\bINT16\b/g, "sixteen bit integer"],
        [/\bReLU\b/g, "ray loo"],
        [/\bAXI4\b/g, "axi four"],
        [/\bDMA\b/g, "direct memory access"],
        [/\bVPU\b/g, "vector processing unit"],
        [/\bIRQ\b/g, "interrupt request"],
        [/\bWWL\b/g, "write wordline"],
        [/\bRWL\b/g, "read wordline"],
        [/\bBLB\b/g, "bitline bar"],
        [/\bBL\b/g, "bitline"],
        [/\b6T\b/g, "six transistor"],
        [/\b8T\b/g, "eight transistor"],
        [/\b10T\b/g, "ten transistor"],
        [/\bHierCIM\b/g, "Higher C I M"],
        [/\bSAGE-CIM\b|\bSAGE CIM\b/g, "Sage C I M"],
        [/\bATOM-CIM\b|\bATOM CIM\b/g, "Atom C I M"],
        [/\bDBIM-CIM\b|\bDBIM CIM\b/g, "D bim C I M"],
        [/×/g, " times "],
        [/[—–-]/g, " "]
      ];

      function scoreVoice(v) {
        const name = v.name.toLowerCase();
        const lang = (v.lang || "").toLowerCase();
        if (!lang.startsWith("en")) return -100;
        let score = 10;
        if (name.includes("natural") || name.includes("neural")) score += 60;
        if (name.includes("online")) score += 35;
        if (name.includes("google us english") || name.includes("google uk english")) score += 50;
        if (name.includes("aria") || name.includes("jenny") || name.includes("guy") || name.includes("samantha") || name.includes("daniel") || name.includes("rishi")) score += 30;
        if (name.includes("enhanced") || name.includes("premium")) score += 25;
        if (lang === "en-us" || lang === "en-gb" || lang === "en-in") score += 10;
        if (name.includes("espeak") || name.includes("compact")) score -= 40;
        return score;
      }

      function loadVoices() {
        voices = synth.getVoices().filter(v => (v.lang || "").toLowerCase().startsWith("en"));
        voices.sort((a, b) => scoreVoice(b) - scoreVoice(a));
        const select = document.getElementById("vs-voice-select");
        if (!select) return;
        select.innerHTML = "";
        if (voices.length === 0) {
          select.innerHTML = '<option value="">Default System Voice</option>';
          return;
        }
        voices.forEach((v, idx) => {
          const opt = document.createElement("option");
          opt.value = idx;
          opt.textContent = `${v.name} (${v.lang})`;
          select.appendChild(opt);
        });
        selectedVoice = voices[0];
        select.value = "0";
      }

      function normalize(text) {
        let out = text;
        for (const [re, rep] of PRONUNCIATION_MAP) out = out.replace(re, rep);
        return out.replace(/\s+/g, " ").trim();
      }

      function setStatus(active, text) {
        const dot = document.getElementById("vs-status-dot");
        const cap = document.getElementById("vs-live-caption");
        if (dot) dot.className = active ? "w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse" : "w-2.5 h-2.5 rounded-full bg-cyan-400";
        if (cap && text !== undefined) cap.textContent = text;
      }

      function speakNext() {
        if (!isSpeaking || currentIndex >= queue.length) {
          isSpeaking = false;
          isPaused = false;
          setStatus(false, "Narration complete.");
          if (typeof onCompleteCallback === "function") {
            const cb = onCompleteCallback;
            onCompleteCallback = null;
            cb();
          }
          return;
        }
        const raw = queue[currentIndex];
        setStatus(true, raw);
        const utter = new SpeechSynthesisUtterance(normalize(raw));
        if (selectedVoice) utter.voice = selectedVoice;
        utter.lang = selectedVoice?.lang || "en-US";
        utter.rate = parseFloat(document.getElementById("vs-rate")?.value || "0.95");
        utter.volume = parseFloat(document.getElementById("vs-vol")?.value || "1.0");
        utter.pitch = 1.0;

        utter.onend = () => {
          if (!isSpeaking) return;
          currentIndex++;
          activeTimer = setTimeout(speakNext, 220);
        };
        utter.onerror = (e) => {
          if (e.error === "interrupted" || e.error === "canceled") return;
          currentIndex++;
          activeTimer = setTimeout(speakNext, 150);
        };
        synth.speak(utter);
      }

      function speak(text, onComplete = null) {
        stop();
        if (!text || !synth) return;
        onCompleteCallback = onComplete;
        queue = text.split(/(?<=[.!?])\s+/).map(s => s.trim()).filter(Boolean);
        currentIndex = 0;
        isSpeaking = true;
        isPaused = false;
        activeTimer = setTimeout(speakNext, 70);
      }

      function stop() {
        clearTimeout(activeTimer);
        isSpeaking = false;
        isPaused = false;
        onCompleteCallback = null;
        queue = [];
        currentIndex = 0;
        if (synth) synth.cancel();
        setStatus(false, "Narration stopped.");
        const btn = document.getElementById("vs-pause-btn");
        if (btn) btn.textContent = "Pause";
      }

      function togglePause() {
        if (!isSpeaking) return;
        const btn = document.getElementById("vs-pause-btn");
        if (isPaused) {
          synth.resume();
          isPaused = false;
          if (btn) btn.textContent = "Pause";
        } else {
          synth.pause();
          isPaused = true;
          if (btn) btn.textContent = "Resume";
        }
      }

      function test() {
        speak("Welcome to the Digital Compute in Memory Academy. SRAM arrays perform parallel multiply accumulate operations directly inside memory with high energy efficiency.");
      }

      if (synth) {
        loadVoices();
        synth.onvoiceschanged = loadVoices;
      }

      document.addEventListener("DOMContentLoaded", () => {
        document.getElementById("vs-voice-select")?.addEventListener("change", (e) => {
          selectedVoice = voices[parseInt(e.target.value, 10)] || null;
        });
        document.getElementById("vs-rate")?.addEventListener("input", (e) => {
          document.getElementById("vs-rate-val").textContent = `${parseFloat(e.target.value).toFixed(2)}x`;
        });
      });

      return { speak, stop, togglePause, test };
    })();

    // =========================================================================
    // 2. COMPLETE 10-CYCLE SOC DATAFLOW SIMULATOR
    // =========================================================================
    const ARCH_META = {
      "HierCIM": {
        arrayMode: "HierCIM: 8T/10T Parallel Bitwise Compute",
        adderTitle: "Hierarchical 4:3 Compressor & Adder Tree",
        adderSub: "Logarithmic partial-sum reduction & shift-accumulate",
        topsW: 112.4
      },
      "SAGE-CIM": {
        arrayMode: "SAGE-CIM: Dual Zero-Skipping Sparsity Gate",
        adderTitle: "Signed Pairwise Delayed Correction Tree",
        adderSub: "Skips zero activations/weights to cut dynamic power",
        topsW: 168.5
      },
      "ATOM-CIM": {
        arrayMode: "ATOM-CIM: 4×4 16-Tile 10T NOR SIMD Fabric",
        adderTitle: "Runtime Reconfigurable INT4/8/16 Cluster Tree",
        adderSub: "Dynamically fuses tiles for layer-wise precision",
        topsW: 141.2
      },
      "DBIM-CIM": {
        arrayMode: "DBIM-CIM: Dynamic Bitline Selective-Bypass",
        adderTitle: "Selective-Bypass MAC Reduction Datapath",
        adderSub: "Bypasses redundant adder stages on trivial columns",
        topsW: 154.8
      }
    };

    const CYCLES = [
      { id: "T0", phase: "PHASE 1 / 4", title: "T0: Host RISC-V CSR Configuration", blocks: ["blk-cpu", "blk-fsm"], buses: ["bus-1"], state: "CFG", desc: "RISC-V host writes layer dimensions, precision mode, and base addresses into Master FSM control registers over AXI4-Lite." },
      { id: "T1", phase: "PHASE 1 / 4", title: "T1: LPDDR to DMA Ch0 Weight Burst", blocks: ["blk-dram", "blk-dma", "blk-axi"], buses: ["bus-2"], state: "DMA_W", desc: "DMA Channel 0 initiates a 128-bit AXI4 read burst from off-chip LPDDR DRAM to fetch stationary layer weights." },
      { id: "T2", phase: "PHASE 1 / 4", title: "T2: SRAM Bitcell Weight Programming", blocks: ["blk-axi", "blk-decoder", "blk-array"], buses: ["bus-3"], state: "PROG_W", desc: "Row Decoder asserts WWL[0:3] while Write Drivers drive BL/BLB to latch weights W=[2,4,1,3] into the SRAM bitcells." },
      { id: "T3", phase: "PHASE 2 / 4", title: "T3: DMA Ch1 Input Activation Fetch", blocks: ["blk-dram", "blk-dma", "blk-actsram"], buses: ["bus-2"], state: "FETCH_X", desc: "DMA Channel 1 streams input feature map activations X=[3,0,5,2] into the Ping-Pong Act-SRAM buffer." },
      { id: "T4", phase: "PHASE 2 / 4", title: "T4: Bit-Serial Activation Broadcast", blocks: ["blk-actsram", "blk-array"], buses: ["bus-4"], state: "SERIAL", desc: "Bit-Serial Serializer broadcasts activation bits from LSB to MSB across active RWL/CWL wordlines." },
      { id: "T5", phase: "PHASE 3 / 4", title: "T5: In-Memory Bitcell MAC Execution", blocks: ["blk-array"], buses: ["bus-4", "bus-5"], state: "COMPUTE", desc: "All SRAM compute cells multiply incoming activation bits by stationary weights in parallel. Zero inputs are gated." },
      { id: "T6", phase: "PHASE 3 / 4", title: "T6: Compressor & Adder Tree Reduction", blocks: ["blk-array", "blk-adder"], buses: ["bus-5"], state: "REDUCE", desc: "Partial products flow into the hierarchical reduction tree and shift-accumulator to produce exact MAC sum Y=17." },
      { id: "T7", phase: "PHASE 4 / 4", title: "T7: VPU Bias, ReLU & Re-Quantization", blocks: ["blk-adder", "blk-vpu"], buses: ["bus-6"], state: "VPU", desc: "Vector Processing Unit adds layer bias, applies ReLU activation, and requantizes output to target bit width." },
      { id: "T8", phase: "PHASE 4 / 4", title: "T8: Global Out-SRAM Buffering", blocks: ["blk-vpu", "blk-outsram"], buses: ["bus-7"], state: "OUT_BUF", desc: "Processed output feature map is written into Global Out-SRAM and verified against the golden reference." },
      { id: "T9", phase: "PHASE 4 / 4", title: "T9: DMA Ch2 Writeback & DONE_IRQ", blocks: ["blk-outsram", "blk-dma", "blk-dram", "blk-cpu"], buses: ["bus-2", "bus-1"], state: "WB_IRQ", desc: "DMA Channel 2 writes final outputs back to LPDDR DRAM and Master FSM raises DONE_IRQ to the RISC-V host." }
    ];

    let activeArch = "HierCIM";
    let currentCycle = 0;
    let simPlaying = true;
    let simTimer = null;

    function selectArch(arch) {
      activeArch = arch;
      document.querySelectorAll(".arch-btn").forEach(b => {
        b.className = "arch-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 border border-slate-700";
      });
      const activeBtn = document.getElementById(`btn-arch-${arch}`);
      if (activeBtn) activeBtn.className = "arch-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-cyan-500 text-slate-950";

      const meta = ARCH_META[arch];
      document.getElementById("sim-arch-badge").textContent = arch;
      document.getElementById("inf-arch-name").textContent = arch;
      document.getElementById("svg-array-mode").textContent = meta.arrayMode;
      document.getElementById("svg-adder-title").textContent = meta.adderTitle;
      document.getElementById("svg-adder-sub").textContent = meta.adderSub;
      renderCycle();
      runImageInference();
    }

    function renderCycle() {
      const c = CYCLES[currentCycle];
      document.getElementById("sim-cycle-title").textContent = c.title;
      document.getElementById("sim-phase-badge").textContent = c.phase;
      document.getElementById("sim-cycle-desc").textContent = c.desc;
      document.getElementById("bitcell-state-tag").textContent = c.state;

      document.querySelectorAll("#soc-svg g rect").forEach(r => {
        r.setAttribute("stroke", "#334155");
        r.setAttribute("fill", "#1e293b");
      });
      c.blocks.forEach(id => {
        const rect = document.querySelector(`#${id} rect`);
        if (rect) {
          rect.setAttribute("stroke", "#22d3ee");
          rect.setAttribute("fill", "#164e63");
        }
      });

      for (let i = 1; i <= 7; i++) {
        const b = document.getElementById(`bus-${i}`);
        if (!b) continue;
        if (c.buses.includes(`bus-${i}`)) {
          b.setAttribute("stroke", "#22d3ee");
          b.classList.add("bus-flow");
        } else {
          b.setAttribute("stroke", "#334155");
          b.classList.remove("bus-flow");
        }
      }

      const grid = document.getElementById("sram-grid");
      grid.innerHTML = "";
      const weights = [2, 4, 1, 3];
      const inputs = [3, 0, 5, 2];
      for (let r = 0; r < 4; r++) {
        for (let col = 0; col < 4; col++) {
          const cell = document.createElement("div");
          let label = "Q=XX";
          let cls = "p-2 rounded-lg text-center border ";
          if (currentCycle < 2) {
            cls += "bg-slate-950 border-slate-800 text-slate-500";
          } else if (currentCycle < 5) {
            label = `W=${weights[r]}`;
            cls += "bg-slate-950 border-amber-500/40 text-amber-300";
          } else {
            if (inputs[r] === 0 && (activeArch === "SAGE-CIM" || activeArch === "DBIM-CIM")) {
              label = "SKIP";
              cls += "bg-slate-950 border-slate-700 text-slate-500";
            } else {
              label = `${inputs[r]}×${weights[r]}`;
              cls += "bg-cyan-950/60 border-cyan-400 text-cyan-200 font-bold";
            }
          }
          cell.className = cls;
          cell.textContent = label;
          grid.appendChild(cell);
        }
      }

      const wf = document.getElementById("waveform-grid");
      wf.innerHTML = "";
      CYCLES.forEach((cyc, idx) => {
        const btn = document.createElement("button");
        btn.onclick = () => setCycle(idx);
        btn.className = idx === currentCycle
          ? "p-2 rounded-lg bg-cyan-500 text-slate-950 font-bold text-center"
          : "p-2 rounded-lg bg-slate-950 border border-slate-800 text-slate-400 hover:border-cyan-500/50 text-center";
        btn.innerHTML = `<div>${cyc.id}</div><div class="text-[9px] mt-0.5">${cyc.state}</div>`;
        wf.appendChild(btn);
      });
    }

    function setCycle(idx) {
      currentCycle = (idx + CYCLES.length) % CYCLES.length;
      renderCycle();
    }
    function stepCycle(delta) { setCycle(currentCycle + delta); }
    function toggleSimPlay() {
      simPlaying = !simPlaying;
      document.getElementById("sim-play-btn").textContent = simPlaying ? "Pause Flow" : "Play Flow";
    }
    function narrateCurrentCycle() {
      const c = CYCLES[currentCycle];
      VoiceStudio.speak(`${activeArch}. ${c.title}. ${c.desc}`);
    }

    // =========================================================================
    // 3. IMAGE UPLOAD & LIVE INFERENCE TELEMETRY
    // =========================================================================
    function loadSampleTensor(kind) {
      const cv = document.getElementById("cv-orig");
      const ctx = cv.getContext("2d");
      ctx.fillStyle = "#020617";
      ctx.fillRect(0, 0, cv.width, cv.height);
      if (kind === "digits") {
        ctx.fillStyle = "#f8fafc";
        ctx.font = "bold 110px monospace";
        ctx.textAlign = "center";
        ctx.fillText("7", 110, 120);
      } else {
        for (let y = 0; y < 160; y += 16) {
          for (let x = 0; x < 220; x += 16) {
            ctx.fillStyle = (x + y) % 32 === 0 ? "#38bdf8" : "#0f172a";
            ctx.fillRect(x, y, 14, 14);
          }
        }
      }
      runImageInference();
    }

    function handleImageUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const img = new Image();
      img.onload = () => {
        const cv = document.getElementById("cv-orig");
        const ctx = cv.getContext("2d");
        ctx.drawImage(img, 0, 0, cv.width, cv.height);
        runImageInference();
      };
      img.src = URL.createObjectURL(file);
    }

    function runImageInference() {
      const prec = parseInt(document.getElementById("inf-prec").value, 10);
      const sparsity = parseInt(document.getElementById("inf-sparsity").value, 10);
      document.getElementById("inf-sparsity-val").textContent = `${sparsity}%`;

      const orig = document.getElementById("cv-orig");
      const quant = document.getElementById("cv-quant");
      const out = document.getElementById("cv-out");
      const oCtx = orig.getContext("2d");
      const qCtx = quant.getContext("2d");
      const outCtx = out.getContext("2d");

      const imgData = oCtx.getImageData(0, 0, orig.width, orig.height);
      const qData = qCtx.createImageData(orig.width, orig.height);
      const outData = outCtx.createImageData(orig.width, orig.height);

      const levels = prec === 4 ? 15 : 255;
      const thresh = (sparsity / 100) * 255;
      let zeroCount = 0;
      let mse = 0;
      const totalPx = orig.width * orig.height;

      for (let i = 0; i < imgData.data.length; i += 4) {
        const lum = 0.299 * imgData.data[i] + 0.587 * imgData.data[i + 1] + 0.114 * imgData.data[i + 2];
        let q = Math.round((lum / 255) * levels) * (255 / levels);
        if (q < thresh) { q = 0; zeroCount++; }
        mse += (lum - q) * (lum - q);

        qData.data[i] = q; qData.data[i + 1] = q; qData.data[i + 2] = q; qData.data[i + 3] = 255;
        const edge = Math.min(255, Math.max(0, q * 1.15));
        outData.data[i] = 0; outData.data[i + 1] = edge; outData.data[i + 2] = Math.min(255, edge * 1.2); outData.data[i + 3] = 255;
      }

      qCtx.putImageData(qData, 0, 0);
      outCtx.putImageData(outData, 0, 0);

      const effSparsity = ((zeroCount / totalPx) * 100).toFixed(1);
      const psnr = mse === 0 ? "48.0" : (10 * Math.log10((255 * 255) / (mse / totalPx))).toFixed(1);
      const acc = Math.max(72.0, (92.8 - (prec === 4 ? 1.4 : 0.2) - sparsity * 0.08)).toFixed(1);
      const baseTops = ARCH_META[activeArch].topsW;
      const effTops = (baseTops * (1 + (activeArch === "SAGE-CIM" || activeArch === "DBIM-CIM" ? sparsity / 120 : sparsity / 300))).toFixed(1);

      const metrics = [
        ["CIM Accuracy", `${acc}%`],
        ["PSNR", `${psnr} dB`],
        ["Eff. Sparsity", `${effSparsity}%`],
        ["Precision", `INT${prec}`],
        ["Efficiency", `${effTops} TOPS/W`],
        ["SoC Latency", `${(1.8 / (prec === 4 ? 2 : 1)).toFixed(2)} ms`]
      ];
      document.getElementById("inf-metrics").innerHTML = metrics.map(([k, v]) => `
        <div class="p-2.5 rounded-xl bg-slate-950 border border-slate-800">
          <div class="text-slate-400 text-[10px]">${k}</div>
          <div class="text-cyan-300 font-bold text-sm mt-0.5">${v}</div>
        </div>
      `).join("");
    }

    function downloadReportPNG() {
      const rep = document.createElement("canvas");
      rep.width = 900; rep.height = 360;
      const ctx = rep.getContext("2d");
      ctx.fillStyle = "#020617";
      ctx.fillRect(0, 0, 900, 360);
      ctx.fillStyle = "#22d3ee";
      ctx.font = "bold 20px Inter, sans-serif";
      ctx.fillText(`DCIM SoC Inference Report — ${activeArch}`, 28, 40);
      ctx.drawImage(document.getElementById("cv-orig"), 28, 70, 250, 180);
      ctx.drawImage(document.getElementById("cv-quant"), 320, 70, 250, 180);
      ctx.drawImage(document.getElementById("cv-out"), 612, 70, 250, 180);
      ctx.fillStyle = "#e2e8f0";
      ctx.font = "14px monospace";
      ctx.fillText("1. Original Input", 28, 275);
      ctx.fillText("2. Quantized & Pruned", 320, 275);
      ctx.fillText("3. CIM Output Feature", 612, 275);
      const a = document.createElement("a");
      a.download = `${activeArch}-inference-report.png`;
      a.href = rep.toDataURL("image/png");
      a.click();
    }

    // =========================================================================
    // 4. 60FPS SOC VIDEO WALKTHROUGH PLAYER + WEBM EXPORT
    // =========================================================================
    let vidArch = "HierCIM";
    let vidPlaying = false;
    let vidFrame = 0;

    function selectVideoArch(arch) {
      vidArch = arch;
      vidFrame = 0;
      document.getElementById("vid-status").textContent = `${vidArch} • Ready`;
      drawVideoFrame();
    }

    function drawVideoFrame() {
      const cv = document.getElementById("video-canvas");
      const ctx = cv.getContext("2d");
      ctx.fillStyle = "#020617";
      ctx.fillRect(0, 0, cv.width, cv.height);

      ctx.strokeStyle = "rgba(34,211,238,0.08)";
      for (let x = 0; x < cv.width; x += 32) { ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, cv.height); ctx.stroke(); }
      for (let y = 0; y < cv.height; y += 32) { ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(cv.width, y); ctx.stroke(); }

      ctx.fillStyle = "#22d3ee";
      ctx.font = "bold 20px Inter, sans-serif";
      ctx.fillText(`${vidArch} — 60fps SoC Dataflow Walkthrough`, 30, 42);

      const stages = ["Host & LPDDR", "DMA & Act-SRAM", "SRAM CIM Array", "Adder Tree & VPU"];
      const activeStage = Math.floor((vidFrame / 60) % 4);
      stages.forEach((st, i) => {
        const bx = 40 + i * 225;
        ctx.fillStyle = i === activeStage ? "#164e63" : "#0f172a";
        ctx.strokeStyle = i === activeStage ? "#22d3ee" : "#334155";
        ctx.lineWidth = 2;
        ctx.fillRect(bx, 110, 185, 110);
        ctx.strokeRect(bx, 110, 185, 110);
        ctx.fillStyle = "#f8fafc";
        ctx.font = "bold 15px Inter, sans-serif";
        ctx.fillText(st, bx + 16, 170);
      });

      const px = 40 + ((vidFrame * 5) % 860);
      ctx.beginPath();
      ctx.arc(px, 265, 10, 0, Math.PI * 2);
      ctx.fillStyle = "#22d3ee";
      ctx.fill();

      ctx.strokeStyle = "#34d399";
      ctx.lineWidth = 2;
      ctx.beginPath();
      for (let x = 40; x < 920; x += 20) {
        const high = ((x + Math.floor(vidFrame * 2)) % 40) < 20;
        ctx.lineTo(x, high ? 340 : 370);
      }
      ctx.stroke();
      ctx.fillStyle = "#94a3b8";
      ctx.font = "12px monospace";
      ctx.fillText("CLK / CIM_COMPUTE / ADDER_EN", 40, 405);

      if (vidPlaying) {
        vidFrame++;
        requestAnimationFrame(drawVideoFrame);
      }
    }

    function toggleVideoPlay() {
      vidPlaying = !vidPlaying;
      document.getElementById("vid-play-btn").textContent = vidPlaying ? "Pause Walkthrough" : "Play Walkthrough + Voice";
      if (vidPlaying) {
        document.getElementById("vid-status").textContent = `${vidArch} • Playing 60fps`;
        VoiceStudio.speak(`Now playing the ${vidArch} system on chip walkthrough. Weights load from LPDDR through DMA into the SRAM compute array, where parallel multiply accumulate operations feed the reduction tree and vector processing unit.`);
        drawVideoFrame();
      } else {
        VoiceStudio.stop();
        document.getElementById("vid-status").textContent = `${vidArch} • Paused`;
      }
    }

    function restartVideo() {
      vidFrame = 0;
      drawVideoFrame();
    }

    function exportCanvasWebm(canvasId, filename) {
      const cv = document.getElementById(canvasId);
      const stream = cv.captureStream(30);
      const rec = new MediaRecorder(stream, { mimeType: "video/webm" });
      const chunks = [];
      rec.ondataavailable = e => chunks.push(e.data);
      rec.onstop = () => {
        const blob = new Blob(chunks, { type: "video/webm" });
        const a = document.createElement("a");
        a.href = URL.createObjectURL(blob);
        a.download = filename;
        a.click();
      };
      rec.start();
      setTimeout(() => rec.stop(), 5000);
    }

    // =========================================================================
    // 5. DASH-FREE 10-SLIDE INTERACTIVE PPT DECK
    // =========================================================================
    const PPT_SLIDES = [
      {
        tag: "Slide 01 of 10",
        title: "Why Compute in Memory Matters",
        subtitle: "Overcoming the Von Neumann Memory Wall in Edge AI",
        bullets: [
          "Conventional processors spend over 60 percent of total energy shuttling weights between DRAM, SRAM caches, and ALU cores.",
          "Compute in Memory embeds arithmetic logic directly inside the SRAM array so stationary weights never leave memory.",
          "Eliminating off chip weight traffic unlocks orders of magnitude higher throughput per watt for edge neural networks."
        ],
        table: [
          ["Metric", "Von Neumann Processor", "Digital CIM Macro"],
          ["Data Movement", "High off chip traffic", "Stationary weights in SRAM"],
          ["Parallelism", "Limited by bus width", "Row parallel array compute"],
          ["Energy Focus", "Memory access dominated", "Compute dominated"]
        ],
        voiceScript: "Welcome to Slide One. Modern AI processors suffer from the Von Neumann memory wall, spending more than sixty percent of their energy simply moving weights between memory and compute units. Compute in memory solves this bottleneck by keeping weights stationary inside the SRAM array and performing arithmetic directly where the data lives."
      },
      {
        tag: "Slide 02 of 10",
        title: "SRAM Bitcell Fundamentals",
        subtitle: "From 6T Storage to Decoupled 8T and 10T Compute Cells",
        bullets: [
          "Standard 6T SRAM stores one bit in cross coupled inverters accessed through two pass gate transistors.",
          "During parallel row activation, 6T cells suffer from read disturb because shared bitlines can flip stored weights.",
          "Decoupled 8T and 10T bitcells add dedicated read compute ports, isolating the storage latch for disturb free computation."
        ],
        table: [
          ["Bitcell Type", "Transistors", "Read Disturb Immunity"],
          ["Standard 6T", "6", "Low under multi row compute"],
          ["Decoupled 8T", "8", "High with isolated read port"],
          ["NOR Compute 10T", "10", "Full digital rail to rail output"]
        ],
        voiceScript: "Slide Two covers SRAM bitcell fundamentals. A standard six transistor cell shares its bitlines for reading and writing, which causes read disturb when multiple rows turn on simultaneously. Decoupled eight transistor and ten transistor compute cells isolate the internal latch, allowing safe, parallel in memory computation."
      },
      {
        tag: "Slide 03 of 10",
        title: "Analog CIM Versus Digital CIM",
        subtitle: "Comparing Charge Domain Sensing Against Rail to Rail Logic",
        bullets: [
          "Analog CIM sums bitline currents or charge sharing voltages and converts results using power hungry ADCs.",
          "Process, voltage, and temperature variations degrade analog sensing margins and reduce neural network accuracy.",
          "Digital CIM executes bit exact Boolean multiplication and adder tree accumulation with zero ADC overhead and full noise immunity."
        ],
        table: [
          ["Property", "Analog CIM", "Digital CIM"],
          ["ADC Requirement", "Required per column", "Not required"],
          ["Accuracy", "Sensitive to PVT noise", "Bit exact digital match"],
          ["Technology Scaling", "Degrades at advanced nodes", "Scales cleanly with CMOS"]
        ],
        voiceScript: "Slide Three compares analog and digital compute in memory. Analog designs accumulate tiny currents on bitlines and rely on area hungry analog to digital converters that suffer from process, voltage, and temperature noise. Digital compute in memory replaces those converters with rail to rail logic gates and adder trees, delivering bit exact accuracy."
      },
      {
        tag: "Slide 04 of 10",
        title: "Matrix Multiplication Inside SRAM",
        subtitle: "Bit Serial Input Streaming and Parallel Bitwise Products",
        bullets: [
          "Multi bit input activations enter the array bit by bit from LSB to MSB across sequential clock cycles.",
          "Each SRAM bitcell multiplies its stored weight bit with the incoming activation bit using a local AND or NOR gate.",
          "Column adder trees sum the partial products and shift accumulate results across bit cycles to produce the exact MAC output."
        ],
        table: [
          ["Stage", "Hardware Block", "Operation"],
          ["1. Input Feed", "Bit Serial Serializer", "Streams activation bits per cycle"],
          ["2. Local Product", "SRAM Compute Bitcell", "Bitwise multiplication in memory"],
          ["3. Reduction", "Shift and Accumulate", "Combines weighted bit positions"]
        ],
        voiceScript: "Slide Four explains matrix multiplication inside SRAM. Activations stream into the wordlines one bit at a time from least significant bit to most significant bit. Inside every cell, local logic gates generate partial products in parallel, which are summed by column adder trees and combined using shift and accumulate registers."
      },
      {
        tag: "Slide 05 of 10",
        title: "Hierarchical Adder Tree Reduction",
        subtitle: "High Throughput Accumulation in HierCIM",
        bullets: [
          "Flat ripple carry adders create long critical paths that limit maximum clock frequency in large SRAM arrays.",
          "HierCIM organizes 4:3 compressors and compact full adders into a balanced logarithmic reduction tree.",
          "Balanced tree stages shorten carry propagation delay and boost throughput while lowering dynamic switching power."
        ],
        table: [
          ["Reduction Stage", "Circuit Primitive", "Purpose"],
          ["Stage 1", "4:3 Compressors", "Rapid partial product compression"],
          ["Stage 2", "4 Bit Full Adders", "Intermediate partial sum merging"],
          ["Stage 3", "64 Bit Tree Output", "Final accumulated MAC value"]
        ],
        voiceScript: "Slide Five introduces hierarchical adder tree reduction as used in HierCIM. Instead of slow ripple carry chains, partial products pass through four to three compressors and a balanced logarithmic adder tree. This shortens the critical path, increases operating frequency, and reduces switching energy."
      },
      {
        tag: "Slide 06 of 10",
        title: "Signed Sparsity Aware Accumulation",
        subtitle: "Zero Skipping and Pairwise Correction in SAGE CIM",
        bullets: [
          "Real neural networks contain high percentages of zero activations after ReLU and zero weights after pruning.",
          "SAGE CIM detects zero inputs before driving wordlines and gates downstream adder tree switching activity.",
          "Native two complement handling with pairwise delayed correction maintains exact signed arithmetic without extra sign extension overhead."
        ],
        table: [
          ["Feature", "Standard DCIM", "SAGE CIM"],
          ["Zero Inputs", "Full array switching", "Skipped via clock and input gating"],
          ["Signed Math", "Offset bias correction", "Native pairwise delayed correction"],
          ["Dynamic Power", "Constant per cycle", "Scales down with sparsity"]
        ],
        voiceScript: "Slide Six explores SAGE CIM, a signed and sparsity aware architecture. Because pruned weights and ReLU activations contain many zeros, SAGE CIM detects zero operands early and gates switching activity across the compute array and adder tree, saving dynamic power while maintaining exact signed results."
      },
      {
        tag: "Slide 07 of 10",
        title: "Runtime Tile Adaptive SIMD Fabric",
        subtitle: "Dynamic Precision Reconfiguration in ATOM CIM",
        bullets: [
          "Different layers in CNNs and Transformers require different bit precisions, from INT4 in hidden layers to INT8 or INT16 at boundaries.",
          "ATOM CIM links 16 independent 10T NOR DCIM tiles in a 4 by 4 fabric that fuses or splits at runtime.",
          "Reconfigurable inter tile routing adapts bit width on the fly without wasting silicon area on separate fixed macros."
        ],
        table: [
          ["Precision Mode", "Tile Grouping", "Target Workload"],
          ["INT4 Mode", "16 Independent Tiles", "High density convolutional layers"],
          ["INT8 Mode", "8 Paired Tiles", "Standard edge inference"],
          ["INT16 Mode", "4 Quad Clusters", "Sensitive first and final layers"]
        ],
        voiceScript: "Slide Seven presents ATOM CIM, a runtime tile adaptive fabric. Sixteen ten transistor compute tiles operate independently for four bit inference or dynamically fuse into paired and quad clusters for eight bit and sixteen bit precision, matching layer sensitivity without dark silicon."
      },
      {
        tag: "Slide 08 of 10",
        title: "Dynamic Bitline Selective Bypass",
        subtitle: "Path Selection and Energy Optimization in DBIM CIM",
        bullets: [
          "DBIM CIM evaluates bitline compute patterns dynamically and bypasses redundant reduction stages when partial sums are trivial.",
          "Selective bypass multiplexers route active signals directly to higher adder levels, cutting intermediate gate toggling.",
          "Lower capacitance switching improves energy efficiency across both dense and sparse feature maps."
        ],
        table: [
          ["Execution Condition", "Datapath Action", "Hardware Benefit"],
          ["Dense Active Column", "Full MAC reduction path", "Exact full throughput compute"],
          ["Sparse Column", "Selective bypass path", "Skips redundant adder stages"],
          ["All Zero Group", "Output forced zero", "Minimal switching capacitance"]
        ],
        voiceScript: "Slide Eight covers DBIM CIM, which uses dynamic bitline computation with a selective bypass datapath. When partial sums are trivial or sparse, control logic bypasses intermediate reduction stages, lowering switching capacitance and saving energy without sacrificing throughput."
      },
      {
        tag: "Slide 09 of 10",
        title: "CNN Layer Wise Mapping on 64 Banks",
        subtitle: "Tiling, Bank Allocation, and Partial Sum Reuse",
        bullets: [
          "A 65nm macro with 64 banks of 64 by 4 bitcells maps convolution kernels across banks for simultaneous channel computation.",
          "Input feature maps broadcast horizontally across bank rows so each loaded pixel is reused across dozens of filters.",
          "Large layers that exceed single bank capacity are tiled sequentially with intermediate partial sums accumulated in the output buffer."
        ],
        table: [
          ["CNN Layer", "Mapping Strategy", "Primary Reuse"],
          ["Conv1 (3x3x3)", "Replicated across banks", "High input pixel broadcast"],
          ["Deep Conv Blocks", "Channel tiled across 64 banks", "Stationary kernel weights"],
          ["Fully Connected", "Vector matrix bank striping", "Parallel partial sum reduction"]
        ],
        voiceScript: "Slide Nine demonstrates layer wise convolutional neural network mapping across sixty four SRAM banks. Kernels are distributed across banks while input activations broadcast horizontally for maximum data reuse. Layers larger than one macro are tiled across cycles, with partial sums merged in the on chip output buffer."
      },
      {
        tag: "Slide 10 of 10",
        title: "Complete SoC Execution Flow (T0 to T9)",
        subtitle: "From Host CPU Setup and DMA Transfer to Writeback IRQ",
        bullets: [
          "Cycles T0 to T2 configure control registers via the host processor and stream weights from LPDDR through DMA into SRAM bitcells.",
          "Cycles T3 to T6 fetch input activations into ping pong buffers, execute bit serial CIM MAC cycles, and reduce partial sums.",
          "Cycles T7 to T9 apply bias, ReLU, and requantization in the VPU, write outputs back to DRAM, and raise the completion interrupt."
        ],
        table: [
          ["Phase", "Cycles", "Active SoC Blocks"],
          ["Weight Load", "T0 to T2", "Host CPU, DMA Ch0, AXI4, Row Decoder"],
          ["In Memory Compute", "T3 to T6", "Act SRAM, CIM Array, Adder Tree"],
          ["Post Process and WB", "T7 to T9", "VPU, Out SRAM, DMA Ch2, IRQ"]
        ],
        voiceScript: "Finally, Slide Ten traces the complete ten cycle system on chip flow. In cycles T0 to T2, the host processor configures registers and DMA loads weights into the SRAM banks. From T3 to T6, activations stream through the compute array and adder tree. Finally, from T7 to T9, the vector processing unit applies bias and ReLU, writes results back to memory, and fires the completion interrupt."
      }
    ];

    let currentSlideIdx = 0;

    function renderSlide() {
      const s = PPT_SLIDES[currentSlideIdx];
      document.getElementById("ppt-counter").textContent = s.tag;
      document.getElementById("ppt-tag").textContent = s.tag;
      document.getElementById("ppt-title").textContent = s.title;
      document.getElementById("ppt-subtitle").textContent = s.subtitle;
      document.getElementById("ppt-transcript").textContent = s.voiceScript;
      document.getElementById("ppt-bullets").innerHTML = s.bullets.map(b => `<li>${b}</li>`).join("");
      document.getElementById("ppt-table").innerHTML = s.table.map((row, rIdx) => `
        <tr class="${rIdx === 0 ? 'bg-slate-800 text-cyan-300 font-bold' : 'bg-slate-950/70 border-t border-slate-800 text-slate-300'}">
          ${row.map(cell => `<td class="p-2.5">${cell}</td>`).join("")}
        </tr>
      `).join("");
    }

    function changeSlide(delta) {
      VoiceStudio.stop();
      currentSlideIdx = (currentSlideIdx + delta + PPT_SLIDES.length) % PPT_SLIDES.length;
      renderSlide();
    }

    function playCurrentSlideVoice() {
      const s = PPT_SLIDES[currentSlideIdx];
      VoiceStudio.speak(s.voiceScript, () => {
        if (document.getElementById("ppt-auto-adv")?.checked && currentSlideIdx < PPT_SLIDES.length - 1) {
          currentSlideIdx++;
          renderSlide();
          playCurrentSlideVoice();
        }
      });
    }

    // =========================================================================
    // 6. ACADEMY TABS, LECTURES, SANDBOX & CHECKLIST
    // =========================================================================
    function switchAcademyTab(tab) {
      document.querySelectorAll(".acad-panel").forEach(p => p.classList.add("hidden"));
      document.getElementById(`panel-${tab}`).classList.remove("hidden");
      document.querySelectorAll(".acad-tab").forEach(b => {
        b.className = "acad-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 border border-slate-700";
      });
      document.getElementById(`tab-${tab}`).className = "acad-tab px-4 py-2 rounded-xl text-xs font-bold bg-cyan-500 text-slate-950";
    }

    const LECTURES = [
      { title: "Lecture 1: Analog vs Digital CIM", script: "Analog compute in memory accumulates charge on bitlines and requires analog to digital converters. Digital compute in memory uses rail to rail logic gates and adder trees for bit exact accuracy and superior CMOS scaling." },
      { title: "Lecture 2: Matrix Multiplication in SRAM", script: "In digital SRAM compute in memory, weights stay stationary in bitcells while input activations stream bit serially along wordlines. Local logic gates produce partial products that sum inside column adder trees." },
      { title: "Lecture 3: CNN Layer Wise Mapping", script: "A sixty four bank SRAM macro distributes convolution filters across banks while broadcasting input pixels horizontally. Larger layers are tiled across cycles with partial sums accumulated in the output buffer." },
      { title: "Lecture 4: End to End DCIM Design", script: "Designing a digital compute in memory macro starts with selecting a disturb free bitcell, sizing the adder tree, verifying Monte Carlo stability in Spectre, and integrating DMA and AXI4 control at the system on chip level." }
    ];
    let activeLecture = 0;

    function selectLecture(idx) {
      activeLecture = idx;
      document.getElementById("lec-title").textContent = LECTURES[idx].title;
      const cv = document.getElementById("lec-canvas");
      const ctx = cv.getContext("2d");
      ctx.fillStyle = "#020617";
      ctx.fillRect(0, 0, cv.width, cv.height);
      ctx.fillStyle = "#22d3ee";
      ctx.font = "bold 24px Inter, sans-serif";
      ctx.fillText(LECTURES[idx].title, 40, 60);
      ctx.fillStyle = "#cbd5e1";
      ctx.font = "16px Inter, sans-serif";
      ctx.fillText("Click 'Play Lecture Narration' below for Clear Voice Studio audio.", 40, 110);
      for (let i = 0; i < 4; i++) {
        ctx.fillStyle = "#0f172a";
        ctx.strokeStyle = "#22d3ee";
        ctx.fillRect(40 + i * 220, 160, 190, 120);
        ctx.strokeRect(40 + i * 220, 160, 190, 120);
        ctx.fillStyle = "#f8fafc";
        ctx.font = "bold 14px monospace";
        ctx.fillText(`Stage ${i + 1}`, 60 + i * 220, 225);
      }
    }

    function playLectureVoice() {
      VoiceStudio.speak(LECTURES[activeLecture].script);
    }

    function updateSandbox() {
      const noise = parseInt(document.getElementById("sb-noise").value, 10);
      const adc = parseInt(document.getElementById("sb-adc").value, 10);
      document.getElementById("sb-noise-val").textContent = `${noise}%`;
      document.getElementById("sb-adc-val").textContent = `${adc}-bit`;
      const analogAcc = Math.max(45, 91.5 - noise * 0.42 - (8 - adc) * 1.6).toFixed(1);
      const adcPwr = Math.min(82, 38 + adc * 5);
      document.getElementById("sb-analog-acc").textContent = `${analogAcc}%`;
      document.getElementById("sb-analog-pwr").textContent = `ADC Overhead: ${adcPwr}% of macro power`;
    }

    const DESIGN_STEPS = [
      "1. Define target workload precision (INT4/INT8/INT16) and TOPS/W budget",
      "2. Select disturb-free compute bitcell (8T or 10T decoupled SRAM)",
      "3. Run 1000-point Monte Carlo SNM and PVT corner checks in Spectre",
      "4. Architect hierarchical 4:3 compressor and balanced adder tree",
      "5. Integrate zero-skipping sparsity gating and signed arithmetic",
      "6. Verify RTL-to-Gate equivalence with Golden Reference vectors",
      "7. Complete physical layout, DRC/LVS, and PEX post-layout simulation",
      "8. Wrap macro with AXI4, DMA, Ping-Pong SRAM, and VPU for SoC tapeout"
    ];

    function renderChecklist() {
      const saved = JSON.parse(localStorage.getItem("cim_checklist") || "{}");
      const box = document.getElementById("design-checklist");
      box.innerHTML = DESIGN_STEPS.map((step, i) => `
        <label class="flex items-start gap-2.5 p-3 rounded-xl bg-slate-950 border border-slate-800 cursor-pointer">
          <input type="checkbox" ${saved[i] ? "checked" : ""} onchange="toggleStep(${i}, this.checked)" class="mt-0.5 accent-cyan-400" />
          <span class="${saved[i] ? 'line-through text-slate-500' : 'text-slate-200'}">${step}</span>
        </label>
      `).join("");
    }

    function toggleStep(i, val) {
      const saved = JSON.parse(localStorage.getItem("cim_checklist") || "{}");
      saved[i] = val;
      localStorage.setItem("cim_checklist", JSON.stringify(saved));
      renderChecklist();
    }

    function downloadStudyNotes() {
      const text = "SRAM-Based Digital Compute-in-Memory Study Notes\n\n" + DESIGN_STEPS.join("\n");
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([text], { type: "text/plain" }));
      a.download = "DCIM-Design-Study-Notes.txt";
      a.click();
    }

    // =========================================================================
    // 7. PUBLICATIONS LIST + BIBTEX COPY
    // =========================================================================
    const PUBS = [
      { type: "journal", title: "HierCIM: A 16-Kb SRAM-Based Digital CIM Macro With Hierarchical Adder-Tree Accumulation for Edge CNN Inference", venue: "IEEE Transactions on VLSI Systems, vol. 34, no. 9, pp. 2924-2934, Sept. 2026", doi: "10.1109/TVLSI.2026.3697581" },
      { type: "journal", title: "SAGE-CIM: An All-Digital SRAM Compute-in-Memory Macro With Signed, Sparsity-Aware Accumulation and Pairwise Delayed Correction", venue: "IEEE Transactions on Circuits and Systems I (Under Review, Dec. 2026)", doi: "TCAS-I-03061-2026" },
      { type: "patent", title: "DBIM-CIM: Dynamic Bitline Computation-in-Memory Using Selective-Bypass MAC", venue: "Indian Patent Application No. 202621070613 (Published 2026)", doi: "202621070613" },
      { type: "conference", title: "4.608-TOPS SRAM Based DCIM Macro with Hierarchical Accumulation for Quantized CNNs", venue: "IEEE 30th International Symposium on VLSI Design and Test (VDAT), 2026", doi: "10.1109/VDAT72243.2026.11704599" },
      { type: "conference", title: "Comprehensive Noise Modeling and Analysis for SRAM, RRAM, and MRAM for Analog In-Memory Computing", venue: "IEEE 19th International Conference on Industrial and Information Systems (ICIIS), 2026", doi: "10.1109/ICIIS69028.2026.11450765" },
      { type: "conference", title: "Enhancing Edge AI: A Digital Compute-In-Memory SRAM Macro for Vector Matrix Multiplication", venue: "IEEE 7th International Conference on Emerging Electronics (ICEE), 2025", doi: "10.1109/ICEE67165.2025.11409700" },
      { type: "conference", title: "A Novel 4-Bit CMOS-Based Full Adder for Low-Power IoT and Edge Computing Applications", venue: "IEEE 22nd International SoC Design Conference (ISOCC), 2025", doi: "10.1109/ISOCC66390.2025.11329980" }
    ];

    function filterPubs(cat) {
      const list = document.getElementById("pub-list");
      const items = cat === "all" ? PUBS : PUBS.filter(p => p.type === cat);
      list.innerHTML = items.map(p => `
        <div class="p-4 rounded-xl bg-slate-900 border border-slate-800 flex flex-col md:flex-row md:items-center justify-between gap-3">
          <div>
            <div class="text-sm font-bold text-white">${p.title}</div>
            <div class="text-xs text-slate-400 mt-1">${p.venue} • <span class="font-mono text-cyan-400">${p.doi}</span></div>
          </div>
          <button onclick="navigator.clipboard.writeText('@article{vishwakarma2026, title={${p.title}}, note={${p.doi}}}')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-semibold text-cyan-300 shrink-0 no-print">Copy BibTeX</button>
        </div>
      `).join("");
    }

    // =========================================================================
    // INIT
    // =========================================================================
    window.addEventListener("DOMContentLoaded", () => {
      selectArch("HierCIM");
      loadSampleTensor("digits");
      drawVideoFrame();
      renderSlide();
      selectLecture(0);
      updateSandbox();
      renderChecklist();
      filterPubs("all");
      simTimer = setInterval(() => {
        if (simPlaying) stepCycle(1);
      }, 2200);
    });
  </script>
</body>
</html>