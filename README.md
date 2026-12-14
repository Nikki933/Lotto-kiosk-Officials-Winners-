# Lotto-kiosk-Officials-Winners-<!DOCTYPE html>
<html lang="en">
<head>
  <!-- Strict mobile viewport lock to prevent unintended zoom or horizontal scrolling -->
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#0d1117" />
  <meta name="description" content="Lotto Kiosk Official Results & Jackpot Verification on claim.maildesk.website — Auditor-verified winning numbers, Tier 1 Jackpot breakdown, verified claimants, and custom draw link generator." />
  <title>Lotto Kiosk — Official Results &amp; Jackpot Verification</title>

  <style>
    :root {
      --bg-primary: #0b0e14;
      --bg-card: #141923;
      --bg-subcard: #1b2230;
      --bg-elevated: #232c3d;
      --border-subtle: rgba(255, 255, 255, 0.09);
      --border-strong: rgba(255, 255, 255, 0.17);
      --text-primary: #f4f7fb;
      --text-secondary: #9ca7b8;
      --text-muted: #6e788a;
      /* Dynamic Theme & Accent Colors synced with URL state */
      --theme-color: #d357fe;
      --accent-color: #ff4015;
      --accent-emerald: #10b981;
      --accent-tg: #229ed9;
      --radius-card: 18px;
      --radius-sub: 12px;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      scroll-behavior: smooth;
      -webkit-text-size-adjust: 100%;
    }

    body {
      background-color: var(--bg-primary);
      background-image:
        radial-gradient(circle at 15% 0%, color-mix(in srgb, var(--theme-color) 16%, transparent) 0%, transparent 45%),
        radial-gradient(circle at 85% 12%, color-mix(in srgb, var(--accent-color) 14%, transparent) 0%, transparent 42%);
      color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "Inter", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      font-size: 14px;
      line-height: 1.45;
      -webkit-font-smoothing: antialiased;
      padding-bottom: calc(88px + env(safe-area-inset-bottom));
    }

    button, input, select, a {
      font-family: inherit;
      max-width: 100%;
    }

    img, svg, table {
      max-width: 100%;
    }

    /* 1. Live-Updating Scrolling News Ticker Banner */
    .news-ticker {
      width: 100%;
      background: linear-gradient(90deg, var(--theme-color), var(--accent-color));
      color: #ffffff;
      font-size: 11.5px;
      font-weight: 800;
      letter-spacing: 0.02em;
      overflow: hidden;
      white-space: nowrap;
      padding: 6px 0;
      border-bottom: 1px solid rgba(255, 255, 255, 0.2);
      position: relative;
      z-index: 60;
    }

    .ticker-track {
      display: inline-block;
      padding-left: 100%;
      animation: tickerScroll 28s linear infinite;
    }

    .news-ticker:hover .ticker-track {
      animation-play-state: paused;
    }

    @keyframes tickerScroll {
      0% { transform: translateX(0); }
      100% { transform: translateX(-100%); }
    }

    /* 2. Sticky Header & Navigation Anchors */
    .top-header {
      position: sticky;
      top: 0;
      z-index: 50;
      width: 100%;
      background: rgba(11, 14, 20, 0.94);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-subtle);
    }

    .header-inner {
      width: 100%;
      max-width: 540px;
      margin: 0 auto;
      padding: 10px 12px 8px;
      min-width: 0;
    }

    .header-top-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      min-width: 0;
    }

    .brand-cluster {
      display: flex;
      align-items: center;
      gap: 9px;
      min-width: 0;
    }

    .lk-badge {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--theme-color), var(--accent-color));
      border: 1px solid rgba(255, 255, 255, 0.3);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 13px;
      color: #ffffff;
      box-shadow: 0 4px 12px color-mix(in srgb, var(--theme-color) 40%, transparent);
      flex-shrink: 0;
    }

    .brand-text {
      min-width: 0;
    }

    .brand-title {
      font-size: 16px;
      font-weight: 900;
      letter-spacing: -0.01em;
      color: #ffffff;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .brand-sub {
      font-size: 10.5px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--theme-color);
    }

    .edit-toggle-btn {
      background: var(--bg-subcard);
      border: 1px solid color-mix(in srgb, var(--theme-color) 55%, var(--border-strong));
      color: #ffffff;
      font-size: 11.5px;
      font-weight: 800;
      padding: 7px 11px;
      border-radius: 999px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      flex-shrink: 0;
      white-space: nowrap;
      transition: transform 0.15s ease, background 0.15s ease;
    }

    .edit-toggle-btn:active {
      transform: scale(0.97);
    }

    .nav-anchors {
      display: flex;
      align-items: center;
      gap: 6px;
      overflow-x: auto;
      padding-top: 9px;
      scrollbar-width: none;
      -ms-overflow-style: none;
    }

    .nav-anchors::-webkit-scrollbar {
      display: none;
    }

    .nav-anchor-link {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      text-decoration: none;
      font-size: 11px;
      font-weight: 700;
      padding: 5px 10px;
      border-radius: 999px;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .nav-anchor-link:hover, .nav-anchor-link.active {
      background: color-mix(in srgb, var(--theme-color) 20%, var(--bg-card));
      border-color: var(--theme-color);
      color: #ffffff;
    }

    /* Main Container */
    .container {
      width: 100%;
      max-width: 540px;
      margin: 0 auto;
      padding: 13px 12px 0;
      display: flex;
      flex-direction: column;
      gap: 14px;
      min-width: 0;
    }

    .card {
      width: 100%;
      min-width: 0;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-card);
      padding: 15px;
    }

    .section-title {
      font-size: 17px;
      font-weight: 800;
      letter-spacing: -0.015em;
      color: #ffffff;
    }

    .section-sub {
      font-size: 12px;
      color: var(--text-secondary);
      margin-top: 3px;
    }

    /* 4. Collapsible Customizer Drawer / Panel */
    .customizer-panel {
      display: none;
      border: 1px solid color-mix(in srgb, var(--theme-color) 65%, transparent);
      background: linear-gradient(165deg, #1a1628 0%, #141923 100%);
      box-shadow: 0 14px 34px rgba(0, 0, 0, 0.55);
    }

    .customizer-panel.open {
      display: block;
      animation: panelDrop 0.2s ease-out;
    }

    @keyframes panelDrop {
      from { opacity: 0; transform: translateY(-6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .cust-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 12px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .cust-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 9px;
    }

    .cust-field {
      min-width: 0;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .cust-field.full {
      grid-column: 1 / -1;
    }

    .cust-label {
      font-size: 10.5px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-secondary);
    }

    .cust-input, .cust-select {
      width: 100%;
      min-width: 0;
      background: var(--bg-subcard);
      border: 1px solid var(--border-strong);
      border-radius: 10px;
      padding: 9px 10px;
      color: #ffffff;
      font-size: 13px;
      outline: none;
    }

    .cust-input:focus, .cust-select:focus {
      border-color: var(--theme-color);
    }

    .color-input-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--bg-subcard);
      border: 1px solid var(--border-strong);
      border-radius: 10px;
      padding: 5px 9px;
      min-width: 0;
    }

    .color-input-wrap input[type="color"] {
      width: 28px;
      height: 26px;
      border: none;
      background: transparent;
      cursor: pointer;
      flex-shrink: 0;
    }

    .color-hex-text {
      font-size: 12px;
      font-weight: 700;
      color: var(--text-primary);
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      min-width: 0;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .cust-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-top: 12px;
      flex-wrap: wrap;
    }

    .btn-primary {
      flex: 1 1 140px;
      background: linear-gradient(135deg, var(--theme-color), var(--accent-color));
      border: none;
      color: #ffffff;
      font-size: 12.5px;
      font-weight: 800;
      padding: 10px 14px;
      border-radius: 10px;
      cursor: pointer;
      text-align: center;
    }

    .btn-secondary {
      background: var(--bg-subcard);
      border: 1px solid var(--border-strong);
      color: var(--text-primary);
      font-size: 12px;
      font-weight: 700;
      padding: 10px 12px;
      border-radius: 10px;
      cursor: pointer;
    }

    /* 3. Official Draw Results Card */
    .results-hero-card {
      position: relative;
      overflow: hidden;
      border: 1px solid color-mix(in srgb, var(--theme-color) 45%, var(--border-strong));
      background: linear-gradient(180deg, #191e2c 0%, #141923 100%);
    }

    .auditor-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(16, 185, 129, 0.14);
      border: 1px solid rgba(16, 185, 129, 0.42);
      color: #6ee7b7;
      font-size: 11px;
      font-weight: 800;
      padding: 5px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .draw-date-heading {
      font-size: 19px;
      font-weight: 900;
      color: #ffffff;
      letter-spacing: -0.015em;
    }

    .draw-sub-meta {
      font-size: 11.5px;
      color: var(--text-secondary);
      margin-top: 2px;
    }

    /* 3D Glossy Lottery Balls */
    .balls-stage {
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 9px;
      margin: 16px 0;
      padding: 14px 10px;
      background: var(--bg-subcard);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      min-width: 0;
    }

    .ball-3d {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 17px;
      font-weight: 900;
      color: #0b0e14;
      background: radial-gradient(circle at 32% 28%, #ffffff 0%, #f1f5f9 48%, #cbd5e1 85%, #94a3b8 100%);
      box-shadow:
        0 8px 16px rgba(0, 0, 0, 0.55),
        inset 0 -4px 8px rgba(15, 23, 42, 0.28),
        inset 0 3px 6px rgba(255, 255, 255, 0.9);
      flex-shrink: 0;
      animation: ballPop 0.35s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    .ball-3d::after {
      content: "";
      position: absolute;
      top: 6px;
      left: 10px;
      width: 14px;
      height: 7px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.78);
      transform: rotate(-28deg);
    }

    .ball-3d.bonus-ball {
      color: #ffffff;
      background: radial-gradient(
        circle at 32% 28%,
        color-mix(in srgb, var(--accent-color) 55%, #ffffff) 0%,
        var(--accent-color) 55%,
        color-mix(in srgb, var(--accent-color) 70%, #000000) 100%
      );
      box-shadow:
        0 8px 18px color-mix(in srgb, var(--accent-color) 45%, rgba(0, 0, 0, 0.65)),
        inset 0 -4px 8px rgba(0, 0, 0, 0.35),
        inset 0 3px 6px rgba(255, 255, 255, 0.55);
    }

    .bonus-divider {
      font-size: 14px;
      font-weight: 900;
      color: var(--theme-color);
      padding: 0 2px;
    }

    @keyframes ballPop {
      from { opacity: 0; transform: scale(0.75) translateY(6px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }

    /* Jackpot Won Banner */
    .jackpot-won-banner {
      border-radius: 14px;
      padding: 15px 14px;
      text-align: center;
      background: linear-gradient(
        135deg,
        color-mix(in srgb, var(--theme-color) 28%, #151a26),
        color-mix(in srgb, var(--accent-color) 26%, #151a26)
      );
      border: 1px solid color-mix(in srgb, var(--theme-color) 65%, rgba(255, 255, 255, 0.2));
      box-shadow: 0 10px 26px rgba(0, 0, 0, 0.42);
      margin-bottom: 14px;
    }

    .jackpot-stars {
      font-size: 12px;
      font-weight: 900;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: #fde047;
      text-shadow: 0 1px 8px rgba(234, 179, 8, 0.45);
    }

    .jackpot-hero-figure {
      font-size: 31px;
      font-weight: 950;
      letter-spacing: -0.02em;
      color: #ffffff;
      margin: 4px 0 3px;
      line-height: 1.12;
      overflow-wrap: anywhere;
    }

    .jackpot-net-sub {
      font-size: 12px;
      font-weight: 700;
      color: #6ee7b7;
    }

    /* Winning Ticket Details Table */
    .ticket-table-wrap {
      width: 100%;
      overflow-x: auto;
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      background: var(--bg-subcard);
    }

    .details-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12.5px;
    }

    .details-table th, .details-table td {
      padding: 9px 11px;
      border-bottom: 1px solid var(--border-subtle);
      text-align: left;
    }

    .details-table tr:last-child th,
    .details-table tr:last-child td {
      border-bottom: none;
    }

    .details-table th {
      color: var(--text-secondary);
      font-weight: 700;
      width: 44%;
    }

    .details-table td {
      color: #ffffff;
      font-weight: 800;
      text-align: right;
    }

    .tier1-verified-strip {
      margin-top: 12px;
      background: rgba(16, 185, 129, 0.16);
      border: 1px solid rgba(16, 185, 129, 0.5);
      color: #6ee7b7;
      border-radius: 11px;
      padding: 10px 12px;
      text-align: center;
      font-size: 11.5px;
      font-weight: 900;
      letter-spacing: 0.04em;
    }

    /* 5. Verified Winners & Testimonies Section */
    .verified-claimants-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin: 10px 0 14px;
    }

    .claimant-row {
      background: var(--bg-subcard);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 10px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      min-width: 0;
    }

    .claimant-info {
      min-width: 0;
    }

    .claimant-name {
      font-size: 13.5px;
      font-weight: 800;
      color: #ffffff;
    }

    .claimant-meta {
      font-size: 11.5px;
      color: var(--text-secondary);
    }

    .verified-pill {
      background: rgba(16, 185, 129, 0.18);
      border: 1px solid rgba(16, 185, 129, 0.45);
      color: #6ee7b7;
      font-size: 10.5px;
      font-weight: 800;
      padding: 4px 9px;
      border-radius: 999px;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .stories-feed {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .story-card {
      width: 100%;
      min-width: 0;
      background: var(--bg-subcard);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      overflow: hidden;
    }

    .story-media {
      position: relative;
      width: 100%;
      height: 185px;
      background: linear-gradient(135deg, #1b2436, #0f141e);
      overflow: hidden;
    }

    .story-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
      display: block;
    }

    .story-media-fallback {
      position: absolute;
      inset: 0;
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 14px;
      text-align: center;
      background: linear-gradient(135deg, #1e293b, #0f172a);
      color: #cbd5e1;
      font-size: 12px;
      font-weight: 700;
    }

    .story-media.img-error img {
      display: none;
    }

    .story-media.img-error .story-media-fallback {
      display: flex;
    }

    .story-badge {
      position: absolute;
      left: 10px;
      bottom: 10px;
      background: rgba(11, 14, 20, 0.88);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.2);
      backdrop-filter: blur(6px);
      font-size: 10.5px;
      font-weight: 800;
      padding: 4px 9px;
      border-radius: 8px;
      z-index: 2;
    }

    .story-badge.winner {
      background: rgba(16, 185, 129, 0.92);
      color: #042f2e;
      border-color: rgba(167, 243, 208, 0.5);
    }

    .story-body {
      padding: 12px 13px;
    }

    .story-headline {
      font-size: 14.5px;
      font-weight: 800;
      line-height: 1.32;
      color: #ffffff;
      margin-bottom: 8px;
    }

    .story-meta {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .avatar {
      width: 26px;
      height: 26px;
      border-radius: 50%;
      background: var(--bg-elevated);
      border: 1px solid var(--border-strong);
      font-size: 10.5px;
      font-weight: 800;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    /* 6. Data Tables (Previous Draws, Odds, Next Draw) */
    .std-table-wrap {
      width: 100%;
      overflow-x: auto;
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      margin-top: 10px;
    }

    .std-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
    }

    .std-table th, .std-table td {
      padding: 8px 10px;
      border-bottom: 1px solid var(--border-subtle);
      text-align: left;
      vertical-align: middle;
    }

    .std-table th {
      background: var(--bg-subcard);
      color: var(--text-secondary);
      font-weight: 800;
      white-space: nowrap;
    }

    .std-table tr:last-child td {
      border-bottom: none;
    }

    .mini-balls-inline {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      flex-wrap: wrap;
    }

    .mini-ball {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #e2e8f0;
      color: #0f172a;
      font-size: 10.5px;
      font-weight: 800;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .mini-ball.bonus {
      background: var(--accent-color);
      color: #ffffff;
    }

    /* Customer Support & Floating Help Button */
    .support-card {
      background: linear-gradient(135deg, rgba(34, 158, 217, 0.16), rgba(20, 25, 35, 0.96));
      border: 1px solid rgba(34, 158, 217, 0.42);
      border-radius: var(--radius-card);
      padding: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
      min-width: 0;
    }

    .support-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--accent-tg);
      color: #ffffff;
      text-decoration: none;
      font-size: 12px;
      font-weight: 800;
      padding: 9px 13px;
      border-radius: 10px;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .floating-tg-help {
      position: fixed;
      right: 12px;
      bottom: calc(12px + env(safe-area-inset-bottom));
      z-index: 60;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--accent-tg);
      color: #ffffff;
      text-decoration: none;
      font-size: 12px;
      font-weight: 800;
      padding: 9px 14px;
      border-radius: 999px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.6);
      border: 1px solid rgba(255, 255, 255, 0.25);
      white-space: nowrap;
    }

    /* Legal Footer */
    .legal-footer {
      text-align: center;
      font-size: 11px;
      color: var(--text-muted);
      line-height: 1.5;
      padding: 6px 8px 0;
    }

    .legal-footer a {
      color: #7dd3fc;
      text-decoration: none;
    }

    .toast-msg {
      margin-top: 8px;
      font-size: 12px;
      font-weight: 700;
      color: #6ee7b7;
      min-height: 16px;
      overflow-wrap: anywhere;
    }
  </style>
</head>
<body>
  <!-- 1. Live-Updating Scrolling News Ticker Banner -->
  <div class="news-ticker" role="region" aria-label="Live Jackpot Announcement">
    <div id="tickerTrack" class="ticker-track">
      ★ BREAKING: TIER 1 JACKPOT WON (€99,000,000) ON LOTTO KIOSK — RESULT VERIFIED BY INDEPENDENT DRAW AUDITOR • 180-DAY CLAIM WINDOW OPEN AT CLAIM.MAILDESK.WEBSITE • NEXT DRAW JACKPOT RESETS TO €15,000,000 ★
    </div>
  </div>

  <!-- 2. Sticky Header with LK Logo, Subtitle, Anchors & Edit/Customize Button -->
  <header class="top-header">
    <div class="header-inner">
      <div class="header-top-row">
        <div class="brand-cluster">
          <div class="lk-badge" aria-hidden="true">LK</div>
          <div class="brand-text">
            <div id="headerGameTitle" class="brand-title">Lotto Kiosk</div>
            <div class="brand-sub">Official Results</div>
          </div>
        </div>

        <button type="button" id="toggleCustomizeBtn" class="edit-toggle-btn" aria-expanded="false" aria-controls="customizerPanel">
          <span>✎</span>
          <span>Edit / Customize</span>
        </button>
      </div>

      <nav class="nav-anchors" aria-label="Page Sections">
        <a href="#resultsSection" class="nav-anchor-link active">Results</a>
        <a href="#ticketDetailsSection" class="nav-anchor-link">Ticket Details</a>
        <a href="#winnersSection" class="nav-anchor-link">Winners</a>
        <a href="#previousDrawsSection" class="nav-anchor-link">Previous Draws</a>
        <a href="#oddsSection" class="nav-anchor-link">Odds</a>
        <a href="#nextDrawSection" class="nav-anchor-link">Next Draw</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- 4. Collapsible Customizer Panel (Toggled via Button or Pressing 'S') -->
    <section id="customizerPanel" class="card customizer-panel" aria-label="Customize Winning Draw and Share Link">
      <div class="cust-header">
        <div>
          <h2 class="section-title" style="font-size:15.5px;">Customize Winning Draw &amp; Share Link</h2>
          <p class="section-sub">Press <strong>S</strong> anytime to toggle • Syncs automatically with <code>?numbers=</code> URL state</p>
        </div>
        <button type="button" id="closeCustomizeBtn" class="btn-secondary" style="padding:6px 10px;">✕</button>
      </div>

      <div class="cust-grid">
        <div class="cust-field">
          <label for="inpLotteryName" class="cust-label">Lottery Name</label>
          <input type="text" id="inpLotteryName" class="cust-input" value="Lotto Kiosk" />
        </div>

        <div class="cust-field">
          <label for="inpDrawDate" class="cust-label">Draw Date</label>
          <input type="date" id="inpDrawDate" class="cust-input" value="2026-12-13" />
        </div>

        <div class="cust-field full">
          <label for="inpMainNumbers" class="cust-label">Main Winning Numbers (3 to 10 numbers)</label>
          <input type="text" id="inpMainNumbers" class="cust-input" value="5, 12, 17, 20" placeholder="e.g. 5, 12, 17, 20" />
        </div>

        <div class="cust-field">
          <label for="inpBonusBall" class="cust-label">Bonus Ball (Optional)</label>
          <input type="number" id="inpBonusBall" class="cust-input" min="1" max="99" placeholder="None" />
        </div>

        <div class="cust-field">
          <label for="inpCurrency" class="cust-label">Currency Symbol</label>
          <select id="inpCurrency" class="cust-select">
            <option value="€" selected>€ (EUR)</option>
            <option value="$">$ (USD)</option>
            <option value="£">£ (GBP)</option>
            <option value="₦">₦ (NGN)</option>
          </select>
        </div>

        <div class="cust-field full">
          <label for="inpJackpotAmount" class="cust-label">Jackpot Amount</label>
          <input type="number" id="inpJackpotAmount" class="cust-input" value="99000000" min="1000" step="1000" />
        </div>

        <div class="cust-field">
          <label for="inpThemeColor" class="cust-label">Theme Color</label>
          <div class="color-input-wrap">
            <input type="color" id="inpThemeColor" value="#d357fe" />
            <span id="lblThemeHex" class="color-hex-text">#d357fe</span>
          </div>
        </div>

        <div class="cust-field">
          <label for="inpAccentColor" class="cust-label">Accent Color</label>
          <div class="color-input-wrap">
            <input type="color" id="inpAccentColor" value="#ff4015" />
            <span id="lblAccentHex" class="color-hex-text">#ff4015</span>
          </div>
        </div>
      </div>

      <div class="cust-actions">
        <button type="button" id="copyShareLinkBtn" class="btn-primary">Copy Share Link (?numbers=...)</button>
        <button type="button" id="resetDefaultBtn" class="btn-secondary">Reset Default</button>
      </div>
      <p id="shareToastMsg" class="toast-msg"></p>
    </section>

    <!-- 3. Official Draw Results Card -->
    <section id="resultsSection" class="card results-hero-card" aria-label="Official Draw Results">
      <div class="auditor-badge">
        <span>✓</span>
        <span>Result verified by the independent draw auditor</span>
      </div>

      <h1 id="displayDrawDate" class="draw-date-heading">Sunday, Dec 13, 2026</h1>
      <div class="draw-sub-meta">Draw #2026-1213 • Certified Official Results • claim.maildesk.website</div>

      <!-- 3D Glossy Lottery Balls -->
      <div id="ballsStage" class="balls-stage" aria-label="Winning Numbers"></div>

      <!-- Jackpot Won Banner -->
      <div class="jackpot-won-banner">
        <div class="jackpot-stars">★ JACKPOT WON! ★</div>
        <div id="displayJackpotAmount" class="jackpot-hero-figure">€99,000,000</div>
        <div id="displayAfterTaxBanner" class="jackpot-net-sub">Est. Lump-Sum After-Tax Payout: €75,240,000</div>
      </div>

      <!-- Winning Ticket Details Breakdown Table -->
      <div id="ticketDetailsSection" class="ticket-table-wrap">
        <table class="details-table">
          <tbody>
            <tr>
              <th>Game</th>
              <td id="tdGameName">Lotto Kiosk</td>
            </tr>
            <tr>
              <th>Draw date</th>
              <td id="tdDrawDate">Sunday, Dec 13, 2026</td>
            </tr>
            <tr>
              <th>Numbers played</th>
              <td id="tdNumbersPlayed">5 - 12 - 17 - 20</td>
            </tr>
            <tr>
              <th>Prize tier</th>
              <td>Tier 1 Jackpot</td>
            </tr>
            <tr>
              <th>Estimated prize</th>
              <td id="tdEstPrize">€99,000,000</td>
            </tr>
            <tr>
              <th>Prize after tax (est.)</th>
              <td id="tdAfterTaxPrize" style="color:#6ee7b7;">€75,240,000</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="tier1-verified-strip">
        ✔ MATCHED ALL MAIN NUMBERS - TIER 1 JACKPOT
      </div>
    </section>

    <!-- 5. Verified Winners & Testimonies Section -->
    <section id="winnersSection" class="card" aria-label="Verified Winners and Testimonies">
      <h2 class="section-title">Verified Winners &amp; Testimonies</h2>
      <p class="section-sub">Official claimant roll and verified winner stories from Lotto Kiosk.</p>

      <!-- Verified Claimants List -->
      <div class="verified-claimants-list">
        <div class="claimant-row">
          <div class="claimant-info">
            <div class="claimant-name">Rosemary Snow</div>
            <div class="claimant-meta">Verified Claimant • Tier 1 Jackpot Winner</div>
          </div>
          <span class="verified-pill">✓ Verified Claimant</span>
        </div>

        <div class="claimant-row">
          <div class="claimant-info">
            <div class="claimant-name">Joe &amp; Rhonda Meath</div>
            <div class="claimant-meta">$11,710,000 Jackpot Winner • Verified Check</div>
          </div>
          <span class="verified-pill">✓ Verified Winner</span>
        </div>
      </div>

      <!-- Winner Testimony & News Photo Cards (All 5 .avif files preserved) -->
      <div class="stories-feed">
        <article class="story-card">
          <div class="story-media">
            <img
              src="./winner-check-meath.avif"
              alt="Rosemary Snow and Joe & Rhonda Meath verified jackpot winner check presentation"
              loading="eager"
              onerror="this.parentElement.classList.add('img-error')"
            />
            <div class="story-media-fallback">Rosemary Snow &amp; Joe &amp; Rhonda Meath • Verified Winner Check</div>
            <span class="story-badge winner">Verified Claimant</span>
          </div>
          <div class="story-body">
            <h3 class="story-headline">Rosemary Snow and Joe &amp; Rhonda Meath lead verified jackpot claimants</h3>
            <div class="story-meta">
              <span class="avatar">RS</span>
              <div>
                <div style="font-size:12px; font-weight:700;">Rosemary Snow • Verified Claimant</div>
                <div style="font-size:11px; color:var(--text-secondary);">Dec 13, 2026</div>
              </div>
            </div>
          </div>
        </article>

        <article class="story-card">
          <div class="story-media">
            <img
              src="./news-caseys-store.avif"
              alt="Retail kiosk location where winning jackpot ticket was validated"
              loading="eager"
              onerror="this.parentElement.classList.add('img-error')"
            />
            <div class="story-media-fallback">Official Retail Kiosk • Jackpot Validation Location</div>
            <span class="story-badge">Draw Audit</span>
          </div>
          <div class="story-body">
            <h3 class="story-headline">Independent draw auditor confirms winning ticket validation &amp; payout schedule</h3>
            <div class="story-meta">
              <span class="avatar">SH</span>
              <div>
                <div style="font-size:12px; font-weight:700;">Samantha Herscher</div>
                <div style="font-size:11px; color:var(--text-secondary);">Dec 11, 2026</div>
              </div>
            </div>
          </div>
        </article>

        <article class="story-card">
          <div class="story-media">
            <img
              src="./winner-50-years.avif"
              alt="Couple celebrating with their verified lottery prize check"
              loading="lazy"
              onerror="this.parentElement.classList.add('img-error')"
            />
            <div class="story-media-fallback">Nearly 50 Years Later — Verified Winner Testimony</div>
            <span class="story-badge winner">Winner Testimony</span>
          </div>
          <div class="story-body">
            <h3 class="story-headline">Nearly 50 years later, a lottery win delivers the honeymoon they never had</h3>
            <div class="story-meta">
              <span class="avatar">TB</span>
              <div>
                <div style="font-size:12px; font-weight:700;">Todd Betzold</div>
                <div style="font-size:11px; color:var(--text-secondary);">Dec 10, 2026</div>
              </div>
            </div>
          </div>
        </article>

        <article class="story-card">
          <div class="story-media">
            <img
              src="./winner-12m-confetti.avif"
              alt="Jackpot winners celebrating with £12,000,000 check in confetti"
              loading="lazy"
              onerror="this.parentElement.classList.add('img-error')"
            />
            <div class="story-media-fallback">£12,000,000 Jackpot Winners Celebration</div>
            <span class="story-badge winner">Winner Testimony</span>
          </div>
          <div class="story-body">
            <h3 class="story-headline">Six months later, a recovered lottery ticket has a multimillion-dollar ending</h3>
            <div class="story-meta">
              <span class="avatar">TB</span>
              <div>
                <div style="font-size:12px; font-weight:700;">Todd Betzold</div>
                <div style="font-size:11px; color:var(--text-secondary);">Dec 07, 2026</div>
              </div>
            </div>
          </div>
        </article>

        <article class="story-card">
          <div class="story-media">
            <img
              src="./news-hub-cap.avif"
              alt="Neighborhood lottery syndicate lounge"
              loading="lazy"
              onerror="this.parentElement.classList.add('img-error')"
            />
            <div class="story-media-fallback">Neighborhood Syndicate • Group Lottery Pool Story</div>
            <span class="story-badge">Spotlight</span>
          </div>
          <div class="story-body">
            <h3 class="story-headline">Cheering each other on: How local group syndicates check draws together</h3>
            <div class="story-meta">
              <span class="avatar">AC</span>
              <div>
                <div style="font-size:12px; font-weight:700;">Alex Cramer</div>
                <div style="font-size:11px; color:var(--text-secondary);">Dec 06, 2026</div>
              </div>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- 6A. Previous Draws Table -->
    <section id="previousDrawsSection" class="card" aria-label="Previous Draws">
      <h2 class="section-title">Previous Draws</h2>
      <p class="section-sub">Recent auditor-certified draws on Lotto Kiosk.</p>
      <div class="std-table-wrap">
        <table class="std-table">
          <thead>
            <tr>
              <th>Date</th>
              <th>Winning Numbers</th>
              <th>Jackpot</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody id="prevDrawsBody"></tbody>
        </table>
      </div>
    </section>

    <!-- 6B. Odds of Winning Breakdown Table -->
    <section id="oddsSection" class="card" aria-label="Odds of Winning">
      <h2 class="section-title">Odds of Winning</h2>
      <p class="section-sub">Prize tiers, match requirements, and statistical odds.</p>
      <div class="std-table-wrap">
        <table class="std-table">
          <thead>
            <tr>
              <th>Prize Tier</th>
              <th>Match</th>
              <th>Est. Payout</th>
              <th>Odds</th>
            </tr>
          </thead>
          <tbody id="oddsTableBody"></tbody>
        </table>
      </div>
    </section>

    <!-- 6C. Next Draw Info Table -->
    <section id="nextDrawSection" class="card" aria-label="Next Draw Information">
      <h2 class="section-title">Next Draw Information</h2>
      <p class="section-sub">Upcoming draw schedule and ticket cutoff window.</p>
      <div class="std-table-wrap">
        <table class="std-table">
          <tbody>
            <tr>
              <th>Next Draw Date</th>
              <td id="ndDateCell" style="text-align:right; font-weight:800; color:#fff;">Wednesday, Dec 16, 2026</td>
            </tr>
            <tr>
              <th>Draw Time</th>
              <td style="text-align:right; font-weight:700;">21:00 UTC / 10:00 PM CET</td>
            </tr>
            <tr>
              <th>Starting Jackpot</th>
              <td id="ndJackpotCell" style="text-align:right; font-weight:800; color:#6ee7b7;">€15,000,000</td>
            </tr>
            <tr>
              <th>Ticket Sales Close</th>
              <td style="text-align:right; font-weight:700;">30 minutes before draw</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- Customer Support Card (@lottokioskw) -->
    <section class="support-card" aria-label="Customer Support">
      <div style="min-width:0; flex:1 1 170px;">
        <div style="font-size:10.5px; font-weight:800; text-transform:uppercase; letter-spacing:0.05em; color:#7dd3fc;">24/7 Official Support Desk</div>
        <h3 class="section-title" style="font-size:15px; margin-top:2px;">Need help with a claim or ticket?</h3>
        <p class="section-sub">Message our official Telegram handle for verification assistance.</p>
      </div>
      <a href="https://t.me/lottokioskw" target="_blank" rel="noopener noreferrer" class="support-btn">
        <span aria-hidden="true">✈</span>
        <span>@lottokioskw</span>
      </a>
    </section>

    <!-- Official 18+ / 180-Day Claim Legal Footer -->
    <footer class="legal-footer">
      <p><strong>18+ Only. Play Responsibly.</strong> Official draw portal hosted on <strong>claim.maildesk.website</strong>.</p>
      <p style="margin-top:4px;">All winning tickets must be presented for independent auditor validation within the <strong>180-day claim window</strong> from the official draw date. Need support? Contact <a href="https://t.me/lottokioskw" target="_blank" rel="noopener noreferrer">@lottokioskw</a>.</p>
    </footer>
  </main>

  <!-- Floating Telegram Support Button -->
  <a
    href="https://t.me/lottokioskw"
    target="_blank"
    rel="noopener noreferrer"
    class="floating-tg-help"
    aria-label="Contact Lotto Kiosk Support on Telegram @lottokioskw"
  >
    <span aria-hidden="true">✈</span>
    <span>Help: @lottokioskw</span>
  </a>

  <script>
    // Default Pranx-compatible JSON array state:
    // ["Lotto Kiosk","en","2026-12-13",[5,12,17,20],null,99000000,"€","#d357fe","#ff4015"]
    const DEFAULT_STATE = {
      name: "Lotto Kiosk",
      lang: "en",
      date: "2026-12-13",
      numbers: [5, 12, 17, 20],
      bonus: null,
      jackpot: 99000000,
      currency: "€",
      themeColor: "#d357fe",
      accentColor: "#ff4015"
    };

    let appState = { ...DEFAULT_STATE };

    // UTF-8 safe Base64 helpers so currency symbols like €, £, ₦ encode/decode cleanly
    function encodeStateToBase64(stateObj) {
      const payload = [
        stateObj.name,
        stateObj.lang || "en",
        stateObj.date,
        stateObj.numbers,
        stateObj.bonus,
        stateObj.jackpot,
        stateObj.currency,
        stateObj.themeColor,
        stateObj.accentColor
      ];
      const jsonStr = JSON.stringify(payload);
      const bytes = new TextEncoder().encode(jsonStr);
      let binary = "";
      bytes.forEach((b) => { binary += String.fromCharCode(b); });
      return btoa(binary);
    }

    function decodeStateFromBase64(b64) {
      try {
        const binary = atob(b64);
        const bytes = new Uint8Array(binary.length);
        for (let i = 0; i < binary.length; i += 1) {
          bytes[i] = binary.charCodeAt(i);
        }
        const jsonStr = new TextDecoder().decode(bytes);
        const arr = JSON.parse(jsonStr);
        if (!Array.isArray(arr) || arr.length < 7) return null;

        const parsedNums = Array.isArray(arr[3])
          ? arr[3].map((n) => parseInt(n, 10)).filter((n) => !Number.isNaN(n)).slice(0, 10)
          : DEFAULT_STATE.numbers;

        const parsedBonus = arr[4] !== null && arr[4] !== "" && !Number.isNaN(parseInt(arr[4], 10))
          ? parseInt(arr[4], 10)
          : null;

        return {
          name: typeof arr[0] === "string" && arr[0].trim() ? arr[0].trim() : DEFAULT_STATE.name,
          lang: typeof arr[1] === "string" ? arr[1] : "en",
          date: typeof arr[2] === "string" && /^\d{4}-\d{2}-\d{2}$/.test(arr[2]) ? arr[2] : DEFAULT_STATE.date,
          numbers: parsedNums.length >= 3 ? parsedNums : DEFAULT_STATE.numbers,
          bonus: parsedBonus,
          jackpot: typeof arr[5] === "number" && arr[5] > 0 ? arr[5] : DEFAULT_STATE.jackpot,
          currency: typeof arr[6] === "string" && arr[6].trim() ? arr[6].trim() : DEFAULT_STATE.currency,
          themeColor: typeof arr[7] === "string" && /^#[0-9a-fA-F]{6}$/.test(arr[7]) ? arr[7] : DEFAULT_STATE.themeColor,
          accentColor: typeof arr[8] === "string" && /^#[0-9a-fA-F]{6}$/.test(arr[8]) ? arr[8] : DEFAULT_STATE.accentColor
        };
      } catch (e) {
        return null;
      }
    }

    function formatDisplayDate(isoDate) {
      const parts = isoDate.split("-").map((x) => parseInt(x, 10));
      if (parts.length !== 3 || parts.some(Number.isNaN)) return isoDate;
      const d = new Date(Date.UTC(parts[0], parts[1] - 1, parts[2]));
      return d.toLocaleDateString("en-US", {
        weekday: "long",
        month: "short",
        day: "numeric",
        year: "numeric",
        timeZone: "UTC"
      });
    }

    function getNextDrawDate(isoDate) {
      const parts = isoDate.split("-").map((x) => parseInt(x, 10));
      if (parts.length !== 3 || parts.some(Number.isNaN)) return "Wednesday, Dec 16, 2026";
      const d = new Date(Date.UTC(parts[0], parts[1] - 1, parts[2] + 3));
      return d.toLocaleDateString("en-US", {
        weekday: "long",
        month: "short",
        day: "numeric",
        year: "numeric",
        timeZone: "UTC"
      });
    }

    function formatMoney(amount, currency) {
      return `${currency}${Math.round(amount).toLocaleString("en-US")}`;
    }

    function syncUrlQuery() {
      try {
        const encoded = encodeStateToBase64(appState);
        const url = new URL(window.location.href);
        url.searchParams.set("numbers", encoded);
        window.history.replaceState({}, "", url.toString());
      } catch (e) {
        // Ignore history errors in sandboxed iframes
      }
    }

    function renderAll() {
      // Apply dynamic theme and accent CSS variables
      document.documentElement.style.setProperty("--theme-color", appState.themeColor);
      document.documentElement.style.setProperty("--accent-color", appState.accentColor);

      const formattedDate = formatDisplayDate(appState.date);
      const formattedJackpot = formatMoney(appState.jackpot, appState.currency);
      const afterTaxAmount = Math.round(appState.jackpot * 0.76);
      const formattedAfterTax = formatMoney(afterTaxAmount, appState.currency);
      const resetJackpot = formatMoney(15000000, appState.currency);

      // Update Ticker & Headers
      document.getElementById("tickerTrack").textContent =
        `★ BREAKING: TIER 1 JACKPOT WON (${formattedJackpot}) ON ${appState.name.toUpperCase()} — RESULT VERIFIED BY INDEPENDENT DRAW AUDITOR • 180-DAY CLAIM WINDOW OPEN AT CLAIM.MAILDESK.WEBSITE • NEXT DRAW JACKPOT RESETS TO ${resetJackpot} ★`;

      document.getElementById("headerGameTitle").textContent = appState.name;
      document.title = `${appState.name} — Official Results (${formattedJackpot})`;

      // Update Official Draw Results Card
      document.getElementById("displayDrawDate").textContent = formattedDate;
      document.getElementById("displayJackpotAmount").textContent = formattedJackpot;
      document.getElementById("displayAfterTaxBanner").textContent = `Est. Lump-Sum After-Tax Payout: ${formattedAfterTax}`;

      // Render 3D Glossy Balls
      const ballsStage = document.getElementById("ballsStage");
      ballsStage.innerHTML = "";
      appState.numbers.forEach((num, idx) => {
        const ball = document.createElement("span");
        ball.className = "ball-3d";
        ball.style.animationDelay = `${idx * 0.05}s`;
        ball.textContent = String(num);
        ballsStage.appendChild(ball);
      });

      if (appState.bonus !== null) {
        const plus = document.createElement("span");
        plus.className = "bonus-divider";
        plus.textContent = "+";
        ballsStage.appendChild(plus);

        const bBall = document.createElement("span");
        bBall.className = "ball-3d bonus-ball";
        bBall.style.animationDelay = `${appState.numbers.length * 0.05}s`;
        bBall.title = "Bonus Ball";
        bBall.textContent = String(appState.bonus);
        ballsStage.appendChild(bBall);
      }

      // Update Ticket Details Table
      document.getElementById("tdGameName").textContent = appState.name;
      document.getElementById("tdDrawDate").textContent = formattedDate;
      const playedStr = appState.bonus !== null
        ? `${appState.numbers.join(" - ")} + [${appState.bonus}]`
        : appState.numbers.join(" - ");
      document.getElementById("tdNumbersPlayed").textContent = playedStr;
      document.getElementById("tdEstPrize").textContent = formattedJackpot;
      document.getElementById("tdAfterTaxPrize").textContent = formattedAfterTax;

      // Update Previous Draws Table
      const prevRows = [
        { date: formattedDate, nums: appState.numbers, bonus: appState.bonus, prize: formattedJackpot, status: "WON (1 Ticket)" },
        { date: "Wednesday, Dec 09, 2026", nums: [3, 14, 22, 31], bonus: null, prize: formatMoney(84000000, appState.currency), status: "Rollover" },
        { date: "Sunday, Dec 06, 2026", nums: [7, 11, 19, 28], bonus: null, prize: formatMoney(71500000, appState.currency), status: "Rollover" },
        { date: "Wednesday, Dec 02, 2026", nums: [2, 9, 24, 35], bonus: null, prize: formatMoney(58000000, appState.currency), status: "Rollover" }
      ];

      document.getElementById("prevDrawsBody").innerHTML = prevRows.map((r) => `
        <tr>
          <td style="white-space:nowrap;">${r.date}</td>
          <td>
            <div class="mini-balls-inline">
              ${r.nums.map((n) => `<span class="mini-ball">${n}</span>`).join("")}
              ${r.bonus !== null ? `<span class="mini-ball bonus">${r.bonus}</span>` : ""}
            </div>
          </td>
          <td><strong>${r.prize}</strong></td>
          <td style="color:${r.status.startsWith("WON") ? "#6ee7b7" : "var(--text-secondary)"}; font-weight:700;">${r.status}</td>
        </tr>
      `).join("");

      // Update Odds of Winning Table
      const totalMain = appState.numbers.length;
      const oddsRows = [
        { tier: "Tier 1 Jackpot", match: `All ${totalMain} Main Numbers`, payout: formattedJackpot, odds: "1 in 13,983,816" },
        { tier: "Tier 2", match: `${Math.max(2, totalMain - 1)} Main Numbers`, payout: formatMoney(250000, appState.currency), odds: "1 in 54,201" },
        { tier: "Tier 3", match: `${Math.max(2, totalMain - 2)} Main Numbers`, payout: formatMoney(2500, appState.currency), odds: "1 in 1,032" },
        { tier: "Tier 4", match: "2 Main Numbers", payout: formatMoney(25, appState.currency), odds: "1 in 57" }
      ];

      document.getElementById("oddsTableBody").innerHTML = oddsRows.map((o) => `
        <tr>
          <td><strong>${o.tier}</strong></td>
          <td>${o.match}</td>
          <td style="color:#6ee7b7; font-weight:700;">${o.payout}</td>
          <td>${o.odds}</td>
        </tr>
      `).join("");

      // Update Next Draw Info
      document.getElementById("ndDateCell").textContent = getNextDrawDate(appState.date);
      document.getElementById("ndJackpotCell").textContent = resetJackpot;
    }

    function populateCustomizerInputs() {
      document.getElementById("inpLotteryName").value = appState.name;
      document.getElementById("inpDrawDate").value = appState.date;
      document.getElementById("inpMainNumbers").value = appState.numbers.join(", ");
      document.getElementById("inpBonusBall").value = appState.bonus !== null ? String(appState.bonus) : "";
      document.getElementById("inpCurrency").value = appState.currency;
      document.getElementById("inpJackpotAmount").value = String(appState.jackpot);
      document.getElementById("inpThemeColor").value = appState.themeColor;
      document.getElementById("lblThemeHex").textContent = appState.themeColor;
      document.getElementById("inpAccentColor").value = appState.accentColor;
      document.getElementById("lblAccentHex").textContent = appState.accentColor;
    }

    function handleCustomizerChange() {
      const nameVal = document.getElementById("inpLotteryName").value.trim() || DEFAULT_STATE.name;
      const dateVal = document.getElementById("inpDrawDate").value || DEFAULT_STATE.date;
      const numsRaw = document.getElementById("inpMainNumbers").value;
      const parsedNums = numsRaw
        .split(/[\s,]+/)
        .map((n) => parseInt(n, 10))
        .filter((n) => !Number.isNaN(n) && n >= 0 && n <= 99)
        .slice(0, 10);

      const bonusRaw = document.getElementById("inpBonusBall").value.trim();
      const parsedBonus = bonusRaw !== "" && !Number.isNaN(parseInt(bonusRaw, 10))
        ? parseInt(bonusRaw, 10)
        : null;

      const currencyVal = document.getElementById("inpCurrency").value || "€";
      const jackpotVal = Math.max(1000, parseFloat(document.getElementById("inpJackpotAmount").value) || DEFAULT_STATE.jackpot);
      const themeVal = document.getElementById("inpThemeColor").value || DEFAULT_STATE.themeColor;
      const accentVal = document.getElementById("inpAccentColor").value || DEFAULT_STATE.accentColor;

      document.getElementById("lblThemeHex").textContent = themeVal;
      document.getElementById("lblAccentHex").textContent = accentVal;

      appState = {
        ...appState,
        name: nameVal,
        date: dateVal,
        numbers: parsedNums.length >= 3 ? parsedNums : appState.numbers,
        bonus: parsedBonus,
        currency: currencyVal,
        jackpot: jackpotVal,
        themeColor: themeVal,
        accentColor: accentVal
      };

      syncUrlQuery();
      renderAll();
    }

    // Customizer Drawer Toggle (Button & 'S' Shortcut)
    const customizerPanel = document.getElementById("customizerPanel");
    const toggleCustomizeBtn = document.getElementById("toggleCustomizeBtn");

    function toggleCustomizer(forceState) {
      const nextOpen = typeof forceState === "boolean" ? forceState : !customizerPanel.classList.contains("open");
      customizerPanel.classList.toggle("open", nextOpen);
      toggleCustomizeBtn.setAttribute("aria-expanded", nextOpen ? "true" : "false");
    }

    toggleCustomizeBtn.addEventListener("click", () => toggleCustomizer());
    document.getElementById("closeCustomizeBtn").addEventListener("click", () => toggleCustomizer(false));

    document.addEventListener("keydown", (e) => {
      const tag = (e.target && e.target.tagName) || "";
      if (tag === "INPUT" || tag === "TEXTAREA" || tag === "SELECT") return;
      if (e.key === "s" || e.key === "S") {
        e.preventDefault();
        toggleCustomizer();
      }
    });

    [
      "inpLotteryName",
      "inpDrawDate",
      "inpMainNumbers",
      "inpBonusBall",
      "inpCurrency",
      "inpJackpotAmount",
      "inpThemeColor",
      "inpAccentColor"
    ].forEach((id) => {
      document.getElementById(id).addEventListener("input", handleCustomizerChange);
      document.getElementById(id).addEventListener("change", handleCustomizerChange);
    });

    document.getElementById("copyShareLinkBtn").addEventListener("click", () => {
      syncUrlQuery();
      const shareUrl = window.location.href;
      const toast = document.getElementById("shareToastMsg");
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(shareUrl).then(() => {
          toast.textContent = "Share link copied to clipboard!";
        }).catch(() => {
          toast.textContent = `Share URL updated: ${shareUrl}`;
        });
      } else {
        toast.textContent = `Share URL updated: ${shareUrl}`;
      }
    });

    document.getElementById("resetDefaultBtn").addEventListener("click", () => {
      appState = { ...DEFAULT_STATE };
      populateCustomizerInputs();
      syncUrlQuery();
      renderAll();
      document.getElementById("shareToastMsg").textContent = "Reset to default Lotto Kiosk €99,000,000 draw.";
    });

    // Active anchor pill highlight on tap
    document.querySelectorAll(".nav-anchor-link").forEach((link) => {
      link.addEventListener("click", () => {
        document.querySelectorAll(".nav-anchor-link").forEach((l) => l.classList.remove("active"));
        link.classList.add("active");
      });
    });

    // Initialize from ?numbers= Base64 parameter if present
    (function init() {
      const params = new URLSearchParams(window.location.search);
      const numbersParam = params.get("numbers");
      if (numbersParam) {
        const decoded = decodeStateFromBase64(numbersParam);
        if (decoded) {
          appState = decoded;
        }
      }
      populateCustomizerInputs();
      syncUrlQuery();
      renderAll();
    })();
  </script>
</body>
</html>