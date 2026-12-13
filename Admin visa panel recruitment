<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GRTL (RL-1965) | Global Visa Recruitment Admin Panel</title>
  <style>
    :root {
      --primary: #0b2545;
      --primary-light: #133c6e;
      --accent: #0f9d8a;
      --accent-dark: #0b7a6b;
      --gold: #d97706;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --ok-bg: #dcfce7;
      --ok-text: #166534;
      --warn-bg: #fef3c7;
      --warn-text: #92400e;
      --info-bg: #e0f2fe;
      --info-text: #075985;
      --bad-bg: #fee2e2;
      --bad-text: #991b1b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }

    /* Login Screen */
    .login-screen {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      background: linear-gradient(135deg, #071930 0%, #0b2545 55%, #0f5c5c 100%);
    }

    .login-card {
      background: #fff;
      width: 100%;
      max-width: 400px;
      border-radius: 18px;
      padding: 28px 24px;
      box-shadow: 0 24px 48px rgba(0, 0, 0, 0.28);
    }

    .login-logo {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;
    }

    .logo-box {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: var(--accent);
      color: #fff;
      font-weight: 800;
      font-size: 16px;
      display: grid;
      place-items: center;
      letter-spacing: 0.5px;
    }

    .login-logo h1 {
      font-size: 18px;
      color: var(--primary);
    }

    .login-logo p {
      font-size: 12px;
      color: var(--muted);
    }

    .login-hint {
      background: #f8fafc;
      border: 1px dashed var(--border);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 12px;
      color: var(--muted);
      margin-top: 14px;
    }

    /* App Layout */
    .app-wrap {
      display: none;
      min-height: 100vh;
    }

    .app-wrap.active {
      display: flex;
    }

    .sidebar {
      width: 255px;
      background: linear-gradient(180deg, var(--primary) 0%, #07182e 100%);
      color: #fff;
      padding: 20px 14px;
      display: flex;
      flex-direction: column;
      position: fixed;
      top: 0;
      left: 0;
      bottom: 0;
      z-index: 30;
      transition: transform 0.25s ease;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      padding: 4px 10px 18px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    }

    .brand h2 {
      font-size: 16px;
      font-weight: 800;
    }

    .brand p {
      font-size: 11px;
      color: #94a3b8;
    }

    .nav {
      margin-top: 16px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .nav-btn {
      background: transparent;
      border: none;
      color: #cbd5e1;
      padding: 11px 14px;
      border-radius: 10px;
      text-align: left;
      font-size: 14px;
      font-weight: 500;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 10px;
      transition: 0.15s;
    }

    .nav-btn:hover {
      background: rgba(255, 255, 255, 0.08);
      color: #fff;
    }

    .nav-btn.active {
      background: var(--accent);
      color: #fff;
      font-weight: 600;
    }

    .sidebar-footer {
      margin-top: auto;
      padding: 12px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.07);
      font-size: 12px;
      color: #cbd5e1;
    }

    .main {
      flex: 1;
      margin-left: 255px;
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .topbar {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 14px 22px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      position: sticky;
      top: 0;
      z-index: 20;
    }

    .topbar-left {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .menu-toggle {
      display: none;
      background: var(--bg);
      border: 1px solid var(--border);
      padding: 8px 11px;
      border-radius: 8px;
      font-size: 18px;
      cursor: pointer;
    }

    .page-title {
      font-size: 18px;
      font-weight: 700;
      color: var(--primary);
    }

    .topbar-right {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn {
      border: none;
      border-radius: 9px;
      padding: 9px 13px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: 0.15s;
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--accent-dark);
    }

    .btn-outline {
      background: #fff;
      color: var(--primary);
      border: 1px solid var(--border);
    }

    .btn-outline:hover {
      background: #f8fafc;
    }

    .btn-danger {
      background: #fee2e2;
      color: #991b1b;
    }

    .content {
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    /* Stats */
    .stats {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
    }

    .stat-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .stat-label {
      font-size: 11.5px;
      color: var(--muted);
      font-weight: 700;
      letter-spacing: 0.4px;
    }

    .stat-val {
      font-size: 25px;
      font-weight: 800;
      color: var(--primary);
    }

    .stat-sub {
      font-size: 12px;
      color: var(--accent-dark);
      font-weight: 500;
    }

    /* Cards & Tables */
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 18px;
    }

    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
    }

    .card-title {
      font-size: 16px;
      font-weight: 700;
      color: var(--primary);
    }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .input,
    .select {
      padding: 8px 11px;
      border: 1px solid var(--border);
      border-radius: 9px;
      font-size: 13px;
      background: #fff;
      color: var(--text);
      outline: none;
      width: 100%;
    }

    .filters .input,
    .filters .select {
      width: auto;
    }

    .input:focus,
    .select:focus {
      border-color: var(--accent);
    }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13.5px;
    }

    th,
    td {
      padding: 11px 12px;
      text-align: left;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }

    th {
      background: #f8fafc;
      color: var(--muted);
      font-size: 11.5px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    tr:hover td {
      background: #f8fafc;
    }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 11.5px;
      font-weight: 600;
    }

    .b-ok { background: var(--ok-bg); color: var(--ok-text); }
    .b-warn { background: var(--warn-bg); color: var(--warn-text); }
    .b-info { background: var(--info-bg); color: var(--info-text); }
    .b-bad { background: var(--bad-bg); color: var(--bad-text); }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }

    .box-item {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 15px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      background: #fcfcfd;
    }

    .row-between {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .muted {
      color: var(--muted);
      font-size: 12px;
    }

    /* Modal */
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      z-index: 50;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: #fff;
      border-radius: 16px;
      width: 100%;
      max-width: 520px;
      padding: 20px;
      max-height: 90vh;
      overflow-y: auto;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.22);
    }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin: 14px 0;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .form-group.full {
      grid-column: 1 / -1;
    }

    .form-group label {
      font-size: 12px;
      font-weight: 600;
      color: var(--primary);
    }

    .overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.45);
      z-index: 25;
    }

    .overlay.show {
      display: block;
    }

    @media (max-width: 960px) {
      .stats { grid-template-columns: repeat(2, 1fr); }
      .grid-2 { grid-template-columns: 1fr; }
    }

    @media (max-width: 720px) {
      .sidebar { transform: translateX(-100%); }
      .sidebar.open { transform: translateX(0); }
      .main { margin-left: 0; }
      .menu-toggle { display: inline-block; }
      .form-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <!-- LOGIN VIEW -->
  <div class="login-screen" id="loginScreen">
    <div class="login-card">
      <div class="login-logo">
        <div class="logo-box">GRTL</div>
        <div>
          <h1>GRTL (RL-1965) Admin</h1>
          <p>Global Visa Recruitment Management</p>
        </div>
      </div>

      <form onsubmit="handleLogin(event)">
        <div class="form-group" style="margin-bottom:12px;">
          <label>Admin Username</label>
          <input class="input" id="loginUser" value="admin" required />
        </div>
        <div class="form-group" style="margin-bottom:16px;">
          <label>Password</label>
          <input class="input" type="password" id="loginPass" value="1965" required />
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%; padding:11px;">Sign In to Admin Panel</button>
      </form>

      <div class="login-hint">
        Default Login: <strong>admin</strong> / Password: <strong>1965</strong>
      </div>
    </div>
  </div>

  <!-- MAIN ADMIN PANEL -->
  <div class="app-wrap" id="appWrap">
    <div class="overlay" id="overlay" onclick="closeSidebar()"></div>

    <aside class="sidebar" id="sidebar">
      <div class="brand">
        <div class="logo-box">GRTL</div>
        <div>
          <h2>GRTL · RL-1965</h2>
          <p>Global Visa Recruitment</p>
        </div>
      </div>

      <nav class="nav">
        <button class="nav-btn active" data-tab="dashboard" onclick="switchTab('dashboard', this)">📊 Dashboard</button>
        <button class="nav-btn" data-tab="applicants" onclick="switchTab('applicants', this)">👥 Visa Applicants</button>
        <button class="nav-btn" data-tab="jobs" onclick="switchTab('jobs', this)">✈️ Job Circulars & Quotas</button>
        <button class="nav-btn" data-tab="agents" onclick="switchTab('agents', this)">🤝 Sub-Agents</button>
        <button class="nav-btn" data-tab="documents" onclick="switchTab('documents', this)">📄 Medical & Clearance</button>
        <button class="nav-btn" data-tab="inquiries" onclick="switchTab('inquiries', this)">📩 Website Inquiries</button>
      </nav>

      <div class="sidebar-footer">
        <div><strong>License:</strong> RL-1965</div>
        <div style="margin-top:4px;">Portal: grtl-rl1965.vercel.app</div>
        <button class="btn btn-outline" style="width:100%; margin-top:10px; padding:7px;" onclick="logout()">Logout</button>
      </div>
    </aside>

    <div class="main">
      <header class="topbar">
        <div class="topbar-left">
          <button class="menu-toggle" onclick="toggleSidebar()">☰</button>
          <div class="page-title" id="pageTitle">Dashboard Overview</div>
        </div>
        <div class="topbar-right">
          <button class="btn btn-outline" onclick="exportBackup()">Export JSON</button>
          <button class="btn btn-primary" onclick="openApplicantModal()">+ Add Applicant</button>
        </div>
      </header>

      <main class="content">
        <!-- DASHBOARD -->
        <section id="tab-dashboard">
          <div class="stats" id="statsGrid"></div>

          <div class="card" style="margin-top:18px;">
            <div class="card-header">
              <div class="card-title">Latest Visa Applications</div>
              <button class="btn btn-outline" onclick="switchTabByName('applicants')">Manage All</button>
            </div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>File ID</th>
                    <th>Candidate & Phone</th>
                    <th>Destination & Trade</th>
                    <th>Paid / Due (BDT)</th>
                    <th>Status</th>
                    <th>Quick Update</th>
                  </tr>
                </thead>
                <tbody id="recentTableBody"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- APPLICANTS -->
        <section id="tab-applicants" style="display:none;">
          <div class="card">
            <div class="card-header">
              <div class="card-title">All Candidates (<span id="appCount">0</span>)</div>
              <div class="filters">
                <input class="input" type="text" id="searchInput" placeholder="Search name, passport, phone..." oninput="renderApplicants()" />
                <select class="select" id="countryFilter" onchange="renderApplicants()">
                  <option value="ALL">All Countries</option>
                  <option value="Saudi Arabia">Saudi Arabia</option>
                  <option value="UAE">UAE</option>
                  <option value="Qatar">Qatar</option>
                  <option value="Malaysia">Malaysia</option>
                  <option value="Oman">Oman</option>
                  <option value="Kuwait">Kuwait</option>
                </select>
                <select class="select" id="stageFilter" onchange="renderApplicants()">
                  <option value="ALL">All Stages</option>
                  <option value="Docs Pending">Docs Pending</option>
                  <option value="Medical Fit">Medical Fit</option>
                  <option value="Mofa / Visa Stamped">Mofa / Visa Stamped</option>
                  <option value="BMET & Flight Ready">BMET & Flight Ready</option>
                </select>
              </div>
            </div>

            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>File ID</th>
                    <th>Name & Passport</th>
                    <th>Phone</th>
                    <th>Country & Trade</th>
                    <th>Agent</th>
                    <th>Total / Paid / Due</th>
                    <th>Stage</th>
                    <th>Action</th>
                  </tr>
                </thead>
                <tbody id="applicantsTableBody"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- JOBS / QUOTAS -->
        <section id="tab-jobs" style="display:none;">
          <div class="card">
            <div class="card-header">
              <div class="card-title">Active Overseas Job Demands (RL-1965)</div>
              <button class="btn btn-primary" onclick="openJobModal()">+ Add Job Circular</button>
            </div>
            <div class="grid-2" id="jobsGrid"></div>
          </div>
        </section>

        <!-- AGENTS -->
        <section id="tab-agents" style="display:none;">
          <div class="card">
            <div class="card-header">
              <div class="card-title">Sub-Agents & District Representatives</div>
            </div>
            <div class="grid-2" id="agentsGrid"></div>
          </div>
        </section>

        <!-- DOCUMENTS -->
        <section id="tab-documents" style="display:none;">
          <div class="card">
            <div class="card-header">
              <div class="card-title">GAMCA Medical, Police Clearance & BMET Tracking</div>
            </div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>Candidate</th>
                    <th>Passport No.</th>
                    <th>GAMCA Medical</th>
                    <th>Police Clearance</th>
                    <th>Visa / BMET Stage</th>
                  </tr>
                </thead>
                <tbody id="docsTableBody"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- INQUIRIES -->
        <section id="tab-inquiries" style="display:none;">
          <div class="card">
            <div class="card-header">
              <div class="card-title">Website Apply / Contact Leads</div>
            </div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>Date</th>
                    <th>Applicant Name</th>
                    <th>Mobile</th>
                    <th>Interested Country</th>
                    <th>Message / Trade</th>
                    <th>Action</th>
                  </tr>
                </thead>
                <tbody id="inquiriesTableBody"></tbody>
              </table>
            </div>
          </div>
        </section>
      </main>
    </div>
  </div>

  <!-- ADD APPLICANT MODAL -->
  <div class="modal-backdrop" id="applicantModal">
    <div class="modal">
      <div class="row-between">
        <h3 style="color:var(--primary);">New Visa Applicant Entry</h3>
        <button class="btn btn-outline" onclick="closeModal('applicantModal')">✕</button>
      </div>
      <form onsubmit="saveApplicant(event)">
        <div class="form-grid">
          <div class="form-group">
            <label>Candidate Full Name</label>
            <input class="input" id="fName" required placeholder="e.g. Md. Jahidul Islam" />
          </div>
          <div class="form-group">
            <label>Passport Number</label>
            <input class="input" id="fPassport" required placeholder="e.g. A04829102" />
          </div>
          <div class="form-group">
            <label>Mobile Number</label>
            <input class="input" id="fPhone" required placeholder="e.g. 017XXXXXXXX" />
          </div>
          <div class="form-group">
            <label>Destination Country</label>
            <select class="select" id="fCountry">
              <option>Saudi Arabia</option>
              <option>UAE</option>
              <option>Qatar</option>
              <option>Malaysia</option>
              <option>Oman</option>
              <option>Kuwait</option>
            </select>
          </div>
          <div class="form-group">
            <label>Job Trade / Position</label>
            <input class="input" id="fTrade" required placeholder="e.g. Electrician / Driver" />
          </div>
          <div class="form-group">
            <label>Sub-Agent</label>
            <select class="select" id="fAgent">
              <option>Direct Office (Dhaka)</option>
              <option>North Bengal Associates</option>
              <option>Cumilla Overseas Link</option>
              <option>Sylhet Gulf Desk</option>
            </select>
          </div>
          <div class="form-group">
            <label>Total Package (BDT)</label>
            <input class="input" type="number" id="fTotal" value="350000" min="0" />
          </div>
          <div class="form-group">
            <label>Paid Amount (BDT)</label>
            <input class="input" type="number" id="fPaid" value="100000" min="0" />
          </div>
          <div class="form-group full">
            <label>Current Processing Stage</label>
            <select class="select" id="fStage">
              <option>Docs Pending</option>
              <option>Medical Fit</option>
              <option>Mofa / Visa Stamped</option>
              <option>BMET & Flight Ready</option>
            </select>
          </div>
        </div>
        <div style="display:flex; justify-content:flex-end; gap:10px;">
          <button type="button" class="btn btn-outline" onclick="closeModal('applicantModal')">Cancel</button>
          <button type="submit" class="btn btn-primary">Save Candidate</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ADD JOB MODAL -->
  <div class="modal-backdrop" id="jobModal">
    <div class="modal">
      <div class="row-between">
        <h3 style="color:var(--primary);">Add New Job Circular</h3>
        <button class="btn btn-outline" onclick="closeModal('jobModal')">✕</button>
      </div>
      <form onsubmit="saveJob(event)">
        <div class="form-grid">
          <div class="form-group full">
            <label>Job Title / Trade</label>
            <input class="input" id="jTitle" required placeholder="e.g. Heavy Driver / Hospitality Staff" />
          </div>
          <div class="form-group">
            <label>Country</label>
            <select class="select" id="jCountry">
              <option>Saudi Arabia</option>
              <option>UAE</option>
              <option>Qatar</option>
              <option>Malaysia</option>
              <option>Oman</option>
            </select>
          </div>
          <div class="form-group">
            <label>Monthly Salary</label>
            <input class="input" id="jSalary" required placeholder="e.g. 1,600 SAR + Food" />
          </div>
          <div class="form-group">
            <label>Total Visa Quota</label>
            <input class="input" type="number" id="jTotal" value="30" min="1" />
          </div>
          <div class="form-group">
            <label>Already Filled</label>
            <input class="input" type="number" id="jFilled" value="5" min="0" />
          </div>
        </div>
        <div style="display:flex; justify-content:flex-end; gap:10px;">
          <button type="button" class="btn btn-outline" onclick="closeModal('jobModal')">Cancel</button>
          <button type="submit" class="btn btn-primary">Publish Circular</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    const DATA_KEY = "grtl_rl1965_admin_data";
    const AUTH_KEY = "grtl_rl1965_logged_in";

    const defaultState = {
      applicants: [
        { id: "GRTL-201", name: "Md. Tanvir Hasan", passport: "EP0492184", phone: "01712-345678", country: "Saudi Arabia", trade: "General Technician", agent: "Direct Office (Dhaka)", total: 360000, paid: 360000, stage: "BMET & Flight Ready", medical: "Fit", police: "Verified" },
        { id: "GRTL-202", name: "Saiful Islam", passport: "A08291044", phone: "01819-223344", country: "UAE", trade: "Delivery Rider", agent: "Cumilla Overseas Link", total: 380000, paid: 250000, stage: "Mofa / Visa Stamped", medical: "Fit", police: "Verified" },
        { id: "GRTL-203", name: "Mahbubur Rahman", passport: "B03928171", phone: "01911-887766", country: "Qatar", trade: "Steel Fixer", agent: "North Bengal Associates", total: 340000, paid: 150000, stage: "Medical Fit", medical: "Fit", police: "Pending" },
        { id: "GRTL-204", name: "Ariful Haque", passport: "EP0918274", phone: "01675-112233", country: "Malaysia", trade: "Factory Operator", agent: "Sylhet Gulf Desk", total: 320000, paid: 80000, stage: "Docs Pending", medical: "Scheduled", police: "Pending" }
      ],
      jobs: [
        { title: "MEP & Electrical Technician", country: "Saudi Arabia", salary: "1,500 SAR + Food & Accom.", total: 50, filled: 38 },
        { title: "Bike & Car Delivery Rider", country: "UAE", salary: "1,800 AED + Commission", total: 40, filled: 31 },
        { title: "Civil & Construction Worker", country: "Qatar", salary: "1,400 QAR + OT", total: 30, filled: 19 },
        { title: "Manufacturing & Packaging", country: "Malaysia", salary: "1,700 MYR", total: 60, filled: 44 }
      ],
      agents: [
        { name: "Direct Office (Dhaka)", district: "Dhaka Head Office", phone: "+880 1700-001965", files: 24 },
        { name: "North Bengal Associates", district: "Naogaon & Rajshahi", phone: "+880 1711-445566", files: 16 },
        { name: "Cumilla Overseas Link", district: "Cumilla & Brahmanbaria", phone: "+880 1812-778899", files: 19 },
        { name: "Sylhet Gulf Desk", district: "Sylhet & Moulvibazar", phone: "+880 1913-221100", files: 12 }
      ],
      inquiries: [
        { date: "12 Dec 2026", name: "Kamrul Hasan", phone: "01744-998877", country: "Saudi Arabia", note: "Interested in Driver visa" },
        { date: "11 Dec 2026", name: "Sabbir Ahmed", phone: "01855-667788", country: "UAE", note: "2 years hotel housekeeping experience" }
      ]
    };

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(DATA_KEY);
        return raw ? JSON.parse(raw) : structuredClone(defaultState);
      } catch {
        return structuredClone(defaultState);
      }
    }

    function saveState() {
      localStorage.setItem(DATA_KEY, JSON.stringify(state));
    }

    function checkAuth() {
      const logged = sessionStorage.getItem(AUTH_KEY) === "1";
      document.getElementById("loginScreen").style.display = logged ? "none" : "flex";
      document.getElementById("appWrap").classList.toggle("active", logged);
      if (logged) renderAll();
    }

    function handleLogin(e) {
      e.preventDefault();
      const u = document.getElementById("loginUser").value.trim();
      const p = document.getElementById("loginPass").value.trim();
      if (u === "admin" && p === "1965") {
        sessionStorage.setItem(AUTH_KEY, "1");
        checkAuth();
      } else {
        alert("Invalid credentials. Use admin / 1965");
      }
    }

    function logout() {
      sessionStorage.removeItem(AUTH_KEY);
      checkAuth();
    }

    function badgeClass(val) {
      if (["Mofa / Visa Stamped", "BMET & Flight Ready", "Fit", "Verified"].includes(val)) return "b-ok";
      if (["Medical Fit", "Scheduled"].includes(val)) return "b-info";
      return "b-warn";
    }

    function renderStats() {
      const totalApps = state.applicants.length;
      const stamped = state.applicants.filter(a => ["Mofa / Visa Stamped", "BMET & Flight Ready"].includes(a.stage)).length;
      const totalCollected = state.applicants.reduce((s, a) => s + Number(a.paid || 0), 0);
      const totalDue = state.applicants.reduce((s, a) => s + Math.max(0, Number(a.total || 0) - Number(a.paid || 0)), 0);

      document.getElementById("statsGrid").innerHTML = `
        <div class="stat-card">
          <div class="stat-label">TOTAL FILES</div>
          <div class="stat-val">${totalApps}</div>
          <div class="stat-sub">GRTL (RL-1965) Active</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">VISA / FLIGHT READY</div>
          <div class="stat-val">${stamped}</div>
          <div class="stat-sub">Stamped & BMET track</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">COLLECTED (BDT)</div>
          <div class="stat-val">৳${totalCollected.toLocaleString()}</div>
          <div class="stat-sub">Received from candidates</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">DUE BALANCE (BDT)</div>
          <div class="stat-val">৳${totalDue.toLocaleString()}</div>
          <div class="stat-sub">Pending receivables</div>
        </div>
      `;
    }

    function updateStage(id, newStage) {
      const app = state.applicants.find(a => a.id === id);
      if (!app) return;
      app.stage = newStage;
      if (newStage !== "Docs Pending") app.medical = "Fit";
      if (["Mofa / Visa Stamped", "BMET & Flight Ready"].includes(newStage)) app.police = "Verified";
      saveState();
      renderAll();
    }

    function deleteApplicant(id) {
      state.applicants = state.applicants.filter(a => a.id !== id);
      saveState();
      renderAll();
    }

    function renderRecent() {
      document.getElementById("recentTableBody").innerHTML = state.applicants.slice(0, 5).map(a => {
        const due = Math.max(0, Number(a.total) - Number(a.paid));
        return `
          <tr>
            <td><strong>${a.id}</strong></td>
            <td><div>${a.name}</div><div class="muted">${a.phone}</div></td>
            <td>${a.country} · <span class="muted">${a.trade}</span></td>
            <td>৳${Number(a.paid).toLocaleString()} / <span style="color:#b45309;">৳${due.toLocaleString()}</span></td>
            <td><span class="badge ${badgeClass(a.stage)}">${a.stage}</span></td>
            <td>
              <select class="select" onchange="updateStage('${a.id}', this.value)">
                ${["Docs Pending", "Medical Fit", "Mofa / Visa Stamped", "BMET & Flight Ready"].map(s =>
                  `<option ${a.stage === s ? "selected" : ""}>${s}</option>`
                ).join("")}
              </select>
            </td>
          </tr>
        `;
      }).join("");
    }

    function renderApplicants() {
      const q = document.getElementById("searchInput").value.toLowerCase().trim();
      const c = document.getElementById("countryFilter").value;
      const st = document.getElementById("stageFilter").value;

      const filtered = state.applicants.filter(a => {
        const matchQ = !q ||
          a.name.toLowerCase().includes(q) ||
          a.passport.toLowerCase().includes(q) ||
          a.phone.toLowerCase().includes(q) ||
          a.id.toLowerCase().includes(q);
        const matchC = c === "ALL" || a.country === c;
        const matchS = st === "ALL" || a.stage === st;
        return matchQ && matchC && matchS;
      });

      document.getElementById("appCount").textContent = filtered.length;
      document.getElementById("applicantsTableBody").innerHTML = filtered.map(a => {
        const due = Math.max(0, Number(a.total) - Number(a.paid));
        return `
          <tr>
            <td><strong>${a.id}</strong></td>
            <td><div>${a.name}</div><div class="muted">${a.passport}</div></td>
            <td>${a.phone}</td>
            <td><div>${a.country}</div><div class="muted">${a.trade}</div></td>
            <td>${a.agent}</td>
            <td>
              <div>Total: ৳${Number(a.total).toLocaleString()}</div>
              <div class="muted">Paid: ৳${Number(a.paid).toLocaleString()} · Due: ৳${due.toLocaleString()}</div>
            </td>
            <td><span class="badge ${badgeClass(a.stage)}">${a.stage}</span></td>
            <td>
              <select class="select" onchange="updateStage('${a.id}', this.value)">
                ${["Docs Pending", "Medical Fit", "Mofa / Visa Stamped", "BMET & Flight Ready"].map(s =>
                  `<option ${a.stage === s ? "selected" : ""}>${s}</option>`
                ).join("")}
              </select>
              <button class="btn btn-danger" style="margin-left:4px;" onclick="deleteApplicant('${a.id}')">Delete</button>
            </td>
          </tr>
        `;
      }).join("") || `<tr><td colspan="8" style="text-align:center; padding:18px;" class="muted">No candidates found.</td></tr>`;
    }

    function renderJobs() {
      document.getElementById("jobsGrid").innerHTML = state.jobs.map(j => {
        const pct = Math.min(100, Math.round((j.filled / j.total) * 100));
        return `
          <div class="box-item">
            <div class="row-between">
              <strong style="color:var(--primary); font-size:15px;">${j.title}</strong>
              <span class="badge b-info">${j.country}</span>
            </div>
            <div class="muted">Salary: ${j.salary}</div>
            <div class="row-between">
              <span style="font-size:13px;">Filled: <strong>${j.filled}</strong> / ${j.total}</span>
              <span style="font-size:12px; font-weight:700; color:var(--accent-dark);">${pct}%</span>
            </div>
            <div style="height:7px; background:#e2e8f0; border-radius:99px; overflow:hidden;">
              <div style="height:100%; width:${pct}%; background:var(--accent);"></div>
            </div>
          </div>
        `;
      }).join("");
    }

    function renderAgents() {
      document.getElementById("agentsGrid").innerHTML = state.agents.map(ag => `
        <div class="box-item">
          <div class="row-between">
            <strong style="color:var(--primary); font-size:15px;">${ag.name}</strong>
            <span class="badge b-ok">${ag.files} Files</span>
          </div>
          <div class="muted">${ag.district}</div>
          <div style="font-size:13px;">Contact: <strong>${ag.phone}</strong></div>
        </div>
      `).join("");
    }

    function renderDocs() {
      document.getElementById("docsTableBody").innerHTML = state.applicants.map(a => `
        <tr>
          <td><strong>${a.name}</strong></td>
          <td>${a.passport}</td>
          <td><span class="badge ${badgeClass(a.medical)}">${a.medical}</span></td>
          <td><span class="badge ${badgeClass(a.police)}">${a.police}</span></td>
          <td><span class="badge ${badgeClass(a.stage)}">${a.stage}</span></td>
        </tr>
      `).join("");
    }

    function renderInquiries() {
      document.getElementById("inquiriesTableBody").innerHTML = state.inquiries.map((iq, idx) => `
        <tr>
          <td>${iq.date}</td>
          <td><strong>${iq.name}</strong></td>
          <td>${iq.phone}</td>
          <td>${iq.country}</td>
          <td>${iq.note}</td>
          <td><button class="btn btn-primary" onclick="convertInquiry(${idx})">Move to Applicant</button></td>
        </tr>
      `).join("") || `<tr><td colspan="6" style="text-align:center; padding:18px;" class="muted">No pending leads.</td></tr>`;
    }

    function convertInquiry(idx) {
      const iq = state.inquiries[idx];
      if (!iq) return;
      document.getElementById("fName").value = iq.name;
      document.getElementById("fPhone").value = iq.phone;
      document.getElementById("fCountry").value = iq.country;
      document.getElementById("fTrade").value = iq.note;
      state.inquiries.splice(idx, 1);
      saveState();
      renderInquiries();
      openApplicantModal();
    }

    function renderAll() {
      renderStats();
      renderRecent();
      renderApplicants();
      renderJobs();
      renderAgents();
      renderDocs();
      renderInquiries();
    }

    const titles = {
      dashboard: "Dashboard Overview",
      applicants: "Visa Applicants Management",
      jobs: "Job Circulars & Visa Quotas",
      agents: "Sub-Agents Network",
      documents: "Medical & Police Clearance",
      inquiries: "Website Leads & Inquiries"
    };

    function switchTab(tabName, btnEl) {
      document.querySelectorAll("section[id^='tab-']").forEach(s => s.style.display = "none");
      document.getElementById("tab-" + tabName).style.display = "block";
      document.getElementById("pageTitle").textContent = titles[tabName] || "Admin Panel";
      document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
      if (btnEl) btnEl.classList.add("active");
      closeSidebar();
    }

    function switchTabByName(tabName) {
      const btn = document.querySelector(`.nav-btn[data-tab="${tabName}"]`);
      switchTab(tabName, btn);
    }

    function openApplicantModal() {
      document.getElementById("applicantModal").classList.add("open");
    }

    function openJobModal() {
      document.getElementById("jobModal").classList.add("open");
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove("open");
    }

    function saveApplicant(e) {
      e.preventDefault();
      const id = "GRTL-" + (205 + Math.floor(Math.random() * 790));
      const stage = document.getElementById("fStage").value;
      state.applicants.unshift({
        id,
        name: document.getElementById("fName").value.trim(),
        passport: document.getElementById("fPassport").value.trim(),
        phone: document.getElementById("fPhone").value.trim(),
        country: document.getElementById("fCountry").value,
        trade: document.getElementById("fTrade").value.trim(),
        agent: document.getElementById("fAgent").value,
        total: Number(document.getElementById("fTotal").value || 0),
        paid: Number(document.getElementById("fPaid").value || 0),
        stage,
        medical: stage === "Docs Pending" ? "Scheduled" : "Fit",
        police: ["Mofa / Visa Stamped", "BMET & Flight Ready"].includes(stage) ? "Verified" : "Pending"
      });
      saveState();
      renderAll();
      e.target.reset();
      closeModal("applicantModal");
    }

    function saveJob(e) {
      e.preventDefault();
      state.jobs.unshift({
        title: document.getElementById("jTitle").value.trim(),
        country: document.getElementById("jCountry").value,
        salary: document.getElementById("jSalary").value.trim(),
        total: Number(document.getElementById("jTotal").value || 10),
        filled: Number(document.getElementById("jFilled").value || 0)
      });
      saveState();
      renderJobs();
      e.target.reset();
      closeModal("jobModal");
    }

    function exportBackup() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "grtl-rl1965-backup.json";
      a.click();
    }

    function toggleSidebar() {
      document.getElementById("sidebar").classList.toggle("open");
      document.getElementById("overlay").classList.toggle("show");
    }

    function closeSidebar() {
      document.getElementById("sidebar").classList.remove("open");
      document.getElementById("overlay").classList.remove("show");
    }

    checkAuth();
  </script>
</body>
</html>
