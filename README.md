<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lab Maya Hukum Ohm — Media Pembelajaran IPA SMP</title>
  <!-- Google Fonts: Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />
  <style>
    /* ==========================================================================
       1. DESIGN TOKENS & RESET DASAR
       ========================================================================== */
    :root {
      --bg-page: #f8fafc;
      --bg-card: #ffffff;
      --bg-subtle: #f1f5f9;
      --border-light: #e2e8f0;
      --border-medium: #cbd5e1;

      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;

      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --primary-soft: #eff6ff;
      --primary-border: #bfdbfe;

      --accent-amber: #f59e0b;
      --accent-amber-soft: #fffbeb;
      --accent-amber-border: #fde68a;

      --success: #10b981;
      --success-soft: #ecfdf5;
      --success-border: #a7f3d0;

      --danger: #ef4444;
      --danger-soft: #fef2f2;
      --danger-border: #fecaca;

      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --radius-xl: 20px;

      --shadow-sm: 0 1px 2px 0 rgba(15, 23, 42, 0.05);
      --shadow-md: 0 4px 6px -1px rgba(15, 23, 42, 0.06), 0 2px 4px -2px rgba(15, 23, 42, 0.04);
      --shadow-lg: 0 10px 15px -3px rgba(15, 23, 42, 0.07), 0 4px 6px -4px rgba(15, 23, 42, 0.04);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-primary);
      line-height: 1.6;
    }

    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
    }

    /* ==========================================================================
       2. HEADER & NAVIGASI STICKY
       ========================================================================== */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-light);
    }

    .navbar-inner {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0.85rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      text-decoration: none;
      color: var(--text-primary);
    }

    .brand-icon {
      width: 40px;
      height: 40px;
      border-radius: var(--radius-md);
      background: linear-gradient(135deg, var(--primary), #3b82f6);
      color: #ffffff;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 1.15rem;
      box-shadow: 0 4px 10px rgba(37, 99, 235, 0.25);
      flex-shrink: 0;
    }

    .brand-text h1 {
      font-size: 1.05rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      line-height: 1.2;
    }

    .brand-text span {
      font-size: 0.78rem;
      color: var(--text-secondary);
      font-weight: 500;
      display: block;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 0.4rem;
      background: var(--bg-subtle);
      padding: 0.3rem;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-light);
    }

    .nav-link {
      text-decoration: none;
      color: var(--text-secondary);
      font-size: 0.85rem;
      font-weight: 600;
      padding: 0.45rem 0.85rem;
      border-radius: var(--radius-sm);
      transition: all 0.2s ease;
      white-space: nowrap;
    }

    .nav-link:hover {
      color: var(--primary);
      background: rgba(255, 255, 255, 0.7);
    }

    .nav-link.active {
      background: var(--bg-card);
      color: var(--primary);
      box-shadow: var(--shadow-sm);
    }

    /* ==========================================================================
       3. CONTAINER & LAYOUT UTAMA
       ========================================================================== */
    .container {
      max-width: 1200px;
      width: 100%;
      margin: 0 auto;
      padding: 1.75rem 1.25rem 3.5rem;
      display: flex;
      flex-direction: column;
      gap: 2.25rem;
    }

    .section-header {
      margin-bottom: 1.1rem;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      padding: 0.3rem 0.7rem;
      border-radius: 999px;
      background: var(--primary-soft);
      color: var(--primary);
      border: 1px solid var(--primary-border);
      margin-bottom: 0.5rem;
    }

    .badge-amber {
      background: var(--accent-amber-soft);
      color: #b45309;
      border-color: var(--accent-amber-border);
    }

    .badge-green {
      background: var(--success-soft);
      color: #047857;
      border-color: var(--success-border);
    }

    .section-title {
      font-size: 1.45rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--text-primary);
    }

    .section-subtitle {
      font-size: 0.95rem;
      color: var(--text-secondary);
      margin-top: 0.25rem;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 1.5rem;
      box-shadow: var(--shadow-md);
    }

    /* ==========================================================================
       4. PENGANTAR MATERI & SEGITIGA HUKUM OHM INTERAKTIF
       ========================================================================== */
    .intro-grid {
      display: grid;
      grid-template-columns: 1.45fr 1fr;
      gap: 1.5rem;
      align-items: center;
    }

    .concept-points {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 0.75rem;
      margin-top: 1.25rem;
    }

    .concept-pill {
      background: var(--bg-subtle);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 0.85rem;
    }

    .concept-pill strong {
      display: block;
      font-size: 0.85rem;
      color: var(--text-primary);
      margin-bottom: 0.2rem;
    }

    .concept-pill span {
      font-size: 0.8rem;
      color: var(--text-secondary);
      line-height: 1.4;
      display: block;
    }

    /* Segitiga Hukum Ohm Interaktif */
    .triangle-box {
      background: linear-gradient(145deg, #f8fafc, #eff6ff);
      border: 1px solid var(--primary-border);
      border-radius: var(--radius-lg);
      padding: 1.25rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .triangle-hint {
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--primary);
      margin-bottom: 0.75rem;
    }

    .ohm-triangle {
      position: relative;
      width: 190px;
      height: 165px;
      margin: 0 auto;
    }

    .ohm-triangle svg {
      width: 100%;
      height: 100%;
      overflow: visible;
    }

    .tri-zone {
      cursor: pointer;
      transition: opacity 0.2s ease, transform 0.2s ease;
    }

    .tri-zone:hover {
      opacity: 0.88;
    }

    .formula-readout {
      margin-top: 0.85rem;
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 0.6rem 1rem;
      width: 100%;
    }

    .formula-main {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--primary);
    }

    .formula-desc {
      font-size: 0.8rem;
      color: var(--text-secondary);
    }

    /* ==========================================================================
       5. LABORATORIUM SIMULASI (KONTROL + VISUALISASI RANGKAIAN)
       ========================================================================== */
    .lab-grid {
      display: grid;
      grid-template-columns: 380px 1fr;
      gap: 1.5rem;
      align-items: start;
    }

    /* Panel Kontrol */
    .control-group {
      margin-bottom: 1.35rem;
      padding-bottom: 1.25rem;
      border-bottom: 1px solid var(--border-light);
    }

    .control-group:last-of-type {
      border-bottom: none;
      margin-bottom: 1rem;
      padding-bottom: 0;
    }

    .control-label-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.6rem;
      gap: 0.5rem;
    }

    .control-title {
      font-weight: 700;
      font-size: 0.95rem;
      display: flex;
      align-items: center;
      gap: 0.45rem;
    }

    .dot-indicator {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      display: inline-block;
    }

    .number-input-wrap {
      display: flex;
      align-items: center;
      background: var(--bg-subtle);
      border: 1px solid var(--border-medium);
      border-radius: var(--radius-sm);
      padding: 0.25rem 0.55rem;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .number-input-wrap:focus-within {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
      background: #ffffff;
    }

    .number-input-wrap.invalid {
      border-color: var(--danger);
      background: var(--danger-soft);
      box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.15);
    }

    .number-input-wrap input {
      width: 68px;
      border: none;
      background: transparent;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text-primary);
      text-align: right;
      outline: none;
    }

    .unit-tag {
      font-size: 0.82rem;
      font-weight: 700;
      color: var(--text-secondary);
      margin-left: 0.35rem;
    }

    /* Range Slider Kustom */
    input[type='range'] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 8px;
      border-radius: 999px;
      background: var(--border-light);
      outline: none;
      cursor: pointer;
    }

    input[type='range']::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: var(--primary);
      border: 3px solid #ffffff;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.25);
      cursor: pointer;
      transition: transform 0.15s ease;
    }

    input[type='range']::-webkit-slider-thumb:hover {
      transform: scale(1.12);
    }

    input[type='range'].slider-amber::-webkit-slider-thumb {
      background: var(--accent-amber);
    }

    .range-ticks {
      display: flex;
      justify-content: space-between;
      font-size: 0.72rem;
      color: var(--text-muted);
      margin-top: 0.35rem;
      font-weight: 500;
    }

    /* Pesan Peringatan Validasi R > 0 */
    .validation-alert {
      display: none;
      margin-top: 0.65rem;
      padding: 0.65rem 0.8rem;
      border-radius: var(--radius-sm);
      background: var(--danger-soft);
      border: 1px solid var(--danger-border);
      color: #b91c1c;
      font-size: 0.8rem;
      font-weight: 600;
      line-height: 1.4;
      align-items: flex-start;
      gap: 0.5rem;
    }

    .validation-alert.show {
      display: flex;
      animation: shake 0.3s ease;
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-4px); }
      75% { transform: translateX(4px); }
    }

    /* Preset Cepat */
    .preset-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      margin-top: 0.6rem;
    }

    .btn-chip {
      border: 1px solid var(--border-light);
      background: var(--bg-subtle);
      color: var(--text-secondary);
      font-family: inherit;
      font-size: 0.75rem;
      font-weight: 600;
      padding: 0.3rem 0.6rem;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .btn-chip:hover {
      background: var(--primary-soft);
      color: var(--primary);
      border-color: var(--primary-border);
    }

    /* Tombol Aksi Utama */
    .action-buttons {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 0.65rem;
      margin-top: 1.1rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.45rem;
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 700;
      padding: 0.7rem 1.1rem;
      border-radius: var(--radius-md);
      border: 1px solid transparent;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .btn-primary {
      background: var(--primary);
      color: #ffffff;
      box-shadow: 0 2px 6px rgba(37, 99, 235, 0.25);
    }

    .btn-primary:hover {
      background: var(--primary-hover);
      transform: translateY(-1px);
    }

    .btn-secondary {
      background: var(--bg-subtle);
      color: var(--text-secondary);
      border-color: var(--border-medium);
    }

    .btn-secondary:hover {
      background: #e2e8f0;
      color: var(--text-primary);
    }

    /* Toast Notifikasi Mini */
    .toast-msg {
      margin-top: 0.65rem;
      font-size: 0.8rem;
      font-weight: 600;
      color: #047857;
      background: var(--success-soft);
      border: 1px solid var(--success-border);
      padding: 0.5rem 0.75rem;
      border-radius: var(--radius-sm);
      display: none;
      text-align: center;
    }

    .toast-msg.show {
      display: block;
    }

    /* Area Visualisasi Rangkaian & Output */
    .sim-stage {
      display: flex;
      flex-direction: column;
      gap: 1.25rem;
    }

    .circuit-wrapper {
      position: relative;
      background: radial-gradient(circle at 50% 45%, #ffffff 0%, #f1f5f9 100%);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 1rem;
      overflow: hidden;
    }

    .circuit-topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 0.5rem;
    }

    .switch-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.4rem 0.85rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
      border: 1px solid var(--border-medium);
      background: #ffffff;
      color: var(--text-primary);
      transition: all 0.2s ease;
      box-shadow: var(--shadow-sm);
    }

    .switch-pill.is-on {
      background: var(--success-soft);
      border-color: var(--success-border);
      color: #047857;
    }

    .switch-pill.is-off {
      background: var(--danger-soft);
      border-color: var(--danger-border);
      color: #b91c1c;
    }

    .flow-legend {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      font-size: 0.76rem;
      color: var(--text-secondary);
      font-weight: 600;
    }

    .legend-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: #f59e0b;
      display: inline-block;
      margin-right: 4px;
    }

    .circuit-svg-container {
      width: 100%;
      max-width: 680px;
      margin: 0 auto;
      display: block;
    }

    /* Kartu Readout Hasil Perhitungan (V, R, I) */
    .metrics-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 0.9rem;
    }

    .metric-card {
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 1rem;
      position: relative;
      overflow: hidden;
    }

    .metric-card::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 4px;
      height: 100%;
    }

    .metric-card.v-card::before { background: var(--primary); }
    .metric-card.r-card::before { background: var(--accent-amber); }
    .metric-card.i-card::before { background: var(--success); }

    .metric-label {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--text-secondary);
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }

    .metric-value {
      font-size: 1.55rem;
      font-weight: 800;
      color: var(--text-primary);
      margin: 0.2rem 0;
      letter-spacing: -0.02em;
    }

    .metric-sub {
      font-size: 0.78rem;
      color: var(--text-muted);
      font-weight: 500;
    }

    /* Panel Penjelasan Hasil Percobaan Dinamis */
    .explanation-box {
      background: var(--primary-soft);
      border: 1px solid var(--primary-border);
      border-radius: var(--radius-md);
      padding: 1.15rem 1.25rem;
    }

    .explanation-header {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      font-weight: 800;
      font-size: 0.95rem;
      color: var(--primary-hover);
      margin-bottom: 0.45rem;
    }

    .explanation-text {
      font-size: 0.9rem;
      color: var(--text-primary);
      line-height: 1.65;
    }

    .explanation-formula-pill {
      display: inline-block;
      margin-top: 0.6rem;
      background: #ffffff;
      border: 1px solid var(--primary-border);
      padding: 0.35rem 0.75rem;
      border-radius: 6px;
      font-size: 0.84rem;
      font-weight: 700;
      color: var(--primary);
    }

    /* ==========================================================================
       6. GRAFIK V-I & TABEL PENGAMATAN
       ========================================================================== */
    .graph-section-grid {
      display: grid;
      grid-template-columns: 1.3fr 1fr;
      gap: 1.5rem;
      align-items: start;
    }

    .canvas-container {
      position: relative;
      width: 100%;
      background: #ffffff;
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 0.75rem;
    }

    canvas#viChart {
      width: 100%;
      height: 330px;
      display: block;
    }

    .graph-note {
      margin-top: 0.85rem;
      padding: 0.8rem 1rem;
      background: var(--accent-amber-soft);
      border: 1px solid var(--accent-amber-border);
      border-radius: var(--radius-sm);
      font-size: 0.84rem;
      color: #92400e;
      line-height: 1.5;
    }

    .table-header-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.85rem;
      gap: 0.5rem;
    }

    .table-wrapper {
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      overflow-x: auto;
      max-height: 330px;
      overflow-y: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.85rem;
      text-align: left;
    }

    thead {
      background: var(--bg-subtle);
      position: sticky;
      top: 0;
      z-index: 2;
    }

    th {
      padding: 0.7rem 0.8rem;
      font-weight: 700;
      color: var(--text-secondary);
      border-bottom: 1px solid var(--border-light);
      white-space: nowrap;
    }

    td {
      padding: 0.65rem 0.8rem;
      border-bottom: 1px solid var(--border-light);
      color: var(--text-primary);
      font-weight: 500;
    }

    tbody tr:last-child td {
      border-bottom: none;
    }

    tbody tr:hover {
      background: #f8fafc;
    }

    .empty-table-msg {
      text-align: center;
      padding: 2rem 1rem;
      color: var(--text-muted);
      font-size: 0.85rem;
    }

    .btn-delete-row {
      background: transparent;
      border: none;
      color: var(--danger);
      cursor: pointer;
      font-weight: 700;
      font-size: 0.85rem;
      padding: 0.2rem 0.45rem;
      border-radius: 4px;
    }

    .btn-delete-row:hover {
      background: var(--danger-soft);
    }

    /* ==========================================================================
       7. KUIS INTERAKTIF (5 SOAL)
       ========================================================================== */
    .quiz-progress-bar {
      width: 100%;
      height: 8px;
      background: var(--bg-subtle);
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 1.5rem;
    }

    .quiz-progress-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--primary), var(--success));
      width: 0%;
      transition: width 0.35s ease;
    }

    .quiz-list {
      display: flex;
      flex-direction: column;
      gap: 1.25rem;
    }

    .quiz-item {
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 1.25rem;
      transition: border-color 0.2s ease;
    }

    .quiz-item.answered-correct {
      border-color: var(--success-border);
    }

    .quiz-item.answered-wrong {
      border-color: var(--danger-border);
    }

    .quiz-q-title {
      font-weight: 700;
      font-size: 0.98rem;
      margin-bottom: 0.9rem;
      display: flex;
      gap: 0.6rem;
      align-items: flex-start;
    }

    .q-number {
      background: var(--primary-soft);
      color: var(--primary);
      font-weight: 800;
      font-size: 0.8rem;
      padding: 0.2rem 0.55rem;
      border-radius: 6px;
      flex-shrink: 0;
      margin-top: 2px;
    }

    .quiz-options {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 0.65rem;
    }

    .option-btn {
      display: flex;
      align-items: center;
      gap: 0.65rem;
      text-align: left;
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 600;
      padding: 0.75rem 0.95rem;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-medium);
      background: #ffffff;
      color: var(--text-primary);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .option-btn:hover:not(:disabled) {
      border-color: var(--primary);
      background: var(--primary-soft);
    }

    .option-btn:disabled {
      cursor: default;
    }

    .option-btn.correct {
      background: var(--success-soft);
      border-color: var(--success);
      color: #065f46;
    }

    .option-btn.wrong {
      background: var(--danger-soft);
      border-color: var(--danger);
      color: #991b1b;
    }

    .option-letter {
      width: 24px;
      height: 24px;
      border-radius: 6px;
      background: var(--bg-subtle);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 0.78rem;
      font-weight: 800;
      flex-shrink: 0;
    }

    .option-btn.correct .option-letter {
      background: var(--success);
      color: #ffffff;
    }

    .option-btn.wrong .option-letter {
      background: var(--danger);
      color: #ffffff;
    }

    .quiz-feedback {
      display: none;
      margin-top: 0.85rem;
      padding: 0.75rem 0.95rem;
      border-radius: var(--radius-sm);
      font-size: 0.84rem;
      line-height: 1.5;
    }

    .quiz-feedback.show {
      display: block;
    }

    .quiz-feedback.fb-correct {
      background: var(--success-soft);
      border: 1px solid var(--success-border);
      color: #065f46;
    }

    .quiz-feedback.fb-wrong {
      background: var(--danger-soft);
      border: 1px solid var(--danger-border);
      color: #991b1b;
    }

    .quiz-summary-bar {
      margin-top: 1.5rem;
      padding: 1.25rem;
      border-radius: var(--radius-md);
      background: var(--bg-subtle);
      border: 1px solid var(--border-light);
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .score-display {
      font-size: 1.05rem;
      font-weight: 800;
      color: var(--text-primary);
    }

    .score-badge {
      display: inline-block;
      margin-left: 0.5rem;
      padding: 0.25rem 0.75rem;
      border-radius: 999px;
      background: var(--primary);
      color: #ffffff;
      font-size: 0.9rem;
    }

    /* ==========================================================================
       8. FOOTER
       ========================================================================== */
    footer {
      margin-top: auto;
      background: #ffffff;
      border-top: 1px solid var(--border-light);
      padding: 1.5rem 1.25rem;
      text-align: center;
      font-size: 0.84rem;
      color: var(--text-secondary);
    }

    /* ==========================================================================
       9. RESPONSIVE BREAKPOINTS (TABLET & SMARTPHONE)
       ========================================================================== */
    @media (max-width: 980px) {
      .intro-grid {
        grid-template-columns: 1fr;
      }

      .lab-grid {
        grid-template-columns: 1fr;
      }

      .graph-section-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 680px) {
      .concept-points {
        grid-template-columns: 1fr;
      }

      .metrics-grid {
        grid-template-columns: 1fr;
      }

      .quiz-options {
        grid-template-columns: 1fr;
      }

      .navbar-inner {
        flex-direction: column;
        align-items: flex-start;
      }

      .nav-links {
        width: 100%;
        justify-content: space-between;
      }

      .nav-link {
        flex: 1;
        text-align: center;
        padding: 0.45rem 0.4rem;
        font-size: 0.8rem;
      }

      .section-title {
        font-size: 1.25rem;
      }

      .card {
        padding: 1.15rem;
      }
    }
  </style>
</head>
<body>
  <!-- ========================================================================
       HEADER & NAVIGASI
       ======================================================================== -->
  <header class="navbar">
    <div class="navbar-inner">
      <a href="#materi" class="brand">
        <div class="brand-icon">Ω</div>
        <div class="brand-text">
          <h1>Lab Maya Hukum Ohm</h1>
          <span>Media Pembelajaran IPA SMP • Listrik Dinamis</span>
        </div>
      </a>

      <nav class="nav-links" aria-label="Navigasi Bagian">
        <a href="#materi" class="nav-link active">1. Konsep</a>
        <a href="#simulasi" class="nav-link">2. Simulasi Lab</a>
        <a href="#grafik" class="nav-link">3. Grafik V-I</a>
        <a href="#kuis" class="nav-link">4. Kuis (5 Soal)</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- ======================================================================
         BAGIAN 1: PENGANTAR HUKUM OHM & SEGITIGA RUMUS INTERAKTIF
         ====================================================================== -->
    <section id="materi" class="card">
      <div class="intro-grid">
        <div>
          <span class="badge">Konsep Dasar Fisika SMP</span>
          <h2 class="section-title">Memahami Hukum Ohm</h2>
          <p class="section-subtitle" style="margin-top: 0.5rem; line-height: 1.7;">
            <strong>Hukum Ohm</strong> dikemukakan oleh fisikawan Jerman, <em>Georg Simon Ohm</em>.
            Hukum ini menyatakan bahwa <strong>kuat arus listrik (I)</strong> yang mengalir melalui suatu penghantar
            <strong>sebanding dengan tegangan listrik (V)</strong> pada ujung-ujung penghantar tersebut, dan
            <strong>berbanding terbalik dengan hambatan listrik (R)</strong>, asalkan suhu penghantar tetap.
          </p>

          <div class="concept-points">
            <div class="concept-pill">
              <strong>⚡ Tegangan (V)</strong>
              <span>Dorongan energi listrik per satuan muatan. Satuan: <b>Volt (V)</b>.</span>
            </div>
            <div class="concept-pill">
              <strong>🚧 Hambatan (R)</strong>
              <span>Penghalang aliran muatan listrik dalam bahan. Satuan: <b>Ohm (Ω)</b>.</span>
            </div>
            <div class="concept-pill">
              <strong>🌊 Kuat Arus (I)</strong>
              <span>Banyaknya muatan listrik yang mengalir tiap detik. Satuan: <b>Ampere (A)</b>.</span>
            </div>
          </div>
        </div>

        <!-- Segitiga Rumus Interaktif -->
        <div class="triangle-box">
          <div class="triangle-hint">👆 Klik huruf V, I, atau R pada segitiga untuk melihat rumusnya</div>
          <div class="ohm-triangle">
            <svg viewBox="0 0 200 175" aria-label="Segitiga Rumus Hukum Ohm">
              <!-- Bagian Atas: V -->
              <g class="tri-zone" id="tri-V" role="button" tabindex="0" aria-label="Rumus Tegangan V">
                <polygon points="100,8 48,92 152,92" fill="#2563eb" stroke="#ffffff" stroke-width="3" />
                <text x="100" y="66" text-anchor="middle" fill="#ffffff" font-size="28" font-weight="800">V</text>
              </g>
              <!-- Bagian Kiri Bawah: I -->
              <g class="tri-zone" id="tri-I" role="button" tabindex="0" aria-label="Rumus Kuat Arus I">
                <polygon points="48,92 8,162 100,162 100,92" fill="#10b981" stroke="#ffffff" stroke-width="3" />
                <text x="62" y="138" text-anchor="middle" fill="#ffffff" font-size="26" font-weight="800">I</text>
              </g>
              <!-- Bagian Kanan Bawah: R -->
              <g class="tri-zone" id="tri-R" role="button" tabindex="0" aria-label="Rumus Hambatan R">
                <polygon points="100,92 100,162 192,162 152,92" fill="#f59e0b" stroke="#ffffff" stroke-width="3" />
                <text x="138" y="138" text-anchor="middle" fill="#ffffff" font-size="26" font-weight="800">R</text>
              </g>
              <!-- Tanda Kali di Tengah Bawah -->
              <circle cx="100" cy="130" r="10" fill="#ffffff" />
              <text x="100" y="134" text-anchor="middle" fill="#0f172a" font-size="13" font-weight="800">×</text>
            </svg>
          </div>
          <div class="formula-readout" id="formulaReadout">
            <div class="formula-main">I = V / R</div>
            <div class="formula-desc">Kuat Arus = Tegangan dibagi Hambatan</div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         BAGIAN 2: LABORATORIUM SIMULASI RANGKAIAN LISTRIK
         ====================================================================== -->
    <section id="simulasi">
      <div class="section-header">
        <span class="badge badge-amber">Eksperimen Interaktif</span>
        <h2 class="section-title">Simulasi Rangkaian Listrik Sederhana</h2>
        <p class="section-subtitle">
          Atur besar tegangan baterai (V) dan hambatan resistor (R), lalu amati perubahan nyala lampu, aliran arus, dan bacaan amperemeter.
        </p>
      </div>

      <div class="lab-grid">
        <!-- PANEL KIRI: KONTROL PERCOBAAN & VALIDASI -->
        <div class="card">
          <!-- Input Tegangan (V) -->
          <div class="control-group">
            <div class="control-label-row">
              <label for="voltageInput" class="control-title">
                <span class="dot-indicator" style="background: var(--primary);"></span>
                Tegangan Sumber (V)
              </label>
              <div class="number-input-wrap" id="voltageWrap">
                <input
                  type="number"
                  id="voltageInput"
                  min="0"
                  max="24"
                  step="0.5"
                  value="6"
                  aria-label="Nilai Tegangan dalam Volt"
                />
                <span class="unit-tag">Volt</span>
              </div>
            </div>

            <input
              type="range"
              id="voltageSlider"
              min="0"
              max="24"
              step="0.5"
              value="6"
              aria-label="Penggeser Tegangan"
            />
            <div class="range-ticks">
              <span>0 V</span>
              <span>6 V</span>
              <span>12 V</span>
              <span>18 V</span>
              <span>24 V</span>
            </div>

            <div class="preset-row" aria-label="Preset Tegangan Baterai">
              <button type="button" class="btn-chip" data-v="1.5">1 Baterai (1.5V)</button>
              <button type="button" class="btn-chip" data-v="3">2 Baterai (3V)</button>
              <button type="button" class="btn-chip" data-v="9">Baterai Kotak (9V)</button>
              <button type="button" class="btn-chip" data-v="12">Aki (12V)</button>
            </div>
          </div>

          <!-- Input Hambatan (R) dengan Validasi Ketat R > 0 -->
          <div class="control-group">
            <div class="control-label-row">
              <label for="resistanceInput" class="control-title">
                <span class="dot-indicator" style="background: var(--accent-amber);"></span>
                Hambatan Listrik (R)
              </label>
              <div class="number-input-wrap" id="resistanceWrap">
                <input
                  type="number"
                  id="resistanceInput"
                  min="1"
                  max="100"
                  step="1"
                  value="10"
                  aria-label="Nilai Hambatan dalam Ohm"
                />
                <span class="unit-tag">Ω</span>
              </div>
            </div>

            <input
              type="range"
              id="resistanceSlider"
              class="slider-amber"
              min="1"
              max="100"
              step="1"
              value="10"
              aria-label="Penggeser Hambatan"
            />
            <div class="range-ticks">
              <span>1 Ω</span>
              <span>25 Ω</span>
              <span>50 Ω</span>
              <span>75 Ω</span>
              <span>100 Ω</span>
            </div>

            <!-- Peringatan Validasi R <= 0 -->
            <div class="validation-alert" id="resistanceAlert" role="alert">
              <span>⚠️</span>
              <span id="resistanceAlertText">
                Hambatan (R) harus lebih besar dari nol (R &gt; 0 Ω)! Pembagian dengan nol tidak terdefinisi dan menyebabkan korsleting (arus tak hingga). Nilai otomatis dijaga minimal 1 Ω.
              </span>
            </div>

            <div class="preset-row" aria-label="Preset Hambatan">
              <button type="button" class="btn-chip" data-r="5">5 Ω</button>
              <button type="button" class="btn-chip" data-r="10">10 Ω</button>
              <button type="button" class="btn-chip" data-r="20">20 Ω</button>
              <button type="button" class="btn-chip" data-r="50">50 Ω</button>
            </div>
          </div>

          <!-- Tombol Catat Data & Reset -->
          <div class="action-buttons">
            <button type="button" class="btn btn-primary" id="recordBtn">
              <span>📊</span> Catat Data ke Grafik
            </button>
            <button type="button" class="btn btn-secondary" id="resetBtn" title="Kembalikan ke pengaturan awal">
              Reset
            </button>
          </div>
          <div class="toast-msg" id="toastMsg">Data percobaan berhasil dicatat ke grafik & tabel!</div>
        </div>

        <!-- PANEL KANAN: VISUALISASI RANGKAIAN, METRIK & ANALISIS -->
        <div class="sim-stage">
          <!-- Kanvas Rangkaian SVG Interaktif -->
          <div class="circuit-wrapper">
            <div class="circuit-topbar">
              <button
                type="button"
                id="switchToggleBtn"
                class="switch-pill is-on"
                aria-pressed="true"
                title="Klik untuk membuka atau menutup sakelar"
              >
                <span id="switchStatusIcon">🟢</span>
                <span id="switchStatusText">Sakelar: TERTUTUP (ON)</span>
              </button>

              <div class="flow-legend">
                <span><i class="legend-dot"></i>Arah Arus Konvensional (+ ke −)</span>
              </div>
            </div>

            <svg
              id="circuitSvg"
              class="circuit-svg-container"
              viewBox="0 0 680 340"
              role="img"
              aria-label="Diagram Rangkaian Listrik Seri Hukum Ohm"
            >
              <defs>
                <!-- Efek Cahaya Lampu -->
                <radialGradient id="bulbGlowGrad" cx="50%" cy="50%" r="50%">
                  <stop offset="0%" stop-color="#fde047" stop-opacity="0.95" />
                  <stop offset="45%" stop-color="#facc15" stop-opacity="0.45" />
                  <stop offset="100%" stop-color="#facc15" stop-opacity="0" />
                </radialGradient>
              </defs>

              <!-- Pendaran Cahaya Lampu (Dinamis berdasarkan arus) -->
              <circle id="bulbGlow" cx="520" cy="70" r="68" fill="url(#bulbGlowGrad)" opacity="0.4" />

              <!-- Jalur Kabel Utama (Loop Persegi Panjang) -->
              <!-- Kiri (Baterai): x=110, Atas: y=70, Kanan: x=570, Bawah: y=265 -->
              <!-- Segmen Kabel Kiri Atas -->
              <path
                d="M 110 125 L 110 70 L 215 70"
                fill="none"
                stroke="#334155"
                stroke-width="5"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <!-- Segmen Kabel Tengah Atas (Antara Sakelar dan Lampu) -->
              <path
                d="M 285 70 L 485 70"
                fill="none"
                stroke="#334155"
                stroke-width="5"
                stroke-linecap="round"
              />
              <!-- Segmen Kabel Kanan (Dari Lampu ke Bawah) -->
              <path
                d="M 555 70 L 570 70 L 570 265 L 445 265"
                fill="none"
                stroke="#334155"
                stroke-width="5"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <!-- Segmen Kabel Bawah Tengah (Antara Resistor dan Amperemeter) -->
              <path
                d="M 325 265 L 255 265"
                fill="none"
                stroke="#334155"
                stroke-width="5"
                stroke-linecap="round"
              />
              <!-- Segmen Kabel Kiri Bawah (Dari Amperemeter ke Baterai) -->
              <path
                d="M 175 265 L 110 265 L 110 215"
                fill="none"
                stroke="#334155"
                stroke-width="5"
                stroke-linecap="round"
                stroke-linejoin="round"
              />

              <!-- Jalur Panduan Animasi Muatan (Invisible Path) -->
              <path
                id="chargeLoopPath"
                d="M 110 125 L 110 70 L 570 70 L 570 265 L 110 265 L 110 215"
                fill="none"
                stroke="none"
              />

              <!-- Layer Titik-Titik Arus Listrik (Diisi via JS) -->
              <g id="chargeParticlesLayer"></g>

              <!-- ============================================================
                   KOMPONEN 1: SUMBER TEGANGAN / BATERAI (Kiri, x=110, y=170)
                   ============================================================ -->
              <g id="batteryComponent">
                <rect x="62" y="122" width="96" height="96" rx="12" fill="#eff6ff" stroke="#bfdbfe" stroke-width="1.5" />
                <!-- Kutub Positif (+) Garis Panjang -->
                <line x1="84" y1="145" x2="136" y2="145" stroke="#2563eb" stroke-width="5" stroke-linecap="round" />
                <text x="142" y="142" fill="#2563eb" font-size="14" font-weight="800">+</text>
                <!-- Kutub Negatif (-) Garis Pendek Tebal -->
                <line x1="94" y1="163" x2="126" y2="163" stroke="#0f172a" stroke-width="6" stroke-linecap="round" />
                <!-- Sel Kedua Simbol Baterai -->
                <line x1="84" y1="181" x2="136" y2="181" stroke="#2563eb" stroke-width="5" stroke-linecap="round" />
                <line x1="94" y1="199" x2="126" y2="199" stroke="#0f172a" stroke-width="6" stroke-linecap="round" />
                <text x="143" y="206" fill="#475569" font-size="15" font-weight="800">−</text>

                <!-- Label Nilai Tegangan -->
                <rect x="44" y="224" width="132" height="24" rx="6" fill="#2563eb" />
                <text id="svgVoltageLabel" x="110" y="240" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">
                  V = 6.0 Volt
                </text>
              </g>

              <!-- ============================================================
                   KOMPONEN 2: SAKELAR INTERAKTIF (Atas Kiri, x=215..285, y=70)
                   ============================================================ -->
              <g id="svgSwitch" style="cursor: pointer;" role="button" tabindex="0" aria-label="Sakelar Rangkaian">
                <rect x="205" y="34" width="90" height="54" rx="10" fill="transparent" />
                <!-- Terminal Kiri & Kanan -->
                <circle cx="215" cy="70" r="6" fill="#ffffff" stroke="#0f172a" stroke-width="3" />
                <circle cx="285" cy="70" r="6" fill="#ffffff" stroke="#0f172a" stroke-width="3" />
                <!-- Tuas Sakelar -->
                <line
                  id="switchBlade"
                  x1="215"
                  y1="70"
                  x2="285"
                  y2="70"
                  stroke="#10b981"
                  stroke-width="5"
                  stroke-linecap="round"
                />
                <text x="250" y="34" text-anchor="middle" fill="#475569" font-size="11.5" font-weight="700">
                  Sakelar (Klik)
                </text>
              </g>

              <!-- ============================================================
                   KOMPONEN 3: LAMPU PIJAR INDIKATOR (Atas Kanan, x=520, y=70)
                   ============================================================ -->
              <g id="bulbComponent">
                <!-- Bola Kaca Lampu -->
                <circle
                  id="bulbGlass"
                  cx="520"
                  cy="70"
                  r="30"
                  fill="#fef9c3"
                  stroke="#475569"
                  stroke-width="3"
                />
                <!-- Filamen Kawat di Dalam Lampu -->
                <path
                  d="M 505 70 L 512 58 L 520 72 L 528 58 L 535 70"
                  fill="none"
                  stroke="#d97706"
                  stroke-width="2.5"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
                <text x="520" y="28" text-anchor="middle" fill="#475569" font-size="11.5" font-weight="700">
                  Lampu Indikator
                </text>
              </g>

              <!-- ============================================================
                   KOMPONEN 4: RESISTOR / HAMBATAN (Bawah Kanan, x=325..445, y=265)
                   ============================================================ -->
              <g id="resistorComponent">
                <!-- Badan Resistor -->
                <rect
                  x="325"
                  y="245"
                  width="120"
                  height="40"
                  rx="10"
                  fill="#fffbeb"
                  stroke="#f59e0b"
                  stroke-width="3"
                />
                <!-- Pita Warna Dekoratif Resistor -->
                <rect x="345" y="247" width="8" height="36" fill="#ef4444" />
                <rect x="365" y="247" width="8" height="36" fill="#2563eb" />
                <rect x="385" y="247" width="8" height="36" fill="#10b981" />
                <rect x="415" y="247" width="8" height="36" fill="#d97706" />

                <!-- Label Nilai Hambatan -->
                <rect x="325" y="294" width="120" height="24" rx="6" fill="#f59e0b" />
                <text id="svgResistanceLabel" x="385" y="310" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700">
                  R = 10 Ω
                </text>
              </g>

              <!-- ============================================================
                   KOMPONEN 5: AMPEREMETER DIGITAL (Bawah Kiri, x=215, y=265)
                   ============================================================ -->
              <g id="ammeterComponent">
                <circle cx="215" cy="265" r="36" fill="#ecfdf5" stroke="#10b981" stroke-width="3.5" />
                <text x="215" y="253" text-anchor="middle" fill="#047857" font-size="11" font-weight="800">
                  AMPEREMETER
                </text>
                <text id="svgCurrentLabel" x="215" y="274" text-anchor="middle" fill="#0f172a" font-size="14" font-weight="800">
                  0.60 A
                </text>
                <text x="215" y="316" text-anchor="middle" fill="#475569" font-size="11.5" font-weight="700">
                  Pengukur Arus (I)
                </text>
              </g>
            </svg>
          </div>

          <!-- 3 Kartu Metrik Utama (V, R, I) -->
          <div class="metrics-grid">
            <div class="metric-card v-card">
              <div class="metric-label">Tegangan Listrik (V)</div>
              <div class="metric-value" id="displayV">6.0 V</div>
              <div class="metric-sub" id="subV">Sumber energi listrik</div>
            </div>

            <div class="metric-card r-card">
              <div class="metric-label">Hambatan (R)</div>
              <div class="metric-value" id="displayR">10 Ω</div>
              <div class="metric-sub" id="subR">Penghambat aliran arus</div>
            </div>

            <div class="metric-card i-card">
              <div class="metric-label">Kuat Arus (I = V/R)</div>
              <div class="metric-value" id="displayI">0.60 A</div>
              <div class="metric-sub" id="subI">Setara dengan 600 mA</div>
            </div>
          </div>

          <!-- Panel Penjelasan Hasil Percobaan Dinamis -->
          <div class="explanation-box" aria-live="polite">
            <div class="explanation-header">
              <span>🔬</span> Analisis & Penjelasan Hasil Percobaan
            </div>
            <p class="explanation-text" id="experimentExplanation">
              Dengan tegangan <strong>6.0 V</strong> dan hambatan <strong>10 Ω</strong>, kuat arus listrik yang mengalir adalah <strong>0.60 A</strong>. Lampu menyala sedang dan muatan mengalir stabil.
            </p>
            <div class="explanation-formula-pill" id="experimentCalcStep">
              Perhitungan: I = 6.0 V / 10 Ω = 0.60 A (600 mA)
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         BAGIAN 3: GRAFIK HUBUNGAN V DAN I & TABEL PENGAMATAN
         ====================================================================== -->
    <section id="grafik" class="card">
      <div class="section-header">
        <span class="badge badge-green">Analisis Data & Grafik</span>
        <h2 class="section-title">Grafik Hubungan Tegangan (V) dan Kuat Arus (I)</h2>
        <p class="section-subtitle">
          Amati bagaimana grafik membentuk garis lurus (linear) ketika nilai hambatan (R) dijaga tetap.
        </p>
      </div>

      <div class="graph-section-grid">
        <!-- Grafik Kartesius Canvas Murni -->
        <div>
          <div class="canvas-container">
            <canvas id="viChart" aria-label="Grafik Hubungan Tegangan terhadap Kuat Arus"></canvas>
          </div>
          <div class="graph-note" id="graphInsight">
            <strong>💡 Kesimpulan Grafik:</strong> Pada hambatan tetap <strong>R = 10 Ω</strong>, garis grafik berbentuk <strong>lurus miring ke atas</strong> melewati titik (0,0). Ini membuktikan bahwa <em>kuat arus (I) berbanding lurus dengan tegangan (V)</em>.
          </div>
        </div>

        <!-- Tabel Data Percobaan Siswa -->
        <div>
          <div class="table-header-row">
            <div>
              <h3 style="font-size: 1rem; font-weight: 800;">Tabel Data Pengamatan</h3>
              <span style="font-size: 0.78rem; color: var(--text-secondary);">Klik "Catat Data ke Grafik" di atas untuk menambah baris</span>
            </div>
            <button type="button" class="btn-chip" id="clearTableBtn">Hapus Semua</button>
          </div>

          <div class="table-wrapper">
            <table>
              <thead>
                <tr>
                  <th>No</th>
                  <th>V (Volt)</th>
                  <th>R (Ω)</th>
                  <th>I (Ampere)</th>
                  <th>Aksi</th>
                </tr>
              </thead>
              <tbody id="dataTableBody">
                <!-- Diisi melalui JavaScript -->
              </tbody>
            </table>
            <div class="empty-table-msg" id="emptyTableMsg">
              Belum ada data yang dicatat. Ubah tegangan/hambatan lalu klik <strong>"Catat Data ke Grafik"</strong> untuk memplot titik pada grafik!
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         BAGIAN 4: KUIS INTERAKTIF (5 SOAL PILIHAN GANDA)
         ====================================================================== -->
    <section id="kuis" class="card">
      <div class="section-header">
        <span class="badge">Evaluasi Pemahaman</span>
        <h2 class="section-title">Kuis Interaktif Hukum Ohm (5 Soal)</h2>
        <p class="section-subtitle">
          Uji pemahamanmu tentang konsep dan perhitungan Hukum Ohm. Pilih salah satu jawaban pada setiap soal untuk melihat pembahasan langsung.
        </p>
      </div>

      <div class="quiz-progress-bar" aria-hidden="true">
        <div class="quiz-progress-fill" id="quizProgressFill"></div>
      </div>

      <div class="quiz-list" id="quizContainer">
        <!-- 5 Soal dirender otomatis oleh JavaScript -->
      </div>

      <div class="quiz-summary-bar">
        <div class="score-display">
          Skor Kamu: <span id="quizScoreText">0 / 5</span>
          <span class="score-badge" id="quizGradeBadge">Nilai: 0</span>
        </div>
        <button type="button" class="btn btn-secondary" id="resetQuizBtn">
          🔄 Ulangi Kuis
        </button>
      </div>
    </section>
  </main>

  <footer>
    <p>
      <strong>Laboratorium Maya Hukum Ohm</strong> — Media Pembelajaran Interaktif IPA SMP • Dibuat dengan HTML, CSS &amp; JavaScript Murni.
    </p>
  </footer>

  <!-- ========================================================================
       JAVASCRIPT MURNI (LOGIKA SIMULASI, ANIMASI, GRAFIK CANVAS & KUIS)
       ======================================================================== -->
  <script>
    (function () {
      'use strict';

      /* ======================================================================
         1. STATE APLIKASI
         ====================================================================== */
      const state = {
        voltage: 6.0,       // Volt (0 - 24)
        resistance: 10,     // Ohm (1 - 100, wajib > 0)
        switchClosed: true, // Status sakelar (true = ON/tertutup, false = OFF/terbuka)
        recordedData: [     // Beberapa data contoh awal agar grafik langsung informatif
          { v: 3.0, r: 10, i: 0.3 },
          { v: 6.0, r: 10, i: 0.6 },
          { v: 12.0, r: 10, i: 1.2 }
        ],
        quizAnswers: {}     // Menyimpan indeks jawaban user untuk setiap soal
      };

      /* ======================================================================
         2. REFERENSI ELEMEN DOM
         ====================================================================== */
      const voltageInput = document.getElementById('voltageInput');
      const voltageSlider = document.getElementById('voltageSlider');
      const resistanceInput = document.getElementById('resistanceInput');
      const resistanceSlider = document.getElementById('resistanceSlider');
      const resistanceWrap = document.getElementById('resistanceWrap');
      const resistanceAlert = document.getElementById('resistanceAlert');
      const resistanceAlertText = document.getElementById('resistanceAlertText');

      const recordBtn = document.getElementById('recordBtn');
      const resetBtn = document.getElementById('resetBtn');
      const toastMsg = document.getElementById('toastMsg');

      const switchToggleBtn = document.getElementById('switchToggleBtn');
      const switchStatusIcon = document.getElementById('switchStatusIcon');
      const switchStatusText = document.getElementById('switchStatusText');
      const svgSwitch = document.getElementById('svgSwitch');
      const switchBlade = document.getElementById('switchBlade');

      const svgVoltageLabel = document.getElementById('svgVoltageLabel');
      const svgResistanceLabel = document.getElementById('svgResistanceLabel');
      const svgCurrentLabel = document.getElementById('svgCurrentLabel');
      const bulbGlow = document.getElementById('bulbGlow');
      const bulbGlass = document.getElementById('bulbGlass');

      const displayV = document.getElementById('displayV');
      const subV = document.getElementById('subV');
      const displayR = document.getElementById('displayR');
      const displayI = document.getElementById('displayI');
      const subI = document.getElementById('subI');
      const experimentExplanation = document.getElementById('experimentExplanation');
      const experimentCalcStep = document.getElementById('experimentCalcStep');

      const viChartCanvas = document.getElementById('viChart');
      const graphInsight = document.getElementById('graphInsight');
      const dataTableBody = document.getElementById('dataTableBody');
      const emptyTableMsg = document.getElementById('emptyTableMsg');
      const clearTableBtn = document.getElementById('clearTableBtn');

      /* ======================================================================
         3. LOGIKA SEGITIGA RUMUS INTERAKTIF
         ====================================================================== */
      const formulaDetails = {
        V: {
          main: 'V = I × R',
          desc: 'Tegangan = Kuat Arus dikali Hambatan'
        },
        I: {
          main: 'I = V / R',
          desc: 'Kuat Arus = Tegangan dibagi Hambatan'
        },
        R: {
          main: 'R = V / I',
          desc: 'Hambatan = Tegangan dibagi Kuat Arus'
        }
      };

      const formulaReadout = document.getElementById('formulaReadout');
      ['V', 'I', 'R'].forEach((symbol) => {
        const zone = document.getElementById('tri-' + symbol);
        const activateFormula = () => {
          formulaReadout.innerHTML = `
            <div class="formula-main">${formulaDetails[symbol].main}</div>
            <div class="formula-desc">${formulaDetails[symbol].desc}</div>
          `;
        };
        zone.addEventListener('click', activateFormula);
        zone.addEventListener('keydown', (e) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            activateFormula();
          }
        });
      });

      /* ======================================================================
         4. VALIDASI INPUT & PERHITUNGAN HUKUM OHM (I = V / R)
         ====================================================================== */
      function showValidationAlert(message) {
        resistanceAlertText.textContent = message;
        resistanceWrap.classList.add('invalid');
        resistanceAlert.classList.add('show');
      }

      function hideValidationAlert() {
        resistanceWrap.classList.remove('invalid');
        resistanceAlert.classList.remove('show');
      }

      function setVoltage(rawVal) {
        let v = parseFloat(rawVal);
        if (isNaN(v)) v = 0;
        if (v < 0) v = 0;
        if (v > 24) v = 24;
        state.voltage = v;
        voltageInput.value = v;
        voltageSlider.value = v;
        updateSimulation();
      }

      function setResistance(rawVal, fromTyping = false) {
        // Izinkan kotak input sementara kosong saat siswa sedang mengetik ulang
        if (fromTyping && rawVal === '') {
          showValidationAlert(
            'Hambatan (R) tidak boleh kosong atau bernilai 0 Ω. Masukkan angka antara 1 Ω hingga 100 Ω.'
          );
          return;
        }

        let r = parseFloat(rawVal);

        // Validasi ketat: R wajib > 0
        if (isNaN(r) || r <= 0) {
          showValidationAlert(
            'Peringatan Ilmiah: Hambatan (R) harus lebih besar dari nol (R > 0 Ω)! Jika R = 0, terjadi pembagian dengan nol (I = V / 0) yang menyebabkan hubung singkat (korsleting). Nilai diatur ke batas aman 1 Ω.'
          );
          state.resistance = 1;
          resistanceSlider.value = 1;
          if (!fromTyping) {
            resistanceInput.value = 1;
          }
          updateSimulation();
          return;
        }

        if (r > 100) {
          r = 100;
          resistanceInput.value = 100;
        }

        hideValidationAlert();
        state.resistance = r;
        resistanceSlider.value = r;
        if (!fromTyping) {
          resistanceInput.value = r;
        }
        updateSimulation();
      }

      // Event Listener Tegangan
      voltageSlider.addEventListener('input', (e) => setVoltage(e.target.value));
      voltageInput.addEventListener('input', (e) => setVoltage(e.target.value));
      voltageInput.addEventListener('blur', () => {
        voltageInput.value = state.voltage;
      });

      // Event Listener Hambatan
      resistanceSlider.addEventListener('input', (e) => setResistance(e.target.value, false));
      resistanceInput.addEventListener('input', (e) => setResistance(e.target.value, true));
      resistanceInput.addEventListener('blur', () => {
        // Pastikan saat keluar dari kolom ketik, nilai valid tampil rapi
        if (parseFloat(resistanceInput.value) <= 0 || isNaN(parseFloat(resistanceInput.value))) {
          resistanceInput.value = state.resistance;
        }
        // Sembunyikan alert setelah 4 detik agar tidak mengganggu permanen
        setTimeout(hideValidationAlert, 3500);
      });

      // Tombol Preset Cepat
      document.querySelectorAll('[data-v]').forEach((btn) => {
        btn.addEventListener('click', () => setVoltage(btn.getAttribute('data-v')));
      });
      document.querySelectorAll('[data-r]').forEach((btn) => {
        btn.addEventListener('click', () => {
          hideValidationAlert();
          setResistance(btn.getAttribute('data-r'), false);
        });
      });

      // Sakelar ON / OFF
      function toggleSwitch() {
        state.switchClosed = !state.switchClosed;
        updateSimulation();
      }
      switchToggleBtn.addEventListener('click', toggleSwitch);
      svgSwitch.addEventListener('click', toggleSwitch);
      svgSwitch.addEventListener('keydown', (e) => {
        if (e.key === 'Enter' || e.key === ' ') {
          e.preventDefault();
          toggleSwitch();
        }
      });

      // Hitung Kuat Arus Saat Ini
      function getCurrentAmpere() {
        if (!state.switchClosed || state.voltage <= 0) return 0;
        return state.voltage / state.resistance;
      }

      /* ======================================================================
         5. PEMBARUAN VISUALISASI RANGKAIAN & ANALISIS DINAMIS
         ====================================================================== */
      function updateSimulation() {
        const V = state.voltage;
        const R = state.resistance;
        const I = getCurrentAmpere(); // Ampere
        const mA = I * 1000;          // miliampere

        // 1. Update label pada diagram SVG
        svgVoltageLabel.textContent = `V = ${V.toFixed(1)} Volt`;
        svgResistanceLabel.textContent = `R = ${R} Ω`;
        svgCurrentLabel.textContent = `${I.toFixed(2)} A`;

        // 2. Update tampilan Sakelar
        if (state.switchClosed) {
          switchToggleBtn.classList.remove('is-off');
          switchToggleBtn.classList.add('is-on');
          switchToggleBtn.setAttribute('aria-pressed', 'true');
          switchStatusIcon.textContent = '🟢';
          switchStatusText.textContent = 'Sakelar: TERTUTUP (ON)';
          switchBlade.setAttribute('x2', '285');
          switchBlade.setAttribute('y2', '70');
          switchBlade.setAttribute('stroke', '#10b981');
        } else {
          switchToggleBtn.classList.remove('is-on');
          switchToggleBtn.classList.add('is-off');
          switchToggleBtn.setAttribute('aria-pressed', 'false');
          switchStatusIcon.textContent = '🔴';
          switchStatusText.textContent = 'Sakelar: TERBUKA (OFF)';
          switchBlade.setAttribute('x2', '275');
          switchBlade.setAttribute('y2', '42');
          switchBlade.setAttribute('stroke', '#ef4444');
        }

        // 3. Update Kecerahan Lampu Indikator
        // Maksimum teoritis I = 24V / 1Ω = 24A, untuk skala visual SMP kita normalisasi sekitar 0 - 2.4A
        const brightnessRatio = Math.min(I / 2.4, 1);
        if (I <= 0) {
          bulbGlow.setAttribute('opacity', '0');
          bulbGlass.setAttribute('fill', '#f1f5f9');
        } else {
          bulbGlow.setAttribute('opacity', (0.2 + brightnessRatio * 0.8).toFixed(2));
          bulbGlow.setAttribute('r', (45 + brightnessRatio * 48).toFixed(1));
          // Interpolasi warna kuning lembut ke kuning terang menyala
          const lightness = Math.round(92 - brightnessRatio * 34);
          bulbGlass.setAttribute('fill', `hsl(48, 98%, ${lightness}%)`);
        }

        // 4. Update 3 Kartu Metrik
        displayV.textContent = `${V.toFixed(1)} V`;
        subV.textContent = V === 0 ? 'Tidak ada beda potensial' : `Setara ${(V / 1.5).toFixed(1)} baterai 1.5V`;

        displayR.textContent = `${R} Ω`;

        displayI.textContent = `${I.toFixed(2)} A`;
        subI.textContent = `Setara dengan ${Math.round(mA).toLocaleString('id-ID')} mA`;

        // 5. Update Panel Penjelasan Hasil Percobaan Dinamis
        updateDynamicExplanation(V, R, I, mA);

        // 6. Gambar ulang Grafik V-I agar titik aktif & garis kemiringan ter-update
        drawVIChart();
      }

      function updateDynamicExplanation(V, R, I, mA) {
        if (!state.switchClosed) {
          experimentExplanation.innerHTML =
            '<strong>Rangkaian Terbuka (Sakelar OFF):</strong> Meskipun baterai memiliki tegangan <strong>' +
            V.toFixed(1) +
            ' V</strong>, jalur rangkaian terputus sehingga muatan listrik tidak dapat mengalir. Kuat arus bernilai <strong>0 A</strong> dan lampu padam.';
          experimentCalcStep.textContent = 'Status: Rangkaian Terputus → I = 0.00 A';
          return;
        }

        if (V === 0) {
          experimentExplanation.innerHTML =
            '<strong>Tegangan Nol (0 V):</strong> Tidak ada beda potensial listrik dari sumber baterai untuk mendorong elektron melewati hambatan <strong>' +
            R +
            ' Ω</strong>. Akibatnya tidak ada arus yang mengalir (<strong>0 A</strong>) dan lampu padam.';
          experimentCalcStep.textContent = `Perhitungan: I = 0 V / ${R} Ω = 0.00 A`;
          return;
        }

        let lampDesc = '';
        if (I < 0.25) {
          lampDesc = 'lampu menyala <strong>redup</strong> karena arus yang mengalir kecil';
        } else if (I < 1.0) {
          lampDesc = 'lampu menyala <strong>terang sedang</strong> dan aliran muatan berjalan stabil';
        } else {
          lampDesc = 'lampu menyala <strong>sangat terang</strong> karena aliran muatan listrik sangat deras';
        }

        let relationHint = '';
        if (R <= 10) {
          relationHint = 'Hambatan tergolong kecil sehingga arus mudah mengalir.';
        } else if (R >= 50) {
          relationHint = 'Hambatan cukup besar sehingga menahan laju aliran arus listrik.';
        } else {
          relationHint = 'Jika tegangan diperbesar pada hambatan tetap ini, kuat arus akan ikut naik secara sebanding.';
        }

        experimentExplanation.innerHTML =
          `Pada tegangan <strong>${V.toFixed(1)} V</strong> dan hambatan <strong>${R} Ω</strong>, ` +
          `kuat arus listrik yang terbaca di amperemeter adalah <strong>${I.toFixed(2)} A</strong> (${Math.round(mA)} mA). ` +
          `Pada kondisi ini, ${lampDesc}. ${relationHint}`;

        experimentCalcStep.textContent = `Rumus: I = V / R  →  I = ${V.toFixed(1)} V / ${R} Ω = ${I.toFixed(2)} A`;
      }

      /* ======================================================================
         6. ANIMASI ALIRAN MUATAN LISTRIK PADA KABEL SVG
         ====================================================================== */
      const chargeLoopPath = document.getElementById('chargeLoopPath');
      const chargeParticlesLayer = document.getElementById('chargeParticlesLayer');
      const totalPathLength = chargeLoopPath.getTotalLength();
      const particleCount = 18;
      const particles = [];

      // Buat 18 titik muatan di sepanjang loop kabel
      for (let idx = 0; idx < particleCount; idx++) {
        const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
        circle.setAttribute('r', '4.2');
        circle.setAttribute('fill', '#f59e0b');
        circle.setAttribute('stroke', '#ffffff');
        circle.setAttribute('stroke-width', '1.2');
        chargeParticlesLayer.appendChild(circle);

        particles.push({
          el: circle,
          offset: (idx / particleCount) * totalPathLength
        });
      }

      let lastFrameTime = performance.now();

      function animateCharges(now) {
        const dt = (now - lastFrameTime) / 1000; // detik
        lastFrameTime = now;

        const I = getCurrentAmpere();
        // Kecepatan piksel/detik proporsional terhadap kuat arus I (dibatasi agar tetap nyaman dilihat mata)
        const speed = I > 0 ? Math.min(35 + I * 130, 480) : 0;

        for (let idx = 0; idx < particles.length; idx++) {
          const p = particles[idx];
          if (speed > 0) {
            p.offset = (p.offset + speed * dt) % totalPathLength;
            p.el.setAttribute('opacity', '1');
          } else {
            p.el.setAttribute('opacity', '0.35');
          }

          const pt = chargeLoopPath.getPointAtLength(p.offset);
          p.el.setAttribute('cx', pt.x.toFixed(1));
          p.el.setAttribute('cy', pt.y.toFixed(1));
        }

        requestAnimationFrame(animateCharges);
      }

      /* ======================================================================
         7. PENCATATAN DATA & TABEL PENGAMATAN
         ====================================================================== */
      function renderTable() {
        dataTableBody.innerHTML = '';

        if (state.recordedData.length === 0) {
          emptyTableMsg.style.display = 'block';
          return;
        }

        emptyTableMsg.style.display = 'none';
        state.recordedData.forEach((row, index) => {
          const tr = document.createElement('tr');
          tr.innerHTML = `
            <td>${index + 1}</td>
            <td><strong>${row.v.toFixed(1)} V</strong></td>
            <td>${row.r} Ω</td>
            <td style="color: #047857; font-weight: 700;">${row.i.toFixed(2)} A</td>
            <td>
              <button type="button" class="btn-delete-row" data-del="${index}" title="Hapus baris">✕</button>
            </td>
          `;
          dataTableBody.appendChild(tr);
        });

        // Event hapus per baris
        dataTableBody.querySelectorAll('[data-del]').forEach((btn) => {
          btn.addEventListener('click', () => {
            const idx = parseInt(btn.getAttribute('data-del'), 10);
            state.recordedData.splice(idx, 1);
            renderTable();
            drawVIChart();
          });
        });
      }

      let toastTimer = null;
      recordBtn.addEventListener('click', () => {
        const currentI = state.voltage / state.resistance;
        state.recordedData.push({
          v: state.voltage,
          r: state.resistance,
          i: currentI
        });
        renderTable();
        drawVIChart();

        toastMsg.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toastMsg.classList.remove('show');
        }, 2500);
      });

      resetBtn.addEventListener('click', () => {
        hideValidationAlert();
        state.switchClosed = true;
        setVoltage(6.0);
        setResistance(10, false);
      });

      clearTableBtn.addEventListener('click', () => {
        state.recordedData = [];
        renderTable();
        drawVIChart();
      });

      /* ======================================================================
         8. GRAFIK KARTESIUS V vs I (HTML5 CANVAS MURNI)
         ====================================================================== */
      function drawVIChart() {
        const dpr = window.devicePixelRatio || 1;
        const rect = viChartCanvas.getBoundingClientRect();
        const width = rect.width || 560;
        const height = 330;

        viChartCanvas.width = width * dpr;
        viChartCanvas.height = height * dpr;

        const ctx = viChartCanvas.getContext('2d');
        ctx.scale(dpr, dpr);
        ctx.clearRect(0, 0, width, height);

        // Margin area plot
        const padLeft = 58;
        const padRight = 24;
        const padTop = 26;
        const padBottom = 48;
        const plotW = width - padLeft - padRight;
        const plotH = height - padTop - padBottom;

        // Skala Sumbu X (Tegangan V: 0 sampai 24 V)
        const maxV = 24;

        // Skala Sumbu Y (Kuat Arus I: menyesuaikan agar kurva R saat ini & titik tercatat muat rapi)
        const theoreticalMaxI = maxV / state.resistance;
        let maxRecordedI = 0;
        state.recordedData.forEach((d) => {
          if (d.i > maxRecordedI) maxRecordedI = d.i;
        });
        // Pilih batas atas Y yang bersih dan proporsional
        let maxI = Math.max(theoreticalMaxI, maxRecordedI, 1.2);
        if (maxI > 6) maxI = Math.ceil(maxI / 2) * 2;
        else maxI = Math.ceil(maxI * 2) / 2;

        const toX = (v) => padLeft + (v / maxV) * plotW;
        const toY = (i) => padTop + plotH - (i / maxI) * plotH;

        // 1. Gambar Grid & Label Sumbu
        ctx.strokeStyle = '#e2e8f0';
        ctx.lineWidth = 1;
        ctx.font = '600 11px "Plus Jakarta Sans", sans-serif';
        ctx.fillStyle = '#64748b';

        // Grid Horizontal (Sumbu Y: Kuat Arus I)
        const ySteps = 5;
        for (let s = 0; s <= ySteps; s++) {
          const valI = (maxI / ySteps) * s;
          const y = toY(valI);

          ctx.beginPath();
          ctx.moveTo(padLeft, y);
          ctx.lineTo(padLeft + plotW, y);
          ctx.stroke();

          ctx.textAlign = 'right';
          ctx.textBaseline = 'middle';
          ctx.fillText(valI.toFixed(2) + ' A', padLeft - 8, y);
        }

        // Grid Vertikal (Sumbu X: Tegangan V)
        const vTicks = [0, 4, 8, 12, 16, 20, 24];
        vTicks.forEach((valV) => {
          const x = toX(valV);
          ctx.beginPath();
          ctx.moveTo(x, padTop);
          ctx.lineTo(x, padTop + plotH);
          ctx.stroke();

          ctx.textAlign = 'center';
          ctx.textBaseline = 'top';
          ctx.fillText(valV + ' V', x, padTop + plotH + 8);
        });

        // Garis Sumbu Utama X dan Y
        ctx.strokeStyle = '#94a3b8';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(padLeft, padTop);
        ctx.lineTo(padLeft, padTop + plotH);
        ctx.lineTo(padLeft + plotW, padTop + plotH);
        ctx.stroke();

        // Judul Sumbu X & Y
        ctx.fillStyle = '#0f172a';
        ctx.font = '700 12px "Plus Jakarta Sans", sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('Tegangan Listrik, V (Volt)', padLeft + plotW / 2, height - 14);

        ctx.save();
        ctx.translate(15, padTop + plotH / 2);
        ctx.rotate(-Math.PI / 2);
        ctx.fillText('Kuat Arus, I (Ampere)', 0, 0);
        ctx.restore();

        // 2. Gambar Garis Linear Teoretis untuk Hambatan Tetap Saat Ini (I = V / R)
        ctx.save();
        ctx.beginPath();
        ctx.rect(padLeft, padTop, plotW, plotH);
        ctx.clip();

        ctx.strokeStyle = '#2563eb';
        ctx.lineWidth = 2.5;
        ctx.setLineDash([6, 4]);
        ctx.beginPath();
        ctx.moveTo(toX(0), toY(0));
        ctx.lineTo(toX(maxV), toY(maxV / state.resistance));
        ctx.stroke();
        ctx.restore();

        // 3. Gambar Titik-Titik Data yang Dicatat Siswa
        state.recordedData.forEach((pt) => {
          if (pt.i <= maxI && pt.v <= maxV) {
            const px = toX(pt.v);
            const py = toY(pt.i);

            ctx.beginPath();
            ctx.arc(px, py, 5.5, 0, Math.PI * 2);
            ctx.fillStyle = '#10b981';
            ctx.fill();
            ctx.strokeStyle = '#ffffff';
            ctx.lineWidth = 2;
            ctx.stroke();
          }
        });

        // 4. Gambar Titik Posisi Percobaan Saat Ini (Real-time)
        const activeI = state.voltage / state.resistance;
        const curX = toX(state.voltage);
        const curY = toY(activeI);

        // Garis bantu putus-putus ke sumbu X dan Y
        ctx.save();
        ctx.strokeStyle = '#f59e0b';
        ctx.lineWidth = 1.2;
        ctx.setLineDash([3, 3]);
        ctx.beginPath();
        ctx.moveTo(curX, padTop + plotH);
        ctx.lineTo(curX, curY);
        ctx.lineTo(padLeft, curY);
        ctx.stroke();
        ctx.restore();

        // Lingkaran indikator aktif
        ctx.beginPath();
        ctx.arc(curX, curY, 7.5, 0, Math.PI * 2);
        ctx.fillStyle = '#f59e0b';
        ctx.fill();
        ctx.strokeStyle = '#ffffff';
        ctx.lineWidth = 2.5;
        ctx.stroke();

        // Legenda Mini di Pojok Kiri Atas Grafik
        ctx.fillStyle = 'rgba(255, 255, 255, 0.9)';
        ctx.fillRect(padLeft + 10, padTop + 8, 205, 58);
        ctx.strokeStyle = '#e2e8f0';
        ctx.lineWidth = 1;
        ctx.strokeRect(padLeft + 10, padTop + 8, 205, 58);

        ctx.font = '600 11px "Plus Jakarta Sans", sans-serif';
        ctx.textAlign = 'left';
        ctx.textBaseline = 'middle';

        // Item 1: Garis R tetap
        ctx.strokeStyle = '#2563eb';
        ctx.setLineDash([4, 3]);
        ctx.beginPath();
        ctx.moveTo(padLeft + 18, padTop + 22);
        ctx.lineTo(padLeft + 36, padTop + 22);
        ctx.stroke();
        ctx.setLineDash([]);
        ctx.fillStyle = '#1e293b';
        ctx.fillText(`Kurva Teoretis (R = ${state.resistance} Ω)`, padLeft + 42, padTop + 22);

        // Item 2: Posisi Aktif
        ctx.fillStyle = '#f59e0b';
        ctx.beginPath();
        ctx.arc(padLeft + 27, padTop + 38, 4.5, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#1e293b';
        ctx.fillText(`Posisi Saat Ini (${state.voltage}V, ${activeI.toFixed(2)}A)`, padLeft + 42, padTop + 38);

        // Item 3: Titik Tercatat
        ctx.fillStyle = '#10b981';
        ctx.beginPath();
        ctx.arc(padLeft + 27, padTop + 54, 4.5, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#1e293b';
        ctx.fillText('Data Tercatat di Tabel', padLeft + 42, padTop + 54);

        // Update catatan edukatif di bawah grafik
        graphInsight.innerHTML =
          `<strong>💡 Analisis Grafik (R = ${state.resistance} Ω):</strong> ` +
          `Garis putus-putus biru menunjukkan hubungan linear antara Tegangan (V) dan Kuat Arus (I). ` +
          `Jika hambatan diperkecil, kemiringan garis semakin curam (arus lebih besar); jika hambatan diperbesar, kemiringan garis semakin landai.`;
      }

      window.addEventListener('resize', drawVIChart);

      /* ======================================================================
         9. KUIS INTERAKTIF (5 SOAL HUKUM OHM SMP)
         ====================================================================== */
      const quizQuestions = [
        {
          question:
            'Sebuah lampu senter memiliki hambatan 6 Ω dan dihubungkan dengan baterai bertegangan 3 Volt. Berapakah kuat arus listrik yang mengalir pada lampu tersebut?',
          options: ['0,5 Ampere', '2,0 Ampere', '9,0 Ampere', '18,0 Ampere'],
          correctIndex: 0,
          explanation:
            'Gunakan rumus Hukum Ohm: I = V / R. Diketahui V = 3 V dan R = 6 Ω, maka I = 3 / 6 = 0,5 Ampere.'
        },
        {
          question:
            'Jika tegangan listrik pada suatu rangkaian diperbesar menjadi dua kali semula, sedangkan nilai hambatannya dijaga tetap, maka kuat arus listriknya akan menjadi...',
          options: [
            'Tetap sama seperti semula',
            'Setengah kali semula',
            'Dua kali lebih besar dari semula',
            'Empat kali lebih besar dari semula'
          ],
          correctIndex: 2,
          explanation:
            'Sesuai Hukum Ohm (I = V / R), kuat arus (I) berbanding lurus dengan tegangan (V) pada hambatan tetap. Jika V naik 2×, maka I juga naik 2×.'
        },
        {
          question:
            'Sebuah penghantar dialiri arus listrik sebesar 0,4 A ketika diberi tegangan 12 Volt. Berapakah besar hambatan penghantar tersebut?',
          options: ['4,8 Ω', '12,4 Ω', '30 Ω', '48 Ω'],
          correctIndex: 2,
          explanation:
            'Dari rumus V = I × R, diperoleh R = V / I. Maka R = 12 V / 0,4 A = 30 Ω.'
        },
        {
          question:
            'Pada percobaan Hukum Ohm dengan hambatan tetap (R konstan), bentuk grafik hubungan antara Tegangan (V) terhadap Kuat Arus (I) adalah...',
          options: [
            'Garis lurus mendatar sejajar sumbu mendatar',
            'Garis lurus miring ke atas melewati titik pusat (0,0)',
            'Garis melengkung turun mendekati nol',
            'Garis tegak lurus ke atas'
          ],
          correctIndex: 1,
          explanation:
            'Karena V dan I berbanding lurus pada hambatan tetap, setiap kenaikan tegangan menghasilkan kenaikan arus dengan perbandingan konstan sehingga membentuk garis lurus miring ke atas dari titik (0,0).'
        },
        {
          question:
            'Apa yang terjadi pada kuat arus listrik dan nyala lampu jika hambatan (R) pada rangkaian diperbesar sementara tegangan baterai tetap?',
          options: [
            'Kuat arus semakin besar dan lampu menyala lebih terang',
            'Kuat arus semakin kecil dan lampu menyala lebih redup',
            'Kuat arus tidak berubah dan lampu menyala tetap',
            'Kuat arus langsung menjadi nol dan lampu padam total'
          ],
          correctIndex: 1,
          explanation:
            'Kuat arus berbanding terbalik dengan hambatan (I = V / R). Semakin besar hambatan, aliran muatan listrik semakin terhambat sehingga kuat arus mengecil dan lampu meredup.'
        }
      ];

      const quizContainer = document.getElementById('quizContainer');
      const quizProgressFill = document.getElementById('quizProgressFill');
      const quizScoreText = document.getElementById('quizScoreText');
      const quizGradeBadge = document.getElementById('quizGradeBadge');
      const resetQuizBtn = document.getElementById('resetQuizBtn');

      function renderQuiz() {
        quizContainer.innerHTML = '';
        const letters = ['A', 'B', 'C', 'D'];

        quizQuestions.forEach((item, qIdx) => {
          const card = document.createElement('div');
          card.className = 'quiz-item';
          card.id = `quiz-item-${qIdx}`;

          const optionsHtml = item.options
            .map(
              (optText, optIdx) => `
              <button type="button" class="option-btn" data-q="${qIdx}" data-opt="${optIdx}">
                <span class="option-letter">${letters[optIdx]}</span>
                <span>${optText}</span>
              </button>
            `
            )
            .join('');

          card.innerHTML = `
            <div class="quiz-q-title">
              <span class="q-number">Soal ${qIdx + 1}</span>
              <span>${item.question}</span>
            </div>
            <div class="quiz-options">${optionsHtml}</div>
            <div class="quiz-feedback" id="quiz-fb-${qIdx}"></div>
          `;

          quizContainer.appendChild(card);
        });

        // Pasang event listener pilihan jawaban
        quizContainer.querySelectorAll('.option-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const qIdx = parseInt(btn.getAttribute('data-q'), 10);
            const optIdx = parseInt(btn.getAttribute('data-opt'), 10);
            handleQuizAnswer(qIdx, optIdx);
          });
        });

        updateQuizScore();
      }

      function handleQuizAnswer(qIdx, selectedOptIdx) {
        // Cegah menjawab ulang soal yang sudah dijawab
        if (state.quizAnswers.hasOwnProperty(qIdx)) return;

        state.quizAnswers[qIdx] = selectedOptIdx;
        const questionObj = quizQuestions[qIdx];
        const isCorrect = selectedOptIdx === questionObj.correctIndex;

        const card = document.getElementById(`quiz-item-${qIdx}`);
        const feedbackEl = document.getElementById(`quiz-fb-${qIdx}`);
        const buttons = card.querySelectorAll('.option-btn');

        buttons.forEach((b, idx) => {
          b.disabled = true;
          if (idx === questionObj.correctIndex) {
            b.classList.add('correct');
          } else if (idx === selectedOptIdx && !isCorrect) {
            b.classList.add('wrong');
          }
        });

        card.classList.add(isCorrect ? 'answered-correct' : 'answered-wrong');
        feedbackEl.classList.add('show', isCorrect ? 'fb-correct' : 'fb-wrong');
        feedbackEl.innerHTML = isCorrect
          ? `<strong>✅ Jawaban Benar!</strong> ${questionObj.explanation}`
          : `<strong>❌ Kurang Tepat.</strong> ${questionObj.explanation}`;

        updateQuizScore();
      }

      function updateQuizScore() {
        const answeredCount = Object.keys(state.quizAnswers).length;
        let correctCount = 0;

        Object.keys(state.quizAnswers).forEach((qIdx) => {
          if (state.quizAnswers[qIdx] === quizQuestions[qIdx].correctIndex) {
            correctCount++;
          }
        });

        const total = quizQuestions.length;
        const progressPercent = (answeredCount / total) * 100;
        const score100 = Math.round((correctCount / total) * 100);

        quizProgressFill.style.width = `${progressPercent}%`;
        quizScoreText.textContent = `${correctCount} / ${total}`;
        quizGradeBadge.textContent = `Nilai: ${score100}`;
      }

      resetQuizBtn.addEventListener('click', () => {
        state.quizAnswers = {};
        renderQuiz();
      });

      /* ======================================================================
         10. NAVIGASI AKTIF SAAT SCROLL
         ====================================================================== */
      const navLinks = document.querySelectorAll('.nav-link');
      const sections = ['materi', 'simulasi', 'grafik', 'kuis'].map((id) => document.getElementById(id));

      window.addEventListener('scroll', () => {
        const scrollPos = window.scrollY + 140;
        sections.forEach((sec, idx) => {
          if (sec && scrollPos >= sec.offsetTop && scrollPos < sec.offsetTop + sec.offsetHeight) {
            navLinks.forEach((l) => l.classList.remove('active'));
            if (navLinks[idx]) navLinks[idx].classList.add('active');
          }
        });
      });

      /* ======================================================================
         11. INISIALISASI AWAL SAAT HALAMAN DIMUAT
         ====================================================================== */
      renderTable();
      updateSimulation();
      renderQuiz();
      requestAnimationFrame(animateCharges);
    })();
  </script>
</body>
</html>
