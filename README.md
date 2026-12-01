<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Instructional Leadership in the 21st Century — Complete 4-Unit LMS &amp; Certificate</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
            serif: ['Georgia', 'Cambria', '"Times New Roman"', 'Times', 'serif']
          }
        }
      }
    };
  </script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

    html {
      font-size: 16px;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background-color: #f1f5f9;
      color: #0f172a;
      line-height: 1.65;
      overflow-x: hidden;
    }

    section.module-sec {
      display: none;
    }

    section.module-sec.active {
      display: block;
      animation: secFade 0.16s ease-out;
    }

    section.module-sec.search-match {
      display: block;
      border-top: 4px solid #0d9488;
      padding-top: 1.5rem;
      margin-top: 1.5rem;
    }

    @keyframes secFade {
      from { opacity: 0; transform: translateY(3px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .nav-btn.active {
      background-color: #0b3c6d;
      color: #ffffff;
      font-weight: 700;
      box-shadow: 0 2px 6px rgba(11, 60, 109, 0.24);
    }

    .nav-btn.active .done-check {
      background-color: #34d399;
      color: #064e3b;
      border-color: #34d399;
    }

    .nav-btn.completed .done-check {
      background-color: #dcfce7;
      color: #15803d;
      border-color: #86efac;
    }

    .lms-table {
      width: 100%;
      border-collapse: collapse;
      margin: 1rem 0;
      font-size: 0.93rem;
    }

    .lms-table th,
    .lms-table td {
      border: 1px solid #cbd5e1;
      padding: 0.7rem 0.85rem;
      text-align: left;
      vertical-align: top;
      color: #0f172a;
    }

    .lms-table th {
      background-color: #e2e8f0;
      color: #082947;
      font-weight: 700;
    }

    .lms-table tr:nth-child(even) td {
      background-color: #f8fafc;
    }

    /* Certificate Ornamental Frame */
    .cert-frame {
      background: radial-gradient(circle at top right, #fefce8 0%, #ffffff 48%, #f8fafc 100%);
      border: 10px double #0b3c6d;
      box-shadow: inset 0 0 0 3px #d97706, 0 12px 30px rgba(15, 23, 42, 0.12);
    }

    @media print {
      header,
      aside,
      #mobileDrawerBackdrop,
      #bottomNavBar,
      #utilityToolbar,
      #authGateView,
      #adminPortalView,
      #globalBanner,
      #certActionControls,
      #readOnlyNotice {
        display: none !important;
      }

      body {
        background: #ffffff !important;
      }

      body.printing-certificate #courseWorkspaceView {
        display: none !important;
      }

      body.printing-certificate #certificateView {
        display: block !important;
        padding: 0 !important;
        margin: 0 !important;
        max-width: 100% !important;
      }

      body.printing-certificate .cert-frame {
        box-shadow: none !important;
        page-break-inside: avoid;
      }

      body:not(.printing-certificate) main#moduleContainer {
        border: none !important;
        box-shadow: none !important;
        padding: 0 !important;
      }

      body:not(.printing-certificate) section.module-sec {
        display: block !important;
        page-break-inside: avoid;
        margin-bottom: 2rem;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">
  <!-- Sticky Top Header -->
  <header class="sticky top-0 z-30 bg-gradient-to-r from-[#07233e] via-[#0b3c6d] to-[#0b5d7a] text-white shadow-lg">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex flex-col xl:flex-row xl:items-center xl:justify-between gap-3.5">
      <div class="min-w-0">
        <div class="flex items-center gap-2 flex-wrap">
          <button
            type="button"
            id="mobileMenuBtn"
            aria-expanded="false"
            aria-controls="sidebarDrawer"
            class="lg:hidden inline-flex items-center gap-1.5 rounded-lg bg-white/15 hover:bg-white/25 border border-white/25 px-3 py-1.5 text-xs font-bold text-white cursor-pointer"
          >
            <span aria-hidden="true">&#9776;</span> Sections A–Z
          </button>
          <span class="inline-block text-xs font-bold uppercase tracking-wider bg-white/15 px-2.5 py-0.5 rounded-full">
            Instructional Leadership in the 21st Century
          </span>
          <span id="unitMetaBadge" class="text-xs text-blue-100 font-semibold">
            Unit One &bull; 4–6 Hours &bull; 100 Marks
          </span>
          <span
            id="syncStatusPill"
            title="Synchronization status across tabs and browser storage"
            class="inline-flex items-center gap-1.5 rounded-full bg-emerald-500/20 border border-emerald-300/40 px-2.5 py-0.5 text-[11px] font-bold text-emerald-100"
          >
            <span class="w-2 h-2 rounded-full bg-emerald-300"></span>
            <span id="syncStatusText">Synced</span>
          </span>
        </div>
        <h1 id="headerUnitTitle" class="text-lg sm:text-xl font-extrabold tracking-tight mt-1 text-white">
          Unit One: Foundations of Instructional Leadership
        </h1>
        <div class="flex flex-wrap items-center gap-2 mt-1.5 text-xs sm:text-sm text-blue-100">
          <span id="activeAccountBadge" class="font-semibold text-white bg-black/25 px-2.5 py-0.5 rounded-md border border-white/15">
            Not Signed In
          </span>
          <button
            type="button"
            id="openAuthGateBtn"
            class="rounded-md bg-white/15 hover:bg-white/25 border border-white/25 px-2.5 py-0.5 text-xs font-bold text-white cursor-pointer transition"
          >
            Register / Sign In
          </button>
          <button
            type="button"
            id="openCertificateBtn"
            class="rounded-md bg-teal-400/25 hover:bg-teal-400/35 border border-teal-200/50 px-2.5 py-0.5 text-xs font-bold text-teal-100 cursor-pointer transition"
          >
            Certificate <span id="certStatusChip" class="ml-1 rounded-full bg-white/20 px-1.5 py-0.2 text-[10px] font-extrabold">Check</span>
          </button>
          <button
            type="button"
            id="openAdminBtn"
            class="rounded-md bg-amber-400/20 hover:bg-amber-400/30 border border-amber-300/40 px-2.5 py-0.5 text-xs font-bold text-amber-100 cursor-pointer transition"
          >
            Admin Approval <span id="pendingHeaderBadge" class="ml-1 rounded-full bg-amber-300 text-[#07233e] px-1.5 py-0.2 text-[10px] font-extrabold">0</span>
          </button>
          <button
            type="button"
            id="signOutBtn"
            class="hidden rounded-md bg-rose-500/25 hover:bg-rose-500/40 border border-rose-300/40 px-2.5 py-0.5 text-xs font-bold text-rose-100 cursor-pointer transition"
          >
            Sign Out
          </button>
        </div>
      </div>

      <div class="flex flex-col sm:flex-row sm:items-center gap-3 shrink-0">
        <!-- 4-Unit Switcher -->
        <div class="grid grid-cols-2 sm:inline-flex rounded-xl bg-black/25 p-1 border border-white/20 gap-1" role="group" aria-label="Switch between Units 1, 2, 3, and 4">
          <button type="button" data-switch-unit="U1" class="unit-switch-btn rounded-lg px-3 py-1.5 text-xs font-bold transition cursor-pointer bg-white text-[#07233e] shadow-sm">
            Unit 1: Foundations
          </button>
          <button type="button" data-switch-unit="U2" class="unit-switch-btn rounded-lg px-3 py-1.5 text-xs font-bold transition cursor-pointer text-white hover:bg-white/15">
            Unit 2: 21st-C Context
          </button>
          <button type="button" data-switch-unit="U3" class="unit-switch-btn rounded-lg px-3 py-1.5 text-xs font-bold transition cursor-pointer text-white hover:bg-white/15">
            Unit 3: Curriculum &amp; Assessment
          </button>
          <button type="button" data-switch-unit="U4" class="unit-switch-btn rounded-lg px-3 py-1.5 text-xs font-bold transition cursor-pointer text-white hover:bg-white/15">
            Unit 4: Coaching &amp; PLCs
          </button>
        </div>

        <!-- Progress Tracker -->
        <div class="w-full sm:w-60 bg-white/15 rounded-xl px-3.5 py-2 border border-white/15">
          <div class="flex items-center justify-between text-xs font-bold mb-1">
            <span id="progressScopeLabel">Unit One Progress</span>
            <span id="progressText">0 / 26 (0%)</span>
          </div>
          <div class="w-full h-2.5 bg-white/25 rounded-full overflow-hidden">
            <div id="progressFill" class="h-full w-0 bg-emerald-400 rounded-full transition-all duration-300"></div>
          </div>
          <div id="overallProgressText" class="text-[11px] text-blue-100 mt-1 font-medium">
            Full Program (Units 1–4): 0 / 104 (0%)
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- Global Notification Banner -->
  <div class="max-w-7xl w-full mx-auto px-3 sm:px-6 pt-4">
    <div id="globalBanner" class="hidden rounded-xl border px-4 py-3 text-sm font-semibold" role="status"></div>
  </div>

  <!-- VIEW 1: Learner Registration, Sign-In & Pending Gate -->
  <section id="authGateView" class="max-w-4xl w-full mx-auto px-3 sm:px-6 py-6 flex-1">
    <div class="bg-white border border-slate-300 rounded-2xl shadow-sm overflow-hidden">
      <div class="bg-[#eef3f9] border-b border-slate-300 px-6 py-5">
        <span class="inline-block text-xs font-extrabold uppercase tracking-wider text-[#0b3c6d] bg-white border border-slate-300 px-3 py-1 rounded-full mb-2">
          Full 4-Unit Program Enrollment &amp; Certification Portal
        </span>
        <h2 class="text-2xl font-extrabold text-[#082947]">
          Instructional Leadership in the 21st Century (Units One – Four)
        </h2>
        <p class="text-sm text-slate-700 mt-1">
          Register as a learner (starts as <strong>Pending Approval</strong>), sign in to an approved account to complete Units 1–4 and earn an <strong>Admin-Approved Certificate</strong>, open the Admin Approval Portal, or explore all 4 units in Read-Only Preview mode.
        </p>
      </div>

      <!-- Auth Tabs -->
      <div class="flex flex-wrap border-b border-slate-200 bg-slate-50 px-4 pt-3 gap-2" role="tablist">
        <button type="button" data-auth-tab="register" class="auth-tab-btn rounded-t-xl px-4 py-2.5 text-sm font-bold bg-white border border-b-0 border-slate-300 text-[#0b3c6d] cursor-pointer">
          Register New Learner
        </button>
        <button type="button" data-auth-tab="login" class="auth-tab-btn rounded-t-xl px-4 py-2.5 text-sm font-semibold text-slate-700 hover:bg-slate-200/70 cursor-pointer">
          Learner Sign In
        </button>
        <button type="button" data-auth-tab="admin" class="auth-tab-btn rounded-t-xl px-4 py-2.5 text-sm font-semibold text-slate-700 hover:bg-slate-200/70 cursor-pointer">
          Admin Approval Login
        </button>
        <button type="button" id="previewReadOnlyBtn" class="ml-auto mb-1.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold px-3.5 py-2 text-xs sm:text-sm cursor-pointer transition">
          Preview Full Syllabus (Read-Only)
        </button>
      </div>

      <div class="p-6 sm:p-8">
        <!-- Pending / Rejected Status Card -->
        <div id="pendingStatusCard" class="hidden mb-6 rounded-2xl border-2 border-amber-300 bg-amber-50 p-5">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <span id="pendingCardBadge" class="inline-block rounded-full bg-amber-200 text-amber-950 px-3 py-1 text-xs font-extrabold uppercase tracking-wider">
              Pending Administrator Approval
            </span>
            <span id="pendingCardTimestamp" class="text-xs font-semibold text-amber-900"></span>
          </div>
          <h3 id="pendingCardHeading" class="text-lg font-extrabold text-slate-900">
            Your registration is awaiting administrator approval
          </h3>
          <p id="pendingCardDetails" class="text-sm text-slate-800 mt-1"></p>
          <p class="text-sm text-slate-700 mt-2">
            Once an administrator approves your registration in the <strong>Admin Approval</strong> portal, you can track progress across Units 1–4, complete graded assessments, and receive your official <strong>Admin-Approved Certificate of Completion</strong>.
          </p>
          <div class="mt-4 flex flex-wrap gap-2.5">
            <button type="button" id="pendingPreviewCourseBtn" class="rounded-xl bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-4 py-2 text-sm cursor-pointer">
              Browse Full Course (Read-Only While Pending)
            </button>
            <button type="button" id="pendingToAdminBtn" class="rounded-xl bg-amber-200 hover:bg-amber-300 text-amber-950 font-bold px-4 py-2 text-sm cursor-pointer">
              Open Admin Approval Login
            </button>
            <button type="button" id="pendingSignOutBtn" class="rounded-xl bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 font-semibold px-4 py-2 text-sm cursor-pointer">
              Sign Out
            </button>
          </div>
        </div>

        <!-- Panel 1: Register New Learner -->
        <form id="registerForm" class="space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="regName" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">Full Name (Printed on Certificate) *</label>
              <input type="text" id="regName" required placeholder="e.g., Dr. Dawit Bekele" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            </div>
            <div>
              <label for="regEmail" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">Email Address *</label>
              <input type="email" id="regEmail" required placeholder="e.g., dawit.bekele@school.edu" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            </div>
            <div>
              <label for="regRole" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">Professional Role *</label>
              <select id="regRole" required class="w-full rounded-xl border border-slate-300 bg-white px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]">
                <option value="Principal">Principal</option>
                <option value="Vice-Principal">Vice-Principal</option>
                <option value="Department Head">Department Head</option>
                <option value="Instructional Coach">Instructional Coach</option>
                <option value="Supervisor">Supervisor</option>
                <option value="Mentor Teacher">Mentor Teacher</option>
                <option value="Teacher">Teacher</option>
                <option value="Education Officer">Education Officer</option>
              </select>
            </div>
            <div>
              <label for="regSchool" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">School / Organization *</label>
              <input type="text" id="regSchool" required placeholder="e.g., Menelik II Preparatory School" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            </div>
            <div>
              <label for="regDistrict" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">District / Region (Optional)</label>
              <input type="text" id="regDistrict" placeholder="e.g., Addis Ababa Education Bureau" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            </div>
            <div>
              <label for="regPin" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">Learner PIN (4–8 digits) *</label>
              <input type="password" id="regPin" required minlength="4" maxlength="8" pattern="[0-9]{4,8}" inputmode="numeric" placeholder="Create 4–8 digit PIN" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            </div>
          </div>
          <div class="pt-2 flex flex-wrap items-center justify-between gap-3">
            <p class="text-xs text-slate-600">
              All new registrations begin in <strong>Pending Approval</strong> status until verified by the course administrator.
            </p>
            <button type="submit" class="rounded-xl bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-5 py-2.5 text-sm cursor-pointer transition">
              Submit Learner Registration
            </button>
          </div>
        </form>

        <!-- Panel 2: Learner Sign In -->
        <form id="loginForm" class="hidden space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="loginEmail" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">Registered Email Address *</label>
              <input type="email" id="loginEmail" required placeholder="Enter your registered email" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            </div>
            <div>
              <label for="loginPin" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">Learner PIN *</label>
              <input type="password" id="loginPin" required minlength="4" maxlength="8" inputmode="numeric" placeholder="Enter your 4–8 digit PIN" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            </div>
          </div>
          <div class="pt-2 flex flex-wrap items-center justify-between gap-3">
            <span class="text-xs text-slate-600">Sign in to check approval status, resume Units 1–4, or view/print your Admin-Approved Certificate.</span>
            <button type="submit" class="rounded-xl bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-5 py-2.5 text-sm cursor-pointer transition">
              Sign In as Learner
            </button>
          </div>
        </form>

        <!-- Panel 3: Admin Approval Login -->
        <form id="adminLoginForm" class="hidden space-y-4">
          <div class="max-w-md space-y-3">
            <label for="adminPinInput" class="block text-xs font-bold uppercase tracking-wider text-slate-700">Administrator PIN *</label>
            <input type="password" id="adminPinInput" required placeholder="Enter Admin PIN (default: 2026)" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            <p class="text-xs text-slate-600">
              Default Admin PIN is <code class="font-bold bg-slate-100 px-1.5 py-0.5 rounded border border-slate-300">2026</code>. Inside the Admin Portal you can approve learners, issue/revoke certificates, and customize the Admin PIN and Signatory details.
            </p>
            <button type="submit" class="rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-bold px-5 py-2.5 text-sm cursor-pointer transition">
              Open Admin Approval Dashboard
            </button>
          </div>
        </form>
      </div>
    </div>
  </section>

  <!-- VIEW 2: Admin Approval, Progress & Certificate Issuance Portal -->
  <section id="adminPortalView" class="hidden max-w-7xl w-full mx-auto px-3 sm:px-6 py-5 flex-1">
    <div class="bg-white border border-slate-300 rounded-2xl p-5 sm:p-8 shadow-sm space-y-6">
      <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-200">
        <div>
          <span class="inline-block text-xs font-extrabold uppercase tracking-wider text-amber-900 bg-amber-100 border border-amber-300 px-2.5 py-0.5 rounded-full">
            Administrator Console
          </span>
          <h2 class="text-2xl font-extrabold text-[#082947] mt-1">
            Learner Approval, 4-Unit Progress &amp; Certificate Issuance
          </h2>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button type="button" id="approveAllPendingBtn" class="rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-4 py-2 text-xs sm:text-sm cursor-pointer transition">
            Approve All Pending
          </button>
          <button type="button" id="adminBackToCourseBtn" class="rounded-xl bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-4 py-2 text-xs sm:text-sm cursor-pointer transition">
            Return to Course Content
          </button>
          <button type="button" id="adminLogoutBtn" class="rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-900 font-semibold px-4 py-2 text-xs sm:text-sm cursor-pointer transition">
            Exit Admin Mode
          </button>
        </div>
      </div>

      <!-- Summary Counters -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3.5">
        <div class="rounded-xl bg-slate-50 border border-slate-300 p-4">
          <div class="text-xs font-bold uppercase text-slate-600">Total Learners</div>
          <div id="statTotalLearners" class="text-2xl font-extrabold text-[#082947] mt-1">0</div>
        </div>
        <div class="rounded-xl bg-amber-50 border border-amber-300 p-4">
          <div class="text-xs font-bold uppercase text-amber-900">Pending Approval</div>
          <div id="statPendingLearners" class="text-2xl font-extrabold text-amber-950 mt-1">0</div>
        </div>
        <div class="rounded-xl bg-emerald-50 border border-emerald-300 p-4">
          <div class="text-xs font-bold uppercase text-emerald-900">Approved Active</div>
          <div id="statApprovedLearners" class="text-2xl font-extrabold text-emerald-950 mt-1">0</div>
        </div>
        <div class="rounded-xl bg-teal-50 border border-teal-300 p-4">
          <div class="text-xs font-bold uppercase text-teal-900">Certificates Issued</div>
          <div id="statCertifiedLearners" class="text-2xl font-extrabold text-teal-950 mt-1">0</div>
        </div>
      </div>

      <!-- Filter & Roster Backup Controls -->
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3 bg-slate-50 border border-slate-300 rounded-xl p-4">
        <div class="flex flex-wrap items-center gap-2">
          <button type="button" data-roster-filter="all" class="roster-filter-btn rounded-lg bg-[#0b3c6d] text-white font-bold px-3 py-1.5 text-xs cursor-pointer">All</button>
          <button type="button" data-roster-filter="pending" class="roster-filter-btn rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-900 font-bold px-3 py-1.5 text-xs cursor-pointer">Pending</button>
          <button type="button" data-roster-filter="approved" class="roster-filter-btn rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-900 font-bold px-3 py-1.5 text-xs cursor-pointer">Approved</button>
          <button type="button" data-roster-filter="certified" class="roster-filter-btn rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-900 font-bold px-3 py-1.5 text-xs cursor-pointer">Certified</button>
          <button type="button" data-roster-filter="rejected" class="roster-filter-btn rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-900 font-bold px-3 py-1.5 text-xs cursor-pointer">Rejected</button>
        </div>

        <div class="flex flex-wrap items-center gap-2 flex-1 lg:justify-end">
          <input type="search" id="adminSearchInput" placeholder="Search name, email, role, school, cert ID..." class="w-full sm:w-72 rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-sm text-slate-900" />
          <button type="button" id="adminExportJsonBtn" class="rounded-lg bg-white hover:bg-slate-100 border border-slate-300 text-slate-900 font-semibold px-3 py-1.5 text-xs cursor-pointer">
            Export Roster JSON
          </button>
          <label for="adminImportJsonInput" class="rounded-lg bg-white hover:bg-slate-100 border border-slate-300 text-slate-900 font-semibold px-3 py-1.5 text-xs cursor-pointer">
            Import Roster JSON
          </label>
          <input type="file" id="adminImportJsonInput" accept="application/json,.json" class="hidden" />
        </div>
      </div>

      <!-- Roster Table -->
      <div class="overflow-x-auto rounded-xl border border-slate-300">
        <table class="lms-table !my-0">
          <thead>
            <tr>
              <th>Learner &amp; Contact</th>
              <th>Role &amp; Organization</th>
              <th>Enrollment &amp; Certificate</th>
              <th>Units 1–4 Progress Inspector</th>
              <th>Admin Actions</th>
            </tr>
          </thead>
          <tbody id="adminRosterBody"></tbody>
        </table>
      </div>

      <!-- Admin PIN & Certificate Signatory Settings -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <div class="rounded-xl bg-[#eef3f9] border border-[#bdd0e4] p-4 space-y-3">
          <div>
            <h3 class="text-sm font-extrabold text-[#082947]">Authorized Certificate Signatory</h3>
            <p class="text-xs text-slate-700 mt-0.5">Appears on every Admin-Approved Certificate of Completion.</p>
          </div>
          <form id="signatoryForm" class="space-y-2.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <div>
                <label for="signatoryNameInput" class="block text-[11px] font-bold uppercase text-slate-700 mb-1">Signatory Name *</label>
                <input type="text" id="signatoryNameInput" required class="w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-900" />
              </div>
              <div>
                <label for="signatoryTitleInput" class="block text-[11px] font-bold uppercase text-slate-700 mb-1">Signatory Title / Office *</label>
                <input type="text" id="signatoryTitleInput" required class="w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-900" />
              </div>
            </div>
            <button type="submit" class="rounded-lg bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-4 py-2 text-xs sm:text-sm cursor-pointer">
              Save Signatory Details
            </button>
          </form>
        </div>

        <div class="rounded-xl bg-[#eef3f9] border border-[#bdd0e4] p-4 flex flex-col justify-between gap-3">
          <div>
            <h3 class="text-sm font-extrabold text-[#082947]">Administrator PIN Settings</h3>
            <p class="text-xs text-slate-700 mt-0.5">Update the Admin Approval PIN (4–12 characters). Changes sync immediately across tabs and JSON exports.</p>
          </div>
          <form id="changeAdminPinForm" class="flex flex-wrap items-center gap-2">
            <input type="password" id="newAdminPinInput" minlength="4" maxlength="12" required placeholder="New Admin PIN (min 4 chars)" class="flex-1 min-w-[180px] rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-900" />
            <button type="submit" class="rounded-lg bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-4 py-2 text-xs sm:text-sm cursor-pointer">
              Update Admin PIN
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- VIEW 3: Admin-Approved Certificate of Completion View -->
  <section id="certificateView" class="hidden max-w-5xl w-full mx-auto px-3 sm:px-6 py-6 flex-1">
    <div id="certActionControls" class="mb-4 flex flex-wrap items-center justify-between gap-3 bg-white border border-slate-300 rounded-xl p-4 shadow-xs">
      <div class="flex flex-wrap items-center gap-2">
        <button type="button" id="certBackToCourseBtn" class="rounded-xl bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-4 py-2 text-xs sm:text-sm cursor-pointer">
          &larr; Back to Course Units
        </button>
        <button type="button" id="certToAdminBtn" class="rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-950 border border-amber-300 font-bold px-4 py-2 text-xs sm:text-sm cursor-pointer">
          Admin Approval Portal
        </button>
      </div>
      <div class="flex flex-wrap items-center gap-2">
        <button type="button" id="printCertificateBtn" class="rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-4 py-2 text-xs sm:text-sm cursor-pointer shadow-xs">
          Print / Save Certificate as PDF
        </button>
      </div>
    </div>

    <!-- Locked Notice when Certificate is Not Yet Admin-Approved -->
    <div id="certificateLockedCard" class="hidden rounded-2xl bg-white border-2 border-amber-300 p-6 sm:p-8 shadow-sm text-center space-y-4">
      <span class="inline-block rounded-full bg-amber-100 text-amber-950 border border-amber-300 px-3.5 py-1 text-xs font-extrabold uppercase tracking-wider">
        Certificate Status: Awaiting Administrator Approval
      </span>
      <h2 class="text-2xl font-extrabold text-[#082947]">
        Admin-Approved Certificate Not Yet Issued
      </h2>
      <p id="certLockedExplanation" class="max-w-2xl mx-auto text-sm sm:text-base text-slate-700">
        Your official Certificate of Completion becomes available once your enrollment is approved and an administrator issues your certificate in the Admin Approval Portal.
      </p>
      <div id="certLockedProgressSummary" class="max-w-xl mx-auto rounded-xl bg-slate-50 border border-slate-300 p-4 text-xs sm:text-sm text-slate-800 font-medium"></div>
      <div class="pt-2 flex flex-wrap justify-center gap-3">
        <button type="button" id="lockedCertBackBtn" class="rounded-xl bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-5 py-2.5 text-sm cursor-pointer">
          Continue Coursework
        </button>
        <button type="button" id="lockedCertAdminBtn" class="rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold px-5 py-2.5 text-sm cursor-pointer">
          Open Admin Portal to Issue Certificate
        </button>
      </div>
    </div>

    <!-- Official Admin-Approved Certificate Document -->
    <div id="certificateDocumentCard" class="hidden cert-frame rounded-2xl p-6 sm:p-12 text-center relative overflow-hidden">
      <div class="max-w-3xl mx-auto space-y-5">
        <div class="flex items-center justify-center gap-3">
          <div class="w-12 h-12 rounded-full bg-[#0b3c6d] text-amber-300 flex items-center justify-center font-serif font-extrabold text-xl border-2 border-amber-400 shadow-xs">
            IL
          </div>
          <div class="text-left">
            <div class="text-xs font-extrabold uppercase tracking-[0.2em] text-[#0b3c6d]">
              Professional Leadership &amp; Teacher Development Academy
            </div>
            <div class="text-xs font-semibold text-slate-600">
              Verified Digital &amp; Print Credential
            </div>
          </div>
        </div>

        <div class="pt-2">
          <span class="inline-block rounded-full bg-emerald-100 text-emerald-950 border border-emerald-300 px-3.5 py-1 text-xs font-extrabold uppercase tracking-wider">
            Admin-Approved Official Certificate
          </span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-[#082947] tracking-tight mt-3">
            Certificate of Completion
          </h2>
          <p class="text-sm sm:text-base text-slate-600 mt-2">
            This is to certify that
          </p>
        </div>

        <div class="py-2 border-b-2 border-amber-400/70">
          <div id="certRecipientName" class="font-serif text-2xl sm:text-4xl font-bold text-[#0b3c6d]">
            Learner Name
          </div>
          <div id="certRecipientMeta" class="text-xs sm:text-sm font-semibold text-slate-700 mt-1.5">
            Role &bull; School / Organization
          </div>
        </div>

        <p class="text-sm sm:text-base text-slate-800 leading-relaxed">
          has successfully fulfilled the academic, practical, and reflective requirements of the complete online and blended professional learning program:
        </p>

        <div class="rounded-xl bg-[#eef3f9]/85 border border-[#bdd0e4] px-5 py-4">
          <div class="font-serif text-xl sm:text-2xl font-bold text-[#082947]">
            Instructional Leadership in the 21st Century
          </div>
          <div class="text-xs sm:text-sm font-semibold text-slate-700 mt-1">
            Comprehensive 4-Unit Curriculum (18–26 Study Hours &bull; 400 Total Assessment Marks)
          </div>
          <div id="certUnitsBreakdown" class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-left text-xs text-slate-800 mt-3 pt-3 border-t border-slate-300">
            <div><strong>Unit One:</strong> Foundations of Instructional Leadership</div>
            <div><strong>Unit Two:</strong> Instructional Leadership in the 21st-Century Context</div>
            <div><strong>Unit Three:</strong> Curriculum, Pedagogy, and Assessment Leadership</div>
            <div><strong>Unit Four:</strong> Teacher Professional Learning, Coaching, and Collaboration</div>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-4 text-left sm:text-center items-end">
          <div class="border-t border-slate-400 pt-2">
            <div id="certIssueDate" class="text-sm font-bold text-slate-900">December 1, 2026</div>
            <div class="text-[11px] uppercase tracking-wider text-slate-600 font-semibold">Date of Approval &amp; Issue</div>
          </div>

          <div class="flex flex-col items-center justify-center">
            <div class="w-20 h-20 rounded-full border-4 border-amber-500 bg-amber-50 flex flex-col items-center justify-center text-center p-1 shadow-xs">
              <span class="text-[9px] font-extrabold uppercase tracking-wider text-amber-900 leading-tight">ADMIN</span>
              <span class="text-[10px] font-extrabold uppercase text-[#0b3c6d] leading-tight">APPROVED</span>
              <span class="text-[8px] font-bold text-amber-800 leading-tight">21C LMS</span>
            </div>
          </div>

          <div class="border-t border-slate-400 pt-2">
            <div id="certSignatoryName" class="font-serif text-base font-bold text-slate-900">Program Director</div>
            <div id="certSignatoryTitle" class="text-[11px] uppercase tracking-wider text-slate-600 font-semibold">Instructional Leadership Academy</div>
          </div>
        </div>

        <div class="pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
          <span>Verification ID: <strong id="certVerificationId" class="font-mono text-[#082947]">CERT-2026-000000</strong></span>
          <span id="certCompletionMetrics">Overall Progress: 100%</span>
        </div>
      </div>
    </div>
  </section>

  <!-- VIEW 4: Main 4-Unit Course Workspace -->
  <div id="courseWorkspaceView" class="hidden max-w-7xl w-full mx-auto px-3 sm:px-6 py-5 grid grid-cols-1 lg:grid-cols-[310px_1fr] gap-5 items-start flex-1">
    <!-- Mobile Navigation Drawer Backdrop -->
    <div id="mobileDrawerBackdrop" class="hidden fixed inset-0 z-40 bg-slate-900/60 backdrop-blur-xs lg:hidden" aria-hidden="true"></div>

    <!-- Sidebar Navigation -->
    <aside
      id="sidebarDrawer"
      aria-label="Unit Sections A to Z"
      class="hidden lg:block fixed lg:sticky inset-y-0 left-0 z-50 lg:z-10 w-80 max-w-[88vw] lg:w-full bg-white border-r lg:border border-slate-300 lg:rounded-2xl p-4 shadow-xl lg:shadow-sm lg:top-28 lg:max-h-[calc(100vh-8.25rem)] overflow-y-auto"
    >
      <div class="flex items-center justify-between mb-2.5">
        <span id="sidebarUnitLabel" class="text-xs font-extrabold uppercase tracking-wider text-[#082947]">
          Unit One Sections (A–Z)
        </span>
        <div class="flex items-center gap-2">
          <span id="sidebarDoneCount" class="text-xs font-bold text-[#0f766e] bg-teal-50 border border-teal-200 px-2 py-0.5 rounded-full">0/26 done</span>
          <button type="button" id="closeMobileDrawerBtn" class="lg:hidden rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-900 px-2.5 py-1 text-xs font-bold cursor-pointer">
            Close
          </button>
        </div>
      </div>

      <label for="searchInput" class="sr-only">Search sections in current unit</label>
      <input
        type="search"
        id="searchInput"
        placeholder="Search current unit (AI, PLC, rubric)..."
        class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-900 placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d] focus:bg-white mb-3"
      />
      <div id="navList" class="space-y-1" role="navigation" aria-label="Module Sections"></div>
    </aside>

    <!-- Main Content Card -->
    <main id="moduleContainer" class="bg-white border border-slate-300 rounded-2xl p-5 sm:p-8 shadow-sm min-w-0">
      <!-- Read-Only Mode Notice -->
      <div id="readOnlyNotice" class="hidden mb-5 rounded-xl bg-amber-50 border border-amber-300 px-4 py-3 flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm text-amber-950 font-semibold">
        <span>Read-Only Preview Mode: Register and receive Administrator Approval to save progress across Units 1–4 and qualify for an Admin-Approved Certificate.</span>
        <button type="button" id="bannerOpenAuthBtn" class="rounded-lg bg-amber-600 hover:bg-amber-700 text-white font-bold px-3 py-1.5 text-xs cursor-pointer">
          Register / Sign In
        </button>
      </div>

      <!-- Breadcrumb & Sync/Backup Utility Toolbar -->
      <div id="utilityToolbar" class="flex flex-wrap items-center justify-between gap-3 pb-4 mb-5 border-b border-slate-200">
        <nav aria-label="Breadcrumb" class="text-xs sm:text-sm font-semibold text-slate-600 flex items-center gap-1.5 flex-wrap">
          <span class="text-[#0b3c6d] font-bold" id="crumbUnit">Unit One</span>
          <span aria-hidden="true">/</span>
          <span class="text-slate-900 font-bold" id="crumbSection">A. Module cover page</span>
        </nav>

        <div class="flex flex-wrap items-center gap-2">
          <button type="button" id="exportBackupBtn" class="rounded-lg bg-slate-100 hover:bg-slate-200 border border-slate-300 text-slate-800 font-semibold px-3 py-1.5 text-xs transition cursor-pointer">
            Export JSON Backup
          </button>
          <label for="importBackupInput" class="rounded-lg bg-slate-100 hover:bg-slate-200 border border-slate-300 text-slate-800 font-semibold px-3 py-1.5 text-xs transition cursor-pointer">
            Import Backup
          </label>
          <input type="file" id="importBackupInput" accept="application/json,.json" class="hidden" />
          <button type="button" id="printUnitBtn" class="rounded-lg bg-slate-100 hover:bg-slate-200 border border-slate-300 text-slate-800 font-semibold px-3 py-1.5 text-xs transition cursor-pointer">
            Print Unit View
          </button>
        </div>
      </div>

      <!-- Dynamic Sections A–Z rendered for the active unit -->
      <div id="sectionsHost"></div>

      <!-- Bottom Section Controls -->
      <div id="bottomNavBar" class="mt-8 pt-5 border-t border-slate-200 flex flex-wrap items-center gap-2.5">
        <button type="button" id="toggleCompleteBtn" class="rounded-xl bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-4 py-2.5 text-sm transition cursor-pointer shadow-xs">
          Mark Section Complete
        </button>
        <button type="button" id="prevSecBtn" class="rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-900 font-semibold px-4 py-2.5 text-sm transition cursor-pointer">
          &larr; Previous Section
        </button>
        <button type="button" id="nextSecBtn" class="rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-900 font-semibold px-4 py-2.5 text-sm transition cursor-pointer">
          Next Section &rarr;
        </button>
        <button type="button" id="resetProgressBtn" class="rounded-xl bg-rose-100 hover:bg-rose-200 text-rose-900 font-semibold px-4 py-2.5 text-sm transition cursor-pointer ml-auto">
          Reset Current Learner Progress
        </button>
      </div>
    </main>
  </div>

  <script>
    /**
     * Complete 4-Unit Curriculum & Assessment Definitions (Units One, Two, Three, and Four — Sections A–Z each).
     */
    const UNITS = {
      U1: {
        id: 'U1',
        slug: 'unit1',
        shortLabel: 'Unit One',
        title: 'Unit One: Foundations of Instructional Leadership',
        course: 'Instructional Leadership in the 21st Century',
        duration: '4–6 hours online study',
        marks: 100,
        mode: 'Online / blended',
        platform: 'Moodle, Google Classroom, Microsoft Teams, Canvas, or another LMS',
        prerequisite: 'None (Entry Module)',
        targetLearners: 'Principals, vice-principals, department heads, supervisors, instructional coaches, teachers, and education officers',
        overviewParagraphs: [
          'Instructional leadership places teaching and learning at the center of school leadership. While administrative management keeps a school running smoothly, instructional leadership directly shapes classroom quality, teacher growth, and student learning outcomes.',
          'This foundational unit introduces core concepts, models, and daily practices of instructional leadership—covering shared vision, instructional time protection, classroom walkthroughs, data-informed decision-making, distributed leadership, and ethical stewardship.'
        ],
        outcomes: [
          'Define instructional leadership and distinguish it from purely administrative management.',
          'Explain core dimensions of instructional leadership (vision, curriculum/instructional support, climate, and monitoring).',
          'Analyze how school leaders influence student learning indirectly through teacher capacity and school climate.',
          'Apply practical routines for protecting instructional time and conducting supportive classroom walkthroughs.',
          'Use school attendance, formative assessment, and participation data to guide instructional priorities.',
          'Promote shared and distributed leadership among department heads, coaches, and teacher leaders.',
          'Reflect on personal leadership habits, ethics, and priorities for improving teaching and learning.'
        ],
        sections: [
          ['A', 'Module cover page'],
          ['B', 'Unit overview'],
          ['C', 'Learning outcomes'],
          ['D', 'Unit structure'],
          ['E', 'Required resources'],
          ['F', 'Lesson 1.1: Defining instructional leadership'],
          ['G', 'Lesson 1.2: Administrative management vs. instructional leadership'],
          ['H', 'Lesson 1.3: Core dimensions & models of instructional leadership'],
          ['I', 'Lesson 1.4: Shared vision and academic press'],
          ['J', 'Lesson 1.5: Protecting instructional time & learning climate'],
          ['K', 'Lesson 1.6: Classroom walkthroughs & evidence gathering'],
          ['L', 'Lesson 1.7: Distributed leadership & ethical stewardship'],
          ['M', 'Online activities'],
          ['N', 'Discussion questions'],
          ['O', 'Case studies'],
          ['P', 'Group activity'],
          ['Q', 'Role-play activity'],
          ['R', 'Unit quiz'],
          ['S', 'Written assignment'],
          ['T', 'Reflection journal'],
          ['U', 'Assessment rubrics'],
          ['V', 'AI-assisting tools'],
          ['W', 'External links and resources'],
          ['X', 'Tutor feedback template'],
          ['Y', 'Glossary'],
          ['Z', 'References and further reading']
        ],
        lessonsHtml: {
          F: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">F. Lesson 1.1: Defining Instructional Leadership</h2>
            <p class="mb-3"><strong>1.1.1 Core Meaning:</strong> Instructional leadership refers to the deliberate actions school leaders take—and empower others to take—to improve teaching quality, align curriculum and assessment, foster a safe and supportive learning climate, and maximize every learner&rsquo;s growth.</p>
            <p class="mb-3"><strong>1.1.2 Why It Matters:</strong> Research consistently shows that school leadership is second only to classroom teaching among school-related influences on student learning. Leaders multiply their impact by supporting teachers&rsquo; daily instructional decisions.</p>
          `,
          G: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">G. Lesson 1.2: Administrative Management vs. Instructional Leadership</h2>
            <div class="overflow-x-auto rounded-xl border border-slate-300">
              <table class="lms-table !my-0">
                <thead><tr><th>Focus Area</th><th>Administrative Management</th><th>Instructional Leadership</th></tr></thead>
                <tbody>
                  <tr><td><strong>Primary Priority</strong></td><td>Schedules, budgets, compliance, facilities, and routine paperwork</td><td>Student learning, teaching effectiveness, curriculum alignment, and teacher growth</td></tr>
                  <tr><td><strong>Classroom Presence</strong></td><td>Visits classrooms mainly for discipline or facility checks</td><td>Conducts frequent, supportive learning walks focused on student engagement and pedagogy</td></tr>
                  <tr><td><strong>Staff Meetings</strong></td><td>Announcements, rules, and logistical updates</td><td>Collaborative analysis of student work, teaching strategies, and learning evidence</td></tr>
                  <tr><td><strong>Use of Data</strong></td><td>Submits attendance and exam reports upward</td><td>Uses formative and attendance data with teachers to target support for struggling learners</td></tr>
                </tbody>
              </table>
            </div>
          `,
          H: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">H. Lesson 1.3: Core Dimensions &amp; Models of Instructional Leadership</h2>
            <ul class="list-disc pl-6 space-y-2.5">
              <li><strong>Defining &amp; Communicating School Goals:</strong> Establishing clear, measurable learning priorities understood by teachers, learners, and families.</li>
              <li><strong>Managing the Instructional Program:</strong> Coordinating curriculum coverage, observing instruction, providing constructive feedback, and monitoring learner progress.</li>
              <li><strong>Promoting a Positive School Learning Climate:</strong> Protecting instructional time, fostering high expectations, supporting teacher learning, and recognizing effort and achievement.</li>
            </ul>
          `,
          I: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">I. Lesson 1.4: Shared Vision and Academic Press</h2>
            <p class="mb-3"><strong>1.4.1 Co-Creating Vision:</strong> A vision becomes real when staff, learners, and community members help shape it and translate it into observable classroom habits rather than leaving it framed on an office wall.</p>
            <p class="mb-3"><strong>1.4.2 Academic Press with Care:</strong> High expectations for all learners succeed best when paired with emotional safety, scaffolded support, and responsive teaching.</p>
          `,
          J: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">J. Lesson 1.5: Protecting Instructional Time &amp; Learning Climate</h2>
            <p class="mb-3"><strong>1.5.1 Safeguarding Learning Minutes:</strong> Unscheduled assemblies, late lesson starts, administrative interruptions, and teacher absenteeism erode learning. Leaders establish bell-to-bell routines, streamline announcements, and arrange cover plans.</p>
            <p class="mb-3"><strong>1.5.2 Orderly, Respectful Classrooms:</strong> Clear school-wide routines and positive behavior expectations allow teachers to spend lesson time on active inquiry rather than crisis management.</p>
          `,
          K: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">K. Lesson 1.6: Classroom Walkthroughs &amp; Evidence Gathering</h2>
            <p class="mb-3"><strong>1.6.1 Short, Frequent, Supportive Walkthroughs:</strong> 10–15 minute focused visits look at what learners are doing, saying, and producing—checking alignment with lesson objectives, questioning quality, and inclusion.</p>
            <p class="mb-3"><strong>1.6.2 Low-Inference Notes:</strong> Record objective observations (e.g., &ldquo;18 of 42 learners spoke during pair discussion&rdquo;) rather than vague labels, followed by brief appreciative and reflective dialogue.</p>
          `,
          L: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">L. Lesson 1.7: Distributed Leadership &amp; Ethical Stewardship</h2>
            <p class="mb-3"><strong>1.7.1 Sharing Leadership Capacity:</strong> No principal can lead instruction alone. Empowering vice-principals, department heads, mentor teachers, and student leaders builds sustainable school-wide capacity.</p>
            <p class="mb-3"><strong>1.7.2 Ethical Leadership:</strong> Fairness, transparency, confidentiality in teacher support, and commitment to vulnerable learners form the moral foundation of instructional leadership.</p>
          `
        },
        activitiesHtml: `
          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 1: Weekly Leadership Time Audit</h3><p>Log how many hours you spent last week on administrative tasks versus direct instructional leadership (classroom visits, curriculum planning, teacher feedback, student data review). Identify two tasks to delegate or streamline.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 2: Instructional Time Leakage Diagnostic</h3><p>Audit one school week for lost instructional minutes (late starts, announcements, events, transitions) and propose three low-cost operational fixes.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 3: Discussion Forum (250–350 words)</h3><p>Describe one shift that moved—or could move—your school from routine administration toward stronger focus on student learning. Reply to two peers.</p></div>
          </div>
        `,
        discussionsHtml: `
          <ol class="list-decimal pl-6 space-y-2">
            <li>Why is administrative efficiency necessary for—but not sufficient for—strong student learning outcomes?</li>
            <li>What daily interruptions steal the most instructional time in your school, and how can leaders protect learning minutes?</li>
            <li>How can short classroom walkthroughs feel supportive rather than punitive to teachers?</li>
            <li>Which leadership responsibilities in your school are best shared with department heads and teacher leaders?</li>
            <li>What ethical dilemmas arise when balancing exam pressure with inclusive support for struggling learners?</li>
          </ol>
        `,
        casesHtml: `
          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 1: The Busy Office Principal</h3><p>Principal Bekele arrives at 7:00 AM daily, answers every parent walk-in, signs every form personally, and rarely enters classrooms. Exam pass rates have stagnated for three years. Redesign his weekly schedule to reclaim 6 hours for instructional leadership.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 2: Reclaiming Lost Morning Minutes</h3><p>Morning assemblies, late bell transitions, and mid-lesson PA announcements consume 22% of Period 1–2 instructional time. Design a staff-endorsed instructional time protection policy.</p></div>
          </div>
        `,
        groupHtml: `
          <p><strong>Distributed Leadership Charter (Groups of 3–5, 45 min):</strong> Map instructional leadership responsibilities across Principal, Vice-Principal, Department Heads, Instructional Coaches, and Teacher Leaders so every classroom receives regular support.</p>
        `,
        roleplayHtml: `
          <p><strong>Post-Walkthrough Debrief (Pairs, 25 min):</strong> Practice a 5-minute supportive post-walkthrough conversation using low-inference learner evidence, one strength, and one open reflective question.</p>
        `,
        quiz: [
          { q: '1. Instructional leadership primarily focuses on:', opts: ['Maximizing paperwork and office hours', 'Improving teaching quality, curriculum alignment, learning climate, and student outcomes', 'Replacing teachers with automated software', 'Avoiding classroom visits'], ans: 1 },
          { q: '2. Research shows school leadership affects student achievement mainly:', opts: ['Indirectly by shaping teacher capacity, motivation, and working conditions', 'By grading every student notebook personally', 'Through building paint colors alone', 'Only during final exam week'], ans: 0 },
          { q: '3. Protecting instructional time involves:', opts: ['Interrupting lessons frequently for routine announcements', 'Establishing bell-to-bell routines and minimizing non-instructional disruptions', 'Shortening class periods every week', 'Canceling teacher planning periods'], ans: 1 },
          { q: '4. Effective classroom walkthroughs are:', opts: ['Unannounced punitive inspections once a year', 'Short, frequent, supportive visits focused on learner engagement and evidence', 'Focused solely on wall decorations', 'Conducted without ever speaking to teachers'], ans: 1 },
          { q: '5. Low-inference observation notes record:', opts: ['Personal judgments about a teacher’s character', 'Objective, observable teacher and learner actions and evidence', 'Rumors from other staff', 'Only test scores from last year'], ans: 1 },
          { q: '6. Academic press paired with care means:', opts: ['Lowering expectations for disadvantaged learners', 'Maintaining high learning expectations alongside emotional safety and scaffolded support', 'Using fear to enforce silence', 'Ignoring struggling learners'], ans: 1 },
          { q: '7. Distributed leadership strengthens schools by:', opts: ['Concentrating every decision in one person', 'Sharing instructional leadership roles across department heads, coaches, and teacher leaders', 'Eliminating accountability', 'Avoiding staff collaboration'], ans: 1 },
          { q: '8. A school vision has real impact when:', opts: ['It is co-created and translated into daily classroom and leadership practices', 'It stays locked in a filing cabinet', 'It is copied without discussion', 'Only the principal knows it exists'], ans: 0 },
          { q: '9. Using data for instructional leadership means:', opts: ['Publicly shaming teachers with low scores', 'Analyzing attendance, formative checks, and student work to target support', 'Ignoring assessment trends', 'Collecting forms without follow-up'], ans: 1 },
          { q: '10. Ethical stewardship in instructional leadership requires:', opts: ['Fairness, confidentiality in coaching, transparency, and advocacy for underserved learners', 'Favoritism toward select classes', 'Sharing private teacher feedback publicly', 'Avoiding difficult equity conversations'], ans: 0 }
        ],
        shortAnswers: [
          'Distinguish administrative management from instructional leadership with one concrete school example. (2 marks)',
          'List two common causes of lost instructional time and one leadership action to recover it. (2 marks)',
          'Give an example of a low-inference classroom observation note versus a high-inference judgment. (2 marks)',
          'Explain how distributed leadership helps sustain instructional improvement when leadership changes. (2 marks)',
          'Describe one way data can be used supportively rather than punitively with teachers. (2 marks)'
        ],
        answerKeyText: 'Part A Answers: 1: B • 2: A • 3: B • 4: B • 5: B • 6: B • 7: B • 8: A • 9: B • 10: A. Part B (Items 11–15): Award 1 mark per accurate concept and 1 mark per clear school application.',
        assignmentPrompt: 'School Instructional Leadership Baseline & 6-Week Routine Plan (1,000–1,500 words) covering: (1) Current Leadership Time & Focus Audit (7m), (2) Shared Vision & Learning Climate Priorities (7m), (3) Instructional Time Protection Plan (7m), (4) Supportive Walkthrough & Evidence Protocol (7m), and (5) Distributed Leadership Roles & Timeline (7m).',
        assignmentTarget: '1,000–1,500 words',
        journalPrompt: 'Leadership Identity Reflection (400–600 words): Reflect on (1) your balance between administration and instructional leadership (4m), (2) how teachers currently experience your feedback (4m), (3) one habit you will stop doing (4m), and (4) your first 14-day instructional leadership routine (3m).',
        journalTarget: '400–600 words',
        rubricCriteria: [
          ['Conceptual Clarity & Diagnosis', 'Accurately distinguishes management from instructional leadership using specific school evidence.', 'Explains core concepts clearly with relevant school examples.', 'Partial distinction; relies mostly on general statements.', 'Confuses routine administration with instructional leadership.'],
          ['Practical Routines & Distributed Roles', 'Designs realistic walkthrough, time-protection, and shared leadership routines.', 'Proposes practical routines with clear staff roles.', 'Routines are vague or overly centralized on one leader.', 'Impractical or lacks actionable leadership steps.'],
          ['Evidence, Ethics & Reflection', 'Integrates ethical safeguards, clear indicators, and candid personal reflection.', 'Includes clear indicators and thoughtful reflection.', 'Limited metrics or descriptive reflection.', 'Omits evidence indicators or personal reflection.']
        ],
        aiGuidance: 'Use AI tools to draft walkthrough observation templates, brainstorm staff meeting discussion prompts, or summarize anonymized school climate survey themes—never uploading confidential staff evaluations or student records to public AI tools.',
        links: [
          ['UNESCO GEM Report 2024/5: Leadership in Education—Lead for Learning', 'https://unesdoc.unesco.org/ark:/48223/pf0000391406'],
          ['OECD: School Leadership for Developing Professional Learning Communities', 'http://www.oecd.org/en/publications/school-leadership-for-developing-professional-learning-communities_5jlr5798b937-en'],
          ['YouTube: Instructional leadership in schools', 'https://www.youtube.com/results?search_query=instructional+leadership+in+schools'],
          ['YouTube: Classroom walkthroughs instructional leadership', 'https://www.youtube.com/results?search_query=classroom+walkthroughs+instructional+leadership']
        ],
        glossary: [
          ['Academic Press', 'A school-wide norm of high expectations, intellectual rigor, and shared commitment to student mastery.'],
          ['Distributed Leadership', 'Sharing leadership responsibilities and decision-making across principals, department heads, coaches, and teacher leaders.'],
          ['Instructional Leadership', 'Leadership practices directly focused on improving curriculum, teaching quality, assessment, and student learning outcomes.'],
          ['Instructional Time Protection', 'Policies and daily routines that safeguard scheduled lesson minutes from avoidable interruptions.'],
          ['Low-Inference Observation', 'Recording objective, factual evidence of what teachers and learners say and do without premature judgment.']
        ],
        references: [
          'Hallinger, P., & Murphy, J. Assessing the Instructional Management Behavior of Principals. The Elementary School Journal.',
          'Robinson, V. Student-Centered Leadership. Jossey-Bass.',
          'UNESCO. Global Education Monitoring Report 2024/5: Leadership in Education—Lead for Learning. Paris: UNESCO.'
        ]
      },

      U2: {
        id: 'U2',
        slug: 'unit2',
        shortLabel: 'Unit Two',
        title: 'Unit Two: Instructional Leadership in the 21st-Century Context',
        course: 'Instructional Leadership in the 21st Century',
        duration: '4–6 hours online study',
        marks: 100,
        mode: 'Online / blended',
        platform: 'Moodle, Google Classroom, Microsoft Teams, Canvas, or another LMS',
        prerequisite: 'Unit One: Foundations of Instructional Leadership',
        targetLearners: 'Principals, vice-principals, department heads, supervisors, instructional coaches, teachers, and education officers',
        overviewParagraphs: [
          'Schools today operate in a rapidly changing world. Learners need more than memorized facts. They need skills to solve problems, communicate, collaborate, use technology responsibly, adapt to change, and participate in society.',
          'Instructional leaders must understand these changes and help schools respond. They must support teachers to move from teacher-centered instruction toward learner-centered, competency-based, inclusive, and technology-supported learning.',
          'This unit examines the 21st-century context of education and the leadership actions needed to prepare schools for the future.'
        ],
        outcomes: [
          'Explain major changes affecting education in the 21st century.',
          'Identify the knowledge, skills, attitudes, and values learners need for the future.',
          'Explain the meaning of 21st-century skills and competencies.',
          'Analyze challenges facing schools in digital, diverse, and rapidly changing environments.',
          'Explain the role of instructional leaders in leading change.',
          'Identify barriers to 21st-century learning in their own school context.',
          'Develop strategies to promote learner agency, wellbeing, inclusion, and digital literacy.',
          'Design a practical action plan for improving teaching and learning in a 21st-century context.',
          'Reflect on their readiness to lead educational change.'
        ],
        sections: [
          ['A', 'Module cover page'],
          ['B', 'Unit overview'],
          ['C', 'Learning outcomes'],
          ['D', 'Unit structure'],
          ['E', 'Required resources'],
          ['F', 'Lesson 2.1: The changing purpose of education'],
          ['G', 'Lesson 2.2: Major forces shaping 21st-century education'],
          ['H', 'Lesson 2.3: 21st-century skills and competencies'],
          ['I', 'Lesson 2.4: Learner agency, wellbeing, and inclusion'],
          ['J', 'Lesson 2.5: Digital transformation and AI in education'],
          ['K', 'Lesson 2.6: Instructional leadership for change'],
          ['L', 'Lesson 2.7: Challenges in resource-constrained contexts'],
          ['M', 'Online activities'],
          ['N', 'Discussion questions'],
          ['O', 'Case studies'],
          ['P', 'Group activity'],
          ['Q', 'Role-play activity'],
          ['R', 'Unit quiz'],
          ['S', 'Written assignment'],
          ['T', 'Reflection journal'],
          ['U', 'Assessment rubrics'],
          ['V', 'AI-assisting tools'],
          ['W', 'External links and resources'],
          ['X', 'Tutor feedback template'],
          ['Y', 'Glossary'],
          ['Z', 'References and further reading']
        ],
        lessonsHtml: {
          F: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">F. Lesson 2.1: The Changing Purpose of Education</h2>
            <p class="mb-3"><strong>2.1.1–2.1.3 Context &amp; 21st-Century Purpose:</strong> Learners live in a world shaped by rapid technological change, globalization, climate change, social diversity, economic uncertainty, misinformation, artificial intelligence, changing labour markets, and public-health and humanitarian crises. Foundational knowledge remains important, yet learners must also think critically, solve problems, communicate effectively, collaborate, use technology responsibly, adapt to change, participate as active citizens, respect diversity, protect the environment, and engage in lifelong learning.</p>
            <div class="rounded-xl bg-[#eef3f9] border-l-4 border-[#0b3c6d] p-4 my-4">
              <strong>Example (2.1.2 &amp; 2.1.4):</strong> Memorizing the definition of climate change or facts about water pollution is only a starting point. A competent 21st-century learner analyzes causes and local evidence, evaluates information, collaborates with others, communicates findings, and takes responsible action.
            </div>
            <p class="mb-3"><strong>2.1.4–2.1.6 Competency Development:</strong> A <strong>competency</strong> is a holistic combination of <strong>knowledge, skills, attitudes, and values</strong>. Instructional leaders support teachers to shift from content transmission to competency development through active learning, open-ended questions, real-life connections, project-based learning, constructive feedback, and inclusive classrooms.</p>
          `,
          G: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">G. Lesson 2.2: Major Forces Shaping 21st-Century Education</h2>
            <div class="overflow-x-auto rounded-xl border border-slate-300">
              <table class="lms-table !my-0">
                <thead><tr><th>Force (2.2.1–2.2.7)</th><th>Implications for Schools</th><th>Leadership Actions</th></tr></thead>
                <tbody>
                  <tr><td><strong>2.2.1 Globalization</strong></td><td>Intercultural understanding, respect for diversity, global awareness, critical media literacy, responsible citizenship</td><td>Diverse examples, language support, global issues in lessons, anti-discrimination, family/community involvement</td></tr>
                  <tr><td><strong>2.2.2 Digital Transformation</strong></td><td>Digital literacy, online safety, privacy, recognizing misinformation, ethical creation, access equity</td><td>Assess digital readiness, low-cost solutions, teacher training, digital-safety guidelines, alternatives for learners without devices</td></tr>
                  <tr><td><strong>2.2.3 AI in Education</strong></td><td>Supports lesson prep, practice questions, translation &amp; differentiation; risks include inaccuracy, bias, privacy misuse &amp; overdependence</td><td>Clear AI-use guidelines, teach responsible AI use, train teachers, protect privacy, academic integrity</td></tr>
                  <tr><td><strong>2.2.4 Changing Labour Market</strong></td><td>Transferable skills: problem-solving, communication, collaboration, creativity, adaptability, entrepreneurship, lifelong learning</td><td>Real-life problems, project-based learning, career guidance, local partnerships</td></tr>
                  <tr><td><strong>2.2.5 Diversity &amp; Inclusion</strong></td><td>Respecting diversity, preventing discrimination, supporting disabilities, gender equality &amp; low-income learners</td><td>Review attendance &amp; participation data, differentiated instruction, accessible materials, address bullying</td></tr>
                  <tr><td><strong>2.2.6 Climate Change &amp; Sustainability</strong></td><td>Environmental responsibility, local ecological examples &amp; community sustainability action</td><td>Sustainability in school plans, tree planting, waste management &amp; water conservation</td></tr>
                  <tr><td><strong>2.2.7 Crisis &amp; Uncertainty</strong></td><td>Emergency preparedness, psychosocial wellbeing, learning continuity &amp; flexible approaches</td><td>Contingency plans, identify vulnerable learners, family communication, low-tech continuity</td></tr>
                </tbody>
              </table>
            </div>
          `,
          H: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">H. Lesson 2.3: 21st-Century Skills and Competencies</h2>
            <div class="overflow-x-auto rounded-xl border border-slate-300 mb-4">
              <table class="lms-table !my-0">
                <thead><tr><th>The Four Cs</th><th>Meaning</th><th>Classroom Example</th></tr></thead>
                <tbody>
                  <tr><td><strong>Critical Thinking</strong></td><td>Analyzing information, questioning assumptions, comparing evidence, recognizing bias, and making reasoned judgments</td><td>Evaluating sources or comparing two news reports before making a decision</td></tr>
                  <tr><td><strong>Creativity</strong></td><td>Generating new ideas, solutions, products, or approaches</td><td>Designing a low-cost water filter or school waste-reduction plan</td></tr>
                  <tr><td><strong>Collaboration</strong></td><td>Working effectively with others toward a shared goal with shared roles</td><td>Group project with shared roles and peer feedback</td></tr>
                  <tr><td><strong>Communication</strong></td><td>Expressing ideas clearly and listening actively to others</td><td>Presenting findings, writing reports, and responding to questions</td></tr>
                </tbody>
              </table>
            </div>
            <p><strong>Digital Literacy, Citizenship, SEL &amp; OECD Transformative Competencies:</strong> Encompasses digital safety/ethics, civic participation, social-emotional learning (empathy, self-regulation, resilience), and the three OECD transformative competencies: (1) <em>creating new value</em>, (2) <em>reconciling tensions and dilemmas</em>, and (3) <em>taking responsibility</em>.</p>
          `,
          I: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">I. Lesson 2.4: Learner Agency, Wellbeing, and Inclusion</h2>
            <ul class="list-disc pl-6 space-y-2.5">
              <li><strong>2.4.1 Learner Agency:</strong> Voice, choice, goal-setting, self-reflection, and responsible action in shaping learning and community life.</li>
              <li><strong>2.4.2 Learner Wellbeing:</strong> Physical, emotional, social, and psychological health—addressing poverty, hunger, bullying, violence, discrimination, and unsafe facilities.</li>
              <li><strong>2.4.3 Inclusion:</strong> All learners participate and learn together regardless of disability, gender, language, poverty, location, ethnicity, or religion.</li>
              <li><strong>2.4.4 Equity vs. Equality:</strong> <em>Equality</em> gives every learner the same support; <em>equity</em> provides the tailored support each learner needs to succeed.</li>
            </ul>
          `,
          J: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">J. Lesson 2.5: Digital Transformation and AI in Education</h2>
            <p class="mb-3">Digital leadership evaluates tools by learning value, usability, cost, offline functionality, privacy protection, disability accessibility, and teacher support. Blended learning pairs face-to-face instruction with online or offline digital tasks.</p>
            <p class="mb-3">AI supports lesson planning, practice questions, translation, differentiation, and feedback, but never replaces teachers. Leaders protect privacy, uphold academic integrity, prevent overdependence, and apply low-cost strategies (single-device rotation, offline downloads, radio/print blends) for digital equity.</p>
          `,
          K: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">K. Lesson 2.6: Instructional Leadership for Change</h2>
            <p class="mb-3">Follow the 10-step Change Leadership Cycle: <em>identify need &rarr; build awareness &rarr; involve stakeholders &rarr; develop plan &rarr; pilot &rarr; support &rarr; monitor &rarr; evaluate &rarr; scale up &rarr; review</em>. Counter resistance (&ldquo;no time&rdquo;, &ldquo;don&rsquo;t know how&rdquo;, &ldquo;large classes&rdquo;, &ldquo;no resources&rdquo;, &ldquo;fear of criticism&rdquo;) with protected planning time, practical coaching, small pilots, low-cost materials, and developmental observation.</p>
          `,
          L: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">L. Lesson 2.7: Challenges in Resource-Constrained Contexts</h2>
            <p class="mb-3">Overcome large classes, scarce textbooks, intermittent power/internet, and displacement through structured peer learning, local materials, open questioning, offline digital packs, teacher learning communities, equity checks (no exclusionary digital homework), and sustainable budgeting.</p>
          `
        },
        activitiesHtml: `
          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 1: 21st-Century Skills Audit</h3><p>Rate Critical thinking, Creativity, Collaboration, Communication, Digital literacy, Problem-solving, Citizenship, SEL, Environmental responsibility, and Lifelong learning across <em>Strongly / Sometimes / Rarely / Not promoted</em>.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 2: School Readiness Assessment (1–5) &amp; Activity 3: Discussion Forum (250–350 words)</h3><p>Score 10 readiness indicators and post one low-cost leadership action addressing your school&rsquo;s top 21st-century barrier.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 4: Digital Tool Evaluation &amp; Activity 5: 90-Minute Live Webinar</h3><p>Evaluate two digital tools across learning value, offline fit, privacy, accessibility, and teacher support.</p></div>
          </div>
        `,
        discussionsHtml: `
          <ol class="list-decimal pl-6 space-y-2">
            <li>Why is memorization alone insufficient for 21st-century learning, and how does competency differ from knowledge?</li>
            <li>How can teachers build critical thinking, creativity, and collaboration in large, low-resource classes?</li>
            <li>How can schools harness AI and digital tools responsibly without widening inequality or encouraging cheating?</li>
            <li>How can leaders promote learner agency, wellbeing, and inclusion for marginalized or displaced learners?</li>
            <li>Which change-leadership actions best reduce teacher anxiety during pedagogical reform?</li>
          </ol>
        `,
        casesHtml: `
          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 1: Scaling Active Learning in a 68-Learner, Low-Connectivity School</h3><p>Pilot structured peer tasks, local problems, and pre-charged offline resources without widening inequality.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 2: Responsible AI &amp; Digital Equity Policy</h3><p>Establish academic integrity, privacy, critical verification, and device-equity guardrails.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 3: Climate &amp; Displacement Continuity</h3><p>Maintain psychosocial wellbeing, family outreach, and low-tech learning continuity during flooding or displacement.</p></div>
          </div>
        `,
        groupHtml: `<p><strong>Co-Designing a Low-Cost 21st-Century Classroom Shift (45–60 min, groups of 3–5):</strong> Select one local barrier and two competencies, design a zero/low-budget classroom routine, and pitch equity safeguards and leadership support.</p>`,
        roleplayHtml: `<p><strong>Coaching Through Resistance (30 min):</strong> Rotate roles among Instructional Leader, Experienced Teacher, and Observer to practice empathetic, practical change coaching.</p>`,
        quiz: [
          { q: '1. According to the OECD framing in this unit, a competency is best described as:', opts: ['Memorizing subject facts for national exams', 'A holistic combination of knowledge, skills, attitudes, and values', 'Using digital devices in every lesson', 'Completing worksheets without teacher guidance'], ans: 1 },
          { q: '2. Which pair accurately distinguishes equality from equity?', opts: ['Equality gives identical resources to all; equity gives tailored support needed to succeed', 'Equality focuses on high achievers; equity focuses only on digital tools', 'Equality applies to primary schools; equity applies only to universities', 'There is no practical difference in school leadership'], ans: 0 },
          { q: '3. Which of the following is one of the three OECD transformative competencies?', opts: ['Rote recitation', 'Reconciling tensions and dilemmas', 'Standardized test grading', 'Passive content delivery'], ans: 1 },
          { q: '4. When introducing digital tools in a resource-constrained school, instructional leaders should first check:', opts: ['Whether the software has the most complex features', 'Learning value, usability, cost, connectivity needs, privacy, and equity', 'Whether only top-performing students can access it', 'How to replace teacher-learner interaction'], ans: 1 },
          { q: '5. Why is learner agency important in 21st-century classrooms?', opts: ['It removes the need for lesson plans', 'It empowers learners to set goals, make choices, reflect, and act responsibly', 'It shifts all grading duties onto students', 'It prioritizes speed over comprehension'], ans: 1 },
          { q: '6. Which practice best helps prevent overdependence on generative AI in schoolwork?', opts: ['Banning all discussion of AI in class', 'Requiring learners to explain reasoning, verify claims, and show their thinking process', 'Grading only final polished text without drafts or oral checks', 'Allowing unverified AI output as final evidence'], ans: 1 },
          { q: '7. Why do teachers sometimes resist new instructional initiatives?', opts: ['Fear of extra workload, lack of training, unclear purpose, or past failed rollouts', 'Because they never care about student outcomes', 'Because active learning is illegal in most curricula', 'Because leadership communicates too clearly'], ans: 0 },
          { q: '8. A low-cost way to promote critical thinking in a large class is:', opts: ['Reading textbook definitions aloud for 40 minutes', 'Asking learners to compare two short claims or local examples and justify their view', 'Assigning copying tasks from the chalkboard', 'Testing only dates and isolated terms'], ans: 1 },
          { q: '9. During a crisis or displacement event, an effective instructional leader prioritizes:', opts: ['Ignoring attendance and wellbeing until exams start', 'Learner wellbeing, safety, clear family communication, and flexible low-tech continuity', 'Mandating high-bandwidth online tools for every household', 'Canceling all teacher support'], ans: 1 },
          { q: '10. Sustainability in school change means:', opts: ['Running a one-day event with no follow-up', 'Planning for ongoing costs, teacher capacity, maintenance, local fit, and learning impact', 'Buying expensive equipment without maintenance plans', 'Relying permanently on external donors with no internal ownership'], ans: 1 }
        ],
        shortAnswers: [
          'Give one example of how a teacher can assess competency rather than rote memorization alone. (2 marks)',
          'State two risks of AI in education and one leadership action for each risk. (2 marks)',
          'Name two barriers to inclusion in your school context and one leadership action to reduce them. (2 marks)',
          'Explain why piloting a change with a small group or single unit helps when leading school reform. (2 marks)',
          'Suggest one low-cost strategy for teaching digital literacy or environmental responsibility with limited resources. (2 marks)'
        ],
        answerKeyText: 'Part A Answers: 1: B • 2: A • 3: B • 4: B • 5: B • 6: B • 7: A • 8: B • 9: B • 10: B. Part B (Items 11–15): Award 1 mark for accurate concept and 1 mark for clear school application.',
        assignmentPrompt: '21st-Century Context Analysis & Practical School Action Plan (1,000–1,500 words) across: (1) Context & Force Analysis (7m), (2) Competency, Agency, Wellbeing & Inclusion Priorities (7m), (3) Digital & Responsible AI Integration (7m), (4) Change Leadership & Resistance Management (7m), and (5) 4–8 Week Timeline, Resources & Monitoring (7m).',
        assignmentTarget: '1,000–1,500 words',
        journalPrompt: 'Structured Reflection (400–600 words): (1) Mindset shift from content/routines to competencies (4m), (2) Readiness self-check (4m), (3) Assumption challenged in this unit (4m), and (4) First 14-day leadership habit (3m).',
        journalTarget: '400–600 words',
        rubricCriteria: [
          ['Context & Conceptual Mastery', 'Accurately links 21st-century forces, competencies, equity & leadership with rich local examples.', 'Explains concepts clearly with minor context gaps.', 'Partial grasp; relies mostly on generic lists.', 'Misinterprets core concepts or misses key prompts.'],
          ['Practicality, Equity & Change', 'Realistic low-cost, inclusive, sustainable plan with clear AI/digital & resistance strategies.', 'Sensible plan addressing key equity and change points.', 'Overly ambitious or light on equity, AI ethics, or support.', 'Impractical or overlooks inclusion, safety, and buy-in.'],
          ['Evidence & Reflection', 'Clear structure, concrete evidence, clear metrics, and candid reflection.', 'Clear structure with mostly specific examples.', 'Somewhat descriptive or uneven structure.', 'Unclear structure or minimal evidence/reflection.']
        ],
        aiGuidance: 'Use AI tools purposefully as a thought partner—for brainstorming active-learning hooks, local scenarios, or rubric drafts and rehearsing coaching conversations—while maintaining human judgment, verifying accuracy and bias, and never entering confidential student, staff, or personal data into public AI tools.',
        links: [
          ['OECD Future of Education and Skills 2030/2040', 'https://www.oecd.org/en/about/projects/future-of-education-and-skills-2030.html'],
          ['OECD Education 2030 Position Paper', 'https://observatorioeducacion.org/sites/default/files/oecd-education-2030-position-paper.pdf'],
          ['UNESCO GEM Report 2024/5: Leadership in Education—Lead for Learning', 'https://unesdoc.unesco.org/ark:/48223/pf0000391406'],
          ['UNESCO Guidance for Generative AI in Education and Research', 'https://unesco.org.uk/resources/guidance-for-generative-ai-in-education-and-research'],
          ['YouTube: 21st century skills in education', 'https://www.youtube.com/results?search_query=21st+century+skills+in+education'],
          ['YouTube: Leading change in schools', 'https://www.youtube.com/results?search_query=leading+change+in+schools']
        ],
        glossary: [
          ['Blended Learning', 'Combining face-to-face classroom instruction with digital or offline-supported learning activities.'],
          ['Competency', 'A holistic combination of knowledge, skills, attitudes, and values applied effectively in real situations.'],
          ['Digital Equity', 'Fair access to devices, connectivity, relevant language/accessible tools, and digital skills so all learners can benefit.'],
          ['Equality vs. Equity', 'Equality provides the same resources to everyone; equity provides tailored support so every learner can succeed.'],
          ['Learner Agency', 'Learners having voice, choice, goal-setting capacity, reflection, and responsibility in shaping their learning.'],
          ['Transformative Competencies (OECD)', 'Creating new value, reconciling tensions and dilemmas, and taking responsibility for actions and impacts.']
        ],
        references: [
          'OECD. The Future of Education and Skills: Education 2030 Position Paper. Organisation for Economic Co-operation and Development.',
          'OECD. OECD Learning Compass 2030 and Future of Education and Skills 2030/2040. Organisation for Economic Co-operation and Development.',
          'UNESCO. Global Education Monitoring Report 2024/5: Leadership in Education—Lead for Learning. Paris: UNESCO.',
          'UNESCO. Guidance for Generative AI in Education and Research. Paris: UNESCO.'
        ]
      },

      U3: {
        id: 'U3',
        slug: 'unit3',
        shortLabel: 'Unit Three',
        title: 'Unit Three: Curriculum, Pedagogy, and Assessment Leadership',
        course: 'Instructional Leadership in the 21st Century',
        duration: '5–7 hours online study',
        marks: 100,
        mode: 'Online / blended',
        platform: 'Moodle, Google Classroom, Microsoft Teams, Canvas, or another LMS',
        prerequisite: 'Units One and Two',
        targetLearners: 'Principals, vice-principals, department heads, supervisors, instructional coaches, teachers, and education officers',
        overviewParagraphs: [
          'High-performing schools align what is taught (curriculum), how it is taught (pedagogy), and how learning is checked (assessment). When curriculum, instruction, and assessment are disconnected, learners memorize fragments without deep mastery.',
          'This unit equips instructional leaders to guide curriculum coherence, active and differentiated pedagogy, Universal Design for Learning (UDL), formative assessment for learning, constructive feedback, and ethical examination practices.'
        ],
        outcomes: [
          'Ensure horizontal and vertical curriculum alignment across grade levels and subjects.',
          'Lead the shift toward active, inquiry-based, and competency-centered pedagogy.',
          'Support teachers to differentiate instruction and apply Universal Design for Learning (UDL).',
          'Distinguish Assessment for Learning (formative) from Assessment of Learning (summative).',
          'Coach teachers to use quick formative checks, rubrics, and actionable learner feedback.',
          'Analyze classroom assessment data to identify misconceptions and plan timely remediation.',
          'Uphold assessment fairness, validity, and academic integrity in low-tech and digital contexts.'
        ],
        sections: [
          ['A', 'Module cover page'],
          ['B', 'Unit overview'],
          ['C', 'Learning outcomes'],
          ['D', 'Unit structure'],
          ['E', 'Required resources'],
          ['F', 'Lesson 3.1: Curriculum coherence and alignment'],
          ['G', 'Lesson 3.2: Active and inquiry-based pedagogy'],
          ['H', 'Lesson 3.3: Differentiated instruction & Universal Design for Learning'],
          ['I', 'Lesson 3.4: Multilingual & culturally responsive pedagogy'],
          ['J', 'Lesson 3.5: Formative assessment (Assessment for Learning)'],
          ['K', 'Lesson 3.6: Effective feedback & rubrics'],
          ['L', 'Lesson 3.7: Data-driven remediation & enrichment'],
          ['M', 'Online activities'],
          ['N', 'Discussion questions'],
          ['O', 'Case studies'],
          ['P', 'Group activity'],
          ['Q', 'Role-play activity'],
          ['R', 'Unit quiz'],
          ['S', 'Written assignment'],
          ['T', 'Reflection journal'],
          ['U', 'Assessment rubrics'],
          ['V', 'AI-assisting tools'],
          ['W', 'External links and resources'],
          ['X', 'Tutor feedback template'],
          ['Y', 'Glossary'],
          ['Z', 'References and further reading']
        ],
        lessonsHtml: {
          F: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">F. Lesson 3.1: Curriculum Coherence and Alignment</h2>
            <p class="mb-3"><strong>3.1.1 Written, Taught, and Assessed Curriculum:</strong> Instructional leaders verify that learning objectives, daily classroom activities, instructional materials, and assessments align tightly—preventing coverage gaps or unassessed busywork.</p>
            <p class="mb-3"><strong>3.1.2 Vertical &amp; Horizontal Alignment:</strong> Teachers across the same grade coordinate pacing and standards (horizontal), while teachers across consecutive grades build prerequisite mastery smoothly (vertical).</p>
          `,
          G: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">G. Lesson 3.2: Active and Inquiry-Based Pedagogy</h2>
            <p class="mb-3"><strong>3.2.1 Structured Active Learning:</strong> Techniques such as Think-Pair-Share, concept mapping, worked-example comparison, jigsaw groups, and local problem-solving work effectively even in large classes without costly equipment.</p>
            <p class="mb-3"><strong>3.2.2 Higher-Order Questioning:</strong> Leaders encourage teachers to move beyond recall (&ldquo;What is...?&rdquo;) to analysis and justification (&ldquo;Why does this happen? What evidence supports your answer?&rdquo;).</p>
          `,
          H: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">H. Lesson 3.3: Differentiated Instruction &amp; Universal Design for Learning (UDL)</h2>
            <div class="overflow-x-auto rounded-xl border border-slate-300">
              <table class="lms-table !my-0">
                <thead><tr><th>UDL / Differentiation Pillar</th><th>Classroom Practice</th><th>Leadership Support</th></tr></thead>
                <tbody>
                  <tr><td><strong>Multiple Means of Engagement</strong></td><td>Connecting tasks to learners&rsquo; lives, offering structured topic choices</td><td>Encourage project choices and student voice</td></tr>
                  <tr><td><strong>Multiple Means of Representation</strong></td><td>Combining visual diagrams, oral explanation, tactile models, and text</td><td>Provide low-cost visual aids and accessible materials</td></tr>
                  <tr><td><strong>Multiple Means of Action &amp; Expression</strong></td><td>Allowing oral, written, visual, or practical demonstrations of mastery</td><td>Approve flexible rubric-based assessments</td></tr>
                </tbody>
              </table>
            </div>
          `,
          I: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">I. Lesson 3.4: Multilingual &amp; Culturally Responsive Pedagogy</h2>
            <p class="mb-3">When learners study in a second or additional language, strategic scaffolding—vocabulary previews, visual supports, home-language peer clarification, and structured sentence starters—unlocks conceptual understanding rather than masking intelligence behind language barriers.</p>
          `,
          J: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">J. Lesson 3.5: Formative Assessment (Assessment for Learning)</h2>
            <p class="mb-3"><strong>3.5.1 Checking Understanding During Instruction:</strong> Exit tickets, mini-whiteboards/slates, hand signals, hinge questions, and peer self-checks give teachers immediate evidence to adjust teaching before learners fall behind.</p>
            <p class="mb-3"><strong>3.5.2 Formative vs. Summative Balance:</strong> Summative tests evaluate learning at the end of a unit; formative assessment guides learning while it is still happening.</p>
          `,
          K: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">K. Lesson 3.6: Effective Feedback &amp; Rubrics</h2>
            <p class="mb-3"><strong>3.6.1 Actionable Feedback:</strong> A red checkmark or bare grade rarely helps a learner improve. Effective feedback answers three questions: <em>Where am I going? How am I going? What is my next step?</em></p>
            <p class="mb-3"><strong>3.6.2 Transparent Rubrics:</strong> Sharing clear quality criteria beforehand builds learner agency, fairness, and self-assessment skills.</p>
          `,
          L: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">L. Lesson 3.7: Data-Driven Remediation &amp; Enrichment</h2>
            <p class="mb-3">Leaders guide teacher teams to inspect item-level assessment results and student work samples to identify specific misconceptions, group learners flexibly for targeted catch-up support, and provide enrichment tasks for fast finishers.</p>
          `
        },
        activitiesHtml: `
          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 1: Curriculum–Assessment Alignment Audit</h3><p>Compare one unit&rsquo;s syllabus outcomes, lesson plans, and end-of-unit test items to identify gaps between taught cognitive levels and tested cognitive levels.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 2: Formative Check Bank</h3><p>Compile five zero-cost formative assessment routines (e.g., hinge question, 2-minute exit slip, peer error analysis) teachers can use in large classes.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 3: Discussion Forum (250–350 words)</h3><p>How can school leaders shift assessment culture from mere exam ranking toward ongoing formative improvement? Respond to two peers.</p></div>
          </div>
        `,
        discussionsHtml: `
          <ol class="list-decimal pl-6 space-y-2">
            <li>What happens when teachers rush to &ldquo;cover the textbook&rdquo; without checking whether learners actually understand?</li>
            <li>How can Universal Design for Learning (UDL) help both learners with disabilities and the wider class?</li>
            <li>Why do bare numerical marks without written or oral guidance rarely improve student performance?</li>
            <li>How can multilingual scaffolding improve science, mathematics, and social-studies achievement?</li>
            <li>What systems help schools catch struggling readers or numeracy gaps early in the term?</li>
          </ol>
        `,
        casesHtml: `
          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 1: The High-Coverage, Low-Mastery Science Department</h3><p>Teachers finish every chapter on schedule, yet 62% of learners fail application questions on regional exams. Plan an alignment and formative-questioning intervention.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 2: Designing Early Reading &amp; Numeracy Catch-Up</h3><p>Mid-term checks reveal 45 Grade 3 learners cannot decode basic passages. Design a targeted, non-stigmatizing remediation schedule.</p></div>
          </div>
        `,
        groupHtml: `<p><strong>Designing an Aligned Unit &amp; Rubric Blueprint (45–60 min, groups of 3–5):</strong> Select one curriculum topic, map aligned learning objectives, two active learning tasks, two formative checks, and a 4-level analytic rubric.</p>`,
        roleplayHtml: `<p><strong>Lesson-Plan Feedback Conference (Pairs, 25 min):</strong> Department head coaches a teacher to upgrade a recall-only worksheet into an inquiry task with a formative exit check.</p>`,
        quiz: [
          { q: '1. Curriculum alignment means ensuring consistency among:', opts: ['School uniforms, bell times, and bus routes', 'Learning objectives, classroom instruction, materials, and assessments', 'Only textbook page numbers', 'Administrative memos and budget forms'], ans: 1 },
          { q: '2. Formative assessment (Assessment for Learning) is primarily used to:', opts: ['Rank students at the end of the year', 'Gather real-time evidence during learning to adjust teaching and guide learners', 'Replace all classroom instruction', 'Punish low-scoring classes'], ans: 1 },
          { q: '3. Universal Design for Learning (UDL) encourages teachers to provide:', opts: ['One rigid lecture format for every learner', 'Multiple means of engagement, representation, and action/expression', 'Different textbooks with lower standards for girls', 'Tests without instructions'], ans: 1 },
          { q: '4. Effective learner feedback helps students most when it:', opts: ['Shows only a red cross or percentage score', 'Clarifies the goal, identifies current progress, and gives a concrete next step', 'Compares the learner negatively to siblings', 'Arrives two months after the exam'], ans: 1 },
          { q: '5. A hinge question during a lesson is designed to:', opts: ['Fill leftover minutes at the end of class', 'Quickly check whether the whole class understands a key concept before moving on', 'Confuse top learners', 'Replace unit exams'], ans: 1 },
          { q: '6. In multilingual classrooms, effective scaffolding includes:', opts: ['Banning all visual aids and vocabulary support', 'Pre-teaching key terms, using visuals/diagrams, and structured peer discussion', 'Speaking faster without checking comprehension', 'Grading language fluency instead of science concepts'], ans: 1 },
          { q: '7. Horizontal curriculum alignment refers to:', opts: ['Consistency in pacing, standards, and assessments across teachers of the same grade/subject', 'Alignment between primary school and university only', 'Wall posters placed horizontally', 'Budget transfers between schools'], ans: 0 },
          { q: '8. Item-level assessment analysis helps teacher teams:', opts: ['Identify specific learner misconceptions and plan targeted remediation', 'Ignore patterns of error', 'Blame learners for poor test design', 'Eliminate formative checks'], ans: 0 },
          { q: '9. Sharing an analytic rubric with learners before an assignment:', opts: ['Lowers academic rigor', 'Clarifies quality expectations, supports self-assessment, and improves fairness', 'Encourages copying', 'Makes teacher feedback unnecessary'], ans: 1 },
          { q: '10. Active learning strategies like Think-Pair-Share are valuable in large classes because:', opts: ['Every learner actively processes and articulates ideas rather than a few volunteers', 'They require expensive laptops for every desk', 'They eliminate the need for teacher guidance', 'They take the entire school day'], ans: 0 }
        ],
        shortAnswers: [
          'Explain the difference between Assessment for Learning and Assessment of Learning with an example of each. (2 marks)',
          'Give two practical ways a teacher can apply Universal Design for Learning (UDL) in a low-resource classroom. (2 marks)',
          'Write an example of actionable learner feedback versus non-actionable feedback. (2 marks)',
          'Describe how a department can use item-level test data to plan targeted remediation. (2 marks)',
          'Explain why alignment between taught cognitive levels and assessed cognitive levels matters. (2 marks)'
        ],
        answerKeyText: 'Part A Answers: 1: B • 2: B • 3: B • 4: B • 5: B • 6: B • 7: A • 8: A • 9: B • 10: A. Part B (Items 11–15): Award 1 mark per accurate concept and 1 mark per clear classroom/leadership example.',
        assignmentPrompt: 'Curriculum, Pedagogy & Formative Assessment Improvement Plan (1,000–1,500 words) covering: (1) Alignment & Pedagogical Diagnosis (7m), (2) Active & UDL/Differentiated Teaching Strategies (7m), (3) School-Wide Formative Assessment & Feedback Routines (7m), (4) Remediation & Enrichment Protocol (7m), and (5) Implementation Timeline & Monitoring (7m).',
        assignmentTarget: '1,000–1,500 words',
        journalPrompt: 'Pedagogical Leadership Reflection (400–600 words): Reflect on (1) how curriculum, teaching, and assessment currently align in your school (4m), (2) barriers to formative assessment (4m), (3) supporting diverse/multilingual learners (4m), and (4) your next 14-day classroom feedback action (3m).',
        journalTarget: '400–600 words',
        rubricCriteria: [
          ['Curriculum & Assessment Alignment', 'Demonstrates deep command of alignment, UDL/differentiation, and formative assessment principles.', 'Explains core alignment and assessment concepts accurately.', 'Partial connection between curriculum, pedagogy, and assessment.', 'Treats curriculum, teaching, and testing as unrelated tasks.'],
          ['Practical Classroom & Remediation Design', 'Provides realistic low-cost formative checks, feedback routines, and data-driven remediation.', 'Includes practical classroom and remediation strategies.', 'Strategies are generic or hard to scale in large classes.', 'Impractical or lacks student-support mechanisms.'],
          ['Evidence, Structure & Reflection', 'Clear structure, concrete school evidence, clear indicators, and candid reflection.', 'Well-organized with relevant examples and reflection.', 'Uneven organization or descriptive reflection.', 'Unclear structure or minimal reflection.']
        ],
        aiGuidance: 'Use AI to generate aligned formative hinge questions, tiered practice exercises, or analytic rubric drafts—always reviewing alignment with national curriculum standards and checking for linguistic and cultural appropriateness.',
        links: [
          ['OECD: Unlocking High-Quality Teaching (2025)', 'https://www.oecd.org/en/publications/2025/04/unlocking-high-quality-teaching_808bd876.html'],
          ['OECD: Moving Towards More Evidence-Informed Practices', 'https://www.oecd.org/en/publications/2025/04/unlocking-high-quality-teaching_808bd876/full-report/moving-towards-more-evidence-informed-practices_40a7f54a.html'],
          ['YouTube: Formative assessment strategies in the classroom', 'https://www.youtube.com/results?search_query=formative+assessment+strategies+in+the+classroom'],
          ['YouTube: Universal Design for Learning in practice', 'https://www.youtube.com/results?search_query=universal+design+for+learning+in+practice']
        ],
        glossary: [
          ['Assessment for Learning (Formative)', 'Ongoing checks during instruction used by teachers and learners to guide next steps in learning.'],
          ['Assessment of Learning (Summative)', 'Evaluations at the end of a unit, term, or course to certify overall achievement.'],
          ['Curriculum Alignment', 'Coherence among intended learning standards, daily teaching activities, learning materials, and assessments.'],
          ['Differentiated Instruction', 'Adapting content, process, product, or learning environment to address diverse learner readiness and needs.'],
          ['Universal Design for Learning (UDL)', 'Designing flexible instruction from the start with multiple means of engagement, representation, and expression.']
        ],
        references: [
          'Black, P., & Wiliam, D. Inside the Black Box: Raising Standards Through Classroom Assessment. Phi Delta Kappan.',
          'CAST. Universal Design for Learning Guidelines.',
          'OECD (2025). Unlocking High-Quality Teaching. Organisation for Economic Co-operation and Development.'
        ]
      },

      U4: {
        id: 'U4',
        slug: 'unit4',
        shortLabel: 'Unit Four',
        title: 'Unit Four: Teacher Professional Learning, Coaching, and Collaboration',
        course: 'Instructional Leadership in the 21st Century',
        duration: '5–7 hours online study',
        marks: 100,
        mode: 'Online / blended',
        platform: 'Moodle, Google Classroom, Microsoft Teams, Canvas, or another LMS',
        prerequisite: 'Units One, Two, and Three',
        targetLearners: 'Principals, vice-principals, department heads, instructional coaches, supervisors, mentor teachers, teachers, and education officers',
        overviewParagraphs: [
          'Teachers improve when they receive useful feedback, opportunities to learn, time to collaborate, and support to apply new practices in their classrooms. One-off workshops rarely change teaching unless they are followed by coaching, peer learning, classroom application, and reflection.',
          'This unit focuses on how instructional leaders can build a culture of continuous professional learning. It covers adult learning, professional development, mentoring, coaching, peer observation, lesson study, professional learning communities, and evaluation of professional-learning impact.'
        ],
        outcomes: [
          'Explain the importance of teacher professional learning.',
          'Apply adult-learning principles to professional development.',
          'Identify teacher-learning needs using classroom evidence and student data.',
          'Design an effective professional-development plan.',
          'Explain the difference between training, mentoring, and coaching.',
          'Conduct coaching conversations that support teacher growth.',
          'Organize peer observation and feedback.',
          'Establish and support professional learning communities.',
          'Use lesson study to improve teaching.',
          'Evaluate the impact of professional learning on classroom practice.',
          'Build a collaborative school culture.',
          'Reflect on their role as a developer of teachers.'
        ],
        sections: [
          ['A', 'Module cover page'],
          ['B', 'Unit overview'],
          ['C', 'Learning outcomes'],
          ['D', 'Unit structure'],
          ['E', 'Required resources'],
          ['F', 'Lesson 4.1: Why teacher professional learning matters'],
          ['G', 'Lesson 4.2: Adult learning principles'],
          ['H', 'Lesson 4.3: Identifying teacher-learning needs'],
          ['I', 'Lesson 4.4: Designing professional development'],
          ['J', 'Lesson 4.5: Mentoring and coaching'],
          ['K', 'Lesson 4.6: Peer observation and feedback'],
          ['L', 'Lesson 4.7: Professional learning communities'],
          ['M', 'Lesson 4.8: Lesson study'],
          ['N', 'Lesson 4.9: Evaluating professional learning'],
          ['O', 'Lesson 4.10: Building collaborative culture'],
          ['P', 'Online activities'],
          ['Q', 'Discussion questions'],
          ['R', 'Case studies'],
          ['S', 'Group activity'],
          ['T', 'Role-play activity'],
          ['U', 'Unit quiz'],
          ['V', 'Written assignment'],
          ['W', 'Reflection journal'],
          ['X', 'Assessment rubrics'],
          ['Y', 'AI-assisting tools'],
          ['Z', 'External links, glossary, and references']
        ],
        lessonsHtml: {
          F: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">F. Lesson 4.1: Why Teacher Professional Learning Matters</h2>
            <p class="mb-3"><strong>4.1.1–4.1.2 Beyond One-Off Workshops:</strong> Even experienced teachers need ongoing opportunities to learn, reflect, adapt, and improve subject knowledge, pedagogy, assessment, inclusion, and technology integration. One-off workshops rarely transform classrooms without clear goals, practical activities, classroom application, coaching/mentoring, peer collaboration, reflection, follow-up support, and impact evaluation.</p>
            <p class="mb-3"><strong>4.1.3–4.1.4 Start With a Learning Problem:</strong> Begin with learner evidence and specific classroom challenges—asking who is not participating, what evidence exists, which teaching strategies help, how teachers are supported to apply them, and how learner participation improves.</p>
          `,
          G: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">G. Lesson 4.2: Adult Learning Principles</h2>
            <div class="overflow-x-auto rounded-xl border border-slate-300 mb-4">
              <table class="lms-table !my-0">
                <thead><tr><th>Principle (4.2.2)</th><th>Meaning</th><th>Example</th></tr></thead>
                <tbody>
                  <tr><td><strong>Relevance</strong></td><td>Connects to teachers&rsquo; real daily work</td><td>Focus sessions on actual classroom challenges</td></tr>
                  <tr><td><strong>Experience</strong></td><td>Respects teachers&rsquo; prior classroom expertise</td><td>Invite teachers to share practical strategies</td></tr>
                  <tr><td><strong>Active Participation</strong></td><td>Adults learn by doing rather than passive listening</td><td>Use role-play, co-planning, and rehearsal</td></tr>
                  <tr><td><strong>Collaboration</strong></td><td>Teachers learn from peers and shared inquiry</td><td>Use structured peer discussion and team tasks</td></tr>
                  <tr><td><strong>Feedback</strong></td><td>Growth improves through constructive feedback</td><td>Hold supportive coaching conversations</td></tr>
                  <tr><td><strong>Application</strong></td><td>New practices are tested in real classrooms</td><td>Try one targeted strategy in upcoming lessons</td></tr>
                  <tr><td><strong>Reflection</strong></td><td>Adults make meaning by reflecting on experience</td><td>Use reflection journals and debrief prompts</td></tr>
                  <tr><td><strong>Follow-Up</strong></td><td>Sustained support prevents drop-off</td><td>Conduct follow-up classroom visits and check-ins</td></tr>
                </tbody>
              </table>
            </div>
          `,
          H: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">H. Lesson 4.3: Identifying Teacher-Learning Needs</h2>
            <p class="mb-3"><strong>4.3.1–4.3.5 Evidence-Based Needs Identification:</strong> Ground PD in real evidence rather than leader preference, external mandates, or trainer availability alone. Draw on classroom observations, student assessment results, lesson plans, student work, teacher self-assessments, teacher interviews, focus groups, attendance/participation data, parent feedback, and school improvement priorities.</p>
          `,
          I: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">I. Lesson 4.4: Designing Professional Development</h2>
            <p class="mb-3"><strong>4.4.1–4.4.5 PD Plan Elements, Modalities &amp; Follow-Up:</strong> Every PD plan specifies learning need, goal, target teachers, activities, timeline, responsible lead, resources, follow-up support, success indicators, and evaluation method—reinforced by classroom visits, coaching, lesson-plan feedback, student-work reviews, and reflection meetings.</p>
          `,
          J: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">J. Lesson 4.5: Mentoring and Coaching</h2>
            <div class="overflow-x-auto rounded-xl border border-slate-300 mb-4">
              <table class="lms-table !my-0">
                <thead><tr><th>Dimension (4.5.1–4.5.3)</th><th>Mentoring</th><th>Coaching</th></tr></thead>
                <tbody>
                  <tr><td><strong>Primary Scope</strong></td><td>Broader developmental guidance, onboarding &amp; career/school support</td><td>Focused improvement of a specific instructional goal or practice</td></tr>
                  <tr><td><strong>Duration &amp; Style</strong></td><td>Often longer-term; shares experience, advice &amp; encouragement</td><td>Often targeted or ongoing cycle using reflective questions &amp; evidence</td></tr>
                </tbody>
              </table>
            </div>
            <p><strong>4.5.4–4.5.7 Coaching Cycle &amp; Feedback Model:</strong> Follow <em>identify goal &rarr; discuss lesson &rarr; observe &rarr; analyze evidence &rarr; give feedback &rarr; agree on next steps &rarr; follow up &rarr; review progress</em> using the 5-part sequence: <strong>Strength &rarr; Evidence &rarr; Area for growth &rarr; Suggestion &rarr; Next step</strong>.</p>
          `,
          K: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">K. Lesson 4.6: Peer Observation and Feedback</h2>
            <p><strong>4.6.1–4.6.6 Peer Observation Cycle &amp; Norms:</strong> Keep peer observation voluntary where possible, improvement-focused, respectful, confidential, and criteria-based across <em>agree on focus &rarr; pre-observation meeting &rarr; observe &rarr; record evidence &rarr; feedback conversation &rarr; next steps &rarr; follow up</em>.</p>
          `,
          L: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">L. Lesson 4.7: Professional Learning Communities</h2>
            <p><strong>4.7.1–4.7.6 Effective PLCs &amp; Meeting Cycle:</strong> A PLC is a group of teachers meeting regularly for collaborative inquiry, reflection, and shared responsibility around student learning—following <em>identify learning problem &rarr; examine student evidence &rarr; share strategies &rarr; plan action &rarr; apply in class &rarr; bring back evidence &rarr; reflect &rarr; adjust &rarr; continue improvement</em>.</p>
          `,
          M: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">M. Lesson 4.8: Lesson Study</h2>
            <p><strong>4.8.1–4.8.6 Lesson-Study Cycle &amp; Learner Focus:</strong> Teachers collaboratively plan, observe, analyze, and refine a research lesson across <em>identify learning goal &rarr; plan research lesson &rarr; teach &rarr; observe learner learning &rarr; discuss evidence &rarr; revise &rarr; teach revised lesson &rarr; reflect and share</em>.</p>
          `,
          N: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">N. Lesson 4.9: Evaluating Professional Learning</h2>
            <div class="overflow-x-auto rounded-xl border border-slate-300 mb-4">
              <table class="lms-table !my-0">
                <thead><tr><th>Level (4.9.2)</th><th>Core Question</th><th>Sample Evidence</th></tr></thead>
                <tbody>
                  <tr><td><strong>Reaction</strong></td><td>Did teachers find the activity useful?</td><td>Feedback forms, session reflections/discussions</td></tr>
                  <tr><td><strong>Learning</strong></td><td>Did teachers gain knowledge or skills?</td><td>Reflections, lesson plans, skill checks</td></tr>
                  <tr><td><strong>Application</strong></td><td>Are teachers using new practices in class?</td><td>Classroom observations, lesson plans, PLC actions</td></tr>
                  <tr><td><strong>Impact</strong></td><td>Has student learning improved?</td><td>Student work, assessment data, participation trends</td></tr>
                </tbody>
              </table>
            </div>
          `,
          O: `
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">O. Lesson 4.10: Building Collaborative Culture</h2>
            <p><strong>4.10.1–4.10.5 Collaborative Culture, Barriers &amp; Leadership Actions:</strong> Built on trust, respect, open communication, shared goals, teacher leadership, collective responsibility, continuous learning, recognition, and psychological safety.</p>
          `
        },
        activitiesHtml: `
          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 1: Teacher-Learning Needs Assessment &amp; Activity 2: Professional-Development Plan</h3><p>Map multi-source evidence to teacher needs and complete a full PD plan with follow-up support and indicators.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 3: Coaching Conversation Practice &amp; Activity 4: Peer-Observation Form</h3><p>Draft a 6-step coaching script and a 10-item school peer-observation tool.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Activity 5: 60-Min PLC Meeting Plan &amp; Activity 6: 90-Min Live Webinar</h3><p>Run structured PLC cycles focused on student evidence and classroom action.</p></div>
          </div>
        `,
        discussionsHtml: `
          <ol class="list-decimal pl-6 space-y-2">
            <li>Why do one-off workshops often fail without follow-up, and how do adult-learning principles reshape PD?</li>
            <li>How does coaching differ from mentoring, and what makes coaching feedback feel safe and constructive?</li>
            <li>How can PLCs, peer observation, and lesson study stay focused on student learning rather than general complaints?</li>
            <li>How will you evaluate professional learning across Reaction, Learning, Application, and Impact?</li>
            <li>What concrete action will you take in the next month to build a collaborative culture in your school?</li>
          </ol>
        `,
        casesHtml: `
          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 1: The One-Day Workshop &amp; Case Study 2: The New Teacher (Ms. Hanna)</h3><p>Add pre-work, coaching, peer observation, and mentoring to convert isolated sessions and onboarding struggles into sustained growth.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 3: The Silent Department &amp; Case Study 4: Coaching Without Trust</h3><p>Transform administrative meetings into evidence-based PLCs and rebuild trust through consent, privacy, and strengths-based feedback.</p></div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-300"><h3 class="font-bold text-[#0b3c6d] mb-1">Case Study 5: PLC Without Focus &amp; Case Study 6: Lesson Study in Mathematics</h3><p>Establish meeting norms and student-work inquiry, and run collaborative lesson-study cycles.</p></div>
          </div>
        `,
        groupHtml: `<p><strong>Section S — Professional-Development Improvement Plan (Groups of 3–5):</strong> Diagnose one teacher-learning need, set a goal, design PD and follow-up support, assign roles, create a timeline, and plan risk-reduction strategies.</p>`,
        roleplayHtml: `<p><strong>Section T — Coaching Conversation Role-Play (Pairs):</strong> Coach (Mr. Abebe) supports Teacher (Ms. Lemlem) to improve learner participation using reflective questions, evidence, and an agreed next step.</p>`,
        quiz: [
          { q: '1. Teacher professional learning should primarily be based on:', opts: ['Personal interest of the leader', 'Teacher and learner needs grounded in evidence', 'Availability of external trainers only', 'External compliance requirements only'], ans: 1 },
          { q: '2. Which is an example of formative professional-learning follow-up?', opts: ['Issuing certificates at workshop end', 'Classroom follow-up visits, coaching conversations, and peer sharing', 'Waiting until next year with no check-ins', 'Copying slides without practice'], ans: 1 },
          { q: '3. How does coaching generally differ from mentoring?', opts: ['Coaching targets a specific instructional goal and reflective inquiry; mentoring often offers broader, longer-term guidance and onboarding', 'Coaching never involves observation; mentoring only grades tests', 'Mentoring is only for principals; coaching is only for students', 'There is no difference between them'], ans: 0 },
          { q: '4. Which sequence reflects a constructive coaching feedback model?', opts: ['Blame → public criticism → warning', 'Strength → evidence → area for growth → suggestion → next step', 'Comparison with peers → judgment', 'Theory lecture → no follow-up'], ans: 1 },
          { q: '5. Which feature defines an effective Professional Learning Community (PLC)?', opts: ['Unstructured complaining about learners', 'Shared student-learning focus, collaborative inquiry, trust, and concrete follow-up action', 'Irregular notices with no actions', 'One-way administrative memos'], ans: 1 },
          { q: '6. In lesson study, observers primarily focus on:', opts: ['Judging teacher personality', 'Learner participation, understanding, questions, misconceptions, and evidence to refine the lesson', 'Enforcing silent sitting', 'Replacing curriculum standards'], ans: 1 },
          { q: '7. Which evaluation level checks whether teachers apply new strategies in classrooms?', opts: ['Reaction', 'Learning', 'Application', 'Impact'], ans: 2 },
          { q: '8. Which evaluation level assesses whether student learning has improved?', opts: ['Impact', 'Reaction', 'Attendance log', 'Room comfort'], ans: 0 },
          { q: '9. What commonly hinders teacher collaboration in schools?', opts: ['Protected time and psychological safety', 'Lack of time, low trust, fear of criticism, or unclear shared goals', 'Shared inquiry norms', 'Constructive peer reflection'], ans: 1 },
          { q: '10. Applying adult-learning principles to PD means:', opts: ['Ignoring teachers’ prior classroom experience', 'Valuing teachers’ experience, making learning practical/collaborative, and supporting classroom application & follow-up', 'Using passive lectures exclusively', 'Skipping reflection and feedback'], ans: 1 }
        ],
        shortAnswers: [
          'Explain why one-off workshops often fail to change classroom teaching without follow-up support. (2 marks)',
          'Name two sources of evidence instructional leaders can use to identify teacher-learning needs and explain what each reveals. (2 marks)',
          'Write two reflective coaching questions a leader or coach can ask after observing a lesson. (2 marks)',
          'Outline the core steps of a lesson-study cycle in your own words. (2 marks)',
          'Describe one barrier to collaboration in your school and one leadership action to address it. (2 marks)'
        ],
        answerKeyText: 'Part A Answers: 1: B • 2: B • 3: A • 4: B • 5: B • 6: B • 7: C • 8: A • 9: B • 10: B. Part B (Items 11–15): Award 1 mark for accurate concept and 1 mark for clear school application.',
        assignmentPrompt: 'Evidence-Based Teacher Professional Learning, Coaching & Collaboration Plan (1,000–1,500 words) across: (1) Needs Diagnosis & Evidence Base (7m), (2) Adult-Centered PD Design & Follow-Up (7m), (3) Coaching, Mentoring & Peer Observation (7m), (4) PLC & Lesson-Study Structures (7m), and (5) Four-Level Evaluation (Reaction, Learning, Application, Impact) & Timeline (7m).',
        assignmentTarget: '1,000–1,500 words',
        journalPrompt: 'Structured Reflection (400–600 words): (1) Shift beyond one-off workshops to sustained learning & application (4m), (2) Coaching & feedback stance building trust/psychological safety (4m), (3) Collaboration barrier & personal leadership role (4m), and (4) Next 30-day action (3m).',
        journalTarget: '400–600 words',
        rubricCriteria: [
          ['Evidence & Needs Alignment', 'Grounds teacher-learning priorities in concrete student/classroom evidence and adult-learning principles.', 'Uses relevant evidence and links most PD actions to needs.', 'Relies partly on generic topics with limited evidence.', 'Lacks evidence base or disconnects PD from classroom needs.'],
          ['Coaching, Collaboration & Follow-Up', 'Integrates supportive coaching/peer observation, focused PLCs/lesson study, and strong follow-up.', 'Includes clear coaching, peer learning, and follow-up plans.', 'Mentions collaboration or coaching briefly without clear norms.', 'Treats PD as isolated events without follow-up or PLCs.'],
          ['Evaluation, Culture & Reflection', 'Designs 4-level evaluation, addresses cultural barriers, and offers candid self-reflection.', 'Covers evaluation levels and cultural barriers clearly.', 'Partial evaluation plan or general reflection.', 'Omits impact evaluation or shows minimal reflection.']
        ],
        aiGuidance: 'Use AI tools as a supportive assistant to draft coaching prompts, role-play teacher scenarios, outline PLC agendas, or synthesize anonymized reflection themes—never entering confidential student or staff data into public AI tools and always verifying against classroom evidence.',
        links: [
          ['OECD: School Leadership for Developing Professional Learning Communities', 'http://www.oecd.org/en/publications/school-leadership-for-developing-professional-learning-communities_5jlr5798b937-en'],
          ['OECD: Teacher Professional Learning (2025)', 'https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/12/teacher-professional-learning_12638ac9/0cceeddf-en.pdf'],
          ['OECD: Unlocking High-Quality Teaching (2025)', 'https://www.oecd.org/en/publications/2025/04/unlocking-high-quality-teaching_808bd876.html'],
          ['YouTube: Teacher professional development', 'https://www.youtube.com/results?search_query=teacher+professional+development'],
          ['YouTube: Instructional coaching in schools', 'https://www.youtube.com/results?search_query=instructional+coaching+in+schools']
        ],
        glossary: [
          ['Coaching', 'A focused, supportive process centered on a specific teaching goal, observation evidence, reflective questioning, and follow-up action.'],
          ['Collaborative Culture', 'A school environment built on trust, psychological safety, shared responsibility, and regular joint work around student learning.'],
          ['Lesson Study', 'A collaborative cycle in which teachers co-plan a research lesson, observe learner responses, analyze evidence, revise the lesson, and share insights.'],
          ['Mentoring', 'A developmental relationship in which an experienced educator guides, supports, and shares wisdom with a less experienced colleague.'],
          ['Peer Observation', 'Reciprocal, evidence-based classroom observation among colleagues aimed at sharing effective strategies and improving practice.'],
          ['Professional Learning Community (PLC)', 'A group of educators meeting regularly for structured inquiry, evidence review, shared problem-solving, and classroom follow-up.']
        ],
        references: [
          'OECD. School Leadership for Developing Professional Learning Communities. Organisation for Economic Co-operation and Development.',
          'OECD (2025). Teacher Professional Learning. Organisation for Economic Co-operation and Development.',
          'OECD (2025). Unlocking High-Quality Teaching and Moving Towards More Evidence-Informed Practices. Organisation for Economic Co-operation and Development.'
        ]
      }
    };

    const UNIT_ORDER = ['U1', 'U2', 'U3', 'U4'];

    /**
     * Filterable Media & Reading Library spanning Videos, Audio & Podcasts, Books, and Articles.
     */
    const MEDIA_LIBRARY = [
      { category: 'Videos', unitTag: 'Unit One', title: 'Instructional Leadership & Supportive Classroom Walkthroughs', source: 'YouTube', url: 'https://www.youtube.com/results?search_query=instructional+leadership+in+schools', summary: 'Talks and school leadership routines on shared vision, instructional time protection, and learning walks.' },
      { category: 'Videos', unitTag: 'Unit Two', title: '21st Century Skills & Competency-Based Learning', source: 'YouTube', url: 'https://www.youtube.com/results?search_query=21st+century+skills+in+education', summary: 'Classroom examples on critical thinking, creativity, collaboration, communication, and learner agency.' },
      { category: 'Videos', unitTag: 'Unit Two', title: 'Digital Leadership & Artificial Intelligence in Education', source: 'YouTube', url: 'https://www.youtube.com/results?search_query=artificial+intelligence+in+education', summary: 'Sessions exploring responsible AI in schools, digital equity, academic integrity, and classroom innovation.' },
      { category: 'Videos', unitTag: 'Unit Three', title: 'Formative Assessment & Universal Design for Learning (UDL)', source: 'YouTube', url: 'https://www.youtube.com/results?search_query=formative+assessment+strategies+in+the+classroom', summary: 'Practical demonstrations of hinge questions, actionable feedback, and inclusive classroom design.' },
      { category: 'Videos', unitTag: 'Unit Four', title: 'Instructional Coaching & Professional Learning Communities', source: 'YouTube', url: 'https://www.youtube.com/results?search_query=instructional+coaching+in+schools', summary: 'Demonstrations of coaching conversations, feedback cycles, lesson study, and collaborative PLCs.' },
      { category: 'Audio & Podcasts', unitTag: 'Units 1–4', title: 'EdSurge Podcasts — Education & EdTech Leadership', source: 'EdSurge', url: 'https://www.edsurge.com/podcasts', summary: 'Audio episodes covering school leadership, instructional innovation, AI in teaching, and digital equity.' },
      { category: 'Audio & Podcasts', unitTag: 'Units 1 & 4', title: 'The School Leadership Show (Apple Podcasts)', source: 'Apple Podcasts', url: 'https://podcasts.apple.com/us/podcast/the-school-leadership-show/id991739142', summary: 'Podcast discussions on instructional leadership, coaching culture, execution, and leader sustainability.' },
      { category: 'Audio & Podcasts', unitTag: 'Units 2 & 3', title: 'Education Podcasts Guide for School Leaders', source: 'HeadteacherChat', url: 'https://headteacherchat.com/blogs/top-education-podcasts-you-should-be-listening-to-right-now-hsmoc', summary: 'Curated audio/podcast guide focused on pedagogy, inclusion, wellbeing, and collaborative school improvement.' },
      { category: 'Books', unitTag: 'Unit Four', title: 'OECD — Teacher Professional Learning (2025 Report)', source: 'OECD', url: 'https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/12/teacher-professional-learning_12638ac9/0cceeddf-en.pdf', summary: 'Comprehensive report on integrating collaborative communities, reflection, and professional learning into daily work.' },
      { category: 'Books', unitTag: 'Units 1 & 4', title: 'OECD — School Leadership for Developing Professional Learning Communities', source: 'OECD', url: 'http://www.oecd.org/en/publications/school-leadership-for-developing-professional-learning-communities_5jlr5798b937-en', summary: 'Publication examining how instructional leadership fosters teacher collaboration, trust, and reflective dialogue.' },
      { category: 'Books', unitTag: 'Units 1–4', title: 'Peter M. Senge — Learning Organizations & Systems Thinking', source: 'Open Library', url: 'https://openlibrary.org/authors/OL6863339A/Peter_M._Senge', summary: 'Book listings and previews on shared vision, team learning, mental models, and systems change.' },
      { category: 'Books', unitTag: 'Units 1–4', title: 'Michael Fullan — All Systems Go', source: 'Michael Fullan', url: 'https://michaelfullan.ca/books/all-systems-go/', summary: 'Book exploring whole-system improvement, capacity building, and collaborative leadership.' },
      { category: 'Articles', unitTag: 'Unit Two', title: 'OECD — Future of Education and Skills 2030/2040', source: 'OECD', url: 'https://www.oecd.org/en/about/projects/future-of-education-and-skills-2030.html', summary: 'Framework overview covering learner agency, wellbeing, competencies, and transformative competencies.' },
      { category: 'Articles', unitTag: 'Unit Two', title: 'UNESCO — Guidance for Generative AI in Education and Research', source: 'UNESCO', url: 'https://unesco.org.uk/resources/guidance-for-generative-ai-in-education-and-research', summary: 'Guidance on human-centered AI governance, ethics, academic integrity, and educator capacity.' },
      { category: 'Articles', unitTag: 'Units 3 & 4', title: 'OECD — Unlocking High-Quality Teaching & Evidence-Informed Practices', source: 'OECD', url: 'https://www.oecd.org/en/publications/2025/04/unlocking-high-quality-teaching_808bd876.html', summary: 'Research on collaboration, classroom interaction, PLCs, and evidence-informed teaching practices.' }
    ];

    /**
     * Safe storage adapter with graceful fallback for sandboxed LMS iframes.
     */
    const SafeStore = (() => {
      let memoryFallback = null;
      let persistentAvailable = false;
      try {
        const probeKey = '__il_21c_full_probe__';
        window.localStorage.setItem(probeKey, '1');
        window.localStorage.removeItem(probeKey);
        persistentAvailable = true;
      } catch (_) {
        persistentAvailable = false;
      }

      return {
        isPersistent: () => persistentAvailable,
        get(key) {
          try {
            if (persistentAvailable) return window.localStorage.getItem(key);
          } catch (_) {
            persistentAvailable = false;
          }
          return memoryFallback;
        },
        set(key, val) {
          memoryFallback = val;
          try {
            if (persistentAvailable) {
              window.localStorage.setItem(key, val);
              return true;
            }
          } catch (_) {
            persistentAvailable = false;
          }
          return false;
        }
      };
    })();

    const STORAGE_KEY = 'course_il_21c_full_4units_cert_v1';
    let activeMediaCategory = 'All';
    let rosterFilter = 'all';

    function makeDefaultUnitState(defaultSec = 'A') {
      return {
        activeSec: defaultSec,
        completed: [],
        quizAnswers: {},
        assignment: '',
        journal: '',
        tutor: { name: '', quiz: 0, assign: 0, journal: 0, part: 0, notes: '' }
      };
    }

    function makeDefaultUnitsMap() {
      return {
        U1: makeDefaultUnitState('A'),
        U2: makeDefaultUnitState('A'),
        U3: makeDefaultUnitState('A'),
        U4: makeDefaultUnitState('A')
      };
    }

    function generateCertCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let code = '';
      for (let i = 0; i < 6; i++) {
        code += chars[Math.floor(Math.random() * chars.length)];
      }
      return `CERT-2026-${code}`;
    }

    let state = {
      activeUnit: 'U1',
      adminPin: '2026',
      signatoryName: 'Dr. Alemayehu Tadesse',
      signatoryTitle: 'Director, Instructional Leadership Academy',
      isAdminAuthenticated: false,
      readOnlyPreview: false,
      currentUserEmail: '',
      activeView: 'auth', // 'auth' | 'admin' | 'certificate' | 'course'
      learners: [],
      guestUnits: makeDefaultUnitsMap(),
      updatedAt: Date.now()
    };

    function getCurrentLearner() {
      if (!state.currentUserEmail) return null;
      return state.learners.find((l) => l.email.toLowerCase() === state.currentUserEmail.toLowerCase()) || null;
    }

    function isLearnerApproved() {
      const learner = getCurrentLearner();
      return Boolean(learner && learner.status === 'approved');
    }

    function activeUnitsMap() {
      const learner = getCurrentLearner();
      if (learner && learner.units) return learner.units;
      return state.guestUnits;
    }

    function currentUnitDef() {
      return UNITS[state.activeUnit] || UNITS.U1;
    }

    function currentUnitState() {
      const map = activeUnitsMap();
      if (!map[state.activeUnit]) {
        map[state.activeUnit] = makeDefaultUnitState('A');
      }
      return map[state.activeUnit];
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function clampNum(val, min, max) {
      const num = Number(val);
      if (Number.isNaN(num)) return min;
      return Math.min(max, Math.max(min, num));
    }

    function countWords(str) {
      const trimmed = (str || '').trim();
      return trimmed ? trimmed.split(/\s+/).length : 0;
    }

    function showBanner(message, tone = 'info') {
      const banner = document.getElementById('globalBanner');
      if (!banner) return;
      const styles = {
        info: 'bg-[#eef3f9] border-[#93c5fd] text-[#082947]',
        success: 'bg-emerald-50 border-emerald-300 text-emerald-950',
        warn: 'bg-amber-50 border-amber-300 text-amber-950',
        error: 'bg-rose-50 border-rose-300 text-rose-950'
      };
      banner.className = `rounded-xl border px-4 py-3 text-sm font-semibold ${styles[tone] || styles.info}`;
      banner.textContent = message;
    }

    function hideBanner() {
      const banner = document.getElementById('globalBanner');
      if (!banner) return;
      banner.className = 'hidden rounded-xl border px-4 py-3 text-sm font-semibold';
      banner.textContent = '';
    }

    function updateSyncPill(labelText, isWarning = false) {
      const pill = document.getElementById('syncStatusPill');
      const txt = document.getElementById('syncStatusText');
      if (!pill || !txt) return;
      txt.textContent = labelText;
      pill.className = isWarning
        ? 'inline-flex items-center gap-1.5 rounded-full bg-amber-400/20 border border-amber-300/50 px-2.5 py-0.5 text-[11px] font-bold text-amber-100'
        : 'inline-flex items-center gap-1.5 rounded-full bg-emerald-500/20 border border-emerald-300/40 px-2.5 py-0.5 text-[11px] font-bold text-emerald-100';
    }

    function normalizeUnitsMap(rawUnits) {
      const out = makeDefaultUnitsMap();
      if (!rawUnits || typeof rawUnits !== 'object') return out;
      UNIT_ORDER.forEach((uKey) => {
        const uDef = UNITS[uKey];
        const savedU = rawUnits[uKey];
        if (savedU && typeof savedU === 'object') {
          const validSec = typeof savedU.activeSec === 'string' && uDef.sections.some(([c]) => c === savedU.activeSec)
            ? savedU.activeSec
            : 'A';
          out[uKey] = {
            activeSec: validSec,
            completed: Array.isArray(savedU.completed)
              ? savedU.completed.filter((c) => uDef.sections.some(([sc]) => sc === c))
              : [],
            quizAnswers: savedU.quizAnswers && typeof savedU.quizAnswers === 'object' ? savedU.quizAnswers : {},
            assignment: typeof savedU.assignment === 'string' ? savedU.assignment : '',
            journal: typeof savedU.journal === 'string' ? savedU.journal : '',
            tutor: {
              name: savedU.tutor && typeof savedU.tutor.name === 'string' ? savedU.tutor.name : '',
              quiz: clampNum(savedU.tutor?.quiz ?? 0, 0, 20),
              assign: clampNum(savedU.tutor?.assign ?? 0, 0, 35),
              journal: clampNum(savedU.tutor?.journal ?? 0, 0, 15),
              part: clampNum(savedU.tutor?.part ?? 0, 0, 30),
              notes: savedU.tutor && typeof savedU.tutor.notes === 'string' ? savedU.tutor.notes : ''
            }
          };
        }
      });
      return out;
    }

    function hydrateState(parsed) {
      if (!parsed || typeof parsed !== 'object') return false;
      if (UNIT_ORDER.includes(parsed.activeUnit)) state.activeUnit = parsed.activeUnit;
      if (typeof parsed.adminPin === 'string' && parsed.adminPin.trim().length >= 4) state.adminPin = parsed.adminPin.trim();
      if (typeof parsed.signatoryName === 'string' && parsed.signatoryName.trim()) state.signatoryName = parsed.signatoryName.trim();
      if (typeof parsed.signatoryTitle === 'string' && parsed.signatoryTitle.trim()) state.signatoryTitle = parsed.signatoryTitle.trim();
      if (typeof parsed.isAdminAuthenticated === 'boolean') state.isAdminAuthenticated = parsed.isAdminAuthenticated;
      if (typeof parsed.readOnlyPreview === 'boolean') state.readOnlyPreview = parsed.readOnlyPreview;
      if (typeof parsed.currentUserEmail === 'string') state.currentUserEmail = parsed.currentUserEmail;
      if (['auth', 'admin', 'certificate', 'course'].includes(parsed.activeView)) state.activeView = parsed.activeView;

      if (Array.isArray(parsed.learners)) {
        state.learners = parsed.learners
          .filter((l) => l && typeof l.email === 'string' && typeof l.name === 'string')
          .map((l) => ({
            id: l.id || `lrn_${Math.random().toString(36).slice(2, 9)}`,
            name: String(l.name),
            email: String(l.email).trim().toLowerCase(),
            role: String(l.role || 'Teacher'),
            school: String(l.school || ''),
            district: String(l.district || ''),
            pin: String(l.pin || '1234'),
            status: ['pending', 'approved', 'rejected'].includes(l.status) ? l.status : 'pending',
            certificateApproved: Boolean(l.certificateApproved),
            certificateId: typeof l.certificateId === 'string' ? l.certificateId : '',
            certificateIssuedAt: typeof l.certificateIssuedAt === 'string' ? l.certificateIssuedAt : '',
            registeredAt: l.registeredAt || new Date().toISOString(),
            reviewedAt: l.reviewedAt || '',
            units: normalizeUnitsMap(l.units)
          }));
      }
      if (parsed.guestUnits) state.guestUnits = normalizeUnitsMap(parsed.guestUnits);
      return true;
    }

    function applyHashRoute() {
      const rawHash = (window.location.hash || '').replace(/^#/, '').trim();
      if (!rawHash) return;
      const [unitSlug, secCodeRaw] = rawHash.split('/');
      const matchedUnit = Object.values(UNITS).find((u) => u.slug === unitSlug?.toLowerCase());
      if (matchedUnit) {
        state.activeUnit = matchedUnit.id;
        const secUpper = (secCodeRaw || '').toUpperCase();
        if (matchedUnit.sections.some(([c]) => c === secUpper)) {
          currentUnitState().activeSec = secUpper;
        }
      }
    }

    function syncHashRoute() {
      if (state.activeView !== 'course') return;
      const uDef = currentUnitDef();
      const uState = currentUnitState();
      const targetHash = `#${uDef.slug}/${uState.activeSec}`;
      if (window.location.hash !== targetHash && window.history && typeof window.history.replaceState === 'function') {
        try {
          window.history.replaceState(null, '', targetHash);
        } catch (_) {}
      }
    }

    function loadState() {
      try {
        const raw = SafeStore.get(STORAGE_KEY);
        if (raw) hydrateState(JSON.parse(raw));
      } catch (_) {}
      applyHashRoute();

      const learner = getCurrentLearner();
      if (state.activeView === 'admin' && !state.isAdminAuthenticated) {
        state.activeView = 'auth';
      } else if (state.activeView === 'course') {
        if (!state.isAdminAuthenticated && !state.readOnlyPreview && (!learner || learner.status !== 'approved')) {
          state.activeView = 'auth';
        }
      }

      updateSyncPill(SafeStore.isPersistent() ? 'Synced' : 'Session Mode (Export JSON)', !SafeStore.isPersistent());
    }

    function saveState() {
      state.updatedAt = Date.now();
      const ok = SafeStore.set(STORAGE_KEY, JSON.stringify(state));
      if (ok) {
        const timeStr = new Date(state.updatedAt).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
        updateSyncPill(`Synced ${timeStr}`);
      } else {
        updateSyncPill('Session Mode (Export JSON)', true);
      }
      syncHashRoute();
      renderHeaderAccountState();
      renderProgress();
    }

    function switchAuthTab(tabName) {
      const forms = {
        register: document.getElementById('registerForm'),
        login: document.getElementById('loginForm'),
        admin: document.getElementById('adminLoginForm')
      };
      Object.entries(forms).forEach(([key, el]) => {
        if (!el) return;
        if (key === tabName) el.classList.remove('hidden');
        else el.classList.add('hidden');
      });

      document.querySelectorAll('.auth-tab-btn').forEach((btn) => {
        const isSel = btn.getAttribute('data-auth-tab') === tabName;
        btn.className = isSel
          ? 'auth-tab-btn rounded-t-xl px-4 py-2.5 text-sm font-bold bg-white border border-b-0 border-slate-300 text-[#0b3c6d] cursor-pointer'
          : 'auth-tab-btn rounded-t-xl px-4 py-2.5 text-sm font-semibold text-slate-700 hover:bg-slate-200/70 cursor-pointer';
      });
    }

    function renderHeaderAccountState() {
      const badgeEl = document.getElementById('activeAccountBadge');
      const authBtn = document.getElementById('openAuthGateBtn');
      const signOutBtn = document.getElementById('signOutBtn');
      const pendingBadge = document.getElementById('pendingHeaderBadge');
      const certChip = document.getElementById('certStatusChip');
      const readOnlyNotice = document.getElementById('readOnlyNotice');

      const pendingCount = state.learners.filter((l) => l.status === 'pending').length;
      if (pendingBadge) pendingBadge.textContent = String(pendingCount);

      const learner = getCurrentLearner();
      if (state.isAdminAuthenticated) {
        if (badgeEl) badgeEl.textContent = 'Administrator Signed In';
        if (certChip) certChip.textContent = 'Preview';
        authBtn?.classList.add('hidden');
        signOutBtn?.classList.remove('hidden');
        readOnlyNotice?.classList.add('hidden');
      } else if (learner) {
        const statusTag = learner.status === 'approved' ? 'Approved' : learner.status === 'rejected' ? 'Rejected' : 'Pending Approval';
        if (badgeEl) badgeEl.textContent = `${learner.name} (${learner.role}) • ${statusTag}`;
        if (certChip) certChip.textContent = learner.certificateApproved ? 'Issued ✓' : 'Locked';
        authBtn?.classList.remove('hidden');
        signOutBtn?.classList.remove('hidden');
        if (learner.status === 'approved') readOnlyNotice?.classList.add('hidden');
        else readOnlyNotice?.classList.remove('hidden');
      } else if (state.readOnlyPreview) {
        if (badgeEl) badgeEl.textContent = 'Guest • Read-Only Preview';
        if (certChip) certChip.textContent = 'Locked';
        authBtn?.classList.remove('hidden');
        signOutBtn?.classList.add('hidden');
        readOnlyNotice?.classList.remove('hidden');
      } else {
        if (badgeEl) badgeEl.textContent = 'Not Signed In';
        if (certChip) certChip.textContent = 'Locked';
        authBtn?.classList.remove('hidden');
        signOutBtn?.classList.add('hidden');
        readOnlyNotice?.classList.remove('hidden');
      }
    }

    function renderPendingCard() {
      const card = document.getElementById('pendingStatusCard');
      if (!card) return;
      const learner = getCurrentLearner();
      if (!learner || learner.status === 'approved') {
        card.classList.add('hidden');
        return;
      }
      card.classList.remove('hidden');
      const isRejected = learner.status === 'rejected';
      card.className = isRejected
        ? 'mb-6 rounded-2xl border-2 border-rose-300 bg-rose-50 p-5'
        : 'mb-6 rounded-2xl border-2 border-amber-300 bg-amber-50 p-5';

      document.getElementById('pendingCardBadge').textContent = isRejected ? 'Registration Rejected' : 'Pending Administrator Approval';
      document.getElementById('pendingCardTimestamp').textContent = `Registered: ${new Date(learner.registeredAt).toLocaleString()}`;
      document.getElementById('pendingCardHeading').textContent = isRejected
        ? `Registration for ${learner.name} was marked as Rejected`
        : `Welcome, ${learner.name} — your enrollment is awaiting Administrator Approval`;
      document.getElementById('pendingCardDetails').textContent = `Email: ${learner.email} • Role: ${learner.role} • School: ${learner.school}${learner.district ? ` (${learner.district})` : ''}`;
    }

    function renderCertificateView() {
      const lockedCard = document.getElementById('certificateLockedCard');
      const docCard = document.getElementById('certificateDocumentCard');
      const learner = getCurrentLearner();

      // Determine target learner to display (signed-in learner, or sample/first approved learner when admin previews)
      let target = learner;
      if (!target && state.isAdminAuthenticated) {
        target = state.learners.find((l) => l.certificateApproved) || state.learners[0] || {
          name: 'Sample Approved Leader',
          role: 'Principal',
          school: '21st-Century Demonstration School',
          district: 'Addis Ababa',
          status: 'approved',
          certificateApproved: true,
          certificateId: 'CERT-2026-SAMPLE',
          certificateIssuedAt: new Date().toISOString(),
          units: makeDefaultUnitsMap()
        };
      }

      if (!target || (!target.certificateApproved && !state.isAdminAuthenticated)) {
        docCard?.classList.add('hidden');
        lockedCard?.classList.remove('hidden');
        const map = target?.units || activeUnitsMap();
        const doneCount = UNIT_ORDER.reduce((sum, u) => sum + (map[u]?.completed.length || 0), 0);
        const totalCount = UNIT_ORDER.reduce((sum, u) => sum + UNITS[u].sections.length, 0);
        const pct = Math.round((doneCount / totalCount) * 100);
        document.getElementById('certLockedProgressSummary').textContent = target
          ? `Learner: ${target.name} (${target.role}) • Enrollment Status: ${target.status.toUpperCase()} • Program Progress: ${doneCount}/${totalCount} sections (${pct}%)`
          : `Sign in to an approved learner account to check your certificate status. Current session progress: ${doneCount}/${totalCount} sections (${pct}%).`;
        return;
      }

      lockedCard?.classList.add('hidden');
      docCard?.classList.remove('hidden');

      const map = target.units || makeDefaultUnitsMap();
      const doneCount = UNIT_ORDER.reduce((sum, u) => sum + (map[u]?.completed.length || 0), 0);
      const totalCount = UNIT_ORDER.reduce((sum, u) => sum + UNITS[u].sections.length, 0);
      const pct = Math.round((doneCount / totalCount) * 100);

      document.getElementById('certRecipientName').textContent = target.name;
      document.getElementById('certRecipientMeta').textContent = `${target.role} • ${target.school}${target.district ? ` (${target.district})` : ''}`;
      const issuedDate = target.certificateIssuedAt ? new Date(target.certificateIssuedAt) : new Date();
      document.getElementById('certIssueDate').textContent = issuedDate.toLocaleDateString(undefined, {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      });
      document.getElementById('certSignatoryName').textContent = state.signatoryName;
      document.getElementById('certSignatoryTitle').textContent = state.signatoryTitle;
      document.getElementById('certVerificationId').textContent = target.certificateId || 'CERT-2026-PREVIEW';
      document.getElementById('certCompletionMetrics').textContent = `Units 1–4 Verified (${doneCount}/${totalCount} Sections • ${pct}%)`;
    }

    function setActiveView(viewName) {
      state.activeView = viewName;
      document.getElementById('authGateView')?.classList.add('hidden');
      document.getElementById('adminPortalView')?.classList.add('hidden');
      document.getElementById('certificateView')?.classList.add('hidden');
      document.getElementById('courseWorkspaceView')?.classList.add('hidden');

      if (viewName === 'admin') {
        document.getElementById('adminPortalView')?.classList.remove('hidden');
        renderAdminDashboard();
      } else if (viewName === 'certificate') {
        document.getElementById('certificateView')?.classList.remove('hidden');
        renderCertificateView();
      } else if (viewName === 'course') {
        document.getElementById('courseWorkspaceView')?.classList.remove('hidden');
        renderActiveUnitSections();
        renderNav('');
        renderProgress();
      } else {
        document.getElementById('authGateView')?.classList.remove('hidden');
        renderPendingCard();
      }
      renderHeaderAccountState();
      saveState();
    }

    function computeQuizMcScore(uDef, uState) {
      let score = 0;
      uDef.quiz.forEach((item, idx) => {
        if (uState.quizAnswers[idx] === item.ans) score++;
      });
      return score;
    }

    function renderAdminDashboard() {
      const total = state.learners.length;
      const pending = state.learners.filter((l) => l.status === 'pending').length;
      const approved = state.learners.filter((l) => l.status === 'approved').length;
      const certified = state.learners.filter((l) => l.certificateApproved).length;

      document.getElementById('statTotalLearners').textContent = String(total);
      document.getElementById('statPendingLearners').textContent = String(pending);
      document.getElementById('statApprovedLearners').textContent = String(approved);
      document.getElementById('statCertifiedLearners').textContent = String(certified);

      document.getElementById('signatoryNameInput').value = state.signatoryName;
      document.getElementById('signatoryTitleInput').value = state.signatoryTitle;

      const q = (document.getElementById('adminSearchInput')?.value || '').trim().toLowerCase();
      const tbody = document.getElementById('adminRosterBody');
      if (!tbody) return;

      const filtered = state.learners.filter((l) => {
        const statusOk =
          rosterFilter === 'all' ||
          (rosterFilter === 'certified' ? l.certificateApproved : l.status === rosterFilter);
        const text = `${l.name} ${l.email} ${l.role} ${l.school} ${l.district} ${l.status} ${l.certificateId || ''}`.toLowerCase();
        const searchOk = !q || text.includes(q);
        return statusOk && searchOk;
      });

      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="5" class="text-center text-slate-600 py-6">No learner registrations match the current filter.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered
        .map((l) => {
          const unitLines = UNIT_ORDER.map((uKey) => {
            const uDef = UNITS[uKey];
            const uSt = l.units?.[uKey] || makeDefaultUnitState('A');
            const pct = Math.round((uSt.completed.length / uDef.sections.length) * 100);
            const mc = computeQuizMcScore(uDef, uSt);
            return `<span><strong>${uKey}:</strong> ${pct}% (Q:${mc}/10)</span>`;
          }).join(' &bull; ');

          const statusPill = l.status === 'approved'
            ? '<span class="inline-block rounded-full bg-emerald-100 text-emerald-900 px-2.5 py-0.5 text-xs font-extrabold">Approved</span>'
            : l.status === 'rejected'
              ? '<span class="inline-block rounded-full bg-rose-100 text-rose-900 px-2.5 py-0.5 text-xs font-extrabold">Rejected</span>'
              : '<span class="inline-block rounded-full bg-amber-100 text-amber-950 px-2.5 py-0.5 text-xs font-extrabold">Pending</span>';

          const certBadge = l.certificateApproved
            ? `<div class="mt-1 inline-block rounded-full bg-teal-100 text-teal-950 border border-teal-300 px-2.5 py-0.5 text-[11px] font-extrabold">Cert Issued (${escapeHtml(l.certificateId)})</div>`
            : `<div class="mt-1 text-[11px] text-slate-500 font-semibold">Certificate: Not Issued</div>`;

          return `
            <tr>
              <td>
                <div class="font-bold text-slate-900">${escapeHtml(l.name)}</div>
                <div class="text-xs text-slate-600">${escapeHtml(l.email)}</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Registered: ${new Date(l.registeredAt).toLocaleDateString()}</div>
              </td>
              <td>
                <div class="font-semibold text-slate-900">${escapeHtml(l.role)}</div>
                <div class="text-xs text-slate-700">${escapeHtml(l.school)}</div>
                <div class="text-xs text-slate-500">${escapeHtml(l.district)}</div>
              </td>
              <td>
                ${statusPill}
                ${certBadge}
              </td>
              <td class="text-xs leading-relaxed">${unitLines}</td>
              <td>
                <div class="flex flex-wrap gap-1.5">
                  <button type="button" data-admin-act="approve" data-email="${escapeHtml(l.email)}" class="rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-2.5 py-1 text-xs cursor-pointer">Approve</button>
                  <button type="button" data-admin-act="reject" data-email="${escapeHtml(l.email)}" class="rounded-lg bg-rose-600 hover:bg-rose-700 text-white font-bold px-2.5 py-1 text-xs cursor-pointer">Reject</button>
                  ${
                    l.certificateApproved
                      ? `<button type="button" data-admin-act="revoke_cert" data-email="${escapeHtml(l.email)}" class="rounded-lg bg-amber-200 hover:bg-amber-300 text-amber-950 font-bold px-2.5 py-1 text-xs cursor-pointer">Revoke Cert</button>`
                      : `<button type="button" data-admin-act="issue_cert" data-email="${escapeHtml(l.email)}" class="rounded-lg bg-teal-600 hover:bg-teal-700 text-white font-bold px-2.5 py-1 text-xs cursor-pointer">Approve &amp; Issue Cert</button>`
                  }
                  <button type="button" data-admin-act="view_cert" data-email="${escapeHtml(l.email)}" class="rounded-lg bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-2.5 py-1 text-xs cursor-pointer">View Cert</button>
                  <button type="button" data-admin-act="delete" data-email="${escapeHtml(l.email)}" class="rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-900 font-semibold px-2.5 py-1 text-xs cursor-pointer">Remove</button>
                </div>
              </td>
            </tr>
          `;
        })
        .join('');

      tbody.querySelectorAll('[data-admin-act]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const act = btn.getAttribute('data-admin-act');
          const email = btn.getAttribute('data-email');
          const target = state.learners.find((x) => x.email === email);
          if (!target) return;

          if (act === 'approve') {
            target.status = 'approved';
            target.reviewedAt = new Date().toISOString();
            showBanner(`Approved learner ${target.name} (${target.email}).`, 'success');
          } else if (act === 'reject') {
            target.status = 'rejected';
            target.certificateApproved = false;
            target.reviewedAt = new Date().toISOString();
            showBanner(`Marked ${target.name} as Rejected.`, 'warn');
          } else if (act === 'issue_cert') {
            target.status = 'approved';
            target.reviewedAt = target.reviewedAt || new Date().toISOString();
            target.certificateApproved = true;
            if (!target.certificateId) target.certificateId = generateCertCode();
            target.certificateIssuedAt = new Date().toISOString();
            showBanner(`Issued Admin-Approved Certificate (${target.certificateId}) to ${target.name}.`, 'success');
          } else if (act === 'revoke_cert') {
            target.certificateApproved = false;
            showBanner(`Revoked certificate for ${target.name}.`, 'warn');
          } else if (act === 'view_cert') {
            state.currentUserEmail = target.email;
            saveState();
            setActiveView('certificate');
            return;
          } else if (act === 'delete') {
            state.learners = state.learners.filter((x) => x.email !== email);
            if (state.currentUserEmail === email) state.currentUserEmail = '';
            showBanner(`Removed learner ${target.name} from roster.`, 'info');
          }

          saveState();
          renderAdminDashboard();
        });
      });
    }

    function openMobileDrawer() {
      document.getElementById('sidebarDrawer')?.classList.remove('hidden');
      document.getElementById('mobileDrawerBackdrop')?.classList.remove('hidden');
      document.getElementById('mobileMenuBtn')?.setAttribute('aria-expanded', 'true');
    }

    function closeMobileDrawer() {
      document.getElementById('sidebarDrawer')?.classList.add('hidden');
      document.getElementById('mobileDrawerBackdrop')?.classList.add('hidden');
      document.getElementById('mobileMenuBtn')?.setAttribute('aria-expanded', 'false');
    }

    function tutorFeedbackHtml(uDef, uState, secCode) {
      const t = uState.tutor;
      const sum = (t.quiz || 0) + (t.assign || 0) + (t.journal || 0) + (t.part || 0);
      return `
        <h2 class="text-xl sm:text-2xl font-extrabold text-[#082947] pb-2.5 border-b-2 border-slate-200 mb-4">${secCode}. Tutor Feedback &amp; Grading Calculator (${uDef.shortLabel})</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-5 gap-3 mb-4">
          <div class="sm:col-span-2 md:col-span-1">
            <label for="tutorLearner" class="block text-xs font-bold text-slate-600 mb-1">Learner Name</label>
            <input type="text" id="tutorLearner" value="${escapeHtml(t.name || '')}" placeholder="Full name" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900" />
          </div>
          <div>
            <label for="scoreQuiz" class="block text-xs font-bold text-slate-600 mb-1">Quiz (/20)</label>
            <input type="number" id="scoreQuiz" min="0" max="20" value="${t.quiz || 0}" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900" />
          </div>
          <div>
            <label for="scoreAssign" class="block text-xs font-bold text-slate-600 mb-1">Assignment (/35)</label>
            <input type="number" id="scoreAssign" min="0" max="35" value="${t.assign || 0}" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900" />
          </div>
          <div>
            <label for="scoreJournal" class="block text-xs font-bold text-slate-600 mb-1">Journal (/15)</label>
            <input type="number" id="scoreJournal" min="0" max="15" value="${t.journal || 0}" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900" />
          </div>
          <div>
            <label for="scorePart" class="block text-xs font-bold text-slate-600 mb-1">Participation (/30)</label>
            <input type="number" id="scorePart" min="0" max="30" value="${t.part || 0}" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900" />
          </div>
        </div>
        <div class="mb-4 rounded-xl bg-[#eef3f9] border border-[#bdd0e4] px-4 py-3 text-sm font-extrabold text-[#082947]">
          Total Score: <span id="totalScoreDisplay">${sum} / 100</span>
        </div>
        <label for="tutorNotes" class="block text-xs font-bold text-slate-600 mb-1">Strengths, Areas for Growth &amp; Action Feedback</label>
        <textarea id="tutorNotes" placeholder="Enter strengths, areas for growth, and next steps..." class="w-full min-h-[120px] rounded-xl border border-slate-300 p-3 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]">${escapeHtml(t.notes || '')}</textarea>
        <div class="mt-3 flex flex-wrap items-center gap-3">
          <button type="button" id="copyFeedbackBtn" class="rounded-xl bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-4 py-2 text-sm transition cursor-pointer">
            Copy Tutor Feedback
          </button>
          <span id="copyStatus" class="text-xs font-bold text-emerald-700"></span>
        </div>
      `;
    }

    function renderActiveUnitSections() {
      const uDef = currentUnitDef();
      const uState = currentUnitState();
      const host = document.getElementById('sectionsHost');
      if (!host) return;

      document.title = `${uDef.title} — ${uDef.course}`;
      document.getElementById('unitMetaBadge').textContent = `${uDef.shortLabel} • ${uDef.duration} • Total Marks: ${uDef.marks}`;
      document.getElementById('headerUnitTitle').textContent = uDef.title;
      document.getElementById('sidebarUnitLabel').textContent = `${uDef.shortLabel} Sections (A–Z)`;

      document.querySelectorAll('.unit-switch-btn').forEach((btn) => {
        const isSel = btn.getAttribute('data-switch-unit') === state.activeUnit;
        btn.className =
          'unit-switch-btn rounded-lg px-3 py-1.5 text-xs font-bold transition cursor-pointer ' +
          (isSel ? 'bg-white text-[#07233e] shadow-sm' : 'text-white hover:bg-white/15');
      });

      const coverHtml = `
        <section class="module-sec" data-sec="A" data-title="A. Module Cover Page">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">A. Module Cover Page</h2>
          <div class="overflow-x-auto rounded-xl border border-slate-300">
            <table class="lms-table !my-0">
              <thead><tr><th class="w-1/3">Field</th><th>Details</th></tr></thead>
              <tbody>
                <tr><td><strong>Course title</strong></td><td>${uDef.course}</td></tr>
                <tr><td><strong>Unit title</strong></td><td>${uDef.title.replace(/^Unit [A-Za-z]+:\s*/, '')}</td></tr>
                <tr><td><strong>Unit</strong></td><td>${uDef.shortLabel} (1 of 4 Units in Program)</td></tr>
                <tr><td><strong>Duration</strong></td><td>${uDef.duration}</td></tr>
                <tr><td><strong>Total marks</strong></td><td>${uDef.marks} marks (Quiz: 20 | Written Assignment: 35 | Reflection Journal: 15 | Participation: 30)</td></tr>
                <tr><td><strong>Delivery mode</strong></td><td>${uDef.mode}</td></tr>
                <tr><td><strong>Platform</strong></td><td>${uDef.platform}</td></tr>
                <tr><td><strong>Prerequisite</strong></td><td>${uDef.prerequisite}</td></tr>
                <tr><td><strong>Target learners</strong></td><td>${uDef.targetLearners}</td></tr>
              </tbody>
            </table>
          </div>
        </section>
      `;

      const overviewHtml = `
        <section class="module-sec" data-sec="B" data-title="B. Unit Overview">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">B. Unit Overview</h2>
          ${uDef.overviewParagraphs.map((p) => `<p class="mb-3.5">${p}</p>`).join('')}
        </section>
      `;

      const outcomesHtml = `
        <section class="module-sec" data-sec="C" data-title="C. Unit Learning Outcomes">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">C. Unit Learning Outcomes</h2>
          <p class="mb-3 font-semibold text-slate-800">By the end of ${uDef.shortLabel}, learners will be able to:</p>
          <ol class="list-decimal pl-6 space-y-2">
            ${uDef.outcomes.map((o) => `<li>${o}</li>`).join('')}
          </ol>
        </section>
      `;

      const structureHtml = `
        <section class="module-sec" data-sec="D" data-title="D. Unit Structure">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">D. Unit Structure (Sections A–Z)</h2>
          <div class="overflow-x-auto rounded-xl border border-slate-300">
            <table class="lms-table !my-0">
              <thead><tr><th class="w-32">Section</th><th>Content</th></tr></thead>
              <tbody>
                ${uDef.sections.map(([c, l]) => `<tr><td><strong>Section ${c}</strong></td><td>${l}</td></tr>`).join('')}
              </tbody>
            </table>
          </div>
        </section>
      `;

      const librarySecCode = state.activeUnit === 'U4' ? 'Z' : 'W';
      const resourcesHtml = `
        <section class="module-sec" data-sec="E" data-title="E. Required Online Resources">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">E. Required Online Resources</h2>
          <ul class="list-disc pl-6 space-y-2.5 mb-5">
            ${uDef.links
              .map(([title, url]) => `<li><strong>${title}:</strong> <a href="${url}" target="_blank" rel="noopener noreferrer" class="text-[#0b3c6d] font-medium underline break-all">${url}</a></li>`)
              .join('')}
          </ul>
          <div class="rounded-xl bg-[#eef3f9] border border-[#bdd0e4] p-4 flex flex-wrap items-center justify-between gap-3">
            <span class="text-sm text-[#082947] font-semibold">Filter Videos, Audio &amp; Podcasts, Books, and Articles in Section ${librarySecCode}:</span>
            <button type="button" data-jump-sec="${librarySecCode}" class="rounded-lg bg-[#0b3c6d] hover:bg-[#07233e] text-white font-bold px-4 py-2 text-xs sm:text-sm transition cursor-pointer">
              Open Section ${librarySecCode} Library
            </button>
          </div>
        </section>
      `;

      const middleLessonSecs = Object.entries(uDef.lessonsHtml)
        .map(([code, html]) => `<section class="module-sec" data-sec="${code}" data-title="${code}. Lesson">${html}</section>`)
        .join('');

      const quizSecCode = state.activeUnit === 'U4' ? 'U' : 'R';
      const assignmentSecCode = state.activeUnit === 'U4' ? 'V' : 'S';
      const journalSecCode = state.activeUnit === 'U4' ? 'W' : 'T';
      const rubricSecCode = state.activeUnit === 'U4' ? 'X' : 'U';
      const aiSecCode = state.activeUnit === 'U4' ? 'Y' : 'V';

      const quizHtml = `
        <section class="module-sec" data-sec="${quizSecCode}" data-title="Unit Quiz (20 Marks)">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">${quizSecCode}. Unit Quiz (20 Marks)</h2>
          <p class="mb-4 text-slate-700">Part A has 10 multiple-choice items (1 mark each = 10 marks) with automatic scoring; Part B has 5 short-answer questions (2 marks each = 10 marks).</p>
          <div id="quizContainer" class="space-y-3.5">
            ${uDef.quiz
              .map(
                (item, idx) => `
                  <div class="rounded-xl bg-slate-50 border border-slate-300 p-4">
                    <p class="font-bold text-slate-900 mb-2.5">${item.q}</p>
                    <div class="space-y-2">
                      ${item.opts
                        .map(
                          (opt, oIdx) => `
                            <label class="flex items-start gap-2.5 text-slate-900 cursor-pointer">
                              <input type="radio" name="q_${idx}" value="${oIdx}" class="mt-1.5 accent-[#0b3c6d]" ${uState.quizAnswers[idx] === oIdx ? 'checked' : ''} />
                              <span><strong>${String.fromCharCode(65 + oIdx)})</strong> ${opt}</span>
                            </label>
                          `
                        )
                        .join('')}
                    </div>
                  </div>
                `
              )
              .join('')}
          </div>
          <div class="mt-4 flex flex-wrap items-center gap-3">
            <button type="button" id="gradeQuizBtn" class="rounded-xl bg-[#0d9488] hover:bg-[#0f766e] text-white font-bold px-4 py-2.5 text-sm transition cursor-pointer">
              Check Multiple-Choice Score
            </button>
            <button type="button" id="toggleAnswerKeyBtn" class="rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-900 font-semibold px-4 py-2.5 text-sm transition cursor-pointer">
              Show / Hide Answer Key
            </button>
          </div>
          <div id="quizResult" class="mt-3"></div>
          <div id="quizAnswerKey" class="hidden mt-3 rounded-xl bg-[#eef3f9] border border-[#bdd0e4] p-4 text-sm text-[#082947] font-medium">
            ${uDef.answerKeyText}
          </div>
          <h3 class="text-lg font-bold text-[#0b3c6d] mt-6 mb-2">Part B: Short-Answer Questions (10 Marks)</h3>
          <ol start="11" class="list-decimal pl-6 space-y-2">
            ${uDef.shortAnswers.map((sa) => `<li>${sa}</li>`).join('')}
          </ol>
        </section>
      `;

      const assignmentHtml = `
        <section class="module-sec" data-sec="${assignmentSecCode}" data-title="Written Assignment (35 Marks)">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">${assignmentSecCode}. Written Assignment (35 Marks)</h2>
          <p class="mb-3">${uDef.assignmentPrompt}</p>
          <label for="assignmentDraft" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Assignment Draft (Auto-Saved &amp; Synced)</label>
          <textarea id="assignmentDraft" placeholder="Draft your written assignment here..." class="w-full min-h-[190px] rounded-xl border border-slate-300 p-3.5 text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]"></textarea>
          <div id="assignmentWords" class="text-xs text-slate-600 mt-1.5 font-semibold">0 words (target: ${uDef.assignmentTarget})</div>
        </section>
      `;

      const journalHtml = `
        <section class="module-sec" data-sec="${journalSecCode}" data-title="Reflection Journal (15 Marks)">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">${journalSecCode}. Reflection Journal (15 Marks)</h2>
          <p class="mb-3">${uDef.journalPrompt}</p>
          <label for="journalDraft" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Reflection Journal Draft (Auto-Saved &amp; Synced)</label>
          <textarea id="journalDraft" placeholder="Write your reflection journal here..." class="w-full min-h-[160px] rounded-xl border border-slate-300 p-3.5 text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]"></textarea>
          <div id="journalWords" class="text-xs text-slate-600 mt-1.5 font-semibold">0 words (target: ${uDef.journalTarget})</div>
        </section>
      `;

      const rubricHtml = `
        <section class="module-sec" data-sec="${rubricSecCode}" data-title="Assessment Rubrics">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">${rubricSecCode}. Assessment Rubrics (100 Marks Total)</h2>
          <p class="mb-3">Quiz: <strong>20 marks</strong> &bull; Written Assignment: <strong>35 marks</strong> &bull; Reflection Journal: <strong>15 marks</strong> &bull; Participation: <strong>30 marks</strong> = <strong>100 marks</strong>.</p>
          <div class="overflow-x-auto rounded-xl border border-slate-300">
            <table class="lms-table !my-0">
              <thead><tr><th>Criterion</th><th>Exemplary (85–100%)</th><th>Proficient (70–84%)</th><th>Developing (50–69%)</th><th>Needs Support (&lt;50%)</th></tr></thead>
              <tbody>
                ${uDef.rubricCriteria
                  .map(([crit, ex, pr, dev, ns]) => `<tr><td><strong>${crit}</strong></td><td>${ex}</td><td>${pr}</td><td>${dev}</td><td>${ns}</td></tr>`)
                  .join('')}
              </tbody>
            </table>
          </div>
        </section>
      `;

      const aiHtml = `
        <section class="module-sec" data-sec="${aiSecCode}" data-title="AI-Assisting Tools">
          <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">${aiSecCode}. AI-Assisting Tools</h2>
          <p class="mb-3">${uDef.aiGuidance}</p>
        </section>
      `;

      const mediaLibraryBlockHtml = `
        <div class="rounded-xl bg-slate-50 border border-slate-300 p-4 mb-4 space-y-3">
          <div class="flex flex-wrap items-center gap-2" role="group" aria-label="Filter media library by category">
            ${['All', 'Videos', 'Audio & Podcasts', 'Books', 'Articles']
              .map((cat) => {
                const isSel = activeMediaCategory === cat;
                return `<button type="button" data-media-cat="${cat}" class="media-filter-btn rounded-lg font-bold px-3 py-1.5 text-xs sm:text-sm transition cursor-pointer ${isSel ? 'bg-[#0b3c6d] text-white' : 'bg-slate-200 hover:bg-slate-300 text-slate-900'}">${cat}</button>`;
              })
              .join('')}
          </div>
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <label for="mediaSearchInput" class="sr-only">Filter media and reading library</label>
            <input type="search" id="mediaSearchInput" placeholder="Filter videos, podcasts, books, or articles..." class="w-full sm:flex-1 rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-900 placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-[#0b3c6d]" />
            <span id="mediaCountLabel" class="text-xs font-bold text-slate-600 shrink-0"></span>
          </div>
        </div>
        <div id="mediaLibraryList" class="space-y-3 mb-6"></div>
      `;

      const glossaryBlockHtml = `
        <h3 class="text-lg font-bold text-[#0b3c6d] mt-6 mb-2">Glossary</h3>
        <dl class="divide-y divide-slate-200 mb-5">
          ${uDef.glossary
            .map(([term, def]) => `<div class="py-2.5"><dt class="font-bold text-[#082947]">${term}</dt><dd class="text-slate-800 mt-0.5">${def}</dd></div>`)
            .join('')}
        </dl>
      `;

      const referencesBlockHtml = `
        <h3 class="text-lg font-bold text-[#0b3c6d] mt-5 mb-2">References and Further Reading</h3>
        <ul class="list-disc pl-6 space-y-1.5">
          ${uDef.references.map((r) => `<li>${r}</li>`).join('')}
        </ul>
      `;

      let tailSectionsHtml = '';
      if (state.activeUnit === 'U4') {
        tailSectionsHtml = `
          <section class="module-sec" data-sec="P" data-title="P. Online Activities"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">P. Online Activities</h2>${uDef.activitiesHtml}</section>
          <section class="module-sec" data-sec="Q" data-title="Q. Discussion Questions"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">Q. Discussion Questions</h2>${uDef.discussionsHtml}</section>
          <section class="module-sec" data-sec="R" data-title="R. Case Studies"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">R. Case Studies</h2>${uDef.casesHtml}</section>
          <section class="module-sec" data-sec="S" data-title="S. Group Activity"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">S. Group Activity</h2>${uDef.groupHtml}</section>
          <section class="module-sec" data-sec="T" data-title="T. Role-Play Activity"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">T. Role-Play Activity</h2>${uDef.roleplayHtml}</section>
          ${quizHtml}
          ${assignmentHtml}
          ${journalHtml}
          ${rubricHtml}
          ${aiHtml}
          <section class="module-sec" data-sec="Z" data-title="Z. External Links, Glossary, and References">
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">Z. External Links, Glossary, and References</h2>
            ${mediaLibraryBlockHtml}
            ${glossaryBlockHtml}
            ${referencesBlockHtml}
            <div class="mt-8 pt-6 border-t-2 border-slate-200">
              ${tutorFeedbackHtml(uDef, uState, 'Z')}
            </div>
          </section>
        `;
      } else {
        tailSectionsHtml = `
          <section class="module-sec" data-sec="M" data-title="M. Online Activities"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">M. Online Activities</h2>${uDef.activitiesHtml}</section>
          <section class="module-sec" data-sec="N" data-title="N. Discussion Questions"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">N. Discussion Questions</h2>${uDef.discussionsHtml}</section>
          <section class="module-sec" data-sec="O" data-title="O. Case Studies"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">O. Case Studies</h2>${uDef.casesHtml}</section>
          <section class="module-sec" data-sec="P" data-title="P. Group Activity"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">P. Group Activity</h2>${uDef.groupHtml}</section>
          <section class="module-sec" data-sec="Q" data-title="Q. Role-Play Activity"><h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">Q. Role-Play Activity</h2>${uDef.roleplayHtml}</section>
          ${quizHtml}
          ${assignmentHtml}
          ${journalHtml}
          ${rubricHtml}
          ${aiHtml}
          <section class="module-sec" data-sec="W" data-title="W. External Links and Resources">
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">W. External Links and Resources</h2>
            ${mediaLibraryBlockHtml}
          </section>
          <section class="module-sec" data-sec="X" data-title="X. Tutor Feedback Template">${tutorFeedbackHtml(uDef, uState, 'X')}</section>
          <section class="module-sec" data-sec="Y" data-title="Y. Glossary">
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">Y. Glossary</h2>
            <dl class="divide-y divide-slate-200">${uDef.glossary.map(([t, d]) => `<div class="py-2.5"><dt class="font-bold text-[#082947]">${t}</dt><dd class="text-slate-800 mt-0.5">${d}</dd></div>`).join('')}</dl>
          </section>
          <section class="module-sec" data-sec="Z" data-title="Z. References and Further Reading">
            <h2 class="text-2xl font-extrabold text-[#082947] pb-3 border-b-2 border-slate-200 mb-4">Z. References and Further Reading</h2>
            ${referencesBlockHtml}
          </section>
        `;
      }

      host.innerHTML = coverHtml + overviewHtml + outcomesHtml + structureHtml + resourcesHtml + middleLessonSecs + tailSectionsHtml;

      bindQuizEvents(uDef, uState);
      bindDraftEvents(uState);
      bindMediaEvents();
      bindTutorEvents(uDef, uState);
      host.querySelectorAll('[data-jump-sec]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const code = btn.getAttribute('data-jump-sec');
          if (code) selectSection(code);
        });
      });

      selectSection(uState.activeSec);
    }

    function bindQuizEvents(uDef, uState) {
      document.querySelectorAll('#quizContainer input[type="radio"]').forEach((radio) => {
        radio.addEventListener('change', (e) => {
          const qIdx = Number(e.target.name.split('_')[1]);
          uState.quizAnswers[qIdx] = Number(e.target.value);
          saveState();
        });
      });

      document.getElementById('gradeQuizBtn')?.addEventListener('click', () => {
        let mcScore = 0;
        let answered = 0;
        uDef.quiz.forEach((item, idx) => {
          if (typeof uState.quizAnswers[idx] === 'number') answered++;
          if (uState.quizAnswers[idx] === item.ans) mcScore++;
        });
        const resEl = document.getElementById('quizResult');
        if (resEl) {
          resEl.innerHTML = `<div class="rounded-xl bg-emerald-50 border border-emerald-300 text-emerald-950 px-4 py-3 text-sm font-bold">Part A Multiple-Choice Score: ${mcScore} / 10 (${answered}/10 answered). Add up to 10 marks from Part B short-answer items for a 20-mark quiz score.</div>`;
        }
        const qInput = document.getElementById('scoreQuiz');
        if (qInput && Number(qInput.value) === 0 && mcScore > 0) {
          qInput.value = mcScore;
          uState.tutor.quiz = mcScore;
          const totEl = document.getElementById('totalScoreDisplay');
          if (totEl) {
            const sum = uState.tutor.quiz + uState.tutor.assign + uState.tutor.journal + uState.tutor.part;
            totEl.textContent = `${sum} / 100`;
          }
          saveState();
        }
      });

      document.getElementById('toggleAnswerKeyBtn')?.addEventListener('click', () => {
        document.getElementById('quizAnswerKey')?.classList.toggle('hidden');
      });
    }

    function bindDraftEvents(uState) {
      const assignBox = document.getElementById('assignmentDraft');
      const journalBox = document.getElementById('journalDraft');
      const uDef = currentUnitDef();

      const refreshWords = () => {
        const aEl = document.getElementById('assignmentWords');
        const jEl = document.getElementById('journalWords');
        if (aEl) aEl.textContent = `${countWords(uState.assignment)} words (target: ${uDef.assignmentTarget})`;
        if (jEl) jEl.textContent = `${countWords(uState.journal)} words (target: ${uDef.journalTarget})`;
      };

      if (assignBox) {
        assignBox.value = uState.assignment || '';
        assignBox.addEventListener('input', () => {
          uState.assignment = assignBox.value;
          refreshWords();
          saveState();
        });
      }

      if (journalBox) {
        journalBox.value = uState.journal || '';
        journalBox.addEventListener('input', () => {
          uState.journal = journalBox.value;
          refreshWords();
          saveState();
        });
      }

      refreshWords();
    }

    function renderMediaLibrary() {
      const listEl = document.getElementById('mediaLibraryList');
      const countEl = document.getElementById('mediaCountLabel');
      const query = (document.getElementById('mediaSearchInput')?.value || '').trim().toLowerCase();

      const badgeStyles = {
        Videos: 'bg-rose-100 text-rose-900',
        'Audio & Podcasts': 'bg-amber-100 text-amber-900',
        Books: 'bg-indigo-100 text-indigo-900',
        Articles: 'bg-teal-100 text-teal-900'
      };

      const filtered = MEDIA_LIBRARY.filter((item) => {
        const catMatch = activeMediaCategory === 'All' || item.category === activeMediaCategory;
        const text = `${item.title} ${item.source} ${item.category} ${item.unitTag} ${item.summary}`.toLowerCase();
        const qMatch = !query || text.includes(query);
        return catMatch && qMatch;
      });

      if (countEl) countEl.textContent = `${filtered.length} of ${MEDIA_LIBRARY.length} links`;
      if (!listEl) return;

      if (filtered.length === 0) {
        listEl.innerHTML = `<div class="rounded-xl border border-slate-300 bg-slate-50 p-4 text-sm text-slate-600">No resources match the selected category or search term.</div>`;
        return;
      }

      listEl.innerHTML = filtered
        .map((item) => {
          const badgeCls = badgeStyles[item.category] || 'bg-slate-200 text-slate-900';
          return `
            <article class="rounded-xl border border-slate-300 bg-white p-4 hover:border-[#0b3c6d] transition">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-1.5">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="inline-block rounded-full px-2.5 py-0.5 text-xs font-bold ${badgeCls}">${item.category}</span>
                  <span class="inline-block rounded-full bg-[#eef3f9] text-[#082947] px-2.5 py-0.5 text-xs font-bold">${item.unitTag}</span>
                </div>
                <span class="text-xs font-bold text-slate-600">${item.source}</span>
              </div>
              <h4 class="font-bold text-base text-[#082947]">
                <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="text-[#0b3c6d] hover:underline">${item.title}</a>
              </h4>
              <p class="text-sm text-slate-800 mt-1">${item.summary}</p>
              <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="inline-block mt-2 text-xs font-bold text-[#0d9488] hover:underline break-all">
                Open Resource &rarr;
              </a>
            </article>
          `;
        })
        .join('');
    }

    function bindMediaEvents() {
      document.querySelectorAll('.media-filter-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          activeMediaCategory = btn.getAttribute('data-media-cat') || 'All';
          document.querySelectorAll('.media-filter-btn').forEach((b) => {
            const sel = b === btn;
            b.className =
              'media-filter-btn rounded-lg font-bold px-3 py-1.5 text-xs sm:text-sm transition cursor-pointer ' +
              (sel ? 'bg-[#0b3c6d] text-white' : 'bg-slate-200 hover:bg-slate-300 text-slate-900');
          });
          renderMediaLibrary();
        });
      });
      document.getElementById('mediaSearchInput')?.addEventListener('input', renderMediaLibrary);
      renderMediaLibrary();
    }

    function bindTutorEvents(uDef, uState) {
      const nameEl = document.getElementById('tutorLearner');
      const qEl = document.getElementById('scoreQuiz');
      const aEl = document.getElementById('scoreAssign');
      const jEl = document.getElementById('scoreJournal');
      const pEl = document.getElementById('scorePart');
      const nEl = document.getElementById('tutorNotes');
      if (!qEl || !aEl || !jEl || !pEl) return;

      const recalc = () => {
        const quiz = clampNum(qEl.value, 0, 20);
        const assign = clampNum(aEl.value, 0, 35);
        const journal = clampNum(jEl.value, 0, 15);
        const part = clampNum(pEl.value, 0, 30);
        qEl.value = quiz;
        aEl.value = assign;
        jEl.value = journal;
        pEl.value = part;

        const sum = quiz + assign + journal + part;
        const totEl = document.getElementById('totalScoreDisplay');
        if (totEl) totEl.textContent = `${sum} / 100`;

        uState.tutor = {
          name: nameEl ? nameEl.value : '',
          quiz,
          assign,
          journal,
          part,
          notes: nEl ? nEl.value : ''
        };
        saveState();
      };

      [nameEl, qEl, aEl, jEl, pEl, nEl].forEach((el) => el?.addEventListener('input', recalc));

      document.getElementById('copyFeedbackBtn')?.addEventListener('click', () => {
        const t = uState.tutor;
        const sum = (t.quiz || 0) + (t.assign || 0) + (t.journal || 0) + (t.part || 0);
        const text = [
          `${uDef.course.toUpperCase()} — ${uDef.title.toUpperCase()} TUTOR FEEDBACK`,
          `Learner Name: ${t.name || '___________________________'}`,
          `Total Score: ${sum} / 100 (Quiz: ${t.quiz || 0}/20 | Assignment: ${t.assign || 0}/35 | Journal: ${t.journal || 0}/15 | Participation: ${t.part || 0}/30)`,
          '',
          'Strengths, Growth Areas & Action Feedback:',
          t.notes || ''
        ].join('\n');

        const statusEl = document.getElementById('copyStatus');
        const onCopied = () => {
          if (statusEl) statusEl.textContent = 'Copied!';
          showBanner(`Tutor feedback for ${uDef.shortLabel} copied to clipboard.`, 'success');
        };

        if (navigator.clipboard && typeof navigator.clipboard.writeText === 'function') {
          navigator.clipboard.writeText(text).then(onCopied).catch(() => fallbackCopy(text, onCopied));
        } else {
          fallbackCopy(text, onCopied);
        }
      });
    }

    function fallbackCopy(text, cb) {
      try {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.setAttribute('readonly', '');
        ta.style.position = 'fixed';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
        cb();
      } catch (_) {
        showBanner('Unable to copy automatically; please select and copy the text manually.', 'warn');
      }
    }

    function renderNav(filterText = '') {
      const uDef = currentUnitDef();
      const uState = currentUnitState();
      const q = filterText.trim().toLowerCase();
      const navList = document.getElementById('navList');
      const doneBadge = document.getElementById('sidebarDoneCount');
      if (doneBadge) doneBadge.textContent = `${uState.completed.length}/${uDef.sections.length} done`;
      if (!navList) return;
      navList.innerHTML = '';

      uDef.sections.forEach(([code, label]) => {
        const secEl = document.querySelector(`section.module-sec[data-sec="${code}"]`);
        const haystack = `${code}. ${label} ${secEl ? secEl.textContent : ''}`.toLowerCase();
        if (q && !haystack.includes(q)) return;

        const isActive = uState.activeSec === code && !q;
        const isDone = uState.completed.includes(code);
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className =
          'nav-btn w-full text-left rounded-xl px-3 py-2 text-xs sm:text-sm flex items-center justify-between gap-2 transition cursor-pointer ' +
          (isActive ? 'active' : 'text-slate-900 hover:bg-[#eef3f9]') +
          (isDone ? ' completed' : '');

        const markChar = isDone ? '✓' : '';
        btn.innerHTML = `
          <span class="truncate"><strong>${code}.</strong> ${label}</span>
          <span class="done-check w-5 h-5 rounded-full border border-slate-300 text-[11px] font-extrabold flex items-center justify-center shrink-0" aria-hidden="true">${markChar}</span>
        `;

        btn.addEventListener('click', () => {
          const searchEl = document.getElementById('searchInput');
          if (searchEl) searchEl.value = '';
          selectSection(code);
          closeMobileDrawer();
        });

        navList.appendChild(btn);
      });
    }

    function selectSection(code) {
      const uDef = currentUnitDef();
      const uState = currentUnitState();
      const found = uDef.sections.find(([c]) => c === code);
      if (!found) return;

      uState.activeSec = code;
      hideBanner();

      document.querySelectorAll('section.module-sec').forEach((sec) => {
        sec.classList.remove('active', 'search-match');
        if (sec.dataset.sec === code) sec.classList.add('active');
      });

      const crumbUnit = document.getElementById('crumbUnit');
      const crumbSec = document.getElementById('crumbSection');
      if (crumbUnit) crumbUnit.textContent = uDef.shortLabel;
      if (crumbSec) crumbSec.textContent = `${found[0]}. ${found[1]}`;

      const toggleBtn = document.getElementById('toggleCompleteBtn');
      if (toggleBtn) {
        toggleBtn.textContent = uState.completed.includes(code)
          ? 'Completed ✓ (Click to Unmark)'
          : 'Mark Section Complete';
      }

      const currentSearch = document.getElementById('searchInput')?.value || '';
      renderNav(currentSearch);
      saveState();
    }

    function renderProgress() {
      const uDef = currentUnitDef();
      const uState = currentUnitState();
      const map = activeUnitsMap();
      const unitDone = uState.completed.length;
      const unitTotal = uDef.sections.length;
      const unitPct = Math.round((unitDone / unitTotal) * 100);

      const allDone = UNIT_ORDER.reduce((sum, uKey) => sum + (map[uKey]?.completed.length || 0), 0);
      const allTotal = UNIT_ORDER.reduce((sum, uKey) => sum + UNITS[uKey].sections.length, 0);
      const allPct = Math.round((allDone / allTotal) * 100);

      document.getElementById('progressScopeLabel').textContent = `${uDef.shortLabel} Progress`;
      document.getElementById('progressText').textContent = `${unitDone} / ${unitTotal} (${unitPct}%)`;
      document.getElementById('progressFill').style.width = `${unitPct}%`;
      document.getElementById('overallProgressText').textContent = `Full Program (Units 1–4): ${allDone} / ${allTotal} (${allPct}%)`;
      const doneBadge = document.getElementById('sidebarDoneCount');
      if (doneBadge) doneBadge.textContent = `${unitDone}/${unitTotal} done`;
    }

    function switchUnit(unitKey) {
      if (!UNIT_ORDER.includes(unitKey)) return;
      state.activeUnit = unitKey;
      const searchEl = document.getElementById('searchInput');
      if (searchEl) searchEl.value = '';
      if (state.activeView !== 'course') {
        if (isLearnerApproved() || state.isAdminAuthenticated || state.readOnlyPreview) {
          setActiveView('course');
        } else {
          saveState();
          renderActiveUnitSections();
          showBanner(`Selected ${UNITS[unitKey].title}. Register/Sign in or click Preview Full Syllabus (Read-Only) to view.`, 'info');
          return;
        }
      } else {
        renderActiveUnitSections();
        renderNav('');
        renderProgress();
        saveState();
      }
      showBanner(`Switched to ${UNITS[unitKey].title}.`, 'info');
    }

    /**
     * Cross-tab live synchronization listener.
     */
    window.addEventListener('storage', (event) => {
      if (event.key !== STORAGE_KEY || !event.newValue) return;
      try {
        const incoming = JSON.parse(event.newValue);
        if (hydrateState(incoming)) {
          setActiveView(state.activeView);
          updateSyncPill('Synced across tabs');
        }
      } catch (_) {}
    });

    window.addEventListener('hashchange', () => {
      const prevUnit = state.activeUnit;
      applyHashRoute();
      if (state.activeView === 'course') {
        if (state.activeUnit !== prevUnit) renderActiveUnitSections();
        else selectSection(currentUnitState().activeSec);
      }
    });

    document.addEventListener('DOMContentLoaded', () => {
      loadState();
      setActiveView(state.activeView);

      document.querySelectorAll('.auth-tab-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          hideBanner();
          switchAuthTab(btn.getAttribute('data-auth-tab') || 'register');
        });
      });

      document.getElementById('openAuthGateBtn')?.addEventListener('click', () => {
        hideBanner();
        setActiveView('auth');
        switchAuthTab('register');
      });

      document.getElementById('bannerOpenAuthBtn')?.addEventListener('click', () => {
        hideBanner();
        setActiveView('auth');
        switchAuthTab('register');
      });

      document.getElementById('openCertificateBtn')?.addEventListener('click', () => {
        hideBanner();
        setActiveView('certificate');
      });

      document.getElementById('openAdminBtn')?.addEventListener('click', () => {
        hideBanner();
        if (state.isAdminAuthenticated) setActiveView('admin');
        else {
          setActiveView('auth');
          switchAuthTab('admin');
        }
      });

      document.getElementById('signOutBtn')?.addEventListener('click', () => {
        state.currentUserEmail = '';
        state.isAdminAuthenticated = false;
        state.readOnlyPreview = false;
        setActiveView('auth');
        switchAuthTab('login');
        showBanner('Signed out.', 'info');
      });

      const enterReadOnlyPreview = () => {
        state.readOnlyPreview = true;
        setActiveView('course');
        showBanner('Opened Full 4-Unit Syllabus in Read-Only Preview Mode.', 'info');
      };
      document.getElementById('previewReadOnlyBtn')?.addEventListener('click', enterReadOnlyPreview);
      document.getElementById('pendingPreviewCourseBtn')?.addEventListener('click', enterReadOnlyPreview);
      document.getElementById('pendingToAdminBtn')?.addEventListener('click', () => switchAuthTab('admin'));
      document.getElementById('pendingSignOutBtn')?.addEventListener('click', () => {
        state.currentUserEmail = '';
        state.readOnlyPreview = false;
        setActiveView('auth');
        switchAuthTab('login');
      });

      // Certificate View Controls
      const backToCourseFromCert = () => {
        hideBanner();
        setActiveView(isLearnerApproved() || state.isAdminAuthenticated || state.readOnlyPreview ? 'course' : 'auth');
      };
      document.getElementById('certBackToCourseBtn')?.addEventListener('click', backToCourseFromCert);
      document.getElementById('lockedCertBackBtn')?.addEventListener('click', backToCourseFromCert);

      const goAdminFromCert = () => {
        hideBanner();
        if (state.isAdminAuthenticated) setActiveView('admin');
        else {
          setActiveView('auth');
          switchAuthTab('admin');
        }
      };
      document.getElementById('certToAdminBtn')?.addEventListener('click', goAdminFromCert);
      document.getElementById('lockedCertAdminBtn')?.addEventListener('click', goAdminFromCert);

      document.getElementById('printCertificateBtn')?.addEventListener('click', () => {
        document.body.classList.add('printing-certificate');
        window.print();
        setTimeout(() => document.body.classList.remove('printing-certificate'), 400);
      });

      // Learner Registration Form
      document.getElementById('registerForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('regName').value.trim();
        const email = document.getElementById('regEmail').value.trim().toLowerCase();
        const role = document.getElementById('regRole').value;
        const school = document.getElementById('regSchool').value.trim();
        const district = document.getElementById('regDistrict').value.trim();
        const pin = document.getElementById('regPin').value.trim();

        if (!name || !email || !school || !/^[0-9]{4,8}$/.test(pin)) {
          showBanner('Please complete required fields and provide a 4–8 digit numeric PIN.', 'error');
          return;
        }

        const existing = state.learners.find((l) => l.email === email);
        if (existing) {
          showBanner('An account with this email already exists. Please use Learner Sign In.', 'warn');
          switchAuthTab('login');
          document.getElementById('loginEmail').value = email;
          return;
        }

        state.learners.push({
          id: `lrn_${Date.now().toString(36)}`,
          name,
          email,
          role,
          school,
          district,
          pin,
          status: 'pending',
          certificateApproved: false,
          certificateId: '',
          certificateIssuedAt: '',
          registeredAt: new Date().toISOString(),
          reviewedAt: '',
          units: makeDefaultUnitsMap()
        });

        state.currentUserEmail = email;
        state.readOnlyPreview = false;
        e.target.reset();
        setActiveView('auth');
        showBanner('Registration submitted! Status: Pending Administrator Approval.', 'success');
      });

      // Learner Login Form
      document.getElementById('loginForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const email = document.getElementById('loginEmail').value.trim().toLowerCase();
        const pin = document.getElementById('loginPin').value.trim();

        const learner = state.learners.find((l) => l.email === email && l.pin === pin);
        if (!learner) {
          showBanner('Invalid email address or PIN. Check your credentials or register first.', 'error');
          return;
        }

        state.currentUserEmail = learner.email;
        state.readOnlyPreview = false;
        e.target.reset();

        if (learner.status === 'approved') {
          setActiveView('course');
          showBanner(`Welcome back, ${learner.name}! Your account is approved.`, 'success');
        } else {
          setActiveView('auth');
          showBanner(
            learner.status === 'rejected'
              ? 'Your registration status is Rejected. Contact the course administrator.'
              : 'Signed in. Your registration is awaiting Administrator Approval.',
            'warn'
          );
        }
      });

      // Admin Login Form
      document.getElementById('adminLoginForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const entered = document.getElementById('adminPinInput').value.trim();
        if (entered !== state.adminPin) {
          showBanner('Incorrect Administrator PIN.', 'error');
          return;
        }
        state.isAdminAuthenticated = true;
        e.target.reset();
        setActiveView('admin');
        showBanner('Signed in to Administrator Approval & Certificate Portal.', 'success');
      });

      // Admin Portal Controls
      document.getElementById('approveAllPendingBtn')?.addEventListener('click', () => {
        let count = 0;
        const now = new Date().toISOString();
        state.learners.forEach((l) => {
          if (l.status === 'pending') {
            l.status = 'approved';
            l.reviewedAt = now;
            count++;
          }
        });
        saveState();
        renderAdminDashboard();
        showBanner(
          count > 0 ? `Approved ${count} pending learner registration(s).` : 'No pending registrations to approve.',
          count > 0 ? 'success' : 'info'
        );
      });

      document.getElementById('adminBackToCourseBtn')?.addEventListener('click', () => {
        hideBanner();
        setActiveView('course');
      });

      document.getElementById('adminLogoutBtn')?.addEventListener('click', () => {
        state.isAdminAuthenticated = false;
        setActiveView(isLearnerApproved() || state.readOnlyPreview ? 'course' : 'auth');
        showBanner('Exited Administrator mode.', 'info');
      });

      document.querySelectorAll('.roster-filter-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          rosterFilter = btn.getAttribute('data-roster-filter') || 'all';
          document.querySelectorAll('.roster-filter-btn').forEach((b) => {
            const sel = b === btn;
            b.className = sel
              ? 'roster-filter-btn rounded-lg bg-[#0b3c6d] text-white font-bold px-3 py-1.5 text-xs cursor-pointer'
              : 'roster-filter-btn rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-900 font-bold px-3 py-1.5 text-xs cursor-pointer';
          });
          renderAdminDashboard();
        });
      });

      document.getElementById('adminSearchInput')?.addEventListener('input', renderAdminDashboard);

      document.getElementById('signatoryForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const sName = document.getElementById('signatoryNameInput').value.trim();
        const sTitle = document.getElementById('signatoryTitleInput').value.trim();
        if (!sName || !sTitle) return;
        state.signatoryName = sName;
        state.signatoryTitle = sTitle;
        saveState();
        showBanner('Updated Authorized Certificate Signatory details.', 'success');
      });

      document.getElementById('changeAdminPinForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const nextPin = document.getElementById('newAdminPinInput').value.trim();
        if (nextPin.length < 4) {
          showBanner('Admin PIN must be at least 4 characters.', 'error');
          return;
        }
        state.adminPin = nextPin;
        saveState();
        e.target.reset();
        showBanner('Administrator PIN updated and synchronized.', 'success');
      });

      // Mobile Drawer & Unit Switcher
      document.getElementById('mobileMenuBtn')?.addEventListener('click', openMobileDrawer);
      document.getElementById('closeMobileDrawerBtn')?.addEventListener('click', closeMobileDrawer);
      document.getElementById('mobileDrawerBackdrop')?.addEventListener('click', closeMobileDrawer);

      document.querySelectorAll('.unit-switch-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const targetUnit = btn.getAttribute('data-switch-unit');
          if (targetUnit) switchUnit(targetUnit);
        });
      });

      // Course Navigation & Completion
      document.getElementById('toggleCompleteBtn')?.addEventListener('click', () => {
        const uDef = currentUnitDef();
        const uState = currentUnitState();
        const code = uState.activeSec;
        const idx = uState.completed.indexOf(code);
        if (idx >= 0) {
          uState.completed.splice(idx, 1);
          selectSection(code);
          showBanner(`Section ${code} in ${uDef.shortLabel} unmarked.`, 'info');
        } else {
          uState.completed.push(code);
          selectSection(code);
          showBanner(`Section ${code} in ${uDef.shortLabel} marked complete.`, 'success');
        }
      });

      document.getElementById('prevSecBtn')?.addEventListener('click', () => {
        const uDef = currentUnitDef();
        const uState = currentUnitState();
        const idx = uDef.sections.findIndex(([c]) => c === uState.activeSec);
        if (idx > 0) selectSection(uDef.sections[idx - 1][0]);
      });

      document.getElementById('nextSecBtn')?.addEventListener('click', () => {
        const uDef = currentUnitDef();
        const uState = currentUnitState();
        const idx = uDef.sections.findIndex(([c]) => c === uState.activeSec);
        if (idx < uDef.sections.length - 1) selectSection(uDef.sections[idx + 1][0]);
      });

      document.addEventListener('keydown', (e) => {
        if (state.activeView !== 'course') return;
        if (e.altKey && e.key === 'ArrowLeft') {
          e.preventDefault();
          document.getElementById('prevSecBtn')?.click();
        } else if (e.altKey && e.key === 'ArrowRight') {
          e.preventDefault();
          document.getElementById('nextSecBtn')?.click();
        }
      });

      document.getElementById('searchInput')?.addEventListener('input', (e) => {
        const q = e.target.value.trim().toLowerCase();
        renderNav(q);
        const uState = currentUnitState();
        if (!q) {
          selectSection(uState.activeSec);
          return;
        }
        let matches = 0;
        document.querySelectorAll('section.module-sec').forEach((sec) => {
          sec.classList.remove('active', 'search-match');
          if (sec.textContent.toLowerCase().includes(q)) {
            sec.classList.add('search-match');
            matches++;
          }
        });
        showBanner(
          matches > 0
            ? `Found ${matches} matching section(s) in ${currentUnitDef().shortLabel} for "${e.target.value.trim()}". Click any section in the sidebar to exit search.`
            : `No sections in ${currentUnitDef().shortLabel} matched "${e.target.value.trim()}".`,
          matches > 0 ? 'info' : 'warn'
        );
      });

      // JSON Export & Import
      const triggerJsonExport = () => {
        try {
          const payload = JSON.stringify(state, null, 2);
          const blob = new Blob([payload], { type: 'application/json' });
          const url = URL.createObjectURL(blob);
          const a = document.createElement('a');
          a.href = url;
          a.download = `instructional-leadership-full-lms-${new Date().toISOString().slice(0, 10)}.json`;
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
          URL.revokeObjectURL(url);
          showBanner('Exported full 4-unit JSON roster, progress & certificate backup.', 'success');
        } catch (_) {
          showBanner('Unable to export JSON backup in this browser context.', 'warn');
        }
      };

      const handleJsonImport = (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const imported = JSON.parse(String(reader.result || ''));
            if (hydrateState(imported)) {
              saveState();
              setActiveView(state.activeView);
              showBanner('Imported JSON backup and synchronized roster, progress & certificates.', 'success');
            } else {
              showBanner('Invalid backup file structure.', 'warn');
            }
          } catch (_) {
            showBanner('Could not parse backup JSON file.', 'warn');
          } finally {
            e.target.value = '';
          }
        };
        reader.readAsText(file);
      };

      document.getElementById('exportBackupBtn')?.addEventListener('click', triggerJsonExport);
      document.getElementById('adminExportJsonBtn')?.addEventListener('click', triggerJsonExport);
      document.getElementById('importBackupInput')?.addEventListener('change', handleJsonImport);
      document.getElementById('adminImportJsonInput')?.addEventListener('change', handleJsonImport);

      document.getElementById('printUnitBtn')?.addEventListener('click', () => {
        document.body.classList.remove('printing-certificate');
        window.print();
      });

      document.getElementById('resetProgressBtn')?.addEventListener('click', () => {
        const learner = getCurrentLearner();
        if (learner) learner.units = makeDefaultUnitsMap();
        else state.guestUnits = makeDefaultUnitsMap();
        activeMediaCategory = 'All';
        saveState();
        renderActiveUnitSections();
        renderNav('');
        renderProgress();
        showBanner('Reset Units 1–4 progress, quiz answers, drafts, and tutor scores for the current session.', 'info');
      });
    });
  </script>
</body>
</html>
