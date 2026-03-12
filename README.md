<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Пиктограммы: Тушение полотном (изоляция)</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
            background: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }
        .instruction-card {
            max-width: 1100px;
            width: 100%;
            background: white;
            border-radius: 32px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
            padding: 30px 25px;
        }
        h1 {
            font-size: 1.8rem;
            font-weight: 600;
            color: #c00;
            margin: 0 0 8px 0;
            display: flex;
            align-items: center;
            gap: 8px;
            border-bottom: 3px solid #ffb3b3;
            padding-bottom: 15px;
        }
        h1 span {
            background: #c00;
            color: white;
            font-size: 1.2rem;
            padding: 4px 14px;
            border-radius: 40px;
            margin-left: 10px;
        }
        .subhead {
            font-weight: 500;
            color: #444;
            margin-bottom: 30px;
            font-size: 1.1rem;
        }
        /* сетка пиктограмм */
        .picto-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: stretch;
            gap: 20px;
            margin-bottom: 30px;
        }
        .picto-item {
            flex: 1 1 180px;
            min-width: 160px;
            background: #fafbfc;
            border-radius: 28px;
            padding: 18px 12px 16px 12px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.03);
            border: 1px solid #e9ecf0;
            display: flex;
            flex-direction: column;
            align-items: center;
            transition: 0.2s;
        }
        .picto-item:hover {
            border-color: #b3d9ff;
            box-shadow: 0 8px 18px rgba(0,60,130,0.08);
        }
        .picto-canvas {
            width: 140px;
            height: 140px;
            margin-bottom: 15px;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        /* универсальный SVG-контейнер */
        .picto-canvas svg {
            width: 130px;
            height: 130px;
            display: block;
        }
        .picto-label {
            font-weight: 600;
            font-size: 1.3rem;
            color: #1a2639;
            background: #eef2f7;
            width: 100%;
            text-align: center;
            padding: 8px 0;
            border-radius: 60px;
            margin: 10px 0 4px 0;
        }
        .picto-description {
            font-size: 0.9rem;
            color: #2c3e50;
            text-align: center;
            line-height: 1.4;
            padding: 0 4px;
        }
        .arrow-hint {
            font-size: 0.9rem;
            background: #d4edda;
            color: #0b5e2e;
            padding: 4px 12px;
            border-radius: 30px;
            margin-top: 8px;
            font-weight: 500;
        }
        .badge-merge {
            background: #ffd966;
            color: #3d2b00;
            font-size: 0.8rem;
            padding: 4px 12px;
            border-radius: 30px;
            font-weight: 600;
            letter-spacing: 0.3px;
            margin-bottom: 6px;
        }
        .section-divider {
            display: flex;
            align-items: center;
            gap: 15px;
            margin: 40px 0 20px 0;
        }
        .section-divider hr {
            flex: 1;
            height: 2px;
            background: linear-gradient(90deg, #ccc, #aaa, #ccc);
            border: none;
        }
        .section-divider span {
            font-size: 1.4rem;
            font-weight: 600;
            color: #333;
            background: white;
            padding: 0 20px;
        }
        .warning-block {
            background: #ffebee;
            border-left: 12px solid #b71c1c;
            border-radius: 24px;
            padding: 20px 25px;
            margin-top: 30px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 20px;
        }
        .warning-picto {
            flex: 0 0 110px;
            height: 110px;
        }
        .warning-text {
            flex: 1;
            font-weight: 600;
            color: #710000;
            font-size: 1.2rem;
        }
        .warning-text small {
            font-weight: 400;
            font-size: 1rem;
            display: block;
            color: #a52323;
            margin-top: 6px;
        }
        .emergency-row {
            background: #e8f0fe;
            border-radius: 40px;
            padding: 18px 25px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            margin: 30px 0 10px;
            border: 2px solid #0b4b8a;
        }
        .emergency-item {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        .emergency-item svg {
            width: 60px;
            height: 60px;
        }
        .call-number {
            font-size: 2rem;
            font-weight: 800;
            color: #00337c;
            letter-spacing: 2px;
        }
        .footnote {
            font-size: 0.9rem;
            color: #555;
            background: #f4f6f9;
            border-radius: 30px;
            padding: 12px 20px;
            margin-top: 25px;
            border: 1px dashed #a0b8cc;
        }
    </style>
</head>
<body>
<div class="instruction-card">
    <h1>🧯 Изоляция очага полотном <span>ПАМЯТКА</span></h1>
    <div class="subhead">Последовательность действий (пиктограммы 3–8, объединение 1-2 и 4-5 по Б3)</div>

    <!-- Строка: объединённые пиктограммы 1-2 (подготовка/защита) для контекста -->
    <div style="display: flex; justify-content: center; margin-bottom: 12px;">
        <div class="badge-merge">⚡ Этап 1–2 (подготовка) объединены: сорвать полотно + держать как щит</div>
    </div>
    <div class="picto-grid" style="margin-bottom: 10px;">
        <!-- Пиктограмма A: 1-2 (защитный экран) -->
        <div class="picto-item" style="background: #eef5ff;">
            <div class="picto-canvas">
                <svg viewBox="0 0 120 120" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                    <rect x="30" y="20" width="70" height="80" rx="8" fill="#fff4d9" stroke="#b45f06" stroke-width="2.5" />
                    <!-- человек за щитом -->
                    <circle cx="55" cy="55" r="18" fill="#dec5a0" stroke="#5d3a1a" stroke-width="2" />
                    <line x1="45" y1="75" x2="38" y2="95" stroke="#2c3e50" stroke-width="2.5" />
                    <line x1="65" y1="75" x2="72" y2="95" stroke="#2c3e50" stroke-width="2.5" />
                    <line x1="45" y1="45" x2="30" y2="30" stroke="#b45f06" stroke-width="2" stroke-dasharray="4 3" />
                    <line x1="65" y1="45" x2="80" y2="30" stroke="#b45f06" stroke-width="2" stroke-dasharray="4 3" />
                    <!-- глаза поверх щита -->
                    <circle cx="48" cy="50" r="2.5" fill="#111" />
                    <circle cx="62" cy="50" r="2.5" fill="#111" />
                    <text x="92" y="30" font-size="10" fill="#a64d2a" font-weight="bold">щит</text>
                </svg>
            </div>
            <div class="picto-label">1-2</div>
            <div class="picto-description">Сорвать полотно<br>Держать как экран</div>
        </div>
        <!-- Стрелка перехода -->
        <div style="display: flex; align-items: center; font-size: 2.5rem; color: #4f6f8f;">➡️</div>
        <!-- Пиктограмма 3: Приближение (оригинал) -->
        <div class="picto-item">
            <div class="picto-canvas">
                <svg viewBox="0 0 120 120" fill="none" stroke="currentColor" stroke-width="2.5">
                    <!-- пламя -->
                    <path d="M85 55 Q93 45 98 55 Q104 65 92 70 Q102 75 88 80 Q75 85 75 70 Q68 78 62 70 Q55 60 70 55 Q64 45 78 48 Q85 45 85 55" fill="#f57c00" stroke="#b85c00" />
                    <!-- человек с полотном-щитом приближается -->
                    <rect x="20" y="25" width="48" height="55" rx="6" fill="#f2e3c9" stroke="#8b5a2b" stroke-width="2.2" />
                    <circle cx="44" cy="45" r="12" fill="#f7d9aa" stroke="#4a2c0d" stroke-width="2" />
                    <line x1="36" y1="65" x2="28" y2="85" stroke="#1f3a4b" stroke-width="2.5" />
                    <line x1="52" y1="65" x2="60" y2="85" stroke="#1f3a4b" stroke-width="2.5" />
                    <!-- глаза из-за щита -->
                    <circle cx="39" cy="42" r="2" fill="#111" />
                    <circle cx="49" cy="42" r="2" fill="#111" />
                    <!-- движение к огню -->
                    <path d="M65 50 L78 53" stroke="#00f" stroke-width="3" marker-end="url(#arrow)" />
                    <defs><marker id="arrow" markerWidth="10" markerHeight="10" refX="9" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 L3,5" fill="#00f" /></marker></defs>
                </svg>
            </div>
            <div class="picto-label">3</div>
            <div class="picto-description">Приблизиться к очагу<br>с полотном-экраном</div>
        </div>
    </div>

    <!-- Объединение 4-5: накрытие + прижатие (ОТ СЕБЯ) -->
    <div style="display: flex; justify-content: center; margin: 20px 0 10px;">
        <div class="badge-merge">🔥 Этап 4–5 объединены: накрыть ОТ СЕБЯ и сразу прижать края</div>
    </div>
    <div class="picto-grid" style="justify-content: center;">
        <!-- Пиктограмма 4-5 объединённая (накрытие+прижатие) -->
        <div class="picto-item" style="background: #e1f5fe; flex-basis: 260px; max-width: 280px;">
            <div class="picto-canvas" style="width: 160px; height: 160px;">
                <svg viewBox="0 0 140 140" stroke-width="2.3">
                    <!-- очаг под полотном (пунктир, пламя потухает) -->
                    <rect x="35" y="50" width="80" height="50" rx="10" fill="#b0bec5" stroke="#546e7a" stroke-width="2" stroke-dasharray="5 3" />
                    <path d="M55 40 Q70 20 90 40" fill="#ffb74d" stroke="#e65100" stroke-width="2" />
                    <path d="M70 30 Q80 15 95 30" fill="#ff9800" stroke="#e65100" stroke-width="2" />
                    <!-- полотно сверху (полупрозрачное) -->
                    <rect x="25" y="35" width="95" height="70" rx="12" fill="#f5e4c4" stroke="#8d6e63" stroke-width="2.5" opacity="0.8" />
                    <!-- руки, прижимающие края (по периметру) -->
                    <circle cx="32" cy="45" r="11" fill="#ffccaa" stroke="#6b4f3a" stroke-width="2" />
                    <circle cx="112" cy="45" r="11" fill="#ffccaa" stroke="#6b4f3a" stroke-width="2" />
                    <circle cx="32" cy="95" r="11" fill="#ffccaa" stroke="#6b4f3a" stroke-width="2" />
                    <circle cx="112" cy="95" r="11" fill="#ffccaa" stroke="#6b4f3a" stroke-width="2" />
                    <circle cx="72" cy="30" r="11" fill="#ffccaa" stroke="#6b4f3a" stroke-width="2" /> <!-- верхний край -->
                    <!-- стрелка ОТ СЕБЯ -->
                    <path d="M70 10 L70 25" stroke="#d32f2f" stroke-width="4" marker-end="url(#arrowRed)" />
                    <defs><marker id="arrowRed" markerWidth="10" markerHeight="10" refX="9" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 L2,5" fill="#d32f2f" /></marker></defs>
                    <text x="62" y="8" fill="#d32f2f" font-weight="bold" font-size="10">ОТ СЕБЯ</text>
                    <!-- подпись прижатых краев -->
                    <text x="45" y="118" fill="#1f4f4f" font-size="7" font-weight="bold">ПРИЖАТО</text>
                </svg>
            </div>
            <div class="picto-label">4-5</div>
            <div class="picto-description">Накрыть очаг (от себя) и <br> <strong>прижать края к полу</strong></div>
            <div class="arrow-hint">⬇️ прижать по периметру</div>
        </div>

        <!-- Пиктограмма 6: часы 20 мин -->
        <div class="picto-item">
            <div class="picto-canvas">
                <svg viewBox="0 0 120 120">
                    <circle cx="60" cy="60" r="42" fill="#f1f9ff" stroke="#2c3e50" stroke-width="3" />
                    <circle cx="60" cy="60" r="4" fill="#0a3144" />
                    <line x1="60" y1="60" x2="60" y2="35" stroke="#022b40" stroke-width="4" /> <!-- минутная -->
                    <line x1="60" y1="60" x2="80" y2="60" stroke="#3a5f73" stroke-width="6" /> <!-- часовая -->
                    <text x="30" y="100" font-size="14" fill="#b33" font-weight="bold">20'</text>
                    <text x="40" y="28" font-size="10" fill="#0f4a5e">МИН</text>
                </svg>
            </div>
            <div class="picto-label">6</div>
            <div class="picto-description">Не поднимать! <br> Выдержка 20 минут</div>
        </div>
    </div>

    <!-- разделитель -->
    <div class="section-divider"><hr><span>⚠️ КРИТИЧЕСКИЕ ПРАВИЛА ⚠️</span><hr></div>

    <!-- Пиктограмма 7: ЗАПРЕЩАЮЩАЯ (красная) + блок -->
    <div class="warning-block">
        <div class="warning-picto">
            <svg viewBox="0 0 120 120">
                <!-- красный перечеркнутый круг -->
                <circle cx="60" cy="60" r="48" fill="#ffcdd2" stroke="#b71c1c" stroke-width="5" />
                <line x1="20" y1="20" x2="100" y2="100" stroke="#b71c1c" stroke-width="8" stroke-linecap="round" />
                <line x1="100" y1="20" x2="20" y2="100" stroke="#b71c1c" stroke-width="8" stroke-linecap="round" />
                <!-- фигура человека поднимающего край -->
                <circle cx="60" cy="50" r="14" fill="#ffe0b2" stroke="#8d3b1c" stroke-width="3" />
                <line x1="55" y1="65" x2="45" y2="90" stroke="#2c3e50" stroke-width="4" />
                <line x1="65" y1="65" x2="75" y2="90" stroke="#2c3e50" stroke-width="4" />
                <!-- поднимает край полотна -->
                <rect x="80" y="45" width="35" height="18" rx="5" transform="rotate(30 100 50)" fill="#bcaaa4" stroke="#5d3f2e" stroke-width="2" />
                <line x1="80" y1="55" x2="62" y2="52" stroke="#3a281c" stroke-width="3" />
                <text x="30" y="30" fill="#a51d1d" font-size="9" font-weight="bold">ЗАПРЕЩЕНО</text>
            </svg>
        </div>
        <div class="warning-text">
            🛑 ЗАПРЕЩЕНО заглядывать под полотно / поднимать край! <br>
            <small>Приток кислорода = мгновенная вспышка, ожоги.</small>
        </div>
    </div>

    <!-- Пиктограмма 8: вызов 101/112, пожарная машина -->
    <div class="emergency-row">
        <div class="emergency-item">
            <svg viewBox="0 0 80 80">
                <rect x="15" y="25" width="50" height="35" rx="8" fill="#cd5c5c" stroke="#8b0000" stroke-width="3" />
                <circle cx="30" cy="65" r="9" fill="#2b2b2b" stroke="#111" stroke-width="2" />
                <circle cx="50" cy="65" r="9" fill="#2b2b2b" stroke="#111" stroke-width="2" />
                <line x1="15" y1="40" x2="8" y2="40" stroke="#276bae" stroke-width="4" stroke-linecap="round" />
                <text x="32" y="55" fill="white" font-size="12" font-weight="bold">101</text>
            </svg>
            <span style="font-size: 1.8rem; font-weight:800;">+</span>
            <svg viewBox="0 0 80 80">
                <rect x="10" y="35" width="55" height="25" rx="6" fill="#d32f2f" stroke="#891111" stroke-width="3" />
                <circle cx="25" cy="65" r="9" fill="#1e1e1e" stroke="#111" stroke-width="2" />
                <circle cx="50" cy="65" r="9" fill="#1e1e1e" stroke="#111" stroke-width="2" />
                <rect x="35" y="25" width="20" height="15" rx="4" fill="#ffb74d" stroke="#c47600" stroke-width="2" />
                <line x1="45" y1="25" x2="45" y2="15" stroke="#0f4b8a" stroke-width="4" />
            </svg>
        </div>
        <div class="call-number">112 / 101</div>
        <div style="font-weight:700; color:#022b49;">ВЫЗОВ ПОЖАРНЫХ</div>
    </div>
    <div style="text-align: center; background: #d0e2f2; border-radius: 40px; padding: 8px; font-weight: 600;">
        ⚡ 8. Вызвать охрану! Не снимать полотно до прибытия! ⚡
    </div>

    <!-- примечание Б3: объединение 1-2, 4-5 выполнено -->
    <div class="footnote">
        ✅ <strong>Б3 выполнено:</strong> пиктограммы 1-2 (подготовка/щит) и 4-5 (накрытие+прижатие) объединены, 
        понятность сохранена. Последовательность 3 → (4-5) → 6 → (запрет 7) → 8 обеспечивает правильное использование полотна.
    </div>
</div>
</body>
</html>
