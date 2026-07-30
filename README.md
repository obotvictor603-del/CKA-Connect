<!DOCTYPE html>
<html data-theme="dark" lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="theme-color" content="#0a0a0a">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="description" content="CKA Connect - Officially associated with CKA International School">
    <title>CKA Connect</title>
    <link rel="icon" type="image/png" href="https://i.imgur.com/6FxkQ8r.png">
    <link rel="apple-touch-icon" href="https://i.imgur.com/6FxkQ8r.png">
    <meta name="google-site-verification" content="Wa7sO94Sc1HMG6OAX83yLdzZ7xJZjWw75JK5vs2-CqY">
    <link rel="manifest" href="./manifest.json">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-auth-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-messaging-compat.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <script src="https://cdn.jsdelivr.net/npm/date-fns@2.30.0/umd/index.min.js"></script>
    <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
    <script src="/socket.io/socket.io.js"></script>
    <script>
        if (typeof io === 'undefined') {
          document.write('<script src="https://cdn.socket.io/4.7.2/socket.io.min.js"><\/script>');
        }
    </script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
    <link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Quicksand:wght@400;600;700&family=JetBrains+Mono:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&family=DM+Sans:wght@300;400;500;600;700&family=Montserrat:wght@200;300;400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://unpkg.com/lucide@latest"></script>
    <script src="https://code.iconify.design/iconify-icon/1.0.7/iconify-icon.min.js"></script>
    <style>
        :root {
            --bg-primary: #0a0a0a;
            --bg-secondary: #111111;
            --bg-card: #141414;
            --bg-hover: #1a1a1a;
            --text-primary: #ffffff;
            --text-secondary: #a0a0a0;
            --text-muted: #666666;
            --border: rgba(255, 255, 255, 0.08);
            --border-hover: rgba(255, 255, 255, 0.2);
            --accent: #ffffff;
            --accent-hover: #e0e0e0;
            --success: #4ade80;
            --warning: #fbbf24;
            --danger: #f87171;
            --info: #60a5fa;
            --safe-area-bottom: env(safe-area-inset-bottom, 0px);
        }

        [data-theme="light"] {
            --bg-primary: #f5f5f5;
            --bg-secondary: #ffffff;
            --bg-card: #ffffff;
            --bg-hover: #f0f0f0;
            --text-primary: #1a1a1a;
            --text-secondary: #4a4a4a;
            --text-muted: #888888;
            --border: rgba(0, 0, 0, 0.1);
            --border-hover: rgba(0, 0, 0, 0.2);
            --accent: #2563eb;
            --accent-hover: #1d4ed8;
            --success: #16a34a;
            --warning: #d97706;
            --danger: #dc2626;
            --info: #0891b2;
        }

        * {
            font-family: 'Inter', sans-serif;
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }

        h1,
        h2,
        h3,
        .font-mono {
            font-family: 'JetBrains Mono', monospace;
        }

        body {
            background-color: var(--bg-primary);
            color: var(--text-primary);
            overflow-x: hidden;
            min-height: 100vh;
            transition: background-color 0.3s ease, color 0.3s ease;
            position: relative;
            touch-action: manipulation;
            -webkit-overflow-scrolling: touch;
        }

        .animated-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
            overflow: hidden;
        }

        .gradient-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            background: linear-gradient(-45deg, #1e1b4b, #312e81, #4338ca, #6366f1);
            background-size: 400% 400%;
            animation: gradientShift 15s ease infinite;
        }

        @keyframes gradientShift {
            0% {
                background-position: 0% 50%;
            }

            50% {
                background-position: 100% 50%;
            }

            100% {
                background-position: 0% 50%;
            }
        }

        .bubble {
            position: absolute;
            border-radius: 50%;
            opacity: 0.6;
            animation: bubbleFloat 15s infinite;
            bottom: -100px;
        }

        @keyframes bubbleFloat {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 0.6;
            }

            100% {
                transform: translateY(-120vh) rotate(720deg);
                opacity: 0;
            }
        }

        #pixelCanvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
        }

        .glass-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            box-shadow: 0 4px 24px rgba(0, 0, 0, 0.2);
            transition: all 0.2s ease;
            backdrop-filter: blur(10px);
        }

        .glass-card:hover {
            border-color: var(--border-hover);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
        }

        .btn-bubble {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            color: var(--text-primary);
            border-radius: 9999px;
            padding: 12px 24px;
            font-weight: 500;
            transition: all 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
            user-select: none;
            min-height: 44px;
            touch-action: manipulation;
        }

        .btn-bubble:hover {
            background: var(--bg-hover);
            border-color: var(--text-primary);
            transform: translateY(-2px);
        }

        .btn-bubble-primary {
            background: var(--accent);
            color: var(--bg-primary);
            border-color: var(--accent);
        }

        .btn-bubble-primary:hover {
            background: var(--accent-hover);
        }

        .btn-bubble-small {
            padding: 8px 16px;
            font-size: 0.875rem;
            min-height: 44px;
        }

        .btn-icon {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            color: var(--text-primary);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s;
            min-height: 40px;
            min-width: 40px;
        }

        .btn-icon:hover {
            background: var(--bg-hover);
            border-color: var(--text-primary);
        }

        .theme-switcher-container {
            position: fixed;
            bottom: calc(24px + var(--safe-area-bottom));
            right: 24px;
            z-index: 999;
            transition: bottom 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        .theme-toggle-btn {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            color: var(--text-primary);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: grab;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            user-select: none;
            -webkit-user-select: none;
            touch-action: pan-y;
            min-height: 48px;
            min-width: 48px;
        }

        .theme-toggle-btn:active {
            cursor: grabbing;
        }

        .theme-toggle-btn:hover {
            border-color: var(--text-primary);
        }

        .theme-toggle-btn:hover .sun-icon {
            transform: rotate(360deg);
        }

        .sun-icon {
            width: 24px;
            height: 24px;
            transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
            pointer-events: none;
        }

        .theme-dropdown {
            position: absolute;
            bottom: 100%;
            right: 0;
            margin-bottom: 12px;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 8px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
            min-width: 220px;
            opacity: 0;
            visibility: hidden;
            transform: translateY(10px);
            transition: all 0.2s ease;
            z-index: 1000;
            max-height: 300px;
            overflow-y: auto;
        }

        .theme-dropdown.active {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .theme-option {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 16px;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.2s ease;
            color: var(--text-primary);
            min-height: 44px;
            touch-action: manipulation;
        }

        .theme-option:hover {
            background: var(--bg-hover);
        }

        .theme-option.active {
            background: var(--accent);
            color: var(--bg-primary);
            border: 1px solid var(--accent);
        }

        .theme-icon {
            width: 24px;
            height: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .theme-preview {
            width: 32px;
            height: 20px;
            border-radius: 6px;
            border: 1px solid var(--border);
        }

        .theme-preview.light {
            background: linear-gradient(135deg, #f5f5f5 50%, #ffffff 50%);
        }

        .theme-preview.dark {
            background: linear-gradient(135deg, #0a0a0a 50%, #111111 50%);
        }

        .theme-preview.custom {
            background: linear-gradient(135deg, #1e1b4b 50%, #312e81 50%);
        }

        .color-picker-modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s ease;
            padding: 20px;
        }

        .color-picker-modal.active {
            opacity: 1;
            visibility: visible;
        }

        .color-picker-window {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 24px;
            width: 100%;
            max-width: 450px;
            max-height: 90vh;
            overflow-y: auto;
        }

        .color-picker-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 12px;
            border-bottom: 1px solid var(--border);
        }

        .color-picker-title {
            font-size: 18px;
            font-weight: 600;
            color: var(--text-primary);
        }

        .color-picker-close {
            background: none;
            border: none;
            color: var(--text-secondary);
            font-size: 24px;
            cursor: pointer;
            width: 32px;
            height: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 6px;
            min-height: 44px;
            min-width: 44px;
            touch-action: manipulation;
        }

        .color-picker-close:hover {
            background: var(--bg-hover);
            color: var(--text-primary);
        }

        .gradient-presets {
            margin-bottom: 20px;
        }

        .gradient-presets h4 {
            color: var(--text-secondary);
            font-size: 12px;
            text-transform: uppercase;
            margin-bottom: 12px;
            letter-spacing: 0.5px;
        }

        .gradient-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        .gradient-option {
            padding: 10px 16px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.2s;
            color: white;
            font-weight: 500;
            font-size: 14px;
            border: 2px solid transparent;
            min-height: 44px;
            touch-action: manipulation;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .gradient-option:hover {
            transform: scale(1.02);
            border-color: rgba(255, 255, 255, 0.5);
        }

        .gradient-option.active {
            border-color: white;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        }

        .color-spectrum {
            width: 100%;
            height: 200px;
            background: linear-gradient(to right, #ff0000, #ffff00, #00ff00, #00ffff, #0000ff, #ff00ff, #ff0000);
            border-radius: 8px;
            margin-bottom: 16px;
            cursor: crosshair;
            border: 1px solid var(--border);
            touch-action: none;
        }

        .color-spectrum-slider {
            width: 100%;
            height: 16px;
            background: linear-gradient(to bottom, #000000, #ffffff);
            border-radius: 8px;
            margin-bottom: 20px;
            cursor: pointer;
            border: 1px solid var(--border);
            min-height: 44px;
            touch-action: manipulation;
        }

        .color-values {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            margin-bottom: 20px;
        }

        .color-input-group {
            display: flex;
            flex-direction: column;
            gap: 4px;
        }

        .color-input-group label {
            font-size: 12px;
            color: var(--text-secondary);
            text-transform: uppercase;
        }

        .color-input-group input {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            color: var(--text-primary);
            padding: 12px;
            border-radius: 6px;
            font-size: 16px;
            min-height: 44px;
            touch-action: manipulation;
        }

        .color-preview-box {
            width: 100%;
            height: 60px;
            border-radius: 8px;
            border: 1px solid var(--border);
            margin-bottom: 20px;
        }

        .color-picker-actions {
            display: flex;
            gap: 12px;
        }

        .color-picker-actions button {
            flex: 1;
            padding: 12px;
            border-radius: 8px;
            border: none;
            font-weight: 500;
            cursor: pointer;
            min-height: 44px;
            touch-action: manipulation;
        }

        .btn-cancel {
            background: var(--bg-secondary);
            border: 1px solid var(--border) !important;
            color: var(--text-primary);
        }

        .btn-apply {
            background: var(--accent);
            color: var(--bg-primary);
        }

        .btn-neon {
            background: var(--accent);
            color: var(--bg-primary);
            font-weight: 600;
            border: none;
            border-radius: 8px;
            padding: 12px 24px;
            transition: all 0.2s;
            cursor: pointer;
            min-height: 44px;
            touch-action: manipulation;
        }

        .btn-neon:hover {
            background: var(--accent-hover);
            transform: translateY(-1px);
        }

        .btn-danger:hover {
            background: rgba(248, 113, 113, 0.25);
        }

        .type-bubble {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 12px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
            color: var(--text-secondary);
        }

        .type-bubble:hover {
            background: var(--bg-hover);
            border-color: var(--text-primary);
            transform: translateY(-2px);
        }

        .type-bubble.active {
            background: var(--accent);
            color: var(--bg-primary);
            border-color: var(--accent);
            box-shadow: 0 4px 12px rgba(255, 255, 255, 0.2);
        }

        .type-bubble.active .type-emoji {
            transform: scale(1.2);
        }

        .type-emoji {
            font-size: 24px;
            transition: transform 0.2s ease;
        }

        .input-neon {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            color: var(--text-primary);
            border-radius: 8px;
            padding: 12px 14px;
            width: 100%;
            transition: all 0.2s;
            font-size: 16px;
            min-height: 44px;
            touch-action: manipulation;
        }

        .input-neon:focus {
            border-color: var(--accent);
            outline: none;
            box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.1);
        }

        .input-error {
            border-color: var(--danger) !important;
            animation: shake 0.3s;
        }

        @keyframes shake {

            0%,
            100% {
                transform: translateX(0);
            }

            25% {
                transform: translateX(-4px);
            }

            75% {
                transform: translateX(4px);
            }
        }

        .auth-tab {
            cursor: pointer;
            padding: 12px 0;
            flex: 1;
            text-align: center;
            font-weight: 500;
            color: var(--text-muted);
            border-bottom: 2px solid transparent;
            transition: all 0.2s;
            min-height: 44px;
            touch-action: manipulation;
        }

        .auth-tab.active {
            color: var(--text-primary);
            border-bottom-color: var(--text-primary);
        }

        .badge {
            padding: 4px 12px;
            border-radius: 9999px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            display: inline-flex;
            align-items: center;
            gap: 4px;
        }

        .badge-open {
            background: rgba(74, 222, 128, 0.15);
            color: var(--success);
            border: 1px solid var(--success);
        }

        .badge-urgent {
            background: rgba(248, 113, 113, 0.15);
            color: var(--danger);
            border: 1px solid var(--danger);
        }

        .badge-resolved {
            background: rgba(74, 222, 128, 0.25);
            color: var(--success);
            border: 1px solid var(--success);
        }

        .skeleton {
            background: linear-gradient(90deg, var(--bg-secondary) 25%, var(--bg-hover) 50%, var(--bg-secondary) 75%);
            background-size: 200% 100%;
            animation: skeleton-loading 1.5s infinite;
            border-radius: 4px;
        }

        @keyframes skeleton-loading {
            0% {
                background-position: 200% 0;
            }

            100% {
                background-position: -200% 0;
            }
        }

        .mobile-nav-open {
            transform: translateX(0) !important;
        }

        .mobile-nav {
            transition: transform 0.3s ease;
        }

        .nav-btn {
            cursor: pointer;
            transition: all 0.2s;
            min-height: 44px;
            touch-action: manipulation;
        }

        .nav-btn:hover {
            background: var(--bg-hover);
        }

        .nav-btn.active {
            background: var(--bg-hover);
            border-left: 2px solid var(--text-primary);
        }

        .emoji {
            font-size: 20px;
            display: inline-block;
            vertical-align: middle;
        }

        .floating-actions {
            position: fixed;
            bottom: calc(24px + var(--safe-area-bottom));
            right: 24px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            z-index: 998;
            pointer-events: none;
        }

        .floating-actions>* {
            pointer-events: auto;
        }

        .fab-button {
            width: 56px;
            height: 56px;
            border-radius: 50%;
            background: var(--accent);
            color: var(--bg-primary);
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
            transition: transform 0.2s ease;
            font-size: 24px;
            user-select: none;
            -webkit-user-select: none;
            min-height: 56px;
            min-width: 56px;
            touch-action: manipulation;
        }

        .fab-button:active {
            transform: scale(0.95);
        }

        .fab-button.dragging {
            opacity: 0.8;
            transform: scale(1.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.5);
            z-index: 10000;
            cursor: grabbing;
        }

        .fab-button:hover {
            transform: translateY(-4px) scale(1.05);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
        }

        .fab-button:hover .sun-icon {
            transform: rotate(360deg);
        }

        @media (max-width: 768px) {
            .floating-actions {
                bottom: calc(80px + var(--safe-area-bottom));
                right: 16px;
                gap: 16px;
            }

            .fab-button {
                width: 52px;
                height: 52px;
                font-size: 22px;
            }

            .ai-input-container {
                padding-bottom: calc(90px + var(--safe-area-bottom));
            }

            .chat-bubble-other,
            .chat-bubble-user {
                max-width: 90%;
                font-size: 14px;
                padding: 12px 16px;
            }

            .btn-bubble,
            .input-neon,
            .nav-btn {
                min-height: 48px;
            }

            input,
            textarea,
            select {
                font-size: 16px !important;
            }

            .theme-switcher-container {
                right: 16px !important;
                bottom: calc(140px + var(--safe-area-bottom)) !important;
            }

            .admin-btn {
                bottom: calc(16px + var(--safe-area-bottom)) !important;
                left: 16px !important;
            }

            .glass-card {
                margin: 0 12px;
            }

            .mobile-hide {
                display: none !important;
            }

            .mobile-stack {
                flex-direction: column !important;
            }

            .mobile-full {
                width: 100% !important;
            }

            h1 {
                font-size: 1.5rem !important;
            }

            h2 {
                font-size: 1.25rem !important;
            }

            .grid {
                grid-template-columns: 1fr !important;
            }
        }

        .theme-toggle-btn.dragging {
            opacity: 0.9;
            box-shadow: 0 0 0 3px var(--accent), 0 8px 25px rgba(0, 0, 0, 0.5);
        }

        @keyframes bounceBack {
            0% {
                transform: translateX(0);
            }

            30% {
                transform: translateX(-30px);
            }

            60% {
                transform: translateX(15px);
            }

            80% {
                transform: translateX(-5px);
            }

            100% {
                transform: translateX(0);
            }
        }

        .theme-switcher-container.bounce {
            animation: bounceBack 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
        }

        .user-info-bottom {
            margin-top: auto;
            padding: 12px;
            border-top: 1px solid var(--border);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .admin-btn {
            position: fixed;
            bottom: calc(24px + var(--safe-area-bottom));
            left: 24px;
            width: 56px;
            height: 56px;
            border-radius: 50%;
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
            color: white;
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(245, 158, 11, 0.4);
            transition: all 0.3s ease;
            font-size: 24px;
            z-index: 997;
            user-select: none;
            min-height: 56px;
            min-width: 56px;
            touch-action: manipulation;
        }

        .admin-btn:hover {
            transform: translateY(-4px) scale(1.05);
            box-shadow: 0 8px 20px rgba(245, 158, 11, 0.5);
        }

        .admin-btn.hidden {
            display: none;
        }

        .admin-password-modal,
        .admin-login-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            padding: 20px;
        }

        .admin-password-modal.active,
        .admin-login-screen.active {
            display: flex;
        }

        .admin-password-window {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 32px;
            width: 100%;
            max-width: 400px;
            text-align: center;
            max-height: 90vh;
            overflow-y: auto;
        }

        .admin-password-input {
            width: 100%;
            padding: 12px 16px;
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            color: var(--text-primary);
            border-radius: 8px;
            margin-bottom: 16px;
            font-size: 16px;
            min-height: 44px;
            touch-action: manipulation;
        }

        .admin-password-actions {
            display: flex;
            gap: 12px;
        }

        .admin-password-actions button {
            flex: 1;
            padding: 12px;
            border-radius: 8px;
            border: none;
            font-weight: 500;
            cursor: pointer;
            min-height: 44px;
            touch-action: manipulation;
        }

        #aiModal {
            position: fixed;
            top: 0;
            right: 0;
            width: 420px;
            max-width: 100%;
            height: 100vh;
            background: rgba(0, 0, 0, 0.1);
            backdrop-filter: blur(6px);
            display: flex;
            justify-content: flex-end;
            transition: transform 0.25s ease, opacity 0.25s ease;
        }

        #aiModal.hidden {
            transform: translateX(100%);
            opacity: 0;
            pointer-events: none;
        }

        #aiModal:not(.hidden) {
            transform: translateX(0);
            opacity: 1;
            pointer-events: auto;
        }

        #aiModal .glass-card {
            width: 100%;
            height: 100%;
            border-radius: 0 0 0 24px;
            border-left: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: -10px 0 40px rgba(0, 0, 0, 0.25);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            background: var(--bg-card);
        }

        @media (max-width: 768px) {
            #aiModal {
                width: 100%;
            }

            #aiModal .glass-card {
                border-radius: 0;
            }
        }

        .ai-header {
            padding: 20px 24px;
            background: rgba(255, 255, 255, 0.03);
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .ai-header-info {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .ai-avatar {
            width: 40px;
            height: 40px;
            border-radius: 12px;
            background: linear-gradient(135deg, #6366f1 0%, #a855f7 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
        }

        .ai-title-container h3 {
            font-size: 16px;
            font-weight: 600;
            color: var(--text-primary);
            margin: 0;
        }

        .ai-status {
            font-size: 12px;
            color: var(--success);
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .ai-status::before {
            content: '';
            width: 6px;
            height: 6px;
            background: var(--success);
            border-radius: 50%;
            display: inline-block;
            box-shadow: 0 0 8px var(--success);
        }

        #aiChatMessages {
            flex: 1;
            padding: 24px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 20px;
            background: radial-gradient(circle at top right, rgba(99, 102, 241, 0.05), transparent);
            -webkit-overflow-scrolling: touch;
        }

        .chat-bubble-other,
        .chat-bubble-user {
            max-width: 85%;
            padding: 14px 18px;
            font-size: 14.5px;
            line-height: 1.6;
            position: relative;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
        }

        .chat-bubble-user {
            background: linear-gradient(135deg, var(--accent) 0%, #4f46e5 100%);
            color: var(--bg-primary);
            /* Default to background color which should contrast well with accent */
            border-radius: 20px 20px 4px 20px;
            align-self: flex-end;
            border: none;
        }

        [data-theme="dark"] .chat-bubble-user {
            color: #ffffff;
            /* Keep white for dark theme default */
        }

        .chat-bubble-other {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 4px 20px 20px 20px;
            align-self: flex-start;
            color: var(--text-primary);
        }

        .ai-input-container {
            padding: 20px 24px;
            background: rgba(255, 255, 255, 0.02);
            border-top: 1px solid var(--border);
        }

        .ai-input-wrapper {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 6px 6px 6px 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            transition: all 0.3s ease;
        }

        .ai-input-wrapper:focus-within {
            border-color: var(--accent);
            box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1);
            background: var(--bg-hover);
        }

        #aiInput {
            flex: 1;
            background: transparent;
            border: none;
            color: var(--text-primary);
            font-size: 16px;
            padding: 10px 0;
            outline: none;
            min-height: 44px;
        }

        .ai-send-btn {
            width: 44px;
            height: 44px;
            border-radius: 12px;
            background: var(--accent);
            color: white;
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s;
            min-height: 44px;
            min-width: 44px;
            touch-action: manipulation;
        }

        .ai-send-btn:hover {
            transform: scale(1.05);
            background: #4338ca;
        }

        .ai-close-btn {
            color: var(--text-secondary);
            background: transparent;
            border: none;
            font-size: 20px;
            cursor: pointer;
            padding: 8px;
            border-radius: 50%;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 44px;
            min-width: 44px;
            touch-action: manipulation;
        }

        .ai-close-btn:hover {
            background: rgba(255, 255, 255, 0.05);
            color: var(--text-primary);
        }

        .quick-questions {
            display: none !important;
        }

        .typing-indicator {
            align-self: flex-start;
            margin-left: 4px;
        }

        @keyframes typing {

            0%,
            60%,
            100% {
                transform: translateY(0);
            }

            30% {
                transform: translateY(-4px);
            }
        }

        .chat-message {
            word-wrap: break-word;
            line-height: 1.5;
        }

        .chat-message a {
            color: var(--info);
            text-decoration: underline;
        }

        .chat-message strong {
            color: var(--text-primary);
            font-weight: 600;
        }

        .download-modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.85);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 10000;
            padding: 20px;
        }

        .download-modal.active {
            display: flex;
        }

        .download-window {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 32px;
            width: 100%;
            max-width: 520px;
            text-align: center;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
            max-height: 90vh;
            overflow-y: auto;
        }

        .download-window h3 {
            font-size: 22px;
            margin-bottom: 8px;
            color: var(--text-primary);
        }

        .download-window p {
            color: var(--text-secondary);
            margin-bottom: 24px;
            font-size: 14px;
            line-height: 1.5;
        }

        .download-options {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .download-option-btn {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            color: var(--text-primary);
            padding: 14px 20px;
            border-radius: 12px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            gap: 12px;
            text-align: left;
            min-height: 44px;
            touch-action: manipulation;
        }

        .download-option-btn:hover {
            background: var(--bg-hover);
            border-color: var(--text-primary);
            transform: translateY(-2px);
        }

        .download-option-btn.primary {
            background: var(--accent);
            color: var(--bg-primary);
            border-color: var(--accent);
        }

        .download-option-btn.primary:hover {
            background: var(--accent-hover);
        }

        .download-option-icon {
            font-size: 24px;
        }

        .download-hint {
            margin-top: 16px;
            padding: 12px;
            background: var(--bg-hover);
            border-radius: 8px;
            font-size: 12px;
            color: var(--text-muted);
            text-align: left;
        }

        #installPrompt {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%) translateY(-100px);
            background: var(--bg-card);
            border: 1px solid var(--accent);
            padding: 12px 24px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            gap: 16px;
            z-index: 10001;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            opacity: 0;
            visibility: hidden;
            max-width: 90%;
        }

        #installPrompt.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
            visibility: visible;
        }

        #installPrompt span {
            font-size: 14px;
            font-weight: 500;
            color: var(--text-primary);
        }

        #installPrompt .btn-bubble-small {
            padding: 6px 16px;
            font-size: 12px;
            min-height: 36px;
        }

        .message-actions-menu {
            position: fixed;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 8px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
            min-width: 200px;
            z-index: 1000;
            opacity: 0;
            visibility: hidden;
            transform: translateY(10px);
            transition: all 0.2s ease;
        }

        .message-actions-menu.active {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .message-actions-row {
            position: absolute;
            top: 8px;
            right: 8px;
            display: flex;
            align-items: center;
            gap: 6px;
            padding: 4px;
            border-radius: 9999px;
            background: rgba(0, 0, 0, 0.25);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.12);
            opacity: 0;
            visibility: hidden;
            transform: translateX(8px);
            transition: all 0.18s ease;
            pointer-events: none;
        }

        .chat-bubble-user:hover .message-actions-row,
        .chat-bubble-other:hover .message-actions-row,
        .chat-bubble-user:focus-within .message-actions-row,
        .chat-bubble-other:focus-within .message-actions-row {
            opacity: 1;
            visibility: visible;
            transform: translateX(0);
            pointer-events: auto;
        }

        .message-action-icon-btn {
            width: 28px;
            height: 28px;
            border-radius: 9999px;
            border: none;
            background: rgba(255, 255, 255, 0.1);
            color: inherit;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: transform 0.15s ease, background 0.15s ease;
            font-size: 14px;
        }

        .message-action-icon-btn:hover {
            transform: translateY(-1px);
            background: rgba(255, 255, 255, 0.16);
        }

        .message-action-icon-btn.danger {
            background: rgba(239, 68, 68, 0.18);
        }

        .message-action-icon-btn.danger:hover {
            background: rgba(239, 68, 68, 0.28);
        }

        .message-reply-quote {
            padding: 8px 10px;
            border-left: 3px solid rgba(255, 255, 255, 0.45);
            background: rgba(255, 255, 255, 0.08);
            border-radius: 10px;
            margin-bottom: 8px;
        }

        .chat-bubble-other .message-reply-quote {
            border-left-color: var(--accent);
            background: rgba(99, 102, 241, 0.08);
        }

        .message-reactions {
            margin-top: 6px;
            display: inline-flex;
            gap: 6px;
            flex-wrap: wrap;
        }

        .reaction-chip {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 2px 8px;
            border-radius: 9999px;
            background: rgba(255, 255, 255, 0.12);
            border: 1px solid rgba(255, 255, 255, 0.12);
            font-size: 12px;
        }

        #actionModal.sheet {
            align-items: flex-end;
            padding: 0;
        }

        #actionModal.sheet .glass-card {
            width: 100%;
            max-width: 100%;
            border-radius: 16px 16px 0 0;
            margin: 0;
        }

        .message-action-item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 10px 12px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            color: var(--text-primary);
            font-size: 14px;
            min-height: 40px;
        }

        .message-action-item:hover {
            background: var(--bg-hover);
        }

        .message-action-item.danger {
            color: var(--danger);
        }

        .chat-list-item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.2s;
            min-height: 72px;
        }

        .chat-list-item:hover {
            background: var(--bg-hover);
        }

        .chat-list-item.active {
            background: var(--bg-hover);
            border-left: 3px solid var(--accent);
        }

        .chat-avatar {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background: var(--accent);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--bg-primary);
            font-weight: bold;
            font-size: 18px;
            flex-shrink: 0;
        }

        .chat-list-info {
            flex: 1;
            min-width: 0;
        }

        .chat-list-name {
            font-weight: 600;
            font-size: 15px;
            margin-bottom: 2px;
        }

        .chat-list-preview {
            font-size: 13px;
            color: var(--text-secondary);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .chat-list-meta {
            text-align: right;
            flex-shrink: 0;
        }

        .chat-list-time {
            font-size: 12px;
            color: var(--text-muted);
            margin-bottom: 4px;
        }

        .chat-list-badge {
            background: var(--accent);
            color: var(--bg-primary);
            border-radius: 9999px;
            padding: 2px 8px;
            font-size: 11px;
            font-weight: 600;
        }

        .group-badge {
            background: var(--info);
            color: white;
            border-radius: 9999px;
            padding: 2px 8px;
            font-size: 10px;
            font-weight: 600;
            margin-left: 8px;
        }

        /* New Chat Modal Styles */
        #newChatModal {
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(8px);
        }

        #newChatModal .glass-card {
            width: 100%;
            max-width: 480px;
            max-height: 90vh;
            overflow-y: auto;
        }

        /* === INTRO ANIMATION === */
        #introScreen {
            display: none;
            position: fixed;
            inset: 0;
            background: #000;
            z-index: 99999;
            align-items: center;
            justify-content: center;
            flex-direction: column;
            overflow: hidden;
        }

        #introParticleCanvas {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        #introLogoWrap {
            position: absolute;
            inset: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-direction: column;
            gap: 24px;
            z-index: 2;
        }

        #introLogo {
            width: 140px;
            height: 140px;
            object-fit: contain;
            opacity: 0;
            transform: scale(0.1) translateY(60px);
            transition: none;
            filter: drop-shadow(0 0 0px rgba(255, 255, 255, 0));
        }

        #introTagline {
            font-family: 'JetBrains Mono', monospace;
            font-size: 12px;
            letter-spacing: 8px;
            text-transform: uppercase;
            color: rgba(255, 255, 255, 0);
            transition: none;
            white-space: nowrap;
        }

        #introRing {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 220px;
            height: 220px;
            margin-top: -110px; /* Half the height to center it */
            margin-left: -110px; /* Half the width to center it */
            border-radius: 50%;
            border: 1.5px solid rgba(255, 255, 255, 0);
            pointer-events: none;
            z-index: 1;
            transform-origin: center center;
        }

        #introVideo {
            display: none;
            width: 100%;
            height: 100%;
            object-fit: cover;
            position: absolute;
            top: 0;
            left: 0;
            opacity: 0;
            transition: opacity 0.7s ease;
            z-index: 3;
        }

        @keyframes introPulseRing {
            0% {
                transform: scale(1);
                opacity: 0.8;
                border-color: rgba(255, 255, 255, 0.8);
            }

            100% {
                transform: scale(3.5);
                opacity: 0;
                border-color: rgba(255, 255, 255, 0);
            }
        }

        @keyframes introScanLine {
            0% {
                transform: translateY(-10px);
                opacity: 0;
            }

            10% {
                opacity: 1;
            }

            90% {
                opacity: 1;
            }

            100% {
                transform: translateY(100vh);
                opacity: 0;
            }
        }

        .intro-scan {
            position: absolute;
            left: 0;
            right: 0;
            height: 1.5px;
            background: linear-gradient(90deg, transparent 0%, rgba(255, 255, 255, 0.5) 50%, transparent 100%);
            animation: introScanLine 2.2s ease-in-out infinite;
            pointer-events: none;
            z-index: 1;
        }

        /* Games Page Styles */
        .games-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
            padding: 20px 0;
        }

        .game-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
        }

        .game-card:hover {
            transform: translateY(-4px);
            border-color: var(--border-hover);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
        }

        .game-thumbnail {
            width: 100%;
            height: 180px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 64px;
            position: relative;
            overflow: hidden;
        }

        .game-thumbnail::before {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(45deg, transparent 30%, rgba(255, 255, 255, 0.1) 50%, transparent 70%);
            transform: translateX(-100%);
            transition: transform 0.6s;
        }

        .game-card:hover .game-thumbnail::before {
            transform: translateX(100%);
        }

        .game-info {
            padding: 16px;
        }

        .game-title {
            font-weight: 600;
            font-size: 1.1rem;
            margin-bottom: 4px;
            color: var(--text-primary);
        }

        .game-desc {
            font-size: 0.85rem;
            color: var(--text-muted);
            line-height: 1.4;
        }

        .game-player-modal {
            position: fixed;
            inset: 0;
            z-index: 2000;
            background: rgba(0, 0, 0, 0.95);
            display: none;
            flex-direction: column;
        }

        .game-player-header {
            padding: 12px 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: var(--bg-secondary);
            border-bottom: 1px solid var(--border);
        }

        .game-iframe-container {
            flex: 1;
            position: relative;
        }

        .game-iframe {
            width: 100%;
            height: 100%;
            border: none;
        }

        /* Call Screen Styles */
        .call-overlay {
            position: fixed;
            inset: 0;
            z-index: 12000;
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(20px);
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: white;
        }

        .call-avatar {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: var(--accent);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
            font-weight: bold;
            color: var(--bg-primary);
            margin-bottom: 24px;
            box-shadow: 0 0 40px var(--accent);
        }

        .call-name {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .call-status {
            font-size: 16px;
            color: var(--text-secondary);
            margin-bottom: 64px;
        }

        .call-actions {
            display: flex;
            gap: 32px;
        }

        .call-btn {
            width: 64px;
            height: 64px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            cursor: pointer;
            transition: all 0.2s;
            border: none;
        }

        .call-btn-end {
            background: #ef4444;
            color: white;
        }

        .call-btn-end:hover {
            background: #dc2626;
            transform: scale(1.1);
        }

        .call-btn-accept {
            background: #22c55e;
            color: white;
        }

        .call-btn-accept:hover {
            background: #16a34a;
            transform: scale(1.1);
        }

        .call-btn-mute {
            background: rgba(255, 255, 255, 0.1);
            color: white;
        }

        .call-btn-mute.active {
            background: white;
            color: black;
        }

        @keyframes pulse-ring {
            0% {
                transform: scale(0.8);
                opacity: 0.5;
            }

            100% {
                transform: scale(1.5);
                opacity: 0;
            }
        }

        .calling-animation {
            position: absolute;
            width: 120px;
            height: 120px;
            border-radius: 50%;
            border: 2px solid var(--accent);
            animation: pulse-ring 2s infinite;
        }

        /* VIDEO CALL STYLES */
        .video-container {
            position: absolute;
            inset: 0;
            z-index: 12000;
            background: black;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .remote-video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .local-video {
            position: absolute;
            bottom: 120px;
            right: 24px;
            width: 120px;
            height: 160px;
            border-radius: 12px;
            object-fit: cover;
            border: 2px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.5);
            z-index: 12001;
        }

        /* ============================================
           NEW TUCKSHOP ADMIN UI (Luxe)
           ============================================ */
        .ts-admin-view {
            --tsa-accent: #C6B07E;
            --tsa-accent-light: rgba(198,176,126,0.1);
            --tsa-accent-glow: rgba(198,176,126,0.25);
            --tsa-sidebar-bg: #1c1917;
            --tsa-card-bg: var(--bg-secondary, #ffffff);
            --tsa-border: rgba(128,128,128,0.15);
            --tsa-text: var(--text-primary, #1c1917);
            --tsa-muted: var(--text-muted, #78716c);
            --tsa-input-bg: var(--bg-primary, #ffffff);
            font-family: 'Montserrat', sans-serif;
            font-weight: 300;
            color: var(--tsa-text);
        }
        body[data-theme="dark"] .ts-admin-view,
        html[data-theme="dark"] .ts-admin-view {
            --tsa-card-bg: #1c1c1c;
            --tsa-text: #e7e5e4;
            --tsa-muted: #a8a29e;
            --tsa-border: rgba(255,255,255,0.08);
            --tsa-input-bg: #262626;
        }
        .ts-admin-view h1, .ts-admin-view h2, .ts-admin-view h3, .ts-admin-view h4 {
            font-family: 'Playfair Display', serif;
            color: var(--tsa-text);
        }
        .tsa-nav {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
            margin-bottom: 18px;
            padding-bottom: 14px;
            border-bottom: 1px solid var(--tsa-border);
        }
        .tsa-nav-item {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 10px 16px;
            color: var(--tsa-muted);
            font-size: 12px;
            font-weight: 400;
            letter-spacing: 0.06em;
            border-radius: 8px;
            transition: all 0.3s ease;
            cursor: pointer;
            border-left: 3px solid transparent;
            background: transparent;
        }
        .tsa-nav-item:hover {
            color: var(--tsa-text);
            background: var(--tsa-accent-light);
        }
        .tsa-nav-item.active {
            color: var(--tsa-accent);
            background: var(--tsa-accent-light);
            border-left-color: var(--tsa-accent);
            font-weight: 500;
        }
        .tsa-stat-grid {
            display: grid;
            grid-template-columns: repeat(4, minmax(0, 1fr));
            gap: 16px;
            margin-bottom: 24px;
        }
        @media (max-width: 900px) { .tsa-stat-grid { grid-template-columns: repeat(2, 1fr); } }
        @media (max-width: 520px) { .tsa-stat-grid { grid-template-columns: 1fr; } }
        .tsa-stat-card {
            background: var(--tsa-card-bg);
            border-radius: 10px;
            padding: 22px;
            border: 1px solid var(--tsa-border);
            transition: all 0.4s ease;
        }
        .tsa-stat-card:hover {
            box-shadow: 0 12px 32px -8px var(--tsa-accent-glow);
            transform: translateY(-2px);
        }
        .tsa-order-row {
            border-bottom: 1px solid var(--tsa-border);
            transition: background 0.3s ease;
        }
        .tsa-order-row:hover { background: var(--tsa-accent-light); }
        .tsa-status-badge {
            padding: 3px 12px;
            border-radius: 20px;
            font-size: 9px;
            font-weight: 600;
            letter-spacing: 0.12em;
            text-transform: uppercase;
            display: inline-flex;
            align-items: center;
            gap: 5px;
        }
        .tsa-status-pending    { background: #FEF3C7; color: #92400E; }
        .tsa-status-processing { background: #DBEAFE; color: #1E40AF; }
        .tsa-status-verified   { background: #D1FAE5; color: #065F46; }
        .tsa-status-completed  { background: #D1FAE5; color: #065F46; }
        .tsa-status-rejected   { background: #FEE2E2; color: #991B1B; }
        html[data-theme="dark"] .tsa-status-pending,
        body[data-theme="dark"] .tsa-status-pending     { background: rgba(251,191,36,0.15); color: #FCD34D; }
        html[data-theme="dark"] .tsa-status-processing,
        body[data-theme="dark"] .tsa-status-processing  { background: rgba(59,130,246,0.15); color: #93C5FD; }
        html[data-theme="dark"] .tsa-status-verified,
        body[data-theme="dark"] .tsa-status-verified,
        html[data-theme="dark"] .tsa-status-completed,
        body[data-theme="dark"] .tsa-status-completed   { background: rgba(16,185,129,0.15); color: #6EE7B7; }
        html[data-theme="dark"] .tsa-status-rejected,
        body[data-theme="dark"] .tsa-status-rejected    { background: rgba(239,68,68,0.15); color: #FCA5A5; }
        .tsa-status-dot { width: 5px; height: 5px; border-radius: 50%; }
        .tsa-status-pending    .tsa-status-dot { background: #D97706; animation: tsa-pulse 2s infinite; }
        .tsa-status-processing .tsa-status-dot { background: #2563EB; animation: tsa-pulse 2s infinite; }
        .tsa-status-verified   .tsa-status-dot { background: #059669; }
        .tsa-status-completed  .tsa-status-dot { background: #059669; }
        .tsa-status-rejected   .tsa-status-dot { background: #DC2626; }
        @keyframes tsa-pulse {
            0%, 100% { opacity: 1; transform: scale(1); }
            50%      { opacity: 0.4; transform: scale(1.5); }
        }
        .tsa-filter-btn {
            padding: 5px 14px;
            font-size: 10px;
            font-weight: 500;
            letter-spacing: 0.08em;
            text-transform: uppercase;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s ease;
            color: var(--tsa-muted);
            border: 1px solid transparent;
            background: transparent;
        }
        .tsa-filter-btn:hover { color: var(--tsa-text); }
        .tsa-filter-btn.active { background: var(--tsa-text); color: var(--tsa-accent); }
        .tsa-act-btn {
            width: 28px; height: 28px;
            border-radius: 6px;
            border: 1px solid var(--tsa-border);
            background: var(--tsa-card-bg);
            cursor: pointer;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            color: var(--tsa-muted);
            padding: 0;
        }
        .tsa-act-btn:hover { border-color: var(--tsa-accent); color: var(--tsa-accent); }
        .tsa-act-btn.approve:hover { border-color: #059669; color: #059669; background: #ECFDF5; }
        .tsa-act-btn.reject:hover  { border-color: #DC2626; color: #DC2626; background: #FEF2F2; }
        .tsa-search-box {
            background: var(--tsa-input-bg);
            border: 1px solid var(--tsa-border);
            border-radius: 8px;
            padding: 8px 14px 8px 36px;
            font-size: 12px;
            font-family: 'Montserrat', sans-serif;
            font-weight: 300;
            width: 100%;
            transition: all 0.3s ease;
            color: var(--tsa-text);
        }
        .tsa-search-box:focus {
            outline: none;
            border-color: var(--tsa-accent);
            box-shadow: 0 0 0 3px var(--tsa-accent-glow);
        }
        .tsa-search-box::placeholder { color: var(--tsa-muted); }
        .tsa-brand-panel {
            background: var(--tsa-sidebar-bg);
            border-radius: 12px;
            padding: 40px 28px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            min-height: 380px;
            position: relative;
            overflow: hidden;
            color: #fff;
        }
        .tsa-brand-panel::before {
            content: '';
            position: absolute;
            top: -50%; left: -50%;
            width: 200%; height: 200%;
            background: radial-gradient(circle at 30% 40%, var(--tsa-accent-glow) 0%, transparent 60%);
            pointer-events: none;
        }
        .tsa-page { display: block; }
        .tsa-page.hidden { display: none; }
        .tsa-table-wrap {
            background: var(--tsa-card-bg);
            border-radius: 10px;
            border: 1px solid var(--tsa-border);
            overflow: hidden;
        }
        .tsa-table-head {
            font-size: 9px;
            font-weight: 600;
            letter-spacing: 0.15em;
            text-transform: uppercase;
            color: var(--tsa-muted);
        }
        .tsa-theme-dot {
            width: 32px; height: 32px;
            border-radius: 50%;
            cursor: pointer;
            border: 3px solid transparent;
            transition: all 0.3s ease;
            position: relative;
        }
        .tsa-theme-dot:hover { transform: scale(1.15); }
        .tsa-theme-dot.active { border-color: var(--tsa-accent); box-shadow: 0 0 0 2px var(--tsa-accent-glow); }
        .tsa-theme-dot.active::after {
            content: '✓';
            position: absolute; inset: 0;
            display: flex; align-items: center; justify-content: center;
            color: white; font-size: 12px; font-weight: 700;
        }
        .tsa-report-card {
            background: var(--tsa-accent-light);
            padding: 20px;
            border-radius: 8px;
        }
        .tsa-chart-bar {
            transition: height 0.7s ease;
            background: var(--tsa-accent);
            border-top-left-radius: 4px;
            border-top-right-radius: 4px;
        }
        .tsa-modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.55);
            backdrop-filter: blur(4px);
            z-index: 100;
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s ease;
        }
        .tsa-modal-overlay.show { opacity: 1; pointer-events: auto; }
        .tsa-modal-box {
            background: var(--tsa-card-bg);
            border-radius: 14px;
            padding: 28px;
            max-width: 440px;
            width: 90%;
            transform: scale(0.95);
            transition: transform 0.3s ease;
            color: var(--tsa-text);
            border: 1px solid var(--tsa-border);
        }
        .tsa-modal-overlay.show .tsa-modal-box { transform: scale(1); }
        .tsa-avatar {
            width: 28px; height: 28px;
            border-radius: 100%;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            background: var(--tsa-accent-light);
            color: var(--tsa-accent);
            font-size: 9px;
            font-weight: 700;
            letter-spacing: 0.04em;
            flex-shrink: 0;
        }
        .tsa-primary-btn {
            background: var(--tsa-accent);
            color: #fff;
            padding: 10px 18px;
            border: none;
            border-radius: 8px;
            font-size: 11px;
            font-weight: 500;
            letter-spacing: 0.05em;
            cursor: pointer;
            transition: all 0.25s ease;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }
        .tsa-primary-btn:hover { opacity: 0.9; }
        .tsa-primary-btn:disabled { opacity: 0.5; cursor: not-allowed; }
        .tsa-secondary-btn {
            background: transparent;
            color: var(--tsa-muted);
            padding: 10px 18px;
            border: 1px solid var(--tsa-border);
            border-radius: 8px;
            font-size: 11px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.25s ease;
        }
        .tsa-secondary-btn:hover { border-color: var(--tsa-accent); color: var(--tsa-accent); }
        .tsa-badge-count {
            margin-left: auto;
            font-size: 9px;
            font-weight: 600;
            padding: 2px 8px;
            border-radius: 999px;
            background: var(--tsa-accent);
            color: #fff;
        }
        @keyframes tsa-fade-up {
            from { opacity: 0; transform: translateY(12px); }
            to   { opacity: 1; transform: translateY(0); }
        }
        .tsa-anim { animation: tsa-fade-up 0.5s ease forwards; }
        .tsa-d1 { animation-delay: .05s; opacity: 0; }
        .tsa-d2 { animation-delay: .1s;  opacity: 0; }
        .tsa-d3 { animation-delay: .15s; opacity: 0; }
        .tsa-d4 { animation-delay: .2s;  opacity: 0; }
        .tsa-d5 { animation-delay: .25s; opacity: 0; }
        @media (max-width: 768px) {
            .tsa-brand-panel { min-height: 260px; }
        }

        /* ========= NEW SIDEBAR + TOPBAR LAYOUT ========= */
        .ts-admin-view {
            position: relative;
            min-height: 100vh;
            background: var(--bg, var(--bg-primary));
            transition: background 0.5s ease, color 0.5s ease;
        }
        .tsa-sidebar {
            width: 220px; min-height: 100vh; background: var(--tsa-sidebar-bg, #1c1917);
            transition: background 0.5s ease, transform 0.4s cubic-bezier(0.4,0,0.2,1);
            position: fixed; left: 0; top: 0; z-index: 50;
            display: flex; flex-direction: column;
        }
        .tsa-main-wrap {
            margin-left: 220px; min-height: 100vh;
            transition: margin-left 0.4s cubic-bezier(0.4,0,0.2,1);
        }
        .tsa-sidebar-nav {
            display: flex;
            flex-direction: column;
            gap: 0;
            margin: 0;
            padding: 0;
            border-bottom: none;
        }
        .tsa-sidebar-nav .tsa-nav-item {
            border-left: 3px solid transparent;
            border-radius: 0;
            color: var(--tsa-sidebar-text, #a8a29e);
        }
        .tsa-sidebar-nav .tsa-nav-item:hover {
            color: #fff;
            background: rgba(255,255,255,0.05);
        }
        .tsa-sidebar-nav .tsa-nav-item.active {
            color: var(--tsa-accent);
            background: var(--tsa-accent-light);
            border-left-color: var(--tsa-accent);
        }
        .tsa-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.4);
            z-index: 40;
        }
        .tsa-overlay.hidden { display: none; }
        .tsa-topbar {
            position: sticky; top: 0; z-index: 30;
            padding: 16px 24px;
            display: flex; align-items: center; justify-content: space-between;
            background: var(--bg, var(--bg-primary));
            border-bottom: 1px solid var(--tsa-border);
            transition: background 0.5s ease, border-color 0.5s ease;
            backdrop-filter: blur(12px);
        }
        html[data-theme="light"] .tsa-topbar,
        body[data-theme="light"] .tsa-topbar {
            background: color-mix(in srgb, #F0F4F8 85%, transparent);
        }
        html[data-theme="dark"] .tsa-topbar,
        body[data-theme="dark"] .tsa-topbar {
            background: color-mix(in srgb, var(--bg-primary) 85%, transparent);
        }
        .tsa-sidebar-toggle {
            display: none;
        }
        .tsa-page-content {
            padding: 24px;
        }
        @media (max-width: 1024px) {
            .tsa-sidebar { transform: translateX(-220px); }
            .tsa-sidebar.open { transform: translateX(0); }
            .tsa-main-wrap { margin-left: 0 !important; }
            .tsa-sidebar-toggle { display: inline-flex; }
            .tsa-page-content { padding: 16px; }
            .tsa-topbar { padding: 12px 16px; }
        }

        /* TUCKSHOP INTEGRATED STYLES (Standalone Fidelity) */
        .tuckshop-view {
            --ts-bg: linear-gradient(160deg, #000000 0%, #1a1a1a 30%, #e6dac3 100%);
            --ts-dust-bg: radial-gradient(rgba(255, 255, 255, 0.15) 1px, transparent 1px);
            --ts-text: #2b2b2b;
            --ts-text-light: #5c5c5c;
            --ts-accent: #c5a059;
            --ts-card-bg: #ffffff;
            --ts-btn-bg: linear-gradient(135deg, #000000 0%, #333333 100%);
            --ts-btn-text: #e6dac3;
            --ts-header-bg: rgba(0, 0, 0, 0.8);
            background: var(--ts-bg);
            min-height: 100vh;
            color: var(--ts-text);
            font-family: 'Quicksand', sans-serif;
            position: relative;
            overflow-x: hidden;
            padding-bottom: 100px;
        }

        /* Dust Animation */
        .tuckshop-view::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: var(--ts-dust-bg);
            background-size: 40px 40px;
            animation: ts-floatDust 20s linear infinite;
            pointer-events: none;
            z-index: 1;
        }

        @keyframes ts-floatDust {
            0% {
                transform: translateY(0);
                opacity: 0;
            }

            10% {
                opacity: 0.4;
            }

            90% {
                opacity: 0.4;
            }

            100% {
                transform: translateY(-50px);
                opacity: 0;
            }
        }

        /* Scoped variables for themes */
        .tuckshop-view[data-ts-theme="chrome"] {
            --ts-bg: linear-gradient(135deg, #1e1e2f 0%, #2a2a40 100%);
            --ts-text: #ffffff;
            --ts-accent: #7df9ff;
            --ts-card-bg: rgba(255, 255, 255, 0.1);
            --ts-btn-bg: linear-gradient(135deg, #7df9ff 0%, #007bff 100%);
            --ts-btn-text: #ffffff;
        }

        .tuckshop-view[data-ts-theme="dark"] {
            --ts-bg: #121212;
            --ts-text: #e0e0e0;
            --ts-accent: #e67e22;
            --ts-card-bg: #1e1e1e;
        }

        .tuckshop-view[data-ts-theme="pink"] {
            --ts-bg: #ffe4e1;
            --ts-text: #5d4037;
            --ts-accent: #ff80ab;
            --ts-card-bg: #fff0f5;
        }

        .tuckshop-view[data-ts-theme="bubble"] {
            --ts-bg: linear-gradient(to bottom, #fff0f5, #ffeef2);
            --ts-text: #880e4f;
            --ts-accent: #ff4081;
            --ts-card-bg: rgba(255, 255, 255, 0.6);
        }

        /* Bubble Animations (Only for Bubble Theme) */
        .ts-bubbles {
            display: none;
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .tuckshop-view[data-ts-theme="bubble"] .ts-bubbles {
            display: block;
        }

        .ts-bubble {
            position: absolute;
            bottom: -50px;
            background: radial-gradient(circle at 30% 30%, rgba(255, 255, 255, 0.9), rgba(255, 182, 193, 0.4));
            border-radius: 50%;
            border: 1px solid rgba(255, 255, 255, 0.6);
            animation: ts-floatUp linear infinite;
        }

        @keyframes ts-floatUp {
            0% {
                bottom: -50px;
                transform: translateX(0) scale(1);
                opacity: 0;
            }

            10% {
                opacity: 1;
            }

            100% {
                bottom: 110%;
                transform: translateX(20px) scale(1.1);
                opacity: 0;
            }
        }

        .tuckshop-view h1,
        .tuckshop-view h2,
        .tuckshop-view h3 {
            font-family: 'Fredoka One', cursive;
            color: var(--ts-text);
        }

        .tuckshop-view .hero {
            padding: 80px 20px;
            text-align: center;
            color: white;
            position: relative;
            z-index: 2;
        }

        .tuckshop-view .hero h1 {
            color: #ffffff;
            font-size: 3rem;
            margin-bottom: 10px;
            text-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
        }

        .tuckshop-view .tuckshop-icon {
            font-size: 4rem;
            display: block;
            margin-bottom: 15px;
            animation: ts-bounce 2s infinite;
        }

        @keyframes ts-bounce {

            0%,
            20%,
            50%,
            80%,
            100% {
                transform: translateY(0);
            }

            40% {
                transform: translateY(-20px);
            }

            60% {
                transform: translateY(-10px);
            }
        }

        .tuckshop-view .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 20px;
            padding: 20px;
            position: relative;
            z-index: 2;
        }

        .tuckshop-view .product-card {
            background: var(--ts-card-bg);
            border-radius: 20px;
            padding: 20px;
            text-align: center;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
            border: 1px solid rgba(0, 0, 0, 0.05);
            transition: transform 0.2s;
            position: relative;
        }

        .tuckshop-view .product-card:hover {
            transform: translateY(-5px);
        }

        .tuckshop-view .product-image {
            width: 100%;
            height: 120px;
            background: #f0f0f0;
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            margin-bottom: 15px;
            cursor: zoom-in;
            transition: 0.2s;
        }

        .tuckshop-view .product-name {
            font-size: 1rem;
            font-weight: 700;
            margin-bottom: 5px;
            color: var(--ts-text);
            min-height: 40px;
        }

        .tuckshop-view .product-price {
            display: inline-block;
            background-color: rgba(197, 160, 89, 0.1);
            padding: 5px 10px;
            border-radius: 20px;
            font-weight: 700;
            color: var(--ts-text);
            margin-bottom: 15px;
            font-size: 0.9rem;
            border: 1px solid var(--ts-accent);
        }

        .tuckshop-view .add-btn {
            background: var(--ts-btn-bg);
            color: var(--ts-btn-text);
            border: none;
            padding: 12px 28px;
            border-radius: 25px;
            font-weight: 700;
            cursor: pointer;
            width: 100%;
            font-size: 0.95rem;
            transition: 0.2s;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .tuckshop-view .add-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
            opacity: 0.9;
        }

        .tuckshop-view .add-btn:active {
            transform: scale(0.96);
        }

        .tuckshop-view .category-header {
            display: flex;
            align-items: center;
            gap: 15px;
            margin: 40px 20px 20px;
            border-bottom: 3px dashed var(--ts-accent);
            padding-bottom: 10px;
            position: relative;
            z-index: 2;
        }

        .tuckshop-view .category-header h2 {
            font-size: 2rem;
        }

        .tuckshop-view .cart-icon-fixed {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 65px;
            height: 65px;
            background: var(--ts-accent);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: white;
            cursor: pointer;
            z-index: 1000;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            transition: 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .tuckshop-view .cart-icon-fixed:hover {
            transform: scale(1.1);
        }

        /* --- CART DRAWER INTEGRATED --- */
        .ts-cart-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.85);
            z-index: 2000;
        }

        .ts-cart-drawer {
            position: absolute;
            top: 0;
            right: -400px;
            width: 350px;
            height: 100%;
            background-color: var(--ts-card-bg);
            box-shadow: -5px 0 15px rgba(0, 0, 0, 0.3);
            display: flex;
            flex-direction: column;
            transition: right 0.4s ease-in-out;
            border-left: 1px solid #ddd;
        }

        .ts-cart-drawer.open {
            right: 0;
        }

        .ts-cart-header {
            padding: 20px;
            border-bottom: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: var(--ts-header-bg);
            color: #fff;
        }

        .ts-cart-header h2 {
            font-size: 1.5rem;
            color: #fff;
            margin: 0;
        }

        .ts-close-cart {
            background: none;
            border: none;
            font-size: 1.5rem;
            color: #fff;
            cursor: pointer;
        }

        .ts-cart-items {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
        }

        .ts-cart-item {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
            background-color: rgba(0, 0, 0, 0.05);
            padding: 10px;
            border-radius: 10px;
        }

        .ts-cart-item-icon {
            font-size: 1.5rem;
            margin-right: 15px;
        }

        .ts-cart-item-details {
            flex: 1;
        }

        .ts-cart-item-title {
            font-weight: 700;
            color: var(--ts-text);
            font-size: 0.9rem;
        }

        .ts-cart-item-price {
            color: var(--ts-text-light);
            font-size: 0.8rem;
        }

        .ts-remove-item {
            background: none;
            border: none;
            color: #ff4757;
            cursor: pointer;
            font-size: 1.1rem;
        }

        .ts-cart-footer {
            padding: 20px;
            border-top: 1px solid #eee;
            background-color: var(--ts-header-bg);
        }

        .ts-cart-total {
            display: flex;
            justify-content: space-between;
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 15px;
            color: #fff;
        }

        .ts-cart-actions {
            display: flex;
            gap: 10px;
        }

        .ts-checkout-btn {
            flex: 2;
            background: var(--ts-btn-bg);
            color: var(--ts-btn-text);
            border: none;
            padding: 12px;
            border-radius: 8px;
            font-weight: 700;
            cursor: pointer;
        }

        .ts-clear-cart-btn {
            flex: 1;
            background-color: #ff4757;
            color: white;
            border: none;
            padding: 12px;
            border-radius: 8px;
            font-weight: 700;
            cursor: pointer;
        }

        /* --- FOOTER INTEGRATED --- */
        .ts-footer {
            background-color: #1a1a1a;
            border-top: 4px solid var(--ts-accent);
            text-align: center;
            padding: 40px 20px;
            margin-top: 60px;
            color: #fff;
            position: relative;
            z-index: 2;
        }

        .ts-footer-logo {
            font-family: 'Fredoka One', cursive;
            font-size: 1.5rem;
            color: var(--ts-accent);
            margin-bottom: 15px;
        }

        .ts-socials {
            margin: 20px 0;
        }

        .ts-socials a {
            display: inline-flex;
            width: 40px;
            height: 40px;
            background-color: #333;
            border: 1px solid var(--ts-accent);
            border-radius: 50%;
            align-items: center;
            justify-content: center;
            margin: 0 5px;
            transition: 0.3s;
            color: var(--ts-accent);
        }

        .ts-socials a:hover {
            background-color: var(--ts-accent);
            color: #000;
        }

        .ts-copyright {
            font-size: 0.85rem;
            color: #aaa;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .ts-cart-drawer {
                width: 100%;
            }
        }

        .tuckshop-view .cart-count {
            position: absolute;
            top: -5px;
            right: -5px;
            background: #ff4757;
            color: white;
            font-size: 0.8rem;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            border: 2px solid white;
        }

        .tuckshop-header {
            background: var(--ts-header-bg);
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 900;
            backdrop-filter: blur(10px);
            color: white;
        }

        .tuckshop-header .logo {
            font-family: 'Fredoka One', cursive;
            font-size: 1.2rem;
        }

        .tuckshop-header .nav-links {
            display: flex;
            gap: 15px;
            font-size: 0.8rem;
            overflow-x: auto;
            padding: 5px 0;
            scrollbar-width: none;
        }

        .tuckshop-header .nav-links::-webkit-scrollbar {
            display: none;
        }

        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        .no-scrollbar::-webkit-scrollbar {
            width: 0;
            height: 0;
            background: transparent;
        }

        .tuckshop-header .nav-links a {
            color: #e6dac3;
            white-space: nowrap;
            font-weight: 600;
            text-decoration: none;
            opacity: 0.8;
            transition: 0.2s;
        }

        .tuckshop-header .nav-links a:hover {
            opacity: 1;
            color: white;
        }

        /* Admin Features Scoped */
        .tuckshop-view .stock-input,
        .tuckshop-view .price-input,
        .tuckshop-view .stock-label-stockonly {
            width: 100%;
            padding: 8px 10px;
            border-radius: 10px;
            font-size: 0.9rem;
            margin-bottom: 10px;
            border: 1px solid #ddd;
            background: #fff;
            color: var(--ts-text);
            box-sizing: border-box;
        }

        .tuckshop-view .stock-input,
        .tuckshop-view .price-input {
            cursor: text;
            display: none;
        }

        .tuckshop-view .ts-admin-inputs {
            display: none;
            flex-direction: column;
            gap: 6px;
            margin-bottom: 6px;
        }

        .tuckshop-view .ts-admin-inputs label {
            font-size: 0.7rem;
            font-weight: 600;
            color: #1f2937;
            margin: 0 2px;
            letter-spacing: 0.04em;
        }

        .tuckshop-view .stock-label-stockonly {
            background: rgba(255,255,255,0.95);
            color: #1f2937;
            display: block;
            font-weight: 600;
            text-align: center;
        }

        body.admin-mode .tuckshop-view .stock-input,
        body.admin-mode .tuckshop-view .price-input {
            display: block;
        }

        body.admin-mode .tuckshop-view .ts-admin-inputs {
            display: flex;
        }

        /* TUCKSHOP MOBILE STYLES */
        @media (max-width: 768px) {
            .tuckshop-header {
                flex-direction: column;
                gap: 16px;
                padding: 16px;
            }

            .tuckshop-header .logo {
                font-size: 1.3rem;
                font-weight: bold;
            }

            .tuckshop-header .nav-links {
                justify-content: center;
                gap: 10px;
                flex-wrap: wrap;
            }

            .tuckshop-header .nav-links a {
                font-size: 0.95rem;
                padding: 10px 16px;
                border-radius: 24px;
                background: rgba(255, 255, 255, 0.15);
                backdrop-filter: blur(10px);
            }

            /* Tuckshop Admin Button — mobile (small white rectangle, still tappable) */
            .tuckshop-view button[onclick*="openTuckshopAdmin"] {
                min-height: 40px !important;
                height: 40px !important;
                min-width: 112px !important;
                padding: 6px 14px !important;
                font-size: 0.9rem !important;
                font-weight: 500 !important;
                background: #ffffff !important;
                color: #111111 !important;
                box-shadow: 0 1px 3px rgba(0,0,0,0.12) !important;
                border-radius: 2px !important;
            }

            .tuckshop-view .availability-select {
                min-height: 48px;
                padding: 12px;
                font-size: 1.05rem;
                border-radius: 12px;
            }

            /* Tuckshop Admin Modal Mobile - MAKE IT FULL SCREEN AND OBVIOUS */
            html body #tsAdminModal {
                z-index: 999999 !important;
                display: flex !important;
                align-items: flex-start !important;
                justify-content: center !important;
                padding: 0 !important;
            }

            html body #tsAdminModal .ts-modal-content {
                max-width: 100vw !important;
                width: 100vw !important;
                border-radius: 0 !important;
                position: fixed !important;
                top: 0 !important;
                bottom: 0 !important;
                left: 0 !important;
                right: 0 !important;
                max-height: 100vh !important;
                height: 100vh !important;
                overflow-y: auto !important;
                padding: 20px !important;
                display: flex !important;
                flex-direction: column !important;
                margin: 0 !important;
                box-shadow: none !important;
            }

            /* Admin Summary Cards */
            #tsAdminSummary {
                gap: 12px !important;
                margin-bottom: 20px !important;
            }

            #tsAdminSummary .glass-card {
                padding: 16px !important;
                border-radius: 16px !important;
                box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1) !important;
            }

            .ts-admin-table-wrapper {
                flex: 1;
                overflow-x: auto;
                -webkit-overflow-scrolling: touch;
                border-radius: 12px;
                border: 1px solid rgba(0, 0, 0, 0.1);
            }

            .ts-admin-table-wrapper table {
                min-width: 650px;
                border-collapse: collapse;
            }

            .ts-admin-table-wrapper th {
                background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                color: white;
                font-weight: bold;
                text-transform: uppercase;
                font-size: 0.85rem;
            }

            .ts-admin-table-wrapper th,
            .ts-admin-table-wrapper td {
                padding: 16px 12px !important;
                min-height: 50px !important;
            }

            .ts-admin-table-wrapper tr:nth-child(even) {
                background: rgba(102, 126, 234, 0.05);
            }

            /* Admin Order Action Buttons - make them BIG */
            .ts-admin-table-wrapper button {
                min-width: 56px !important;
                min-height: 56px !important;
                padding: 12px 16px !important;
                border-radius: 12px !important;
                font-size: 1rem !important;
                font-weight: bold !important;
            }

            .ts-admin-table-wrapper button i {
                font-size: 1.3rem !important;
            }

            /* Tuckshop Product Grid Mobile */
            .tuckshop-view .product-grid {
                grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
                gap: 16px;
                padding: 0 20px;
            }

            .tuckshop-view .product-card {
                padding: 20px 16px;
                border-radius: 16px;
                box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            }

            .tuckshop-view .add-btn {
                min-height: 48px;
                font-size: 1rem;
                padding: 12px;
                border-radius: 12px;
                font-weight: bold;
            }
        }

        /* ============================================================
           TUCKSHOP ADMIN POPUP (Modal Overlay + Exit Buttons)
           ============================================================ */

        /* Admin Entry Button (top-right of tuckshop) — white rectangle, smaller */
        .ts-admin-entry-btn {
            display: inline-flex !important;
            align-items: center !important;
            justify-content: center !important;
            gap: 7px !important;
            min-height: 36px !important;
            height: 36px !important;
            min-width: 108px !important;
            padding: 4px 14px !important;
            border: none !important;
            border-radius: 2px !important;
            background: #ffffff !important;
            color: #111111 !important;
            font-weight: 500 !important;
            font-size: 0.9rem !important;
            letter-spacing: 0 !important;
            cursor: pointer !important;
            box-shadow: 0 1px 3px rgba(0,0,0,0.12) !important;
            transition: background 0.15s ease, transform 0.12s ease, color 0.15s ease !important;
            position: relative !important;
            overflow: visible !important;
        }
        .ts-admin-entry-btn:hover {
            background: #f5f5f5 !important;
            color: #000000 !important;
            transform: translateY(-1px) !important;
            box-shadow: 0 2px 8px rgba(0,0,0,0.16) !important;
        }
        .ts-admin-entry-btn:active {
            transform: translateY(0) scale(0.98) !important;
            background: #eeeeee !important;
        }
        .ts-admin-entry-btn i {
            font-size: 0.95rem !important;
            color: #111111 !important;
        }
        .ts-admin-entry-label {
            white-space: nowrap !important;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif !important;
        }

        /* Admin Popup Overlay (dim backdrop) */
        .ts-admin-popup-overlay {
            position: fixed !important;
            inset: 0 !important;
            background: rgba(0, 0, 0, 0.82) !important;
            backdrop-filter: blur(6px) !important;
            -webkit-backdrop-filter: blur(6px) !important;
            z-index: 999998 !important;
            display: none !important;
            align-items: center !important;
            justify-content: center !important;
            padding: 0 !important;
            opacity: 0 !important;
            transition: opacity 0.25s ease !important;
        }
        .ts-admin-popup-overlay.ts-admin-popup-open {
            display: flex !important;
            opacity: 1 !important;
        }

        /* Admin Popup Container (the panel itself) */
        .ts-admin-popup-container {
            position: relative !important;
            width: 100% !important;
            max-width: 1480px !important;
            height: 100vh !important;
            max-height: 100vh !important;
            background: transparent !important;
            border-radius: 0 !important;
            overflow: visible !important;
            display: flex !important;
            flex-direction: column !important;
            transform: translateY(24px) scale(0.97) !important;
            opacity: 0 !important;
            transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1),
                        opacity 0.25s ease !important;
        }
        .ts-admin-popup-overlay.ts-admin-popup-open .ts-admin-popup-container {
            transform: translateY(0) scale(1) !important;
            opacity: 1 !important;
        }

        /* PRIMARY EXIT BUTTON — Top-right, OUTSIDE the admin UI box
           (big, red, unmissable — 56px touch target) */
        .ts-admin-exit-btn {
            position: fixed !important;
            top: 18px !important;
            right: 22px !important;
            z-index: 999999 !important;
            display: inline-flex !important;
            align-items: center !important;
            gap: 10px !important;
            min-height: 56px !important;
            min-width: 56px !important;
            padding: 12px 22px !important;
            border: 2px solid #fff !important;
            border-radius: 999px !important;
            background: linear-gradient(135deg, #ff416c 0%, #ff4b2b 100%) !important;
            color: #fff !important;
            font-weight: 800 !important;
            font-size: 0.95rem !important;
            letter-spacing: 0.04em !important;
            cursor: pointer !important;
            box-shadow: 0 6px 24px rgba(255, 75, 43, 0.55),
                        inset 0 1px 0 rgba(255,255,255,0.3) !important;
            transition: transform 0.15s ease, box-shadow 0.15s ease !important;
        }
        .ts-admin-exit-btn:hover {
            transform: translateY(-2px) scale(1.05) !important;
            box-shadow: 0 10px 32px rgba(255, 75, 43, 0.7),
                        inset 0 1px 0 rgba(255,255,255,0.3) !important;
        }
        .ts-admin-exit-btn:active {
            transform: translateY(1px) scale(0.97) !important;
        }
        .ts-admin-exit-btn i {
            font-size: 1.25rem !important;
        }

        /* SECONDARY EXIT BUTTON — Mobile "Back to Menu" bar
           (visible on mobile, top of panel before sidebar/main) */
        .ts-admin-exit-btn-mobile {
            display: none !important;
        }

        /* Existing admin view inside popup — force fixed sizing + scroll */
        .ts-admin-view.ts-admin-view-popup {
            width: 100% !important;
            flex: 1 1 auto !important;
            display: flex !important;
            height: 100vh !important;
            max-height: 100vh !important;
            min-height: 0 !important;
            margin: 0 !important;
            border-radius: 0 !important;
            padding-top: 0 !important;
            background: var(--bg, var(--bg-primary)) !important;
            position: relative !important;
            overflow: hidden !important;
        }
        /* Make the tsa-main-wrap inside popup the scroll container
           (sticky topbar stays stuck, sidebar stays fixed, content scrolls) */
        .ts-admin-view.ts-admin-view-popup .tsa-main-wrap {
            min-height: 0 !important;
            height: 100vh !important;
            max-height: 100vh !important;
            overflow-y: auto !important;
            overflow-x: hidden !important;
            -webkit-overflow-scrolling: touch !important;
            scroll-behavior: smooth !important;
        }
        .ts-admin-view.ts-admin-view-popup .tsa-page-content {
            padding-bottom: 120px !important;
        }
        /* Ensure the sidebar + overlay are pinned to the popup's viewport-anchored body */
        .ts-admin-view.ts-admin-view-popup .tsa-sidebar {
            position: fixed !important;
        }
        .ts-admin-view.ts-admin-view-popup .tsa-overlay {
            position: fixed !important;
        }

        /* ----- Mobile (<=1024px) Popup overrides ----- */
        @media (max-width: 1024px) {
            .ts-admin-popup-container {
                max-width: 100vw !important;
                max-height: 100vh !important;
                border-radius: 0 !important;
            }

            /* Primary exit becomes icon-only on mobile to save space,
               but still BIG and RED and unmissable */
            .ts-admin-exit-btn {
                top: 12px !important;
                right: 12px !important;
                min-height: 52px !important;
                min-width: 52px !important;
                padding: 10px !important;
                justify-content: center !important;
            }
            .ts-admin-exit-btn span {
                display: none !important;
            }
            .ts-admin-exit-btn i {
                font-size: 1.5rem !important;
            }

            /* Secondary exit: show the full "Back to Menu" pill at top */
            .ts-admin-exit-btn-mobile {
                display: inline-flex !important;
                align-items: center !important;
                justify-content: center !important;
                gap: 10px !important;
                width: calc(100% - 24px) !important;
                margin: 12px 12px 0 12px !important;
                min-height: 52px !important;
                padding: 12px 18px !important;
                border: none !important;
                border-radius: 16px !important;
                background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%) !important;
                color: #fff !important;
                font-weight: 800 !important;
                font-size: 1rem !important;
                letter-spacing: 0.03em !important;
                cursor: pointer !important;
                box-shadow: 0 4px 18px rgba(17, 153, 142, 0.45),
                            inset 0 1px 0 rgba(255,255,255,0.25) !important;
                z-index: 999999 !important;
                position: relative !important;
                flex-shrink: 0 !important;
            }
            .ts-admin-exit-btn-mobile:active {
                transform: scale(0.98) !important;
            }
            .ts-admin-exit-btn-mobile i {
                font-size: 1.15rem !important;
            }

            .ts-admin-view.ts-admin-view-popup {
                max-height: calc(100vh - 76px) !important;
                min-height: calc(100vh - 76px) !important;
                height: calc(100vh - 76px) !important;
                flex: 1 1 auto !important;
            }
            .ts-admin-view.ts-admin-view-popup .tsa-main-wrap {
                height: calc(100vh - 76px) !important;
                max-height: calc(100vh - 76px) !important;
            }
        }

        /* Modals Scoped */
        .ts-modal {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.85);
            z-index: 10000;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .ts-modal-content {
            background: var(--ts-card-bg);
            width: 100%;
            max-width: 450px;
            border-radius: 25px;
            padding: 30px;
            position: relative;
            color: var(--ts-text);
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            display: flex;
            flex-direction: column;
            max-height: calc(100vh - 40px);
        }

        .ts-admin-table-wrapper {
            flex: 1;
            overflow-y: auto;
            max-height: calc(100vh - 320px);
            padding-right: 8px;
        }

        .ts-admin-table-wrapper::-webkit-scrollbar {
            width: 8px;
        }

        .ts-admin-table-wrapper::-webkit-scrollbar-thumb {
            background: rgba(100, 116, 139, 0.4);
            border-radius: 999px;
        }

        .ts-admin-table-wrapper::-webkit-scrollbar-track {
            background: transparent;
        }

        .ts-modal-content table thead th {
            position: sticky;
            top: 0;
            background: var(--ts-card-bg);
            z-index: 2;
        }

        .ts-close-btn {
            position: absolute;
            top: 18px;
            right: 18px;
            width: 40px;
            height: 40px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.95);
            color: var(--text-primary);
            border: 1px solid rgba(0, 0, 0, 0.08);
            cursor: pointer;
            transition: transform 0.2s ease, background 0.2s ease;
            z-index: 10;
        }

        .ts-close-btn:hover {
            transform: scale(1.05);
            background: white;
        }

        #tsAdminModal .ts-close-btn.ts-admin-close-btn {
            position: static;
            margin: 0;
            order: 1;
            background: #ffffff;
            border: 1px solid rgba(15, 23, 42, 0.12);
            color: var(--text-primary);
            width: 42px;
            height: 42px;
            font-size: 1.4rem;
        }

        #tsAdminModal .ts-close-btn.ts-admin-close-btn:hover {
            background: #f8fafc;
        }

        .ts-modal-content table td.order-items-cell {
            white-space: normal !important;
            word-break: break-word !important;
            overflow-wrap: anywhere !important;
        }

        .tuckshop-view .admin-badge {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--ts-accent);
            color: white;
            padding: 2px 8px;
            border-radius: 10px;
            font-size: 0.6rem;
            font-weight: bold;
            z-index: 5;
        }

        .veto-topbar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            width: 100%;
        }

        .veto-breadcrumb {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 14px;
            color: var(--text-secondary);
        }

        .veto-breadcrumb .sep {
            opacity: 0.35;
        }

        .veto-top-actions {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .veto-pill {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 8px 12px;
            border-radius: 9999px;
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid var(--border);
            color: var(--text-secondary);
            font-size: 12px;
        }

        .veto-dot {
            width: 8px;
            height: 8px;
            border-radius: 9999px;
            background: var(--success);
            box-shadow: 0 0 0 4px rgba(74, 222, 128, 0.12);
        }

        .veto-icon-btn {
            position: relative;
            width: 40px;
            height: 40px;
            border-radius: 12px;
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid var(--border);
            color: var(--text-primary);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .veto-icon-btn:hover {
            border-color: var(--border-hover);
            background: rgba(255, 255, 255, 0.06);
        }

        .veto-badge {
            position: absolute;
            top: -6px;
            right: -6px;
            min-width: 20px;
            height: 20px;
            padding: 0 6px;
            border-radius: 9999px;
            background: rgba(255, 255, 255, 0.12);
            border: 1px solid rgba(255, 255, 255, 0.18);
            color: var(--text-primary);
            font-size: 11px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .veto-avatar {
            width: 40px;
            height: 40px;
            border-radius: 14px;
            background: rgba(255, 255, 255, 0.08);
            border: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            letter-spacing: 0.5px;
        }

        .veto-section-label {
            font-size: 10px;
            letter-spacing: 0.18em;
            text-transform: uppercase;
            color: rgba(255, 255, 255, 0.35);
            padding: 10px 12px 6px;
        }

        .veto-nav-item {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 10px 12px;
            border-radius: 14px;
        }

        .veto-nav-item .veto-box {
            width: 14px;
            height: 14px;
            border-radius: 4px;
            border: 1px solid rgba(255, 255, 255, 0.18);
            background: rgba(255, 255, 255, 0.04);
            flex: 0 0 auto;
        }

        .nav-btn.veto-nav-item.active .veto-box {
            border-color: rgba(255, 255, 255, 0.35);
            background: rgba(255, 255, 255, 0.08);
        }

        .veto-nav-item .veto-label {
            flex: 1;
            color: rgba(255, 255, 255, 0.88);
        }

        .veto-nav-count {
            min-width: 28px;
            height: 20px;
            padding: 0 8px;
            border-radius: 9999px;
            background: rgba(255, 255, 255, 0.08);
            border: 1px solid rgba(255, 255, 255, 0.12);
            font-size: 11px;
            color: rgba(255, 255, 255, 0.8);
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        .veto-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid var(--border);
            border-radius: 18px;
        }

        .veto-card-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            padding: 14px 16px 0;
        }

        .veto-card-body {
            padding: 14px 16px 16px;
        }

        .veto-metric-title {
            font-size: 12px;
            color: rgba(255, 255, 255, 0.55);
        }

        .veto-metric-value {
            font-size: 32px;
            font-weight: 800;
            letter-spacing: -0.04em;
            line-height: 1;
        }

        .veto-metric-sub {
            margin-top: 8px;
            font-size: 12px;
            color: rgba(255, 255, 255, 0.45);
        }

        .veto-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .veto-list-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            padding: 10px 12px;
            border-radius: 14px;
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.06);
        }

        .veto-person {
            display: flex;
            align-items: center;
            gap: 10px;
            min-width: 0;
        }

        .veto-person .avatar {
            width: 34px;
            height: 34px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            color: rgba(255, 255, 255, 0.9);
            background: rgba(255, 255, 255, 0.06);
            border: 1px solid rgba(255, 255, 255, 0.12);
            flex: 0 0 auto;
        }

        .veto-person .meta {
            min-width: 0;
        }

        .veto-person .name {
            font-size: 13px;
            font-weight: 600;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .veto-person .role {
            font-size: 11px;
            color: rgba(255, 255, 255, 0.45);
        }

        .veto-pill-tag {
            font-size: 11px;
            padding: 4px 10px;
            border-radius: 9999px;
            border: 1px solid rgba(255, 255, 255, 0.12);
            background: rgba(255, 255, 255, 0.04);
            color: rgba(255, 255, 255, 0.85);
        }

        .veto-tag-green {
            color: #7CFF9A;
            border-color: rgba(124, 255, 154, 0.25);
            background: rgba(124, 255, 154, 0.08);
        }

        .veto-tag-blue {
            color: #9CC7FF;
            border-color: rgba(156, 199, 255, 0.25);
            background: rgba(156, 199, 255, 0.08);
        }

        .veto-tag-purple {
            color: #C0B6FF;
            border-color: rgba(192, 182, 255, 0.25);
            background: rgba(192, 182, 255, 0.08);
        }

        .veto-tag-yellow {
            color: #FFD88A;
            border-color: rgba(255, 216, 138, 0.25);
            background: rgba(255, 216, 138, 0.08);
        }

        .veto-tag-red {
            color: #FF9C9C;
            border-color: rgba(255, 156, 156, 0.25);
            background: rgba(255, 156, 156, 0.08);
        }

        .veto-bar-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        .veto-bar {
            flex: 1;
            height: 8px;
            border-radius: 9999px;
            background: rgba(255, 255, 255, 0.06);
            overflow: hidden;
            border: 1px solid rgba(255, 255, 255, 0.06);
        }

        .veto-bar>div {
            height: 100%;
            border-radius: 9999px;
        }

        .veto-muted {
            color: rgba(255, 255, 255, 0.55);
            font-size: 12px;
        }

        /* ================= VaultCore Accounts Theme ================= */
        .vault-wrap {
          --v-bg: #0a0e0d;
          --v-bg-elevated: #111916;
          --v-bg-card: #15201b;
          --v-bg-hover: #1a2b24;
          --v-fg: #e8efe9;
          --v-fg-muted: #7a9486;
          --v-fg-dim: #4a6b5a;
          --v-accent: #00e68a;
          --v-accent-dim: rgba(0,230,138,0.12);
          --v-accent-glow: rgba(0,230,138,0.25);
          --v-danger: #ff5c5c;
          --v-danger-dim: rgba(255,92,92,0.12);
          --v-warning: #ffb347;
          --v-warning-dim: rgba(255,179,71,0.12);
          --v-border: #1e3029;
          --v-border-light: #2a4038;
          --v-radius: 12px;
          --v-radius-sm: 8px;
          --v-shadow: 0 4px 24px rgba(0,0,0,0.4);
          --v-shadow-lg: 0 12px 48px rgba(0,0,0,0.5);
          color: var(--v-fg);
          font-family: 'DM Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
          min-height: 100%;
          position: relative;
        }
        .vault-wrap::before {
          content: '';
          position: fixed;
          top: -200px; right: -200px;
          width: 600px; height: 600px;
          background: radial-gradient(circle, rgba(0,230,138,0.06) 0%, transparent 70%);
          pointer-events: none; z-index: 0;
        }
        .vault-wrap::after {
          content: '';
          position: fixed;
          bottom: -300px; left: -200px;
          width: 700px; height: 700px;
          background: radial-gradient(circle, rgba(0,230,138,0.03) 0%, transparent 70%);
          pointer-events: none; z-index: 0;
        }
        .vault-inner { position: relative; z-index: 1; }

        /* Vault Topbar */
        .v-topbar {
          padding: 18px 24px;
          border: 1px solid var(--v-border);
          border-radius: var(--v-radius);
          display: flex; align-items: center; justify-content: space-between;
          background: rgba(17,25,22,0.85);
          backdrop-filter: blur(12px);
          margin-bottom: 24px;
          flex-wrap: wrap; gap: 16px;
        }
        .v-topbar-left h2 {
          font-family: 'Space Grotesk', 'DM Sans', sans-serif;
          font-size: 20px; font-weight: 700; letter-spacing: -0.3px;
          color: var(--v-fg);
        }
        .v-topbar-left p { font-size: 13px; color: var(--v-fg-muted); margin-top: 2px; }
        .v-topbar-right { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
        .v-search-box {
          display: flex; align-items: center; gap: 8px;
          background: var(--v-bg-card); border: 1px solid var(--v-border);
          border-radius: var(--v-radius-sm);
          padding: 8px 14px; transition: border-color 0.2s;
          min-width: 240px;
        }
        .v-search-box:focus-within { border-color: var(--v-accent); }
        .v-search-box i { color: var(--v-fg-dim); font-size: 13px; }
        .v-search-box input {
          background: none; border: none; outline: none;
          color: var(--v-fg); font-size: 13px; font-family: inherit; width: 100%;
        }
        .v-search-box input::placeholder { color: var(--v-fg-dim); }
        .v-icon-btn {
          width: 38px; height: 38px;
          border-radius: var(--v-radius-sm);
          border: 1px solid var(--v-border);
          background: var(--v-bg-card);
          color: var(--v-fg-muted);
          display: flex; align-items: center; justify-content: center;
          cursor: pointer; transition: all 0.2s;
          position: relative; min-width: 38px;
        }
        .v-icon-btn:hover { border-color: var(--v-accent); color: var(--v-accent); }

        /* Vault Stats */
        .v-stats-row {
          display: grid;
          grid-template-columns: repeat(4, 1fr);
          gap: 16px; margin-bottom: 28px;
        }
        .v-stat-card {
          background: var(--v-bg-card);
          border: 1px solid var(--v-border);
          border-radius: var(--v-radius);
          padding: 20px;
          transition: all 0.25s;
          position: relative; overflow: hidden;
        }
        .v-stat-card::after {
          content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px;
          background: var(--v-accent); opacity: 0; transition: opacity 0.25s;
        }
        .v-stat-card:hover::after { opacity: 1; }
        .v-stat-card:hover { border-color: var(--v-border-light); transform: translateY(-2px); }
        .v-stat-icon {
          width: 40px; height: 40px; border-radius: var(--v-radius-sm);
          display: flex; align-items: center; justify-content: center;
          font-size: 16px; margin-bottom: 14px;
        }
        .v-stat-icon.green { background: var(--v-accent-dim); color: var(--v-accent); }
        .v-stat-icon.orange { background: var(--v-warning-dim); color: var(--v-warning); }
        .v-stat-icon.red { background: var(--v-danger-dim); color: var(--v-danger); }
        .v-stat-icon.muted { background: rgba(122,148,134,0.12); color: var(--v-fg-muted); }
        .v-stat-value {
          font-family: 'Space Grotesk', 'DM Sans', sans-serif;
          font-size: 26px; font-weight: 700; letter-spacing: -0.5px;
        }
        .v-stat-label {
          font-size: 12px; color: var(--v-fg-dim); margin-top: 4px;
          text-transform: uppercase; letter-spacing: 0.5px;
        }

        /* Vault Section */
        .v-section-header {
          display: flex; align-items: center; justify-content: space-between;
          margin-bottom: 16px; flex-wrap: wrap; gap: 12px;
        }
        .v-section-header h3 {
          font-family: 'Space Grotesk', 'DM Sans', sans-serif;
          font-size: 16px; font-weight: 600;
          display: flex; align-items: center; gap: 8px;
        }
        .v-section-actions { display: flex; gap: 8px; flex-wrap: wrap; }
        .v-btn {
          padding: 9px 18px; border-radius: var(--v-radius-sm);
          font-size: 13px; font-weight: 600; font-family: inherit;
          cursor: pointer; transition: all 0.2s;
          border: 1px solid transparent;
          display: inline-flex; align-items: center; gap: 8px;
          min-height: 38px; justify-content: center;
        }
        .v-btn-primary { background: var(--v-accent); color: #07100c; }
        .v-btn-primary:hover { background: #00cc7a; transform: translateY(-1px); }
        .v-btn-outline { background: transparent; border-color: var(--v-border); color: var(--v-fg-muted); }
        .v-btn-outline:hover { border-color: var(--v-fg-dim); color: var(--v-fg); }
        .v-btn-danger { background: var(--v-danger-dim); color: var(--v-danger); border-color: rgba(255,92,92,0.2); }
        .v-btn-danger:hover { background: rgba(255,92,92,0.2); }
        .v-btn-sm { padding: 6px 12px; font-size: 12px; min-height: 32px; }

        /* Vault Table */
        .v-table-container {
          background: var(--v-bg-card);
          border: 1px solid var(--v-border);
          border-radius: var(--v-radius);
          overflow: hidden;
          margin-bottom: 28px;
        }
        .v-table { width: 100%; border-collapse: collapse; }
        .v-table thead th {
          padding: 14px 20px; text-align: left;
          font-size: 11px; text-transform: uppercase; letter-spacing: 1px;
          color: var(--v-fg-dim); font-weight: 600;
          background: rgba(0,0,0,0.2);
          border-bottom: 1px solid var(--v-border);
          cursor: pointer; user-select: none;
          transition: color 0.2s; white-space: nowrap;
        }
        .v-table thead th:hover { color: var(--v-fg-muted); }
        .v-sort-icon { margin-left: 4px; font-size: 10px; opacity: 0.6; }
        .v-table tbody tr {
          border-bottom: 1px solid var(--v-border);
          cursor: pointer; transition: background 0.15s;
          animation: vault-row-fade 0.3s ease both;
        }
        .v-table tbody tr:last-child { border-bottom: none; }
        .v-table tbody tr:hover { background: var(--v-bg-hover); }
        .v-table tbody tr.v-selected { background: var(--v-accent-dim); }
        .v-table tbody td { padding: 14px 20px; font-size: 14px; white-space: nowrap; }

        @keyframes vault-row-fade {
          from { opacity: 0; transform: translateY(8px); }
          to { opacity: 1; transform: translateY(0); }
        }
        .v-table tbody tr:nth-child(1) { animation-delay: 0.02s; }
        .v-table tbody tr:nth-child(2) { animation-delay: 0.04s; }
        .v-table tbody tr:nth-child(3) { animation-delay: 0.06s; }
        .v-table tbody tr:nth-child(4) { animation-delay: 0.08s; }
        .v-table tbody tr:nth-child(5) { animation-delay: 0.10s; }
        .v-table tbody tr:nth-child(6) { animation-delay: 0.12s; }
        .v-table tbody tr:nth-child(7) { animation-delay: 0.14s; }
        .v-table tbody tr:nth-child(8) { animation-delay: 0.16s; }
        .v-table tbody tr:nth-child(9) { animation-delay: 0.18s; }
        .v-table tbody tr:nth-child(10) { animation-delay: 0.20s; }

        .v-user-cell { display: flex; align-items: center; gap: 12px; }
        .v-user-avatar {
          width: 36px; height: 36px; border-radius: 50%;
          display: flex; align-items: center; justify-content: center;
          font-weight: 700; font-size: 13px; flex-shrink: 0;
        }
        .v-user-avatar.a { background: rgba(0,230,138,0.15); color: #00e68a; }
        .v-user-avatar.b { background: rgba(255,179,71,0.15); color: #ffb347; }
        .v-user-avatar.c { background: rgba(100,180,255,0.15); color: #64b4ff; }
        .v-user-avatar.d { background: rgba(255,92,92,0.15); color: #ff5c5c; }
        .v-user-avatar.e { background: rgba(200,130,255,0.15); color: #c882ff; }
        .v-user-info .v-user-name { font-weight: 600; font-size: 14px; }
        .v-user-info .v-user-email { font-size: 12px; color: var(--v-fg-dim); margin-top: 1px; }

        .v-balance { font-family: 'Space Grotesk', 'DM Sans', monospace; font-weight: 600; font-size: 15px; }
        .v-balance.positive { color: var(--v-accent); }
        .v-balance.low { color: var(--v-warning); }
        .v-balance.empty { color: var(--v-danger); }

        .v-status-badge {
          display: inline-flex; align-items: center; gap: 5px;
          padding: 4px 10px; border-radius: 20px;
          font-size: 11px; font-weight: 600;
          text-transform: uppercase; letter-spacing: 0.5px;
        }
        .v-status-badge.active { background: var(--v-accent-dim); color: var(--v-accent); }
        .v-status-badge.low { background: var(--v-warning-dim); color: var(--v-warning); }
        .v-status-badge.empty { background: var(--v-danger-dim); color: var(--v-danger); }
        .v-status-badge .dot {
          width: 6px; height: 6px; border-radius: 50%; background: currentColor;
        }

        .v-account-id {
          font-family: 'Space Grotesk', monospace;
          font-size: 13px; color: var(--v-fg-muted); letter-spacing: 0.5px;
        }

        .v-row-actions {
          display: flex; gap: 4px; opacity: 0; transition: opacity 0.2s;
        }
        .v-table tbody tr:hover .v-row-actions { opacity: 1; }
        .v-row-action-btn {
          width: 30px; height: 30px; border-radius: 6px;
          border: none; background: transparent;
          color: var(--v-fg-dim); cursor: pointer;
          display: flex; align-items: center; justify-content: center;
          font-size: 13px; transition: all 0.15s;
        }
        .v-row-action-btn:hover { background: var(--v-accent-dim); color: var(--v-accent); }
        .v-row-action-btn.v-danger:hover { background: var(--v-danger-dim); color: var(--v-danger); }

        /* Vault Pulse */
        .v-pulse-dot {
          width: 8px; height: 8px; border-radius: 50%;
          background: var(--v-accent);
          animation: vault-pulse 2s infinite;
          display: inline-block;
        }
        @keyframes vault-pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }

        /* Vault Slide-in Panel */
        .v-panel-overlay {
          position: fixed; inset: 0; background: rgba(0,0,0,0.5);
          z-index: 50; opacity: 0; pointer-events: none; transition: opacity 0.3s;
        }
        .v-panel-overlay.v-open { opacity: 1; pointer-events: all; }
        .v-transaction-panel {
          position: fixed; top: 0; right: 0;
          width: 560px; max-width: 90vw; height: 100vh;
          background: var(--v-bg-elevated); border-left: 1px solid var(--v-border);
          z-index: 51; transform: translateX(100%);
          transition: transform 0.35s cubic-bezier(0.4,0,0.2,1);
          display: flex; flex-direction: column;
        }
        .v-transaction-panel.v-open { transform: translateX(0); }
        .v-panel-header {
          padding: 24px; border-bottom: 1px solid var(--v-border);
          display: flex; align-items: flex-start; justify-content: space-between; flex-shrink: 0;
        }
        .v-panel-header .v-user-summary { display: flex; align-items: center; gap: 14px; }
        .v-panel-header .v-user-summary .v-avatar-lg {
          width: 48px; height: 48px; border-radius: 50%;
          display: flex; align-items: center; justify-content: center;
          font-weight: 700; font-size: 18px;
        }
        .v-panel-header .v-user-summary .v-details h3 {
          font-family: 'Space Grotesk', sans-serif; font-size: 18px; font-weight: 700;
        }
        .v-panel-header .v-user-summary .v-details .v-acc-id {
          font-size: 12px; color: var(--v-fg-dim);
          font-family: 'Space Grotesk', monospace; margin-top: 2px;
        }
        .v-panel-header .v-user-summary .v-details .v-current-bal {
          font-family: 'Space Grotesk', sans-serif;
          font-size: 22px; font-weight: 700; color: var(--v-accent); margin-top: 4px;
        }
        .v-close-panel {
          width: 36px; height: 36px; border-radius: var(--v-radius-sm);
          border: 1px solid var(--v-border); background: transparent;
          color: var(--v-fg-muted); cursor: pointer;
          display: flex; align-items: center; justify-content: center;
          font-size: 16px; transition: all 0.2s; flex-shrink: 0;
        }
        .v-close-panel:hover { border-color: var(--v-danger); color: var(--v-danger); }

        .v-date-filter {
          padding: 16px 24px; border-bottom: 1px solid var(--v-border);
          display: flex; align-items: center; gap: 10px; flex-shrink: 0; flex-wrap: wrap;
        }
        .v-date-filter label {
          font-size: 12px; color: var(--v-fg-dim); font-weight: 600;
          text-transform: uppercase; letter-spacing: 0.5px;
        }
        .v-date-filter input[type="date"] {
          background: var(--v-bg-card); border: 1px solid var(--v-border);
          border-radius: var(--v-radius-sm); padding: 7px 12px;
          color: var(--v-fg); font-family: inherit; font-size: 13px;
          outline: none; transition: border-color 0.2s;
        }
        .v-date-filter input[type="date"]:focus { border-color: var(--v-accent); }
        .v-date-filter input[type="date"]::-webkit-calendar-picker-indicator {
          filter: invert(0.6); cursor: pointer;
        }
        .v-quick-dates { display: flex; gap: 4px; margin-left: auto; }
        .v-quick-date-btn {
          padding: 5px 10px; border-radius: 6px;
          border: 1px solid var(--v-border); background: transparent;
          color: var(--v-fg-dim); font-size: 11px; font-weight: 600;
          font-family: inherit; cursor: pointer; transition: all 0.15s;
        }
        .v-quick-date-btn:hover { border-color: var(--v-fg-dim); color: var(--v-fg); }
        .v-quick-date-btn.v-active { background: var(--v-accent-dim); border-color: var(--v-accent); color: var(--v-accent); }

        .v-panel-body { flex: 1; overflow-y: auto; padding: 0; }
        .v-tx-item {
          display: flex; align-items: center; gap: 14px;
          padding: 16px 24px; border-bottom: 1px solid var(--v-border);
          transition: background 0.15s;
        }
        .v-tx-item:hover { background: var(--v-bg-hover); }
        .v-tx-icon {
          width: 38px; height: 38px; border-radius: var(--v-radius-sm);
          display: flex; align-items: center; justify-content: center;
          font-size: 14px; flex-shrink: 0;
        }
        .v-tx-icon.credit { background: var(--v-accent-dim); color: var(--v-accent); }
        .v-tx-icon.debit { background: var(--v-danger-dim); color: var(--v-danger); }
        .v-tx-icon.adjustment { background: var(--v-warning-dim); color: var(--v-warning); }
        .v-tx-details { flex: 1; min-width: 0; }
        .v-tx-details .v-tx-desc {
          font-size: 13px; font-weight: 600;
          white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
        }
        .v-tx-details .v-tx-meta {
          font-size: 11px; color: var(--v-fg-dim); margin-top: 2px;
          display: flex; gap: 10px; flex-wrap: wrap;
        }
        .v-tx-amount {
          font-family: 'Space Grotesk', sans-serif; font-weight: 700;
          font-size: 15px; text-align: right; flex-shrink: 0;
        }
        .v-tx-amount.credit { color: var(--v-accent); }
        .v-tx-amount.debit { color: var(--v-danger); }

        .v-empty-state {
          display: flex; flex-direction: column; align-items: center; justify-content: center;
          padding: 60px 20px; color: var(--v-fg-dim);
        }
        .v-empty-state i { font-size: 40px; margin-bottom: 16px; opacity: 0.3; }
        .v-empty-state p { font-size: 14px; }

        /* Vault Modal */
        .v-modal-overlay {
          position: fixed; inset: 0; background: rgba(0,0,0,0.6);
          z-index: 60; display: flex; align-items: center; justify-content: center;
          opacity: 0; pointer-events: none; transition: opacity 0.25s;
        }
        .v-modal-overlay.v-open { opacity: 1; pointer-events: all; }
        .v-modal {
          background: var(--v-bg-elevated); border: 1px solid var(--v-border);
          border-radius: var(--v-radius); width: 440px; max-width: 90vw;
          box-shadow: var(--v-shadow-lg);
          transform: scale(0.95) translateY(10px);
          transition: transform 0.25s cubic-bezier(0.4,0,0.2,1);
        }
        .v-modal-overlay.v-open .v-modal { transform: scale(1) translateY(0); }
        .v-modal-header {
          padding: 20px 24px; border-bottom: 1px solid var(--v-border);
          display: flex; align-items: center; justify-content: space-between;
        }
        .v-modal-header h3 {
          font-family: 'Space Grotesk', sans-serif; font-size: 17px; font-weight: 700;
        }
        .v-modal-body { padding: 24px; }
        .v-modal-footer {
          padding: 16px 24px; border-top: 1px solid var(--v-border);
          display: flex; justify-content: flex-end; gap: 8px;
        }
        .v-form-group { margin-bottom: 18px; }
        .v-form-group:last-child { margin-bottom: 0; }
        .v-form-label {
          display: block; font-size: 12px; font-weight: 600;
          color: var(--v-fg-muted); margin-bottom: 6px;
          text-transform: uppercase; letter-spacing: 0.5px;
        }
        .v-form-input, .v-form-select, .v-form-textarea {
          width: 100%; padding: 10px 14px;
          background: var(--v-bg-card); border: 1px solid var(--v-border);
          border-radius: var(--v-radius-sm); color: var(--v-fg);
          font-family: inherit; font-size: 14px;
          outline: none; transition: border-color 0.2s;
        }
        .v-form-input:focus, .v-form-select:focus, .v-form-textarea:focus { border-color: var(--v-accent); }
        .v-form-textarea { resize: vertical; min-height: 70px; }
        .v-form-select { cursor: pointer; }
        .v-form-select option { background: var(--v-bg-card); color: var(--v-fg); }
        .v-form-row { display: flex; gap: 12px; }
        .v-form-row .v-form-group { flex: 1; }

        /* Vault Toast */
        .v-toast-container {
          position: fixed; top: 20px; right: 20px;
          z-index: 100;
          display: flex; flex-direction: column; gap: 8px;
          max-width: calc(100vw - 40px);
        }
        .v-toast {
          background: var(--v-bg-card); border: 1px solid var(--v-border);
          border-radius: var(--v-radius-sm); padding: 14px 18px;
          display: flex; align-items: center; gap: 10px;
          box-shadow: var(--v-shadow-lg);
          font-size: 13px; font-weight: 500;
          animation: vault-toast-in 0.35s cubic-bezier(0.4,0,0.2,1);
          min-width: 280px;
        }
        .v-toast.v-success { border-left: 3px solid var(--v-accent); }
        .v-toast.v-success i { color: var(--v-accent); }
        .v-toast.v-error { border-left: 3px solid var(--v-danger); }
        .v-toast.v-error i { color: var(--v-danger); }
        .v-toast.v-removing { animation: vault-toast-out 0.3s forwards; }

        @keyframes vault-toast-in { from{opacity:0;transform:translateX(40px)} to{opacity:1;transform:translateX(0)} }
        @keyframes vault-toast-out { from{opacity:1;transform:translateX(0)} to{opacity:0;transform:translateX(40px)} }

        /* Vault Responsive */
        @media (max-width: 1100px) {
          .v-stats-row { grid-template-columns: repeat(2, 1fr); }
        }
        @media (max-width: 700px) {
          .v-topbar { padding: 14px 16px; }
          .v-search-box { min-width: 100%; order: 3; width: 100%; }
          .v-stats-row { grid-template-columns: 1fr; }
          .v-transaction-panel { width: 100vw; max-width: 100vw; }
        }
    </style>
    <style>
        *,
        ::before,
        ::after {
            --tw-border-spacing-x: 0;
            --tw-border-spacing-y: 0;
            --tw-translate-x: 0;
            --tw-translate-y: 0;
            --tw-rotate: 0;
            --tw-skew-x: 0;
            --tw-skew-y: 0;
            --tw-scale-x: 1;
            --tw-scale-y: 1;
            --tw-pan-x: ;
            --tw-pan-y: ;
            --tw-pinch-zoom: ;
            --tw-scroll-snap-strictness: proximity;
            --tw-gradient-from-position: ;
            --tw-gradient-via-position: ;
            --tw-gradient-to-position: ;
            --tw-ordinal: ;
            --tw-slashed-zero: ;
            --tw-numeric-figure: ;
            --tw-numeric-spacing: ;
            --tw-numeric-fraction: ;
            --tw-ring-inset: ;
            --tw-ring-offset-width: 0px;
            --tw-ring-offset-color: #fff;
            --tw-ring-color: rgb(59 130 246 / 0.5);
            --tw-ring-offset-shadow: 0 0 #0000;
            --tw-ring-shadow: 0 0 #0000;
            --tw-shadow: 0 0 #0000;
            --tw-shadow-colored: 0 0 #0000;
            --tw-blur: ;
            --tw-brightness: ;
            --tw-contrast: ;
            --tw-grayscale: ;
            --tw-hue-rotate: ;
            --tw-invert: ;
            --tw-saturate: ;
            --tw-sepia: ;
            --tw-drop-shadow: ;
            --tw-backdrop-blur: ;
            --tw-backdrop-brightness: ;
            --tw-backdrop-contrast: ;
            --tw-backdrop-grayscale: ;
            --tw-backdrop-hue-rotate: ;
            --tw-backdrop-invert: ;
            --tw-backdrop-opacity: ;
            --tw-backdrop-saturate: ;
            --tw-backdrop-sepia: ;
            --tw-contain-size: ;
            --tw-contain-layout: ;
            --tw-contain-paint: ;
            --tw-contain-style:
        }

        ::backdrop {
            --tw-border-spacing-x: 0;
            --tw-border-spacing-y: 0;
            --tw-translate-x: 0;
            --tw-translate-y: 0;
            --tw-rotate: 0;
            --tw-skew-x: 0;
            --tw-skew-y: 0;
            --tw-scale-x: 1;
            --tw-scale-y: 1;
            --tw-pan-x: ;
            --tw-pan-y: ;
            --tw-pinch-zoom: ;
            --tw-scroll-snap-strictness: proximity;
            --tw-gradient-from-position: ;
            --tw-gradient-via-position: ;
            --tw-gradient-to-position: ;
            --tw-ordinal: ;
            --tw-slashed-zero: ;
            --tw-numeric-figure: ;
            --tw-numeric-spacing: ;
            --tw-numeric-fraction: ;
            --tw-ring-inset: ;
            --tw-ring-offset-width: 0px;
            --tw-ring-offset-color: #fff;
            --tw-ring-color: rgb(59 130 246 / 0.5);
            --tw-ring-offset-shadow: 0 0 #0000;
            --tw-ring-shadow: 0 0 #0000;
            --tw-shadow: 0 0 #0000;
            --tw-shadow-colored: 0 0 #0000;
            --tw-blur: ;
            --tw-brightness: ;
            --tw-contrast: ;
            --tw-grayscale: ;
            --tw-hue-rotate: ;
            --tw-invert: ;
            --tw-saturate: ;
            --tw-sepia: ;
            --tw-drop-shadow: ;
            --tw-backdrop-blur: ;
            --tw-backdrop-brightness: ;
            --tw-backdrop-contrast: ;
            --tw-backdrop-grayscale: ;
            --tw-backdrop-hue-rotate: ;
            --tw-backdrop-invert: ;
            --tw-backdrop-opacity: ;
            --tw-backdrop-saturate: ;
            --tw-backdrop-sepia: ;
            --tw-contain-size: ;
            --tw-contain-layout: ;
            --tw-contain-paint: ;
            --tw-contain-style:
        }

        /* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */
        *,
        ::after,
        ::before {
            box-sizing: border-box;
            border-width: 0;
            border-style: solid;
            border-color: #e5e7eb
        }

        ::after,
        ::before {
            --tw-content: ''
        }

        :host,
        html {
            line-height: 1.5;
            -webkit-text-size-adjust: 100%;
            -moz-tab-size: 4;
            tab-size: 4;
            font-family: ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
            font-feature-settings: normal;
            font-variation-settings: normal;
            -webkit-tap-highlight-color: transparent
        }

        body {
            margin: 0;
            line-height: inherit
        }

        hr {
            height: 0;
            color: inherit;
            border-top-width: 1px
        }

        abbr:where([title]) {
            -webkit-text-decoration: underline dotted;
            text-decoration: underline dotted
        }

        h1,
        h2,
        h3,
        h4,
        h5,
        h6 {
            font-size: inherit;
            font-weight: inherit
        }

        a {
            color: inherit;
            text-decoration: inherit
        }

        b,
        strong {
            font-weight: bolder
        }

        code,
        kbd,
        pre,
        samp {
            font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
            font-feature-settings: normal;
            font-variation-settings: normal;
            font-size: 1em
        }

        small {
            font-size: 80%
        }

        sub,
        sup {
            font-size: 75%;
            line-height: 0;
            position: relative;
            vertical-align: baseline
        }

        sub {
            bottom: -.25em
        }

        sup {
            top: -.5em
        }

        table {
            text-indent: 0;
            border-color: inherit;
            border-collapse: collapse
        }

        button,
        input,
        optgroup,
        select,
        textarea {
            font-family: inherit;
            font-feature-settings: inherit;
            font-variation-settings: inherit;
            font-size: 100%;
            font-weight: inherit;
            line-height: inherit;
            letter-spacing: inherit;
            color: inherit;
            margin: 0;
            padding: 0
        }

        button,
        select {
            text-transform: none
        }

        button,
        input:where([type=button]),
        input:where([type=reset]),
        input:where([type=submit]) {
            -webkit-appearance: button;
            appearance: button;
            background-color: transparent;
            background-image: none
        }

        :-moz-focusring {
            outline: auto
        }

        :-moz-ui-invalid {
            box-shadow: none
        }

        progress {
            vertical-align: baseline
        }

        ::-webkit-inner-spin-button,
        ::-webkit-outer-spin-button {
            height: auto
        }

        [type=search] {
            -webkit-appearance: textfield;
            appearance: textfield;
            outline-offset: -2px
        }

        ::-webkit-search-decoration {
            -webkit-appearance: none
        }

        ::-webkit-file-upload-button {
            -webkit-appearance: button;
            font: inherit
        }

        summary {
            display: list-item
        }

        blockquote,
        dd,
        dl,
        figure,
        h1,
        h2,
        h3,
        h4,
        h5,
        h6,
        hr,
        p,
        pre {
            margin: 0
        }

        fieldset {
            margin: 0;
            padding: 0
        }

        legend {
            padding: 0
        }

        menu,
        ol,
        ul {
            list-style: none;
            margin: 0;
            padding: 0
        }

        dialog {
            padding: 0
        }

        textarea {
            resize: vertical
        }

        input::placeholder,
        textarea::placeholder {
            opacity: 1;
            color: #9ca3af
        }

        [role=button],
        button {
            cursor: pointer
        }

        :disabled {
            cursor: default
        }

        audio,
        canvas,
        embed,
        iframe,
        img,
        object,
        svg,
        video {
            display: block
        }

        img,
        video {
            max-width: 100%;
            height: auto
        }

        [hidden]:where(:not([hidden=until-found])) {
            display: none
        }

        .fixed {
            position: fixed
        }

        .absolute {
            position: absolute
        }

        .relative {
            position: relative
        }

        .sticky {
            position: sticky
        }

        .inset-0 {
            inset: 0px
        }

        .inset-y-0 {
            top: 0px;
            bottom: 0px
        }

        .left-0 {
            left: 0px
        }

        .left-1\/2 {
            left: 50%
        }

        .left-4 {
            left: 1rem
        }

        .right-0 {
            right: 0px
        }

        .right-3 {
            right: 0.75rem
        }

        .top-0 {
            top: 0px
        }

        .top-1\/2 {
            top: 50%
        }

        .top-4 {
            top: 1rem
        }

        .z-30 {
            z-index: 30
        }

        .z-40 {
            z-index: 40
        }

        .z-50 {
            z-index: 50
        }

        .z-\[10000\] {
            z-index: 10000
        }

        .z-\[11000\] {
            z-index: 11000
        }

        .mx-auto {
            margin-left: auto;
            margin-right: auto
        }

        .mb-2 {
            margin-bottom: 0.5rem
        }

        .mb-3 {
            margin-bottom: 0.75rem
        }

        .mb-4 {
            margin-bottom: 1rem
        }

        .mb-6 {
            margin-bottom: 1.5rem
        }

        .mb-8 {
            margin-bottom: 2rem
        }

        .mt-1 {
            margin-top: 0.25rem
        }

        .mt-4 {
            margin-top: 1rem
        }

        .block {
            display: block
        }

        .flex {
            display: flex
        }

        .hidden {
            display: none
        }

        .h-10 {
            height: 2.5rem
        }

        .h-32 {
            height: 8rem
        }

        .h-8 {
            height: 2rem
        }

        .h-full {
            height: 100%
        }

        .h-px {
            height: 1px
        }

        .min-h-screen {
            min-height: 100vh
        }

        .w-10 {
            width: 2.5rem
        }

        .w-32 {
            width: 8rem
        }

        .w-64 {
            width: 16rem
        }

        .w-8 {
            width: 2rem
        }

        .w-full {
            width: 100%
        }

        .max-w-md {
            max-width: 28rem
        }

        .flex-1 {
            flex: 1 1 0%
        }

        .flex-shrink-0 {
            flex-shrink: 0
        }

        .-translate-x-1\/2 {
            --tw-translate-x: -50%;
            transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))
        }

        .-translate-x-full {
            --tw-translate-x: -100%;
            transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))
        }

        .-translate-y-1\/2 {
            --tw-translate-y: -50%;
            transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))
        }

        .-translate-y-20 {
            --tw-translate-y: -5rem;
            transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))
        }

        .transform {
            transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))
        }

        .flex-col {
            flex-direction: column
        }

        .flex-wrap {
            flex-wrap: wrap
        }

        .items-center {
            align-items: center
        }

        .justify-end {
            justify-content: flex-end
        }

        .justify-center {
            justify-content: center
        }

        .justify-between {
            justify-content: space-between
        }

        .gap-1\.5 {
            gap: 0.375rem
        }

        .gap-2 {
            gap: 0.5rem
        }

        .gap-3 {
            gap: 0.75rem
        }

        .gap-4 {
            gap: 1rem
        }

        .space-y-1> :not([hidden])~ :not([hidden]) {
            --tw-space-y-reverse: 0;
            margin-top: calc(0.25rem * calc(1 - var(--tw-space-y-reverse)));
            margin-bottom: calc(0.25rem * var(--tw-space-y-reverse))
        }

        .space-y-2> :not([hidden])~ :not([hidden]) {
            --tw-space-y-reverse: 0;
            margin-top: calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));
            margin-bottom: calc(0.5rem * var(--tw-space-y-reverse))
        }

        .space-y-4> :not([hidden])~ :not([hidden]) {
            --tw-space-y-reverse: 0;
            margin-top: calc(1rem * calc(1 - var(--tw-space-y-reverse)));
            margin-bottom: calc(1rem * var(--tw-space-y-reverse))
        }

        .overflow-hidden {
            overflow: hidden
        }

        .overflow-y-auto {
            overflow-y: auto
        }

        .rounded {
            border-radius: 0.25rem
        }

        .rounded-full {
            border-radius: 9999px
        }

        .rounded-lg {
            border-radius: 0.5rem
        }

        .rounded-xl {
            border-radius: 0.75rem
        }

        .border {
            border-width: 1px
        }

        .border-b {
            border-bottom-width: 1px
        }

        .border-r {
            border-right-width: 1px
        }

        .object-contain {
            object-fit: contain
        }

        .p-2 {
            padding: 0.5rem
        }

        .p-3 {
            padding: 0.75rem
        }

        .p-4 {
            padding: 1rem
        }

        .p-6 {
            padding: 1.5rem
        }

        .px-3 {
            padding-left: 0.75rem;
            padding-right: 0.75rem
        }

        .px-4 {
            padding-left: 1rem;
            padding-right: 1rem
        }

        .py-2 {
            padding-top: 0.5rem;
            padding-bottom: 0.5rem
        }

        .py-2\.5 {
            padding-top: 0.625rem;
            padding-bottom: 0.625rem
        }

        .py-3 {
            padding-top: 0.75rem;
            padding-bottom: 0.75rem
        }

        .pb-24 {
            padding-bottom: 6rem
        }

        .pr-10 {
            padding-right: 2.5rem
        }

        .text-left {
            text-align: left
        }

        .text-center {
            text-align: center
        }

        .font-mono {
            font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace
        }

        .text-2xl {
            font-size: 1.5rem;
            line-height: 2rem
        }

        .text-3xl {
            font-size: 1.875rem;
            line-height: 2.25rem
        }

        .text-\[10px\] {
            font-size: 10px
        }

        .text-sm {
            font-size: 0.875rem;
            line-height: 1.25rem
        }

        .text-xl {
            font-size: 1.25rem;
            line-height: 1.75rem
        }

        .text-xs {
            font-size: 0.75rem;
            line-height: 1rem
        }

        .font-bold {
            font-weight: 700
        }

        .font-medium {
            font-weight: 500
        }

        .uppercase {
            text-transform: uppercase
        }

        .tracking-tight {
            letter-spacing: -0.025em
        }

        .tracking-wide {
            letter-spacing: 0.025em
        }

        .tracking-widest {
            letter-spacing: 0.1em
        }

        .text-gray-400 {
            --tw-text-opacity: 1;
            color: rgb(156 163 175 / var(--tw-text-opacity, 1))
        }

        .text-zinc-500 {
            --tw-text-opacity: 1;
            color: rgb(113 113 122 / var(--tw-text-opacity, 1))
        }

        .opacity-0 {
            opacity: 0
        }

        .opacity-50 {
            opacity: 0.5
        }

        .opacity-80 {
            opacity: 0.8
        }

        .shadow-lg {
            --tw-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
            --tw-shadow-colored: 0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);
            box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)
        }

        .transition-all {
            transition-property: all;
            transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
            transition-duration: 150ms
        }

        .transition-colors {
            transition-property: color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;
            transition-property: color, background-color, border-color, text-decoration-color, fill, stroke;
            transition-property: color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;
            transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
            transition-duration: 150ms
        }

        .hover\:text-white:hover {
            --tw-text-opacity: 1;
            color: rgb(255 255 255 / var(--tw-text-opacity, 1))
        }

        @media (min-width: 1024px) {
            .lg\:ml-64 {
                margin-left: 16rem
            }

            .lg\:flex {
                display: flex
            }

            .lg\:hidden {
                display: none
            }

            .lg\:translate-x-0 {
                --tw-translate-x: 0px;
                transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))
            }

            .lg\:p-8 {
                padding: 2rem
            }
        }

        /* ===== CKA LAUNDRY STYLES ===== */
        .glow-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #8B0000;
            box-shadow: 0 0 12px rgba(139,0,0,0.6);
            animation: pulse-dot 2s ease-in-out infinite;
        }
        @keyframes pulse-dot {
            0%, 100% { opacity: 0.6; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.3); }
        }
        .btn-primary {
            background: #8B0000;
            color: #fff;
            padding: 12px 28px;
            border-radius: 9999px;
            font-size: 14px;
            font-weight: 500;
            border: none;
            cursor: pointer;
            transition: all 0.3s;
        }
        .btn-primary:hover {
            background: #9B0F0F;
            transform: scale(1.02);
            box-shadow: 0 10px 30px -5px rgba(139,0,0,0.4);
        }
        .number-display {
            font-size: 32px;
            font-weight: 600;
            letter-spacing: 0.08em;
            color: #fff;
            text-align: center;
            padding: 20px;
            border-radius: 16px;
            background: rgba(139,0,0,0.08);
            border: 1px solid rgba(139,0,0,0.2);
        }
        .laundry-item-card {
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(255,255,255,0.06);
            border-radius: 16px;
            overflow: hidden;
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
        }
        .laundry-item-card:hover {
            background: rgba(255,255,255,0.06);
            border-color: rgba(139,0,0,0.3);
            transform: translateY(-4px);
            box-shadow: 0 16px 32px -10px rgba(139,0,0,0.2);
        }
        .item-visual {
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            background: radial-gradient(ellipse at 50% 60%, rgba(255,255,255,0.06) 0%, rgba(5,5,5,0) 70%);
        }
        .category-tag {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 4px 12px;
            border-radius: 9999px;
            font-size: 10px;
            font-weight: 600;
            letter-spacing: 0.08em;
            text-transform: uppercase;
        }
        .qty-control {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.08);
            border-radius: 9999px;
            padding: 4px 8px;
            margin-top: auto;
        }
        .qty-btn {
            width: 28px;
            height: 28px;
            border-radius: 50%;
            background: rgba(139,0,0,0.2);
            border: 1px solid rgba(139,0,0,0.4);
            color: #fff;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s;
        }
        .qty-btn:hover {
            background: #8B0000;
            transform: scale(1.1);
        }
        .qty-display {
            font-size: 14px;
            font-weight: 600;
            min-width: 24px;
            text-align: center;
        }
        .category-filter {
            background: rgba(255,255,255,0.04);
            border: 1px solid rgba(255,255,255,0.08);
            color: #a3a3a3;
            padding: 8px 18px;
            border-radius: 9999px;
            font-size: 12px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.25s;
        }
        .category-filter:hover {
            background: rgba(255,255,255,0.08);
            border-color: rgba(255,255,255,0.2);
            color: #fff;
        }
        .category-filter.active {
            background: rgba(139,0,0,0.2);
            border-color: rgba(139,0,0,0.5);
            color: #ef4444;
        }
        .status-badge {
            padding: 4px 12px;
            border-radius: 9999px;
            font-size: 10px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.1em;
        }
        .status-pending { background: rgba(234, 179, 8, 0.15); color: #eab308; border: 1px solid rgba(234, 179, 8, 0.3); }
        .status-inwash { background: rgba(59, 130, 246, 0.15); color: #60a5fa; border: 1px solid rgba(59, 130, 246, 0.3); }
        .status-ready { background: rgba(168, 85, 247, 0.15); color: #c084fc; border: 1px solid rgba(168, 85, 247, 0.3); }
        .status-completed, .status-delivered { background: rgba(34, 197, 94, 0.15); color: #4ade80; border: 1px solid rgba(34, 197, 94, 0.3); }
        .cart-badge {
            position: absolute;
            top: -4px;
            right: -4px;
            min-width: 18px;
            height: 18px;
            border-radius: 9999px;
            background: #8B0000;
            color: #fff;
            font-size: 10px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0 4px;
            border: 2px solid #0a0a0a;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.2s;
        }
        .cart-badge.visible { opacity: 1; }
    </style>
</head>

<body><!-- INTRO SCREEN -->
    <div id="introScreen"><canvas id="introParticleCanvas"><br></canvas>
        <div class="intro-scan"><br></div>
        <div id="introRing"><br></div>
        <div id="introLogoWrap"><img id="introLogo" src="https://i.imgur.com/6FxkQ8r.png" alt="CKA" style="display: block; transform-origin: center center;">
            <div id="introTagline">Culture &bull; Character &bull; Confidence</div>
            <p style="color: var(--text-muted); font-size: 12px; margin-top: 16px; text-align: center; padding: 0 24px;">✅ This project is officially associated with CKA International School.</p>
        </div><!-- <video id="introVideo" src="Intro for the site.mp4" playsinline></video> -->
    </div>
    <div id="animatedBg" class="animated-bg"><br></div><canvas id="pixelCanvas"><br></canvas>
    <div id="installPrompt"><span>📱 Install CKA Connect</span> <button class="btn-bubble btn-bubble-small" onclick="downloadAsPWA()">Install</button> <button class="btn-bubble btn-bubble-small" onclick="dismissInstall()">✕</button></div>
    <div class="download-modal" id="downloadModal">
        <div class="download-window glass-card">
            <div class="flex items-center justify-between mb-4">
                <h3 class="font-bold font-mono text-xl">Download CKA Connect 📥</h3><button onclick="closeDownloadModal()" class="text-2xl" style="color: var(--text-secondary);">✕</button>
            </div>
            <p class="text-sm mb-6" style="color: var(--text-muted);">Get the best experience on your device</p>
            <div class="download-options"><button class="download-option-btn primary" onclick="downloadAsPWA()">&nbsp;<span class="download-option-icon">💻</span>
                    <div>
                        <div class="font-bold">Install App (PWA)</div>
                        <div class="text-xs opacity-80">Fastest and recommended</div>
                    </div>
                </button> <a href="#" class="download-option-btn" id="iosDownload">&nbsp;<span class="download-option-icon">🍎</span>
                    <div>
                        <div class="font-bold">iOS Version</div>
                        <div class="text-xs opacity-80">App Store coming soon</div>
                    </div>
                </a> <a href="#" class="download-option-btn" id="androidDownload">&nbsp;<span class="download-option-icon">🤖</span>
                    <div>
                        <div class="font-bold">Android Version</div>
                        <div class="text-xs opacity-80">Play Store coming soon</div>
                    </div>
                </a></div>
            <div class="download-hint">💡 **Pro Tip:** To install on iOS, tap the share icon (square with arrow) and select &quot;Add to Home Screen&quot;.</div>
        </div>
    </div><!-- New Chat Modal -->
    <div id="newChatModal" class="hidden fixed inset-0 z-[11000] flex items-center justify-center p-4">
        <div class="glass-card w-full max-w-md rounded-xl overflow-hidden animate-scale-in flex flex-col" style="max-height: 85vh;">
            <div class="p-4 border-b flex items-center justify-between" style="border-color: var(--border);">
                <h3 class="font-medium font-mono text-sm">New Conversation</h3><button onclick="closeNewChatModal()" style="color: var(--text-secondary); font-size: 24px;">✕</button>
            </div>
            <div class="flex border-b" style="border-color: var(--border);"><button onclick="setNewChatType('direct')" id="directChatTab" class="flex-1 py-3 text-sm font-medium active">Direct Message</button> <button onclick="setNewChatType('group')" id="groupChatTab" class="flex-1 py-3 text-sm font-medium">Group Chat</button></div>
            <div id="directChatSection" class="p-4 flex flex-col flex-1 overflow-hidden"><input type="text" id="userSearch" class="input-neon w-full mb-4" placeholder="Search students..." onkeyup="searchUsers()">
                <div id="userList" class="flex-1 overflow-y-auto space-y-2 no-scrollbar">
                    <div class="p-4 text-center" style="color: var(--text-muted);">Loading students...</div>
                </div>
            </div>
            <div id="groupChatSection" class="hidden p-4 flex flex-col flex-1 overflow-hidden">
                <div class="space-y-4 flex flex-col flex-1 overflow-hidden">
                    <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Group Name</label> <input type="text" id="groupName" class="input-neon w-full" placeholder="e.g. Science Project Group"></div>
                    <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Select Members</label>
                        <div id="selectedUsers" class="flex flex-wrap gap-2 mb-3"><br></div><input type="text" id="groupUserSearch" class="input-neon w-full" placeholder="Search members..." onkeyup="searchGroupUsers()">
                    </div>
                    <div id="groupUserList" class="flex-1 overflow-y-auto space-y-2 no-scrollbar">
                        <div class="p-4 text-center" style="color: var(--text-muted);">Loading students...</div>
                    </div><button onclick="createGroupChat()" class="btn-bubble btn-bubble-primary w-full py-3 rounded-full">Create Group</button>
                </div>
            </div>
        </div>
    </div>
    <div class="floating-actions" id="floatingActions"><button class="fab-button" onclick="openAIModal()" title="AI Assistant" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);">🤖</button></div>
    <div class="theme-switcher-container" id="themeContainer"><button class="theme-toggle-btn" id="themeToggleBtn" title="Change Theme">&nbsp;<svg class="sun-icon" style="width: 24px; height: 24px;" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">&nbsp; <line x1="12" y1="1" x2="12" y2="3"></line>
                <line x1="12" y1="21" x2="12" y2="23"></line>
                <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"></line>
                <line x1="18.36" y1="18.36" x2="19.78" y2="19.78"></line>
                <line x1="1" y1="12" x2="3" y2="12"></line>
                <line x1="21" y1="12" x2="23" y2="12"></line>
                <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"></line>
                <line x1="18.36" y1="5.64" x2="19.78" y2="4.22"></line>&nbsp;
            </svg>&nbsp;</button>
        <div class="theme-dropdown">
            <div class="theme-option" onclick="setTheme('light')" data-theme="light">
                <div class="theme-icon">☀️</div>
                <div class="theme-preview light"><br></div><span>Light</span>
            </div>
            <div class="theme-option" onclick="setTheme('dark')" data-theme="dark">
                <div class="theme-icon">🌙</div>
                <div class="theme-preview dark"><br></div><span>Dark</span>
            </div>
            <div class="theme-option" onclick="openCustomThemePicker()" data-theme="custom">
                <div class="theme-icon">🎨</div>
                <div class="theme-preview custom"><br></div><span>Custom</span>
            </div>
        </div>
    </div>
    <div id="loginScreen" class="min-h-screen flex items-center justify-center p-4">
        <div class="w-full max-w-md">
            <div class="text-center mb-8">
                <div class="w-32 h-32 mx-auto mb-4"><img src="https://i.imgur.com/6FxkQ8r.png" alt="CKA Logo" class="w-full h-full object-contain"></div>
                <h1 class="text-3xl font-bold font-mono mb-2">CKA CONNECT</h1>
                <p class="text-sm" style="color: var(--text-muted);">Welcome</p>
            </div>
            <div class="glass-card rounded-xl overflow-hidden">
                <div class="flex border-b" style="border-color: var(--border);" id="loginTypeTabs">
                    <div class="auth-tab active" onclick="switchLoginType('student-teacher')">Student / Teacher</div>
                    <div class="auth-tab" onclick="switchLoginType('parent')">Parent</div>
                </div>
                <div class="p-6">
                    <!-- Student/Teacher Section -->
                    <div id="studentTeacherSection">
                        <div class="space-y-4">
                            <button type="button" onclick="signInWithGoogle()" class="w-full py-3 rounded font-medium flex items-center justify-center gap-3 border" style="background: white; color: #333; border-color: #e0e0e0; min-height: 44px;">
                                <svg width="20" height="20" viewBox="0 0 48 48">
                                    <path fill="#EA4335" d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.94 2.42 30.34 0 24 0 14.65 0 7.08 6.21 3.57 16.71l8.05 6.24C17.86 12.57 20.64 9.5 24 9.5z"></path>
                                    <path fill="#34A853" d="M46.98 24.55c0-1.57-.15-3.09-.42-4.55H24v9h13.09c-.92 4.94-3.89 9.11-8.38 11.92l7.07 5.48c4.21-3.88 6.85-9.6 6.85-15.24 6.85-20.88 10.32 4.42 8.05 1.83 8.05 4.57 4.57 4.57z"></path>
                                    <path fill="#4285F4" d="M7.57 29.45c-1.21-3.58-1.21-7.42 0-11l-8.05-6.24C-2.18 16.93 0 20.43 0 24c0 3.57.94 6.94 2.7 10l8.05-6.24z"></path>
                                    <path fill="#FBBC05" d="M24 48c6.34 0 11.94-2.42 16.04-6.57l-7.07-5.48c-2.57 1.83-5.88 2.92-9.77 2.92-3.36 0-6.14-1.07-8.38-2.92l-8.05 6.24C6.92 45.79 14.49 48 24 48z"></path>
                                </svg>
                                Sign in with Google (CKAINTL.com only)
                            </button>
                        </div>
                    </div>
                    <!-- Parent Section -->
                    <div id="parentSection" class="hidden">
                        <div class="flex border-b mb-4" style="border-color: var(--border);" id="parentAuthTabs">
                            <div class="auth-tab active" onclick="switchParentAuthTab('login')">Log In</div>
                            <div class="auth-tab" onclick="switchParentAuthTab('signup')">Create Account</div>
                        </div>
                        <form id="parentAuthForm" class="space-y-4">
                            <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Email</label> <input type="email" id="parentEmailInput" placeholder="parent@example.com" class="input-neon" autocomplete="email"></div>
                            <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Password</label>
                                <div class="relative"><input type="password" id="parentPasswordInput" placeholder="••••••••" class="input-neon pr-10" autocomplete="current-password"> <button type="button" onclick="togglePasswordVisibility('parentPasswordInput')" class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-white transition-colors">&nbsp;<svg id="eyeIcon-parentPasswordInput" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye">
                                        <path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"></path>
                                    </svg>&nbsp;</button></div>
                            </div>
                            <div id="parentSignupFields" class="hidden space-y-4">
                                <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Confirm Password</label>
                                    <div class="relative"><input type="password" id="parentConfirmInput" placeholder="••••••••" class="input-neon pr-10"> <button type="button" onclick="togglePasswordVisibility('parentConfirmInput')" class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-white transition-colors">&nbsp;<svg id="eyeIcon-parentConfirmInput" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye">
                                                <path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"></path>
                                            </svg>&nbsp;</button></div>
                                </div>
                                <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Display Name</label> <input type="text" id="parentRealNameInput" placeholder="Your name" class="input-neon"></div>
                            </div>
                            <button type="submit" id="parentAuthSubmitBtn" class="btn-neon w-full py-3 rounded font-medium">Log In</button>
                        </form>
                        <div class="flex justify-end mt-3"><button type="button" onclick="showForgotPasswordPrompt()" class="text-[10px] uppercase tracking-widest text-zinc-500 hover:text-white transition-colors">Forgot Password?</button></div>
                    </div>
                    <div id="loginError" class="mt-4 text-sm" style="color: var(--danger); display: none;"><br></div>
                </div>
            </div>
        </div>
    </div>
    <div id="mainApp" class="hidden min-h-screen"><button id="mobileNavToggle" class="lg:hidden fixed top-4 left-4 z-50 p-3 rounded-full glass-card" onclick="toggleMobileNav()">&nbsp;<span class="emoji">☰</span>&nbsp;</button>
        <aside id="sidebar" class="mobile-nav lg:flex flex-col w-64 fixed left-0 top-0 h-full z-40 border-r glass-card transform -translate-x-full lg:translate-x-0" style="background: var(--bg-secondary);">
            <div class="p-6 border-b" style="border-color: var(--border);">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 flex-shrink-0"><img src="https://i.imgur.com/6FxkQ8r.png" alt="CKA Logo" class="w-full h-full object-contain"></div>
                    <div class="flex flex-col">
                        <h1 class="font-bold font-mono text-sm tracking-tight">CKA CONNECT</h1>
                        <div class="flex items-center gap-1.5"> <span class="text-[10px] uppercase tracking-widest opacity-50">Online</span></div>
                    </div>
                </div>
            </div>
            <nav class="flex-1 p-2 space-y-1 overflow-y-auto no-scrollbar" id="sidebarNav"><br></nav>
            <div class="user-info-bottom">
                <div class="w-10 h-10 rounded-full" style="background: var(--accent); display: flex; align-items: center; justify-content: center; color: var(--bg-primary); font-weight: bold;" id="sidebarAvatarBottom">?</div>
                <div>
                    <h3 class="font-medium text-sm" id="sidebarNameBottom">Loading...</h3>
                    <p class="text-xs" style="color: var(--text-muted);" id="sidebarRoleBottom">Student</p>
                </div>
            </div>
            <div class="p-4 space-y-1" style="border-top: 1px solid var(--border);"><button onclick="openDownloadModal()" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-left text-sm" style="color: var(--text-secondary);">&nbsp;<span class="emoji">📥</span><span>Download App</span>&nbsp;</button> <button onclick="logout()" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-left text-sm" style="color: var(--text-secondary);">&nbsp;<span class="emoji">🚪</span><span>Log Out</span>&nbsp;</button></div>
        </aside>
        <header class="lg:hidden sticky top-0 z-30 p-4 border-b glass-card flex items-center justify-between" style="background: var(--bg-secondary);">
            <div class="flex items-center gap-2"><img src="https://i.imgur.com/6FxkQ8r.png" alt="CKA Logo" class="w-8 h-8 object-contain">
                <h1 class="font-mono font-bold text-sm">CKA CONNECT</h1>
            </div>
        </header>
        <header id="desktopHeader" class="hidden lg:flex sticky top-0 z-30 p-4 border-b glass-card items-center justify-end gap-4" style="background: var(--bg-secondary); margin-left: 256px;"><br></header>
        <main class="lg:ml-64 p-4 lg:p-8 pb-24">
            <div id="contentContainer"><br></div>
        </main>
    </div>
    <div id="actionModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4" style="background: rgba(0,0,0,0.8);">
        <div class="glass-card w-full max-w-md rounded-xl overflow-hidden animate-scale-in">
            <div class="p-4 border-b flex items-center justify-between" style="border-color: var(--border);">
                <h3 class="font-medium font-mono text-sm" id="modalTitle">Action</h3><button onclick="closeModal()" style="color: var(--text-secondary); font-size: 24px;">✕</button>
            </div>
            <div id="modalContent" class="p-4"><br></div>
        </div>
    </div>
    <!-- CKA Laundry Order Tracking Overlay -->
    <div class="signup-overlay" id="laundryTrackOverlay" style="display:none;">
        <div class="signup-card">
            <button onclick="closeLaundryTrackModal()" class="absolute top-4 right-4 w-8 h-8 rounded-full flex items-center justify-center" style="background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.08);color:#737373;cursor:pointer">✕</button>
            <div class="flex items-center gap-3 mb-6"><div class="glow-dot" style="width:6px;height:6px"></div><span class="text-xs font-medium tracking-widest uppercase text-neutral-400">TRACK LAUNDRY ORDER</span></div>
            <div class="text-center mb-6">
                <h3 class="text-xl font-medium tracking-tight mb-2 text-white">Enter Laundry ID</h3>
                <p class="text-neutral-400 font-light text-sm">Check the live status of submitted laundry items.</p>
            </div>
            <div class="mb-4">
                <input type="text" class="name-input" id="laundryTrackIdInput" placeholder="e.g. CKA-0001" autocomplete="off">
            </div>
            <button onclick="checkLaundryOrderStatus()" class="btn-primary w-full tracking-widest uppercase">
                <iconify-icon icon="lucide:search" width="14" style="margin-right:6px;vertical-align:middle"></iconify-icon>Track Status
            </button>
            <div id="laundryTrackResult" class="mt-6"></div>
        </div>
    </div>
    <div id="aiModal" class="hidden fixed inset-y-0 right-0 z-[10000]" onclick="if(event.target === this) closeAIModal()">
        <div class="glass-card">
            <div class="ai-header">
                <div class="ai-header-info">
                    <div class="ai-avatar">🤖</div>
                    <div class="ai-title-container">
                        <h3>CKA Assistant</h3>
                        <div class="ai-status">NVIDIA AI Online</div>
                    </div>
                </div><button onclick="closeAIModal()" class="ai-close-btn">✕</button>
            </div>
            <div id="aiChatMessages"><br></div>
            <div class="ai-input-container">
                <div class="ai-input-wrapper"><input type="text" id="aiInput" placeholder="Ask me anything..." onkeydown="if(event.key==='Enter')sendAIMessage()"> <button onclick="sendAIMessage()" class="ai-send-btn">➤</button></div>
            </div>
        </div>
    </div>
    <div class="color-picker-modal" id="colorPickerModal">
        <div class="color-picker-window">
            <div class="color-picker-header">
                <h3 class="color-picker-title">Custom Theme Studio 🎨</h3><button class="color-picker-close" onclick="closeCustomThemePicker()">✕</button>
            </div>
            <div class="gradient-presets">
                <h4>🌈 Gradient Presets</h4>
                <div class="gradient-grid">
                    <div class="gradient-option active" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);" onclick="applyGradient('purple')" data-gradient="purple">Purple Dream</div>
                    <div class="gradient-option" style="background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);" onclick="applyGradient('pink')" data-gradient="pink">Pink Sunset</div>
                    <div class="gradient-option" style="background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);" onclick="applyGradient('blue')" data-gradient="blue">Ocean Blue</div>
                    <div class="gradient-option" style="background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);" onclick="applyGradient('green')" data-gradient="green">Mint Fresh</div>
                    <div class="gradient-option" style="background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);" onclick="applyGradient('coral')" data-gradient="coral">Coral Reef</div>
                    <div class="gradient-option" style="background: linear-gradient(135deg, #30cfd0 0%, #330867 100%);" onclick="applyGradient('deep')" data-gradient="deep">Deep Space</div>
                </div>
            </div>
            <div class="color-preview-box" id="colorPreviewBox"><br></div>
            <div class="color-spectrum" id="colorSpectrum"><br></div>
            <div class="color-spectrum-slider" id="colorSlider"><br></div>
            <div class="color-values">
                <div class="color-input-group"><label>Red</label>&nbsp;<input type="number" id="colorRed" min="0" max="255" value="102"></div>
                <div class="color-input-group"><label>Green</label>&nbsp;<input type="number" id="colorGreen" min="0" max="255" value="126"></div>
                <div class="color-input-group"><label>Blue</label>&nbsp;<input type="number" id="colorBlue" min="0" max="255" value="234"></div>
                <div class="color-input-group"><label>Hex</label>&nbsp;<input type="text" id="colorHex" value="#667EEA" maxlength="7"></div>
            </div>
            <div style="margin-bottom: 16px;"><label style="display: flex; align-items: center; gap: 8px; cursor: pointer; color: var(--text-secondary); font-size: 14px;"><input type="checkbox" id="enableBubbles" checked="true" style="width: 16px; height: 16px;">&nbsp;Enable Animated Bubbles </label></div>
            <div class="color-picker-actions"><button class="btn-cancel" onclick="closeCustomThemePicker()">Cancel</button> <button class="btn-apply" onclick="applyCustomTheme()">Apply Theme</button></div>
        </div>
    </div>
    <div id="toast" class="fixed top-4 left-1/2 -translate-x-1/2 px-4 py-2 rounded-full shadow-lg transform -translate-y-20 opacity-0 transition-all z-50 glass-card">
        <p class="text-sm font-medium" id="toastMsg">Success</p>
    </div>
    <script>
        // ============================================
        // ENHANCED CHATBOT TRAINING DATA FROM KNOWLEDGE BASE
        // ============================================
        const chatbotTrainingData = [
        // === CONVERSATIONAL ===
        {
        category: "Conversational",
        intent: "greeting",
        keywords: ["hi", "hello", "hey", "good morning", "good afternoon", "good evening", "greetings", "hey bro", "u dey", "what's up"],
        answer: "Hello! 👋 How can I assist you today?",
        personality: "warm"
        },
        {
        category: "Conversational",
        intent: "who_are_you",
        keywords: ["who are you", "what are you", "your name", "are you human", "ai assistant"],
        answer: "I am an AI assistant for City of Knowledge Academy, here to help with school info and general questions. 🎓",
        personality: "friendly"
        },
        {
        category: "Conversational",
        intent: "can_you_help",
        keywords: ["can you help me", "can u help me", "help", "assist", "support", "need help", "i don't get this"],
        answer: "Of course! 😊 Tell me what you need help with, and I'll explain it step by step.",
        personality: "helpful"
        },
        // === CKA WEBSITE INFO ===
        {
        category: "CKA Website",
        intent: "about_cka",
        keywords: ["tell me about the school", "about cka", "city of knowledge academy", "what is cka"],
        answer: "City of Knowledge Academy is an international secondary school focused on academic excellence and leadership development. 🌟",
        personality: "proud"
        },
        {
        category: "CKA Website",
        intent: "location",
        keywords: ["where is it located", "school location", "address", "ijebu-ode", "ogun state"],
        answer: "CKA is located in Ijebu-Ode, Ogun State, Nigeria. 📍",
        personality: "helpful"
        },
        {
        category: "CKA Website",
        intent: "boarding",
        keywords: ["do they have hostel", "boarding", "hostel", "accommodation", "do they have boarding"],
        answer: "Yes, the school offers boarding facilities for students. 🏠",
        personality: "informative"
        },
        {
        category: "CKA Website",
        intent: "application",
        keywords: ["how do i apply", "how can i apply", "application", "admission process", "enroll"],
        answer: "To apply: Fill the application form, take an entrance exam, and attend an interview. ✍️",
        personality: "encouraging"
        },
        {
        category: "CKA Website",
        intent: "scholarship",
        keywords: ["is scholarship available", "is there scholarship", "scholarship", "financial aid"],
        answer: "Yes, scholarships are offered based on academic performance. 🎓",
        personality: "positive"
        },
        // === MATH ===
        {
        category: "Math",
        intent: "solve_equation",
        keywords: ["solve", "equation", "2x", "algebra", "math problem"],
        answer: "I can help with math! Please provide the complete equation you'd like me to solve. 🔢",
        personality: "educational"
        },
        // === WAEC MATH ===
        {
        category: "WAEC Math",
        intent: "waec_question",
        keywords: ["waec", "exam question", "math problem", "test question"],
        answer: "I'd be happy to help with WAEC-style questions! Please share the complete problem. 📚",
        personality: "supportive"
        }
        ];
        // ============================================
        // DRAGGABLE THEME BUTTON & OTHER UTILS
        // ============================================
        let isDragging = false;
        let dragStartY = 0;
        let startY = 0;
        let themeContainer = null;
        let themeButton = null;
        const MARGIN_RIGHT = 24;
        
        function initDraggableThemeButton() {
          themeContainer = document.getElementById('themeContainer');
          themeButton = document.getElementById('themeToggleBtn');
          if (!themeContainer || !themeButton) return;
          
          loadButtonPosition();
          
          // For ALL devices: tap to toggle, drag only on desktop with proper handling
          themeButton.addEventListener('click', (e) => {
            if (!isDragging) {
              toggleThemeDropdown();
            }
          });
          
          themeButton.addEventListener('touchend', (e) => {
            if (!isDragging) {
              toggleThemeDropdown();
            }
          });
          
          // Desktop drag handling only
          themeButton.addEventListener('mousedown', (e) => {
            isDragging = false;
            dragStartY = e.clientY;
            startY = themeContainer.offsetTop;
            
            // Close dropdown when starting drag
            document.querySelectorAll('.theme-dropdown').forEach(d => d.classList.remove('active'));
            
            const handleMove = (moveEvent) => {
              const deltaY = moveEvent.clientY - dragStartY;
              if (Math.abs(deltaY) > 5) { // Start dragging after 5px movement
                isDragging = true;
                themeButton.classList.add('dragging');
              }
              
              if (isDragging) {
                let newY = startY + deltaY;
                const minY = 10;
                const maxY = window.innerHeight - themeContainer.offsetHeight - 10;
                newY = Math.max(minY, Math.min(newY, maxY));
                
                themeContainer.style.bottom = 'auto';
                themeContainer.style.top = newY + 'px';
                themeContainer.style.right = MARGIN_RIGHT + 'px';
                themeContainer.style.left = 'auto';
              }
            };
            
            const handleUp = () => {
              if (isDragging) {
                saveButtonPosition();
                setTimeout(() => { isDragging = false; }, 50);
              }
              themeButton.classList.remove('dragging');
              document.removeEventListener('mousemove', handleMove);
              document.removeEventListener('mouseup', handleUp);
            };
            
            document.addEventListener('mousemove', handleMove);
            document.addEventListener('mouseup', handleUp);
          });
        }
        function triggerBounceBack() {
        themeContainer.classList.add('bounce');
        setTimeout(() => {
        themeContainer.classList.remove('bounce');
        themeContainer.style.right = MARGIN_RIGHT + 'px';
        themeContainer.style.left = 'auto';
        }, 400);
        }
        function saveButtonPosition() {
        const rect = themeContainer.getBoundingClientRect();
        const bottom = window.innerHeight - rect.bottom;
        localStorage.setItem('cka-theme-btn-y', bottom.toString());
        }
        function loadButtonPosition() {
        const savedY = localStorage.getItem('cka-theme-btn-y');
        if (savedY) {
        const bottom = parseFloat(savedY);
        if (!isNaN(bottom) && bottom >= 10 && bottom <= window.innerHeight - 100) {
        themeContainer.style.bottom = bottom + 'px';
        themeContainer.style.top = 'auto';
        }
        }
        }
        function resetButtonPosition() {
        themeContainer.style.bottom = '24px';
        themeContainer.style.top = 'auto';
        themeContainer.style.right = '24px';
        themeContainer.style.left = 'auto';
        localStorage.removeItem('cka-theme-btn-y');
        showToast('Button position reset! 🔄', 'success');
        }
        // ============================================
        // PWA & DOWNLOAD FUNCTIONS
        // ============================================
        let deferredPrompt = null;
        let isAppInstalled = window.matchMedia('(display-mode: standalone)').matches ||
                             window.matchMedia('(display-mode: fullscreen)').matches ||
                             (window.navigator.standalone === true);

        window.addEventListener('beforeinstallprompt', (e) => {
          e.preventDefault();
          deferredPrompt = e;
          if (isAppInstalled) return;
          const prompt = document.getElementById('installPrompt');
          if (prompt) prompt.classList.add('show');
        });

        window.addEventListener('appinstalled', () => {
          isAppInstalled = true;
          deferredPrompt = null;
          const prompt = document.getElementById('installPrompt');
          if (prompt) prompt.classList.remove('show');
          closeDownloadModal();
          showToast('CKA Connect installed successfully! 🎉', 'success');
        });

        function installCKAConnectPWA() {
          openDownloadModal();
        }

        function installApp() {
          downloadAsPWA();
        }

        function dismissInstall() {
          const prompt = document.getElementById('installPrompt');
          if (prompt) prompt.classList.remove('show');
        }

        function openDownloadModal() {
          const modal = document.getElementById('downloadModal');
          if (modal) {
            modal.classList.add('active');
            document.body.style.overflow = 'hidden';
            setupPlatformDownloadButtons();
          }
        }

        function closeDownloadModal() {
          const modal = document.getElementById('downloadModal');
          if (modal) {
            modal.classList.remove('active');
            document.body.style.overflow = '';
          }
        }

        function isIOS() {
          return /iPad|iPhone|iPod/.test(navigator.userAgent) && !window.MSStream;
        }

        function isAndroid() {
          return /Android/.test(navigator.userAgent);
        }

        function setupPlatformDownloadButtons() {
          const iosBtn = document.getElementById('iosDownload');
          const androidBtn = document.getElementById('androidDownload');
          if (iosBtn) {
            iosBtn.addEventListener('click', (e) => {
              e.preventDefault();
              if (isIOS()) {
                showToast('Tap the Share icon (⬆) → "Add to Home Screen" to install', 'info', 6000);
              } else {
                showToast('iOS install guide: Open Safari on iPhone/iPad → Share → Add to Home Screen', 'info', 6000);
              }
            }, { once: true });
          }
          if (androidBtn) {
            androidBtn.addEventListener('click', (e) => {
              e.preventDefault();
              if (isAndroid()) {
                if (deferredPrompt) {
                  downloadAsPWA();
                } else {
                  showToast('Tap the 3-dot menu ⋮ in Chrome → "Install app" or "Add to Home screen"', 'info', 6000);
                }
              } else {
                showToast('Android install guide: Open in Chrome → Menu → Install app / Add to Home screen', 'info', 6000);
              }
            }, { once: true });
          }
        }

        function downloadAsPWA() {
          if (deferredPrompt) {
            deferredPrompt.prompt();
            deferredPrompt.userChoice.then((choiceResult) => {
              if (choiceResult.outcome === 'accepted') {
                showToast('CKA Connect installed as desktop app! 🎉', 'success');
              } else {
                showToast('Install cancelled. You can install later via browser menu.', 'info');
              }
              deferredPrompt = null;
              dismissInstall();
              closeDownloadModal();
            }).catch((err) => {
              console.error('Install prompt error:', err);
              showToast('Could not show install prompt. Use your browser menu to install.', 'info');
            });
          } else {
            if (isAppInstalled) {
              showToast('CKA Connect is already installed as an app! 🚀', 'success');
              closeDownloadModal();
              return;
            }
            const ua = navigator.userAgent.toLowerCase();
            const isChromeDesktop = /chrome/.test(ua) && /win|mac os x|linux/.test(ua) && !/mobile/.test(ua);
            const isEdgeDesktop = /edg/.test(ua) && /win|mac os x|linux/.test(ua);
            if (isChromeDesktop) {
              showToast('Look for the Install icon (🖥️📥) in Chrome address bar → click it to install', 'info', 7000);
            } else if (isEdgeDesktop) {
              showToast('Click the Install app icon (📥) in Edge address bar to install', 'info', 7000);
            } else if (isIOS()) {
              showToast('Tap Share (⬆) in Safari → "Add to Home Screen"', 'info', 7000);
            } else if (isAndroid()) {
              showToast('Tap Chrome menu ⋮ → "Install app" or "Add to Home screen"', 'info', 7000);
            } else {
              showToast('Install prompt not available. Use your browser menu or install icon to add CKA Connect as a desktop app.', 'info');
            }
          }
        }
        // ============================================
        // ADMIN FUNCTIONS
        // ============================================
        // Admin login UI removed to prevent phishing credential harvesting warnings.
        // Admin access should be handled in a separate secure workflow if needed.
        
        // ============================================
        // AI CHATBOT FUNCTIONS
        // ============================================
        
        function startCallTimer() {
            if (callTimerInterval) clearInterval(callTimerInterval);
            callStartTime = Date.now();
            const timerEl = document.getElementById('callStatus');
            if (!timerEl) return;
            
            callTimerInterval = setInterval(() => {
                const seconds = Math.floor((Date.now() - callStartTime) / 1000);
                const h = Math.floor(seconds / 3600);
                const m = Math.floor((seconds % 3600) / 60);
                const s = seconds % 60;
                
                let timeStr = "";
                if (h > 0) timeStr += `${h}:`;
                timeStr += `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
                timerEl.textContent = timeStr;
            }, 1000);
        }
        
        function stopCallTimer() {
            if (callTimerInterval) {
                clearInterval(callTimerInterval);
                callTimerInterval = null;
            }
            callStartTime = null;
        }
        
        const personalityResponses = {
        warm: ["Hello! ", "Hi there! ", "Hey! "],
        friendly: ["Sure! ", "Of course! ", "Absolutely! "],
        helpful: ["Let me help with that. ", "I can assist with that. ", "Happy to help! "],
        proud: ["We're proud to share that ", "CKA is known for ", "Our school excels in "],
        informative: ["Here's the info: ", "The answer is: ", "According to our records: "],
        encouraging: ["You can do it! ", "Great question! ", "Let's get you started! "],
        positive: ["That's great news! ", "Yes, definitely! ", "Absolutely! "],
        educational: ["Let me explain: ", "Here's how it works: ", "The solution is: "],
        supportive: ["I'm here for you! ", "Don't worry, I've got this! ", "Let's figure this out together! "]
        };
        function getPersonalityPrefix(personality) {
        const options = personalityResponses[personality] || personalityResponses.friendly;
        return options[Math.floor(Math.random() * options.length)];
        }
        function formatAnswer(answer, personality) {
        const prefix = getPersonalityPrefix(personality);
        return prefix + answer;
        }
        function solveMath(query) {
        const textMap = {
        'one': 1, 'two': 2, 'three': 3, 'four': 4, 'five': 5,
        'six': 6, 'seven': 7, 'eight': 8, 'nine': 9, 'ten': 10,
        'plus': '+', 'minus': '-', 'times': '*', 'divided by': '/', 'x': '*'
        };
        let processed = query.toLowerCase();
        Object.keys(textMap).forEach(key => {
        processed = processed.replace(new RegExp(`\\b${key}\\b`, 'g'), textMap[key]);
        });
        const mathMatch = processed.match(/[\d\s\+\-\*\/\(\)\.]+/);
        if (mathMatch && mathMatch[0].trim().length > 2) {
        if (!/[+\-*/()]/.test(mathMatch[0])) return null;
        try {
        const result = new Function(`return ${mathMatch[0]}`)();
        if (typeof result === 'number' && !isNaN(result)) {
        return {
        answer: `🔢 **Math Result:**
        ${mathMatch[0].trim()} = **${result}**
        I'm pretty good at numbers! 😊`,
        personality: "educational"
        };
        }
        } catch (e) {}
        }
        return null;
        }
        async function fetchGeneralKnowledge(query) {
        const cleanQuery = query.toLowerCase()
        .replace(/^(what is|who is|tell me about|how does|what are|explain|who was)\s+/i, '')
        .trim();
        try {
        const searchUrl = `https://en.wikipedia.org/api/rest_v1/page/summary/${encodeURIComponent(cleanQuery.replace(/\s+/g, '_'))}`;
        const response = await fetch(searchUrl);
        if (!response.ok) throw new Error('Not found');
        const data = await response.json();
        if (data.extract) {
        return {
        answer: `🌐 **From my knowledge base:**
        ${data.extract}
        📖 *Source: Wikipedia*`,
        personality: "educational"
        };
        }
        } catch (err) {
        try {
        const ddgUrl = `https://api.duckduckgo.com/?q=${encodeURIComponent(query)}&format=json&no_html=1&skip_disambig=1`;
        const response = await fetch(ddgUrl);
        const data = await response.json();
        if (data.AbstractText) {
        return {
        answer: `🔍 **I found this for you:**
        ${data.AbstractText}
        📖 *Source: ${data.AbstractSource || 'DuckDuckGo'}*`,
        personality: "informative"
        };
        }
        } catch (e) {
        return null;
        }
        }
        return null;
        }
        function checkDynamicInfo(query) {
        const lower = query.toLowerCase();
        const now = new Date();
        if (lower.includes('time') && (lower.includes('what') || lower.includes('tell'))) {
        return {
        answer: `🕒 The current time is **${now.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}**.`,
        personality: "helpful"
        };
        }
        if (lower.includes('date') || lower.includes('today')) {
        return {
        answer: `📅 Today is **${now.toLocaleDateString(undefined, { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' })}**.`,
        personality: "helpful"
        };
        }
        return null;
        }
        async function findBestAnswer(message) {
        const lowerMessage = message.toLowerCase().trim();
        // Tier 1: Enhanced Knowledge Base (CKA & Educational)
        let bestMatch = null;
        let highestScore = 0;
        chatbotTrainingData.forEach(item => {
        let score = 0;
        item.keywords.forEach(keyword => {
        if (lowerMessage.includes(keyword)) {
        // Longer keywords get higher scores
        score += keyword.length * 3;
        // Exact matches get bonus
        if (lowerMessage === keyword) score += 10;
        }
        });
        // Category boost for CKA questions
        if (item.category === "CKA Website" && lowerMessage.includes("cka")) score += 15;
        if (item.category === "Conversational" && lowerMessage.length < 20) score += 5;
        if (score > highestScore) {
        highestScore = score;
        bestMatch = item;
        }
        });
        if (highestScore >= 8 && bestMatch) {
        return formatAnswer(bestMatch.answer, bestMatch.personality);
        }
        // Tier 2: Math & Calculation Engine
        const mathResult = solveMath(message);
        if (mathResult) {
        return formatAnswer(mathResult.answer, mathResult.personality);
        }
        // Tier 3: Dynamic Info (Time/Date)
        const dynamicResult = checkDynamicInfo(message);
        if (dynamicResult) {
        return formatAnswer(dynamicResult.answer, dynamicResult.personality);
        }
        // Tier 4: General Knowledge Web Search
        const searchResult = await fetchGeneralKnowledge(message);
        if (searchResult) {
        return formatAnswer(searchResult.answer, searchResult.personality);
        }
        // Tier 5: Conversational & Support Fallbacks
        const fallbacks = [
        {
        answer: `🤔 I'm not exactly sure about that! But I'd love to help you find out.
        • For school info: info@ckaintl.com
        • For admissions: admissions@ckaintl.com
        • Website: www.ckaintl.com
        Is there anything else I can help with? 😊`,
        personality: "helpful"
        },
        {
        answer: `💡 That's a great question! While I don't have the exact answer in my database right now, I'm always learning.
        Maybe try rephrasing? Or check with the school office for official info! 🌟`,
        personality: "encouraging"
        }
        ];
        const fallback = fallbacks[Math.floor(Math.random() * fallbacks.length)];
        return formatAnswer(fallback.answer, fallback.personality);
        }
        
        function assistantEscapeText(text) {
        if (typeof text !== 'string') return '';
        return text.replace(/[&<>"']/g, (c) => ({ '&': '&', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
        }
        
        function assistantGetHelp() {
        return `Here are things I can do inside CKA Connect:
        
        1) Academic & Study Support
        - "help me with my assignment"
        - "research [topic] for me"
        - "create a study plan for physics"
        - "summarize photosynthesis"
        - "how do I revise for exams"
        
        2) Navigation & App Guidance
        - "open tuckshop", "open feedback", "open dashboard"
        - "open messages", "open community", "open games"
        - "show me how to use the app"
        
        3) Automation
        - "send feedback: [your message]"
        - "send complaint: [your message]"
        - "send suggestion: [your message]"
        - "order 2 cake and 1 active drink"
        - "suggest something in tuckshop under 800"
        
        4) General school help
        - Ask about CKA, admissions, scholarships, school rules
        - Ask math questions or exam-style problems
        - Ask for study tips, research steps, and assignment guidance
        
        Type "help" any time to see this again.`;
        }
        
        function assistantAppGuide(message) {
        const lower = message.toLowerCase();
        if (lower.includes('how do i use') || lower.includes('how to use') || lower.includes('navigate app') || lower.includes('show me how') || lower.includes('help me use')) {
        return `Here is how to use CKA Connect:
        
        • Use the sidebar or say "open dashboard" to return home.
        • Say "open tuckshop" to browse and order items.
        • Say "open messages" to chat with other students.
        • Say "open community" to join school discussions.
        • Say "send feedback: [your message]" to submit feedback instantly.
        • Ask study questions like "help me with my assignment" or "research [topic]".
        
        If you want, just tell me what you want to do next and I will take you there.`;
        }
        if (lower.includes('where is tuckshop') || lower.includes('find tuckshop') || lower.includes('go to tuckshop')) {
        return `To access the tuckshop, say or type: "open tuckshop". Then browse items and order directly using the assistant or the shop interface.`;
        }
        if (lower.includes('how to order') || lower.includes('order from tuckshop') || lower.includes('buy from tuckshop')) {
        return `To order from the tuckshop, say something like:
        • "order 2 cake and 1 active drink"
        • "suggest something in tuckshop under 800"
        
        I can also place the order for you if you tell me what you want.`;
        }
        if (lower.includes('how to chat') || lower.includes('send message') || lower.includes('open messages') || lower.includes('group chat')) {
        return `You can start a chat by opening Messages or Group Chat from the app. Use the chat screen to send messages, or ask me to open Messages for you.`;
        }
        if (lower.includes('how to submit feedback') || lower.includes('send feedback') || lower.includes('feedback')) {
        return `To submit feedback, type:
        "send feedback: [your message]"
        You can also say "send complaint:" or "send suggestion:" and I will submit it for you.`;
        }
        return null;
        }
        
        function assistantExtractTopic(message) {
        const lower = message.toLowerCase();
        const match = lower.match(/(?:about|on|for|project on|research on|study on)\s+(.+)/i);
        if (match && match[1]) {
        return match[1].trim();
        }
        return null;
        }
        
        function assistantAcademicSupport(message) {
        const lower = message.toLowerCase();
        const isAcademic = ['assignment', 'homework', 'research', 'study', 'revision', 'exam', 'notes', 'summarize', 'explain', 'define', 'project', 'topic'].some(word => lower.includes(word));
        if (!isAcademic) return null;
        const topic = assistantExtractTopic(message) || 'your topic';
        if (lower.includes('assignment') || lower.includes('homework') || lower.includes('project')) {
        return `Here is how to tackle an assignment step by step:
        1) Read the question carefully and underline the main task.
        2) Break the task into parts: introduction, main ideas, examples, conclusion.
        3) Research facts, definitions, and examples for ${topic}.
        4) Write your answers clearly, one idea at a time.
        5) Review and proofread before submitting.
        
        Send me the full question and I can help you structure the answer or research the best points.`;
        }
        if (lower.includes('research') || lower.includes('find out') || lower.includes('study')) {
        return `Here is a quick research guide for ${topic}:
        1) Define the topic clearly.
        2) Identify keywords and main ideas.
        3) Look for reliable sources such as textbooks, notes, or trusted websites.
        4) Take short notes on the most important facts.
        5) Summarize what you learned in your own words.
        
        Tell me the subject or the exact question and I will help you with the outline and key points.`;
        }
        if (lower.includes('study plan') || lower.includes('revision') || lower.includes('exam')) {
        return `Let's build a study plan for ${topic}:
        • Set a clear goal: what do you need to learn?
        • Break the subject into small parts.
        • Review one part at a time and practice questions.
        • Repeat the hardest parts and summarize them in your own words.
        • Rest and test yourself before exam day.
        
        Tell me the subject and I can create a specific plan for you.`;
        }
        if (lower.includes('summarize') || lower.includes('explain') || lower.includes('define') || lower.startsWith('what is')) {
        const detailTopic = assistantExtractTopic(message) || 'that topic';
        return `Sure! I can explain ${detailTopic} clearly with examples, definitions, and study tips. Please send the exact topic or question you need help understanding.`;
        }
        return `I can help with assignments, research, exam revision, study plans, and school guidance. Just type your question or topic and I'll give you a step-by-step answer.`;
        }
        
        function assistantTryNavigate(message) {
        const lower = message.toLowerCase();
        if (lower.includes('open tuckshop') || lower.includes('go to tuckshop') || lower.includes('show tuckshop')) {
        renderView('tuckshop');
        return 'Opening Tuckshop 🛒';
        }
        if (lower.includes('open feedback') || lower.includes('show feedback') || lower.includes('go to feedback') || lower.includes('open feedback screen') || lower.includes('open feedback page')) {
        renderView('feedback');
        return 'Opening Feedback ✍️';
        }
        if (lower.includes('open dashboard') || lower === 'dashboard' || lower.includes('go to dashboard') || lower.includes('show dashboard')) {
        renderView('dashboard');
        return 'Opening Dashboard 🏠';
        }
        if (lower.includes('open messages') || lower.includes('go to messages') || lower.includes('show messages') || lower.includes('open chat')) {
        renderView('messages');
        return 'Opening Messages 💬';
        }
        if (lower.includes('open community') || lower.includes('show community') || lower.includes('go to community')) {
        renderView('community');
        return 'Opening Community 📣';
        }
        if (lower.includes('open games') || lower.includes('play games') || lower.includes('show games')) {
        renderView('games');
        return 'Opening Games 🎮';
        }
        if (lower.includes('open announcements') || lower.includes('show announcements') || lower.includes('open announce')) {
        renderView('announce');
        return 'Opening Announcements 📢';
        }
        if (lower.includes('open manage') || lower.includes('manage users') || lower.includes('admin panel')) {
        renderView('manage');
        return 'Opening Management Tools 🛠️';
        }
        if (lower.includes('open users') || lower.includes('student directory') || lower.includes('user directory')) {
        renderView('users');
        return 'Opening User Directory 👥';
        }
        if (lower.includes('open verified') || lower.includes('verified feedback')) {
        renderView('verified');
        return 'Opening Verified Feedback ✅';
        }
        return null;
        }
        
        function assistantExtractFeedback(message) {
        const trimmed = message.trim();
        const lower = trimmed.toLowerCase();
        let type = null;
        if (lower.startsWith('send complaint')) type = 'Complaint';
        else if (lower.startsWith('send suggestion')) type = 'Suggestion';
        else if (lower.startsWith('send feedback')) type = 'Feedback';
        else if (lower.startsWith('complaint:')) type = 'Complaint';
        else if (lower.startsWith('suggestion:')) type = 'Suggestion';
        else if (lower.startsWith('feedback:')) type = 'Feedback';
        if (!type) return null;
        let text = trimmed
        .replace(/^send\s+(feedback|complaint|suggestion)\s*:?/i, '')
        .replace(/^(feedback|complaint|suggestion)\s*:/i, '')
        .trim();
        if (!text) return { type, category: 'General', text: '' };
        return { type, category: 'General', text };
        }
        
        async function submitStudentFeedbackFromAssistant(payload) {
        if (!currentUser || !currentUser.uid) return { ok: false, message: 'You must be logged in to submit feedback.' };
        if (isRateLimited('feedback')) return { ok: false, message: 'Please wait before submitting again.' };
        const type = payload?.type || 'Feedback';
        const category = payload?.category || 'General';
        const text = payload?.text || '';
        if (!text.trim()) return { ok: false, message: 'Please type your feedback message after “send feedback:”.' };
        try {
        const docRef = await db.collection('feedback').add({
        user: currentUser.codeName || 'Anonymous',
        realName: currentUser.realName || 'Anonymous',
        userName: currentUser.codeName || currentUser.realName || 'Anonymous',
        uid: currentUser.uid,
        type,
        category: sanitizeHTML(category),
        text: sanitizeHTML(text),
        status: 'Open',
        date: firebase.firestore.FieldValue.serverTimestamp(),
        createdAt: firebase.firestore.FieldValue.serverTimestamp(),
        flagged: false
        });
        syncToSupabase('feedback', { 
        id: docRef.id, 
        uid: currentUser.uid, 
        type, 
        category: sanitizeHTML(category), 
        text: sanitizeHTML(text), 
        status: 'Open', 
        created_at: new Date().toISOString() 
        });
        logSecurityEvent('feedback_submission', { category });
        return { ok: true, message: `Done ✅ I submitted your ${type.toLowerCase()}.
        
        Category: ${assistantEscapeText(category)}
        Message: ${assistantEscapeText(text)}` };
        } catch (err) {
        return { ok: false, message: 'Submission failed: ' + (err?.message || 'Unknown error') };
        }
        }
        
        function assistantExtractBudget(message) {
        const lower = message.toLowerCase();
        const match = lower.match(/(?:under|below|budget)\s*₦?\s*(\d{2,6})/);
        if (match) return parseInt(match[1], 10);
        const numMatch = lower.match(/₦\s*(\d{2,6})/);
        if (numMatch && lower.includes('under')) return parseInt(numMatch[1], 10);
        return null;
        }
        
        function assistantPickCategory(message) {
        const lower = message.toLowerCase();
        if (lower.includes('snack') || lower.includes('biscuit')) return 'snacks';
        if (lower.includes('drink')) return 'drinks';
        if (lower.includes('sweet') || lower.includes('candy')) return 'sweets';
        if (lower.includes('stationery') || lower.includes('pen') || lower.includes('pencil')) return 'stationery';
        if (lower.includes('essential') || lower.includes('soap') || lower.includes('tooth')) return 'essentials';
        return null;
        }
        
        function assistantFindTuckshopProduct(nameLike) {
        const q = (nameLike || '').toLowerCase().trim();
        if (!q) return null;
        const exact = TUCKSHOP_PRODUCTS.find(p => p.name.toLowerCase() === q);
        if (exact) return exact;
        const includes = TUCKSHOP_PRODUCTS.find(p => p.name.toLowerCase().includes(q));
        if (includes) return includes;
        const tokens = q.split(/\s+/).filter(Boolean);
        let best = null;
        let bestScore = 0;
        TUCKSHOP_PRODUCTS.forEach(p => {
        const name = p.name.toLowerCase();
        let score = 0;
        tokens.forEach(t => { if (name.includes(t)) score += t.length; });
        if (score > bestScore) { bestScore = score; best = p; }
        });
        return bestScore > 3 ? best : null;
        }
        
        function assistantParseTuckshopOrder(message) {
        let cleaned = message
        .replace(/from\s+tuckshop/ig, '')
        .replace(/\btuckshop\b/ig, '')
        .replace(/^order\s+/i, '')
        .replace(/^buy\s+/i, '')
        .replace(/^get\s+/i, '')
        .trim();
        if (!cleaned) return [];
        cleaned = cleaned.replace(/\s+/g, ' ');
        const parts = cleaned.split(/,| and /i).map(s => s.trim()).filter(Boolean);
        const items = [];
        parts.forEach(part => {
        let quantity = 1;
        let name = part;
        let m = part.match(/^(\d+)\s*x?\s+(.+)$/i);
        if (m) { quantity = parseInt(m[1], 10) || 1; name = m[2].trim(); }
        let m2 = part.match(/^(.+?)\s*x\s*(\d+)$/i);
        if (m2) { name = m2[1].trim(); quantity = parseInt(m2[2], 10) || 1; }
        const product = assistantFindTuckshopProduct(name);
        if (product) items.push({ product, quantity: Math.max(1, Math.min(quantity, 20)) });
        });
        return items;
        }
        
        async function assistantPlaceTuckshopOrder(items) {
        const authUser = firebase.auth().currentUser;
        if (!authUser || !currentUser || currentUser.uid !== authUser.uid) {
        return { ok: false, message: 'Your sign-in session has expired or is out of date. Please refresh and sign in again.' };
        }
        if (!Array.isArray(items) || items.length === 0) return { ok: false, message: 'Tell me what to order. Example: "order 2 cake and 1 active drink".' };
        const total = items.reduce((acc, it) => acc + (it.product.price * it.quantity), 0);
        const limit = Number.isFinite(getStudentSpendingLimit && getStudentSpendingLimit()) ? getStudentSpendingLimit() : 800;
        if (total > limit) return { ok: false, message: `Your order total is ₦${total.toLocaleString()} which is above the ₦${limit.toLocaleString()} limit. Try reducing items.` };
        const orderData = {
        id: Date.now(),
        total,
        clientName: currentUser.realName || currentUser.codeName,
        status: 'Pending',
        date: new Date().toISOString(),
        items: items.map(it => `${it.product.name} (x${it.quantity})`).join(', '),
        userId: authUser.uid
        };
        try {
        await commitTuckshopOrder(orderData, items.map(it => ({ name: it.product.name, price: it.product.price, quantity: it.quantity })));
        await syncToSupabase('tuckshop_orders', orderData, 'id');
        return { ok: true, message: `Order placed ✅
        
        ${assistantEscapeText(orderData.items)}
        Total: ₦${total.toLocaleString()}` };
        } catch (err) {
        return { ok: false, message: 'Failed to place order: ' + (err?.message || 'Unknown error') };
        }
        }
        
        function assistantSuggestTuckshop(message) {
        const defaultBudget = Number.isFinite(getStudentSpendingLimit && getStudentSpendingLimit()) ? getStudentSpendingLimit() : 800;
        const budget = assistantExtractBudget(message) || defaultBudget;
        const category = assistantPickCategory(message);
        let list = TUCKSHOP_PRODUCTS.filter(p => p.price <= budget);
        if (category) list = list.filter(p => p.category === category);
        if (list.length === 0) return `I couldn’t find any items under ₦${budget.toLocaleString()}. Try a higher budget.`;
        list = list.sort((a, b) => a.price - b.price);
        const picks = [];
        for (let i = 0; i < list.length && picks.length < 6; i += Math.max(1, Math.floor(list.length / 8))) {
        picks.push(list[i]);
        }
        const lines = picks.slice(0, 5).map(p => `- ${p.icon} ${p.name} (₦${p.price.toLocaleString()})`).join('\n');
        return `Here are good options under ₦${budget.toLocaleString()}${category ? ` (${category})` : ''}:
        
        ${lines}
        
        If you want, say: "order ${picks[0].name.toLowerCase()}"`;
        }
        
        async function callNVIDIAAssistant(message, history) {
        try {
        const response = await fetch('/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message, history: history || [] })
        });
        if (!response.ok) {
        const errData = await response.json().catch(() => ({}));
        console.warn('NVIDIA server error:', response.status, errData);
        return null;
        }
        const data = await response.json();
        if (data && data.success && data.message) {
        return data.message;
        }
        return null;
        } catch (err) {
        console.warn('NVIDIA fetch failed (falling back to local):', err);
        return null;
        }
        }
        
        async function runInAppAssistant(message) {
        const trimmed = message.trim();
        if (!trimmed) return '';
        const lower = trimmed.toLowerCase();
        if (lower === 'help' || lower.includes('what can you do') || lower.includes('show commands') || lower.includes('help me')) return assistantGetHelp();
        const nav = assistantTryNavigate(trimmed);
        if (nav) return nav;
        const guide = assistantAppGuide(trimmed);
        if (guide) return guide;
        const fb = assistantExtractFeedback(trimmed);
        if (fb) {
        const res = await submitStudentFeedbackFromAssistant(fb);
        if (res.ok) return res.message;
        return res.message;
        }
        if ((lower.includes('suggest') || lower.includes('recommend')) && lower.includes('tuckshop')) return assistantSuggestTuckshop(trimmed);
        if (lower.startsWith('order ') || lower.startsWith('buy ') || (lower.includes('order') && lower.includes('tuckshop'))) {
        const items = assistantParseTuckshopOrder(trimmed);
        const res = await assistantPlaceTuckshopOrder(items);
        return res.message;
        }
        const nvidiaResponse = await callNVIDIAAssistant(trimmed, aiChatHistory.slice(-10));
        if (nvidiaResponse) return nvidiaResponse;
        const academic = assistantAcademicSupport(trimmed);
        if (academic) return academic;
        return await findBestAnswer(trimmed);
        }
        
        function showTypingIndicator() {
        const chatWindow = document.getElementById('aiChatMessages');
        const typingDiv = document.createElement('div');
        typingDiv.className = 'chat-bubble-other';
        typingDiv.id = 'typingIndicator';
        typingDiv.innerHTML = '<div class="typing-indicator"><span></span><span></span><span></span></div>';
        chatWindow.appendChild(typingDiv);
        chatWindow.scrollTop = chatWindow.scrollHeight;
        }
        function removeTypingIndicator() {
        const typingIndicator = document.getElementById('typingIndicator');
        if (typingIndicator) {
        typingIndicator.remove();
        }
        }
        function addChatMessage(message, isUser = false) {
        const chatWindow = document.getElementById('aiChatMessages');
        const messageDiv = document.createElement('div');
        messageDiv.className = isUser ? 'chat-bubble-user' : 'chat-bubble-other';
        const contentDiv = document.createElement('div');
        contentDiv.className = 'chat-message';
        contentDiv.innerHTML = message.replace(/\n/g, '<br>');
        messageDiv.appendChild(contentDiv);
        chatWindow.appendChild(messageDiv);
        chatWindow.scrollTop = chatWindow.scrollHeight;
        }
        function askQuickQuestion(question) {
        document.getElementById('aiInput').value = question;
        sendAIMessage();
        }
        function openAIModal() {
        const aiModal = document.getElementById('aiModal');
        aiModal.classList.remove('hidden');
        aiModal.style.display = 'flex';
        const container = document.getElementById('aiChatMessages');
        if (container.children.length === 0) {
        addChatMessage(`👋 Hey there! I'm your friendly CKA Connect AI Assistant, powered by NVIDIA AI! 🤖✨
        I'm here to help with school info, admissions, academics, study help, and more!
        Type "help" to see what I can do. What's on your mind? 💬`, false);
        }
        }
        function closeAIModal() {
        const aiModal = document.getElementById('aiModal');
        aiModal.classList.add('hidden');
        }
        // AI Chat History for context
        let aiChatHistory = [];
        
        async function sendAIMessage() {
        const input = document.getElementById('aiInput');
        const message = input?.value.trim();
        if (!message) return;
        
        // Add user message to UI and history
        addChatMessage(message, true);
        aiChatHistory.push({ role: 'user', content: message });
        input.value = '';
        
        // Add a placeholder for the AI response
        const aiMessageId = 'ai-' + Date.now();
        const aiMessagesContainer = document.getElementById('aiChatMessages');
        const aiBubble = document.createElement('div');
        aiBubble.className = 'chat-bubble-other p-3 rounded-xl max-w-[85%] self-start mb-4';
        aiBubble.id = aiMessageId;
        aiBubble.innerHTML = '<div class="typing-dots"><span>.</span><span>.</span><span>.</span></div>';
        aiMessagesContainer.appendChild(aiBubble);
        aiMessagesContainer.scrollTop = aiMessagesContainer.scrollHeight;
        
        try {
        const fullResponse = await runInAppAssistant(message);
        aiBubble.innerHTML = '';
        aiBubble.innerHTML = (fullResponse || '').toString().replace(/\n/g, '<br>');
        aiMessagesContainer.scrollTop = aiMessagesContainer.scrollHeight;
        aiChatHistory.push({ role: 'assistant', content: (fullResponse || '').toString() });
        // Limit history to 10 messages
        if (aiChatHistory.length > 10) aiChatHistory = aiChatHistory.slice(-10);
        
        } catch (err) {
        console.error('AI Chat Error:', err);
        aiBubble.innerHTML = "⚠️ Oops! Something went wrong. Please try again.";
        }
        }
        // ============================================
        // THEME SYSTEM
        // ============================================
        let currentTheme = 'dark';
        let currentGradient = 'purple';
        let customColors = { r: 102, g: 126, b: 234 };
        let bubblesEnabled = true;
        const gradients = {
        purple: { colors: ['#667eea', '#764ba2'], name: 'Purple Dream' },
        pink: { colors: ['#f093fb', '#f5576c'], name: 'Pink Sunset' },
        blue: { colors: ['#4facfe', '#00f2fe'], name: 'Ocean Blue' },
        green: { colors: ['#43e97b', '#38f9d7'], name: 'Mint Fresh' },
        coral: { colors: ['#fa709a', '#fee140'], name: 'Coral Reef' },
        deep: { colors: ['#30cfd0', '#330867'], name: 'Deep Space' }
        };
        document.addEventListener('DOMContentLoaded', () => {
        // Global click listener to close admin user menus when clicking outside
        document.addEventListener('click', (e) => {
        if (!e.target.closest('.admin-user-menu')) {
        document.querySelectorAll('.admin-user-menu-content').forEach(m => m.classList.add('hidden'));
        }
        });
        const savedTheme = localStorage.getItem('cka-theme');
        if (savedTheme) setTheme(savedTheme);
        initColorPicker();
        setTimeout(initDraggableThemeButton, 500);
        if ('serviceWorker' in navigator) {
          (async function initSW() {
            try {
              const existing = await navigator.serviceWorker.getRegistrations();
              for (const reg of existing) {
                const scriptURL = reg.active ? reg.active.scriptURL : reg.installing ? reg.installing.scriptURL : reg.waiting ? reg.waiting.scriptURL : '';
                if (scriptURL.startsWith('data:') || !scriptURL.includes('/sw.js')) {
                  await reg.unregister();
                  console.log('Unregistered stale SW:', scriptURL.substring(0, 80));
                }
              }
              const cacheBust = '?v=' + Date.now();
              const newReg = await navigator.serviceWorker.register('./sw.js' + cacheBust, { updateViaCache: 'none' });
              console.log('Service Worker registered:', newReg.scope);
              newReg.addEventListener('updatefound', () => {
                const newWorker = newReg.installing;
                newWorker.addEventListener('statechange', () => {
                  if (newWorker.state === 'activated') {
                    console.log('SW activated — PWA installable now');
                  }
                });
              });
            } catch (err) {
              console.log('Service Worker setup skipped:', err);
            }
          })();
        }
        
        // Refresh user directory and admin user list every 5 seconds if open
        setInterval(() => {
        const newChatModal = document.getElementById('newChatModal');
        if (newChatModal && !newChatModal.classList.contains('hidden')) {
        loadUsersForChat();
        }
        
        // Refresh admin user directory if visible
        const userTable = document.getElementById('userTableBody');
        if (userTable && currentView === 'users') {
        // Since onSnapshot only triggers on DB changes, we manually trigger 
        // a refresh of the UI to update the "10s ago" calculation
        if (window.lastUserSnapshot) {
        renderAdminUserListFromSnapshot(window.lastUserSnapshot);
        }
        }
        }, 5000);
        });
        function toggleThemeDropdown() {
        if (isDragging) return;
        document.querySelectorAll('.theme-dropdown').forEach(d => d.classList.toggle('active'));
        document.querySelectorAll('.theme-option').forEach(o => {
        o.classList.toggle('active', o.dataset.theme === currentTheme);
        });
        }
        function getLuminance(hex) {
        const rgb = hexToRgb(hex);
        if (!rgb) return 0.5;
        const a = [rgb.r, rgb.g, rgb.b].map(v => {
        v /= 255;
        return v <= 0.03928 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4);
        });
        return a[0] * 0.2126 + a[1] * 0.7152 + a[2] * 0.0722;
        }
        function getContrastColor(bgColor) {
        if (!bgColor) return '#ffffff';
        // Handle rgb() format if passed
        if (bgColor.startsWith('rgb')) {
            const [r, g, b] = bgColor.match(/\d+/g).map(Number);
            const a = [r, g, b].map(v => {
                v /= 255;
                return v <= 0.03928 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4);
            });
            const luminance = a[0] * 0.2126 + a[1] * 0.7152 + a[2] * 0.0722;
            return luminance > 0.5 ? '#1a1a1a' : '#ffffff';
        }
        const luminance = getLuminance(bgColor);
        return luminance > 0.5 ? '#1a1a1a' : '#ffffff';
        }
        function setTheme(theme) {
        currentTheme = theme;
        document.documentElement.setAttribute('data-theme', theme);
        localStorage.setItem('cka-theme', theme);
        document.documentElement.style.removeProperty('--bg-primary');
        document.documentElement.style.removeProperty('--bg-secondary');
        document.documentElement.style.removeProperty('--bg-card');
        document.documentElement.style.removeProperty('--bg-hover');
        document.documentElement.style.removeProperty('--text-primary');
        document.documentElement.style.removeProperty('--text-secondary');
        document.documentElement.style.removeProperty('--text-muted');
        document.documentElement.style.removeProperty('--border');
        document.documentElement.style.removeProperty('--border-hover');
        document.documentElement.style.removeProperty('--accent');
        document.documentElement.style.removeProperty('--accent-hover');
        const gradientBg = document.querySelector('.gradient-bg');
        if (gradientBg) gradientBg.remove();
        const bubbles = document.querySelectorAll('.bubble');
        bubbles.forEach(b => b.remove());
        const colors = {
        light: '#f5f5f5',
        dark: '#0a0a0a',
        custom: '#1e1b4b'
        };
        document.querySelector('meta[name="theme-color"]').setAttribute('content', colors[theme]);
        document.querySelectorAll('.theme-option').forEach(o => {
        o.classList.toggle('active', o.dataset.theme === theme);
        });
        document.querySelectorAll('.theme-dropdown').forEach(d => d.classList.remove('active'));
        const names = { light: 'Light', dark: 'Dark', custom: 'Custom' };
        showToast(`Switched to ${names[theme]} theme`);
        updatePixelDrops(theme);
        }
        function openCustomThemePicker() {
        document.getElementById('colorPickerModal').classList.add('active');
        document.querySelectorAll('.theme-dropdown').forEach(d => d.classList.remove('active'));
        }
        function closeCustomThemePicker() {
        document.getElementById('colorPickerModal').classList.remove('active');
        }
        function applyGradient(gradientName) {
        currentGradient = gradientName;
        const gradient = gradients[gradientName];
        document.querySelectorAll('.gradient-option').forEach(opt => {
        opt.classList.toggle('active', opt.dataset.gradient === gradientName);
        });
        const textColor = getContrastColor(gradient.colors[0]);
        const isLightText = getLuminance(gradient.colors[0]) < 0.5;
        const textSecondary = isLightText ? '#e0e0e0' : '#4a4a4a';
        const textMuted = isLightText ? '#a0a0a0' : '#666666';
        const root = document.documentElement;
        root.style.setProperty('--bg-primary', gradient.colors[0]);
        root.style.setProperty('--bg-secondary', gradient.colors[1]);
        root.style.setProperty('--bg-card', adjustColor(gradient.colors[0], 20));
        root.style.setProperty('--bg-hover', adjustColor(gradient.colors[1], -20));
        root.style.setProperty('--text-primary', textColor);
        root.style.setProperty('--text-secondary', textSecondary);
        root.style.setProperty('--text-muted', textMuted);
        root.style.setProperty('--accent', textColor === '#ffffff' ? '#ffffff' : gradient.colors[0]);
        root.style.setProperty('--accent-hover', isLightText ? '#f0f0f0' : '#e0e0e0');
        addGradientBackground(gradient.colors);
        if (bubblesEnabled) {
        addBubbles(gradient.colors);
        }
        currentTheme = 'custom';
        document.documentElement.setAttribute('data-theme', 'custom');
        localStorage.setItem('cka-theme', 'custom');
        showToast(`Applied ${gradient.name} gradient!`);
        }
        function addGradientBackground(colors) {
        const existing = document.querySelector('.gradient-bg');
        if (existing) existing.remove();
        const gradientDiv = document.createElement('div');
        gradientDiv.className = 'gradient-bg';
        gradientDiv.style.background = `linear-gradient(-45deg, ${colors[0]}, ${colors[1]}, ${adjustColor(colors[0], 30)}, ${adjustColor(colors[1], -30)})`;
        gradientDiv.style.backgroundSize = '400% 400%';
        gradientDiv.style.animation = 'gradientShift 15s ease infinite';
        document.body.appendChild(gradientDiv);
        }
        let bubbleInterval = null;
        function addBubbles(colors) {
        document.querySelectorAll('.bubble').forEach(b => b.remove());
        if (bubbleInterval) clearInterval(bubbleInterval);
        for (let i = 0; i < 15; i++) {
        setTimeout(() => {
        createBubble(colors);
        }, i * 500);
        }
        bubbleInterval = setInterval(() => {
        if (document.querySelector('.gradient-bg')) {
        createBubble(colors);
        }
        }, 3000);
        }
        function createBubble(colors) {
        const bubble = document.createElement('div');
        bubble.className = 'bubble';
        const size = Math.random() * 60 + 20;
        const color = Math.random() > 0.5 ? colors[0] : colors[1];
        bubble.style.width = size + 'px';
        bubble.style.height = size + 'px';
        bubble.style.background = color;
        bubble.style.left = Math.random() * 100 + '%';
        bubble.style.animationDuration = (Math.random() * 10 + 10) + 's';
        bubble.style.opacity = Math.random() * 0.4 + 0.1;
        document.getElementById('animatedBg').appendChild(bubble);
        setTimeout(() => {
        if (bubble.parentNode) bubble.remove();
        }, 20000);
        }
        function initColorPicker() {
        const spectrum = document.getElementById('colorSpectrum');
        let dragging = false;
        spectrum.addEventListener('mousedown', (e) => {
        dragging = true;
        updateColorFromSpectrum(e);
        });
        document.addEventListener('mousemove', (e) => { if (dragging) updateColorFromSpectrum(e); });
        document.addEventListener('mouseup', () => { dragging = false; });
        document.getElementById('colorRed').addEventListener('input', updateColorFromInputs);
        document.getElementById('colorGreen').addEventListener('input', updateColorFromInputs);
        document.getElementById('colorBlue').addEventListener('input', updateColorFromInputs);
        document.getElementById('colorHex').addEventListener('input', updateColorFromHex);
        document.getElementById('enableBubbles').addEventListener('change', (e) => {
        bubblesEnabled = e.target.checked;
        });
        }
        function updateColorFromSpectrum(e) {
        const rect = e.target.getBoundingClientRect();
        const x = Math.max(0, Math.min(e.clientX - rect.left, rect.width));
        const hue = (x / rect.width) * 360;
        const rgb = hslToRgb(hue / 360, 1, 0.5);
        updateColorInputs(rgb[0], rgb[1], rgb[2]);
        }
        function updateColorFromInputs() {
        const r = parseInt(document.getElementById('colorRed').value) || 0;
        const g = parseInt(document.getElementById('colorGreen').value) || 0;
        const b = parseInt(document.getElementById('colorBlue').value) || 0;
        document.getElementById('colorHex').value = rgbToHex(r, g, b);
        document.getElementById('colorPreviewBox').style.background = `rgb(${r},${g},${b})`;
        }
        function updateColorFromHex() {
        let hex = document.getElementById('colorHex').value;
        if (!hex.startsWith('#')) hex = '#' + hex;
        const rgb = hexToRgb(hex);
        if (rgb) {
        document.getElementById('colorRed').value = rgb.r;
        document.getElementById('colorGreen').value = rgb.g;
        document.getElementById('colorBlue').value = rgb.b;
        document.getElementById('colorPreviewBox').style.background = hex;
        }
        }
        function updateColorInputs(r, g, b) {
        document.getElementById('colorRed').value = r;
        document.getElementById('colorGreen').value = g;
        document.getElementById('colorBlue').value = b;
        document.getElementById('colorHex').value = rgbToHex(r, g, b);
        document.getElementById('colorPreviewBox').style.background = `rgb(${r},${g},${b})`;
        }
        function applyCustomTheme() {
        const r = parseInt(document.getElementById('colorRed').value);
        const g = parseInt(document.getElementById('colorGreen').value);
        const b = parseInt(document.getElementById('colorBlue').value);
        customColors = { r, g, b };
        const root = document.documentElement;
        const bgColor = `rgb(${r},${g},${b})`;
        const textColor = getContrastColor(`#${rgbToHex(r, g, b)}`);
        const textSecondary = getLuminance(`#${rgbToHex(r, g, b)}`) > 0.5 ? '#4a4a4a' : '#e0e0e0';
        const textMuted = getLuminance(`#${rgbToHex(r, g, b)}`) > 0.5 ? '#666666' : '#a0a0a0';
        root.style.setProperty('--bg-primary', `rgb(${Math.max(0, r-30)},${Math.max(0, g-30)},${Math.max(0, b-30)})`);
        root.style.setProperty('--bg-secondary', `rgb(${Math.max(0, r-15)},${Math.max(0, g-15)},${Math.max(0, b-15)})`);
        root.style.setProperty('--bg-card', `rgb(${r},${g},${b})`);
        root.style.setProperty('--bg-hover', `rgb(${Math.min(255, r+30)},${Math.min(255, g+30)},${Math.min(255, b+30)})`);
        root.style.setProperty('--text-primary', textColor);
        root.style.setProperty('--text-secondary', textSecondary);
        root.style.setProperty('--text-muted', textMuted);
        root.style.setProperty('--accent', textColor);
        root.style.setProperty('--accent-hover', getLuminance(`#${rgbToHex(r, g, b)}`) > 0.5 ? '#f0f0f0' : '#e0e0e0');
        const color1 = `rgb(${r},${g},${b})`;
        const color2 = `rgb(${Math.min(255, r+40)},${Math.min(255, g+40)},${Math.min(255, b+40)})`;
        addGradientBackground([color1, color2]);
        if (bubblesEnabled) {
        addBubbles([color1, color2]);
        }
        currentTheme = 'custom';
        document.documentElement.setAttribute('data-theme', 'custom');
        localStorage.setItem('cka-theme', 'custom');
        closeCustomThemePicker();
        showToast('Custom theme applied!');
        }
        function adjustColor(hex, amount) {
        const rgb = hexToRgb(hex);
        if (!rgb) return hex;
        const r = Math.max(0, Math.min(255, rgb.r + amount));
        const g = Math.max(0, Math.min(255, rgb.g + amount));
        const b = Math.max(0, Math.min(255, rgb.b + amount));
        return rgbToHex(r, g, b);
        }
        function rgbToHex(r, g, b) {
        return '#' + [r, g, b].map(x => {
        const hex = Math.max(0, Math.min(255, x)).toString(16);
        return hex.length === 1 ? '0' + hex : hex;
        }).join('').toUpperCase();
        }
        function hexToRgb(hex) {
        const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
        return result ? {
        r: parseInt(result[1], 16),
        g: parseInt(result[2], 16),
        b: parseInt(result[3], 16)
        } : null;
        }
        function hslToRgb(h, s, l) {
        let r, g, b;
        if (s === 0) {
        r = g = b = l;
        } else {
        const hue2rgb = (p, q, t) => {
        if (t < 0) t += 1;
        if (t > 1) t -= 1;
        if (t < 1/6) return p + (q - p) * 6 * t;
        if (t < 1/2) return q;
        if (t < 2/3) return p + (q - p) * (2/3 - t) * 6;
        return p;
        };
        const q = l < 0.5 ? l * (1 + s) : l + s - l * s;
        const p = 2 * l - q;
        r = hue2rgb(p, q, h + 1/3);
        g = hue2rgb(p, q, h);
        b = hue2rgb(p, q, h - 1/3);
        }
        return [Math.round(r * 255), Math.round(g * 255), Math.round(b * 255)];
        }
        function updatePixelDrops(theme) {
        window.pixelDrops?.forEach(drop => {
        if (theme === 'light') {
        drop.opacity = Math.random() * 0.3 + 0.1;
        drop.color = '0, 0, 0';
        } else {
        drop.opacity = Math.random() * 0.5 + 0.1;
        drop.color = '255, 255, 255';
        }
        });
        }
        document.addEventListener('click', (e) => {
        if (!e.target.closest('.theme-switcher-container') && !e.target.closest('.floating-actions')) {
        document.querySelectorAll('.theme-dropdown').forEach(d => d.classList.remove('active'));
        }
        });
        // ============================================
        // SECURITY & UTILS
        // ============================================
        function sanitizeHTML(str) {
        if (typeof str !== 'string') return '';
        return str
        .replace(/&/g, "&")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
        }
        
        const rateLimitMap = new Map();
        function isRateLimited(action, limit = 5, windowMs = 60000) {
        const now = Date.now();
        const key = `${currentUser.uid || 'guest'}_${action}`;
        const data = rateLimitMap.get(key) || { count: 0, startTime: now };
        // Hard cooldown if limit exceeded
        if (data.blockedUntil && now < data.blockedUntil) return true;
        if (now - data.startTime > windowMs) {
        data.count = 1;
        data.startTime = now;
        data.blockedUntil = null;
        } else {
        data.count++;
        }
        if (data.count > limit) {
        data.blockedUntil = now + windowMs; // Block for the full window
        logSecurityEvent('rate_limit_exceeded', { action });
        }
        rateLimitMap.set(key, data);
        return data.count > limit;
        }
        
        async function logSecurityEvent(action, details) {
            try {
                var fbUser = (firebase && firebase.auth && firebase.auth().currentUser) ? firebase.auth().currentUser : null;
                var uidVal   = (window.currentUser && window.currentUser.uid)   || (fbUser && fbUser.uid)   || (details && details.uid)   || null;
                var emailVal = (window.currentUser && window.currentUser.email) || (fbUser && fbUser.email) || (details && details.email) || null;
                var roleVal  = (window.currentUser && window.currentUser.role)  || (details && details.role) || null;
                if (!uidVal) {
                    console.warn('[SECURITY-LOG] skip - no uid (action=' + action + ')');
                    return;
                }
                await db.collection('security_logs').add({
                    uid: uidVal,
                    email: emailVal,
                    role: roleVal,
                    action: action,
                    details: details || {},
                    timestamp: firebase.firestore.FieldValue.serverTimestamp(),
                    userAgent: (typeof navigator !== 'undefined' && navigator.userAgent) ? navigator.userAgent : 'unknown'
                });
            } catch (e) {
                console.warn('[SECURITY-LOG] non-fatal logging error:', e);
            }
        }
        
        // ============================================
        // PRESENCE SYSTEM
        // ============================================
        function setupPresence(uid) {
        const userPresenceRef = db.collection('users').doc(uid);
        
        const updateActivity = () => {
          // Update main user status
          userPresenceRef.update({
            online: true,
            lastSeen: firebase.firestore.FieldValue.serverTimestamp()
          }).catch(() => {});

          // Update session doc so calls can find the peer ID
          if (typeof mySessionRef !== 'undefined' && mySessionRef) {
            mySessionRef.set({
              userId: uid,
              currentPeerId: typeof myPeerId !== 'undefined' ? myPeerId : null,
              online: true,
              lastSeen: firebase.firestore.FieldValue.serverTimestamp()
            }, { merge: true }).catch(() => {});
          }
        };
        
        // Set to Active when user opens the app/logs in
        updateActivity();
        
        // Heartbeat every 5 seconds to stay within the 10s "online" window
        const heartbeatInterval = setInterval(updateActivity, 5000);
        
        // Handle visibility changes (tab active/inactive)
        document.addEventListener('visibilitychange', () => {
          const status = document.visibilityState === 'visible';
          if (status) {
            updateActivity();
          } else {
            userPresenceRef.update({
              online: false,
              lastSeen: firebase.firestore.FieldValue.serverTimestamp()
            }).catch(() => {});
          }
        });
        
        // Handle closing the app (onDisconnect)
        window.addEventListener('beforeunload', () => {
          clearInterval(heartbeatInterval);
          userPresenceRef.update({
            online: false,
            lastSeen: firebase.firestore.FieldValue.serverTimestamp()
          }).catch(() => {});
        });
        }
        
        // ============================================
        // PIXEL ANIMATION
        // ============================================
        const canvas = document.getElementById('pixelCanvas');
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        window.addEventListener('resize', () => {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        });
        
        class PixelDrop {
        constructor() { this.reset(); }
        reset() {
        this.x = Math.random() * canvas.width;
        this.y = Math.random() * -canvas.height;
        this.speed = Math.random() * 2 + 1;
        this.size = Math.random() * 2 + 1;
        this.opacity = Math.random() * 0.5 + 0.1;
        this.color = '255, 255, 255';
        }
        update() {
        this.y += this.speed;
        if (this.y > canvas.height) this.reset();
        }
        draw() {
        ctx.fillStyle = `rgba(${this.color}, ${this.opacity})`;
        ctx.fillRect(this.x, this.y, this.size, this.size);
        }
        }
        
        window.pixelDrops = Array.from({ length: 100 }, () => new PixelDrop());
        
        function animate() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        window.pixelDrops.forEach(drop => { drop.update(); drop.draw(); });
        requestAnimationFrame(animate);
        }
        animate();
        
        // ============================================
        // FIREBASE SETUP
        // ============================================
        const firebaseConfig = {
        apiKey: "AIzaSyAIb9BDf4VWrbIM9Lh-LORJAeSSaaIYBkU",
        authDomain: "cka-connect.firebaseapp.com",
        projectId: "cka-connect",
        storageBucket: "cka-connect.firebasestorage.app",
        messagingSenderId: "1095607245129",
        appId: "1:1095607245129:web:cf42cc9b8a929ee631e298"
        };
        
        firebase.initializeApp(firebaseConfig);
        const auth = firebase.auth();
        const db = firebase.firestore();
        const messaging = firebase.messaging();
        
        // ============================================
        // SUPABASE BACKUP SETUP
        // ============================================
        const supabaseUrl = 'https://qgwwnypljfcilrzefwxa.supabase.co';
        const supabaseKey = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InFnd3dueXBsamZjaWxyemVmd3hhIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Nzg3ODg1NzEsImV4cCI6MjA5NDM2NDU3MX0.POpWy3m7LuW2Dne-4Phk7vItC1JpCmKYSlYwvleZAU8';
        let supabaseClient = null;
        if (typeof supabase !== 'undefined') {
            supabaseClient = supabase.createClient(supabaseUrl, supabaseKey);
        }
        
        /**
         * Syncs a document to Supabase as a backup.
         */
        async function syncToSupabase(table, data, idField = 'id') {
            if (!supabaseClient) return;
            try {
                const rawData = { ...data };
                let payload = { id: rawData.id || rawData.uid };
                
                // Strictly map only the fields that exist in your Supabase SQL schema
                if (table === 'users') {
                    payload.real_name = rawData.realName || rawData.real_name;
                    payload.code_name = rawData.codeName || rawData.code_name;
                    payload.email = rawData.email;
                    payload.role = rawData.role;
                    payload.xp = rawData.xp || 0;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'feedback') {
                    payload.uid = rawData.uid;
                    payload.type = rawData.type;
                    payload.category = rawData.category;
                    payload.text = rawData.text;
                    payload.status = rawData.status;
                    payload.created_at = rawData.date || rawData.createdAt || rawData.created_at;
                } else if (table === 'announcements') {
                    payload.title = rawData.title;
                    payload.text = rawData.text;
                    payload.priority = rawData.priority;
                    payload.author = rawData.author;
                    payload.uid = rawData.uid;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'chat') {
                    payload.user = rawData.user;
                    payload.text = rawData.text;
                    payload.uid = rawData.uid;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'password_resets') {
                    payload.code = rawData.code;
                    payload.email = rawData.email;
                    payload.status = rawData.status;
                    payload.reset_link = rawData.resetLink || rawData.reset_link;
                    payload.requested_at = rawData.requestedAt || rawData.requested_at;
                    payload.updated_at = rawData.updatedAt || rawData.updated_at;
                } else if (table === 'tuckshop_orders') {
                    payload.id = rawData.id;
                    payload.user_id = rawData.userId || rawData.user_id;
                    payload.user_email = rawData.userEmail || rawData.user_email;
                    payload.client_name = rawData.clientName || rawData.client_name;
                    payload.items = rawData.items;
                    payload.items_detailed = rawData.itemsDetailed || rawData.items_detailed || [];
                    payload.total = rawData.total;
                    payload.status = rawData.status;
                    payload.date = rawData.date;
                    payload.timestamp = rawData.timestamp || rawData.createdAt;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'tuckshop_products') {
                    payload.id = rawData.id || getTuckshopProductId(rawData.name);
                    payload.name = rawData.name;
                    payload.category = rawData.category;
                    payload.price = rawData.price;
                    payload.icon = rawData.icon;
                    payload.stock_count = rawData.stockCount !== undefined ? rawData.stockCount : rawData.stock_count;
                    payload.updated_at = rawData.updatedAt || rawData.updated_at;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'student_accounts') {
                    payload.id = rawData.id || rawData.uid;
                    payload.uid = rawData.uid;
                    payload.user_name = rawData.userName || rawData.user_name;
                    payload.balance = rawData.balance;
                    payload.updated_at = rawData.updatedAt || rawData.updated_at;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'accounting_ledger_entries') {
                    payload.id = rawData.id;
                    payload.uid = rawData.uid;
                    payload.user_name = rawData.userName || rawData.user_name;
                    payload.entry_type = rawData.entryType || rawData.entry_type;
                    payload.action = rawData.action;
                    payload.amount = rawData.amount;
                    payload.balance_after = rawData.balanceAfter || rawData.balance_after;
                    payload.notes = rawData.notes;
                    payload.order_id = rawData.orderId || rawData.order_id;
                    payload.debit_account = rawData.debitAccount || rawData.debit_account;
                    payload.credit_account = rawData.creditAccount || rawData.credit_account;
                    payload.timestamp = rawData.timestamp || rawData.createdAt;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'chats') {
                    payload.id = rawData.id;
                    payload.type = rawData.type;
                    payload.name = rawData.name;
                    payload.avatar = rawData.avatar;
                    payload.admin_id = rawData.adminId || rawData.admin_id;
                    payload.admin_ids = rawData.adminIds || rawData.admin_ids || [];
                    payload.participants = rawData.participants || [];
                    payload.participant_names = rawData.participantNames || rawData.participant_names || {};
                    payload.participant_avatars = rawData.participantAvatars || rawData.participant_avatars || {};
                    payload.last_message = rawData.lastMessage || rawData.last_message;
                    payload.last_message_timestamp = rawData.lastMessageTimestamp || rawData.last_message_timestamp;
                    payload.updated_at = rawData.updatedAt || rawData.updated_at;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'calls') {
                    payload.id = rawData.id;
                    payload.caller_id = rawData.callerId || rawData.caller_id;
                    payload.receiver_id = rawData.receiverId || rawData.receiver_id;
                    payload.status = rawData.status;
                    payload.type = rawData.type;
                    payload.start_time = rawData.startTime || rawData.start_time;
                    payload.end_time = rawData.endTime || rawData.end_time;
                    payload.duration = rawData.duration;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'special_codes') {
                    payload.id = rawData.id;
                    payload.uid = rawData.uid;
                    payload.user_id = rawData.userId || rawData.user_id;
                    payload.code = rawData.code;
                    payload.updated_at = rawData.updatedAt || rawData.updated_at;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'security_logs') {
                    payload.id = rawData.id;
                    payload.uid = rawData.uid;
                    payload.email = rawData.email;
                    payload.event = rawData.event;
                    payload.details = rawData.details || {};
                    payload.ip_address = rawData.ipAddress || rawData.ip_address;
                    payload.user_agent = rawData.userAgent || rawData.user_agent;
                    payload.timestamp = rawData.timestamp || rawData.createdAt;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'student-chat' || table === 'student_chat') {
                    payload.id = rawData.id;
                    payload.uid = rawData.uid;
                    payload.text = rawData.text;
                    payload.name = rawData.name;
                    payload.reactions = rawData.reactions || {};
                    payload.timestamp = rawData.timestamp || rawData.createdAt;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'community-chat' || table === 'community_chat') {
                    payload.id = rawData.id;
                    payload.uid = rawData.uid;
                    payload.text = rawData.text;
                    payload.name = rawData.name;
                    payload.reactions = rawData.reactions || {};
                    payload.timestamp = rawData.timestamp || rawData.createdAt;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'chat_messages') {
                    payload.id = rawData.id;
                    payload.chat_id = rawData.chat_id || rawData.chatId;
                    payload.uid = rawData.uid;
                    payload.user = rawData.user || rawData.sender || rawData.name;
                    payload.type = rawData.type || 'text';
                    payload.text = rawData.text || rawData.message || '';
                    payload.reactions = rawData.reactions || {};
                    payload.reply_to = rawData.replyTo || rawData.reply_to || null;
                    payload.timestamp = rawData.timestamp || rawData.createdAt;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                } else if (table === 'user_sessions') {
                    payload.id = rawData.id || rawData.uid;
                    payload.uid = rawData.uid;
                    payload.session_id = rawData.sessionId || rawData.session_id;
                    payload.device = rawData.device || rawData.user_agent || '';
                    payload.ip = rawData.ip || '';
                    payload.last_seen = rawData.lastSeen || rawData.last_seen;
                    payload.online = rawData.online === true || rawData.status === 'online';
                    payload.updated_at = rawData.updatedAt || rawData.updated_at;
                    payload.created_at = rawData.createdAt || rawData.created_at;
                }
        
                // Convert Firestore timestamps to ISO strings
                for (let key in payload) {
                    if (payload[key] && typeof payload[key].toDate === 'function') {
                        payload[key] = payload[key].toDate().toISOString();
                    } else if (payload[key] && payload[key].seconds) {
                        payload[key] = new Date(payload[key].seconds * 1000).toISOString();
                    }
                }
        
                const { error } = await supabaseClient
                    .from(table)
                    .upsert(payload, { onConflict: idField });
                    
                if (error) {
                    console.error(`Supabase Sync Error [${table}]:`, error);
                } else {
                    let count = parseInt(localStorage.getItem('supabase_backup_count') || '0');
                    localStorage.setItem('supabase_backup_count', (count + 1).toString());
                    localStorage.setItem('supabase_last_backup_at', Date.now().toString());
                    const counterEl = document.getElementById('supabaseBackupCountDisplay');
                    if (counterEl) counterEl.textContent = (count + 1).toLocaleString();
                }
            } catch (err) {
                console.error(`Supabase Sync Exception [${table}]:`, err);
            }
        }
        
        /**
         * Canonical list of all Firestore → Supabase collection mappings.
         * Used by triggerInitialBackup, startAutoBackupTimer, and triggerTuckshopBackup.
         * `sub: true` also backs up the `messages` sub-collection under that path to chat_messages.
         */
        const SUPABASE_SYNC_COLLECTIONS = [
            { name: 'users',                       sb: 'users' },
            { name: 'feedback',                    sb: 'feedback' },
            { name: 'announcements',               sb: 'announcements' },
            { name: 'chat',                        sb: 'chat' },
            { name: 'student-chat',                sb: 'student_chat' },
            { name: 'community-chat',              sb: 'community_chat' },
            { name: 'password_resets',             sb: 'password_resets' },
            { name: 'special_codes',               sb: 'special_codes' },
            { name: 'security_logs',               sb: 'security_logs' },
            { name: 'calls',                       sb: 'calls' },
            { name: 'user_sessions',               sb: 'user_sessions' },
            { name: 'chats',                       sb: 'chats',                       sub: true },
            { name: 'student_accounts',            sb: 'student_accounts' },
            { name: 'accounting_ledger_entries',   sb: 'accounting_ledger_entries' },
            { name: 'tuckshop_orders',             sb: 'tuckshop_orders' },
            { name: 'tuckshop_products',           sb: 'tuckshop_products' },
            { name: 'system_configs',              sb: 'system_configs' }
        ];

        // ============================================================
        // SYSTEM CONFIGS (Firestore + Supabase backed)
        // Stored in Firestore: system_configs/tuckshop_settings doc
        // Fallback defaults preserved for offline / first-run safety.
        // ============================================================
        const SYSTEM_CONFIG_DEFAULTS = Object.freeze({
            studentSpendingLimit: 800,
            defaultStudentBalance: 20000
        });
        const SYSTEM_CONFIG_DOC_ID = 'tuckshop_settings';
        let _systemConfigCache = { ...SYSTEM_CONFIG_DEFAULTS };
        let _systemConfigLoaded = false;
        let _systemConfigLoading = null;
        let _systemConfigSnapshotBound = false;
        const _systemConfigUIHooks = [];
        function registerSystemConfigUIHook(fn) { if (typeof fn === 'function') _systemConfigUIHooks.push(fn); }
        function _fireSystemConfigUIHooks() { _systemConfigUIHooks.forEach(fn => { try { fn(); } catch (e) { console.warn(e); } }); }
        function _systemConfigDocRef() { return db.collection('system_configs').doc(SYSTEM_CONFIG_DOC_ID); }

        function _bindSystemConfigSnapshot() {
            if (_systemConfigSnapshotBound) return;
            _systemConfigSnapshotBound = true;
            try {
                _systemConfigDocRef().onSnapshot(snap => {
                    if (!snap || !snap.exists) return;
                    const data = snap.data() || {};
                    const prevLimit = Number(_systemConfigCache.studentSpendingLimit);
                    const prevBalance = Number(_systemConfigCache.defaultStudentBalance);
                    _systemConfigCache = {
                        ...SYSTEM_CONFIG_DEFAULTS,
                        ...data,
                        studentSpendingLimit: Number.isFinite(Number(data.studentSpendingLimit)) ? Number(data.studentSpendingLimit) : SYSTEM_CONFIG_DEFAULTS.studentSpendingLimit,
                        defaultStudentBalance: Number.isFinite(Number(data.defaultStudentBalance)) ? Number(data.defaultStudentBalance) : SYSTEM_CONFIG_DEFAULTS.defaultStudentBalance
                    };
                    _systemConfigLoaded = true;
                    const newLimit = getStudentSpendingLimit();
                    const newBalance = getDefaultStudentBalance();
                    const changed = prevLimit !== newLimit || prevBalance !== newBalance;
                    if (changed) _fireSystemConfigUIHooks();
                }, err => { console.warn('system_configs snapshot err:', err); });
            } catch (e) { console.warn('bind system_configs snapshot failed:', e); }
        }

        function getStudentSpendingLimit() {
            const raw = Number(_systemConfigCache && _systemConfigCache.studentSpendingLimit);
            return Number.isFinite(raw) && raw > 0 ? Math.trunc(raw) : SYSTEM_CONFIG_DEFAULTS.studentSpendingLimit;
        }
        function getDefaultStudentBalance() {
            const raw = Number(_systemConfigCache && _systemConfigCache.defaultStudentBalance);
            return Number.isFinite(raw) && raw >= 0 ? Math.trunc(raw) : SYSTEM_CONFIG_DEFAULTS.defaultStudentBalance;
        }

        async function loadSystemConfigs() {
            _bindSystemConfigSnapshot();
            if (_systemConfigLoaded) return _systemConfigCache;
            if (_systemConfigLoading) return _systemConfigLoading;
            _systemConfigLoading = (async () => {
                try {
                    const docRef = _systemConfigDocRef();
                    const snap = await docRef.get();
                    if (snap.exists) {
                        const data = snap.data() || {};
                        _systemConfigCache = {
                            ...SYSTEM_CONFIG_DEFAULTS,
                            ...data,
                            studentSpendingLimit: Number.isFinite(Number(data.studentSpendingLimit)) ? Number(data.studentSpendingLimit) : SYSTEM_CONFIG_DEFAULTS.studentSpendingLimit,
                            defaultStudentBalance: Number.isFinite(Number(data.defaultStudentBalance)) ? Number(data.defaultStudentBalance) : SYSTEM_CONFIG_DEFAULTS.defaultStudentBalance
                        };
                    } else {
                        _systemConfigCache = { ...SYSTEM_CONFIG_DEFAULTS };
                        try {
                            const nowTs = firebase.firestore.Timestamp.now();
                            await docRef.set({
                                ...SYSTEM_CONFIG_DEFAULTS,
                                id: SYSTEM_CONFIG_DOC_ID,
                                updatedAt: nowTs,
                                createdAt: nowTs
                            }, { merge: true });
                            syncToSupabase('system_configs', {
                                id: SYSTEM_CONFIG_DOC_ID,
                                ...SYSTEM_CONFIG_DEFAULTS,
                                updatedAt: nowTs,
                                createdAt: nowTs
                            }, 'id');
                        } catch (seedErr) { console.warn('seed system_configs failed:', seedErr); }
                    }
                    _systemConfigLoaded = true;
                } catch (e) {
                    console.warn('loadSystemConfigs failed, using defaults:', e);
                    _systemConfigCache = { ...SYSTEM_CONFIG_DEFAULTS };
                    _systemConfigLoaded = true;
                }
                return _systemConfigCache;
            })();
            return _systemConfigLoading;
        }

        async function saveSystemSetting(key, rawValue, opts) {
            opts = opts || {};
            const userEmail = (currentUser && currentUser.email || '').toLowerCase();
            const userRole = (currentUser && currentUser.role || '').toLowerCase();
            const hasAccountsAccess = (currentUser && (
                currentUser.role === 'accounts' ||
                currentUser.role === 'veto-admin' ||
                currentUser.role === 'admin' ||
                currentUser.role === 'pre-admin' ||
                currentUser.email === 'admin@ckaintl.com' ||
                (vetoAdminEmails || []).includes(currentUser.email || '') ||
                (userEmail.endsWith('@ckaintl.com') && userRole !== 'student' && userRole !== 'parent')
            ));
            const hasTuckshopAdminAccess = hasAccountsAccess;
            if (key === 'studentSpendingLimit' && !hasTuckshopAdminAccess) {
                showToast('❌ Permission denied. Only Tuckshop Admins can edit the spending limit.', 'error');
                return false;
            }
            if (key === 'defaultStudentBalance' && !hasAccountsAccess) {
                showToast('❌ Permission denied. Only Accounts can edit the default balance.', 'error');
                return false;
            }
            if (!(key in SYSTEM_CONFIG_DEFAULTS)) {
                showToast(`Unknown setting: ${key}`, 'error');
                return false;
            }
            const num = Number(rawValue);
            if (!Number.isFinite(num) || num < 0) {
                showToast(`Enter a valid ${key === 'studentSpendingLimit' ? 'spending limit' : 'default balance'} (≥ 0)`, 'error');
                return false;
            }
            const finalVal = Math.trunc(num);
            try {
                await loadSystemConfigs();
                const docRef = db.collection('system_configs').doc(SYSTEM_CONFIG_DOC_ID);
                const nowTs = firebase.firestore.Timestamp.now();
                const writeData = {
                    id: SYSTEM_CONFIG_DOC_ID,
                    [key]: finalVal,
                    updatedAt: nowTs
                };
                await docRef.set(writeData, { merge: true });
                syncToSupabase('system_configs', { id: SYSTEM_CONFIG_DOC_ID, ..._systemConfigCache, [key]: finalVal, updatedAt: nowTs }, 'id');
                _systemConfigCache[key] = finalVal;
                return true;
            } catch (e) {
                console.error('saveSystemSetting error:', e);
                const msg = (e && e.message) ? e.message : 'Unknown error';
                if (/permission|denied/i.test(msg)) {
                    showToast(`❌ Permission denied saving ${key}.`, 'error');
                } else {
                    showToast(`Failed to save ${key}: ${msg}`, 'error');
                }
                return false;
            }
        }

        /**
         * Triggers a one-time full backup of all data to Supabase.
         */
        async function triggerInitialBackup() {
            if (currentUser.role !== 'admin' || localStorage.getItem('initial_backup_done') === 'true') return;
            
            console.log("🚀 Starting one-time Initial Supabase Backup...");
            const collections = SUPABASE_SYNC_COLLECTIONS;
        
            for (const coll of collections) {
                try {
                    const snapshot = await db.collection(coll.name).get();
                    for (const doc of snapshot.docs) {
                        await syncToSupabase(coll.sb, { id: doc.id, ...doc.data() }, 'id');
                    }
                    if (coll.sub) {
                        for (const doc of snapshot.docs) {
                            try {
                                const msgsSnapshot = await db.collection(coll.name).doc(doc.id).collection('messages').get();
                                for (const msgDoc of msgsSnapshot.docs) {
                                    await syncToSupabase('chat_messages', { id: msgDoc.id, chat_id: doc.id, ...msgDoc.data() }, 'id');
                                }
                            } catch (err2) {
                                console.error(`Failed to backup messages for chat ${doc.id}:`, err2);
                            }
                        }
                    }
                } catch (e) {
                    console.error(`Initial backup failed for ${coll.name}:`, e);
                }
            }
            localStorage.setItem('initial_backup_done', 'true');
            console.log("✅ Initial Supabase Backup Complete!");
        }
        
        /**
         * Automatically triggers a full backup of all critical collections every 10 minutes.
         */
        function startAutoBackupTimer() {
            if (currentUser.role !== 'admin') return;
            
            // Run every 10 minutes (600,000 ms)
            setInterval(async () => {
                console.log("🕒 Starting scheduled 10-minute Supabase backup...");
                const collections = SUPABASE_SYNC_COLLECTIONS;
        
                for (const coll of collections) {
                    try {
                        const snapshot = await db.collection(coll.name).limit(50).get(); // Limit to recent to avoid heavy load
                        for (const doc of snapshot.docs) {
                            const data = doc.data();
                            const payload = { id: doc.id, ...data };
                            if (coll.name === 'users') {
                                payload.real_name = data.realName;
                                payload.code_name = data.codeName;
                            } else if (coll.name === 'password_resets') {
                                payload.reset_link = data.resetLink;
                                payload.requested_at = data.requestedAt ? data.requestedAt.toDate().toISOString() : null;
                            }
                            await syncToSupabase(coll.sb, payload, 'id');
                        }
                        if (coll.sub) {
                            for (const doc of snapshot.docs) {
                                try {
                                    const msgsSnapshot = await db.collection(coll.name).doc(doc.id).collection('messages').limit(50).get();
                                    for (const msgDoc of msgsSnapshot.docs) {
                                        await syncToSupabase('chat_messages', { id: msgDoc.id, chat_id: doc.id, ...msgDoc.data() }, 'id');
                                    }
                                } catch (subErr) {
                                    console.warn(`Auto-backup subcollections failed for ${coll.name}/${doc.id}:`, subErr);
                                }
                            }
                        }
                    } catch (e) {
                        console.error(`Auto-backup failed for ${coll.name}:`, e);
                    }
                }
            }, 600000);
        }
        
        let currentUser = { uid: '', email: '', role: 'student', realName: '', codeName: '', xp: 0 };
        let isLoginMode = true, isSigningUp = false, isAppLaunched = false;
        let currentView = 'dashboard';
        const adminEmails = ['admin@ckaintl.com']; // Add your admin emails here!
        const vetoAdminEmails = ['veto@ckaintl.com']; // Add your veto admin emails here!
        // Firestore rules (firestore.rules / isElevatedByToken()) uses a matching whitelist.
        // Any elevated user (Accounts, Admin, Veto, Pre-admin) whose email is NOT on the
        // @ckaintl.com domain should be added here AND in firestore.rules L25-L33 to
        // ensure writes (top-ups, credits, ledger entries) never fail permission checks.
        const elevatedTokenEmails = [
            'admin@ckaintl.com',
            'veto@ckaintl.com'
            // ↓↓↓ Add non-domain elevated emails below (Accounts, etc.) ↓↓↓
            // e.g. , 'finance.officer@example.org'
        ];
        const isElevatedByToken = (userEmail) => {
            const e = (userEmail || '').toLowerCase();
            if (!e) return false;
            return e.endsWith('@ckaintl.com')
                || elevatedTokenEmails.some(white => white.toLowerCase() === e);
        };

        // Role helper functions
        function isStudent() {
            return currentUser.role === 'student';
        }
        function isParent() {
            return currentUser.role === 'parent';
        }
        function isPreAdmin() {
            return currentUser.role === 'pre-admin';
        }
        function isAdmin() {
            return currentUser.role === 'admin';
        }
        function isAccounts() {
            return currentUser.role === 'accounts';
        }
        function isVetoAdmin() {
            return currentUser.role === 'veto-admin';
        }
        function isAccountsOrHigher() {
            const r = (currentUser.role || '').toLowerCase();
            return r === 'accounts' || r === 'admin' || r === 'veto-admin' || r === 'pre-admin'
                || r === 'veto'
                || (currentUser.email && isElevatedByToken(currentUser.email))
                || (currentUser.email && currentUser.email.toLowerCase() === 'admin@ckaintl.com');
        }
        let feedbackListener = null, chatListener = null, messageListener = null, chartInstance = null, announcementListener = null;
        let globalFeedbackListener = null;
        let globalChatListener = null;
        let globalStudentLeaderboardListener = null;
        
        // ============================================
        // ROBUST VOICE/VIDEO CALLING SYSTEM v2.0
        // ============================================
        // - TURN relay for mobile/corporate networks
        // - Unique PeerJS IDs per session (multi-tab support)
        // - Single signaling source (Firebase)
        // - Proper state machine
        
        // --- CONFIGURATION ---
        const TURN_SERVERS = [
            // Primary: Xirsys (ExpressTURN)
            {
                urls: 'turn:free.expressturn.com:3478',
                username: '000000002096475653',
                credential: 'z9vBIx/U9tkGecS++WVG2y33sQ8='
            },
            // Fallback: Xirsys TCP (for UDP-blocked networks)
            {
                urls: 'turn:free.expressturn.com:3478?transport=tcp',
                username: '000000002096475653',
                credential: 'z9vBIx/U9tkGecS++WVG2y33sQ8='
            },
            // Backup STUN servers
            { urls: 'stun:stun.l.google.com:19302' },
            { urls: 'stun:stun1.l.google.com:19302' },
            { urls: 'stun:stun2.l.google.com:19302' }
        ];
        
        const SIGNALING_SERVER_PORT = 3000;
        const CALL_TIMEOUT_MS = 30000;      // 30s ringing timeout
        const CONNECT_TIMEOUT_MS = 15000;   // 15s connection timeout
        const ICE_GATHERING_TIMEOUT = 8000; // 8s max for ICE gathering
        
        // --- CALL STATE MACHINE ---
        const CallState = {
            IDLE: 'idle',
            OUTGOING_RINGING: 'outgoing_ringing',   // We called, waiting for answer
            INCOMING_RINGING: 'incoming_ringing',   // They called, showing UI
            CONNECTING: 'connecting',               // Answer clicked, ICE negotiating
            CONNECTED: 'connected',                 // Media flowing
            ENDING: 'ending',                       // Hangup in progress
            ENDED: 'ended'
        };
        
        let callState = CallState.IDLE;
        let callStateHistory = []; // For debugging
        
        function setCallState(newState, reason = '') {
            const transition = { from: callState, to: newState, at: Date.now(), reason };
            callStateHistory.push(transition);
            console.log(`[CALL STATE] ${callState} → ${newState}${reason ? ` (${reason})` : ''}`);
            callState = newState;
            updateCallUI(newState);
        }
        
        // --- PEERJS & SOCKET STATE ---
        let peer = null;
        let socket = null;
        let myPeerId = null;           // Unique per session
        let mySessionRef = null;       // Firebase ref for session tracking
        
        // --- CALL STATE ---
        let currentCall = null;        // PeerJS MediaConnection
        let pendingCall = null;        // Incoming PeerJS call before acceptance
        let localStream = null;
        let remoteStream = null;
        let callTimerInterval = null;
        let callStartTime = null;
        let currentCallDocId = null;   // Firebase document ID
        let callTimeoutTimer = null;
        let connectTimeoutTimer = null;
        let heartbeatInterval = null;  // Session heartbeat timer
        
        // --- INCOMING CALL METADATA ---
        let incomingMeta = null;       // { callerId, callerPeerId, callerName, isVideo, callDocId }
        
        // --- LEGACY COMPATIBILITY ---
        let isIncomingCall = false;    // Legacy flag
        let isAccepting = false;       // Legacy flag
        let isVideoCall = false;       // Legacy flag
        let activeDataConnections = new Map(); // Legacy
        
        function usesLocalSignalingServer() {
            const host = window.location.hostname;
            return host === 'localhost' || host === '127.0.0.1';
        }
        
        function getSignalingServerOrigin() {
            if (!usesLocalSignalingServer()) return window.location.origin;
            const pagePort = window.location.port;
            if (pagePort && pagePort !== String(SIGNALING_SERVER_PORT)) {
                return `${window.location.protocol}//${window.location.hostname}:${SIGNALING_SERVER_PORT}`;
            }
            return window.location.origin;
        }
        
        function buildPeerConfig() {
            const ice = {
                iceServers: [
                    { urls: 'stun:stun.l.google.com:19302' },
                    { urls: 'stun:stun1.l.google.com:19302' },
                    { urls: 'stun:stun2.l.google.com:19302' },
                    { urls: 'stun:stun3.l.google.com:19302' },
                    { urls: 'stun:stun4.l.google.com:19302' },
                    {
                        urls: 'turn:free.expressturn.com:3478',
                        username: '000000002096475653',
                        credential: 'z9vBIx/U9tkGecS++WVG2y33sQ8='
                    },
                    {
                        urls: 'turn:free.expressturn.com:3478?transport=tcp',
                        username: '000000002096475653',
                        credential: 'z9vBIx/U9tkGecS++WVG2y33sQ8='
                    }
                ],
                iceCandidatePoolSize: 10,
                iceTransportPolicy: 'all'
            };

            if (usesLocalSignalingServer()) {
                try {
                    const origin = new URL(getSignalingServerOrigin());
                    return {
                        debug: 1,
                        config: ice,
                        host: origin.hostname,
                        port: origin.port ? Number(origin.port) : (origin.protocol === 'https:' ? 443 : 80),
                        path: '/peerjs',
                        secure: origin.protocol === 'https:'
                    };
                } catch (e) {
                    console.warn('[PEER] Local signaling config fallback:', e);
                }
            }

            // Public PeerJS Cloud Server for reliable WebRTC audio/video calls
            return {
                debug: 1,
                config: ice,
                host: '0.peerjs.com',
                port: 443,
                path: '/',
                secure: true
            };
        }
        
        function registerSocketUser() {
            if (socket?.connected && currentUser?.uid) {
                socket.emit('register', currentUser.uid);
                if (currentChatId) {
                    socket.emit('join-chat', currentChatId);
                }
            }
        }
        
        function waitForPeerOpen(timeoutMs = 12000) {
            return new Promise((resolve) => {
                if (peer?.open) return resolve(true);
                if (!peer) return resolve(false);
                const onOpen = () => {
                    peer.off('open', onOpen);
                    resolve(true);
                };
                peer.on('open', onOpen);
                setTimeout(() => {
                    peer.off('open', onOpen);
                    resolve(!!peer?.open);
                }, timeoutMs);
            });
        }
        
        function waitForIncomingPeerCall(timeoutMs = 10000) {
            return new Promise((resolve) => {
                if (pendingCall) return resolve(pendingCall);
                if (currentCall) return resolve(currentCall);
                const start = Date.now();
                const timer = setInterval(() => {
                    if (pendingCall) {
                        clearInterval(timer);
                        resolve(pendingCall);
                    } else if (currentCall) {
                        clearInterval(timer);
                        resolve(currentCall);
                    } else if (Date.now() - start > timeoutMs) {
                        clearInterval(timer);
                        resolve(null);
                    }
                }, 150);
            });
        }
        
        function isOutgoingRinging() {
            const status = document.getElementById('callStatus')?.textContent || '';
            return ['Calling...', 'Ringing...', 'Starting Video Call...', 'Connecting...'].includes(status);
        }
        
        function initSocketIO() {
            if (typeof io === 'undefined') {
                console.warn('[SOCKET] Socket.io not loaded');
                return null;
            }
        
            const signalingOrigin = getSignalingServerOrigin();
            
            const s = io(signalingOrigin, {
                path: '/socket.io',
                transports: ['websocket', 'polling'],
                reconnection: true,
                reconnectionAttempts: 5,
                reconnectionDelay: 1000
            });
        
            s.on('connect', () => {
                console.log('[SOCKET] Connected:', s.id);
                if (currentUser?.uid) {
                    s.emit('register', currentUser.uid);
                }
                if (currentChatId) {
                    s.emit('join-chat', currentChatId);
                }
            });
        
            s.on('disconnect', (reason) => {
                console.warn('[SOCKET] Disconnected:', reason);
            });
        
            s.on('reconnect', () => {
                console.log('[SOCKET] Reconnected');
                if (currentUser?.uid) s.emit('register', currentUser.uid);
                if (currentChatId) s.emit('join-chat', currentChatId);
            });
        
            // --- WAKE-UP NOTIFICATIONS ONLY ---
            // Socket.io is ONLY for fast wake-up, never for call state
            s.on('incoming-call', (data) => {
                console.log('[SOCKET] Wake-up: incoming call from', data.from);
                // Firebase listener will handle actual UI - this just wakes us up faster
                s.emit('call-ringing', { callerId: data.from });
            });
        
            s.on('call-accepted', (data) => {
                console.log('[SOCKET] Call accepted by:', data.from);
                // Only update UI if we're the caller and still ringing
                if (callState === CallState.OUTGOING_RINGING) {
                    updateCallStatus('Connecting...');
                }
            });
        
            s.on('end-call', (data) => {
                console.log('[SOCKET] End call from:', data.from);
                if (callState !== CallState.IDLE && callState !== CallState.ENDED) {
                    endCall('remote-ended');
                }
            });
        
            // Chat typing indicators (non-call features)
            s.on('typing', (data) => {
                const statusEl = document.getElementById('p2pTypingStatus');
                if (statusEl && currentChatId === data.chatId) {
                    statusEl.textContent = data.isTyping 
                        ? `${data.userName || 'Someone'} is typing...` 
                        : '';
                }
            });
        
            // Chat messages
            s.on('chat-message', (data) => {
                if (data?.chatId === currentChatId && messageListener) {
                    console.log('[CHAT] Socket chat-message received for current chat:', data.chatId);
                    loadChatMessages(currentChatId);
                }
            });
        
            return s;
        }
        
        async function initPeer() {
            // Clean up existing
            if (peer && !peer.destroyed) {
                peer.destroy();
            }
            peer = null;
        
            // --- CRITICAL FIX: Unique PeerJS ID per session ---
            // Format: uid_timestamp_random
            myPeerId = `${currentUser.uid}_${Date.now()}_${Math.random().toString(36).substr(2, 6)}`;
            console.log('[PEER] Session ID:', myPeerId);
        
            // Register session in Firebase using a unique session document per device/tab
            try {
                const sessionId = `${currentUser.uid}_${Date.now()}_${Math.random().toString(36).substr(2, 6)}`;
                mySessionRef = db.collection('user_sessions').doc(sessionId);
                await mySessionRef.set({
                    userId: currentUser.uid,
                    currentPeerId: myPeerId,
                    online: true,
                    lastSeen: firebase.firestore.FieldValue.serverTimestamp(),
                    platform: navigator.platform,
                    userAgent: navigator.userAgent.substring(0, 100)
                });
        
                // Set up heartbeat
                startSessionHeartbeat();
                
                // Cleanup on page unload
                window.addEventListener('beforeunload', cleanupSession);
                window.addEventListener('pagehide', cleanupSession);
                
            } catch (err) {
                console.error('[PEER] Failed to register session:', err);
            }
        
            // Initialize Socket.io
            if (!socket) {
                socket = initSocketIO();
            }
        
            // Initialize PeerJS
            const config = buildPeerConfig();
            console.log('[PEER] Config:', JSON.stringify(config, null, 2));
        
            peer = new Peer(myPeerId, config);
        
            peer.on('open', async (id) => {
                console.log('[PEER] Connected with ID:', id);
                
                // Save current active peer ID directly to the user's profile document
                if (currentUser?.uid) {
                    db.collection('users').doc(currentUser.uid).update({
                        currentPeerId: id,
                        online: true,
                        lastSeen: firebase.firestore.FieldValue.serverTimestamp()
                    }).catch(err => console.warn('[PEER] Failed to save currentPeerId to user doc:', err));
                }

                if (socket?.connected) {
                    socket.emit('register', currentUser.uid);
                }
                setupFirebaseCallListener();
            });
        
            peer.on('disconnected', () => {
                console.warn('[PEER] Disconnected from signaling');
                if (!window.peerDestroyedIntentionally) {
                    setTimeout(() => {
                        if (peer && peer.disconnected && !peer.destroyed) {
                            peer.reconnect();
                        }
                    }, 3000);
                }
            });
        
            peer.on('close', () => {
                console.log('[PEER] Connection closed');
                if (!window.peerDestroyedIntentionally) {
                    console.log('[PEER] Will reinitialize in 5s...');
                    setTimeout(initPeer, 5000);
                }
            });
        
            peer.on('error', (err) => {
                handlePeerError(err);
            });
        
            // Handle incoming data connections
            peer.on('connection', (conn) => {
                setupDataConnection(conn);
            });
        
            // Handle incoming media calls
            peer.on('call', (call) => {
                console.log('[PEER] Incoming media call from:', call.peer);
                
                if (callState !== CallState.IDLE) {
                    console.log('[PEER] Busy, rejecting call');
                    // Send busy signal via data connection
                    const busyConn = peer.connect(call.peer);
                    busyConn.on('open', () => {
                        busyConn.send({ type: 'call-busy' });
                        setTimeout(() => busyConn.close(), 1000);
                    });
                    call.close();
                    return;
                }
        
                pendingCall = call;
                
                // The actual UI is triggered by Firebase listener
                // But we need to set up the stream handler early
                call.on('stream', (stream) => {
                    console.log('[PEER] Stream received in incoming call');
                    handleRemoteStream(stream);
                });
        
                call.on('close', () => {
                    console.log('[PEER] Incoming call closed');
                    if (callState === CallState.INCOMING_RINGING) {
                        endCall('missed');
                    }
                });
        
                call.on('error', (err) => {
                    console.error('[PEER] Incoming call error:', err);
                    endCall('error');
                });
            });
        }
        
        function handlePeerError(err) {
            console.error('[PEER] Error:', err.type, err.message);
            
            switch (err.type) {
                case 'peer-unavailable':
                    showToast('User is offline or unreachable', 'error');
                    if (callState === CallState.OUTGOING_RINGING) {
                        endCall('unavailable');
                    }
                    break;
                    
                case 'network':
                    console.error('[PEER] Network error - signaling unreachable');
                    if (!isSigningUp) {
                        showToast('Call server connection lost. Retrying...', 'warning');
                    }
                    if (!window.peerDestroyedIntentionally) {
                        try { if (peer && !peer.destroyed) peer.destroy(); } catch (e) {}
                        peer = null;
                        setTimeout(() => { if (!window.peerDestroyedIntentionally) initPeer(); }, 2500);
                    }
                    break;
                    
                case 'server-error':
                    console.error('[PEER] Server error');
                    if (!isSigningUp) {
                        showToast('Call server error. Check your connection.', 'error');
                    }
                    if (!window.peerDestroyedIntentionally) {
                        try { if (peer && !peer.destroyed) peer.destroy(); } catch (e) {}
                        peer = null;
                        setTimeout(() => { if (!window.peerDestroyedIntentionally) initPeer(); }, 5000);
                    }
                    break;
                    
                case 'unavailable-id':
                    // This should NOT happen with unique IDs, but handle it
                    console.error('[PEER] ID taken - generating new one');
                    showToast('Session conflict. Refreshing...', 'warning');
                    setTimeout(initPeer, 2000);
                    break;
                    
                case 'browser-incompatible':
                    showToast('Calls not supported on this browser', 'error');
                    break;
                    
                default:
                    console.warn('[PEER] Unhandled error:', err.type);
            }
        }
        
        // ============================================
        // SESSION MANAGEMENT
        // ============================================
        
        function startSessionHeartbeat() {
            if (heartbeatInterval) clearInterval(heartbeatInterval);
            
            heartbeatInterval = setInterval(async () => {
                if (!mySessionRef || !currentUser?.uid) return;
                
                try {
                    await mySessionRef.update({
                        lastSeen: firebase.firestore.FieldValue.serverTimestamp(),
                        online: true
                    });
                } catch (err) {
                    console.warn('[SESSION] Heartbeat failed:', err.message);
                }
            }, 5000); // Every 5 seconds
        }
        
        function cleanupSession() {
            if (heartbeatInterval) clearInterval(heartbeatInterval);
            
            if (mySessionRef) {
                mySessionRef.update({
                    online: false,
                    lastSeen: firebase.firestore.FieldValue.serverTimestamp()
                }).catch(() => {});
            }
            
            window.peerDestroyedIntentionally = true;
            if (peer && !peer.destroyed) {
                peer.destroy();
            }
        }
        
        // ============================================
        // FIREBASE CALL LISTENER (Single Source of Truth)
        // ============================================
        
        let firebaseCallListener = null;
        
        function setupFirebaseCallListener() {
            if (firebaseCallListener) {
                firebaseCallListener();
                firebaseCallListener = null;
            }
        
            console.log('[FIREBASE] Setting up call listener for:', currentUser.uid);
        
            // Query: calls where I'm the receiver and status is 'calling'
            const query = db.collection('calls')
                .where('receiverId', '==', currentUser.uid)
                .where('status', '==', 'calling')
                .orderBy('timestamp', 'desc')
                .limit(1);
        
            firebaseCallListener = query.onSnapshot(
                (snapshot) => {
                    snapshot.docChanges().forEach((change) => {
                        if (change.type === 'added') {
                            handleNewCallDocument(change.doc);
                        } else if (change.type === 'modified' || change.type === 'removed') {
                            const data = change.doc.data();
                            if (['ended', 'missed', 'rejected'].includes(data?.status)) {
                                if (currentCallDocId === change.doc.id) {
                                    endCall(data.status);
                                }
                            }
                        }
                    });
                },
                (err) => {
                    console.error('[FIREBASE] Call listener error:', err);
                    if (err.code === 'failed-precondition') {
                        showToast(
                            'Database index required. Create it in Firebase Console: ' +
                            'Collection: calls, Fields: receiverId(ASC), status(ASC), timestamp(DESC)',
                            'error',
                            10000
                        );
                    }
                }
            );
        }
        
        function handleNewCallDocument(doc) {
            const data = doc.data();
            const now = Date.now();
            const callTime = data.timestamp?.toMillis ? data.timestamp.toMillis() : Date.now();
            
            // Ignore old calls (>30s)
            if ((now - callTime) > CALL_TIMEOUT_MS) {
                console.log('[CALL] Ignoring stale call from', new Date(callTime));
                return;
            }
        
            // Ignore if already in a call
            if (callState !== CallState.IDLE) {
                console.log('[CALL] Already in call, ignoring');
                // Mark as missed in Firebase
                doc.ref.update({ status: 'missed' }).catch(() => {});
                return;
            }
        
            currentCallDocId = doc.id;
            incomingMeta = {
                callerId: data.callerId,
                callerPeerId: data.callerPeerId || data.callerId,
                callerName: data.callerName,
                isVideo: data.type === 'video',
                callDocId: doc.id
            };
        
            console.log('[CALL] New incoming call:', incomingMeta);
            
            setCallState(CallState.INCOMING_RINGING, 'firebase-document');
            showIncomingCallUI(data.callerName, data.type === 'video');
        }
        
        function setupDataConnection(conn) {
            conn.on('open', () => {
                console.log('[DATA] Connection opened with:', conn.peer);
                activeDataConnections.set(conn.peer, conn);
                
                conn.on('data', (data) => {
                    handleP2PData(conn.peer, data);
                });
            });
        
            conn.on('close', () => {
                console.log('[DATA] Connection closed with:', conn.peer);
                activeDataConnections.delete(conn.peer);
            });
        
            conn.on('error', (err) => {
                console.error('[DATA] Connection error:', err);
                activeDataConnections.delete(conn.peer);
            });
        }
        
        function handleP2PData(peerId, data) {
            console.log('[P2P] Received data from', peerId, ':', data);
            
            // Handle explicit call termination from other end
            if (data.type === 'end-call') {
                console.log('[P2P] Received explicit end-call');
                endCall('remote-ended');
            }
        
            if (data.type === 'call-busy') {
                showToast('User is currently in another call', 'info');
                endCall('busy');
            }
        }
        
        function sendP2PData(peerId, data) {
            const conn = activeDataConnections.get(peerId);
            if (conn && conn.open) {
                conn.send(data);
            } else {
                const newConn = peer.connect(peerId);
                newConn.on('open', () => {
                    newConn.send(data);
                    setTimeout(() => newConn.close(), 1000);
                });
            }
        }
        
        let typingTimeout = null;
        function sendTypingStatus() {
            if (!currentChatId || !socket) return;
            
            // Send typing status to the room
            socket.emit('typing', {
                chatId: currentChatId,
                isTyping: true,
                userName: currentUser.codeName || currentUser.realName
            });
            
            if (typingTimeout) clearTimeout(typingTimeout);
            typingTimeout = setTimeout(() => {
                socket.emit('typing', {
                    chatId: currentChatId,
                    isTyping: false
                });
            }, 3000);
        }
        
        async function sendP2PData(peerId, data) {
            let conn = activeDataConnections.get(peerId);
            
            if (!conn) {
                conn = peer.connect(peerId);
                setupDataConnection(conn);
                // Wait for connection to open before sending
                await new Promise((resolve) => {
                    conn.on('open', resolve);
                    setTimeout(resolve, 3000); // Timeout fallback
                });
            }
        
            if (conn && conn.open) {
                conn.send(data);
            }
        }
        
        function showIncomingCallUI(callerId, callerName, isVideo) {
            isVideoCall = isVideo;
            if (currentCall || isIncomingCall) return;
        
            incomingCallMeta = { callerId, callerName, isVideo };
            isIncomingCall = true;
            const callerAvatar = (callerName || 'U').charAt(0).toUpperCase();
        
            // UI Update for Incoming Call
            document.getElementById('callOverlay').style.display = 'flex';
            document.getElementById('callName').textContent = callerName || 'Unknown User';
            document.getElementById('callAvatar').textContent = callerAvatar;
            document.getElementById('callStatus').textContent = isVideo ? 'Incoming Video Call...' : 'Incoming Voice Call...';
            
            document.getElementById('acceptCallBtn').style.display = 'flex';
            document.getElementById('declineCallBtn').style.display = 'flex';
            document.getElementById('endCallBtn').style.display = 'none';
            
            const sound = document.getElementById('callSound');
            sound.currentTime = 0;
            sound.play().catch(e => console.warn("Auto-play blocked"));
        
            // If it's a video call, prepare the container
            if (isVideo) {
                document.getElementById('videoContainer').style.display = 'flex';
                document.getElementById('callAvatar').style.display = 'none';
            }
        }
        
        // ============================================
        // OUTGOING CALL INITIATION
        // ============================================
        
        async function initiateVoiceCall(chatId, receiverName, avatar, useVideo = false) {
            // State check
            if (callState !== CallState.IDLE) {
                return showToast('A call is already in progress', 'error');
            }
        
            // Security check
            if (!window.isSecureContext) {
                return showToast('Calls require HTTPS or localhost', 'error');
            }
        
            // Ensure PeerJS is ready
            if (!peer || peer.destroyed || !peer.open) {
                showToast('Initializing call services...', 'info');
                initPeer();
                const ready = await waitForPeerOpen(10000);
                if (!ready) {
                    return showToast('Call services not ready. Please try again.', 'error');
                }
            }
        
            setCallState(CallState.OUTGOING_RINGING, 'user-initiated');
        
            try {
                // Get receiver's UID from participants list
                const chatDoc = await db.collection('chats').doc(chatId).get();
                const participants = chatDoc.data().participants;
                const receiverUid = participants.find(uid => uid !== currentUser.uid);

                console.log('[CALL] Looking up active session/peer for:', receiverUid);

                let targetPeerId = null;

                // 1. First check the primary users collection for an active peer ID
                const userDoc = await db.collection('users').doc(receiverUid).get();
                if (userDoc.exists) {
                    const userData = userDoc.data();
                    if (userData.currentPeerId) {
                        targetPeerId = userData.currentPeerId;
                    }
                }

                // 2. Fallback: Check user_sessions collection if user doc didn't have it
                if (!targetPeerId) {
                    const sessionSnap = await db.collection('user_sessions')
                        .where('userId', '==', receiverUid)
                        .limit(1)
                        .get();

                    if (!sessionSnap.empty) {
                        targetPeerId = sessionSnap.docs[0].data().currentPeerId;
                    }
                }

                if (!targetPeerId) {
                    showToast('User is offline or unreachable.', 'error');
                    setCallState(CallState.IDLE, 'receiver-unavailable');
                    return;
                }
        
                // Request media
                const constraints = {
                    audio: {
                        echoCancellation: true,
                        noiseSuppression: true,
                        autoGainControl: true,
                        sampleRate: 48000
                    },
                    video: useVideo ? {
                        facingMode: 'user',
                        width: { ideal: 1280, max: 1920 },
                        height: { ideal: 720, max: 1080 },
                        frameRate: { ideal: 30 }
                    } : false
                };
        
                console.log('[CALL] Requesting media...');
                localStream = await navigator.mediaDevices.getUserMedia(constraints);
        
                // Show calling UI
                showCallingUI(receiverName, avatar, useVideo);
        
                // Create Firebase call document
                const callDoc = await db.collection('calls').add({
                    callerId: currentUser.uid,
                    callerPeerId: myPeerId,
                    callerName: currentUser.codeName || currentUser.realName,
                    receiverId: receiverUid,
                    receiverPeerId: targetPeerId,
                    chatId: chatId,
                    status: 'calling',
                    type: useVideo ? 'video' : 'voice',
                    timestamp: firebase.firestore.FieldValue.serverTimestamp()
                });
        
                currentCallDocId = callDoc.id;
                try {
                    const snap = await callDoc.get();
                    await syncToSupabase('calls', { id: callDoc.id, ...(snap.exists ? snap.data() : {}) }, 'id');
                } catch (syncErr) { console.warn('[CALLS] createCall syncToSupabase failed:', syncErr); }
        
                // Notify via Socket.io for fast wake-up
                if (socket?.connected) {
                    socket.emit('incoming-call', {
                        to: receiverUid,
                        from: currentUser.uid,
                        callerName: currentUser.codeName || currentUser.realName,
                        type: useVideo ? 'video' : 'voice'
                    });
                }
        
                // Start the PeerJS call
                console.log('[CALL] Calling peer:', targetPeerId);
                currentCall = peer.call(targetPeerId, localStream, {
                    metadata: { 
                        type: useVideo ? 'video' : 'voice',
                        callerName: currentUser.codeName || currentUser.realName
                    }
                });
        
                // Set up call timeout
                callTimeoutTimer = setTimeout(() => {
                    if (callState === CallState.OUTGOING_RINGING) {
                        console.log('[CALL] Timeout - no answer');
                        endCall('timeout');
                    }
                }, CALL_TIMEOUT_MS);
        
                // Handle remote stream
                currentCall.on('stream', (stream) => {
                    console.log('[CALL] Remote stream received');
                    clearTimeout(callTimeoutTimer);
                    handleRemoteStream(stream);
                });
        
                currentCall.on('close', () => {
                    console.log('[CALL] Call closed');
                    endCall('closed');
                });
        
                currentCall.on('error', (err) => {
                    console.error('[CALL] Error:', err);
                    endCall('error');
                });
        
                // Monitor connection state
                if (currentCall.peerConnection) {
                    currentCall.peerConnection.onconnectionstatechange = () => {
                        const state = currentCall.peerConnection.connectionState;
                        console.log('[P2P] Connection state:', state);
                        
                        if (state === 'connected') {
                            clearTimeout(connectTimeoutTimer);
                        } else if (['disconnected', 'failed', 'closed'].includes(state)) {
                            endCall(`peerconnection-${state}`);
                        }
                    };
        
                    // ICE connection state for debugging
                    currentCall.peerConnection.oniceconnectionstatechange = () => {
                        console.log('[ICE] State:', currentCall.peerConnection.iceConnectionState);
                    };
                }
        
            } catch (err) {
                console.error('[CALL] Initiation failed:', err);
                
                let message = 'Call failed: ' + err.message;
                if (err.name === 'NotAllowedError') {
                    message = 'Microphone/Camera access denied. Check browser permissions.';
                } else if (err.name === 'NotFoundError') {
                    message = 'No microphone found on this device.';
                } else if (err.name === 'NotReadableError') {
                    message = 'Microphone/Camera is already in use by another app.';
                }
                
                showToast(message, 'error');
                endCall('init-error');
            }
        }
        
        // ============================================
        // INCOMING CALL HANDLING
        // ============================================
        
        async function acceptCall() {
            if (callState !== CallState.INCOMING_RINGING) {
                console.warn('[CALL] Cannot accept - not ringing');
                return;
            }
        
            setCallState(CallState.CONNECTING, 'user-accepted');
        
            try {
                const isVideo = incomingMeta?.isVideo || false;
                
                const constraints = {
                    audio: {
                        echoCancellation: true,
                        noiseSuppression: true,
                        autoGainControl: true
                    },
                    video: isVideo ? { facingMode: 'user' } : false
                };
        
                console.log('[CALL] Getting user media for answer...');
                localStream = await navigator.mediaDevices.getUserMedia(constraints);
        
                if (isVideo) {
                    const localVideo = document.getElementById('localVideo');
                    if (localVideo) localVideo.srcObject = localStream;
                }
        
                // Use pending call if available, otherwise call back
                if (pendingCall && pendingCall.peer === incomingMeta.callerPeerId) {
                    console.log('[CALL] Answering pending PeerJS call');
                    currentCall = pendingCall;
                    pendingCall = null;
                    currentCall.answer(localStream);
                } else {
                    console.log('[CALL] Calling back to:', incomingMeta.callerPeerId);
                    currentCall = peer.call(incomingMeta.callerPeerId, localStream);
                }
        
                // Set up handlers
                currentCall.on('stream', (stream) => {
                    console.log('[CALL] Remote stream in accepted call');
                    handleRemoteStream(stream);
                });
        
                currentCall.on('close', () => endCall('closed'));
                currentCall.on('error', (err) => {
                    console.error('[CALL] Accepted call error:', err);
                    endCall('error');
                });
        
                // Connection timeout
                connectTimeoutTimer = setTimeout(() => {
                    if (callState === CallState.CONNECTING) {
                        console.log('[CALL] Connection timeout');
                        showToast('Connection failed. Please try again.', 'error');
                        endCall('connect-timeout');
                    }
                }, CONNECT_TIMEOUT_MS);
        
                // Notify caller
                if (socket?.connected) {
                    socket.emit('call-accepted', { 
                        to: incomingMeta.callerId,
                        from: currentUser.uid 
                    });
                }
        
                // Update Firebase
                if (currentCallDocId) {
                    await db.collection('calls').doc(currentCallDocId).update({ 
                        status: 'active' 
                    });
                }
        
                // Update UI
                document.getElementById('acceptCallBtn').style.display = 'none';
                document.getElementById('declineCallBtn').style.display = 'none';
                document.getElementById('endCallBtn').style.display = 'flex';
        
            } catch (err) {
                console.error('[CALL] Accept failed:', err);
                showToast('Failed to answer: ' + err.message, 'error');
                endCall('accept-error');
            }
        }
        
        function declineCall() {
            console.log('[CALL] Call declined');
            
            // Update Firebase
            if (currentCallDocId) {
                db.collection('calls').doc(currentCallDocId).update({ 
                    status: 'rejected' 
                }).catch(() => {});
            }
        
            // Notify caller
            if (socket?.connected && incomingMeta?.callerId) {
                socket.emit('end-call', { to: incomingMeta.callerId });
            }
        
            endCall('declined');
        }
        
        // ============================================
        // CALL END & CLEANUP
        // ============================================
        
        function endCall(reason = 'user-ended') {
            console.log('[CALL] Ending call. Reason:', reason, 'Current state:', callState);
            
            if (callState === CallState.ENDING || callState === CallState.ENDED) {
                return; // Already ending
            }
        
            setCallState(CallState.ENDING, reason);
        
            // Clear timers
            clearTimeout(callTimeoutTimer);
            clearTimeout(connectTimeoutTimer);
            stopCallTimer();
            stopRinging();
        
            // Notify remote
            if (socket?.connected) {
                const targetId = incomingMeta?.callerId || 
                    (currentCall ? getOtherParticipantId() : null);
                if (targetId) {
                    socket.emit('end-call', { to: targetId });
                }
            }
        
            // Send via data channel as backup
            if (currentCall?.peer) {
                const dc = peer.connect(currentCall.peer);
                dc.on('open', () => {
                    dc.send({ type: 'end-call' });
                    setTimeout(() => dc.close(), 500);
                });
            }
        
            // Update Firebase
            if (currentCallDocId) {
                db.collection('calls').doc(currentCallDocId).update({ 
                    status: reason === 'timeout' ? 'missed' : 'ended',
                    endedAt: firebase.firestore.FieldValue.serverTimestamp(),
                    endReason: reason
                }).catch(() => {});
            }
        
            // Stop media
            if (localStream) {
                localStream.getTracks().forEach(track => track.stop());
                localStream = null;
            }
        
            // Close PeerJS call
            if (currentCall) {
                try { currentCall.close(); } catch(e) {}
                currentCall = null;
            }
        
            pendingCall = null;
        
            // Reset UI
            resetCallUI();
        
            setCallState(CallState.ENDED, reason);
            
            // Auto-reset to IDLE after brief delay
            setTimeout(() => {
                if (callState === CallState.ENDED) {
                    setCallState(CallState.IDLE, 'auto-reset');
                }
            }, 1000);
        }
        
        function handleCallEnded() {
            // Legacy compatibility - delegate to new function
            endCall('remote-ended');
        }
        
        // ============================================
        // STREAM HANDLING
        // ============================================
        
        function handleRemoteStream(stream) {
            console.log('[STREAM] Handling remote stream');
            remoteStream = stream;
            
            const videoTracks = stream.getVideoTracks();
            const isVideo = videoTracks.length > 0;
        
            if (isVideo) {
                const remoteVideo = document.getElementById('remoteVideo');
                const videoContainer = document.getElementById('videoContainer');
                
                if (remoteVideo) remoteVideo.srcObject = stream;
                if (videoContainer) videoContainer.style.display = 'flex';
                
                document.getElementById('callAvatar').style.display = 'none';
            } else {
                const remoteAudio = document.getElementById('remoteAudio');
                if (remoteAudio) remoteAudio.srcObject = stream;
                
                document.getElementById('videoContainer').style.display = 'none';
                document.getElementById('callAvatar').style.display = 'flex';
            }
        
            stopRinging();
            startCallTimer();
            setCallState(CallState.CONNECTED, 'media-flowing');
            
            updateCallStatus('Connected');
        }
        
        // ============================================
        // UI FUNCTIONS
        // ============================================
        
        function showIncomingCallUI(callerName, isVideo) {
            const overlay = document.getElementById('callOverlay');
            const nameEl = document.getElementById('callName');
            const avatarEl = document.getElementById('callAvatar');
            const statusEl = document.getElementById('callStatus');
            const acceptBtn = document.getElementById('acceptCallBtn');
            const declineBtn = document.getElementById('declineCallBtn');
            const endBtn = document.getElementById('endCallBtn');
        
            if (!overlay) return;
        
            const callerAvatar = (callerName || 'U').charAt(0).toUpperCase();
        
            overlay.style.display = 'flex';
            if (nameEl) nameEl.textContent = callerName || 'Unknown';
            if (avatarEl) {
                avatarEl.textContent = callerAvatar;
                avatarEl.style.display = 'flex';
            }
            if (statusEl) statusEl.textContent = isVideo ? 'Incoming Video Call...' : 'Incoming Voice Call...';
            
            if (acceptBtn) acceptBtn.style.display = 'flex';
            if (declineBtn) declineBtn.style.display = 'flex';
            if (endBtn) endBtn.style.display = 'none';
        
            // Show video container placeholder (hidden until connected)
            const videoContainer = document.getElementById('videoContainer');
            if (videoContainer) videoContainer.style.display = 'none';
        
            startRinging();
        }
        
        function showCallingUI(receiverName, avatar, isVideo) {
            const overlay = document.getElementById('callOverlay');
            const nameEl = document.getElementById('callName');
            const avatarEl = document.getElementById('callAvatar');
            const statusEl = document.getElementById('callStatus');
            const acceptBtn = document.getElementById('acceptCallBtn');
            const declineBtn = document.getElementById('declineCallBtn');
            const endBtn = document.getElementById('endCallBtn');
        
            if (!overlay) return;
        
            overlay.style.display = 'flex';
            if (nameEl) nameEl.textContent = receiverName || 'Unknown';
            if (avatarEl) {
                avatarEl.textContent = avatar || receiverName?.charAt(0) || 'U';
                avatarEl.style.display = 'flex';
            }
            if (statusEl) statusEl.textContent = isVideo ? 'Starting Video Call...' : 'Calling...';
            
            if (acceptBtn) acceptBtn.style.display = 'none';
            if (declineBtn) declineBtn.style.display = 'none';
            if (endBtn) endBtn.style.display = 'flex';
        
            if (isVideo) {
                const localVideo = document.getElementById('localVideo');
                if (localVideo && localStream) localVideo.srcObject = localStream;
            }
        
            startRinging();
        }
        
        function updateCallUI(state) {
            // Central UI updates based on state
            const statusEl = document.getElementById('callStatus');
            
            switch(state) {
                case CallState.OUTGOING_RINGING:
                    if (statusEl) statusEl.textContent = 'Calling...';
                    break;
                case CallState.INCOMING_RINGING:
                    // Handled in showIncomingCallUI
                    break;
                case CallState.CONNECTING:
                    if (statusEl) statusEl.textContent = 'Connecting...';
                    break;
                case CallState.CONNECTED:
                    if (statusEl) statusEl.textContent = 'Connected';
                    break;
                case CallState.IDLE:
                case CallState.ENDED:
                    const overlay = document.getElementById('callOverlay');
                    if (overlay) overlay.style.display = 'none';
                    break;
            }
        }
        
        function updateCallStatus(text) {
            const el = document.getElementById('callStatus');
            if (el) el.textContent = text;
        }
        
        function resetCallUI() {
            const overlay = document.getElementById('callOverlay');
            const videoContainer = document.getElementById('videoContainer');
            const remoteVideo = document.getElementById('remoteVideo');
            const localVideo = document.getElementById('localVideo');
            const remoteAudio = document.getElementById('remoteAudio');
            const toggleVideoBtn = document.getElementById('toggleVideoBtn');
        
            if (overlay) overlay.style.display = 'none';
            if (videoContainer) videoContainer.style.display = 'none';
            if (remoteVideo) remoteVideo.srcObject = null;
            if (localVideo) localVideo.srcObject = null;
            if (remoteAudio) remoteAudio.srcObject = null;
            if (toggleVideoBtn) toggleVideoBtn.style.display = 'none';
        }
        
        // ============================================
        // AUDIO / TIMER UTILITIES
        // ============================================
        
        function startRinging() {
            const sound = document.getElementById('callSound');
            if (sound) {
                sound.currentTime = 0;
                sound.play().catch(e => console.warn('[AUDIO] Ring blocked:', e));
            }
        }
        
        function stopRinging() {
            const sound = document.getElementById('callSound');
            if (sound) {
                sound.pause();
                sound.currentTime = 0;
            }
        }
        
        function startCallTimer() {
            if (callTimerInterval) clearInterval(callTimerInterval);
            callStartTime = Date.now();
            
            const timerEl = document.getElementById('callStatus');
            if (!timerEl) return;
        
            callTimerInterval = setInterval(() => {
                const seconds = Math.floor((Date.now() - callStartTime) / 1000);
                const h = Math.floor(seconds / 3600);
                const m = Math.floor((seconds % 3600) / 60);
                const s = seconds % 60;
                
                let timeStr = h > 0 ? `${h}:` : '';
                timeStr += `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
                timerEl.textContent = timeStr;
            }, 1000);
        }
        
        function stopCallTimer() {
            if (callTimerInterval) {
                clearInterval(callTimerInterval);
                callTimerInterval = null;
            }
            callStartTime = null;
        }
        
        // ============================================
        // IN-CALL CONTROLS
        // ============================================
        
        function toggleMute() {
            if (!localStream) return;
            
            const audioTrack = localStream.getAudioTracks()[0];
            if (!audioTrack) return;
        
            audioTrack.enabled = !audioTrack.enabled;
            
            const muteBtn = document.getElementById('muteBtn');
            if (muteBtn) {
                muteBtn.classList.toggle('active', !audioTrack.enabled);
            }
            
            showToast(audioTrack.enabled ? 'Microphone unmuted' : 'Microphone muted', 'info');
        }
        
        function toggleVideo() {
            if (!localStream) return;
            
            const videoTrack = localStream.getVideoTracks()[0];
            if (!videoTrack) return;
        
            videoTrack.enabled = !videoTrack.enabled;
            
            const toggleBtn = document.getElementById('toggleVideoBtn');
            if (toggleBtn) {
                toggleBtn.classList.toggle('active', !videoTrack.enabled);
            }
            
            showToast(videoTrack.enabled ? 'Video enabled' : 'Video disabled', 'info');
        }
        
        // ============================================
        // HELPERS
        // ============================================
        
        function waitForPeerOpen(timeoutMs = 10000) {
            return new Promise((resolve) => {
                if (peer?.open) return resolve(true);
                if (!peer) return resolve(false);
                
                const timer = setTimeout(() => resolve(false), timeoutMs);
                
                const onOpen = () => {
                    clearTimeout(timer);
                    peer.off('open', onOpen);
                    resolve(true);
                };
                
                peer.on('open', onOpen);
            });
        }
        
        function getOtherParticipantId() {
            // Extract from call metadata or Firebase doc
            if (incomingMeta?.callerId) return incomingMeta.callerId;
            if (currentCall?.peer) {
                // Extract UID from peer ID (format: uid_timestamp_random)
                return currentCall.peer.split('_')[0];
            }
            return null;
        }
        
        function registerSocketUser() {
            if (socket?.connected && currentUser?.uid) {
                socket.emit('register', currentUser.uid);
                if (currentChatId) {
                    socket.emit('join-chat', currentChatId);
                }
            }
        }
        
        // ============================================
        // DEBUGGING
        // ============================================
        
        function getCallDebugInfo() {
            return {
                state: callState,
                stateHistory: callStateHistory,
                myPeerId,
                currentCallDocId,
                incomingMeta,
                hasLocalStream: !!localStream,
                hasRemoteStream: !!remoteStream,
                peerOpen: peer?.open,
                peerDisconnected: peer?.disconnected,
                socketConnected: socket?.connected,
                iceConnectionState: currentCall?.peerConnection?.iceConnectionState,
                connectionState: currentCall?.peerConnection?.connectionState
            };
        }
        
        // Expose for console debugging
        window.ckaCallDebug = getCallDebugInfo;
        
        function requestNotificationPermission() {
        if (!("Notification" in window)) return;
        if (Notification.permission !== "granted" && Notification.permission !== "denied") {
        Notification.requestPermission().then(permission => {
        if (permission === "granted") {
        saveMessagingToken();
        }
        });
        } else if (Notification.permission === "granted") {
        saveMessagingToken();
        }
        }
        
        async function saveMessagingToken() {
        try {
        // Using the VAPID key provided by the user
        const token = await messaging.getToken({ vapidKey: 'BKTJFvcFVkbBa974mguGVHCc78_vhlGDjQIHoE_WAYShhwfcSqsJurMDmAOV_seoMkQXp7-4OBHNvRlDIlgTWm0' });
        if (token) {
        await db.collection('users').doc(currentUser.uid).update({
        fcmToken: token
        });
        }
        } catch (err) {
        console.warn("FCM Token failed:", err);
        }
        }
        
        function showNotification(title, body, icon = '🤖') {
        if (Notification.permission === "granted") {
        try {
        new Notification(title, {
        body: body,
        icon: 'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><text y=".9em" font-size="90">' + icon + '</text></svg>'
        });
        } catch (e) {
        console.warn("Notification failed:", e);
        }
        }
        // Also show a toast as fallback/internal notification
        showToast(`${title}: ${body}`, 'info');
        }
        
        function setupGlobalListeners() {
        cleanupGlobalListeners();
        // 1. Admin & Pre-Admin Feedback Notifications
        if (currentUser.role === 'admin' || currentUser.role === 'pre-admin') {
        globalFeedbackListener = db.collection('feedback')
        .where('createdAt', '>', new Date()) // Only new feedback
        .onSnapshot(snapshot => {
        snapshot.docChanges().forEach(change => {
        if (change.type === 'added') {
        const data = change.doc.data();
        showNotification('New Feedback 📝', `${data.userName} submitted: ${data.category}`, '📝');
        }
        });
        }, err => console.error("Global feedback listener error:", err));
        }
        
        // 2. Chat Message Notifications
        globalChatListener = db.collection('chats')
        .where('participants', 'array-contains', currentUser.uid)
        .onSnapshot(snapshot => {
        snapshot.docChanges().forEach(change => {
        if (change.type === 'modified') {
        const chat = change.doc.data();
        // Only notify if the last message was sent by someone else
        // and it's a new message (lastMessageTime is recent)
        const now = Date.now();
        const lastTime = chat.lastMessageTime?.toMillis ? chat.lastMessageTime.toMillis() : 0;
        if (chat.lastSenderId !== currentUser.uid && (now - lastTime) < 5000) {
        // Don't notify if user is currently viewing THIS specific chat
        if (currentChatId !== change.doc.id || document.hidden) {
        let senderName = 'Someone';
        if (chat.type === 'direct') {
        const myName = currentUser.codeName;
        const otherIndex = chat.participantNames.findIndex(n => n !== myName);
        senderName = otherIndex !== -1 ? chat.participantNames[otherIndex] : 'Someone';
        } else {
        senderName = chat.name || 'Group';
        }
        showNotification(`New Message from ${senderName} 💭`, chat.lastMessage, '💭');
        }
        }
        }
        });
        }, err => console.error("Global chat listener error:", err));
        
        // 3. Student XP / Rank tracking — removed from UI. Keep variable so
        //    cleanupGlobalListeners continues to work, but do not attach query.
        globalStudentLeaderboardListener = null;
        }
        
        function cleanupGlobalListeners() {
        if (globalFeedbackListener) globalFeedbackListener();
        if (globalChatListener) globalChatListener();
        if (globalStudentLeaderboardListener) globalStudentLeaderboardListener();
        if (window.studentDashChatsListener) window.studentDashChatsListener();
        if (window.balanceTuckshopListener) window.balanceTuckshopListener();
        globalFeedbackListener = globalChatListener = globalStudentLeaderboardListener = null;
        window.studentDashChatsListener = window.balanceTuckshopListener = null;
        }
        
        function togglePasswordVisibility(inputId) {
        const input = document.getElementById(inputId);
        const icon = document.getElementById(`eyeIcon-${inputId}`);
        if (input.type === 'password') {
        input.type = 'text';
        icon.innerHTML = '<path d="M9.88 9.88a3 3 0 1 0 4.24 4.24"/><path d="M10.73 5.08A10.43 10.43 0 0 1 12 5c7 0 10 7 10 7a13.16 13.16 0 0 1-1.67 2.68"/><path d="M6.61 6.61A13.52 13.52 0 0 0 2 12s3 7 10 7a9.74 9.74 0 0 0 5.39-1.61"/><line x1="2" y1="2" x2="22" y2="22"/>';
        } else {
        input.type = 'password';
        icon.innerHTML = '<path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"/><circle cx="12" cy="12" r="3"/>';
        }
        }
        
        async function showForgotPasswordPrompt() {
        const email = document.getElementById('emailInput').value.trim();
        openModal('Reset Password', `
        <div class="space-y-4">
        <p class="text-sm" style="color: var(--text-secondary);">Enter your email to receive a password reset link.</p>
        <div>
        <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Email</label>
        <input type="email" id="resetEmailInput" value="${email}" placeholder="user@ckaintl.com" class="input-neon">
        </div>
        <button onclick="sendResetEmail()" class="btn-neon w-full py-3 rounded font-medium">Send Reset Link</button>
        </div>
        `);
        }
        
        async function sendResetEmail() {
        const emailInput = document.getElementById('resetEmailInput');
        const email = emailInput.value.trim().toLowerCase();
        if (!email) return showToast('Please enter your email', 'error');
        
        try {
        const btn = document.querySelector('button[onclick="sendResetEmail()"]');
        btn.disabled = true;
        btn.textContent = 'Sending...';
        
        await auth.sendPasswordResetEmail(email);
        
        showToast('Password reset link sent to your email!', 'success');
        closeModal();
        } catch (error) {
        console.error('Reset email error:', error);
        showToast(error.message.replace('Firebase:', '').trim(), 'error');
        } finally {
        const btn = document.querySelector('button[onclick="sendResetEmail()"]');
        if (btn) {
        btn.disabled = false;
        btn.textContent = 'Send Reset Link';
        }
        }
        }
        
        
        function switchLoginType(type) {
        const studentTeacherSection = document.getElementById('studentTeacherSection');
        const parentSection = document.getElementById('parentSection');
        const loginTypeTabs = document.querySelectorAll('#loginTypeTabs .auth-tab');
        
        if (!studentTeacherSection || !parentSection) return; // Guard clause if elements not found
        
        loginTypeTabs.forEach((t, i) => {
        t.classList.toggle('active', (type === 'student-teacher' && i === 0) || (type === 'parent' && i === 1));
        });
        
        studentTeacherSection.classList.toggle('hidden', type !== 'student-teacher');
        parentSection.classList.toggle('hidden', type !== 'parent');
        }
        
        function switchParentAuthTab(tab) {
        isLoginMode = (tab === 'login');
        document.querySelectorAll('#parentAuthTabs .auth-tab').forEach((t, i) => {
        t.classList.toggle('active', (tab === 'login') === (i === 0));
        });
        document.getElementById('parentSignupFields').classList.toggle('hidden', isLoginMode);
        document.getElementById('parentAuthSubmitBtn').textContent = isLoginMode ? 'Log In' : 'Create Account';
        }
        
        function switchAuthTab(tab) {
        isLoginMode = (tab === 'login');
        document.querySelectorAll('.auth-tab').forEach((t, i) => {
        t.classList.toggle('active', (tab === 'login') === (i === 0));
        });
        document.getElementById('signupFields').classList.toggle('hidden', isLoginMode);
        document.getElementById('authSubmitBtn').textContent = isLoginMode ? 'Log In' : 'Create Account';
        if (!isLoginMode) {
            const emailInput = document.getElementById('emailInput');
            if (emailInput) {
                emailInput.removeEventListener('input', updateSpecialCodeVisibility);
                emailInput.addEventListener('input', updateSpecialCodeVisibility);
            }
            updateSpecialCodeVisibility();
        }
        }

        function updateSpecialCodeVisibility() {
            const emailInput = document.getElementById('emailInput');
            const specialCodeField = document.getElementById('specialCodeField');
            if (!emailInput || !specialCodeField) return;
            const email = emailInput.value.trim().toLowerCase();
            const isCkaintl = email.endsWith('@ckaintl.com');
            specialCodeField.classList.toggle('hidden', isCkaintl);
        }

        // Add email input listener when DOM is ready
        document.addEventListener('DOMContentLoaded', () => {
            const emailInput = document.getElementById('emailInput');
            if (emailInput) {
                emailInput.addEventListener('input', updateSpecialCodeVisibility);
            }
        });
        
        let currentUserListener = null;
        
        auth.onAuthStateChanged(async (user) => {
            if (user) {
                if (isAppLaunched) return; 
                try {
                    if (currentUserListener) currentUserListener();
                    currentUserListener = db.collection('users').doc(user.uid).onSnapshot(async (doc) => {
                        if (!doc.exists) {
                            const isProfileSetupActive = window._openedProfileSetupModal || isSigningUp || (document.getElementById('actionModal') && !document.getElementById('actionModal').classList.contains('hidden'));
                            if (isProfileSetupActive) {
                                // User is actively completing initial profile setup / sign up. Suppress missing profile error & do not sign out.
                                if (!window._openedProfileSetupModal && auth.currentUser) {
                                    window._openedProfileSetupModal = true;
                                    setTimeout(function () {
                                        showProfileSetupModal({
                                            realName: user.displayName || (user.email ? user.email.split('@')[0] : ''),
                                            uid: user.uid,
                                            email: user.email,
                                            existingCodeName: user.email ? user.email.split('@')[0] : ''
                                        });
                                    }, 300);
                                }
                                return;
                            }

                            console.warn('User profile not found in Firestore. Waiting to verify...');
                            setTimeout(async () => {
                                const recheckIsProfileSetupActive = window._openedProfileSetupModal || isSigningUp || (document.getElementById('actionModal') && !document.getElementById('actionModal').classList.contains('hidden'));
                                const recheck = await db.collection('users').doc(user.uid).get();
                                if (!recheck.exists && !recheckIsProfileSetupActive && auth.currentUser) {
                                    console.error('Account profile missing after re-check.');
                                    showToast('Account profile missing.', 'error');
                                    await auth.signOut();
                                } else if (!recheck.exists && recheckIsProfileSetupActive && auth.currentUser && !window._openedProfileSetupModal) {
                                    window._openedProfileSetupModal = true;
                                    showProfileSetupModal({
                                        realName: user.displayName || (user.email ? user.email.split('@')[0] : ''),
                                        uid: user.uid,
                                        email: user.email,
                                        existingCodeName: user.email ? user.email.split('@')[0] : ''
                                    });
                                }
                            }, 2500);
                            return;
                        }
                        
                        const data = doc.data();
                        if (data.status === 'Suspended' || data.suspended === true) {
                            showToast('Your account has been suspended.', 'error');
                            setTimeout(() => auth.signOut(), 1500);
                            return;
                        }
                        
                        const rawRole = String(data.role || 'student').toLowerCase();
                        currentUser = { 
                            uid: user.uid, 
                            email: user.email, 
                            role: rawRole, 
                            realName: data.realName || '', 
                            codeName: data.codeName || user.email.split('@')[0], 
                            xp: data.xp || 0 
                        };
        
                        if (['admin', 'pre-admin', 'accounts', 'veto-admin', 'veto'].includes(rawRole) || user.email === 'admin@ckaintl.com' || vetoAdminEmails.includes(currentUser.email || '') || (user.email && user.email.endsWith('@ckaintl.com') && rawRole !== 'student' && rawRole !== 'parent')) {
                            document.body.classList.add('admin-mode');
                        } else {
                            document.body.classList.remove('admin-mode');
                        }
        
                        // Check if parent needs special code
                        // Guard (session-level dedupe): prompt at most ONCE per sign-in session,
                        // and never if account is already linked (linkedStudentUid present)
                        // or if needsSpecialCode was explicitly cleared to false.
                        const parentPromptAlreadyShown = !!window._parentSpecialCodePromptShown;
                        const parentIsLinked = !!data.linkedStudentUid;
                        const parentStillNeedsCode = (data.needsSpecialCode === true || data.needsSpecialCode === 'true' || data.needsSpecialCode === 1)
                            && !parentIsLinked;
                        if (rawRole === 'parent' && parentStillNeedsCode && !parentPromptAlreadyShown) {
                            window._parentSpecialCodePromptShown = true;
                            showParentSpecialCodePrompt(user.uid);
                            return;
                        }

                        // New user: profile setup not yet completed → open in-app profile modal
                        const isHardcodedElevated =
                            (vetoAdminEmails && vetoAdminEmails.includes(user.email || ''))
                            || (adminEmails && adminEmails.includes(user.email || ''))
                            || user.email === 'admin@ckaintl.com'
                            || user.email === 'veto@ckaintl.com';
                        if (!isHardcodedElevated && data.profileSetupComplete === false) {
                            if (!window._openedProfileSetupModal) {
                                window._openedProfileSetupModal = true;
                                // Wait a short beat so launchApp() / initial paint doesn't race us; we don't launchApp() until setup completes.
                                setTimeout(function () {
                                    showProfileSetupModal({
                                        realName: data.realName || user.displayName || '',
                                        uid: user.uid,
                                        email: user.email,
                                        existingCodeName: data.codeName || ''
                                    });
                                }, 300);
                            }
                            return;
                        }

                        if (!isAppLaunched) {
                            launchApp();
                        }
                    }, (error) => {
                        console.error("Profile listener error:", error);
                        if (error.code === 'permission-denied') {
                            showToast('Access denied to user profile.', 'error');
                            auth.signOut();
                        } else {
                            showToast('Connection error. Retrying...', 'warning');
                        }
                    });
        
                } catch (error) {
                    showToast('Auth error: ' + error.message, 'error');
                }
            } else {
                if (currentUserListener) currentUserListener();
                currentUserListener = null;
                cleanupListeners();
                // Reset any per-session profile/setup flags so the next sign-in starts cleanly
                window._parentSpecialCodePromptShown = false;
                window._openedProfileSetupModal = false;
                window._redirectedToForm = false;
                document.getElementById('mainApp').classList.add('hidden');
                document.getElementById('loginScreen').classList.remove('hidden');
            }
        });
        
        function showParentSpecialCodePrompt(uid) {
            const modalTitle = document.getElementById('modalTitle');
            const modalContent = document.getElementById('modalContent');
            modalTitle.textContent = 'Enter Student Special Code';
            modalContent.innerHTML = `
                <div class="space-y-4">
                    <p class="text-sm" style="color: var(--text-muted);">Please enter the special code from the student's account to link your account.</p>
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Special Code</label>
                        <input type="text" id="parentSpecialCodeInput" placeholder="XXXX-XXXX" class="input-neon w-full">
                    </div>
                    <button onclick="submitParentSpecialCode('${uid}')" class="btn-neon w-full py-3 rounded font-medium min-h-[44px]">Submit</button>
                </div>
            `;
            document.getElementById('actionModal').classList.remove('hidden');
        }
        
        async function submitParentSpecialCode(uid) {
            const codeInput = document.getElementById('parentSpecialCodeInput');
            const code = codeInput.value.trim().toUpperCase();
            if (!code) return showToast('Please enter the special code', 'error');

            // Verify code against special_codes collection
            const codeQuery = await db.collection('special_codes').where('code', '==', code).get();
            if (codeQuery.empty) {
                return showToast('Invalid special code', 'error');
            }

            const linkedStudentUid = codeQuery.docs[0].data().studentUid;

            // Use .set(data, { merge: true }) (Compat SDK equivalent of Modular setDoc(doc(...), {...}, {merge:true})),
            // NEVER .update() — .update() throws if the document does not exist yet (per Firestore SDK semantics),
            // which can easily happen during parent signup if the user's doc hasn't fully propagated.
            // setDoc-with-merge creates the doc if missing, or merges fields if present — safe either way.
            try {
                await db.collection('users').doc(uid).set({
                    linkedStudentUid: linkedStudentUid,
                    needsSpecialCode: false,
                    updatedAt: firebase.firestore.FieldValue.serverTimestamp()
                }, { merge: true });
            } catch (writeErr) {
                console.error('[PARENT-CODE] set(merge:true) failed:', writeErr);
                return showToast('Could not save linked account: ' + (writeErr.message || writeErr), 'error');
            }

            // Session-level latch so the onSnapshot re-fire doesn't instantly re-open the modal
            window._parentSpecialCodePromptShown = true;
            closeModal();
            showToast('Account linked successfully!');
        }
        
        async function signInWithGoogle() {
            const errorDiv = document.getElementById('loginError');
            errorDiv.style.display = 'none';
            try {
                const provider = new firebase.auth.GoogleAuthProvider();
                provider.setCustomParameters({ hd: 'ckaintl.com' });
                const userCredential = await auth.signInWithPopup(provider);
                const user = userCredential.user;
                
                if (!user.email.endsWith('@ckaintl.com')) {
                    await auth.signOut();
                    errorDiv.textContent = 'Only @ckaintl.com accounts are allowed.';
                    errorDiv.style.display = 'block';
                    showToast('Only @ckaintl.com accounts are allowed.', 'error');
                    return;
                }
        
                const userDoc = await db.collection('users').doc(user.uid).get();
                if (!userDoc.exists) {
                    // New user: open the in-app profile setup modal. No Firestore doc is created here yet;
                    // submitProfileSetupForm() will write the doc with the CORRECT role AND profileSetupComplete:true.
                    const realName = user.displayName || user.email.split('@')[0];
                    showCodenamePrompt(realName, user);
                } else {
                    logSecurityEvent('login', { email: user.email, method: 'google' });
                    showToast('Welcome back!');
                }
            } catch (error) {
                errorDiv.textContent = error.message.replace('Firebase:', '').trim();
                errorDiv.style.display = 'block';
                showToast(error.message.replace('Firebase:', '').trim(), 'error');
            }
        }
        
        function showCodenamePrompt(realName, user) {
            // Alias: legacy entry point from signInWithGoogle()
            showProfileSetupModal({ realName: realName, uid: user.uid, email: user.email, existingCodeName: user.email.split('@')[0] });
        }

        // ────────────────────────────────────────────────────────────────
        // IN-APP PROFILE SETUP MODAL (replaces standalone Form.html page)
        // ────────────────────────────────────────────────────────────────
        window._profileSetup = { currentRole: null, selectedHouse: null, selectedGender: null, selectedStaff: null };

        function showProfileSetupModal(opts) {
            opts = opts || {};
            window._openedProfileSetupModal = true;
            isSigningUp = true;
            var realName = opts.realName || '';
            var uid = opts.uid || (firebase.auth().currentUser ? firebase.auth().currentUser.uid : '');
            var email = opts.email || (firebase.auth().currentUser ? firebase.auth().currentUser.email : '');
            var defaultCodeName = opts.existingCodeName || (email ? email.split('@')[0] : '');

            var ps = window._profileSetup;
            ps.currentRole = null; ps.selectedHouse = null; ps.selectedGender = null; ps.selectedStaff = null;

            var modalTitle = document.getElementById('modalTitle');
            var modalContent = document.getElementById('modalContent');
            if (modalTitle) modalTitle.textContent = 'Set up your profile';
            if (!modalContent) return;

            modalContent.innerHTML = `
            <div class="space-y-4" id="profileSetupRoot" style="max-height:62vh;overflow-y:auto;padding-right:4px;">
                <p class="text-sm" style="color: var(--text-muted);">Welcome to CKA Connect! Tell us a little about yourself to get started.</p>

                <!-- Codename -->
                <div>
                    <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Codename</label>
                    <input type="text" id="profileSetup_codename" placeholder="Choose a codename" class="input-neon w-full" value="${sanitizeHTML(defaultCodeName)}" oninput="validateProfileSetupForm()">
                </div>

                <!-- Role selection -->
                <div>
                    <div class="text-xs font-semibold uppercase tracking-wider mb-2" style="color: var(--text-muted);">I am a …</div>
                    <div class="grid grid-cols-2 gap-2">
                        <button type="button" data-ps-role="student" class="ps-role-btn"
                                onclick="psSelectRole('student')" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectRole('student');}"
                                style="min-height:84px;padding:14px 12px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card, var(--bg));cursor:pointer;transition:.2s;display:flex;flex-direction:column;gap:4px;align-items:center;justify-content:center;">
                            <span style="font-size:20px;">🎓</span>
                            <span style="font-weight:700;font-size:13px;">Student</span>
                            <span style="font-size:10.5px;color:var(--text-muted);">Enrolled learner</span>
                        </button>
                        <button type="button" data-ps-role="teacher" class="ps-role-btn"
                                onclick="psSelectRole('teacher')" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectRole('teacher');}"
                                style="min-height:84px;padding:14px 12px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card, var(--bg));cursor:pointer;transition:.2s;display:flex;flex-direction:column;gap:4px;align-items:center;justify-content:center;">
                            <span style="font-size:20px;">👩‍🏫</span>
                            <span style="font-weight:700;font-size:13px;">Teacher</span>
                            <span style="font-size:10.5px;color:var(--text-muted);">Faculty member</span>
                        </button>
                    </div>
                </div>

                <!-- Student dynamic fields -->
                <div id="psStudentFields" style="display:none;">
                    <div class="h-px w-full my-2" style="background:var(--border);"></div>
                    <div class="space-y-3">
                        <div>
                            <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Class</label>
                            <select id="psClassSelect" class="input-neon w-full" onchange="validateProfileSetupForm()">
                                <option value="" disabled selected>Choose your class</option>
                                <option>JSS 1</option><option>JSS 2</option><option>JSS 3</option>
                                <option>SSS 1</option><option>SSS 2</option><option>SSS 3</option>
                            </select>
                        </div>
                        <div>
                            <div class="text-xs font-semibold uppercase tracking-wider mb-2" style="color: var(--text-muted);">House</div>
                            <div class="grid grid-cols-4 gap-2">
                                <button type="button" data-ps-house="Red" onclick="psSelectHouse(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectHouse(this);}"
                                        class="ps-house-btn" style="min-height:60px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;display:flex;flex-direction:column;gap:6px;align-items:center;justify-content:center;padding:8px 4px;">
                                    <span style="width:16px;height:16px;border-radius:50%;background:#e05555;"></span>
                                    <span style="font-size:10.5px;font-weight:700;color:var(--text-muted);letter-spacing:.5px;">RED</span>
                                </button>
                                <button type="button" data-ps-house="Green" onclick="psSelectHouse(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectHouse(this);}"
                                        class="ps-house-btn" style="min-height:60px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;display:flex;flex-direction:column;gap:6px;align-items:center;justify-content:center;padding:8px 4px;">
                                    <span style="width:16px;height:16px;border-radius:50%;background:#4ecb71;"></span>
                                    <span style="font-size:10.5px;font-weight:700;color:var(--text-muted);letter-spacing:.5px;">GREEN</span>
                                </button>
                                <button type="button" data-ps-house="Yellow" onclick="psSelectHouse(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectHouse(this);}"
                                        class="ps-house-btn" style="min-height:60px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;display:flex;flex-direction:column;gap:6px;align-items:center;justify-content:center;padding:8px 4px;">
                                    <span style="width:16px;height:16px;border-radius:50%;background:#f0c040;"></span>
                                    <span style="font-size:10.5px;font-weight:700;color:var(--text-muted);letter-spacing:.5px;">YELLOW</span>
                                </button>
                                <button type="button" data-ps-house="Blue" onclick="psSelectHouse(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectHouse(this);}"
                                        class="ps-house-btn" style="min-height:60px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;display:flex;flex-direction:column;gap:6px;align-items:center;justify-content:center;padding:8px 4px;">
                                    <span style="width:16px;height:16px;border-radius:50%;background:#4a9ced;"></span>
                                    <span style="font-size:10.5px;font-weight:700;color:var(--text-muted);letter-spacing:.5px;">BLUE</span>
                                </button>
                            </div>
                        </div>
                        <div>
                            <div class="text-xs font-semibold uppercase tracking-wider mb-2" style="color: var(--text-muted);">Gender</div>
                            <div class="grid grid-cols-2 gap-2">
                                <button type="button" data-ps-gender="Male" onclick="psSelectGender(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectGender(this);}"
                                        class="ps-gender-btn" style="min-height:44px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;font-size:13px;font-weight:600;color:var(--text-muted);">
                                    ♂ Male
                                </button>
                                <button type="button" data-ps-gender="Female" onclick="psSelectGender(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectGender(this);}"
                                        class="ps-gender-btn" style="min-height:44px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;font-size:13px;font-weight:600;color:var(--text-muted);">
                                    ♀ Female
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Teacher dynamic fields -->
                <div id="psTeacherFields" style="display:none;">
                    <div class="h-px w-full my-2" style="background:var(--border);"></div>
                    <div class="space-y-3">
                        <div id="psSubjectWrapper" style="display:none;">
                            <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Subject Taught</label>
                            <input type="text" id="psSubjectInput" placeholder="e.g. Mathematics" class="input-neon w-full" oninput="validateProfileSetupForm()">
                        </div>
                        <div>
                            <div class="text-xs font-semibold uppercase tracking-wider mb-2" style="color: var(--text-muted);">Department</div>
                            <div class="grid grid-cols-3 gap-2">
                                <button type="button" data-ps-staff="Teaching Staff" onclick="psSelectStaff(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectStaff(this);}"
                                        class="ps-staff-btn" style="min-height:68px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;font-size:11.5px;font-weight:700;color:var(--text-muted);display:flex;flex-direction:column;gap:4px;align-items:center;justify-content:center;padding:10px 6px;">
                                    <span style="font-size:16px;">📖</span>
                                    Teaching Staff
                                </button>
                                <button type="button" data-ps-staff="Accounts" onclick="psSelectStaff(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectStaff(this);}"
                                        class="ps-staff-btn" style="min-height:68px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;font-size:11.5px;font-weight:700;color:var(--text-muted);display:flex;flex-direction:column;gap:4px;align-items:center;justify-content:center;padding:10px 6px;">
                                    <span style="font-size:16px;">🧮</span>
                                    Accounts
                                </button>
                                <button type="button" data-ps-staff="LT" onclick="psSelectStaff(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectStaff(this);}"
                                        class="ps-staff-btn" style="min-height:68px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;font-size:11.5px;font-weight:700;color:var(--text-muted);display:flex;flex-direction:column;gap:4px;align-items:center;justify-content:center;padding:10px 6px;">
                                    <span style="font-size:16px;">👥</span>
                                    LT
                                </button>
                            </div>
                        </div>
                        <div>
                            <div class="text-xs font-semibold uppercase tracking-wider mb-2" style="color: var(--text-muted);">Gender</div>
                            <div class="grid grid-cols-2 gap-2">
                                <button type="button" data-ps-gender="Male" onclick="psSelectGender(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectGender(this);}"
                                        class="ps-gender-btn" style="min-height:44px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;font-size:13px;font-weight:600;color:var(--text-muted);">
                                    ♂ Male
                                </button>
                                <button type="button" data-ps-gender="Female" onclick="psSelectGender(this)" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();psSelectGender(this);}"
                                        class="ps-gender-btn" style="min-height:44px;border-radius:10px;border:1.5px solid var(--border);background:var(--bg-card);cursor:pointer;transition:.2s;font-size:13px;font-weight:600;color:var(--text-muted);">
                                    ♀ Female
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="h-px w-full my-1" style="background:var(--border);"></div>

                <button type="button" id="profileSetupSubmitBtn" disabled
                        onclick="submitProfileSetupForm('${sanitizeHTML(realName)}', '${uid}', '${email}')"
                        class="btn-neon w-full py-3 rounded font-medium min-h-[44px]">
                    Finish Setup & Continue
                </button>
            </div>
            `;

            // Style tweaks for active states (injected once)
            if (!document.getElementById('ps-inline-styles')) {
                var st = document.createElement('style');
                st.id = 'ps-inline-styles';
                st.textContent = `
                    .ps-role-btn[data-ps-active="true"] { border-color: var(--accent,#d4a053) !important; box-shadow: 0 0 0 1px var(--accent,#d4a053); background: color-mix(in srgb, var(--accent,#d4a053) 10%, transparent); }
                    .ps-house-btn[data-ps-active="true"][data-ps-house="Red"]    { border-color:#e05555 !important; background: rgba(224,85,85,.10);  }
                    .ps-house-btn[data-ps-active="true"][data-ps-house="Green"]  { border-color:#4ecb71 !important; background: rgba(78,203,113,.10); }
                    .ps-house-btn[data-ps-active="true"][data-ps-house="Yellow"] { border-color:#f0c040 !important; background: rgba(240,192,64,.10); }
                    .ps-house-btn[data-ps-active="true"][data-ps-house="Blue"]   { border-color:#4a9ced !important; background: rgba(74,156,237,.10); }
                    .ps-gender-btn[data-ps-active="true"]                        { border-color: var(--accent,#d4a053) !important; color: var(--accent,#d4a053) !important; background: color-mix(in srgb, var(--accent,#d4a053) 10%, transparent); }
                    .ps-staff-btn[data-ps-active="true"]                         { border-color: var(--accent,#d4a053) !important; color: var(--accent,#d4a053) !important; background: color-mix(in srgb, var(--accent,#d4a053) 10%, transparent); }
                    .ps-role-btn:hover, .ps-house-btn:hover, .ps-gender-btn:hover, .ps-staff-btn:hover { transform: translateY(-1px); }
                    #profileSetupSubmitBtn:disabled { opacity:.45; cursor:not-allowed; }
                    #profileSetupRoot::-webkit-scrollbar { width:6px; }
                    #profileSetupRoot::-webkit-scrollbar-thumb { background: var(--border); border-radius:999px; }
                `;
                document.head.appendChild(st);
            }

            document.getElementById('actionModal').classList.remove('hidden');
            // Close button is hidden for this mandatory step (no escape until completed or sign out)
            validateProfileSetupForm();
        }

        // State helpers for profile setup modal
        function psSelectRole(role) {
            var ps = window._profileSetup;
            ps.currentRole = role;
            ps.selectedHouse = null; ps.selectedGender = null; ps.selectedStaff = null;
            // Reset visual active states on all pill-style buttons
            var root = document.getElementById('profileSetupRoot');
            if (!root) return;
            root.querySelectorAll('.ps-role-btn').forEach(function(b){ b.setAttribute('data-ps-active', (b.dataset.psRole===role)?'true':'false'); });
            root.querySelectorAll('.ps-house-btn').forEach(function(b){ b.setAttribute('data-ps-active','false'); });
            root.querySelectorAll('.ps-gender-btn').forEach(function(b){ b.setAttribute('data-ps-active','false'); });
            root.querySelectorAll('.ps-staff-btn').forEach(function(b){ b.setAttribute('data-ps-active','false'); });
            var sf = document.getElementById('psStudentFields');
            var tf = document.getElementById('psTeacherFields');
            var sw = document.getElementById('psSubjectWrapper');
            if (sf) sf.style.display = (role==='student') ? 'block' : 'none';
            if (tf) tf.style.display = (role==='teacher') ? 'block' : 'none';
            if (sw) sw.style.display = 'none';
            var subj = document.getElementById('psSubjectInput');
            if (subj) subj.value = '';
            var classSel = document.getElementById('psClassSelect');
            if (classSel) classSel.selectedIndex = 0;
            validateProfileSetupForm();
        }

        function psSelectHouse(el) {
            var root = document.getElementById('profileSetupRoot'); if (!root) return;
            root.querySelectorAll('.ps-house-btn').forEach(function(b){ b.setAttribute('data-ps-active','false'); });
            el.setAttribute('data-ps-active','true');
            window._profileSetup.selectedHouse = el.dataset.psHouse;
            validateProfileSetupForm();
        }

        function psSelectStaff(el) {
            var root = document.getElementById('profileSetupRoot'); if (!root) return;
            root.querySelectorAll('.ps-staff-btn').forEach(function(b){ b.setAttribute('data-ps-active','false'); });
            el.setAttribute('data-ps-active','true');
            var staff = el.dataset.psStaff;
            window._profileSetup.selectedStaff = staff;
            var sw = document.getElementById('psSubjectWrapper');
            if (sw) sw.style.display = (staff==='Teaching Staff') ? 'block' : 'none';
            if (staff!=='Teaching Staff') { var s = document.getElementById('psSubjectInput'); if (s) s.value=''; }
            validateProfileSetupForm();
        }

        function psSelectGender(el) {
            var root = document.getElementById('profileSetupRoot'); if (!root) return;
            root.querySelectorAll('.ps-gender-btn').forEach(function(b){ b.setAttribute('data-ps-active','false'); });
            el.setAttribute('data-ps-active','true');
            window._profileSetup.selectedGender = el.dataset.psGender;
            validateProfileSetupForm();
        }

        function validateProfileSetupForm() {
            var ps = window._profileSetup;
            var btn = document.getElementById('profileSetupSubmitBtn');
            if (!btn) return;
            var cn = document.getElementById('profileSetup_codename');
            var codenameOk = cn && cn.value.trim() !== '';
            var ok = false;
            if (ps.currentRole === 'student') {
                var cv = document.getElementById('psClassSelect');
                var classOk = cv && cv.value && cv.value !== '';
                ok = codenameOk && classOk && ps.selectedHouse != null && ps.selectedGender != null;
            } else if (ps.currentRole === 'teacher') {
                var needsSubj = ps.selectedStaff === 'Teaching Staff';
                var sv = document.getElementById('psSubjectInput');
                var subjOk = needsSubj ? (sv && sv.value.trim() !== '') : true;
                ok = codenameOk && subjOk && ps.selectedStaff != null && ps.selectedGender != null;
            } else {
                ok = codenameOk;
            }
            btn.disabled = !ok;
        }

        async function submitProfileSetupForm(realName, uid, email) {
            var cnInput = document.getElementById('profileSetup_codename');
            var codeName = (cnInput ? cnInput.value.trim() : '') || (email ? email.split('@')[0] : '');
            if (!codeName) return showToast('Please enter a codename.', 'error');
            var ps = window._profileSetup;

            var fbUser = (firebase.auth() && firebase.auth().currentUser) ? firebase.auth().currentUser : null;
            var targetUid = uid || (fbUser ? fbUser.uid : null);
            if (!targetUid || !fbUser) {
                return showToast('User session not active. Please sign in again.', 'error');
            }

            // ────────────────────────────────────────────────────────
            // 1) CANONICAL ROLE MAPPING (UI state → canonical string)
            // ────────────────────────────────────────────────────────
            var CANONICAL_ROLES = ['student','parent','pre-admin','accounts','admin','veto-admin'];
            var assignedRole = 'student';
            if (ps.currentRole === 'student') {
                assignedRole = 'student';
            } else if (ps.currentRole === 'teacher') {
                if (ps.selectedStaff === 'Teaching Staff') assignedRole = 'pre-admin';
                else if (ps.selectedStaff === 'Accounts')    assignedRole = 'accounts';
                else if (ps.selectedStaff === 'LT')          assignedRole = 'admin';
                else { return showToast('Please select your department (Teaching Staff / Accounts / LT).', 'error'); }
            } else if (ps.currentRole === 'parent') {
                assignedRole = 'parent';
            } else {
                return showToast('Please select whether you are a Student or Teacher.', 'error');
            }
            if (CANONICAL_ROLES.indexOf(assignedRole) === -1) {
                assignedRole = 'student';
            }

            // ────────────────────────────────────────────────────────
            // 2) BUILD DATA PAYLOAD
            // ────────────────────────────────────────────────────────
            var data = { role: assignedRole, profileSetupComplete: true };
            if (ps.currentRole === 'student') {
                var classEl = document.getElementById('psClassSelect');
                var classVal = classEl ? classEl.value : '';
                if (!classVal) return showToast('Please pick a class.', 'error');
                if (!ps.selectedHouse)  return showToast('Please pick a house.', 'error');
                if (!ps.selectedGender) return showToast('Please pick a gender.', 'error');
                data.class = classVal;
                data.house = ps.selectedHouse;
                data.gender = ps.selectedGender;
            } else if (ps.currentRole === 'teacher') {
                if (!ps.selectedStaff)  return showToast('Please pick a department.', 'error');
                if (!ps.selectedGender) return showToast('Please pick a gender.', 'error');
                data.department = ps.selectedStaff;
                data.gender = ps.selectedGender;
                if (ps.selectedStaff === 'Teaching Staff') {
                    var subjEl = document.getElementById('psSubjectInput');
                    var subjVal = subjEl ? (subjEl.value || '').trim() : '';
                    if (!subjVal) return showToast('Please enter the subject you teach.', 'error');
                    data.subject = subjVal;
                }
            }

            var btn = document.getElementById('profileSetupSubmitBtn');
            if (btn) {
                btn.disabled = true;
                btn.innerHTML = '<i class="fa-solid fa-spinner fa-spin"></i> Saving…';
            }

            try {
                var userDocRef = db.collection('users').doc(targetUid);
                var existingSnap = null;
                var existingData = {};
                try { existingSnap = await userDocRef.get(); existingData = existingSnap.exists ? existingSnap.data() : {}; }
                catch (getErr) { console.warn('[PROFILE-SETUP] doc get non-fatal — will set(merge:true) anyway', getErr); }

                var fbDisplayName = fbUser ? fbUser.displayName : '';
                var fbEmail = fbUser ? fbUser.email : '';

                // Sanitize every string field so raw UI text / user input never lands raw in Firestore.
                var writePayload = {
                    uid: targetUid,
                    realName: existingData.realName || sanitizeHTML(realName) || sanitizeHTML(fbDisplayName) || sanitizeHTML(codeName),
                    codeName: sanitizeHTML(codeName),
                    email: existingData.email || sanitizeHTML(email) || sanitizeHTML(fbEmail) || '',
                    xp: (typeof existingData.xp === 'number') ? existingData.xp : 0,
                    role: assignedRole,
                    profileSetupComplete: true,
                    online: true,
                    updatedAt: firebase.firestore.FieldValue.serverTimestamp()
                };
                if (!existingData.createdAt) writePayload.createdAt = firebase.firestore.FieldValue.serverTimestamp();
                Object.keys(data).forEach(function (k) { writePayload[k] = data[k]; });

                // ────────────────────────────────────────────────────────
                // 3) FIRESTORE WRITE — set(merge:true) (creates or merges)
                // ────────────────────────────────────────────────────────
                console.log('[PROFILE-SETUP] writing user doc for uid=' + targetUid + ' with role=' + assignedRole + ', merge=true');
                await userDocRef.set(writePayload, { merge: true });

                try {
                    await syncToSupabase('users', {
                        id: targetUid,
                        real_name: writePayload.realName || null,
                        code_name: writePayload.codeName || null,
                        email: writePayload.email || null,
                        role: assignedRole,
                        xp: writePayload.xp || 0,
                        created_at: new Date().toISOString()
                    }, 'id');
                } catch (sbErr) { console.warn('[PROFILE-SETUP] Supabase sync (non-fatal)', sbErr); }

                try { logSecurityEvent('account_creation', { email: writePayload.email, role: assignedRole, method: 'google' }); }
                catch (_) {}

                window._openedProfileSetupModal = false;
                isSigningUp = false;
                closeModal();
                showToast('Profile saved — welcome to CKA Connect!', 'success');
            } catch (err) {
                console.error('[PROFILE-SETUP] save failed', err);
                showToast('Save failed: ' + (err && err.message ? err.message : String(err)), 'error');
                if (btn) {
                    btn.disabled = false;
                    btn.innerHTML = 'Retry & Continue';
                }
                try { validateProfileSetupForm && validateProfileSetupForm(); } catch (_) {}
            }
        }
        
        async function submitCodename(realName, uid, email) {
            // Legacy entry point — delegated to the in-app form controller (modal is already open via showCodenamePrompt → showProfileSetupModal,
            // so this function should normally not be called anymore. Kept for forward compatibility only.)
            submitProfileSetupForm(realName, uid, email);
        }

        // Override the new-user initial-write path so signInWithGoogle() does NOT prematurely write profileSetupComplete:false.
        // Instead, we only create the doc later inside submitProfileSetupForm() with profileSetupComplete:true + correct role.
        // (Hardcoded admin/veto bypass remains handled inside submitProfileSetupForm via existing userDoc merge.)
        // (No-op placeholder function for clarity; signInWithGoogle() no longer writes doc itself.)
        function _signupFlowNoop(){}
        
        document.getElementById('parentAuthForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            const email = document.getElementById('parentEmailInput').value.trim().toLowerCase();
            const pass = document.getElementById('parentPasswordInput').value;
            const errorDiv = document.getElementById('loginError');
            if (!email || !pass) return showToast('Please fill in all fields', 'error');
            try {
                if (isLoginMode) {
                    await auth.signInWithEmailAndPassword(email, pass);
                    logSecurityEvent('login', { email });
                } else {
                    const confirmPass = document.getElementById('parentConfirmInput').value;
                    const realName = document.getElementById('parentRealNameInput').value.trim();
                    if (pass !== confirmPass) return showToast('Passwords do not match', 'error');
                    if (pass.length < 6) return showToast('Password must be 6+ characters', 'error');
                    if (!realName) return showToast('Please enter your name', 'error');
                    
                    isSigningUp = true;
                    const userCredential = await auth.createUserWithEmailAndPassword(email, pass);
                    const userDocData = {
                        realName: sanitizeHTML(realName),
                        codeName: sanitizeHTML(realName),
                        email: sanitizeHTML(email),
                        role: 'parent',
                        xp: 0,
                        needsSpecialCode: true,
                        createdAt: firebase.firestore.FieldValue.serverTimestamp()
                    };
                    await db.collection('users').doc(userCredential.user.uid).set(userDocData);
                    syncToSupabase('users', {
                        id: userCredential.user.uid,
                        real_name: sanitizeHTML(realName),
                        code_name: sanitizeHTML(realName),
                        email: sanitizeHTML(email),
                        role: 'parent',
                        xp: 0,
                        created_at: new Date().toISOString()
                    });
                    logSecurityEvent('account_creation', { email, role: 'parent' });
                    currentUser = { uid: userCredential.user.uid, email, role: 'parent', realName, codeName: userDocData.codeName, xp: 0 };
                    setTimeout(() => { isSigningUp = false; }, 2000);
                }
            } catch (error) {
                isSigningUp = false;
                errorDiv.textContent = error.message.replace('Firebase:', '').trim();
                errorDiv.style.display = 'block';
                showToast(error.message.replace('Firebase:', '').trim(), 'error');
            }
        });
        
        // Legacy authForm listener removed (form no longer exists)
        
        function launchApp() {
            if (isAppLaunched) return;
            
            // Ensure currentUser is at least partially populated
            if (!currentUser || !currentUser.uid) {
                console.warn("Attempted to launch app without valid currentUser.uid. Retrying...");
                return;
            }
        
            isAppLaunched = true;
            
            // UI Transition first to ensure the user isn't stuck on the login screen
            playIntroThenLaunch();
        
            // Initialize services in the background
            try {
                requestNotificationPermission();
                setupGlobalListeners();
                setupPresence(currentUser.uid);
                initPeer();
                loadSystemConfigs().catch(e => console.warn('system configs init error:', e));
                if (typeof registerSystemConfigUIHook === 'function') {
                    registerSystemConfigUIHook(() => {
                        if (typeof renderVaultStats === 'function') { try { renderVaultStats(); } catch (_) {} }
                        if (typeof renderVaultTable === 'function') { try { renderVaultTable(); } catch (_) {} }
                        if (typeof refreshTuckshopProductCards === 'function') { try { refreshTuckshopProductCards(); } catch (_) {} }
                        try {
                            const settingsPage = document.getElementById('tsa-page-settings');
                            if (typeof tsaRenderSettings === 'function' && tsaIsAdminView && settingsPage && settingsPage.style.display !== 'none') {
                                try { tsaRenderSettings(); } catch (_) {}
                            }
                        } catch (_) {}
                        if (typeof vaultRefreshSystemConfigUI === 'function') { try { vaultRefreshSystemConfigUI(); } catch (_) {} }
                    });
                }
                
                if (currentUser.role === 'admin') {
                    startAutoBackupTimer();
                    triggerInitialBackup();
                }
            } catch (err) {
                console.error("App launch services error:", err);
                // We don't block the UI launch even if background services fail
            }
        }
        
        function playIntroThenLaunch() {
        const introScreen = document.getElementById('introScreen');
        const introLogo = document.getElementById('introLogo');
        const introTagline = document.getElementById('introTagline');
        const introRing = document.getElementById('introRing');
        const introVideo = document.getElementById('introVideo');
        const loginScreen = document.getElementById('loginScreen');
        const introLogoWrap = document.getElementById('introLogoWrap');
        
        introScreen.style.display = 'flex';
        loginScreen.classList.add('hidden');
        
        // Start Particle Animation
        initIntroParticles();
        
        // Phase 1: Logo & Ring Animation
        requestAnimationFrame(() => {
        introLogo.style.transition = 'opacity 0.8s ease, transform 1s cubic-bezier(0.34,1.56,0.64,1)';
        introLogo.style.opacity = '1';
        introLogo.style.transform = 'scale(1) translateY(0)';
        if (introRing) introRing.style.animation = 'introPulseRing 1.5s ease-out forwards';
        
        setTimeout(() => {
        if (introTagline) {
        introTagline.style.transition = 'opacity 0.8s ease, letter-spacing 1.2s ease-out';
        introTagline.style.opacity = '1';
        introTagline.style.color = 'rgba(255,255,255,0.8)';
        introTagline.style.letterSpacing = '4px';
        }
        }, 400);
        });
        
        // Phase 2: Transition to Video
        setTimeout(() => {
        introLogo.style.transition = 'opacity 0.5s ease, transform 0.8s ease-in';
        introLogo.style.transform = 'scale(12)';
        introLogo.style.opacity = '0';
        if (introTagline) introTagline.style.opacity = '0';
        }, 2200);
        
        setTimeout(() => {
        if (introLogoWrap) introLogoWrap.style.display = 'none';
        if (introVideo) {
        introVideo.style.display = 'block';
        introVideo.style.opacity = '1';
        introVideo.play().catch(() => finishIntro());
        introVideo.onended = () => finishIntro();
        } else {
        finishIntro();
        }
        // Safety fallback
        setTimeout(() => { if (introVideo && !introVideo.ended) finishIntro(); }, 15000);
        }, 2800);
        }
        
        function initIntroParticles() {
        const canvas = document.getElementById('introParticleCanvas');
        if (!canvas) return;
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        
        const particles = [];
        for (let i = 0; i < 50; i++) {
        particles.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        vx: (Math.random() - 0.5) * 0.5,
        vy: (Math.random() - 0.5) * 0.5,
        size: Math.random() * 2
        });
        }
        
        function animateParticles() {
        if (document.getElementById('introScreen').style.display === 'none') return;
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = 'rgba(255, 255, 255, 0.3)';
        particles.forEach(p => {
        p.x += p.vx;
        p.y += p.vy;
        if (p.x < 0 || p.x > canvas.width) p.vx *= -1;
        if (p.y < 0 || p.y > canvas.height) p.vy *= -1;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
        ctx.fill();
        });
        requestAnimationFrame(animateParticles);
        }
        animateParticles();
        }
        
        function finishIntro() {
        const introScreen = document.getElementById('introScreen');
        introScreen.style.transition = 'opacity 0.6s ease';
        introScreen.style.opacity = '0';
        setTimeout(() => {
        introScreen.style.display = 'none';
        introScreen.style.opacity = '1';
        document.getElementById('mainApp').classList.remove('hidden');
        initApp();
        }, 600);
        }
        
        let currentCommunityChatCollection = 'student-chat';
        
        function initApp() {
        const nav = document.getElementById('sidebarNav');
        // Handle all new roles with updated UI
        let items;
        if (currentUser.role === 'veto-admin') {
            items = [
                { id: 'dashboard', label: 'Analytics', emoji: '📊' },
                { id: 'manage', label: 'Feedback', emoji: '📝' },
                { id: 'announce', label: 'Announce', emoji: '📢' },
                { id: 'student-chat', label: 'Student Chat', emoji: '💬' },
                { id: 'community-chat', label: 'Community Chat', emoji: '🌐' },
                { id: 'messages', label: 'Messages', emoji: '💭' },
                { id: 'tuckshop', label: 'Tuckshop', emoji: '🛒' },
                { id: 'laundry', label: 'Laundry', emoji: '🧺' },
                { id: 'supplies', label: 'Supplies', emoji: '📦' },
                { id: 'users', label: 'Users', emoji: '👥' },
                { id: 'sync', label: 'Backup', emoji: '☁️' }
            ];
        } else if (currentUser.role === 'admin') {
            items = [
                { id: 'dashboard', label: 'Analytics', emoji: '📊' },
                { id: 'manage', label: 'Feedback', emoji: '📝' },
                { id: 'announce', label: 'Announce', emoji: '📢' },
                { id: 'community-chat', label: 'Community Chat', emoji: '🌐' },
                { id: 'messages', label: 'Messages', emoji: '💭' },
                { id: 'tuckshop', label: 'Tuckshop', emoji: '🛒' },
                { id: 'laundry', label: 'Laundry', emoji: '🧺' },
                { id: 'users', label: 'Users', emoji: '👥' },
                { id: 'sync', label: 'Backup', emoji: '☁️' }
            ];
        } else if (currentUser.role === 'accounts') {
            items = [
                { id: 'dashboard', label: 'Dashboard', emoji: '🏠' },
                { id: 'accounts', label: 'Accounts', emoji: '💼' },
                { id: 'community-chat', label: 'Community Chat', emoji: '🌐' },
                { id: 'messages', label: 'Messages', emoji: '💭' },
                { id: 'tuckshop', label: 'Tuckshop', emoji: '🛒' },
                { id: 'laundry', label: 'Laundry', emoji: '🧺' }
            ];
        } else if (currentUser.role === 'pre-admin') {
            items = [
                { id: 'dashboard', label: 'Dashboard', emoji: '🏠' },
                { id: 'announce', label: 'Announce', emoji: '📢' },
                { id: 'verified', label: 'Feedback', emoji: '✅' },
                { id: 'community-chat', label: 'Community Chat', emoji: '🌐' },
                { id: 'messages', label: 'Messages', emoji: '💭' }
            ];
        } else if (currentUser.role === 'parent') {
            items = [
                { id: 'dashboard', label: 'Dashboard', emoji: '🏠' },
                { id: 'feedback', label: 'Submit Feedback', emoji: '✍️' },
                { id: 'messages', label: 'Messages', emoji: '💭' }
            ];
        } else { // Student
            items = [
                { id: 'dashboard', label: 'Dashboard', emoji: '🏠' },
                { id: 'feedback', label: 'Submit', emoji: '✍️' },
                { id: 'student-chat', label: 'Student Chat', emoji: '💬' },
                { id: 'community-chat', label: 'Community Chat', emoji: '🌐' },
                { id: 'messages', label: 'Messages', emoji: '💭' },
                { id: 'tuckshop', label: 'Tuckshop', emoji: '🛒' },
                { id: 'laundry', label: 'Laundry', emoji: '🧺' },
                { id: 'specialcodes', label: 'Special Codes', emoji: '🔐' },
                { id: 'games', label: 'Games', emoji: '🎮' }
            ];
        }
        
        document.getElementById('sidebarNameBottom').textContent = ['admin', 'veto-admin', 'pre-admin', 'accounts'].includes(currentUser.role) ? currentUser.realName : currentUser.codeName;
        const displayRole = currentUser.role === 'veto-admin' ? 'VETO ADMIN' : currentUser.role === 'pre-admin' ? 'ADMIN' : currentUser.role === 'accounts' ? 'ACCOUNTS' : currentUser.role.toUpperCase();
        document.getElementById('sidebarRoleBottom').textContent = displayRole;
        document.getElementById('sidebarAvatarBottom').textContent = currentUser.codeName ? currentUser.codeName.charAt(0).toUpperCase() : 'A';
        
        nav.innerHTML = items.map(item => `
        <button onclick="renderView('${item.id}'); if(window.innerWidth < 1024) toggleMobileNav();"
        class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-left text-sm transition-colors"
        data-view="${item.id}">
        <span class="emoji">${item.emoji}</span>
        <span style="color: var(--text-secondary);">${item.label}</span>
        </button>
        `).join('');
        
        renderView('dashboard');
        
        // Check for special code and set timer
        checkAndPromptSpecialCode();
        // Set timer to check again every 2 hours
        setInterval(() => {
            checkAndPromptSpecialCode();
        }, 2 * 60 * 60 * 1000); // 2 hours in milliseconds
        
        document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
        closeModal(); closeAIModal(); closeCustomThemePicker(); closeDownloadModal(); closeNewChatModal();
        document.querySelectorAll('.theme-dropdown').forEach(d => d.classList.remove('active'));
        }
        if (e.ctrlKey && e.key === 'k' && currentUser.role === 'admin') {
        e.preventDefault();
        renderView('manage');
        }
        });
        }
        
        function renderView(viewId) {
            currentView = viewId;
            cleanupListeners();
            closeGamePlayer();
        document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.view === viewId);
        });
        const container = document.getElementById('contentContainer');
        container.classList.remove('view-enter');
        void container.offsetWidth;
        
        // Role-based access control
        if (currentUser.role === 'accounts' && !['dashboard', 'accounts', 'community-chat', 'messages', 'tuckshop', 'laundry'].includes(viewId)) {
            viewId = 'dashboard';
        } else if (currentUser.role === 'pre-admin' && !['dashboard', 'verified', 'messages', 'announce', 'community-chat'].includes(viewId)) {
            viewId = 'dashboard';
        } else if (currentUser.role === 'parent' && !['dashboard', 'feedback', 'messages'].includes(viewId)) {
            viewId = 'dashboard';
        } else if (currentUser.role === 'student' && !['dashboard', 'feedback', 'student-chat', 'community-chat', 'messages', 'tuckshop', 'laundry', 'specialcodes', 'games'].includes(viewId)) {
            viewId = 'dashboard';
        } else if (currentUser.role === 'admin' && !['dashboard', 'manage', 'announce', 'community-chat', 'messages', 'tuckshop', 'laundry', 'users', 'sync', 'games'].includes(viewId)) {
            viewId = 'dashboard';
        } else if (currentUser.role === 'veto-admin' && !['dashboard', 'manage', 'announce', 'student-chat', 'community-chat', 'messages', 'tuckshop', 'laundry', 'supplies', 'users', 'sync', 'games'].includes(viewId)) {
            viewId = 'dashboard';
        }
        
        if (currentUser.role === 'veto-admin') {
            switch(viewId) {
                case 'dashboard': container.innerHTML = getAdminDashboardHTML(); loadSystemConfigs && loadSystemConfigs().catch(()=>{}); initAdminChart(); loadDashboardAnnouncements(); break;
                case 'manage': container.innerHTML = getAdminManageHTML(); loadAdminFeedback(); break;
                case 'announce': container.innerHTML = getAnnounceHTML(); loadRecentAnnouncements(); break;
                case 'student-chat': container.innerHTML = getStudentCommunityHTML(); loadCommunityChat('student-chat'); break;
                case 'community-chat': container.innerHTML = getCommunityChatHTML(); loadCommunityChat('community-chat'); break;
                case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
                case 'tuckshop': 
                    container.innerHTML = getTuckshopHTML(); 
                    loadSystemConfigs && loadSystemConfigs().catch(()=>{});
                    initTuckshop();
                    loadStudentBalanceInTuckshop();
                    break;
                case 'laundry': container.innerHTML = getLaundryHTML(); break;
                case 'supplies': container.innerHTML = getSuppliesHTML(); break;
                case 'games': container.innerHTML = getGamesHTML(); break;
                case 'users': container.innerHTML = getAdminUsersHTML(); loadUserDirectory(); break;
                case 'sync': container.innerHTML = getAdminSyncHTML(); break;
                default: container.innerHTML = getAdminDashboardHTML(); loadSystemConfigs && loadSystemConfigs().catch(()=>{}); initAdminChart(); loadDashboardAnnouncements();
            }
        } else if (currentUser.role === 'admin') {
        switch(viewId) {
        case 'dashboard': container.innerHTML = getAdminDashboardHTML(); loadSystemConfigs && loadSystemConfigs().catch(()=>{}); initAdminChart(); loadDashboardAnnouncements(); break;
        case 'manage': container.innerHTML = getAdminManageHTML(); loadAdminFeedback(); break;
        case 'announce': container.innerHTML = getAnnounceHTML(); loadRecentAnnouncements(); break;
        case 'community-chat': container.innerHTML = getCommunityChatHTML(); loadCommunityChat('community-chat'); break;
        case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
        case 'tuckshop': 
                        container.innerHTML = getTuckshopHTML(); 
                        loadSystemConfigs && loadSystemConfigs().catch(()=>{});
                        initTuckshop();
                        loadStudentBalanceInTuckshop();
                        break;
        case 'laundry': container.innerHTML = getLaundryHTML(); break;
        case 'games': container.innerHTML = getGamesHTML(); break;
        case 'users': container.innerHTML = getAdminUsersHTML(); loadUserDirectory(); break;
        case 'sync': container.innerHTML = getAdminSyncHTML(); break;
        default: container.innerHTML = getAdminDashboardHTML(); initAdminChart(); loadDashboardAnnouncements();
        }
        } else if (currentUser.role === 'accounts') {
        switch(viewId) {
        case 'dashboard': container.innerHTML = getAccountsDashboardHTML(); loadSystemConfigs && loadSystemConfigs().catch(()=>{}); loadDashboardAnnouncements(); loadAccountsDashboardWidgets(); break;
        case 'accounts': container.innerHTML = getAccountsHTML(); loadSystemConfigs && loadSystemConfigs().catch(()=>{}); loadAccountsLedger(); break;
        case 'community-chat': container.innerHTML = getCommunityChatHTML(); loadCommunityChat('community-chat'); break;
        case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
        case 'tuckshop': 
                        container.innerHTML = getTuckshopHTML(); 
                        loadSystemConfigs && loadSystemConfigs().catch(()=>{});
                        initTuckshop();
                        loadStudentBalanceInTuckshop();
                        break;
        case 'laundry': container.innerHTML = getLaundryHTML(); break;
        default: container.innerHTML = getAccountsDashboardHTML(); loadDashboardAnnouncements(); loadAccountsDashboardWidgets();
        }
        } else if (currentUser.role === 'pre-admin') {
        switch(viewId) {
        case 'dashboard': container.innerHTML = getPreAdminDashboardHTML(); loadDashboardAnnouncements(); break;
        case 'announce': container.innerHTML = getAnnounceHTML(); loadRecentAnnouncements(); break;
        case 'verified': container.innerHTML = getVerifiedFeedbackHTML(); loadVerifiedFeedback(); break;
        case 'community-chat': container.innerHTML = getCommunityChatHTML(); loadCommunityChat('community-chat'); break;
        case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
        case 'games': container.innerHTML = getGamesHTML(); break;
        default: container.innerHTML = getPreAdminDashboardHTML(); loadDashboardAnnouncements();
        }
        } else if (currentUser.role === 'parent') {
        switch(viewId) {
        case 'dashboard': container.innerHTML = getParentDashboardHTML(); loadDashboardAnnouncements(); break;
        case 'feedback':
        currentFeedbackType = 'Feedback';
        container.innerHTML = getFeedbackHTML();
        break;
        case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
        default: container.innerHTML = getParentDashboardHTML(); loadDashboardAnnouncements();
        }
        } else { // Student
        switch(viewId) {
        case 'dashboard': container.innerHTML = getStudentDashboardHTML(); loadSystemConfigs && loadSystemConfigs().catch(()=>{}); loadDashboardAnnouncements(); loadStudentDashboardWidgets(); break;
        case 'feedback':
        currentFeedbackType = 'Feedback';
        container.innerHTML = getFeedbackHTML();
        break;
        case 'student-chat': container.innerHTML = getStudentCommunityHTML(); loadCommunityChat('student-chat'); break;
        case 'community-chat': container.innerHTML = getCommunityChatHTML(); loadCommunityChat('community-chat'); break;
        case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
        case 'tuckshop': 
                        container.innerHTML = getTuckshopHTML(); 
                        loadSystemConfigs && loadSystemConfigs().catch(()=>{});
                        initTuckshop();
                        loadStudentBalanceInTuckshop();
                        break;
        case 'laundry': container.innerHTML = getLaundryHTML(); break;
        case 'specialcodes': container.innerHTML = getSpecialCodesHTML(); loadSpecialCode(); break;
        case 'games': container.innerHTML = getGamesHTML(); break;
        default: container.innerHTML = getStudentDashboardHTML(); loadSystemConfigs && loadSystemConfigs().catch(()=>{}); loadDashboardAnnouncements(); loadStudentDashboardWidgets();
        }
        }
        container.classList.add('view-enter');
        }
        
        function renderTuckshop() {
            const container = document.getElementById('contentContainer');
            container.innerHTML = getTuckshopHTML();
            
            // Initialize Tuckshop JS
            setTimeout(() => {
                initTuckshop();
            }, 100);
        }
        
        function getParentDashboardHTML() {
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Welcome, ${currentUser.realName || currentUser.codeName} 👋</h1>
                <p class="text-sm mb-6" style="color: var(--text-muted);">System: <span style="color: var(--success);">● Online</span></p>
                
                <div id="dashboardAnnouncements" class="space-y-3 mb-6">
                    <!-- Announcements will be loaded here -->
                </div>

                <div class="grid sm:grid-cols-2 gap-4 mb-6">
                    <div class="glass-card p-4 rounded-xl cursor-pointer hover:border-blue-500 transition" onclick="renderView('messages')">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Messages</p>
                        <p class="text-2xl font-bold font-mono">💬</p>
                        <p class="text-[12px] mt-1" style="color: var(--text-muted);">Chat with your child's teachers</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl cursor-pointer hover:border-blue-500 transition" onclick="renderView('feedback')">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Feedback</p>
                        <p class="text-2xl font-bold font-mono">✍️</p>
                        <p class="text-[12px] mt-1" style="color: var(--text-muted);">Submit a message / issue to the school</p>
                    </div>
                </div>
            </div>`;
        }

        function getStudentDashboardHTML() {
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Welcome, ${currentUser.codeName} 👋</h1>
                <p class="text-sm mb-6" style="color: var(--text-muted);">System: <span style="color: var(--success);">● Online</span></p>
                
                <div id="dashboardAnnouncements" class="space-y-3 mb-6">
                    <!-- Announcements will be loaded here -->
                </div>
        
                <div class="grid sm:grid-cols-3 gap-4 mb-6">
                    <div class="glass-card p-4 rounded-xl cursor-pointer hover:border-blue-500 transition" onclick="renderView('messages')">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Direct Messages</p>
                        <p class="text-2xl font-bold font-mono"><span id="studentUnreadDMs">0</span><span class="text-sm font-normal ml-1 opacity-60">unread</span></p>
                        <p class="text-[11px] mt-1" style="color: var(--text-muted);"><i class="fa-solid fa-paper-plane"></i> Chat with teachers & admin</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl cursor-pointer hover:border-blue-500 transition" onclick="renderView('student-chat')">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Student Chat</p>
                        <p class="text-2xl font-bold font-mono"><span id="studentUnreadStudentChat">0</span><span class="text-sm font-normal ml-1 opacity-60">new</span></p>
                        <p class="text-[11px] mt-1" style="color: var(--text-muted);"><i class="fa-solid fa-users"></i> Latest from students</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl cursor-pointer hover:border-blue-500 transition" onclick="renderView('community-chat')">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Community Chat</p>
                        <p class="text-2xl font-bold font-mono"><span id="studentUnreadCommunityChat">0</span><span class="text-sm font-normal ml-1 opacity-60">new</span></p>
                        <p class="text-[11px] mt-1" style="color: var(--text-muted);"><i class="fa-solid fa-globe"></i> Latest from everyone</p>
                    </div>
                </div>

                <div class="glass-card p-4 rounded-xl mb-6">
                    <h3 class="font-medium mb-3 font-mono text-sm">Quick Actions</h3>
                    <div class="grid sm:grid-cols-4 gap-3">
                        <button onclick="renderView('tuckshop')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-utensils mr-1"></i> Tuckshop</button>
                        <button onclick="renderView('feedback')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-comment-dots mr-1"></i> Feedback</button>
                        <button onclick="renderView('laundry')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-shirt mr-1"></i> Laundry</button>
                        <button onclick="renderView('specialcodes')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-ticket mr-1"></i> Codes</button>
                    </div>
                </div>

                <div class="glass-card p-4 rounded-xl">
                    <h3 class="font-medium mb-3 font-mono text-sm">Account</h3>
                    <div class="space-y-2 text-[13px]" style="color: var(--text-muted);">
                        <p><i class="fa-solid fa-envelope mr-2"></i> ${currentUser.email || 'No email on file'}</p>
                        <p><i class="fa-solid fa-user mr-2"></i> Real Name: <strong style="color: var(--text);">${currentUser.realName || currentUser.codeName}</strong></p>
                        <p><i class="fa-solid fa-id-badge mr-2"></i> Code Name: <strong style="color: var(--text);">${currentUser.codeName}</strong></p>
                    </div>
                </div>
            </div>`;
        }

        function getAccountsDashboardHTML() {
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Welcome, ${currentUser.codeName} 👋</h1>
                <p class="text-sm mb-6" style="color: var(--text-muted);">Role: ACCOUNTS · System: <span style="color: var(--success);">● Online</span></p>
                
                <div id="dashboardAnnouncements" class="space-y-3 mb-6">
                    <!-- Announcements will be loaded here -->
                </div>

                <div class="grid sm:grid-cols-4 gap-4 mb-6">
                    <div class="glass-card p-4 rounded-xl">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Total Students</p>
                        <p class="text-2xl font-bold font-mono" id="accountsDashTotalStudents">—</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Total Funds Held</p>
                        <p class="text-2xl font-bold font-mono" id="accountsDashHolding">₦0</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Ledger Entries</p>
                        <p class="text-2xl font-bold font-mono" id="accountsDashLedger">—</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Low / Empty</p>
                        <p class="text-2xl font-bold font-mono" id="accountsDashLowEmpty">—</p>
                    </div>
                </div>

                <div class="glass-card p-4 rounded-xl mb-6">
                    <h3 class="font-medium mb-3 font-mono text-sm">Quick Actions</h3>
                    <div class="grid sm:grid-cols-4 gap-3">
                        <button onclick="renderView('accounts')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-users mr-1"></i> Student Accounts</button>
                        <button onclick="openVaultQuickCredit()" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-plus mr-1"></i> Quick Top-Up</button>
                        <button onclick="renderView('tuckshop')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-utensils mr-1"></i> Tuckshop / Orders</button>
                        <button onclick="exportStudentBalancesCSV()" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-file-csv mr-1"></i> Export Balances</button>
                    </div>
                </div>

                <div class="glass-card p-4 rounded-xl">
                    <h3 class="font-medium mb-3 font-mono text-sm">Recent Ledger Activity</h3>
                    <div id="accountsRecentLedger" class="space-y-2 text-[13px]" style="color: var(--text-muted);">
                        <p style="opacity:0.5;text-align:center;padding:10px 0;"><i class="fa-solid fa-sync fa-spin mr-2"></i> Loading activity…</p>
                    </div>
                </div>
            </div>`;
        }

        function getPreAdminDashboardHTML() {
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Welcome, ${currentUser.codeName} 👋</h1>
                <p class="text-sm mb-6" style="color: var(--text-muted);">Role: Pre-Admin · System: <span style="color: var(--success);">● Online</span></p>
                
                <div id="dashboardAnnouncements" class="space-y-3 mb-6">
                    <!-- Announcements will be loaded here -->
                </div>

                <div class="grid sm:grid-cols-3 gap-4 mb-6">
                    <div class="glass-card p-4 rounded-xl cursor-pointer hover:border-blue-500 transition" onclick="renderView('announce')">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Announcements</p>
                        <p class="text-2xl font-bold font-mono">📢</p>
                        <p class="text-[12px] mt-1" style="color: var(--text-muted);">Post school-wide alerts</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl cursor-pointer hover:border-blue-500 transition" onclick="renderView('verified')">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Verify Feedback</p>
                        <p class="text-2xl font-bold font-mono">✅</p>
                        <p class="text-[12px] mt-1" style="color: var(--text-muted);">Review before escalation</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl cursor-pointer hover:border-blue-500 transition" onclick="renderView('messages')">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Messages</p>
                        <p class="text-2xl font-bold font-mono">💬</p>
                        <p class="text-[12px] mt-1" style="color: var(--text-muted);">Direct chats with users</p>
                    </div>
                </div>

                <div class="glass-card p-4 rounded-xl">
                    <h3 class="font-medium mb-3 font-mono text-sm">Quick Actions</h3>
                    <div class="grid sm:grid-cols-3 gap-3">
                        <button onclick="renderView('announce')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-bullhorn mr-1"></i> New Announcement</button>
                        <button onclick="renderView('verified')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-clipboard-check mr-1"></i> Verify Feedback</button>
                        <button onclick="renderView('community-chat')" class="btn-bubble btn-bubble-primary py-2.5 rounded-full text-sm"><i class="fa-solid fa-globe mr-1"></i> Community Chat</button>
                    </div>
                </div>
            </div>`;
        }

        function getDashboardHTML() {
            // Fallback for any unknown role; mirror student layout to avoid blank screen
            return getStudentDashboardHTML();
        }

        function getAccountsHTML() {
            return `<div class="vault-wrap">
                <div class="vault-inner">

                    <!-- TOPBAR -->
                    <header class="v-topbar">
                      <div class="v-topbar-left">
                        <h2>Student Accounts</h2>
                        <p><span class="v-pulse-dot"></span>&nbsp; <span id="vaultLiveCount">Loading accounts…</span></p>
                      </div>
                      <div class="v-topbar-right">
                        <div class="v-search-box">
                          <i class="fas fa-search"></i>
                          <input type="text" id="vaultSearchInput" placeholder="Search student name or email..." oninput="vaultSearch(this.value)">
                        </div>
                        <button class="v-icon-btn" title="Export CSV" onclick="exportStudentBalancesCSV()">
                          <i class="fas fa-file-csv"></i>
                        </button>
                        <button class="v-icon-btn" title="Export Ledger" onclick="exportAccountingLedgerCSV()">
                          <i class="fas fa-download"></i>
                        </button>
                      </div>
                    </header>

                    <!-- STATS -->
                    <div class="v-stats-row" id="vaultStatsRow">
                      <div class="v-stat-card">
                        <div class="v-stat-icon green"><i class="fas fa-users"></i></div>
                        <div class="v-stat-value" id="vaultStatStudents">--</div>
                        <div class="v-stat-label">Total Students</div>
                      </div>
                      <div class="v-stat-card">
                        <div class="v-stat-icon muted"><i class="fas fa-sack-dollar"></i></div>
                        <div class="v-stat-value" id="vaultStatHolding">₦0</div>
                        <div class="v-stat-label">Total Balance Held</div>
                      </div>
                      <div class="v-stat-card">
                        <div class="v-stat-icon orange"><i class="fas fa-arrow-right-arrow-left"></i></div>
                        <div class="v-stat-value" id="vaultStatTx">--</div>
                        <div class="v-stat-label">Ledger Entries</div>
                      </div>
                      <div class="v-stat-card">
                        <div class="v-stat-icon red"><i class="fas fa-wallet"></i></div>
                        <div class="v-stat-value" id="vaultStatLow">--</div>
                        <div class="v-stat-label">Low / Empty Accounts</div>
                      </div>
                    </div>

                    <!-- SYSTEM SETTINGS (Accounts role only) -->
                    <div class="v-section-header" style="margin-top:8px;">
                      <h3><i class="fas fa-sliders"></i> System Settings</h3>
                      <div class="v-section-actions">
                        <span class="text-xs font-semibold tracking-wider uppercase" id="vaultCfgHint" style="color:var(--v-fg-dim);"></span>
                      </div>
                    </div>
                    <div class="v-stats-row" style="grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));">
                      <!-- Student Spending Limit (Tuckshop admins) -->
                      <div class="v-stat-card" style="padding:18px 20px; text-align:left; background:linear-gradient(135deg,#FFF7E6,#FFFDF6); border:1px solid #F3D9A4;">
                        <div class="flex items-start gap-3 mb-3">
                          <div class="w-10 h-10 rounded-xl flex items-center justify-center flex-shrink-0" style="background:#D4A756; color:#fff;">
                            <i class="fa-solid fa-piggy-bank text-sm"></i>
                          </div>
                          <div class="flex-1">
                            <h3 class="text-base font-bold mb-0.5" style="color:#3a2c14; font-family:'Playfair Display',serif;">Student Spending Limit</h3>
                            <p class="text-[11px] mb-0" style="color:#7a6438;">Max food order per checkout (snacks/drinks/sweets).</p>
                          </div>
                        </div>
                        <div style="display:flex; flex-direction:column; gap:10px;">
                          <div>
                            <label class="text-[10px] tracking-[0.12em] uppercase font-semibold block mb-1.5" style="color:#7a6438;">Limit per Order (₦)</label>
                            <input type="number" min="0" step="100" id="vaultCfgSpendingLimit" data-last-value="800"
                                   onkeydown="if(event.key==='Enter')vaultSaveSetting('spending');"
                                   onblur="if(this.value!==this.dataset.lastValue)vaultSaveSetting('spending');"
                                   style="width:100%; padding:10px 14px; border-radius:10px; border:1px solid #E7D5AA; background:#fff; font-size:1rem; font-weight:600; color:#3a2c14;">
                          </div>
                          <button id="vaultBtnSaveSpending" onclick="vaultSaveSetting('spending')"
                                  style="padding:11px 14px; border:0; border-radius:10px; background:#D4A756; color:#fff; font-size:12px; font-weight:600; cursor:pointer;">
                            <i class="fa-solid fa-floppy-disk mr-1.5"></i> Save Spending Limit
                          </button>
                        </div>
                      </div>
                      <!-- Default Student Balance (Accounts only) -->
                      <div class="v-stat-card" style="padding:18px 20px; text-align:left; background:linear-gradient(135deg,#ECFDF5,#F0FDF4); border:1px solid #A7F3D0;">
                        <div class="flex items-start gap-3 mb-3">
                          <div class="w-10 h-10 rounded-xl flex items-center justify-center flex-shrink-0" style="background:linear-gradient(135deg,#059669,#022c22); color:#fff;">
                            <i class="fa-solid fa-coins text-sm"></i>
                          </div>
                          <div class="flex-1">
                            <h3 class="text-base font-bold mb-0.5" style="color:#022c22; font-family:'Playfair Display',serif;">Default Student Balance</h3>
                            <p class="text-[11px] mb-0" style="color:#065f46;">Starting balance for new students + bulk reset.</p>
                          </div>
                        </div>
                        <div style="display:flex; flex-direction:column; gap:10px;">
                          <div>
                            <label class="text-[10px] tracking-[0.12em] uppercase font-semibold block mb-1.5" style="color:#065f46;">Default Balance (₦)</label>
                            <input type="number" min="0" step="1000" id="vaultCfgDefaultBalance" data-last-value="20000"
                                   onkeydown="if(event.key==='Enter')vaultSaveSetting('balance');"
                                   onblur="if(this.value!==this.dataset.lastValue)vaultSaveSetting('balance');"
                                   style="width:100%; padding:10px 14px; border-radius:10px; border:1px solid #A7F3D0; background:#fff; font-size:1rem; font-weight:600; color:#022c22;">
                          </div>
                          <button id="vaultBtnSaveBalance" onclick="vaultSaveSetting('balance')"
                                  style="padding:11px 14px; border:0; border-radius:10px; background:linear-gradient(135deg,#059669,#14532D); color:#fff; font-size:12px; font-weight:600; cursor:pointer;">
                            <i class="fa-solid fa-pen-to-square mr-1.5"></i> Save Default Balance
                          </button>
                        </div>
                      </div>
                    </div>

                    <!-- ACCOUNTS TABLE SECTION -->
                    <div class="v-section-header">
                      <h3><i class="fas fa-users"></i> All Student Accounts</h3>
                      <div class="v-section-actions">
                        <button class="v-btn v-btn-outline v-btn-sm" onclick="resetVaultFilters()"><i class="fas fa-filter"></i> Reset Filters</button>
                        <button class="v-btn v-btn-outline v-btn-sm" id="vaultBtnResetAll" onclick="resetAllStudentAccountsToDefault()"><i class="fas fa-rotate-left"></i> Reset All to Default</button>
                        <button class="v-btn v-btn-primary v-btn-sm" onclick="openVaultQuickCredit()"><i class="fas fa-plus"></i> Quick Top-Up</button>
                      </div>
                    </div>
                    <div class="v-table-container">
                      <table class="v-table">
                        <thead>
                          <tr>
                            <th onclick="vaultSort('name')">Student <span class="v-sort-icon" id="vaultSort-name"></span></th>
                            <th onclick="vaultSort('email')">Email / Code <span class="v-sort-icon" id="vaultSort-email"></span></th>
                            <th onclick="vaultSort('balance')">Balance <span class="v-sort-icon" id="vaultSort-balance"></span></th>
                            <th onclick="vaultSort('status')">Status <span class="v-sort-icon" id="vaultSort-status"></span></th>
                            <th onclick="vaultSort('lastActive')">Last Updated <span class="v-sort-icon" id="vaultSort-lastActive"></span></th>
                            <th>Actions</th>
                          </tr>
                        </thead>
                        <tbody id="vaultTableBody">
                          <tr><td colspan="6" style="text-align:center; padding:40px; color:var(--v-fg-dim);">
                            <i class="fas fa-sync fa-spin" style="font-size:24px; display:block; margin-bottom:10px; opacity:0.5;"></i>
                            Loading student accounts from CKA server…
                          </td></tr>
                        </tbody>
                      </table>
                    </div>
                </div>

                <!-- TRANSACTION PANEL OVERLAY -->
                <div class="v-panel-overlay" id="vaultPanelOverlay" onclick="closeVaultPanel()"></div>

                <!-- TRANSACTION PANEL -->
                <div class="v-transaction-panel" id="vaultTransactionPanel">
                  <div class="v-panel-header">
                    <div class="v-user-summary" id="vaultPanelUserSummary">
                      <!-- populated via JS -->
                    </div>
                    <button class="v-close-panel" onclick="closeVaultPanel()"><i class="fas fa-xmark"></i></button>
                  </div>
                  <div class="v-date-filter">
                    <label>From</label>
                    <input type="date" id="vaultDateFrom" onchange="refreshVaultPanelTx()">
                    <label>To</label>
                    <input type="date" id="vaultDateTo" onchange="refreshVaultPanelTx()">
                    <div class="v-quick-dates">
                      <button class="v-quick-date-btn v-active" onclick="setVaultQuickDate('7d', this)">7D</button>
                      <button class="v-quick-date-btn" onclick="setVaultQuickDate('30d', this)">30D</button>
                      <button class="v-quick-date-btn" onclick="setVaultQuickDate('90d', this)">90D</button>
                      <button class="v-quick-date-btn" onclick="setVaultQuickDate('all', this)">All</button>
                    </div>
                  </div>
                  <div class="v-panel-body" id="vaultTransactionList">
                    <div class="v-empty-state">
                      <i class="fas fa-receipt"></i>
                      <p>Select a student to view transactions.</p>
                    </div>
                  </div>
                </div>

                <!-- EDIT BALANCE MODAL -->
                <div class="v-modal-overlay" id="vaultEditModal" onclick="if(event.target===this)closeVaultEditModal()">
                  <div class="v-modal" onclick="event.stopPropagation()">
                    <div class="v-modal-header">
                      <h3 id="vaultEditTitle">Adjust Balance</h3>
                      <button class="v-close-panel" onclick="closeVaultEditModal()"><i class="fas fa-xmark"></i></button>
                    </div>
                    <div class="v-modal-body">
                      <div class="v-form-group">
                        <label class="v-form-label">Student</label>
                        <input type="text" class="v-form-input" id="vaultEditUserName" readonly style="opacity:0.6; cursor:default;">
                      </div>
                      <div class="v-form-group">
                        <label class="v-form-label">Current Balance</label>
                        <input type="text" class="v-form-input" id="vaultEditCurrentBal" readonly style="opacity:0.6; cursor:default;">
                      </div>
                      <div class="v-form-row">
                        <div class="v-form-group">
                          <label class="v-form-label">Transaction Type</label>
                          <select class="v-form-select" id="vaultEditType">
                            <option value="credit">➕ Credit (Add Funds)</option>
                            <option value="debit">➖ Debit (Deduct Funds)</option>
                            <option value="set">⚖️ Set Exact Balance</option>
                          </select>
                        </div>
                        <div class="v-form-group">
                          <label class="v-form-label">Amount (₦)</label>
                          <input type="number" class="v-form-input" id="vaultEditAmount" placeholder="e.g. 5000" min="0" step="1">
                        </div>
                      </div>
                      <div class="v-form-group">
                        <label class="v-form-label">Description</label>
                        <input type="text" class="v-form-input" id="vaultEditDesc" placeholder="e.g. School deposit, Cash received at tuckshop">
                      </div>
                      <div class="v-form-group">
                        <label class="v-form-label">Internal Note</label>
                        <textarea class="v-form-textarea" id="vaultEditNote" placeholder="Optional internal note / receipt reference…"></textarea>
                      </div>
                    </div>
                    <div class="v-modal-footer">
                      <button class="v-btn v-btn-outline" onclick="closeVaultEditModal()">Cancel</button>
                      <button class="v-btn v-btn-primary" onclick="submitVaultBalanceEdit()"><i class="fas fa-check"></i> Apply</button>
                    </div>
                  </div>
                </div>

                <!-- QUICK TOP-UP MODAL -->
                <div class="v-modal-overlay" id="vaultQuickModal" onclick="if(event.target===this)closeVaultQuickCredit()">
                  <div class="v-modal" onclick="event.stopPropagation()">
                    <div class="v-modal-header">
                      <h3>💵 Quick Top-Up (Bulk Credit)</h3>
                      <button class="v-close-panel" onclick="closeVaultQuickCredit()"><i class="fas fa-xmark"></i></button>
                    </div>
                    <div class="v-modal-body">
                      <form id="vaultQuickForm" onsubmit="return submitVaultQuickCredit(event)">
                        <div class="v-form-group">
                          <label class="v-form-label">Student (Name or Email)</label>
                          <input type="text" class="v-form-input" id="vaultQuickTarget" placeholder="Type to search..." list="vaultQuickList">
                          <datalist id="vaultQuickList"></datalist>
                        </div>
                        <div class="v-form-row">
                          <div class="v-form-group">
                            <label class="v-form-label">Amount (₦)</label>
                            <input type="number" class="v-form-input" id="vaultQuickAmount" placeholder="5000" min="1" step="1">
                          </div>
                          <div class="v-form-group">
                            <label class="v-form-label">Presets</label>
                            <div style="display:flex; gap:6px; flex-wrap:wrap;">
                              <button type="button" class="v-btn v-btn-outline v-btn-sm" onclick="document.getElementById('vaultQuickAmount').value=1000">+₦1k</button>
                              <button type="button" class="v-btn v-btn-outline v-btn-sm" onclick="document.getElementById('vaultQuickAmount').value=5000">+₦5k</button>
                              <button type="button" class="v-btn v-btn-outline v-btn-sm" onclick="document.getElementById('vaultQuickAmount').value=10000">+₦10k</button>
                              <button type="button" class="v-btn v-btn-outline v-btn-sm" onclick="document.getElementById('vaultQuickAmount').value=25000">+₦25k</button>
                            </div>
                          </div>
                        </div>
                        <div class="v-form-group">
                          <label class="v-form-label">Receipt / Notes</label>
                          <input type="text" class="v-form-input" id="vaultQuickNote" placeholder="Optional: receipt number, reason for top-up">
                        </div>
                      </form>
                    </div>
                    <div class="v-modal-footer">
                      <button class="v-btn v-btn-outline" onclick="closeVaultQuickCredit()">Cancel</button>
                      <button class="v-btn v-btn-primary" onclick="submitVaultQuickCredit(event)"><i class="fas fa-plus"></i> Credit Account</button>
                    </div>
                  </div>
                </div>

                <!-- VAULT TOAST CONTAINER -->
                <div class="v-toast-container" id="vaultToastContainer"></div>
            </div>`;
        }

        // ===========================================================
        // VAULTCORE ACCOUNTS SYSTEM (Firebase / Supabase Connected)
        // ===========================================================
        window.vaultSortState = { field: 'balance', asc: false };
        window.vaultSearchQuery = '';
        window.vaultSelectedUid = null;
        window.vaultEditingUid = null;
        window.vaultStudentsCache = []; // [{uid, displayName, realName, codeName, email, balance, updatedAt, avatarClass}]
        window.vaultLedgerCache = []; // [{uid, entryType, action, amount, balanceAfter, notes, timestamp, orderId}]
        window.vaultAvatarClasses = ['a','b','c','d','e'];

        function resolveStudentBalance(accountData) {
            if (!accountData) return getDefaultStudentBalance();
            const raw = Number(accountData.balance);
            if (!Number.isFinite(raw)) return getDefaultStudentBalance();
            return Math.max(0, raw);
        }

        function getStudentBalanceFromDoc(accountDoc) {
            if (!accountDoc || !accountDoc.exists) return getDefaultStudentBalance();
            return resolveStudentBalance(accountDoc.data());
        }

        // Pretty-format permission errors with a concrete fix hint.
        // If the user's email is not in the elevatedTokenEmails whitelist AND not
        // on the @ckaintl.com domain, tell them exactly where to add it so Firestore
        // rules pass without needing to rely on the user-doc role getter (which is
        // flaky in transaction write contexts for non-domain accounts).
        function vaultFmtTxError(e, operationName) {
            const msg = (e && e.message) ? e.message : String(e || 'Unknown error');
            if (!/permission|denied|insufficient|missing/i.test(msg)) {
                return `${operationName} failed: ${msg}`;
            }
            const myEmail = (currentUser && currentUser.email) ? currentUser.email.toLowerCase() : '';
            let hint = 'Check Firestore rules for elevated access.';
            if (myEmail && !myEmail.endsWith('@ckaintl.com')) {
                const inWhitelist = (elevatedTokenEmails || []).map(x => x.toLowerCase()).includes(myEmail);
                if (!inWhitelist) {
                    hint = `Firestore rules need this email whitelisted.\n\n• Add '${myEmail}' to isElevatedByToken() in firestore.rules (around line 25)\n• And add '${myEmail}' to elevatedTokenEmails in index.html\n• Then run: firebase deploy --only firestore:rules`;
                } else {
                    hint = `This email is whitelisted locally — deploy firestore.rules then refresh. (${myEmail})`;
                }
            }
            return `${operationName} permission denied. ${hint}`;
        }

        async function loadAccountsLedger() {
            // Register Escape handler (once)
            if (!window._vaultEscapeRegistered) {
                window._vaultEscapeRegistered = true;
                document.addEventListener('keydown', function(e) {
                    if (e.key === 'Escape') {
                        if (document.getElementById('vaultEditModal')?.classList.contains('v-open')) closeVaultEditModal();
                        else if (document.getElementById('vaultQuickModal')?.classList.contains('v-open')) closeVaultQuickCredit();
                        else if (document.getElementById('vaultTransactionPanel')?.classList.contains('v-open')) closeVaultPanel();
                    }
                });
            }

            const tbody = document.getElementById('vaultTableBody');
            const liveCountEl = document.getElementById('vaultLiveCount');
            if (tbody) tbody.innerHTML = `<tr><td colspan="6" style="text-align:center; padding:40px; color:var(--v-fg-dim);"><i class="fas fa-sync fa-spin" style="font-size:24px; display:block; margin-bottom:10px; opacity:0.5;"></i>Loading student accounts from CKA server…</td></tr>`;

            // Cleanup previous listener
            if (window.studentAccountsListener) window.studentAccountsListener();

            window.studentAccountsListener = db.collection('users').where('role', '==', 'student').onSnapshot(async usersSnapshot => {
                try {
                    const studentsDocs = usersSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));

                    let accountsMap = new Map();
                    try {
                        const accountsSnapshot = await db.collection('student_accounts').get();
                        accountsSnapshot.forEach(doc => accountsMap.set(doc.id, { id: doc.id, ...doc.data() }));
                    } catch (accErr) {
                        console.warn('Vault: student_accounts fetch failed, proceeding with empty balances:', accErr);
                    }

                    let ledgerList = [];
                    const ledgerQuery = db.collection('accounting_ledger_entries').orderBy('timestamp', 'desc').limit(500);
                    const ledgerSnap = await ledgerQuery.get().catch(async () => {
                        return await db.collection('accounting_ledger_entries').orderBy('createdAt', 'desc').limit(500).get().catch(() => null);
                    });
                    if (ledgerSnap) {
                        ledgerList = ledgerSnap.docs.map(d => ({ id: d.id, ...d.data() }));
                    }
                    window.vaultLedgerCache = ledgerList;

                    window.vaultStudentsCache = studentsDocs.map((s, idx) => {
                        const acct = accountsMap.get(s.id) || {};
                        const balance = resolveStudentBalance(acct);
                        const name = s.realName || s.codeName || 'Student';
                        return {
                            uid: s.id,
                            codeName: s.codeName || '',
                            realName: s.realName || '',
                            email: s.email || '',
                            displayName: name,
                            initials: (name[0] + (name.split(' ')[1] ? name.split(' ')[1][0] : (name[1] || ''))).toUpperCase(),
                            avatarClass: window.vaultAvatarClasses[(idx + (s.id.charCodeAt(0) || 0)) % window.vaultAvatarClasses.length],
                            balance: balance,
                            updatedAt: acct.updatedAt || acct.updated_at || null,
                            status: balance <= 0 ? 'empty' : (balance < 500 ? 'low' : 'active')
                        };
                    });

                    // Populate quick top-up datalist
                    const ql = document.getElementById('vaultQuickList');
                    if (ql) ql.innerHTML = window.vaultStudentsCache.map(s => `<option value="${s.displayName} — ${s.email || s.uid}"></option><option value="${s.uid}"></option>`).join('');

                    // Render
                    renderVaultStats();
                    renderVaultTable();
                    try { vaultRefreshSystemConfigUI && vaultRefreshSystemConfigUI(); } catch (e) {}

                    if (liveCountEl) liveCountEl.textContent = `Live — ${window.vaultStudentsCache.length} student accounts • Synced with Firebase`;
                } catch (err) {
                    console.error('Vault accounts load error:', err);
                    if (tbody) tbody.innerHTML = `<tr><td colspan="6" style="text-align:center; padding:40px; color:var(--v-danger);"><i class="fas fa-triangle-exclamation" style="font-size:24px; display:block; margin-bottom:10px;"></i>Connection error: ${err.message || err}<br><button class="v-btn v-btn-outline v-btn-sm mx-auto mt-3" onclick="loadAccountsLedger()">Retry</button></td></tr>`;
                    vaultToast(`⚠️ Load failed: ${err.message || err}`, 'error');
                }
            }, err => {
                console.error('Vault student accounts listener error:', err);
                if (tbody) tbody.innerHTML = `<tr><td colspan="6" style="text-align:center; padding:40px; color:var(--v-danger);">Firebase connection error. <button class="v-btn v-btn-outline v-btn-sm mx-auto mt-2" onclick="loadAccountsLedger()">Retry</button></td></tr>`;
            });
        }

        async function vaultRefreshSystemConfigUI() {
            try { await loadSystemConfigs(); } catch (e) {}
            const spendingEl = document.getElementById('vaultCfgSpendingLimit');
            const balanceEl = document.getElementById('vaultCfgDefaultBalance');
            const hintEl = document.getElementById('vaultCfgHint');
            const resetBtn = document.getElementById('vaultBtnResetAll');
            const limit = getStudentSpendingLimit();
            const bal = getDefaultStudentBalance();
            if (spendingEl && document.activeElement !== spendingEl) {
                spendingEl.value = limit;
                if (spendingEl.dataset) spendingEl.dataset.lastValue = String(limit);
            }
            if (balanceEl && document.activeElement !== balanceEl) {
                balanceEl.value = bal;
                if (balanceEl.dataset) balanceEl.dataset.lastValue = String(bal);
            }
            if (hintEl) hintEl.textContent = `Limit ₦${limit.toLocaleString()} · Default ₦${bal.toLocaleString()}`;
            if (resetBtn) {
                const icon = resetBtn.querySelector('i');
                const iconHtml = icon ? icon.outerHTML + ' ' : '';
                resetBtn.innerHTML = `${iconHtml}Reset All to ₦${bal.toLocaleString()}`;
            }
        }

        async function vaultSaveSetting(which) {
            if (!currentUser || !isAccountsOrHigher()) { vaultToast('❌ Permission denied.', 'error'); return; }
            const inputId = which === 'spending' ? 'vaultCfgSpendingLimit' : (which === 'balance' ? 'vaultCfgDefaultBalance' : null);
            const key = which === 'spending' ? 'studentSpendingLimit' : (which === 'balance' ? 'defaultStudentBalance' : null);
            const btnId = which === 'spending' ? 'vaultBtnSaveSpending' : 'vaultBtnSaveBalance';
            if (!inputId || !key) return;
            const input = document.getElementById(inputId);
            if (!input) return;
            const rawVal = input.value;
            const btn = document.getElementById(btnId);
            const orig = btn ? btn.innerHTML : null;
            if (btn) { btn.disabled = true; btn.style.opacity = '0.7'; btn.textContent = 'Saving…'; }
            try {
                const ok = await saveSystemSetting(key, rawVal);
                if (ok) {
                    vaultToast(`${which === 'spending' ? 'Spending limit' : 'Default balance'} updated ✅`, 'success');
                    try { await vaultRefreshSystemConfigUI(); } catch (e) {}
                    try { renderVaultStats(); } catch (e) {}
                    try { renderVaultTable(); } catch (e) {}
                    if (typeof refreshTuckshopProductCards === 'function') { try { refreshTuckshopProductCards(); } catch (e) {} }
                    if (typeof tsaRenderSettings === 'function') { try { await tsaRenderSettings(); } catch (e) {} }
                } else {
                    if (input.dataset && input.dataset.lastValue) input.value = input.dataset.lastValue;
                }
            } finally {
                if (btn && orig) { btn.disabled = false; btn.style.opacity = ''; btn.innerHTML = orig; }
            }
        }

        async function resetAllStudentAccountsToDefault() {
            if (!currentUser || !isAccountsOrHigher()) {
                vaultToast('❌ Permission denied (role check — need Accounts/Admin/Veto).', 'error');
                return;
            }
            try { await loadSystemConfigs(); } catch (e) {}
            const curBal = getDefaultStudentBalance();
            const confirmed = confirm(`Reset every student account balance back to ₦${curBal.toLocaleString()}?`);
            if (!confirmed) return;

            try {
                const usersSnapshot = await db.collection('users').where('role', '==', 'student').get();
                const nowTs = firebase.firestore.Timestamp.now();
                const batch = db.batch();

                usersSnapshot.forEach(studentDoc => {
                    const data = studentDoc.data() || {};
                    const accountRef = db.collection('student_accounts').doc(studentDoc.id);
                    batch.set(accountRef, {
                        uid: studentDoc.id,
                        userName: data.realName || data.codeName || studentDoc.id,
                        balance: curBal,
                        updatedAt: nowTs
                    }, { merge: true });
                });

                await batch.commit();

                try {
                    const syncedDocs = [...usersSnapshot.docs];
                    for (const studentDoc of syncedDocs) {
                        const data = studentDoc.data() || {};
                        await syncToSupabase('student_accounts', {
                            id: studentDoc.id,
                            uid: studentDoc.id,
                            userName: data.realName || data.codeName || studentDoc.id,
                            balance: curBal,
                            updatedAt: nowTs
                        }, 'id');
                    }
                } catch (syncErr) { console.warn('reset-all syncToSupabase failed:', syncErr); }

                if (window.vaultStudentsCache) {
                    window.vaultStudentsCache = window.vaultStudentsCache.map(student => ({
                        ...student,
                        balance: curBal,
                        status: 'active',
                        updatedAt: { toDate: () => new Date() }
                    }));
                    renderVaultStats();
                    renderVaultTable();
                }

                vaultToast(`✅ All student accounts reset to ₦${curBal.toLocaleString()}`, 'success');
            } catch (e) {
                console.error('Reset student balances error:', e);
                const pretty = vaultFmtTxError(e, 'Reset balances');
                vaultToast('❌ ' + pretty, 'error');
            }
        }

        // ---------------- STATS ----------------
        function renderVaultStats() {
            const list = window.vaultStudentsCache || [];
            const totalStudents = list.length;
            const totalHolding = list.reduce((s, x) => s + x.balance, 0);
            const lowOrEmpty = list.filter(s => s.balance < 500).length;
            const txCount = (window.vaultLedgerCache || []).length;
            const elStudents = document.getElementById('vaultStatStudents');
            const elHolding = document.getElementById('vaultStatHolding');
            const elTx = document.getElementById('vaultStatTx');
            const elLow = document.getElementById('vaultStatLow');
            if (elStudents) elStudents.textContent = totalStudents.toLocaleString();
            if (elHolding) elHolding.textContent = '₦' + totalHolding.toLocaleString();
            if (elTx) elTx.textContent = txCount.toLocaleString();
            if (elLow) elLow.textContent = lowOrEmpty.toLocaleString();
        }

        // ---------------- SEARCH ----------------
        function vaultSearch(value) {
            window.vaultSearchQuery = (value || '').toLowerCase().trim();
            renderVaultTable();
        }

        function resetVaultFilters() {
            window.vaultSearchQuery = '';
            window.vaultSortState = { field: 'balance', asc: false };
            const si = document.getElementById('vaultSearchInput');
            if (si) si.value = '';
            // Clear sort icons
            ['name','email','balance','status','lastActive'].forEach(f => {
                const el = document.getElementById('vaultSort-' + f);
                if (el) el.innerHTML = '';
            });
            renderVaultTable();
            vaultToast('Filters reset', 'success');
        }

        // ---------------- SORT ----------------
        function vaultSort(field) {
            if (window.vaultSortState.field === field) {
                window.vaultSortState.asc = !window.vaultSortState.asc;
            } else {
                window.vaultSortState.field = field;
                window.vaultSortState.asc = true;
            }
            // Update sort icons
            ['name','email','balance','status','lastActive'].forEach(f => {
                const el = document.getElementById('vaultSort-' + f);
                if (el) {
                    el.innerHTML = (f === window.vaultSortState.field)
                        ? (window.vaultSortState.asc ? '<i class="fas fa-caret-up"></i>' : '<i class="fas fa-caret-down"></i>')
                        : '';
                }
            });
            renderVaultTable();
        }

        function getSortedVaultStudents() {
            let list = [...(window.vaultStudentsCache || [])];
            const q = window.vaultSearchQuery;
            if (q) {
                list = list.filter(s =>
                    (s.displayName && s.displayName.toLowerCase().includes(q)) ||
                    (s.realName && s.realName.toLowerCase().includes(q)) ||
                    (s.codeName && s.codeName.toLowerCase().includes(q)) ||
                    (s.email && s.email.toLowerCase().includes(q)) ||
                    (s.uid && s.uid.toLowerCase().includes(q))
                );
            }
            const { field, asc } = window.vaultSortState;
            list.sort((a, b) => {
                let va, vb;
                switch (field) {
                    case 'name': va = a.displayName; vb = b.displayName; break;
                    case 'email': va = (a.email || a.codeName || '').toLowerCase(); vb = (b.email || b.codeName || '').toLowerCase(); break;
                    case 'balance': va = a.balance; vb = b.balance; break;
                    case 'status':
                        const ord = { empty: 0, low: 1, active: 2 };
                        va = ord[a.status] ?? 99; vb = ord[b.status] ?? 99; break;
                    case 'lastActive':
                        va = a.updatedAt ? (a.updatedAt.toDate ? a.updatedAt.toDate().getTime() : new Date(a.updatedAt).getTime()) : 0;
                        vb = b.updatedAt ? (b.updatedAt.toDate ? b.updatedAt.toDate().getTime() : new Date(b.updatedAt).getTime()) : 0;
                        break;
                    default: va = a.displayName; vb = b.displayName;
                }
                if (typeof va === 'string') return asc ? va.localeCompare(vb) : vb.localeCompare(va);
                return asc ? va - vb : vb - va;
            });
            return list;
        }

        function formatVaultDateShort(v) {
            if (!v) return 'Never';
            const d = v.toDate ? v.toDate() : new Date(v);
            if (isNaN(d)) return '—';
            const now = new Date();
            const diffDays = Math.floor((now - d) / 86400000);
            if (diffDays === 0) return 'Today';
            if (diffDays === 1) return 'Yesterday';
            if (diffDays < 7) return `${diffDays} days ago`;
            return d.toLocaleDateString(undefined, { month: 'short', day: 'numeric', year: 'numeric' });
        }

        function formatVaultDateFull(v) {
            if (!v) return 'Unknown';
            const d = v.toDate ? v.toDate() : new Date(v);
            if (isNaN(d)) return '—';
            return d.toLocaleDateString(undefined, { month: 'short', day: 'numeric', year: 'numeric' }) + ' at ' + d.toLocaleTimeString(undefined, { hour: '2-digit', minute: '2-digit' });
        }

        function toVaultLocalDateStr(iso) {
            const d = iso ? new Date(iso) : new Date();
            return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
        }

        // ---------------- TABLE RENDER ----------------
        function renderVaultTable() {
            const tbody = document.getElementById('vaultTableBody');
            if (!tbody) return;
            const list = getSortedVaultStudents();
            if (list.length === 0) {
                tbody.innerHTML = `<tr><td colspan="6" style="text-align:center; padding:40px; color:var(--v-fg-dim);"><i class="fas fa-search" style="font-size:24px; display:block; margin-bottom:10px; opacity:0.3;"></i>No students match your search.</td></tr>`;
                return;
            }
            tbody.innerHTML = list.map((s, i) => {
                const balClass = s.status === 'active' ? 'positive' : (s.status === 'low' ? 'low' : 'empty');
                const bal = (s.balance < 0 ? '-' : '') + '₦' + Math.abs(s.balance).toLocaleString();
                const selected = (s.uid === window.vaultSelectedUid) ? 'v-selected' : '';
                const sub = (s.email) ? `<div class="v-user-info">
                      <div class="v-user-name">${escapeHtml(s.displayName)}</div>
                      <div class="v-user-email">${escapeHtml(s.email)}${s.codeName && s.codeName !== s.displayName ? ` • @${escapeHtml(s.codeName)}` : ''}</div>
                    </div>` : `<div class="v-user-info">
                      <div class="v-user-name">${escapeHtml(s.displayName)}</div>
                      <div class="v-user-email">UID: ${s.uid.slice(0, 10)}…</div>
                    </div>`;
                const statusIcon = s.status === 'active' ? '<span class="v-status-badge active"><span class="dot"></span>Funded</span>'
                    : s.status === 'low' ? '<span class="v-status-badge low"><span class="dot"></span>Low</span>'
                    : '<span class="v-status-badge empty"><span class="dot"></span>Empty</span>';
                // Stagger animation restarts by overriding animation-delay via inline style
                const delay = `animation-delay: ${Math.min(i, 10) * 0.02}s`;
                return `
                    <tr class="${selected}" style="${delay}" onclick="openVaultPanel('${s.uid}')" data-uid="${s.uid}">
                      <td>
                        <div class="v-user-cell">
                          <div class="v-user-avatar ${s.avatarClass}">${s.initials || '?'}</div>
                          ${sub}
                        </div>
                      </td>
                      <td><span class="v-account-id" title="${s.uid}">${s.email ? escapeHtml(s.email) : s.uid.slice(0, 14) + '…'}</span></td>
                      <td><span class="v-balance ${balClass}">${bal}</span></td>
                      <td>${statusIcon}</td>
                      <td style="color:var(--v-fg-muted); font-size:13px;">${formatVaultDateShort(s.updatedAt)}</td>
                      <td onclick="event.stopPropagation()">
                        <div class="v-row-actions">
                          <button class="v-row-action-btn" title="Edit Balance" onclick="openVaultEditModal('${s.uid}')"><i class="fas fa-pen"></i></button>
                          <button class="v-row-action-btn" title="Transactions" onclick="openVaultPanel('${s.uid}')"><i class="fas fa-receipt"></i></button>
                          <button class="v-row-action-btn" title="Quick +₦1k" onclick="quickVaultTopUp('${s.uid}', 1000, event)"><i class="fas fa-plus"></i></button>
                        </div>
                      </td>
                    </tr>`;
            }).join('');
        }

        function escapeHtml(str) {
            return (str || '').replace(/[&<>"']/g, c => ({ '&':'&amp;', '<':'&lt;', '>':'&gt;', '"':'&quot;', "'":'&#39;' }[c]));
        }

        // ---------------- VAULT PANEL (Transaction history) ----------------
        function openVaultPanel(uid) {
            window.vaultSelectedUid = uid;
            const student = window.vaultStudentsCache.find(s => s.uid === uid);
            if (!student) { vaultToast('Student not found locally — refresh the page', 'error'); return; }

            // Header summary
            const summaryEl = document.getElementById('vaultPanelUserSummary');
            if (summaryEl) {
                const bal = (student.balance < 0 ? '-' : '') + '₦' + Math.abs(student.balance).toLocaleString();
                summaryEl.innerHTML = `
                    <div class="v-avatar-lg v-user-avatar ${student.avatarClass}">${student.initials || '?'}</div>
                    <div class="v-details">
                      <h3>${escapeHtml(student.displayName)}</h3>
                      <div class="v-acc-id">${student.email ? escapeHtml(student.email) : 'UID: ' + student.uid.slice(0, 12) + '…'}</div>
                      <div class="v-current-bal">${bal}</div>
                    </div>`;
            }
            // Date range default: 7 days
            const now = new Date();
            const weekAgo = new Date(now.getTime() - 7 * 86400000);
            const df = document.getElementById('vaultDateFrom');
            const dt = document.getElementById('vaultDateTo');
            if (df) df.value = toVaultLocalDateStr(weekAgo.toISOString());
            if (dt) dt.value = toVaultLocalDateStr(now.toISOString());
            document.querySelectorAll('.v-quick-date-btn').forEach(b => b.classList.remove('v-active'));
            document.querySelector('.v-quick-date-btn')?.classList.add('v-active');

            refreshVaultPanelTx();
            document.getElementById('vaultPanelOverlay')?.classList.add('v-open');
            document.getElementById('vaultTransactionPanel')?.classList.add('v-open');
            renderVaultTable();
        }

        function closeVaultPanel() {
            document.getElementById('vaultPanelOverlay')?.classList.remove('v-open');
            document.getElementById('vaultTransactionPanel')?.classList.remove('v-open');
            window.vaultSelectedUid = null;
            renderVaultTable();
        }

        function setVaultQuickDate(range, btn) {
            document.querySelectorAll('.v-quick-date-btn').forEach(b => b.classList.remove('v-active'));
            btn?.classList.add('v-active');
            const now = new Date();
            document.getElementById('vaultDateTo').value = toVaultLocalDateStr(now.toISOString());
            if (range === 'all') {
                document.getElementById('vaultDateFrom').value = '';
            } else {
                const days = range === '7d' ? 7 : range === '30d' ? 30 : 90;
                document.getElementById('vaultDateFrom').value = toVaultLocalDateStr(new Date(now.getTime() - days * 86400000).toISOString());
            }
            refreshVaultPanelTx();
        }

        async function refreshVaultPanelTx() {
            const uid = window.vaultSelectedUid;
            const container = document.getElementById('vaultTransactionList');
            if (!uid || !container) return;
            container.innerHTML = `<div class="v-empty-state"><i class="fas fa-sync fa-spin"></i><p>Loading transactions…</p></div>`;

            const fromVal = document.getElementById('vaultDateFrom')?.value;
            const toVal = document.getElementById('vaultDateTo')?.value;
            const fromDate = fromVal ? new Date(fromVal + 'T00:00:00') : null;
            const toDate = toVal ? new Date(toVal + 'T23:59:59') : null;

            let list = (window.vaultLedgerCache || []).filter(e => e.uid === uid);
            // Supplement with fresh query if Firestore is connected
            try {
                let snap = null;
                const primaryRef = db.collection('accounting_ledger_entries').where('uid', '==', uid).orderBy('timestamp', 'desc').limit(200);
                snap = await primaryRef.get().catch(async () => {
                    const fallbackRef = db.collection('accounting_ledger_entries').where('uid', '==', uid).orderBy('createdAt', 'desc').limit(200);
                    return await fallbackRef.get().catch(() => null);
                });
                if (snap) {
                    list = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                    // Merge cache to avoid double-fetching later
                    const mergedMap = new Map();
                    [...list, ...(window.vaultLedgerCache || [])].forEach(e => mergedMap.set(e.id || Math.random(), e));
                    window.vaultLedgerCache = Array.from(mergedMap.values());
                }
            } catch (e) { /* use cache */ }

            // Filter by dates
            list = list.filter(e => {
                const t = e.timestamp ? (e.timestamp.toDate ? e.timestamp.toDate() : new Date(e.timestamp)) : new Date(0);
                if (fromDate && t < fromDate) return false;
                if (toDate && t > toDate) return false;
                return true;
            });
            // Sort descending
            list.sort((a, b) => {
                const ta = a.timestamp ? (a.timestamp.toDate ? a.timestamp.toDate() : new Date(a.timestamp)).getTime() : 0;
                const tb = b.timestamp ? (b.timestamp.toDate ? b.timestamp.toDate() : new Date(b.timestamp)).getTime() : 0;
                return tb - ta;
            });

            if (list.length === 0) {
                container.innerHTML = `<div class="v-empty-state"><i class="fas fa-receipt"></i><p>No transactions found in this period.</p></div>`;
                return;
            }

            container.innerHTML = list.map(entry => {
                const action = entry.action || entry.entryType || '';
                const isDebit = (action || '').toLowerCase().includes('debit') || (entry.entryType || '').toLowerCase().includes('purchase');
                const isAdjust = (action || '').toLowerCase().includes('adjust') || (entry.entryType || '').toLowerCase().includes('adjust');
                const iconClass = isAdjust ? 'adjustment' : (isDebit ? 'debit' : 'credit');
                const icon = isDebit ? 'fa-arrow-up' : (isAdjust ? 'fa-sliders' : 'fa-arrow-down');
                const sign = isDebit ? '-' : '+';
                const amtClass = isDebit ? 'debit' : 'credit';
                const amount = Number(entry.amount || entry.debitAmount || entry.creditAmount || 0);
                const balAfter = '₦' + Number(entry.balanceAfter || entry.studentBalanceAfter || 0).toLocaleString();
                return `
                    <div class="v-tx-item">
                      <div class="v-tx-icon ${iconClass}"><i class="fas ${icon}"></i></div>
                      <div class="v-tx-details">
                        <div class="v-tx-desc">${escapeHtml(entry.entryType || entry.action || 'Transaction')}${entry.orderId ? ` <span class="v-account-id">(#${escapeHtml(entry.orderId.slice(-6))})</span>` : ''}</div>
                        <div class="v-tx-meta">
                          <span>${formatVaultDateFull(entry.timestamp || entry.createdAt || entry.date)}</span>
                          <span>Bal: ${balAfter}</span>
                        </div>
                        <div class="v-tx-meta" style="margin-top:0;">${escapeHtml((entry.notes || entry.description || '').toString().slice(0, 140) || '—')}</div>
                      </div>
                      <div class="v-tx-amount ${amtClass}">${sign}₦${amount.toLocaleString()}</div>
                    </div>`;
            }).join('');
        }

        // ---------------- EDIT BALANCE MODAL ----------------
        function openVaultEditModal(uid) {
            window.vaultEditingUid = uid;
            const student = window.vaultStudentsCache.find(s => s.uid === uid);
            if (!student) { vaultToast('Student not in cache, wait for refresh.', 'error'); return; }
            document.getElementById('vaultEditTitle').textContent = 'Adjust Account Balance';
            document.getElementById('vaultEditUserName').value = student.displayName;
            document.getElementById('vaultEditCurrentBal').value = '₦' + student.balance.toLocaleString();
            document.getElementById('vaultEditType').value = 'credit';
            document.getElementById('vaultEditAmount').value = '';
            document.getElementById('vaultEditDesc').value = '';
            document.getElementById('vaultEditNote').value = '';
            document.getElementById('vaultEditModal').classList.add('v-open');
        }

        function closeVaultEditModal() {
            document.getElementById('vaultEditModal')?.classList.remove('v-open');
            window.vaultEditingUid = null;
        }

        async function submitVaultBalanceEdit() {
            const uid = window.vaultEditingUid;
            if (!uid) return;
            if (!currentUser || !isAccountsOrHigher()) {
                vaultToast('❌ Permission denied (role check — need Accounts/Admin/Veto).', 'error');
                return;
            }
            const type = document.getElementById('vaultEditType').value;
            const rawAmt = document.getElementById('vaultEditAmount').value;
            const desc = document.getElementById('vaultEditDesc').value.trim();
            const note = document.getElementById('vaultEditNote').value.trim();
            const amount = Number(rawAmt);
            if (isNaN(amount) || amount < 0) { vaultToast('Enter a valid non-negative amount.', 'error'); return; }

            const student = window.vaultStudentsCache.find(s => s.uid === uid);
            if (!student) return;

            try {
                const displayName = student.displayName;
                const accountRef = db.collection('student_accounts').doc(uid);
                const entryRef = db.collection('accounting_ledger_entries').doc(`vault-${Date.now()}-${Math.random().toString(36).slice(2, 8)}`);

                await db.runTransaction(async tx => {
                    const nowTs = firebase.firestore.Timestamp.now();
                    const acct = await tx.get(accountRef);
                    const oldBal = acct.exists ? Number(acct.data().balance || 0) : 0;
                    let newBal;
                    let actionLabel;
                    let entryType;
                    let txAmount;
                    if (type === 'credit') {
                        newBal = oldBal + amount;
                        actionLabel = 'Credit';
                        entryType = desc || 'Manual Credit (Top-Up)';
                        txAmount = amount;
                    } else if (type === 'debit') {
                        newBal = oldBal - amount;
                        if (newBal < 0) throw new Error('Deduction would result in negative balance.');
                        actionLabel = 'Debit';
                        entryType = desc || 'Manual Debit (Deduction)';
                        txAmount = amount;
                    } else {
                        newBal = amount;
                        actionLabel = newBal >= oldBal ? 'Credit' : 'Debit';
                        entryType = desc || 'Balance Adjustment';
                        txAmount = Math.abs(newBal - oldBal);
                    }

                    tx.set(accountRef, {
                        uid: uid,
                        userName: displayName,
                        balance: newBal,
                        updatedAt: nowTs
                    }, { merge: true });

                    tx.set(entryRef, {
                        uid: uid,
                        userName: displayName,
                        entryType: entryType,
                        action: actionLabel,
                        amount: txAmount,
                        balanceAfter: newBal,
                        notes: `${note || 'Adjustment'} • By ${currentUser.realName || currentUser.codeName || currentUser.email || 'Accounts'} (${currentUser.role}) • Was ₦${oldBal.toLocaleString()} → ₦${newBal.toLocaleString()}`,
                        debitAccount: actionLabel === 'Debit' ? 'Student Account' : 'Adjustment / Expense',
                        creditAccount: actionLabel === 'Credit' ? 'Student Account' : 'Cash / Revenue',
                        timestamp: nowTs,
                        createdAt: nowTs
                    });
                });

                try {
                    const entryId = entryRef.id;
                    const acctSnap = await accountRef.get();
                    const acctData = acctSnap.exists ? { id: acctSnap.id, ...acctSnap.data() } : { id: uid, uid, userName: displayName };
                    const entrySnap = await entryRef.get();
                    const entryData = entrySnap.exists ? { id: entryId, ...entrySnap.data() } : null;
                    await syncToSupabase('student_accounts', acctData, 'id');
                    if (entryData) await syncToSupabase('accounting_ledger_entries', entryData, 'id');
                } catch (syncErr) { console.warn('vault-edit post-tx sync failed:', syncErr); }

                closeVaultEditModal();
                vaultToast(`✅ Balance updated for ${displayName}`, 'success');
                // Refresh cache locally to avoid stale UI
                const idx = window.vaultStudentsCache.findIndex(s => s.uid === uid);
                if (idx >= 0) {
                    const st = window.vaultStudentsCache[idx];
                    const recomputeBal = st.balance;
                    const type2 = type;
                    if (type2 === 'credit') st.balance = recomputeBal + amount;
                    else if (type2 === 'debit') st.balance = recomputeBal - amount;
                    else st.balance = amount;
                    st.status = st.balance <= 0 ? 'empty' : (st.balance < 500 ? 'low' : 'active');
                    st.updatedAt = { toDate: () => new Date() };
                    window.vaultStudentsCache[idx] = { ...st };
                    renderVaultStats();
                    renderVaultTable();
                    // Also update panel if open
                    if (window.vaultSelectedUid === uid) refreshVaultPanelTx();
                }
            } catch (e) {
                console.error('Vault edit submit error:', e);
                const pretty = vaultFmtTxError(e, 'Balance edit');
                vaultToast('❌ ' + pretty, 'error');
                // Also surface to browser console as an alertable string so admins can copy-paste
                console.warn('[Vault] Detailed hint for permission fix:', pretty);
            }
        }

        // ---------------- QUICK TOP-UP ----------------
        function openVaultQuickCredit() {
            document.getElementById('vaultQuickTarget').value = '';
            document.getElementById('vaultQuickAmount').value = '';
            document.getElementById('vaultQuickNote').value = '';
            document.getElementById('vaultQuickModal').classList.add('v-open');
        }
        function closeVaultQuickCredit() {
            document.getElementById('vaultQuickModal')?.classList.remove('v-open');
        }

        async function submitVaultQuickCredit(e) {
            if (e && e.preventDefault) e.preventDefault();
            if (!currentUser || !isAccountsOrHigher()) {
                vaultToast('❌ Permission denied (role check — need Accounts/Admin/Veto).', 'error');
                return false;
            }
            const target = document.getElementById('vaultQuickTarget').value.trim();
            const amount = Number(document.getElementById('vaultQuickAmount').value);
            const note = document.getElementById('vaultQuickNote').value.trim();
            if (!target) { vaultToast('Enter a student name, email, or UID.', 'error'); return false; }
            if (isNaN(amount) || amount <= 0) { vaultToast('Enter a valid positive amount.', 'error'); return false; }

            // Find match — handles:
            //   • exact uid / email / name / codename
            //   • datalist full value ("Name — email/uid") with em-dash separator
            //   • starts-with / includes on name/email/codeName
            const lowT = target.toLowerCase();
            const splitCandidates = [lowT];
            // If user picked from <datalist>, value will be "Name — emailOrUid" — split it
            [/\s*—\s*/, /\s+-\s+/, /,\s*/].forEach(re => {
                if (re.test(lowT)) {
                    lowT.split(re).map(p => p.trim()).filter(Boolean).forEach(p => splitCandidates.push(p));
                }
            });
            // Helper to check a single value against all candidates
            const matchesAny = (val) => {
                if (!val) return false;
                const low = String(val).toLowerCase();
                return splitCandidates.some(cand => cand && (low === cand || low.startsWith(cand) || low.includes(cand)));
            };
            const student = window.vaultStudentsCache.find(s =>
                s.uid === target ||
                (s.codeName && s.codeName.toLowerCase() === lowT) ||
                matchesAny(s.displayName) ||
                matchesAny(s.email) ||
                matchesAny(s.codeName)
            ) || window.vaultStudentsCache.find(s => {
                // Fuzzy fallback: any field substring match
                const uidMatch = s.uid && s.uid.toLowerCase().includes(lowT);
                const nameMatch = s.displayName && String(s.displayName).toLowerCase().includes(lowT);
                const emailMatch = s.email && String(s.email).toLowerCase().includes(lowT);
                const codeMatch = s.codeName && String(s.codeName).toLowerCase().includes(lowT);
                return uidMatch || nameMatch || emailMatch || codeMatch;
            });
            if (!student) { vaultToast('Student not found. Pick one from the dropdown or type the full name.', 'error'); return false; }

            try {
                const uid = student.uid;
                const displayName = student.displayName;
                const accountRef = db.collection('student_accounts').doc(uid);
                const entryRef = db.collection('accounting_ledger_entries').doc(`qtk-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`);
                await db.runTransaction(async tx => {
                    const nowTs = firebase.firestore.Timestamp.now();
                    const acct = await tx.get(accountRef);
                    const oldBal = acct.exists ? Number(acct.data().balance || 0) : 0;
                    const newBal = oldBal + amount;
                    tx.set(accountRef, {
                        uid, userName: displayName, balance: newBal,
                        updatedAt: nowTs
                    }, { merge: true });
                    tx.set(entryRef, {
                        uid, userName: displayName,
                        entryType: 'Quick Top-Up', action: 'Credit',
                        amount: amount, balanceAfter: newBal,
                        notes: `${note || 'Cash / Receipt deposit'} • By ${currentUser.realName || currentUser.codeName || 'Accounts'} (${currentUser.role}) • Was ₦${oldBal.toLocaleString()} → ₦${newBal.toLocaleString()}`,
                        debitAccount: 'Cash / Bank', creditAccount: 'Student Account',
                        timestamp: nowTs,
                        createdAt: nowTs
                    });
                });

                try {
                    const entryId = entryRef.id;
                    const acctSnap = await accountRef.get();
                    const acctData = acctSnap.exists ? { id: acctSnap.id, ...acctSnap.data() } : { id: uid, uid, userName: displayName };
                    const entrySnap = await entryRef.get();
                    const entryData = entrySnap.exists ? { id: entryId, ...entrySnap.data() } : null;
                    await syncToSupabase('student_accounts', acctData, 'id');
                    if (entryData) await syncToSupabase('accounting_ledger_entries', entryData, 'id');
                } catch (syncErr) { console.warn('quick-topup-cash sync failed:', syncErr); }

                // Local refresh
                const idx = window.vaultStudentsCache.findIndex(s => s.uid === student.uid);
                if (idx >= 0) {
                    window.vaultStudentsCache[idx].balance += amount;
                    window.vaultStudentsCache[idx].status = window.vaultStudentsCache[idx].balance <= 0 ? 'empty' : (window.vaultStudentsCache[idx].balance < 500 ? 'low' : 'active');
                    window.vaultStudentsCache[idx].updatedAt = { toDate: () => new Date() };
                }
                renderVaultStats();
                renderVaultTable();
                closeVaultQuickCredit();
                vaultToast(`✅ Added ₦${amount.toLocaleString()} to ${displayName}`, 'success');
            } catch (e) {
                console.error('Quick top-up error:', e);
                const pretty = vaultFmtTxError(e, 'Quick Top-Up');
                vaultToast('❌ ' + pretty, 'error');
                console.warn('[Vault] Detailed hint for permission fix:', pretty);
            }
            return false;
        }

        async function quickVaultTopUp(uid, amount, ev) {
            if (ev) { ev.stopPropagation(); ev.preventDefault(); }
            if (!currentUser || !isAccountsOrHigher()) {
                vaultToast('❌ Permission denied (role check — need Accounts/Admin/Veto).', 'error'); return;
            }
            const amt = Number(amount);
            if (amt <= 0) return;
            const student = window.vaultStudentsCache.find(s => s.uid === uid);
            if (!student) return;
            try {
                const accountRef = db.collection('student_accounts').doc(uid);
                const entryRef = db.collection('accounting_ledger_entries').doc(`qtb-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`);
                await db.runTransaction(async tx => {
                    const nowTs = firebase.firestore.Timestamp.now();
                    const acct = await tx.get(accountRef);
                    const oldBal = acct.exists ? Number(acct.data().balance || 0) : 0;
                    const newBal = oldBal + amt;
                    tx.set(accountRef, {
                        uid, userName: student.displayName, balance: newBal,
                        updatedAt: nowTs
                    }, { merge: true });
                    tx.set(entryRef, {
                        uid, userName: student.displayName,
                        entryType: '1-Click Top-Up', action: 'Credit',
                        amount: amt, balanceAfter: newBal,
                        notes: `Quick Top-Up +₦${amt.toLocaleString()} • By ${currentUser.realName || currentUser.codeName || 'Accounts'} (${currentUser.role}) • Was ₦${oldBal.toLocaleString()} → ₦${newBal.toLocaleString()}`,
                        debitAccount: 'Cash / Bank', creditAccount: 'Student Account',
                        timestamp: nowTs,
                        createdAt: nowTs
                    });
                });

                try {
                    const entryId = entryRef.id;
                    const acctSnap = await accountRef.get();
                    const acctData = acctSnap.exists ? { id: acctSnap.id, ...acctSnap.data() } : { id: uid, uid, userName: student.displayName };
                    const entrySnap = await entryRef.get();
                    const entryData = entrySnap.exists ? { id: entryId, ...entrySnap.data() } : null;
                    await syncToSupabase('student_accounts', acctData, 'id');
                    if (entryData) await syncToSupabase('accounting_ledger_entries', entryData, 'id');
                } catch (syncErr) { console.warn('quick-topup-inline sync failed:', syncErr); }

                const idx = window.vaultStudentsCache.findIndex(s => s.uid === uid);
                if (idx >= 0) {
                    window.vaultStudentsCache[idx].balance += amt;
                    window.vaultStudentsCache[idx].status = window.vaultStudentsCache[idx].balance <= 0 ? 'empty' : (window.vaultStudentsCache[idx].balance < 500 ? 'low' : 'active');
                    window.vaultStudentsCache[idx].updatedAt = { toDate: () => new Date() };
                }
                renderVaultStats();
                renderVaultTable();
                if (window.vaultSelectedUid === uid) {
                    // Refresh panel header
                    const updated = window.vaultStudentsCache.find(s => s.uid === uid);
                    const summaryEl = document.getElementById('vaultPanelUserSummary');
                    if (updated && summaryEl) {
                        summaryEl.querySelector('.v-current-bal').textContent = (updated.balance < 0 ? '-' : '') + '₦' + Math.abs(updated.balance).toLocaleString();
                    }
                    refreshVaultPanelTx();
                }
                vaultToast(`✅ +₦${amt.toLocaleString()} → ${student.displayName}`, 'success');
            } catch (e) {
                console.error('Quick top-up inline error:', e);
                const pretty = vaultFmtTxError(e, '1-Click Top-Up');
                vaultToast('❌ ' + pretty, 'error');
                console.warn('[Vault] Detailed hint for permission fix:', pretty);
            }
        }

        // ---------------- VAULT TOAST ----------------
        function vaultToast(message, type = 'success') {
            const container = document.getElementById('vaultToastContainer');
            if (!container) {
                // fallback to app showToast
                try { showToast(message, type === 'error' ? 'error' : 'success'); } catch {}
                return;
            }
            const toast = document.createElement('div');
            toast.className = `v-toast v-${type}`;
            toast.innerHTML = `<i class="fas ${type === 'success' ? 'fa-circle-check' : 'fa-circle-exclamation'}"></i> ${message}`;
            container.appendChild(toast);
            setTimeout(() => {
                toast.classList.add('v-removing');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        async function loadStudentBalanceOnDashboard() {
            if (!currentUser || !currentUser.uid) return;
            const dashEl = document.getElementById('studentBalanceDash');
            const dashHint = document.getElementById('studentBalanceDashHint');
            if (!dashEl) return;
            try {
                if (window.balanceDashboardListener) window.balanceDashboardListener();
                window.balanceDashboardListener = db.collection('student_accounts').doc(currentUser.uid).onSnapshot(doc => {
                    const bal = getStudentBalanceFromDoc(doc);
                    dashEl.textContent = '₦' + bal.toLocaleString();
                    if (!doc.exists) {
                        dashEl.style.color = 'var(--text-muted)';
                        try { loadSystemConfigs && loadSystemConfigs(); } catch (e) {}
                        const defaultBal = Number.isFinite(getDefaultStudentBalance && getDefaultStudentBalance()) ? getDefaultStudentBalance() : 20000;
                        if (dashHint) dashHint.innerHTML = `<span style="color: var(--text-muted);">Default balance: ₦${defaultBal.toLocaleString()}</span>`;
                        return;
                    }
                    if (bal <= 0) {
                        dashEl.style.color = 'var(--danger)';
                        if (dashHint) dashHint.innerHTML = '<span style="color: var(--danger);">⚠️ Empty — Please ask Accounts to top up</span>';
                    } else if (bal < 500) {
                        dashEl.style.color = 'var(--warning, #f59e0b)';
                        if (dashHint) dashHint.innerHTML = '<span style="color: var(--warning, #f59e0b);">Low balance</span>';
                    } else {
                        dashEl.style.color = 'var(--success)';
                        if (dashHint) dashHint.innerHTML = 'For purchases and canteen items';
                    }
                }, (err) => {
                    console.warn('Balance dashboard load error (listener):', err);
                    dashEl.textContent = '₦0';
                    if (dashHint) dashHint.innerHTML = '<span style="color: var(--danger);">⚠️ Balance unavailable</span>';
                    showToast('Balance load failed: ' + (err.message || err.code || 'unknown'), 'error');
                });
            } catch (e) {
                console.warn('Balance dashboard load error (sync):', e);
                dashEl.textContent = '₦0';
            }
        }

        async function loadStudentBalanceInTuckshop() {
            // Students no longer see tuckshop balance UI. Keep function as no-op
            // to avoid any callers breaking. Balance validation still runs server-side
            // inside commitTuckshopOrder().
        }

        async function loadStudentDashboardWidgets() {
            const dmEl = document.getElementById('studentUnreadDMs');
            const studentChatEl = document.getElementById('studentUnreadStudentChat');
            const communityChatEl = document.getElementById('studentUnreadCommunityChat');
            if (dmEl) dmEl.textContent = '—';
            if (studentChatEl) studentChatEl.textContent = '—';
            if (communityChatEl) communityChatEl.textContent = '—';

            try {
                if (window.studentDashChatsListener) window.studentDashChatsListener();
                window.studentDashChatsListener = db.collection('chats')
                    .where('participants', 'array-contains', currentUser.uid)
                    .onSnapshot(snap => {
                        const chats = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                        let totalUnreadDMs = 0;
                        chats.forEach(c => {
                            const unread = Number(c.unreadCount || 0);
                            if (Number.isFinite(unread)) totalUnreadDMs += unread;
                        });
                        if (dmEl) dmEl.textContent = totalUnreadDMs.toLocaleString();
                    }, err => { console.warn('DM unread listener error:', err); if (dmEl) dmEl.textContent = '0'; });
            } catch (e) {
                console.warn('DM unread load error:', e);
                if (dmEl) dmEl.textContent = '0';
            }

            const countPublicNew = async (chatKey, roomId, targetEl) => {
                const since = Date.now() - (24 * 60 * 60 * 1000);
                const sinceTs = firebase.firestore.Timestamp.fromMillis(since);
                try {
                    const col = await db.collection('chat')
                        .where('chatRoom', '==', roomId)
                        .where('timestamp', '>=', sinceTs)
                        .get().catch(() => null);
                    if (col && col.size != null && targetEl) targetEl.textContent = col.size.toLocaleString();
                } catch (e) {
                    if (targetEl) targetEl.textContent = '0';
                }
            };
            if (studentChatEl) countPublicNew('student', 'student-chat', studentChatEl);
            if (communityChatEl) countPublicNew('community', 'community-chat', communityChatEl);
        }

        async function loadAccountsDashboardWidgets() {
            const elStudents = document.getElementById('accountsDashTotalStudents');
            const elHolding = document.getElementById('accountsDashHolding');
            const elLedger = document.getElementById('accountsDashLedger');
            const elLow = document.getElementById('accountsDashLowEmpty');
            const elRecent = document.getElementById('accountsRecentLedger');

            const setDash = (v, el, prefix='') => { if (el) el.textContent = prefix + (v == null ? '—' : (typeof v === 'number' ? v.toLocaleString() : v)); };

            try {
                const [studentsSnap, accountsSnap, ledgerSnap] = await Promise.all([
                    db.collection('users').where('role', 'in', ['student', 'Student']).get().catch(() => null),
                    db.collection('student_accounts').get().catch(() => null),
                    db.collection('accounting_ledger_entries').orderBy('createdAt', 'desc').limit(8).get().catch(() => null)
                ]);

                const accountsMap = new Map();
                if (accountsSnap) accountsSnap.docs.forEach(d => accountsMap.set(d.id, d.data()));
                const students = studentsSnap ? studentsSnap.docs.map(d => ({ uid: d.id, ...d.data() })) : [];

                let totalHolding = 0;
                let lowEmpty = 0;
                students.forEach(s => {
                    const acct = accountsMap.get(s.uid) || {};
                    const bal = Number(acct.balance);
                    const finalBal = Number.isFinite(bal) ? bal : getDefaultStudentBalance();
                    totalHolding += finalBal;
                    if (finalBal < 500) lowEmpty++;
                });

                setDash(students.length, elStudents);
                setDash(totalHolding, elHolding, '₦');
                setDash(ledgerSnap ? ledgerSnap.size : null, elLedger);
                setDash(lowEmpty, elLow);

                if (elRecent && ledgerSnap && !ledgerSnap.empty) {
                    const userNames = new Map();
                    students.forEach(s => userNames.set(s.uid, s.realName || s.codeName || s.email || s.uid));
                    elRecent.innerHTML = ledgerSnap.docs.map(d => {
                        const data = d.data() || {};
                        const uid = data.uid || d.id;
                        const who = userNames.get(uid) || data.userName || uid.slice(0, 8);
                        const amt = Number(data.amount || 0);
                        const prefix = amt >= 0 ? '+' : '';
                        const color = amt >= 0 ? 'color: #16a34a;' : 'color: #dc2626;';
                        let desc = (data.entryType || data.action || 'Ledger entry');
                        if (data.notes) desc += ` · ${data.notes}`;
                        const ts = data.createdAt || data.timestamp;
                        const when = ts && ts.toDate ? ts.toDate() : (ts ? new Date(ts) : null);
                        const timeStr = when ? when.toLocaleString() : '';
                        return `<div class="flex items-start justify-between gap-3 p-2 rounded-lg border" style="border-color: var(--border);">
                            <div class="min-w-0">
                                <div class="text-[13px] truncate"><strong style="color: var(--text);">${who}</strong> — <span class="opacity-75">${desc}</span></div>
                                ${timeStr ? `<div class="text-[11px] opacity-50 mt-0.5">${timeStr}</div>` : ''}
                            </div>
                            <div class="text-sm font-mono font-bold whitespace-nowrap" style="${color}">${prefix}₦${Math.abs(amt).toLocaleString()}</div>
                        </div>`;
                    }).join('');
                } else if (elRecent) {
                    elRecent.innerHTML = `<p style="opacity:0.5;text-align:center;padding:10px 0;">No ledger entries yet. Start by topping up a student's balance.</p>`;
                }
            } catch (e) {
                console.error('Accounts dashboard widget error:', e);
                setDash(null, elStudents);
                setDash(null, elHolding, '₦');
                setDash(null, elLedger);
                setDash(null, elLow);
                if (elRecent) elRecent.innerHTML = `<p style="opacity:0.5;text-align:center;padding:10px 0;">Failed to load ledger activity.</p>`;
            }
        }

        function exportStudentBalancesCSV() {
            const list = window.vaultStudentsCache || [];
            if (list.length === 0) {
                vaultToast('No student data to export yet.', 'error');
                return;
            }
            const rows = list.map(s => ({
                UID: s.uid,
                Name: s.displayName,
                Email: s.email || '',
                CodeName: s.codeName || '',
                Balance: s.balance,
                Status: s.status === 'active' ? 'Funded' : s.status === 'low' ? 'Low' : 'Empty'
            }));
            try {
                downloadCSV('student-account-balances.csv', ['UID', 'Name', 'Email', 'CodeName', 'Balance', 'Status'], rows);
                vaultToast('✅ Student balances exported', 'success');
            } catch (e) {
                console.error('Export error:', e);
                vaultToast('❌ Export failed', 'error');
            }
        }

        async function findUserByIdentifier(identifier) {
            identifier = identifier.trim();
            const maybeUid = identifier;
            if (!maybeUid) return null;

            const userDoc = await db.collection('users').doc(maybeUid).get();
            if (userDoc.exists) return { uid: userDoc.id, ...userDoc.data() };

            const queryByCode = await db.collection('users').where('codeName', '==', identifier).limit(1).get();
            if (!queryByCode.empty) return { uid: queryByCode.docs[0].id, ...queryByCode.docs[0].data() };

            const queryByReal = await db.collection('users').where('realName', '==', identifier).limit(1).get();
            if (!queryByReal.empty) return { uid: queryByReal.docs[0].id, ...queryByReal.docs[0].data() };

            return null;
        }

        function downloadCSV(filename, headers, rows) {
            const csv = [headers.join(','), ...rows.map(row => headers.map(header => {
                const value = row[header] == null ? '' : row[header].toString().replace(/"/g, '""');
                return `"${value}"`;
            }).join(','))].join('\r\n');
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const link = document.createElement('a');
            link.href = URL.createObjectURL(blob);
            link.setAttribute('download', filename);
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(link.href);
        }

        function exportAccountingLedgerCSV() {
            const rows = []; 
            const table = document.getElementById('accountsLedgerTable');
            if (table) {
                Array.from(table.querySelectorAll('tr')).forEach(row => {
                    const cells = row.querySelectorAll('td');
                    if (cells.length === 6) {
                        rows.push({
                            Date: cells[0].innerText.trim(),
                            Student: cells[1].innerText.trim(),
                            Type: cells[2].innerText.trim(),
                            Amount: cells[3].innerText.trim().replace(/[^0-9]/g, ''),
                            Balance: cells[4].innerText.trim().replace(/[^0-9]/g, ''),
                            Note: cells[5].innerText.trim()
                        });
                    }
                });
            }
            if (rows.length === 0) {
                showToast('No ledger entries available to export.', 'error');
                return;
            }
            downloadCSV('accounts-ledger.csv', ['Date', 'Student', 'Type', 'Amount', 'Balance', 'Note'], rows);
        }

        function exportTuckshopOrdersCSV() {
            if (!tuckshopOrders || tuckshopOrders.length === 0) {
                showToast('No purchases available to export.', 'error');
                return;
            }
            const rows = tuckshopOrders.map(order => ({
                OrderID: order.id,
                Client: order.clientName || order.userId,
                Total: order.total,
                Status: order.status,
                Date: order.date,
                Items: order.items
            }));
            downloadCSV('tuckshop-orders.csv', ['OrderID', 'Client', 'Total', 'Status', 'Date', 'Items'], rows);
        }

        // ================================================================
        // CKA LAUNDRY INTEGRATION ENGINE
        // ================================================================

        const LAUNDRY_IMAGES = {
            1: 'https://z-cdn-media.chatglm.cn/files/ee9fe156-7bc2-471a-b63b-b267ebc98c43.png?auth_key=1885003686-0802286d7bfb4ad7b27d95e13bb34df8-0-e01cf384a14629e60cbe32e9896b8250',
            2: 'https://z-cdn-media.chatglm.cn/files/8e28daff-6a83-414b-acc7-38f50beaf9a9.png?auth_key=1885004589-e036e208316c48bdb30131a79eb9327e-0-da10e3f042e39a44215adb9023242b3d',
            3: 'https://z-cdn-media.chatglm.cn/files/6f99564f-c2ff-445d-8ec0-4e4a6febd684.png?auth_key=1885004589-e559a89ba9d64e7f9db6796d454978f8-0-4358e40fb759725e765d6a672d99842b'
        };

        function getLaundryItemSVG(id) {
            const svgs = {
                5: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><pattern id="tieStripes5" patternUnits="userSpaceOnUse" width="6" height="6" patternTransform="rotate(45)"><rect width="3" height="6" fill="#2d8a4e"/><rect x="3" width="3" height="6" fill="#c4a76c"/></pattern></defs><g transform="translate(30,8)"><path d="M44,10 L50,10 L52,18 L48,18 L42,18Z" fill="#145530" stroke="#0e3a20" stroke-width=".5"/><ellipse cx="50" cy="12" rx="14" ry="3" fill="#145530" stroke="#0e3a20" stroke-width=".5" opacity=".6"/><path d="M42,18 L46,80 L50,130 L54,80 L58,18Z" fill="url(#tieStripes5)" stroke="#0e3a20" stroke-width=".5"/><path d="M46,80 L50,130 L54,80" fill="#145530"/></g></svg>`,
                6: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><linearGradient id="tieG6" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#2d8a4e"/><stop offset="50%" stop-color="#1a6b3a"/><stop offset="100%" stop-color="#0e4a25"/></linearGradient></defs><g transform="translate(30,8)"><path d="M44,10 L56,10 L54,18 L46,18Z" fill="#1a6b3a" stroke="#0e4a25" stroke-width=".5"/><ellipse cx="50" cy="12" rx="14" ry="3" fill="#1a6b3a" stroke="#0e4a25" stroke-width=".5" opacity=".6"/><path d="M46,18 L48,80 L50,130 L52,80 L54,18Z" fill="url(#tieG6)" stroke="#0e4a25" stroke-width=".5"/></g></svg>`,
                8: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><linearGradient id="towG8" x1="0" y1="0" x2="1" y2=".5"><stop offset="0%" stop-color="#f5f5f5"/><stop offset="40%" stop-color="#e8e8e8"/><stop offset="100%" stop-color="#d0d0d0"/></linearGradient></defs><g transform="translate(10,20)"><rect x="5" y="80" width="80" height="22" rx="3" fill="url(#towG8)" stroke="#bbb" stroke-width=".5"/><rect x="8" y="58" width="76" height="22" rx="3" fill="url(#towG8)" stroke="#bbb" stroke-width=".5"/><rect x="12" y="36" width="70" height="22" rx="3" fill="url(#towG8)" stroke="#bbb" stroke-width=".5"/><rect x="35" y="44" width="14" height="6" rx="1" fill="#2d8a4e" opacity=".3"/></g></svg>`,
                9: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><linearGradient id="bedG9" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#2d8a4e"/><stop offset="100%" stop-color="#0e3a20"/></linearGradient></defs><g transform="translate(10,30)"><rect x="0" y="20" width="100" height="70" rx="5" fill="url(#bedG9)" opacity=".8"/><path d="M0,50 Q50,30 100,50" fill="none" stroke="#fff" stroke-width="2" opacity=".3"/></g></svg>`,
                10: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><linearGradient id="pillG10" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#f5f5f5"/><stop offset="100%" stop-color="#a3a3a3"/></linearGradient></defs><g transform="translate(20,40) rotate(15)"><rect x="0" y="0" width="80" height="60" rx="15" fill="url(#pillG10)"/><rect x="10" y="10" width="60" height="40" rx="10" fill="none" stroke="#000" stroke-width="1" opacity=".1"/></g></svg>`,
                11: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><linearGradient id="duvG11" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#8B0000"/><stop offset="100%" stop-color="#400000"/></linearGradient></defs><g transform="translate(5,30)"><path d="M10,40 Q60,10 110,40 L110,90 L10,90 Z" fill="url(#duvG11)"/><path d="M10,40 Q60,10 110,40" fill="none" stroke="#fff" stroke-width="2" opacity=".2"/></g></svg>`,
                12: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><linearGradient id="trG12" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#1a1a1a"/><stop offset="100%" stop-color="#000"/></linearGradient></defs><g transform="translate(30,10)"><path d="M20,0 L40,0 L45,120 L35,120 L30,40 L25,120 L15,120 Z" fill="url(#trG12)"/></g></svg>`,
                13: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><linearGradient id="skG13" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#8B0000"/><stop offset="100%" stop-color="#400000"/></linearGradient></defs><g transform="translate(20,20)"><path d="M20,0 L60,0 L80,110 L0,110 Z" fill="url(#skG13)"/></g></svg>`,
                14: `<svg viewBox="0 0 120 150" width="120" height="150" style="filter:drop-shadow(0 8px 16px rgba(0,0,0,.4))"><defs><linearGradient id="blzG14" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#1a1a1a"/><stop offset="100%" stop-color="#000"/></linearGradient></defs><g transform="translate(20,10)"><path d="M10,10 L40,0 L50,20 L60,0 L90,10 L90,130 L10,130 Z M50,20 L50,130" fill="url(#blzG14)"/><circle cx="45" cy="50" r="3" fill="#fff" opacity=".5"/><circle cx="45" cy="70" r="3" fill="#fff" opacity=".5"/></g></svg>`
            };
            return svgs[id] || '';
        }

        function getLaundryItemVisual(id, isThumb) {
            if (LAUNDRY_IMAGES[id]) {
                const style = isThumb
                    ? 'width:36px;height:36px;object-fit:contain;filter:drop-shadow(0 2px 4px rgba(0,0,0,.3))'
                    : 'max-height:180px;width:auto;object-fit:contain;filter:drop-shadow(0 10px 20px rgba(0,0,0,.5));transition:filter .3s';
                return `<img src="${LAUNDRY_IMAGES[id]}" style="${style}" onerror="this.outerHTML=getLaundryItemSVG(${id})">`;
            }
            if (isThumb) return getLaundryItemSVG(id).replace('width="120" height="150"', 'width="28" height="34"');
            return getLaundryItemSVG(id);
        }

        const laundryItems = [
            { id:1, name:'House Wear Tops',   cat:'house',   care:'Wash & Fold',     icon:'lucide:shirt' },
            { id:2, name:'Chinos',            cat:'house',   care:'Wash & Iron',     icon:'lucide:scissors' },
            { id:3, name:'School Uniform Shirt', cat:'uniform', care:'Wash & Iron',  icon:'lucide:shirt' },
            { id:5, name:'Formal Wear Tie',   cat:'formal',  care:'Dry Clean',      icon:'lucide:tie' },
            { id:6, name:'Normal Tie',        cat:'formal',  care:'Press Only',     icon:'lucide:tie' },
            { id:8, name:'Towels',            cat:'others',  care:'Wash & Fold',     icon:'lucide:bath' },
            { id:9, name:'Bedsheet',          cat:'bedding', care:'Wash & Fold',     icon:'lucide:bed' },
            { id:10, name:'Pillowcase',       cat:'bedding', care:'Wash & Fold',     icon:'lucide:cloud' },
            { id:11, name:'Duvet',            cat:'bedding', care:'Wash & Dry',      icon:'lucide:bed-double' },
            { id:12, name:'Trousers',         cat:'uniform', care:'Wash & Iron',     icon:'lucide:user' },
            { id:13, name:'Skirts',           cat:'uniform', care:'Wash & Iron',     icon:'lucide:user' },
            { id:14, name:'Blazers',          cat:'uniform', care:'Dry Clean',       icon:'lucide:briefcase' }
        ];

        const laundryCategoryColors = {
            uniform: { bg:'rgba(139,0,0,.1)',  bd:'rgba(139,0,0,.2)',  tx:'#ef4444' },
            house:   { bg:'rgba(59,130,246,.1)', bd:'rgba(59,130,246,.2)', tx:'#3b82f6' },
            formal:  { bg:'rgba(168,85,247,.1)', bd:'rgba(168,85,247,.2)', tx:'#a855f7' },
            bedding: { bg:'rgba(34,197,94,.1)',  bd:'rgba(34,197,94,.2)',  tx:'#22c55e' },
            others:  { bg:'rgba(234,179,8,.1)', bd:'rgba(234,179,8,.2)',  tx:'#eab308' }
        };
        const laundryCategoryLabels = { uniform:'Uniform', house:'House Wear', formal:'Formal', bedding:'Bedding', others:'Others' };

        let laundryCart = {}; 
        let laundryAdminListener = null;

        function isLaundryAdminUser() {
            if (!currentUser || !currentUser.role) return false;
            return ['accounts', 'admin', 'veto-admin', 'pre-admin'].includes(currentUser.role);
        }

        function getLaundryHTML() {
            const hasLaundryId = !!(currentUser && currentUser.laundryId);
            const userLaundryId = currentUser ? (currentUser.laundryId || '') : '';
            const isAdmin = isLaundryAdminUser();
            const userName = currentUser ? (currentUser.realName || currentUser.codeName || 'User') : 'User';

            setTimeout(() => {
                if (hasLaundryId) {
                    renderLaundryItems('all');
                    updateLaundryBadge();
                    updateLaundryCart();
                }
            }, 100);

            return `
            <div class="laundry-app-container">
                <!-- Top Nav / Header for Laundry -->
                <div class="flex items-center justify-between p-4 mb-6 glass-card rounded-2xl flex-wrap gap-4" style="background: rgba(15,15,15,0.85); border: 1px solid var(--border);">
                    <div class="flex items-center gap-3">
                        <div class="glow-dot"></div>
                        <span class="text-sm font-bold font-mono tracking-widest uppercase" style="color: var(--text-primary);">CKA LAUNDRY</span>
                    </div>
                    <div class="flex items-center gap-3 flex-wrap">
                        <!-- Laundry ID Badge -->
                        <div class="flex items-center gap-2 px-3 py-1.5 rounded-full" style="background:rgba(139,0,0,0.15); border:1px solid rgba(139,0,0,0.3)">
                            <iconify-icon icon="lucide:hash" width="12" style="color:#ef4444"></iconify-icon>
                            <span class="text-xs font-mono font-bold text-red-400" id="laundryDashNumber">${userLaundryId ? userLaundryId : 'NO LAUNDRY ID'}</span>
                        </div>
                        
                        <!-- User Name Badge -->
                        <div class="flex items-center gap-2 px-3 py-1.5 rounded-full" style="background:var(--bg-secondary); border:1px solid var(--border)">
                            <iconify-icon icon="lucide:user" width="12" style="color:#a3a3a3"></iconify-icon>
                            <span class="text-xs font-medium text-white">${sanitizeHTML(userName)}</span>
                        </div>

                        <!-- Cart / Bag Button -->
                        <div class="relative">
                            <button onclick="toggleLaundryCartDrawer()" class="w-10 h-10 rounded-full flex items-center justify-center transition-all" style="background:var(--bg-secondary); border:1px solid var(--border); cursor:pointer; color:var(--text-primary)" title="View Laundry Bag">
                                <iconify-icon icon="lucide:shopping-bag" width="16"></iconify-icon>
                            </button>
                            <div class="cart-badge" id="laundryCartBadge">0</div>
                        </div>

                        <!-- ADMIN PANEL BUTTON (in between User Name / Cart and Logout - ONLY for Laundry Admins) -->
                        ${isAdmin ? `
                        <button onclick="openLaundryAdminModal()" class="w-10 h-10 rounded-full flex items-center justify-center transition-all hover:scale-105" style="background:rgba(139,0,0,0.25); border:1px solid rgba(139,0,0,0.5); cursor:pointer; color:#ef4444" title="Laundry Admin Panel">
                            <iconify-icon icon="lucide:shield-check" width="18"></iconify-icon>
                        </button>
                        ` : ''}

                        <!-- Track Order Button -->
                        <button onclick="openLaundryTrackModal()" class="btn-icon" title="Track Order">
                            <iconify-icon icon="lucide:search" width="14"></iconify-icon>
                        </button>
                    </div>
                </div>

                <!-- Fresh User Setup Container (NO LANDING PAGE - moves straight to Laundry ID for fresh users) -->
                <div id="laundrySetupContainer" class="${hasLaundryId ? 'hidden' : ''} glass-card p-8 rounded-2xl max-w-lg mx-auto text-center my-8">
                    <div class="w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4" style="background:rgba(139,0,0,0.15); border:1px solid rgba(139,0,0,0.3)">
                        <iconify-icon icon="lucide:hash" width="32" style="color:#ef4444"></iconify-icon>
                    </div>
                    <h2 class="text-2xl font-bold font-mono mb-2">Get Your Laundry ID</h2>
                    <p class="text-sm mb-6" style="color: var(--text-muted);">Generate your unique sequential laundry number to start submitting items for cleaning.</p>
                    
                    <div class="number-display mb-6" id="laundryNumberDisplay">
                        <span id="laundryNumberText" style="color:#a0a0a0; font-size:24px;">— — — —</span>
                    </div>

                    <button onclick="generateAndSaveLaundryID()" class="btn-primary w-full py-3 rounded-full font-medium" id="laundryGenerateBtn">
                        <iconify-icon icon="lucide:sparkles" width="14" style="margin-right:6px;vertical-align:middle"></iconify-icon>Generate Laundry ID
                    </button>
                </div>

                <!-- Main Laundry Interface -->
                <div id="laundryMainInterface" class="${hasLaundryId ? '' : 'hidden'}">
                    <div class="mb-6 flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                        <div>
                            <h2 class="text-3xl font-bold font-mono tracking-tight text-gradient mb-1">Laundry Items</h2>
                            <p class="text-sm" style="color: var(--text-muted);">Select the items and adjust the quantity you'd like us to clean.</p>
                        </div>
                    </div>

                    <!-- Category Filters -->
                    <div class="flex flex-wrap gap-2.5 mb-6" id="laundryCategoryFilters">
                        <button class="category-filter active" onclick="filterLaundryCategory('all', this)">All</button>
                        <button class="category-filter" onclick="filterLaundryCategory('uniform', this)">Uniforms</button>
                        <button class="category-filter" onclick="filterLaundryCategory('house', this)">House Wear</button>
                        <button class="category-filter" onclick="filterLaundryCategory('formal', this)">Formal</button>
                        <button class="category-filter" onclick="filterLaundryCategory('bedding', this)">Bedding</button>
                        <button class="category-filter" onclick="filterLaundryCategory('others', this)">Others</button>
                    </div>

                    <!-- Items Grid -->
                    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-5" id="laundryGrid"></div>

                    <!-- Laundry Bag Summary -->
                    <div class="mt-8 glass-card p-6 rounded-2xl" id="laundryCartSummary" style="display:none;">
                        <div class="flex items-center justify-between mb-4 pb-3 border-b" style="border-color: var(--border);">
                            <h3 class="text-lg font-bold font-mono">Your Laundry Bag 🧺</h3>
                            <button onclick="clearLaundryCart()" class="text-xs uppercase tracking-wider text-red-400 hover:underline">Clear All</button>
                        </div>
                        <div id="laundryCartItems" class="space-y-3"></div>
                        <div class="mt-6 pt-4 border-t flex items-center justify-between" style="border-color: var(--border);">
                            <span class="text-sm" style="color: var(--text-muted);">Total Items</span>
                            <span class="text-xl font-bold font-mono" id="laundryCartTotal">0</span>
                        </div>
                        <button onclick="submitLaundryOrder()" class="btn-primary w-full mt-6 py-3 rounded-full font-medium" id="laundrySubmitBtn">
                            <iconify-icon icon="lucide:send" width="14" style="margin-right:6px;vertical-align:middle"></iconify-icon>Submit for Cleaning
                        </button>
                    </div>
                </div>
            </div>`;
        }

        async function generateAndSaveLaundryID() {
            if (!currentUser || !currentUser.uid) return showToast('User session not active.', 'error');
            
            const display = document.getElementById('laundryNumberText');
            const btn = document.getElementById('laundryGenerateBtn');
            if (btn) { btn.disabled = true; btn.style.opacity = '.5'; }
            if (display) { display.classList.add('scrambling'); }
            
            const interval = setInterval(() => {
                if (display) {
                    display.textContent = 'CKA-' + Math.floor(1000 + Math.random() * 9000);
                    display.style.color = '#a3a3a3';
                }
            }, 80);

            try {
                const configRef = db.collection('system_configs').doc('laundry');
                let counter = 1;
                try {
                    const doc = await configRef.get();
                    if (doc.exists && doc.data().counter) {
                        counter = doc.data().counter + 1;
                    }
                } catch (_) {}

                const newLaundryId = `CKA-${String(counter).padStart(4, '0')}`;

                setTimeout(async () => {
                    clearInterval(interval);
                    
                    await db.collection('users').doc(currentUser.uid).set({
                        laundryId: newLaundryId,
                        updatedAt: firebase.firestore.FieldValue.serverTimestamp()
                    }, { merge: true });

                    configRef.set({ counter: counter, updatedAt: firebase.firestore.FieldValue.serverTimestamp() }, { merge: true }).catch(() => {});

                    currentUser.laundryId = newLaundryId;

                    if (display) {
                        display.textContent = newLaundryId;
                        display.style.color = '#fff';
                        display.classList.remove('scrambling');
                    }

                    showToast(`Laundry ID ${newLaundryId} generated!`, 'success');

                    setTimeout(() => {
                        document.getElementById('laundrySetupContainer').classList.add('hidden');
                        document.getElementById('laundryMainInterface').classList.remove('hidden');
                        document.getElementById('laundryDashNumber').textContent = `# ${newLaundryId}`;
                        renderLaundryItems('all');
                    }, 600);
                }, 1200);

            } catch (err) {
                clearInterval(interval);
                console.error('Laundry ID generation error:', err);
                showToast('Could not generate Laundry ID: ' + err.message, 'error');
                if (btn) { btn.disabled = false; btn.style.opacity = '1'; }
            }
        }

        function renderLaundryItems(category) {
            const grid = document.getElementById('laundryGrid');
            if (!grid) return;
            const filtered = category === 'all' ? laundryItems : laundryItems.filter(i => i.cat === category);
            grid.innerHTML = filtered.map(item => {
                const c = laundryCategoryColors[item.cat];
                const qty = laundryCart[item.id] || 0;
                const hasImg = LAUNDRY_IMAGES[item.id];
                const h = hasImg ? '220px' : '200px';
                return `
                    <div class="laundry-item-card">
                        <div class="item-visual" style="height:${h}">
                            ${getLaundryItemVisual(item.id)}
                            <div class="absolute top-3 left-3">
                                <span class="category-tag" style="background:${c.bg};border:1px solid ${c.bd};color:${c.tx}">
                                    <iconify-icon icon="${item.icon}" width="10" style="vertical-align:middle"></iconify-icon>
                                    ${laundryCategoryLabels[item.cat]}
                                </span>
                            </div>
                        </div>
                        <div class="p-4 flex flex-col flex-grow">
                            <h4 class="text-sm font-medium mb-1 text-white">${item.name}</h4>
                            <p class="text-xs text-neutral-400 font-light mb-3">
                                <iconify-icon icon="lucide:sparkles" width="10" style="vertical-align:middle;margin-right:4px"></iconify-icon>${item.care}
                            </p>
                            <div class="qty-control mt-auto">
                                <button class="qty-btn" onclick="updateLaundryQty(${item.id}, -1)">
                                    <iconify-icon icon="lucide:minus" width="14"></iconify-icon>
                                </button>
                                <span class="qty-display" id="laundry-qty-${item.id}">${qty}</span>
                                <button class="qty-btn" onclick="updateLaundryQty(${item.id}, 1)">
                                    <iconify-icon icon="lucide:plus" width="14"></iconify-icon>
                                </button>
                            </div>
                        </div>
                    </div>`;
            }).join('');
        }

        function filterLaundryCategory(cat, btn) {
            document.querySelectorAll('#laundryCategoryFilters .category-filter').forEach(f => f.classList.remove('active'));
            if (btn) btn.classList.add('active');
            renderLaundryItems(cat);
        }

        function updateLaundryQty(id, delta) {
            const currentQty = laundryCart[id] || 0;
            const newQty = Math.max(0, currentQty + delta); 
            
            if (newQty === 0) {
                delete laundryCart[id];
            } else {
                laundryCart[id] = newQty;
            }

            const qtyEl = document.getElementById(`laundry-qty-${id}`);
            if (qtyEl) qtyEl.textContent = newQty;

            updateLaundryBadge();
            updateLaundryCart();
        }

        function updateLaundryBadge() {
            const b = document.getElementById('laundryCartBadge');
            if (!b) return;
            const count = Object.values(laundryCart).reduce((a, b) => a + b, 0);
            b.textContent = count;
            b.classList.toggle('visible', count > 0);
        }

        function updateLaundryCart() {
            const summary = document.getElementById('laundryCartSummary');
            const list = document.getElementById('laundryCartItems');
            const total = document.getElementById('laundryCartTotal');
            if (!summary || !list || !total) return;

            const itemIds = Object.keys(laundryCart);
            if (!itemIds.length) { 
                summary.style.display = 'none'; 
                return; 
            }
            
            summary.style.display = 'block';
            const data = laundryItems.filter(i => itemIds.includes(String(i.id)));
            list.innerHTML = data.map(item => {
                const c = laundryCategoryColors[item.cat];
                return `
                    <div class="flex items-center justify-between py-2" style="border-bottom:1px solid rgba(255,255,255,.04)">
                        <div class="flex items-center gap-3">
                            <div class="cart-thumb">${getLaundryItemVisual(item.id, true)}</div>
                            <div>
                                <span class="text-sm font-medium text-white">${item.name}</span>
                                <span class="category-tag ml-2" style="background:${c.bg};border:1px solid ${c.bd};color:${c.tx};font-size:9px;padding:2px 8px">${laundryCategoryLabels[item.cat]}</span>
                            </div>
                        </div>
                        <div class="flex items-center gap-3">
                            <div class="qty-control" style="padding:2px; transform:scale(0.85); transform-origin:right center">
                                <button class="qty-btn" style="width:24px;height:24px" onclick="updateLaundryQty(${item.id}, -1)">
                                    <iconify-icon icon="lucide:minus" width="12"></iconify-icon>
                                </button>
                                <span class="qty-display" style="font-size:12px">${laundryCart[item.id]}</span>
                                <button class="qty-btn" style="width:24px;height:24px" onclick="updateLaundryQty(${item.id}, 1)">
                                    <iconify-icon icon="lucide:plus" width="12"></iconify-icon>
                                </button>
                            </div>
                        </div>
                    </div>`;
            }).join('');
            
            const totalCount = Object.values(laundryCart).reduce((a, b) => a + b, 0);
            total.textContent = totalCount;
        }

        function toggleLaundryCartDrawer() {
            const summary = document.getElementById('laundryCartSummary');
            if (!summary) return;
            if (summary.style.display === 'none' || !summary.style.display) {
                updateLaundryCart();
                if (Object.keys(laundryCart).length > 0) {
                    summary.scrollIntoView({ behavior: 'smooth' });
                } else {
                    showToast('Your Laundry Bag is empty.', 'info');
                }
            } else {
                summary.style.display = 'none';
            }
        }

        function clearLaundryCart() {
            laundryCart = {};
            updateLaundryBadge();
            updateLaundryCart();
            renderLaundryItems('all');
        }

        async function submitLaundryOrder() {
            const itemIds = Object.keys(laundryCart);
            if (!itemIds.length) return showToast('Please select items to submit.', 'error');
            if (!currentUser || !currentUser.uid) return showToast('User session missing.', 'error');

            const btn = document.getElementById('laundrySubmitBtn');
            if (btn) {
                btn.innerHTML = '<iconify-icon icon="lucide:loader-2" width="14" style="vertical-align:middle;margin-right:4px;animation:spin-icon 1s linear infinite"></iconify-icon> Submitting...';
                btn.disabled = true;
            }

            const orderId = 'ORD-' + Date.now();
            const laundryId = currentUser.laundryId || 'CKA-0000';
            const userName = currentUser.realName || currentUser.codeName || 'Student';

            const orderPayload = {
                orderId: orderId,
                userId: currentUser.uid,
                userEmail: currentUser.email || '',
                laundryId: laundryId,
                name: userName,
                role: currentUser.role || 'student',
                items: laundryItems.filter(i => laundryCart[i.id]).map(i => ({
                    id: i.id,
                    name: i.name,
                    cat: i.cat,
                    care: i.care,
                    qty: laundryCart[i.id]
                })),
                totalItems: Object.values(laundryCart).reduce((a, b) => a + b, 0),
                status: 'Pending',
                createdAt: firebase.firestore.FieldValue.serverTimestamp(),
                timestamp: new Date().toLocaleString()
            };

            try {
                await db.collection('laundry_orders').doc(orderId).set(orderPayload);
                
                try {
                    await syncToSupabase('laundry_orders', {
                        id: orderId,
                        user_id: currentUser.uid,
                        laundry_id: laundryId,
                        name: userName,
                        total_items: orderPayload.totalItems,
                        status: 'Pending',
                        created_at: new Date().toISOString()
                    }, 'id');
                } catch (_) {}

                laundryCart = {};
                updateLaundryBadge();
                updateLaundryCart();
                renderLaundryItems('all');

                showToast('Laundry order submitted successfully!', 'success');

                const summary = document.getElementById('laundryCartSummary');
                if (summary) {
                    summary.innerHTML = `
                        <div class="text-center py-6">
                            <div class="w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4" style="background:rgba(139,0,0,.15);border:1px solid rgba(139,0,0,.3)">
                                <iconify-icon icon="lucide:check-circle" width="32" style="color:#ef4444"></iconify-icon>
                            </div>
                            <h3 class="text-xl font-bold font-mono mb-2 text-white">Order Submitted!</h3>
                            <p class="text-sm mb-1 text-neutral-400">Laundry ID: <span style="color:#ef4444;font-weight:600">${laundryId}</span></p>
                            <p class="text-sm mb-4 text-neutral-400">Name: <span style="color:#fff;font-weight:600">${userName}</span></p>
                            <button onclick="updateLaundryCart()" class="btn-bubble px-6 py-2 text-xs uppercase tracking-wider mt-4">Done</button>
                        </div>`;
                }
            } catch (err) {
                console.error('Laundry order submission failed:', err);
                showToast('Order failed: ' + err.message, 'error');
                if (btn) {
                    btn.disabled = false;
                    btn.innerHTML = 'Submit for Cleaning';
                }
            }
        }

        function openLaundryAdminModal() {
            if (!isLaundryAdminUser()) return showToast('Access denied: Laundry Admin required.', 'error');
            
            let overlay = document.getElementById('laundryAdminOverlay');
            if (!overlay) {
                overlay = document.createElement('div');
                overlay.id = 'laundryAdminOverlay';
                overlay.className = 'dashboard-overlay visible';
                overlay.style.display = 'block';
                overlay.style.position = 'fixed';
                overlay.style.inset = '0';
                overlay.style.zIndex = '99999';
                overlay.style.background = '#050505';
                overlay.style.overflowY = 'auto';
                document.body.appendChild(overlay);
            }
            
            overlay.style.display = 'block';
            overlay.classList.add('visible');
            
            overlay.innerHTML = `
                <div class="dashboard-nav">
                    <div class="flex items-center gap-3">
                        <div class="glow-dot"></div>
                        <span class="text-sm font-medium tracking-widest uppercase" style="letter-spacing:0.2em">LAUNDRY ADMIN DASHBOARD</span>
                    </div>
                    <button onclick="closeLaundryAdminPanel()" class="w-10 h-10 rounded-full flex items-center justify-center" style="background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.08);cursor:pointer;color:#737373">
                        <iconify-icon icon="lucide:x" width="18"></iconify-icon>
                    </button>
                </div>

                <div class="max-w-7xl mx-auto px-6 md:px-12 py-12">
                    <div class="mb-8">
                        <h2 class="text-3xl md:text-4xl font-medium tracking-tight text-gradient mb-2">Student Laundry Submissions</h2>
                        <p class="text-neutral-400 font-light text-sm">Review, track, and update live laundry orders.</p>
                    </div>

                    <div class="grid gap-6" id="laundryAdminOrderList">
                        <div class="glass-panel p-8 text-center"><iconify-icon icon="lucide:loader-2" width="24" class="animate-spin text-red-500"></iconify-icon><p class="text-sm text-neutral-400 mt-2">Loading orders...</p></div>
                    </div>
                </div>
            `;

            renderLaundryAdminOrders();
        }

        function closeLaundryAdminPanel() {
            const overlay = document.getElementById('laundryAdminOverlay');
            if (overlay) overlay.style.display = 'none';
            if (laundryAdminListener) {
                laundryAdminListener();
                laundryAdminListener = null;
            }
        }

        function renderLaundryAdminOrders() {
            const container = document.getElementById('laundryAdminOrderList');
            if (!container) return;

            if (laundryAdminListener) laundryAdminListener();

            laundryAdminListener = db.collection('laundry_orders').onSnapshot(snapshot => {
                if (snapshot.empty) {
                    container.innerHTML = `
                        <div class="glass-panel p-12 text-center">
                            <iconify-icon icon="lucide:package-x" width="48" style="color:#525252"></iconify-icon>
                            <h3 class="text-xl font-medium tracking-tight mt-4 mb-2">No Submissions Yet</h3>
                            <p class="text-neutral-400 font-light text-sm">Student laundry orders will appear here in real time.</p>
                        </div>`;
                    return;
                }

                const orders = [];
                snapshot.forEach(doc => orders.push(doc.data()));
                orders.sort((a, b) => (b.orderId > a.orderId ? 1 : -1));

                container.innerHTML = orders.map(order => {
                    const statusClass = order.status === 'Pending' ? 'status-pending' : order.status === 'In Wash' ? 'status-inwash' : order.status === 'Ready for Pickup' ? 'status-ready' : 'status-completed';
                    return `
                        <div class="admin-card">
                            <div class="flex flex-col md:flex-row md:items-start justify-between gap-6">
                                <div class="flex gap-4 items-start">
                                    <div class="w-12 h-12 rounded-full flex items-center justify-center flex-shrink-0" style="background:rgba(139,0,0,0.15); border:1px solid rgba(139,0,0,0.3);">
                                        <iconify-icon icon="lucide:user" width="20" style="color:#ef4444"></iconify-icon>
                                    </div>
                                    <div>
                                        <h3 class="text-lg font-medium tracking-tight text-white">${sanitizeHTML(order.name)}</h3>
                                        <div class="flex flex-wrap gap-2 mt-1 text-xs text-neutral-400 font-light">
                                            <span class="flex items-center gap-1">
                                                <iconify-icon icon="lucide:hash" width="12" style="color:#ef4444"></iconify-icon> ${sanitizeHTML(order.laundryId)}
                                            </span>
                                            <span class="flex items-center gap-1">
                                                <iconify-icon icon="lucide:clock" width="12"></iconify-icon> ${sanitizeHTML(order.timestamp || '')}
                                            </span>
                                            <span class="flex items-center gap-1">
                                                <iconify-icon icon="lucide:package" width="12"></iconify-icon> ${order.totalItems} Items
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="flex flex-col items-end gap-2">
                                    <span class="status-badge ${statusClass}">
                                        ${order.status}
                                    </span>
                                    <div class="flex gap-2 flex-wrap justify-end mt-2">
                                        ${order.status !== 'Completed' ? `
                                            <button onclick="updateLaundryOrderStatus('${order.orderId}', 'In Wash')" class="btn-bubble text-[11px] py-1 px-3" style="min-height:32px;">In Wash</button>
                                            <button onclick="updateLaundryOrderStatus('${order.orderId}', 'Ready for Pickup')" class="btn-bubble text-[11px] py-1 px-3" style="min-height:32px;">Ready</button>
                                            <button onclick="updateLaundryOrderStatus('${order.orderId}', 'Completed')" class="btn-primary text-[11px] py-1 px-3" style="min-height:32px;">Complete</button>
                                        ` : '<span class="text-xs text-neutral-500 font-light">Order Finished</span>'}
                                    </div>
                                </div>
                            </div>

                            <div class="mt-6 pt-4 border-t" style="border-color:rgba(255,255,255,0.06)">
                                <h4 class="text-xs tracking-widest uppercase text-neutral-500 font-medium mb-3">Submitted Items</h4>
                                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">
                                    ${(order.items || []).map(item => `
                                        <div class="flex items-center gap-3 p-3 rounded-lg" style="background:rgba(255,255,255,0.02); border:1px solid rgba(255,255,255,0.04);">
                                            <div class="flex-grow">
                                                <div class="text-sm font-medium text-white">${sanitizeHTML(item.name)}</div>
                                                <div class="text-xs text-neutral-500 font-light flex items-center gap-1 mt-1">
                                                    <iconify-icon icon="lucide:sparkles" width="10"></iconify-icon>
                                                    ${sanitizeHTML(item.care)}
                                                </div>
                                            </div>
                                            <div class="text-right">
                                                <div class="text-lg font-bold text-white">${item.qty}x</div>
                                            </div>
                                        </div>
                                    `).join('')}
                                </div>
                            </div>
                        </div>
                    `;
                }).join('');
            }, err => {
                console.error('Laundry admin orders listener error:', err);
                container.innerHTML = `<p class="text-center text-red-400 py-8">Failed to load orders: ${err.message}</p>`;
            });
        }

        async function updateLaundryOrderStatus(orderId, newStatus) {
            try {
                await db.collection('laundry_orders').doc(orderId).set({
                    status: newStatus,
                    updatedAt: firebase.firestore.FieldValue.serverTimestamp()
                }, { merge: true });
                showToast(`Order updated to ${newStatus}`, 'success');
            } catch (err) {
                showToast(`Update failed: ${err.message}`, 'error');
            }
        }

        function openLaundryTrackModal() {
            const modal = document.getElementById('laundryTrackOverlay');
            if (!modal) return;
            modal.style.display = 'flex';
            modal.classList.add('visible');
            const input = document.getElementById('laundryTrackIdInput');
            if (input) input.value = currentUser ? (currentUser.laundryId || '') : '';
            document.getElementById('laundryTrackResult').innerHTML = '';
        }

        function closeLaundryTrackModal() {
            const modal = document.getElementById('laundryTrackOverlay');
            if (modal) {
                modal.style.display = 'none';
                modal.classList.remove('visible');
            }
        }

        async function checkLaundryOrderStatus() {
            const inputVal = document.getElementById('laundryTrackIdInput').value.trim().toUpperCase();
            const resultDiv = document.getElementById('laundryTrackResult');
            
            if (!inputVal) {
                resultDiv.innerHTML = `<p class="text-red-400 text-sm text-center">Please enter a valid Laundry ID.</p>`;
                return;
            }

            resultDiv.innerHTML = `<div class="text-center py-4"><iconify-icon icon="lucide:loader-2" class="animate-spin text-red-500" width="24"></iconify-icon></div>`;

            try {
                const snap = await db.collection('laundry_orders').where('laundryId', '==', inputVal).get();
                if (snap.empty) {
                    resultDiv.innerHTML = `
                        <div class="text-center mt-4">
                            <iconify-icon icon="lucide:search-x" width="32" style="color:#525252"></iconify-icon>
                            <p class="text-neutral-400 text-sm mt-2">No orders found for Laundry ID: <span class="text-white font-mono font-bold">${inputVal}</span></p>
                        </div>`;
                    return;
                }

                const orders = [];
                snap.forEach(doc => orders.push(doc.data()));
                orders.sort((a,b) => (b.orderId > a.orderId ? 1 : -1));

                resultDiv.innerHTML = orders.map(order => {
                    const statusClass = order.status === 'Pending' ? 'status-pending' : order.status === 'In Wash' ? 'status-inwash' : order.status === 'Ready for Pickup' ? 'status-ready' : 'status-completed';
                    return `
                        <div class="glass-panel p-5 mt-4 text-left">
                            <div class="flex justify-between items-center mb-3">
                                <div>
                                    <h4 class="text-base font-medium text-white">${sanitizeHTML(order.name)}</h4>
                                    <p class="text-xs font-mono text-neutral-400">${sanitizeHTML(order.laundryId)}</p>
                                </div>
                                <span class="status-badge ${statusClass}">${order.status}</span>
                            </div>
                            <div class="text-xs text-neutral-500 mb-1">Submitted: ${sanitizeHTML(order.timestamp || '')}</div>
                            <div class="text-xs text-neutral-500 mb-3">Total Items: ${order.totalItems}</div>
                            <div class="border-t pt-3" style="border-color:rgba(255,255,255,0.06)">
                                <ul class="space-y-1">
                                    ${(order.items || []).map(i => `<li class="text-xs text-neutral-300 font-light flex justify-between"><span>${sanitizeHTML(i.name)} (${sanitizeHTML(i.care)})</span><span class="font-bold">${i.qty}x</span></li>`).join('')}
                                </ul>
                            </div>
                        </div>`;
                }).join('');
            } catch (err) {
                resultDiv.innerHTML = `<p class="text-red-400 text-sm text-center">Tracking failed: ${err.message}</p>`;
            }
        }

        function getSpecialCodesHTML() {
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Special Codes 🔐</h1>
                <p class="text-sm mb-6" style="color: var(--text-muted);">Choose or update your special code to share with your parents!</p>
                <div class="glass-card p-6 rounded-xl">
                    <p class="text-xs uppercase tracking-wide mb-2" style="color: var(--text-muted);">Your Special Code</p>
                    <div id="specialCodeDisplay" class="text-3xl font-bold font-mono tracking-widest mb-4" style="color: var(--text-primary);">Loading...</div>
                    <div id="specialCodeEdit" class="hidden space-y-4">
                        <input type="text" id="specialCodeInput" placeholder="XXXX-XXXX" class="input-neon w-full" maxlength="9">
                        <p class="text-xs" style="color: var(--text-muted);">Format: 4 characters, dash, 4 characters (e.g., ABCD-1234)</p>
                        <button onclick="saveSpecialCode()" class="btn-neon w-full py-2.5 rounded-lg text-sm min-h-[44px]">✓ Save Code</button>
                        <button onclick="cancelSpecialCodeEdit()" class="btn-bubble w-full py-2.5 rounded-lg text-sm min-h-[44px]">Cancel</button>
                    </div>
                    <div id="specialCodeActions">
                        <button onclick="editSpecialCode()" class="btn-neon w-full py-2.5 rounded-lg text-sm mb-3 min-h-[44px]">✏️ Edit Code</button>
                    </div>
                </div>
            </div>`;
        }

        function getSuppliesHTML() {
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Supplies 📦</h1>
                <p class="text-sm mb-6" style="color: var(--text-muted);">Veto Admin only - coming soon!</p>
                <div class="glass-card p-6 rounded-xl text-center">
                    <p style="color: var(--text-secondary);">Supplies management will be available here soon!</p>
                </div>
            </div>`;
        }

        async function checkAndPromptSpecialCode() {
            if (currentUser.role !== 'student') return;
            try {
                const docRef = db.collection('special_codes').doc(currentUser.uid);
                const doc = await docRef.get();
                if (!doc.exists) {
                    // Prompt user to create a special code
                    const modalTitle = document.getElementById('modalTitle');
                    const modalContent = document.getElementById('modalContent');
                    modalTitle.textContent = 'Create Your Special Code';
                    modalContent.innerHTML = `
                        <div class="space-y-4">
                            <p class="text-sm" style="color: var(--text-muted);">Please create a special code to share with your parents. It should be in the format XXXX-XXXX (letters and numbers).</p>
                            <div>
                                <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Special Code</label>
                                <input type="text" id="promptSpecialCodeInput" placeholder="ABCD-1234" class="input-neon w-full" maxlength="9">
                            </div>
                            <button onclick="submitPromptSpecialCode()" class="btn-neon w-full py-2.5 rounded-lg text-sm min-h-[44px]">Create Code</button>
                        </div>
                    `;
                    document.getElementById('actionModal').classList.remove('hidden');
                }
            } catch (e) {
                console.error('Error checking special code:', e);
            }
        }
        
        async function submitPromptSpecialCode() {
            const input = document.getElementById('promptSpecialCodeInput');
            const code = input.value.trim().toUpperCase();
            
            if (!validateSpecialCode(code)) {
                return showToast('Invalid code format. Use: XXXX-XXXX', 'error');
            }
            
            try {
                // Check if code is already taken
                const codeQuery = await db.collection('special_codes').where('code', '==', code).get();
                if (!codeQuery.empty) {
                    return showToast('This code is already taken. Please choose another.', 'error');
                }
                
                // Save the code
                await db.collection('special_codes').doc(currentUser.uid).set({
                    studentUid: currentUser.uid,
                    studentName: currentUser.realName || currentUser.codeName,
                    code: code,
                    createdAt: firebase.firestore.FieldValue.serverTimestamp()
                });
                
                closeModal();
                showToast('Special code created successfully!', 'success');
            } catch (e) {
                console.error('Error saving special code:', e);
                showToast('Error saving code', 'error');
            }
        }

        async function loadSpecialCode() {
            const display = document.getElementById('specialCodeDisplay');
            const actions = document.getElementById('specialCodeActions');
            const editDiv = document.getElementById('specialCodeEdit');
            if (!display) return;

            try {
                const docRef = db.collection('special_codes').doc(currentUser.uid);
                const doc = await docRef.get();

                if (doc.exists) {
                    display.textContent = doc.data().code;
                    if (actions) actions.classList.remove('hidden');
                } else {
                    display.textContent = 'No code set';
                    if (actions) actions.classList.add('hidden');
                    if (editDiv) editDiv.classList.remove('hidden');
                    // Show edit mode for new users
                    editSpecialCode();
                }
            } catch (e) {
                console.error('Error loading special code:', e);
                display.textContent = 'Error loading code';
            }
        }

        function editSpecialCode() {
            const display = document.getElementById('specialCodeDisplay');
            const actions = document.getElementById('specialCodeActions');
            const editDiv = document.getElementById('specialCodeEdit');
            const input = document.getElementById('specialCodeInput');
            
            if (display.textContent !== 'No code set' && display.textContent !== 'Loading...') {
                input.value = display.textContent;
            }
            
            display.classList.add('hidden');
            actions.classList.add('hidden');
            editDiv.classList.remove('hidden');
        }

        function cancelSpecialCodeEdit() {
            const display = document.getElementById('specialCodeDisplay');
            const actions = document.getElementById('specialCodeActions');
            const editDiv = document.getElementById('specialCodeEdit');
            
            display.classList.remove('hidden');
            actions.classList.remove('hidden');
            editDiv.classList.add('hidden');
        }

        function validateSpecialCode(code) {
            // Format: 4 chars, dash, 4 chars (letters/numbers)
            const regex = /^[A-Z0-9]{4}-[A-Z0-9]{4}$/;
            return regex.test(code);
        }

        async function saveSpecialCode() {
            const input = document.getElementById('specialCodeInput');
            const code = input.value.trim().toUpperCase();
            
            if (!validateSpecialCode(code)) {
                return showToast('Invalid code format. Use: XXXX-XXXX', 'error');
            }
            
            try {
                // Check if code is already taken
                const codeQuery = await db.collection('special_codes').where('code', '==', code).get();
                if (!codeQuery.empty && codeQuery.docs[0].id !== currentUser.uid) {
                    return showToast('This code is already taken. Please choose another.', 'error');
                }
                
                // Save the code
                const specialCodeData = {
                    studentUid: currentUser.uid,
                    studentName: currentUser.realName || currentUser.codeName,
                    uid: currentUser.uid,
                    userId: currentUser.uid,
                    code: code,
                    createdAt: firebase.firestore.FieldValue.serverTimestamp()
                };
                await db.collection('special_codes').doc(currentUser.uid).set(specialCodeData, { merge: true });
                
                // Sync to Supabase backup
                syncToSupabase('special_codes', { id: currentUser.uid, ...specialCodeData }, 'id');
                
                document.getElementById('specialCodeDisplay').textContent = code;
                cancelSpecialCodeEdit();
                showToast('Special code saved!', 'success');
            } catch (e) {
                console.error('Error saving special code:', e);
                showToast('Error saving code', 'error');
            }
        }
        
        function getVerifiedFeedbackHTML() {
        return `<div><h1 class="text-2xl font-bold font-mono mb-1">Feedback ✅</h1>
        <p class="text-sm mb-6" style="color: var(--text-muted);">Approved feedback for review</p>
        <div id="verifiedFeedbackList" class="space-y-3">
        <div class="glass-card p-4 rounded-xl"><div class="skeleton h-4 w-1/3 mb-2"></div><div class="skeleton h-3 w-full mb-1"></div><div class="skeleton h-3 w-2/3"></div></div>
        </div></div>`;
        }
        
        function getFeedbackHTML() {
        return `<div><h1 class="text-2xl font-bold font-mono mb-1">Submit Feedback ✍️</h1>
        <p class="text-sm mb-6" style="color: var(--text-muted);">Help us improve</p>
        <div class="glass-card p-6 rounded-xl"><form onsubmit="submitStudentFeedback(event)" class="space-y-4">
        <div><label class="block text-xs font-medium uppercase tracking-wide mb-3" style="color: var(--text-muted);">Type</label>
        <div class="grid grid-cols-3 gap-3">
        <button type="button" onclick="setFeedbackType('Feedback')" id="type-Feedback" class="type-bubble active"><span class="type-emoji">😊</span><span class="text-sm font-medium">Feedback</span></button>
        <button type="button" onclick="setFeedbackType('Complaint')" id="type-Complaint" class="type-bubble"><span class="type-emoji">😤</span><span class="text-sm font-medium">Complaint</span></button>
        <button type="button" onclick="setFeedbackType('Suggestion')" id="type-Suggestion" class="type-bubble"><span class="type-emoji">💡</span><span class="text-sm font-medium">Suggestion</span></button>
        </div></div>
        <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Category 📂</label>
        <select id="feedbackCategory" class="input-neon p-3 rounded-lg" onchange="handleFeedbackCategoryChange()"><option>Academics</option><option>Sports</option><option>Facilities</option><option>Dining</option><option value="Boarding house">Boarding house</option><option value="__custom__">Custom…</option></select>
        <div id="customCategoryWrap" class="hidden mt-3">
        <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Custom Category</label>
        <input type="text" id="customFeedbackCategory" class="input-neon p-3 rounded-lg w-full" placeholder="Type a category...">
        </div>
        <div id="boardingHouseWrap" class="hidden mt-3">
        <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Select Boarding House</label>
        <select id="boardingHouseType" class="input-neon p-3 rounded-lg"><option value="Boys boarding house">Boys boarding house</option><option value="Girls boarding house">Girls boarding house</option></select>
        </div>
        </div>
        <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Message 💬</label>
        <textarea id="feedbackText" rows="4" class="input-neon p-3 rounded-lg" placeholder="Describe your feedback..." required></textarea></div>
        <button type="submit" class="btn-bubble btn-bubble-primary w-full py-2.5 rounded-full text-sm">✓ Submit</button></form></div></div>`;
        }
        
        function handleFeedbackCategoryChange() {
        const select = document.getElementById('feedbackCategory');
        const customWrap = document.getElementById('customCategoryWrap');
        const boardingWrap = document.getElementById('boardingHouseWrap');
        const customInput = document.getElementById('customFeedbackCategory');
        
        if (!select || !customWrap || !boardingWrap || !customInput) return;
        
        const isCustom = select.value === '__custom__';
        const isBoarding = select.value === 'Boarding house';
        
        customWrap.classList.toggle('hidden', !isCustom);
        boardingWrap.classList.toggle('hidden', !isBoarding);
        
        if (isCustom) {
        setTimeout(() => customInput.focus(), 0);
        } else {
        customInput.value = '';
        }
        }
        
        function getCommunityHTML() {
        return getStudentCommunityHTML();
        }
        
        function getStudentCommunityHTML() {
        return `<div class="flex flex-col h-[calc(100vh-140px)]"><h1 class="text-xl font-bold font-mono mb-4">Student Chat 💬</h1>
        <div class="glass-card flex-1 flex flex-col overflow-hidden rounded-xl">
        <div class="p-3 border-b flex items-center gap-2" style="border-color: var(--border);"><span class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></span><span class="text-sm font-medium">#student-chat</span></div>
        <div id="chatWindow" class="flex-1 p-4 overflow-y-auto space-y-3"><p class="text-center text-sm" style="color: var(--text-muted);">Loading...</p></div>
        <div class="p-3 border-t" style="border-color: var(--border);">
        <div id="communityReplyBanner" class="hidden mb-2 px-3 py-2 rounded-lg" style="background: var(--bg-hover); border: 1px solid var(--border);">
        <div class="flex items-center justify-between gap-2">
        <div class="text-xs" style="color: var(--text-secondary);" id="communityReplyText"></div>
        <button class="btn-icon" type="button" onclick="clearReplyContext('community')">✕</button>
        </div>
        </div>
        <div class="flex gap-2">
        <input type="text" id="chatInput" class="input-neon flex-1 px-3 py-2 rounded-full text-sm" placeholder="Type a message..." onkeydown="if(event.key==='Enter')sendChatMessage('student-chat')">
        <button onclick="sendChatMessage('student-chat')" class="btn-bubble btn-bubble-small">➤</button></div></div></div></div>`;
        }
        
        function getCommunityChatHTML() {
        return `<div class="flex flex-col h-[calc(100vh-140px)]"><h1 class="text-xl font-bold font-mono mb-4">Community Chat 🌐</h1>
        <div class="glass-card flex-1 flex flex-col overflow-hidden rounded-xl">
        <div class="p-3 border-b flex items-center gap-2" style="border-color: var(--border);"><span class="w-2 h-2 rounded-full bg-purple-500 animate-pulse"></span><span class="text-sm font-medium">#community-chat</span></div>
        <div id="chatWindow" class="flex-1 p-4 overflow-y-auto space-y-3"><p class="text-center text-sm" style="color: var(--text-muted);">Loading...</p></div>
        <div class="p-3 border-t" style="border-color: var(--border);">
        <div id="communityReplyBanner" class="hidden mb-2 px-3 py-2 rounded-lg" style="background: var(--bg-hover); border: 1px solid var(--border);">
        <div class="flex items-center justify-between gap-2">
        <div class="text-xs" style="color: var(--text-secondary);" id="communityReplyText"></div>
        <button class="btn-icon" type="button" onclick="clearReplyContext('community')">✕</button>
        </div>
        </div>
        <div class="flex gap-2">
        <input type="text" id="chatInput" class="input-neon flex-1 px-3 py-2 rounded-full text-sm" placeholder="Type a message..." onkeydown="if(event.key==='Enter')sendChatMessage('community-chat')">
        <button onclick="sendChatMessage('community-chat')" class="btn-bubble btn-bubble-small">➤</button></div></div></div></div>`;
        }
        
        function getStaffCommunityHTML() {
        return `<div class="flex flex-col h-[calc(100vh-140px)]"><h1 class="text-xl font-bold font-mono mb-4">Staff Community 💬</h1>
        <div class="glass-card flex-1 flex flex-col overflow-hidden rounded-xl">
        <div class="p-3 border-b flex items-center gap-2" style="border-color: var(--border);"><span class="w-2 h-2 rounded-full bg-blue-500 animate-pulse"></span><span class="text-sm font-medium">#staff-chat</span></div>
        <div id="chatWindow" class="flex-1 p-4 overflow-y-auto space-y-3"><p class="text-center text-sm" style="color: var(--text-muted);">Loading...</p></div>
        <div class="p-3 border-t" style="border-color: var(--border);">
        <div id="communityReplyBanner" class="hidden mb-2 px-3 py-2 rounded-lg" style="background: var(--bg-hover); border: 1px solid var(--border);">
        <div class="flex items-center justify-between gap-2">
        <div class="text-xs" style="color: var(--text-secondary);" id="communityReplyText"></div>
        <button class="btn-icon" type="button" onclick="clearReplyContext('community')">✕</button>
        </div>
        </div>
        <div class="flex gap-2">
        <input type="text" id="chatInput" class="input-neon flex-1 px-3 py-2 rounded-full text-sm" placeholder="Type a message..." onkeydown="if(event.key==='Enter')sendChatMessage('staff-chat')">
        <button onclick="sendChatMessage('staff-chat')" class="btn-bubble btn-bubble-small">➤</button></div></div></div></div>`;
        }
        
        function getMessagesHTML() {
        return `<div class="flex flex-col h-[calc(100vh-140px)]">
        <div class="flex items-center justify-between mb-4">
        <h1 class="text-2xl font-bold font-mono">Messages 💬</h1>
        <button onclick="openNewChatModal()" class="btn-bubble btn-bubble-small">+ New Chat</button>
        </div>
        <div class="glass-card flex-1 rounded-xl overflow-hidden">
        <div class="p-4 border-b" style="border-color: var(--border);">
        <input type="text" id="chatSearch" class="input-neon w-full" placeholder="Search chats..." onkeyup="filterChats()">
        </div>
        <div id="chatList" class="overflow-y-auto" style="max-height: calc(100vh - 250px);">
        <div class="p-4 text-center" style="color: var(--text-muted);">Loading chats...</div>
        </div>
        </div>
        </div>`;
        }
        
        function getAdminDashboardHTML() {
        const vetoExtra = currentUser.role === 'veto-admin' ? `<button onclick="renderView('supplies')" class="btn-bubble btn-bubble-small">📦 Supplies</button><button onclick="renderView('student-chat')" class="btn-bubble btn-bubble-small">🎓 Student Chat</button>` : '';
        return `<div><h1 class="text-2xl font-bold font-mono mb-1">${currentUser.role === 'veto-admin' ? 'Veto Admin' : 'Admin'} Dashboard 📊</h1>
        <p class="text-sm mb-6" style="color: var(--text-muted);">Overview</p>
        
        <div id="dashboardAnnouncements" class="space-y-3 mb-6">
            <!-- Announcements will be loaded here -->
        </div>
        
        <div class="grid sm:grid-cols-4 gap-4 mb-6">
        <div class="glass-card p-4 rounded-xl text-center"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Users 👥</p><p class="text-2xl font-bold font-mono" id="totalUsers">—</p></div>
        <div class="glass-card p-4 rounded-xl text-center"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Open 📝</p><p class="text-2xl font-bold font-mono" id="openFeedback">—</p></div>
        <div class="glass-card p-4 rounded-xl text-center"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Urgent ⚠️</p><p class="text-2xl font-bold font-mono" id="urgentFeedback">—</p></div>
        <div class="glass-card p-4 rounded-xl text-center"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Resolved ✓</p><p class="text-2xl font-bold font-mono" id="resolvedFeedback">—</p></div>
        </div>
        <div class="glass-card p-4 rounded-xl mb-6"><h3 class="font-medium mb-3 font-mono text-sm">Feedback Distribution</h3><canvas id="feedbackChart" height="100"></canvas></div>
        <div class="glass-card p-4 rounded-xl"><h3 class="font-medium mb-3 font-mono text-sm">Actions</h3>
        <div class="flex flex-wrap gap-2">
            <button onclick="renderView('manage')" class="btn-bubble btn-bubble-small">📝 Feedback</button>
            <button onclick="renderView('users')" class="btn-bubble btn-bubble-small">👥 Users</button>
            <button onclick="renderView('announce')" class="btn-bubble btn-bubble-small">📢 Announce</button>
            <button onclick="renderView('tuckshop')" class="btn-bubble btn-bubble-small">🍔 Tuckshop</button>
            <button onclick="renderView('laundry')" class="btn-bubble btn-bubble-small">🧺 Laundry</button>
            <button onclick="renderView('sync')" class="btn-bubble btn-bubble-small">☁️ Sync</button>
            ${vetoExtra}
        </div></div></div>`;
        }
        
        function getAdminManageHTML() {
        return `<div><div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-6">
        <h1 class="text-2xl font-bold font-mono">Feedback 📝</h1>
        <div class="flex gap-2"><input type="text" id="feedbackSearch" class="input-neon w-48 text-sm px-3 py-2 rounded-full" placeholder="Search..." onkeyup="filterFeedback()">
        <select id="statusFilter" class="input-neon w-32 text-sm px-3 py-2 rounded-full" onchange="filterFeedback()"><option value="all">All</option><option value="Open">Open</option><option value="Urgent">Urgent</option><option value="Resolved">Resolved</option></select></div></div>
        <div id="feedbackList" class="space-y-3"><div class="glass-card p-4 rounded-xl"><div class="skeleton h-4 w-1/3 mb-2"></div><div class="skeleton h-3 w-full mb-1"></div><div class="skeleton h-3 w-2/3"></div></div></div></div>`;
        }
        
        function getAdminResetCodesHTML() {
        return `<div>
        <h1 class="text-2xl font-bold font-mono mb-1">Password Reset Codes 🔑</h1>
        <p class="text-sm mb-6" style="color: var(--text-muted);">Relay codes and provide reset links for blocked school emails.</p>
        <div class="glass-card rounded-xl overflow-hidden">
        <div class="overflow-x-auto">
        <table class="w-full">
        <thead class="text-xs uppercase tracking-wide" style="background: var(--bg-hover);">
        <tr>
        <th class="text-left p-4 font-medium" style="color: var(--text-muted);">User (School)</th>
        <th class="text-center p-4 font-medium" style="color: var(--text-muted);">Reset Code</th>
        <th class="text-left p-4 font-medium" style="color: var(--text-muted);">Alt. Email / Reset Link</th>
        <th class="text-right p-4 font-medium" style="color: var(--text-muted);">Actions</th>
        </tr>
        </thead>
        <tbody id="resetCodesList" class="divide-y" style="divide-color: var(--border);">
        <tr><td colspan="4" class="p-8 text-center"><div class="skeleton h-4 w-1/2 mx-auto"></div></td></tr>
        </tbody>
        </table>
        </div>
        </div>
        </div>`;
        }
        
        function getAdminSyncHTML() {
            const currentCount = parseInt(localStorage.getItem('supabase_backup_count') || '0').toLocaleString();
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Database Sync ☁️</h1>
                <p class="text-sm mb-6" style="color: var(--text-muted);">Migrate all existing Firestore data to Supabase backup.</p>
                
                <div class="grid sm:grid-cols-2 gap-4 mb-6">
                    <div class="glass-card p-4 rounded-xl border border-blue-500/20">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Total Backups</p>
                        <p class="text-2xl font-bold font-mono text-blue-400" id="supabaseBackupCountDisplay">${currentCount}</p>
                    </div>
                    <div class="glass-card p-4 rounded-xl border border-green-500/20">
                        <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Auto-Backup</p>
                        <p class="text-2xl font-bold font-mono text-green-400">Every 10m</p>
                    </div>
                </div>
        
                <div class="glass-card p-6 rounded-xl space-y-6">
                    <div class="space-y-2">
                        <h3 class="font-medium">Full Migration</h3>
                        <p class="text-xs text-zinc-400">This will fetch every document from your Firestore collections (Users, Feedback, Chat, etc.) and save them into Supabase. This is useful for initial setup or a full refresh.</p>
                    </div>
                    
                    <div id="syncStatus" class="hidden space-y-3">
                        <div class="flex items-center justify-between text-xs">
                            <span id="syncStage">Initializing...</span>
                            <span id="syncProgress">0%</span>
                        </div>
                        <div class="w-full bg-white/5 rounded-full h-1.5 overflow-hidden">
                            <div id="syncProgressBar" class="bg-blue-500 h-full transition-all duration-300" style="width: 0%"></div>
                        </div>
                        <p id="syncDetail" class="text-[10px] text-zinc-500 font-mono italic"></p>
                    </div>
        
                    <button id="startSyncBtn" onclick="fullBackupToSupabase()" class="btn-neon w-full py-3 rounded font-medium flex items-center justify-center gap-2">
                        <span>Start Full Backup</span>
                    </button>
                </div>
            </div>`;
        }
        
        async function fullBackupToSupabase() {
            if (!confirm("This will migrate ALL your Firestore data to Supabase. Depending on your data size, this might take a minute. Proceed?")) return;
            
            const btn = document.getElementById('startSyncBtn');
            const statusDiv = document.getElementById('syncStatus');
            const stageEl = document.getElementById('syncStage');
            const progressEl = document.getElementById('syncProgress');
            const barEl = document.getElementById('syncProgressBar');
            const detailEl = document.getElementById('syncDetail');
            
            btn.disabled = true;
            btn.classList.add('opacity-50');
            statusDiv.classList.remove('hidden');
            
            const collections = [
                { name: 'users',                       sb: 'users' },
                { name: 'feedback',                    sb: 'feedback' },
                { name: 'announcements',               sb: 'announcements' },
                { name: 'chat',                        sb: 'chat' },
                { name: 'student-chat',                sb: 'student_chat' },
                { name: 'community-chat',              sb: 'community_chat' },
                { name: 'password_resets',             sb: 'password_resets' },
                { name: 'special_codes',               sb: 'special_codes' },
                { name: 'security_logs',               sb: 'security_logs' },
                { name: 'calls',                       sb: 'calls' },
                { name: 'user_sessions',               sb: 'user_sessions' },
                { name: 'chats',                       sb: 'chats',              sub: true },
                { name: 'student_accounts',            sb: 'student_accounts' },
                { name: 'accounting_ledger_entries',   sb: 'accounting_ledger_entries' },
                { name: 'tuckshop_orders',             sb: 'tuckshop_orders' },
                { name: 'tuckshop_products',           sb: 'tuckshop_products' }
            ];
            
            let processedDocs = 0;
            let failedCollections = [];
            let succeededCollections = 0;
            
            for (let i = 0; i < collections.length; i++) {
                const coll = collections[i];
                stageEl.textContent = `Processing: ${coll.name}...`;
                detailEl.textContent = `Fetching from Firestore...`;
                progressEl.textContent = `${i + 1}/${collections.length} Collections`;
                barEl.style.width = `${((i + 0.1) / collections.length) * 100}%`;
                
                try {
                    const snapshot = await db.collection(coll.name).get();
                    let collCount = 0;
                    
                    if (!snapshot.empty) {
                        for (const doc of snapshot.docs) {
                            try {
                                const docData = { id: doc.id, ...doc.data() };
                                await syncToSupabase(coll.sb, docData, 'id');
                                collCount++;
                                processedDocs++;
                            } catch (docErr) {
                                console.warn(`Doc sync failed [${coll.name}/${doc.id}]:`, docErr);
                            }
                        }
                    }
                    
                    if (coll.sub) {
                        const subSnapshot = await db.collection(coll.name).get();
                        for (const chatDoc of subSnapshot.docs) {
                            try {
                                const msgsSnapshot = await db.collection(coll.name).doc(chatDoc.id).collection('messages').get();
                                for (const msgDoc of msgsSnapshot.docs) {
                                    try {
                                        await syncToSupabase('chat_messages', { id: msgDoc.id, chat_id: chatDoc.id, ...msgDoc.data() }, 'id');
                                        collCount++;
                                        processedDocs++;
                                    } catch (me) { console.warn(`Msg sync failed [${chatDoc.id}/${msgDoc.id}]:`, me); }
                                }
                            } catch (subErr) {
                                console.warn(`Subcollection backup failed for ${coll.name}/${chatDoc.id}:`, subErr);
                            }
                        }
                    }
                    
                    succeededCollections++;
                    detailEl.textContent = `Synced ${collCount} docs in ${coll.name}`;
                    barEl.style.width = `${((i + 1) / collections.length) * 100}%`;
                    
                } catch (collErr) {
                    console.error(`Backup failed for collection ${coll.name}:`, collErr);
                    failedCollections.push(`${coll.name} (${(collErr.message || collErr.code || 'error').toString().slice(0, 60)})`);
                    detailEl.textContent = `Skipped ${coll.name}: ${collErr.message || collErr.code || 'permission'}`;
                    barEl.style.width = `${((i + 1) / collections.length) * 100}%`;
                    continue;
                }
            }
            
            const failedCount = failedCollections.length;
            if (failedCount === 0) {
                stageEl.textContent = "Migration Complete! ✅";
                detailEl.textContent = `All ${collections.length} collections backed up successfully (${processedDocs} docs total).`;
                showToast(`Full backup completed successfully! (${processedDocs} docs)`, "success");
            } else {
                stageEl.textContent = `Migration ${succeededCollections}/${collections.length} ⚠️`;
                detailEl.textContent = `Skipped: ${failedCollections.join(' · ')}`;
                showToast(`Partial backup: ${succeededCollections}/${collections.length} collections. ${processedDocs} docs synced.`, "warning");
            }
            
            localStorage.setItem('initial_backup_done', 'true');
            btn.textContent = "Backup Finished";
            btn.disabled = false;
            btn.classList.remove('opacity-50');
        }
        
        function getAdminUsersHTML() {
        const isAdminOrVeto = currentUser.role === 'admin' || currentUser.role === 'veto-admin';
        return `<div><h1 class="text-2xl font-bold font-mono mb-6">User Directory 👥</h1>
        <div class="glass-card rounded-xl overflow-hidden mb-4">
            <div class="p-4 border-b flex flex-col sm:flex-row sm:items-end sm:justify-between gap-4" style="border-color: var(--border);">
                <div class="flex-1 relative">
                    <label class="block text-xs uppercase tracking-wide mb-2" style="color: var(--text-muted);">Search users</label>
                    <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 opacity-50"></i>
                    <input type="text" id="adminUserSearch" class="input-neon w-full pl-12" placeholder="Search by name, email, or role..." oninput="filterAdminUserDirectory()">
                </div>
                <div class="text-sm" style="color: var(--text-muted);" id="adminUserCount">Showing users</div>
            </div>
        </div>
        <div class="glass-card rounded-xl overflow-hidden"><div class="overflow-x-auto">
        <table class="w-full"><thead class="text-xs uppercase tracking-wide" style="background: var(--bg-hover);">
        <tr>
        <th class="text-left p-3 font-medium" style="color: var(--text-muted);">Name</th>
        <th class="text-left p-3 font-medium" style="color: var(--text-muted);">Email</th>
        <th class="text-left p-3 font-medium" style="color: var(--text-muted);">XP ⭐</th>
        <th class="text-left p-3 font-medium" style="color: var(--text-muted);">Role Level</th>
        <th class="text-left p-3 font-medium" style="color: var(--text-muted);">Status</th>
        <th class="text-left p-3 font-medium" style="color: var(--text-muted);">Joined</th>
        ${isAdminOrVeto ? '<th class="text-left p-3 font-medium" style="color: var(--text-muted);">Special Code</th>' : ''}
        <th class="text-right p-3 font-medium" style="color: var(--text-muted);">Actions</th>
        </tr></thead>
        <tbody id="userTableBody" class="divide-y" style="divide-color: var(--border);">
        <tr><td colspan="${isAdminOrVeto ? 8 : 7}" class="p-4 text-center"><div class="skeleton h-4 w-1/2 mx-auto"></div></td></tr></tbody></table></div></div></div>`;
        }
        
        function getGamesHTML() {
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Arcade 🎮</h1>
                <p class="text-sm mb-2" style="color: var(--text-muted);">Play games and earn XP!</p>
                <p class="text-xs mb-6" style="color: var(--text-muted); opacity: 0.7;">⚠️ All games are third-party content, opened in a new tab.</p>
                <div class="games-grid">
                    <div class="game-card" onclick="playGame('Hallway Runner', 'https://hallway-runner--obotvictor603.replit.app')">
                        <div class="game-thumbnail">🏃</div>
                        <div class="game-info">
                            <h3 class="game-title">Hallway Runner</h3>
                            <p class="game-desc">Dodge obstacles and collect points in this fast-paced 3D runner!</p>
                        </div>
                    </div>
                    <div class="game-card" onclick="playGame('Pixel Sky Hop', 'https://pixel-sky-hop.vercel.app/?ref=playdrop')">
                        <div class="game-thumbnail">☁️</div>
                        <div class="game-info">
                            <h3 class="game-title">Pixel Sky Hop</h3>
                            <p class="game-desc">Hop across the clouds and reach new heights in this pixel-perfect adventure!</p>
                        </div>
                    </div>
                    <div class="game-card" onclick="playGame('Escape', 'https://escape.puzzlesunlocked.com/?ref=playdrop')">
                        <div class="game-thumbnail">🔓</div>
                        <div class="game-info">
                            <h3 class="game-title">Escape</h3>
                            <p class="game-desc">Test your logic and solve mind-bending puzzles to make your great escape!</p>
                        </div>
                    </div>
                    <div class="game-card" onclick="playGame('Get Tricky', 'https://www.renderfiction.com/get-tricky?ref=playdrop')">
                        <div class="game-thumbnail">🃏</div>
                        <div class="game-info">
                            <h3 class="game-title">Get Tricky</h3>
                            <p class="game-desc">A fast-paced card-based challenge that will test your reflexes and strategy!</p>
                        </div>
                    </div>
                    <!-- More games can be added here -->
                </div>
            </div>`;
        }
        
        const TUCKSHOP_PRODUCTS = [
        { category: 'snacks', name: 'Pure Bliss Gold', price: 500, icon: '🍪' },
        { category: 'snacks', name: 'Dark Choco Biscuits', price: 300, icon: '🍪' },
        { category: 'snacks', name: 'Pure Bliss Cookies', price: 500, icon: '🍪' },
        { category: 'snacks', name: 'Digestive Chocochips', price: 500, icon: '🍪' },
        { category: 'snacks', name: 'Happy Happy Biscuits', price: 300, icon: '🍪' },
        { category: 'snacks', name: 'Krackjak Cracker Biscuits', price: 300, icon: '🥨' },
        { category: 'snacks', name: 'Milky Biscuits', price: 300, icon: '🥛' },
        { category: 'snacks', name: 'Muchkins Biscuits', price: 600, icon: '🍪' },
        { category: 'snacks', name: 'Choco Rings Biscuits', price: 300, icon: '🍩' },
        { category: 'snacks', name: 'Yummy Choco Biscuits', price: 600, icon: '🍪' },
        { category: 'snacks', name: 'Fab Biscuits', price: 700, icon: '🍪' },
        { category: 'snacks', name: 'All Butter Shortbread', price: 600, icon: '🍪' },
        { category: 'snacks', name: 'Oreo Choco Biscuits', price: 800, icon: '🍪' },
        { category: 'snacks', name: 'Mayor Choco', price: 700, icon: '👨' },
        { category: 'snacks', name: 'Cake', price: 250, icon: '🧁' },
        { category: 'snacks', name: 'Chocolate Muchkins', price: 400, icon: '🍪' },
        { category: 'snacks', name: 'Rich Choco', price: 250, icon: '🍫' },
        { category: 'snacks', name: 'Nut Crips', price: 200, icon: '🥜' },
        { category: 'snacks', name: 'Rich Rolls', price: 300, icon: '🥙' },
        { category: 'snacks', name: 'Bisuffle Cookies', price: 600, icon: '🍪' },
        { category: 'snacks', name: 'Wonderful Choco', price: 400, icon: '🍫' },
        { category: 'snacks', name: 'X-One Choco', price: 300, icon: '❌' },
        { category: 'snacks', name: 'Kelita Choco', price: 200, icon: '🍫' },
        { category: 'snacks', name: 'Focus Chin Chin', price: 300, icon: '🥨' },
        { category: 'snacks', name: 'Top Biscuits', price: 300, icon: '🍪' },
        { category: 'snacks', name: 'Butter Bite Biscuits', price: 400, icon: '🍪' },
        { category: 'snacks', name: 'Wheelpro Biscuits', price: 500, icon: '🛞' },
        { category: 'drinks', name: 'Active Drink', price: 300, icon: '🥤' },
        { category: 'drinks', name: 'Caprison Drink', price: 500, icon: '🧃' },
        { category: 'drinks', name: 'Nutrimilk Drink', price: 400, icon: '🥛' },
        { category: 'sweets', name: 'Chupa Chups Sour Belt', price: 150, icon: '🍬' },
        { category: 'sweets', name: 'Chupa Chups Sour Bite', price: 400, icon: '🍬' },
        { category: 'sweets', name: 'Ring Pop', price: 150, icon: '🍭' },
        { category: 'sweets', name: 'Lemon Plus Sweets', price: 50, icon: '🍋' },
        { category: 'sweets', name: 'Mentos Roll Sweets', price: 400, icon: '🍬' },
        { category: 'sweets', name: 'Buttermints Sweets', price: 50, icon: '🍬' },
        { category: 'sweets', name: 'Mikose Sweets', price: 50, icon: '🍬' },
        { category: 'sweets', name: 'Hi.milk Sweets', price: 50, icon: '🥛' },
        { category: 'sweets', name: 'Kellite Lolipop', price: 200, icon: '🍭' },
        { category: 'sweets', name: 'Eclairs Sweets', price: 50, icon: '🍬' },
        { category: 'sweets', name: 'Gum', price: 500, icon: '🦷' },
        { category: 'stationery', name: 'Pen', price: 150, icon: '🖊️' },
        { category: 'stationery', name: 'Pencil', price: 100, icon: '✏️' },
        { category: 'stationery', name: 'Eraser', price: 200, icon: '🧽' },
        { category: 'stationery', name: 'Sharpner', price: 100, icon: '🔪' },
        { category: 'stationery', name: 'Celotape', price: 200, icon: '🎞️' },
        { category: 'stationery', name: 'Flexible Ruler', price: 600, icon: '📏' },
        { category: 'stationery', name: 'Pencil Case', price: 600, icon: '📁' },
        { category: 'stationery', name: 'Folder', price: 600, icon: '📂' },
        { category: 'essentials', name: 'Clove Sponge', price: 800, icon: '🧽' },
        { category: 'essentials', name: 'Toothbrush', price: 500, icon: '🦷' },
        { category: 'essentials', name: 'Viva Detergent', price: 700, icon: '🧴' },
        { category: 'essentials', name: 'Eva Bathing Soap', price: 900, icon: '🧼' },
        { category: 'essentials', name: 'Nivea Roll On', price: 2500, icon: '🧴' },
        { category: 'essentials', name: 'Colgate Toothpaste', price: 1000, icon: '🦷' },
        { category: 'essentials', name: 'Oral B Toothpaste', price: 1200, icon: '🦷' }
        ];
        
        function getTuckshopHTML() {
            const products = TUCKSHOP_PRODUCTS;
            const userEmail = (currentUser.email || '').toLowerCase();
            const userRole = (currentUser.role || '').toLowerCase();
            const isTuckAdmin = currentUser.role === 'admin'
                || currentUser.role === 'pre-admin'
                || currentUser.role === 'accounts'
                || currentUser.role === 'veto-admin'
                || currentUser.email === 'admin@ckaintl.com'
                || vetoAdminEmails.includes(currentUser.email || '')
                || (userEmail.endsWith('@ckaintl.com') && userRole !== 'student' && userRole !== 'parent');
            const canEditStock = isTuckAdmin;
            const adminRoleLabel = currentUser.role === 'veto-admin' ? 'VETO ADMIN'
                                 : currentUser.role === 'accounts'  ? 'ACCOUNTS'
                                 : currentUser.role === 'pre-admin' ? 'ADMIN'
                                 : 'ADMIN';
            const me = currentUser.realName || currentUser.codeName || 'Admin';
            const meEmail = currentUser.email || 'admin@ckaintl.com';
            const meInitials = (currentUser.realName || currentUser.codeName || 'AD').split(/\s+/).map(w=>w[0]).join('').toUpperCase().slice(0, 2);

            // All users (including admins) see the menu FIRST.
            // Admins get an ADMIN button at top-right that opens the admin popup.
            let html = `
            <div class="tuckshop-view" id="tuckshopView">
                <div class="ts-bubbles">
                    <div class="ts-bubble" style="width:60px; height:60px; left:10%; animation-duration:8s; animation-delay:0s;"></div>
                    <div class="ts-bubble" style="width:30px; height:30px; left:25%; animation-duration:10s; animation-delay:2s;"></div>
                    <div class="ts-bubble" style="width:80px; height:80px; left:40%; animation-duration:12s; animation-delay:5s;"></div>
                    <div class="ts-bubble" style="width:45px; height:45px; left:55%; animation-duration:9s; animation-delay:1s;"></div>
                    <div class="ts-bubble" style="width:20px; height:20px; left:70%; animation-duration:7s; animation-delay:3s;"></div>
                    <div class="ts-bubble" style="width:50px; height:50px; left:85%; animation-duration:11s; animation-delay:4s;"></div>
                    <div class="ts-bubble" style="width:35px; height:35px; left:15%; animation-duration:13s; animation-delay:6s;"></div>
                    <div class="ts-bubble" style="width:25px; height:25px; left:95%; animation-duration:9s; animation-delay:0.5s;"></div>
                </div>

                <div class="tuckshop-header">
                    <div class="logo"><i class="fa-solid fa-utensils"></i> CKA Tuckshop</div>
                    <div class="nav-links">
                        <a href="javascript:void(0)" onclick="document.getElementById('ts-snacks').scrollIntoView({behavior:'smooth'})">Snacks</a>
                        <a href="javascript:void(0)" onclick="document.getElementById('ts-drinks').scrollIntoView({behavior:'smooth'})">Drinks</a>
                        <a href="javascript:void(0)" onclick="document.getElementById('ts-sweets').scrollIntoView({behavior:'smooth'})">Sweets</a>
                        <a href="javascript:void(0)" onclick="document.getElementById('ts-stationery').scrollIntoView({behavior:'smooth'})">Tools</a>
                        <a href="javascript:void(0)" onclick="document.getElementById('ts-essentials').scrollIntoView({behavior:'smooth'})">Care</a>
                        <a href="javascript:void(0)" onclick="cycleTuckshopTheme()" title="Switch Theme"><i class="fa-solid fa-palette"></i></a>
                        ${isTuckAdmin ? `
                        <button onclick="openTuckshopAdmin()" class="ts-admin-entry-btn" title="Open Tuckshop Admin Panel">
                            <i class="fa-solid fa-gauge-high"></i>
                            <span class="ts-admin-entry-label">Admin</span>
                        </button>` : ''}
                    </div>
                </div>

                <section class="hero">
                    <span class="tuckshop-icon">🍔</span>
                    <h1>CKA Tuckshop Menu</h1>
                    <p>Welcome, <strong>${currentUser.realName || currentUser.codeName}</strong>!</p>
                </section>

                <div class="px-4 pb-4">
                    <div class="relative">
                        <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 opacity-50"></i>
                        <input type="text" id="tsSearchInput" class="input-neon w-full pl-12" placeholder="Search for snacks, drinks..." onkeyup="filterTuckshopProducts()">
                    </div>
                </div>
            `;

            const categories = [
                { id: 'snacks', label: 'Snacks & Biscuits', icon: 'fa-cookie-bite' },
                { id: 'drinks', label: 'Drinks', icon: 'fa-bottle-water' },
                { id: 'sweets', label: 'Sweets', icon: 'fa-candy-cane' },
                { id: 'stationery', label: 'Stationery', icon: 'fa-pen' },
                { id: 'essentials', label: 'Essentials & Care', icon: 'fa-pump-soap' }
            ];

            categories.forEach(cat => {
                html += `
                <section id="ts-${cat.id}" class="menu-category">
                    <div class="category-header">
                        <div class="category-icon" style="background:var(--ts-card-bg); border:2px solid var(--ts-accent); width:60px; height:60px; border-radius:50%; display:flex; align-items:center; justify-content:center; font-size:1.5rem; color:var(--ts-accent); box-shadow:0 4px 10px rgba(0,0,0,0.1);">
                            <i class="fa-solid ${cat.icon}"></i>
                        </div>
                        <h2>${cat.label}</h2>
                    </div>
                    <div class="product-grid">
                        ${products.filter(p => p.category === cat.id).map(p => {
                            const prodName = String(p.name || '');
                            const prodPrice = typeof p.price === 'number' ? p.price : 0;
                            const prodStock = typeof p.stockCount === 'number' ? p.stockCount : 100;
                            const prodIcon = p.icon || '🛒';
                            const prodCat = p.category || cat.id;
                            const safeName = prodName.replace(/'/g, "\\'");
                            const outOfStock = prodStock <= 0;
                            const outOfStockAttr = outOfStock ? 'disabled style="opacity: 0.5; cursor: not-allowed;"' : '';
                            const outOfStockLabel = outOfStock ? 'Out of Stock' : 'Add to Cart';
                            // Admin: reference image shows admins get:
                            //   - absolute-positioned ADMIN pill top-left of card
                            //   - price badge removed (only when not-admin)
                            //   - editors (price/stock labels + big inputs) interleaved before Add to Cart
                            //   - no explicit save button — autosave on blur/Enter/change
                            // Autosave wiring uses saveTuckshopMenuEditAuto helper (autosave debounced)
                            // on every field blur / Enter / number change.
                            const adminBadge = isTuckAdmin
                                ? `<div class="ts-card-admin-badge" title="Admin edit mode"
                                       style="position:absolute; top:10px; left:10px; z-index:3;
                                              padding:4px 14px; border-radius:999px;
                                              background:linear-gradient(135deg,#C6B07E 0%,#b08a4a 100%);
                                              color:#fff; font-size:0.72rem; font-weight:800;
                                              letter-spacing:0.08em; text-transform:uppercase;
                                              box-shadow:0 4px 12px rgba(176,138,74,0.25);">ADMIN</div>`
                                : '';
                            const priceBlock = isTuckAdmin
                                ? `<div style="margin-top:8px; margin-bottom:10px; text-align:left;">
                                       <div style="font-size:0.72rem; font-weight:700; letter-spacing:0.08em; text-transform:uppercase; color:#111; opacity:0.75; margin-bottom:6px;">Price (₦)</div>
                                       <input type="number" min="0" step="1" value="${prodPrice}" data-last-value="${prodPrice}"
                                           class="ts-menu-price-input" data-ts-product="${escapeHtml(prodName)}" data-ts-field="price"
                                           onkeydown="if(event.key==='Enter'){this.blur();}"
                                           onchange="saveTuckshopMenuEditAuto(this, '${safeName}', 'price');"
                                           onblur="saveTuckshopMenuEditAuto(this, '${safeName}', 'price');"
                                           style="width:100%; height:44px; border:1px solid rgba(170,170,170,0.35); border-radius:12px; padding:8px 12px; font-size:1rem; font-weight:600; background:#ffffff; color:#111111; box-sizing:border-box; outline:none; transition:border-color 0.15s ease, box-shadow 0.15s ease;"
                                           onfocus="this.style.borderColor='rgba(198,176,126,0.9)';this.style.boxShadow='0 0 0 3px rgba(198,176,126,0.18)';this.style.outline='none';"
                                           onfocusout="this.style.borderColor='rgba(170,170,170,0.35)';this.style.boxShadow='none';">
                                   </div>`
                                : `<div class="product-price">₦${prodPrice.toLocaleString()}</div>`;
                            const stockBlock = isTuckAdmin
                                ? `<div style="margin-bottom:12px; text-align:left;">
                                       <div style="font-size:0.72rem; font-weight:700; letter-spacing:0.08em; text-transform:uppercase; color:#111; opacity:0.75; margin-bottom:6px;">Stock (Qty)</div>
                                       <input type="number" min="0" step="1" value="${prodStock}" data-last-value="${prodStock}"
                                           class="ts-menu-stock-input" data-ts-product="${escapeHtml(prodName)}" data-ts-field="stock"
                                           onkeydown="if(event.key==='Enter'){this.blur();}"
                                           onchange="saveTuckshopMenuEditAuto(this, '${safeName}', 'stock');"
                                           onblur="saveTuckshopMenuEditAuto(this, '${safeName}', 'stock');"
                                           style="width:100%; height:44px; border:1px solid rgba(170,170,170,0.35); border-radius:12px; padding:8px 12px; font-size:1rem; font-weight:600; background:#ffffff; color:#111111; box-sizing:border-box; outline:none; transition:border-color 0.15s ease, box-shadow 0.15s ease;"
                                           onfocus="this.style.borderColor='rgba(198,176,126,0.9)';this.style.boxShadow='0 0 0 3px rgba(198,176,126,0.18)';this.style.outline='none';"
                                           onfocusout="this.style.borderColor='rgba(170,170,170,0.35)';this.style.boxShadow='none';">
                                   </div>`
                                : `<div class="stock-label-stockonly">Stock: ${prodStock}</div>`;
                            return `
                            <article class="product-card" data-name="${prodName.toLowerCase()}" style="position:relative; padding-top:${isTuckAdmin ? '46px' : ''};">
                                ${adminBadge}
                                <div class="product-image" onclick="openTuckshopImageModal('${prodIcon}', '${prodName}')">${prodIcon}</div>
                                <h3 class="product-name">${escapeHtml(prodName)}</h3>
                                ${priceBlock}
                                ${stockBlock}
                                <button class="add-btn" onclick="addToTuckshopCart('${prodName}', ${prodPrice}, '${prodIcon}', '${prodCat}')" ${outOfStockAttr}>${outOfStockLabel}</button>
                            </article>
                            `;
                        }).join('')}
                    </div>
                </section>
                `;
            });

            html += `
                <div class="cart-icon-fixed" id="tsCartIcon" onclick="toggleTuckshopCart()">
                    <i class="fa-solid fa-basket-shopping"></i>
                    <span class="cart-count" id="tsCartCount">0</span>
                </div>

                <div class="ts-cart-overlay" id="tsCartOverlay" onclick="toggleTuckshopCart()">
                    <div class="ts-cart-drawer" id="tsCartDrawer" onclick="event.stopPropagation()">
                        <div class="ts-cart-header">
                            <h2>Your Basket</h2>
                            <button class="ts-close-cart" onclick="toggleTuckshopCart()">&times;</button>
                        </div>
                        <div class="ts-cart-items" id="tsCartItems">
                            <p style="text-align:center; opacity:0.5; margin-top:20px;">Your cart is empty!</p>
                        </div>
                        <div class="ts-cart-footer">
                            <div class="ts-cart-total">
                                <span>Total:</span>
                                <span id="tsCartTotal">₦0</span>
                            </div>
                            <div class="ts-cart-actions">
                                <button class="ts-clear-cart-btn" onclick="clearTuckshopCart()">Clear</button>
                                <button class="ts-checkout-btn" onclick="openTuckshopCheckout()">Checkout</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div id="tsCheckoutModal" class="ts-modal">
                    <div class="ts-modal-content">
                        <span class="ts-close-btn" onclick="closeTuckshopCheckout()">&times;</span>
                        <h2>Confirm Order</h2>
                        <div class="bg-black/5 p-4 rounded-xl mb-6 text-center">
                            <p class="text-sm opacity-60 mb-1">Total to Pay</p>
                            <p id="tsCheckoutTotal" class="text-2xl font-bold text-[var(--ts-accent)]">₦0</p>
                        </div>
                        <p class="text-center text-sm mb-6">Ordering as: <br><strong>${currentUser.realName || currentUser.codeName}</strong></p>
                        <div class="flex gap-4">
                            <button class="btn-cancel flex-1" onclick="closeTuckshopCheckout()">Cancel</button>
                            <button class="btn-apply flex-1" id="tsConfirmOrderBtn" onclick="confirmTuckshopOrder()">Place Order</button>
                        </div>
                    </div>
                </div>

                <div id="tsImageModal" class="ts-modal" onclick="closeTuckshopImageModal()">
                    <div class="ts-modal-content text-center" onclick="event.stopPropagation()">
                        <span class="ts-close-btn" onclick="closeTuckshopImageModal()">&times;</span>
                        <div id="tsModalIcon" style="font-size: 8rem; margin: 20px 0;"></div>
                        <h2 id="tsModalTitle"></h2>
                    </div>
                </div>

                <footer class="ts-footer">
                    <div class="ts-footer-logo"><i class="fa-solid fa-utensils"></i> CKA Tuckshop</div>
                    <div class="ts-socials">
                        <a href="#"><i class="fa-brands fa-instagram"></i></a>
                        <a href="#"><i class="fa-brands fa-whatsapp"></i></a>
                        <a href="#"><i class="fa-brands fa-tiktok"></i></a>
                    </div>
                    <p class="ts-copyright">© ${new Date().getFullYear()} CKA Tuckshop. Good food, good mood.</p>
                </footer>

                ${isTuckAdmin ? `
                <!-- ================ ADMIN POPUP (hidden by default) ================ -->
                <div class="ts-admin-popup-overlay" id="tsAdminPopup" onclick="if(event.target===this)closeTuckshopAdmin()">
                    <div class="ts-admin-popup-container" id="tsAdminPopupContainer" onclick="event.stopPropagation()">

                        <!-- OBVIOUS EXIT BUTTON (top-right of popup, outside admin UI box) -->
                        <button class="ts-admin-exit-btn" onclick="closeTuckshopAdmin()" title="Close Admin Panel (ESC)">
                            <i class="fa-solid fa-xmark"></i>
                            <span>Exit Admin</span>
                        </button>

                        <!-- Second EXIT button in header (for easy reach) -->
                        <button class="ts-admin-exit-btn-mobile" onclick="closeTuckshopAdmin()" title="Back to Tuckshop Menu">
                            <i class="fa-solid fa-arrow-left"></i>
                            <span>Back to Menu</span>
                        </button>

                        <!-- ============ TSA Admin View (copy from original) ============ -->
                        <div class="ts-admin-view ts-admin-view-popup" id="tuckshopViewAdmin">
                            <aside class="tsa-sidebar" id="tsaSidebar">
                                <div class="p-5 pb-3">
                                    <div class="flex items-center gap-2.5">
                                        <div class="w-9 h-9 rounded-lg flex items-center justify-center" style="background: var(--tsa-accent);">
                                            <span class="text-white font-semibold text-xs" style="font-family:'Playfair Display',serif;">CK</span>
                                        </div>
                                        <div>
                                            <h3 class="text-sm text-white leading-tight" style="font-family:'Playfair Display',serif;">CKA Tuckshop</h3>
                                            <p class="text-[8px] tracking-[0.2em] uppercase" style="color: var(--tsa-muted); filter: brightness(1.6);">${adminRoleLabel}</p>
                                        </div>
                                    </div>
                                </div>

                                <nav class="mt-4 flex-1 tsa-sidebar-nav">
                                    <div class="tsa-nav-item active" onclick="tsaSwitchNav(this,'dashboard')">
                                        <i data-lucide="layout-dashboard" style="width:16px;height:16px;"></i>
                                        <span>Dashboard</span>
                                        <span class="tsa-badge-count" id="tsaPendingBadge">0</span>
                                    </div>
                                    <div class="tsa-nav-item" onclick="tsaSwitchNav(this,'orders')">
                                        <i data-lucide="shopping-bag" style="width:16px;height:16px;"></i>
                                        <span>Orders</span>
                                    </div>
                                    <div class="tsa-nav-item" onclick="tsaSwitchNav(this,'inventory')">
                                        <i data-lucide="package" style="width:16px;height:16px;"></i>
                                        <span>Inventory</span>
                                    </div>
                                    <div class="tsa-nav-item" onclick="tsaSwitchNav(this,'reports')">
                                        <i data-lucide="bar-chart-3" style="width:16px;height:16px;"></i>
                                        <span>Reports</span>
                                    </div>
                                    <div class="tsa-nav-item" onclick="tsaSwitchNav(this,'settings')">
                                        <i data-lucide="settings" style="width:16px;height:16px;"></i>
                                        <span>Settings</span>
                                    </div>
                                </nav>

                                <div class="p-5 border-t" style="border-color: rgba(255,255,255,0.06);">
                                    <div class="flex items-center gap-2.5">
                                        <div class="w-8 h-8 rounded-full flex items-center justify-center" style="background: var(--tsa-accent);">
                                            <span class="text-white text-[10px] font-semibold">${meInitials}</span>
                                        </div>
                                        <div>
                                            <p class="text-white text-[11px] font-medium">${escapeHtml(me)}</p>
                                            <p class="text-[9px]" style="color:rgba(255,255,255,0.5);">${escapeHtml(meEmail)}</p>
                                        </div>
                                    </div>
                                </div>
                            </aside>

                            <div class="tsa-overlay hidden" id="tsaOverlay" onclick="tsaToggleSidebar()"></div>

                            <div class="tsa-main-wrap" id="tsaMainWrap">
                                <header class="tsa-topbar">
                                    <div class="flex items-center gap-3">
                                        <button onclick="tsaToggleSidebar()" class="tsa-sidebar-toggle p-1.5 rounded-lg hover:opacity-60 transition-opacity" style="color: var(--tsa-muted);">
                                            <i data-lucide="menu" style="width:18px;height:18px;"></i>
                                        </button>
                                        <h2 class="tsa-page-title text-lg" style="font-family:'Playfair Display',serif; color:var(--tsa-text); transition:color 0.5s ease;">Dashboard</h2>
                                    </div>
                                    <div class="flex items-center gap-2">
                                        <button class="p-2 rounded-lg border flex items-center gap-1.5 transition-all hover:border-[var(--tsa-accent)]" style="border-color:var(--tsa-border); background:var(--tsa-card-bg); color:var(--tsa-muted);" onclick="triggerTuckshopBackup()" title="Backup to Supabase">
                                            <i data-lucide="cloud-upload" style="width:15px;height:15px;"></i>
                                        </button>
                                        <button class="p-2 rounded-lg border flex items-center gap-1.5 transition-all hover:border-[var(--tsa-accent)]" style="border-color:var(--tsa-border); background:var(--tsa-card-bg); color:var(--tsa-muted);" onclick="closeTuckshopAdmin()" title="Browse menu as customer">
                                            <i data-lucide="utensils" style="width:15px;height:15px;"></i>
                                        </button>
                                        <button class="hidden sm:flex items-center gap-1.5 px-3 py-2 text-white text-[11px] font-medium tracking-wide rounded-lg transition-all hover:opacity-90" style="background: var(--tsa-accent);" onclick="tsaOpenNewOrder()">
                                            <i data-lucide="plus" style="width:13px;height:13px;"></i>
                                            New Order
                                        </button>
                                    </div>
                                </header>

                                <div class="tsa-page-content">

                                    <!-- DASHBOARD -->
                                    <div class="tsa-page" id="tsa-page-dashboard">
                                        <div class="tsa-stat-grid">
                                            <div class="tsa-stat-card tsa-anim tsa-d1">
                                                <div class="flex items-center justify-between mb-3">
                                                    <div class="w-9 h-9 rounded-lg flex items-center justify-center" style="background:var(--tsa-accent-light);">
                                                        <i data-lucide="shopping-bag" style="width:17px;height:17px;color:var(--tsa-accent);"></i>
                                                    </div>
                                                    <span class="text-[9px] font-semibold px-2 py-0.5 rounded-full" id="tsaTodayDelta" style="color:#059669;background:#D1FAE5;">live</span>
                                                </div>
                                                <p class="text-xl font-medium" style="font-family:'Playfair Display',serif;color:var(--tsa-text);" id="tsaTodayOrders">0</p>
                                                <p class="text-[11px] mt-1" style="color:var(--tsa-muted);">Today's Orders</p>
                                            </div>
                                            <div class="tsa-stat-card tsa-anim tsa-d2">
                                                <div class="flex items-center justify-between mb-3">
                                                    <div class="w-9 h-9 rounded-lg flex items-center justify-center" style="background:#FEF3C7;">
                                                        <i data-lucide="clock" style="width:17px;height:17px;color:#D97706;"></i>
                                                    </div>
                                                    <span class="text-[9px] font-semibold px-2 py-0.5 rounded-full" style="color:#92400E;background:#FEF3C7;">Action</span>
                                                </div>
                                                <p class="text-xl font-medium" style="font-family:'Playfair Display',serif;color:var(--tsa-text);" id="tsaPendingCount">0</p>
                                                <p class="text-[11px] mt-1" style="color:var(--tsa-muted);">Pending / Processing</p>
                                            </div>
                                            <div class="tsa-stat-card tsa-anim tsa-d3">
                                                <div class="flex items-center justify-between mb-3">
                                                    <div class="w-9 h-9 rounded-lg flex items-center justify-center" style="background:#D1FAE5;">
                                                        <i data-lucide="naira" style="width:17px;height:17px;color:#059669;"></i>
                                                    </div>
                                                    <span class="text-[9px] font-semibold px-2 py-0.5 rounded-full" style="color:#065F46;background:#D1FAE5;">7d</span>
                                                </div>
                                                <p class="text-xl font-medium" style="font-family:'Playfair Display',serif;color:var(--tsa-text);" id="tsaWeekRevenue">₦0</p>
                                                <p class="text-[11px] mt-1" style="color:var(--tsa-muted);">Last 7 Days</p>
                                            </div>
                                            <div class="tsa-stat-card tsa-anim tsa-d4">
                                                <div class="flex items-center justify-between mb-3">
                                                    <div class="w-9 h-9 rounded-lg flex items-center justify-center" style="background:#DBEAFE;">
                                                        <i data-lucide="receipt" style="width:17px;height:17px;color:#2563EB;"></i>
                                                    </div>
                                                    <span class="text-[9px] font-semibold px-2 py-0.5 rounded-full" style="color:#1E40AF;background:#DBEAFE;">All</span>
                                                </div>
                                                <p class="text-xl font-medium" style="font-family:'Playfair Display',serif;color:var(--tsa-text);" id="tsaTotalSales">0</p>
                                                <p class="text-[11px] mt-1" style="color:var(--tsa-muted);">Total Fulfilled</p>
                                            </div>
                                        </div>

                                        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 tsa-anim tsa-d5">
                                            <div class="lg:col-span-2 tsa-table-wrap">
                                                <div class="p-5 pb-3 flex flex-col sm:flex-row sm:items-center justify-between gap-3" style="border-bottom:1px solid var(--tsa-border);">
                                                    <h3 class="text-base" style="font-family:'Playfair Display',serif;color:var(--tsa-text);">Recent Orders</h3>
                                                    <div class="flex items-center gap-2 flex-wrap">
                                                        <div class="flex items-center rounded-lg p-0.5 gap-0.5" style="background:var(--tsa-accent-light);">
                                                            <button class="tsa-filter-btn active" onclick="tsaFilterStatus(this,'all')">All</button>
                                                            <button class="tsa-filter-btn" onclick="tsaFilterStatus(this,'pending')">Pending</button>
                                                            <button class="tsa-filter-btn" onclick="tsaFilterStatus(this,'processing')">Prep</button>
                                                            <button class="tsa-filter-btn" onclick="tsaFilterStatus(this,'verified')">Done</button>
                                                            <button class="tsa-filter-btn" onclick="tsaFilterStatus(this,'rejected')">Rejected</button>
                                                        </div>
                                                    </div>
                                                </div>
                                                <div class="overflow-x-auto">
                                                    <table class="w-full">
                                                        <thead>
                                                            <tr style="border-bottom:1px solid var(--tsa-border);">
                                                                <th class="tsa-table-head text-left py-3 px-5">Order</th>
                                                                <th class="tsa-table-head text-left py-3 px-3">Customer</th>
                                                                <th class="tsa-table-head text-left py-3 px-3 hidden sm:table-cell">Items</th>
                                                                <th class="tsa-table-head text-left py-3 px-3">Amount</th>
                                                                <th class="tsa-table-head text-left py-3 px-3">Status</th>
                                                                <th class="tsa-table-head text-right py-3 px-5">Act</th>
                                                            </tr>
                                                        </thead>
                                                        <tbody id="tsaOrderBody"></tbody>
                                                    </table>
                                                </div>
                                            </div>

                                            <div class="tsa-brand-panel">
                                                <div class="relative z-10">
                                                    <div class="w-16 h-16 rounded-2xl flex items-center justify-center mx-auto mb-5" style="background: var(--tsa-accent);">
                                                        <span class="text-white text-2xl font-medium" style="font-family:'Playfair Display',serif;">CK</span>
                                                    </div>
                                                    <h3 class="text-2xl text-white mb-2" style="font-family:'Playfair Display',serif;">CKA Tuckshop</h3>
                                                    <p class="text-xs text-white/50 mb-8 italic" style="font-family:'Playfair Display',serif;">Good food, good mood.</p>
                                                    <div class="text-left text-[11px] space-y-2 px-2 mb-6" style="color:rgba(255,255,255,0.55);">
                                                        <div class="flex justify-between"><span>Products</span><b style="color:#fff;" id="tsaProductCount">0</b></div>
                                                        <div class="flex justify-between"><span>Low stock</span><b style="color:#FCD34D;" id="tsaLowStock">0</b></div>
                                                        <div class="flex justify-between"><span>Out of stock</span><b style="color:#FCA5A5;" id="tsaOutOfStock">0</b></div>
                                                    </div>
                                                    <div class="flex items-center justify-center gap-4 mb-4">
                                                        <a href="#" class="w-9 h-9 rounded-full border border-white/10 flex items-center justify-center text-white/40 hover:text-white hover:border-white/30 transition-all"><i data-lucide="instagram" style="width:14px;height:14px;"></i></a>
                                                        <a href="#" class="w-9 h-9 rounded-full border border-white/10 flex items-center justify-center text-white/40 hover:text-white hover:border-white/30 transition-all"><i data-lucide="twitter" style="width:14px;height:14px;"></i></a>
                                                        <a href="#" class="w-9 h-9 rounded-full border border-white/10 flex items-center justify-center text-white/40 hover:text-white hover:border-white/30 transition-all"><i data-lucide="facebook" style="width:14px;height:14px;"></i></a>
                                                    </div>
                                                    <p class="text-[9px] text-white/25 tracking-wider">© ${new Date().getFullYear()} CKA Tuckshop. All rights reserved.</p>
                                                </div>
                                            </div>
                                        </div>
                                    </div>

                                    <!-- ORDERS PAGE -->
                                    <div class="tsa-page hidden" id="tsa-page-orders">
                                        <div class="tsa-table-wrap">
                                            <div class="p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-3" style="border-bottom:1px solid var(--tsa-border);">
                                                <h3 class="text-base" style="font-family:'Playfair Display',serif;color:var(--tsa-text);">All Orders</h3>
                                                <div class="relative w-56">
                                                    <i data-lucide="search" style="width:14px;height:14px;position:absolute;left:12px;top:50%;transform:translateY(-50%);color:var(--tsa-muted);"></i>
                                                    <input type="text" placeholder="Search orders..." class="tsa-search-box" oninput="tsaSearchOrders(this.value)">
                                                </div>
                                            </div>
                                            <div class="overflow-x-auto">
                                                <table class="w-full">
                                                    <thead>
                                                        <tr style="border-bottom:1px solid var(--tsa-border);">
                                                            <th class="tsa-table-head text-left py-3 px-5">Order</th>
                                                            <th class="tsa-table-head text-left py-3 px-3">Customer</th>
                                                            <th class="tsa-table-head text-left py-3 px-3">Items</th>
                                                            <th class="tsa-table-head text-left py-3 px-3">Amount</th>
                                                            <th class="tsa-table-head text-left py-3 px-3">Status</th>
                                                            <th class="tsa-table-head text-left py-3 px-3 hidden md:table-cell">Time</th>
                                                            <th class="tsa-table-head text-right py-3 px-5">Act</th>
                                                        </tr>
                                                    </thead>
                                                    <tbody id="tsaAllOrdersBody"></tbody>
                                                </table>
                                            </div>
                                        </div>
                                    </div>

                                    <!-- INVENTORY PAGE -->
                                    <div class="tsa-page hidden" id="tsa-page-inventory">
                                        <div class="tsa-table-wrap">
                                            <div class="p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-3" style="border-bottom:1px solid var(--tsa-border);">
                                                <h3 class="text-base" style="font-family:'Playfair Display',serif;color:var(--tsa-text);">Inventory &amp; Pricing</h3>
                                                <div class="relative w-56">
                                                    <i data-lucide="search" style="width:14px;height:14px;position:absolute;left:12px;top:50%;transform:translateY(-50%);color:var(--tsa-muted);"></i>
                                                    <input type="text" placeholder="Search products…" class="tsa-search-box" id="tsaInventorySearch" oninput="tsaRenderInventory()">
                                                </div>
                                            </div>
                                            <div class="overflow-x-auto">
                                                <table class="w-full">
                                                    <thead>
                                                        <tr style="border-bottom:1px solid var(--tsa-border);">
                                                            <th class="tsa-table-head text-left py-3 px-5">Product</th>
                                                            <th class="tsa-table-head text-left py-3 px-3">Category</th>
                                                            <th class="tsa-table-head text-left py-3 px-3">Price (₦)</th>
                                                            <th class="tsa-table-head text-left py-3 px-3">Stock</th>
                                                            <th class="tsa-table-head text-right py-3 px-5">Save</th>
                                                        </tr>
                                                    </thead>
                                                    <tbody id="tsaInventoryBody"></tbody>
                                                </table>
                                            </div>
                                        </div>
                                    </div>

                                    <!-- REPORTS PAGE -->
                                    <div class="tsa-page hidden" id="tsa-page-reports">
                                        <div class="tsa-table-wrap p-8">
                                            <h3 class="text-lg mb-6" style="font-family:'Playfair Display',serif;color:var(--tsa-text);">Sales Report</h3>
                                            <div class="grid grid-cols-1 sm:grid-cols-3 gap-5 mb-8">
                                                <div class="tsa-report-card">
                                                    <p class="text-[10px] tracking-[0.12em] uppercase font-semibold mb-1" style="color:var(--tsa-muted);">Today</p>
                                                    <p class="text-2xl font-medium" style="font-family:'Playfair Display',serif;color:var(--tsa-text);" id="tsaRepToday">₦0</p>
                                                    <p class="text-[11px] mt-1" style="color:var(--tsa-muted);"><span id="tsaRepTodayCount">0</span> orders</p>
                                                </div>
                                                <div class="tsa-report-card">
                                                    <p class="text-[10px] tracking-[0.12em] uppercase font-semibold mb-1" style="color:var(--tsa-muted);">This Week</p>
                                                    <p class="text-2xl font-medium" style="font-family:'Playfair Display',serif;color:var(--tsa-text);" id="tsaRepWeek">₦0</p>
                                                    <p class="text-[11px] mt-1" style="color:var(--tsa-muted);"><span id="tsaRepWeekCount">0</span> orders</p>
                                                </div>
                                                <div class="tsa-report-card">
                                                    <p class="text-[10px] tracking-[0.12em] uppercase font-semibold mb-1" style="color:var(--tsa-muted);">This Month</p>
                                                    <p class="text-2xl font-medium" style="font-family:'Playfair Display',serif;color:var(--tsa-text);" id="tsaRepMonth">₦0</p>
                                                    <p class="text-[11px] mt-1" style="color:var(--tsa-muted);"><span id="tsaRepMonthCount">0</span> orders</p>
                                                </div>
                                            </div>
                                            <p class="text-[10px] tracking-[0.12em] uppercase font-semibold mb-4" style="color:var(--tsa-muted);">Daily Sales (Last 7 Days)</p>
                                            <div class="flex items-end gap-3 h-40" id="tsaChart"></div>
                                        </div>
                                    </div>

                                    <!-- SETTINGS PAGE -->
                                    <div class="tsa-page hidden" id="tsa-page-settings">
                                        <div class="max-w-lg">

                                            <!-- STUDENT SPENDING LIMIT CARD (Tuckshop admins) -->
                                            <div class="tsa-table-wrap p-8 mb-5">
                                                <div class="flex items-start gap-3 mb-3">
                                                    <div class="w-10 h-10 rounded-xl flex items-center justify-center flex-shrink-0" style="background:var(--tsa-accent); opacity:0.9; color:#fff;">
                                                        <i class="fa-solid fa-piggy-bank text-sm"></i>
                                                    </div>
                                                    <div class="flex-1">
                                                        <h3 class="text-lg mb-0.5" style="font-family:'Playfair Display',serif;color:var(--tsa-text);">Student Spending Limit</h3>
                                                        <p class="text-xs mb-0" style="color:var(--tsa-muted);">Maximum food order total per checkout (snacks, drinks, sweets).</p>
                                                    </div>
                                                </div>
                                                <p id="tsaCfgHint" class="text-xs mb-5" style="color:var(--tsa-muted);"></p>
                                                <div class="space-y-4">
                                                    <div>
                                                        <label class="text-[10px] tracking-[0.12em] uppercase font-semibold block mb-1.5" style="color:var(--tsa-muted);">Limit per Order (₦)</label>
                                                        <input type="number" min="0" step="100" id="tsaCfgSpendingLimit" data-last-value="800"
                                                               onkeydown="if(event.key==='Enter')tsaSaveSetting('spending');"
                                                               onblur="if(this.value!==this.dataset.lastValue)tsaSaveSetting('spending');"
                                                               class="tsa-search-box !pl-4 !h-[44px]" style="font-size:1rem; font-weight:600;">
                                                    </div>
                                                    <button id="tsaBtnSaveSpending" data-tsa-save="spending" onclick="tsaSaveSetting('spending')"
                                                            class="px-5 py-2.5 text-white text-[11px] font-medium tracking-wide rounded-lg transition-all hover:opacity-90 min-h-[44px]"
                                                            style="background:var(--tsa-accent);">
                                                        <i class="fa-solid fa-floppy-disk mr-1.5"></i> Save Spending Limit
                                                    </button>
                                                </div>
                                            </div>

                                            <!-- DEFAULT STUDENT BALANCE CARD (Accounts role) -->
                                            <div class="tsa-table-wrap p-8 mb-5">
                                                <div class="flex items-start gap-3 mb-3">
                                                    <div class="w-10 h-10 rounded-xl flex items-center justify-center flex-shrink-0" style="background:linear-gradient(135deg,#059669,#022c22); color:#fff;">
                                                        <i class="fa-solid fa-coins text-sm"></i>
                                                    </div>
                                                    <div class="flex-1">
                                                        <h3 class="text-lg mb-0.5" style="font-family:'Playfair Display',serif;color:var(--tsa-text);">Default Student Balance</h3>
                                                        <p class="text-xs mb-0" style="color:var(--tsa-muted);">Starting balance for new students and bulk reset (Accounts only).</p>
                                                    </div>
                                                </div>
                                                <div class="space-y-4">
                                                    <div>
                                                        <label class="text-[10px] tracking-[0.12em] uppercase font-semibold block mb-1.5" style="color:var(--tsa-muted);">Default Balance (₦)</label>
                                                        <input type="number" min="0" step="1000" id="tsaCfgDefaultBalance" data-last-value="20000"
                                                               onkeydown="if(event.key==='Enter')tsaSaveSetting('balance');"
                                                               onblur="if(this.value!==this.dataset.lastValue)tsaSaveSetting('balance');"
                                                               class="tsa-search-box !pl-4 !h-[44px]" style="font-size:1rem; font-weight:600;">
                                                    </div>
                                                    <button id="tsaBtnSaveBalance" data-tsa-save="balance" onclick="tsaSaveSetting('balance')"
                                                            class="px-5 py-2.5 text-white text-[11px] font-medium tracking-wide rounded-lg transition-all hover:opacity-90 min-h-[44px]"
                                                            style="background:linear-gradient(135deg,#059669,#14532D);">
                                                        <i class="fa-solid fa-pen-to-square mr-1.5"></i> Save Default Balance
                                                    </button>
                                                </div>
                                            </div>

                                            <div class="tsa-table-wrap p-8 mb-5">
                                                <h3 class="text-lg mb-1" style="font-family:'Playfair Display',serif;color:var(--tsa-text);">Appearance</h3>
                                                <p class="text-xs mb-6" style="color:var(--tsa-muted);">Choose a theme to personalize your dashboard look.</p>
                                                <p class="text-[10px] tracking-[0.12em] uppercase font-semibold mb-3" style="color:var(--tsa-muted);">Theme</p>
                                                <div class="flex items-center gap-3 mb-6 flex-wrap" id="tsaThemeDots">
                                                    <div class="text-center"><div class="tsa-theme-dot active" data-tsa-theme="gold" style="background:linear-gradient(135deg,#C6B07E,#1c1917);" onclick="tsaSetTheme(this,'gold')"></div><p class="text-[9px] mt-1.5" style="color:var(--tsa-muted);">Gold</p></div>
                                                    <div class="text-center"><div class="tsa-theme-dot" data-tsa-theme="ocean" style="background:linear-gradient(135deg,#3B82F6,#0F172A);" onclick="tsaSetTheme(this,'ocean')"></div><p class="text-[9px] mt-1.5" style="color:var(--tsa-muted);">Ocean</p></div>
                                                    <div class="text-center"><div class="tsa-theme-dot" data-tsa-theme="forest" style="background:linear-gradient(135deg,#059669,#14532D);" onclick="tsaSetTheme(this,'forest')"></div><p class="text-[9px] mt-1.5" style="color:var(--tsa-muted);">Forest</p></div>
                                                    <div class="text-center"><div class="tsa-theme-dot" data-tsa-theme="sunset" style="background:linear-gradient(135deg,#EA580C,#431407);" onclick="tsaSetTheme(this,'sunset')"></div><p class="text-[9px] mt-1.5" style="color:var(--tsa-muted);">Sunset</p></div>
                                                    <div class="text-center"><div class="tsa-theme-dot" data-tsa-theme="mono" style="background:linear-gradient(135deg,#94a3b8,#0a0a0a);" onclick="tsaSetTheme(this,'mono')"></div><p class="text-[9px] mt-1.5" style="color:var(--tsa-muted);">Mono</p></div>
                                                </div>
                                                <p class="text-[10px] tracking-[0.12em] uppercase font-semibold mb-3" style="color:var(--tsa-muted);">Preview</p>
                                                <div class="rounded-lg border p-4 flex items-center gap-3" style="border-color:var(--tsa-border);">
                                                    <div class="w-8 h-8 rounded-lg flex items-center justify-center" style="background:var(--tsa-accent);"><span class="text-white text-[10px] font-semibold">CK</span></div>
                                                    <div class="flex-1">
                                                        <div class="h-2.5 rounded-full w-3/4 mb-1.5" style="background:var(--tsa-accent); opacity:0.6;"></div>
                                                        <div class="h-2 rounded-full w-1/2" style="background:var(--tsa-border);"></div>
                                                    </div>
                                                    <div class="h-7 w-16 rounded-md" style="background:var(--tsa-accent); opacity:0.3;"></div>
                                                </div>
                                            </div>
                                            <div class="tsa-table-wrap p-8">
                                                <h3 class="text-lg mb-1" style="font-family:'Playfair Display',serif;color:var(--tsa-text);">Shop Info</h3>
                                                <p class="text-xs mb-6" style="color:var(--tsa-muted);">Update your tuckshop details.</p>
                                                <div class="space-y-4">
                                                    <div><label class="text-[10px] tracking-[0.12em] uppercase font-semibold block mb-1.5" style="color:var(--tsa-muted);">Shop Name</label><input type="text" value="CKA Tuckshop" class="tsa-search-box !pl-4"></div>
                                                    <div><label class="text-[10px] tracking-[0.12em] uppercase font-semibold block mb-1.5" style="color:var(--tsa-muted);">Tagline</label><input type="text" value="Good food, good mood." class="tsa-search-box !pl-4"></div>
                                                    <button class="px-5 py-2.5 text-white text-[11px] font-medium tracking-wide rounded-lg transition-all hover:opacity-90" style="background:var(--tsa-accent);" onclick="showToast('Settings saved!','success')">Save Changes</button>
                                                </div>
                                            </div>
                                        </div>
                                    </div>

                                </div>
                            </div>

                            <!-- Inner TSA Modal (for order details view etc) -->
                            <div class="tsa-modal-overlay" id="tsaModal" onclick="if(event.target===this)tsaCloseModal()">
                                <div class="tsa-modal-box" id="tsaModalBox"></div>
                            </div>
                        </div>
                        <!-- /ts-admin-view -->
                    </div>
                    <!-- /ts-admin-popup-container -->
                </div>
                <!-- /ts-admin-popup-overlay -->
                ` : ''}
            </div>
            `;
            return html;
        }

        // ============================================
        // TUCKSHOP INTEGRATED LOGIC
        // ============================================
        let tuckshopCart = [];
        let tuckshopOrders = JSON.parse(localStorage.getItem('tuckshop_orders')) || [];
        let tuckshopProductsListener = null;
        let tuckshopOrdersListener = null;
        // New admin UI state
        let tsaFilter = 'all';
        let tsaSearch = '';
        let tsaIsAdminView = false;
        const TSA_THEMES = {
            gold:    { accent:'#C6B07E', light:'rgba(198,176,126,0.10)', glow:'rgba(198,176,126,0.25)' },
            ocean:   { accent:'#3B82F6', light:'rgba(59,130,246,0.10)',  glow:'rgba(59,130,246,0.25)'  },
            forest:  { accent:'#059669', light:'rgba(5,150,105,0.10)',  glow:'rgba(5,150,105,0.25)'  },
            sunset:  { accent:'#EA580C', light:'rgba(234,88,12,0.10)',  glow:'rgba(234,88,12,0.25)'  },
            mono:    { accent:'#94a3b8', light:'rgba(148,163,184,0.12)',glow:'rgba(148,163,184,0.22)' }
        };

        function tsaIsAdmin() {
            const stockUserEmail = (currentUser.email || '').toLowerCase();
            const stockUserRole = (currentUser.role || '').toLowerCase();
            return currentUser.role === 'admin' ||
                   currentUser.role === 'pre-admin' ||
                   currentUser.role === 'accounts' ||
                   currentUser.role === 'veto-admin' ||
                   currentUser.email === 'admin@ckaintl.com' ||
                   vetoAdminEmails.includes(currentUser.email || '') ||
                   (stockUserEmail.endsWith('@ckaintl.com') && stockUserRole !== 'student' && stockUserRole !== 'parent');
        }

        function tsaSwitchNav(el, page) {
            document.querySelectorAll('.tsa-nav-item').forEach(n => n.classList.remove('active'));
            if (el) el.classList.add('active');
            document.querySelectorAll('.tsa-page').forEach(p => p.style.display = 'none');
            const pg = document.getElementById('tsa-page-' + page);
            if (pg) pg.style.display = 'block';
            const titleEl = document.querySelector('.tsa-page-title');
            if (titleEl) titleEl.textContent = page.charAt(0).toUpperCase() + page.slice(1);
            if (page === 'reports' && typeof tsaRenderReports === 'function') tsaRenderReports();
            if (page === 'inventory' && typeof tsaRenderInventory === 'function') tsaRenderInventory();
            if (page === 'settings' && typeof tsaRenderSettings === 'function') tsaRenderSettings();
            if (window.innerWidth < 1024) {
                const sb = document.getElementById('tsaSidebar');
                const ov = document.getElementById('tsaOverlay');
                if (sb) sb.classList.remove('open');
                if (ov) ov.classList.add('hidden');
            }
            if (window.lucide && typeof lucide.createIcons === 'function') lucide.createIcons();
        }

        function tsaToggleSidebar() {
            if (window.innerWidth >= 1024) return;
            const sb = document.getElementById('tsaSidebar');
            const ov = document.getElementById('tsaOverlay');
            if (sb) sb.classList.toggle('open');
            if (ov) ov.classList.toggle('hidden');
        }

        function tsaNormalizeStatus(status) {
            const s = String(status || 'Pending').toLowerCase();
            if (s === 'verified' || s === 'complete' || s === 'completed') return 'completed';
            if (s === 'rejected' || s === 'denied' || s === 'cancelled') return 'rejected';
            if (s === 'processing' || s === 'prepping' || s === 'accepted') return 'processing';
            if (s === 'pending' || s === 'awaiting') return 'pending';
            return 'pending';
        }

        function tsaGetFilteredOrders() {
            const list = tuckshopOrders || [];
            let out = list;
            if (tsaFilter && tsaFilter !== 'all') {
                out = out.filter(o => tsaNormalizeStatus(o.status) === tsaFilter);
            }
            if (tsaSearch) {
                const q = tsaSearch.toLowerCase();
                out = out.filter(o => {
                    const id = String(o.id || '').toLowerCase();
                    const name = String(o.clientName || '').toLowerCase();
                    const items = String(o.items || '').toLowerCase();
                    const email = String(o.userEmail || '').toLowerCase();
                    return id.includes(q) || name.includes(q) || items.includes(q) || email.includes(q);
                });
            }
            return [...out].sort((a, b) => {
                const da = a.date || a.timestamp || Date.now();
                const db = b.date || b.timestamp || Date.now();
                const tsA = da && typeof da.toDate === 'function' ? da.toDate().getTime() : new Date(da).getTime();
                const tsB = db && typeof db.toDate === 'function' ? db.toDate().getTime() : new Date(db).getTime();
                return tsB - tsA;
            });
        }

        function tsaFormatOrderTime(order) {
            let d = order.date || order.timestamp;
            if (!d) return '';
            if (typeof d.toDate === 'function') d = d.toDate();
            else d = new Date(d);
            if (isNaN(d.getTime())) return '';
            return d.toLocaleString([], { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' });
        }

        function tsaGetInitials(name) {
            if (!name) return '?';
            const parts = String(name).split(/\s+/).filter(Boolean);
            if (parts.length === 1) return parts[0].charAt(0).toUpperCase();
            return (parts[0].charAt(0) + parts[parts.length - 1].charAt(0)).toUpperCase();
        }

        function tsaRenderOrderTable(targetId, list, showTimeCol) {
            const tbody = document.getElementById(targetId);
            if (!tbody) return;
            if (!list || list.length === 0) {
                tbody.innerHTML = `<tr><td colspan="${showTimeCol ? 7 : 6}" class="py-10 text-center opacity-50" style="color:var(--tsa-muted);">No orders found</td></tr>`;
                return;
            }
            const rows = [];
            list.forEach(order => {
                const statusNorm = tsaNormalizeStatus(order.status);
                const orderId = String(order.id || '');
                const clientName = escapeHtml(String(order.clientName || (order.userId ? 'Student' : 'Unknown')));
                const itemsVal = escapeHtml(String(order.items || ''));
                const totalVal = Number(order.total) || 0;
                const timeStr = showTimeCol ? tsaFormatOrderTime(order) : '';
                const canAct = statusNorm === 'pending' || statusNorm === 'processing';
                let actions = '';
                if (canAct) {
                    if (statusNorm === 'pending') {
                        actions = `
                            <div class="flex gap-2 items-center justify-end">
                                <button class="tsa-act-btn approve" onclick="tsaChangeStatus('${orderId}', 'processing')" title="Accept order">
                                    <i data-lucide="check"></i>
                                </button>
                                <button class="tsa-act-btn reject" onclick="tsaChangeStatus('${orderId}', 'rejected')" title="Reject order">
                                    <i data-lucide="x"></i>
                                </button>
                                <button class="tsa-act-btn" onclick="viewOrder('${orderId}')" title="View details">
                                    <i data-lucide="eye"></i>
                                </button>
                            </div>`;
                    } else {
                        actions = `
                            <div class="flex gap-2 items-center justify-end">
                                <button class="tsa-act-btn approve" onclick="tsaChangeStatus('${orderId}', 'completed')" title="Mark complete">
                                    <i data-lucide="package-check"></i>
                                </button>
                                <button class="tsa-act-btn reject" onclick="tsaChangeStatus('${orderId}', 'rejected')" title="Reject order">
                                    <i data-lucide="x"></i>
                                </button>
                                <button class="tsa-act-btn" onclick="viewOrder('${orderId}')" title="View details">
                                    <i data-lucide="eye"></i>
                                </button>
                            </div>`;
                    }
                } else {
                    actions = `<button class="tsa-act-btn" onclick="viewOrder('${orderId}')" title="View details"><i data-lucide="eye"></i></button>`;
                }
                const orderDisplayId = orderId.length > 10 ? orderId.substring(orderId.length - 6).toUpperCase() : orderId.toUpperCase();
                rows.push(`
                    <tr class="tsa-order-row">
                        <td>
                            <a href="javascript:void(0)" onclick="viewOrder('${orderId}')" class="font-mono text-sm font-semibold" style="color:var(--tsa-accent); text-decoration:none;">
                                #${orderDisplayId}
                            </a>
                        </td>
                        <td>
                            <div class="flex items-center gap-3">
                                <div class="tsa-avatar">${tsaGetInitials(order.clientName)}</div>
                                <div>
                                    <div class="font-medium" style="color:var(--tsa-text);">${clientName}</div>
                                    ${order.userEmail ? `<div class="text-xs opacity-60" style="color:var(--tsa-muted);">${escapeHtml(String(order.userEmail))}</div>` : ''}
                                </div>
                            </div>
                        </td>
                        <td ${showTimeCol ? '' : 'class="hidden sm:table-cell"'} style="max-width:240px; white-space:normal; word-break:break-word; color:var(--tsa-text);">${itemsVal}</td>
                        <td class="font-semibold" style="color:var(--tsa-text);">₦${totalVal.toLocaleString()}</td>
                        <td><span class="tsa-status-badge status-${statusNorm}">${escapeHtml(String(order.status || 'Pending'))}</span></td>
                        ${showTimeCol ? `<td class="hidden md:table-cell text-xs" style="color:var(--tsa-muted);">${escapeHtml(timeStr)}</td>` : ''}
                        <td class="text-right">${actions}</td>
                    </tr>
                `);
            });
            tbody.innerHTML = rows.join('');
            if (window.lucide && typeof lucide.createIcons === 'function') lucide.createIcons();
        }

        function tsaFilterStatus(el, s) {
            document.querySelectorAll('.tsa-filter-btn').forEach(b => b.classList.remove('active'));
            if (el) el.classList.add('active');
            tsaFilter = s;
            tsaRefreshAll();
        }

        function tsaSearchOrders(v) {
            tsaSearch = String(v || '').trim();
            tsaRefreshAll();
        }

        function tsaInventorySearchReset() {}

        function tsaRenderInventory() {
            const tbody = document.getElementById('tsaInventoryBody');
            if (!tbody) return;
            const searchEl = document.getElementById('tsaInventorySearch');
            const q = searchEl ? String(searchEl.value || '').trim().toLowerCase() : '';
            let products = TUCKSHOP_PRODUCTS || [];
            if (q) {
                products = products.filter(p =>
                    String(p.name || '').toLowerCase().includes(q) ||
                    String(p.category || '').toLowerCase().includes(q)
                );
            }
            if (!products.length) {
                tbody.innerHTML = `<tr><td colspan="5" class="py-10 text-center opacity-50" style="color:var(--tsa-muted);">No products found</td></tr>`;
                if (window.lucide && typeof lucide.createIcons === 'function') lucide.createIcons();
                return;
            }
            const rows = products.map(p => {
                const name = escapeHtml(String(p.name || 'Product'));
                const cat = escapeHtml(String(p.category || 'snacks'));
                const price = typeof p.price === 'number' ? p.price : 0;
                const stock = typeof p.stockCount === 'number' ? p.stockCount : 100;
                const icon = p.icon || '🛒';
                const safeName = String(p.name || '').replace(/'/g, "\\'");
                const stockClass = stock <= 0 ? 'status-rejected' : (stock <= 10 ? 'status-pending' : 'status-completed');
                return `
                    <tr class="tsa-order-row">
                        <td>
                            <div class="flex items-center gap-3">
                                <div style="font-size:24px; width:40px; height:40px; display:flex; align-items:center; justify-content:center; border-radius:10px; background:var(--tsa-accent-light);">${icon}</div>
                                <div class="font-medium" style="color:var(--tsa-text);">${name}</div>
                            </div>
                        </td>
                        <td class="capitalize" style="color:var(--tsa-muted);">${cat}</td>
                        <td>
                            <div class="tsa-search-box" style="padding:4px 10px;">
                                <input type="number" min="0" step="1" value="${price}"
                                    data-tsa-row-field="price"
                                    data-last-value="${price}"
                                    onkeydown="if(event.key==='Enter'){var r=this.closest('tr');saveTsaInventoryRow(r,'${safeName}','price');}"
                                    style="width:100%; background:transparent; border:none; outline:none; color:var(--tsa-text); font-weight:600;"
                                    placeholder="₦">
                            </div>
                        </td>
                        <td>
                            <div class="flex items-center gap-3">
                                <div class="tsa-search-box" style="padding:4px 10px; flex:1; min-width:100px;">
                                    <input type="number" min="0" step="1" value="${stock}"
                                        data-tsa-row-field="stock"
                                        data-last-value="${stock}"
                                        onkeydown="if(event.key==='Enter'){var r=this.closest('tr');saveTsaInventoryRow(r,'${safeName}','stock');}"
                                        style="width:100%; background:transparent; border:none; outline:none; color:var(--tsa-text); font-weight:600;"
                                        placeholder="Stock">
                                </div>
                                <span class="tsa-status-badge ${stockClass} hidden sm:inline-flex shrink-0">${stock <= 0 ? 'Out' : (stock <= 10 ? 'Low' : 'OK')}</span>
                            </div>
                        </td>
                        <td class="text-right">
                            <div class="flex gap-2 justify-end flex-wrap">
                                <button class="tsa-act-btn approve" title="Save price"
                                    onclick="var r=this.closest('tr');saveTsaInventoryRow(r,'${safeName}','price');">
                                    <i data-lucide="coins"></i>
                                </button>
                                <button class="tsa-act-btn approve" title="Save stock"
                                    onclick="var r=this.closest('tr');saveTsaInventoryRow(r,'${safeName}','stock');">
                                    <i data-lucide="package"></i>
                                </button>
                                <button class="tsa-act-btn" title="Save both price + stock"
                                    style="background:var(--tsa-accent); color:#fff; border-color:var(--tsa-accent);"
                                    onclick="var r=this.closest('tr');saveTsaInventoryRow(r,'${safeName}','both');">
                                    💾 OK
                                </button>
                            </div>
                        </td>
                    </tr>
                `;
            });
            tbody.innerHTML = rows.join('');
            if (window.lucide && typeof lucide.createIcons === 'function') lucide.createIcons();
        }

        function tsaRenderStats() {
            const todayKey = new Date().toISOString().slice(0, 10);
            const orders = tuckshopOrders || [];
            const weekCutoff = Date.now() - 7 * 86400000;

            let todayOrders = 0;
            let pendingCount = 0;
            let weekRevenue = 0;
            let fulfilledCount = 0;
            const totalsByDate = {};

            orders.forEach(o => {
                let d = o.date || o.timestamp;
                if (!d) return;
                if (typeof d.toDate === 'function') d = d.toDate();
                else d = new Date(d);
                if (isNaN(d.getTime())) return;
                const key = d.toISOString().slice(0, 10);
                const ts = d.getTime();
                const total = Number(o.total) || 0;
                totalsByDate[key] = (totalsByDate[key] || 0) + total;
                if (key === todayKey) todayOrders += 1;
                if (ts >= weekCutoff) weekRevenue += total;
                const sn = tsaNormalizeStatus(o.status);
                if (sn === 'pending' || sn === 'processing') pendingCount += 1;
                if (sn === 'completed') fulfilledCount += 1;
            });

            const elToday = document.getElementById('tsaTodayOrders');
            const elPending = document.getElementById('tsaPendingCount');
            const elWeek = document.getElementById('tsaWeekRevenue');
            const elTotal = document.getElementById('tsaTotalSales');
            const elBadge = document.getElementById('tsaPendingBadge');

            if (elToday) elToday.textContent = todayOrders.toLocaleString();
            if (elPending) elPending.textContent = pendingCount.toLocaleString();
            if (elWeek) elWeek.textContent = '₦' + weekRevenue.toLocaleString();
            if (elTotal) elTotal.textContent = fulfilledCount.toLocaleString();
            if (elBadge) elBadge.textContent = pendingCount.toLocaleString();

            const products = TUCKSHOP_PRODUCTS || [];
            const low = products.filter(p => typeof p.stockCount === 'number' ? p.stockCount <= 10 && p.stockCount > 0 : false).length;
            const out = products.filter(p => typeof p.stockCount === 'number' ? p.stockCount <= 0 : false).length;
            const pCount = document.getElementById('tsaProductCount');
            const pLow = document.getElementById('tsaLowStock');
            const pOut = document.getElementById('tsaOutOfStock');
            if (pCount) pCount.textContent = products.length;
            if (pLow) pLow.textContent = low;
            if (pOut) pOut.textContent = out;
        }

        function tsaRenderReports() {
            const orders = tuckshopOrders || [];
            const today = new Date();
            today.setHours(0, 0, 0, 0);
            const todayTs = today.getTime();
            const todayKey = today.toISOString().slice(0, 10);
            const weekAgoTs = todayTs - 6 * 86400000;
            const monthAgoTs = todayTs - 30 * 86400000;

            let todayRev = 0, todayCnt = 0;
            let weekRev = 0, weekCnt = 0;
            let monthRev = 0, monthCnt = 0;
            const byDate = {};

            orders.forEach(o => {
                let d = o.date || o.timestamp;
                if (!d) return;
                if (typeof d.toDate === 'function') d = d.toDate();
                else d = new Date(d);
                if (isNaN(d.getTime())) return;
                const ts = d.getTime();
                const key = d.toISOString().slice(0, 10);
                const total = Number(o.total) || 0;
                if (ts >= todayTs && ts < todayTs + 86400000) { todayRev += total; todayCnt += 1; }
                if (ts >= weekAgoTs) { weekRev += total; weekCnt += 1; byDate[key] = (byDate[key] || 0) + total; }
                if (ts >= monthAgoTs) { monthRev += total; monthCnt += 1; }
            });

            const elRT = document.getElementById('tsaRepToday');
            const elRW = document.getElementById('tsaRepWeek');
            const elRM = document.getElementById('tsaRepMonth');
            const elRTC = document.getElementById('tsaRepTodayCount');
            const elRWC = document.getElementById('tsaRepWeekCount');
            const elRMC = document.getElementById('tsaRepMonthCount');
            if (elRT) elRT.textContent = '₦' + todayRev.toLocaleString();
            if (elRW) elRW.textContent = '₦' + weekRev.toLocaleString();
            if (elRM) elRM.textContent = '₦' + monthRev.toLocaleString();
            if (elRTC) elRTC.textContent = todayCnt + ' order' + (todayCnt === 1 ? '' : 's');
            if (elRWC) elRWC.textContent = weekCnt + ' order' + (weekCnt === 1 ? '' : 's');
            if (elRMC) elRMC.textContent = monthCnt + ' order' + (monthCnt === 1 ? '' : 's');

            const chart = document.getElementById('tsaChart');
            if (chart) {
                const days = [];
                for (let i = 6; i >= 0; i--) {
                    const d = new Date(todayTs - i * 86400000);
                    const key = d.toISOString().slice(0, 10);
                    const label = d.toLocaleDateString([], { weekday: 'short' });
                    days.push({ key, label, rev: byDate[key] || 0 });
                }
                const max = Math.max(1, ...days.map(d => d.rev));
                chart.innerHTML = days.map(d => {
                    const pct = Math.round((d.rev / max) * 100);
                    return `<div class="flex flex-col items-center gap-2 flex-1">
                        <div class="flex-1 w-full flex items-end justify-center">
                            <div class="tsa-chart-bar" style="height:${pct}%;" title="₦${d.rev.toLocaleString()}"></div>
                        </div>
                        <div class="text-xs font-medium" style="color:var(--tsa-muted);">${d.label}</div>
                    </div>`;
                }).join('');
            }
        }

        async function tsaRenderSettings() {
            const settingsPage = document.getElementById('tsa-page-settings');
            if (!settingsPage) return;
            try { await loadSystemConfigs(); } catch (e) {}
            const spendingEl = document.getElementById('tsaCfgSpendingLimit');
            const balanceEl = document.getElementById('tsaCfgDefaultBalance');
            if (spendingEl) { spendingEl.value = getStudentSpendingLimit(); if (spendingEl.dataset) spendingEl.dataset.lastValue = String(getStudentSpendingLimit()); }
            if (balanceEl) { balanceEl.value = getDefaultStudentBalance(); if (balanceEl.dataset) balanceEl.dataset.lastValue = String(getDefaultStudentBalance()); }
            const hint = document.getElementById('tsaCfgHint');
            if (hint) hint.innerHTML = `<span style="color:var(--tsa-muted);">Current: Spending limit <b style="color:var(--tsa-text);">₦${getStudentSpendingLimit().toLocaleString()}</b> · Default balance <b style="color:var(--tsa-text);">₦${getDefaultStudentBalance().toLocaleString()}</b></span>`;
        }

        async function tsaSaveSetting(which) {
            if (!tsaIsAdmin()) { showToast('❌ Permission denied.', 'error'); return; }
            const inputId = which === 'spending' ? 'tsaCfgSpendingLimit' : (which === 'balance' ? 'tsaCfgDefaultBalance' : null);
            const key = which === 'spending' ? 'studentSpendingLimit' : (which === 'balance' ? 'defaultStudentBalance' : null);
            const btnId = which === 'spending' ? 'tsaBtnSaveSpending' : 'tsaBtnSaveBalance';
            if (!inputId || !key) return;
            const input = document.getElementById(inputId);
            if (!input) return;
            const rawVal = input.value;
            const btn = document.getElementById(btnId);
            const orig = btn ? btn.innerHTML : null;
            if (btn) { btn.disabled = true; btn.style.opacity = '0.7'; btn.innerHTML = 'Saving…'; }
            try {
                const ok = await saveSystemSetting(key, rawVal);
                if (ok) {
                    showToast(`${which === 'spending' ? 'Spending limit' : 'Default balance'} updated ✅`, 'success');
                    if (typeof renderVaultStats === 'function') { try { renderVaultStats(); } catch (e) {} }
                    if (typeof renderVaultTable === 'function') { try { renderVaultTable(); } catch (e) {} }
                    if (typeof refreshTuckshopProductCards === 'function') { try { refreshTuckshopProductCards(); } catch (e) {} }
                    try { await tsaRenderSettings(); } catch (e) {}
                    try { vaultRefreshSystemConfigUI && vaultRefreshSystemConfigUI(); } catch (e) {}
                } else {
                    if (input.dataset && input.dataset.lastValue) input.value = input.dataset.lastValue;
                }
            } finally {
                if (btn && orig) { btn.disabled = false; btn.style.opacity = ''; btn.innerHTML = orig; }
            }
        }

        function tsaRefreshAll() {
            if (!tsaIsAdminView) return;
            try { tsaRenderStats(); } catch (e) { console.warn(e); }
            const filtered = tsaGetFilteredOrders();
            try { tsaRenderOrderTable('tsaOrderBody', filtered.slice(0, 6), false); } catch (e) { console.warn(e); }
            try { tsaRenderOrderTable('tsaAllOrdersBody', filtered, true); } catch (e) { console.warn(e); }
            try { tsaRenderInventory(); } catch (e) { console.warn(e); }
            try { tsaRenderReports(); } catch (e) { console.warn(e); }
            const settingsPage = document.getElementById('tsa-page-settings');
            if (settingsPage && settingsPage.style.display !== 'none') { try { tsaRenderSettings(); } catch (e) { console.warn(e); } }
            if (window.lucide && typeof lucide.createIcons === 'function') lucide.createIcons();
        }

        function tsaChangeStatus(orderId, newStatus) {
            const titleMap = {
                processing: 'Accepted & Prepping',
                completed: 'Marked Completed',
                rejected: 'Order Rejected'
            };
            const toWrite = newStatus === 'processing' ? 'Processing' : (newStatus === 'completed' ? 'Verified' : (newStatus === 'rejected' ? 'Rejected' : newStatus));
            updateTuckshopOrderStatus(orderId, toWrite);
            showToast(`Order #${String(orderId).slice(-6)}: ${titleMap[newStatus] || toWrite}`, newStatus === 'rejected' ? 'error' : 'success');
        }

        function viewOrder(orderId) {
            const order = tuckshopOrders.find(o => String(o.id) === String(orderId));
            if (!order) return showToast('Order not found', 'error');
            const modal = document.getElementById('tsaModal');
            const box = document.getElementById('tsaModalBox');
            if (!modal || !box) return;
            const sn = tsaNormalizeStatus(order.status);
            const clientName = escapeHtml(String(order.clientName || (order.userId ? 'Student' : 'Unknown')));
            const itemsVal = escapeHtml(String(order.items || 'No items'));
            const totalVal = Number(order.total) || 0;
            const timeStr = tsaFormatOrderTime(order);
            const itemList = Array.isArray(order.itemsDetailed) && order.itemsDetailed.length
                ? order.itemsDetailed.map(it => `<span class="tsa-filter-btn" style="margin:3px;">${escapeHtml(String(it.name || ''))} × ${it.quantity || 1}</span>`).join('')
                : `<span class="tsa-filter-btn" style="margin:3px;">${itemsVal}</span>`;
            let actions = '';
            if (sn === 'pending') {
                actions = `
                    <button class="tsa-primary-btn" onclick="tsaChangeStatus('${orderId}','processing'); tsaCloseModal();">
                        <i data-lucide="check"></i> Accept Order
                    </button>
                    <button class="tsa-secondary-btn" onclick="tsaChangeStatus('${orderId}','rejected'); tsaCloseModal();" style="border-color:#ef4444; color:#ef4444;">
                        <i data-lucide="x"></i> Reject
                    </button>`;
            } else if (sn === 'processing') {
                actions = `
                    <button class="tsa-primary-btn" onclick="tsaChangeStatus('${orderId}','completed'); tsaCloseModal();">
                        <i data-lucide="package-check"></i> Mark Complete
                    </button>
                    <button class="tsa-secondary-btn" onclick="tsaChangeStatus('${orderId}','rejected'); tsaCloseModal();" style="border-color:#ef4444; color:#ef4444;">
                        <i data-lucide="x"></i> Reject
                    </button>`;
            }
            box.innerHTML = `
                <div class="flex items-center justify-between mb-6">
                    <div>
                        <h2 class="text-2xl font-bold" style="color:var(--tsa-text); font-family:'Playfair Display',serif;">Order #${escapeHtml(String(orderId).slice(-8))}</h2>
                        <p class="text-sm opacity-70 mt-1" style="color:var(--tsa-muted);">${timeStr}</p>
                    </div>
                    <button class="tsa-act-btn" onclick="tsaCloseModal();"><i data-lucide="x"></i></button>
                </div>
                <div class="flex flex-wrap items-center gap-4 mb-6">
                    <div class="flex items-center gap-3">
                        <div class="tsa-avatar" style="width:48px; height:48px; font-size:18px;">${tsaGetInitials(order.clientName)}</div>
                        <div>
                            <div class="font-semibold" style="color:var(--tsa-text);">${clientName}</div>
                            ${order.userEmail ? `<div class="text-xs opacity-60" style="color:var(--tsa-muted);">${escapeHtml(String(order.userEmail))}</div>` : ''}
                        </div>
                    </div>
                    <span class="tsa-status-badge status-${sn}">${escapeHtml(String(order.status || 'Pending'))}</span>
                </div>
                <div class="mb-6">
                    <div class="text-xs uppercase tracking-wide mb-3 font-semibold" style="color:var(--tsa-muted);">Items</div>
                    <div class="flex flex-wrap">${itemList}</div>
                </div>
                <div class="mb-6 p-4 rounded-xl" style="background:var(--tsa-accent-light);">
                    <div class="flex items-center justify-between">
                        <div class="text-sm" style="color:var(--tsa-muted);">Total Amount</div>
                        <div class="text-3xl font-bold" style="color:var(--tsa-text); font-family:'Playfair Display',serif;">₦${totalVal.toLocaleString()}</div>
                    </div>
                </div>
                <div class="flex flex-wrap gap-3">
                    ${actions}
                    <button class="tsa-secondary-btn" onclick="tsaCloseModal();">Close</button>
                </div>
            `;
            modal.classList.add('show');
            if (window.lucide && typeof lucide.createIcons === 'function') lucide.createIcons();
        }

        function tsaOpenNewOrder() {
            const modal = document.getElementById('tsaModal');
            const box = document.getElementById('tsaModalBox');
            if (!modal || !box) return;
            box.innerHTML = `
                <div class="flex items-center justify-between mb-6">
                    <h2 class="text-2xl font-bold" style="color:var(--tsa-text); font-family:'Playfair Display',serif;">New Manual Order</h2>
                    <button class="tsa-act-btn" onclick="tsaCloseModal();"><i data-lucide="x"></i></button>
                </div>
                <div class="space-y-4 mb-6">
                    <div>
                        <label class="block text-xs uppercase tracking-wide mb-2 font-semibold" style="color:var(--tsa-muted);">Customer Name</label>
                        <input id="tsaNoCustomer" type="text" placeholder="e.g. John Doe" class="tsa-search-box" style="width:100%; font-weight:500;">
                    </div>
                    <div>
                        <label class="block text-xs uppercase tracking-wide mb-2 font-semibold" style="color:var(--tsa-muted);">Items (comma-separated)</label>
                        <input id="tsaNoItems" type="text" placeholder="e.g. Jollof Rice, Chicken, Coke" class="tsa-search-box" style="width:100%; font-weight:500;">
                    </div>
                    <div>
                        <label class="block text-xs uppercase tracking-wide mb-2 font-semibold" style="color:var(--tsa-muted);">Amount (₦)</label>
                        <input id="tsaNoAmount" type="number" min="0" placeholder="e.g. 1500" class="tsa-search-box" style="width:100%; font-weight:500;">
                    </div>
                </div>
                <div class="flex flex-wrap gap-3">
                    <button class="tsa-primary-btn" onclick="tsaCreateManualOrder();"><i data-lucide="plus-circle"></i> Create Order</button>
                    <button class="tsa-secondary-btn" onclick="tsaCloseModal();">Cancel</button>
                </div>
            `;
            modal.classList.add('show');
            if (window.lucide && typeof lucide.createIcons === 'function') lucide.createIcons();
        }

        async function tsaCreateManualOrder() {
            const nameIn = document.getElementById('tsaNoCustomer');
            const itemsIn = document.getElementById('tsaNoItems');
            const amtIn = document.getElementById('tsaNoAmount');
            const clientName = String(nameIn.value || '').trim();
            const items = String(itemsIn.value || '').trim();
            const amount = Number(amtIn.value || 0);
            if (!clientName) return showToast('Enter customer name', 'error');
            if (!items) return showToast('Enter order items', 'error');
            if (!amount || amount <= 0) return showToast('Enter a valid amount', 'error');
            try {
                const orderData = {
                    id: Date.now(),
                    total: amount,
                    clientName: clientName,
                    status: 'Pending',
                    date: new Date().toISOString(),
                    timestamp: new Date(),
                    items: items,
                    itemsDetailed: items.split(',').map(s => s.trim()).filter(Boolean).map(name => ({ name, quantity: 1, price: Math.round(amount / Math.max(1, items.split(',').filter(Boolean).length)), category: 'manual', icon: '🛒' })),
                    userId: currentUser.uid,
                    userEmail: currentUser.email || '',
                    manualOrder: true,
                    createdByUid: currentUser.uid
                };
                await db.collection('tuckshop_orders').doc(orderData.id.toString()).set({
                    ...orderData,
                    createdAt: new Date()
                });
                try { syncToSupabase('tuckshop_orders', orderData, 'id'); } catch (e) { console.warn(e); }
                showToast('Manual order created ✅', 'success');
                tsaCloseModal();
            } catch (e) {
                console.error(e);
                showToast('Failed to create order: ' + (e.message || ''), 'error');
            }
        }

        function tsaCloseModal() {
            const modal = document.getElementById('tsaModal');
            if (modal) modal.classList.remove('show');
            const imgModal = document.getElementById('tsImageModal');
            if (imgModal) imgModal.style.display = 'none';
            const cartOverlay = document.getElementById('tsCartOverlay');
            const cartDrawer = document.getElementById('tsCartDrawer');
            if (cartOverlay && cartDrawer && !cartDrawer.classList.contains('open')) cartOverlay.style.display = 'none';
        }

        function tsaSetTheme(el, theme) {
            const t = TSA_THEMES[theme];
            if (!t) return;
            document.querySelectorAll('.tsa-theme-dot').forEach(d => d.classList.remove('active'));
            if (el) el.classList.add('active');
            const view = document.getElementById('tuckshopView');
            if (view) {
                view.style.setProperty('--tsa-accent', t.accent);
                view.style.setProperty('--tsa-accent-light', t.light);
                view.style.setProperty('--tsa-accent-glow', t.glow);
            }
            localStorage.setItem('tsaTheme', theme);
            showToast(`Theme: ${theme}`);
        }

        function openTuckshopAdmin() {
            if (typeof tsaIsAdmin === 'function' && !tsaIsAdmin()) {
                showToast('Access denied. Admin privileges required.', 'error');
                return;
            }
            tsaIsAdminView = true;
            const overlay = document.getElementById('tsAdminPopup');
            if (overlay) {
                // Detach from any stacked/overflowed parent and attach to <body>
                // to guarantee full-visible z-index and full viewport coverage.
                if (overlay.parentNode !== document.body) {
                    overlay.__tsaOrigParent = overlay.parentNode;
                    overlay.__tsaOrigNextSibling = overlay.nextSibling;
                    document.body.appendChild(overlay);
                }
                overlay.style.setProperty('display', 'flex', 'important');
                document.body.style.overflow = 'hidden';
                requestAnimationFrame(() => {
                    requestAnimationFrame(() => {
                        overlay.classList.add('ts-admin-popup-open');
                    });
                });
            }
            setTimeout(() => {
                const adminView = document.getElementById('tuckshopViewAdmin');
                if (adminView) {
                    adminView.style.display = 'block';
                    const pages = adminView.querySelectorAll('.tsa-page');
                    pages.forEach((p, i) => { p.style.display = i === 0 ? 'block' : 'none'; });
                    const navItems = adminView.querySelectorAll('.tsa-nav-item');
                    navItems.forEach((n, i) => { if (i === 0) n.classList.add('active'); else n.classList.remove('active'); });
                }
                if (typeof tsaApplySavedTheme === 'function') { try { tsaApplySavedTheme(); } catch(e){} }
                if (typeof tsaRefreshAll === 'function') { try { tsaRefreshAll(); } catch(e){} }
                if (window.lucide && typeof lucide.createIcons === 'function') { try { lucide.createIcons(); } catch(e){} }
            }, 60);
            showToast('Admin Panel Opened', 'success');
        }

        function closeTuckshopAdmin() {
            tsaIsAdminView = false;
            const overlay = document.getElementById('tsAdminPopup');
            if (overlay) {
                overlay.classList.remove('ts-admin-popup-open');
                setTimeout(() => {
                    try {
                        const p = document.getElementById('tsAdminPopup');
                        if (p) {
                            if (!p.classList.contains('ts-admin-popup-open')) {
                                p.style.setProperty('display', 'none', 'important');
                            }
                            // Restore to original parent so re-renders don't duplicate
                            if (p.__tsaOrigParent) {
                                try {
                                    p.__tsaOrigParent.insertBefore(p, p.__tsaOrigNextSibling || null);
                                } catch (ee) {}
                                p.__tsaOrigParent = null;
                                p.__tsaOrigNextSibling = null;
                            }
                        }
                    } catch (e) {}
                }, 280);
                document.body.style.overflow = '';
            }
            try {
                if (typeof tsaCloseModal === 'function') tsaCloseModal();
            } catch (e) {}
        }

        function openTuckshopMenuView() {
            tsaIsAdminView = false;
            closeTuckshopAdmin();
            if (typeof switchView === 'function' && currentView !== 'tuckshop') switchView('tuckshop');
        }

        function tsaApplySavedTheme() {
            const saved = localStorage.getItem('tsaTheme');
            if (!saved || !TSA_THEMES[saved]) return;
            const t = TSA_THEMES[saved];
            const view = document.getElementById('tuckshopView');
            if (!view) return;
            view.style.setProperty('--tsa-accent', t.accent);
            view.style.setProperty('--tsa-accent-light', t.light);
            view.style.setProperty('--tsa-accent-glow', t.glow);
            document.querySelectorAll('.tsa-theme-dot').forEach(d => {
                const themeVal = d.getAttribute('data-tsa-theme') || d.getAttribute('data-theme');
                d.classList.toggle('active', themeVal === saved);
            });
        }

        (function tsaBindEscape() {
            if (window.__tsaEscapeBound) return;
            window.__tsaEscapeBound = true;
            document.addEventListener('keydown', e => {
                if (e.key === 'Escape') {
                    try {
                        const popup = document.getElementById('tsAdminPopup');
                        if (popup && popup.style.display === 'flex') {
                            closeTuckshopAdmin();
                            return;
                        }
                    } catch (err) {}
                    try { tsaCloseModal(); } catch (err) {}
                    try { closeTuckshopCheckout(); } catch (err) {}
                    try {
                        if (window.innerWidth < 1024) {
                            const sb = document.getElementById('tsaSidebar');
                            const ov = document.getElementById('tsaOverlay');
                            if (sb) sb.classList.remove('open');
                            if (ov) ov.classList.add('hidden');
                        }
                    } catch (err) {}
                }
            });
        })();

        (function tsaBindResize() {
            if (window.__tsaResizeBound) return;
            window.__tsaResizeBound = true;
            window.addEventListener('resize', () => {
                try {
                    const sb = document.getElementById('tsaSidebar');
                    const ov = document.getElementById('tsaOverlay');
                    if (window.innerWidth >= 1024) {
                        if (sb) sb.classList.remove('open');
                        if (ov) ov.classList.add('hidden');
                    } else {
                        if (sb && !sb.classList.contains('open')) {
                            if (ov) ov.classList.add('hidden');
                        }
                    }
                } catch (err) {}
            });
        })();
        
        function cycleTuckshopTheme() {
            const themes = ['default', 'chrome', 'dark', 'pink', 'bubble'];
            const current = document.getElementById('tuckshopView').getAttribute('data-ts-theme') || 'default';
            const next = themes[(themes.indexOf(current) + 1) % themes.length];
            document.getElementById('tuckshopView').setAttribute('data-ts-theme', next);
            localStorage.setItem('tuckshop_theme', next);
            showToast(`Tuckshop theme: ${next}`);
        }
        
        async function initTuckshop() {
            updateTuckshopCartUI();
            tsaIsAdminView = typeof tsaIsAdmin === 'function' ? tsaIsAdmin() : false;
            const savedTheme = localStorage.getItem('tuckshop_theme');
            const viewEl = document.getElementById('tuckshopView');
            if (savedTheme && viewEl) {
                viewEl.setAttribute('data-ts-theme', savedTheme);
            }
            if (viewEl && viewEl.classList.contains('ts-admin-view')) {
                viewEl.style.display = 'block';
                const pages = viewEl.querySelectorAll('.tsa-page');
                pages.forEach((p, i) => { p.style.display = i === 0 ? 'block' : 'none'; });
                const navItems = viewEl.querySelectorAll('.tsa-nav-item');
                navItems.forEach((n, i) => { if (i === 0) n.classList.add('active'); else n.classList.remove('active'); });
            }
            const popupAdminView = document.getElementById('tuckshopViewAdmin');
            if (popupAdminView) {
                const pages = popupAdminView.querySelectorAll('.tsa-page');
                pages.forEach((p, i) => { p.style.display = i === 0 ? 'block' : 'none'; });
                const navItems = popupAdminView.querySelectorAll('.tsa-nav-item');
                navItems.forEach((n, i) => { if (i === 0) n.classList.add('active'); else n.classList.remove('active'); });
            }
            if (typeof tsaApplySavedTheme === 'function') {
                try { tsaApplySavedTheme(); } catch (e) { console.warn(e); }
            }
            if (window.lucide && typeof lucide.createIcons === 'function') {
                try { lucide.createIcons(); } catch (e) { console.warn(e); }
            }
            
            // --- Initialize Tuckshop Products in Firestore if empty ---
            try {
                const productsSnapshot = await db.collection('tuckshop_products').limit(1).get();
                if (productsSnapshot.empty) {
                    const batch = db.batch();
                    TUCKSHOP_PRODUCTS.forEach(product => {
                        const productId = getTuckshopProductId(product.name);
                        const ref = db.collection('tuckshop_products').doc(productId);
                        batch.set(ref, {
                            ...product,
                            stockCount: product.stockCount || 100,
                            updatedAt: firebase.firestore.FieldValue.serverTimestamp(),
                            createdAt: firebase.firestore.FieldValue.serverTimestamp()
                        });
                    });
                    await batch.commit();
                    console.log("Tuckshop products initialized in Firestore.");
                    try {
                        for (const product of TUCKSHOP_PRODUCTS) {
                            try {
                                const productId = getTuckshopProductId(product.name);
                                const snap = await db.collection('tuckshop_products').doc(productId).get();
                                await syncToSupabase('tuckshop_products', { id: productId, ...(snap.exists ? snap.data() : product) }, 'id');
                            } catch (spErr) { /* skip */ }
                        }
                    } catch (syncErr) { console.warn("Tuckshop products batch init sync failed:", syncErr); }
                }
            } catch (initErr) {
                console.error("Error initializing tuckshop products:", initErr);
            }
            
            // --- Real-time listener for Tuckshop Products (instant updates everywhere) ---
            if (tuckshopProductsListener) tuckshopProductsListener();
            tuckshopProductsListener = db.collection('tuckshop_products').onSnapshot(snapshot => {
                const firestoreProducts = snapshot.docs.map(doc => ({ ...doc.data(), id: doc.id }));
                firestoreProducts.forEach(fsProduct => {
                    const index = TUCKSHOP_PRODUCTS.findIndex(p => (p.name === fsProduct.name) || (p.id && fsProduct.id && String(p.id) === String(fsProduct.id)));
                    if (index !== -1) {
                        TUCKSHOP_PRODUCTS[index] = { ...TUCKSHOP_PRODUCTS[index], ...fsProduct };
                    } else {
                        TUCKSHOP_PRODUCTS.push(fsProduct);
                    }
                });
                // Refresh menu card view (normal tuckshop) even if admin popup is open
                if (currentView === 'tuckshop' && document.getElementById('tuckshopView')) {
                    try { refreshTuckshopProductCards(); } catch (e) { console.warn(e); }
                }
                // Refresh admin dashboard + inventory whenever admin DOM nodes exist
                // (regardless of tsaIsAdminView flag, so both sync side-by-side)
                const adminDomExists = !!document.getElementById('tsa-page-dashboard');
                if (adminDomExists) {
                    try {
                        if (typeof tsaRenderStats === 'function') tsaRenderStats();
                        if (typeof tsaRenderInventory === 'function') tsaRenderInventory();
                        if (tsaIsAdminView && typeof tsaRefreshAll === 'function') tsaRefreshAll();
                    } catch (e) { console.warn(e); }
                }
            }, error => {
                console.error("Tuckshop products listener error:", error);
            });
            
            // --- Real-time listener for Tuckshop Orders ---
            if (tuckshopOrdersListener) tuckshopOrdersListener();
            tuckshopOrdersListener = null;
            const canSeeOrders = tsaIsAdminView ||
                currentUser.role === 'admin' || currentUser.role === 'pre-admin' ||
                currentUser.role === 'accounts' || currentUser.role === 'veto-admin' ||
                currentUser.email === 'admin@ckaintl.com' ||
                vetoAdminEmails.includes(currentUser.email || '') ||
                (String(currentUser.email || '').toLowerCase().endsWith('@ckaintl.com') &&
                 !['student', 'parent'].includes(String(currentUser.role || '').toLowerCase()));
            if (canSeeOrders) {
                tuckshopOrdersListener = db.collection('tuckshop_orders').orderBy('timestamp', 'desc').limit(100).onSnapshot(snapshot => {
                    tuckshopOrders = snapshot.docs.map(doc => ({ ...doc.data(), id: doc.id }));
                    localStorage.setItem('tuckshop_orders', JSON.stringify(tuckshopOrders));
                    const adminModal = document.getElementById('tsAdminModal');
                    if (adminModal && adminModal.style.display === 'flex') {
                        try { renderTuckshopAdminTable(); } catch (e) { console.warn(e); }
                    }
                    if (tsaIsAdminView && typeof tsaRefreshAll === 'function') {
                        try { tsaRefreshAll(); } catch (e) { console.warn(e); }
                    } else if (typeof tsaRefreshAll === 'function' && document.getElementById('tsa-page-dashboard')) {
                        try { tsaRefreshAll(); } catch (e) { console.warn(e); }
                    }
                }, async err => {
                    console.error("Tuckshop orders listener error:", err);
                    try {
                        const snap = await db.collection('tuckshop_orders').orderBy('date', 'desc').limit(100).get();
                        if (!snap.empty) {
                            tuckshopOrders = snap.docs.map(doc => ({ ...doc.data(), id: doc.id }));
                            localStorage.setItem('tuckshop_orders', JSON.stringify(tuckshopOrders));
                        }
                        const adminModal = document.getElementById('tsAdminModal');
                        if (adminModal && adminModal.style.display === 'flex') {
                            try { renderTuckshopAdminTable(); } catch (e) { console.warn(e); }
                        }
                        if (tsaIsAdminView && typeof tsaRefreshAll === 'function') {
                            try { tsaRefreshAll(); } catch (e) { console.warn(e); }
                        } else if (typeof tsaRefreshAll === 'function' && document.getElementById('tsa-page-dashboard')) {
                            try { tsaRefreshAll(); } catch (e) { console.warn(e); }
                        }
                    } catch (fallErr) {
                        console.error("Tuckshop orders fallback fetch also failed:", fallErr);
                    }
                });
            }
            // Initial admin render kick (even before listeners fire, show skeleton/data)
            if (tsaIsAdminView && typeof tsaRefreshAll === 'function') {
                try { tsaRefreshAll(); } catch (e) { console.warn(e); }
            }
        }
        
        function refreshTuckshopProductCards() {
            const view = document.getElementById('tuckshopView');
            if (!view) return;
            const stockUserEmail = (currentUser.email || '').toLowerCase();
            const stockUserRole = (currentUser.role || '').toLowerCase();
            const isTuckAdminRefresh = currentUser.role === 'accounts' ||
                                 currentUser.role === 'veto-admin' ||
                                 currentUser.role === 'admin' ||
                                 currentUser.role === 'pre-admin' ||
                                 currentUser.email === 'admin@ckaintl.com' ||
                                 vetoAdminEmails.includes(currentUser.email || '') ||
                                 (stockUserEmail.endsWith('@ckaintl.com') && stockUserRole !== 'student' && stockUserRole !== 'parent');
            const productCards = view.querySelectorAll('.product-card');

            productCards.forEach(card => {
                const productName = card.getAttribute('data-name');
                const product = TUCKSHOP_PRODUCTS.find(p => p.name.toLowerCase() === productName.toLowerCase());
                if (!product) return;

                const stock = typeof product.stockCount === 'number' ? product.stockCount : 100;
                const price = typeof product.price === 'number' ? product.price : 0;

                // ====== NEW admin card layout: price/stock are editable inputs ======
                // Update via new data-ts-field markers (ADMIN layout)
                const newPriceInput = card.querySelector('input[data-ts-field="price"]');
                if (newPriceInput && document.activeElement !== newPriceInput) {
                    newPriceInput.value = price;
                    newPriceInput.setAttribute('data-last-value', String(price));
                    if (newPriceInput.dataset) newPriceInput.dataset.lastValue = String(price);
                }
                const newStockInput = card.querySelector('input[data-ts-field="stock"]');
                if (newStockInput && document.activeElement !== newStockInput) {
                    newStockInput.value = stock;
                    newStockInput.setAttribute('data-last-value', String(stock));
                    if (newStockInput.dataset) newStockInput.dataset.lastValue = String(stock);
                }

                // ====== LEGACY non-admin card layout ======
                // Update price badge + stock label when NOT currently rendered with admin editors
                if (!newPriceInput) {
                    const priceEl = card.querySelector('.product-price');
                    if (priceEl) priceEl.textContent = '₦' + price.toLocaleString();
                }
                if (!newStockInput) {
                    const stockLabel = card.querySelector('.stock-label-stockonly');
                    if (stockLabel) stockLabel.textContent = 'Stock: ' + stock;
                }

                // ====== LEGACY .price-input / .stock-input selectors (prior versions) ======
                if (isTuckAdminRefresh) {
                    const stockInput = card.querySelector('.stock-input');
                    if (stockInput && document.activeElement !== stockInput) {
                        stockInput.value = stock;
                        stockInput.setAttribute('data-last-value', stock);
                        if (stockInput.dataset) stockInput.dataset.lastValue = stock;
                    }
                    const priceInput = card.querySelector('.price-input');
                    if (priceInput && document.activeElement !== priceInput) {
                        priceInput.value = price;
                        priceInput.setAttribute('data-last-value', price);
                        if (priceInput.dataset) priceInput.dataset.lastValue = price;
                    }
                }

                // Update Add to Cart button + onclick args (reflects live price/stock)
                const addBtn = card.querySelector('.add-btn');
                if (addBtn) {
                    addBtn.setAttribute('onclick', `addToTuckshopCart('${product.name}', ${price}, '${product.icon}', '${product.category || 'snacks'}')`);
                    if (stock <= 0) {
                        addBtn.disabled = true;
                        addBtn.style.opacity = '0.5';
                        addBtn.style.cursor = 'not-allowed';
                        addBtn.textContent = 'Out of Stock';
                    } else {
                        addBtn.disabled = false;
                        addBtn.style.opacity = '';
                        addBtn.style.cursor = '';
                        addBtn.textContent = 'Add to Cart';
                    }
                }
            });
        }

        const updateTuckshopCardsFromProducts = refreshTuckshopProductCards;

        async function loadTuckshopOrders() {
            try {
                const snapshot = await db.collection('tuckshop_orders').orderBy('date', 'desc').limit(50).get();
                tuckshopOrders = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                localStorage.setItem('tuckshop_orders', JSON.stringify(tuckshopOrders));
            } catch (e) {
                console.error("Failed to load tuckshop orders:", e);
            }
        }
        
        function toggleTuckshopCart() {
            const drawer = document.getElementById('tsCartDrawer');
            const overlay = document.getElementById('tsCartOverlay');
            if (drawer && overlay) {
                drawer.classList.toggle('open');
                overlay.style.display = drawer.classList.contains('open') ? 'block' : 'none';
            }
        }
        
        function clearTuckshopCart() {
            tuckshopCart = [];
            updateTuckshopCartUI();
        }
        
        function updateTuckshopCartUI() {
            const countEl = document.getElementById('tsCartCount');
            const itemsEl = document.getElementById('tsCartItems');
            const totalEl = document.getElementById('tsCartTotal');
            
            if (!countEl || !itemsEl || !totalEl) return;
        
            const totalCount = tuckshopCart.reduce((acc, item) => acc + item.quantity, 0);
            countEl.innerText = totalCount;
        
            let totalAmount = 0;
            itemsEl.innerHTML = tuckshopCart.length === 0 ? '<p style="text-align:center; opacity:0.5; margin-top:20px;">Your cart is empty!</p>' : '';
        
            tuckshopCart.forEach((item, index) => {
                totalAmount += item.price * item.quantity;
                const div = document.createElement('div');
                div.className = 'ts-cart-item';
                div.innerHTML = `
                    <div class="ts-cart-item-icon">${item.icon}</div>
                    <div class="ts-cart-item-details">
                        <div class="ts-cart-item-title">${item.name}</div>
                        <div class="ts-cart-item-price">₦${item.price.toLocaleString()} x ${item.quantity}</div>
                    </div>
                    <button onclick="removeFromTuckshopCart(${index})" class="ts-remove-item"><i class="fa-solid fa-trash"></i></button>
                `;
                itemsEl.appendChild(div);
            });
        
            totalEl.innerText = '₦' + totalAmount.toLocaleString();
        }
        
        function removeFromTuckshopCart(index) {
            tuckshopCart.splice(index, 1);
            updateTuckshopCartUI();
        }
        
        function openTuckshopCheckout() {
            if (tuckshopCart.length === 0) return showToast("Your basket is empty!");
            const totalAmount = tuckshopCart.reduce((acc, item) => acc + (item.price * item.quantity), 0);
            document.getElementById('tsCheckoutTotal').innerText = '₦' + totalAmount.toLocaleString();
            
            // Hide drawer
            const drawer = document.getElementById('tsCartDrawer');
            const overlay = document.getElementById('tsCartOverlay');
            if (drawer && overlay) {
                drawer.classList.remove('open');
                overlay.style.display = 'none';
            }
            
            document.getElementById('tsCheckoutModal').style.display = 'flex';
        }
        
        function closeTuckshopCheckout() {
            document.getElementById('tsCheckoutModal').style.display = 'none';
        }
        
        async function confirmTuckshopOrder() {
            const authUser = firebase.auth().currentUser;
            if (!authUser) {
                showToast('❌ Your sign-in session has expired. Please sign in again.', 'error');
                return;
            }
            if (!currentUser || currentUser.uid !== authUser.uid) {
                console.error('Tuckshop order aborted: local user and Firebase Auth user differ.', {
                    localUid: currentUser?.uid,
                    authUid: authUser.uid
                });
                showToast('❌ Your session is out of date. Please refresh and sign in again.', 'error');
                return;
            }

            const totalAmount = tuckshopCart.reduce((acc, item) => acc + (item.price * item.quantity), 0);
            const btn = document.getElementById('tsConfirmOrderBtn');
            
            btn.disabled = true;
            btn.innerText = "Processing...";
        
            const orderData = {
                id: Date.now(),
                total: totalAmount,
                clientName: currentUser.realName || currentUser.codeName,
                status: 'Pending',
                date: new Date().toISOString(),
                items: tuckshopCart.map(item => `${item.name} (x${item.quantity})`).join(', '),
                itemsDetailed: tuckshopCart.map(item => ({ name: item.name, quantity: item.quantity, price: item.price, category: item.category, icon: item.icon })),
                // Always use Firebase Auth as the source of ownership fields;
                // Firestore rules require these values to equal request.auth.uid.
                userId: authUser.uid,
                userEmail: authUser.email || currentUser.email || ''
            };
        
            try {
                await commitTuckshopOrder(orderData, tuckshopCart);
                try {
                    await syncToSupabase('tuckshop_orders', orderData, 'id');
                } catch (syncErr) {
                    // Don't fail the order just because Supabase sync failed
                    console.warn("Supabase sync warning:", syncErr);
                }
                
                showToast("Order placed successfully! ✅");
                tuckshopCart = [];
                updateTuckshopCartUI();
                closeTuckshopCheckout();
            } catch (err) {
                console.error("Order error:", err);
                const errCode = err?.code || 'UNKNOWN';
                const errMsg = err?.message || "Unknown error";
                const detailed = `${errCode}: ${errMsg}`;

                if (errMsg.includes("Insufficient stock")) {
                    // Specific out-of-stock error (from concurrent purchase or stock changed)
                    showToast(`❌ ${errMsg}. Someone may have bought the last item(s). Please refresh your cart and try again.`, 'error');
                } else if (errMsg.includes("Insufficient account balance")) {
                    showToast(`❌ ${errMsg}. Please ask Accounts to top up your balance.`, 'error');
                } else if (errMsg.includes("permission") || errMsg.includes("PERMISSION_DENIED")) {
                    showToast(`❌ Permission denied. ${detailed}`, 'error');
                } else {
                    showToast(`❌ Failed to place order: ${detailed}`, 'error');
                }
            } finally {
                btn.disabled = false;
                btn.innerText = "Place Order";
            }
        }

        function getTuckshopProductId(name) {
            return name.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/(^-|-$)/g, '');
        }

        async function updateTuckshopProductPrice(input, productName) {
            // ROLE CHECK: Only Accounts, Veto Admin, Pre-Admin, Admin,
            // hardcoded admin email, or STAFF @ckaintl.com emails (not students) can edit price
            const userEmail = (currentUser.email || '').toLowerCase();
            const userRole = (currentUser.role || '').toLowerCase();
            const canEditPrice = currentUser.role === 'accounts' ||
                                 currentUser.role === 'veto-admin' ||
                                 currentUser.role === 'admin' ||
                                 currentUser.role === 'pre-admin' ||
                                 currentUser.email === 'admin@ckaintl.com' ||
                                 vetoAdminEmails.includes(currentUser.email || '') ||
                                 (userEmail.endsWith('@ckaintl.com') && userRole !== 'student' && userRole !== 'parent');
            if (!canEditPrice) {
                showToast('❌ Permission denied. Only Accounts and Veto Admin can edit prices.', 'error');
                if (input && 'dataset' in input && input.dataset.lastValue) {
                    input.value = input.dataset.lastValue;
                }
                return;
            }
            const value = parseInt(input.value, 10);
            if (Number.isNaN(value) || value < 0) {
                showToast('Enter a valid price (₦, ≥ 0)', 'error');
                input.value = input.dataset.lastValue || 0;
                return;
            }

            try {
                const productId = getTuckshopProductId(productName);
                const localProduct = TUCKSHOP_PRODUCTS.find(p => p.name === productName);
                const nowTs = firebase.firestore.Timestamp.now();

                let productRef = db.collection('tuckshop_products').doc(productId);
                let productDoc = await productRef.get();

                if (!productDoc.exists) {
                    const querySnapshot = await db.collection('tuckshop_products').where('name', '==', productName).limit(1).get();
                    if (!querySnapshot.empty) {
                        productDoc = querySnapshot.docs[0];
                        productRef = db.collection('tuckshop_products').doc(productDoc.id);
                    }
                }

                const currentStock = productDoc.exists && typeof productDoc.data().stockCount === 'number'
                    ? productDoc.data().stockCount
                    : (localProduct && typeof localProduct.stockCount === 'number' ? localProduct.stockCount : 100);

                const writeData = {
                    name: productName,
                    price: value,
                    stockCount: currentStock,
                    updatedAt: nowTs
                };
                if (localProduct) {
                    writeData.category = localProduct.category;
                    writeData.icon = localProduct.icon;
                    if (!productDoc.exists) {
                        writeData.createdAt = nowTs;
                    }
                } else if (productDoc.exists) {
                    const existing = productDoc.data();
                    if (existing && typeof existing.category === 'string') writeData.category = existing.category;
                    if (existing && typeof existing.icon === 'string') writeData.icon = existing.icon;
                }

                await productRef.set(writeData, { merge: true });

                syncToSupabase('tuckshop_products', {
                    id: productId,
                    ...writeData,
                    price: value
                }, 'id');

                if (localProduct) {
                    localProduct.price = value;
                } else {
                    TUCKSHOP_PRODUCTS.push({ ...writeData, price: value });
                }
                input.dataset.lastValue = value;
                showToast(`Price updated for ${productName}: ₦${value.toLocaleString()}`);
                if (typeof refreshTuckshopProductCards === 'function') { try { refreshTuckshopProductCards(); } catch(e) {} }
                if (typeof tsaRefreshAll === 'function') { try { tsaRefreshAll(); } catch(e) {} }
            } catch (err) {
                console.error('Price update error:', err);
                const msg = err?.message || 'Unknown error';
                if (msg.includes('permission') || msg.includes('PERMISSION_DENIED')) {
                    showToast('❌ Permission denied. You do not have access to edit prices.', 'error');
                } else {
                    showToast(`Failed to save price: ${msg}`, 'error');
                }
                if (input && 'dataset' in input && input.dataset.lastValue) {
                    input.value = input.dataset.lastValue;
                }
            }
        }

        async function updateTuckshopStockCount(input, productName) {
            // ROLE CHECK: Only Accounts, Veto Admin, Pre-Admin, Admin,
            // hardcoded admin email, or STAFF @ckaintl.com emails (not students) are stock editors
            const userEmail = (currentUser.email || '').toLowerCase();
            const userRole = (currentUser.role || '').toLowerCase();
            const canEditStock = currentUser.role === 'accounts' ||
                                 currentUser.role === 'veto-admin' ||
                                 currentUser.role === 'admin' ||
                                 currentUser.role === 'pre-admin' ||
                                 currentUser.email === 'admin@ckaintl.com' ||
                                 vetoAdminEmails.includes(currentUser.email || '') ||
                                 (userEmail.endsWith('@ckaintl.com') && userRole !== 'student' && userRole !== 'parent');
            if (!canEditStock) {
                showToast('❌ Permission denied. Only Accounts and Veto Admin can edit stock.', 'error');
                // Reset input to last valid value
                if (input && 'dataset' in input && input.dataset.lastValue) {
                    input.value = input.dataset.lastValue;
                }
                return;
            }
            const value = parseInt(input.value, 10);
            if (Number.isNaN(value) || value < 0) {
                showToast('Enter a valid stock quantity', 'error');
                input.value = input.dataset.lastValue || 0;
                return;
            }
            
            try {
                const productId = getTuckshopProductId(productName);
                const localProduct = TUCKSHOP_PRODUCTS.find(p => p.name === productName);
                const nowTs = firebase.firestore.Timestamp.now();
                
                // Step 1: Try to find the product document in Firestore
                let productRef = db.collection('tuckshop_products').doc(productId);
                let productDoc = await productRef.get();
                
                // Step 2: If not found by slug, try to query by name
                if (!productDoc.exists) {
                    const querySnapshot = await db.collection('tuckshop_products').where('name', '==', productName).limit(1).get();
                    if (!querySnapshot.empty) {
                        productDoc = querySnapshot.docs[0];
                        productRef = db.collection('tuckshop_products').doc(productDoc.id);
                    }
                }

                // Read the existing price from Firestore or local product to preserve it
                const existingPrice = productDoc.exists && typeof productDoc.data().price === 'number'
                    ? productDoc.data().price
                    : (localProduct && typeof localProduct.price === 'number' ? localProduct.price : 0);

                // Step 3: Prepare the data to write
                // NOTE: Use Timestamp.now() (NOT FieldValue.serverTimestamp()) to avoid
                // the compat SDK "Expected type 'Vd', Pd object" bug when multiple
                // sentinel values are in one writeData object.
                const writeData = {
                    name: productName,
                    price: existingPrice,
                    stockCount: value,
                    updatedAt: nowTs
                };
                // If product exists locally, add all its fields (category, price, icon) to avoid missing data
                if (localProduct) {
                    writeData.category = localProduct.category;
                    writeData.icon = localProduct.icon;
                    writeData.price = localProduct.price;
                    if (!productDoc.exists) {
                        writeData.createdAt = nowTs;
                    }
                } else if (productDoc.exists) {
                    const existing = productDoc.data();
                    if (existing && typeof existing.category === 'string') writeData.category = existing.category;
                    if (existing && typeof existing.icon === 'string') writeData.icon = existing.icon;
                }
                
                // Step 4: Write to Firestore
                await productRef.set(writeData, { merge: true });
                
                // Step 4b: Sync to Supabase backup
                syncToSupabase('tuckshop_products', {
                    id: productId,
                    ...writeData,
                    stockCount: value
                }, 'id');
                
                // Step 5: Update local TUCKSHOP_PRODUCTS array
                if (localProduct) {
                    localProduct.stockCount = value;
                } else {
                    // Add to local array if not present
                    TUCKSHOP_PRODUCTS.push({ ...writeData, stockCount: value });
                }
                input.dataset.lastValue = value;
                showToast(`Stock updated for ${productName}: ${value}`);
                if (typeof refreshTuckshopProductCards === 'function') { try { refreshTuckshopProductCards(); } catch(e) {} }
                if (typeof tsaRefreshAll === 'function') { try { tsaRefreshAll(); } catch(e) {} }
            } catch (err) {
                console.error('Stock update error:', err);
                // Show a more descriptive error if possible
                const msg = err?.message || 'Unknown error';
                if (msg.includes('permission') || msg.includes('PERMISSION_DENIED')) {
                    showToast('❌ Permission denied. You do not have access to edit stock.', 'error');
                } else {
                    showToast(`Failed to save stock: ${msg}`, 'error');
                }
                // Reset the input to last valid value
                if (input && 'dataset' in input && input.dataset.lastValue) {
                    input.value = input.dataset.lastValue;
                }
            }
        }

        // ============================================================
        // SHARED: Atomic save BOTH price + stock for a product in one Firestore write.
        // Delegates to single-field helpers when only one changes.
        // ============================================================
        async function saveTuckshopProductPriceAndStock(productName, newPrice, newStock, opts) {
            opts = opts || {};
            const priceInput = opts.priceInput || null;
            const stockInput = opts.stockInput || null;
            const userEmail = (currentUser.email || '').toLowerCase();
            const userRole = (currentUser.role || '').toLowerCase();
            const canEdit = currentUser.role === 'accounts' ||
                            currentUser.role === 'veto-admin' ||
                            currentUser.role === 'admin' ||
                            currentUser.role === 'pre-admin' ||
                            currentUser.email === 'admin@ckaintl.com' ||
                            vetoAdminEmails.includes(currentUser.email || '') ||
                            (userEmail.endsWith('@ckaintl.com') && userRole !== 'student' && userRole !== 'parent');
            if (!canEdit) {
                showToast('❌ Permission denied.', 'error');
                if (priceInput && priceInput.dataset && priceInput.dataset.lastValue) priceInput.value = priceInput.dataset.lastValue;
                if (stockInput && stockInput.dataset && stockInput.dataset.lastValue) stockInput.value = stockInput.dataset.lastValue;
                return false;
            }
            const finalPrice = Math.max(0, Number.isFinite(Number(newPrice)) ? Math.trunc(Number(newPrice)) : (Number(priceInput && priceInput.dataset && priceInput.dataset.lastValue) || 0));
            const finalStock = Math.max(0, Number.isFinite(Number(newStock)) ? Math.trunc(Number(newStock)) : (Number(stockInput && stockInput.dataset && stockInput.dataset.lastValue) || 0));
            if (!productName) {
                showToast('Product not found', 'error');
                return false;
            }
            try {
                const productId = getTuckshopProductId(productName);
                const localProduct = TUCKSHOP_PRODUCTS.find(p => p.name === productName);
                const nowTs = firebase.firestore.Timestamp.now();
                let productRef = db.collection('tuckshop_products').doc(productId);
                let productDoc = await productRef.get();
                if (!productDoc.exists) {
                    const qs = await db.collection('tuckshop_products').where('name', '==', productName).limit(1).get();
                    if (!qs.empty) {
                        productDoc = qs.docs[0];
                        productRef = db.collection('tuckshop_products').doc(productDoc.id);
                    }
                }
                const existing = productDoc.exists ? productDoc.data() : {};
                const writeData = {
                    name: productName,
                    price: finalPrice,
                    stockCount: finalStock,
                    updatedAt: nowTs
                };
                if (localProduct) {
                    writeData.category = localProduct.category;
                    writeData.icon = localProduct.icon;
                    if (!productDoc.exists) writeData.createdAt = nowTs;
                } else if (existing) {
                    if (typeof existing.category === 'string') writeData.category = existing.category;
                    if (typeof existing.icon === 'string') writeData.icon = existing.icon;
                }
                await productRef.set(writeData, { merge: true });
                syncToSupabase('tuckshop_products', { id: productId, ...writeData }, 'id');
                if (localProduct) {
                    localProduct.price = finalPrice;
                    localProduct.stockCount = finalStock;
                } else {
                    const idx = TUCKSHOP_PRODUCTS.findIndex(p => p.name === productName);
                    const merged = { ...(existing || {}), ...writeData };
                    if (idx >= 0) TUCKSHOP_PRODUCTS[idx] = merged; else TUCKSHOP_PRODUCTS.push(merged);
                }
                if (priceInput && priceInput.dataset) priceInput.dataset.lastValue = String(finalPrice);
                if (stockInput && stockInput.dataset) stockInput.dataset.lastValue = String(finalStock);
                return { productName, price: finalPrice, stock: finalStock };
            } catch (err) {
                console.error('saveTuckshopProductPriceAndStock error:', err);
                const msg = err?.message || 'Unknown error';
                if (msg.includes('permission') || msg.includes('PERMISSION_DENIED')) {
                    showToast('❌ Permission denied.', 'error');
                } else {
                    showToast(`Save failed: ${msg}`, 'error');
                }
                if (priceInput && priceInput.dataset && priceInput.dataset.lastValue) priceInput.value = priceInput.dataset.lastValue;
                if (stockInput && stockInput.dataset && stockInput.dataset.lastValue) stockInput.value = stockInput.dataset.lastValue;
                return null;
            }
        }

        // ============================================================
        // UI WRAPPER: Admin popup Inventory row save
        // ============================================================
        async function saveTsaInventoryRow(trEl, productName, which) {
            if (!trEl) return;
            const priceInput = trEl.querySelector('input[data-tsa-row-field="price"]');
            const stockInput = trEl.querySelector('input[data-tsa-row-field="stock"]');
            if (which === 'price') {
                if (typeof updateTuckshopProductPrice === 'function') {
                    updateTuckshopProductPrice(priceInput, productName);
                }
                return;
            }
            if (which === 'stock') {
                if (typeof updateTuckshopStockCount === 'function') {
                    updateTuckshopStockCount(stockInput, productName);
                }
                return;
            }
            // both
            const res = await saveTuckshopProductPriceAndStock(productName, priceInput && priceInput.value, stockInput && stockInput.value, { priceInput, stockInput });
            if (res) {
                showToast(`Saved ${productName}: ₦${res.price.toLocaleString()} · ${res.stock} in stock`, 'success');
                if (typeof tsaRefreshAll === 'function') { try { tsaRefreshAll(); } catch (e) {} }
                if (typeof updateTuckshopCardsFromProducts === 'function') { try { updateTuckshopCardsFromProducts(); } catch (e) {} }
            }
        }

        // ============================================================
        // AUTOSAVE HELPER: Debounced per-product autosave for menu cards
        // Called onblur / onchange / Enter from individual price/stock inputs.
        // Groups rapid edits of both fields into ONE atomic Firestore+Supabase write.
        // ============================================================
        const _tsMenuSaveDebounce = new Map();
        async function saveTuckshopMenuEditAuto(inputEl, productName, which) {
            if (!inputEl || !productName) return;
            const card = inputEl.closest('article.product-card');
            const priceInput = card ? card.querySelector('input[data-ts-field="price"]') : null;
            const stockInput = card ? card.querySelector('input[data-ts-field="stock"]') : null;

            // Cancel any pending save for this product so we can coalesce with sibling
            if (_tsMenuSaveDebounce.has(productName)) {
                clearTimeout(_tsMenuSaveDebounce.get(productName));
                _tsMenuSaveDebounce.delete(productName);
            }

            // Decide which field(s) actually changed vs their last-known-good values
            const priceLast = priceInput && priceInput.dataset && priceInput.dataset.lastValue !== undefined
                ? Number(priceInput.dataset.lastValue) : NaN;
            const stockLast = stockInput && stockInput.dataset && stockInput.dataset.lastValue !== undefined
                ? Number(stockInput.dataset.lastValue) : NaN;
            const priceNow = priceInput ? Number(priceInput.value) : NaN;
            const stockNow = stockInput ? Number(stockInput.value) : NaN;
            const priceDirty = Number.isFinite(priceLast) && Number.isFinite(priceNow) && priceLast !== priceNow;
            const stockDirty = Number.isFinite(stockLast) && Number.isFinite(stockNow) && stockLast !== stockNow;

            let effectiveWhich;
            if (priceDirty && stockDirty) {
                effectiveWhich = 'both';
            } else if (priceDirty) {
                effectiveWhich = 'price';
            } else if (stockDirty) {
                effectiveWhich = 'stock';
            } else {
                effectiveWhich = which;
            }

            const timer = setTimeout(async () => {
                _tsMenuSaveDebounce.delete(productName);
                try {
                    if (typeof saveTuckshopMenuEdit === 'function') {
                        await saveTuckshopMenuEdit(priceInput, stockInput, productName, effectiveWhich);
                    }
                } catch (e) {
                    console.error('saveTuckshopMenuEditAuto error:', e);
                }
            }, effectiveWhich === 'both' ? 80 : 120);

            _tsMenuSaveDebounce.set(productName, timer);
        }

        // ============================================================
        // UI WRAPPER: Normal menu product-card save
        // ============================================================
        async function saveTuckshopMenuEdit(priceInput, stockInput, productName, which) {
            if (which === 'price') {
                if (typeof updateTuckshopProductPrice === 'function') {
                    updateTuckshopProductPrice(priceInput, productName);
                }
                return;
            }
            if (which === 'stock') {
                if (typeof updateTuckshopStockCount === 'function') {
                    updateTuckshopStockCount(stockInput, productName);
                }
                return;
            }
            // both
            const res = await saveTuckshopProductPriceAndStock(productName, priceInput && priceInput.value, stockInput && stockInput.value, { priceInput, stockInput });
            if (res) {
                showToast(`Saved ${productName}: ₦${res.price.toLocaleString()} · ${res.stock} in stock`, 'success');
                if (typeof tsaRefreshAll === 'function') { try { tsaRefreshAll(); } catch (e) {} }
                if (typeof updateTuckshopCardsFromProducts === 'function') { try { updateTuckshopCardsFromProducts(); } catch (e) {} }
            }
        }

        async function commitTuckshopOrder(orderData, cartItems) {
            const authUser = firebase.auth().currentUser;
            if (!authUser || authUser.uid !== orderData.userId) {
                throw new Error('Your sign-in session does not match this order. Please sign in again.');
            }
            const orderRef = db.collection('tuckshop_orders').doc(orderData.id.toString());
            const ledgerRef = db.collection('accounting_ledger_entries').doc(`tuckshop-${orderData.id}`);
            const accountRef = db.collection('student_accounts').doc(orderData.userId);
            await db.runTransaction(async tx => {
                // Use a native Date, rather than a Firebase Timestamp or
                // serverTimestamp sentinel. The compat Firestore SDK loaded by
                // this page can reject its Timestamp instance in a transaction
                // as a "custom ... object". Firestore serializes Date natively
                // and Security Rules still receive it as a timestamp.
                const nowTs = new Date();

                // =====================================================================
                // STEP 1: DO ALL READS FIRST (required by Firestore transaction rules!)
                // =====================================================================
                
                // Read 1: Student account for balance
                const accountDoc = await tx.get(accountRef);

                // Read 2: User profile document required by Firestore rules for role checks.
                // This ensures isStudent() can evaluate hasRole('student') within the transaction.
                await tx.get(db.collection('users').doc(orderData.userId));

                // Read 3: ALL products first to check stock levels BEFORE any writes
                const productUpdates = []; // Array to hold { ref, currentStock, requested, item, docExists, writeData }
                for (const item of cartItems) {
                    let productRef = db.collection('tuckshop_products').doc(getTuckshopProductId(item.name));
                    let productDoc = await tx.get(productRef);
                    
                    // Fallback: if no doc by slug-id, look up in the local
                    // TUCKSHOP_PRODUCTS array. tx.get() only accepts a
                    // DocumentReference — passing a Query crashes the transaction.
                    if (!productDoc.exists) {
                        const localMatch = TUCKSHOP_PRODUCTS.find(p => p.name === item.name);
                        if (localMatch && localMatch.id) {
                            productRef = db.collection('tuckshop_products').doc(localMatch.id);
                            productDoc = await tx.get(productRef);
                        }
                        // If still not found, productDoc.exists stays false and
                        // the product will be seeded via tx.set() in the write phase.
                    }

                    // Build base product data from local TUCKSHOP_PRODUCTS (needed if creating a new doc)
                    const localProduct = TUCKSHOP_PRODUCTS.find(p => p.name === item.name);
                    let existingStock = 100;
                    if (productDoc.exists) {
                        const rawStock = productDoc.data().stockCount;
                        existingStock = typeof rawStock === 'number' ? rawStock : 100;
                    } else if (localProduct && typeof localProduct.stockCount === 'number') {
                        existingStock = localProduct.stockCount;
                    }
                    const requested = Number(item.quantity || 0);

                    // Validate stock NOW, before any writes — even if we have to create the doc
                    if (requested > existingStock) {
                        throw new Error(`Insufficient stock for ${item.name}. Available: ${existingStock}, Requested: ${requested}`);
                    }
                    
                    // Save for later write step (we know the ref and whether it already exists)
                    const writeData = {
                        name: item.name,
                        category: localProduct ? localProduct.category : (item.category || 'snacks'),
                        price: localProduct ? localProduct.price : Number(item.price || 0),
                        icon: localProduct ? localProduct.icon : (item.icon || '🛒')
                    };
                    productUpdates.push({
                        ref: productRef,
                        docExists: productDoc.exists,
                        currentStock: existingStock,
                        requested,
                        writeData
                    });
                }
                
                // =====================================================================
                // STEP 2: ALL VALIDATION PASSED — NOW DO ALL WRITES
                //         (Using one native Date for all timestamp fields)
                // =====================================================================
                
                // Compute account balance (after all reads)
                const currentBalance = getStudentBalanceFromDoc(accountDoc);
                const newBalance = currentBalance - orderData.total;
                const studentName = orderData.clientName;

                // Server-side balance enforcement: prevent negative balances
                if (newBalance < 0) {
                    throw new Error(`Insufficient account balance. Balance: ₦${currentBalance.toLocaleString()}, Required: ₦${orderData.total.toLocaleString()}`);
                }
                
                // Write 1: Create a first-time student's account, or deduct from
                // an existing account. Both paths stay in this transaction, so an
                // order cannot be created without the matching balance change.
                const accountWrite = {
                    uid: orderData.userId,
                    userName: studentName,
                    balance: newBalance,
                    updatedAt: nowTs
                };
                if (accountDoc.exists) {
                    tx.update(accountRef, accountWrite);
                } else {
                    // tx.create() does not exist in the Firestore Compat SDK.
                    // Use tx.set() for new documents.
                    tx.set(accountRef, {
                        ...accountWrite,
                        createdAt: nowTs
                    });
                }

                // Write 2: Create order
                tx.set(orderRef, {
                    ...orderData,
                    createdAt: nowTs,
                    timestamp: nowTs
                });

                // Write 3: Create accounting ledger entry
                tx.set(ledgerRef, {
                    uid: orderData.userId,
                    userName: studentName,
                    entryType: 'Tuckshop Purchase',
                    action: 'Debit',
                    amount: orderData.total,
                    balanceAfter: newBalance,
                    notes: `Purchase: ${orderData.items}`,
                    orderId: orderData.id.toString(),
                    debitAccount: 'Tuckshop Expense',
                    creditAccount: 'Student Account',
                    timestamp: nowTs,
                    createdAt: nowTs
                });

                // Write 4: Update stock for each product (atomically reduce stock)
                for (const update of productUpdates) {
                    const { ref, docExists, currentStock, requested, writeData } = update;
                    const newStock = Math.max(0, currentStock - requested);
                    if (docExists) {
                        tx.update(ref, {
                            stockCount: newStock,
                            updatedAt: nowTs
                        });
                    } else {
                        // Doc didn't exist — create it with initial seeded fields and reduced stock
                        tx.set(ref, {
                            ...writeData,
                            stockCount: newStock,
                            createdAt: nowTs,
                            updatedAt: nowTs
                        });
                    }
                }
            });

            try {
                const finalOrderId = orderRef.id;
                const acctSnap = await accountRef.get();
                if (acctSnap.exists) {
                    await syncToSupabase('student_accounts', { id: acctSnap.id, ...acctSnap.data() }, 'id');
                }
                const ledgerSnap = await ledgerRef.get();
                if (ledgerSnap.exists) {
                    await syncToSupabase('accounting_ledger_entries', { id: ledgerSnap.id, ...ledgerSnap.data() }, 'id');
                }
                for (const update of productUpdates) {
                    try {
                        const prodSnap = await update.ref.get();
                        if (prodSnap.exists) {
                            await syncToSupabase('tuckshop_products', { id: prodSnap.id, ...prodSnap.data() }, 'id');
                        }
                    } catch (pErr) { /* skip single product */ }
                }
            } catch (syncErr) {
                console.warn('commitTuckshopOrder post-tx syncToSupabase failed:', syncErr);
            }
        }
        
        function filterTuckshopProducts() {
            const term = document.getElementById('tsSearchInput').value.toLowerCase();
            const cards = document.querySelectorAll('.tuckshop-view .product-card');
            cards.forEach(card => {
                const name = card.getAttribute('data-name');
                card.style.display = name.includes(term) ? 'block' : 'none';
            });
        }
        
        function addToTuckshopCart(name, price, icon, category) {
            // --- Check stock availability first ---
            const product = TUCKSHOP_PRODUCTS.find(p => p.name === name);
            const availableStock = product && typeof product.stockCount === 'number' ? product.stockCount : 100;
            const currentInCart = tuckshopCart.reduce((acc, item) => acc + (item.name === name && item.category === category ? item.quantity : 0), 0);
            const newTotalInCart = currentInCart + 1;
            
            if (availableStock <= 0) {
                showToast(`❌ ${name} is OUT OF STOCK.`, 'error');
                return;
            }
            if (newTotalInCart > availableStock) {
                showToast(`⚠️ Only ${availableStock} ${name} left in stock! You have ${currentInCart} in your cart.`, 'error');
                return;
            }
            
            const foodCategories = ['snacks', 'drinks', 'sweets'];
            const foodTotal = tuckshopCart.reduce((acc, item) => {
                return acc + ((foodCategories.includes(item.category) ? item.price * item.quantity : 0));
            }, 0);
            const isFood = foodCategories.includes(category);
            const foodLimit = Number.isFinite(getStudentSpendingLimit && getStudentSpendingLimit()) ? getStudentSpendingLimit() : 800;
            if (isFood && foodTotal + price > foodLimit) {
                showToast(`⚠️ Food limit is ₦${foodLimit.toLocaleString()} for snacks, drinks, and sweets only.`, 'error');
                return;
            }
        
            const existingItem = tuckshopCart.find(item => item.name === name && item.category === category);
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                tuckshopCart.push({ name, price, icon, quantity: 1, category });
            }
            updateTuckshopCartUI();
            showToast(`Added ${name} to basket!`);
        }
        
        function renderTuckshopAdminTable() {
            // If the NEW admin console is present, prefer refreshing that via tsaRefreshAll.
            if (document.getElementById('tsa-page-dashboard') && typeof tsaRefreshAll === 'function') {
                try {
                    tsaRefreshAll();
                    return;
                } catch (e) {
                    console.warn("tsaRefreshAll failed, falling back to legacy render:", e);
                }
            }
            // Legacy fallback: render into old #tsAdminOrderTable / #tsAdminSummary inside modal
            const summaryEl = document.getElementById('tsAdminSummary');
            const tbody = document.getElementById('tsAdminOrderTable');
            if (!tbody) return;
            if (summaryEl) summaryEl.innerHTML = '';
            tbody.innerHTML = '';

            const todayKey = new Date().toISOString().slice(0, 10);
            const yesterdayDate = new Date(Date.now() - 86400000);
            const yesterdayKey = yesterdayDate.toISOString().slice(0, 10);

            const totalsByDate = {};
            let todayTotal = 0;
            let yesterdayTotal = 0;
            let pendingCount = 0;
            let pendingTotal = 0;
            let verifiedCount = 0;
            let last7Total = 0;

            if (tuckshopOrders && tuckshopOrders.length > 0) {
                tuckshopOrders.forEach(order => {
                    let orderDate = order.date || order.timestamp;
                    if (orderDate && typeof orderDate.toDate === 'function') orderDate = orderDate.toDate();
                    else orderDate = new Date(orderDate || Date.now());
                    const key = orderDate.toISOString().slice(0, 10);
                    const totalN = Number(order.total) || 0;
                    totalsByDate[key] = (totalsByDate[key] || 0) + totalN;
                    if (key === todayKey) todayTotal += totalN;
                    if (key === yesterdayKey) yesterdayTotal += totalN;
                    const statusVal = String(order.status || 'Pending');
                    if (statusVal === 'Pending' || statusVal === 'Processing' || statusVal === 'processing') { pendingCount += 1; pendingTotal += totalN; }
                    if (statusVal === 'Verified' || statusVal === 'Completed' || statusVal === 'completed') verifiedCount += 1;
                });
                const last7Keys = Object.keys(totalsByDate).sort((a, b) => b.localeCompare(a)).slice(0, 7);
                last7Total = last7Keys.reduce((sum, key) => sum + totalsByDate[key], 0);
            }

            const formatDateLabel = (key) => {
                if (key === todayKey) return 'Today';
                if (key === yesterdayKey) return 'Yesterday';
                const [year, month, day] = key.split('-');
                const d = new Date(`${year}-${month}-${day}T00:00:00`);
                return typeof dateFns !== 'undefined' ? dateFns.format(d, 'MMM d, yyyy') : `${day}/${month}/${year}`;
            };

            if (summaryEl) {
                summaryEl.innerHTML = `
                    <div class="glass-card p-4 rounded-xl" style="background: var(--bg-secondary); border: 1px solid var(--border);">
                        <div class="text-sm uppercase tracking-wide mb-2" style="color: var(--text-muted);">Today</div>
                        <div class="text-2xl font-bold">₦${todayTotal.toLocaleString()}</div>
                        <div class="text-xs opacity-70 mt-2">${formatDateLabel(todayKey)}</div>
                    </div>
                    <div class="glass-card p-4 rounded-xl" style="background: var(--bg-secondary); border: 1px solid var(--border);">
                        <div class="text-sm uppercase tracking-wide mb-2" style="color: var(--text-muted);">Pending</div>
                        <div class="text-2xl font-bold">${pendingCount} order${pendingCount === 1 ? '' : 's'}</div>
                        <div class="text-xs opacity-70 mt-2">₦${pendingTotal.toLocaleString()} awaiting</div>
                    </div>
                    <div class="glass-card p-4 rounded-xl" style="background: var(--bg-secondary); border: 1px solid var(--border);">
                        <div class="text-sm uppercase tracking-wide mb-2" style="color: var(--text-muted);">Last 7 days</div>
                        <div class="text-2xl font-bold">₦${last7Total.toLocaleString()}</div>
                        <div class="text-xs opacity-70 mt-2">${verifiedCount} fulfilled</div>
                    </div>
                `;
            }

            if (!tuckshopOrders || tuckshopOrders.length === 0) {
                tbody.innerHTML = '<tr><td colspan="5" class="py-10 text-center opacity-50">No orders found<br><span style="font-size:12px; opacity: 0.7;">Drop orders will appear here automatically</span></td></tr>';
                return;
            }

            const sortedOrders = [...tuckshopOrders].sort((a, b) => {
                const da = a.date || a.timestamp || Date.now();
                const db = b.date || b.timestamp || Date.now();
                const tsA = da && typeof da.toDate === 'function' ? da.toDate().getTime() : new Date(da).getTime();
                const tsB = db && typeof db.toDate === 'function' ? db.toDate().getTime() : new Date(db).getTime();
                return tsB - tsA;
            });
            let lastDateKey = '';
            const rows = [];

            sortedOrders.forEach(order => {
                let orderDate = order.date || order.timestamp;
                if (orderDate && typeof orderDate.toDate === 'function') orderDate = orderDate.toDate();
                else orderDate = new Date(orderDate || Date.now());
                const dateKey = orderDate.toISOString().slice(0, 10);
                if (dateKey !== lastDateKey) {
                    rows.push(`<tr class="bg-white/5"><td colspan="5" class="py-3 px-2 text-xs uppercase tracking-wide text-zinc-400">${formatDateLabel(dateKey)}</td></tr>`);
                    lastDateKey = dateKey;
                }

                const statusVal = String(order.status || 'Pending');
                const orderIdStr = String(order.id || '');
                let auditHtml = '';
                if ((statusVal === 'Verified' || statusVal === 'Completed' || statusVal === 'completed') && (order.verifiedBy || order.completedBy)) {
                    auditHtml = `<div class="text-[10px] opacity-60 mt-1">✓ ${escapeHtml(String(order.verifiedBy || order.completedBy || 'Staff'))}</div>`;
                } else if (statusVal === 'Rejected' && order.rejectedBy) {
                    auditHtml = `<div class="text-[10px] opacity-60 mt-1">✗ ${escapeHtml(String(order.rejectedBy))}</div>`;
                } else if ((statusVal === 'Processing' || statusVal === 'processing') && order.acceptedBy) {
                    auditHtml = `<div class="text-[10px] opacity-60 mt-1">⚙ ${escapeHtml(String(order.acceptedBy))}</div>`;
                }
                const clientName = order.clientName || (order.userId ? 'Student' : 'Unknown');
                const itemsVal = order.items || '';
                const totalVal = Number(order.total) || 0;
                let badgeClass = 'bg-yellow-100 text-yellow-700';
                if (statusVal === 'Verified' || statusVal === 'Completed' || statusVal === 'completed') badgeClass = 'bg-green-100 text-green-700';
                else if (statusVal === 'Rejected') badgeClass = 'bg-red-100 text-red-700';
                else if (statusVal === 'Processing' || statusVal === 'processing') badgeClass = 'bg-blue-100 text-blue-700';
                const canAct = statusVal === 'Pending' || statusVal === 'Processing' || statusVal === 'processing';
                let actionsHtml = '<span class="opacity-30">—</span>';
                if (canAct) {
                    if (statusVal === 'Pending') {
                        actionsHtml = `
                            <div class="flex gap-2">
                                <button onclick="updateTuckshopOrderStatus('${orderIdStr}', 'Processing')" class="text-blue-600 hover:bg-blue-50 p-1 rounded transition-colors" title="Accept & Start Prepping"><i class="fa-solid fa-play"></i></button>
                                <button onclick="updateTuckshopOrderStatus('${orderIdStr}', 'Verified')" class="text-green-600 hover:bg-green-50 p-1 rounded transition-colors" title="Mark Verified"><i class="fa-solid fa-check"></i></button>
                                <button onclick="updateTuckshopOrderStatus('${orderIdStr}', 'Rejected')" class="text-red-600 hover:bg-red-50 p-1 rounded transition-colors" title="Mark Rejected"><i class="fa-solid fa-xmark"></i></button>
                            </div>`;
                    } else {
                        actionsHtml = `
                            <div class="flex gap-2">
                                <button onclick="updateTuckshopOrderStatus('${orderIdStr}', 'Verified')" class="text-green-600 hover:bg-green-50 p-1 rounded transition-colors" title="Mark Complete"><i class="fa-solid fa-check-double"></i></button>
                                <button onclick="updateTuckshopOrderStatus('${orderIdStr}', 'Rejected')" class="text-red-600 hover:bg-red-50 p-1 rounded transition-colors" title="Mark Rejected"><i class="fa-solid fa-xmark"></i></button>
                            </div>`;
                    }
                }

                rows.push(`
                    <tr class="border-b border-black/5 hover:bg-black/5 transition-colors">
                        <td class="py-3 px-2 font-medium">
                            <div>${escapeHtml(String(clientName))}</div>
                            ${order.userEmail ? `<div class="text-[10px] opacity-50">${escapeHtml(String(order.userEmail))}</div>` : ''}
                            ${orderIdStr ? `<div class="text-[10px] opacity-40 mt-1">#${orderIdStr.slice(-6)}</div>` : ''}
                        </td>
                        <td class="py-3 px-2 text-xs order-items-cell" style="max-width: 260px; white-space: normal; word-break: break-word; overflow-wrap: anywhere;" title="${escapeHtml(String(itemsVal))}">${escapeHtml(String(itemsVal))}</td>
                        <td class="py-3 px-2 font-bold text-[var(--ts-accent)]">₦${totalVal.toLocaleString()}</td>
                        <td class="py-3 px-2">
                            <span class="px-2 py-1 rounded-full text-[10px] font-bold uppercase ${badgeClass}">${escapeHtml(String(statusVal))}</span>
                            ${auditHtml}
                        </td>
                        <td class="py-3 px-2">${actionsHtml}</td>
                    </tr>
                `)
            });

            tbody.innerHTML = rows.join('');
        }
        
        async function updateTuckshopOrderStatus(orderId, status) {
            const stockUserEmail = (currentUser.email || '').toLowerCase();
            const stockUserRole = (currentUser.role || '').toLowerCase();
            const canManageOrders = currentUser.role === 'admin' ||
                                   currentUser.role === 'pre-admin' ||
                                   currentUser.role === 'accounts' ||
                                   currentUser.role === 'veto-admin' ||
                                   currentUser.email === 'admin@ckaintl.com' ||
                                   vetoAdminEmails.includes(currentUser.email || '') ||
                                   (stockUserEmail.endsWith('@ckaintl.com') && stockUserRole !== 'student' && stockUserRole !== 'parent');
            if (!canManageOrders) {
                showToast('❌ Permission denied. Only Accounts, Admin, and Veto Admin can manage orders.', 'error');
                return;
            }
            try {
                const staffName = currentUser.realName || currentUser.codeName || currentUser.email || 'Unknown';
                const staffUid = currentUser.uid;
                const updateData = { status };
                const norm = String(status || '').toLowerCase();
                if (norm === 'verified' || norm === 'completed' || norm === 'complete') {
                    updateData.status = 'Verified';
                    updateData.verifiedBy = staffName;
                    updateData.verifiedByUid = staffUid;
                    updateData.completedBy = staffName;
                    updateData.completedAt = firebase.firestore.FieldValue.serverTimestamp();
                    updateData.verifiedAt = updateData.completedAt;
                } else if (norm === 'rejected' || norm === 'denied' || norm === 'cancelled') {
                    updateData.status = 'Rejected';
                    updateData.rejectedBy = staffName;
                    updateData.rejectedByUid = staffUid;
                    updateData.rejectedAt = firebase.firestore.FieldValue.serverTimestamp();
                } else if (norm === 'processing' || norm === 'prepping' || norm === 'accepted') {
                    updateData.status = 'Processing';
                    updateData.acceptedBy = staffName;
                    updateData.acceptedByUid = staffUid;
                    updateData.acceptedAt = firebase.firestore.FieldValue.serverTimestamp();
                }
                await db.collection('tuckshop_orders').doc(orderId).update(updateData);
                const order = tuckshopOrders.find(o => String(o.id) === String(orderId));
                if (order) {
                    Object.assign(order, updateData);
                    if (typeof order.verifiedAt === 'object' && order.verifiedAt && typeof order.verifiedAt.toDate === 'function') {
                        // keep Timestamp object as-is
                    }
                }
                localStorage.setItem('tuckshop_orders', JSON.stringify(tuckshopOrders));
                // Sync to Supabase fallback
                try {
                    if (order) syncToSupabase('tuckshop_orders', { id: orderId, ...order, ...updateData }, 'id');
                } catch (e) { console.warn(e); }
                if (document.getElementById('tsa-page-dashboard') && typeof tsaRefreshAll === 'function') {
                    try { tsaRefreshAll(); } catch (e) { console.warn(e); }
                } else {
                    renderTuckshopAdminTable();
                }
                showToast(`Order #${String(orderId).slice(-6)} → ${updateData.status}`,
                    (updateData.status === 'Rejected') ? 'error' : 'success');
            } catch (e) {
                console.error("Status update error:", e);
                const msg = e?.message || '';
                if (msg.includes('permission') || msg.includes('PERMISSION_DENIED')) {
                    showToast('❌ Permission denied. Cannot update order status.', 'error');
                } else {
                    showToast("Failed to update status: " + msg, "error");
                }
            }
        }
        
        async function triggerTuckshopBackup() {
            const canBackup = currentUser.role === 'admin' || currentUser.role === 'accounts' || currentUser.role === 'veto-admin' || currentUser.email === 'admin@ckaintl.com' || vetoAdminEmails.includes(currentUser.email || '');
            if (!canBackup) {
                showToast('❌ Permission denied. Only Accounts, Admin, and Veto Admin can run backups.', 'error');
                return;
            }
            showToast("🚀 Starting full Supabase Backup...");
            try {
                const collections = SUPABASE_SYNC_COLLECTIONS;
                let docCount = 0;
                for (const coll of collections) {
                    try {
                        const snapshot = await db.collection(coll.name).get();
                        for (const doc of snapshot.docs) {
                            try {
                                await syncToSupabase(coll.sb, { id: doc.id, ...doc.data() }, 'id');
                                docCount++;
                            } catch (dErr) { /* doc-level, skip */ }
                        }
                        if (coll.sub) {
                            for (const doc of snapshot.docs) {
                                try {
                                    const msgsSnapshot = await db.collection(coll.name).doc(doc.id).collection('messages').get();
                                    for (const msgDoc of msgsSnapshot.docs) {
                                        try {
                                            await syncToSupabase('chat_messages', { id: msgDoc.id, chat_id: doc.id, ...msgDoc.data() }, 'id');
                                            docCount++;
                                        } catch (me) { /* skip */ }
                                    }
                                } catch (subErr) { /* skip */ }
                            }
                        }
                    } catch (collErr) {
                        console.warn(`tuckshop backup skipped collection ${coll.name}:`, collErr);
                    }
                }
                localStorage.setItem('initial_backup_done', 'true');
                showToast(`✅ Backup Complete! (${docCount} docs)`);
            } catch (e) {
                console.error("Backup error:", e);
                showToast("Backup failed: " + (e.message || ''), "error");
            }
        }
        
        function updateTuckshopStockColor(select) {
            const val = select.value;
            select.style.color = val === 'In Stock' ? '#16a34a' : val === 'Low Stock' ? '#ca8a04' : '#dc2626';
            select.style.borderColor = val === 'In Stock' ? '#bcf0da' : val === 'Low Stock' ? '#fef08a' : '#fecaca';
        }
        
        function openTuckshopImageModal(icon, title) {
            document.getElementById('tsModalIcon').innerText = icon;
            document.getElementById('tsModalTitle').innerText = title;
            document.getElementById('tsImageModal').style.display = 'flex';
        }
        
        function closeTuckshopImageModal() {
            document.getElementById('tsImageModal').style.display = 'none';
        }
        
        function playGame(title, url) {
            window.open(url, '_blank');
            showToast(`Opening ${title} in new tab (third-party game)`, 'info');
        }
        
        function closeGamePlayer() {
            const modal = document.getElementById('gamePlayerModal');
            const iframe = document.getElementById('gameIframe');
            
            if (!modal || !iframe) return;
            
            iframe.src = '';
            modal.style.display = 'none';
            document.body.style.overflow = ''; // Restore scrolling
        }
        
        // Function to update user XP and sync with Firestore
        async function updateUserXP(amount) {
            if (!currentUser || !currentUser.uid || amount <= 0) return;
            
            try {
                const newXP = (currentUser.xp || 0) + amount;
                await db.collection('users').doc(currentUser.uid).update({
                    xp: newXP
                });
                currentUser.xp = newXP;
                
                // Refresh UI if on dashboard or admin dashboard
                if (currentView === 'dashboard') {
                    renderView('dashboard');
                }
                
                showToast(`Earned ${amount} XP! ⭐`, 'success');
            } catch (error) {
                console.error('Error updating XP:', error);
            }
        }
        
        // Listen for messages from game origins
        const allowedGameOrigins = [
            'https://hallway-runner--obotvictor603.replit.app',
            'https://pixel-sky-hop.vercel.app',
            'https://escape.puzzlesunlocked.com',
            'https://www.renderfiction.com'
        ];
        
        window.addEventListener('message', (event) => {
            // Only accept messages from allowed game origins
            if (!allowedGameOrigins.includes(event.origin)) return;
            
            const data = event.data;
            // Check if the message contains a score/points
            if (data && (data.type === 'gameScore' || data.type === 'score' || data.points)) {
                const score = data.score || data.points;
                if (typeof score === 'number' && score > 0) {
                    updateUserXP(score);
                }
            }
        });
        
        // ============================================
        // DIRECT & GROUP MESSAGING FUNCTIONS
        // ============================================
        let currentChatId = null;
        let currentChatType = null;
        let newChatType = 'direct';
        let selectedGroupUsers = [];
        
        async function loadDirectMessages() {
        const chatList = document.getElementById('chatList');
        if (!chatList) return;
        chatList.innerHTML = '<div class="p-4 text-center" style="color: var(--text-muted);"><div class="skeleton h-4 w-1/3 mb-2 mx-auto"></div>Loading chats...</div>';
        
        if (window.chatListListener) window.chatListListener();
        
        window.chatListListener = db.collection('chats')
        .where('participants', 'array-contains', currentUser.uid)
        .onSnapshot(snapshot => {
        try {
        let chats = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
        chats.sort((a, b) => {
        const timeA = a.lastMessageTime?.toMillis ? a.lastMessageTime.toMillis() : (a.lastMessageTime || 0);
        const timeB = b.lastMessageTime?.toMillis ? b.lastMessageTime.toMillis() : (b.lastMessageTime || 0);
        return timeB - timeA;
        });
        
        if (chats.length === 0) {
        chatList.innerHTML = '<div class="p-8 text-center" style="color: var(--text-muted);">No chats yet. Start a new conversation!</div>';
        return;
        }
        renderChatList(chats);
        } catch (error) {
        console.error('Error rendering chats:', error);
        chatList.innerHTML = `<div class="p-4 text-center" style="color: var(--danger);">Render error: ${error.message}</div>`;
        }
        }, error => {
        console.error('Error loading chats:', error);
        chatList.innerHTML = `<div class="p-4 text-center" style="color: var(--danger);">Connection error: ${error.message}</div>`;
        });
        }
        
        function renderChatList(chats) {
        const chatList = document.getElementById('chatList');
        if (!chatList) return;
        if (chats.length === 0) {
        chatList.innerHTML = '<div class="p-8 text-center" style="color: var(--text-muted);">No chats found</div>';
        return;
        }
        chatList.innerHTML = chats.map(chat => {
        const isGroup = chat.type === 'group';
        let name = 'Unknown';
        let avatar = 'U';
        if (isGroup) {
        name = chat.name || 'Group';
        avatar = '👥';
        } else {
        // Find the name and avatar that doesn't belong to the current user
        const myName = currentUser.codeName;
        const myInitial = myName.charAt(0).toUpperCase();
        // Look for the first name/avatar that isn't ours
        const otherNameIndex = chat.participantNames.findIndex(n => n !== myName);
        if (otherNameIndex !== -1) {
        name = chat.participantNames[otherNameIndex];
        avatar = chat.participantAvatars[otherNameIndex];
        } else {
        // Fallback: if we only find our own name (e.g. chat with self or data error)
        // use the other index logic
        const otherIndex = chat.participants.indexOf(currentUser.uid) === 0 ? 1 : 0;
        name = chat.participantNames[otherIndex] || 'Unknown';
        avatar = chat.participantAvatars[otherIndex] || 'U';
        }
        }
        const lastMessage = chat.lastMessage || 'No messages yet';
        const time = chat.lastMessageTime ? formatMessageTime(chat.lastMessageTime) : '';
        const unread = chat.unreadCount || 0;
        const escapedName = name.replace(/'/g, "\\'");
        const escapedAvatar = avatar.replace(/'/g, "\\'");
        return `
        <div class="chat-list-item" onclick="openChat('${chat.id}', '${chat.type}', '${escapedName}', '${escapedAvatar}')">
        <div class="chat-avatar">${avatar}</div>
        <div class="chat-list-info">
        <div class="chat-list-name">
        ${name}
        ${isGroup ? '<span class="group-badge">GROUP</span>' : ''}
        </div>
        <div class="chat-list-preview">${lastMessage}</div>
        </div>
        <div class="chat-list-meta">
        <div class="chat-list-time">${time}</div>
        ${unread > 0 ? `<div class="chat-list-badge">${unread}</div>` : ''}
        </div>
        </div>
        `;
        }).join('');
        }
        
        function formatMessageTime(timestamp) {
        if (!timestamp) return '';
        const date = timestamp.toDate ? timestamp.toDate() : new Date(timestamp);
        const now = new Date();
        const diff = now - date;
        const days = Math.floor(diff / (1000 * 60 * 60 * 24));
        if (days === 0) {
        return date.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
        } else if (days === 1) {
        return 'Yesterday';
        } else if (days < 7) {
        return date.toLocaleDateString([], { weekday: 'short' });
        } else {
        return date.toLocaleDateString([], { month: 'short', day: 'numeric' });
        }
        }
        
        function openChat(chatId, chatType, name, avatar) {
        // Leave previous room if any
        if (currentChatId && socket) {
            socket.emit('leave-chat', currentChatId);
        }
        
        currentChatId = chatId;
        currentChatType = chatType;
        
        // Join new room
        if (socket) {
            socket.emit('join-chat', chatId);
        }
        
        const container = document.getElementById('contentContainer');
        container.innerHTML = getChatViewHTML(chatId, chatType, name, avatar);
        loadChatMessages(chatId);
        }
        
        function getChatViewHTML(chatId, chatType, name, avatar) {
        return `
        <div class="flex flex-col h-[calc(100vh-140px)]">
        <div class="glass-card p-4 border-b flex items-center gap-3" style="border-color: var(--border);">
        <button onclick="renderView('messages')" class="btn-icon">←</button>
        <div class="chat-avatar" style="width: 40px; height: 40px; font-size: 16px;">
        ${avatar || (chatType === 'group' ? '👥' : 'U')}
        </div>
        <div class="flex-1">
        <div class="font-semibold">${name || 'Chat'}</div>
        <div class="text-xs" style="color: var(--text-muted);">${chatType === 'group' ? 'Group Chat' : 'Direct Message'}</div>
        </div>
        <div class="flex items-center gap-2">
            ${chatType === 'direct' ? `
            <button onclick="initiateVoiceCall('${chatId}', '${(name || 'Chat').replace(/'/g, "\\'")}', '${avatar || 'U'}', false)" class="btn-icon" title="Voice Call">📞</button>
            <button onclick="initiateVoiceCall('${chatId}', '${(name || 'Chat').replace(/'/g, "\\'")}', '${avatar || 'U'}', true)" class="btn-icon" title="Video Call">📹</button>
            ` : ''}
            <button onclick="showChatOptions()" class="btn-icon">⋮</button>
        </div>
        </div>
        <div id="chatMessages" class="flex-1 p-4 overflow-y-auto space-y-3" style="background: var(--bg-secondary);">
        <div class="text-center" style="color: var(--text-muted);">Loading messages...</div>
        </div>
        <div id="p2pTypingStatus" class="px-4 py-1 text-[10px] text-zinc-500 italic h-4"></div>
        <div class="glass-card p-3 border-t" style="border-color: var(--border);">
        <div id="replyBanner" class="hidden mb-2 px-3 py-2 rounded-lg" style="background: var(--bg-hover); border: 1px solid var(--border);">
        <div class="flex items-center justify-between gap-2">
        <div class="text-xs" style="color: var(--text-secondary);" id="replyText"></div>
        <button class="btn-icon" type="button" onclick="clearReplyContext(currentChatType)">✕</button>
        </div>
        </div>
        <div class="flex gap-2 items-center">
        <button type="button" id="voiceRecordBtn" class="btn-icon voice-record-btn" title="Hold to record voice note"
                onmousedown="startVoiceRecording(event)" ontouchstart="startVoiceRecording(event)"
                onmouseup="stopVoiceRecording(true)" ontouchend="stopVoiceRecording(true)"
                onmouseleave="if(window._voiceRecorder && window._voiceRecorder.recording){stopVoiceRecording(false);}"
                style="min-width:44px;min-height:44px;">
            <i class="fa-solid fa-microphone" id="voiceMicIcon"></i>
        </button>
        <input type="text" id="messageInput" class="input-neon flex-1" placeholder="Type a message..." 
            onkeydown="if(event.key==='Enter')sendMessage()"
            oninput="sendTypingStatus()">
        <button onclick="sendMessage()" class="btn-bubble btn-bubble-small">Send</button>
        </div>
        <!-- Voice recording status bar (WhatsApp-style) -->
        <div id="voiceRecordingBar" class="hidden voice-recording-bar" style="display:none;margin-top:8px;padding:10px 14px;border-radius:999px;background:linear-gradient(90deg,rgba(224,85,85,0.15),rgba(224,85,85,0.05));border:1px solid rgba(224,85,85,0.3);align-items:center;gap:12px;">
            <span class="voice-rec-pulse" style="width:10px;height:10px;background:var(--danger);border-radius:50%;animation:voicePulse 1s infinite;"></span>
            <span id="voiceRecordingTimer" style="font-family:'JetBrains Mono',monospace;font-size:13px;font-weight:600;">00:00</span>
            <span style="flex:1;font-size:12px;color:var(--text-muted);">Recording… release to send, swipe/cancel to discard</span>
            <button type="button" onclick="cancelVoiceRecording()" class="btn-icon" style="color:var(--danger);min-width:36px;min-height:36px;">
                <i class="fa-solid fa-trash"></i>
            </button>
        </div>
        </div>
        </div>
        `;
        }
        

        // ────────────────────────────────────────────────────────────
        // VOICE NOTE CONTROLLER (WhatsApp-style)
        // ────────────────────────────────────────────────────────────
        window._voiceRecorder = { recording: false, mediaRecorder: null, chunks: [], startTime: 0, timerInt: null, stream: null };
        window._voiceActiveAudio = null;

        async function startVoiceRecording(ev) {
            try { ev.preventDefault(); } catch(e){}
            const rec = window._voiceRecorder;
            if (rec.recording) return;
            if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                showToast('Microphone not supported on this browser.', 'error');
                return;
            }
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ audio: { echoCancellation: true, noiseSuppression: true, sampleRate: 44100, channelCount: 1 } });
                rec.stream = stream;
                let mime = 'audio/webm;codecs=opus';
                if (!window.MediaRecorder || !MediaRecorder.isTypeSupported(mime)) {
                    mime = 'audio/webm';
                    if (!MediaRecorder.isTypeSupported(mime)) mime = '';
                }
                const mr = mime ? new MediaRecorder(stream, { mimeType: mime }) : new MediaRecorder(stream);
                rec.mediaRecorder = mr;
                rec.chunks = [];
                rec.startTime = Date.now();
                mr.ondataavailable = function(e) { if (e.data && e.data.size > 0) rec.chunks.push(e.data); };
                mr.onstop = function() {};
                mr.start(100);
                rec.recording = true;

                // UI
                const bar = document.getElementById('voiceRecordingBar');
                const icon = document.getElementById('voiceMicIcon');
                const btn = document.getElementById('voiceRecordBtn');
                if (bar) { bar.style.display = 'flex'; bar.classList.remove('hidden'); }
                if (icon) { icon.className = 'fa-solid fa-square'; icon.style.color = 'var(--danger)'; }
                if (btn) {
                    btn.style.background = 'rgba(224,85,85,0.15)';
                    btn.style.border = '1px solid rgba(224,85,85,0.3)';
                }

                rec.timerInt = setInterval(function(){
                    const elapsed = Math.floor((Date.now() - rec.startTime) / 1000);
                    const mm = String(Math.floor(elapsed / 60)).padStart(2,'0');
                    const ss = String(Math.floor(elapsed % 60)).padStart(2,'0');
                    const t = document.getElementById('voiceRecordingTimer');
                    if (t) t.textContent = mm + ':' + ss;
                    // Hard cap at 5 minutes
                    if (elapsed >= 300) { stopVoiceRecording(true); }
                }, 250);
            } catch (err) {
                console.error('[VOICE] start failed:', err);
                showToast('Could not access microphone: ' + (err.message || err), 'error');
                cleanupVoiceRecorder();
            }
        }

        function stopVoiceRecording(shouldSend) {
            const rec = window._voiceRecorder;
            if (!rec || !rec.recording) return;
            const elapsed = (Date.now() - rec.startTime) / 1000;
            if (rec.timerInt) { clearInterval(rec.timerInt); rec.timerInt = null; }
            const chunksCopy = rec.chunks.slice();
            const finalDuration = elapsed;
            const wasRecording = rec.recording;
            rec.recording = false;

            try { rec.mediaRecorder && rec.mediaRecorder.stop(); } catch(e){}

            // Hide bar + reset icon
            const bar = document.getElementById('voiceRecordingBar');
            const icon = document.getElementById('voiceMicIcon');
            const btn = document.getElementById('voiceRecordBtn');
            if (bar) { bar.style.display = 'none'; bar.classList.add('hidden'); }
            if (icon) { icon.className = 'fa-solid fa-microphone'; icon.style.color = ''; }
            if (btn) { btn.style.background = ''; btn.style.border = ''; }
            const timer = document.getElementById('voiceRecordingTimer');
            if (timer) timer.textContent = '00:00';

            if (elapsed < 0.5) {
                // Too short → discard silently
                cleanupVoiceRecorder();
                if (shouldSend !== false) showToast('Recording too short — discarded.', 'info');
                return;
            }

            if (!shouldSend) {
                cleanupVoiceRecorder();
                showToast('Voice note cancelled.', 'info');
                return;
            }

            try {
                const blob = new Blob(chunksCopy, { type: (rec.mediaRecorder && rec.mediaRecorder.mimeType) || 'audio/webm' });
                const file = new File([blob], 'voice_' + Date.now() + '.webm', { type: blob.type });
                uploadAndSendVoiceNote(file, Math.round(finalDuration));
            } catch (e) {
                console.error('[VOICE] blob build failed:', e);
                showToast('Voice note failed: ' + (e.message || e), 'error');
                cleanupVoiceRecorder();
            }
        }

        function cancelVoiceRecording() {
            stopVoiceRecording(false);
        }

        function cleanupVoiceRecorder() {
            const rec = window._voiceRecorder;
            if (!rec) return;
            if (rec.timerInt) { clearInterval(rec.timerInt); rec.timerInt = null; }
            if (rec.stream) {
                try { rec.stream.getTracks().forEach(function(t){ t.stop(); }); } catch(e){}
                rec.stream = null;
            }
            rec.recording = false;
            rec.mediaRecorder = null;
            rec.chunks = [];
            rec.startTime = 0;
        }

        async function uploadAndSendVoiceNote(file, durationSec) {
            if (!currentChatId) return;
            try {
                // 1) Try Firebase Storage upload first; fall back to inline base64 DataURL
                let audioUrl = '';
                let audioDataURL = '';
                try {
                    if (typeof firebase !== 'undefined' && firebase.storage) {
                        const storage = firebase.storage();
                        const ref = storage.ref('voice_notes/' + currentChatId + '/' + currentUser.uid + '_' + Date.now() + '_' + Math.random().toString(36).slice(2,8) + '.webm');
                        const snap = await ref.put(file, { contentType: file.type || 'audio/webm' });
                        audioUrl = await snap.ref.getDownloadURL();
                    }
                } catch (upErr) {
                    console.warn('[VOICE] Storage upload failed, falling back to DataURL:', upErr);
                }

                if (!audioUrl) {
                    // Fallback: inline data URL (max ~5MB-ish doc-size enforced by cap 1:30)
                    const reader = new FileReader();
                    audioDataURL = await new Promise(function(res, rej){
                        reader.onload = function(e){ res(e.target.result); };
                        reader.onerror = rej;
                        reader.readAsDataURL(file);
                    });
                }

                const payload = {
                    type: 'voice',
                    text: '🎤 Voice note (' + formatVoiceDuration(durationSec) + ')',
                    audioUrl: audioUrl || '',
                    audioDataURL: audioDataURL || '',
                    duration: durationSec,
                    senderId: currentUser.uid,
                    senderName: currentUser.codeName || currentUser.realName || 'Unknown',
                    timestamp: firebase.firestore.FieldValue.serverTimestamp()
                };
                if (activeReplyContext && (activeReplyContext.scope === 'direct' || activeReplyContext.scope === 'group')) {
                    payload.replyTo = {
                        id: activeReplyContext.messageId,
                        text: activeReplyContext.text,
                        senderName: activeReplyContext.senderName
                    };
                }

                const messageRef = await db.collection('chats').doc(currentChatId).collection('messages').add(payload);
                clearReplyContext(currentChatType);

                await db.collection('chats').doc(currentChatId).update({
                    lastMessage: '🎤 Voice note',
                    lastMessageTime: firebase.firestore.FieldValue.serverTimestamp(),
                    lastSenderId: currentUser.uid,
                    lastSenderName: currentUser.codeName || currentUser.realName || 'Unknown'
                });

                try {
                    const msgSnap = await messageRef.get();
                    const flat = msgSnap.exists ? msgSnap.data() : payload;
                    await syncToSupabase('chat_messages', { id: messageRef.id, chat_id: currentChatId, ...flat }, 'id');
                } catch(sbe){ console.warn('[VOICE] sb sync', sbe); }

                if (socket && socket.connected) {
                    socket.emit('chat-message', {
                        chatId: currentChatId,
                        messageId: messageRef.id,
                        senderId: currentUser.uid,
                        senderName: payload.senderName,
                        type: 'voice'
                    });
                }
            } catch (err) {
                console.error('[VOICE] send failed:', err);
                showToast('Failed to send voice note: ' + (err.message || err), 'error');
            } finally {
                cleanupVoiceRecorder();
            }
        }

        function formatVoiceDuration(sec) {
            sec = Math.max(0, Math.floor(sec || 0));
            const mm = String(Math.floor(sec / 60)).padStart(2, '0');
            const ss = String(sec % 60).padStart(2, '0');
            return mm + ':' + ss;
        }

        function toggleVoicePlayback(msgId, source, typeHint) {
            const audio = document.getElementById('vaudio-' + msgId);
            const playIcon = document.getElementById('vpicon-' + msgId);
            const playBtn = document.getElementById('vpbtn-' + msgId);
            if (!audio) return;

            // Stop any other active voice audio
            if (window._voiceActiveAudio && window._voiceActiveAudio !== audio && !window._voiceActiveAudio.paused) {
                try { window._voiceActiveAudio.pause(); } catch(e){}
                const otherId = window._voiceActiveAudio.id && window._voiceActiveAudio.id.replace('vaudio-', '');
                if (otherId) {
                    const otherIcon = document.getElementById('vpicon-' + otherId);
                    if (otherIcon) otherIcon.className = 'fa-solid fa-play';
                }
            }

            if (audio.paused) {
                audio.play().then(function(){
                    window._voiceActiveAudio = audio;
                    if (playIcon) playIcon.className = 'fa-solid fa-pause';
                }).catch(function(e){
                    console.warn('[VOICE] play err', e);
                    showToast('Unable to play this voice note.', 'error');
                });
            } else {
                audio.pause();
                if (playIcon) playIcon.className = 'fa-solid fa-play';
            }
        }

        function onVoiceAudioTimeUpdate(msgId, audioEl) {
            const duration = audioEl.duration || 0;
            const current = audioEl.currentTime || 0;
            const progress = document.getElementById('vwavep-' + msgId);
            const timeLbl = document.getElementById('vtime-' + msgId);
            if (progress && duration > 0) {
                progress.style.width = Math.min(100, (current / duration) * 100) + '%';
            }
            if (timeLbl) {
                const remain = Math.max(0, Math.ceil((duration - current)));
                const mm = String(Math.floor(remain / 60)).padStart(2, '0');
                const ss = String(Math.floor(remain % 60)).padStart(2, '0');
                timeLbl.textContent = mm + ':' + ss;
            }
        }

        function onVoiceAudioEnded(msgId) {
            const playIcon = document.getElementById('vpicon-' + msgId);
            const progress = document.getElementById('vwavep-' + msgId);
            if (playIcon) playIcon.className = 'fa-solid fa-play';
            if (progress) progress.style.width = '0%';
            if (window._voiceActiveAudio && window._voiceActiveAudio.id === 'vaudio-' + msgId) {
                window._voiceActiveAudio = null;
            }
        }

        async function loadChatMessages(chatId) {
            const chatMessages = document.getElementById('chatMessages');
            if (!chatMessages) return;
            
            if (messageListener) {
                messageListener();
            }
            
            const scope = currentChatType; // 'direct' or 'group'
            
            messageListener = db.collection('chats').doc(chatId).collection('messages')
                .orderBy('timestamp', 'asc')
                .onSnapshot(snapshot => {
                    if (snapshot.empty) {
                        chatMessages.innerHTML = '<div class="text-center" style="color: var(--text-muted); margin-top: 40px;">No messages yet. Start the conversation!</div>';
                        return;
                    }
                    
                    // Clear current scope's cache
                    if (messageCache[scope]) messageCache[scope].clear();
                    
                    let lastDate = null;
                    chatMessages.innerHTML = snapshot.docs.map(doc => {
                        const msg = doc.data();
                        if (messageCache[scope]) messageCache[scope].set(doc.id, { id: doc.id, ...msg });
                        
                        const isMe = msg.senderId === currentUser.uid;
                        const roleLower = (currentUser.role || '').toLowerCase();
                        const isAdminOrVeto = roleLower === 'admin' || roleLower === 'veto-admin' || roleLower === 'veto'
                            || (currentUser.email && (currentUser.email || '').toLowerCase() === 'admin@ckaintl.com')
                            || (currentUser.email && (currentUser.email || '').toLowerCase() === 'veto@ckaintl.com');
                        const canModerate = isAdminOrVeto;
                        const canEdit = isMe || canModerate;
                        const canDelete = isMe || canModerate;
                        
                        // Handle missing timestamp locally
                        const date = msg.timestamp ? msg.timestamp.toDate() : new Date();
                        const showDate = lastDate !== date.toDateString();
                        lastDate = date.toDateString();
                        
                        const replyBlock = msg.replyTo ? `
                            <div class="message-reply-quote">
                                <div class="text-xs font-semibold mb-1">${msg.replyTo.senderName || 'Unknown'}</div>
                                <div class="text-xs opacity-80">${msg.replyTo.text || ''}</div>
                            </div>` : '';
                        
                        const reactions = msg.reactions ? Object.values(msg.reactions).filter(Boolean) : [];
                        const reactionCounts = reactions.reduce((acc, emoji) => {
                            acc[emoji] = (acc[emoji] || 0) + 1;
                            return acc;
                        }, {});
                        const reactionsHtml = Object.keys(reactionCounts).length ? `
                            <div class="message-reactions">
                                ${Object.entries(reactionCounts).map(([emoji, count]) => `<span class="reaction-chip">${emoji} <span style="opacity:0.8;">${count}</span></span>`).join('')}
                            </div>` : '';
        
                        if (msg.type === 'call_log') {
                            return `
                            <div class="flex justify-center my-2">
                                <div class="px-4 py-1.5 rounded-full text-[10px] font-mono uppercase tracking-wider" style="background: var(--bg-hover); border: 1px solid var(--border); color: var(--text-secondary);">
                                    ${msg.text} • ${date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}
                                </div>
                            </div>`;
                        }

                        // WhatsApp-style voice note player
                        if (msg.type === 'voice' || msg.type === 'audio') {
                            const voiceDuration = msg.duration || 0;
                            const mm = String(Math.floor(voiceDuration / 60)).padStart(2, '0');
                            const ss = String(Math.floor(voiceDuration % 60)).padStart(2, '0');
                            const displayName = msg.senderName || 'Unknown';
                            return `
                            ${showDate ? `<div class="text-center text-xs my-4" style="color: var(--text-muted);">${date.toLocaleDateString()}</div>` : ''}
                            <div class="flex ${isMe ? 'justify-end' : 'justify-start'}">
                                <div class="${isMe ? 'chat-bubble-user' : 'chat-bubble-other'} max-w-[75%] relative group" data-message-id="${doc.id}" data-message-scope="${scope}" data-sender-id="${msg.senderId || ''}">
                                    <div class="message-actions-row">
                                        <button class="message-action-icon-btn" type="button" onclick="replyToMessage('${doc.id}','${scope}')">↩</button>
                                        <button class="message-action-icon-btn" type="button" onclick="forwardMessage('${doc.id}','${scope}')">➡</button>
                                        ${canDelete ? `<button class="message-action-icon-btn danger" type="button" onclick="deleteMessage('${doc.id}','${scope}')">🗑</button>` : ''}
                                        <button class="message-action-icon-btn" type="button" onclick="openMessageMenuById('${doc.id}','${scope}')">⋯</button>
                                    </div>
                                    ${!isMe && scope === 'group' ? `<div class="text-xs font-semibold mb-1" style="color: var(--text-secondary);">${displayName}</div>` : ''}
                                    <div class="flex items-center gap-3 voice-note-row" style="min-width:220px;">
                                        <button type="button" class="voice-play-btn" id="vpbtn-${doc.id}" onclick="toggleVoicePlayback('${doc.id}', '${msg.audioUrl || msg.audioDataURL || ''}', '${msg.type}')"
                                                style="width:38px;height:38px;border-radius:50%;flex-shrink:0;background:${isMe ? 'rgba(255,255,255,0.12)' : 'rgba(212,160,83,0.15)'};border:none;color:inherit;cursor:pointer;display:flex;align-items:center;justify-content:center;">
                                            <i class="fa-solid fa-play" id="vpicon-${doc.id}"></i>
                                        </button>
                                        <div style="flex:1;display:flex;flex-direction:column;gap:4px;">
                                            <div class="voice-waveform" id="vwave-${doc.id}" style="height:22px;display:flex;align-items:center;gap:2px;">
                                                <span style="color:var(--accent);font-size:11px;">🎵</span>
                                                <span style="flex:1;height:3px;background:currentColor;opacity:0.25;border-radius:2px;position:relative;overflow:hidden;">
                                                    <span id="vwavep-${doc.id}" style="position:absolute;left:0;top:0;height:100%;width:0%;background:currentColor;opacity:0.85;border-radius:2px;transition:width .1s linear;"></span>
                                                </span>
                                            </div>
                                            <div class="flex justify-between items-center text-[10px] opacity-70">
                                                <span style="font-family:'JetBrains Mono',monospace;"><audio id="vaudio-${doc.id}" preload="metadata" src="${msg.audioUrl || msg.audioDataURL || ''}" ontimeupdate="onVoiceAudioTimeUpdate('${doc.id}', this)" onended="onVoiceAudioEnded('${doc.id}')"></audio>
                                                <span id="vtime-${doc.id}">${mm}:${ss}</span></span>
                                                <span>${date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}</span>
                                            </div>
                                        </div>
                                    </div>
                                    ${reactionsHtml}
                                </div>
                            </div>
                            `;
                        }
        
                        return `
                        ${showDate ? `<div class="text-center text-xs my-4" style="color: var(--text-muted);">${date.toLocaleDateString()}</div>` : ''}
                        <div class="flex ${isMe ? 'justify-end' : 'justify-start'}">
                            <div class="${isMe ? 'chat-bubble-user' : 'chat-bubble-other'} max-w-[70%] relative group" data-message-id="${doc.id}" data-message-scope="${scope}" data-sender-id="${msg.senderId || ''}">
                                <div class="message-actions-row">
                                    <button class="message-action-icon-btn" type="button" onclick="replyToMessage('${doc.id}','${scope}')">↩</button>
                                    <button class="message-action-icon-btn" type="button" onclick="copyMessage('${doc.id}','${scope}')">⧉</button>
                                    ${canEdit ? `<button class="message-action-icon-btn" type="button" onclick="editMessage('${doc.id}','${scope}')">✏</button>` : ''}
                                    <button class="message-action-icon-btn" type="button" onclick="openReactPicker('${doc.id}','${scope}')">☺</button>
                                    <button class="message-action-icon-btn" type="button" onclick="forwardMessage('${doc.id}','${scope}')">➡</button>
                                    ${canDelete ? `<button class="message-action-icon-btn danger" type="button" onclick="deleteMessage('${doc.id}','${scope}')">🗑</button>` : ''}
                                    <button class="message-action-icon-btn" type="button" onclick="openMessageMenuById('${doc.id}','${scope}')">⋯</button>
                                </div>
                                ${!isMe && scope === 'group' ? `<div class="text-xs font-semibold mb-1" style="color: var(--text-secondary);">${msg.senderName || 'Unknown'}</div>` : ''}
                                ${replyBlock}
                                <div class="text-sm">${msg.text}</div>
                                <div class="text-xs mt-1 opacity-60 text-right">${date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}</div>
                                ${reactionsHtml}
                                <div class="message-actions-menu" id="menu-${scope}-${doc.id}">
                                    <div class="message-action-item" onclick="replyToMessage('${doc.id}','${scope}')">↩️ Reply</div>
                                    <div class="message-action-item" onclick="openReactPicker('${doc.id}','${scope}')">😊 React</div>
                                    <div class="message-action-item" onclick="copyMessage('${doc.id}','${scope}')">⧉ Copy</div>
                                    ${canEdit ? `<div class="message-action-item" onclick="editMessage('${doc.id}','${scope}')">✏️ Edit</div>` : ''}
                                    <div class="message-action-item" onclick="forwardMessage('${doc.id}','${scope}')">➡️ Forward</div>
                                    <div class="message-action-item" onclick="pinMessage('${doc.id}','${scope}')">📌 Pin</div>
                                    <div class="message-action-item" onclick="saveMessage('${doc.id}','${scope}')">⭐ Save</div>
                                    ${!isMe ? `<div class="message-action-item" onclick="reportMessage('${doc.id}','${scope}')">🚩 Report</div>` : ''}
                                    ${canDelete ? `<div class="message-action-item danger" onclick="deleteMessage('${doc.id}','${scope}')">🗑️ Delete</div>` : ''}
                                </div>
                            </div>
                        </div>
                        `;
                    }).join('');
                    chatMessages.scrollTop = chatMessages.scrollHeight;
                }, error => {
                    console.error('Error loading messages:', error);
                    chatMessages.innerHTML = `
                        <div class="p-6 text-center flex flex-col items-center justify-center space-y-3" style="color: var(--danger);">
                            <div>Failed to load messages: ${sanitizeHTML(error.message)}</div>
                            <button onclick="loadChatMessages('${chatId}')" class="btn-bubble btn-bubble-small" style="background: rgba(220,38,38,0.2); border: 1px solid rgba(220,38,38,0.4);">
                                🔄 Retry
                            </button>
                        </div>`;
                });
        }
        
        async function sendMessage() {
            const input = document.getElementById('messageInput');
            const text = input?.value.trim();
            if (!text || !currentChatId) return;
            
            console.log('[CHAT] Sending message to chatId:', currentChatId, 'Type:', currentChatType);
            
            const payload = {
                text: text,
                senderId: currentUser.uid,
                senderName: currentUser.codeName || currentUser.realName || 'Unknown',
                timestamp: firebase.firestore.FieldValue.serverTimestamp(),
                type: 'text'
            };
        
            if (activeReplyContext && (activeReplyContext.scope === 'direct' || activeReplyContext.scope === 'group')) {
                payload.replyTo = {
                    id: activeReplyContext.messageId,
                    text: activeReplyContext.text,
                    senderName: activeReplyContext.senderName
                };
            }
        
            try {
                // 1. Add message to subcollection
                const messageRef = await db.collection('chats').doc(currentChatId).collection('messages').add(payload);
                console.log('[CHAT] Message added to subcollection');
                
                if (input) input.value = '';
                clearReplyContext(currentChatType);
                
                // 2. Update the main chat document for sorting and preview
                await db.collection('chats').doc(currentChatId).update({
                    lastMessage: text,
                    lastMessageTime: firebase.firestore.FieldValue.serverTimestamp(),
                    lastSenderId: currentUser.uid,
                    lastSenderName: currentUser.codeName || currentUser.realName || 'Unknown'
                });
                console.log('[CHAT] Chat metadata updated');

                // 4. Sync to Supabase
                try {
                    const msgSnap = await messageRef.get();
                    const msgData = msgSnap.exists ? { id: messageRef.id, chat_id: currentChatId, ...msgSnap.data() } : { id: messageRef.id, chat_id: currentChatId, ...payload };
                    await syncToSupabase('chat_messages', msgData, 'id');
                    const chatSnap = await db.collection('chats').doc(currentChatId).get();
                    if (chatSnap.exists) {
                        await syncToSupabase('chats', { id: currentChatId, ...chatSnap.data() }, 'id');
                    }
                } catch (syncErr) { console.warn('[CHAT] sendMessage syncToSupabase failed:', syncErr); }
        
                // 3. Notify other clients in the socket room so the chat refreshes immediately
                if (socket?.connected) {
                    socket.emit('chat-message', {
                        chatId: currentChatId,
                        messageId: messageRef.id,
                        senderId: currentUser.uid,
                        senderName: payload.senderName,
                        text,
                        type: 'text'
                    });
                }
            } catch (error) {
                console.error('[CHAT] Error sending message:', error);
                showToast('Failed to send message: ' + error.message, 'error');
            }
        }
        
        function showChatOptions() {
        const modalTitle = document.getElementById('modalTitle');
        const modalContent = document.getElementById('modalContent');
        if (!modalTitle || !modalContent) return;

        modalTitle.textContent = 'Chat Options';

        // Check if user has global admin privileges (matching the backend delete rule)
        const isGlobalAdmin = currentUser.role === 'admin' || currentUser.role === 'veto-admin';

        modalContent.innerHTML = `
        <div class="space-y-2">
          <button onclick="viewChatParticipants()" class="w-full flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-white/5 transition-colors text-sm">
            <span class="emoji">👥</span> <span>View Participants</span>
          </button>
          <button onclick="clearChatHistory()" class="w-full flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-white/5 transition-colors text-sm text-orange-400">
            <span class="emoji">🧹</span> <span>Clear Chat History</span>
          </button>
          ${isGlobalAdmin ? `
          <button onclick="deleteConversation()" class="w-full flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-white/5 transition-colors text-sm text-red-400">
            <span class="emoji">🗑️</span> <span>Delete Conversation</span>
          </button>
          ` : ''}
        </div>
        `;
        document.getElementById('actionModal').classList.remove('hidden');
        }
        
        async function viewChatParticipants() {
        try {
        const chatDoc = await db.collection('chats').doc(currentChatId).get();
        const chatData = chatDoc.data();
        const names = chatData.participantNames || [];
        const avatars = chatData.participantAvatars || [];
        const modalTitle = document.getElementById('modalTitle');
        const modalContent = document.getElementById('modalContent');
        modalTitle.textContent = 'Participants';
        modalContent.innerHTML = `
        <div class="space-y-3 max-h-60 overflow-y-auto pr-2">
        ${names.map((name, i) => `
        <div class="flex items-center gap-3 p-2 rounded-lg bg-white/5">
        <div class="chat-avatar" style="width: 32px; height: 32px; font-size: 12px;">${avatars[i] || 'U'}</div>
        <div class="text-sm font-medium">${name}</div>
        </div>
        `).join('')}
        </div>
        <button onclick="showChatOptions()" class="btn-bubble w-full mt-4 py-2">Back</button>
        `;
        } catch (error) {
        showToast('Failed to load participants', 'error');
        }
        }
        
        async function clearChatHistory() {
        if (!confirm('Are you sure you want to clear all messages in this chat? This cannot be undone.')) return;
        try {
        closeModal();
        showToast('Clearing messages...', 'info');
        const messages = await db.collection('chats').doc(currentChatId).collection('messages').get();
        const batch = db.batch();
        messages.docs.forEach(doc => batch.delete(doc.ref));
        await batch.commit();
        // Update chat last message
        await db.collection('chats').doc(currentChatId).update({
        lastMessage: 'Messages cleared',
        lastMessageTime: firebase.firestore.FieldValue.serverTimestamp()
        });
        showToast('Chat history cleared', 'success');
        } catch (error) {
        showToast('Failed to clear chat', 'error');
        }
        }
        
        async function deleteConversation() {
        if (!confirm('Permanently delete this entire conversation? This will remove it for all participants.')) return;
        try {
        closeModal();
        showToast('Deleting chat...', 'info');
        // 1. Delete all messages
        const messages = await db.collection('chats').doc(currentChatId).collection('messages').get();
        const batch = db.batch();
        messages.docs.forEach(doc => batch.delete(doc.ref));
        await batch.commit();
        // 2. Delete the chat document
        await db.collection('chats').doc(currentChatId).delete();
        showToast('Conversation deleted', 'success');
        renderView('messages'); // Go back to message list
        } catch (error) {
        showToast('Failed to delete conversation', 'error');
        }
        }
        
        // ============================================
        // NEW CHAT MODAL FUNCTIONS
        // ============================================
        function openNewChatModal() {
        document.getElementById('newChatModal').classList.remove('hidden');
        setNewChatType('direct');
        loadUsersForChat();
        }
        
        function closeNewChatModal() {
        document.getElementById('newChatModal').classList.add('hidden');
        selectedGroupUsers = [];
        updateSelectedUsersDisplay();
        // Clean up global map to prevent memory leaks
        if (window.userSelectionMap) {
            window.userSelectionMap = {};
        }
        }
        
        function setNewChatType(type) {
        newChatType = type;
        document.getElementById('directChatTab').classList.toggle('active', type === 'direct');
        document.getElementById('groupChatTab').classList.toggle('active', type === 'group');
        document.getElementById('directChatSection').classList.toggle('hidden', type !== 'direct');
        document.getElementById('groupChatSection').classList.toggle('hidden', type !== 'group');
        }
        
        async function loadUsersForChat() {
        try {
        const userSearch = document.getElementById('userSearch')?.value.trim();
        const groupUserSearch = document.getElementById('groupUserSearch')?.value.trim();
        if (userSearch || groupUserSearch) return; // Don't refresh if user is searching
        
        const snapshot = await db.collection('users').get();
        const users = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
        .filter(u => u.id !== currentUser.uid);
        renderUserList(users, 'userList', 'direct');
        renderUserList(users, 'groupUserList', 'group');
        } catch (error) {
        console.error('Error loading users:', error);
        }
        }
        
        function renderUserList(users, elementId, type) {
        const container = document.getElementById(elementId);
        if (!container) return;
        if (users.length === 0) {
        container.innerHTML = '<div class="text-center text-sm" style="color: var(--text-muted);">No users found</div>';
        return;
        }
        if (!window.userSelectionMap) window.userSelectionMap = {};
        const now = Date.now();

        container.innerHTML = users.map((user, index) => {
            const uid = String(user.id || user.uid || user.userId || index).trim();
            const stableKey = `${elementId}_${uid}`;
            window.userSelectionMap[stableKey] = user;

            const minimal = {
                id: uid,
                uid: uid,
                codeName: user.codeName || '',
                realName: user.realName || '',
                email: user.email || ''
            };
            const dataPayload = encodeURIComponent(JSON.stringify(minimal));

            const displayName = user.codeName || user.realName || user.email || 'Unknown';
            const firstLetter = displayName.charAt(0).toUpperCase();
            let isOnline = false;
            if (user.lastSeen) {
                const lastSeenDate = user.lastSeen.toDate ? user.lastSeen.toDate() : new Date(user.lastSeen);
                isOnline = (now - lastSeenDate.getTime()) < 10000;
            }
            const statusBadge = isOnline
                ? '<span class="flex items-center gap-1 text-[10px] text-green-500 font-medium uppercase tracking-widest"><span class="w-1.5 h-1.5 rounded-full bg-green-500 animate-pulse"></span> Online</span>'
                : '<span class="flex items-center gap-1 text-[10px] text-zinc-500 font-medium uppercase tracking-widest"><span class="w-1.5 h-1.5 rounded-full bg-zinc-500"></span> Offline</span>';

            const isSelected = type === 'group' && selectedGroupUsers.some(u => getUserId(u) === uid);
            const selectedStyle = isSelected ? 'background: rgba(139,0,0,0.2); border: 1px solid rgba(139,0,0,0.5);' : '';
            const checkBadge = isSelected ? '<span class="text-xs text-red-400 font-bold ml-2">✓ Selected</span>' : '';

            const clickHandler = type === 'direct'
                ? `onclick="startDirectChatFromElement(this)"`
                : `onclick="toggleGroupUserFromElement(this)"`;

            return `
            <div class="chat-list-item ${isSelected ? 'selected' : ''}" style="${selectedStyle}" data-user-json="${dataPayload}" data-user-key="${stableKey}" data-user-id="${uid}" ${clickHandler}>
            <div class="chat-avatar">${firstLetter}</div>
            <div class="chat-list-info flex-1">
            <div class="flex items-center justify-between">
                <div class="chat-list-name flex items-center">${displayName} ${checkBadge}</div>
                ${statusBadge}
            </div>
            <div class="chat-list-preview">${user.email || ''}</div>
            </div>
            </div>
            `;
        }).join('');
        }

        function extractUserFromElement(el) {
            if (!el) return null;
            const target = el.closest ? (el.closest('.chat-list-item') || el) : el;
            let user = null;
            try {
                const json = target.getAttribute && target.getAttribute('data-user-json');
                if (json) {
                    try {
                        user = JSON.parse(decodeURIComponent(json));
                    } catch (_) {
                        user = JSON.parse(json);
                    }
                }
            } catch (_) {}
            if (!user) {
                const key = target.getAttribute && target.getAttribute('data-user-key');
                if (key && window.userSelectionMap && window.userSelectionMap[key]) {
                    user = window.userSelectionMap[key];
                }
            }
            return user;
        }

        function startDirectChatFromElement(el) {
            const user = extractUserFromElement(el);
            if (!user || !getUserId(user)) {
                showToast('Could not find user', 'error');
                return;
            }
            startDirectChat(user);
        }
        
        function searchUsers() {
        const query = document.getElementById('userSearch')?.value.toLowerCase();
        searchAndRenderUsers(query, 'userList', 'direct');
        }
        
        function searchGroupUsers() {
        const query = document.getElementById('groupUserSearch')?.value.toLowerCase();
        searchAndRenderUsers(query, 'groupUserList', 'group');
        }
        
        async function filterAdminUserDirectory() {
            const query = document.getElementById('adminUserSearch')?.value.toLowerCase().trim() || '';
            if (!window.lastUserSnapshot) return;
            await renderAdminUserListFromSnapshot(window.lastUserSnapshot, query);
        }
        
        async function searchAndRenderUsers(query, elementId, type) {
        try {
        const snapshot = await db.collection('users').get();
        let users = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
        .filter(u => u.id !== currentUser.uid);
        if (query) {
        users = users.filter(u =>
        (u.codeName && u.codeName.toLowerCase().includes(query)) ||
        (u.realName && u.realName.toLowerCase().includes(query)) ||
        (u.email && u.email.toLowerCase().includes(query))
        );
        }
        renderUserList(users, elementId, type);
        } catch (error) {
        console.error('Error searching users:', error);
        }
        }
        
        async function startDirectChat(user) {
        try {
        closeNewChatModal();
        showToast('Creating chat...', 'info');
        
        // Use a map to create participants, ensuring current user is included and no duplicates
        const participantMap = new Map();
        
        // Add current user first
        const myName = currentUser.codeName || currentUser.realName || 'Admin';
        participantMap.set(currentUser.uid, {
            name: myName,
            avatar: myName.charAt(0).toUpperCase()
        });
        
        // Add the other user
        const userName = user.codeName || user.realName || user.email || 'Unknown';
        participantMap.set(user.id, {
            name: userName,
            avatar: userName.charAt(0).toUpperCase()
        });
        
        // Extract and sort participants
        const participants = Array.from(participantMap.keys()).sort();
        
        // Create pNames and pAvatars in the sorted order
        const pNames = [];
        const pAvatars = [];
        participants.forEach(pid => {
            const p = participantMap.get(pid);
            pNames.push(p.name);
            pAvatars.push(p.avatar);
        });
        
        const existingChat = await db.collection('chats')
        .where('type', '==', 'direct')
        .where('participants', '==', participants)
        .get();
        let chatId;
        if (!existingChat.empty) {
        chatId = existingChat.docs[0].id;
        } else {
        const chatData = {
        type: 'direct',
        participants: participants,
        participantNames: pNames,
        participantAvatars: pAvatars,
        createdBy: currentUser.uid,
        createdAt: firebase.firestore.FieldValue.serverTimestamp(),
        lastMessage: '',
        lastMessageTime: null,
        unreadCount: 0
        };
        const chatRef = await db.collection('chats').add(chatData);
        chatId = chatRef.id;
        try {
            const snap = await chatRef.get();
            await syncToSupabase('chats', { id: chatId, ...(snap.exists ? snap.data() : chatData) }, 'id');
        } catch (syncErr) { console.warn('[CHATS] create-direct sync failed:', syncErr); }
        }
        openChat(chatId, 'direct', userName, userName.charAt(0).toUpperCase());
        showToast('Chat opened', 'success');
        } catch (error) {
        console.error('Error starting chat:', error);
        showToast('Failed to create chat: ' + error.message, 'error');
        }
        }
        
        function toggleGroupUserFromElement(el) {
            const user = extractUserFromElement(el);
            if (user) toggleGroupUser(user);
        }

        function getUserId(u) {
            if (!u) return null;
            const id = u.id || u.uid || u.userId || u.user_id;
            return id ? String(id).trim() : null;
        }

        function toggleGroupUser(user) {
            if (!user) return;
            const uid = getUserId(user);
            if (!uid) return;
            
            const index = selectedGroupUsers.findIndex(u => getUserId(u) === uid);
            if (index > -1) {
                selectedGroupUsers.splice(index, 1);
            } else {
                selectedGroupUsers.push({
                    id: uid,
                    uid: uid,
                    codeName: user.codeName,
                    realName: user.realName,
                    email: user.email
                });
            }
            updateSelectedUsersDisplay();
            
            const query = document.getElementById('groupUserSearch')?.value.toLowerCase().trim() || '';
            searchAndRenderUsers(query, 'groupUserList', 'group').catch(() => {});
        }
        
        function updateSelectedUsersDisplay() {
            const container = document.getElementById('selectedUsers');
            if (!container) return;
            if (selectedGroupUsers.length === 0) {
                container.innerHTML = '';
                return;
            }
            if (!window.userSelectionMap) window.userSelectionMap = {};
            
            container.innerHTML = selectedGroupUsers.map((user, index) => {
                const uid = getUserId(user);
                const displayName = user.codeName || user.realName || user.email || 'Unknown';
                const firstLetter = displayName.charAt(0).toUpperCase();
                const mapKey = `selectedUsers_${index}_${uid}`;
                window.userSelectionMap[mapKey] = user;
                
                return `
                <span class="badge badge-open flex items-center gap-1" style="cursor: pointer;" onclick="toggleGroupUser(window.userSelectionMap['${mapKey}'])">
                    ${firstLetter} ${sanitizeHTML(displayName)} ✕
                </span>
                `;
            }).join('');
        }
        
        async function createGroupChat() {
            const groupNameInput = document.getElementById('groupName');
            const groupName = groupNameInput?.value.trim();
            
            if (!groupName) {
                showToast('Please enter a group name', 'error');
                return;
            }

            // 1. Get selected members (ensuring we extract exact UIDs)
            // Fixes property mismatch (checking .uid || .id || user string)
            const memberUids = (window.selectedGroupUsers || selectedGroupUsers || []).map(user => 
                typeof user === 'object' ? (user.uid || user.id || user.userId) : user
            );

            // 2. Filter out current user to check for OTHER valid members
            const otherMembers = memberUids.filter(uid => uid && String(uid).trim() !== currentUser.uid);

            if (otherMembers.length === 0) {
                showToast('Group must include at least 1 other valid member.', 'error');
                return;
            }

            // 3. Build full participants array (Current User + Other Members)
            const fullParticipants = Array.from(new Set([currentUser.uid, ...otherMembers.map(u => String(u).trim())]));

            try {
                const myName = currentUser.codeName || currentUser.realName || 'Admin';
                
                // Map names and avatars for UI rendering
                const participantMap = new Map();
                participantMap.set(currentUser.uid, {
                    name: myName,
                    avatar: myName.charAt(0).toUpperCase()
                });
                
                selectedGroupUsers.forEach(user => {
                    const uid = typeof user === 'object' ? (user.uid || user.id || user.userId) : user;
                    if (uid && !participantMap.has(uid)) {
                        const userName = user.codeName || user.realName || user.email || 'Unknown';
                        participantMap.set(uid, {
                            name: userName,
                            avatar: userName.charAt(0).toUpperCase()
                        });
                    }
                });

                const allNames = fullParticipants.map(uid => participantMap.get(uid)?.name || 'Member');
                const allAvatars = fullParticipants.map(uid => participantMap.get(uid)?.avatar || '👤');

                const chatData = {
                    type: 'group',
                    name: groupName,
                    participants: fullParticipants,
                    participantNames: allNames,
                    participantAvatars: allAvatars,
                    createdBy: currentUser.uid,
                    adminIds: [currentUser.uid],
                    createdAt: firebase.firestore.FieldValue.serverTimestamp(),
                    updatedAt: firebase.firestore.FieldValue.serverTimestamp(),
                    lastMessage: 'Group created',
                    lastMessageTime: firebase.firestore.FieldValue.serverTimestamp(),
                    lastSenderId: currentUser.uid,
                    lastSenderName: myName,
                    unreadCount: 0
                };

                // Write to Firestore /chats collection
                const chatRef = await db.collection('chats').add(chatData);
                const chatId = chatRef.id;

                try {
                    const snap = await chatRef.get();
                    await syncToSupabase('chats', { id: chatId, ...(snap.exists ? snap.data() : chatData) }, 'id');
                } catch (syncErr) { console.warn('[CHATS] create-group sync failed:', syncErr); }

                selectedGroupUsers = [];
                updateSelectedUsersDisplay();
                if (groupNameInput) groupNameInput.value = '';

                closeNewChatModal();
                openChat(chatId, 'group', groupName, '👥');
                showToast('Group chat created successfully!', 'success');
            } catch (error) {
                console.error('Error creating group chat:', error);
                showToast(error.message || 'Failed to create group', 'error');
            }
        }
        
        function filterChats() {
        const query = document.getElementById('chatSearch')?.value.toLowerCase();
        const list = document.getElementById('chatList');
        if (!list) return;
        const items = list.querySelectorAll('.chat-list-item');
        if (!query) {
        items.forEach(item => item.style.display = 'flex');
        return;
        }
        items.forEach(item => {
        const name = item.querySelector('.chat-list-name')?.textContent.toLowerCase();
        const preview = item.querySelector('.chat-list-preview')?.textContent.toLowerCase();
        if (name.includes(query) || preview.includes(query)) {
        item.style.display = 'flex';
        } else {
        item.style.display = 'none';
        }
        });
        }
        
        let activeReplyContext = null;
        const messageCache = {
            direct: new Map(),
            group: new Map(),
            community: new Map()
        };
        
        function getMessageFromCache(scope, messageId) {
            const map = messageCache[scope];
            if (!map) return null;
            return map.get(messageId) || null;
        }
        
        function setReplyContext(scope, messageId) {
            const msg = getMessageFromCache(scope, messageId);
            if (!msg) return;
            activeReplyContext = {
                scope,
                messageId,
                text: msg.text || '',
                senderName: (scope === 'community' ? msg.user : msg.senderName) || 'Unknown'
            };
            renderReplyBanner(scope);
            closeAllMessageMenus();
        }
        
        function clearReplyContext(scope) {
        if (activeReplyContext?.scope === scope) activeReplyContext = null;
        renderReplyBanner(scope);
        }
        
        function renderReplyBanner(scope) {
        if (scope === 'community') {
        const banner = document.getElementById('communityReplyBanner');
        const text = document.getElementById('communityReplyText');
        if (!banner || !text) return;
        if (!activeReplyContext || activeReplyContext.scope !== 'community') {
        banner.classList.add('hidden');
        return;
        }
        text.textContent = `Replying to ${activeReplyContext.senderName}: ${activeReplyContext.text}`.slice(0, 140);
        banner.classList.remove('hidden');
        return;
        }
        const banner = document.getElementById('replyBanner');
        const text = document.getElementById('replyText');
        if (!banner || !text) return;
        if (!activeReplyContext || activeReplyContext.scope !== 'direct') {
        banner.classList.add('hidden');
        return;
        }
        text.textContent = `Replying to ${activeReplyContext.senderName}: ${activeReplyContext.text}`.slice(0, 140);
        banner.classList.remove('hidden');
        }
        
        function replyToMessage(messageId, scope = 'direct') {
        setReplyContext(scope, messageId);
        const inputId = scope === 'community' ? 'chatInput' : 'messageInput';
        const input = document.getElementById(inputId);
        if (input) setTimeout(() => input.focus(), 0);
        }
        
        async function copyMessage(messageId, scope = 'direct') {
        const msg = getMessageFromCache(scope, messageId);
        const text = msg?.text || '';
        if (!text) return;
        try {
        await navigator.clipboard.writeText(text);
        showToast('Message copied!', 'success');
        } catch {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        ta.remove();
        showToast('Message copied!', 'success');
        }
        closeAllMessageMenus();
        }
        
        function forwardMessage(messageId, scope = 'direct') {
        copyMessage(messageId, scope);
        showToast('Copied to clipboard. Paste to forward.', 'info');
        }
        
        function pinMessage(messageId, scope = 'direct') {
        showToast('Message pinned!', 'success');
        closeAllMessageMenus();
        }
        
        function saveMessage(messageId, scope = 'direct') {
        showToast('Saved!', 'success');
        closeAllMessageMenus();
        }
        
        function reportMessage(messageId, scope = 'direct') {
        showToast('Reported. Thank you!', 'success');
        closeAllMessageMenus();
        }
        
        function canEditMessage(scope, messageId) {
        const msg = getMessageFromCache(scope, messageId);
        if (!msg) return false;
        const senderId = scope === 'community' ? msg.uid : msg.senderId;
        return senderId === currentUser.uid || currentUser.role === 'admin';
        }
        
        async function editMessage(messageId, scope = 'direct') {
        if (!canEditMessage(scope, messageId)) return showToast('You cannot edit this message', 'error');
        const msg = getMessageFromCache(scope, messageId);
        if (!msg) return;
        const modalTitle = document.getElementById('modalTitle');
        const modalContent = document.getElementById('modalContent');
        const modal = document.getElementById('actionModal');
        if (!modalTitle || !modalContent || !modal) return;
        modal.classList.remove('sheet');
        modalTitle.textContent = 'Edit Message';
        modalContent.innerHTML = `
        <div class="space-y-3">
        <textarea id="editMessageText" rows="4" class="input-neon p-3 rounded-lg w-full"></textarea>
        <div class="flex gap-2">
        <button onclick="closeModal()" class="btn-bubble flex-1 py-2 rounded-full">Cancel</button>
        <button onclick="saveEditedMessage('${messageId}','${scope}')" class="btn-bubble btn-bubble-primary flex-1 py-2 rounded-full">Save</button>
        </div>
        </div>
        `;
        modal.classList.remove('hidden');
        const editInput = document.getElementById('editMessageText');
        if (editInput) editInput.value = msg.text || '';
        closeAllMessageMenus();
        setTimeout(() => document.getElementById('editMessageText')?.focus(), 0);
        }
        
        async function saveEditedMessage(messageId, scope) {
        const input = document.getElementById('editMessageText');
        const newText = input?.value.trim();
        if (!newText) return showToast('Message cannot be empty', 'error');
        try {
        if (scope === 'community') {
        await db.collection('chat').doc(messageId).update({
        text: newText,
        editedAt: firebase.firestore.FieldValue.serverTimestamp()
        });
        } else {
        await db.collection('chats').doc(currentChatId).collection('messages').doc(messageId).update({
        text: newText,
        editedAt: firebase.firestore.FieldValue.serverTimestamp()
        });
        }
        closeModal();
        showToast('Message updated', 'success');
        } catch (error) {
        showToast('Edit failed: ' + error.message, 'error');
        }
        }
        
        async function deleteMessage(messageId, scope = 'direct') {
        const msg = getMessageFromCache(scope, messageId);
        if (!msg) return;
        const senderId = scope === 'community' ? msg.uid : msg.senderId;
        const canDelete = senderId === currentUser.uid || currentUser.role === 'admin';
        if (!canDelete) return showToast('You cannot delete this message', 'error');
        if (!confirm('Delete this message?')) return;
        try {
        if (scope === 'community') {
        await db.collection('chat').doc(messageId).delete();
        } else {
        await db.collection('chats').doc(currentChatId).collection('messages').doc(messageId).delete();
        }
        showToast('Message deleted', 'success');
        closeAllMessageMenus();
        } catch (error) {
        showToast('Failed to delete: ' + error.message, 'error');
        }
        }
        
        async function openReactPicker(messageId, scope = 'direct') {
        const msg = getMessageFromCache(scope, messageId);
        if (!msg) return;
        const existing = msg.reactions?.[currentUser.uid] || '';
        const modalTitle = document.getElementById('modalTitle');
        const modalContent = document.getElementById('modalContent');
        const modal = document.getElementById('actionModal');
        if (!modalTitle || !modalContent || !modal) return;
        modalTitle.textContent = 'React';
        if (isTouchDevice()) modal.classList.add('sheet'); else modal.classList.remove('sheet');
        const emojis = ['👍','❤️','😂','😮','😢','😡'];
        modalContent.innerHTML = `
        <div class="space-y-3">
        <div class="flex flex-wrap gap-2">
        ${emojis.map(e => `<button class="btn-bubble btn-bubble-small" type="button" onclick="setMessageReaction('${messageId}','${scope}','${e}')">${e}${existing===e ? ' ✓' : ''}</button>`).join('')}
        </div>
        ${existing ? `<button class="btn-bubble w-full py-2 rounded-full" type="button" onclick="setMessageReaction('${messageId}','${scope}','')">Remove reaction</button>` : ''}
        <button class="btn-bubble w-full py-2 rounded-full" type="button" onclick="closeModal()">Close</button>
        </div>
        `;
        modal.classList.remove('hidden');
        closeAllMessageMenus();
        }
        
        async function setMessageReaction(messageId, scope, emoji) {
        try {
        const update = {};
        if (emoji) {
        update[`reactions.${currentUser.uid}`] = emoji;
        } else {
        update[`reactions.${currentUser.uid}`] = firebase.firestore.FieldValue.delete();
        }
        update.reactionsUpdatedAt = firebase.firestore.FieldValue.serverTimestamp();
        if (scope === 'community') {
        await db.collection('chat').doc(messageId).update(update);
        } else {
        await db.collection('chats').doc(currentChatId).collection('messages').doc(messageId).update(update);
        }
        closeModal();
        showToast(emoji ? 'Reaction added' : 'Reaction removed', 'success');
        } catch (error) {
        showToast('Reaction failed: ' + error.message, 'error');
        }
        }
        
        function closeAllMessageMenus() {
        document.querySelectorAll('.message-actions-menu.active').forEach(m => m.classList.remove('active'));
        }
        
        function clamp(n, min, max) {
        return Math.min(Math.max(n, min), max);
        }
        
        function openMessageMenuFromBubble(bubble, x, y) {
        const menu = bubble.querySelector('.message-actions-menu');
        if (!menu) return;
        closeAllMessageMenus();
        menu.classList.add('active');
        const rect = menu.getBoundingClientRect();
        const left = clamp(x, 8, window.innerWidth - rect.width - 8);
        const top = clamp(y, 8, window.innerHeight - rect.height - 8);
        menu.style.left = `${left}px`;
        menu.style.top = `${top}px`;
        }
        
        function openMessageMenuById(messageId, scope = 'direct') {
        const selector = `[data-message-scope="${scope}"][data-message-id="${messageId}"]`;
        const bubble = document.querySelector(selector);
        if (!bubble) return;
        const r = bubble.getBoundingClientRect();
        openMessageMenuFromBubble(bubble, r.right - 8, r.top + 8);
        }
        
        function isTouchDevice() {
        return window.matchMedia && window.matchMedia('(pointer: coarse)').matches;
        }
        
        function openMessageActionSheetFromBubble(bubble) {
        const messageId = bubble.dataset.messageId;
        const scope = bubble.dataset.messageScope;
        if (!messageId || !scope) return;
        const msg = getMessageFromCache(scope, messageId);
        if (!msg) return;
        const isMe = (scope === 'community' ? msg.uid : msg.senderId) === currentUser.uid;
        const canModerate = currentUser.role === 'admin';
        const canEdit = isMe || canModerate;
        const canDelete = isMe || canModerate;
        const modalTitle = document.getElementById('modalTitle');
        const modalContent = document.getElementById('modalContent');
        const modal = document.getElementById('actionModal');
        if (!modalTitle || !modalContent || !modal) return;
        modal.classList.add('sheet');
        modalTitle.textContent = 'Message';
        modalContent.innerHTML = `
        <div class="grid grid-cols-3 gap-3">
        <button class="btn-bubble btn-bubble-small" type="button" onclick="replyToMessage('${messageId}','${scope}')">↩️ Reply</button>
        <button class="btn-bubble btn-bubble-small" type="button" onclick="copyMessage('${messageId}','${scope}')">⧉ Copy</button>
        <button class="btn-bubble btn-bubble-small" type="button" onclick="openReactPicker('${messageId}','${scope}')">😊 React</button>
        ${canEdit ? `<button class="btn-bubble btn-bubble-small" type="button" onclick="editMessage('${messageId}','${scope}')">✏️ Edit</button>` : ''}
        <button class="btn-bubble btn-bubble-small" type="button" onclick="forwardMessage('${messageId}','${scope}')">➡️ Forward</button>
        <button class="btn-bubble btn-bubble-small" type="button" onclick="pinMessage('${messageId}','${scope}')">📌 Pin</button>
        <button class="btn-bubble btn-bubble-small" type="button" onclick="saveMessage('${messageId}','${scope}')">⭐ Save</button>
        ${!isMe ? `<button class="btn-bubble btn-bubble-small" type="button" onclick="reportMessage('${messageId}','${scope}')">🚩 Report</button>` : ''}
        ${canDelete ? `<button class="btn-bubble btn-bubble-small" type="button" onclick="deleteMessage('${messageId}','${scope}')">🗑️ Delete</button>` : ''}
        </div>
        <button class="btn-bubble w-full mt-4 py-2 rounded-full" type="button" onclick="closeModal()">Close</button>
        `;
        modal.classList.remove('hidden');
        closeAllMessageMenus();
        }
        
        document.addEventListener('DOMContentLoaded', () => {
        document.addEventListener('contextmenu', (e) => {
        const bubble = e.target.closest('[data-message-id][data-message-scope]');
        if (!bubble) return;
        if (isTouchDevice()) return;
        e.preventDefault();
        openMessageMenuFromBubble(bubble, e.clientX, e.clientY);
        });
        document.addEventListener('click', (e) => {
        if (!e.target.closest('.message-actions-menu') && !e.target.closest('.message-actions-row')) {
        closeAllMessageMenus();
        }
        });
        document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape' || e.key === 'Esc') {
        const tsAdminPopup = document.getElementById('tsAdminPopup');
        if (tsAdminPopup && tsAdminPopup.style.display === 'flex') {
        closeTuckshopAdmin();
        }
        const tsAdminModal = document.getElementById('tsAdminModal');
        if (tsAdminModal && tsAdminModal.style.display === 'flex') {
        closeTuckshopAdmin();
        }
        const tsCheckoutModal = document.getElementById('tsCheckoutModal');
        if (tsCheckoutModal && tsCheckoutModal.style.display === 'flex') {
        closeTuckshopCheckout();
        }
        const tsImageModal = document.getElementById('tsImageModal');
        if (tsImageModal && tsImageModal.style.display === 'flex') {
        closeTuckshopImageModal();
        }
        }
        });
        document.addEventListener('scroll', () => closeAllMessageMenus(), true);
        let pressTimer = null;
        let pressedBubble = null;
        document.addEventListener('pointerdown', (e) => {
        if (!isTouchDevice()) return;
        const bubble = e.target.closest('[data-message-id][data-message-scope]');
        if (!bubble) return;
        pressedBubble = bubble;
        pressTimer = setTimeout(() => {
        openMessageActionSheetFromBubble(pressedBubble);
        pressTimer = null;
        }, 520);
        });
        ['pointerup','pointercancel','pointermove'].forEach(evt => {
        document.addEventListener(evt, () => {
        if (pressTimer) clearTimeout(pressTimer);
        pressTimer = null;
        pressedBubble = null;
        });
        });
        });
        
        // ============================================
        // FEEDBACK FUNCTIONS
        // ============================================
        let currentFeedbackType = 'Feedback';
        
        function setFeedbackType(type) {
        currentFeedbackType = type;
        ['Feedback','Complaint','Suggestion'].forEach(t => {
        const btn = document.getElementById(`type-${t}`);
        if (btn) btn.classList.toggle('active', t === type);
        });
        }
        
        async function submitStudentFeedback(e) {
        e.preventDefault();
        if (!currentUser || !currentUser.uid) return showToast('You must be logged in', 'error');
        
        const textEl = document.getElementById('feedbackText');
        const categoryEl = document.getElementById('feedbackCategory');
        const customCategoryEl = document.getElementById('customFeedbackCategory');
        const boardingHouseEl = document.getElementById('boardingHouseType');
        const text = textEl?.value.trim();
        const categoryValue = categoryEl?.value;
        let category = categoryValue || 'General';
        
        if (categoryValue === '__custom__') {
        const custom = customCategoryEl?.value.trim();
        if (!custom) return showToast('Please enter a custom category', 'error');
        category = custom;
        } else if (categoryValue === 'Boarding house') {
        category = boardingHouseEl?.value || 'Boarding house';
        }
        
        if (!text) return showToast('Please enter a message', 'error');
        if (isRateLimited('feedback')) return showToast('Please wait before submitting again', 'error');
        try {
        const docRef = await db.collection('feedback').add({
        user: currentUser.codeName || 'Anonymous',
        realName: currentUser.realName || 'Anonymous',
        userName: currentUser.codeName || currentUser.realName || 'Anonymous',
        uid: currentUser.uid,
        type: currentFeedbackType,
        category: sanitizeHTML(category),
        text: sanitizeHTML(text),
        status: 'Open',
        date: firebase.firestore.FieldValue.serverTimestamp(),
        createdAt: firebase.firestore.FieldValue.serverTimestamp(),
        flagged: false
        });
        // Supabase Backup
        syncToSupabase('feedback', { 
            id: docRef.id, 
            uid: currentUser.uid, 
            type: currentFeedbackType, 
            category: sanitizeHTML(category), 
            text: sanitizeHTML(text), 
            status: 'Open', 
            created_at: new Date().toISOString() 
        });
        logSecurityEvent('feedback_submission', { category });
        showToast('Submitted successfully');
        if (textEl) textEl.value = '';
        if (customCategoryEl) customCategoryEl.value = '';
        renderView('dashboard');
        } catch (err) {
        showToast('Submission failed: ' + err.message, 'error');
        }
        }
        
        let currentFeedbackData = [];
        
        function loadAdminFeedback() {
        const listEl = document.getElementById('feedbackList');
        if (!listEl) return;
        if (feedbackListener) feedbackListener();
        listEl.innerHTML = `<div class="glass-card p-4 rounded-xl"><div class="skeleton h-4 w-1/3 mb-2"></div><div class="skeleton h-3 w-full mb-1"></div><div class="skeleton h-3 w-2/3"></div></div>`;
        feedbackListener = db.collection('feedback').orderBy('date', 'desc').limit(100).onSnapshot(snapshot => {
        try {
        currentFeedbackData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
        renderFeedbackList(currentFeedbackData);
        } catch (renderError) {
        console.error("Feedback render error:", renderError);
        listEl.innerHTML = `<p class="text-center text-sm p-6" style="color: var(--danger);">Render error: ${renderError.message}</p>`;
        }
        }, error => {
        console.error("Feedback listener error:", error);
        listEl.innerHTML = `<div class="glass-card p-6 rounded-xl text-center">
        <p style="color: var(--danger);">Connection error: ${error.message}</p>
        <button onclick="loadAdminFeedback()" class="btn-bubble btn-bubble-small mx-auto mt-2">Retry</button>
        </div>`;
        });
        }
        
        function loadAdminResetCodes() {
        const listEl = document.getElementById('resetCodesList');
        if (!listEl) return;
        if (window.resetCodesListener) window.resetCodesListener();
        window.resetCodesListener = db.collection('password_resets').orderBy('requestedAt', 'desc').onSnapshot(snapshot => {
        if (snapshot.empty) {
        listEl.innerHTML = '<tr><td colspan="4" class="p-8 text-center" style="color: var(--text-muted);">No active reset requests</td></tr>';
        return;
        }
        listEl.innerHTML = snapshot.docs.map(doc => {
        const data = doc.data();
        let timestamp = 'Recently';
        if (data.requestedAt) {
        try {
        const date = data.requestedAt.toDate();
        timestamp = date.toLocaleDateString() + ' ' + date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
        } catch(e) {}
        }
        return `<tr class="hover:bg-white/5">
        <td class="p-4 text-sm font-medium">
        ${data.email}
        ${data.status === 'verified' ? ' <span class="text-[10px] bg-green-500/20 text-green-500 px-1.5 py-0.5 rounded font-bold border border-green-500/30">VERIFIED</span>' : ''}
        </td>
        <td class="p-4 text-center">
        <span class="bg-zinc-800 text-white px-3 py-1 rounded font-mono font-bold tracking-wider border border-white/10 text-lg">${data.code}</span>
        </td>
        <td class="p-4">
        <div class="flex flex-col gap-2">
        ${data.alternativeEmail ? `
        <div class="flex items-center gap-2">
        <span class="text-[10px] text-zinc-500 uppercase">Alt Email:</span>
        <span class="text-xs text-white">${data.alternativeEmail}</span>
        </div>
        ` : ''}
        <div class="flex gap-2">
        <input type="text" id="resetLink-${doc.id}" 
        class="input-neon text-xs px-3 py-1.5 rounded-lg flex-1" 
        placeholder="Paste Reset Link here..." 
        value="${data.resetLink || ''}">
        <button onclick="saveResetLink('${doc.id}')" class="btn-bubble btn-bubble-small">Save</button>
        </div>
        </div>
        </td>
        <td class="p-4 text-right">
        <button onclick="deleteResetRequest('${doc.id}')" class="btn-danger btn-bubble-small">Done / Clear</button>
        </td>
        </tr>`;
        }).join('');
        }, error => {
        console.error("Reset codes listener error:", error);
        listEl.innerHTML = `<tr><td colspan="4" class="p-8 text-center text-red-400">Error loading codes: ${error.message}</td></tr>`;
        });
        }
        
        async function saveResetLink(email) {
        const link = document.getElementById(`resetLink-${email}`).value.trim();
        if (!link) return showToast('Please paste a link first', 'error');
        try {
        await db.collection('password_resets').doc(email).update({
        resetLink: link,
        updatedAt: firebase.firestore.FieldValue.serverTimestamp()
        });
        
        // Supabase Backup
        syncToSupabase('password_resets', {
            id: email,
            reset_link: link,
            updated_at: new Date().toISOString()
        });
        showToast('Reset link saved and shared with user!');
        } catch (error) {
        showToast('Failed to save link: ' + error.message, 'error');
        }
        }
        
        async function deleteResetRequest(email) {
        if (!confirm(`Are you sure you want to cancel the reset request for ${email}?`)) return;
        try {
        await db.collection('password_resets').doc(email).delete();
        showToast('Reset request cancelled');
        } catch (error) {
        showToast('Failed to cancel: ' + error.message, 'error');
        }
        }
        
        function loadVerifiedFeedback() {
        const listEl = document.getElementById('verifiedFeedbackList');
        if (!listEl) return;
        listEl.innerHTML = '<div class="p-4 text-center" style="color: var(--text-muted);">Loading approved feedback...</div>';
        db.collection('feedback')
        .where('isVerified', '==', true)
        .limit(50)
        .onSnapshot(snapshot => {
        if (snapshot.empty) {
        listEl.innerHTML = '<div class="p-8 text-center" style="color: var(--text-muted);">No approved feedback yet</div>';
        return;
        }
        // Sort in memory to avoid needing a composite index
        const feedbacks = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
        feedbacks.sort((a, b) => {
        const dateA = a.date?.toDate ? a.date.toDate() : new Date(a.date || 0);
        const dateB = b.date?.toDate ? b.date.toDate() : new Date(b.date || 0);
        return dateB - dateA;
        });
        listEl.innerHTML = feedbacks.map(f => {
        let timestamp = 'Recently';
        if (f.date) {
        try {
        const date = f.date.toDate ? f.date.toDate() : new Date(f.date);
        timestamp = typeof dateFns !== 'undefined' ? dateFns.formatDistanceToNow(date, { addSuffix: true }) : date.toLocaleDateString();
        } catch (e) {
        console.warn("Date formatting error:", e);
        }
        }
        const badgeClass = { 'Open': 'badge-open', 'Urgent': 'badge-urgent', 'Resolved': 'badge-resolved' }[f.status] || 'badge-open';
        const typeEmoji = f.type === 'Feedback' ? '😊' : f.type === 'Complaint' ? '😤' : '💡';
        return `<div class="glass-card p-4 rounded-xl">
        <div class="flex flex-wrap items-start justify-between gap-2 mb-2">
        <div class="flex items-center gap-2"><span class="emoji">${typeEmoji}</span><span class="font-medium text-sm">${sanitizeHTML(f.user || 'Anonymous')}</span><span class="text-xs ml-2" style="color: var(--text-muted);">• ${sanitizeHTML(f.category || 'General')}</span></div>
        <div class="flex items-center gap-2"><span class="badge ${badgeClass}">${f.status || 'Open'}</span><span class="text-xs" style="color: var(--text-muted);">${timestamp}</span></div>
        </div>
        <p class="text-sm mb-3">${sanitizeHTML(f.text || 'No content')}</p>
        </div>`;
        }).join('');
        }, error => {
        console.error("Verified feedback listener error:", error);
        listEl.innerHTML = `<div class="glass-card p-6 rounded-xl text-center">
        <p style="color: var(--danger);">Connection error: ${error.message}</p>
        </div>`;
        });
        }
        
        // ============================================
        // ANNOUNCEMENT FUNCTIONS
        // ============================================
        
        function getAnnounceHTML() {
            return `<div>
                <h1 class="text-2xl font-bold font-mono mb-1">Send Announcement 📢</h1>
                <p class="text-sm mb-6" style="color: var(--text-muted);">Broadcast to everyone</p>
                <div class="glass-card p-6 rounded-xl">
                    <form onsubmit="submitAnnouncement(event)" class="space-y-4">
                        <div>
                            <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Title 📌</label>
                            <input type="text" id="announceTitle" class="input-neon p-3 rounded-lg w-full" placeholder="e.g. Important Update" required>
                        </div>
                        <div>
                            <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Message 💬</label>
                            <textarea id="announceText" rows="4" class="input-neon p-3 rounded-lg w-full" placeholder="Type your announcement here..." required></textarea>
                        </div>
                        <div>
                            <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Priority Level ⚠️</label>
                            <div class="flex gap-3">
                                <label class="flex items-center gap-2 cursor-pointer">
                                    <input type="radio" name="priority" value="normal" checked class="hidden peer">
                                    <div class="px-4 py-2 rounded-full border border-gray-700 peer-checked:bg-blue-600 peer-checked:border-blue-600 transition-all text-xs">Normal</div>
                                </label>
                                <label class="flex items-center gap-2 cursor-pointer">
                                    <input type="radio" name="priority" value="urgent" class="hidden peer">
                                    <div class="px-4 py-2 rounded-full border border-gray-700 peer-checked:bg-red-600 peer-checked:border-red-600 transition-all text-xs">Urgent</div>
                                </label>
                            </div>
                        </div>
                        <button type="submit" id="announceSubmitBtn" class="btn-bubble btn-bubble-primary w-full py-2.5 rounded-full text-sm">📢 Broadcast</button>
                    </form>
                </div>
                
                <div class="mt-8">
                    <h3 class="font-medium mb-4 font-mono text-sm">Recent Announcements</h3>
                    <div id="recentAnnouncementsList" class="space-y-3">
                        <div class="p-4 text-center" style="color: var(--text-muted);">Loading...</div>
                    </div>
                </div>
            </div>`;
        }
        
        async function submitAnnouncement(e) {
            e.preventDefault();
            const title = document.getElementById('announceTitle').value.trim();
            const text = document.getElementById('announceText').value.trim();
            const priority = document.querySelector('input[name="priority"]:checked').value;
            const btn = document.getElementById('announceSubmitBtn');
        
            if (!title || !text) return showToast('Please fill in all fields', 'error');
        
            try {
                btn.disabled = true;
                btn.textContent = 'Sending...';
                
                const docRef = await db.collection('announcements').add({
                    title: sanitizeHTML(title),
                    text: sanitizeHTML(text),
                    priority,
                    author: currentUser.codeName || currentUser.realName,
                    authorRole: currentUser.role,
                    createdAt: firebase.firestore.FieldValue.serverTimestamp(),
                    uid: currentUser.uid
                });
        
                // Supabase Backup
                syncToSupabase('announcements', {
                    id: docRef.id,
                    title: sanitizeHTML(title),
                    text: sanitizeHTML(text),
                    priority,
                    author: currentUser.codeName || currentUser.realName,
                    uid: currentUser.uid,
                    created_at: new Date().toISOString()
                });
        
                showToast('Announcement sent successfully! 📢', 'success');
                document.getElementById('announceTitle').value = '';
                document.getElementById('announceText').value = '';
            } catch (error) {
                showToast('Failed to send: ' + error.message, 'error');
            } finally {
                btn.disabled = false;
                btn.textContent = '📢 Broadcast';
            }
        }
        
        function loadDashboardAnnouncements() {
            const container = document.getElementById('dashboardAnnouncements');
            if (!container) return;
        
            if (announcementListener) announcementListener();
            
            // Only show announcements from the last 24 hours on the dashboard
            const twentyFourHoursAgo = new Date();
            twentyFourHoursAgo.setHours(twentyFourHoursAgo.getHours() - 24);
        
            announcementListener = db.collection('announcements')
                .where('createdAt', '>=', twentyFourHoursAgo)
                .orderBy('createdAt', 'desc')
                .onSnapshot(snapshot => {
                if (snapshot.empty) {
                    container.innerHTML = '';
                    return;
                }
        
                container.innerHTML = snapshot.docs.map(doc => {
                    const data = doc.data();
                    const isUrgent = data.priority === 'urgent';
                    let timestamp = 'Just now';
                    if (data.createdAt) {
                        try {
                            const date = data.createdAt.toDate();
                            timestamp = date.toLocaleDateString() + ' ' + date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
                        } catch(e) {}
                    }
                    
                    return `
                        <div class="glass-card p-4 rounded-xl border-l-4 ${isUrgent ? 'border-red-500' : 'border-blue-500'} animate-fade-in mb-3">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-[10px] font-bold uppercase tracking-wider ${isUrgent ? 'text-red-500' : 'text-blue-500'}">
                                    ${isUrgent ? '⚠️ Urgent Announcement' : '📢 Announcement'}
                                </span>
                                <span class="text-[10px]" style="color: var(--text-muted);">
                                    ${timestamp}
                                </span>
                            </div>
                            <h3 class="font-bold text-sm mb-1">${data.title}</h3>
                            <p class="text-xs leading-relaxed" style="color: var(--text-secondary);">${data.text}</p>
                            <div class="mt-2 text-[10px] italic" style="color: var(--text-muted);">
                                — Posted by ${data.author} (${data.authorRole.toUpperCase()})
                            </div>
                        </div>
                    `;
                }).join('');
            }, error => {
                console.error("Dashboard announcement error:", error);
                // Fallback for missing index or other Firestore errors
                if (error.code === 'failed-precondition') {
                    console.warn("Firestore index required for announcement filtering. Showing recent posts instead.");
                    // Fallback: Show last 3 without time filter if index is not yet built
                    db.collection('announcements').orderBy('createdAt', 'desc').limit(3).get().then(snap => {
                        // ... handle fallback if needed
                    });
                }
                container.innerHTML = `<p class="text-center text-[10px]" style="color: var(--danger);">Failed to load announcements: ${error.message}</p>`;
            });
        }
        
        function loadRecentAnnouncements() {
            const list = document.getElementById('recentAnnouncementsList');
            if (!list) return;
        
            if (announcementListener) announcementListener();
            announcementListener = db.collection('announcements').orderBy('createdAt', 'desc').limit(20).onSnapshot(snapshot => {
                if (snapshot.empty) {
                    list.innerHTML = '<div class="p-8 text-center" style="color: var(--text-muted);">No announcements sent yet</div>';
                    return;
                }
        
                list.innerHTML = snapshot.docs.map(doc => {
                    const data = doc.data();
                    const isUrgent = data.priority === 'urgent';
                    return `
                        <div class="glass-card p-4 rounded-xl text-sm mb-3">
                            <div class="flex justify-between items-start mb-2">
                                <div class="flex flex-col">
                                    <span class="font-bold text-sm ${isUrgent ? 'text-red-400' : 'text-blue-400'}">${data.title}</span>
                                    <span class="text-[9px] uppercase tracking-widest text-zinc-500">${data.priority}</span>
                                </div>
                                <div class="flex gap-2">
                                    <button onclick="editAnnouncement('${doc.id}')" class="text-zinc-400 hover:text-white transition-colors">
                                        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 3a2.85 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"/><path d="m15 5 4 4"/></svg>
                                    </button>
                                    <button onclick="deleteAnnouncement('${doc.id}')" class="text-zinc-400 hover:text-red-500 transition-colors">
                                        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/><line x1="10" y1="11" x2="10" y2="17"/><line x1="14" y1="11" x2="14" y2="17"/></svg>
                                    </button>
                                </div>
                            </div>
                            <p class="text-xs leading-relaxed mb-2" style="color: var(--text-secondary);">${data.text}</p>
                            <div class="text-[9px] text-zinc-600 italic">By ${data.author}</div>
                        </div>
                    `;
                }).join('');
            }, error => {
                console.error("Recent announcement error:", error);
                list.innerHTML = `<p class="text-center text-xs" style="color: var(--danger);">Error: ${error.message}</p>`;
            });
        }
        
        async function deleteAnnouncement(id) {
            if (!confirm('Delete this announcement?')) return;
            try {
                await db.collection('announcements').doc(id).delete();
                // Also remove from Supabase backup if it exists
                if (supabaseClient) {
                    await supabaseClient.from('announcements').delete().eq('id', id);
                }
                showToast('Deleted');
            } catch (e) {
                showToast('Error: ' + e.message, 'error');
            }
        }
        
        async function editAnnouncement(id) {
            try {
                const doc = await db.collection('announcements').doc(id).get();
                if (!doc.exists) return showToast('Announcement not found', 'error');
                const data = doc.data();
                
                openModal('Edit Announcement', `
                    <div class="space-y-4">
                        <div>
                            <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Title</label>
                            <input type="text" id="editAnnounceTitle" value="${data.title}" class="input-neon">
                        </div>
                        <div>
                            <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Content</label>
                            <textarea id="editAnnounceText" class="input-neon h-32 resize-none">${data.text}</textarea>
                        </div>
                        <div>
                            <label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Priority</label>
                            <div class="flex gap-4">
                                <label class="flex items-center gap-2 text-xs">
                                    <input type="radio" name="editPriority" value="normal" ${data.priority === 'normal' ? 'checked' : ''}> Normal
                                </label>
                                <label class="flex items-center gap-2 text-xs text-red-400">
                                    <input type="radio" name="editPriority" value="urgent" ${data.priority === 'urgent' ? 'checked' : ''}> Urgent
                                </label>
                            </div>
                        </div>
                        <button onclick="updateAnnouncement('${id}')" id="updateAnnounceBtn" class="btn-neon w-full py-3 rounded font-medium">Update Announcement</button>
                    </div>
                `);
            } catch (e) {
                showToast('Error: ' + e.message, 'error');
            }
        }
        
        async function updateAnnouncement(id) {
            const title = document.getElementById('editAnnounceTitle').value.trim();
            const text = document.getElementById('editAnnounceText').value.trim();
            const priority = document.querySelector('input[name="editPriority"]:checked').value;
            const btn = document.getElementById('updateAnnounceBtn');
        
            if (!title || !text) return showToast('Please fill in all fields', 'error');
        
            try {
                btn.disabled = true;
                btn.textContent = 'Updating...';
                
                await db.collection('announcements').doc(id).update({
                    title: sanitizeHTML(title),
                    text: sanitizeHTML(text),
                    priority,
                    updatedAt: firebase.firestore.FieldValue.serverTimestamp()
                });
        
                // Update Supabase Backup
                syncToSupabase('announcements', {
                    id: id,
                    title: sanitizeHTML(title),
                    text: sanitizeHTML(text),
                    priority,
                    updated_at: new Date().toISOString()
                });
        
                showToast('Announcement updated! ✅', 'success');
                closeModal();
            } catch (error) {
                showToast('Failed to update: ' + error.message, 'error');
            } finally {
                btn.disabled = false;
                btn.textContent = 'Update Announcement';
            }
        }
        
        function renderFeedbackList(feedbacks) {
        const listEl = document.getElementById('feedbackList');
        if (!listEl) return;
        const searchTerm = document.getElementById('feedbackSearch')?.value.toLowerCase() || '';
        const statusFilter = document.getElementById('statusFilter')?.value || 'all';
        const filtered = feedbacks.filter(f => {
        const matchesSearch = !searchTerm || (f.text?.toLowerCase().includes(searchTerm) || f.user?.toLowerCase().includes(searchTerm));
        const matchesStatus = statusFilter === 'all' || f.status === statusFilter;
        return matchesSearch && matchesStatus;
        });
        if (filtered.length === 0) {
        listEl.innerHTML = `<div class="glass-card p-6 rounded-xl text-center"><p style="color: var(--text-muted);">No feedback found</p></div>`;
        return;
        }
        listEl.innerHTML = filtered.map(f => {
        let timestamp = 'Recently';
        if (f.date) {
        try {
        const date = f.date.toDate ? f.date.toDate() : new Date(f.date);
        timestamp = typeof dateFns !== 'undefined' ? dateFns.formatDistanceToNow(date, { addSuffix: true }) : date.toLocaleDateString();
        } catch (e) {
        console.warn("Date formatting error:", e);
        }
        }
        const badgeClass = { 'Open': 'badge-open', 'Urgent': 'badge-urgent', 'Resolved': 'badge-resolved' }[f.status] || 'badge-open';
        const typeEmoji = f.type === 'Feedback' ? '😊' : f.type === 'Complaint' ? '😤' : '💡';
        return `<div class="glass-card p-4 rounded-xl">
        <div class="flex flex-wrap items-start justify-between gap-2 mb-2">
        <div class="flex items-center gap-2"><span class="emoji">${typeEmoji}</span><span class="font-medium text-sm">${sanitizeHTML(f.user || 'Anonymous')}</span><span class="text-xs ml-2" style="color: var(--text-muted);">• ${sanitizeHTML(f.category || 'General')}</span></div>
        <div class="flex items-center gap-2"><span class="badge ${badgeClass}">${f.status || 'Open'}</span><span class="text-xs" style="color: var(--text-muted);">${timestamp}</span></div>
        </div>
        <p class="text-sm mb-3">${sanitizeHTML(f.text || 'No content')}</p>
        <div class="flex flex-wrap gap-2">
        <button onclick="updateFeedbackStatus('${f.id}', 'Urgent')" class="btn-bubble btn-bubble-small">⚠️ Urgent</button>
        <button onclick="updateFeedbackStatus('${f.id}', 'Resolved')" class="btn-bubble btn-bubble-small">✓ Resolve</button>
        <button onclick="toggleFeedbackVerification('${f.id}', ${f.isVerified || false})" class="btn-bubble btn-bubble-small ${f.isVerified ? 'opacity-50' : ''}">
        ${f.isVerified ? '✅ Verified' : '🛡️ Verify'}
        </button>
        <button onclick="confirmDeleteFeedback('${f.id}')" class="btn-danger">🗑️ Delete</button>
        </div></div>`;
        }).join('');
        }
        
        function filterFeedback() { renderFeedbackList(currentFeedbackData); }
        
        async function updateFeedbackStatus(id, newStatus) {
        try {
        await db.collection('feedback').doc(id).update({ status: newStatus });
        showToast(`Marked as ${newStatus}`);
        } catch (error) {
        showToast('Update failed: ' + error.message, 'error');
        }
        }
        
        async function toggleFeedbackVerification(id, currentStatus) {
        try {
        await db.collection('feedback').doc(id).update({ isVerified: !currentStatus });
        showToast(currentStatus ? 'Verification removed' : 'Feedback verified! ✅');
        } catch (error) {
        showToast('Action failed: ' + error.message, 'error');
        }
        }
        
        function confirmDeleteFeedback(id) {
        document.getElementById('modalTitle').textContent = 'Delete Feedback?';
        document.getElementById('modalContent').innerHTML = `<p class="text-sm mb-4">This cannot be undone.</p>
        <div class="flex gap-2"><button onclick="closeModal()" class="btn-bubble flex-1 py-2 rounded-full">Cancel</button>
        <button onclick="deleteFeedback('${id}')" class="btn-danger flex-1 py-2 rounded-full">🗑️ Delete</button></div>`;
        document.getElementById('actionModal').classList.remove('hidden');
        }
        
        async function deleteFeedback(id) {
        try {
        await db.collection('feedback').doc(id).delete();
        showToast('Deleted');
        closeModal();
        } catch (error) {
        showToast('Delete failed: ' + error.message, 'error');
        }
        }
        
        function initAdminChart() {
        const ctx = document.getElementById('feedbackChart');
        if (!ctx) return;
        if (chartInstance) chartInstance.destroy();
        db.collection('feedback').get().then(async snapshot => {
        const feedbacks = snapshot.docs.map(doc => doc.data());
        const byType = { Feedback: 0, Complaint: 0, Suggestion: 0 };
        feedbacks.forEach(f => { byType[f.type] = (byType[f.type] || 0) + 1; });
        chartInstance = new Chart(ctx, {
        type: 'bar',
        data: {
        labels: Object.keys(byType),
        datasets: [{ label: 'Feedback by Type', data: Object.values(byType),
        backgroundColor: ['rgba(255,255,255,0.8)','rgba(248,113,113,0.6)','rgba(96,165,250,0.6)'],
        borderColor: ['rgba(255,255,255,1)','rgba(248,113,113,1)','rgba(96,165,250,1)'],
        borderWidth: 1, borderRadius: 4 }]
        },
        options: {
        responsive: true, plugins: { legend: { display: false } },
        scales: {
        y: { ticks: { color: '#666' }, grid: { color: 'rgba(255,255,255,0.05)' } },
        x: { ticks: { color: '#666' }, grid: { display: false } }
        }
        }
        });
        const open = feedbacks.filter(f => f.status === 'Open').length;
        const urgent = feedbacks.filter(f => f.status === 'Urgent').length;
        const resolved = feedbacks.filter(f => f.status === 'Resolved').length;
        const userSnapshot = await db.collection('users').get();
        document.getElementById('openFeedback').textContent = open;
        document.getElementById('urgentFeedback').textContent = urgent;
        document.getElementById('resolvedFeedback').textContent = resolved;
        document.getElementById('totalUsers').textContent = userSnapshot.size;
        }).catch(error => {
        document.getElementById('feedbackChart').parentNode.innerHTML = '<p style="color: var(--danger);">Error loading chart</p>';
        });
        }
        
        async function loadUserDirectory() {
        const isAdminOrVeto = currentUser.role === 'admin' || currentUser.role === 'veto-admin';
        const tbody = document.getElementById('userTableBody');
        if (!tbody) return;
        tbody.innerHTML = `<tr><td colspan="${isAdminOrVeto ? 8 : 7}" class="p-4 text-center"><div class="skeleton h-4 w-1/2 mx-auto"></div></td></tr>`;
        // Use a real-time listener for the user directory
        if (window.userDirectoryListener) window.userDirectoryListener();
        window.userDirectoryListener = db.collection('users').onSnapshot(async snapshot => {
        window.lastUserSnapshot = snapshot;
        const query = document.getElementById('adminUserSearch')?.value.toLowerCase().trim() || '';
        await renderAdminUserListFromSnapshot(snapshot, query);
        }, error => {
        console.error("User directory load error:", error);
        tbody.innerHTML = `<tr><td colspan="${isAdminOrVeto ? 8 : 7}" class="p-4 text-center"><p style="color: var(--danger);">Connection error: ${error.message}</p>
        <button onclick="loadUserDirectory()" class="btn-bubble btn-bubble-small mx-auto mt-2">Retry</button></td></tr>`;
        });
        }
        
        async function renderAdminUserListFromSnapshot(snapshot, query = '') {
        const isAdminOrVeto = currentUser.role === 'admin' || currentUser.role === 'veto-admin';
        const tbody = document.getElementById('userTableBody');
        if (!tbody) return;
        try {
        let users = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
        if (query) {
            const search = query.toLowerCase();
            users = users.filter(u =>
                (u.codeName && u.codeName.toLowerCase().includes(search)) ||
                (u.realName && u.realName.toLowerCase().includes(search)) ||
                (u.email && u.email.toLowerCase().includes(search)) ||
                (u.role && u.role.toLowerCase().includes(search))
            );
        }
        // Fetch special codes for all users (admin and veto can see)
        let specialCodesMap = new Map();
        if (isAdminOrVeto) {
            const codesSnapshot = await db.collection('special_codes').get();
            codesSnapshot.forEach(doc => {
                specialCodesMap.set(doc.id, doc.data().code);
            });
        }
        const userCountText = `${users.length} user${users.length === 1 ? '' : 's'} found`;
        const userCountEl = document.getElementById('adminUserCount');
        if (userCountEl) userCountEl.textContent = userCountText;
        if (users.length === 0) {
        tbody.innerHTML = `<tr><td colspan="${isAdminOrVeto ? 8 : 7}" class="p-4 text-center" style="color: var(--text-muted);">No users found</td></tr>`;
        return;
        }
        
        // Define role hierarchy and properties for coloring
        const roleConfig = {
            'student': { label: 'STUDENT', color: 'badge-open', level: 1, nextRole: 'accounts', prevRole: null },
            'accounts': { label: 'ACCOUNTS', color: 'badge-resolved', level: 2, nextRole: 'pre-admin', prevRole: 'student' },
            'pre-admin': { label: 'PRE-ADMIN', color: 'badge-urgent', level: 3, nextRole: 'admin', prevRole: 'accounts' },
            'admin': { label: 'ADMIN', color: 'badge-urgent', level: 4, nextRole: null, prevRole: 'pre-admin' },
            'veto-admin': { label: 'VETO ADMIN', color: 'badge-urgent', level: 5, nextRole: null, prevRole: 'admin' },
            'parent': { label: 'PARENT', color: 'badge-open', level: 0, nextRole: null, prevRole: null }
        };
        
        tbody.innerHTML = users.map(u => {
        let joined = 'Recently';
        if (u.createdAt) {
        try {
        const date = u.createdAt.toDate ? u.createdAt.toDate() : new Date(u.createdAt);
        joined = typeof dateFns !== 'undefined' ? dateFns.format(date, 'MMM d, yyyy') : date.toLocaleDateString();
        } catch (e) {
        console.warn("User date formatting error:", e);
        }
        }
        // Dynamic presence status - also account for suspended status
        const now = Date.now();
        let isOnline = u.online === true;
        if (u.lastSeen) {
        try {
        const lastSeenDate = u.lastSeen.toDate ? u.lastSeen.toDate() : new Date(u.lastSeen);
        if ((now - lastSeenDate.getTime()) > 10000) {
        isOnline = false;
        }
        } catch (e) {
        console.warn("Last seen date parsing error:", e);
        }
        }
        const isSuspended = u.status === 'Suspended' || u.suspended === true;
        let statusText = 'Offline';
        let statusClass = 'badge-urgent';
        if (isSuspended) {
            statusText = '🚫 SUSPENDED';
            statusClass = 'badge-urgent';
        } else if (isOnline) {
            statusText = 'Active';
            statusClass = 'badge-open';
        }
        
        // Get role display info
        const roleInfo = roleConfig[u.role] || { label: u.role ? u.role.toUpperCase() : 'UNKNOWN', color: 'badge-open', level: 0 };
        const roleLevelBadge = roleInfo.level ? `<span class="text-[10px] ml-1 opacity-70">Lv.${roleInfo.level}</span>` : '';
        const isVetoAdminUser = u.email === 'admin@ckaintl.com' || u.role === 'veto-admin';
        const currentIsAdminOrVeto = currentUser.role === 'admin' || currentUser.role === 'veto-admin';
        
        // Get special code if available (only for students)
        const specialCode = specialCodesMap.get(u.id) || '-';
        
        // Build role options (promote/demote) - not applicable for parents or veto admins
        const canChangeRole = !isVetoAdminUser && u.role !== 'parent' && currentIsAdminOrVeto;
        let roleButtons = '';
        if (canChangeRole) {
            // Promote button (if there's a next role up)
            if (roleInfo.nextRole && currentUser.role === 'veto-admin' ? true : true) {
                const promoteRole = roleInfo.nextRole;
                const promoteLabel = promoteRole ? roleConfig[promoteRole].label : '';
                roleButtons += promoteRole ? `<button onclick="updateUserRole('${u.id}', '${promoteRole}')" class="w-full text-left px-4 py-2 text-xs hover:bg-white/10 text-blue-400 border-t border-white/5">⬆️ Promote to ${promoteLabel}</button>` : '';
            }
            // Demote button (if there's a previous role down)
            if (roleInfo.prevRole) {
                const demoteRole = roleInfo.prevRole;
                const demoteLabel = roleConfig[demoteRole].label;
                roleButtons += `<button onclick="updateUserRole('${u.id}', '${demoteRole}')" class="w-full text-left px-4 py-2 text-xs hover:bg-white/10 text-orange-400 border-t border-white/5">⬇️ Demote to ${demoteLabel}</button>`;
            }
        }
        
        return `<tr class="hover:bg-white/5 ${isSuspended ? 'opacity-60' : ''}">
        <td class="p-3 font-medium text-sm">
        ${u.codeName || u.realName || 'User'}
        ${isVetoAdminUser ? ' <span class="text-[10px] bg-yellow-500/20 text-yellow-500 px-1.5 py-0.5 rounded font-bold border border-yellow-500/30">VETO</span>' : ''}
        </td>
        <td class="p-3 text-sm" style="color: var(--text-secondary);">${u.email || '-'}</td>
        <td class="p-3 font-mono text-sm">${u.xp || 0}</td>
        <td class="p-3"><span class="badge ${roleInfo.color}">${roleInfo.label}${roleLevelBadge}</span></td>
        <td class="p-3"><span class="badge ${statusClass}">${statusText}</span></td>
        <td class="p-3 text-sm" style="color: var(--text-muted);">${joined}</td>
        ${isAdminOrVeto ? `<td class="p-3 font-mono text-sm">${u.role === 'student' ? specialCode : '-'}</td>` : ''}
        <td class="p-3 text-right">
        <div class="flex justify-end gap-2">
        <button onclick="viewUserFeedback('${u.codeName}')" class="btn-bubble btn-bubble-small" title="View Feedbacks">📝</button>
        ${!isVetoAdminUser && currentIsAdminOrVeto ? `
        <div class="relative admin-user-menu">
        <button onclick="toggleAdminUserMenu(event)" class="btn-bubble btn-bubble-small">⋮</button>
        <div class="hidden absolute right-0 bottom-full mb-2 glass-card border border-white/10 rounded-lg shadow-xl z-50 overflow-hidden min-w-[200px] admin-user-menu-content" onclick="event.stopPropagation()">
        <button onclick="toggleUserStatus('${u.id}', '${isSuspended ? 'Suspended' : 'Active'}')" class="w-full text-left px-4 py-2 text-xs hover:bg-white/10 ${isSuspended ? 'text-green-400' : 'text-red-400'}">
        ${isSuspended ? '✅ Activate User' : '🚫 Suspend User'}
        </button>
        ${roleButtons}
        <button onclick="deleteUserAccount('${u.id}', '${sanitizeHTML(u.email || '')}', '${sanitizeHTML(u.codeName || u.realName || '')}')" class="w-full text-left px-4 py-2 text-xs hover:bg-red-500/20 text-red-400 border-t border-white/5 font-semibold">
        🗑️ Delete User
        </button>
        </div>
        </div>
        ` : ''}
        </div>
        </td>
        </tr>`;
        }).join('');
        } catch (renderError) {
        console.error("User directory render error:", renderError);
        tbody.innerHTML = `<tr><td colspan="7" class="p-4 text-center" style="color: var(--danger);">Render error: ${renderError.message}</td></tr>`;
        }
        }
        
        async function toggleUserStatus(userId, currentStatus) {
        const isCurrentlySuspended = currentStatus === 'Suspended';
        const newStatus = isCurrentlySuspended ? 'Active' : 'Suspended';
        const newSuspendedBool = !isCurrentlySuspended;
        if (!confirm(`Are you sure you want to ${newSuspendedBool ? 'SUSPEND' : 'ACTIVATE'} this user?`)) return;
        try {
        await db.collection('users').doc(userId).update({ 
            status: newStatus,
            suspended: newSuspendedBool
        });
        showToast(`User ${newSuspendedBool ? 'suspended' : 'activated'} successfully`);
        loadUserDirectory();
        } catch (error) {
        showToast('Update failed: ' + error.message, 'error');
        }
        }
        
        async function updateUserRole(userId, newRole) {
        if (!confirm(`Are you sure you want to change this user's role to ${newRole}?`)) return;
        try {
        await db.collection('users').doc(userId).update({ role: newRole });
        showToast(`Role updated to ${newRole}`);
        loadUserDirectory();
        } catch (error) {
        showToast('Role update failed: ' + error.message, 'error');
        }
        }

        async function deleteUserAccount(userId, userEmail, userName) {
            if (!userId) return showToast('User ID missing.', 'error');
            if (userId === currentUser.uid) return showToast('You cannot delete your own account.', 'error');

            const displayName = userName || userEmail || userId;
            if (!confirm(`⚠️ PERMANENT DELETION\n\nAre you sure you want to permanently delete user "${displayName}"?\n\nThis will remove their profile and data across Firestore and Supabase.`)) {
                return;
            }

            try {
                showToast(`Deleting user ${displayName}...`, 'info');

                // Delete Firestore user document
                await db.collection('users').doc(userId).delete();

                // Delete optional student account / special code documents
                db.collection('student_accounts').doc(userId).delete().catch(() => {});
                db.collection('special_codes').doc(userId).delete().catch(() => {});
                db.collection('laundry_orders').where('userId', '==', userId).get().then(snap => {
                    snap.forEach(doc => doc.ref.delete().catch(() => {}));
                }).catch(() => {});

                // Delete from Supabase if function exists
                try {
                    if (typeof deleteFromSupabase === 'function') {
                        await deleteFromSupabase('users', userId);
                    }
                } catch (_) {}

                showToast(`User ${displayName} deleted successfully!`, 'success');

                // Real-time onSnapshot listener (window.userDirectoryListener) will automatically update the table!
            } catch (err) {
                console.error('Delete user error:', err);
                showToast('Delete failed: ' + err.message, 'error');
            }
        }
        
        function toggleAdminUserMenu(event) {
        event.preventDefault();
        event.stopPropagation();
        event.stopImmediatePropagation();
        const menu = event.currentTarget.nextElementSibling;
        const isOpen = !menu.classList.contains('hidden');
        // Close all other menus first
        document.querySelectorAll('.admin-user-menu-content').forEach(m => m.classList.add('hidden'));
        // Toggle current menu
        if (!isOpen) {
        menu.classList.remove('hidden');
        } else {
        menu.classList.add('hidden');
        }
        }
        
        function viewUserFeedback(codeName) {
        renderView('manage');
        setTimeout(() => {
        const searchInput = document.getElementById('feedbackSearch');
        if (searchInput) {
        searchInput.value = codeName;
        filterFeedback();
        }
        }, 100);
        }
        
        function loadCommunityChat(collectionName = 'student-chat') {
        const chatWindow = document.getElementById('chatWindow');
        if (!chatWindow) return;
        if (chatListener) chatListener();
        chatWindow.innerHTML = '<p class="text-center text-sm" style="color: var(--text-muted);">Loading chat messages...</p>';
        chatListener = db.collection(collectionName).orderBy('time', 'asc').limit(50).onSnapshot(snapshot => {
        try {
        if (snapshot.empty) {
        chatWindow.innerHTML = '<p class="text-center text-sm" style="color: var(--text-muted);">No messages yet. Start the conversation!</p>';
        return;
        }
        messageCache.community.clear();
        chatWindow.innerHTML = snapshot.docs.map(doc => {
        const msg = doc.data();
        messageCache.community.set(doc.id, { id: doc.id, ...msg });
        const isMe = msg.uid === currentUser.uid;
        const roleLower = (currentUser.role || '').toLowerCase();
        const isAdminOrVeto = roleLower === 'admin' || roleLower === 'veto-admin' || roleLower === 'veto'
            || (currentUser.email && (currentUser.email || '').toLowerCase() === 'admin@ckaintl.com')
            || (currentUser.email && (currentUser.email || '').toLowerCase() === 'veto@ckaintl.com');
        const canModerate = isAdminOrVeto;
        const canEdit = isMe || canModerate;
        const canDelete = isMe || canModerate;
        let timestamp = '';
        if (msg.time) {
        try {
        const date = msg.time.toDate ? msg.time.toDate() : new Date(msg.time);
        timestamp = typeof dateFns !== 'undefined' ? dateFns.format(date, 'h:mm a') : date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
        } catch (e) {
        console.warn("Date formatting error:", e);
        }
        }
        const replyBlock = msg.replyTo ? `
        <div class="message-reply-quote">
        <div class="text-xs font-semibold mb-1">${msg.replyTo.senderName || 'Unknown'}</div>
        <div class="text-xs opacity-80">${msg.replyTo.text || ''}</div>
        </div>` : '';
        const reactions = msg.reactions ? Object.values(msg.reactions).filter(Boolean) : [];
        const reactionCounts = reactions.reduce((acc, emoji) => {
        acc[emoji] = (acc[emoji] || 0) + 1;
        return acc;
        }, {});
        const reactionsHtml = Object.keys(reactionCounts).length ? `
        <div class="message-reactions">
        ${Object.entries(reactionCounts).map(([emoji, count]) => `<span class="reaction-chip">${emoji} <span style="opacity:0.8;">${count}</span></span>`).join('')}
        </div>` : '';
        return `<div class="flex gap-2 ${isMe ? 'justify-end' : ''}">
        ${!isMe ? `<div class="w-8 h-8 rounded-full" style="background: var(--accent); display: flex; align-items: center; justify-content: center; color: var(--bg-primary); font-size: 12px; font-weight: bold;">${(msg.user||'?').charAt(0)}</div>` : ''}
        <div class="${isMe ? 'chat-bubble-user' : 'chat-bubble-other'} p-3 relative group" data-message-id="${doc.id}" data-message-scope="community" data-sender-id="${msg.uid || ''}">
        <div class="message-actions-row">
        <button class="message-action-icon-btn" type="button" onclick="replyToMessage('${doc.id}','community')">↩</button>
        <button class="message-action-icon-btn" type="button" onclick="copyMessage('${doc.id}','community')">⧉</button>
        ${canEdit ? `<button class="message-action-icon-btn" type="button" onclick="editMessage('${doc.id}','community')">✏</button>` : ''}
        <button class="message-action-icon-btn" type="button" onclick="openReactPicker('${doc.id}','community')">☺</button>
        <button class="message-action-icon-btn" type="button" onclick="forwardMessage('${doc.id}','community')">➡</button>
        ${canDelete ? `<button class="message-action-icon-btn danger" type="button" onclick="deleteMessage('${doc.id}','community')">🗑</button>` : ''}
        <button class="message-action-icon-btn" type="button" onclick="openMessageMenuById('${doc.id}','community')">⋯</button>
        </div>
        ${!isMe ? `<p class="text-xs font-medium mb-0.5">${msg.user || 'Anonymous'}</p>` : ''}
        ${replyBlock}
        <p class="text-sm">${msg.text || ''}</p>
        <p class="text-xs opacity-60 mt-1 text-right">${timestamp}</p>
        ${reactionsHtml}
        <div class="message-actions-menu" id="menu-community-${doc.id}">
        <div class="message-action-item" onclick="replyToMessage('${doc.id}','community')">↩️ Reply</div>
        <div class="message-action-item" onclick="openReactPicker('${doc.id}','community')">😊 React</div>
        <div class="message-action-item" onclick="copyMessage('${doc.id}','community')">⧉ Copy</div>
        ${canEdit ? `<div class="message-action-item" onclick="editMessage('${doc.id}','community')">✏️ Edit</div>` : ''}
        <div class="message-action-item" onclick="forwardMessage('${doc.id}','community')">➡️ Forward</div>
        <div class="message-action-item" onclick="pinMessage('${doc.id}','community')">📌 Pin</div>
        <div class="message-action-item" onclick="saveMessage('${doc.id}','community')">⭐ Save</div>
        ${!isMe ? `<div class="message-action-item" onclick="reportMessage('${doc.id}','community')">🚩 Report</div>` : ''}
        ${canDelete ? `<div class="message-action-item danger" onclick="deleteMessage('${doc.id}','community')">🗑️ Delete</div>` : ''}
        </div>
        </div>
        ${isMe ? `<div class="w-8 h-8 rounded-full" style="background: var(--accent); display: flex; align-items: center; justify-content: center; color: var(--bg-primary); font-size: 12px; font-weight: bold;">${(msg.user||'?').charAt(0)}</div>` : ''}
        </div>`;
        }).join('');
        chatWindow.scrollTop = chatWindow.scrollHeight;
        } catch (renderError) {
        console.error("Chat render error:", renderError);
        chatWindow.innerHTML = `<p class="text-center text-sm" style="color: var(--danger);">Render error: ${renderError.message}</p>`;
        }
        }, error => {
        console.error("Chat listener error:", error);
        chatWindow.innerHTML = `<p class="text-center text-sm" style="color: var(--danger);">Connection error: ${error.message}</p>
        <button onclick="loadCommunityChat('${collectionName}')" class="btn-bubble btn-bubble-small mx-auto mt-2">Retry</button>`;
        });
        }
        
        async function sendChatMessage(collectionName = 'student-chat') {
        const input = document.getElementById('chatInput');
        const text = input?.value.trim();
        if (!text) return;
        try {
        const payload = {
        user: currentUser.codeName,
        text,
        time: firebase.firestore.FieldValue.serverTimestamp(),
        uid: currentUser.uid
        };
        if (activeReplyContext && activeReplyContext.scope === 'community') {
        payload.replyTo = {
        id: activeReplyContext.messageId,
        text: activeReplyContext.text,
        senderName: activeReplyContext.senderName
        };
        }
        const docRef = await db.collection(collectionName).add(payload);
        // Supabase Backup
        syncToSupabase(collectionName, {
            id: docRef.id,
            user: payload.user,
            text: payload.text,
            uid: payload.uid,
            created_at: new Date().toISOString()
        });
        if (input) input.value = '';
        clearReplyContext('community');
        } catch (err) {
        showToast('Send failed: ' + err.message, 'error');
        }
        }
        
        function toggleMobileNav() { document.getElementById('sidebar').classList.toggle('mobile-nav-open'); }
        
        function openModal(title, content) {
        const modal = document.getElementById('actionModal');
        const titleEl = document.getElementById('modalTitle');
        const contentEl = document.getElementById('modalContent');
        if (!modal || !titleEl || !contentEl) return;
        titleEl.textContent = title;
        contentEl.innerHTML = content;
        modal.classList.remove('hidden');
        }
        
        function closeModal() {
        const modal = document.getElementById('actionModal');
        if (!modal) return;
        modal.classList.add('hidden');
        modal.classList.remove('sheet');
        }
        
        function showToast(msg, type = 'success') {
        const toast = document.getElementById('toast');
        const toastMsg = document.getElementById('toastMsg');
        if (!toast || !toastMsg) return;
        toast.style.borderColor = type === 'error' ? 'var(--danger)' : 'var(--success)';
        toastMsg.textContent = msg;
        toast.classList.remove('-translate-y-20', 'opacity-0');
        toast.classList.add('translate-y-0', 'opacity-100');
        setTimeout(() => {
        toast.classList.remove('translate-y-0', 'opacity-100');
        toast.classList.add('-translate-y-20', 'opacity-0');
        }, 3000);
        }
        
        function logout() {
            isAppLaunched = false;
            cleanupListeners();
        closeModal();
        closeAIModal();
        closeCustomThemePicker();
        closeDownloadModal();
        closeNewChatModal();
        auth.signOut();
        }
        
        function cleanupListeners() {
        if (feedbackListener) feedbackListener();
        if (chatListener) chatListener();
        if (messageListener) messageListener();
        if (announcementListener) announcementListener();
        if (window.resetCodesListener) window.resetCodesListener();
        if (window.chatListListener) window.chatListListener();
        if (window.userDirectoryListener) window.userDirectoryListener();
        if (window.studentAccountsListener) window.studentAccountsListener();
        if (window.balanceDashboardListener) window.balanceDashboardListener();
        if (window.balanceTuckshopListener) window.balanceTuckshopListener();
        if (tuckshopProductsListener) tuckshopProductsListener();
        if (tuckshopOrdersListener) tuckshopOrdersListener();
        if (chartInstance) chartInstance.destroy();
        if (bubbleInterval) clearInterval(bubbleInterval);
        feedbackListener = chatListener = messageListener = window.userDirectoryListener = window.studentAccountsListener = window.balanceDashboardListener = window.balanceTuckshopListener = tuckshopProductsListener = tuckshopOrdersListener = null;
        }
    </script><!-- Call Ringing Audio --><audio id="callSound" loop="" preload="auto">
        <source src="https://assets.mixkit.co/active_storage/sfx/2869/2869-preview.mp3" type="audio/mpeg">
    </audio>
</body>

</html>
