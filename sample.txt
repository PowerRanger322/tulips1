<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Happy Birthday, Prashi — Bioluminescent Tulip Bouquet</title>
    <style>
        /* =====================================================================
           BASE & COSMIC NEBULA BACKDROP (Zero External Dependencies)
           ===================================================================== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: radial-gradient(circle at 50% 45%, #130d29 0%, #070513 52%, #020107 100%);
            color: #faf6fa;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        }

        /* Multi-layered Cosmic Nebula Glow Behind the Canvas (z-index: 0) */
        .backdrop-glow {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            background:
                radial-gradient(circle at 50% 44%, rgba(255, 85, 145, 0.24) 0%, rgba(135, 45, 165, 0.14) 30%, rgba(35, 18, 78, 0.08) 54%, rgba(0, 0, 0, 0) 76%),
                radial-gradient(ellipse at 24% 28%, rgba(255, 110, 175, 0.14) 0%, rgba(0, 0, 0, 0) 48%),
                radial-gradient(ellipse at 78% 66%, rgba(110, 75, 225, 0.16) 0%, rgba(0, 0, 0, 0) 52%),
                radial-gradient(ellipse at 50% 88%, rgba(45, 165, 120, 0.13) 0%, rgba(0, 0, 0, 0) 46%);
            transition: background 0.8s ease;
        }

        /* Fullscreen WebGL / Fallback Canvas (z-index: 1) */
        #glCanvas {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100vh;
            display: block;
            z-index: 1;
            cursor: grab;
        }
        #glCanvas:active {
            cursor: grabbing;
        }

        /* =====================================================================
           TOP-CENTER BIRTHDAY DEDICATION (z-index: 10)
           ===================================================================== */
        .dedication {
            position: fixed;
            top: 18px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10;
            text-align: center;
            pointer-events: none;
            width: max-content;
            max-width: 92vw;
            transition: opacity 0.45s ease, transform 0.45s ease;
        }

        .dedication h1 {
            font-family: Georgia, "Times New Roman", "Palatino Linotype", serif;
            font-weight: 400;
            font-size: clamp(1.45rem, 3.2vw, 2.3rem);
            letter-spacing: 0.05em;
            color: rgba(255, 248, 252, 0.98);
            text-shadow:
                0 0 20px rgba(255, 115, 175, 0.65),
                0 0 48px rgba(255, 70, 145, 0.35),
                0 2px 10px rgba(0, 0, 0, 0.7);
        }

        .dedication p {
            margin-top: 4px;
            font-size: clamp(0.65rem, 1.25vw, 0.76rem);
            letter-spacing: 0.22em;
            text-transform: uppercase;
            color: rgba(242, 224, 236, 0.72);
        }

        .hint-bar {
            position: fixed;
            top: 22px;
            right: 22px;
            z-index: 10;
            pointer-events: none;
            font-size: 10.5px;
            letter-spacing: 0.14em;
            text-transform: uppercase;
            color: rgba(230, 220, 242, 0.48);
            transition: opacity 0.45s ease;
        }

        @media (max-width: 720px) {
            .hint-bar {
                display: none;
            }
            .dedication {
                top: 14px;
            }
        }

        .ui-hidden .dedication,
        .ui-hidden .control-dock,
        .ui-hidden .hint-bar {
            opacity: 0;
            pointer-events: none;
        }
        .ui-hidden .dedication {
            transform: translate(-50%, -10px);
        }
        .ui-hidden .control-dock {
            transform: translate(-50%, 14px);
        }

        /* =====================================================================
           BOTTOM GLASSMORPHIC CONTROL PILL (z-index: 10)
           ===================================================================== */
        .control-dock {
            position: fixed;
            bottom: 16px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10;
            max-width: 96vw;
            pointer-events: none;
            transition: opacity 0.4s ease, transform 0.4s ease;
        }

        .glass-pill {
            pointer-events: auto;
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 7px 14px;
            border-radius: 999px;
            background: rgba(11, 9, 22, 0.74);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(255, 255, 255, 0.16);
            box-shadow: 0 12px 42px rgba(0, 0, 0, 0.75), inset 0 1px 0 rgba(255, 255, 255, 0.12);
            overflow-x: auto;
            scrollbar-width: none;
        }
        .glass-pill::-webkit-scrollbar {
            display: none;
        }

        .divider {
            width: 1px;
            height: 18px;
            background: rgba(255, 255, 255, 0.16);
            flex-shrink: 0;
        }

        .mode-group {
            display: flex;
            align-items: center;
            gap: 3px;
            flex-shrink: 0;
        }

        .pill-btn {
            pointer-events: auto;
            background: transparent;
            border: 1px solid transparent;
            color: rgba(240, 234, 248, 0.82);
            font-size: 12px;
            font-weight: 500;
            letter-spacing: 0.02em;
            padding: 6px 10px;
            border-radius: 999px;
            cursor: pointer;
            transition: all 0.22s ease;
            white-space: nowrap;
            display: inline-flex;
            align-items: center;
            gap: 5px;
        }

        .pill-btn:hover {
            color: #ffffff;
            background: rgba(255, 255, 255, 0.11);
        }

        .pill-btn.active {
            color: #ffffff;
            background: rgba(255, 255, 255, 0.19);
            border-color: rgba(255, 255, 255, 0.30);
            box-shadow: 0 0 16px rgba(255, 125, 185, 0.28);
        }

        .swatch-group {
            display: flex;
            align-items: center;
            gap: 7px;
            padding: 0 2px;
            flex-shrink: 0;
        }

        .swatch {
            pointer-events: auto;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            border: none;
            cursor: pointer;
            transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.22s ease;
            flex-shrink: 0;
        }
        .swatch:hover {
            transform: scale(1.18);
        }
        .swatch.active {
            transform: scale(1.22);
            box-shadow: 0 0 0 2px rgba(11, 9, 22, 0.95), 0 0 0 3.5px rgba(255, 255, 255, 0.95);
        }

        .swatch-rose    { background: linear-gradient(135deg, #e11d48, #ff5c93, #fde047); }
        .swatch-pastel  { background: linear-gradient(135deg, #f472b6, #fbcfe8, #fef08a); }
        .swatch-violet  { background: linear-gradient(135deg, #6d28d9, #d946ef, #67e8f9); }
        .swatch-sunset  { background: linear-gradient(135deg, #ea580c, #fb7185, #fde047); }

        .icon-btn {
            width: 30px;
            height: 30px;
            padding: 0;
            justify-content: center;
            font-size: 14px;
        }

        /* Floating Restore UI Button */
        .restore-ui-btn {
            position: fixed;
            bottom: 18px;
            right: 18px;
            z-index: 20;
            width: 38px;
            height: 38px;
            border-radius: 50%;
            border: 1px solid rgba(255, 255, 255, 0.22);
            background: rgba(11, 9, 22, 0.75);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            color: rgba(255, 255, 255, 0.9);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.35s ease, transform 0.25s ease;
        }
        .ui-hidden .restore-ui-btn {
            opacity: 1;
            pointer-events: auto;
        }
        .restore-ui-btn:hover {
            transform: scale(1.08);
            color: #ffffff;
            background: rgba(255, 255, 255, 0.2);
        }

        /* =====================================================================
           HEARTFELT BIRTHDAY LETTER MODAL FOR PRASHI (z-index: 30)
           ===================================================================== */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            z-index: 30;
            background: rgba(3, 2, 10, 0.74);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.35s ease;
        }
        .modal-backdrop.open {
            opacity: 1;
            pointer-events: auto;
        }

        .modal-card {
            position: relative;
            width: 100%;
            max-width: 420px;
            padding: 32px 28px 26px;
            border-radius: 22px;
            background: linear-gradient(155deg, rgba(28, 16, 40, 0.95), rgba(10, 8, 22, 0.97));
            border: 1px solid rgba(255, 200, 228, 0.28);
            box-shadow: 0 24px 68px rgba(0, 0, 0, 0.85), 0 0 44px rgba(255, 95, 165, 0.18);
            transform: translateY(16px) scale(0.96);
            transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
            user-select: text;
            -webkit-user-select: text;
        }
        .modal-backdrop.open .modal-card {
            transform: translateY(0) scale(1);
        }

        .modal-seal {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            background: linear-gradient(135deg, #f43f5e, #ec4899);
            border: 2px solid rgba(255, 218, 234, 0.7);
            box-shadow: 0 0 20px rgba(244, 63, 94, 0.45);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-bottom: 14px;
        }

        .modal-close {
            position: absolute;
            top: 14px;
            right: 14px;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            border: 1px solid rgba(255, 255, 255, 0.18);
            background: rgba(255, 255, 255, 0.08);
            color: rgba(255, 255, 255, 0.85);
            font-size: 13px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background 0.2s ease, color 0.2s ease;
        }
        .modal-close:hover {
            background: rgba(255, 255, 255, 0.22);
            color: #ffffff;
        }

        .modal-card h2 {
            font-family: Georgia, "Times New Roman", serif;
            font-weight: 400;
            font-size: 1.65rem;
            color: #ffeaf4;
            margin-bottom: 14px;
            text-shadow: 0 0 18px rgba(255, 115, 180, 0.48);
        }

        .modal-card p {
            font-size: 0.93rem;
            line-height: 1.72;
            color: rgba(246, 238, 250, 0.9);
            margin-bottom: 14px;
        }

        .modal-sign {
            font-family: Georgia, "Times New Roman", serif;
            font-style: italic;
            text-align: right;
            color: rgba(255, 208, 232, 0.98);
            margin-top: 18px;
            margin-bottom: 0 !important;
        }
    </style>
</head>
<body>

    <!-- Multi-Layered Cosmic Nebula Glow (z-index: 0) -->
    <div class="backdrop-glow" id="backdropGlow"></div>

    <!-- Fullscreen High-DPI WebGL Canvas (z-index: 1) -->
    <canvas id="glCanvas"></canvas>

    <!-- Top-Center Birthday Dedication (z-index: 10) -->
    <header class="dedication">
        <h1>Happy Birthday, Prashi</h1>
        <p>Tulips Bahot mehnge aate hai isliye abhi virtual se kaam chalate h hmlog</p>
    </header>

    <!-- Subtle Interaction Hint -->
    <div class="hint-bar">Drag to orbit &bull; Scroll to zoom</div>

    <!-- Compact Bottom Glassmorphic Control Pill (z-index: 10) -->
    <nav class="control-dock" aria-label="Bouquet controls">
        <div class="glass-pill">
            <!-- Bouquet Mode: Tulips (default), Lilies, Mix -->
            <div class="mode-group" role="group" aria-label="Bouquet mode">
                <button class="pill-btn active" data-mode="tulips">Tulips</button>
                <button class="pill-btn" data-mode="lilies">Lilies</button>
                <button class="pill-btn" data-mode="mix">Mix</button>
            </div>

            <div class="divider"></div>

            <!-- 4 Curated Color Palettes -->
            <div class="swatch-group" role="group" aria-label="Color palette">
                <button class="swatch swatch-rose active" data-palette="rose" title="Royal Rose"></button>
                <button class="swatch swatch-pastel" data-palette="pastel" title="Spring Pastel"></button>
                <button class="swatch swatch-violet" data-palette="violet" title="Twilight Violet"></button>
                <button class="swatch swatch-sunset" data-palette="sunset" title="Golden Sunset"></button>
            </div>

            <div class="divider"></div>

            <!-- Glow Toggle: Balanced / Radiant / Vivid -->
            <button class="pill-btn active" id="glowBtn" title="Cycle glow intensity (Balanced / Radiant / Vivid)">
                <span>&#10022;</span>
                <span id="glowLabel">Radiant</span>
            </button>

            <!-- Silk Aura Toggle -->
            <button class="pill-btn active" id="silkBtn" title="Toggle gossamer silk filaments & ribbons">
                <span>Silk</span>
            </button>

            <!-- Re-Bloom Animation -->
            <button class="pill-btn" id="rebloomBtn" title="Replay 3.5-second bloom animation">
                <span>&#10023;</span>
                <span>Re-Bloom</span>
            </button>

            <div class="divider"></div>

            <!-- Birthday Wish Modal -->
            <button class="pill-btn" id="wishBtn" title="Read Birthday Wish for Prashi">
                <span>&#128140;</span>
                <span>Wish</span>
            </button>

            <!-- Hide UI Eye Toggle -->
            <button class="pill-btn icon-btn" id="hideUiBtn" title="Hide UI for pure art view" aria-label="Hide UI">
                <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
                    <circle cx="12" cy="12" r="3"></circle>
                </svg>
            </button>
        </div>
    </nav>

    <!-- Floating Restore UI Button -->
    <button class="restore-ui-btn" id="showUiBtn" title="Show controls" aria-label="Show controls">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
            <circle cx="12" cy="12" r="3"></circle>
        </svg>
    </button>

    <!-- Heartfelt Birthday Letter Modal for Prashi -->
    <div class="modal-backdrop" id="wishModal" role="dialog" aria-modal="true" aria-labelledby="wishTitle">
        <div class="modal-card">
            <button class="modal-close" id="closeWishBtn" aria-label="Close">&#10005;</button>
            <div class="modal-seal">&#127799;</div>
            <h2 id="wishTitle">Hello Prashi,</h2>
            <p>
                Actually tu na bahot achhi hai, bahot hi jyada achhi bilkul best best.
            </p>
            <p>
                It's still 26 days to go! mera to man krta ki dharti ke saare phool tereko de du but itne paise nhi h, koi na jab honge tab de dunga.
            </p>
            <p class="modal-sign">Happiest Birthday, Prashi &#127799;&#10024;</p>
        </div>
    </div>

    <script>
        /**
         * =========================================================================
         * BIOLUMINESCENT TULIP & LILY BOUQUET FOR PRASHI — PURE WEBGL 1.0 ENGINE
         * - Strict GLSL ES 1.00 shaders & gl.drawArrays() only (zero index overflow)
         * - Guarded 3D math, mobile-friendly GPU buffers, automatic 2D Canvas fallback
         * =========================================================================
         */
        (function () {
            'use strict';

            const canvas = document.getElementById('glCanvas');
            const backdropGlow = document.getElementById('backdropGlow');

            // =====================================================================
            // 1. 4 CURATED COLOR PALETTES & 3 GLOW PRESETS
            // =====================================================================
            const PALETTES = {
                rose: {
                    name: 'Royal Rose',
                    bgGlow: 'radial-gradient(circle at 50% 44%, rgba(255, 85, 145, 0.24) 0%, rgba(135, 45, 165, 0.14) 30%, rgba(35, 18, 78, 0.08) 54%, rgba(0, 0, 0, 0) 76%), radial-gradient(ellipse at 24% 28%, rgba(255, 110, 175, 0.14) 0%, rgba(0, 0, 0, 0) 48%), radial-gradient(ellipse at 78% 66%, rgba(110, 75, 225, 0.16) 0%, rgba(0, 0, 0, 0) 52%), radial-gradient(ellipse at 50% 88%, rgba(45, 165, 120, 0.13) 0%, rgba(0, 0, 0, 0) 46%)',
                    tulips: [
                        { base: [0.48, 0.03, 0.16], mid: [0.98, 0.16, 0.42], tip: [1.00, 0.68, 0.80] },
                        { base: [0.58, 0.06, 0.24], mid: [1.00, 0.34, 0.60], tip: [1.00, 0.84, 0.90] },
                        { base: [0.62, 0.14, 0.05], mid: [1.00, 0.46, 0.26], tip: [1.00, 0.88, 0.44] },
                        { base: [0.42, 0.02, 0.18], mid: [0.90, 0.12, 0.48], tip: [1.00, 0.72, 0.86] }
                    ],
                    lilyThroat: [0.92, 1.00, 0.32],
                    lilyMid:    [0.98, 0.16, 0.44],
                    lilyTip:    [1.00, 0.76, 0.88],
                    rim:        [1.00, 0.94, 0.98],
                    anther:     [1.00, 0.84, 0.20],
                    stamenDark: [0.22, 0.06, 0.28],
                    stemBase:   [0.05, 0.28, 0.18],
                    stemTip:    [0.18, 0.68, 0.42],
                    leafBase:   [0.06, 0.34, 0.22],
                    leafTip:    [0.24, 0.78, 0.50],
                    silk:       [1.00, 0.86, 0.94],
                    nebulaA:    [0.95, 0.28, 0.56],
                    nebulaB:    [0.45, 0.24, 0.88],
                    firefly:    [1.00, 0.88, 0.55]
                },
                pastel: {
                    name: 'Spring Pastel',
                    bgGlow: 'radial-gradient(circle at 50% 44%, rgba(255, 165, 205, 0.22) 0%, rgba(145, 105, 205, 0.13) 32%, rgba(45, 32, 85, 0.08) 54%, rgba(0, 0, 0, 0) 76%), radial-gradient(ellipse at 24% 28%, rgba(255, 195, 220, 0.14) 0%, rgba(0, 0, 0, 0) 48%), radial-gradient(ellipse at 78% 66%, rgba(160, 125, 240, 0.14) 0%, rgba(0, 0, 0, 0) 52%), radial-gradient(ellipse at 50% 88%, rgba(80, 185, 140, 0.12) 0%, rgba(0, 0, 0, 0) 46%)',
                    tulips: [
                        { base: [0.58, 0.18, 0.36], mid: [1.00, 0.58, 0.76], tip: [1.00, 0.92, 0.96] },
                        { base: [0.64, 0.24, 0.16], mid: [1.00, 0.66, 0.52], tip: [1.00, 0.92, 0.84] },
                        { base: [0.58, 0.44, 0.24], mid: [0.98, 0.88, 0.68], tip: [1.00, 0.99, 0.94] },
                        { base: [0.36, 0.18, 0.58], mid: [0.78, 0.58, 1.00], tip: [0.95, 0.88, 1.00] }
                    ],
                    lilyThroat: [1.00, 0.92, 0.48],
                    lilyMid:    [1.00, 0.58, 0.76],
                    lilyTip:    [1.00, 0.95, 0.98],
                    rim:        [1.00, 0.98, 1.00],
                    anther:     [1.00, 0.84, 0.32],
                    stamenDark: [0.30, 0.14, 0.36],
                    stemBase:   [0.08, 0.34, 0.24],
                    stemTip:    [0.28, 0.76, 0.52],
                    leafBase:   [0.10, 0.40, 0.28],
                    leafTip:    [0.34, 0.84, 0.58],
                    silk:       [1.00, 0.92, 0.96],
                    nebulaA:    [0.98, 0.62, 0.82],
                    nebulaB:    [0.62, 0.48, 0.95],
                    firefly:    [1.00, 0.94, 0.72]
                },
                violet: {
                    name: 'Twilight Violet',
                    bgGlow: 'radial-gradient(circle at 50% 44%, rgba(165, 85, 255, 0.24) 0%, rgba(55, 145, 225, 0.14) 32%, rgba(22, 18, 72, 0.09) 54%, rgba(0, 0, 0, 0) 76%), radial-gradient(ellipse at 24% 28%, rgba(215, 75, 245, 0.14) 0%, rgba(0, 0, 0, 0) 48%), radial-gradient(ellipse at 78% 66%, rgba(55, 210, 245, 0.14) 0%, rgba(0, 0, 0, 0) 52%), radial-gradient(ellipse at 50% 88%, rgba(45, 175, 185, 0.12) 0%, rgba(0, 0, 0, 0) 46%)',
                    tulips: [
                        { base: [0.22, 0.05, 0.48], mid: [0.62, 0.28, 1.00], tip: [0.78, 0.92, 1.00] },
                        { base: [0.40, 0.04, 0.42], mid: [0.92, 0.28, 0.88], tip: [1.00, 0.82, 0.98] },
                        { base: [0.12, 0.16, 0.52], mid: [0.40, 0.54, 1.00], tip: [0.68, 0.98, 1.00] },
                        { base: [0.32, 0.08, 0.50], mid: [0.78, 0.40, 1.00], tip: [0.92, 0.94, 1.00] }
                    ],
                    lilyThroat: [0.56, 0.98, 1.00],
                    lilyMid:    [0.64, 0.28, 1.00],
                    lilyTip:    [0.88, 0.96, 1.00],
                    rim:        [0.82, 0.98, 1.00],
                    anther:     [1.00, 0.88, 0.36],
                    stamenDark: [0.14, 0.04, 0.28],
                    stemBase:   [0.05, 0.28, 0.32],
                    stemTip:    [0.16, 0.70, 0.72],
                    leafBase:   [0.06, 0.34, 0.38],
                    leafTip:    [0.20, 0.82, 0.84],
                    silk:       [0.82, 0.94, 1.00],
                    nebulaA:    [0.72, 0.32, 1.00],
                    nebulaB:    [0.24, 0.72, 0.98],
                    firefly:    [0.68, 0.96, 1.00]
                },
                sunset: {
                    name: 'Golden Sunset',
                    bgGlow: 'radial-gradient(circle at 50% 44%, rgba(255, 135, 65, 0.24) 0%, rgba(205, 55, 95, 0.14) 32%, rgba(55, 22, 48, 0.08) 54%, rgba(0, 0, 0, 0) 76%), radial-gradient(ellipse at 24% 28%, rgba(255, 195, 75, 0.14) 0%, rgba(0, 0, 0, 0) 48%), radial-gradient(ellipse at 78% 66%, rgba(235, 75, 110, 0.14) 0%, rgba(0, 0, 0, 0) 52%), radial-gradient(ellipse at 50% 88%, rgba(75, 165, 95, 0.12) 0%, rgba(0, 0, 0, 0) 46%)',
                    tulips: [
                        { base: [0.55, 0.08, 0.12], mid: [1.00, 0.34, 0.32], tip: [1.00, 0.80, 0.56] },
                        { base: [0.58, 0.16, 0.04], mid: [1.00, 0.52, 0.16], tip: [1.00, 0.90, 0.44] },
                        { base: [0.56, 0.30, 0.02], mid: [1.00, 0.76, 0.18], tip: [1.00, 0.98, 0.76] },
                        { base: [0.52, 0.06, 0.22], mid: [0.98, 0.30, 0.48], tip: [1.00, 0.76, 0.62] }
                    ],
                    lilyThroat: [1.00, 0.96, 0.36],
                    lilyMid:    [1.00, 0.38, 0.28],
                    lilyTip:    [1.00, 0.88, 0.58],
                    rim:        [1.00, 0.96, 0.84],
                    anther:     [1.00, 0.90, 0.24],
                    stamenDark: [0.28, 0.08, 0.10],
                    stemBase:   [0.08, 0.30, 0.14],
                    stemTip:    [0.24, 0.72, 0.36],
                    leafBase:   [0.10, 0.36, 0.18],
                    leafTip:    [0.32, 0.80, 0.42],
                    silk:       [1.00, 0.92, 0.78],
                    nebulaA:    [1.00, 0.52, 0.24],
                    nebulaB:    [0.92, 0.28, 0.46],
                    firefly:    [1.00, 0.90, 0.48]
                }
            };

            const GLOW_PRESETS = [
                { label: 'Balanced', lightBoost: 1.00, rimBoost: 0.90, contourAlpha: 0.42, silkMult: 0.80, dustBoost: 0.92 },
                { label: 'Radiant',  lightBoost: 1.18, rimBoost: 1.25, contourAlpha: 0.65, silkMult: 1.15, dustBoost: 1.18 },
                { label: 'Vivid',    lightBoost: 1.38, rimBoost: 1.60, contourAlpha: 0.90, silkMult: 1.55, dustBoost: 1.48 }
            ];

            // =====================================================================
            // 2. SHARED UI STATE & MODAL / EYE HANDLERS
            // =====================================================================
            let currentMode = 'tulips';
            let currentPalette = 'rose';
            let glowIndex = 1; // Radiant default
            let silkEnabled = true;

            const wishModal = document.getElementById('wishModal');
            document.getElementById('wishBtn').addEventListener('click', () => wishModal.classList.add('open'));
            document.getElementById('closeWishBtn').addEventListener('click', () => wishModal.classList.remove('open'));
            wishModal.addEventListener('click', (e) => {
                if (e.target === wishModal) wishModal.classList.remove('open');
            });
            document.getElementById('hideUiBtn').addEventListener('click', () => document.body.classList.add('ui-hidden'));
            document.getElementById('showUiBtn').addEventListener('click', () => document.body.classList.remove('ui-hidden'));

            // =====================================================================
            // 3. SAFE WEBGL 1.0 INITIALIZATION WITH AUTOMATIC 2D FALLBACK
            // =====================================================================
            try {
                initWebGLEngine();
            } catch (err) {
                console.error('WebGL initialization failed, switching to 2D Canvas fallback:', err);
                start2DFallback();
            }

            function initWebGLEngine() {
                const glOpts = {
                    alpha: true,
                    antialias: true,
                    premultipliedAlpha: false,
                    powerPreference: 'high-performance'
                };
                const gl = canvas.getContext('webgl', glOpts) || canvas.getContext('experimental-webgl', glOpts);
                if (!gl) {
                    throw new Error('WebGL context unavailable');
                }

                // =================================================================
                // 4. STRICT GLSL ES 1.00 SHADERS
                // =================================================================
                const MESH_VS = [
                    'precision highp float;',
                    'attribute vec3 aPos;',
                    'attribute vec3 aNormal;',
                    'attribute vec3 aColor;',
                    'attribute vec2 aUV;',
                    'attribute float aOrder;',
                    'attribute float aKind;',
                    'uniform mat4 uMVP;',
                    'uniform float uTime;',
                    'uniform float uGrowth;',
                    'uniform vec2 uMouse;',
                    'varying vec3 vWorldPos;',
                    'varying vec3 vNormal;',
                    'varying vec3 vColor;',
                    'varying vec2 vUV;',
                    'varying float vReveal;',
                    'varying float vKind;',
                    'void main() {',
                    '    float reveal = smoothstep(aOrder - 0.14, aOrder + 0.12, uGrowth);',
                    '    float h = max(0.0, aPos.y + 1.45);',
                    '    float swayX = sin(uTime * 1.1 + aPos.y * 1.25) * 0.024 * h;',
                    '    float swayZ = cos(uTime * 0.88 + aPos.x * 1.15) * 0.018 * h;',
                    '    vec3 pos = aPos;',
                    '    pos.x += swayX + uMouse.x * 0.025 * h;',
                    '    pos.z += swayZ + uMouse.y * 0.025 * h;',
                    '    pos = mix(vec3(pos.x * 0.16, pos.y - 0.16, pos.z * 0.16), pos, reveal);',
                    '    vWorldPos = pos;',
                    '    vNormal = aNormal;',
                    '    vColor = aColor;',
                    '    vUV = aUV;',
                    '    vReveal = reveal;',
                    '    vKind = aKind;',
                    '    gl_Position = uMVP * vec4(pos, 1.0);',
                    '}'
                ].join('\n');

                const MESH_FS = [
                    '#ifdef GL_FRAGMENT_PRECISION_HIGH',
                    'precision highp float;',
                    '#else',
                    'precision mediump float;',
                    '#endif',
                    'uniform vec3 uCamPos;',
                    'uniform vec3 uRimColor;',
                    'uniform float uLightBoost;',
                    'uniform float uRimBoost;',
                    'varying vec3 vWorldPos;',
                    'varying vec3 vNormal;',
                    'varying vec3 vColor;',
                    'varying vec2 vUV;',
                    'varying float vReveal;',
                    'varying float vKind;',
                    'float hash21(vec2 p) {',
                    '    p = fract(p * vec2(123.34, 456.21));',
                    '    p += dot(p, p + 45.32);',
                    '    return fract(p.x * p.y);',
                    '}',
                    'void main() {',
                    '    if (vReveal <= 0.01) discard;',
                    '    vec3 V = normalize(uCamPos - vWorldPos);',
                    '    vec3 N = normalize(vNormal);',
                    '    if (dot(N, V) < 0.0) N = -N;',
                    '    vec3 L1 = normalize(vec3(0.55, 0.85, 0.72));',
                    '    vec3 L2 = normalize(vec3(-0.65, 0.25, 0.55));',
                    '    float diff1 = max(0.0, (dot(N, L1) + 0.44) / 1.44);',
                    '    float diff2 = max(0.0, (dot(N, L2) + 0.35) / 1.35) * 0.45;',
                    '    vec3 H = normalize(L1 + V);',
                    '    float spec = pow(max(0.0, dot(N, H)), 24.0) * 0.25;',
                    '    float sss = pow(max(0.0, dot(V, -L1)), 2.2) * 0.28;',
                    '    float ndotv = clamp(dot(N, V), 0.0, 1.0);',
                    '    float fresnel = pow(1.0 - ndotv, 2.3);',
                    '    vec3 baseCol = vColor;',
                    '    if (vKind < 0.5) {',
                    '        float veinWave = sin(vUV.y * 22.0 + sin(vUV.x * 6.0) * 0.5);',
                    '        float veins = smoothstep(0.76, 0.98, veinWave) * (1.0 - abs(vUV.y) * 0.45) * sin(vUV.x * 3.14159);',
                    '        float midrib = exp(-vUV.y * vUV.y * 42.0) * (1.0 - vUV.x * 0.35);',
                    '        baseCol += mix(vColor, uRimColor, 0.65) * (veins * 0.14 + midrib * 0.16);',
                    '    } else if (vKind < 1.5) {',
                    '        float leafMid = exp(-vUV.y * vUV.y * 36.0) * sin(vUV.x * 3.14159);',
                    '        baseCol += vec3(0.20, 0.42, 0.28) * leafMid * 0.22;',
                    '    } else if (vKind < 2.5) {',
                    '        float veinWave = sin(vUV.y * 26.0 + sin(vUV.x * 5.0) * 0.4);',
                    '        float veins = smoothstep(0.78, 0.98, veinWave) * (1.0 - abs(vUV.y) * 0.35) * sin(vUV.x * 3.14159);',
                    '        float midrib = exp(-vUV.y * vUV.y * 55.0) * (1.0 - vUV.x * 0.22);',
                    '        baseCol += mix(vColor, uRimColor, 0.55) * (veins * 0.13 + midrib * 0.20);',
                    '        float speckleZone = smoothstep(0.14, 0.26, vUV.x) * (1.0 - smoothstep(0.56, 0.74, vUV.x)) * (1.0 - smoothstep(0.46, 0.72, abs(vUV.y)));',
                    '        if (speckleZone > 0.02) {',
                    '            vec2 gridUV = vec2(vUV.x * 19.0, vUV.y * 12.0);',
                    '            vec2 cell = floor(gridUV);',
                    '            vec2 f = fract(gridUV) - vec2(0.5, 0.5);',
                    '            float rndVal = hash21(cell);',
                    '            vec2 jitter = vec2(hash21(cell + vec2(17.3, 17.3)) - 0.5, hash21(cell + vec2(31.7, 31.7)) - 0.5) * 0.45;',
                    '            float distDot = length(f - jitter);',
                    '            float spot = (1.0 - smoothstep(0.08, 0.21, distDot)) * step(0.46, rndVal) * speckleZone;',
                    '            baseCol = mix(baseCol, vec3(0.14, 0.01, 0.05), spot * 0.86);',
                    '        }',
                    '    } else {',
                    '        spec *= 1.8;',
                    '    }',
                    '    vec3 lit = baseCol * (0.40 + diff1 * 0.72 + diff2 + sss) * uLightBoost;',
                    '    lit += uRimColor * spec * 0.65;',
                    '    float rimStrength = (vKind < 0.5 || (vKind > 1.5 && vKind < 2.5)) ? 0.88 : (vKind > 2.5 ? 0.95 : 0.42);',
                    '    lit += mix(baseCol, uRimColor, 0.72) * fresnel * rimStrength * uRimBoost;',
                    '    gl_FragColor = vec4(lit, clamp(vReveal * 1.15, 0.0, 1.0));',
                    '}'
                ].join('\n');

                const LINE_VS = [
                    'precision highp float;',
                    'attribute vec3 aPos;',
                    'attribute vec3 aColor;',
                    'attribute float aAlpha;',
                    'attribute float aOrder;',
                    'uniform mat4 uMVP;',
                    'uniform float uTime;',
                    'uniform float uGrowth;',
                    'uniform float uIntensity;',
                    'uniform vec2 uMouse;',
                    'varying vec3 vColor;',
                    'varying float vAlpha;',
                    'void main() {',
                    '    float reveal = smoothstep(aOrder - 0.12, aOrder + 0.10, uGrowth);',
                    '    float h = max(0.0, aPos.y + 1.45);',
                    '    float swayX = sin(uTime * 1.1 + aPos.y * 1.25) * 0.024 * h;',
                    '    float swayZ = cos(uTime * 0.88 + aPos.x * 1.15) * 0.018 * h;',
                    '    vec3 pos = aPos;',
                    '    pos.x += swayX + uMouse.x * 0.025 * h;',
                    '    pos.z += swayZ + uMouse.y * 0.025 * h;',
                    '    pos = mix(vec3(pos.x * 0.16, pos.y - 0.14, pos.z * 0.16), pos, reveal);',
                    '    gl_Position = uMVP * vec4(pos, 1.0);',
                    '    vColor = aColor;',
                    '    vAlpha = aAlpha * reveal * uIntensity;',
                    '}'
                ].join('\n');

                const LINE_FS = [
                    '#ifdef GL_FRAGMENT_PRECISION_HIGH',
                    'precision highp float;',
                    '#else',
                    'precision mediump float;',
                    '#endif',
                    'varying vec3 vColor;',
                    'varying float vAlpha;',
                    'void main() {',
                    '    if (vAlpha <= 0.004) discard;',
                    '    gl_FragColor = vec4(vColor, clamp(vAlpha, 0.0, 1.0));',
                    '}'
                ].join('\n');

                const POINT_VS = [
                    'precision highp float;',
                    'attribute vec3 aPos;',
                    'attribute vec3 aColor;',
                    'attribute float aSize;',
                    'attribute float aOrder;',
                    'attribute float aPhase;',
                    'attribute float aDrift;',
                    'uniform mat4 uMVP;',
                    'uniform float uTime;',
                    'uniform float uGrowth;',
                    'uniform float uPixelRatio;',
                    'uniform vec2 uMouse;',
                    'varying vec3 vColor;',
                    'varying float vAlpha;',
                    'varying float vSoft;',
                    'void main() {',
                    '    float reveal = smoothstep(aOrder - 0.12, aOrder + 0.08, uGrowth);',
                    '    vec3 pos = aPos;',
                    '    if (aDrift >= 0.0) {',
                    '        float h = max(0.0, aPos.y + 1.45);',
                    '        float swayX = sin(uTime * 1.1 + aPos.y * 1.25) * 0.024 * h;',
                    '        float swayZ = cos(uTime * 0.88 + aPos.x * 1.15) * 0.018 * h;',
                    '        pos.x += swayX + uMouse.x * 0.025 * h;',
                    '        pos.z += swayZ + uMouse.y * 0.025 * h;',
                    '        if (aDrift > 0.0) {',
                    '            pos.x += sin(uTime * 0.68 + aPhase) * 0.14 * aDrift;',
                    '            pos.y += cos(uTime * 0.54 + aPhase * 1.3) * 0.11 * aDrift + mod(uTime * 0.05 * aDrift + aPhase, 0.6) - 0.3;',
                    '            pos.z += sin(uTime * 0.60 + aPhase * 0.7) * 0.14 * aDrift;',
                    '        } else {',
                    '            pos = mix(vec3(pos.x * 0.18, pos.y - 0.14, pos.z * 0.18), pos, reveal);',
                    '        }',
                    '    } else {',
                    '        pos.x += sin(uTime * 0.22 + aPhase) * 0.07;',
                    '        pos.y += cos(uTime * 0.18 + aPhase * 1.1) * 0.07;',
                    '    }',
                    '    vec4 clipPos = uMVP * vec4(pos, 1.0);',
                    '    gl_Position = clipPos;',
                    '    float twinkle = 0.72 + 0.28 * sin(uTime * 2.6 + aPhase);',
                    '    float dist = max(1.0, clipPos.w);',
                    '    float maxPt = (aDrift < -1.5) ? 92.0 * uPixelRatio : 16.0 * uPixelRatio;',
                    '    gl_PointSize = clamp(aSize * uPixelRatio * (3.1 / dist) * twinkle, 1.3 * uPixelRatio, maxPt) * reveal;',
                    '    vColor = aColor;',
                    '    vAlpha = reveal * twinkle;',
                    '    vSoft = (aDrift < -1.5) ? 1.0 : 0.0;',
                    '}'
                ].join('\n');

                const POINT_FS = [
                    '#ifdef GL_FRAGMENT_PRECISION_HIGH',
                    'precision highp float;',
                    '#else',
                    'precision mediump float;',
                    '#endif',
                    'uniform float uDustBoost;',
                    'varying vec3 vColor;',
                    'varying float vAlpha;',
                    'varying float vSoft;',
                    'void main() {',
                    '    if (vAlpha <= 0.01) discard;',
                    '    vec2 uv = gl_PointCoord - vec2(0.5, 0.5);',
                    '    float d = length(uv);',
                    '    if (d > 0.5) discard;',
                    '    if (vSoft > 0.5) {',
                    '        float cloud = pow(smoothstep(0.50, 0.0, d), 2.2);',
                    '        gl_FragColor = vec4(vColor * uDustBoost, cloud * 0.08 * vAlpha);',
                    '    } else {',
                    '        float core = smoothstep(0.28, 0.02, d);',
                    '        float halo = smoothstep(0.50, 0.08, d);',
                    '        vec3 col = mix(vColor, vec3(1.0, 1.0, 1.0), core * 0.55) * uDustBoost;',
                    '        float alpha = (core * 0.72 + halo * 0.35) * vAlpha;',
                    '        gl_FragColor = vec4(col, alpha);',
                    '    }',
                    '}'
                ].join('\n');

                function compileShader(type, source) {
                    const s = gl.createShader(type);
                    gl.shaderSource(s, source);
                    gl.compileShader(s);
                    if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) {
                        const log = gl.getShaderInfoLog(s);
                        gl.deleteShader(s);
                        throw new Error('Shader compile failed: ' + log);
                    }
                    return s;
                }

                function createProgram(vsSrc, fsSrc) {
                    const vs = compileShader(gl.VERTEX_SHADER, vsSrc);
                    const fs = compileShader(gl.FRAGMENT_SHADER, fsSrc);
                    const p = gl.createProgram();
                    gl.attachShader(p, vs);
                    gl.attachShader(p, fs);
                    gl.linkProgram(p);
                    if (!gl.getProgramParameter(p, gl.LINK_STATUS)) {
                        const log = gl.getProgramInfoLog(p);
                        throw new Error('Program link failed: ' + log);
                    }
                    return p;
                }

                const meshProg  = createProgram(MESH_VS, MESH_FS);
                const lineProg  = createProgram(LINE_VS, LINE_FS);
                const pointProg = createProgram(POINT_VS, POINT_FS);

                const mLoc = {
                    aPos: gl.getAttribLocation(meshProg, 'aPos'),
                    aNormal: gl.getAttribLocation(meshProg, 'aNormal'),
                    aColor: gl.getAttribLocation(meshProg, 'aColor'),
                    aUV: gl.getAttribLocation(meshProg, 'aUV'),
                    aOrder: gl.getAttribLocation(meshProg, 'aOrder'),
                    aKind: gl.getAttribLocation(meshProg, 'aKind'),
                    uMVP: gl.getUniformLocation(meshProg, 'uMVP'),
                    uTime: gl.getUniformLocation(meshProg, 'uTime'),
                    uGrowth: gl.getUniformLocation(meshProg, 'uGrowth'),
                    uMouse: gl.getUniformLocation(meshProg, 'uMouse'),
                    uCamPos: gl.getUniformLocation(meshProg, 'uCamPos'),
                    uRimColor: gl.getUniformLocation(meshProg, 'uRimColor'),
                    uLightBoost: gl.getUniformLocation(meshProg, 'uLightBoost'),
                    uRimBoost: gl.getUniformLocation(meshProg, 'uRimBoost')
                };

                const lLoc = {
                    aPos: gl.getAttribLocation(lineProg, 'aPos'),
                    aColor: gl.getAttribLocation(lineProg, 'aColor'),
                    aAlpha: gl.getAttribLocation(lineProg, 'aAlpha'),
                    aOrder: gl.getAttribLocation(lineProg, 'aOrder'),
                    uMVP: gl.getUniformLocation(lineProg, 'uMVP'),
                    uTime: gl.getUniformLocation(lineProg, 'uTime'),
                    uGrowth: gl.getUniformLocation(lineProg, 'uGrowth'),
                    uIntensity: gl.getUniformLocation(lineProg, 'uIntensity'),
                    uMouse: gl.getUniformLocation(lineProg, 'uMouse')
                };

                const pLoc = {
                    aPos: gl.getAttribLocation(pointProg, 'aPos'),
                    aColor: gl.getAttribLocation(pointProg, 'aColor'),
                    aSize: gl.getAttribLocation(pointProg, 'aSize'),
                    aOrder: gl.getAttribLocation(pointProg, 'aOrder'),
                    aPhase: gl.getAttribLocation(pointProg, 'aPhase'),
                    aDrift: gl.getAttribLocation(pointProg, 'aDrift'),
                    uMVP: gl.getUniformLocation(pointProg, 'uMVP'),
                    uTime: gl.getUniformLocation(pointProg, 'uTime'),
                    uGrowth: gl.getUniformLocation(pointProg, 'uGrowth'),
                    uPixelRatio: gl.getUniformLocation(pointProg, 'uPixelRatio'),
                    uDustBoost: gl.getUniformLocation(pointProg, 'uDustBoost'),
                    uMouse: gl.getUniformLocation(pointProg, 'uMouse')
                };

                // =================================================================
                // 5. GUARDED 3D MATH UTILITIES (NaN & Zero-Vector Safe)
                // =================================================================
                let seed = 882026;
                function rand() {
                    seed = (seed * 1664525 + 1013904223) >>> 0;
                    return seed / 4294967296;
                }
                function rnd(min, max) { return min + rand() * (max - min); }
                function lerp(a, b, t) { return a + (b - a) * t; }
                function safePow(x, y) { return Math.pow(Math.max(0, x), y); }
                function mixColor(c1, c2, t) {
                    const k = Math.max(0, Math.min(1, t));
                    return [lerp(c1[0], c2[0], k), lerp(c1[1], c2[1], k), lerp(c1[2], c2[2], k)];
                }
                function normalize(v) {
                    const l = Math.hypot(v[0], v[1], v[2]);
                    if (!isFinite(l) || l < 1e-6) return [0, 1, 0];
                    return [v[0] / l, v[1] / l, v[2] / l];
                }
                function cross(a, b) {
                    return [
                        a[1] * b[2] - a[2] * b[1],
                        a[2] * b[0] - a[0] * b[2],
                        a[0] * b[1] - a[1] * b[0]
                    ];
                }
                function sub(a, b) { return [a[0] - b[0], a[1] - b[1], a[2] - b[2]]; }

                function makeBasis(dir) {
                    const fwd = normalize(dir);
                    const refUp = Math.abs(fwd[1]) > 0.92 ? [1, 0, 0] : [0, 1, 0];
                    const right = normalize(cross(refUp, fwd));
                    const up = normalize(cross(fwd, right));
                    return { right, up, fwd };
                }

                function toWorld(origin, basis, lx, ly, lz) {
                    return [
                        origin[0] + basis.right[0] * lx + basis.up[0] * ly + basis.fwd[0] * lz,
                        origin[1] + basis.right[1] * lx + basis.up[1] * ly + basis.fwd[1] * lz,
                        origin[2] + basis.right[2] * lx + basis.up[2] * ly + basis.fwd[2] * lz
                    ];
                }

                function perspectiveMat(fovRad, aspect, near, far) {
                    const safeAspect = Math.max(0.1, isFinite(aspect) ? aspect : 1.0);
                    const f = 1.0 / Math.tan(fovRad * 0.5);
                    const nf = 1.0 / (near - far);
                    return new Float32Array([
                        f / safeAspect, 0, 0, 0,
                        0, f, 0, 0,
                        0, 0, (far + near) * nf, -1,
                        0, 0, (2 * far * near) * nf, 0
                    ]);
                }

                function lookAtMat(eye, target, up) {
                    const z = normalize([eye[0] - target[0], eye[1] - target[1], eye[2] - target[2]]);
                    const x = normalize(cross(up, z));
                    const y = cross(z, x);
                    return new Float32Array([
                        x[0], y[0], z[0], 0,
                        x[1], y[1], z[1], 0,
                        x[2], y[2], z[2], 0,
                        -(x[0] * eye[0] + x[1] * eye[1] + x[2] * eye[2]),
                        -(y[0] * eye[0] + y[1] * eye[1] + y[2] * eye[2]),
                        -(z[0] * eye[0] + z[1] * eye[1] + z[2] * eye[2]),
                        1
                    ]);
                }

                function mulMat4(a, b) {
                    const out = new Float32Array(16);
                    for (let c = 0; c < 4; c++) {
                        for (let r = 0; r < 4; r++) {
                            out[c * 4 + r] =
                                a[0 * 4 + r] * b[c * 4 + 0] +
                                a[1 * 4 + r] * b[c * 4 + 1] +
                                a[2 * 4 + r] * b[c * 4 + 2] +
                                a[3 * 4 + r] * b[c * 4 + 3];
                        }
                    }
                    return out;
                }

                // =================================================================
                // 6. PROCEDURAL 3D BOTANICAL BUILDER
                // =================================================================
                const meshBuffer    = gl.createBuffer();
                const contourBuffer = gl.createBuffer();
                const silkBuffer    = gl.createBuffer();
                const dustBuffer    = gl.createBuffer();

                let meshVertexCount    = 0;
                let contourVertexCount = 0;
                let silkVertexCount    = 0;
                let dustCount          = 0;

                function buildBouquet(mode, paletteKey) {
                    seed = 882026;
                    const pal = PALETTES[paletteKey];

                    const mesh = [];      // 13 floats/vert
                    const contours = [];  // 8 floats/vert
                    const silk = [];      // 8 floats/vert
                    const dust = [];      // 10 floats/vert
                    const webSamples = [];

                    function pushVert(p, n, c, u, v, o, kind) {
                        mesh.push(p[0], p[1], p[2], n[0], n[1], n[2], c[0], c[1], c[2], u, v, o, kind);
                    }

                    function addContour(p1, p2, col, alpha, order) {
                        contours.push(
                            p1[0], p1[1], p1[2], col[0], col[1], col[2], alpha, order,
                            p2[0], p2[1], p2[2], col[0], col[1], col[2], alpha, order
                        );
                    }

                    function addSilk(p1, p2, col, alpha, order) {
                        silk.push(
                            p1[0], p1[1], p1[2], col[0], col[1], col[2], alpha, order,
                            p2[0], p2[1], p2[2], col[0], col[1], col[2], alpha, order
                        );
                    }

                    function addDust(p, col, size, order, phase, drift) {
                        dust.push(p[0], p[1], p[2], col[0], col[1], col[2], size, order, phase, drift);
                    }

                    // Emit smooth parametric surface + optional luminous edge contour
                    function emitSmoothSurface(uSteps, vSteps, kind, traceContour, evalFn) {
                        const grid = [];
                        for (let iu = 0; iu <= uSteps; iu++) {
                            const row = [];
                            const u = iu / uSteps;
                            for (let iv = 0; iv <= vSteps; iv++) {
                                const v = (iv / vSteps) * 2 - 1;
                                const pt = evalFn(u, v);
                                pt.u = u;
                                pt.v = v;
                                pt.n = [0, 1, 0];
                                row.push(pt);
                            }
                            grid.push(row);
                        }

                        for (let iu = 0; iu <= uSteps; iu++) {
                            for (let iv = 0; iv <= vSteps; iv++) {
                                const pU0 = grid[Math.max(0, iu - 1)][iv].p;
                                const pU1 = grid[Math.min(uSteps, iu + 1)][iv].p;
                                const pV0 = grid[iu][Math.max(0, iv - 1)].p;
                                const pV1 = grid[iu][Math.min(vSteps, iv + 1)].p;
                                grid[iu][iv].n = normalize(cross(sub(pU1, pU0), sub(pV1, pV0)));
                            }
                        }

                        for (let iu = 0; iu < uSteps; iu++) {
                            for (let iv = 0; iv < vSteps; iv++) {
                                const a = grid[iu][iv];
                                const b = grid[iu + 1][iv];
                                const c = grid[iu + 1][iv + 1];
                                const d = grid[iu][iv + 1];

                                pushVert(a.p, a.n, a.c, a.u, a.v, a.o, kind);
                                pushVert(b.p, b.n, b.c, b.u, b.v, b.o, kind);
                                pushVert(c.p, c.n, c.c, c.u, c.v, c.o, kind);

                                pushVert(a.p, a.n, a.c, a.u, a.v, a.o, kind);
                                pushVert(c.p, c.n, c.c, c.u, c.v, c.o, kind);
                                pushVert(d.p, d.n, d.c, d.u, d.v, d.o, kind);
                            }
                        }

                        if (traceContour) {
                            for (let iu = 0; iu < uSteps; iu++) {
                                const l0 = grid[iu][0], l1 = grid[iu + 1][0];
                                const r0 = grid[iu][vSteps], r1 = grid[iu + 1][vSteps];
                                const alpha = 0.45 + 0.55 * (iu / uSteps);
                                addContour(l0.p, l1.p, pal.rim, alpha, l1.o);
                                addContour(r0.p, r1.p, pal.rim, alpha, r1.o);
                            }
                            for (let iv = 0; iv < vSteps; iv++) {
                                const t0 = grid[uSteps][iv], t1 = grid[uSteps][iv + 1];
                                addContour(t0.p, t1.p, pal.rim, 0.95, t1.o);
                            }
                            if (kind > 1.5 && kind < 2.5) {
                                const midV = Math.floor(vSteps * 0.5);
                                for (let iu = 1; iu < uSteps; iu++) {
                                    const m0 = grid[iu][midV], m1 = grid[iu + 1][midV];
                                    addContour(m0.p, m1.p, mixColor(pal.lilyThroat, pal.rim, iu / uSteps), 0.55, m1.o);
                                }
                            }
                        }
                    }

                    // Reusable smooth 3D curved tube (for stems, filaments, pistil style, anthers)
                    function addCurvedTube(p0, p1, p2, r0, r1, col0, col1, segs, sides, orderStart, orderSpan, kind, swellMid) {
                        const rings = [];
                        for (let i = 0; i <= segs; i++) {
                            const t = i / segs;
                            const it = 1 - t;
                            const c = [
                                it * it * p0[0] + 2 * it * t * p1[0] + t * t * p2[0],
                                it * it * p0[1] + 2 * it * t * p1[1] + t * t * p2[1],
                                it * it * p0[2] + 2 * it * t * p1[2] + t * t * p2[2]
                            ];
                            const tang = normalize([
                                2 * it * (p1[0] - p0[0]) + 2 * t * (p2[0] - p1[0]),
                                2 * it * (p1[1] - p0[1]) + 2 * t * (p2[1] - p1[1]),
                                2 * it * (p1[2] - p0[2]) + 2 * t * (p2[2] - p1[2])
                            ]);
                            const b = makeBasis(tang);
                            let r = lerp(r0, r1, t);
                            if (swellMid) r *= (0.35 + 0.65 * Math.sin(t * Math.PI));
                            const col = mixColor(col0, col1, t);
                            const ring = [];
                            for (let s = 0; s <= sides; s++) {
                                const ang = (s / sides) * Math.PI * 2;
                                const n = normalize([
                                    b.right[0] * Math.cos(ang) + b.up[0] * Math.sin(ang),
                                    b.right[1] * Math.cos(ang) + b.up[1] * Math.sin(ang),
                                    b.right[2] * Math.cos(ang) + b.up[2] * Math.sin(ang)
                                ]);
                                ring.push({
                                    p: [c[0] + n[0] * r, c[1] + n[1] * r, c[2] + n[2] * r],
                                    n, c: col, u: t, v: 0, o: orderStart + t * orderSpan
                                });
                            }
                            rings.push(ring);
                        }
                        for (let i = 0; i < segs; i++) {
                            for (let s = 0; s < sides; s++) {
                                const a = rings[i][s], b = rings[i + 1][s], c = rings[i + 1][s + 1], d = rings[i][s + 1];
                                pushVert(a.p, a.n, a.c, a.u, a.v, a.o, kind);
                                pushVert(b.p, b.n, b.c, b.u, b.v, b.o, kind);
                                pushVert(c.p, c.n, c.c, c.u, c.v, c.o, kind);
                                pushVert(a.p, a.n, a.c, a.u, a.v, a.o, kind);
                                pushVert(c.p, c.n, c.c, c.u, c.v, c.o, kind);
                                pushVert(d.p, d.n, d.c, d.u, d.v, d.o, kind);
                            }
                        }
                    }

                    // Curved 3D Botanical Stem
                    function addStem(start, end, bend, radius, orderEnd) {
                        const mid = [
                            (start[0] + end[0]) * 0.5 + bend[0],
                            (start[1] + end[1]) * 0.5 + bend[1],
                            (start[2] + end[2]) * 0.5 + bend[2]
                        ];
                        addCurvedTube(start, mid, end, radius * 1.15, radius * 0.78, pal.stemBase, pal.stemTip, 12, 6, 0.0, orderEnd, 1.0, false);

                        for (let i = 0; i < 45; i++) {
                            const t = rand();
                            const it = 1 - t;
                            const px = it * it * start[0] + 2 * it * t * mid[0] + t * t * end[0] + rnd(-0.015, 0.015);
                            const py = it * it * start[1] + 2 * it * t * mid[1] + t * t * end[1] + rnd(-0.015, 0.015);
                            const pz = it * it * start[2] + 2 * it * t * mid[2] + t * t * end[2] + rnd(-0.015, 0.015);
                            addDust([px, py, pz], pal.stemTip, rnd(1.8, 3.0), t * orderEnd, rnd(0, 6.28), 0.0);
                        }
                    }

                    // Broad, Cupped Lance-Shaped Leaf
                    function addTulipLeaf(origin, dir, len, maxW, arch, orderStart) {
                        const basis = makeBasis(dir);
                        const evalLeaf = (u, v) => {
                            const wEnv = Math.sin(safePow(u, 0.68) * Math.PI);
                            const lx = v * wEnv * maxW;
                            const lz = u * len;
                            const ly = -safePow(u, 1.85) * arch * len + (1 - v * v) * 0.045 * wEnv;
                            const p = toWorld(origin, basis, lx, ly, lz);
                            const col = mixColor(pal.leafBase, pal.leafTip, u * 0.85 + Math.abs(v) * 0.15);
                            return { p, c: col, o: orderStart + u * 0.25 };
                        };
                        emitSmoothSurface(12, 6, 1.0, false, evalLeaf);
                    }

                    // Slender Pointed Lily Leaves Spiraling up the Stem
                    function addLilyStemLeaves(start, end, bend, count, orderStart) {
                        const mid = [
                            (start[0] + end[0]) * 0.5 + bend[0],
                            (start[1] + end[1]) * 0.5 + bend[1],
                            (start[2] + end[2]) * 0.5 + bend[2]
                        ];
                        for (let k = 0; k < count; k++) {
                            const t = 0.16 + (k / Math.max(1, count)) * 0.64;
                            const it = 1 - t;
                            const pos = [
                                it * it * start[0] + 2 * it * t * mid[0] + t * t * end[0],
                                it * it * start[1] + 2 * it * t * mid[1] + t * t * end[1],
                                it * it * start[2] + 2 * it * t * mid[2] + t * t * end[2]
                            ];
                            const az = k * 2.39996 + rnd(-0.2, 0.2);
                            const leafDir = normalize([Math.cos(az) * 0.85, 0.52, Math.sin(az) * 0.85]);
                            const len = rnd(0.46, 0.68) * (1.05 - t * 0.28);
                            const w = rnd(0.065, 0.095);
                            addTulipLeaf(pos, leafDir, len, w, 0.12, orderStart * t + 0.04);
                        }
                    }

                    // Sculptural 3D Tulip (6 overlapping cupped petals in 2 whorls + golden stamens)
                    function addTulip(origin, dir, scale, tulipCol, openness, orderStart) {
                        const basis = makeBasis(dir);

                        for (let pIdx = 0; pIdx < 6; pIdx++) {
                            const isInner = pIdx < 3;
                            const whorlIdx = pIdx % 3;
                            const pAngle = (whorlIdx * Math.PI * 2) / 3 + (isInner ? 0.0 : Math.PI / 3);

                            const petalH = (isInner ? 0.80 : 0.77) * scale;
                            const baseCupR = (isInner ? 0.28 : 0.335) * scale;
                            const flare = (isInner ? 0.06 : 0.14) * openness * scale;

                            const evalTulipPetal = (u, v) => {
                                const belly = Math.sin(safePow(u, 0.58) * Math.PI * 0.88);
                                const tipPinch = 1.0 - safePow(u, 3.2) * (0.34 - openness * 0.22);
                                const r = (0.045 * scale + belly * baseCupR * tipPinch) + safePow(u, 2.2) * flare;

                                const widthProfile = Math.sin(safePow(u, 0.52) * Math.PI * 0.94);
                                const angSpan = (isInner ? 0.82 : 0.86) * widthProfile;
                                const theta = pAngle + v * angSpan;

                                const spoonBulge = (1.0 - v * v) * 0.032 * widthProfile * scale;
                                const finalR = r + spoonBulge;
                                const lz = u * petalH;

                                const p = toWorld(origin, basis, Math.cos(theta) * finalR, Math.sin(theta) * finalR, lz);

                                let col = u < 0.48
                                    ? mixColor(tulipCol.base, tulipCol.mid, u / 0.48)
                                    : mixColor(tulipCol.mid, tulipCol.tip, (u - 0.48) / 0.52);

                                const edge = Math.abs(v);
                                if (edge > 0.82 || u > 0.88) {
                                    const rimMix = Math.max((edge - 0.82) / 0.18, (u - 0.88) / 0.12);
                                    col = mixColor(col, pal.rim, Math.min(1, rimMix * 0.65));
                                }
                                return { p, c: col, o: orderStart + u * 0.36, finalR, theta, lz };
                            };

                            emitSmoothSurface(14, 7, 0.0, true, evalTulipPetal);

                            // Botanical shimmer stardust (~295 per petal -> ~16,000 across 9 tulips)
                            for (let i = 0; i < 295; i++) {
                                const u = safePow(rand(), 0.72);
                                let v = rnd(-1, 1);
                                if (rand() < 0.58) v = Math.sign(v || 1) * rnd(0.86, 1.0);
                                const pt = evalTulipPetal(u, v);
                                const dCol = (Math.abs(v) > 0.86 || u > 0.86) ? pal.rim : tulipCol.tip;
                                addDust(pt.p, dCol, rnd(2.0, 4.0), pt.o, rnd(0, 6.28), 0.0);

                                if (u > 0.42 && rand() < 0.10) {
                                    webSamples.push({ p: pt.p, y: pt.p[1], order: pt.o });
                                }

                                if ((Math.abs(v) > 0.88 || u > 0.90) && rand() < 0.22) {
                                    const hair = rnd(0.05, 0.15) * scale;
                                    const outP = toWorld(origin, basis,
                                        Math.cos(pt.theta) * (pt.finalR + hair),
                                        Math.sin(pt.theta) * (pt.finalR + hair),
                                        pt.lz + rnd(-0.02, 0.06) * scale
                                    );
                                    addSilk(pt.p, outP, pal.silk, rnd(0.12, 0.26), pt.o);
                                }
                            }
                        }

                        // Inner golden-amber stamens + central pistil
                        for (let s = 0; s < 6; s++) {
                            const sAng = (s * Math.PI) / 3 + 0.2;
                            const sRad = 0.075 * scale;
                            const sH = 0.38 * scale;
                            const pBase = toWorld(origin, basis, Math.cos(sAng) * 0.02 * scale, Math.sin(sAng) * 0.02 * scale, 0.06 * scale);
                            const pTip  = toWorld(origin, basis, Math.cos(sAng) * sRad, Math.sin(sAng) * sRad, sH);
                            addContour(pBase, pTip, pal.stamenDark, 0.85, orderStart + 0.28);

                            for (let a = 0; a < 14; a++) {
                                const ap = [
                                    pTip[0] + rnd(-0.022, 0.022) * scale,
                                    pTip[1] + rnd(-0.022, 0.022) * scale,
                                    pTip[2] + rnd(-0.022, 0.022) * scale
                                ];
                                addDust(ap, pal.anther, rnd(3.0, 5.2), orderStart + 0.32, rnd(0, 6.28), 0.0);
                            }
                        }
                        const pisBase = toWorld(origin, basis, 0, 0, 0.06 * scale);
                        const pisTop  = toWorld(origin, basis, 0, 0, 0.42 * scale);
                        addContour(pisBase, pisTop, pal.anther, 0.9, orderStart + 0.30);
                    }

                    // Upgraded Sculptural 3D Stargazer / Oriental Lily
                    function addStargazerLily(origin, dir, scale, roll, orderStart) {
                        const basis = makeBasis(dir);
                        const cinnamonAnther = mixColor(pal.anther, [0.85, 0.34, 0.06], 0.35);

                        for (let pIdx = 0; pIdx < 6; pIdx++) {
                            const isInner = pIdx % 2 === 0;
                            const pAngle = roll + (pIdx * Math.PI) / 3;
                            const cosA = Math.cos(pAngle), sinA = Math.sin(pAngle);
                            const petalLen = (isInner ? 1.02 : 0.95) * scale;
                            const petalMaxW = (isInner ? 0.36 : 0.29) * scale;
                            const depthOffset = (isInner ? 0.025 : -0.025) * scale;

                            const evalLily = (u, v) => {
                                const widthEnv = Math.sin(safePow(u, 0.66) * Math.PI) * (0.28 + 0.72 * Math.sin(u * Math.PI * 0.92));
                                const halfW = widthEnv * petalMaxW;
                                const edge = Math.abs(v);

                                const trumpetR = 0.035 * scale + safePow(u, 0.82) * petalLen * 0.88;
                                const recurvePull = safePow(Math.max(0, u - 0.58) / 0.42, 2.0) * 0.14 * scale;
                                const localR = trumpetR - recurvePull;

                                const throatRise = Math.sin(Math.min(1, u * 1.45) * Math.PI * 0.5) * 0.38 * scale;
                                const tipCurlBack = -safePow(Math.max(0, u - 0.36) / 0.64, 2.15) * 0.54 * scale;

                                const midribKeel = -Math.exp(-v * v * 14.0) * 0.042 * scale * Math.sin(u * Math.PI);
                                const crossCup = (1.0 - v * v) * 0.048 * widthEnv * scale;
                                const ruffle = Math.sin(u * 19.0 + pIdx * 1.7) * 0.026 * safePow(edge, 1.6) * widthEnv * scale;

                                const localT = v * halfW;
                                const localZ = depthOffset + throatRise + tipCurlBack + midribKeel + crossCup + ruffle;

                                const p = toWorld(origin, basis, localR * cosA - localT * sinA, localR * sinA + localT * cosA, localZ);

                                const throatMask = Math.exp(-u * 5.2) * (1.0 - edge * 0.32);
                                const blushBand = Math.exp(-v * v * 4.5) * Math.sin(u * Math.PI);
                                let col = mixColor(pal.lilyMid, pal.lilyTip, safePow(u, 1.35) * 0.48);
                                col = mixColor(col, [col[0] * 0.72, col[1] * 0.48, col[2] * 0.68], blushBand * 0.32);
                                col = mixColor(col, pal.lilyThroat, Math.min(1.0, throatMask * 1.15));

                                const rimBand = Math.max(
                                    Math.max(0, (edge - 0.74) / 0.26),
                                    Math.max(0, (u - 0.86) / 0.14) * 0.85
                                );
                                if (rimBand > 0.0) {
                                    col = mixColor(col, pal.rim, Math.min(1.0, safePow(rimBand, 0.75) * 0.92));
                                }

                                return { p, c: col, o: orderStart + u * 0.38, localR, localT, localZ };
                            };

                            emitSmoothSurface(16, 8, 2.0, true, evalLily);

                            for (let i = 0; i < 420; i++) {
                                const u = safePow(rand(), 0.75);
                                let v = rnd(-1, 1);
                                if (rand() < 0.56) v = Math.sign(v || 1) * rnd(0.84, 1.0);
                                const pt = evalLily(u, v);
                                const dCol = Math.abs(v) > 0.82 ? pal.rim : (u < 0.28 ? pal.lilyThroat : pal.lilyTip);
                                addDust(pt.p, dCol, rnd(2.0, 4.0), pt.o, rnd(0, 6.28), 0.0);
                                if (u > 0.42 && rand() < 0.09) webSamples.push({ p: pt.p, y: pt.p[1], order: pt.o });
                                if ((Math.abs(v) > 0.86 || u > 0.90) && rand() < 0.16) {
                                    const hair = rnd(0.05, 0.14) * scale;
                                    const outP = toWorld(origin, basis,
                                        (pt.localR + hair * 0.3) * cosA - (pt.localT + Math.sign(v || 1) * hair) * sinA,
                                        (pt.localR + hair * 0.3) * sinA + (pt.localT + Math.sign(v || 1) * hair) * cosA,
                                        pt.localZ + rnd(-0.03, 0.03) * scale
                                    );
                                    addSilk(pt.p, outP, pal.silk, rnd(0.10, 0.24), pt.o);
                                }
                            }
                        }

                        // 6 Arching 3D Filaments + Plump Transverse T-Shaped Golden-Amber Anthers
                        for (let s = 0; s < 6; s++) {
                            const sAng = roll + (s * Math.PI) / 3 + 0.22;
                            const ca = Math.cos(sAng), sa = Math.sin(sAng);
                            const fLen = 0.62 * scale;
                            const p0 = toWorld(origin, basis, ca * 0.025 * scale, sa * 0.025 * scale, 0.04 * scale);
                            const p1 = toWorld(origin, basis, ca * 0.16 * scale, sa * 0.16 * scale, fLen * 0.62);
                            const p2 = toWorld(origin, basis, ca * 0.27 * scale, sa * 0.27 * scale, fLen);

                            addCurvedTube(p0, p1, p2, 0.011 * scale, 0.006 * scale, pal.lilyThroat, pal.rim, 7, 5, orderStart + 0.22, 0.16, 1.0, false);

                            const tanAng = sAng + Math.PI * 0.5;
                            const aHalf = 0.072 * scale;
                            const a0 = toWorld(origin, basis,
                                ca * 0.27 * scale - Math.cos(tanAng) * aHalf,
                                sa * 0.27 * scale - Math.sin(tanAng) * aHalf,
                                fLen - 0.012 * scale
                            );
                            const aMid = toWorld(origin, basis, ca * 0.29 * scale, sa * 0.29 * scale, fLen + 0.015 * scale);
                            const a1 = toWorld(origin, basis,
                                ca * 0.27 * scale + Math.cos(tanAng) * aHalf,
                                sa * 0.27 * scale + Math.sin(tanAng) * aHalf,
                                fLen - 0.012 * scale
                            );
                            addCurvedTube(a0, aMid, a1, 0.024 * scale, 0.024 * scale, cinnamonAnther, pal.anther, 6, 6, orderStart + 0.34, 0.06, 3.0, true);

                            for (let a = 0; a < 18; a++) {
                                const t = rand();
                                addDust([
                                    lerp(a0[0], a1[0], t) + rnd(-0.024, 0.024) * scale,
                                    lerp(a0[1], a1[1], t) + rnd(-0.024, 0.024) * scale,
                                    lerp(a0[2], a1[2], t) + rnd(-0.024, 0.024) * scale
                                ], pal.anther, rnd(2.8, 5.2), orderStart + 0.36, rnd(0, 6.28), 0.0);
                            }
                        }

                        // Central Curving Style + Sculpted 3-Lobed Glossy Stigma
                        const st0 = toWorld(origin, basis, 0, 0, 0.04 * scale);
                        const st1 = toWorld(origin, basis, 0.02 * scale, 0.04 * scale, 0.42 * scale);
                        const st2 = toWorld(origin, basis, 0.04 * scale, 0.09 * scale, 0.74 * scale);
                        addCurvedTube(st0, st1, st2, 0.016 * scale, 0.012 * scale, pal.stemTip, pal.lilyThroat, 8, 6, orderStart + 0.20, 0.18, 1.0, false);

                        for (let lobe = 0; lobe < 3; lobe++) {
                            const la = roll + (lobe * Math.PI * 2) / 3;
                            const lEnd = toWorld(origin, basis,
                                0.04 * scale + Math.cos(la) * 0.048 * scale,
                                0.09 * scale + Math.sin(la) * 0.048 * scale,
                                0.77 * scale
                            );
                            const lMid = [lerp(st2[0], lEnd[0], 0.5), lerp(st2[1], lEnd[1], 0.5), lerp(st2[2], lEnd[2], 0.5)];
                            addCurvedTube(st2, lMid, lEnd, 0.022 * scale, 0.018 * scale, pal.lilyThroat, pal.rim, 4, 5, orderStart + 0.36, 0.04, 3.0, true);
                        }
                    }

                    // Elongated, Plump, 3-Ribbed Pointed Lily Bud
                    function addLilyBud(origin, dir, scale, orderStart) {
                        const basis = makeBasis(dir);
                        const evalBud = (u, v) => {
                            const ang = (v + 1) * Math.PI;
                            const rib = 1.0 + 0.18 * Math.cos(ang * 3.0);
                            const profile = Math.sin(safePow(u, 0.62) * Math.PI) * (1.0 - u * 0.18);
                            const r = profile * 0.175 * scale * rib;
                            const p = toWorld(origin, basis, Math.cos(ang) * r, Math.sin(ang) * r, u * 0.72 * scale);
                            let col = u < 0.42
                                ? mixColor(pal.stemTip, pal.lilyThroat, u / 0.42)
                                : mixColor(pal.lilyThroat, pal.lilyMid, (u - 0.42) / 0.58);
                            if (u > 0.85) col = mixColor(col, pal.rim, (u - 0.85) / 0.15 * 0.6);
                            return { p, c: col, o: orderStart + u * 0.30 };
                        };
                        emitSmoothSurface(12, 12, 0.0, false, evalBud);

                        for (let ribIdx = 0; ribIdx < 3; ribIdx++) {
                            const vRib = (ribIdx * 2 / 3) - 1;
                            let prev = null;
                            for (let iu = 0; iu <= 10; iu++) {
                                const pt = evalBud(iu / 10, vRib);
                                if (prev) addContour(prev.p, pt.p, pal.rim, 0.55, pt.o);
                                prev = pt;
                            }
                        }
                        for (let i = 0; i < 180; i++) {
                            const pt = evalBud(rand(), rnd(-1, 1));
                            addDust(pt.p, pal.rim, rnd(2.0, 3.6), pt.o, rnd(0, 6.28), 0.0);
                        }
                    }

                    // --- Assemble Bouquet Based on Mode ---
                    const baseOrigin = [0.0, -1.62, 0.0];

                    if (mode === 'tulips') {
                        const bouquet = [
                            { pos: [ 0.00,  0.88,  0.02], dir: [ 0.00, 0.98,  0.16], scale: 1.06, open: 0.55, colIdx: 0, order: 0.20 },
                            { pos: [-0.56,  0.64,  0.18], dir: [-0.26, 0.93,  0.25], scale: 0.98, open: 0.45, colIdx: 1, order: 0.24 },
                            { pos: [ 0.58,  0.60,  0.14], dir: [ 0.27, 0.93,  0.22], scale: 0.98, open: 0.50, colIdx: 2, order: 0.26 },
                            { pos: [-0.30,  0.28,  0.46], dir: [-0.14, 0.86,  0.48], scale: 0.94, open: 0.72, colIdx: 3, order: 0.30 },
                            { pos: [ 0.34,  0.24,  0.44], dir: [ 0.16, 0.86,  0.46], scale: 0.94, open: 0.65, colIdx: 0, order: 0.32 },
                            { pos: [-0.74,  0.12, -0.14], dir: [-0.42, 0.90, -0.08], scale: 0.88, open: 0.18, colIdx: 2, order: 0.34 },
                            { pos: [ 0.74,  0.08, -0.16], dir: [ 0.42, 0.90, -0.10], scale: 0.88, open: 0.22, colIdx: 1, order: 0.36 },
                            { pos: [-0.36,  0.54, -0.38], dir: [-0.18, 0.94, -0.26], scale: 0.92, open: 0.42, colIdx: 1, order: 0.25 },
                            { pos: [ 0.38,  0.50, -0.38], dir: [ 0.20, 0.94, -0.26], scale: 0.92, open: 0.38, colIdx: 3, order: 0.27 }
                        ];

                        bouquet.forEach((t) => {
                            addStem(baseOrigin, t.pos, [t.pos[0] * 0.24, -0.22, t.pos[2] * 0.24], 0.032, t.order);
                            addTulip(t.pos, t.dir, t.scale, pal.tulips[t.colIdx % pal.tulips.length], t.open, t.order);
                        });

                        addTulipLeaf([0.0, -1.35, 0.0], [-0.58, 0.78,  0.24], 1.55, 0.26, 0.18, 0.10);
                        addTulipLeaf([0.0, -1.35, 0.0], [ 0.60, 0.76,  0.22], 1.55, 0.26, 0.18, 0.12);
                        addTulipLeaf([0.0, -1.32, 0.0], [-0.18, 0.84,  0.52], 1.38, 0.23, 0.16, 0.14);
                        addTulipLeaf([0.0, -1.32, 0.0], [ 0.20, 0.84, -0.50], 1.40, 0.23, 0.16, 0.15);
                        addTulipLeaf([0.0, -1.38, 0.0], [-0.74, 0.62, -0.26], 1.30, 0.22, 0.16, 0.16);
                        addTulipLeaf([0.0, -1.38, 0.0], [ 0.74, 0.60, -0.24], 1.30, 0.22, 0.16, 0.16);

                    } else if (mode === 'lilies') {
                        // 5 Large Sculptural 3D Stargazer Lilies
                        const lilies = [
                            { pos: [ 0.00,  0.74,  0.14], dir: [ 0.02,  0.32,  0.94], scale: 0.96, roll: 0.18, order: 0.20 },
                            { pos: [-0.66,  0.42,  0.12], dir: [-0.44,  0.20,  0.87], scale: 0.90, roll: 0.72, order: 0.24 },
                            { pos: [ 0.66,  0.38,  0.10], dir: [ 0.44,  0.18,  0.87], scale: 0.90, roll: 1.24, order: 0.26 },
                            { pos: [-0.36, -0.20,  0.36], dir: [-0.24, -0.12,  0.96], scale: 0.86, roll: 1.62, order: 0.30 },
                            { pos: [ 0.40, -0.24,  0.34], dir: [ 0.26, -0.14,  0.95], scale: 0.86, roll: 0.46, order: 0.32 }
                        ];
                        lilies.forEach((f) => {
                            const bend = [f.pos[0] * 0.22, -0.18, f.pos[2] * 0.22];
                            addStem(baseOrigin, f.pos, bend, 0.030, f.order);
                            addLilyStemLeaves(baseOrigin, f.pos, bend, 4, f.order);
                            addStargazerLily(f.pos, f.dir, f.scale, f.roll, f.order);
                        });

                        // 5 Elongated 3-Ribbed Pointed Lily Buds
                        const buds = [
                            { pos: [-0.28,  1.06, -0.10], dir: [-0.26, 0.94,  0.20], scale: 0.88, order: 0.22 },
                            { pos: [ 0.32,  1.02, -0.14], dir: [ 0.28, 0.94,  0.18], scale: 0.88, order: 0.24 },
                            { pos: [-0.82,  0.04, -0.18], dir: [-0.62, 0.76,  0.16], scale: 0.82, order: 0.28 },
                            { pos: [ 0.84,  0.00, -0.16], dir: [ 0.64, 0.74,  0.18], scale: 0.82, order: 0.30 },
                            { pos: [ 0.04,  0.98, -0.36], dir: [ 0.04, 0.92, -0.38], scale: 0.80, order: 0.26 }
                        ];
                        buds.forEach((b) => {
                            addStem(baseOrigin, b.pos, [b.pos[0] * 0.26, -0.14, b.pos[2] * 0.24], 0.020, b.order);
                            addLilyBud(b.pos, b.dir, b.scale, b.order);
                        });

                    } else {
                        // Royal Mix: 5 Sculptural Tulips + 4 Upgraded Stargazer Lilies + 3 Ribbed Lily Buds
                        const mixTulips = [
                            { pos: [ 0.00,  0.92,  0.00], dir: [ 0.00, 0.98,  0.14], scale: 1.04, open: 0.52, colIdx: 0, order: 0.20 },
                            { pos: [-0.64,  0.56, -0.10], dir: [-0.30, 0.94,  0.12], scale: 0.94, open: 0.40, colIdx: 1, order: 0.24 },
                            { pos: [ 0.64,  0.52, -0.12], dir: [ 0.30, 0.94,  0.10], scale: 0.94, open: 0.45, colIdx: 2, order: 0.26 },
                            { pos: [-0.30,  0.58, -0.40], dir: [-0.14, 0.95, -0.24], scale: 0.90, open: 0.32, colIdx: 3, order: 0.28 },
                            { pos: [ 0.34,  0.56, -0.40], dir: [ 0.16, 0.95, -0.24], scale: 0.90, open: 0.35, colIdx: 0, order: 0.28 }
                        ];
                        mixTulips.forEach((t) => {
                            addStem(baseOrigin, t.pos, [t.pos[0] * 0.22, -0.22, t.pos[2] * 0.22], 0.030, t.order);
                            addTulip(t.pos, t.dir, t.scale, pal.tulips[t.colIdx % pal.tulips.length], t.open, t.order);
                        });

                        const mixLilies = [
                            { pos: [-0.52,  0.04,  0.34], dir: [-0.34,  0.10,  0.93], scale: 0.80, roll: 0.35, order: 0.30 },
                            { pos: [ 0.54,  0.02,  0.32], dir: [ 0.36,  0.10,  0.93], scale: 0.80, roll: 1.05, order: 0.32 },
                            { pos: [ 0.02, -0.24,  0.46], dir: [ 0.02, -0.10,  0.98], scale: 0.78, roll: 0.65, order: 0.34 },
                            { pos: [ 0.00,  0.18, -0.42], dir: [ 0.00,  0.38, -0.92], scale: 0.76, roll: 0.20, order: 0.32 }
                        ];
                        mixLilies.forEach((f) => {
                            const bend = [f.pos[0] * 0.20, -0.20, f.pos[2] * 0.20];
                            addStem(baseOrigin, f.pos, bend, 0.028, f.order);
                            addLilyStemLeaves(baseOrigin, f.pos, bend, 3, f.order);
                            addStargazerLily(f.pos, f.dir, f.scale, f.roll, f.order);
                        });

                        const mixBuds = [
                            { pos: [-0.78,  0.22, -0.18], dir: [-0.56, 0.80,  0.20], scale: 0.78, order: 0.28 },
                            { pos: [ 0.80,  0.18, -0.18], dir: [ 0.58, 0.78,  0.22], scale: 0.78, order: 0.30 },
                            { pos: [ 0.02,  0.96, -0.34], dir: [ 0.02, 0.94, -0.34], scale: 0.76, order: 0.26 }
                        ];
                        mixBuds.forEach((b) => {
                            addStem(baseOrigin, b.pos, [b.pos[0] * 0.24, -0.16, b.pos[2] * 0.22], 0.020, b.order);
                            addLilyBud(b.pos, b.dir, b.scale, b.order);
                        });

                        addTulipLeaf([0.0, -1.34, 0.0], [-0.62, 0.74,  0.24], 1.48, 0.24, 0.18, 0.12);
                        addTulipLeaf([0.0, -1.34, 0.0], [ 0.64, 0.72,  0.22], 1.48, 0.24, 0.18, 0.14);
                        addTulipLeaf([0.0, -1.30, 0.0], [ 0.00, 0.82, -0.54], 1.35, 0.22, 0.16, 0.15);
                    }

                    // --- Gossamer Cross-Bloom Silk Web Filaments (~2,600 threads) ---
                    const bins = new Map();
                    const binSize = 0.038;
                    for (let i = 0; i < webSamples.length; i++) {
                        const s = webSamples[i];
                        const key = Math.floor(s.y / binSize);
                        if (!bins.has(key)) bins.set(key, []);
                        bins.get(key).push(s);
                    }

                    let webThreads = 0;
                    const binKeys = Array.from(bins.keys());
                    if (binKeys.length > 0) {
                        for (let attempt = 0; attempt < 14000 && webThreads < 2600; attempt++) {
                            const k = binKeys[Math.floor(rand() * binKeys.length)];
                            const row = bins.get(k);
                            if (!row || row.length < 2) continue;
                            const a = row[Math.floor(rand() * row.length)];
                            const b = row[Math.floor(rand() * row.length)];
                            const dx = Math.abs(a.p[0] - b.p[0]);
                            if (dx < 0.22 || dx > 1.55) continue;
                            if (Math.abs(a.p[2] - b.p[2]) > 0.75) continue;

                            addSilk(a.p, b.p, pal.silk, rnd(0.05, 0.14), Math.max(a.order, b.order) + 0.06);
                            webThreads++;
                        }
                    }

                    // --- 28 Sweeping 3D Orbital Light Ribbons ---
                    const ribbonCount = 28;
                    const ribbonSegs = 90;
                    for (let r = 0; r < ribbonCount; r++) {
                        const baseRadius = rnd(1.05, 2.35);
                        const yCenter = rnd(-1.15, 1.05);
                        const yAmp = rnd(0.18, 0.62);
                        const phase = rnd(0, Math.PI * 2);
                        const tilt = rnd(-0.55, 0.55);
                        const rCol = (r % 3 === 0) ? pal.nebulaA : (r % 3 === 1) ? pal.silk : pal.nebulaB;
                        const baseAlpha = rnd(0.06, 0.16);
                        let prevP = null;

                        for (let s = 0; s <= ribbonSegs; s++) {
                            const t = s / ribbonSegs;
                            const ang = phase + t * Math.PI * 2.4;
                            const rad = baseRadius + Math.sin(t * Math.PI * 4.0 + r) * 0.18;
                            const x = Math.cos(ang) * rad;
                            const z = Math.sin(ang) * rad;
                            const y = yCenter + Math.sin(ang * 2.0 + phase) * yAmp + x * tilt * 0.25;
                            const p = [x, y, z];

                            if (prevP) {
                                const env = Math.sin(t * Math.PI);
                                addSilk(prevP, p, rCol, baseAlpha * env, 0.18 + t * 0.55);
                            }
                            prevP = p;
                        }
                    }

                    // --- 2,500 Drifting Bioluminescent Fireflies & Rising Golden Pollen Motes ---
                    for (let i = 0; i < 2500; i++) {
                        const r = rnd(0.75, 3.4);
                        const theta = rnd(0, Math.PI * 2);
                        const y = rnd(-1.75, 1.85);
                        const p = [Math.cos(theta) * r, y, Math.sin(theta) * r];
                        const roll = rand();
                        const col = roll < 0.45 ? pal.firefly : roll < 0.78 ? pal.rim : pal.nebulaA;
                        addDust(p, col, rnd(1.8, 4.8), rnd(0.02, 0.85), rnd(0, 6.28), rnd(0.5, 1.5));
                    }

                    // --- 6,000 Deep 3D Starry Cosmos Stars ---
                    for (let i = 0; i < 6000; i++) {
                        const rad = rnd(4.2, 12.0);
                        const u = rnd(-1, 1);
                        const theta = rnd(0, Math.PI * 2);
                        const sq = Math.sqrt(Math.max(0, 1 - u * u));
                        const p = [rad * sq * Math.cos(theta), rad * u, rad * sq * Math.sin(theta)];
                        const col = rand() < 0.7 ? [0.92, 0.94, 1.0] : mixColor(pal.rim, pal.nebulaB, 0.45);
                        addDust(p, col, rnd(1.3, 3.5), 0.0, rnd(0, 6.28), -1.0);
                    }

                    // --- 120 Large Ultra-Soft 3D Nebula / Bokeh Light Clouds ---
                    for (let i = 0; i < 120; i++) {
                        const rad = rnd(1.8, 5.0);
                        const theta = rnd(0, Math.PI * 2);
                        const y = rnd(-1.6, 1.6);
                        const p = [Math.cos(theta) * rad, y, Math.sin(theta) * rad];
                        const col = (i % 2 === 0) ? pal.nebulaA : pal.nebulaB;
                        addDust(p, col, rnd(26.0, 56.0), 0.05, rnd(0, 6.28), -2.0);
                    }

                    // Upload GPU Buffers
                    gl.bindBuffer(gl.ARRAY_BUFFER, meshBuffer);
                    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(mesh), gl.STATIC_DRAW);
                    meshVertexCount = mesh.length / 13;

                    gl.bindBuffer(gl.ARRAY_BUFFER, contourBuffer);
                    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(contours), gl.STATIC_DRAW);
                    contourVertexCount = contours.length / 8;

                    gl.bindBuffer(gl.ARRAY_BUFFER, silkBuffer);
                    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(silk), gl.STATIC_DRAW);
                    silkVertexCount = silk.length / 8;

                    gl.bindBuffer(gl.ARRAY_BUFFER, dustBuffer);
                    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(dust), gl.STATIC_DRAW);
                    dustCount = dust.length / 10;
                }

                // =================================================================
                // 7. CAMERA, ORBIT CONTROLS & BLOOM TIMER
                // =================================================================
                let growth = 0.0;
                let bloomStartTime = performance.now();
                const BLOOM_DURATION_MS = 3500;

                function getDefaultCamDist() {
                    const cw = window.innerWidth || document.documentElement.clientWidth || 800;
                    const ch = window.innerHeight || document.documentElement.clientHeight || 600;
                    return (cw / Math.max(1, ch)) < 0.85 ? 3.75 : 3.10;
                }

                let rotY = 0.14, targetRotY = 0.14;
                let rotX = 0.14, targetRotX = 0.14;
                let camDist = getDefaultCamDist(), targetDist = camDist;
                let mouseNorm = [0, 0], targetMouse = [0, 0];

                let isDragging = false;
                let lastX = 0, lastY = 0;
                let pinchDist = 0;

                canvas.addEventListener('pointerdown', (e) => {
                    isDragging = true;
                    lastX = e.clientX;
                    lastY = e.clientY;
                    try { canvas.setPointerCapture(e.pointerId); } catch (_) {}
                });

                canvas.addEventListener('pointermove', (e) => {
                    const cw = window.innerWidth || document.documentElement.clientWidth || 800;
                    const ch = window.innerHeight || document.documentElement.clientHeight || 600;
                    targetMouse[0] = (e.clientX / Math.max(1, cw)) * 2 - 1;
                    targetMouse[1] = -((e.clientY / Math.max(1, ch)) * 2 - 1);

                    if (!isDragging) return;
                    const dx = e.clientX - lastX;
                    const dy = e.clientY - lastY;
                    targetRotY -= dx * 0.0065;
                    targetRotX = Math.max(-0.75, Math.min(0.95, targetRotX + dy * 0.0055));
                    lastX = e.clientX;
                    lastY = e.clientY;
                });

                canvas.addEventListener('pointerup', (e) => {
                    isDragging = false;
                    try { canvas.releasePointerCapture(e.pointerId); } catch (_) {}
                });

                canvas.addEventListener('wheel', (e) => {
                    e.preventDefault();
                    targetDist = Math.max(1.9, Math.min(5.8, targetDist + e.deltaY * 0.0022));
                }, { passive: false });

                canvas.addEventListener('touchstart', (e) => {
                    if (e.touches.length === 2) {
                        isDragging = false;
                        pinchDist = Math.hypot(
                            e.touches[0].clientX - e.touches[1].clientX,
                            e.touches[0].clientY - e.touches[1].clientY
                        );
                    }
                }, { passive: true });

                canvas.addEventListener('touchmove', (e) => {
                    if (e.touches.length === 2) {
                        const d = Math.hypot(
                            e.touches[0].clientX - e.touches[1].clientX,
                            e.touches[0].clientY - e.touches[1].clientY
                        );
                        targetDist = Math.max(1.9, Math.min(5.8, targetDist - (d - pinchDist) * 0.01));
                        pinchDist = d;
                    }
                }, { passive: true });

                // =================================================================
                // 8. SAFE CANVAS SIZING & 4-PASS 60 FPS RENDER LOOP
                // =================================================================
                let pixelRatio = 1;
                function resize() {
                    pixelRatio = Math.min(window.devicePixelRatio || 1, 2);
                    const cssW = window.innerWidth || document.documentElement.clientWidth || 800;
                    const cssH = window.innerHeight || document.documentElement.clientHeight || 600;
                    const w = Math.max(1, Math.floor(cssW * pixelRatio));
                    const h = Math.max(1, Math.floor(cssH * pixelRatio));
                    if (canvas.width !== w || canvas.height !== h) {
                        canvas.width = w;
                        canvas.height = h;
                    }
                    gl.viewport(0, 0, canvas.width, canvas.height);
                }
                window.addEventListener('resize', resize);
                resize();

                function triggerReBloom() {
                    growth = 0.0;
                    bloomStartTime = performance.now();
                }

                buildBouquet(currentMode, currentPalette);

                let prevTime = performance.now();
                let frameCount = 0;

                function render(now) {
                    if (frameCount < 10) {
                        resize();
                        frameCount++;
                    }
                    const dt = Math.min(0.05, Math.max(0.001, (now - prevTime) * 0.001));
                    prevTime = now;
                    const t = now * 0.001;

                    gl.viewport(0, 0, canvas.width, canvas.height);

                    const glow = GLOW_PRESETS[glowIndex];
                    const pal = PALETTES[currentPalette];

                    const rawProg = Math.max(0.0, Math.min(1.0, (now - bloomStartTime) / BLOOM_DURATION_MS));
                    growth = (1.0 - safePow(1.0 - rawProg, 3.0)) * 1.18;

                    if (!isDragging) targetRotY += 0.13 * dt;

                    const smooth = 1.0 - Math.exp(-5.5 * dt);
                    rotY += (targetRotY - rotY) * smooth;
                    rotX += (targetRotX - rotX) * smooth;
                    camDist += (targetDist - camDist) * smooth;
                    mouseNorm[0] += (targetMouse[0] - mouseNorm[0]) * smooth;
                    mouseNorm[1] += (targetMouse[1] - mouseNorm[1]) * smooth;

                    const targetY = -0.05;
                    const eye = [
                        Math.sin(rotY) * Math.cos(rotX) * camDist,
                        Math.sin(rotX) * camDist + targetY,
                        Math.cos(rotY) * Math.cos(rotX) * camDist
                    ];
                    const proj = perspectiveMat(45 * Math.PI / 180, canvas.width / Math.max(1, canvas.height), 0.1, 30.0);
                    const view = lookAtMat(eye, [0, targetY, 0], [0, 1, 0]);
                    const mvp = mulMat4(proj, view);

                    gl.clearColor(0.0, 0.0, 0.0, 0.0);
                    gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);
                    gl.enable(gl.DEPTH_TEST);
                    gl.enable(gl.BLEND);

                    // --- PASS 1: Opaque Velvety Depth-Tested 3D Petal, Stem & Leaf Meshes ---
                    gl.depthMask(true);
                    gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);

                    gl.useProgram(meshProg);
                    gl.uniformMatrix4fv(mLoc.uMVP, false, mvp);
                    gl.uniform1f(mLoc.uTime, t);
                    gl.uniform1f(mLoc.uGrowth, growth);
                    gl.uniform2f(mLoc.uMouse, mouseNorm[0], mouseNorm[1]);
                    gl.uniform3f(mLoc.uCamPos, eye[0], eye[1], eye[2]);
                    gl.uniform3f(mLoc.uRimColor, pal.rim[0], pal.rim[1], pal.rim[2]);
                    gl.uniform1f(mLoc.uLightBoost, glow.lightBoost);
                    gl.uniform1f(mLoc.uRimBoost, glow.rimBoost);

                    gl.bindBuffer(gl.ARRAY_BUFFER, meshBuffer);
                    const mStride = 13 * 4;
                    gl.enableVertexAttribArray(mLoc.aPos);
                    gl.vertexAttribPointer(mLoc.aPos, 3, gl.FLOAT, false, mStride, 0);
                    gl.enableVertexAttribArray(mLoc.aNormal);
                    gl.vertexAttribPointer(mLoc.aNormal, 3, gl.FLOAT, false, mStride, 12);
                    gl.enableVertexAttribArray(mLoc.aColor);
                    gl.vertexAttribPointer(mLoc.aColor, 3, gl.FLOAT, false, mStride, 24);
                    gl.enableVertexAttribArray(mLoc.aUV);
                    gl.vertexAttribPointer(mLoc.aUV, 2, gl.FLOAT, false, mStride, 36);
                    gl.enableVertexAttribArray(mLoc.aOrder);
                    gl.vertexAttribPointer(mLoc.aOrder, 1, gl.FLOAT, false, mStride, 44);
                    gl.enableVertexAttribArray(mLoc.aKind);
                    gl.vertexAttribPointer(mLoc.aKind, 1, gl.FLOAT, false, mStride, 48);

                    gl.drawArrays(gl.TRIANGLES, 0, meshVertexCount);

                    gl.disableVertexAttribArray(mLoc.aPos);
                    gl.disableVertexAttribArray(mLoc.aNormal);
                    gl.disableVertexAttribArray(mLoc.aColor);
                    gl.disableVertexAttribArray(mLoc.aUV);
                    gl.disableVertexAttribArray(mLoc.aOrder);
                    gl.disableVertexAttribArray(mLoc.aKind);

                    // --- PASS 2: Crisp Luminous Petal Edge-Contour Lines ---
                    gl.depthMask(false);
                    gl.blendFunc(gl.SRC_ALPHA, gl.ONE);

                    gl.useProgram(lineProg);
                    gl.uniformMatrix4fv(lLoc.uMVP, false, mvp);
                    gl.uniform1f(lLoc.uTime, t);
                    gl.uniform1f(lLoc.uGrowth, growth);
                    gl.uniform1f(lLoc.uIntensity, glow.contourAlpha);
                    gl.uniform2f(lLoc.uMouse, mouseNorm[0], mouseNorm[1]);

                    const lStride = 8 * 4;
                    gl.bindBuffer(gl.ARRAY_BUFFER, contourBuffer);
                    gl.enableVertexAttribArray(lLoc.aPos);
                    gl.vertexAttribPointer(lLoc.aPos, 3, gl.FLOAT, false, lStride, 0);
                    gl.enableVertexAttribArray(lLoc.aColor);
                    gl.vertexAttribPointer(lLoc.aColor, 3, gl.FLOAT, false, lStride, 12);
                    gl.enableVertexAttribArray(lLoc.aAlpha);
                    gl.vertexAttribPointer(lLoc.aAlpha, 1, gl.FLOAT, false, lStride, 24);
                    gl.enableVertexAttribArray(lLoc.aOrder);
                    gl.vertexAttribPointer(lLoc.aOrder, 1, gl.FLOAT, false, lStride, 28);

                    gl.drawArrays(gl.LINES, 0, contourVertexCount);

                    // --- PASS 3: Gossamer Silk Filaments & 28 Orbital Light Ribbons ---
                    if (silkEnabled) {
                        gl.uniform1f(lLoc.uIntensity, glow.silkMult);
                        gl.bindBuffer(gl.ARRAY_BUFFER, silkBuffer);
                        gl.vertexAttribPointer(lLoc.aPos, 3, gl.FLOAT, false, lStride, 0);
                        gl.vertexAttribPointer(lLoc.aColor, 3, gl.FLOAT, false, lStride, 12);
                        gl.vertexAttribPointer(lLoc.aAlpha, 1, gl.FLOAT, false, lStride, 24);
                        gl.vertexAttribPointer(lLoc.aOrder, 1, gl.FLOAT, false, lStride, 28);
                        gl.drawArrays(gl.LINES, 0, silkVertexCount);
                    }

                    gl.disableVertexAttribArray(lLoc.aPos);
                    gl.disableVertexAttribArray(lLoc.aColor);
                    gl.disableVertexAttribArray(lLoc.aAlpha);
                    gl.disableVertexAttribArray(lLoc.aOrder);

                    // --- PASS 4: Additive Bioluminescent Stardust, Fireflies, Stars & Nebula ---
                    gl.useProgram(pointProg);
                    gl.uniformMatrix4fv(pLoc.uMVP, false, mvp);
                    gl.uniform1f(pLoc.uTime, t);
                    gl.uniform1f(pLoc.uGrowth, growth);
                    gl.uniform1f(pLoc.uPixelRatio, pixelRatio);
                    gl.uniform1f(pLoc.uDustBoost, glow.dustBoost);
                    gl.uniform2f(pLoc.uMouse, mouseNorm[0], mouseNorm[1]);

                    gl.bindBuffer(gl.ARRAY_BUFFER, dustBuffer);
                    const pStride = 10 * 4;
                    gl.enableVertexAttribArray(pLoc.aPos);
                    gl.vertexAttribPointer(pLoc.aPos, 3, gl.FLOAT, false, pStride, 0);
                    gl.enableVertexAttribArray(pLoc.aColor);
                    gl.vertexAttribPointer(pLoc.aColor, 3, gl.FLOAT, false, pStride, 12);
                    gl.enableVertexAttribArray(pLoc.aSize);
                    gl.vertexAttribPointer(pLoc.aSize, 1, gl.FLOAT, false, pStride, 24);
                    gl.enableVertexAttribArray(pLoc.aOrder);
                    gl.vertexAttribPointer(pLoc.aOrder, 1, gl.FLOAT, false, pStride, 28);
                    gl.enableVertexAttribArray(pLoc.aPhase);
                    gl.vertexAttribPointer(pLoc.aPhase, 1, gl.FLOAT, false, pStride, 32);
                    gl.enableVertexAttribArray(pLoc.aDrift);
                    gl.vertexAttribPointer(pLoc.aDrift, 1, gl.FLOAT, false, pStride, 36);

                    gl.drawArrays(gl.POINTS, 0, dustCount);

                    gl.disableVertexAttribArray(pLoc.aPos);
                    gl.disableVertexAttribArray(pLoc.aColor);
                    gl.disableVertexAttribArray(pLoc.aSize);
                    gl.disableVertexAttribArray(pLoc.aOrder);
                    gl.disableVertexAttribArray(pLoc.aPhase);
                    gl.disableVertexAttribArray(pLoc.aDrift);

                    gl.depthMask(true);
                    requestAnimationFrame(render);
                }

                requestAnimationFrame(render);

                // =================================================================
                // 9. INTERACTIVE CONTROLS
                // =================================================================
                const modeBtns = document.querySelectorAll('[data-mode]');
                modeBtns.forEach((btn) => {
                    btn.addEventListener('click', () => {
                        const m = btn.getAttribute('data-mode');
                        if (m === currentMode) return;
                        currentMode = m;
                        modeBtns.forEach((b) => b.classList.toggle('active', b === btn));
                        buildBouquet(currentMode, currentPalette);
                        triggerReBloom();
                    });
                });

                const swatchBtns = document.querySelectorAll('[data-palette]');
                swatchBtns.forEach((btn) => {
                    btn.addEventListener('click', () => {
                        const p = btn.getAttribute('data-palette');
                        if (p === currentPalette) return;
                        currentPalette = p;
                        swatchBtns.forEach((b) => b.classList.toggle('active', b === btn));
                        backdropGlow.style.background = PALETTES[p].bgGlow;
                        buildBouquet(currentMode, currentPalette);
                    });
                });

                const glowBtn = document.getElementById('glowBtn');
                const glowLabel = document.getElementById('glowLabel');
                glowBtn.addEventListener('click', () => {
                    glowIndex = (glowIndex + 1) % GLOW_PRESETS.length;
                    glowLabel.textContent = GLOW_PRESETS[glowIndex].label;
                    glowBtn.classList.toggle('active', glowIndex > 0);
                });

                const silkBtn = document.getElementById('silkBtn');
                silkBtn.addEventListener('click', () => {
                    silkEnabled = !silkEnabled;
                    silkBtn.classList.toggle('active', silkEnabled);
                });

                document.getElementById('rebloomBtn').addEventListener('click', triggerReBloom);
            }

            // =====================================================================
            // 10. AUTOMATIC 2D CANVAS FALLBACK (Only if WebGL is Unavailable)
            // =====================================================================
            function start2DFallback() {
                const ctx = canvas.getContext('2d');
                if (!ctx) return;
                let w = 800, h = 600, t = 0;

                function resize2D() {
                    const dpr = Math.min(window.devicePixelRatio || 1, 2);
                    w = window.innerWidth || document.documentElement.clientWidth || 800;
                    h = window.innerHeight || document.documentElement.clientHeight || 600;
                    canvas.width = Math.max(1, Math.floor(w * dpr));
                    canvas.height = Math.max(1, Math.floor(h * dpr));
                    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
                }
                window.addEventListener('resize', resize2D);
                resize2D();

                const stars = Array.from({ length: 140 }, () => ({
                    x: Math.random(), y: Math.random(), r: Math.random() * 1.6 + 0.4, p: Math.random() * 6.28
                }));

                function drawFallback() {
                    t += 0.016;
                    ctx.clearRect(0, 0, w, h);

                    for (let i = 0; i < stars.length; i++) {
                        const s = stars[i];
                        const a = 0.3 + 0.7 * Math.sin(t * 2 + s.p);
                        ctx.fillStyle = `rgba(255, 240, 250, ${a * 0.75})`;
                        ctx.beginPath();
                        ctx.arc(s.x * w, s.y * h, s.r, 0, Math.PI * 2);
                        ctx.fill();
                    }

                    const cx = w * 0.5, baseY = h * 0.92;
                    const offsets = [-150, -100, -50, 0, 50, 100, 150];
                    offsets.forEach((ox, idx) => {
                        const sway = Math.sin(t * 1.4 + idx) * 14;
                        const tipX = cx + ox * 0.9 + sway;
                        const tipY = h * (0.42 + Math.abs(ox) * 0.0007);

                        ctx.strokeStyle = '#2dd4bf';
                        ctx.lineWidth = 4;
                        ctx.beginPath();
                        ctx.moveTo(cx, baseY);
                        ctx.quadraticCurveTo(cx + ox * 0.4, h * 0.72, tipX, tipY);
                        ctx.stroke();

                        ctx.save();
                        ctx.translate(tipX, tipY);
                        ctx.rotate((ox + sway) * 0.002);
                        const g = ctx.createLinearGradient(0, 10, 0, -52);
                        g.addColorStop(0, '#9f1239');
                        g.addColorStop(0.55, '#fb7185');
                        g.addColorStop(1, '#ffe4e6');
                        ctx.fillStyle = g;
                        ctx.beginPath();
                        ctx.moveTo(0, 6);
                        ctx.bezierCurveTo(-34, -8, -28, -46, 0, -54);
                        ctx.bezierCurveTo(28, -46, 34, -8, 0, 6);
                        ctx.fill();
                        ctx.restore();
                    });

                    requestAnimationFrame(drawFallback);
                }
                requestAnimationFrame(drawFallback);
            }
        })();
    </script>
</body>
</html>
