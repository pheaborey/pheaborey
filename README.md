<!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Phea Borey (ភារ បូរី) — Software Developer & IT Solutions Architect</title>
  <meta name="description" content="Portfolio of Phea Borey (ភារ បូរី), Software Developer, IT Solutions Architect, and Founder of Borey Technology 2 based in Phnom Penh, Cambodia." />
  
  <!-- Google Fonts: Inter, JetBrains Mono & Kantumruy Pro (Khmer script support) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&family=Kantumruy+Pro:wght@400;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Kantumruy Pro', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
            khmer: ['Kantumruy Pro', 'sans-serif'],
          },
          colors: {
            brand: {
              400: '#38bdf8',
              500: '#0ea5e9',
              600: '#0284c7',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Subtle developer grid background */
    .bg-grid-pattern {
      background-size: 32px 32px;
      background-image: 
        linear-gradient(to right, rgba(148, 163, 184, 0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(148, 163, 184, 0.06) 1px, transparent 1px);
    }
    .dark .bg-grid-pattern {
      background-image: 
        linear-gradient(to right, rgba(56, 189, 248, 0.05) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(56, 189, 248, 0.05) 1px, transparent 1px);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(100, 116, 139, 0.4);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(14, 165, 233, 0.6);
    }

    /* Print Stylesheet for clean 1-page Resume printing */
    @media print {
      body * {
        visibility: hidden;
      }
      #resume-printable, #resume-printable * {
        visibility: visible;
      }
      #resume-printable {
        position: fixed;
        left: 0;
        top: 0;
        width: 100%;
        background: white !important;
        color: #0f172a !important;
        padding: 0 !important;
        margin: 0 !important;
        box-shadow: none !important;
      }
      .no-print {
        display: none !important;
      }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 font-sans antialiased selection:bg-sky-500/30 selection:text-sky-400 transition-colors duration-300 bg-grid-pattern">

  <!-- Toast Notification Container -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="flex items-center gap-3 px-4 py-3 rounded-xl bg-slate-900 dark:bg-slate-800 text-white border border-sky-500/40 shadow-xl shadow-sky-950/30 text-sm font-medium">
      <span class="flex h-2.5 w-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
      <span id="toast-message">Copied to clipboard!</span>
    </div>
  </div>

  <!-- Sticky Navigation Bar -->
  <header class="sticky top-0 z-40 backdrop-blur-md bg-white/80 dark:bg-slate-950/80 border-b border-slate-200/80 dark:border-slate-800/80">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <!-- Brand / Terminal Prompt -->
      <a href="#" class="flex items-center gap-2.5 group">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-sky-500 to-blue-600 flex items-center justify-center text-white font-mono font-bold text-sm shadow-md shadow-sky-500/20 group-hover:scale-105 transition-transform">
          PB
        </div>
        <div class="flex flex-col">
          <span class="font-bold text-sm sm:text-base tracking-tight text-slate-900 dark:text-white leading-none">
            pheaborey<span class="text-sky-500">.github.io</span>
          </span>
          <span class="text-[11px] font-mono text-slate-500 dark:text-slate-400 mt-0.5">Borey Technology 2</span>
        </div>
      </a>

      <!-- Desktop Nav Links -->
      <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600 dark:text-slate-300">
        <a href="#about" class="hover:text-sky-500 dark:hover:text-sky-400 transition-colors">About</a>
        <a href="#projects" class="hover:text-sky-500 dark:hover:text-sky-400 transition-colors">Projects</a>
        <a href="#skills" class="hover:text-sky-500 dark:hover:text-sky-400 transition-colors">Skills</a>
        <a href="#experience" class="hover:text-sky-500 dark:hover:text-sky-400 transition-colors">Experience</a>
        <a href="#contact" class="hover:text-sky-500 dark:hover:text-sky-400 transition-colors">Contact</a>
      </nav>

      <!-- Actions: Theme Toggle & Mobile Menu -->
      <div class="flex items-center gap-2">
        <button id="theme-toggle" aria-label="Toggle Dark/Light Theme" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 hover:border-sky-500/50 hover:text-sky-500 transition-all">
          <!-- Sun Icon (shown in dark mode) -->
          <svg id="icon-sun" class="w-4 h-4 hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <circle cx="12" cy="12" r="4"></circle>
            <path d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32l1.41 1.41M2 12h2m16 0h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"></path>
          </svg>
          <!-- Moon Icon (shown in light mode) -->
          <svg id="icon-moon" class="w-4 h-4 block dark:hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
          </svg>
        </button>

        <button id="mobile-menu-btn" aria-label="Open Navigation Menu" class="md:hidden p-2.5 rounded-xl bg-slate-100 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"></path>
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div id="mobile-menu" class="hidden md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 px-4 py-4 space-y-2">
      <a href="#about" class="block px-3 py-2 rounded-lg text-sm font-medium hover:bg-slate-100 dark:hover:bg-slate-900">About</a>
      <a href="#projects" class="block px-3 py-2 rounded-lg text-sm font-medium hover:bg-slate-100 dark:hover:bg-slate-900">Projects</a>
      <a href="#skills" class="block px-3 py-2 rounded-lg text-sm font-medium hover:bg-slate-100 dark:hover:bg-slate-900">Skills & Stack</a>
      <a href="#experience" class="block px-3 py-2 rounded-lg text-sm font-medium hover:bg-slate-100 dark:hover:bg-slate-900">Experience</a>
      <a href="#contact" class="block px-3 py-2 rounded-lg text-sm font-medium hover:bg-slate-100 dark:hover:bg-slate-900">Contact</a>
    </div>
  </header>

  <main class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">

    <!-- HERO SECTION -->
    <section class="pt-14 pb-20 md:pt-24 md:pb-28">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
        <!-- Left Column: Intro & CTAs -->
        <div class="lg:col-span-7 space-y-6">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-sky-500/10 border border-sky-500/25 text-sky-600 dark:text-sky-400 text-xs font-mono font-medium">
            <span class="w-2 h-2 rounded-full bg-emerald-500 animate-ping"></span>
            <span>Available for Software & IT Architecture Projects</span>
          </div>

          <div class="space-y-3">
            <p class="text-sm sm:text-base font-mono text-slate-500 dark:text-slate-400">
              $ whoami <span class="text-sky-500">→</span> Phnom Penh, Cambodia
            </p>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 dark:text-white leading-[1.12]">
              Phea Borey
              <span class="block sm:inline font-khmer font-bold text-3xl sm:text-4xl lg:text-5xl text-sky-500 mt-1 sm:mt-0 sm:ml-2">(ភារ បូរី)</span>
            </h1>
            <h2 class="text-lg sm:text-xl font-semibold text-slate-700 dark:text-slate-300 leading-snug">
              Software Developer & IT Solutions Architect <span class="text-sky-500">|</span> Founder at <span class="text-slate-900 dark:text-white underline decoration-sky-500/60 decoration-2 underline-offset-4">Borey Technology 2</span>
            </h2>
          </div>

          <p class="text-base text-slate-600 dark:text-slate-400 max-w-2xl leading-relaxed">
            Bridging full-stack web & desktop software development, AI-accelerated engineering workflows, and enterprise IT & CCTV infrastructure to power modern businesses across Cambodia.
          </p>

          <!-- Action Buttons -->
          <div class="flex flex-wrap items-center gap-3.5 pt-2">
            <a href="#projects" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-sky-500 hover:bg-sky-600 text-white font-semibold text-sm shadow-lg shadow-sky-500/25 transition-all hover:-translate-y-0.5">
              <span>View Projects</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3"></path>
              </svg>
            </a>

            <a href="#contact" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-white dark:bg-slate-900 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-900 dark:text-white border border-slate-200 dark:border-slate-700 font-semibold text-sm transition-all hover:-translate-y-0.5">
              <span>Contact Me</span>
            </a>

            <button onclick="openResumeModal()" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-slate-900 dark:bg-slate-800/80 hover:bg-slate-800 dark:hover:bg-slate-700 text-slate-100 border border-slate-700 font-mono text-xs sm:text-sm font-medium transition-all hover:-translate-y-0.5">
              <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
              </svg>
              <span>Download / Print Resume</span>
            </button>
          </div>
        </div>

        <!-- Right Column: Developer Terminal Card -->
        <div class="lg:col-span-5">
          <div class="rounded-2xl bg-slate-900 border border-slate-800 shadow-2xl shadow-sky-950/20 overflow-hidden">
            <!-- Window Header -->
            <div class="flex items-center justify-between px-4 py-3 bg-slate-950/90 border-b border-slate-800">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full bg-rose-500/90"></span>
                <span class="w-3 h-3 rounded-full bg-amber-400/90"></span>
                <span class="w-3 h-3 rounded-full bg-emerald-500/90"></span>
              </div>
              <span class="text-xs font-mono text-slate-400">borey@phnompenh:~/profile.json</span>
              <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-sky-500/10 text-sky-400 border border-sky-500/20">UTF-8</span>
            </div>

            <!-- JSON Profile Output -->
            <div class="p-5 sm:p-6 font-mono text-xs sm:text-sm leading-relaxed text-slate-300 overflow-x-auto">
              <pre><code>{
  <span class="text-sky-400">"name"</span>: <span class="text-emerald-400">"Phea Borey (ភារ បូរី)"</span>,
  <span class="text-sky-400">"company"</span>: <span class="text-emerald-400">"Borey Technology 2"</span>,
  <span class="text-sky-400">"location"</span>: <span class="text-emerald-400">"Phnom Penh, Cambodia"</span>,
  <span class="text-sky-400">"education"</span>: <span class="text-emerald-400">"B.Sc. Computer Science (PPIU)"</span>,
  <span class="text-sky-400">"core_focus"</span>: [
    <span class="text-amber-300">"Full-Stack Web & Desktop Apps"</span>,
    <span class="text-amber-300">"POS & Business Systems (BMS)"</span>,
    <span class="text-amber-300">"AI Agent & TTS Workflows"</span>,
    <span class="text-amber-300">"Enterprise IT & IP CCTV"</span>
  ],
  <span class="text-sky-400">"github"</span>: <span class="text-emerald-400">"github.com/pheaborey"</span>
}</code></pre>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ABOUT ME SECTION -->
    <section id="about" class="py-16 border-t border-slate-200/80 dark:border-slate-800/80">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-sky-500 font-semibold">01 // Background</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white mt-1">About Me</h2>
        </div>
        <p class="text-sm font-mono text-slate-500 dark:text-slate-400">Software Engineering + Real-World Infrastructure</p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Main Narrative Card -->
        <div class="lg:col-span-2 p-6 sm:p-8 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
          <p class="text-slate-700 dark:text-slate-300 leading-relaxed">
            I am <strong class="text-slate-900 dark:text-white">Phea Borey (ភារ បូរី)</strong>, a Phnom Penh-based Software Developer, IT Solutions Architect, and Founder of <strong class="text-sky-500">Borey Technology 2</strong>. Holding a <strong class="text-slate-900 dark:text-white">B.Sc. in Computer Science from Phnom Penh International University (2013–2017)</strong>, my career is built at the intersection of modern software craftsmanship and mission-critical hardware deployment.
          </p>
          <p class="text-slate-600 dark:text-slate-400 leading-relaxed">
            Before establishing Borey Technology 2, I honed my engineering and systems administration expertise as an <strong class="text-slate-800 dark:text-slate-200">IT Software Programmer at CamZone (2019–2021)</strong> and <strong class="text-slate-800 dark:text-slate-200">IT Support Specialist at Angkor Certified Accountant (2018–2019)</strong>. Today, I combine full-stack web & desktop development, AI workflow automation, and enterprise IP CCTV/network architecture to deliver complete end-to-end digital transformation for retail, corporate, and commercial clients.
          </p>
        </div>

        <!-- Quick Facts / Highlights Card -->
        <div class="p-6 sm:p-8 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between space-y-5">
          <div class="space-y-4">
            <div class="flex items-start gap-3.5">
              <div class="p-2.5 rounded-xl bg-sky-500/10 text-sky-500 shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path d="M22 10v6M2 10l10-5 10 5-10 5z"></path>
                  <path d="M6 12v5c3 3 9 3 12 0v-5"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-sm font-semibold text-slate-900 dark:text-white">B.Sc. Computer Science</h3>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Phnom Penh International University (2013–2017)</p>
              </div>
            </div>

            <div class="flex items-start gap-3.5">
              <div class="p-2.5 rounded-xl bg-emerald-500/10 text-emerald-500 shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-sm font-semibold text-slate-900 dark:text-white">Full-Stack & AI Integration</h3>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Modern web apps, desktop POS, & Khmer AI tools</p>
              </div>
            </div>

            <div class="flex items-start gap-3.5">
              <div class="p-2.5 rounded-xl bg-amber-500/10 text-amber-500 shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-sm font-semibold text-slate-900 dark:text-white">Enterprise Infrastructure</h3>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Dahua PoE NVR/CCTV, networks & workstations</p>
              </div>
            </div>
          </div>

          <div class="pt-4 border-t border-slate-100 dark:border-slate-800 flex items-center justify-between text-xs font-mono text-slate-500">
            <span>Languages</span>
            <span class="text-slate-800 dark:text-slate-200 font-medium">Khmer (Native) • English</span>
          </div>
        </div>
      </div>
    </section>

    <!-- FEATURED PROJECTS SECTION -->
    <section id="projects" class="py-16 border-t border-slate-200/80 dark:border-slate-800/80">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-8 gap-4">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-sky-500 font-semibold">02 // Portfolio</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white mt-1">Featured Projects</h2>
        </div>

        <!-- Category Filter Buttons -->
        <div id="project-filters" class="flex flex-wrap gap-2">
          <button data-filter="all" class="filter-btn active px-3.5 py-2 rounded-xl text-xs font-semibold bg-sky-500 text-white shadow-sm transition-all">
            All (6)
          </button>
          <button data-filter="web" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-800 hover:border-sky-500/50 transition-all">
            Web & Full-Stack
          </button>
          <button data-filter="desktop" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-800 hover:border-sky-500/50 transition-all">
            Desktop & POS
          </button>
          <button data-filter="ai" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-800 hover:border-sky-500/50 transition-all">
            AI & Tools
          </button>
        </div>
      </div>

      <!-- Projects Grid -->
      <div id="projects-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">

        <!-- Project 1: BMS -->
        <article data-category="web" class="project-card group flex flex-col justify-between p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 hover:border-sky-500/60 shadow-sm hover:shadow-xl hover:shadow-sky-500/5 transition-all duration-300">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold bg-sky-500/10 text-sky-600 dark:text-sky-400">
                Web & Full-Stack
              </span>
              <a href="https://github.com/pheaborey/BMS" target="_blank" rel="noopener noreferrer" aria-label="BMS GitHub Repository" class="text-slate-400 hover:text-sky-500 transition-colors">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"></path>
                </svg>
              </a>
            </div>
            <h3 class="text-lg font-bold text-slate-900 dark:text-white group-hover:text-sky-500 transition-colors">
              BMS (Business Management System)
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400 mt-2 leading-relaxed">
              Full-stack business operations platform engineered for streamlined inventory, sales, and workflow management, deployed on Vercel with serverless PostgreSQL.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 dark:border-slate-800/80">
            <div class="flex flex-wrap gap-1.5 mb-3">
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">TanStack Start</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">FastAPI</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">PostgreSQL (Neon)</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Vercel</span>
            </div>
            <a href="https://github.com/pheaborey/BMS" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-mono font-semibold text-sky-500 hover:underline">
              <span>github.com/pheaborey/BMS</span>
              <span>↗</span>
            </a>
          </div>
        </article>

        <!-- Project 2: Borey Technology 2 Portal -->
        <article data-category="web" class="project-card group flex flex-col justify-between p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 hover:border-sky-500/60 shadow-sm hover:shadow-xl hover:shadow-sky-500/5 transition-all duration-300">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold bg-sky-500/10 text-sky-600 dark:text-sky-400">
                Web & Full-Stack
              </span>
              <span class="text-xs font-mono text-emerald-500 flex items-center gap-1">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Flagship
              </span>
            </div>
            <h3 class="text-lg font-bold text-slate-900 dark:text-white group-hover:text-sky-500 transition-colors">
              Borey Technology 2 E-Commerce & Service Portal
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400 mt-2 leading-relaxed">
              Modern commercial storefront featuring IT hardware & CCTV catalogs, interactive software/web live demos, customer authentication, and frictionless guest checkout.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 dark:border-slate-800/80">
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">React</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">TypeScript</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Auth & Checkout</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Live Demos</span>
            </div>
          </div>
        </article>

        <!-- Project 3: BoreyPOS -->
        <article data-category="desktop" class="project-card group flex flex-col justify-between p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 hover:border-sky-500/60 shadow-sm hover:shadow-xl hover:shadow-sky-500/5 transition-all duration-300">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold bg-indigo-500/10 text-indigo-600 dark:text-indigo-400">
                Desktop & POS
              </span>
              <span class="text-xs font-mono text-slate-400">Windows</span>
            </div>
            <h3 class="text-lg font-bold text-slate-900 dark:text-white group-hover:text-sky-500 transition-colors">
              BoreyPOS
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400 mt-2 leading-relaxed">
              Custom C# Windows desktop Point-of-Sale system crafted with bespoke rounded UI controls, real-time stock/inventory tracking, barcode support, and thermal receipt printing.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 dark:border-slate-800/80">
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">C# / .NET</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Custom UI Controls</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">ESC/POS Printing</span>
            </div>
          </div>
        </article>

        <!-- Project 4: Telegram Mini App Storefront -->
        <article data-category="web" class="project-card group flex flex-col justify-between p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 hover:border-sky-500/60 shadow-sm hover:shadow-xl hover:shadow-sky-500/5 transition-all duration-300">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold bg-sky-500/10 text-sky-600 dark:text-sky-400">
                Web & Full-Stack
              </span>
              <span class="text-xs font-mono text-slate-400">KH • EN • ZH</span>
            </div>
            <h3 class="text-lg font-bold text-slate-900 dark:text-white group-hover:text-sky-500 transition-colors">
              Telegram Mini App Storefront
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400 mt-2 leading-relaxed">
              Mobile-first responsive commerce mini-app embedded natively inside Telegram, featuring instant cart management and full trilingual localization (Khmer, English, Chinese).
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 dark:border-slate-800/80">
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Telegram WebApp API</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">i18n (KH/EN/CN)</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Mobile-First</span>
            </div>
          </div>
        </article>

        <!-- Project 5: Borey Soft Installer -->
        <article data-category="desktop" class="project-card group flex flex-col justify-between p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 hover:border-sky-500/60 shadow-sm hover:shadow-xl hover:shadow-sky-500/5 transition-all duration-300">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold bg-indigo-500/10 text-indigo-600 dark:text-indigo-400">
                Desktop & POS
              </span>
              <span class="text-xs font-mono text-slate-400">SysAdmin Tool</span>
            </div>
            <h3 class="text-lg font-bold text-slate-900 dark:text-white group-hover:text-sky-500 transition-colors">
              Borey Soft Installer
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400 mt-2 leading-relaxed">
              Standalone zero-dependency Windows HTA utility launcher styled with a clean flat macOS-inspired interface and real-time local file/folder deployment status tracking.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 dark:border-slate-800/80">
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Windows HTA</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">VBScript / JS</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">macOS-Style UI</span>
            </div>
          </div>
        </article>

        <!-- Project 6: Khmer TTS Desktop Studio -->
        <article data-category="ai" class="project-card group flex flex-col justify-between p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 hover:border-sky-500/60 shadow-sm hover:shadow-xl hover:shadow-sky-500/5 transition-all duration-300">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold bg-emerald-500/10 text-emerald-600 dark:text-emerald-400">
                AI & Tools
              </span>
              <span class="text-xs font-mono text-slate-400">Khmer NLP / Audio</span>
            </div>
            <h3 class="text-lg font-bold text-slate-900 dark:text-white group-hover:text-sky-500 transition-colors">
              Khmer TTS Desktop Studio
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400 mt-2 leading-relaxed">
              Python-based Windows desktop studio converting Khmer Unicode text into natural-sounding, downloadable MP3 voiceovers for video editing, ads, and media production.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 dark:border-slate-800/80">
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Python</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Neural TTS</span>
              <span class="px-2 py-0.5 rounded text-[11px] font-mono bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">MP3 Export</span>
            </div>
          </div>
        </article>

      </div>
    </section>

    <!-- TECHNICAL SKILLS & STACK SECTION -->
    <section id="skills" class="py-16 border-t border-slate-200/80 dark:border-slate-800/80">
      <div class="mb-10">
        <span class="text-xs font-mono uppercase tracking-widest text-sky-500 font-semibold">03 // Capabilities</span>
        <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white mt-1">Technical Skills & Stack</h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Category 1: Software & Web -->
        <div class="p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-sky-500/10 text-sky-500 flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
              </svg>
            </div>
            <h3 class="text-base font-bold text-slate-900 dark:text-white">Software & Web Development</h3>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Python (FastAPI)</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">TypeScript / JavaScript</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">React / TanStack Start</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">C# (.NET Desktop)</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Flutter</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">HTML5 / CSS3 / Tailwind</span>
          </div>
        </div>

        <!-- Category 2: Databases & Cloud -->
        <div class="p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-indigo-500/10 text-indigo-500 flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <ellipse cx="12" cy="5" rx="9" ry="3"></ellipse>
                <path d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"></path>
                <path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"></path>
              </svg>
            </div>
            <h3 class="text-base font-bold text-slate-900 dark:text-white">Databases & Cloud Infrastructure</h3>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">PostgreSQL (Neon)</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">SQLite</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Vercel</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">GitHub & Pages</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Cloudflare DNS & Edge</span>
          </div>
        </div>

        <!-- Category 3: IT Infrastructure & Hardware -->
        <div class="p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-amber-500/10 text-amber-500 flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <rect x="2" y="2" width="20" height="8" rx="2" ry="2"></rect>
                <rect x="2" y="14" width="20" height="8" rx="2" ry="2"></rect>
                <line x1="6" y1="6" x2="6.01" y2="6"></line>
                <line x1="6" y1="18" x2="6.01" y2="18"></line>
              </svg>
            </div>
            <h3 class="text-base font-bold text-slate-900 dark:text-white">IT Infrastructure & Hardware</h3>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Windows 11 Pro</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Linux / macOS (OpenCore)</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Enterprise IP CCTV & PoE NVR (Dahua)</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Network Configuration</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Hardware & Printer Diagnostics</span>
          </div>
        </div>

        <!-- Category 4: AI & Media Tools -->
        <div class="p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-emerald-500/10 text-emerald-500 flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
              </svg>
            </div>
            <h3 class="text-base font-bold text-slate-900 dark:text-white">AI Workflows & Creative Media</h3>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">AI Agent & CLI Workflows (OpenCode, GitHub Copilot, Gemini)</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">Adobe Photoshop & Illustrator</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">DaVinci Resolve</span>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-slate-100 dark:bg-slate-800/90 text-slate-800 dark:text-slate-200 border border-slate-200/70 dark:border-slate-700">CapCut</span>
          </div>
        </div>
      </div>
    </section>

    <!-- EXPERIENCE TIMELINE SECTION -->
    <section id="experience" class="py-16 border-t border-slate-200/80 dark:border-slate-800/80">
      <div class="mb-10">
        <span class="text-xs font-mono uppercase tracking-widest text-sky-500 font-semibold">04 // Career Path</span>
        <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white mt-1">Experience Timeline</h2>
      </div>

      <div class="relative border-l-2 border-slate-200 dark:border-slate-800 ml-3 sm:ml-4 space-y-8">
        
        <!-- Role 1 -->
        <div class="relative pl-7 sm:pl-9">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-sky-500 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-2">
              <h3 class="text-lg font-bold text-slate-900 dark:text-white">
                Founder & Lead Engineer — <span class="text-sky-500">Borey Technology 2</span>
              </h3>
              <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-mono font-semibold bg-emerald-500/10 text-emerald-600 dark:text-emerald-400 w-fit">
                Present
              </span>
            </div>
            <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
              Leading custom software & full-stack web development, commercial IT hardware supply, nationwide enterprise IP CCTV & NVR deployment, and end-to-end digital transformation for businesses in Phnom Penh and across Cambodia.
            </p>
          </div>
        </div>

        <!-- Role 2 -->
        <div class="relative pl-7 sm:pl-9">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-400 dark:bg-slate-600 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-2">
              <h3 class="text-lg font-bold text-slate-900 dark:text-white">
                IT Software Programmer — <span class="text-slate-700 dark:text-slate-300">CamZone</span>
              </h3>
              <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-mono bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 w-fit">
                2019 – 2021
              </span>
            </div>
            <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
              Developed and maintained internal enterprise software applications, diagnosed and resolved production bugs, optimized database queries, and supported system rollouts.
            </p>
          </div>
        </div>

        <!-- Role 3 -->
        <div class="relative pl-7 sm:pl-9">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-400 dark:bg-slate-600 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-2">
              <h3 class="text-lg font-bold text-slate-900 dark:text-white">
                IT Support Specialist — <span class="text-slate-700 dark:text-slate-300">Angkor Certified Accountant</span>
              </h3>
              <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-mono bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 w-fit">
                2018 – 2019
              </span>
            </div>
            <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
              Managed accounting workstations, local area networks (LAN), shared office peripherals, security updates, and automated daily backup routines for sensitive financial records.
            </p>
          </div>
        </div>

        <!-- Role 4 -->
        <div class="relative pl-7 sm:pl-9">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-400 dark:bg-slate-600 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="p-6 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-2">
              <h3 class="text-lg font-bold text-slate-900 dark:text-white">
                IT Support & Hardware Technician — <span class="text-slate-700 dark:text-slate-300">Bee Clean Co., Ltd. & Cako System Printer Service</span>
              </h3>
              <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-mono bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 w-fit">
                Early Career
              </span>
            </div>
            <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
              Delivered responsive enterprise helpdesk support, component-level hardware diagnostics, structured cabling, and commercial office printer/network servicing.
            </p>
          </div>
        </div>

      </div>
    </section>

    <!-- CONTACT SECTION -->
    <section id="contact" class="py-16 border-t border-slate-200/80 dark:border-slate-800/80">
      <div class="mb-10">
        <span class="text-xs font-mono uppercase tracking-widest text-sky-500 font-semibold">05 // Connect</span>
        <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white mt-1">Get In Touch</h2>
        <p class="text-sm text-slate-600 dark:text-slate-400 mt-2">
          Need a custom web/desktop application, POS system, or enterprise IT & CCTV deployment in Cambodia? Reach out directly.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        <!-- Direct Contact Cards -->
        <div class="lg:col-span-5 space-y-4">
          
          <!-- Phone / Telegram -->
          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 flex items-center justify-between gap-4">
            <div class="flex items-center gap-3.5">
              <div class="w-11 h-11 rounded-xl bg-sky-500/10 text-sky-500 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
                </svg>
              </div>
              <div>
                <p class="text-xs font-mono text-slate-500 dark:text-slate-400">Phone / Telegram</p>
                <a href="https://t.me/+85569563236" target="_blank" rel="noopener noreferrer" class="text-sm sm:text-base font-bold text-slate-900 dark:text-white hover:text-sky-500 transition-colors">
                  +855 69 563 236
                </a>
                <p class="text-xs font-mono text-slate-400">069 563 236</p>
              </div>
            </div>
            <button onclick="copyText('+855 69 563 236', 'Phone number copied!')" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-sky-500 hover:text-white text-slate-600 dark:text-slate-300 text-xs font-mono font-medium transition-colors shrink-0">
              Copy
            </button>
          </div>

          <!-- Email -->
          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 flex items-center justify-between gap-4">
            <div class="flex items-center gap-3.5 min-w-0">
              <div class="w-11 h-11 rounded-xl bg-emerald-500/10 text-emerald-500 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                </svg>
              </div>
              <div class="truncate">
                <p class="text-xs font-mono text-slate-500 dark:text-slate-400">Email Address</p>
                <a href="mailto:pheaborey61@gmail.com" class="text-sm sm:text-base font-bold text-slate-900 dark:text-white hover:text-sky-500 transition-colors truncate block">
                  pheaborey61@gmail.com
                </a>
              </div>
            </div>
            <button onclick="copyText('pheaborey61@gmail.com', 'Email address copied!')" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-sky-500 hover:text-white text-slate-600 dark:text-slate-300 text-xs font-mono font-medium transition-colors shrink-0">
              Copy
            </button>
          </div>

          <!-- GitHub -->
          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 flex items-center justify-between gap-4">
            <div class="flex items-center gap-3.5">
              <div class="w-11 h-11 rounded-xl bg-slate-500/10 text-slate-700 dark:text-slate-300 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"></path>
                </svg>
              </div>
              <div>
                <p class="text-xs font-mono text-slate-500 dark:text-slate-400">GitHub Profile</p>
                <a href="https://github.com/pheaborey" target="_blank" rel="noopener noreferrer" class="text-sm sm:text-base font-bold text-slate-900 dark:text-white hover:text-sky-500 transition-colors">
                  github.com/pheaborey
                </a>
              </div>
            </div>
            <a href="https://github.com/pheaborey" target="_blank" rel="noopener noreferrer" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-sky-500 hover:text-white text-slate-600 dark:text-slate-300 text-xs font-mono font-medium transition-colors shrink-0">
              Visit ↗
            </a>
          </div>

        </div>

        <!-- Working Mailto Contact Form -->
        <div class="lg:col-span-7 p-6 sm:p-8 rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 shadow-sm">
          <form id="contact-form" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="sender-name" class="block text-xs font-mono font-medium text-slate-600 dark:text-slate-400 mb-1.5">Your Name</label>
                <input type="text" id="sender-name" required placeholder="e.g., Sokha Chan" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-sm text-slate-900 dark:text-white focus:outline-none focus:border-sky-500 transition-colors" />
              </div>
              <div>
                <label for="sender-email" class="block text-xs font-mono font-medium text-slate-600 dark:text-slate-400 mb-1.5">Your Email / Telegram</label>
                <input type="text" id="sender-email" required placeholder="e.g., name@company.com" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-sm text-slate-900 dark:text-white focus:outline-none focus:border-sky-500 transition-colors" />
              </div>
            </div>

            <div>
              <label for="project-type" class="block text-xs font-mono font-medium text-slate-600 dark:text-slate-400 mb-1.5">Inquiry Category</label>
              <select id="project-type" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-sm text-slate-900 dark:text-white focus:outline-none focus:border-sky-500 transition-colors">
                <option value="Software / Web Development">Software / Web Development (BMS, Storefront, Mini App)</option>
                <option value="POS & Business System">BoreyPOS & Retail System</option>
                <option value="Enterprise CCTV & IT Infrastructure">Enterprise IP CCTV & IT Infrastructure</option>
                <option value="Consultation / Other">General Consultation / Collaboration</option>
              </select>
            </div>

            <div>
              <label for="sender-message" class="block text-xs font-mono font-medium text-slate-600 dark:text-slate-400 mb-1.5">Project Details</label>
              <textarea id="sender-message" rows="4" required placeholder="Tell me about your software requirements, timeline, or IT infrastructure goals..." class="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-sm text-slate-900 dark:text-white focus:outline-none focus:border-sky-500 transition-colors"></textarea>
            </div>

            <button type="submit" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-sky-500 hover:bg-sky-600 text-white font-semibold text-sm shadow-lg shadow-sky-500/20 transition-all">
              <span>Send via Email Client</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"></path>
              </svg>
            </button>
          </form>
        </div>
      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer class="border-t border-slate-200/80 dark:border-slate-800/80 py-8 mt-10">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500 dark:text-slate-400">
      <p>
        © <span id="current-year"></span> <strong class="text-slate-800 dark:text-slate-200">Phea Borey (ភារ បូរី)</strong> • Borey Technology 2. Phnom Penh, Cambodia.
      </p>
      <div class="flex items-center gap-5 font-mono">
        <a href="https://github.com/pheaborey" target="_blank" rel="noopener noreferrer" class="hover:text-sky-500 transition-colors">GitHub</a>
        <a href="https://t.me/+85569563236" target="_blank" rel="noopener noreferrer" class="hover:text-sky-500 transition-colors">Telegram</a>
        <a href="mailto:pheaborey61@gmail.com" class="hover:text-sky-500 transition-colors">Email</a>
      </div>
    </div>
  </footer>

  <!-- PRINTABLE RESUME MODAL -->
  <div id="resume-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/80 backdrop-blur-sm p-4 overflow-y-auto">
    <div class="relative w-full max-w-3xl bg-white text-slate-900 rounded-2xl shadow-2xl overflow-hidden my-8">
      <!-- Modal Top Controls (Hidden on Print) -->
      <div class="no-print flex items-center justify-between px-6 py-4 bg-slate-900 text-white">
        <span class="text-sm font-mono font-semibold text-sky-400">Resume Preview — Phea Borey</span>
        <div class="flex items-center gap-3">
          <button onclick="window.print()" class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-lg bg-sky-500 hover:bg-sky-600 text-white text-xs font-semibold transition-colors">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"></path>
            </svg>
            <span>Print / Save as PDF</span>
          </button>
          <button onclick="closeResumeModal()" class="p-1.5 rounded-lg hover:bg-slate-800 text-slate-400 hover:text-white transition-colors" aria-label="Close Resume Modal">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
          </button>
        </div>
      </div>

      <!-- Printable Resume Content -->
      <div id="resume-printable" class="p-8 sm:p-10 space-y-6 text-slate-800">
        <!-- Header -->
        <div class="border-b-2 border-slate-900 pb-4 flex flex-col sm:flex-row sm:items-end justify-between gap-4">
          <div>
            <h1 class="text-3xl font-extrabold tracking-tight text-slate-900">Phea Borey (ភារ បូរី)</h1>
            <p class="text-sm font-semibold text-sky-700 mt-1">Software Developer & IT Solutions Architect | Founder at Borey Technology 2</p>
          </div>
          <div class="text-xs font-mono text-slate-600 sm:text-right space-y-0.5">
            <p>Phnom Penh, Cambodia</p>
            <p>+855 69 563 236 | pheaborey61@gmail.com</p>
            <p>github.com/pheaborey • pheaborey.github.io</p>
          </div>
        </div>

        <!-- Summary -->
        <div>
          <h2 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Professional Summary</h2>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
            Computer Science graduate (PPIU) and technology founder combining full-stack web & desktop software engineering, AI-driven workflows, and enterprise IP CCTV & network architecture to deliver reliable business systems across Cambodia.
          </p>
        </div>

        <!-- Experience -->
        <div>
          <h2 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Experience</h2>
          <div class="space-y-3 text-xs sm:text-sm">
            <div>
              <div class="flex justify-between font-bold text-slate-900">
                <span>Founder & Lead Engineer — Borey Technology 2</span>
                <span class="font-mono text-xs text-slate-600">Present</span>
              </div>
              <p class="text-slate-600 text-xs mt-0.5">Full-stack software/web development, BoreyPOS deployment, IT hardware supply, and nationwide Dahua IP CCTV & NVR solutions.</p>
            </div>
            <div>
              <div class="flex justify-between font-bold text-slate-900">
                <span>IT Software Programmer — CamZone</span>
                <span class="font-mono text-xs text-slate-600">2019 – 2021</span>
              </div>
              <p class="text-slate-600 text-xs mt-0.5">Developed and maintained internal software applications, resolved production issues, and supported enterprise deployments.</p>
            </div>
            <div>
              <div class="flex justify-between font-bold text-slate-900">
                <span>IT Support Specialist — Angkor Certified Accountant</span>
                <span class="font-mono text-xs text-slate-600">2018 – 2019</span>
              </div>
              <p class="text-slate-600 text-xs mt-0.5">Managed workstations, local networks, peripherals, and automated backup routines.</p>
            </div>
            <div>
              <div class="flex justify-between font-bold text-slate-900">
                <span>IT Support & Hardware Technician — Bee Clean Co., Ltd. & Cako System Printer Service</span>
                <span class="font-mono text-xs text-slate-600">Prior</span>
              </div>
              <p class="text-slate-600 text-xs mt-0.5">Enterprise helpdesk, hardware diagnostics, and office printer/network servicing.</p>
            </div>
          </div>
        </div>

        <!-- Key Projects & Skills -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 pt-2 border-t border-slate-200">
          <div>
            <h2 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Key Software Projects</h2>
            <ul class="text-xs text-slate-700 space-y-1.5 list-disc list-inside">
              <li><strong>BMS:</strong> TanStack Start, FastAPI, PostgreSQL (Neon), Vercel.</li>
              <li><strong>Borey Technology 2 Portal:</strong> E-commerce catalog, live demos & auth.</li>
              <li><strong>BoreyPOS:</strong> Custom C# Windows POS with inventory & receipt printing.</li>
              <li><strong>Telegram Mini App:</strong> Trilingual (KH/EN/CN) mobile commerce app.</li>
              <li><strong>Khmer TTS Studio & Borey Soft Installer:</strong> Python TTS & HTA tools.</li>
            </ul>
          </div>
          <div>
            <h2 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Education & Core Stack</h2>
            <p class="text-xs text-slate-800 font-semibold mb-2">B.Sc. in Computer Science — Phnom Penh International University (2013–2017)</p>
            <p class="text-xs text-slate-700 leading-relaxed">
              <strong>Stack:</strong> Python (FastAPI), TypeScript, React, TanStack Start, C#, Flutter, PostgreSQL, SQLite, Vercel, Cloudflare, Windows 11 Pro, Linux/macOS (OpenCore), Dahua PoE NVR/CCTV, OpenCode, GitHub Copilot, Gemini.
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Interactive JavaScript -->
  <script>
    // Set current copyright year
    document.getElementById('current-year').textContent = new Date().getFullYear();

    // Theme Toggle (Dark Mode default)
    const htmlEl = document.documentElement;
    const themeToggleBtn = document.getElementById('theme-toggle');
    
    // Check saved preference
    if (localStorage.getItem('theme') === 'light') {
      htmlEl.classList.remove('dark');
    } else {
      htmlEl.classList.add('dark');
    }

    themeToggleBtn.addEventListener('click', () => {
      htmlEl.classList.toggle('dark');
      const isDark = htmlEl.classList.contains('dark');
      localStorage.setItem('theme', isDark ? 'dark' : 'light');
    });

    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });
    // Close mobile menu on link click
    mobileMenu.querySelectorAll('a').forEach(link => {
      link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
    });

    // Project Category Filtering
    const filterBtns = document.querySelectorAll('.filter-btn');
    const projectCards = document.querySelectorAll('.project-card');

    filterBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        // Update active button styles
        filterBtns.forEach(b => {
          b.classList.remove('bg-sky-500', 'text-white', 'shadow-sm');
          b.classList.add('bg-white', 'dark:bg-slate-900', 'text-slate-600', 'dark:text-slate-300', 'border', 'border-slate-200', 'dark:border-slate-800');
        });
        btn.classList.remove('bg-white', 'dark:bg-slate-900', 'text-slate-600', 'dark:text-slate-300', 'border', 'border-slate-200', 'dark:border-slate-800');
        btn.classList.add('bg-sky-500', 'text-white', 'shadow-sm');

        const selectedCategory = btn.getAttribute('data-filter');

        projectCards.forEach(card => {
          const cardCategory = card.getAttribute('data-category');
          if (selectedCategory === 'all' || cardCategory === selectedCategory) {
            card.style.display = 'flex';
          } else {
            card.style.display = 'none';
          }
        });
      });
    });

    // Toast Notification Helper
    let toastTimeout;
    function showToast(message) {
      const toast = document.getElementById('toast');
      const toastMsg = document.getElementById('toast-message');
      toastMsg.textContent = message;
      toast.classList.remove('translate-y-20', 'opacity-0');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('translate-y-20', 'opacity-0');
      }, 2800);
    }

    // Clipboard Copy Helper (iFrame-safe fallback included)
    function copyText(text, successMsg) {
      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast(successMsg);
      } catch (err) {
        showToast('Unable to copy automatically.');
      }
      document.body.removeChild(textarea);
    }

    // Contact Form -> Mailto Handler
    document.getElementById('contact-form').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('sender-name').value.trim();
      const contact = document.getElementById('sender-email').value.trim();
      const category = document.getElementById('project-type').value;
      const message = document.getElementById('sender-message').value.trim();

      const subject = encodeURIComponent(`[Portfolio Inquiry - ${category}] from ${name}`);
      const body = encodeURIComponent(
        `Name: ${name}\nContact: ${contact}\nCategory: ${category}\n\nMessage:\n${message}`
      );

      showToast('Opening your email client...');
      window.location.href = `mailto:pheaborey61@gmail.com?subject=${subject}&body=${body}`;
    });

    // Resume Modal Controls
    const resumeModal = document.getElementById('resume-modal');
    function openResumeModal() {
      resumeModal.classList.remove('hidden');
      resumeModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }
    function closeResumeModal() {
      resumeModal.classList.add('hidden');
      resumeModal.classList.remove('flex');
      document.body.style.overflow = '';
    }
    resumeModal.addEventListener('click', (e) => {
      if (e.target === resumeModal) closeResumeModal();
    });
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && !resumeModal.classList.contains('hidden')) {
        closeResumeModal();
      }
    });
  </script>
</body>
</html>
