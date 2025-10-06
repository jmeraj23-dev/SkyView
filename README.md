<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>استودیو نقاشی حرفه‌ای</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #4361ee;
            --secondary: #3a0ca3;
            --accent: #f72585;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #4cc9f0;
            --warning: #f8961e;
            --danger: #e63946;
            --background: #0f172a;
            --surface: #1e293b;
        }

        body {
            background: var(--background);
            min-height: 100vh;
            color: white;
            overflow: hidden;
        }

        .app-container {
            display: flex;
            flex-direction: column;
            height: 100vh;
            padding: 10px;
            gap: 10px;
        }

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
            background: var(--surface);
            border-radius: 15px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        }

        .app-title {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--success);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .action-buttons {
            display: flex;
            gap: 12px;
        }

        .action-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 10px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.95rem;
        }

        .action-btn.save {
            background: var(--success);
            color: white;
        }

        .action-btn.clear {
            background: var(--danger);
            color: white;
        }

        .action-btn.undo {
            background: var(--warning);
            color: white;
        }

        .action-btn.redo {
            background: var(--accent);
            color: white;
        }

        .action-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
        }

        .main-content {
            display: flex;
            flex: 1;
            gap: 15px;
            min-height: 0;
        }

        .tools-panel {
            width: 280px;
            background: var(--surface);
            border-radius: 15px;
            padding: 20px;
            display: flex;
            flex-direction: column;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
            overflow-y: auto;
        }

        .panel-title {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--success);
            margin-bottom: 20px;
            text-align: center;
            padding-bottom: 12px;
            border-bottom: 2px solid var(--primary);
        }

        .tool-section {
            margin-bottom: 25px;
            background: rgba(255, 255, 255, 0.05);
            padding: 15px;
            border-radius: 12px;
        }

        .section-title {
            font-size: 1rem;
            font-weight: 600;
            color: var(--success);
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .color-options {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 15px;
        }

        .color-option {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            border: 2px solid transparent;
        }

        .color-option:hover {
            transform: scale(1.15);
            box-shadow: 0 0 12px rgba(255, 255, 255, 0.3);
        }

        .color-option.active {
            border: 2px solid white;
            transform: scale(1.15);
        }

        .custom-color {
            width: 100%;
            height: 40px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            margin-top: 10px;
            background: rgba(255, 255, 255, 0.1);
        }

        .tool-options {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .tool-btn {
            flex: 1;
            min-width: 60px;
            padding: 12px 8px;
            border: none;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.08);
            color: white;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
        }

        .tool-btn:hover {
            background: rgba(255, 255, 255, 0.15);
            transform: translateY(-3px);
        }

        .tool-btn.active {
            background: var(--primary);
            color: white;
            transform: translateY(-3px);
            box-shadow: 0 4px 8px rgba(67, 97, 238, 0.4);
        }

        .tool-icon {
            font-size: 1.3rem;
        }

        .slider-container {
            margin: 15px 0;
        }

        .slider-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            color: #ccc;
            font-size: 0.9rem;
        }

        .slider {
            width: 100%;
            height: 8px;
            -webkit-appearance: none;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 4px;
            outline: none;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: var(--primary);
            cursor: pointer;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.5);
            transition: all 0.2s;
        }

        .slider::-webkit-slider-thumb:hover {
            transform: scale(1.2);
        }

        .sticker-options {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .sticker-btn {
            width: 50px;
            height: 50px;
            border: none;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.08);
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1.5rem;
        }

        .sticker-btn:hover {
            background: rgba(255, 255, 255, 0.15);
            transform: scale(1.1);
        }

        .sticker-btn.active {
            background: var(--primary);
            transform: scale(1.1);
            box-shadow: 0 4px 8px rgba(67, 97, 238, 0.4);
        }

        .filter-options {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .filter-btn {
            flex: 1;
            padding: 10px;
            border: none;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.08);
            color: white;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 0.85rem;
        }

        .filter-btn:hover {
            background: rgba(255, 255, 255, 0.15);
        }

        .canvas-area {
            flex: 1;
            display: flex;
            flex-direction: column;
            background: var(--surface);
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        }

        .canvas-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .canvas-title {
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--success);
        }

        .canvas-controls {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .zoom-controls {
            display: flex;
            gap: 8px;
            align-items: center;
            background: rgba(255, 255, 255, 0.08);
            padding: 8px 12px;
            border-radius: 8px;
        }

        .zoom-btn {
            background: none;
            border: none;
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
            padding: 4px 8px;
            border-radius: 4px;
            transition: background 0.2s;
        }

        .zoom-btn:hover {
            background: rgba(255, 255, 255, 0.1);
        }

        .zoom-level {
            font-size: 0.9rem;
            min-width: 40px;
            text-align: center;
        }

        .canvas-wrapper {
            flex: 1;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 12px;
            overflow: hidden;
            position: relative;
            box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.5);
        }

        #paintCanvas {
            width: 100%;
            height: 100%;
            display: block;
            cursor: crosshair;
            background: white;
        }

        .status-bar {
            display: flex;
            justify-content: space-between;
            margin-top: 15px;
            color: #ccc;
            font-size: 0.9rem;
            background: rgba(255, 255, 255, 0.05);
            padding: 10px 15px;
            border-radius: 8px;
        }

        .status-item {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .layers-panel {
            width: 250px;
            background: var(--surface);
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
            display: flex;
            flex-direction: column;
        }

        .layer-item {
            display: flex;
            align-items: center;
            padding: 12px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 8px;
            margin-bottom: 8px;
            transition: background 0.2s;
            cursor: pointer;
        }

        .layer-item:hover {
            background: rgba(255, 255, 255, 0.1);
        }

        .layer-item.active {
            background: rgba(67, 97, 238, 0.2);
            border: 1px solid var(--primary);
        }

        .layer-preview {
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 4px;
            margin-left: 10px;
        }

        .layer-name {
            flex: 1;
            font-size: 0.9rem;
        }

        .layer-controls {
            display: flex;
            gap: 5px;
        }

        .layer-btn {
            background: none;
            border: none;
            color: #ccc;
            cursor: pointer;
            padding: 4px;
            border-radius: 4px;
            transition: color 0.2s;
        }

        .layer-btn:hover {
            color: white;
        }

        @media (max-width: 1200px) {
            .layers-panel {
                display: none;
            }
        }

        @media (max-width: 900px) {
            .main-content {
                flex-direction: column;
            }
            
            .tools-panel {
                width: 100%;
                max-height: 300px;
            }
            
            .tool-options {
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <header class="header">
            <h1 class="app-title">
                <i class="fas fa-palette"></i>
                استودیو نقاشی حرفه‌ای
            </h1>
            <div class="action-buttons">
                <button class="action-btn undo" id="undoBtn">
                    <i class="fas fa-undo"></i>
                    بازگشت
                </button>
                <button class="action-btn redo" id="redoBtn">
                    <i class="fas fa-redo"></i>
                    بازگشت به جلو
                </button>
                <button class="action-btn clear" id="clearBtn">
                    <i class="fas fa-trash"></i>
                    پاک کردن
                </button>
                <button class="action-btn save" id="saveBtn">
                    <i class="fas fa-save"></i>
                    ذخیره نقاشی
                </button>
            </div>
        </header>

        <div class="main-content">
            <div class="tools-panel">
                <h2 class="panel-title">ابزارهای نقاشی</h2>
                
                <div class="tool-section">
                    <h3 class="section-title">
                        <i class="fas fa-fill-drip"></i>
                        رنگ‌ها
                    </h3>
                    <div class="color-options">
                        <div class="color-option active" style="background-color: #000000;" data-color="#000000"></div>
                        <div class="color-option" style="background-color: #ff0000;" data-color="#ff0000"></div>
                        <div class="color-option" style="background-color: #0000ff;" data-color="#0000ff"></div>
                        <div class="color-option" style="background-color: #008000;" data-color="#008000"></div>
                        <div class="color-option" style="background-color: #ffff00;" data-color="#ffff00"></div>
                        <div class="color-option" style="background-color: #ff00ff;" data-color="#ff00ff"></div>
                        <div class="color-option" style="background-color: #ffa500;" data-color="#ffa500"></div>
                        <div class="color-option" style="background-color: #ffffff; border: 1px solid #ccc;" data-color="#ffffff"></div>
                    </div>
                    <input type="color" class="custom-color" id="customColor" value="#000000">
                </div>
                
                <div class="tool-section">
                    <h3 class="section-title">
                        <i class="fas fa-paint-brush"></i>
                        ابزارها
                    </h3>
                    <div class="tool-options">
                        <button class="tool-btn active" data-tool="pen">
                            <i class="fas fa-pen tool-icon"></i>
                            <span>قلم</span>
                        </button>
                        <button class="tool-btn" data-tool="brush">
                            <i class="fas fa-paint-brush tool-icon"></i>
                            <span>قلمو</span>
                        </button>
                        <button class="tool-btn" data-tool="eraser">
                            <i class="fas fa-eraser tool-icon"></i>
                            <span>پاک‌کن</span>
                        </button>
                        <button class="tool-btn" data-tool="spray">
                            <i class="fas fa-spray-can tool-icon"></i>
                            <span>اسپری</span>
                        </button>
                    </div>
                </div>
                
                <div class="tool-section">
                    <h3 class="section-title">
                        <i class="fas fa-shapes"></i>
                        شکل‌های آماده
                    </h3>
                    <div class="tool-options">
                        <button class="tool-btn" data-shape="line">
                            <i class="fas fa-grip-lines tool-icon"></i>
                            <span>خط</span>
                        </button>
                        <button class="tool-btn" data-shape="rectangle">
                            <i class="fas fa-square tool-icon"></i>
                            <span>مستطیل</span>
                        </button>
                        <button class="tool-btn" data-shape="circle">
                            <i class="fas fa-circle tool-icon"></i>
                            <span>دایره</span>
                        </button>
                        <button class="tool-btn" data-shape="triangle">
                            <i class="fas fa-play tool-icon"></i>
                            <span>مثلث</span>
                        </button>
                    </div>
                </div>
                
                <div class="tool-section">
                    <h3 class="section-title">
                        <i class="fas fa-smile"></i>
                        شکلک‌های آماده
                    </h3>
                    <div class="sticker-options">
                        <button class="sticker-btn" data-sticker="😀">😀</button>
                        <button class="sticker-btn" data-sticker="❤️">❤️</button>
                        <button class="sticker-btn" data-sticker="⭐">⭐</button>
                        <button class="sticker-btn" data-sticker="🎨">🎨</button>
                        <button class="sticker-btn" data-sticker="🚀">🚀</button>
                        <button class="sticker-btn" data-sticker="🌈">🌈</button>
                        <button class="sticker-btn" data-sticker="🎵">🎵</button>
                        <button class="sticker-btn" data-sticker="📷">📷</button>
                    </div>
                </div>
                
                <div class="tool-section">
                    <h3 class="section-title">
                        <i class="fas fa-sliders-h"></i>
                        تنظیمات
                    </h3>
                    <div class="slider-container">
                        <div class="slider-label">
                            <span>اندازه قلم:</span>
                            <span id="brushSizeValue">5px</span>
                        </div>
                        <input type="range" min="1" max="50" value="5" class="slider" id="brushSize">
                    </div>
                    
                    <div class="slider-container">
                        <div class="slider-label">
                            <span>شفافیت:</span>
                            <span id="opacityValue">100%</span>
                        </div>
                        <input type="range" min="1" max="100" value="100" class="slider" id="opacity">
                    </div>
                </div>
                
                <div class="tool-section">
                    <h3 class="section-title">
                        <i class="fas fa-magic"></i>
                        فیلترها
                    </h3>
                    <div class="filter-options">
                        <button class="filter-btn" data-filter="grayscale">سیاه و سفید</button>
                        <button class="filter-btn" data-filter="sepia">سپیا</button>
                        <button class="filter-btn" data-filter="invert">معکوس</button>
                    </div>
                </div>
            </div>
            
            <div class="canvas-area">
                <div class="canvas-header">
                    <h2 class="canvas-title">بوم نقاشی</h2>
                    <div class="canvas-controls">
                        <div class="zoom-controls">
                            <button class="zoom-btn" id="zoomOut">−</button>
                            <span class="zoom-level" id="zoomLevel">100%</span>
                            <b