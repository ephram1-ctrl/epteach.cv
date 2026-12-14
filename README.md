<!DOCTYPE html>
<html lang="en-GB">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="artifact-type" content="narrative">
  <meta name="design-style" content="riso">
  <title>Foundations of Logic &amp; Critical Reasoning — Sketchbook Synthesis</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;600;700&family=Space+Mono:ital,wght@0,400;0,700;1,400&family=Work+Sans:ital,wght@0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">
  <style>
    :root {
      color-scheme: light;

      /* 1. Riso-inspired warm paper & fountain-pen ink palette */
      --background: #f8f4ea;
      --surface-container-low: #fffdf8;
      --surface-container: #efe8d8;
      --surface-container-high: #fff8b3;

      --on-surface: #1d2a5a;
      --on-surface-variant: #3d4775;

      --outline: #1d2a5a;
      --outline-variant: #c3c6d9;

      --primary: #005a94;
      --on-primary: #ffffff;
      --primary-container: #ffe800;
      --on-primary-container: #1d2a5a;
      --secondary: #ff52b4;
      --tertiary: #b50063;
      --error: #b91c1c;
      --on-error: #ffffff;

      --data-1: #005a94;
      --data-2: #b50063;
      --data-3: #1d2a5a;
      --data-4: #c2410c;
      --data-context: #9ca3af;

      /* 2. Sketchbook-specific surface & marker tokens */
      --sticky-yellow: #fff6a9;
      --sticky-blue: #dff0fb;
      --sticky-pink: #fde4f2;
      --sticky-green: #e3f5e8;
      --highlight-yellow: rgba(255, 232, 0, 0.52);
      --highlight-pink: rgba(255, 82, 180, 0.24);
      --highlight-blue: rgba(0, 90, 148, 0.16);
      --highlight-green: rgba(22, 101, 52, 0.16);
      --paper-dot: rgba(29, 42, 90, 0.11);
      --paper-line: rgba(0, 90, 148, 0.08);
      --paper-margin: rgba(181, 0, 99, 0.22);
      --tape-fill: rgba(255, 248, 179, 0.85);

      /* Fonts */
      --font-headline: 'Caveat', cursive;
      --font-body: 'Work Sans', sans-serif;
      --font-label: 'Space Mono', monospace;

      /* Organic sketchy radii & borders */
      --rounded: 0.35rem;
      --rounded-lg: 0.75rem;
      --rounded-full: 9999px;
      --sketch-radius-1: 24px 8px 22px 10px / 10px 22px 8px 24px;
      --sketch-radius-2: 12px 26px 10px 24px / 22px 10px 26px 12px;
      --sketch-radius-pill: 255px 15px 225px 15px / 15px 225px 15px 255px;

      /* Effects */
      --ink-border: 2px solid var(--outline);
      --ink-border-thin: 1.5px solid var(--outline);
      --offset-ink: 4px 4px 0 var(--outline);
      --offset-blue: 5px 5px 0 var(--primary);
      --offset-pink: 5px 5px 0 var(--secondary);
      --offset-sm: 3px 3px 0 var(--outline);
      --sticky-shadow: 3px 5px 0 rgba(29, 42, 90, 0.16);

      /* 3. Shared semantic, focus, type scale, spacing & motion tokens */
      --positive: #166534;
      --positive-bg: #dcfce7;
      --warning: #92400e;
      --warning-bg: #fef3c7;
      --error-bg: #fee2e2;
      --focus: #005a94;

      --display-size: clamp(2.6rem, 1.6rem + 3.8vw, 4.4rem);
      --headline-size: clamp(1.9rem, 1.35rem + 2vw, 2.75rem);
      --subhead-size: clamp(1.35rem, 1.15rem + 0.8vw, 1.75rem);
      --body-size: clamp(1rem, 0.96rem + 0.2vw, 1.09rem);
      --label-size: clamp(0.75rem, 0.72rem + 0.12vw, 0.8125rem);

      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.5rem;
      --space-xl: 2.5rem;
      --space-2xl: 3.75rem;
      --space-3xl: 5.5rem;

      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
      --dur-micro: 120ms;
      --dur-short: 220ms;
      --dur-long: 420ms;
    }

    /* Base reset */
    *, *::before, *::after { box-sizing: border-box; }
    html, body { overflow-x: clip; margin: 0; padding: 0; scroll-behavior: smooth; }
    header { position: static !important; }

    body {
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.65;
      color: var(--on-surface);
      background-color: var(--background);
      /* Warm dotted + subtle lined sketchbook paper */
      background-image:
        radial-gradient(var(--paper-dot) 1.3px, transparent 1.3px),
        linear-gradient(to bottom, transparent 31px, var(--paper-line) 32px);
      background-size: 24px 24px, 100% 32px;
      padding: var(--space-md);
    }

    .page-grid {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: var(--space-2xl);
      padding: var(--space-lg) var(--space-md) var(--space-3xl);
      max-width: 1120px;
      margin: 0 auto;
      overflow: hidden;
      position: relative;
    }
    .page-grid * { min-width: 0; }

    /* Sketchbook red-pink vertical margin line on wide screens */
    .notebook-sheet {
      position: relative;
      padding-left: var(--space-xl);
      border-left: 2px solid var(--paper-margin);
    }

    /* Typography */
    h1, h2, h3, h4 {
      font-family: var(--font-headline);
      color: var(--on-surface);
      margin-top: 0;
      line-height: 1.1;
      letter-spacing: 0.01em;
    }
    h1 { font-size: var(--display-size); font-weight: 700; margin-bottom: var(--space-md); }
    h2 { font-size: var(--headline-size); font-weight: 700; margin-bottom: var(--space-sm); }
    h3 { font-size: var(--subhead-size); font-weight: 700; margin-bottom: var(--space-sm); }
    h4 { font-size: 1.3rem; font-weight: 700; margin-bottom: var(--space-xs); }

    p { margin-top: 0; margin-bottom: var(--space-md); max-width: 68ch; }
    ul, ol { margin-top: 0; margin-bottom: var(--space-md); padding-left: var(--space-lg); max-width: 68ch; }
    li { margin-bottom: var(--space-xs); }

    .label-tag {
      display: inline-block;
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: var(--space-xs) var(--space-sm);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-pill);
      background: var(--surface-container-low);
      color: var(--primary);
    }
    .label-tag--ink {
      background: var(--on-surface);
      color: var(--on-primary);
    }
    .label-tag--magenta {
      color: var(--tertiary);
      border-color: var(--tertiary);
      background: var(--sticky-pink);
    }

    /* Highlighter pen emphasis */
    .hl-yellow {
      background: linear-gradient(104deg, transparent 0.9%, var(--highlight-yellow) 2.4%, var(--highlight-yellow) 97%, transparent 99%);
      padding: 0.05em 0.3em;
      border-radius: 0.25em;
      box-decoration-break: clone;
      -webkit-box-decoration-break: clone;
    }
    .hl-pink {
      background: linear-gradient(102deg, transparent 1%, var(--highlight-pink) 3%, var(--highlight-pink) 96%, transparent 99%);
      padding: 0.05em 0.3em;
      border-radius: 0.25em;
      box-decoration-break: clone;
      -webkit-box-decoration-break: clone;
    }
    .hl-blue {
      background: linear-gradient(103deg, transparent 1%, var(--highlight-blue) 3%, var(--highlight-blue) 96%, transparent 99%);
      padding: 0.05em 0.3em;
      border-radius: 0.25em;
      box-decoration-break: clone;
      -webkit-box-decoration-break: clone;
    }
    .hl-green {
      background: linear-gradient(103deg, transparent 1%, var(--highlight-green) 3%, var(--highlight-green) 96%, transparent 99%);
      padding: 0.05em 0.3em;
      border-radius: 0.25em;
    }

    /* Inline SVG Doodles */
    .doodle { display: inline-block; vertical-align: middle; pointer-events: none; }
    .doodle-stroke { stroke: var(--primary); fill: none; stroke-linecap: round; stroke-linejoin: round; }
    .doodle-stroke--pink { stroke: var(--tertiary); fill: none; stroke-linecap: round; stroke-linejoin: round; }
    .doodle-stroke--ink { stroke: var(--on-surface); fill: none; stroke-linecap: round; stroke-linejoin: round; }
    .doodle-fill--yellow { fill: var(--primary-container); opacity: 0.55; }

    /* Sketchbook Header & TOC */
    .hero-spread {
      display: grid;
      grid-template-columns: minmax(0, 1.5fr) minmax(0, 0.9fr);
      gap: var(--space-xl);
      align-items: start;
      padding-bottom: var(--space-xl);
      border-bottom: 2px dashed var(--outline-variant);
    }

    .hero-title-wrap { position: relative; }
    .doodle-underline {
      display: block;
      width: 240px;
      height: 18px;
      margin-top: calc(-1 * var(--space-sm));
      margin-bottom: var(--space-md);
    }

    /* Tilted Sticky Note Callout */
    .sticky-note {
      position: relative;
      background: var(--sticky-yellow);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-2);
      padding: var(--space-lg) var(--space-lg) var(--space-md);
      box-shadow: var(--sticky-shadow);
      transform: rotate(1.4deg);
      transition: transform var(--dur-short) var(--ease-out);
    }
    .sticky-note--tilt-left {
      transform: rotate(-1.6deg);
      background: var(--sticky-blue);
    }
    .sticky-note--pink {
      background: var(--sticky-pink);
      transform: rotate(1.1deg);
    }
    .sticky-note--green {
      background: var(--sticky-green);
      transform: rotate(-1.1deg);
    }
    .sticky-note::before {
      content: "";
      position: absolute;
      top: -10px;
      left: 50%;
      width: 72px;
      height: 20px;
      transform: translateX(-50%) rotate(-2deg);
      background: var(--tape-fill);
      border: 1px solid var(--outline-variant);
    }
    .sticky-note__title {
      font-family: var(--font-headline);
      font-size: 1.45rem;
      font-weight: 700;
      margin-bottom: var(--space-xs);
      color: var(--on-surface);
    }

    /* Chapter Jump Strip */
    .toc-strip {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      margin-top: var(--space-md);
    }
    .toc-chip {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      text-decoration: none;
      color: var(--on-surface);
      background: var(--surface-container-low);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-pill);
      padding: var(--space-sm) var(--space-md);
      box-shadow: var(--offset-sm);
      min-height: 44px;
      transition: transform var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .toc-chip:hover {
      background: var(--surface-container-high);
      transform: translate(-1px, -1px);
    }
    .toc-chip:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }

    /* Section Headers */
    .chapter-section {
      display: flex;
      flex-direction: column;
      gap: var(--space-lg);
      padding-top: var(--space-md);
      padding-bottom: var(--space-xl);
      border-bottom: 2px dashed var(--outline-variant);
    }
    .chapter-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-end;
      gap: var(--space-md);
    }
    .chapter-lead {
      font-size: 1.12rem;
      color: var(--on-surface-variant);
      max-width: 64ch;
      margin-bottom: 0;
    }

    /* Sketchbook Cards & Containers */
    .sketch-card {
      background: var(--surface-container-low);
      border: var(--ink-border);
      border-radius: var(--sketch-radius-1);
      padding: var(--space-lg);
      box-shadow: var(--offset-ink);
    }
    .sketch-card--alt {
      border-radius: var(--sketch-radius-2);
      box-shadow: var(--offset-blue);
    }
    .sketch-card--pink {
      border-radius: var(--sketch-radius-2);
      box-shadow: var(--offset-pink);
    }
    .sketch-card--recessed {
      background: var(--surface-container);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-1);
      padding: var(--space-lg);
    }

    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(260px, 100%), 1fr));
      gap: var(--space-lg);
    }
    .two-col-asymmetric {
      display: grid;
      grid-template-columns: minmax(0, 1.3fr) minmax(0, 1fr);
      gap: var(--space-xl);
      align-items: start;
    }
    .two-col-equal {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-lg);
      align-items: stretch;
    }

    /* Interactive Buttons & Controls */
    .sketch-btn {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      color: var(--on-surface);
      background: var(--surface-container-low);
      border: var(--ink-border);
      border-radius: var(--sketch-radius-pill);
      padding: var(--space-sm) var(--space-md);
      min-height: 44px;
      cursor: pointer;
      box-shadow: var(--offset-sm);
      transition: transform var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out), color var(--dur-micro) var(--ease-out);
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
    }
    .sketch-btn:hover {
      background: var(--surface-container-high);
      transform: translate(-1px, -1px);
    }
    .sketch-btn:active {
      transform: translate(2px, 2px);
      box-shadow: none;
    }
    .sketch-btn:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }
    .sketch-btn[aria-pressed="true"],
    .sketch-btn.is-active {
      background: var(--primary);
      color: var(--on-primary);
    }
    .sketch-btn--primary {
      background: var(--primary);
      color: var(--on-primary);
    }
    .sketch-btn--primary:hover {
      background: var(--on-surface);
      color: var(--on-primary);
    }
    .sketch-btn--danger {
      border-color: var(--error);
      color: var(--error);
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: center;
    }

    /* Chapter 1: Pre-Socratic Timeline */
    .timeline-rail {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      padding: var(--space-md);
      background: var(--surface-container);
      border: var(--ink-border);
      border-radius: var(--sketch-radius-2);
      position: relative;
    }
    .timeline-node {
      font-family: var(--font-body);
      font-size: 0.92rem;
      font-weight: 600;
      padding: var(--space-sm) var(--space-md);
      min-height: 44px;
      background: var(--surface-container-low);
      color: var(--on-surface);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-1);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      text-align: left;
      transition: transform var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .timeline-node:hover {
      background: var(--sticky-yellow);
      transform: translateY(-2px);
    }
    .timeline-node:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }
    .timeline-node[aria-pressed="true"] {
      background: var(--primary);
      color: var(--on-primary);
      box-shadow: var(--offset-sm);
    }
    .timeline-node__era {
      font-family: var(--font-label);
      font-size: 0.7rem;
      opacity: 0.85;
    }

    .specimen-panel {
      display: grid;
      grid-template-columns: minmax(0, 1.4fr) minmax(0, 0.85fr);
      gap: var(--space-lg);
      align-items: start;
    }
    .arche-badge {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      background: var(--primary-container);
      color: var(--on-primary-container);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-pill);
      padding: var(--space-xs) var(--space-md);
      margin-bottom: var(--space-sm);
    }

    /* Core Branches Interactive Selector */
    .branch-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(220px, 100%), 1fr));
      gap: var(--space-md);
    }
    .branch-tab-card {
      text-align: left;
      background: var(--surface-container-low);
      border: var(--ink-border);
      border-radius: var(--sketch-radius-1);
      padding: var(--space-md);
      cursor: pointer;
      min-height: 44px;
      box-shadow: var(--offset-sm);
      transition: transform var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .branch-tab-card:hover { background: var(--sticky-yellow); transform: translate(-1px, -1px); }
    .branch-tab-card:focus-visible { outline: 3px solid var(--focus); outline-offset: 2px; }
    .branch-tab-card[aria-pressed="true"] {
      background: var(--primary);
      color: var(--on-primary);
      box-shadow: var(--offset-ink);
    }
    .branch-tab-card[aria-pressed="true"] .branch-tab-card__sub { color: var(--primary-container); }
    .branch-tab-card__title {
      font-family: var(--font-headline);
      font-size: 1.55rem;
      font-weight: 700;
      display: block;
    }
    .branch-tab-card__sub {
      font-family: var(--font-label);
      font-size: var(--label-size);
      color: var(--on-surface-variant);
      display: block;
    }

    /* Chapter 2: Passage Dissector & Deduction vs Induction & Evaluator */
    .passage-box {
      font-size: 1.12rem;
      line-height: 1.7;
      padding: var(--space-lg);
      background: var(--surface-container-low);
      border: var(--ink-border);
      border-radius: var(--sketch-radius-2);
    }
    .token-premise {
      background: var(--highlight-blue);
      border-bottom: 2px solid var(--primary);
      padding: 0.05em 0.25em;
    }
    .token-conclusion {
      background: var(--highlight-yellow);
      border-bottom: 2px solid var(--tertiary);
      padding: 0.05em 0.25em;
      font-weight: 600;
    }
    .token-indicator {
      display: inline-block;
      font-family: var(--font-label);
      font-size: 0.9em;
      font-weight: 700;
      color: var(--tertiary);
      border: 1.5px solid var(--tertiary);
      border-radius: var(--sketch-radius-pill);
      padding: 0 0.4em;
    }

    .legend-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-md);
      font-family: var(--font-label);
      font-size: var(--label-size);
    }

    /* Comparison Cards */
    .compare-card {
      background: var(--surface-container-low);
      border: var(--ink-border);
      border-radius: var(--sketch-radius-1);
      padding: var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: var(--space-sm);
    }
    .compare-card--deductive { box-shadow: var(--offset-blue); }
    .compare-card--inductive { box-shadow: var(--offset-pink); }

    /* Interactive Evaluator Matrix */
    .evaluator-grid {
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(0, 1.15fr);
      gap: var(--space-xl);
      align-items: start;
    }
    .verdict-stamp {
      display: inline-block;
      font-family: var(--font-label);
      font-size: 1.1rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: var(--space-xs) var(--space-md);
      border: 2.5px solid currentColor;
      border-radius: var(--rounded);
      transform: rotate(-2deg);
    }
    .verdict-stamp--good { color: var(--positive); background: var(--positive-bg); }
    .verdict-stamp--warn { color: var(--warning); background: var(--warning-bg); }
    .verdict-stamp--bad { color: var(--error); background: var(--error-bg); }

    /* Quick-Check Truth Cards */
    .truth-pill-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(220px, 100%), 1fr));
      gap: var(--space-sm);
    }
    .truth-flip-btn {
      text-align: left;
      background: var(--surface-container-low);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-1);
      padding: var(--space-md);
      min-height: 44px;
      cursor: pointer;
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: 0.94rem;
      transition: background-color var(--dur-micro) var(--ease-out);
    }
    .truth-flip-btn:hover { background: var(--sticky-yellow); }
    .truth-flip-btn:focus-visible { outline: 3px solid var(--focus); outline-offset: 2px; }
    .truth-flip-btn__answer {
      display: block;
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      margin-top: var(--space-xs);
    }

    /* Chapter 3: Language Lens & Intension/Extension Ladder */
    .ladder-steps {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-xs);
      align-items: center;
    }
    .ladder-btn {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      padding: var(--space-sm) var(--space-md);
      min-height: 44px;
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-1);
      background: var(--surface-container-low);
      color: var(--on-surface);
      cursor: pointer;
    }
    .ladder-btn[aria-pressed="true"] {
      background: var(--primary);
      color: var(--on-primary);
    }
    .ladder-btn:focus-visible { outline: 3px solid var(--focus); outline-offset: 2px; }

    .meter-bar-track {
      width: 100%;
      height: 16px;
      background: var(--surface-container);
      border: var(--ink-border-thin);
      border-radius: var(--rounded-full);
      overflow: hidden;
    }
    .meter-bar-fill {
      height: 100%;
      transition: width var(--dur-short) var(--ease-out);
    }
    .meter-bar-fill--intension { background: var(--primary); }
    .meter-bar-fill--extension { background: var(--tertiary); }

    /* Chapter 5: Fallacies Field Guide */
    .filter-toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-md);
      align-items: end;
      background: var(--surface-container);
      border: var(--ink-border);
      border-radius: var(--sketch-radius-1);
      padding: var(--space-md);
    }
    .field-group {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
      flex: 1 1 220px;
    }
    .field-label {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      text-transform: uppercase;
      color: var(--on-surface);
    }
    .sketch-input {
      font-family: var(--font-body);
      font-size: 1rem;
      padding: var(--space-sm) var(--space-md);
      min-height: 44px;
      border: var(--ink-border);
      border-radius: var(--rounded);
      background: var(--surface-container-low);
      color: var(--on-surface);
      width: 100%;
    }
    .sketch-input:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }

    .fallacy-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(285px, 100%), 1fr));
      gap: var(--space-md);
    }
    .fallacy-card {
      background: var(--surface-container-low);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-1);
      padding: var(--space-md);
      box-shadow: var(--offset-sm);
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .fallacy-card__cat {
      font-family: var(--font-label);
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--tertiary);
    }
    .fallacy-card__title {
      font-family: var(--font-headline);
      font-size: 1.45rem;
      font-weight: 700;
      margin: 0;
    }
    .fallacy-card__example {
      font-size: 0.92rem;
      background: var(--surface-container);
      border-left: 3px solid var(--primary);
      padding: var(--space-xs) var(--space-sm);
      margin-top: auto;
    }

    /* Diagnostic Bench */
    .quiz-option {
      display: block;
      width: 100%;
      text-align: left;
      font-family: var(--font-body);
      font-size: 0.98rem;
      padding: var(--space-sm) var(--space-md);
      min-height: 44px;
      border: var(--ink-border-thin);
      border-radius: var(--rounded);
      background: var(--surface-container-low);
      color: var(--on-surface);
      cursor: pointer;
      margin-bottom: var(--space-xs);
      transition: background-color var(--dur-micro) var(--ease-out);
    }
    .quiz-option:hover { background: var(--sticky-yellow); }
    .quiz-option:focus-visible { outline: 3px solid var(--focus); outline-offset: 2px; }
    .quiz-option.is-correct { background: var(--positive-bg); border-color: var(--positive); font-weight: 600; }
    .quiz-option.is-wrong { background: var(--error-bg); border-color: var(--error); }

    /* Necessary/Sufficient Condition Rows */
    .cond-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-sm);
      padding: var(--space-sm) 0;
      border-bottom: 1px dashed var(--outline-variant);
    }
    .cond-row:last-child { border-bottom: none; }

    /* Tables */
    .sketch-table-wrap { overflow-x: auto; }
    .sketch-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.95rem;
    }
    .sketch-table th {
      font-family: var(--font-label);
      font-size: var(--label-size);
      text-transform: uppercase;
      text-align: left;
      padding: var(--space-sm);
      border-bottom: 2px solid var(--outline);
    }
    .sketch-table td {
      padding: var(--space-sm);
      border-bottom: 1px dashed var(--outline-variant);
      vertical-align: top;
    }

    /* Details / Collapsible */
    details.sketch-details {
      background: var(--surface-container-low);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-1);
      padding: var(--space-md);
    }
    details.sketch-details summary {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      cursor: pointer;
      min-height: 44px;
      display: flex;
      align-items: center;
      gap: var(--space-sm);
      color: var(--primary);
    }
    details.sketch-details summary:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }

    footer {
      padding-top: var(--space-lg);
      font-size: 0.9rem;
      color: var(--on-surface-variant);
    }


    /* Owner contact strip — placed before the notebook content */
    .owner-contact {
      max-width: 1120px;
      margin: 0 auto var(--space-md);
      padding: 0.8rem 1.1rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: var(--space-sm);
      background: var(--surface-container-low);
      border: var(--ink-border-thin);
      border-radius: var(--sketch-radius-1);
      box-shadow: var(--offset-sm);
    }
    .owner-contact__label {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      color: var(--on-surface-variant);
    }
    .owner-contact__link {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      padding: 0.55rem 0.9rem;
      color: var(--on-primary);
      background: var(--primary);
      border: 1.5px solid var(--outline);
      border-radius: var(--sketch-radius-pill);
      font-weight: 700;
      text-decoration: none;
      transition: transform var(--dur-short) var(--ease-out), box-shadow var(--dur-short) var(--ease-out);
    }
    .owner-contact__link:hover {
      transform: translateY(-2px);
      box-shadow: var(--offset-sm);
    }
    .owner-contact__link:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 3px;
    }

    /* Container queries for component adaptation */
    .card-wrapper { container-type: inline-size; }
    @container (max-width: 520px) {
      .specimen-panel, .evaluator-grid { grid-template-columns: 1fr; }
    }

    /* Mobile page-level layout */
    @media (max-width: 780px) {
      .hero-spread,
      .two-col-asymmetric,
      .two-col-equal,
      .specimen-panel,
      .evaluator-grid {
        grid-template-columns: 1fr;
      }
      .notebook-sheet {
        padding-left: 0;
        border-left: none;
      }
    }

    @media (max-width: 640px) {
      .page-grid {
        padding: var(--space-sm);
        gap: var(--space-xl);
      }
      body { padding: var(--space-xs); }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
    }
  </style>
</head>
<body>
  <section class="owner-contact" aria-label="Website owner contact">
    <span class="owner-contact__label">Contact Owner</span>
    <a class="owner-contact__link" href="https://t.me/ephrem_star" target="_blank" rel="noopener noreferrer" aria-label="Contact the owner on Telegram at ephrem_star">
      <span aria-hidden="true">✉</span> @ephrem_star
    </a>
  </section>
  <main class="page-grid notebook-sheet">

    <!-- SKETCHBOOK COVER / HERO -->
    <header class="hero-spread" id="top">
      <div class="hero-title-wrap">
        <span class="label-tag label-tag--ink">Chapters 1–5 · Study Sketchbook</span>
        <h1>Foundations of <span class="hl-yellow">Logic</span> &amp; <span class="hl-pink">Critical Reasoning</span></h1>
        <svg class="doodle-underline" viewBox="0 0 240 18" aria-hidden="true">
          <path class="doodle-stroke--pink" stroke-width="3" d="M4,12 Q60,3 118,10 T234,7" />
          <path class="doodle-stroke" stroke-width="2" d="M12,15 Q90,9 210,13" />
        </svg>
        <p>
          Logic is simultaneously a <span class="hl-blue">branch of philosophy</span> and an <span class="hl-yellow">instrument of clear thought</span>.
          This illustrated notebook synthesises how early Greek wonder evolved into systematic reasoning, how arguments are dissected and evaluated, how language shapes truth claims, and how twenty-two informal fallacies disguise bad reasoning as good.
        </p>

        <nav class="toc-strip" aria-label="Chapters in this sketchbook">
          <a class="toc-chip" href="#ch1">I. Philosophy &amp; Branches</a>
          <a class="toc-chip" href="#ch2">II. Arguments &amp; Evaluation</a>
          <a class="toc-chip" href="#ch3">III. Language &amp; Definitions</a>
          <a class="toc-chip" href="#ch4">IV. Critical Standards</a>
          <a class="toc-chip" href="#ch5">V. 22 Fallacies</a>
          <a class="toc-chip" href="#bench">Practice Bench</a>
        </nav>
      </div>

      <aside class="sticky-note" aria-label="Notebook overview">
        <div class="sticky-note__title">The Core Takeaway
          <svg class="doodle" width="28" height="28" viewBox="0 0 28 28" aria-hidden="true">
            <path class="doodle-stroke--pink" stroke-width="2.2" d="M4,18 C9,18 14,13 19,8 M14,7 L20,7 L19,13" />
          </svg>
        </div>
        <p style="margin-bottom: var(--space-sm);">
          Philosophy teaches <strong>how</strong> to think rather than <strong>what</strong> to believe. To judge any claim fairly, ask two separate questions:
        </p>
        <ol style="margin-bottom: 0; padding-left: var(--space-lg); font-size: 0.95rem;">
          <li><strong>Inferential claim:</strong> Do the premises actually support the conclusion?</li>
          <li><strong>Factual claim:</strong> Are the premises true and free from hidden linguistic tricks?</li>
        </ol>
      </aside>
    </header>

    <!-- CHAPTER 1: PHILOSOPHY, EARLIEST THINKERS & CORE BRANCHES -->
    <section class="chapter-section" id="ch1">
      <div class="chapter-header">
        <div>
          <span class="label-tag">Chapter One · Meaning, Origins &amp; Scope</span>
          <h2>From Ionian Wonder to the Four Core Branches</h2>
          <p class="chapter-lead">
            The earliest documented Western philosophers lived not on mainland Greece, but along the coasts of Asia Minor (modern Turkey) and southern Italy. In that sixth-century intellectual cauldron, science, religion, and philosophy fermented together.
          </p>
        </div>
        <svg class="doodle" width="64" height="52" viewBox="0 0 64 52" aria-hidden="true">
          <circle class="doodle-fill--yellow" cx="32" cy="26" r="20" />
          <path class="doodle-stroke" stroke-width="2.2" d="M12,28 C12,14 24,8 35,10 C48,12 54,24 49,35 C44,45 27,47 17,40" />
          <path class="doodle-stroke--pink" stroke-width="2" d="M32,16 L32,36 M22,26 L42,26" />
        </svg>
      </div>

      <!-- Loose vs Strict + Nature -->
      <div class="two-col-asymmetric">
        <div class="sketch-card">
          <h3>“Having” vs. “Doing” Philosophy</h3>
          <p>
            Derived from Greek <em>philia</em> (love) and <em>sophia</em> (wisdom), <strong>Pythagoras</strong> coined the word <em>philosopher</em> — “one attempting to find out” — refusing the boastful title of <em>sage</em> (“those who know”). He likened philosophers to spectators at the ancient games: neither chasing pleasure nor glory, but observing for truth.
          </p>
          <div class="two-col-equal" style="margin-top: var(--space-md);">
            <div class="sketch-card--recessed">
              <h4>Informal / Loose Sense</h4>
              <p style="margin-bottom: 0; font-size: 0.95rem;">
                “Having” a philosophy: personal attitudes, uncritically held beliefs, or everyday worldviews (“My philosophy is…”). Necessary as raw material, yet insufficient on its own.
              </p>
            </div>
            <div class="sketch-card--recessed" style="background: var(--sticky-yellow);">
              <h4>Academic / Strict Sense</h4>
              <p style="margin-bottom: 0; font-size: 0.95rem;">
                “Doing” philosophy: a <span class="hl-blue">critical and constructive</span> rational enterprise — analysing concepts, testing arguments, and seeking a coherent view of reality as a whole.
              </p>
            </div>
          </div>
        </div>

        <aside class="sticky-note sticky-note--tilt-left">
          <div class="sticky-note__title">Why Study Philosophy?</div>
          <ul style="margin-bottom: 0; font-size: 0.94rem;">
            <li>Sharpens analytical skill to spot hidden assumptions in any position.</li>
            <li>Builds independent judgement across disciplinary boundaries.</li>
            <li>Clarifies language so muddled terms do not derail debate.</li>
            <li>Cultivates coherent value systems in ethics, art, and civic life.</li>
          </ul>
        </aside>
      </div>

      <!-- Interactive Pre-Socratic Timeline -->
      <div class="card-wrapper">
        <h3>Interactive Pre-Socratic Timeline: Seeking the <em>Arche</em></h3>
        <p>
          The Milesians were called <em>physiologists</em> because they sought a rational account (<em>logos</em>) of nature (<em>physis</em>). Looking at a world in constant flux (“becoming”) and infinite plurality, they asked: <strong>what single, living, self-caused substance (<em>Arche</em>) underlies everything?</strong> Select a thinker below to inspect their sketchbook card.
        </p>

        <div class="timeline-rail" role="group" aria-label="Pre-Socratic philosophers timeline">
          <button type="button" class="timeline-node" aria-pressed="true" onclick="selectThinker('pythagoras', this)">
            <span class="timeline-node__era">6th c. BC · Samos / Italy</span>
            <span>Pythagoras</span>
          </button>
          <button type="button" class="timeline-node" aria-pressed="false" onclick="selectThinker('thales', this)">
            <span class="timeline-node__era">c. 585 BC · Miletus</span>
            <span>Thales</span>
          </button>
          <button type="button" class="timeline-node" aria-pressed="false" onclick="selectThinker('anaximander', this)">
            <span class="timeline-node__era">6th c. BC · Miletus</span>
            <span>Anaximander</span>
          </button>
          <button type="button" class="timeline-node" aria-pressed="false" onclick="selectThinker('anaximenes', this)">
            <span class="timeline-node__era">6th c. BC · Miletus</span>
            <span>Anaximenes</span>
          </button>
          <button type="button" class="timeline-node" aria-pressed="false" onclick="selectThinker('xenophanes', this)">
            <span class="timeline-node__era">5th c. BC · Colophon</span>
            <span>Xenophanes</span>
          </button>
          <button type="button" class="timeline-node" aria-pressed="false" onclick="selectThinker('heraclitus', this)">
            <span class="timeline-node__era">c. 500 BC · Ephesus</span>
            <span>Heraclitus</span>
          </button>
          <button type="button" class="timeline-node" aria-pressed="false" onclick="selectThinker('parmenides', this)">
            <span class="timeline-node__era">Late 6th c. BC · Elea</span>
            <span>Parmenides</span>
          </button>
          <button type="button" class="timeline-node" aria-pressed="false" onclick="selectThinker('empedocles', this)">
            <span class="timeline-node__era">Mid-5th c. BC · Sicily</span>
            <span>Empedocles</span>
          </button>
          <button type="button" class="timeline-node" aria-pressed="false" onclick="selectThinker('democritus', this)">
            <span class="timeline-node__era">5th c. BC · Abdera</span>
            <span>Democritus</span>
          </button>
        </div>

        <div class="sketch-card sketch-card--alt" id="thinker-card" style="margin-top: var(--space-md);">
          <div class="specimen-panel">
            <div>
              <span class="arche-badge" id="thinker-arche">First Principle: Number, Harmony &amp; Soul</span>
              <h4 id="thinker-name" style="font-size: 1.85rem; margin-bottom: var(--space-xs);">Pythagoras (Samos &amp; Croton)</h4>
              <p id="thinker-summary"></p>
              <p id="thinker-detail" style="margin-bottom: 0; font-size: 0.96rem; color: var(--on-surface-variant);"></p>
            </div>
            <div class="sticky-note sticky-note--pink" style="margin-top: var(--space-xs);">
              <div class="sticky-note__title">Sketchbook Note</div>
              <p id="thinker-note" style="margin-bottom: var(--space-sm); font-size: 0.95rem;"></p>
              <div id="thinker-svg" aria-hidden="true"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- Four Core Branches -->
      <div>
        <h3>The Four Core Branches of Philosophy</h3>
        <p>Select any branch card to inspect its central questions, internal divisions, and how it connects to the rest of philosophy.</p>
        <div class="branch-grid" role="group" aria-label="Core branches of philosophy">
          <button type="button" class="branch-tab-card" aria-pressed="true" onclick="selectBranch('metaphysics', this)">
            <span class="branch-tab-card__title">1. Metaphysics</span>
            <span class="branch-tab-card__sub">Reality &amp; Being</span>
          </button>
          <button type="button" class="branch-tab-card" aria-pressed="false" onclick="selectBranch('epistemology', this)">
            <span class="branch-tab-card__title">2. Epistemology</span>
            <span class="branch-tab-card__sub">Knowledge &amp; Truth</span>
          </button>
          <button type="button" class="branch-tab-card" aria-pressed="false" onclick="selectBranch('axiology', this)">
            <span class="branch-tab-card__title">3. Axiology</span>
            <span class="branch-tab-card__sub">Ethics, Art &amp; Society</span>
          </button>
          <button type="button" class="branch-tab-card" aria-pressed="false" onclick="selectBranch('logic', this)">
            <span class="branch-tab-card__title">4. Logic</span>
            <span class="branch-tab-card__sub">Right Reasoning</span>
          </button>
        </div>

        <div class="sketch-card" id="branch-detail" style="margin-top: var(--space-md);">
          <!-- Populated by JS on load -->
        </div>
      </div>
    </section>

    <!-- CHAPTER 2: ARGUMENTS, NON-ARGUMENTS & EVALUATION -->
    <section class="chapter-section" id="ch2">
      <div class="chapter-header">
        <div>
          <span class="label-tag label-tag--magenta">Chapter Two · Anatomy &amp; Appraisal</span>
          <h2>Dissecting Arguments &amp; Evaluating Reasoning</h2>
          <p class="chapter-lead">
            An argument is not a quarrel; it is a group of statements in which one or more <strong>premises</strong> claim to provide evidence or support for a <strong>conclusion</strong>. Crucially, many passages that look like arguments lack an inferential claim altogether.
          </p>
        </div>
        <svg class="doodle" width="68" height="50" viewBox="0 0 68 50" aria-hidden="true">
          <rect class="doodle-stroke--ink" stroke-width="2" x="6" y="6" width="24" height="16" rx="4" />
          <rect class="doodle-stroke--ink" stroke-width="2" x="6" y="28" width="24" height="16" rx="4" />
          <path class="doodle-stroke--pink" stroke-width="2.2" d="M32,14 Q42,24 44,25 M32,36 Q42,26 44,25 M44,25 L58,25 M53,20 L59,25 L53,30" />
        </svg>
      </div>

      <!-- Interactive Passage Dissector -->
      <div class="sketch-card sketch-card--alt">
        <h3>Interactive Passage Dissector: Argument or Non-Argument?</h3>
        <p>
          Two conditions make a passage an argument: a <strong>factual claim</strong> (evidence offered) and an <strong>inferential claim</strong> (that the conclusion follows from that evidence). Choose a passage below to inspect its structure.
        </p>

        <div class="btn-row" role="group" aria-label="Sample passages to dissect" style="margin-bottom: var(--space-md);">
          <button type="button" class="sketch-btn" aria-pressed="true" onclick="selectPassage('explicit', this)">Explicit Indicators</button>
          <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectPassage('implicit', this)">No Indicators</button>
          <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectPassage('report', this)">Report</button>
          <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectPassage('conditional', this)">Conditional</button>
          <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectPassage('illustration', this)">Illustration</button>
          <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectPassage('explanation', this)">Explanation</button>
        </div>

        <div class="two-col-asymmetric">
          <div>
            <div class="passage-box" id="passage-display"></div>
            <div class="legend-row" style="margin-top: var(--space-sm);">
              <span><span class="token-premise">Premise(s)</span></span>
              <span><span class="token-conclusion">Conclusion</span></span>
              <span><span class="token-indicator">Indicator word</span></span>
            </div>
          </div>
          <div class="sticky-note" id="passage-verdict-box">
            <div class="sticky-note__title" id="passage-verdict-title">Argument</div>
            <p id="passage-verdict-text" style="margin-bottom: 0; font-size: 0.95rem;"></p>
          </div>
        </div>
      </div>

      <!-- Collapsible Reference: Indicator Words, 4 Explanation Tests, Necessary/Sufficient -->
      <div class="two-col-equal">
        <details class="sketch-details">
          <summary>Indicator Word Traps &amp; 4 Tests for Explanations</summary>
          <div style="margin-top: var(--space-sm);">
            <p style="font-size: 0.94rem;">
              <strong>Premise indicators:</strong> <em>since, because, for, given that, seeing that, considering that, inasmuch as, as, in view of the fact that, owing to.</em><br>
              <strong>Conclusion indicators:</strong> <em>therefore, thus, hence, consequently, so, accordingly, it follows that, for this reason, that is why, we may infer that.</em>
            </p>
            <p style="font-size: 0.92rem; background: var(--sticky-pink); padding: var(--space-sm); border-radius: var(--rounded);">
              <strong>Context trap:</strong> Indicator words do not guarantee an argument! In <em>“I haven’t seen you <strong>since</strong> high school”</em> or <em>“It was <strong>so</strong> cold the ski resorts shut”</em>, the words mark time or degree, not logical inference.
            </p>
            <p style="font-size: 0.94rem; margin-bottom: var(--space-xs);">
              <strong>Distinguishing Explanations (<em>why</em>) from Arguments (<em>that</em>):</strong>
            </p>
            <ul style="font-size: 0.92rem; margin-bottom: 0;">
              <li><strong>Common-Knowledge Test:</strong> Explaining a well-known fact (e.g., why the <em>Titanic</em> sank) signals an explanation.</li>
              <li><strong>Past-Event Test:</strong> Accounts of past events are usually explanations rather than proofs.</li>
              <li><strong>Author’s Intent Test:</strong> Is the writer trying to prove <em>that</em> X happened, or show <em>why</em> X happened?</li>
              <li><strong>Principle of Charity Test:</strong> Never interpret an unclear passage as a bad argument if it reasonably reads as a non-argument.</li>
            </ul>
          </div>
        </details>

        <div class="sketch-card--recessed">
          <h4>Necessary vs. Sufficient Conditions Check</h4>
          <p style="font-size: 0.92rem; margin-bottom: var(--space-sm);">
            <strong>Sufficient:</strong> A guarantees B. <strong>Necessary:</strong> Without A, B cannot occur. Click to reveal each logical relationship:
          </p>
          <div id="conditions-list">
            <div class="cond-row">
              <span style="font-size: 0.92rem;"><strong>1.</strong> Being a male is ___ for being a father.</span>
              <button type="button" class="sketch-btn" onclick="revealCond(this, 0)">Reveal</button>
            </div>
            <div class="cond-row">
              <span style="font-size: 0.92rem;"><strong>2.</strong> Being a square is ___ for having four sides.</span>
              <button type="button" class="sketch-btn" onclick="revealCond(this, 1)">Reveal</button>
            </div>
            <div class="cond-row">
              <span style="font-size: 0.92rem;"><strong>3.</strong> Thomas being a father is ___ for his being a male parent.</span>
              <button type="button" class="sketch-btn" onclick="revealCond(this, 2)">Reveal</button>
            </div>
            <div class="cond-row">
              <span style="font-size: 0.92rem;"><strong>4.</strong> Having a married brother is ___ for being an aunt.</span>
              <button type="button" class="sketch-btn" onclick="revealCond(this, 3)">Reveal</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Deduction vs Induction Comparison Cards -->
      <div>
        <h3>Deduction vs. Induction: Strength of the Inferential Link</h3>
        <p>
          Contrary to popular textbook myth, deduction is <em>not</em> “general to particular” and induction is <em>not</em> “particular to general”. The real boundary is whether the conclusion is claimed to follow with <strong>strict necessity</strong> or <strong>probability</strong>.
        </p>

        <div class="two-col-equal">
          <article class="compare-card compare-card--deductive">
            <div style="display: flex; justify-content: space-between; align-items: center;">
              <h4 style="margin: 0; font-size: 1.7rem;">Deductive Arguments</h4>
              <span class="label-tag">Strict Necessity</span>
            </div>
            <ul style="font-size: 0.96rem; margin-bottom: var(--space-xs);">
              <li>If premises are true, conclusion <strong>must</strong> be true (impossible to be false).</li>
              <li>Logically inconsistent to assert premises and deny conclusion.</li>
              <li><strong>Indicators:</strong> <em>certainly, definitely, necessarily, entails, logically implies.</em></li>
              <li><strong>Common patterns:</strong> Mathematics, definitions, categorical/hypothetical/disjunctive syllogisms.</li>
            </ul>
            <div class="sticky-note sticky-note--tilt-left" style="transform: rotate(-0.8deg);">
              <div class="sticky-note__title" style="font-size: 1.2rem;">Myth-Buster: Particular → General</div>
              <p style="margin-bottom: 0; font-size: 0.9rem;">
                <em>“Lincoln was President from 1861 to 1865. Therefore, all persons born during Lincoln’s presidency were born in the nineteenth century.”</em><br>
                <strong>Deductive!</strong> Moves from a particular premise to a general conclusion with strict certainty.
              </p>
            </div>
          </article>

          <article class="compare-card compare-card--inductive">
            <div style="display: flex; justify-content: space-between; align-items: center;">
              <h4 style="margin: 0; font-size: 1.7rem;">Inductive Arguments</h4>
              <span class="label-tag label-tag--magenta">Probability</span>
            </div>
            <ul style="font-size: 0.96rem; margin-bottom: var(--space-xs);">
              <li>If premises are true, conclusion is <strong>probably</strong> true (improbable to be false).</li>
              <li>Conclusion adds new empirical information beyond the premises.</li>
              <li><strong>Indicators:</strong> <em>probably, likely, plausible, chances are, reasonable to assume.</em></li>
              <li><strong>Common patterns:</strong> Predictions, analogies, generalisations, authority, signs, causal inferences.</li>
            </ul>
            <div class="sticky-note sticky-note--pink" style="transform: rotate(0.8deg);">
              <div class="sticky-note__title" style="font-size: 1.2rem;">Myth-Buster: General → Particular</div>
              <p style="margin-bottom: 0; font-size: 0.9rem;">
                <em>“All of Stephen King’s previous novels have been good. Therefore, Stephen King’s next novel will probably be good.”</em><br>
                <strong>Inductive!</strong> Moves from a general premise to a particular conclusion only with probability.
              </p>
            </div>
          </article>
        </div>
      </div>

      <!-- Interactive Argument Evaluation Matrix -->
      <div class="sketch-card" id="evaluator-box">
        <h3>Interactive Argument Evaluation Lab: Validity, Soundness, Strength &amp; Cogency</h3>
        <p>
          Logicians never rate an argument merely “good” or “bad”. Test how the <strong>inferential claim</strong> and <strong>factual truth</strong> combine by toggling the controls below.
        </p>

        <div class="evaluator-grid">
          <div style="display: flex; flex-direction: column; gap: var(--space-md);">
            <div>
              <span class="field-label" style="display: block; margin-bottom: var(--space-xs);">1. Argument Class</span>
              <div class="btn-row" role="group" aria-label="Select argument class">
                <button type="button" class="sketch-btn" id="eval-class-ded" aria-pressed="true" onclick="setEvalClass('deductive')">Deductive</button>
                <button type="button" class="sketch-btn" id="eval-class-ind" aria-pressed="false" onclick="setEvalClass('inductive')">Inductive</button>
              </div>
            </div>

            <div>
              <span class="field-label" style="display: block; margin-bottom: var(--space-xs);">2. Inferential Link (Assume Premises True)</span>
              <div class="btn-row" role="group" aria-label="Select inferential strength">
                <button type="button" class="sketch-btn" id="eval-inf-good" aria-pressed="true" onclick="setEvalInf(true)">Valid / Strong</button>
                <button type="button" class="sketch-btn" id="eval-inf-bad" aria-pressed="false" onclick="setEvalInf(false)">Invalid / Weak</button>
              </div>
            </div>

            <div>
              <span class="field-label" style="display: block; margin-bottom: var(--space-xs);">3. Factual Claim (Actual Truth of Premises)</span>
              <div class="btn-row" role="group" aria-label="Select factual premise truth">
                <button type="button" class="sketch-btn" id="eval-truth-true" aria-pressed="true" onclick="setEvalTruth(true)">All Premises True (+ No Omissions)</button>
                <button type="button" class="sketch-btn" id="eval-truth-false" aria-pressed="false" onclick="setEvalTruth(false)">False Premise / Key Factor Ignored</button>
              </div>
            </div>
          </div>

          <div class="sketch-card--recessed" style="background: var(--sticky-yellow);">
            <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: var(--space-sm); margin-bottom: var(--space-sm);">
              <span class="field-label">Diagnosis Result</span>
              <span class="verdict-stamp verdict-stamp--good" id="eval-stamp">VALID &amp; SOUND</span>
            </div>
            <h4 id="eval-headline" style="margin-bottom: var(--space-xs);"></h4>
            <p id="eval-explanation" style="font-size: 0.95rem;"></p>
            <div style="background: var(--surface-container-low); border: var(--ink-border-thin); border-radius: var(--rounded); padding: var(--space-sm) var(--space-md);">
              <span class="field-label" style="color: var(--primary);">Worked Example</span>
              <p id="eval-example" style="margin-bottom: 0; margin-top: var(--space-xs); font-size: 0.94rem;"></p>
            </div>
          </div>
        </div>

        <div style="margin-top: var(--space-lg);">
          <h4>Quick-Check Logical Rules (Click each card to test yourself)</h4>
          <div class="truth-pill-grid">
            <button type="button" class="truth-flip-btn" onclick="flipTruth(this, 0)">
              All invalid arguments are unsound.
              <span class="truth-flip-btn__answer">Click to reveal</span>
            </button>
            <button type="button" class="truth-flip-btn" onclick="flipTruth(this, 1)">
              All valid arguments are sound.
              <span class="truth-flip-btn__answer">Click to reveal</span>
            </button>
            <button type="button" class="truth-flip-btn" onclick="flipTruth(this, 2)">
              All strong arguments are cogent.
              <span class="truth-flip-btn__answer">Click to reveal</span>
            </button>
            <button type="button" class="truth-flip-btn" onclick="flipTruth(this, 3)">
              All sound arguments have a true conclusion.
              <span class="truth-flip-btn__answer">Click to reveal</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- CHAPTER 3: LOGIC, LANGUAGE & DEFINITIONS -->
    <section class="chapter-section" id="ch3">
      <div class="chapter-header">
        <div>
          <span class="label-tag">Chapter Three · Meaning &amp; Precision</span>
          <h2>Logic, Language &amp; The Art of Definition</h2>
          <p class="chapter-lead">
            Arguments are built from statements, and statements from words. Before evaluating an argument, we must separate factual information from emotional persuasion, clarify vague or ambiguous wording, and anchor key terms with sound definitions.
          </p>
        </div>
        <svg class="doodle" width="66" height="50" viewBox="0 0 66 50" aria-hidden="true">
          <path class="doodle-stroke" stroke-width="2.2" d="M8,36 C8,18 22,8 36,12 C50,16 54,28 46,36 C38,44 22,40 16,38 L8,44 L11,36" />
          <path class="doodle-stroke--pink" stroke-width="2" d="M21,22 L39,22 M21,29 L33,29" />
        </svg>
      </div>

      <!-- Interactive Cognitive vs Emotive Lens -->
      <div class="sketch-card sketch-card--pink">
        <h3>Language Functions: Disarming the Emotive “Steamroller”</h3>
        <p>
          Language serves <strong>cognitive</strong> (informative), <strong>emotive</strong> (expressive), and <strong>directive</strong> (commanding) functions. Emotively charged statements pack hidden <strong>value claims</strong> behind vivid adjectives that can paralyse logical scrutiny. Switch lenses below:
        </p>

        <div class="btn-row" role="group" aria-label="Language lens selector" style="margin-bottom: var(--space-md);">
          <button type="button" class="sketch-btn" aria-pressed="true" onclick="selectLanguageMode('cognitive', this)">Cognitive (Factual)</button>
          <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectLanguageMode('emotive', this)">Emotively Charged</button>
          <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectLanguageMode('extracted', this)">Disengaged Value Claim</button>
        </div>

        <div class="passage-box" id="language-lens-output"></div>

        <div class="two-col-equal" style="margin-top: var(--space-md);">
          <div class="sketch-card--recessed">
            <h4>Cognitive Defect 1: Vagueness</h4>
            <p style="margin-bottom: 0; font-size: 0.94rem;">
              An expression is <strong>vague</strong> when borderline cases make it impossible to tell whether it applies — allowing a continuous, hazy range (e.g., <em>“fresh”</em>, <em>“polluted”</em>, <em>“rich”</em>, <em>“excessive”</em>, <em>“normal”</em>).
            </p>
          </div>
          <div class="sketch-card--recessed">
            <h4>Cognitive Defect 2: Ambiguity</h4>
            <p style="margin-bottom: 0; font-size: 0.94rem;">
              An expression is <strong>ambiguous</strong> when it admits two or more distinct, discrete meanings in the same context (e.g., <em>“plant”</em> meaning factory vs. living organism, or tangled grammar).
            </p>
          </div>
        </div>
      </div>

      <!-- Intension vs Extension Interactive Ladder -->
      <div class="sketch-card">
        <h3>Intension vs. Extension: The Inverse Ladder</h3>
        <p>
          Every general term has two kinds of meaning: <strong>intension</strong> (connotation — the set of attributes a thing must have) and <strong>extension</strong> (denotation — the actual members in the world). Step along the term chain below to watch them move in opposite directions:
        </p>

        <div class="ladder-steps" role="group" aria-label="Intension and extension ladder" style="margin-bottom: var(--space-md);">
          <button type="button" class="ladder-btn" aria-pressed="true" onclick="selectLadder(0, this)">1. Animal</button>
          <span aria-hidden="true">→</span>
          <button type="button" class="ladder-btn" aria-pressed="false" onclick="selectLadder(1, this)">2. Mammal</button>
          <span aria-hidden="true">→</span>
          <button type="button" class="ladder-btn" aria-pressed="false" onclick="selectLadder(2, this)">3. Feline</button>
          <span aria-hidden="true">→</span>
          <button type="button" class="ladder-btn" aria-pressed="false" onclick="selectLadder(3, this)">4. Domestic Cat</button>
          <span aria-hidden="true">→</span>
          <button type="button" class="ladder-btn" aria-pressed="false" onclick="selectLadder(4, this)">5. Ginger Tabby</button>
        </div>

        <div class="two-col-equal">
          <div class="sketch-card--recessed">
            <div style="display: flex; justify-content: space-between; margin-bottom: var(--space-xs);">
              <strong>Intension (Attributes)</strong>
              <span id="ladder-int-pct" style="font-family: var(--font-label); font-size: var(--label-size);">20%</span>
            </div>
            <div class="meter-bar-track" style="margin-bottom: var(--space-sm);">
              <div class="meter-bar-fill meter-bar-fill--intension" id="ladder-int-bar" style="width: 20%;"></div>
            </div>
            <p id="ladder-int-desc" style="margin-bottom: 0; font-size: 0.94rem;"></p>
          </div>

          <div class="sketch-card--recessed">
            <div style="display: flex; justify-content: space-between; margin-bottom: var(--space-xs);">
              <strong>Extension (Members)</strong>
              <span id="ladder-ext-pct" style="font-family: var(--font-label); font-size: var(--label-size);">100%</span>
            </div>
            <div class="meter-bar-track" style="margin-bottom: var(--space-sm);">
              <div class="meter-bar-fill meter-bar-fill--extension" id="ladder-ext-bar" style="width: 100%;"></div>
            </div>
            <p id="ladder-ext-desc" style="margin-bottom: 0; font-size: 0.94rem;"></p>
          </div>
        </div>
      </div>

      <!-- Types & Techniques of Definition -->
      <div class="two-col-equal">
        <div class="sketch-card--recessed">
          <h4>5 Purposes / Types of Definitions</h4>
          <ul style="font-size: 0.94rem; margin-bottom: 0;">
            <li><strong>Stipulative:</strong> Assigns a brand-new meaning to a coined or adapted term.</li>
            <li><strong>Lexical:</strong> Reports the standard dictionary usage of an existing word.</li>
            <li><strong>Precising:</strong> Reduces vagueness in legal, scientific, or policy contexts (e.g., defining “poor”).</li>
            <li><strong>Theoretical:</strong> Encapsulates a scientific or philosophical theory (e.g., “heat” as mean kinetic energy).</li>
            <li><strong>Persuasive:</strong> Frames a term emotively to sway attitudes (e.g., defining “taxation” as “legalised theft”).</li>
          </ul>
        </div>

        <div class="sketch-card--recessed">
          <h4>Definitional Techniques &amp; Lexical Criteria</h4>
          <p style="font-size: 0.94rem; margin-bottom: var(--space-xs);">
            <strong>Extensional (Denotative):</strong> Demonstrative (pointing), Enumerative (listing examples), or by Subclass.<br>
            <strong>Intensional (Connotative):</strong> Synonymous, Etymological, Operational (measurement test), or <strong>Genus &amp; Difference</strong> (class + distinguishing feature).
          </p>
          <p style="font-size: 0.92rem; margin-bottom: 0; background: var(--sticky-blue); padding: var(--space-sm); border-radius: var(--rounded);">
            <strong>Lexical Checklist:</strong> Avoid circularity; be neither too broad nor too narrow; state affirmatively when possible; avoid obscure or figurative language.
          </p>
        </div>
      </div>
    </section>

    <!-- CHAPTER 4: CRITICAL THINKING STANDARDS & BARRIERS -->
    <section class="chapter-section" id="ch4">
      <div class="chapter-header">
        <div>
          <span class="label-tag">Chapter Four · Habits of Mind</span>
          <h2>Standards &amp; Barriers of Critical Thinking</h2>
          <p class="chapter-lead">
            Critical thinking is reasonable, reflective, responsible, and skilful thinking aimed at deciding what to believe or do. Good reasoning depends as much on intellectual character as on formal rules.
          </p>
        </div>
      </div>

      <div class="two-col-asymmetric">
        <div class="sketch-card">
          <h3>Four Criteria of a Good Argument</h3>
          <div class="sketch-table-wrap">
            <table class="sketch-table">
              <thead>
                <tr>
                  <th>Criterion</th>
                  <th>Question to Ask</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><strong>1. Relevance</strong></td>
                  <td>Does accepting the premise count in favour of the conclusion’s truth?</td>
                </tr>
                <tr>
                  <td><strong>2. Acceptability</strong></td>
                  <td>Would a rational, sceptical thinker agree to the premise without needing further proof?</td>
                </tr>
                <tr>
                  <td><strong>3. Sufficiency</strong></td>
                  <td>Are the premises adequate in number, kind, and weight to establish the conclusion?</td>
                </tr>
                <tr>
                  <td><strong>4. Rebuttal</strong></td>
                  <td>Does the argument anticipate and refute the strongest counter-arguments?</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="sketch-card sketch-card--alt">
          <h3>Critical vs. Uncritical Thinker Traits</h3>
          <div class="btn-row" role="group" aria-label="Toggle thinker traits" style="margin-bottom: var(--space-md);">
            <button type="button" class="sketch-btn" aria-pressed="true" onclick="selectTraits('critical', this)">Critical Thinker</button>
            <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectTraits('uncritical', this)">Uncritical Thinker</button>
            <button type="button" class="sketch-btn" aria-pressed="false" onclick="selectTraits('barriers', this)">5 Common Barriers</button>
          </div>
          <div id="traits-output" style="font-size: 0.96rem;"></div>
        </div>
      </div>
    </section>

    <!-- CHAPTER 5: FORMAL & 22 INFORMAL FALLACIES -->
    <section class="chapter-section" id="ch5">
      <div class="chapter-header">
        <div>
          <span class="label-tag label-tag--magenta">Chapter Five · Reasoning Traps</span>
          <h2>Formal Defects &amp; All 22 Informal Fallacies</h2>
          <p class="chapter-lead">
            A fallacy is a logical defect (other than merely false premises) that makes a bad argument appear persuasive. Filter all twenty-two informal fallacies below by family or keyword.
          </p>
        </div>
        <svg class="doodle" width="66" height="50" viewBox="0 0 66 50" aria-hidden="true">
          <path class="doodle-stroke--pink" stroke-width="2.3" d="M33,6 L58,44 L8,44 Z" />
          <path class="doodle-stroke--ink" stroke-width="2.5" d="M33,19 L33,31" />
          <circle cx="33" cy="37" r="1.8" class="doodle-stroke--ink" stroke-width="2" />
        </svg>
      </div>

      <!-- Formal vs Informal Comparison Cards -->
      <div class="two-col-equal">
        <div class="compare-card compare-card--deductive">
          <div style="display: flex; justify-content: space-between; align-items: center;">
            <h3 style="margin: 0;">Formal Fallacies</h3>
            <span class="label-tag">Structural Error</span>
          </div>
          <p style="margin-bottom: var(--space-xs); font-size: 0.95rem;">
            Found <strong>only in deductive arguments</strong>. Identifiable by inspecting the abstract arrangement of terms — always invalid regardless of subject matter.
          </p>
          <p style="margin-bottom: 0; font-size: 0.9rem; background: var(--surface-container); padding: var(--space-sm); border-radius: var(--rounded);">
            <strong>Example:</strong> <em>All tigers are animals. All mammals are animals. Therefore, all tigers are mammals.</em> (Invalid form: <code>All A are B; All C are B; ∴ All A are C</code> — even though all three lines happen to be true!)
          </p>
        </div>

        <div class="compare-card compare-card--inductive">
          <div style="display: flex; justify-content: space-between; align-items: center;">
            <h3 style="margin: 0;">Informal Fallacies</h3>
            <span class="label-tag label-tag--magenta">Content &amp; Language Error</span>
          </div>
          <p style="margin-bottom: var(--space-xs); font-size: 0.95rem;">
            Occur in both deductive and inductive reasoning. Often wear a <strong>valid-looking mask</strong>; detected only by analysing word meanings, evidence, or hidden assumptions.
          </p>
          <p style="margin-bottom: 0; font-size: 0.9rem; background: var(--surface-container); padding: var(--space-sm); border-radius: var(--rounded);">
            <strong>Example:</strong> <em>All factories are plants. All plants contain chlorophyll. Therefore, all factories contain chlorophyll.</em> (Looks valid in form, yet fails via <strong>Equivocation</strong> on “plant”.)
          </p>
        </div>
      </div>

      <!-- Filter Toolbar for the 22 Informal Fallacies -->
      <div class="filter-toolbar">
        <div class="field-group">
          <label class="field-label" for="fallacy-search">Search Fallacy or Clue</label>
          <input class="sketch-input" id="fallacy-search" type="search" placeholder="e.g. straw man, authority, ambiguity…" oninput="filterFallacies()">
        </div>
        <div style="flex: 2 1 380px;">
          <span class="field-label" style="display: block; margin-bottom: var(--space-xs);">Filter by Family (<span id="fallacy-count">22</span> shown)</span>
          <div class="btn-row" role="group" aria-label="Filter informal fallacies by family">
            <button type="button" class="sketch-btn" aria-pressed="true" onclick="setFallacyCat('all', this)">All (22)</button>
            <button type="button" class="sketch-btn" aria-pressed="false" onclick="setFallacyCat('relevance', this)">Relevance (8)</button>
            <button type="button" class="sketch-btn" aria-pressed="false" onclick="setFallacyCat('weak', this)">Weak Induction (6)</button>
            <button type="button" class="sketch-btn" aria-pressed="false" onclick="setFallacyCat('presumption', this)">Presumption (4)</button>
            <button type="button" class="sketch-btn" aria-pressed="false" onclick="setFallacyCat('ambiguity', this)">Ambiguity (2)</button>
            <button type="button" class="sketch-btn" aria-pressed="false" onclick="setFallacyCat('analogy', this)">Grammatical Analogy (2)</button>
          </div>
        </div>
      </div>

      <div class="fallacy-grid" id="fallacy-grid"></div>
    </section>

    <!-- DIAGNOSTIC PRACTICE BENCH -->
    <section class="chapter-section" id="bench" style="border-bottom: none;">
      <div class="chapter-header">
        <div>
          <span class="label-tag label-tag--ink">Interactive Synthesis · Self-Check</span>
          <h2>The Diagnostic Sketchbook Bench</h2>
          <p class="chapter-lead">
            Put Chapters 1–5 to work. Diagnose six compact reasoning problems covering argument recognition, deductive soundness, language traps, and informal fallacies.
          </p>
        </div>
        <div class="btn-row">
          <span class="label-tag" id="quiz-score-tag">Score: 0 / 6</span>
          <button type="button" class="sketch-btn sketch-btn--danger" id="quiz-reset-btn" onclick="resetQuiz(this)">Reset Bench</button>
        </div>
      </div>

      <div class="card-grid" id="quiz-grid"></div>
    </section>

    <footer>
      <p style="margin-bottom: 0;">
        Synthesised from lecture notes on <em>Logic and Critical Thinking</em> (Chapters 1–5): Defining Philosophy &amp; Pre-Socratics, Basic Concepts in Argument, Logic &amp; Language, Principles of Critical Thinking, and Informal Fallacies.
      </p>
    </footer>

    <!-- Closing contact panel — mirrors the sketchbook contact strip at the top -->
    <section class="owner-contact" aria-label="Contact the website owner at the end of the website" style="margin-top: var(--space-lg); margin-bottom: 0;">
      <span class="owner-contact__label">Questions or Feedback? · Contact Owner</span>
      <a class="owner-contact__link" href="https://t.me/ephrem_star" target="_blank" rel="noopener noreferrer" aria-label="Contact the owner on Telegram at ephrem_star">
        <span aria-hidden="true">✉</span> @ephrem_star
      </a>
    </section>
  </main>

  <script>
    /* =====================================================================
       DATA TABLES (All strings use backticks per defensive_js.md)
       ===================================================================== */
    const THINKERS = {
      pythagoras: {
        name: `Pythagoras (Samos & Croton)`,
        arche: `First Principle: Number, Harmony & Soul`,
        summary: `Honoured in antiquity as the first to bring philosophy to the Greek world and coiner of the word "philosopher". He founded geometry as a systematic proof-based study (including the right-angled triangle theorem) alongside a strict ascetic religious community.`,
        detail: `He taught the transmigration of souls across animals and humans, forbade eating meat and beans, and claimed to remember fighting at the siege of Troy.`,
        note: `Coining "philosopher": Wisdom belongs to the gods; mortals are seekers ("lovers of wisdom"), like curious spectators at the games rather than profit-chasers.`,
        svg: `<svg width="90" height="58" viewBox="0 0 90 58" aria-hidden="true"><polygon class="doodle-stroke" stroke-width="2.2" points="16,48 16,12 66,48"/><rect class="doodle-stroke--pink" stroke-width="1.8" x="16" y="38" width="10" height="10"/><text x="70" y="34" font-size="11" fill="currentColor">a²+b²=c²</text></svg>`
      },
      thales: {
        name: `Thales of Miletus (c. 585 BC)`,
        arche: `Arche: Water`,
        summary: `Often regarded as the first philosopher to ask about the structure of the cosmos as a whole. He foretold the solar eclipse of 585 BC, measured the pyramids by their shadows, and fixed the year at 365 days.`,
        detail: `Thales held that the earth floats on water like a log in a stream and that everything is made of water — perhaps because seeds and living things require moisture. Yet he was no strict materialist: "Everything is full of gods."`,
        note: `Aristotle’s later wry question: "If the earth rests on water, what does the water rest on?" Thales was also practical — cornering olive-oil presses before a bumper harvest.`,
        svg: `<svg width="96" height="52" viewBox="0 0 96 52" aria-hidden="true"><path class="doodle-stroke" stroke-width="2.2" d="M6,24 Q18,14 30,24 T54,24 T78,24 T92,24"/><path class="doodle-stroke--pink" stroke-width="2" d="M10,36 Q22,26 34,36 T58,36 T82,36"/></svg>`
      },
      anaximander: {
        name: `Anaximander of Miletus`,
        arche: `Arche: The Infinite / Unlimited (Apeiron)`,
        summary: `A pupil of Thales who drew the first map of the world and stars. He argued the fundamental element could be neither water nor fire, or else that single element would overwhelm the universe; it had to be an ageless, indefinite "Unlimited".`,
        detail: `He pictured a cylindrical earth encircled by giant fire-filled tyres whose pinholes appear as sun, moon, and stars. Noticing human infants' helplessness, he proposed an early evolutionary origin inside fish-like creatures.`,
        note: `Because humans once grew inside fish-like creatures before bursting forth, Anaximander preached against eating fish!`,
        svg: `<svg width="96" height="54" viewBox="0 0 96 54" aria-hidden="true"><path class="doodle-stroke" stroke-width="2.2" d="M48,27 C48,22 54,22 54,27 C54,34 42,34 42,26 C42,16 62,16 62,27 C62,40 34,42 32,26 C30,10 72,8 72,27"/></svg>`
      },
      anaximenes: {
        name: `Anaximenes of Miletus`,
        arche: `Arche: Air (via Rarefaction & Condensation)`,
        summary: `Finding Anaximander’s "Unlimited" too abstract, Anaximenes proposed Air as the underlying stuff, explaining all visible matter through a measurable physical mechanism: rarefaction and condensation.`,
        detail: `When air is rarefied it becomes fire; when condensed it becomes wind, cloud, water, earth, and stone. He appealed to everyday observation: breath blown through pursed lips feels cold (condensed), while exhaled with an open mouth it feels warm (rarefied).`,
        note: `Naive science, yes — but decisively science rather than mythology: testable mechanisms replacing divine whims.`,
        svg: `<svg width="96" height="54" viewBox="0 0 96 54" aria-hidden="true"><path class="doodle-stroke" stroke-width="2" d="M10,18 L52,18 C62,18 62,8 52,10"/><path class="doodle-stroke--pink" stroke-width="2" d="M14,29 L68,29 C78,29 78,39 68,38"/><circle cx="80" cy="22" r="2.2" class="doodle-stroke"/><circle cx="86" cy="22" r="1.4" class="doodle-stroke"/></svg>`
      },
      xenophanes: {
        name: `Xenophanes of Colophon`,
        arche: `Arche: Earth · First Philosopher of Religion`,
        summary: `Xenophanes shifted focus towards rational theology, mocking Homer and Hesiod for blaming gods for theft, trickery, and adultery. People project themselves onto the divine, he observed — horses would draw horse-shaped gods.`,
        detail: `He argued rationally for one non-spatial god who governs all effortlessly by mind alone. In natural science, he cited marine fossils in Maltese rock as proof of alternating terrestrial and marine eras.`,
        note: `"The clear truth about the gods no man has ever seen nor any man will ever know" — an early milestone in epistemological humility.`,
        svg: `<svg width="96" height="54" viewBox="0 0 96 54" aria-hidden="true"><ellipse class="doodle-stroke" stroke-width="2.2" cx="48" cy="27" rx="30" ry="16"/><circle class="doodle-stroke--pink" stroke-width="2.2" cx="48" cy="27" r="7"/></svg>`
      },
      heraclitus: {
        name: `Heraclitus of Ephesus`,
        arche: `Arche: Ever-Burning Fire & Logos`,
        summary: `The "philosopher as guru" who wrote in terse paradoxes and denounced temple statue-worship. Everything follows an eternal Word (Logos) and exists in constant tension: "War is the father of all" and "The way up and the way down is one and the same."`,
        detail: `Fire is the cosmic exchange currency ("all things are exchangeable for fire, as goods for gold"). Earth dies into water, water into air, air into fire in ceaseless cycles of kindling and burning.`,
        note: `"Hidden harmony is better than manifest harmony." He preferred playing dice with children at the temple over politics with statesmen.`,
        svg: `<svg width="96" height="54" viewBox="0 0 96 54" aria-hidden="true"><path class="doodle-stroke--pink" stroke-width="2.2" d="M48,8 C58,20 64,30 56,42 C50,48 40,48 36,40 C32,30 40,22 48,8 Z"/><path class="doodle-stroke" stroke-width="1.8" d="M47,24 C52,30 52,38 47,42 C43,39 43,31 47,24 Z"/></svg>`
      },
      parmenides: {
        name: `Parmenides of Elea`,
        arche: `Founder of Ontology ("Being")`,
        summary: `Working in southern Italy rather than Ionia, Parmenides turned from cosmology to a deeper, universal inquiry: Ontology (from Greek on/onta, "to be") — the study of what exists and what "being" itself means.`,
        detail: `His philosophical poem launched questions still central to metaphysics today: "What can be said to exist?" and whether abstract nouns (like mind, society, or geometry) name real entities (realism) or shorthand for collections of events (nominalism).`,
        note: `Where Ionians asked "What is stuff made of?", Parmenides asked "What does it mean to exist at all?"`,
        svg: `<svg width="96" height="54" viewBox="0 0 96 54" aria-hidden="true"><circle class="doodle-stroke" stroke-width="2.4" cx="48" cy="27" r="19"/><path class="doodle-stroke--pink" stroke-width="1.8" d="M38,27 L58,27"/></svg>`
      },
      empedocles: {
        name: `Empedocles of Agrigento`,
        arche: `Four Roots (Earth, Water, Air, Fire) + Love & Strife`,
        summary: `A Sicilian democrat and physician who synthesised his predecessors: instead of one element, all four — Water (Thales), Air (Anaximenes), Earth (Xenophanes), and Fire (Heraclitus) — are equal, everlasting roots.`,
        detail: `Compound beings (birds, fish, humans) are temporary mixtures driven by two cosmic forces: Love unites the elements into a harmonious sphere, whilst Strife tears them apart into distinct creatures.`,
        note: `Legend says he leapt into Mount Etna in his final years to prove his divinity.`,
        svg: `<svg width="96" height="54" viewBox="0 0 96 54" aria-hidden="true"><circle class="doodle-stroke" stroke-width="2" cx="38" cy="27" r="13"/><circle class="doodle-stroke--pink" stroke-width="2" cx="56" cy="27" r="13"/></svg>`
      },
      democritus: {
        name: `Democritus & Leucippus`,
        arche: `Atoms & Void`,
        summary: `Born in Abdera on mainland Greece, Democritus reasoned philosophically (not experimentally) that matter cannot be divided infinitely: division must halt at tiny, indivisible bodies (atoms) moving through empty space (the void).`,
        detail: `Atoms are eternal, infinitely varied in shape (convex, concave, hook-shaped), and too small to see. Sensory qualities like colour or sweetness are mere appearances arising from how atoms collide.`,
        note: `"By convention sweet and by convention bitter; by convention hot, cold, and colour: in reality, atoms and void."`,
        svg: `<svg width="96" height="54" viewBox="0 0 96 54" aria-hidden="true"><circle class="doodle-stroke" stroke-width="2" cx="26" cy="20" r="6"/><circle class="doodle-stroke--pink" stroke-width="2" cx="48" cy="34" r="7"/><circle class="doodle-stroke" stroke-width="2" cx="68" cy="18" r="5"/><path class="doodle-stroke--ink" stroke-width="1.5" stroke-dasharray="3 3" d="M32,23 L42,30 M54,30 L64,21"/></svg>`
      }
    };

    const BRANCHES = {
      metaphysics: {
        title: `Metaphysics — The Study of Ultimate Reality`,
        lead: `Aristotle called it "first philosophy" — the comprehensive inquiry into the nature of existence beyond what specialised sciences measure.`,
        points: [
          `<strong>Core questions:</strong> What is real? Is ultimate reality one substance or many? How do mind and matter relate? Are human beings truly free, does God exist, and is the soul immortal?`,
          `<strong>Ontology (sub-branch):</strong> Examines what entities exist, how they divide into categories, and the debate between <em>realism</em> (abstract nouns like "mind" or "society" name real entities) and <em>nominalism</em> (they are shorthand for collections of events or people).`
        ],
        note: `Metaphysics & Epistemology depend on one another: our view of reality shapes what we think can be known.`
      },
      epistemology: {
        title: `Epistemology — The Theory of Knowledge`,
        lead: `From Greek <em>episteme</em> ("knowledge"), it investigates how we know what we claim to know, and how truth differs from illusion.`,
        points: [
          `<strong>Three central questions:</strong> (1) <em>Sources</em> — where does genuine knowledge originate? (2) <em>Nature</em> — does an external world exist beyond the mind (appearance vs. reality)? (3) <em>Validity</em> — what tests verify truth against error?`,
          `<strong>Rationalism vs. Empiricism:</strong> Rationalists hold that human reason alone can uncover basic principles of the universe; Empiricists maintain that all knowledge derives ultimately from sense experience.`
        ],
        note: `Whenever someone asks "How do you know that?", you are standing inside epistemology.`
      },
      axiology: {
        title: `Axiology — The Study of Values`,
        lead: `Axiology investigates value judgements across morality, beauty, and civic life. It divides into three major subfields:`,
        points: [
          `<strong>Ethics:</strong> Right and wrong in human conduct — split into <em>Descriptive ethics</em> (observing moral behaviour), <em>Normative ethics</em> ("what ought to be", e.g., keeping promises), and <em>Metaethics</em> (analysing what words like "good" even mean).`,
          `<strong>Aesthetics:</strong> The nature of beauty, taste, and sensori-emotional judgements when engaging with art, music, poetry, or nature.`,
          `<strong>Social &amp; Political Philosophy:</strong> Evaluates society, justice, liberty, rights, and why citizens ought to obey (or limit) state power.`
        ],
        note: `Logic checks whether normative arguments actually support their "ought" conclusions.`
      },
      logic: {
        title: `Logic — Both a Field of Study and an Instrument`,
        lead: `From Greek <em>logos</em> (reason, discourse, truth, rule), logic develops systematic principles to tell good arguments apart from bad ones.`,
        points: [
          `<strong>As a field of study:</strong> Investigates argument structure, validity, soundness, formal vs. informal fallacies, and categorical propositions.`,
          `<strong>As an instrument:</strong> Permeates every other branch of philosophy — letting us test metaphysical, epistemological, and ethical claims for consistency and construct cogent arguments of our own.`
        ],
        note: `Even before logic became a separate discipline, philosophers relied on it as their basic investigative tool.`
      }
    };

    const PASSAGES = {
      explicit: {
        html: `<span class="token-premise">Since all mammals are warm-blooded animals</span> and <span class="token-premise">all whales are mammals</span>, <span class="token-indicator">therefore</span> <span class="token-conclusion">all whales are warm-blooded animals.</span>`,
        verdict: `Argument (Explicit Indicators)`,
        style: `sticky-green`,
        explanation: `Both conditions hold: premises offer evidence, and the indicator words "since" and "therefore" signal an explicit inferential claim linking premises to conclusion.`
      },
      implicit: {
        html: `<span class="token-conclusion">I cannot be completely responsible for my life.</span> After all, <span class="token-premise">there are many factors outside my control that create obstacles</span>, and <span class="token-premise">we are subject to inner impulses such as fear of death and need for acceptance.</span>`,
        verdict: `Argument (Implicit Inference)`,
        style: `sticky-green`,
        explanation: `No textbook words like "therefore" appear, yet inserting "therefore" before the opening sentence ("I cannot be completely responsible…") fits naturally — it is the conclusion supported by the reasons that follow.`
      },
      report: {
        html: `Sweeping changes occurred in demographics and society during the last quarter of the 20th century. The nation aged, more people gravitated to the Sunbelt, and rapid technological change restructured the labour force.`,
        verdict: `Not an Argument (Report)`,
        style: `sticky-note--tilt-left`,
        explanation: `Rich in factual information, yet the writer makes no inferential claim — nothing is offered as proof of a contested conclusion. (Reporting someone else's argument is likewise a report, not the author's argument.)`
      },
      conditional: {
        html: `<strong>If</strong> Obama was a born citizen of Ethiopia, <strong>then</strong> he cannot be elected President of the United States.`,
        verdict: `Not an Argument (Conditional Statement)`,
        style: `sticky-note--pink`,
        explanation: `A single if-then statement asserts neither its antecedent nor its consequent independently. It can, however, serve as a premise inside an argument — or be re-expressed as an argument if the antecedent is actually asserted.`
      },
      illustration: {
        html: `Whenever a force is exerted on an object, the shape of the object can change. <em>For example</em>, when you squeeze a rubber ball or strike a punching bag with your fist, the objects deform.`,
        verdict: `Not an Argument (Illustration)`,
        style: `sticky-note--tilt-left`,
        explanation: `Even when illustrations use words like "thus" or "for example", their goal is to make a general claim concrete with examples, not to prove that the claim is true.`
      },
      explanation: {
        html: `The <em>Titanic</em> sank <strong>because</strong> it struck an iceberg. <br><br><em>Compare with:</em> The plane crashed into the forest <strong>because</strong> its fragmented body parts were found there.`,
        verdict: `Explanation vs. Argument`,
        style: `sticky-yellow`,
        explanation: `The Titanic sentence is an <strong>explanation</strong>: sinking is common knowledge (explanandum) and hitting an iceberg tells us <em>why</em> (explanans). By contrast, finding fragmented parts is evidence proving <em>that</em> the plane crashed (an argument)!`
      }
    };

    const EVAL_DATA = {
      deductive: {
        true: {
          true: {
            stamp: `VALID & SOUND`,
            cls: `verdict-stamp--good`,
            title: `Best Possible Deductive Argument`,
            desc: `The inferential claim succeeds (if premises are true, the conclusion MUST follow) AND all premises are factually true. Therefore, the conclusion is guaranteed true.`,
            example: `All mammals have backbones. All dogs are mammals. Therefore, all dogs have backbones.`
          },
          false: {
            stamp: `VALID, YET UNSOUND`,
            cls: `verdict-stamp--warn`,
            title: `Good Form, False Premise`,
            desc: `Validity is purely about form, not factual truth! If you assume the premises true, the conclusion follows with strict necessity — yet because at least one premise is false, the argument is Unsound.`,
            example: `All birds are mammals. A crocodile is a bird. Therefore, a crocodile is a mammal. (Valid form, false premises → Unsound!)`
          }
        },
        false: {
          true: {
            stamp: `INVALID & UNSOUND`,
            cls: `verdict-stamp--bad`,
            title: `True Premises, Broken Logic`,
            desc: `Even when every premise and the conclusion happen to be true in real life, if the conclusion does NOT follow with strict necessity from the premises, the argument is Invalid — and every invalid argument is automatically Unsound.`,
            example: `All tigers are animals. All mammals are animals. Therefore, all tigers are mammals. (All statements true, yet structurally Invalid → Unsound!)`
          },
          false: {
            stamp: `INVALID & UNSOUND`,
            cls: `verdict-stamp--bad`,
            title: `Fails Both Inferential & Factual Claims`,
            desc: `The premises neither hold in reality nor support the conclusion by logical necessity.`,
            example: `If you live in Addis Ababa, you live in Africa. You do not live in Addis Ababa. Therefore, you do not live in Africa.`
          }
        }
      },
      inductive: {
        true: {
          true: {
            stamp: `STRONG & COGENT`,
            cls: `verdict-stamp--good`,
            title: `Best Possible Inductive Argument`,
            desc: `The conclusion follows probably from the premises, all premises are true, AND the premises do not ignore any crucial evidence that outweighs them. The conclusion is probably true.`,
            example: `All previously observed ravens in this large, representative survey across habitats were black. Therefore, the next raven observed will probably be black.`
          },
          false: {
            stamp: `STRONG, YET UNCOGENT`,
            cls: `verdict-stamp--warn`,
            title: `Probable Link, Flawed or Incomplete Evidence`,
            desc: `The reasoning step would make the conclusion probable IF the premises were true and complete, but either a premise is false OR vital counter-evidence was overlooked (e.g., ignoring that a reliable witness saw the suspect elsewhere).`,
            example: `Every previous US President was a woman. Therefore, the next US President will probably be a woman. (Strong link, false premise → Uncogent!)`
          }
        },
        false: {
          true: {
            stamp: `WEAK & UNCOGENT`,
            cls: `verdict-stamp--bad`,
            title: `True Premises, Too Weak to Support`,
            desc: `Even though the premises are true, they fail to make the conclusion probable. Every weak inductive argument is automatically Uncogent.`,
            example: `I saw one red car speed past the junction today. Therefore, all cars in the city probably speed.`
          },
          false: {
            stamp: `WEAK & UNCOGENT`,
            cls: `verdict-stamp--bad`,
            title: `Fails Both Strength & Factual Claims`,
            desc: `The evidence is both factually faulty and too slender to render the conclusion probable.`,
            example: `A fortune cookie predicted it will rain in August, and my friend guessed so too. Therefore, it will definitely snow tomorrow.`
          }
        }
      }
    };

    const LANGUAGE_MODES = {
      cognitive: `<p style="margin-bottom: 0;">“The death penalty, which is <strong>legal</strong> in <strong>thirty-six</strong> states, has been carried out <strong>most often</strong> in Georgia; however, since 1977 Texas holds the <strong>record</strong> for the greatest number of executions.”<br><br><span class="label-tag">Analysis</span> Primarily <strong>cognitive meaning</strong>: conveys verifiable information without emotive steering or hidden value claims.</p>`,
      emotive: `<p style="margin-bottom: 0;">“The death penalty is a <span class="hl-pink">cruel</span> and <span class="hl-pink">inhuman</span> form of punishment in which <span class="hl-pink">hapless</span> prisoners are <span class="hl-pink">dragged</span> from their cells and summarily <span class="hl-pink">slaughtered</span> only to satiate the <span class="hl-pink">bloodlust</span> of a <span class="hl-pink">vengeful</span> public.”<br><br><span class="label-tag label-tag--magenta">Analysis</span> Heavy <strong>emotive terminology</strong> gives the passage a “steamroller quality” that pressures agreement before the reader checks the evidence.</p>`,
      extracted: `<p style="margin-bottom: 0;"><strong>Cognitive content separated:</strong> “Prisoners are executed by the state; ‘cruel’ means tending to hurt others; ‘hapless’ means unfortunate.”<br><strong>Extracted Value Claim (VC):</strong> <span class="hl-yellow">“Capital punishment is morally wrong / unjustified.”</span><br><br><span class="label-tag">Logical Step</span> Because logic focuses on cognitive meaning, we strip away the emotive phrasing and treat the Value Claim as a distinct conclusion requiring actual reasons.</p>`
    };

    const LADDER_DATA = [
      {
        intPct: 20, extPct: 100,
        intDesc: `Broadest attributes only: living, sentient, multicellular organism.`,
        extDesc: `Huge extension: includes every animal on Earth (insects, fish, birds, mammals).`
      },
      {
        intPct: 40, extPct: 72,
        intDesc: `Adds warm-blooded, vertebrate, hair/fur, mammary glands.`,
        extDesc: `Narrower extension: excludes insects, fish, reptiles, and birds.`
      },
      {
        intPct: 60, extPct: 48,
        intDesc: `Adds carnivorous, retractable claws, feline skull structure.`,
        extDesc: `Smaller class: lions, tigers, leopards, lynxes, and house cats.`
      },
      {
        intPct: 80, extPct: 26,
        intDesc: `Adds small stature, domesticated species (<em>Felis catus</em>).`,
        extDesc: `Excludes wild big cats; only domestic cats remain.`
      },
      {
        intPct: 100, extPct: 10,
        intDesc: `Most specific attributes: domestic cat + orange striped coat pattern.`,
        extDesc: `Narrowest extension: only ginger tabby domestic cats belong to this set.`
      }
    ];

    const TRAIT_MODES = {
      critical: `<ul>
        <li><strong>Honest &amp; open-minded:</strong> Actively weighs all sides of an issue without prejudice.</li>
        <li><strong>Evidence-driven:</strong> Distinguishes fact from feeling and separates opinion from reasoned proof.</li>
        <li><strong>Self-aware:</strong> Recognises personal biases, egocentrism, and limits of one’s own knowledge.</li>
        <li><strong>Courageous &amp; disciplined:</strong> Follows evidence wherever it leads, even when uncomfortable.</li>
      </ul>`,
      uncritical: `<ul>
        <li><strong>Pretends to know more:</strong> Relies on gut instinct or unexamined authority rather than reasons.</li>
        <li><strong>Closed &amp; defensive:</strong> Treats disagreement as a personal attack; ignores counter-evidence.</li>
        <li><strong>Swayed by rhetoric:</strong> Falls for emotive language, slogans, and group pressure.</li>
        <li><strong>Inconsistent:</strong> Holds double standards depending on whether a view flatters one’s own group.</li>
      </ul>`,
      barriers: `<ul>
        <li><strong>Egocentrism:</strong> Self-centred thinking — assuming one’s own needs or perspective are the standard of truth.</li>
        <li><strong>Sociocentrism:</strong> Group-centred bias (“my tribe, nation, or peer group is inherently right”).</li>
        <li><strong>Unwarranted assumptions:</strong> Taking unverified stereotypes or habits as self-evident facts.</li>
        <li><strong>Wishful thinking:</strong> Believing something simply because one wants it to be true.</li>
        <li><strong>Relativistic thinking:</strong> Mistaking truth for mere personal or cultural preference (“true for me”).</li>
      </ul>`
    };

    const FALLACIES = [
      { id: 1, cat: `relevance`, catLabel: `Relevance (1/8)`, name: `Appeal to Force (Ad Baculum)`, desc: `Threatens physical or psychological harm instead of offering logical reasons.`, ex: `“You should vote for my proposal — unless you want to lose your promotion next quarter.”` },
      { id: 2, cat: `relevance`, catLabel: `Relevance (2/8)`, name: `Appeal to Pity (Ad Misericordiam)`, desc: `Evokes sympathy or compassion to win acceptance of an unrelated conclusion.`, ex: `“Professor, you must pass me on this logic exam; my parents will be heartbroken if I fail.”` },
      { id: 3, cat: `relevance`, catLabel: `Relevance (3/8)`, name: `Appeal to the People (Ad Populum)`, desc: `Exploits crowd enthusiasm, vanity, or desire to belong (“bandwagon” or snob appeal) instead of evidence.`, ex: `“Ninety per cent of trendy citizens drink FizzyPop, so it must be the healthiest beverage.”` },
      { id: 4, cat: `relevance`, catLabel: `Relevance (4/8)`, name: `Against the Person (Ad Hominem)`, desc: `Attacks the arguer’s character, circumstances, or hypocrisy (<em>tu quoque</em>) rather than their argument.`, ex: `“Why listen to Dr Patel’s case for a healthy diet? She eats chocolate every afternoon!”` },
      { id: 5, cat: `relevance`, catLabel: `Relevance (5/8)`, name: `Straw Man`, desc: `Distorts or caricatures an opponent’s position into an absurd version that is easy to knock down.`, ex: `“You support modest library funding cuts, so clearly you want to ban all books and destroy education.”` },
      { id: 6, cat: `relevance`, catLabel: `Relevance (6/8)`, name: `Red Herring`, desc: `Diverts attention onto a flashy, unrelated side-issue to abandon the original point.`, ex: `“Why worry about factory emissions when modern textiles create thousands of colourful garments?”` },
      { id: 7, cat: `relevance`, catLabel: `Relevance (7/8)`, name: `Accident`, desc: `Applies a general rule rigidly to an atypical exception where the rule clearly does not fit.`, ex: `“Cutting someone with a knife is a crime; surgeons cut patients with scalpels; hence surgeons are criminals.”` },
      { id: 8, cat: `relevance`, catLabel: `Relevance (8/8)`, name: `Missing the Point (Ignoratio Elenchi)`, desc: `The premises support one conclusion, yet the arguer leaps to a completely different conclusion.`, ex: `“Street muggings have risen 15% this year; therefore, we must abolish all traffic lights.”` },

      { id: 9, cat: `weak`, catLabel: `Weak Induction (1/6)`, name: `Appeal to Unqualified Authority`, desc: `Cites an authority who lacks expertise in the relevant field, or is biased or unreliable.`, ex: `“This famous footballer says quantum gravity is impossible, so physics textbooks are wrong.”` },
      { id: 10, cat: `weak`, catLabel: `Weak Induction (2/6)`, name: `Appeal to Ignorance (Ad Ignorantiam)`, desc: `Claims something is true simply because no one has disproved it (or false because unproved).`, ex: `“Nobody has ever proved that ghosts do not exist; therefore, ghosts definitely exist.”` },
      { id: 11, cat: `weak`, catLabel: `Weak Induction (3/6)`, name: `Hasty Generalisation`, desc: `Draws a broad conclusion about an entire population from an unrepresentative or tiny sample.`, ex: `“Two tourists from that town were rude to me, so everyone living there must be unfriendly.”` },
      { id: 12, cat: `weak`, catLabel: `Weak Induction (4/6)`, name: `False Cause`, desc: `Mistakes mere coincidence or sequence in time (<em>post hoc</em>) for a genuine causal connection.`, ex: `“I carried my lucky pebble to the match and our team won; the pebble caused the victory.”` },
      { id: 13, cat: `weak`, catLabel: `Weak Induction (5/6)`, name: `Slippery Slope`, desc: `Asserts without evidence that one modest step will inevitably trigger a catastrophic chain reaction.`, ex: `“If we allow students to wear trainers on Fridays, soon classroom discipline will collapse completely.”` },
      { id: 14, cat: `weak`, catLabel: `Weak Induction (6/6)`, name: `Weak Analogy`, desc: `Compares two things that are not alike in the respects that actually matter to the conclusion.`, ex: `“A university is just like a toaster: both use electricity, so universities only need an on/off switch.”` },

      { id: 15, cat: `presumption`, catLabel: `Presumption (1/4)`, name: `Begging the Question (Petitio Principii)`, desc: `Assumes the very conclusion to be proved inside the premises, often in circular wording.`, ex: `“Murder is morally wrong because killing people unjustly is unethical.”` },
      { id: 16, cat: `presumption`, catLabel: `Presumption (2/4)`, name: `Complex Question`, desc: `Packs an unproved accusation into a single question so any direct answer traps the respondent.`, ex: `“Have you stopped cheating on your logic homework yet? Answer yes or no.”` },
      { id: 17, cat: `presumption`, catLabel: `Presumption (3/4)`, name: `False Dichotomy`, desc: `Presents two extreme options as the only possibilities when realistic middle alternatives exist.`, ex: `“Either you donate your entire salary to charity, or you are completely heartless.”` },
      { id: 18, cat: `presumption`, catLabel: `Presumption (4/4)`, name: `Suppressed Evidence`, desc: `Omits a vital piece of readily available evidence that would overturn the conclusion.`, ex: `“This used car runs quietly and has glossy paint — buy it!” (hiding that the gearbox is cracked).` },

      { id: 19, cat: `ambiguity`, catLabel: `Ambiguity (1/2)`, name: `Equivocation`, desc: `Quietly shifts the meaning of a single word or phrase mid-argument.`, ex: `“All factories are plants. All plants contain chlorophyll. Therefore, all factories contain chlorophyll.”` },
      { id: 20, cat: `ambiguity`, catLabel: `Ambiguity (2/2)`, name: `Amphiboly`, desc: `Exploits ambiguous sentence grammar or punctuation rather than a single word’s double meaning.`, ex: `“Last night I shot an elephant in my pyjamas. How he got into my pyjamas, I’ll never know.”` },

      { id: 21, cat: `analogy`, catLabel: `Grammatical Analogy (1/2)`, name: `Composition`, desc: `Wrongly transfers an attribute of the individual parts to the whole collection.`, ex: `“Every brick in this wall weighs less than 2 kg; therefore, the entire wall weighs less than 2 kg.”` },
      { id: 22, cat: `analogy`, catLabel: `Grammatical Analogy (2/2)`, name: `Division`, desc: `Wrongly transfers an attribute of the whole group or object down to each individual part.`, ex: `“The national orchestra is over a century old; therefore, every musician playing in it is over 100.”` }
    ];

    const QUIZ_ITEMS = [
      {
        q: `“Everything in the cosmos comes from water, and the earth floats on water like a log.” Which Milesian proposed this Arche?`,
        options: [`Anaximander`, `Thales`, `Anaximenes`, `Heraclitus`],
        correct: 1,
        feedback: `Thales of Miletus identified Water as the Arche, whereas Anaximander proposed the Unlimited, Anaximenes proposed Air, and Heraclitus proposed Fire.`
      },
      {
        q: `“Since I graduated from school, I haven’t seen my old classmate.” Does “since” make this an argument?`,
        options: [`Yes — "since" is always a premise indicator`, `No — here "since" marks time, not an inferential link`, `Yes — it is an inductive prediction`],
        correct: 1,
        feedback: `Indicator words depend on context. Here "since" is temporal (reporting when two events occurred), so there is no inferential claim.`
      },
      {
        q: `“All birds are mammals. A crocodile is a bird. Therefore, a crocodile is a mammal.” How should a logician classify this?`,
        options: [`Invalid and Unsound`, `Valid and Sound`, `Valid and Unsound`, `Strong and Cogent`],
        correct: 2,
        feedback: `If you assume the premises true, the conclusion follows with strict necessity (Valid). Because the premises are false in reality, it is Unsound.`
      },
      {
        q: `Which best captures the difference between Deduction and Induction?`,
        options: [
          `Deduction always goes general-to-particular; induction always goes particular-to-general`,
          `Deduction claims strict necessity; induction claims probability`,
          `Deduction uses true premises; induction uses false premises`
        ],
        correct: 1,
        feedback: `Directionality is a misconception! The genuine difference lies in the strength of the inferential claim: necessity vs. probability.`
      },
      {
        q: `“A linguistic expression has borderline cases where it is impossible to tell whether it applies.” This describes:`,
        options: [`Ambiguity`, `Vagueness`, `Emotive meaning`, `Equivocation`],
        correct: 1,
        feedback: `Vagueness involves fuzzy boundaries (e.g., "fresh" or "polluted"), whereas ambiguity involves two or more distinct discrete meanings.`
      },
      {
        q: `“Every member of the choir sings beautifully; therefore, the choir as a whole must sound harmonious.” Which fallacy is committed?`,
        options: [`Division`, `Composition`, `Red Herring`, `False Dichotomy`],
        correct: 1,
        feedback: `Composition transfers a property of the parts (singing well individually) illicitly to the collective whole (sounding harmonious together).`
      }
    ];

    /* =====================================================================
       STATE & HANDLERS (All event handlers use hoisted function declarations)
       ===================================================================== */
    let currentEvalClass = 'deductive';
    let currentEvalInf = true;
    let currentEvalTruth = true;
    let currentFallacyCat = 'all';
    const quizAnswered = {};

    function selectThinker(key, btnEl) {
      const data = THINKERS[key];
      if (!data) return;

      const btns = document.querySelectorAll('.timeline-node');
      btns.forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
      if (btnEl) btnEl.setAttribute('aria-pressed', 'true');

      const nameEl = document.getElementById('thinker-name');
      const archeEl = document.getElementById('thinker-arche');
      const sumEl = document.getElementById('thinker-summary');
      const detEl = document.getElementById('thinker-detail');
      const noteEl = document.getElementById('thinker-note');
      const svgEl = document.getElementById('thinker-svg');

      if (nameEl) nameEl.textContent = data.name;
      if (archeEl) archeEl.textContent = data.arche;
      if (sumEl) sumEl.textContent = data.summary;
      if (detEl) detEl.textContent = data.detail;
      if (noteEl) noteEl.textContent = data.note;
      if (svgEl) svgEl.innerHTML = data.svg;
    }

    function selectBranch(key, btnEl) {
      const data = BRANCHES[key];
      if (!data) return;

      const btns = document.querySelectorAll('.branch-tab-card');
      btns.forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
      if (btnEl) btnEl.setAttribute('aria-pressed', 'true');

      const panel = document.getElementById('branch-detail');
      if (!panel) return;
      panel.innerHTML =
        '<h4 style="font-size: 1.75rem; margin-bottom: var(--space-xs);">' + data.title + '</h4>' +
        '<p>' + data.lead + '</p>' +
        '<ul>' + data.points.map(function (pt) { return '<li>' + pt + '</li>'; }).join('') + '</ul>' +
        '<p style="margin-bottom: 0; background: var(--sticky-yellow); padding: var(--space-sm) var(--space-md); border-radius: var(--rounded); font-size: 0.94rem;"><strong>Notebook link:</strong> ' + data.note + '</p>';
    }

    function selectPassage(key, btnEl) {
      const data = PASSAGES[key];
      if (!data) return;

      const group = btnEl ? btnEl.parentElement : null;
      if (group) {
        group.querySelectorAll('.sketch-btn').forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
      }
      if (btnEl) btnEl.setAttribute('aria-pressed', 'true');

      const displayEl = document.getElementById('passage-display');
      const titleEl = document.getElementById('passage-verdict-title');
      const textEl = document.getElementById('passage-verdict-text');
      const boxEl = document.getElementById('passage-verdict-box');

      if (displayEl) displayEl.innerHTML = data.html;
      if (titleEl) titleEl.textContent = data.verdict;
      if (textEl) textEl.textContent = data.explanation;
      if (boxEl) {
        boxEl.className = 'sticky-note ' + data.style;
      }
    }

    const COND_ANSWERS = [
      `Necessary, not sufficient`,
      `Sufficient, not necessary`,
      `Both necessary & sufficient`,
      `Neither necessary nor sufficient`
    ];

    const TRUTH_ANSWERS = [
      `TRUE — Every invalid argument fails condition 1 for soundness.`,
      `FALSE — A valid argument with false premises is unsound (e.g., the crocodile-mammal example).`,
      `FALSE — A strong argument may still rest on false premises or ignore outweighing evidence.`,
      `TRUE — Valid form + all true premises guarantees a true conclusion.`
    ];

    function revealCond(btnEl, idx) {
      if (!btnEl || typeof COND_ANSWERS[idx] !== 'string') return;
      btnEl.textContent = COND_ANSWERS[idx];
      btnEl.classList.add('is-active');
      btnEl.setAttribute('aria-pressed', 'true');
    }

    function setEvalClass(cls) {
      currentEvalClass = cls;
      const dedBtn = document.getElementById('eval-class-ded');
      const indBtn = document.getElementById('eval-class-ind');
      if (dedBtn) dedBtn.setAttribute('aria-pressed', cls === 'deductive' ? 'true' : 'false');
      if (indBtn) indBtn.setAttribute('aria-pressed', cls === 'inductive' ? 'true' : 'false');
      renderEvaluator();
    }

    function setEvalInf(isGood) {
      currentEvalInf = isGood;
      const gBtn = document.getElementById('eval-inf-good');
      const bBtn = document.getElementById('eval-inf-bad');
      if (gBtn) gBtn.setAttribute('aria-pressed', isGood ? 'true' : 'false');
      if (bBtn) bBtn.setAttribute('aria-pressed', !isGood ? 'true' : 'false');
      renderEvaluator();
    }

    function setEvalTruth(isTrue) {
      currentEvalTruth = isTrue;
      const tBtn = document.getElementById('eval-truth-true');
      const fBtn = document.getElementById('eval-truth-false');
      if (tBtn) tBtn.setAttribute('aria-pressed', isTrue ? 'true' : 'false');
      if (fBtn) fBtn.setAttribute('aria-pressed', !isTrue ? 'true' : 'false');
      renderEvaluator();
    }

    function renderEvaluator() {
      const infKey = currentEvalInf ? 'true' : 'false';
      const truthKey = currentEvalTruth ? 'true' : 'false';
      const res = EVAL_DATA[currentEvalClass][infKey][truthKey];
      if (!res) return;

      const stampEl = document.getElementById('eval-stamp');
      const headEl = document.getElementById('eval-headline');
      const expEl = document.getElementById('eval-explanation');
      const exEl = document.getElementById('eval-example');

      if (stampEl) {
        stampEl.textContent = res.stamp;
        stampEl.className = 'verdict-stamp ' + res.cls;
      }
      if (headEl) headEl.textContent = res.title;
      if (expEl) expEl.textContent = res.desc;
      if (exEl) exEl.textContent = res.example;
    }

    function flipTruth(btnEl, idx) {
      if (!btnEl || typeof TRUTH_ANSWERS[idx] !== 'string') return;
      const span = btnEl.querySelector('.truth-flip-btn__answer');
      if (!span) return;
      span.textContent = TRUTH_ANSWERS[idx];
      btnEl.style.background = 'var(--sticky-blue)';
    }

    function selectLanguageMode(mode, btnEl) {
      const out = document.getElementById('language-lens-output');
      if (!out || !LANGUAGE_MODES[mode]) return;
      const group = btnEl ? btnEl.parentElement : null;
      if (group) {
        group.querySelectorAll('.sketch-btn').forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
      }
      if (btnEl) btnEl.setAttribute('aria-pressed', 'true');
      out.innerHTML = LANGUAGE_MODES[mode];
    }

    function selectLadder(idx, btnEl) {
      const item = LADDER_DATA[idx];
      if (!item) return;

      const group = btnEl ? btnEl.parentElement : null;
      if (group) {
        group.querySelectorAll('.ladder-btn').forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
      }
      if (btnEl) btnEl.setAttribute('aria-pressed', 'true');

      const intPct = document.getElementById('ladder-int-pct');
      const extPct = document.getElementById('ladder-ext-pct');
      const intBar = document.getElementById('ladder-int-bar');
      const extBar = document.getElementById('ladder-ext-bar');
      const intDesc = document.getElementById('ladder-int-desc');
      const extDesc = document.getElementById('ladder-ext-desc');

      if (intPct) intPct.textContent = item.intPct + '%';
      if (extPct) extPct.textContent = item.extPct + '%';
      if (intBar) intBar.style.width = item.intPct + '%';
      if (extBar) extBar.style.width = item.extPct + '%';
      if (intDesc) intDesc.textContent = item.intDesc;
      if (extDesc) extDesc.textContent = item.extDesc;
    }

    function selectTraits(mode, btnEl) {
      const out = document.getElementById('traits-output');
      if (!out || !TRAIT_MODES[mode]) return;
      const group = btnEl ? btnEl.parentElement : null;
      if (group) {
        group.querySelectorAll('.sketch-btn').forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
      }
      if (btnEl) btnEl.setAttribute('aria-pressed', 'true');
      out.innerHTML = TRAIT_MODES[mode];
    }

    function setFallacyCat(cat, btnEl) {
      currentFallacyCat = cat;
      const group = btnEl ? btnEl.parentElement : null;
      if (group) {
        group.querySelectorAll('.sketch-btn').forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
      }
      if (btnEl) btnEl.setAttribute('aria-pressed', 'true');
      filterFallacies();
    }

    function filterFallacies() {
      const searchEl = document.getElementById('fallacy-search');
      const gridEl = document.getElementById('fallacy-grid');
      const countEl = document.getElementById('fallacy-count');
      if (!gridEl) return;

      const q = searchEl ? searchEl.value.trim().toLowerCase() : '';
      const filtered = FALLACIES.filter(function (f) {
        const catMatch = currentFallacyCat === 'all' || f.cat === currentFallacyCat;
        const textMatch = !q ||
          f.name.toLowerCase().indexOf(q) !== -1 ||
          f.desc.toLowerCase().indexOf(q) !== -1 ||
          f.ex.toLowerCase().indexOf(q) !== -1;
        return catMatch && textMatch;
      });

      if (countEl) countEl.textContent = String(filtered.length);

      if (filtered.length === 0) {
        gridEl.innerHTML = '<div class="sketch-card--recessed"><p style="margin-bottom: 0;">No fallacies match your search. Clear the search box or switch back to <strong>All (22)</strong>.</p></div>';
        return;
      }

      gridEl.innerHTML = filtered.map(function (f) {
        return '<article class="fallacy-card">' +
          '<span class="fallacy-card__cat">' + f.catLabel + '</span>' +
          '<h4 class="fallacy-card__title">' + f.id + '. ' + f.name + '</h4>' +
          '<p style="font-size: 0.94rem; margin-bottom: var(--space-xs);">' + f.desc + '</p>' +
          '<div class="fallacy-card__example">' + f.ex + '</div>' +
          '</article>';
      }).join('');
    }

    function renderQuiz() {
      const grid = document.getElementById('quiz-grid');
      if (!grid) return;

      grid.innerHTML = QUIZ_ITEMS.map(function (item, idx) {
        const optsHtml = item.options.map(function (opt, optIdx) {
          return '<button type="button" class="quiz-option" id="q-' + idx + '-opt-' + optIdx + '" onclick="answerQuiz(' + idx + ',' + optIdx + ')">' + opt + '</button>';
        }).join('');
        return '<article class="sketch-card" style="padding: var(--space-md);">' +
          '<span class="label-tag" style="margin-bottom: var(--space-xs);">Problem ' + (idx + 1) + '</span>' +
          '<p style="font-weight: 600; margin-bottom: var(--space-sm);">' + item.q + '</p>' +
          '<div>' + optsHtml + '</div>' +
          '<div id="q-fb-' + idx + '" style="font-size: 0.9rem; margin-top: var(--space-xs); color: var(--on-surface-variant);"></div>' +
          '</article>';
      }).join('');
    }

    function answerQuiz(qIdx, optIdx) {
      const item = QUIZ_ITEMS[qIdx];
      if (!item) return;

      for (let i = 0; i < item.options.length; i++) {
        const btn = document.getElementById('q-' + qIdx + '-opt-' + i);
        if (!btn) continue;
        btn.classList.remove('is-correct', 'is-wrong');
        if (i === item.correct) {
          btn.classList.add('is-correct');
        } else if (i === optIdx) {
          btn.classList.add('is-wrong');
        }
      }

      quizAnswered[qIdx] = optIdx === item.correct;
      const fb = document.getElementById('q-fb-' + qIdx);
      if (fb) {
        fb.innerHTML = (optIdx === item.correct
          ? '<strong style="color: var(--positive);">Spot on!</strong> '
          : '<strong style="color: var(--error);">Not quite.</strong> ') + item.feedback;
      }
      updateQuizScore();
    }

    function updateQuizScore() {
      const tag = document.getElementById('quiz-score-tag');
      if (!tag) return;
      let score = 0;
      Object.keys(quizAnswered).forEach(function (k) {
        if (quizAnswered[k]) score++;
      });
      tag.textContent = 'Score: ' + score + ' / ' + QUIZ_ITEMS.length;
    }

    function resetQuiz(btn) {
      if (!btn) return;
      if (btn.dataset.armed !== 'true') {
        btn.dataset.armed = 'true';
        btn.textContent = 'Click again to clear';
        return;
      }
      btn.dataset.armed = 'false';
      btn.textContent = 'Reset Bench';
      Object.keys(quizAnswered).forEach(function (k) { delete quizAnswered[k]; });
      updateQuizScore();
      renderQuiz();
    }

    /* Initialise interactive widgets on load */
    document.addEventListener('DOMContentLoaded', function () {
      selectThinker('pythagoras', document.querySelector('.timeline-node'));
      selectBranch('metaphysics', document.querySelector('.branch-tab-card'));
      selectPassage('explicit', null);
      renderEvaluator();
      selectLanguageMode('cognitive', null);
      selectLadder(0, null);
      selectTraits('critical', null);
      filterFallacies();
      renderQuiz();
    });
  </script>
</body>
</html>
