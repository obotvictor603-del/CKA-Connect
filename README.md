<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#0a0a0a">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="description" content="CKA Connect - Student Portal">
<title>CKA Connect</title>
<meta name="google-site-verification" content="Wa7sO94Sc1HMG6OAX83yLdzZ7xJZjWw75JK5vs2-CqY" />
<link rel="manifest" href="data:application/json;base64,eyJuYW1lIjoiQ0tBIENvbm5lY3QiLCJzaG9ydF9uYW1lIjoiQ0tBIiwic3RhcnRfdXJsIjoiLiIsImRpc3BsYXkiOiJzdGFuZGFsb25lIiwiYmFja2dyb3VuZF9jb2xvciI6IiMwYTBhMGEiLCJ0aGVtZV9jb2xvciI6IiMwYTBhMGEiLCJpY29ucyI6W3sic3JjIjoiaHR0cHM6Ly9pLmltZ3VyLmNvbS9OZUowYUlOLnBuZyIsInNpemVzIjoiMTkyeDE5MiIsInR5cGUiOiJpbWFnZS9wbmcifV19">
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-messaging-compat.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://unpkg.com/peerjs@1/dist/peerjs.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/date-fns@2.30.0/umd/index.min.js"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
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
* { font-family: 'Inter', sans-serif; box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
h1, h2, h3, .font-mono { font-family: 'JetBrains Mono', monospace; }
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
0% { background-position: 0% 50%; }
50% { background-position: 100% 50%; }
100% { background-position: 0% 50%; }
}
.bubble {
position: absolute;
border-radius: 50%;
opacity: 0.6;
animation: bubbleFloat 15s infinite;
bottom: -100px;
}
@keyframes bubbleFloat {
0% { transform: translateY(0) rotate(0deg); opacity: 0.6; }
100% { transform: translateY(-120vh) rotate(720deg); opacity: 0; }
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
border-color: rgba(255,255,255,0.5);
}
.gradient-option.active {
border-color: white;
box-shadow: 0 4px 12px rgba(0,0,0,0.3);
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
0%, 100% { transform: translateX(0); }
25% { transform: translateX(-4px); }
75% { transform: translateX(4px); }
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
0% { background-position: 200% 0; }
100% { background-position: -200% 0; }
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
.floating-actions > * {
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
box-shadow: 0 4px 12px rgba(0,0,0,0.3);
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
box-shadow: 0 8px 25px rgba(0,0,0,0.5);
z-index: 10000;
cursor: grabbing;
}
.fab-button:hover {
transform: translateY(-4px) scale(1.05);
box-shadow: 0 8px 20px rgba(0,0,0,0.4);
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
.chat-bubble-other, .chat-bubble-user {
max-width: 90%;
font-size: 14px;
padding: 12px 16px;
}
.btn-bubble, .input-neon, .nav-btn {
min-height: 48px;
}
input, textarea, select {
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
h1 { font-size: 1.5rem !important; }
h2 { font-size: 1.25rem !important; }
.grid { grid-template-columns: 1fr !important; }
}
.theme-toggle-btn.dragging {
opacity: 0.9;
box-shadow: 0 0 0 3px var(--accent), 0 8px 25px rgba(0,0,0,0.5);
}
@keyframes bounceBack {
0% { transform: translateX(0); }
30% { transform: translateX(-30px); }
60% { transform: translateX(15px); }
80% { transform: translateX(-5px); }
100% { transform: translateX(0); }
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
.admin-password-modal, .admin-login-screen {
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
.admin-password-modal.active, .admin-login-screen.active {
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
background: rgba(0, 0, 0, 0.4);
backdrop-filter: blur(8px);
}
#aiModal .glass-card {
width: 100%;
max-width: 900px;
height: 85vh;
border-radius: 24px;
border: 1px solid rgba(255, 255, 255, 0.1);
box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
display: flex;
flex-direction: column;
overflow: hidden;
background: var(--bg-card);
}
@media (max-width: 768px) {
#aiModal .glass-card {
height: 90vh;
border-radius: 16px;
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
.chat-bubble-other, .chat-bubble-user {
max-width: 85%;
padding: 14px 18px;
font-size: 14.5px;
line-height: 1.6;
position: relative;
box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}
.chat-bubble-user {
background: linear-gradient(135deg, var(--accent) 0%, #4f46e5 100%);
color: var(--bg-primary); /* Default to background color which should contrast well with accent */
border-radius: 20px 20px 4px 20px;
align-self: flex-end;
border: none;
}
[data-theme="dark"] .chat-bubble-user {
  color: #ffffff; /* Keep white for dark theme default */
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
0%, 60%, 100% { transform: translateY(0); }
30% { transform: translateY(-4px); }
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
box-shadow: 0 20px 60px rgba(0,0,0,0.5);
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
box-shadow: 0 10px 40px rgba(0,0,0,0.5);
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
filter: drop-shadow(0 0 0px rgba(255,255,255,0));
}
#introTagline {
font-family: 'JetBrains Mono', monospace;
font-size: 12px;
letter-spacing: 8px;
text-transform: uppercase;
color: rgba(255,255,255,0);
transition: none;
white-space: nowrap;
}
#introRing {
position: absolute;
width: 220px;
height: 220px;
border-radius: 50%;
border: 1.5px solid rgba(255,255,255,0);
pointer-events: none;
z-index: 1;
}
#introVideo {
display: none;
width: 100%;
height: 100%;
object-fit: cover;
position: absolute;
top: 0; left: 0;
opacity: 0;
transition: opacity 0.7s ease;
z-index: 3;
}
@keyframes introPulseRing {
0%   { transform: scale(1);   opacity: 0.8; border-color: rgba(255,255,255,0.8); }
100% { transform: scale(3.5); opacity: 0;   border-color: rgba(255,255,255,0); }
}
@keyframes introScanLine {
0%   { transform: translateY(-10px); opacity: 0; }
10%  { opacity: 1; }
90%  { opacity: 1; }
100% { transform: translateY(100vh); opacity: 0; }
}
.intro-scan {
    position: absolute;
    left: 0; right: 0;
    height: 1.5px;
    background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.5) 50%, transparent 100%);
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
    background: linear-gradient(45deg, transparent 30%, rgba(255,255,255,0.1) 50%, transparent 70%);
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
    background: rgba(0,0,0,0.95);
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
    0% { transform: scale(0.8); opacity: 0.5; }
    100% { transform: scale(1.5); opacity: 0; }
}
.calling-animation {
    position: absolute;
    width: 120px;
    height: 120px;
    border-radius: 50%;
    border: 2px solid var(--accent);
    animation: pulse-ring 2s infinite;
}
</style>
</head>
<body>
<!-- INTRO SCREEN -->
<div id="introScreen">
<canvas id="introParticleCanvas"></canvas>
<div class="intro-scan"></div>
<div id="introRing"></div>
<div id="introLogoWrap">
<img id="introLogo" src="https://i.imgur.com/NeJ0aIN.png" alt="CKA">
<div id="introTagline">Culture • Character • Confidence</div>
</div>
<video id="introVideo" src="Intro for the site.mp4" playsinline></video>
</div>
<div id="animatedBg" class="animated-bg"></div>
<canvas id="pixelCanvas"></canvas>
<button class="admin-btn" id="adminBtn" onclick="openAdminPasswordModal()" title="Admin Portal">🔐</button>
<div class="admin-password-modal" id="adminPasswordModal">
<div class="admin-password-window glass-card">
<h3>🔒 Admin Access</h3>
<p>Enter admin password to continue</p>
<input type="password" id="adminPasswordInput" class="admin-password-input" placeholder="Enter password..." onkeydown="if(event.key==='Enter') verifyAdminPassword()">
<div class="admin-password-actions">
<button class="btn-cancel" onclick="closeAdminPasswordModal()">Cancel</button>
<button class="btn-apply" onclick="verifyAdminPassword()">Continue</button>
</div>
<p id="adminPasswordError" style="color: var(--danger); margin-top: 12px; display: none;">Incorrect password!</p>
</div>
</div>
<div class="admin-login-screen" id="adminLoginScreen">
<div class="w-full max-w-md">
<div class="text-center mb-8">
<div class="w-32 h-32 mx-auto mb-4">
<img src="https://i.imgur.com/NeJ0aIN.png" alt="CKA Logo" class="w-full h-full object-contain">
</div>
<h1 class="text-3xl font-bold font-mono mb-2" style="color: #f59e0b;">ADMIN PORTAL</h1>
<p class="text-sm" style="color: var(--text-muted);">Restricted Access 🔒</p>
</div>
<div class="glass-card rounded-xl overflow-hidden">
<div class="flex border-b" style="border-color: var(--border);" id="adminAuthTabs">
<div class="auth-tab active" onclick="switchAdminAuthTab('login')">Admin Log In</div>
<div class="auth-tab" onclick="switchAdminAuthTab('signup')">Create Admin</div>
</div>
<div class="p-6">
<form id="adminAuthForm" class="space-y-4">
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Email</label>
<input type="email" id="adminEmailInput" placeholder="admin@ckaintl.com" class="input-neon" autocomplete="email">
</div>
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Password</label>
<input type="password" id="adminPasswordInput2" placeholder="••••••••" class="input-neon" autocomplete="current-password">
</div>
<div id="adminSignupFields" class="hidden space-y-4">
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Confirm Password</label>
<input type="password" id="adminConfirmInput" placeholder="••••••••" class="input-neon">
</div>
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Full Name</label>
<input type="text" id="adminNameInput" placeholder="Administrator" class="input-neon">
</div>
</div>
<button type="submit" id="adminAuthSubmitBtn" class="btn-neon w-full py-3 rounded font-medium" style="background: #f59e0b; color: #000;">Log In</button>
</form>
<div id="adminLoginError" class="mt-4 text-sm" style="color: var(--danger); display: none;"></div>
<div class="mt-4">
<button onclick="closeAdminLogin()" class="w-full text-sm" style="color: var(--text-muted);">← Back to Student Portal</button>
</div>
</div>
</div>
</div>
</div>
<div id="installPrompt">
<span>📱 Install CKA Connect</span>
<button class="btn-bubble btn-bubble-small" onclick="installApp()">Install</button>
<button class="btn-bubble btn-bubble-small" onclick="dismissInstall()">✕</button>
</div>
<div class="download-modal" id="downloadModal">
<div class="download-window glass-card">
<div class="flex items-center justify-between mb-4">
<h3 class="font-bold font-mono text-xl">Download CKA Connect 📥</h3>
<button onclick="closeDownloadModal()" class="text-2xl" style="color: var(--text-secondary);">✕</button>
</div>
<p class="text-sm mb-6" style="color: var(--text-muted);">Get the best experience on your device</p>
<div class="download-options">
<button class="download-option-btn primary" onclick="installApp()">
<span class="download-option-icon">💻</span>
<div>
<div class="font-bold">Install App (PWA)</div>
<div class="text-xs opacity-80">Fastest and recommended</div>
</div>
</button>
<a href="#" class="download-option-btn" id="iosDownload">
<span class="download-option-icon">🍎</span>
<div>
<div class="font-bold">iOS Version</div>
<div class="text-xs opacity-80">App Store coming soon</div>
</div>
</a>
<a href="#" class="download-option-btn" id="androidDownload">
<span class="download-option-icon">🤖</span>
<div>
<div class="font-bold">Android Version</div>
<div class="text-xs opacity-80">Play Store coming soon</div>
</div>
</a>
</div>
<div class="download-hint">
💡 **Pro Tip:** To install on iOS, tap the share icon (square with arrow) and select "Add to Home Screen".
</div>
</div>
</div>
<!-- New Chat Modal -->
<div id="newChatModal" class="hidden fixed inset-0 z-[11000] flex items-center justify-center p-4">
<div class="glass-card w-full max-w-md rounded-xl overflow-hidden animate-scale-in flex flex-col" style="max-height: 85vh;">
<div class="p-4 border-b flex items-center justify-between" style="border-color: var(--border);">
<h3 class="font-medium font-mono text-sm">New Conversation</h3>
<button onclick="closeNewChatModal()" style="color: var(--text-secondary); font-size: 24px;">✕</button>
</div>
<div class="flex border-b" style="border-color: var(--border);">
<button onclick="setNewChatType('direct')" id="directChatTab" class="flex-1 py-3 text-sm font-medium active">Direct Message</button>
<button onclick="setNewChatType('group')" id="groupChatTab" class="flex-1 py-3 text-sm font-medium">Group Chat</button>
</div>
<div id="directChatSection" class="p-4 flex flex-col flex-1 overflow-hidden">
<input type="text" id="userSearch" class="input-neon w-full mb-4" placeholder="Search students..." onkeyup="searchUsers()">
<div id="userList" class="flex-1 overflow-y-auto space-y-2">
<div class="p-4 text-center" style="color: var(--text-muted);">Loading students...</div>
</div>
</div>
<div id="groupChatSection" class="hidden p-4 flex flex-col flex-1 overflow-hidden">
<div class="space-y-4 flex flex-col flex-1 overflow-hidden">
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Group Name</label>
<input type="text" id="groupName" class="input-neon w-full" placeholder="e.g. Science Project Group">
</div>
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Select Members</label>
<div id="selectedUsers" class="flex flex-wrap gap-2 mb-3"></div>
<input type="text" id="groupUserSearch" class="input-neon w-full" placeholder="Search members..." onkeyup="searchGroupUsers()">
</div>
<div id="groupUserList" class="flex-1 overflow-y-auto space-y-2">
<div class="p-4 text-center" style="color: var(--text-muted);">Loading students...</div>
</div>
<button onclick="createGroupChat()" class="btn-bubble btn-bubble-primary w-full py-3 rounded-full">Create Group</button>
</div>
</div>
</div>
</div>
<div class="floating-actions" id="floatingActions">
<button class="fab-button" onclick="openAIModal()" title="AI Assistant" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);">🤖</button>
</div>
<div class="theme-switcher-container" id="themeContainer">
<button class="theme-toggle-btn" id="themeToggleBtn" title="Change Theme">
<svg class="sun-icon" style="width: 24px; height: 24px;" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
<circle cx="12" cy="12" r="5"></circle>
<line x1="12" y1="1" x2="12" y2="3"></line>
<line x1="12" y1="21" x2="12" y2="23"></line>
<line x1="4.22" y1="4.22" x2="5.64" y2="5.64"></line>
<line x1="18.36" y1="18.36" x2="19.78" y2="19.78"></line>
<line x1="1" y1="12" x2="3" y2="12"></line>
<line x1="21" y1="12" x2="23" y2="12"></line>
<line x1="4.22" y1="19.78" x2="5.64" y2="18.36"></line>
<line x1="18.36" y1="5.64" x2="19.78" y2="4.22"></line>
</svg>
</button>
<div class="theme-dropdown">
<div class="theme-option" onclick="setTheme('light')" data-theme="light">
<div class="theme-icon">☀️</div>
<div class="theme-preview light"></div>
<span>Light</span>
</div>
<div class="theme-option" onclick="setTheme('dark')" data-theme="dark">
<div class="theme-icon">🌙</div>
<div class="theme-preview dark"></div>
<span>Dark</span>
</div>
<div class="theme-option" onclick="openCustomThemePicker()" data-theme="custom">
<div class="theme-icon">🎨</div>
<div class="theme-preview custom"></div>
<span>Custom</span>
</div>
</div>
</div>
<div id="loginScreen" class="min-h-screen flex items-center justify-center p-4">
<div class="w-full max-w-md">
<div class="text-center mb-8">
<div class="w-32 h-32 mx-auto mb-4">
<img src="https://i.imgur.com/NeJ0aIN.png" alt="CKA Logo" class="w-full h-full object-contain">
</div>
<h1 class="text-3xl font-bold font-mono mb-2">CKA CONNECT</h1>
<p class="text-sm" style="color: var(--text-muted);">Student Portal</p>
</div>
<div class="glass-card rounded-xl overflow-hidden">
<div class="flex border-b" style="border-color: var(--border);" id="authTabs">
<div class="auth-tab active" onclick="switchAuthTab('login')">Log In</div>
<div class="auth-tab" onclick="switchAuthTab('signup')">Create Account</div>
</div>
<div class="p-6">
<form id="authForm" class="space-y-4">
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Email</label>
<input type="email" id="emailInput" placeholder="user@ckaintl.com" class="input-neon" autocomplete="email">
</div>
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Password</label>
<input type="password" id="passwordInput" placeholder="••••••••" class="input-neon" autocomplete="current-password">
</div>
<div id="signupFields" class="hidden space-y-4">
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Confirm Password</label>
<input type="password" id="confirmInput" placeholder="••••••••" class="input-neon">
</div>
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Display Name</label>
<input type="text" id="realNameInput" placeholder="Your name" class="input-neon">
</div>
<div>
<label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Codename</label>
<input type="text" id="codeNameInput" placeholder="Username" class="input-neon">
</div>
</div>
<button type="submit" id="authSubmitBtn" class="btn-neon w-full py-3 rounded font-medium">Log In</button>
</form>
<div id="loginError" class="mt-4 text-sm" style="color: var(--danger); display: none;"></div>
</div>
</div>
</div>
</div>
<div id="mainApp" class="hidden min-h-screen">
<button id="mobileNavToggle" class="lg:hidden fixed top-4 left-4 z-50 p-3 rounded-full glass-card" onclick="toggleMobileNav()">
<span class="emoji">☰</span>
</button>
<aside id="sidebar" class="mobile-nav lg:flex flex-col w-64 fixed left-0 top-0 h-full z-40 border-r glass-card transform -translate-x-full lg:translate-x-0" style="background: var(--bg-secondary);">
<nav class="flex-1 p-2 space-y-1 overflow-y-auto" id="sidebarNav"></nav>
<div class="user-info-bottom">
<div class="w-10 h-10 rounded-full" style="background: var(--accent); display: flex; align-items: center; justify-content: center; color: var(--bg-primary); font-weight: bold;" id="sidebarAvatarBottom">?</div>
<div>
<h3 class="font-medium text-sm" id="sidebarNameBottom">Loading...</h3>
<p class="text-xs" style="color: var(--text-muted);" id="sidebarRoleBottom">Student</p>
</div>
</div>
<div class="p-4 space-y-1" style="border-top: 1px solid var(--border);">
<button onclick="openDownloadModal()" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-left text-sm" style="color: var(--text-secondary);">
<span class="emoji">📥</span><span>Download App</span>
</button>
<button onclick="logout()" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-left text-sm" style="color: var(--text-secondary);">
<span class="emoji">🚪</span><span>Log Out</span>
</button>
</div>
</aside>
<header class="lg:hidden sticky top-0 z-30 p-4 border-b glass-card flex items-center justify-between" style="background: var(--bg-secondary);">
<h1 class="font-mono font-bold text-sm">CKA</h1>
</header>
<header class="hidden lg:flex sticky top-0 z-30 p-4 border-b glass-card items-center justify-end gap-4" style="background: var(--bg-secondary); margin-left: 256px;"></header>
<main class="lg:ml-64 p-4 lg:p-8 pb-24">
<div id="contentContainer"></div>
</main>
</div>
<div id="actionModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4" style="background: rgba(0,0,0,0.8);">
<div class="glass-card w-full max-w-md rounded-xl overflow-hidden animate-scale-in">
<div class="p-4 border-b flex items-center justify-between" style="border-color: var(--border);">
<h3 class="font-medium font-mono text-sm" id="modalTitle">Action</h3>
<button onclick="closeModal()" style="color: var(--text-secondary); font-size: 24px;">✕</button>
</div>
<div id="modalContent" class="p-4"></div>
</div>
</div>
<div id="aiModal" class="hidden fixed inset-0 z-[10000] flex items-center justify-center p-4">
<div class="glass-card">
<div class="ai-header">
<div class="ai-header-info">
<div class="ai-avatar">🤖</div>
<div class="ai-title-container">
<h3>CKA Assistant</h3>
<div class="ai-status">Online</div>
</div>
</div>
<button onclick="closeAIModal()" class="ai-close-btn">✕</button>
</div>
<div id="aiChatMessages"></div>
<div class="ai-input-container">
<div class="ai-input-wrapper">
<input type="text" id="aiInput" placeholder="Ask me anything..." onkeydown="if(event.key==='Enter')sendAIMessage()">
<button onclick="sendAIMessage()" class="ai-send-btn">➤</button>
</div>
</div>
</div>
</div>
<div class="color-picker-modal" id="colorPickerModal">
<div class="color-picker-window">
<div class="color-picker-header">
<h3 class="color-picker-title">Custom Theme Studio 🎨</h3>
<button class="color-picker-close" onclick="closeCustomThemePicker()">✕</button>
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
<div class="color-preview-box" id="colorPreviewBox"></div>
<div class="color-spectrum" id="colorSpectrum"></div>
<div class="color-spectrum-slider" id="colorSlider"></div>
<div class="color-values">
<div class="color-input-group">
<label>Red</label>
<input type="number" id="colorRed" min="0" max="255" value="102">
</div>
<div class="color-input-group">
<label>Green</label>
<input type="number" id="colorGreen" min="0" max="255" value="126">
</div>
<div class="color-input-group">
<label>Blue</label>
<input type="number" id="colorBlue" min="0" max="255" value="234">
</div>
<div class="color-input-group">
<label>Hex</label>
<input type="text" id="colorHex" value="#667EEA" maxlength="7">
</div>
</div>
<div style="margin-bottom: 16px;">
<label style="display: flex; align-items: center; gap: 8px; cursor: pointer; color: var(--text-secondary); font-size: 14px;">
<input type="checkbox" id="enableBubbles" checked style="width: 16px; height: 16px;">
Enable Animated Bubbles
</label>
</div>
<div class="color-picker-actions">
<button class="btn-cancel" onclick="closeCustomThemePicker()">Cancel</button>
<button class="btn-apply" onclick="applyCustomTheme()">Apply Theme</button>
</div>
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
let clickTimer = null;
const CLICK_THRESHOLD = 200;
const DRAG_THRESHOLD = 10;
const MARGIN_RIGHT = 24;
const BOUNCE_THRESHOLD = 100;
function initDraggableThemeButton() {
themeContainer = document.getElementById('themeContainer');
themeButton = document.getElementById('themeToggleBtn');
if (!themeContainer || !themeButton) return;
loadButtonPosition();
themeButton.addEventListener('mousedown', handleDragStart);
document.addEventListener('mousemove', handleDragMove);
document.addEventListener('mouseup', handleDragEnd);
themeButton.addEventListener('touchstart', handleDragStart, { passive: false });
document.addEventListener('touchmove', handleDragMove, { passive: false });
document.addEventListener('touchend', handleDragEnd);
themeButton.addEventListener('click', (e) => {
if (!isDragging) {
e.preventDefault();
e.stopPropagation();
toggleThemeDropdown();
}
});
let lastTap = 0;
themeButton.addEventListener('touchend', (e) => {
const currentTime = new Date().getTime();
const tapLength = currentTime - lastTap;
if (tapLength < 300 && tapLength > 0 && !isDragging) {
resetButtonPosition();
e.preventDefault();
}
lastTap = currentTime;
});
}
function handleDragStart(e) {
e.preventDefault();
clickTimer = setTimeout(() => {
isDragging = true;
themeButton.classList.add('dragging');
const clientY = e.touches ? e.touches[0].clientY : e.clientY;
dragStartY = clientY;
startY = themeContainer.offsetTop;
document.querySelectorAll('.theme-dropdown').forEach(d => d.classList.remove('active'));
}, CLICK_THRESHOLD);
}
function handleDragMove(e) {
if (!isDragging) return;
e.preventDefault();
const clientY = e.touches ? e.touches[0].clientY : e.clientY;
const clientX = e.touches ? e.touches[0].clientX : e.clientX;
const deltaY = clientY - dragStartY;
let newY = startY + deltaY;
const minY = 10;
const maxY = window.innerHeight - themeContainer.offsetHeight - 10;
newY = Math.max(minY, Math.min(newY, maxY));
const rect = themeContainer.getBoundingClientRect();
const expectedX = window.innerWidth - rect.width - MARGIN_RIGHT;
const actualX = rect.left;
const horizontalDeviation = Math.abs(actualX - expectedX);
themeContainer.style.bottom = 'auto';
themeContainer.style.top = newY + 'px';
themeContainer.style.right = MARGIN_RIGHT + 'px';
themeContainer.style.left = 'auto';
if (horizontalDeviation > BOUNCE_THRESHOLD) {
triggerBounceBack();
}
}
function handleDragEnd(e) {
clearTimeout(clickTimer);
if (isDragging) {
isDragging = false;
themeButton.classList.remove('dragging');
saveButtonPosition();
}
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
let deferredPrompt;
window.addEventListener('beforeinstallprompt', (e) => {
e.preventDefault();
deferredPrompt = e;
if (window.matchMedia('(display-mode: standalone)').matches) return;
const prompt = document.getElementById('installPrompt');
if (prompt) prompt.classList.add('show');
});
function installApp() {
if (deferredPrompt) {
deferredPrompt.prompt();
deferredPrompt.userChoice.then(() => {
deferredPrompt = null;
document.getElementById('installPrompt').classList.remove('show');
});
}
}
function dismissInstall() {
document.getElementById('installPrompt').classList.remove('show');
}
function openDownloadModal() {
const modal = document.getElementById('downloadModal');
if (modal) {
modal.classList.add('active');
document.body.style.overflow = 'hidden';
}
}
function closeDownloadModal() {
const modal = document.getElementById('downloadModal');
if (modal) {
modal.classList.remove('active');
document.body.style.overflow = '';
}
}
function downloadAsPWA() {
if (deferredPrompt) {
deferredPrompt.prompt();
deferredPrompt.userChoice.then((choiceResult) => {
if (choiceResult.outcome === 'accepted') {
showToast('CKA Connect installed as desktop app! 🎉', 'success');
} else {
showToast('Install cancelled.', 'info');
}
deferredPrompt = null;
closeDownloadModal();
});
} else {
if (window.matchMedia('(display-mode: standalone)').matches) {
showToast('CKA Connect is already installed as an app! 🚀', 'success');
closeDownloadModal();
return;
}
showToast('Preparing installation guide...', 'info');
setTimeout(() => {
alert(`🚀 How to get the Native Desktop Experience:
1. Look at your browser address bar (top right).
2. Click the "Install" icon (looks like a monitor with an arrow or a "+" sign).
3. Confirm "Install".
Alternatively (Chrome/Edge):
• Click the "⋮" or "..." menu
• Select "Install CKA Connect" or "Save and Share > Install..."
✨ Once installed, CKA Connect will launch in its own window, just like a native app on your taskbar!`);
closeDownloadModal();
}, 300);
}
}
function downloadHTMLFile() {
try {
const htmlContent = document.documentElement.outerHTML;
const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
const url = URL.createObjectURL(blob);
const a = document.createElement('a');
a.href = url;
a.download = 'CKA-Connect-Desktop.html';
document.body.appendChild(a);
a.click();
setTimeout(() => {
document.body.removeChild(a);
URL.revokeObjectURL(url);
}, 100);
showToast('Downloaded CKA-Connect-Desktop.html! 📁', 'success');
closeDownloadModal();
} catch (error) {
console.error('Download error:', error);
showToast('Download failed. Please try again.', 'error');
}
}
// ============================================
// ADMIN FUNCTIONS
// ============================================
function openAdminPasswordModal() {
isAdminPortal = true;
document.getElementById('adminPasswordModal').classList.add('active');
document.getElementById('adminPasswordInput').value = '';
document.getElementById('adminPasswordError').style.display = 'none';
setTimeout(() => document.getElementById('adminPasswordInput').focus(), 100);
}
function closeAdminPasswordModal() {
isAdminPortal = false;
document.getElementById('adminPasswordModal').classList.remove('active');
}
function verifyAdminPassword() {
const passwordInput = document.getElementById('adminPasswordInput');
const password = passwordInput?.value;
const errorElement = document.getElementById('adminPasswordError');
if (password === 'admin419') {
closeAdminPasswordModal();
isAdminPortal = true;
showToast('Admin access granted!', 'success');
document.getElementById('adminLoginScreen').classList.add('active');
document.getElementById('adminBtn').classList.add('hidden');
} else {
if (errorElement) errorElement.style.display = 'block';
if (passwordInput) {
passwordInput.classList.add('input-error');
setTimeout(() => {
passwordInput.classList.remove('input-error');
}, 2000);
}
}
}
function closeAdminLogin() {
isAdminPortal = false;
document.getElementById('adminLoginScreen').classList.remove('active');
document.getElementById('adminBtn').classList.remove('hidden');
}
let isAdminLoginMode = true;
function switchAdminAuthTab(tab) {
isAdminLoginMode = (tab === 'login');
document.querySelectorAll('#adminAuthTabs .auth-tab').forEach((t, i) => {
t.classList.toggle('active', (tab === 'login') === (i === 0));
});
document.getElementById('adminSignupFields').classList.toggle('hidden', isAdminLoginMode);
document.getElementById('adminAuthSubmitBtn').textContent = isAdminLoginMode ? 'Log In' : 'Create Admin';
}
document.getElementById('adminAuthForm').addEventListener('submit', async (e) => {
e.preventDefault();
const email = document.getElementById('adminEmailInput').value.trim();
const pass = document.getElementById('adminPasswordInput2').value;
const errorDiv = document.getElementById('adminLoginError');
if (!email || !pass) return showToast('Please fill in all fields', 'error');
errorDiv.style.display = 'none';
try {
if (isAdminLoginMode) {
await auth.signInWithEmailAndPassword(email, pass);
const userDoc = await db.collection('users').doc(auth.currentUser.uid).get();
if (userDoc.exists && userDoc.data().role === 'admin') {
showToast('Welcome back, Admin!', 'success');
document.getElementById('adminLoginScreen').classList.remove('active');
} else {
await auth.signOut();
errorDiv.textContent = 'Access denied. Not an admin account.';
errorDiv.style.display = 'block';
}
} else {
const confirmPass = document.getElementById('adminConfirmInput').value;
const name = document.getElementById('adminNameInput').value.trim();
if (pass !== confirmPass) return showToast('Passwords do not match', 'error');
if (pass.length < 6) return showToast('Password must be 6+ characters', 'error');
if (!name) return showToast('Please enter your name', 'error');
const userCredential = await auth.createUserWithEmailAndPassword(email, pass);
await db.collection('users').doc(userCredential.user.uid).set({
realName: name,
codeName: name.split(' ')[0],
email: email,
role: 'admin',
xp: 0,
createdAt: firebase.firestore.FieldValue.serverTimestamp()
});
showToast('Admin account created!', 'success');
document.getElementById('adminLoginScreen').classList.remove('active');
}
} catch (error) {
errorDiv.textContent = error.message.replace('Firebase:', '').trim();
errorDiv.style.display = 'block';
showToast(error.message.replace('Firebase:', '').trim(), 'error');
}
});
// ============================================
// AI CHATBOT FUNCTIONS
// ============================================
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
document.getElementById('aiModal').classList.remove('hidden');
const container = document.getElementById('aiChatMessages');
if (container.children.length === 0) {
addChatMessage(`👋 Hey there! I'm your friendly CKA Connect AI Assistant! 😊
I'm here to help you with school info, admissions, academics, and more!
What's on your mind? 💬✨`, false);
}
}
function closeAIModal() {
document.getElementById('aiModal').classList.add('hidden');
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
const response = await fetch('/chat', {
method: 'POST',
headers: { 'Content-Type': 'application/json' },
body: JSON.stringify({ message, history: aiChatHistory })
});

if (!response.ok) throw new Error('Failed to connect to AI server');

// Clear typing dots
aiBubble.innerHTML = '';
let fullResponse = '';

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
const { done, value } = await reader.read();
if (done) break;

const chunk = decoder.decode(value);
const lines = chunk.split('\n');

for (const line of lines) {
if (line.startsWith('data: ')) {
const dataStr = line.slice(6);
if (dataStr === '[DONE]') break;
try {
const data = JSON.parse(dataStr);
if (data.content) {
fullResponse += data.content;
aiBubble.textContent = fullResponse; // Update text in real-time
aiMessagesContainer.scrollTop = aiMessagesContainer.scrollHeight;
}
} catch (e) {
console.warn('Error parsing SSE chunk:', e);
}
}
}
}

// Add AI response to history
aiChatHistory.push({ role: 'assistant', content: fullResponse });
// Limit history to 10 messages
if (aiChatHistory.length > 10) aiChatHistory = aiChatHistory.slice(-10);

} catch (err) {
console.error('AI Chat Error:', err);
aiBubble.innerHTML = "⚠️ Oops! I'm having trouble connecting to the AI server right now. Please make sure the server is running and try again. 😊";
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
navigator.serviceWorker.register('data:text/javascript,' + encodeURIComponent(`
importScripts('https://www.gstatic.com/firebasejs/10.8.0/firebase-app-compat.js');
importScripts('https://www.gstatic.com/firebasejs/10.8.0/firebase-messaging-compat.js');
firebase.initializeApp({
apiKey: "AIzaSyAIb9BDf4VWrbIM9Lh-LORJAeSSaaIYBkU",
authDomain: "cka-connect.firebaseapp.com",
projectId: "cka-connect",
storageBucket: "cka-connect.firebasestorage.app",
messagingSenderId: "1095607245129",
appId: "1:1095607245129:web:cf42cc9b8a929ee631e298"
});
const messaging = firebase.messaging();
messaging.onBackgroundMessage((payload) => {
const notificationTitle = payload.notification.title;
const notificationOptions = {
body: payload.notification.body,
icon: 'https://i.imgur.com/NeJ0aIN.png'
};
self.registration.showNotification(notificationTitle, notificationOptions);
});
const CACHE_NAME = 'cka-connect-v1';
const urlsToCache = ['/'];
self.addEventListener('install', event => {
event.waitUntil(
caches.open(CACHE_NAME)
.then(cache => cache.addAll(urlsToCache))
);
self.skipWaiting();
});
self.addEventListener('activate', event => {
event.waitUntil(
caches.keys().then(cacheNames => {
return Promise.all(
cacheNames.filter(name => name !== CACHE_NAME)
.map(name => caches.delete(name))
);
}).then(() => clients.claim())
);
});
self.addEventListener('fetch', event => {
event.respondWith(
caches.match(event.request)
.then(response => response || fetch(event.request))
);
});
`)).catch(err => console.log('Service Worker registration failed:', err));
}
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
.replace(/&/g, "&amp;")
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
await db.collection('security_logs').add({
uid: currentUser.uid,
email: currentUser.email,
role: currentUser.role,
action,
details,
timestamp: firebase.firestore.FieldValue.serverTimestamp(),
userAgent: navigator.userAgent
});
} catch (e) {
console.warn("Logging failed:", e);
}
}

// ============================================
// PRESENCE SYSTEM
// ============================================
function setupPresence(uid) {
const userPresenceRef = db.collection('users').doc(uid);
// Set to Active when user opens the app/logs in
userPresenceRef.update({
online: true,
lastSeen: firebase.firestore.FieldValue.serverTimestamp()
}).catch(err => console.warn("Presence update failed:", err));

// Handle visibility changes (tab active/inactive)
document.addEventListener('visibilitychange', () => {
const status = document.visibilityState === 'visible';
userPresenceRef.update({
online: status,
lastSeen: firebase.firestore.FieldValue.serverTimestamp()
});
});

// Handle closing the app (onDisconnect)
// Note: Firestore doesn't have a direct onDisconnect like Realtime Database,
// so we use the window unload event as a best-effort client-side hook.
window.addEventListener('beforeunload', () => {
// We use a simple update here, though it's not guaranteed to finish
// if the browser closes too fast. For a truly robust system,
// Firebase Realtime Database is usually used for presence.
userPresenceRef.update({
online: false,
lastSeen: firebase.firestore.FieldValue.serverTimestamp()
});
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

let currentUser = { uid: '', email: '', role: 'student', realName: '', codeName: '', xp: 0 };
let isLoginMode = true, isSigningUp = false, isAdminPortal = false;
let currentView = 'dashboard';
let adminEmails = ['admin@ckaintl.com'];
let feedbackListener = null, chatListener = null, chartInstance = null;
let globalFeedbackListener = null;
let globalChatListener = null;
let globalStudentLeaderboardListener = null;

// ============================================





async 

async 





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

// 3. Real-time Student XP and Rank Tracking
if (currentUser.role === 'student') {
globalStudentLeaderboardListener = db.collection('users')
.where('role', '==', 'student')
.orderBy('xp', 'desc')
.onSnapshot(snapshot => {
let students = [];
snapshot.forEach(doc => {
students.push({ id: doc.id, ...doc.data() });
});

const myIndex = students.findIndex(s => s.id === currentUser.uid);
const myRank = myIndex !== -1 ? myIndex + 1 : students.length + 1;
const myData = students[myIndex];

if (myData) {
const oldXP = currentUser.xp;
currentUser.xp = myData.xp || 0;
currentUser.rank = myRank;

// Update UI if on dashboard
if (currentView === 'dashboard') {
const xpEl = document.getElementById('userXPDisplay');
const rankEl = document.getElementById('userRankDisplay');
if (xpEl) xpEl.textContent = currentUser.xp;
if (rankEl) rankEl.textContent = `#${myRank}`;
}

if (oldXP !== undefined && myData.xp > oldXP && oldXP !== 0) {
showToast(`XP Updated! You now have ${myData.xp} XP ⭐`, 'success');
}
}
}, err => console.error("Leaderboard listener error:", err));
}
}

function cleanupGlobalListeners() {
if (globalFeedbackListener) globalFeedbackListener();
if (globalChatListener) globalChatListener();
if (globalStudentLeaderboardListener) globalStudentLeaderboardListener();
globalFeedbackListener = globalChatListener = globalStudentLeaderboardListener = null;
}

function switchAuthTab(tab) {
isLoginMode = (tab === 'login');
document.querySelectorAll('.auth-tab').forEach((t, i) => {
t.classList.toggle('active', (tab === 'login') === (i === 0));
});
document.getElementById('signupFields').classList.toggle('hidden', isLoginMode);
document.getElementById('authSubmitBtn').textContent = isLoginMode ? 'Log In' : 'Create Account';
}

auth.onAuthStateChanged(async (user) => {
if (isSigningUp) return;
if (user) {
try {
// Domain check for non-admin portal sign-ins
if (!isAdminPortal && !user.email.endsWith('@ckaintl.com')) {
showToast('Only @ckaintl.com emails allowed', 'error');
await auth.signOut();
return;
}

const userDoc = await db.collection('users').doc(user.uid).get();
if (userDoc.exists) {
const data = userDoc.data();
if (data.status === 'Suspended') {
showToast('Your account has been suspended. Please contact admin.', 'error');
setTimeout(() => auth.signOut(), 1500);
return;
}
currentUser = { uid: user.uid, email: user.email, role: data.role || 'student', realName: data.realName || '', codeName: data.codeName || user.email.split('@')[0], xp: data.xp || 0 };
document.getElementById('adminBtn').classList.add('hidden');
launchApp();
} else {
const role = adminEmails.includes(user.email) ? 'admin' : 'student';
await db.collection('users').doc(user.uid).set({
email: user.email, role, realName: user.email.split('@')[0], codeName: user.email.split('@')[0],
createdAt: firebase.firestore.FieldValue.serverTimestamp(), xp: 0, status: 'Active'
});
currentUser = { uid: user.uid, email: user.email, role, realName: user.email.split('@')[0], codeName: user.email.split('@')[0], xp: 0 };
launchApp();
}
} catch (error) {
showToast('Auth error: ' + error.message, 'error');
}
} else {
cleanupListeners();
document.getElementById('mainApp').classList.add('hidden');
document.getElementById('loginScreen').classList.remove('hidden');
document.getElementById('adminBtn').classList.remove('hidden');
}
});

document.getElementById('authForm').addEventListener('submit', async (e) => {
e.preventDefault();
const email = document.getElementById('emailInput').value.trim();
const pass = document.getElementById('passwordInput').value;
const errorDiv = document.getElementById('loginError');
if (!email || !pass) return showToast('Please fill in all fields', 'error');
if (!isAdminPortal && !email.endsWith('@ckaintl.com')) {
document.getElementById('emailInput').classList.add('input-error');
return showToast('Only @ckaintl.com emails allowed', 'error');
}
document.getElementById('emailInput').classList.remove('input-error');
errorDiv.style.display = 'none';
try {
if (isLoginMode) {
await auth.signInWithEmailAndPassword(email, pass);
logSecurityEvent('login', { email });
showToast('Welcome back');
} else {
const confirmPass = document.getElementById('confirmInput').value;
const realName = document.getElementById('realNameInput').value.trim();
const codeName = document.getElementById('codeNameInput').value.trim();
if (pass !== confirmPass) return showToast('Passwords do not match', 'error');
if (pass.length < 6) return showToast('Password must be 6+ characters', 'error');
if (!realName || !codeName) return showToast('Please complete all fields', 'error');
isSigningUp = true;
const userCredential = await auth.createUserWithEmailAndPassword(email, pass);
const role = adminEmails.includes(email) ? 'admin' : 'student';
await db.collection('users').doc(userCredential.user.uid).set({
realName: sanitizeHTML(realName),
codeName: sanitizeHTML(codeName),
email: sanitizeHTML(email),
role, xp: 0,
createdAt: firebase.firestore.FieldValue.serverTimestamp()
});
logSecurityEvent('account_creation', { email, role });
currentUser = { uid: userCredential.user.uid, email, role, realName, codeName, xp: 0 };
launchApp();
showToast('Account created');
isSigningUp = false;
}
} catch (error) {
isSigningUp = false;
errorDiv.textContent = error.message.replace('Firebase:', '').trim();
errorDiv.style.display = 'block';
showToast(error.message.replace('Firebase:', '').trim(), 'error');
}
});

function launchApp() {
requestNotificationPermission();
setupGlobalListeners();
setupPresence(currentUser.uid);
    initPeerJS();
setupCallListener();
playIntroThenLaunch();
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

function initApp() {
const nav = document.getElementById('sidebarNav');
// Pre-admins only see dashboard and verified feedbacks
const items = currentUser.role === 'admin' ?
[
{ id: 'dashboard', label: 'Analytics', emoji: '📊' },
{ id: 'manage', label: 'Feedback', emoji: '📝' },
{ id: 'community', label: 'Chat', emoji: '💬' },
{ id: 'messages', label: 'Messages', emoji: '💭' },
{ id: 'users', label: 'Users', emoji: '👥' }
] :
currentUser.role === 'pre-admin' ?
[
{ id: 'dashboard', label: 'Dashboard', emoji: '🏠' },
{ id: 'verified', label: 'Feedback', emoji: '✅' },
{ id: 'messages', label: 'Messages', emoji: '💭' }
] :
[
{ id: 'dashboard', label: 'Dashboard', emoji: '🏠' },
{ id: 'feedback', label: 'Submit', emoji: '✍️' },
{ id: 'community', label: 'Chat', emoji: '💬' },
{ id: 'messages', label: 'Messages', emoji: '💭' },
{ id: 'games', label: 'Games', emoji: '🎮' }
];

document.getElementById('sidebarNameBottom').textContent = currentUser.role === 'admin' ? currentUser.realName : currentUser.codeName;
// Display role as ADMIN for both admin and pre-admin roles
const displayRole = currentUser.role === 'pre-admin' ? 'ADMIN' : currentUser.role.toUpperCase();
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

// Pre-admins can only access dashboard, verified feedbacks and messages
if (currentUser.role === 'pre-admin' && !['dashboard', 'verified', 'messages'].includes(viewId)) {
viewId = 'dashboard';
}

if (currentUser.role === 'admin') {
switch(viewId) {
case 'dashboard': container.innerHTML = getAdminDashboardHTML(); initAdminChart(); break;
case 'manage': container.innerHTML = getAdminManageHTML(); loadAdminFeedback(); break;
case 'community': container.innerHTML = getCommunityHTML(); loadCommunityChat(); break;
case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
case 'games': container.innerHTML = getGamesHTML(); break;
case 'users': container.innerHTML = getAdminUsersHTML(); loadUserDirectory(); break;
default: container.innerHTML = getAdminDashboardHTML(); initAdminChart();
}
} else if (currentUser.role === 'pre-admin') {
switch(viewId) {
case 'dashboard': container.innerHTML = getDashboardHTML(); break;
case 'verified': container.innerHTML = getVerifiedFeedbackHTML(); loadVerifiedFeedback(); break;
case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
case 'games': container.innerHTML = getGamesHTML(); break;
default: container.innerHTML = getDashboardHTML();
}
} else {
switch(viewId) {
case 'dashboard': container.innerHTML = getDashboardHTML(); break;
case 'feedback':
currentFeedbackType = 'Feedback';
container.innerHTML = getFeedbackHTML();
break;
case 'community': container.innerHTML = getCommunityHTML(); loadCommunityChat(); break;
case 'messages': container.innerHTML = getMessagesHTML(); loadDirectMessages(); break;
case 'games': container.innerHTML = getGamesHTML(); break;
default: container.innerHTML = getDashboardHTML();
}
}
container.classList.add('view-enter');
}

function getDashboardHTML() {
    const xpSection = currentUser.role === 'student' ? `
    <div class="grid sm:grid-cols-2 gap-4 mb-6">
        <div class="glass-card p-4 rounded-xl">
            <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">XP ⭐</p>
            <p class="text-2xl font-bold font-mono" id="userXPDisplay">${currentUser.xp || 0}</p>
        </div>
        <div class="glass-card p-4 rounded-xl">
            <p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Rank 🏆</p>
            <p class="text-2xl font-bold font-mono" id="userRankDisplay">#${currentUser.rank || '--'}</p>
        </div>
    </div>` : '';

    return `<div>
        <h1 class="text-2xl font-bold font-mono mb-1">Welcome, ${currentUser.codeName} 👋</h1>
        <p class="text-sm mb-6" style="color: var(--text-muted);">System: <span style="color: var(--success);">● Online</span></p>
        ${xpSection}
        <div class="glass-card p-4 rounded-xl">
            <h3 class="font-medium mb-3 font-mono text-sm">Quick Actions</h3>
            ${currentUser.role !== 'pre-admin' ? `<button onclick="renderView('feedback')" class="btn-bubble btn-bubble-primary w-full py-2.5 rounded-full text-sm">✍️ Submit Feedback</button>` : `<p class="text-xs text-center" style="color: var(--text-muted);">No quick actions available.</p>`}
        </div>
    </div>`;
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
return `<div class="flex flex-col h-[calc(100vh-140px)]"><h1 class="text-xl font-bold font-mono mb-4">Community 💬</h1>
<div class="glass-card flex-1 flex flex-col overflow-hidden rounded-xl">
<div class="p-3 border-b flex items-center gap-2" style="border-color: var(--border);"><span class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></span><span class="text-sm font-medium">#general</span></div>
<div id="chatWindow" class="flex-1 p-4 overflow-y-auto space-y-3"><p class="text-center text-sm" style="color: var(--text-muted);">Loading...</p></div>
<div class="p-3 border-t" style="border-color: var(--border);">
<div id="communityReplyBanner" class="hidden mb-2 px-3 py-2 rounded-lg" style="background: var(--bg-hover); border: 1px solid var(--border);">
<div class="flex items-center justify-between gap-2">
<div class="text-xs" style="color: var(--text-secondary);" id="communityReplyText"></div>
<button class="btn-icon" type="button" onclick="clearReplyContext('community')">✕</button>
</div>
</div>
<div class="flex gap-2">
<input type="text" id="chatInput" class="input-neon flex-1 px-3 py-2 rounded-full text-sm" placeholder="Type a message..." onkeydown="if(event.key==='Enter')sendChatMessage()">
<button onclick="sendChatMessage()" class="btn-bubble btn-bubble-small">➤</button></div></div></div></div>`;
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
return `<div><h1 class="text-2xl font-bold font-mono mb-1">Admin Dashboard 📊</h1>
<p class="text-sm mb-6" style="color: var(--text-muted);">Overview</p>
<div class="grid sm:grid-cols-4 gap-4 mb-6">
<div class="glass-card p-4 rounded-xl text-center"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Users 👥</p><p class="text-2xl font-bold font-mono" id="totalUsers">—</p></div>
<div class="glass-card p-4 rounded-xl text-center"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Open 📝</p><p class="text-2xl font-bold font-mono" id="openFeedback">—</p></div>
<div class="glass-card p-4 rounded-xl text-center"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Urgent ⚠️</p><p class="text-2xl font-bold font-mono" id="urgentFeedback">—</p></div>
<div class="glass-card p-4 rounded-xl text-center"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Resolved ✓</p><p class="text-2xl font-bold font-mono" id="resolvedFeedback">—</p></div>
</div>
<div class="glass-card p-4 rounded-xl mb-6"><h3 class="font-medium mb-3 font-mono text-sm">Feedback Distribution</h3><canvas id="feedbackChart" height="100"></canvas></div>
<div class="glass-card p-4 rounded-xl"><h3 class="font-medium mb-3 font-mono text-sm">Actions</h3>
<div class="flex flex-wrap gap-2"><button onclick="renderView('manage')" class="btn-bubble btn-bubble-small">📝 Manage</button><button onclick="renderView('users')" class="btn-bubble btn-bubble-small">👥 Users</button></div></div></div>`;
}

function getAdminManageHTML() {
return `<div><div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-6">
<h1 class="text-2xl font-bold font-mono">Feedback 📝</h1>
<div class="flex gap-2"><input type="text" id="feedbackSearch" class="input-neon w-48 text-sm px-3 py-2 rounded-full" placeholder="Search..." onkeyup="filterFeedback()">
<select id="statusFilter" class="input-neon w-32 text-sm px-3 py-2 rounded-full" onchange="filterFeedback()"><option value="all">All</option><option value="Open">Open</option><option value="Urgent">Urgent</option><option value="Resolved">Resolved</option></select></div></div>
<div id="feedbackList" class="space-y-3"><div class="glass-card p-4 rounded-xl"><div class="skeleton h-4 w-1/3 mb-2"></div><div class="skeleton h-3 w-full mb-1"></div><div class="skeleton h-3 w-2/3"></div></div></div></div>`;
}

function getAdminUsersHTML() {
return `<div><h1 class="text-2xl font-bold font-mono mb-6">User Directory 👥</h1>
<div class="glass-card rounded-xl overflow-hidden"><div class="overflow-x-auto">
<table class="w-full"><thead class="text-xs uppercase tracking-wide" style="background: var(--bg-hover);">
<tr>
<th class="text-left p-3 font-medium" style="color: var(--text-muted);">Name</th>
<th class="text-left p-3 font-medium" style="color: var(--text-muted);">Email</th>
<th class="text-left p-3 font-medium" style="color: var(--text-muted);">XP ⭐</th>
<th class="text-left p-3 font-medium" style="color: var(--text-muted);">Role</th>
<th class="text-left p-3 font-medium" style="color: var(--text-muted);">Status</th>
<th class="text-left p-3 font-medium" style="color: var(--text-muted);">Joined</th>
<th class="text-right p-3 font-medium" style="color: var(--text-muted);">Actions</th>
</tr></thead>
<tbody id="userTableBody" class="divide-y" style="divide-color: var(--border);">
<tr><td colspan="7" class="p-4 text-center"><div class="skeleton h-4 w-1/2 mx-auto"></div></td></tr></tbody></table></div></div></div>`;
}

function getGamesHTML() {
    return `<div>
        <h1 class="text-2xl font-bold font-mono mb-1">Arcade 🎮</h1>
        <p class="text-sm mb-6" style="color: var(--text-muted);">Play games and earn XP!</p>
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

function playGame(title, url) {
    const modal = document.getElementById('gamePlayerModal');
    const iframe = document.getElementById('gameIframe');
    const titleEl = document.getElementById('gamePlayerTitle');
    
    if (!modal || !iframe || !titleEl) return;
    
    titleEl.textContent = title;
    // Add a cache-busting timestamp to ensure the latest version loads
    iframe.src = url + '?t=' + Date.now();
    modal.style.display = 'flex';
    document.body.style.overflow = 'hidden';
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
let messageListener = null;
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
currentChatId = chatId;
currentChatType = chatType;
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
    ${chatType === 'direct' ? `<button onclick="initiateVoiceCall('${chatId}', '${name.replace(/'/g, "\\'")}', '${avatar}')" class="btn-icon" title="Voice Call">📞</button>` : ''}
    <button onclick="showChatOptions()" class="btn-icon">⋮</button>
</div>
</div>
<div id="chatMessages" class="flex-1 p-4 overflow-y-auto space-y-3" style="background: var(--bg-secondary);">
<div class="text-center" style="color: var(--text-muted);">Loading messages...</div>
</div>
<div class="glass-card p-3 border-t" style="border-color: var(--border);">
<div id="replyBanner" class="hidden mb-2 px-3 py-2 rounded-lg" style="background: var(--bg-hover); border: 1px solid var(--border);">
<div class="flex items-center justify-between gap-2">
<div class="text-xs" style="color: var(--text-secondary);" id="replyText"></div>
<button class="btn-icon" type="button" onclick="clearReplyContext('direct')">✕</button>
</div>
</div>
<div class="flex gap-2">
<input type="text" id="messageInput" class="input-neon flex-1" placeholder="Type a message..." onkeydown="if(event.key==='Enter')sendMessage()">
<button onclick="sendMessage()" class="btn-bubble btn-bubble-small">Send</button>
</div>
</div>
</div>
`;
}

async function loadChatMessages(chatId) {
const chatMessages = document.getElementById('chatMessages');
if (!chatMessages) return;
if (messageListener) {
messageListener();
}
messageListener = db.collection('chats').doc(chatId).collection('messages')
.orderBy('timestamp', 'asc')
.onSnapshot(snapshot => {
if (snapshot.empty) {
chatMessages.innerHTML = '<div class="text-center" style="color: var(--text-muted); margin-top: 40px;">No messages yet. Start the conversation!</div>';
return;
}
messageCache.direct.clear();
let lastDate = null;
chatMessages.innerHTML = snapshot.docs.map(doc => {
const msg = doc.data();
messageCache.direct.set(doc.id, { id: doc.id, ...msg });
const isMe = msg.senderId === currentUser.uid;
const canModerate = currentUser.role === 'admin';
const canEdit = isMe || canModerate;
const canDelete = isMe || canModerate;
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

return `
${showDate ? `<div class="text-center text-xs my-4" style="color: var(--text-muted);">${date.toLocaleDateString()}</div>` : ''}
<div class="flex ${isMe ? 'justify-end' : 'justify-start'}">
<div class="${isMe ? 'chat-bubble-user' : 'chat-bubble-other'} max-w-[70%] relative group" data-message-id="${doc.id}" data-message-scope="direct" data-sender-id="${msg.senderId || ''}">
<div class="message-actions-row">
<button class="message-action-icon-btn" type="button" onclick="replyToMessage('${doc.id}','direct')">↩</button>
<button class="message-action-icon-btn" type="button" onclick="copyMessage('${doc.id}','direct')">⧉</button>
${canEdit ? `<button class="message-action-icon-btn" type="button" onclick="editMessage('${doc.id}','direct')">✏</button>` : ''}
<button class="message-action-icon-btn" type="button" onclick="openReactPicker('${doc.id}','direct')">☺</button>
<button class="message-action-icon-btn" type="button" onclick="forwardMessage('${doc.id}','direct')">➡</button>
${canDelete ? `<button class="message-action-icon-btn danger" type="button" onclick="deleteMessage('${doc.id}','direct')">🗑</button>` : ''}
<button class="message-action-icon-btn" type="button" onclick="openMessageMenuById('${doc.id}','direct')">⋯</button>
</div>
${!isMe && currentChatType === 'group' ? `<div class="text-xs font-semibold mb-1" style="color: var(--text-secondary);">${msg.senderName || 'Unknown'}</div>` : ''}
${replyBlock}
<div class="text-sm">${msg.text}</div>
<div class="text-xs mt-1 opacity-60 text-right">${date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}</div>
${reactionsHtml}
<div class="message-actions-menu" id="menu-direct-${doc.id}">
<div class="message-action-item" onclick="replyToMessage('${doc.id}','direct')">↩️ Reply</div>
<div class="message-action-item" onclick="openReactPicker('${doc.id}','direct')">😊 React</div>
<div class="message-action-item" onclick="copyMessage('${doc.id}','direct')">⧉ Copy</div>
${canEdit ? `<div class="message-action-item" onclick="editMessage('${doc.id}','direct')">✏️ Edit</div>` : ''}
<div class="message-action-item" onclick="forwardMessage('${doc.id}','direct')">➡️ Forward</div>
<div class="message-action-item" onclick="pinMessage('${doc.id}','direct')">📌 Pin</div>
<div class="message-action-item" onclick="saveMessage('${doc.id}','direct')">⭐ Save</div>
${!isMe ? `<div class="message-action-item" onclick="reportMessage('${doc.id}','direct')">🚩 Report</div>` : ''}
${canDelete ? `<div class="message-action-item danger" onclick="deleteMessage('${doc.id}','direct')">🗑️ Delete</div>` : ''}
</div>
</div>
</div>
`;
}).join('');
chatMessages.scrollTop = chatMessages.scrollHeight;
});
}

function sendMessage() {
const input = document.getElementById('messageInput');
const text = input?.value.trim();
if (!text || !currentChatId) return;
const payload = {
text: text,
senderId: currentUser.uid,
senderName: currentUser.codeName,
timestamp: firebase.firestore.FieldValue.serverTimestamp()
};
if (activeReplyContext && activeReplyContext.scope === 'direct') {
payload.replyTo = {
id: activeReplyContext.messageId,
text: activeReplyContext.text,
senderName: activeReplyContext.senderName
};
}
db.collection('chats').doc(currentChatId).collection('messages').add(payload).then(() => {
if (input) input.value = '';
clearReplyContext('direct');
db.collection('chats').doc(currentChatId).update({
lastMessage: text,
lastMessageTime: firebase.firestore.FieldValue.serverTimestamp(),
lastSenderId: currentUser.uid
});
}).catch(error => {
showToast('Failed to send message: ' + error.message, 'error');
});
}

function showChatOptions() {
const modalTitle = document.getElementById('modalTitle');
const modalContent = document.getElementById('modalContent');
if (!modalTitle || !modalContent) return;
modalTitle.textContent = 'Chat Options';
modalContent.innerHTML = `
<div class="space-y-2">
<button onclick="viewChatParticipants()" class="w-full flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-white/5 transition-colors text-sm">
<span class="emoji">👥</span> <span>View Participants</span>
</button>
<button onclick="clearChatHistory()" class="w-full flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-white/5 transition-colors text-sm text-orange-400">
<span class="emoji">🧹</span> <span>Clear Chat History</span>
</button>
<button onclick="deleteConversation()" class="w-full flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-white/5 transition-colors text-sm text-red-400">
<span class="emoji">🗑️</span> <span>Delete Conversation</span>
</button>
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
const snapshot = await db.collection('users').get();
const users = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
.filter(u => u.uid !== currentUser.uid);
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
container.innerHTML = users.map(user => {
const userJson = JSON.stringify(user).replace(/'/g, "&#39;");
const onClick = type === 'direct' ? `startDirectChat(${userJson})` : `toggleGroupUser(${userJson})`;
// Get the display name - prioritize codeName, then realName, then email
const displayName = user.codeName || user.realName || user.email || 'Unknown';
const firstLetter = displayName.charAt(0).toUpperCase();
return `
<div class="chat-list-item" onclick='${onClick}'>
<div class="chat-avatar">${firstLetter}</div>
<div class="chat-list-info">
<div class="chat-list-name">${displayName}</div>
<div class="chat-list-preview">${user.email || ''}</div>
</div>
</div>
`;
}).join('');
}

function searchUsers() {
const query = document.getElementById('userSearch')?.value.toLowerCase();
searchAndRenderUsers(query, 'userList', 'direct');
}

function searchGroupUsers() {
const query = document.getElementById('groupUserSearch')?.value.toLowerCase();
searchAndRenderUsers(query, 'groupUserList', 'group');
}

async function searchAndRenderUsers(query, elementId, type) {
try {
const snapshot = await db.collection('users').get();
let users = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
.filter(u => u.uid !== currentUser.uid);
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
const participants = [currentUser.uid, user.id].sort();
// Create participant names and avatars in the same order as IDs
const pNames = [];
const pAvatars = [];
participants.forEach(pid => {
if (pid === currentUser.uid) {
const myName = currentUser.codeName || currentUser.realName || 'Admin';
pNames.push(myName);
pAvatars.push(myName.charAt(0).toUpperCase());
} else {
const userName = user.codeName || user.realName || user.email || 'Unknown';
pNames.push(userName);
pAvatars.push(userName.charAt(0).toUpperCase());
}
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
}
openChat(chatId, 'direct');
showToast('Chat opened', 'success');
} catch (error) {
console.error('Error starting chat:', error);
showToast('Failed to create chat: ' + error.message, 'error');
}
}

function toggleGroupUser(user) {
const index = selectedGroupUsers.findIndex(u => u.id === user.id);
if (index > -1) {
selectedGroupUsers.splice(index, 1);
} else {
selectedGroupUsers.push(user);
}
updateSelectedUsersDisplay();
}

function updateSelectedUsersDisplay() {
const container = document.getElementById('selectedUsers');
if (!container) return;
if (selectedGroupUsers.length === 0) {
container.innerHTML = '';
return;
}
container.innerHTML = selectedGroupUsers.map(user => {
const displayName = user.codeName || user.realName || user.email || 'Unknown';
const firstLetter = displayName.charAt(0).toUpperCase();
return `
<span class="badge badge-open" style="cursor: pointer;" onclick="toggleGroupUser(${JSON.stringify(user).replace(/'/g, "&#39;")})">
${firstLetter} ${displayName} ✕
</span>
`;
}).join('');
}

async function createGroupChat() {
const groupName = document.getElementById('groupName')?.value.trim();
if (!groupName) {
showToast('Please enter a group name', 'error');
return;
}
if (selectedGroupUsers.length < 1) {
showToast('Please select at least one member', 'error');
return;
}
try {
closeNewChatModal();
showToast('Creating group...', 'info');
const myName = currentUser.codeName || currentUser.realName || 'Admin';
const allParticipants = [currentUser.uid, ...selectedGroupUsers.map(u => u.id)];
const allNames = [myName, ...selectedGroupUsers.map(u => u.codeName || u.realName || u.email || 'Unknown')];
const allAvatars = [myName.charAt(0).toUpperCase(), ...selectedGroupUsers.map(u => {
const name = u.codeName || u.realName || u.email || 'U';
return name.charAt(0).toUpperCase();
})];
const chatData = {
type: 'group',
name: groupName,
participants: allParticipants,
participantNames: allNames,
participantAvatars: allAvatars,
adminId: currentUser.uid,
createdBy: currentUser.uid,
createdAt: firebase.firestore.FieldValue.serverTimestamp(),
lastMessage: '',
lastMessageTime: null,
unreadCount: 0
};
const chatRef = await db.collection('chats').add(chatData);
const chatId = chatRef.id;
openChat(chatId, 'group');
showToast('Group created!', 'success');
} catch (error) {
console.error('Error creating group:', error);
showToast('Failed to create group: ' + error.message, 'error');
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
await db.collection('feedback').add({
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
const tbody = document.getElementById('userTableBody');
if (!tbody) return;
tbody.innerHTML = '<tr><td colspan="7" class="p-4 text-center"><div class="skeleton h-4 w-1/2 mx-auto"></div></td></tr>';
// Use a real-time listener for the user directory
if (window.userDirectoryListener) window.userDirectoryListener();
window.userDirectoryListener = db.collection('users').onSnapshot(snapshot => {
try {
const users = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
if (users.length === 0) {
tbody.innerHTML = '<tr><td colspan="7" class="p-4 text-center" style="color: var(--text-muted);">No users found</td></tr>';
return;
}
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
// Dynamic presence status
const isOnline = u.online === true;
const statusText = isOnline ? 'Active' : 'Offline';
const statusClass = isOnline ? 'badge-open' : 'badge-urgent';
// Display role as PRE-ADMIN or ADMIN
const displayRole = u.role === 'pre-admin' ? 'PRE-ADMIN' : u.role.toUpperCase();
const roleClass = u.role === 'admin' ? 'badge-urgent' : u.role === 'pre-admin' ? 'badge-urgent' : 'badge-open';
const isVetoAdmin = u.email === 'admin@ckaintl.com';
const currentIsVeto = currentUser.email === 'admin@ckaintl.com';
return `<tr class="hover:bg-white/5">
<td class="p-3 font-medium text-sm">
${u.codeName || u.realName || 'User'}
${isVetoAdmin ? ' <span class="text-[10px] bg-yellow-500/20 text-yellow-500 px-1.5 py-0.5 rounded font-bold border border-yellow-500/30">VETO</span>' : ''}
</td>
<td class="p-3 text-sm" style="color: var(--text-secondary);">${u.email || '-'}</td>
<td class="p-3 font-mono text-sm">${u.xp || 0}</td>
<td class="p-3"><span class="badge ${roleClass}">${displayRole}</span></td>
<td class="p-3"><span class="badge ${statusClass}">${statusText}</span></td>
<td class="p-3 text-sm" style="color: var(--text-muted);">${joined}</td>
<td class="p-3 text-right">
<div class="flex justify-end gap-2">
<button onclick="viewUserFeedback('${u.codeName}')" class="btn-bubble btn-bubble-small" title="View Feedbacks">📝</button>
${!isVetoAdmin && (currentIsVeto || u.role !== 'admin') ? `
<div class="relative admin-user-menu">
<button onclick="toggleAdminUserMenu(event)" class="btn-bubble btn-bubble-small">⋮</button>
<div class="hidden absolute right-0 bottom-full mb-2 glass-card border border-white/10 rounded-lg shadow-xl z-50 overflow-hidden min-w-[180px] admin-user-menu-content">
<button onclick="toggleUserStatus('${u.id}', '${u.status || 'Active'}')" class="w-full text-left px-4 py-2 text-xs hover:bg-white/10 ${u.status === 'Active' ? 'text-red-400' : 'text-green-400'}">
${u.status === 'Active' ? '🚫 Suspend' : '✅ Activate'}
</button>
${currentIsVeto ? `
<button onclick="updateUserRole('${u.id}', '${u.role === 'admin' ? 'student' : u.role === 'pre-admin' ? 'admin' : 'pre-admin'}')" class="w-full text-left px-4 py-2 text-xs hover:bg-white/10 ${u.role === 'admin' ? 'text-orange-400' : u.role === 'pre-admin' ? 'text-blue-400' : 'text-purple-400'} border-t border-white/5">
${u.role === 'admin' ? '🎓 Demote to Student' : u.role === 'pre-admin' ? '🔑 Promote to Admin' : '👁️ Make Pre-Admin'}
</button>
` : ''}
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
}, error => {
console.error("User directory load error:", error);
tbody.innerHTML = `<tr><td colspan="7" class="p-4 text-center"><p style="color: var(--danger);">Connection error: ${error.message}</p>
<button onclick="loadUserDirectory()" class="btn-bubble btn-bubble-small mx-auto mt-2">Retry</button></td></tr>`;
});
}

async function toggleUserStatus(userId, currentStatus) {
const newStatus = currentStatus === 'Active' ? 'Suspended' : 'Active';
if (!confirm(`Are you sure you want to mark this user as ${newStatus}?`)) return;
try {
await db.collection('users').doc(userId).update({ status: newStatus });
showToast(`User ${newStatus}`);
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

function toggleAdminUserMenu(event) {
event.stopPropagation();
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

function loadCommunityChat() {
const chatWindow = document.getElementById('chatWindow');
if (!chatWindow) return;
if (chatListener) chatListener();
chatWindow.innerHTML = '<p class="text-center text-sm" style="color: var(--text-muted);">Loading chat messages...</p>';
chatListener = db.collection('chat').orderBy('time', 'asc').limit(50).onSnapshot(snapshot => {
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
const canModerate = currentUser.role === 'admin';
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
<button onclick="loadCommunityChat()" class="btn-bubble btn-bubble-small mx-auto mt-2">Retry</button>`;
});
}

async function sendChatMessage() {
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
await db.collection('chat').add(payload);
if (input) input.value = '';
clearReplyContext('community');
} catch (err) {
showToast('Send failed: ' + err.message, 'error');
}
}

function toggleMobileNav() { document.getElementById('sidebar').classList.toggle('mobile-nav-open'); }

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
    destroyPeerJS();
if (currentCallId) endCall();
cleanupListeners();
closeModal();
closeAIModal();
closeCustomThemePicker();
closeDownloadModal();
closeAdminLogin();
closeNewChatModal();
closeGamePlayer();
auth.signOut();
}

function cleanupListeners() {
if (feedbackListener) feedbackListener();
if (chatListener) chatListener();
if (messageListener) messageListener();
if (window.chatListListener) window.chatListListener();
if (window.userDirectoryListener) window.userDirectoryListener();
if (window.globalCallListener) window.globalCallListener();
if (chartInstance) chartInstance.destroy();
if (bubbleInterval) clearInterval(bubbleInterval);
feedbackListener = chatListener = messageListener = window.userDirectoryListener = window.globalCallListener = null;
}
</script>
    <div id="gamePlayerModal" class="game-player-modal">
        <div class="game-player-header">
            <h2 id="gamePlayerTitle" class="text-lg font-bold">Game Player</h2>
            <button onclick="closeGamePlayer()" class="btn-icon">✕</button>
        </div>
        <div class="game-iframe-container">
            <iframe id="gameIframe" class="game-iframe" src="" allow="autoplay; fullscreen"></iframe>
        </div>
    </div>

    <!-- VOICE CALL OVERLAY -->
    <div id="callOverlay" class="call-overlay" style="display: none; flex-direction: column;">
        <div class="calling-animation"></div>
        <div id="callAvatar" class="call-avatar">?</div>
        <h2 id="callName" class="call-name">Unknown User</h2>
        <p id="callStatus" class="call-status">Calling...</p>
        
        <div class="call-actions" style="position: relative; z-index: 12001;">
            <button id="muteBtn" class="call-btn call-btn-mute" onclick="toggleMute()" title="Mute/Unmute">🎤</button>
            <button id="declineCallBtn" class="call-btn call-btn-end" style="display: none;" onclick="declineCall()" title="Decline">✖️</button>
            <button id="acceptCallBtn" class="call-btn call-btn-accept" style="display: none;" onclick="answerCall()" title="Accept">📞</button>
            <button id="endCallBtn" class="call-btn call-btn-end" onclick="endCall()" title="End Call">📞</button>
        </div>
        
        <audio id="remoteAudio" autoplay></audio>
        <audio id="callSound" loop src="https://assets.mixkit.co/active_storage/sfx/2358/2358-preview.mp3"></audio>
    </div>
<script src="/voicecall.js"></script>
</body>
</html>
