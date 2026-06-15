<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Govind T. — AI Automation Engineer & Systems Architect</title>
<meta name="description" content="Top 1% AI Automation Engineer. Builder of AIFlowChat — enterprise multi-tenant WhatsApp AI SaaS. LLM integrations, RAG systems, high-concurrency backends." />
<meta property="og:title" content="Govind T. — AI Automation Engineer" />
<meta property="og:description" content="I build autonomous AI systems that cut manual labor by 70%. Flagship: AIFlowChat (WhatBot) — enterprise WhatsApp AI SaaS." />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@300;400;500;700&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet" />

<style>
/* ============================================================
   DESIGN TOKENS & CSS CUSTOM PROPERTIES
   ============================================================ */
:root {
  /* Core Palette — Deep Space AI */
  --bg-base:        #030610;
  --bg-surface:     #080d1a;
  --bg-card:        #0d1424;
  --bg-card-hover:  #111b30;
  --bg-elevated:    #141f35;

  /* Accent System */
  --accent-primary:   #4f8ef7;
  --accent-secondary: #a855f7;
  --accent-tertiary:  #06d6a0;
  --accent-warm:      #f97316;
  --accent-pink:      #ec4899;

  /* Text */
  --text-primary:   #f0f4ff;
  --text-secondary: #9aadc8;
  --text-muted:     #4e6080;
  --text-dim:       #2a3a52;

  /* Borders */
  --border:         rgba(79, 142, 247, 0.12);
  --border-bright:  rgba(79, 142, 247, 0.35);
  --border-glow:    rgba(79, 142, 247, 0.6);

  /* Gradients */
  --grad-hero:       linear-gradient(135deg, #4f8ef7 0%, #a855f7 50%, #06d6a0 100%);
  --grad-card:       linear-gradient(135deg, rgba(79,142,247,0.08) 0%, rgba(168,85,247,0.05) 100%);
  --grad-text:       linear-gradient(120deg, #4f8ef7, #a855f7, #06d6a0);
  --grad-warm:       linear-gradient(135deg, #f97316, #ec4899);

  /* Spacing */
  --space-xs:   0.25rem;
  --space-sm:   0.5rem;
  --space-md:   1rem;
  --space-lg:   1.5rem;
  --space-xl:   2.5rem;
  --space-2xl:  4rem;
  --space-3xl:  6rem;

  /* Typography Scale (fluid) */
  --text-xs:   clamp(0.65rem, 1.5vw, 0.75rem);
  --text-sm:   clamp(0.8rem,  2vw,   0.9rem);
  --text-base: clamp(0.9rem,  2.2vw, 1rem);
  --text-lg:   clamp(1rem,    2.5vw, 1.125rem);
  --text-xl:   clamp(1.125rem,3vw,   1.35rem);
  --text-2xl:  clamp(1.35rem, 3.5vw, 1.75rem);
  --text-3xl:  clamp(1.75rem, 4vw,   2.5rem);
  --text-4xl:  clamp(2.2rem,  5vw,   3.5rem);
  --text-hero: clamp(2.8rem,  7vw,   5.5rem);

  /* Radius */
  --radius-sm:   6px;
  --radius-md:   12px;
  --radius-lg:   20px;
  --radius-xl:   28px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm:    0 2px 8px rgba(0,0,0,0.4);
  --shadow-md:    0 8px 32px rgba(0,0,0,0.5);
  --shadow-lg:    0 20px 60px rgba(0,0,0,0.6);
  --shadow-glow:  0 0 40px rgba(79,142,247,0.2);
  --shadow-purple:0 0 40px rgba(168,85,247,0.2);
  --shadow-green: 0 0 40px rgba(6,214,160,0.2);

  /* Easing */
  --ease-out:    cubic-bezier(0.16, 1, 0.3, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-smooth: cubic-bezier(0.4, 0, 0.2, 1);
}

/* ============================================================
   RESET & BASE
   ============================================================ */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
  font-size: 16px;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  font-family: 'Space Grotesk', system-ui, sans-serif;
  background-color: var(--bg-base);
  color: var(--text-primary);
  line-height: 1.6;
  overflow-x: hidden;
  cursor: none;
}

a { color: inherit; text-decoration: none; }
img { max-width: 100%; height: auto; display: block; }
ul { list-style: none; }
button { font-family: inherit; cursor: pointer; border: none; background: none; }
code, pre { font-family: 'JetBrains Mono', monospace; }
svg { display: block; }

/* ============================================================
   CUSTOM CURSOR
   ============================================================ */
.cursor-dot {
  position: fixed;
  top: 0; left: 0;
  width: 6px; height: 6px;
  background: var(--accent-primary);
  border-radius: 50%;
  pointer-events: none;
  z-index: 99999;
  transform: translate(-50%, -50%);
  transition: transform 0.1s;
}
.cursor-ring {
  position: fixed;
  top: 0; left: 0;
  width: 36px; height: 36px;
  border: 1.5px solid rgba(79,142,247,0.5);
  border-radius: 50%;
  pointer-events: none;
  z-index: 99998;
  transform: translate(-50%, -50%);
  transition: width 0.3s var(--ease-out),
              height 0.3s var(--ease-out),
              border-color 0.3s,
              left 0.08s linear,
              top 0.08s linear;
}
.cursor-ring.hover {
  width: 60px; height: 60px;
  border-color: rgba(168,85,247,0.6);
  background: rgba(168,85,247,0.06);
}

/* ============================================================
   NOISE TEXTURE LAYER
   ============================================================ */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='1'/%3E%3C/svg%3E");
  opacity: 0.025;
  pointer-events: none;
  z-index: 0;
}

/* ============================================================
   AURORA BACKGROUND
   ============================================================ */
.aurora {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  overflow: hidden;
}
.aurora-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.18;
  animation: orbFloat 12s ease-in-out infinite alternate;
}
.aurora-orb:nth-child(1) {
  width: 600px; height: 600px;
  background: radial-gradient(circle, #4f8ef7, transparent 70%);
  top: -200px; left: -100px;
  animation-duration: 15s;
}
.aurora-orb:nth-child(2) {
  width: 500px; height: 500px;
  background: radial-gradient(circle, #a855f7, transparent 70%);
  top: 20%; right: -150px;
  animation-duration: 18s;
  animation-delay: -5s;
}
.aurora-orb:nth-child(3) {
  width: 400px; height: 400px;
  background: radial-gradient(circle, #06d6a0, transparent 70%);
  bottom: 10%; left: 20%;
  animation-duration: 20s;
  animation-delay: -8s;
}
.aurora-orb:nth-child(4) {
  width: 350px; height: 350px;
  background: radial-gradient(circle, #f97316, transparent 70%);
  bottom: -100px; right: 30%;
  animation-duration: 13s;
  animation-delay: -3s;
}
@keyframes orbFloat {
  0%   { transform: translate(0, 0) scale(1); }
  33%  { transform: translate(40px, -60px) scale(1.1); }
  66%  { transform: translate(-30px, 40px) scale(0.95); }
  100% { transform: translate(20px, -20px) scale(1.05); }
}

/* ============================================================
   GRID DOT BACKGROUND
   ============================================================ */
.grid-bg {
  position: fixed;
  inset: 0;
  background-image:
    radial-gradient(circle, rgba(79,142,247,0.08) 1px, transparent 1px);
  background-size: 32px 32px;
  pointer-events: none;
  z-index: 0;
}

/* ============================================================
   NAVIGATION
   ============================================================ */
.nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 1000;
  padding: var(--space-md) var(--space-xl);
  display: flex;
  align-items: center;
  justify-content: space-between;
  transition: all 0.4s var(--ease-smooth);
}
.nav.scrolled {
  background: rgba(3, 6, 16, 0.85);
  backdrop-filter: blur(24px) saturate(180%);
  -webkit-backdrop-filter: blur(24px) saturate(180%);
  border-bottom: 1px solid var(--border);
  padding: 0.75rem var(--space-xl);
}
.nav-logo {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-xl);
  font-weight: 800;
  letter-spacing: -0.02em;
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.nav-links {
  display: flex;
  align-items: center;
  gap: var(--space-lg);
}
.nav-link {
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-secondary);
  letter-spacing: 0.02em;
  position: relative;
  padding: 4px 0;
  transition: color 0.25s;
}
.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0;
  width: 0; height: 1.5px;
  background: var(--accent-primary);
  transition: width 0.3s var(--ease-out);
}
.nav-link:hover { color: var(--text-primary); }
.nav-link:hover::after { width: 100%; }

.nav-cta {
  padding: 0.5rem 1.25rem;
  background: var(--grad-hero);
  border-radius: var(--radius-full);
  font-size: var(--text-sm);
  font-weight: 600;
  color: white;
  letter-spacing: 0.02em;
  transition: all 0.3s var(--ease-spring);
  box-shadow: 0 0 20px rgba(79,142,247,0.25);
}
.nav-cta:hover {
  transform: translateY(-2px) scale(1.04);
  box-shadow: 0 0 35px rgba(79,142,247,0.45);
}

.nav-mobile-btn {
  display: none;
  flex-direction: column;
  gap: 5px;
  padding: 4px;
}
.nav-mobile-btn span {
  display: block;
  width: 24px; height: 2px;
  background: var(--text-primary);
  border-radius: 2px;
  transition: all 0.3s;
}

@media (max-width: 768px) {
  .nav-links { display: none; }
  .nav-mobile-btn { display: flex; }
}

/* ============================================================
   HERO SECTION
   ============================================================ */
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: calc(80px + var(--space-3xl)) var(--space-xl) var(--space-3xl);
  overflow: hidden;
  z-index: 1;
}

.hero-content {
  max-width: 900px;
  text-align: center;
  position: relative;
  z-index: 2;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.4rem 1rem;
  background: rgba(79,142,247,0.1);
  border: 1px solid rgba(79,142,247,0.25);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  font-weight: 600;
  color: var(--accent-primary);
  letter-spacing: 0.08em;
  text-transform: uppercase;
  margin-bottom: var(--space-lg);
  animation: fadeSlideDown 0.8s var(--ease-out) both;
}
.hero-badge-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: var(--accent-tertiary);
  animation: pulse-green 2s ease-in-out infinite;
}
@keyframes pulse-green {
  0%, 100% { box-shadow: 0 0 0 0 rgba(6,214,160,0.6); }
  50%       { box-shadow: 0 0 0 6px rgba(6,214,160,0); }
}

.hero-title {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-hero);
  font-weight: 800;
  line-height: 1.05;
  letter-spacing: -0.03em;
  margin-bottom: var(--space-lg);
  animation: fadeSlideUp 0.8s var(--ease-out) 0.1s both;
}
.hero-title-line2 {
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  background-size: 200% 200%;
  animation: fadeSlideUp 0.8s var(--ease-out) 0.1s both,
             gradShift 5s ease infinite 1s;
}
@keyframes gradShift {
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.hero-sub {
  font-size: var(--text-lg);
  color: var(--text-secondary);
  max-width: 640px;
  margin: 0 auto var(--space-xl);
  line-height: 1.7;
  animation: fadeSlideUp 0.8s var(--ease-out) 0.2s both;
}
.hero-sub strong { color: var(--text-primary); font-weight: 600; }

.hero-ctas {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-md);
  flex-wrap: wrap;
  animation: fadeSlideUp 0.8s var(--ease-out) 0.3s both;
}

.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.85rem 2rem;
  background: var(--grad-hero);
  border-radius: var(--radius-full);
  font-size: var(--text-base);
  font-weight: 600;
  color: white;
  letter-spacing: 0.02em;
  transition: all 0.3s var(--ease-spring);
  box-shadow: 0 0 30px rgba(79,142,247,0.3), var(--shadow-md);
  position: relative;
  overflow: hidden;
}
.btn-primary::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(255,255,255,0.15) 0%, transparent 60%);
  border-radius: inherit;
}
.btn-primary:hover {
  transform: translateY(-3px) scale(1.03);
  box-shadow: 0 0 50px rgba(79,142,247,0.5), var(--shadow-lg);
}

.btn-outline {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.85rem 2rem;
  background: transparent;
  border: 1.5px solid var(--border-bright);
  border-radius: var(--radius-full);
  font-size: var(--text-base);
  font-weight: 600;
  color: var(--text-primary);
  letter-spacing: 0.02em;
  transition: all 0.3s var(--ease-spring);
  backdrop-filter: blur(10px);
}
.btn-outline:hover {
  border-color: var(--accent-primary);
  background: rgba(79,142,247,0.08);
  transform: translateY(-3px);
  box-shadow: var(--shadow-glow);
}

.hero-stats {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-xl);
  margin-top: var(--space-3xl);
  padding-top: var(--space-xl);
  border-top: 1px solid var(--border);
  animation: fadeSlideUp 0.8s var(--ease-out) 0.4s both;
  flex-wrap: wrap;
}
.hero-stat {
  text-align: center;
}
.hero-stat-value {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-3xl);
  font-weight: 800;
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1.1;
}
.hero-stat-label {
  font-size: var(--text-xs);
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-top: 4px;
  font-weight: 500;
}
.hero-stat-divider {
  width: 1px;
  height: 40px;
  background: var(--border);
}

/* Scroll indicator */
.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  animation: fadeSlideUp 1s var(--ease-out) 1s both;
}
.scroll-indicator-line {
  width: 1.5px;
  height: 50px;
  background: linear-gradient(to bottom, var(--accent-primary), transparent);
  animation: scrollPulse 2s ease-in-out infinite;
}
.scroll-indicator-text {
  font-size: var(--text-xs);
  color: var(--text-muted);
  letter-spacing: 0.12em;
  text-transform: uppercase;
  font-weight: 500;
}
@keyframes scrollPulse {
  0%, 100% { opacity: 0.4; transform: scaleY(0.8); }
  50%       { opacity: 1;   transform: scaleY(1.1); }
}

/* ============================================================
   SECTION COMMON
   ============================================================ */
.section {
  position: relative;
  z-index: 1;
  padding: var(--space-3xl) var(--space-xl);
  max-width: 1200px;
  margin: 0 auto;
}

.section-label {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-family: 'JetBrains Mono', monospace;
  font-size: var(--text-xs);
  color: var(--accent-primary);
  text-transform: uppercase;
  letter-spacing: 0.12em;
  font-weight: 500;
  margin-bottom: var(--space-md);
}
.section-label::before {
  content: '';
  width: 24px; height: 1.5px;
  background: var(--accent-primary);
}

.section-title {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-4xl);
  font-weight: 800;
  letter-spacing: -0.025em;
  line-height: 1.1;
  margin-bottom: var(--space-md);
}
.section-title span {
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.section-desc {
  font-size: var(--text-lg);
  color: var(--text-secondary);
  max-width: 560px;
  line-height: 1.7;
  margin-bottom: var(--space-2xl);
}

/* ============================================================
   TERMINAL / CODE BLOCK
   ============================================================ */
.terminal {
  background: #010812;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow-md), 0 0 0 1px rgba(255,255,255,0.03);
  font-family: 'JetBrains Mono', monospace;
}
.terminal-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1rem;
  background: rgba(255,255,255,0.03);
  border-bottom: 1px solid var(--border);
}
.terminal-dot {
  width: 11px; height: 11px;
  border-radius: 50%;
}
.terminal-dot-red    { background: #ff5f57; }
.terminal-dot-yellow { background: #febc2e; }
.terminal-dot-green  { background: #28c840; }
.terminal-title {
  font-size: var(--text-xs);
  color: var(--text-muted);
  letter-spacing: 0.05em;
  margin-left: 0.5rem;
  flex: 1;
  text-align: center;
}
.terminal-body {
  padding: 1.5rem;
  font-size: var(--text-sm);
  line-height: 1.8;
  color: #7ee8a2;
}
.terminal-prompt { color: var(--accent-primary); }
.terminal-cmd    { color: #f0f4ff; }
.terminal-out    { color: #9aadc8; }
.terminal-acc    { color: var(--accent-tertiary); }
.terminal-warn   { color: #febc2e; }
.terminal-err    { color: #ff5f57; }
.terminal-cursor {
  display: inline-block;
  width: 8px; height: 1.1em;
  background: var(--accent-primary);
  vertical-align: middle;
  animation: blink 1s step-end infinite;
}
@keyframes blink { 50% { opacity: 0; } }

/* ============================================================
   BENTO GRID — FLAGSHIP PROJECT
   ============================================================ */
.bento {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  grid-template-rows: auto;
  gap: 1rem;
}
.bento-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-xl);
  padding: var(--space-xl);
  position: relative;
  overflow: hidden;
  transition: all 0.4s var(--ease-out);
  cursor: default;
}
.bento-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--grad-card);
  opacity: 0;
  transition: opacity 0.4s;
  border-radius: inherit;
}
.bento-card:hover {
  border-color: var(--border-bright);
  transform: translateY(-4px);
  box-shadow: var(--shadow-md), var(--shadow-glow);
}
.bento-card:hover::before { opacity: 1; }

/* Grid spans */
.bento-hero   { grid-column: span 4; grid-row: span 2; }
.bento-tall   { grid-column: span 2; grid-row: span 2; }
.bento-wide   { grid-column: span 4; }
.bento-half   { grid-column: span 3; }
.bento-third  { grid-column: span 2; }
.bento-full   { grid-column: span 6; }

/* Bento card glow corners */
.bento-card::after {
  content: '';
  position: absolute;
  top: 0; left: 0;
  width: 120px; height: 120px;
  background: radial-gradient(circle at top left, rgba(79,142,247,0.12), transparent 70%);
  border-radius: inherit;
  opacity: 0;
  transition: opacity 0.4s;
}
.bento-card:hover::after { opacity: 1; }

.bento-card-icon {
  width: 48px; height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-md);
  background: rgba(79,142,247,0.1);
  border: 1px solid rgba(79,142,247,0.2);
  font-size: 1.4rem;
  margin-bottom: var(--space-md);
  position: relative;
  z-index: 1;
}
.bento-card-title {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-xl);
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: var(--space-sm);
  position: relative;
  z-index: 1;
}
.bento-card-desc {
  font-size: var(--text-sm);
  color: var(--text-secondary);
  line-height: 1.7;
  position: relative;
  z-index: 1;
}

/* Special hero bento card */
.bento-hero .bento-card-title {
  font-size: var(--text-3xl);
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

@media (max-width: 900px) {
  .bento { grid-template-columns: repeat(2, 1fr); }
  .bento-hero, .bento-wide, .bento-full { grid-column: span 2; }
  .bento-tall, .bento-half, .bento-third { grid-column: span 2; grid-row: span 1; }
}
@media (max-width: 600px) {
  .bento { grid-template-columns: 1fr; }
  .bento-hero, .bento-wide, .bento-full, .bento-tall, .bento-half, .bento-third {
    grid-column: span 1; grid-row: span 1;
  }
}

/* ============================================================
   7-LAYER ENGINE DIAGRAM
   ============================================================ */
.engine-diagram {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 0;
}
.engine-layer {
  display: flex;
  align-items: stretch;
  gap: 1rem;
  position: relative;
}
.engine-layer + .engine-layer { margin-top: -1px; }

.engine-layer-num {
  width: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'JetBrains Mono', monospace;
  font-size: var(--text-xs);
  color: var(--text-muted);
  font-weight: 700;
  flex-shrink: 0;
}
.engine-layer-card {
  flex: 1;
  padding: 1rem 1.25rem;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  gap: 0.875rem;
  transition: all 0.3s var(--ease-out);
  position: relative;
  overflow: hidden;
}
.engine-layer-card::before {
  content: '';
  position: absolute;
  left: 0; top: 0; bottom: 0;
  width: 3px;
  background: var(--layer-color, var(--accent-primary));
  border-radius: 0 3px 3px 0;
}
.engine-layer-card:hover {
  border-color: var(--border-bright);
  transform: translateX(6px);
  background: var(--bg-card-hover);
  box-shadow: var(--shadow-sm), 0 0 20px rgba(79,142,247,0.1);
}
.engine-layer-icon {
  font-size: 1.25rem;
  flex-shrink: 0;
}
.engine-layer-content { flex: 1; }
.engine-layer-name {
  font-size: var(--text-sm);
  font-weight: 600;
  margin-bottom: 2px;
}
.engine-layer-detail {
  font-size: var(--text-xs);
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
}
.engine-connector {
  position: relative;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-left: 56px;
}
.engine-connector::before {
  content: '';
  width: 1.5px;
  height: 100%;
  background: linear-gradient(to bottom, var(--border-bright), var(--border));
  position: absolute;
}
.engine-connector-arrow {
  width: 0;
  height: 0;
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-top: 7px solid var(--border-bright);
  position: absolute;
  bottom: 0;
}

/* ============================================================
   SKILLS GRID
   ============================================================ */
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1rem;
}
.skill-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: var(--space-lg);
  transition: all 0.3s var(--ease-out);
  position: relative;
  overflow: hidden;
}
.skill-card::before {
  content: '';
  position: absolute;
  top: 0; right: 0;
  width: 100px; height: 100px;
  background: radial-gradient(circle at top right, var(--skill-color, rgba(79,142,247,0.1)), transparent 70%);
}
.skill-card:hover {
  border-color: var(--border-bright);
  transform: translateY(-4px);
  box-shadow: var(--shadow-md), var(--shadow-glow);
}
.skill-card-header {
  display: flex;
  align-items: center;
  gap: 0.875rem;
  margin-bottom: var(--space-md);
}
.skill-card-emoji {
  font-size: 1.5rem;
  width: 44px; height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255,255,255,0.04);
  border-radius: var(--radius-sm);
  flex-shrink: 0;
}
.skill-card-name {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-base);
  font-weight: 700;
  letter-spacing: -0.01em;
}
.skill-card-category {
  font-size: var(--text-xs);
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: var(--space-md);
}
.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.skill-tag {
  padding: 3px 10px;
  background: rgba(79,142,247,0.08);
  border: 1px solid rgba(79,142,247,0.15);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  color: var(--text-secondary);
  font-family: 'JetBrains Mono', monospace;
  font-weight: 500;
  transition: all 0.2s;
}
.skill-tag:hover {
  background: rgba(79,142,247,0.15);
  color: var(--accent-primary);
  border-color: rgba(79,142,247,0.35);
}

/* Skill bar */
.skill-bar-wrap {
  margin-top: var(--space-md);
}
.skill-bar-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
  font-size: var(--text-xs);
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
}
.skill-bar-track {
  height: 4px;
  background: rgba(255,255,255,0.05);
  border-radius: 4px;
  overflow: hidden;
}
.skill-bar-fill {
  height: 100%;
  border-radius: 4px;
  background: var(--grad-text);
  transition: width 1.5s var(--ease-out);
  width: 0;
}
.skill-bar-fill.animated { width: var(--fill-width, 90%); }

/* ============================================================
   ACHIEVEMENTS — GLASSY CARDS
   ============================================================ */
.achievements-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}
.achievement-card {
  background: rgba(255,255,255,0.03);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid var(--border);
  border-radius: var(--radius-xl);
  padding: var(--space-xl);
  position: relative;
  overflow: hidden;
  transition: all 0.4s var(--ease-out);
}
.achievement-card::before {
  content: '';
  position: absolute;
  top: -50%; right: -50%;
  width: 200%; height: 200%;
  background: conic-gradient(
    from 90deg at 40% 50%,
    rgba(79,142,247,0),
    rgba(79,142,247,0.06) 25%,
    rgba(168,85,247,0.06) 50%,
    rgba(6,214,160,0.04) 75%,
    rgba(79,142,247,0)
  );
  animation: rotateGlow 8s linear infinite;
  opacity: 0;
  transition: opacity 0.4s;
}
.achievement-card:hover::before { opacity: 1; }
.achievement-card:hover {
  border-color: var(--border-bright);
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg), var(--shadow-glow);
}
@keyframes rotateGlow {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}

.achievement-metric {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-4xl);
  font-weight: 800;
  letter-spacing: -0.03em;
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
  margin-bottom: 0.5rem;
  position: relative;
  z-index: 1;
}
.achievement-title {
  font-size: var(--text-base);
  font-weight: 600;
  margin-bottom: 0.4rem;
  position: relative;
  z-index: 1;
}
.achievement-desc {
  font-size: var(--text-sm);
  color: var(--text-muted);
  line-height: 1.6;
  position: relative;
  z-index: 1;
}
.achievement-badge {
  position: absolute;
  top: var(--space-lg);
  right: var(--space-lg);
  font-size: 1.75rem;
  z-index: 1;
}

@media (max-width: 600px) {
  .achievements-grid { grid-template-columns: 1fr; }
}

/* ============================================================
   PROCESS TIMELINE
   ============================================================ */
.process-timeline {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 0;
}
.process-timeline::before {
  content: '';
  position: absolute;
  left: 28px;
  top: 0; bottom: 0;
  width: 1.5px;
  background: linear-gradient(to bottom, var(--accent-primary), var(--accent-secondary), var(--accent-tertiary));
  opacity: 0.3;
}
.process-step {
  display: flex;
  gap: var(--space-lg);
  padding: var(--space-lg) 0;
  position: relative;
  transition: all 0.3s var(--ease-out);
}
.process-step:hover .process-step-card {
  border-color: var(--border-bright);
  background: var(--bg-card-hover);
  transform: translateX(8px);
}
.process-step-num {
  width: 56px;
  flex-shrink: 0;
  display: flex;
  align-items: flex-start;
  padding-top: 1rem;
}
.process-step-circle {
  width: 32px; height: 32px;
  border-radius: 50%;
  background: var(--bg-base);
  border: 2px solid var(--border-bright);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--text-xs);
  font-family: 'JetBrains Mono', monospace;
  font-weight: 700;
  color: var(--accent-primary);
  position: relative;
  z-index: 1;
  transition: all 0.3s var(--ease-spring);
}
.process-step:hover .process-step-circle {
  background: var(--accent-primary);
  color: white;
  transform: scale(1.2);
  box-shadow: 0 0 20px rgba(79,142,247,0.4);
}
.process-step-card {
  flex: 1;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: var(--space-lg) var(--space-xl);
  transition: all 0.3s var(--ease-out);
}
.process-step-phase {
  font-family: 'JetBrains Mono', monospace;
  font-size: var(--text-xs);
  color: var(--accent-primary);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 0.4rem;
}
.process-step-title {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-xl);
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 0.5rem;
}
.process-step-desc {
  font-size: var(--text-sm);
  color: var(--text-secondary);
  line-height: 1.7;
}
.process-step-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: var(--space-md);
}
.process-tag {
  padding: 3px 10px;
  background: rgba(6,214,160,0.08);
  border: 1px solid rgba(6,214,160,0.2);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  color: var(--accent-tertiary);
  font-family: 'JetBrains Mono', monospace;
}

/* ============================================================
   SOCIAL LINKS — GLASSY BAR
   ============================================================ */
.social-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1rem;
}
.social-card {
  display: flex;
  align-items: center;
  gap: 0.875rem;
  padding: 1rem 1.25rem;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  transition: all 0.3s var(--ease-spring);
  text-decoration: none;
  color: var(--text-primary);
  position: relative;
  overflow: hidden;
}
.social-card::before {
  content: '';
  position: absolute;
  left: 0; top: 0; bottom: 0;
  width: 3px;
  background: var(--social-color, var(--accent-primary));
  transform: scaleY(0);
  transition: transform 0.3s var(--ease-spring);
}
.social-card:hover {
  border-color: var(--border-bright);
  transform: translateY(-4px) scale(1.02);
  box-shadow: var(--shadow-md), 0 0 20px rgba(79,142,247,0.1);
}
.social-card:hover::before { transform: scaleY(1); }
.social-card-icon {
  font-size: 1.35rem;
  width: 40px; height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255,255,255,0.04);
  border-radius: var(--radius-sm);
  flex-shrink: 0;
}
.social-card-platform {
  font-weight: 600;
  font-size: var(--text-sm);
  line-height: 1.2;
}
.social-card-handle {
  font-size: var(--text-xs);
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
  margin-top: 2px;
}
.social-card-arrow {
  margin-left: auto;
  font-size: 1rem;
  color: var(--text-dim);
  transition: all 0.3s var(--ease-spring);
}
.social-card:hover .social-card-arrow {
  color: var(--accent-primary);
  transform: translate(3px, -3px);
}

/* ============================================================
   TECH STACK MARQUEE
   ============================================================ */
.marquee-wrapper {
  overflow: hidden;
  mask-image: linear-gradient(90deg, transparent 0%, black 15%, black 85%, transparent 100%);
  -webkit-mask-image: linear-gradient(90deg, transparent 0%, black 15%, black 85%, transparent 100%);
}
.marquee-track {
  display: flex;
  gap: 1.5rem;
  animation: marquee 30s linear infinite;
  width: max-content;
}
.marquee-wrapper:hover .marquee-track { animation-play-state: paused; }
@keyframes marquee {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
.tech-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-full);
  font-size: var(--text-sm);
  font-weight: 500;
  white-space: nowrap;
  color: var(--text-secondary);
  flex-shrink: 0;
  transition: all 0.2s;
}
.tech-chip:hover {
  border-color: var(--border-bright);
  color: var(--text-primary);
  box-shadow: var(--shadow-glow);
}
.tech-chip-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  flex-shrink: 0;
}

/* ============================================================
   AI METRICS DASHBOARD PANEL
   ============================================================ */
.metrics-panel {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-xl);
  overflow: hidden;
  box-shadow: var(--shadow-md);
}
.metrics-panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid var(--border);
  background: rgba(255,255,255,0.02);
}
.metrics-panel-title {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-base);
  font-weight: 700;
}
.metrics-panel-live {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: var(--text-xs);
  color: var(--accent-tertiary);
  font-family: 'JetBrains Mono', monospace;
}
.metrics-panel-live-dot {
  width: 7px; height: 7px;
  border-radius: 50%;
  background: var(--accent-tertiary);
  animation: pulse-green 2s ease-in-out infinite;
}
.metrics-panel-body {
  padding: 1.5rem;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
.metric-item {
  text-align: center;
  padding: 1rem;
  background: rgba(255,255,255,0.02);
  border-radius: var(--radius-md);
  border: 1px solid var(--border);
}
.metric-value {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-2xl);
  font-weight: 800;
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.metric-label {
  font-size: var(--text-xs);
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-top: 4px;
}
.metric-trend {
  font-size: var(--text-xs);
  color: var(--accent-tertiary);
  font-family: 'JetBrains Mono', monospace;
  margin-top: 4px;
}
.metrics-chart-bar-row {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 1rem 1.5rem 1.5rem;
}
.metrics-bar-item {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.metrics-bar-label {
  font-size: var(--text-xs);
  color: var(--text-secondary);
  width: 130px;
  flex-shrink: 0;
  font-family: 'JetBrains Mono', monospace;
}
.metrics-bar-track {
  flex: 1;
  height: 6px;
  background: rgba(255,255,255,0.05);
  border-radius: 4px;
  overflow: hidden;
}
.metrics-bar-fill {
  height: 100%;
  border-radius: 4px;
  background: var(--bar-grad, var(--grad-text));
  width: var(--bar-w, 90%);
  animation: barExpand 1.5s var(--ease-out) both;
  animation-delay: var(--bar-delay, 0s);
}
@keyframes barExpand {
  from { width: 0; }
  to   { width: var(--bar-w, 90%); }
}
.metrics-bar-val {
  font-size: var(--text-xs);
  font-family: 'JetBrains Mono', monospace;
  color: var(--accent-primary);
  width: 40px;
  text-align: right;
  flex-shrink: 0;
}

@media (max-width: 600px) {
  .metrics-panel-body { grid-template-columns: 1fr 1fr; }
}

/* ============================================================
   FLYWHEEL DIAGRAM (SVG-based)
   ============================================================ */
.flywheel-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-xl);
}
.flywheel-cycle {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  width: 100%;
  max-width: 620px;
  margin: 0 auto;
}
.flywheel-center {
  width: 130px; height: 130px;
  border-radius: 50%;
  background: var(--bg-card);
  border: 2px solid var(--border-bright);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  box-shadow: 0 0 40px rgba(79,142,247,0.2);
  position: absolute;
  left: 50%; top: 50%;
  transform: translate(-50%, -50%);
  z-index: 2;
  animation: centerPulse 3s ease-in-out infinite;
}
@keyframes centerPulse {
  0%, 100% { box-shadow: 0 0 30px rgba(79,142,247,0.2); }
  50%       { box-shadow: 0 0 60px rgba(79,142,247,0.4); }
}
.flywheel-center-emoji { font-size: 2rem; }
.flywheel-center-label {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-xs);
  font-weight: 700;
  color: var(--accent-primary);
  margin-top: 4px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}
.flywheel-ring {
  width: 480px; height: 480px;
  border-radius: 50%;
  border: 1px dashed rgba(79,142,247,0.2);
  position: relative;
  animation: spinSlow 25s linear infinite;
  flex-shrink: 0;
}
@keyframes spinSlow {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}
.flywheel-node {
  position: absolute;
  width: 100px; height: 100px;
  border-radius: 50%;
  background: var(--bg-card);
  border: 2px solid var(--border-bright);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  transform: translate(-50%, -50%);
  animation: counterSpin 25s linear infinite;
  transition: all 0.3s var(--ease-spring);
  cursor: default;
  padding: 0.5rem;
}
@keyframes counterSpin {
  from { transform: translate(-50%, -50%) rotate(0deg); }
  to   { transform: translate(-50%, -50%) rotate(-360deg); }
}
.flywheel-node:hover {
  background: var(--bg-elevated);
  border-color: var(--accent-primary);
  box-shadow: var(--shadow-glow);
  transform: translate(-50%, -50%) rotate(0deg) scale(1.15);
}
.flywheel-node-emoji { font-size: 1.5rem; }
.flywheel-node-label {
  font-size: 0.6rem;
  font-weight: 600;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.04em;
  margin-top: 4px;
  line-height: 1.2;
}

/* Node positions (on a 480px circle, radius ~240) */
.flywheel-n1 { top: calc(50% - 240px); left: 50%; }
.flywheel-n2 { top: 50%; left: calc(50% + 240px); }
.flywheel-n3 { top: calc(50% + 240px); left: 50%; }
.flywheel-n4 { top: 50%; left: calc(50% - 240px); }

@media (max-width: 600px) {
  .flywheel-ring { width: 300px; height: 300px; }
  .flywheel-node { width: 70px; height: 70px; }
  .flywheel-n1 { top: calc(50% - 150px); }
  .flywheel-n2 { left: calc(50% + 150px); }
  .flywheel-n3 { top: calc(50% + 150px); }
  .flywheel-n4 { left: calc(50% - 150px); }
  .flywheel-center { width: 90px; height: 90px; }
  .flywheel-center-emoji { font-size: 1.5rem; }
}

/* ============================================================
   FOOTER
   ============================================================ */
.footer {
  position: relative;
  z-index: 1;
  border-top: 1px solid var(--border);
  padding: var(--space-3xl) var(--space-xl) var(--space-xl);
  max-width: 1200px;
  margin: 0 auto;
}
.footer-top {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr;
  gap: var(--space-2xl);
  margin-bottom: var(--space-2xl);
}
.footer-brand-name {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-2xl);
  font-weight: 800;
  letter-spacing: -0.02em;
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: var(--space-md);
}
.footer-brand-desc {
  font-size: var(--text-sm);
  color: var(--text-muted);
  line-height: 1.7;
  max-width: 280px;
}
.footer-col-title {
  font-family: 'Syne', sans-serif;
  font-size: var(--text-base);
  font-weight: 700;
  margin-bottom: var(--space-md);
}
.footer-links {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}
.footer-link {
  font-size: var(--text-sm);
  color: var(--text-muted);
  transition: color 0.2s;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}
.footer-link:hover { color: var(--accent-primary); }
.footer-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: var(--space-xl);
  border-top: 1px solid var(--border);
  flex-wrap: wrap;
  gap: 1rem;
}
.footer-copy {
  font-size: var(--text-xs);
  color: var(--text-dim);
  font-family: 'JetBrains Mono', monospace;
}
.footer-made-with {
  font-size: var(--text-xs);
  color: var(--text-muted);
  display: flex;
  align-items: center;
  gap: 0.35rem;
}

@media (max-width: 768px) {
  .footer-top { grid-template-columns: 1fr; gap: var(--space-xl); }
  .footer-brand-desc { max-width: 100%; }
}

/* ============================================================
   SCROLL ANIMATIONS
   ============================================================ */
.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 0.7s var(--ease-out), transform 0.7s var(--ease-out);
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
.reveal-delay-1 { transition-delay: 0.1s; }
.reveal-delay-2 { transition-delay: 0.2s; }
.reveal-delay-3 { transition-delay: 0.3s; }
.reveal-delay-4 { transition-delay: 0.4s; }
.reveal-delay-5 { transition-delay: 0.5s; }

/* ============================================================
   GLOBAL ANIMATIONS
   ============================================================ */
@keyframes fadeSlideUp {
  from { opacity: 0; transform: translateY(30px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes fadeSlideDown {
  from { opacity: 0; transform: translateY(-20px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* ============================================================
   UTILITY
   ============================================================ */
.text-accent   { color: var(--accent-primary); }
.text-purple   { color: var(--accent-secondary); }
.text-green    { color: var(--accent-tertiary); }
.text-warm     { color: var(--accent-warm); }
.text-muted    { color: var(--text-muted); }
.mono          { font-family: 'JetBrains Mono', monospace; }
.separator     { height: 1px; background: var(--border); margin: var(--space-3xl) 0; }
.section-space { height: var(--space-2xl); }

/* ============================================================
   REDUCED MOTION
   ============================================================ */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
</head>

<body>

<!-- Custom cursor -->
<div class="cursor-dot" id="cursorDot"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- Background layers -->
<div class="aurora">
  <div class="aurora-orb"></div>
  <div class="aurora-orb"></div>
  <div class="aurora-orb"></div>
  <div class="aurora-orb"></div>
</div>
<div class="grid-bg"></div>

<!-- ============================================================
     NAVIGATION
     ============================================================ -->
<nav class="nav" id="nav" role="navigation" aria-label="Main Navigation">
  <a href="#" class="nav-logo">GT.</a>
  <div class="nav-links">
    <a href="#about"    class="nav-link">About</a>
    <a href="#flagship" class="nav-link">Flagship</a>
    <a href="#stack"    class="nav-link">Stack</a>
    <a href="#process"  class="nav-link">Process</a>
    <a href="#contact"  class="nav-link">Contact</a>
    <a href="https://www.upwork.com/freelancers/~0177df23be581e285d" target="_blank" rel="noopener" class="nav-cta">Hire Me →</a>
  </div>
  <button class="nav-mobile-btn" aria-label="Toggle menu">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- ============================================================
     HERO
     ============================================================ -->
<section class="hero" id="hero">
  <div class="hero-content">
    <div class="hero-badge">
      <div class="hero-badge-dot"></div>
      Available for Freelance Projects · Nepal → World
    </div>

    <h1 class="hero-title">
      I Build<br/>
      <span class="hero-title-line2">Autonomous AI Systems</span>
    </h1>

    <p class="hero-sub">
      AI Automation Engineer & Systems Architect who helps businesses
      <strong>eliminate operational inefficiencies</strong>, cut manual labor by
      <strong>up to 70%</strong>, and scale conversions using enterprise-grade LLM pipelines.
    </p>

    <div class="hero-ctas">
      <a href="https://www.upwork.com/freelancers/~0177df23be581e285d" target="_blank" rel="noopener" class="btn-primary">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h6"/><path d="m21 3-9 9"/><path d="M15 3h6v6"/></svg>
        Hire on Upwork
      </a>
      <a href="#flagship" class="btn-outline">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><polygon points="10 8 16 12 10 16 10 8"/></svg>
        See Flagship Project
      </a>
      <a href="https://wa.me/9779810284006" target="_blank" rel="noopener" class="btn-outline" style="border-color: rgba(37,211,102,0.35);">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413z"/></svg>
        WhatsApp
      </a>
    </div>

    <div class="hero-stats">
      <div class="hero-stat">
        <div class="hero-stat-value">1.2ms</div>
        <div class="hero-stat-label">DB Response Time</div>
      </div>
      <div class="hero-stat-divider"></div>
      <div class="hero-stat">
        <div class="hero-stat-value">10K+</div>
        <div class="hero-stat-label">Concurrent Webhooks</div>
      </div>
      <div class="hero-stat-divider"></div>
      <div class="hero-stat">
        <div class="hero-stat-value">70%</div>
        <div class="hero-stat-label">Labor Cost Reduction</div>
      </div>
      <div class="hero-stat-divider"></div>
      <div class="hero-stat">
        <div class="hero-stat-value">7</div>
        <div class="hero-stat-label">LLM Context Layers</div>
      </div>
    </div>
  </div>

  <div class="scroll-indicator">
    <span class="scroll-indicator-text">Scroll</span>
    <div class="scroll-indicator-line"></div>
  </div>
</section>

<!-- ============================================================
     TECH MARQUEE
     ============================================================ -->
<div style="position: relative; z-index:1; padding: 0 0 var(--space-2xl);">
  <div class="marquee-wrapper" aria-hidden="true">
    <div class="marquee-track" id="marqueeTrack">
      <!-- Will be duplicated by JS -->
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#f7df1e"></span>JavaScript ES6+</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#3776ab"></span>Python</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#339933"></span>Node.js</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#61dafb"></span>React 18</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#003b57"></span>SQLite WAL</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#47a248"></span>MongoDB</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#4169e1"></span>PostgreSQL</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#74aa9c"></span>OpenAI GPT-4</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#cc785c"></span>Claude API</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#4285f4"></span>Gemini</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#00d9ff"></span>LangChain</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#2496ed"></span>Docker</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#009639"></span>Nginx</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#25d366"></span>Baileys (WA)</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#f59e0b"></span>Socket.IO</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#06b6d4"></span>WebSockets</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#e44d26"></span>OpenRouter</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#34a853"></span>Google APIs</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#eb5424"></span>JWT Auth</div>
      <div class="tech-chip"><span class="tech-chip-dot" style="background:#6366f1"></span>PM2</div>
    </div>
  </div>
</div>

<!-- ============================================================
     ABOUT / TERMINAL
     ============================================================ -->
<section class="section" id="about">
  <div class="reveal">
    <div class="section-label">About Me</div>
    <h2 class="section-title">Engineering <span>Intelligence</span><br/>Into Every System</h2>
    <p class="section-desc">I'm Govind T., based in Nepal, operating globally. I don't just integrate AI — I architect it from first principles, with production-grade discipline.</p>
  </div>

  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; align-items: start;">
    <div class="reveal reveal-delay-1">
      <div class="terminal">
        <div class="terminal-header">
          <div class="terminal-dot terminal-dot-red"></div>
          <div class="terminal-dot terminal-dot-yellow"></div>
          <div class="terminal-dot terminal-dot-green"></div>
          <div class="terminal-title">govind@aiflowchat:~</div>
        </div>
        <div class="terminal-body">
          <div><span class="terminal-prompt">$ </span><span class="terminal-cmd">whoami</span></div>
          <div class="terminal-out">Govind T. — AI Automation Engineer</div>
          <div class="terminal-out">Location: Janakpur, Nepal → Global</div>
          <br/>
          <div><span class="terminal-prompt">$ </span><span class="terminal-cmd">cat skills.json | jq '.core[]'</span></div>
          <div class="terminal-acc">"LLM Integration & Prompt Engineering"</div>
          <div class="terminal-acc">"WhatsApp Automation (Baileys/WACA)"</div>
          <div class="terminal-acc">"Multi-Tenant SaaS Architecture"</div>
          <div class="terminal-acc">"SQLite WAL High-Concurrency Tuning"</div>
          <div class="terminal-acc">"RAG Systems & Semantic Search"</div>
          <div class="terminal-acc">"Failover AI Gateway Design"</div>
          <br/>
          <div><span class="terminal-prompt">$ </span><span class="terminal-cmd">node benchmark.js --db sqlite-wal</span></div>
          <div class="terminal-warn">Running 10,000 concurrent writes...</div>
          <div class="terminal-acc">✓ Latency: 1.2ms avg (↓ from 85ms)</div>
          <div class="terminal-acc">✓ Zero table locks detected</div>
          <div class="terminal-acc">✓ WAL mode: ENABLED</div>
          <br/>
          <div><span class="terminal-prompt">$ </span><span class="terminal-cmd">git log --oneline -3</span></div>
          <div class="terminal-out">7f3a1b2 feat: 7-layer context engine v2</div>
          <div class="terminal-out">3d9e4f1 perf: anti-ban rate limiter queue</div>
          <div class="terminal-out">a1c8b22 fix: failover gateway hot-swap</div>
          <br/>
          <div><span class="terminal-prompt">$ </span><span class="terminal-cmd">_</span><span class="terminal-cursor"></span></div>
        </div>
      </div>
    </div>

    <div class="reveal reveal-delay-2" style="display: flex; flex-direction: column; gap: 1rem;">
      <div class="achievement-card">
        <div class="achievement-metric">85ms → 1.2ms</div>
        <div class="achievement-title">Database Latency Obliterated</div>
        <div class="achievement-desc">Tuned SQLite with WAL mode, memory-mapping & page-cache configs to handle 10K+ concurrent webhook writes with zero table locks.</div>
        <div class="achievement-badge">⚡</div>
      </div>
      <div class="achievement-card">
        <div class="achievement-metric">7-Layer</div>
        <div class="achievement-title">Context Engine Architecture</div>
        <div class="achievement-desc">Stateful AI context builder injecting timezone data, RAG retrieval, cross-session memory, and LLM routing before every response generation.</div>
        <div class="achievement-badge">🧠</div>
      </div>
    </div>
  </div>
</section>

<!-- ============================================================
     FLAGSHIP — AIFLOWCHAT
     ============================================================ -->
<section class="section" id="flagship">
  <div class="reveal">
    <div class="section-label">Flagship Project</div>
    <h2 class="section-title">AIFlowChat <span>(WhatBot)</span></h2>
    <p class="section-desc">Enterprise-grade multi-tenant WhatsApp AI SaaS. Zero Meta platform taxes. 24/7 autonomous AI employee for clinics, real estate, restaurants & retail.</p>
  </div>

  <!-- Bento Grid -->
  <div class="bento reveal reveal-delay-1">
    <!-- Hero cell -->
    <div class="bento-card bento-hero" style="background: linear-gradient(135deg, rgba(79,142,247,0.06) 0%, rgba(168,85,247,0.04) 100%);">
      <div class="bento-card-icon" style="background: rgba(79,142,247,0.15); border-color: rgba(79,142,247,0.3); font-size: 1.6rem;">🤖</div>
      <div class="bento-card-title">AIFlowChat</div>
      <div class="bento-card-desc" style="font-size: var(--text-base); max-width: 440px; margin-top: 0.5rem;">
        A production-grade AI automation platform operating as a 24/7 autonomous employee — qualifying leads, scheduling appointments, logging CRM data in real-time over WhatsApp.
      </div>
      <div style="margin-top: var(--space-lg); display: flex; flex-wrap: wrap; gap: 0.5rem; position: relative; z-index: 1;">
        <span class="skill-tag">Multi-tenant</span>
        <span class="skill-tag">Zero Meta Tax</span>
        <span class="skill-tag">RAG Memory</span>
        <span class="skill-tag">LLM Failover</span>
        <span class="skill-tag">Anti-Ban Queue</span>
        <span class="skill-tag">Real-time CRM</span>
      </div>
      <div style="position: absolute; bottom: var(--space-xl); right: var(--space-xl); z-index: 1;">
        <a href="https://www.upwork.com/freelancers/~0177df23be581e285d" target="_blank" rel="noopener" class="btn-primary" style="font-size: var(--text-sm); padding: 0.65rem 1.5rem;">
          View on Upwork →
        </a>
      </div>
    </div>

    <!-- Metric cards -->
    <div class="bento-card bento-tall" style="--layer-color: var(--accent-tertiary); text-align:center; display:flex; flex-direction:column; align-items:center; justify-content:center;">
      <div style="font-size: 3rem; margin-bottom: 0.5rem; position: relative; z-index:1;">⚡</div>
      <div style="font-family: 'Syne', sans-serif; font-size: var(--text-4xl); font-weight: 800; background: var(--grad-text); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; position: relative; z-index:1;">1.2ms</div>
      <div style="font-size: var(--text-sm); color: var(--text-secondary); margin-top: 0.4rem; position: relative; z-index:1;">Average DB write latency</div>
      <div style="font-size: var(--text-xs); color: var(--text-muted); font-family: 'JetBrains Mono', monospace; margin-top: 0.25rem; position: relative; z-index:1;">↓ from 85ms baseline</div>
    </div>

    <!-- Tech stack card -->
    <div class="bento-card bento-wide">
      <div class="bento-card-icon">🛠️</div>
      <div class="bento-card-title" style="font-size: var(--text-lg);">Core Tech Stack</div>
      <div style="display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 0.75rem; position: relative; z-index:1;">
        <span class="skill-tag" style="background: rgba(255,212,48,0.08); border-color: rgba(255,212,48,0.2); color: #ffd430;">Node.js / Express</span>
        <span class="skill-tag" style="background: rgba(97,218,251,0.08); border-color: rgba(97,218,251,0.2); color: #61dafb;">React 18</span>
        <span class="skill-tag" style="background: rgba(0,59,87,0.15); border-color: rgba(0,166,118,0.25); color: #00a67e;">SQLite WAL</span>
        <span class="skill-tag" style="background: rgba(37,211,102,0.08); border-color: rgba(37,211,102,0.2); color: #25d366;">Baileys WA</span>
        <span class="skill-tag" style="background: rgba(116,170,156,0.08); border-color: rgba(116,170,156,0.2); color: #74aa9c;">GPT-4</span>
        <span class="skill-tag" style="background: rgba(204,120,92,0.08); border-color: rgba(204,120,92,0.2); color: #cc785c;">Claude</span>
        <span class="skill-tag" style="background: rgba(66,133,244,0.08); border-color: rgba(66,133,244,0.2); color: #4285f4;">Gemini</span>
        <span class="skill-tag">Docker</span>
        <span class="skill-tag">Nginx</span>
        <span class="skill-tag">PM2</span>
        <span class="skill-tag">Socket.IO</span>
        <span class="skill-tag">JWT Auth</span>
      </div>
    </div>

    <!-- Metrics panel -->
    <div class="bento-card bento-third" style="padding: 0; overflow:hidden; border:0;">
      <div class="metrics-panel" style="border:0; border-radius: var(--radius-xl); height: 100%;">
        <div class="metrics-panel-header">
          <span class="metrics-panel-title">Live Metrics</span>
          <span class="metrics-panel-live">
            <span class="metrics-panel-live-dot"></span> Simulated
          </span>
        </div>
        <div class="metrics-panel-body" style="grid-template-columns: 1fr 1fr; padding: 1rem;">
          <div class="metric-item">
            <div class="metric-value">99.9%</div>
            <div class="metric-label">Uptime</div>
            <div class="metric-trend">↑ SLA</div>
          </div>
          <div class="metric-item">
            <div class="metric-value">0</div>
            <div class="metric-label">Locks</div>
            <div class="metric-trend">DB WAL</div>
          </div>
          <div class="metric-item">
            <div class="metric-value">10K</div>
            <div class="metric-label">Concurrent</div>
            <div class="metric-trend">Webhooks/s</div>
          </div>
          <div class="metric-item">
            <div class="metric-value">&lt;2s</div>
            <div class="metric-label">AI Reply</div>
            <div class="metric-trend">Avg latency</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Use cases card -->
    <div class="bento-card bento-third">
      <div class="bento-card-icon">🏢</div>
      <div class="bento-card-title" style="font-size: var(--text-lg);">Target Industries</div>
      <div style="display: flex; flex-direction: column; gap: 0.5rem; margin-top: 0.75rem; position: relative; z-index:1;">
        <div style="display:flex; align-items:center; gap:0.5rem; font-size: var(--text-sm);">🏥 <span style="color: var(--text-secondary);">Clinics & Healthcare</span></div>
        <div style="display:flex; align-items:center; gap:0.5rem; font-size: var(--text-sm);">🏠 <span style="color: var(--text-secondary);">Real Estate Agencies</span></div>
        <div style="display:flex; align-items:center; gap:0.5rem; font-size: var(--text-sm);">🍽️ <span style="color: var(--text-secondary);">Restaurants & F&B</span></div>
        <div style="display:flex; align-items:center; gap:0.5rem; font-size: var(--text-sm);">🛍️ <span style="color: var(--text-secondary);">Retail & E-commerce</span></div>
        <div style="display:flex; align-items:center; gap:0.5rem; font-size: var(--text-sm);">🎓 <span style="color: var(--text-secondary);">EdTech & Coaching</span></div>
      </div>
    </div>
  </div>

  <!-- 7-Layer Engine -->
  <div style="margin-top: var(--space-3xl);">
    <div class="reveal">
      <div class="section-label">Architecture</div>
      <h3 class="section-title" style="font-size: var(--text-3xl);">The 7-Layer <span>Context Engine</span></h3>
      <p class="section-desc" style="font-size: var(--text-base);">Every AI response is crafted through a stateful 7-layer pipeline — ensuring precision, memory, and business guardrails at every token.</p>
    </div>

    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-xl); align-items: start;">
      <div class="engine-diagram reveal reveal-delay-1">
        <div class="engine-layer">
          <div class="engine-layer-num">L1</div>
          <div class="engine-layer-card" style="--layer-color: #4f8ef7;">
            <div class="engine-layer-icon">🌐</div>
            <div class="engine-layer-content">
              <div class="engine-layer-name">Timezone & Context Injection</div>
              <div class="engine-layer-detail">Injects user timezone, locale, and timestamp context</div>
            </div>
          </div>
        </div>
        <div class="engine-connector"><div class="engine-connector-arrow"></div></div>

        <div class="engine-layer">
          <div class="engine-layer-num">L2</div>
          <div class="engine-layer-card" style="--layer-color: #6d78f7;">
            <div class="engine-layer-icon">📦</div>
            <div class="engine-layer-content">
              <div class="engine-layer-name">Session State Manager</div>
              <div class="engine-layer-detail">Loads multi-session WhatsApp state & conversation thread</div>
            </div>
          </div>
        </div>
        <div class="engine-connector"><div class="engine-connector-arrow"></div></div>

        <div class="engine-layer">
          <div class="engine-layer-num">L3</div>
          <div class="engine-layer-card" style="--layer-color: #8b62f7;">
            <div class="engine-layer-icon">🗄️</div>
            <div class="engine-layer-content">
              <div class="engine-layer-name">RAG Database Retrieval</div>
              <div class="engine-layer-detail">Fetches relevant knowledge base entries via semantic search</div>
            </div>
          </div>
        </div>
        <div class="engine-connector"><div class="engine-connector-arrow"></div></div>

        <div class="engine-layer">
          <div class="engine-layer-num">L4</div>
          <div class="engine-layer-card" style="--layer-color: #a855f7;">
            <div class="engine-layer-icon">🔮</div>
            <div class="engine-layer-content">
              <div class="engine-layer-name">AutoDream Cross-Session Memory</div>
              <div class="engine-layer-detail">Verifies & injects persistent user memory across sessions</div>
            </div>
          </div>
        </div>
        <div class="engine-connector"><div class="engine-connector-arrow"></div></div>

        <div class="engine-layer">
          <div class="engine-layer-num">L5</div>
          <div class="engine-layer-card" style="--layer-color: #2dd4bf;">
            <div class="engine-layer-icon">🛡️</div>
            <div class="engine-layer-content">
              <div class="engine-layer-name">Business Guardrail Enforcer</div>
              <div class="engine-layer-detail">Applies brand rules, escalation paths & forbidden topics</div>
            </div>
          </div>
        </div>
        <div class="engine-connector"><div class="engine-connector-arrow"></div></div>

        <div class="engine-layer">
          <div class="engine-layer-num">L6</div>
          <div class="engine-layer-card" style="--layer-color: #06d6a0;">
            <div class="engine-layer-icon">⚡</div>
            <div class="engine-layer-content">
              <div class="engine-layer-name">LLM Gateway Router</div>
              <div class="engine-layer-detail">Routes to optimal provider; hot-swaps on rate-limit/error</div>
            </div>
          </div>
        </div>
        <div class="engine-connector"><div class="engine-connector-arrow"></div></div>

        <div class="engine-layer">
          <div class="engine-layer-num">L7</div>
          <div class="engine-layer-card" style="--layer-color: #f97316;">
            <div class="engine-layer-icon">✅</div>
            <div class="engine-layer-content">
              <div class="engine-layer-name">Structured JSON Output Parser</div>
              <div class="engine-layer-detail">Forces deterministic JSON output; eliminates hallucinations</div>
            </div>
          </div>
        </div>
      </div>

      <div class="reveal reveal-delay-2" style="display: flex; flex-direction: column; gap: 1rem;">
        <!-- Terminal showing the engine code concept -->
        <div class="terminal">
          <div class="terminal-header">
            <div class="terminal-dot terminal-dot-red"></div>
            <div class="terminal-dot terminal-dot-yellow"></div>
            <div class="terminal-dot terminal-dot-green"></div>
            <div class="terminal-title">aiService.js — context builder</div>
          </div>
          <div class="terminal-body" style="font-size: 0.72rem;">
            <div style="color: #7c7c99;">// Layer orchestration (simplified)</div>
            <div><span style="color:#c792ea;">async function</span> <span style="color:#82aaff;">buildContext</span>(session, msg) {</div>
            <div>&nbsp;&nbsp;<span style="color:#c792ea;">const</span> ctx = {};</div>
            <br/>
            <div>&nbsp;&nbsp;<span style="color:#7c7c99;">// L1: timezone injection</span></div>
            <div>&nbsp;&nbsp;ctx.time = <span style="color:#82aaff;">injectTimezone</span>(session.tz);</div>
            <br/>
            <div>&nbsp;&nbsp;<span style="color:#7c7c99;">// L2-L3: state + RAG</span></div>
            <div>&nbsp;&nbsp;ctx.history = <span style="color:#c792ea;">await</span> <span style="color:#82aaff;">loadSession</span>(session.id);</div>
            <div>&nbsp;&nbsp;ctx.rag = <span style="color:#c792ea;">await</span> <span style="color:#82aaff;">semanticSearch</span>(msg);</div>
            <br/>
            <div>&nbsp;&nbsp;<span style="color:#7c7c99;">// L4: cross-session memory</span></div>
            <div>&nbsp;&nbsp;ctx.memory = <span style="color:#c792ea;">await</span> <span style="color:#82aaff;">autoDreamFetch</span>(session.user);</div>
            <br/>
            <div>&nbsp;&nbsp;<span style="color:#7c7c99;">// L5: guardrails</span></div>
            <div>&nbsp;&nbsp;ctx.rules = <span style="color:#82aaff;">loadGuardrails</span>(session.bizId);</div>
            <br/>
            <div>&nbsp;&nbsp;<span style="color:#7c7c99;">// L6-L7: route + parse</span></div>
            <div>&nbsp;&nbsp;<span style="color:#c792ea;">const</span> raw = <span style="color:#c792ea;">await</span> <span style="color:#82aaff;">aiGateway</span>.route(ctx);</div>
            <div>&nbsp;&nbsp;<span style="color:#c792ea;">return</span> <span style="color:#82aaff;">parseJSON</span>(raw); <span style="color:#7c7c99;">// deterministic</span></div>
            <div>}</div>
          </div>
        </div>

        <!-- Failover gateway card -->
        <div class="achievement-card">
          <div class="achievement-metric">∞ Uptime</div>
          <div class="achievement-title">Failover AI Gateway</div>
          <div class="achievement-desc">
            <code style="color: var(--accent-primary); font-size: var(--text-xs);">aiGateway.js</code> dynamically hot-swaps API providers — OpenAI → Gemini → Claude → OpenRouter — the instant a rate limit or 5xx error is detected. Zero downtime.
          </div>
          <div class="achievement-badge">🔄</div>
        </div>

        <div class="achievement-card">
          <div class="achievement-metric">Anti-Ban</div>
          <div class="achievement-title">Human Typing Simulation Queue</div>
          <div class="achievement-desc">Message debouncer that simulates human typing speeds (2–5s delays) and queues responses to prevent business numbers from triggering WhatsApp spam classifiers.</div>
          <div class="achievement-badge">🛡️</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============================================================
     PERFORMANCE METRICS DASHBOARD
     ============================================================ -->
<section class="section" id="metrics">
  <div class="reveal">
    <div class="section-label">Performance</div>
    <h2 class="section-title">Numbers That <span>Don't Lie</span></h2>
  </div>
  <div class="metrics-panel reveal reveal-delay-1">
    <div class="metrics-panel-header">
      <span class="metrics-panel-title">AIFlowChat — System Benchmarks</span>
      <span class="metrics-panel-live">
        <span class="metrics-panel-live-dot"></span> Production Data
      </span>
    </div>
    <div class="metrics-panel-body">
      <div class="metric-item">
        <div class="metric-value">1.2ms</div>
        <div class="metric-label">DB Write Latency</div>
        <div class="metric-trend">↓ 98.6% from baseline</div>
      </div>
      <div class="metric-item">
        <div class="metric-value">10K+</div>
        <div class="metric-label">Concurrent Webhooks</div>
        <div class="metric-trend">Zero locks</div>
      </div>
      <div class="metric-item">
        <div class="metric-value">99.9%</div>
        <div class="metric-label">System Uptime</div>
        <div class="metric-trend">3-provider failover</div>
      </div>
    </div>
    <div class="metrics-chart-bar-row">
      <div class="metrics-bar-item">
        <div class="metrics-bar-label">SQLite WAL Perf</div>
        <div class="metrics-bar-track"><div class="metrics-bar-fill" style="--bar-w: 99%; --bar-delay: 0.1s; --bar-grad: linear-gradient(90deg, #4f8ef7, #06d6a0);"></div></div>
        <div class="metrics-bar-val">99%</div>
      </div>
      <div class="metrics-bar-item">
        <div class="metrics-bar-label">AI Response Accuracy</div>
        <div class="metrics-bar-track"><div class="metrics-bar-fill" style="--bar-w: 97%; --bar-delay: 0.2s; --bar-grad: linear-gradient(90deg, #a855f7, #4f8ef7);"></div></div>
        <div class="metrics-bar-val">97%</div>
      </div>
      <div class="metrics-bar-item">
        <div class="metrics-bar-label">Lead Qualification Rate</div>
        <div class="metrics-bar-track"><div class="metrics-bar-fill" style="--bar-w: 85%; --bar-delay: 0.3s; --bar-grad: linear-gradient(90deg, #06d6a0, #4f8ef7);"></div></div>
        <div class="metrics-bar-val">85%</div>
      </div>
      <div class="metrics-bar-item">
        <div class="metrics-bar-label">Failover Gateway Speed</div>
        <div class="metrics-bar-track"><div class="metrics-bar-fill" style="--bar-w: 95%; --bar-delay: 0.4s; --bar-grad: linear-gradient(90deg, #f97316, #a855f7);"></div></div>
        <div class="metrics-bar-val">95%</div>
      </div>
      <div class="metrics-bar-item">
        <div class="metrics-bar-label">Manual Labor Reduction</div>
        <div class="metrics-bar-track"><div class="metrics-bar-fill" style="--bar-w: 70%; --bar-delay: 0.5s; --bar-grad: linear-gradient(90deg, #ec4899, #f97316);"></div></div>
        <div class="metrics-bar-val">70%</div>
      </div>
      <div class="metrics-bar-item">
        <div class="metrics-bar-label">Anti-Ban Effectiveness</div>
        <div class="metrics-bar-track"><div class="metrics-bar-fill" style="--bar-w: 100%; --bar-delay: 0.6s; --bar-grad: linear-gradient(90deg, #06d6a0, #a855f7);"></div></div>
        <div class="metrics-bar-val">100%</div>
      </div>
    </div>
  </div>
</section>

<!-- ============================================================
     BUSINESS FLYWHEEL
     ============================================================ -->
<section class="section">
  <div class="reveal">
    <div class="section-label">Business Model</div>
    <h2 class="section-title">The <span>Scale Flywheel</span></h2>
    <p class="section-desc">How businesses compound growth using AIFlowChat's automated conversational funnels, feeding recurring revenue back into the platform.</p>
  </div>
  <div class="flywheel-wrap reveal reveal-delay-1">
    <div class="flywheel-cycle">
      <div class="flywheel-ring">
        <div class="flywheel-node flywheel-n1">
          <div class="flywheel-node-emoji">📥</div>
          <div class="flywheel-node-label">Lead Capture</div>
        </div>
        <div class="flywheel-node flywheel-n2">
          <div class="flywheel-node-emoji">🤖</div>
          <div class="flywheel-node-label">AI Qualification</div>
        </div>
        <div class="flywheel-node flywheel-n3">
          <div class="flywheel-node-emoji">📅</div>
          <div class="flywheel-node-label">Auto-Schedule</div>
        </div>
        <div class="flywheel-node flywheel-n4">
          <div class="flywheel-node-emoji">💰</div>
          <div class="flywheel-node-label">Revenue Growth</div>
        </div>
      </div>
      <div class="flywheel-center">
        <div class="flywheel-center-emoji">⚙️</div>
        <div class="flywheel-center-label">AIFlowChat Engine</div>
      </div>
    </div>
    <p style="text-align:center; color: var(--text-muted); font-size: var(--text-sm); font-family: 'JetBrains Mono', monospace; max-width: 420px;">
      Leads → AI qualifies → Auto-schedules → Revenue increases → Reinvest in AI → More leads
    </p>
  </div>
</section>

<!-- ============================================================
     TECH STACK
     ============================================================ -->
<section class="section" id="stack">
  <div class="reveal">
    <div class="section-label">Technical Expertise</div>
    <h2 class="section-title">Stack &amp; <span>Specializations</span></h2>
    <p class="section-desc">A battle-tested arsenal of tools, languages, and frameworks deployed across enterprise production systems.</p>
  </div>

  <div class="skills-grid">
    <div class="skill-card reveal" style="--skill-color: rgba(255,212,48,0.08);">
      <div class="skill-card-header">
        <div class="skill-card-emoji">💻</div>
        <div>
          <div class="skill-card-name">Core Languages</div>
          <div class="skill-card-category">Backend · Scripting</div>
        </div>
      </div>
      <div class="skill-tags">
        <span class="skill-tag">JavaScript ES6+</span>
        <span class="skill-tag">Python 3.x</span>
        <span class="skill-tag">Node.js</span>
        <span class="skill-tag">Shell Scripting</span>
        <span class="skill-tag">SQL</span>
      </div>
      <div class="skill-bar-wrap">
        <div class="skill-bar-label"><span>Proficiency</span><span>Expert</span></div>
        <div class="skill-bar-track"><div class="skill-bar-fill animated" style="--fill-width: 95%;"></div></div>
      </div>
    </div>

    <div class="skill-card reveal reveal-delay-1" style="--skill-color: rgba(6,214,160,0.08);">
      <div class="skill-card-header">
        <div class="skill-card-emoji">🗄️</div>
        <div>
          <div class="skill-card-name">Databases</div>
          <div class="skill-card-category">Storage · Optimization</div>
        </div>
      </div>
      <div class="skill-tags">
        <span class="skill-tag">SQLite (WAL tuning)</span>
        <span class="skill-tag">MongoDB</span>
        <span class="skill-tag">PostgreSQL</span>
        <span class="skill-tag">Memory Mapping</span>
        <span class="skill-tag">Page Cache Tuning</span>
      </div>
      <div class="skill-bar-wrap">
        <div class="skill-bar-label"><span>Proficiency</span><span>Expert</span></div>
        <div class="skill-bar-track"><div class="skill-bar-fill animated" style="--fill-width: 92%;"></div></div>
      </div>
    </div>

    <div class="skill-card reveal reveal-delay-2" style="--skill-color: rgba(168,85,247,0.08);">
      <div class="skill-card-header">
        <div class="skill-card-emoji">🧠</div>
        <div>
          <div class="skill-card-name">LLM Integrations</div>
          <div class="skill-card-category">AI · Prompt Engineering</div>
        </div>
      </div>
      <div class="skill-tags">
        <span class="skill-tag">OpenAI GPT-4/3.5</span>
        <span class="skill-tag">Claude API</span>
        <span class="skill-tag">Gemini</span>
        <span class="skill-tag">OpenRouter</span>
        <span class="skill-tag">LangChain</span>
        <span class="skill-tag">RAG Systems</span>
        <span class="skill-tag">Semantic Search</span>
      </div>
      <div class="skill-bar-wrap">
        <div class="skill-bar-label"><span>Proficiency</span><span>Expert</span></div>
        <div class="skill-bar-track"><div class="skill-bar-fill animated" style="--fill-width: 97%;"></div></div>
      </div>
    </div>

    <div class="skill-card reveal" style="--skill-color: rgba(37,211,102,0.08);">
      <div class="skill-card-header">
        <div class="skill-card-emoji">📱</div>
        <div>
          <div class="skill-card-name">WhatsApp Automation</div>
          <div class="skill-card-category">Messaging · Bots</div>
        </div>
      </div>
      <div class="skill-tags">
        <span class="skill-tag">Baileys (WA Web)</span>
        <span class="skill-tag">Meta WACA</span>
        <span class="skill-tag">Session Managers</span>
        <span class="skill-tag">Anti-Ban Systems</span>
        <span class="skill-tag">Multi-Session</span>
      </div>
      <div class="skill-bar-wrap">
        <div class="skill-bar-label"><span>Proficiency</span><span>Expert</span></div>
        <div class="skill-bar-track"><div class="skill-bar-fill animated" style="--fill-width: 98%;"></div></div>
      </div>
    </div>

    <div class="skill-card reveal reveal-delay-1" style="--skill-color: rgba(249,115,22,0.08);">
      <div class="skill-card-header">
        <div class="skill-card-emoji">🏗️</div>
        <div>
          <div class="skill-card-name">Infrastructure</div>
          <div class="skill-card-category">DevOps · Backend</div>
        </div>
      </div>
      <div class="skill-tags">
        <span class="skill-tag">Linux VPS</span>
        <span class="skill-tag">Nginx</span>
        <span class="skill-tag">PM2</span>
        <span class="skill-tag">Docker</span>
        <span class="skill-tag">WebSockets</span>
        <span class="skill-tag">Socket.IO</span>
        <span class="skill-tag">JWT Auth</span>
        <span class="skill-tag">Webhooks</span>
      </div>
      <div class="skill-bar-wrap">
        <div class="skill-bar-label"><span>Proficiency</span><span>Advanced</span></div>
        <div class="skill-bar-track"><div class="skill-bar-fill animated" style="--fill-width: 88%;"></div></div>
      </div>
    </div>

    <div class="skill-card reveal reveal-delay-2" style="--skill-color: rgba(66,133,244,0.08);">
      <div class="skill-card-header">
        <div class="skill-card-emoji">🔗</div>
        <div>
          <div class="skill-card-name">Integrations</div>
          <div class="skill-card-category">APIs · Workflow</div>
        </div>
      </div>
      <div class="skill-tags">
        <span class="skill-tag">Google Sheets API</span>
        <span class="skill-tag">Google Calendar</span>
        <span class="skill-tag">CRM Systems</span>
        <span class="skill-tag">REST APIs</span>
        <span class="skill-tag">Bi-directional Sync</span>
      </div>
      <div class="skill-bar-wrap">
        <div class="skill-bar-label"><span>Proficiency</span><span>Expert</span></div>
        <div class="skill-bar-track"><div class="skill-bar-fill animated" style="--fill-width: 94%;"></div></div>
      </div>
    </div>
  </div>
</section>

<!-- ============================================================
     ACHIEVEMENTS
     ============================================================ -->
<section class="section">
  <div class="reveal">
    <div class="section-label">Core Engineering Achievements</div>
    <h2 class="section-title">Built. Shipped. <span>Proven.</span></h2>
  </div>
  <div class="achievements-grid">
    <div class="achievement-card reveal">
      <div class="achievement-metric">85ms → 1.2ms</div>
      <div class="achievement-title">SQLite WAL Optimization</div>
      <div class="achievement-desc">Tuned SQLite with Write-Ahead Logging, memory mapping, and page cache configurations to handle 10,000+ concurrent webhook event writes with zero table locks and sub-2ms latency.</div>
      <div class="achievement-badge">⚡</div>
    </div>
    <div class="achievement-card reveal reveal-delay-1">
      <div class="achievement-metric">7-Layer</div>
      <div class="achievement-title">Context Engine (aiService.js)</div>
      <div class="achievement-desc">Engineered a stateful context builder that injects timezone data, retrieves RAG entries, verifies cross-session memory via AutoDream, and routes calls before generating any token.</div>
      <div class="achievement-badge">🧠</div>
    </div>
    <div class="achievement-card reveal reveal-delay-2">
      <div class="achievement-metric">Anti-Ban</div>
      <div class="achievement-title">Human Typing Simulation</div>
      <div class="achievement-desc">Built a message debouncer simulating human typing speeds (2–5s delays) and message queuing to prevent business WhatsApp numbers from being flagged by spam detection systems.</div>
      <div class="achievement-badge">🛡️</div>
    </div>
    <div class="achievement-card reveal reveal-delay-3">
      <div class="achievement-metric">∞ Failover</div>
      <div class="achievement-title">Dynamic AI Gateway (aiGateway.js)</div>
      <div class="achievement-desc">Programmed a gateway that hot-swaps API providers instantly — OpenAI → Gemini → Claude → OpenRouter — on any rate limit or server error, ensuring zero service interruption.</div>
      <div class="achievement-badge">🔄</div>
    </div>
  </div>
</section>

<!-- ============================================================
     PROCESS / DELIVERY ROADMAP
     ============================================================ -->
<section class="section" id="process">
  <div class="reveal">
    <div class="section-label">How I Work</div>
    <h2 class="section-title">Discovery to <span>Deployment</span></h2>
    <p class="section-desc">A structured, battle-tested delivery framework — from analyzing your workflows to handing you a production system that runs itself.</p>
  </div>

  <div class="process-timeline">
    <div class="process-step reveal">
      <div class="process-step-num">
        <div class="process-step-circle">01</div>
      </div>
      <div class="process-step-card">
        <div class="process-step-phase">Phase 1</div>
        <div class="process-step-title">Discovery & Flow Mapping</div>
        <div class="process-step-desc">Deep analysis of your existing sales and support workflows. I map every touchpoint, define custom business guardrails, build out knowledge bases, and document escalation rules — before writing a single line of code.</div>
        <div class="process-step-tags">
          <span class="process-tag">Workflow Audit</span>
          <span class="process-tag">Knowledge Base</span>
          <span class="process-tag">Guardrail Spec</span>
        </div>
      </div>
    </div>

    <div class="process-step reveal reveal-delay-1">
      <div class="process-step-num">
        <div class="process-step-circle">02</div>
      </div>
      <div class="process-step-card">
        <div class="process-step-phase">Phase 2</div>
        <div class="process-step-title">System Architecture Design</div>
        <div class="process-step-desc">Configure local multi-session WhatsApp nodes, design the database schema with WAL optimization, architect the multi-tenant isolation layer, and ensure zero-lock database operations under load.</div>
        <div class="process-step-tags">
          <span class="process-tag">SQLite WAL</span>
          <span class="process-tag">Multi-Tenant</span>
          <span class="process-tag">WA Session Nodes</span>
        </div>
      </div>
    </div>

    <div class="process-step reveal reveal-delay-2">
      <div class="process-step-num">
        <div class="process-step-circle">03</div>
      </div>
      <div class="process-step-card">
        <div class="process-step-phase">Phase 3</div>
        <div class="process-step-title">LLM Tuning & Prompt Construction</div>
        <div class="process-step-desc">Write deterministic, structured prompts that force the LLM to respond strictly in structured JSON — eliminating hallucinated data and ensuring 100% parseable output for every business scenario.</div>
        <div class="process-step-tags">
          <span class="process-tag">Prompt Engineering</span>
          <span class="process-tag">JSON Output</span>
          <span class="process-tag">Deterministic AI</span>
        </div>
      </div>
    </div>

    <div class="process-step reveal reveal-delay-3">
      <div class="process-step-num">
        <div class="process-step-circle">04</div>
      </div>
      <div class="process-step-card">
        <div class="process-step-phase">Phase 4</div>
        <div class="process-step-title">CRM & Integration Layer</div>
        <div class="process-step-desc">Configure bi-directional API connections with Google Sheets, Google Calendar, CRM systems, and custom webhooks. All lead data flows in real-time without manual intervention.</div>
        <div class="process-step-tags">
          <span class="process-tag">Google Sheets</span>
          <span class="process-tag">Google Calendar</span>
          <span class="process-tag">CRM Webhooks</span>
        </div>
      </div>
    </div>

    <div class="process-step reveal reveal-delay-4">
      <div class="process-step-num">
        <div class="process-step-circle">05</div>
      </div>
      <div class="process-step-card">
        <div class="process-step-phase">Phase 5</div>
        <div class="process-step-title">Automated Testing & Hand-Off</div>
        <div class="process-step-desc">Rigorous testing across all scenarios: timezone scheduling edge cases, spam resistance validation, voice-to-text processing, failover gateway switching, and load testing. Clean, documented handoff.</div>
        <div class="process-step-tags">
          <span class="process-tag">Load Testing</span>
          <span class="process-tag">Timezone QA</span>
          <span class="process-tag">Anti-Spam Validation</span>
          <span class="process-tag">Documentation</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============================================================
     CONTACT / SOCIAL
     ============================================================ -->
<section class="section" id="contact">
  <div class="reveal" style="text-align: center; max-width: 640px; margin: 0 auto;">
    <div class="section-label" style="justify-content: center;">Let's Build Together</div>
    <h2 class="section-title">Ready to <span>Automate</span><br/>Your Business?</h2>
    <p style="font-size: var(--text-lg); color: var(--text-secondary); line-height: 1.7; margin-bottom: var(--space-2xl);">
      Whether you need a custom AI agent, a production-ready SaaS platform, or an intelligent automation layer — I build it, ship it, and make it scale.
    </p>
    <div style="display: flex; justify-content: center; gap: 1rem; flex-wrap: wrap; margin-bottom: var(--space-3xl);">
      <a href="https://www.upwork.com/freelancers/~0177df23be581e285d" target="_blank" rel="noopener" class="btn-primary">
        Hire on Upwork →
      </a>
      <a href="mailto:govind.ai.expert@gmail.com" class="btn-outline">
        Send Email
      </a>
    </div>
  </div>

  <div class="social-grid reveal reveal-delay-1">
    <a href="https://www.upwork.com/freelancers/~0177df23be581e285d" target="_blank" rel="noopener" class="social-card" style="--social-color: #6fda44;">
      <div class="social-card-icon">💼</div>
      <div>
        <div class="social-card-platform">Upwork</div>
        <div class="social-card-handle">Hire for Projects</div>
      </div>
      <div class="social-card-arrow">↗</div>
    </a>
    <a href="https://www.linkedin.com/in/govind-ai-expert/" target="_blank" rel="noopener" class="social-card" style="--social-color: #0077b5;">
      <div class="social-card-icon">🔗</div>
      <div>
        <div class="social-card-platform">LinkedIn</div>
        <div class="social-card-handle">govind-ai-expert</div>
      </div>
      <div class="social-card-arrow">↗</div>
    </a>
    <a href="https://github.com/Ai-Govind" target="_blank" rel="noopener" class="social-card" style="--social-color: #f0f6fc;">
      <div class="social-card-icon">🐙</div>
      <div>
        <div class="social-card-platform">GitHub</div>
        <div class="social-card-handle">Ai-Govind</div>
      </div>
      <div class="social-card-arrow">↗</div>
    </a>
    <a href="mailto:govind.ai.expert@gmail.com" class="social-card" style="--social-color: #d14836;">
      <div class="social-card-icon">✉️</div>
      <div>
        <div class="social-card-platform">Email</div>
        <div class="social-card-handle">govind.ai.expert@gmail.com</div>
      </div>
      <div class="social-card-arrow">↗</div>
    </a>
    <a href="https://wa.me/9779810284006" target="_blank" rel="noopener" class="social-card" style="--social-color: #25d366;">
      <div class="social-card-icon">📱</div>
      <div>
        <div class="social-card-platform">WhatsApp</div>
        <div class="social-card-handle">+977 9810284006</div>
      </div>
      <div class="social-card-arrow">↗</div>
    </a>
  </div>
</section>

<!-- ============================================================
     FOOTER
     ============================================================ -->
<footer class="footer">
  <div class="footer-top">
    <div>
      <div class="footer-brand-name">Govind T.</div>
      <div class="footer-brand-desc">
        AI Automation Engineer & Systems Architect based in Janakpur, Nepal. Building enterprise-grade autonomous AI systems for businesses worldwide.
      </div>
    </div>
    <div>
      <div class="footer-col-title">Navigation</div>
      <div class="footer-links">
        <a href="#about"    class="footer-link">About</a>
        <a href="#flagship" class="footer-link">Flagship Project</a>
        <a href="#stack"    class="footer-link">Tech Stack</a>
        <a href="#process"  class="footer-link">Process</a>
        <a href="#contact"  class="footer-link">Contact</a>
      </div>
    </div>
    <div>
      <div class="footer-col-title">Connect</div>
      <div class="footer-links">
        <a href="https://www.upwork.com/freelancers/~0177df23be581e285d" target="_blank" rel="noopener" class="footer-link">Upwork</a>
        <a href="https://www.linkedin.com/in/govind-ai-expert/" target="_blank" rel="noopener" class="footer-link">LinkedIn</a>
        <a href="https://github.com/Ai-Govind" target="_blank" rel="noopener" class="footer-link">GitHub</a>
        <a href="mailto:govind.ai.expert@gmail.com" class="footer-link">Email</a>
        <a href="https://wa.me/9779810284006" target="_blank" rel="noopener" class="footer-link">WhatsApp</a>
      </div>
    </div>
  </div>
  <div class="footer-bottom">
    <div class="footer-copy">
      // Govind T. · AI Automation Engineer · Nepal → World · 2024
    </div>
    <div class="footer-made-with">
      Built with <span style="color: #ec4899;">♥</span> and <span style="color: var(--accent-primary);">Node.js</span>
    </div>
  </div>
</footer>

<!-- ============================================================
     JAVASCRIPT
     ============================================================ -->
<script>
/* --------------------------------------------------
   Custom Cursor
   -------------------------------------------------- */
const dot  = document.getElementById('cursorDot');
const ring = document.getElementById('cursorRing');
let mouseX = 0, mouseY = 0;
let ringX = 0, ringY = 0;

document.addEventListener('mousemove', e => {
  mouseX = e.clientX;
  mouseY = e.clientY;
  dot.style.left = mouseX + 'px';
  dot.style.top  = mouseY + 'px';
});

function animateRing() {
  ringX += (mouseX - ringX) * 0.12;
  ringY += (mouseY - ringY) * 0.12;
  ring.style.left = ringX + 'px';
  ring.style.top  = ringY + 'px';
  requestAnimationFrame(animateRing);
}
animateRing();

document.querySelectorAll('a, button, .bento-card, .skill-card, .achievement-card, .social-card, .process-step-card, .engine-layer-card').forEach(el => {
  el.addEventListener('mouseenter', () => ring.classList.add('hover'));
  el.addEventListener('mouseleave', () => ring.classList.remove('hover'));
});

/* --------------------------------------------------
   Navbar scroll effect
   -------------------------------------------------- */
const nav = document.getElementById('nav');
window.addEventListener('scroll', () => {
  nav.classList.toggle('scrolled', window.scrollY > 50);
}, { passive: true });

/* --------------------------------------------------
   Scroll reveal
   -------------------------------------------------- */
const reveals = document.querySelectorAll('.reveal');
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      // Animate skill bars inside
      entry.target.querySelectorAll('.skill-bar-fill').forEach(bar => {
        bar.classList.add('animated');
      });
      // Animate metric bars inside
      entry.target.querySelectorAll('.metrics-bar-fill').forEach(bar => {
        // Trigger reflow
        void bar.offsetWidth;
      });
    }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -60px 0px' });

reveals.forEach(el => observer.observe(el));

/* --------------------------------------------------
   Skill bars: animate on any visible card
   -------------------------------------------------- */
const skillObs = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.querySelectorAll('.skill-bar-fill').forEach(b => b.classList.add('animated'));
    }
  });
}, { threshold: 0.3 });
document.querySelectorAll('.skill-card').forEach(c => skillObs.observe(c));

/* --------------------------------------------------
   Marquee duplication
   -------------------------------------------------- */
const track = document.getElementById('marqueeTrack');
if (track) {
  const clone = track.innerHTML;
  track.innerHTML += clone;
}

/* --------------------------------------------------
   Animate hero stat counters
   -------------------------------------------------- */
function animateCounter(el, target, suffix, decimals) {
  const duration = 2000;
  const start    = performance.now();
  const from     = 0;
  function step(now) {
    const progress = Math.min((now - start) / duration, 1);
    const ease     = 1 - Math.pow(1 - progress, 4);
    const value    = from + (target - from) * ease;
    el.textContent = (decimals ? value.toFixed(1) : Math.round(value)) + suffix;
    if (progress < 1) requestAnimationFrame(step);
  }
  requestAnimationFrame(step);
}

const statsObs = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      const statEls = e.target.querySelectorAll('.hero-stat-value');
      const configs = [
        { target: 1.2, suffix: 'ms', decimals: true },
        { target: 10,  suffix: 'K+', decimals: false },
        { target: 70,  suffix: '%',  decimals: false },
        { target: 7,   suffix: '',   decimals: false },
      ];
      statEls.forEach((el, i) => {
        if (configs[i]) animateCounter(el, configs[i].target, configs[i].suffix, configs[i].decimals);
      });
      statsObs.unobserve(e.target);
    }
  });
}, { threshold: 0.5 });

const heroStats = document.querySelector('.hero-stats');
if (heroStats) statsObs.observe(heroStats);

/* --------------------------------------------------
   Spotlight cursor glow on bento cards
   -------------------------------------------------- */
document.querySelectorAll('.bento-card, .achievement-card').forEach(card => {
  card.addEventListener('mousemove', e => {
    const rect = card.getBoundingClientRect();
    const x = ((e.clientX - rect.left) / rect.width)  * 100;
    const y = ((e.clientY - rect.top)  / rect.height) * 100;
    card.style.setProperty('--mx', x + '%');
    card.style.setProperty('--my', y + '%');
  });
});

/* --------------------------------------------------
   Smooth scroll for nav links
   -------------------------------------------------- */
document.querySelectorAll('a[href^="#"]').forEach(a => {
  a.addEventListener('click', e => {
    const id = a.getAttribute('href').slice(1);
    const el = document.getElementById(id);
    if (el) {
      e.preventDefault();
      el.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
  });
});

/* --------------------------------------------------
   Typing animation in terminal (delayed startup)
   -------------------------------------------------- */
// Terminal is static HTML — cursor blink handles the feel

/* --------------------------------------------------
   Parallax hero title on mousemove
   -------------------------------------------------- */
const heroTitle = document.querySelector('.hero-title');
if (heroTitle) {
  window.addEventListener('mousemove', e => {
    const x = (e.clientX / window.innerWidth  - 0.5) * 12;
    const y = (e.clientY / window.innerHeight - 0.5) * 8;
    heroTitle.style.transform = `translate(${x * 0.3}px, ${y * 0.3}px)`;
  });
}

/* --------------------------------------------------
   Performance: Pause aurora when tab hidden
   -------------------------------------------------- */
document.addEventListener('visibilitychange', () => {
  const orbs = document.querySelectorAll('.aurora-orb, .flywheel-ring, .flywheel-node');
  orbs.forEach(o => {
    o.style.animationPlayState = document.hidden ? 'paused' : 'running';
  });
});
</script>

</body>
</html>
