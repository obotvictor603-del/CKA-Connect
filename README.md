<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0a0a0a">
<meta name="description" content="CKA Connect - Student Portal">
<title>CKA Connect</title>
<!-- PWA Manifest -->
<link rel="manifest" href="data:application/json;base64,eyJuYW1lIjoiQ0tBIENvbm5lY3QiLCJzaG9ydF9uYW1lIjoiQ0tBIiwic3RhcnRfdXJsIjoiLiIsImRpc3BsYXkiOiJzdGFuZGFsb25lIiwiYmFja2dyb3VuZF9jb2xvciI6IiMwYTBhMGEiLCJ0aGVtZV9jb2xvciI6IiMwYTBhMGEiLCJpY29ucyI6W3sic3JjIjoiaHR0cHM6Ly9pLmltZ3VyLmNvbS9OZUowYUlOLnBuZyIsInNpemVzIjoiMTkyeDE5MiIsInR5cGUiOiJpbWFnZS9wbmcifV19">
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore-compat.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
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
[data-theme="custom"] {}
* { font-family: 'Inter', sans-serif; box-sizing: border-box; margin: 0; padding: 0; }
h1, h2, h3, .font-mono { font-family: 'JetBrains Mono', monospace; }
body {
  background-color: var(--bg-primary);
  color: var(--text-primary);
  overflow-x: hidden;
  min-height: 100vh;
  transition: background-color 0.3s ease, color 0.3s ease;
  position: relative;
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
}
.theme-switcher-container {
  position: relative;
  display: inline-block;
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
  cursor: pointer;
  transition: all 0.3s ease;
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
  min-width: 450px;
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
}
.color-spectrum-slider {
  width: 100%;
  height: 16px;
  background: linear-gradient(to bottom, #000000, #ffffff);
  border-radius: 8px;
  margin-bottom: 20px;
  cursor: pointer;
  border: 1px solid var(--border);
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
  padding: 8px 12px;
  border-radius: 6px;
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
  padding: 10px;
  border-radius: 8px;
  border: none;
  font-weight: 500;
  cursor: pointer;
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
}
.btn-neon:hover {
  background: var(--accent-hover);
  transform: translateY(-1px);
}
.btn-danger {
  background: rgba(248, 113, 113, 0.15);
  border: 1px solid var(--danger);
  color: var(--danger);
  border-radius: 8px;
  padding: 8px 16px;
  cursor: pointer;
}
.input-neon {
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  color: var(--text-primary);
  border-radius: 8px;
  padding: 10px 14px;
  width: 100%;
  transition: all 0.2s;
}
.input-neon:focus {
  border-color: var(--accent);
  outline: none;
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
  bottom: 24px;
  right: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  z-index: 999;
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
  transition: all 0.3s ease;
  font-size: 24px;
}
.fab-button:hover {
  transform: translateY(-4px) scale(1.05);
  box-shadow: 0 8px 20px rgba(0,0,0,0.4);
}
.fab-button:hover .sun-icon {
  transform: rotate(360deg);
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
  bottom: 24px;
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
  z-index: 998;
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
}
.admin-password-modal.active, .admin-login-screen.active {
  display: flex;
}
.admin-password-window {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 32px;
  max-width: 400px;
  width: 90%;
  text-align: center;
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
}
.quick-questions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 12px;
  padding: 0 4px;
}
.quick-question-btn {
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  color: var(--text-secondary);
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s;
}
.quick-question-btn:hover {
  background: var(--bg-hover);
  color: var(--text-primary);
  border-color: var(--text-primary);
}
.typing-indicator {
  display: flex;
  gap: 4px;
  padding: 8px 12px;
}
.typing-indicator span {
  width: 8px;
  height: 8px;
  background: var(--text-muted);
  border-radius: 50%;
  animation: typing 1.4s infinite ease-in-out;
}
.typing-indicator span:nth-child(2) { animation-delay: 0.2s; }
.typing-indicator span:nth-child(3) { animation-delay: 0.4s; }
@keyframes typing {
  0%, 60%, 100% { transform: translateY(0); }
  30% { transform: translateY(-4px); }
}
.chat-bubble-user {
  background: var(--accent);
  color: var(--bg-primary);
  border-radius: 16px 16px 4px 16px;
  padding: 12px 16px;
  max-width: 80%;
}
.chat-bubble-other {
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  border-radius: 16px 16px 16px 4px;
  padding: 12px 16px;
  max-width: 80%;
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

/* FIXED: Download Modal Styles */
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
  max-width: 520px;
  width: 100%;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0,0,0,0.5);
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

/* FIXED: PWA Install Prompt Styles */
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
}
</style>
</head>
<body>

<div id="animatedBg" class="animated-bg"></div>
<canvas id="pixelCanvas"></canvas>

<!-- Admin Button -->
<button class="admin-btn" id="adminBtn" onclick="openAdminPasswordModal()" title="Admin Portal">🔐</button>

<!-- Admin Password Modal -->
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

<!-- Admin Login Screen -->
<div class="admin-login-screen" id="adminLoginScreen">
  <div class="w-full max-w-md p-4">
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

<!-- FIXED: Download Modal -->
<div class="download-modal" id="downloadModal">
  <div class="download-window glass-card">
    <h3>📥 Download CKA Connect</h3>
    <p>Get CKA Connect as a native desktop application</p>
    <div class="download-options">
      <button class="download-option-btn primary" onclick="downloadAsPWA()">
        <span class="download-option-icon">🖥️</span>
        <div>
          <div style="font-weight: 600;">Install as Desktop App</div>
          <div style="font-size: 12px; opacity: 0.8; margin-top: 2px;">Recommended • Works offline</div>
        </div>
      </button>
      <button class="download-option-btn" onclick="downloadHTMLFile()">
        <span class="download-option-icon">💾</span>
        <div>
          <div style="font-weight: 600;">Download HTML File</div>
          <div style="font-size: 12px; opacity: 0.8; margin-top: 2px;">Single file • Open in browser</div>
        </div>
      </button>
      <button class="btn-bubble" onclick="closeDownloadModal()" style="margin-top: 8px; width: 100%;">
        Cancel
      </button>
    </div>
    <div class="download-hint">
      💡 <strong>Pro Tip:</strong> For the best desktop experience, use the "Install as Desktop App" option. Your browser will create a native-like window with its own icon in your taskbar/dock!
    </div>
  </div>
</div>

<!-- Floating Action Buttons -->
<div class="floating-actions">
  <div class="theme-switcher-container" style="position: relative;">
    <button class="fab-button" onclick="toggleThemeDropdown()" title="Change Theme" style="background: var(--bg-secondary); color: var(--text-primary);">
      <svg class="sun-icon" style="width: 28px; height: 28px;" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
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
  <button class="fab-button" onclick="openAIModal()" title="AI Assistant" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);">🤖</button>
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

<div id="aiModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4" style="background: rgba(0,0,0,0.8);">
<div class="glass-card w-full max-w-lg h-[70vh] rounded-xl flex flex-col overflow-hidden">
<div class="p-4 border-b flex items-center justify-between" style="border-color: var(--border);">
<div class="flex items-center gap-2">
<div class="w-8 h-8 rounded-full" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); display: flex; align-items: center; justify-content: center; color: white;">🤖</div>
<span class="font-medium font-mono text-sm">AI Assistant</span>
</div>
<button onclick="closeAIModal()" style="color: var(--text-secondary); font-size: 24px;">✕</button>
</div>
<div id="aiChatMessages" class="flex-1 p-4 overflow-y-auto space-y-3"></div>
<div class="p-4 border-t" style="border-color: var(--border);">
<div class="quick-questions" id="quickQuestions"></div>
<div class="flex gap-2">
<input type="text" id="aiInput" placeholder="Ask me anything..." class="input-neon flex-1 px-3 py-2 rounded text-sm" onkeydown="if(event.key==='Enter')sendAIMessage()">
<button onclick="sendAIMessage()" class="btn-bubble btn-bubble-small">➤</button>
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
// PWA Install
let deferredPrompt;
window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e;
  
  // Don't show if already in standalone mode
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

// FIXED: Download Functions
function openDownloadModal() {
  const modal = document.getElementById('downloadModal');
  if (modal) {
    modal.classList.add('active');
    // Prevent body scroll when modal is open
    document.body.style.overflow = 'hidden';
  }
}

function closeDownloadModal() {
  const modal = document.getElementById('downloadModal');
  if (modal) {
    modal.classList.remove('active');
    // Restore body scroll
    document.body.style.overflow = '';
  }
}

// Download as PWA (Native Desktop App)
function downloadAsPWA() {
  // Try to trigger PWA install if available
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
    // Check if it's already installed
    if (window.matchMedia('(display-mode: standalone)').matches) {
      showToast('CKA Connect is already installed as an app! 🚀', 'success');
      closeDownloadModal();
      return;
    }

    // Show detailed instructions for native-like experience
    showToast('Preparing installation guide...', 'info');
    setTimeout(() => {
      alert('🚀 How to get the Native Desktop Experience:\n\n' +
        '1. Look at your browser address bar (top right).\n' +
        '2. Click the "Install" icon (looks like a monitor with an arrow or a "+" sign).\n' +
        '3. Confirm "Install".\n\n' +
        'Alternatively (Chrome/Edge):\n' +
        '• Click the "⋮" or "..." menu\n' +
        '• Select "Install CKA Connect" or "Save and Share > Install..."\n\n' +
        '✨ Once installed, CKA Connect will launch in its own window, just like a native app on your taskbar!');
      closeDownloadModal();
    }, 300);
  }
}

// Download as HTML File
function downloadHTMLFile() {
  try {
    // Get the full HTML content
    const htmlContent = document.documentElement.outerHTML;
    
    // Create a blob with the HTML content
    const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
    
    // Create a download link
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'CKA-Connect-Desktop.html';
    
    // Trigger the download
    document.body.appendChild(a);
    a.click();
    
    // Cleanup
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

// Admin Functions
function openAdminPasswordModal() {
  document.getElementById('adminPasswordModal').classList.add('active');
  document.getElementById('adminPasswordInput').value = '';
  document.getElementById('adminPasswordError').style.display = 'none';
  setTimeout(() => document.getElementById('adminPasswordInput').focus(), 100);
}

function closeAdminPasswordModal() {
  document.getElementById('adminPasswordModal').classList.remove('active');
}

function verifyAdminPassword() {
  const passwordInput = document.getElementById('adminPasswordInput');
  const password = passwordInput?.value;
  const errorElement = document.getElementById('adminPasswordError');
  
  if (password === 'CKAAdmin2024') {
    closeAdminPasswordModal();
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

// 🤖 ENHANCED HYBRID CHATBOT WITH TRAINING DATA
const schoolMetadata = {
  name: "City of Knowledge Academy (CKA)",
  location: "Ijebu Ode, Ogun State, Nigeria",
  contact: {
    phone: ["+234 807 509 3533", "+234 803 322 0021"],
    email: ["info@ckaintl.com", "admissions@ckaintl.com"],
    address: "Kilometre 8, Sagamu-Benin Expressway, Ijebu Ode, Ogun State, Nigeria",
    website: "https://www.ckaintl.com"
  }
};

const chatbotTrainingData = [
  // === CKA INFORMATION ===
  {
    category: "CKA Information",
    intent: "about_cka",
    keywords: ["about cka", "about the school", "city of knowledge academy", "what is cka", "tell me about cka", "school info"],
    answer: "🎓 **City of Knowledge Academy (CKA)** is a co-educational international secondary school located in Ijebu Ode, Ogun State, Nigeria. We focus on academic excellence, cultural values, and leadership development. Our mission is to nurture well-rounded individuals ready to make a positive impact in the world! 🌟",
    personality: "enthusiastic"
  },
  {
    category: "CKA Information",
    intent: "location",
    keywords: ["where is cka", "school location", "address", "ijebu ode", "ogun state", "find the school"],
    answer: `📍 **CKA Location:**\n\nKilometre 8, Sagamu-Benin Expressway,\nIjebu Ode, Ogun State, Nigeria.\n\n🗺️ You can find us on Google Maps by searching "City of Knowledge Academy Ijebu Ode".\n\n📞 Need directions? Call us: ${schoolMetadata.contact.phone[0]}`,
    personality: "helpful"
  },
  {
    category: "CKA Information",
    intent: "admission_process",
    keywords: ["how to apply", "admission", "enroll", "join cka", "application form", "entrance exam", "interview"],
    answer: "📝 **Admission Process at CKA:**\n\n1️⃣ Visit our website: www.ckaintl.com\n2️⃣ Fill out the online application form (or pick one up at our campus/Lagos Liaison Office)\n3️⃣ Take the entrance examination\n4️⃣ Attend a personal interview\n5️⃣ Receive admission decision\n\n✨ Scholarships are available based on academic performance!\n\n📧 Questions? Email: admissions@ckaintl.com",
    personality: "encouraging"
  },
  {
    category: "CKA Information",
    intent: "curriculum",
    keywords: ["curriculum", "british curriculum", "nigerian curriculum", "wasse", "igcse", "cambridge", "exams"],
    answer: "📚 **Our Blended Curriculum:**\n\nCKA offers a unique blend of:\n• Nigerian National Curriculum\n• British National Curriculum\n\n🎯 Students prepare for:\n• WASSCE (West African Senior School Certificate)\n• NECO\n• Cambridge IGCSE examinations\n\nThis dual approach ensures our students excel both locally and internationally! 🌍",
    personality: "proud"
  },
  {
    category: "CKA Information",
    intent: "boarding_facilities",
    keywords: ["boarding", "hostel", "accommodation", "boarding house", "live at school"],
    answer: "🏠 **Boarding Facilities at CKA:**\n\n✅ Purpose-built, separate hostels for boys and girls\n✅ 24-hour security and supervision\n✅ Medical cover and on-site healthcare\n✅ Comfortable, home-away-from-home environment\n✅ Balanced routine of study, rest, and recreation\n\nWe ensure every boarder feels safe, supported, and valued! 💙",
    personality: "caring"
  },
  {
    category: "CKA Information",
    intent: "contact_info",
    keywords: ["contact", "phone", "email", "call", "reach", "get in touch"],
    answer: `📞 **Contact CKA:**\n\n📱 Phone: ${schoolMetadata.contact.phone.join(' | ')}\n📧 Email: ${schoolMetadata.contact.email.join(' | ')}\n🌐 Website: ${schoolMetadata.website}\n📍 Address: ${schoolMetadata.contact.address}\n\nWe're here to help! Don't hesitate to reach out. 😊`,
    personality: "warm"
  },
  
  // === GENERAL KNOWLEDGE - Nigerian History & Geography ===
  {
    category: "General Knowledge",
    intent: "nigerian_independence",
    keywords: ["nigeria independence", "when did nigeria become independent", "october 1", "1960", "british colony"],
    answer: "🇳🇬 **Nigeria's Independence:**\n\nNigeria gained independence from British colonial rule on **October 1, 1960**!\n\n🎉 This day is celebrated annually as Nigeria's Independence Day, marking the birth of our nation as a sovereign state.\n\nFun fact: Nigeria is Africa's most populous country and largest economy! 🌟",
    personality: "patriotic"
  },
  {
    category: "General Knowledge",
    intent: "nigerian_rivers",
    keywords: ["major rivers nigeria", "river niger", "river benue", "lokoja confluence", "two rivers nigeria"],
    answer: "🌊 **Nigeria's Major Rivers:**\n\nThe two major rivers in Nigeria are:\n1️⃣ **River Niger** - West Africa's principal river\n2️⃣ **River Benue** - Niger's largest tributary\n\n🤝 They meet at a famous confluence in **Lokoja**, Kogi State!\n\nThese rivers are vital for transportation, agriculture, and hydroelectric power. 🚤⚡",
    personality: "educational"
  },
  {
    category: "General Knowledge",
    intent: "nigerian_currency",
    keywords: ["nigeria currency", "naira", "money in nigeria", "₦", "kobo"],
    answer: "💰 **Nigeria's Currency:**\n\nThe official currency of Nigeria is the **Naira (₦)**.\n\n🪙 It's subdivided into 100 kobo.\n\n💡 Fun fact: The Naira was introduced in 1973, replacing the Nigerian pound!\n\nNeed to convert currencies? I can help with that too! 😊",
    personality: "friendly"
  },
  
  // === GENERAL KNOWLEDGE - World Geography & History ===
  {
    category: "General Knowledge",
    intent: "largest_continent",
    keywords: ["largest continent", "biggest continent", "asia", "continents by size"],
    answer: "🌏 **World's Largest Continent:**\n\n**Asia** is the largest continent in the world!\n\n📊 By land area: ~44.58 million km²\n👥 By population: Over 4.7 billion people\n\n🗾 It's home to diverse cultures, languages, and the world's highest mountain (Mount Everest)! 🏔️",
    personality: "informative"
  },
  {
    category: "General Knowledge",
    intent: "world_war_2_end",
    keywords: ["world war 2 end", "wwii ended", "1945", "second world war finish"],
    answer: "✌️ **End of World War II:**\n\nWorld War II ended in **1945**.\n\n📅 Key dates:\n• May 8, 1945: VE Day (Victory in Europe)\n• August 15, 1945: VJ Day (Victory over Japan)\n• September 2, 1945: Formal surrender signed\n\n🕊️ This marked the beginning of a new era of peace and international cooperation. 🌍",
    personality: "respectful"
  },
  
  // === SCIENCE ===
  {
    category: "Science",
    intent: "photosynthesis",
    keywords: ["photosynthesis", "how do plants make food", "plant process", "sunlight plants", "chlorophyll"],
    answer: "🌱 **Photosynthesis Explained:**\n\nPhotosynthesis is how green plants make their own food! 🌞\n\n🔄 The Process:\n1. Plants absorb sunlight through chlorophyll\n2. They take in carbon dioxide (CO₂) from air\n3. They absorb water (H₂O) from soil\n4. Using sunlight energy, they create:\n   • Glucose (sugar/food) 🍬\n   • Oxygen (O₂) 🌬️\n\n🌍 This process gives us the oxygen we breathe! Amazing, right? 😊",
    personality: "excited"
  },
  {
    category: "Science",
    intent: "gravity_discovery",
    keywords: ["who discovered gravity", "isaac newton", "law of gravity", "apple story", "universal gravitation"],
    answer: "🍎 **Discovery of Gravity:**\n\n**Sir Isaac Newton** formulated the law of universal gravitation in the 17th century!\n\n📜 The Legend:\nIt's said Newton was inspired when he saw an apple fall from a tree 🍎➡️🌍\n\n🔬 His Law:\nEvery object attracts every other object with a force proportional to their masses and inversely proportional to the square of the distance between them.\n\n🧠 Newton changed how we understand the universe! 🌌",
    personality: "storytelling"
  },
  
  // === CONVERSATIONAL ===
  {
    category: "Conversational",
    intent: "greeting",
    keywords: ["hi", "hello", "hey", "good morning", "good afternoon", "good evening", "greetings"],
    answer: "👋 Hello there! I'm your friendly CKA Connect AI Assistant! 😊\n\nI'm here to help you with:\n🎓 School information\n📚 Admissions & academics\n🏠 Boarding & facilities\n📞 Contact details\n🌍 General knowledge questions\n\nWhat can I help you with today? 💬✨",
    personality: "warm"
  },
  {
    category: "Conversational",
    intent: "who_are_you",
    keywords: ["who are you", "what are you", "your name", "are you human", "ai assistant"],
    answer: "🤖 **About Me:**\n\nI'm your friendly AI assistant for **City of Knowledge Academy**! 🎓\n\n✨ What I can do:\n• Answer questions about CKA\n• Help with admissions info\n• Share general knowledge\n• Provide school contacts\n• Chat about academics & more!\n\n💡 I'm here to make your CKA experience smoother and more enjoyable!\n\nHow can I brighten your day? 😊🌟",
    personality: "friendly"
  },
  {
    category: "Conversational",
    intent: "can_you_help",
    keywords: ["can you help", "help me", "assist", "support", "need help"],
    answer: "🙋‍♀️ **Of course I can help!** That's what I'm here for! 😊\n\nJust tell me what you need:\n🔍 School information?\n📝 Admission guidance?\n📚 Academic questions?\n🌍 General knowledge?\n💬 Or just someone to chat with?\n\nI'm all ears (well, metaphorically 😄). What's on your mind? 💭",
    personality: "enthusiastic"
  },
  {
    category: "Conversational",
    intent: "thanks",
    keywords: ["thank", "thanks", "appreciate", "grateful"],
    answer: "😊 You're very welcome! It's my pleasure to help! 🌟\n\nRemember, I'm always here whenever you need:\n• Quick answers\n• School info\n• Study tips\n• Or just a friendly chat!\n\nIs there anything else I can assist you with today? 💙",
    personality: "grateful"
  },
  {
    category: "Conversational",
    intent: "goodbye",
    keywords: ["bye", "goodbye", "see you", "later", "take care"],
    answer: "👋 Goodbye for now! It was wonderful chatting with you! 😊\n\n✨ Remember:\n• You can always come back anytime\n• I'm here 24/7 to help\n• Have a fantastic day!\n\nTake care and keep shining! 🌟💙 #CKAFamily",
    personality: "warm"
  }
];

const quickQuestions = [
  "About CKA?",
  "How to apply?",
  "School location?",
  "Boarding info?",
  "Contact details?",
  "Curriculum?",
  "Nigeria independence?",
  "What is photosynthesis?"
];

// Personality responses for variety
const personalityResponses = {
  enthusiastic: ["That's a great question! ", "I'd love to help with that! ", "Excellent question! "],
  helpful: ["Let me help you with that. ", "Here's what I found: ", "I can assist with that! "],
  caring: ["I understand, let me explain. ", "That's important, here's the info: ", "I'm here to support you! "],
  warm: ["Happy to share! ", "Great to help! ", "Here you go! "],
  educational: ["Let's learn together! ", "Here's a helpful explanation: ", "Knowledge time! "],
  friendly: ["Sure thing! ", "No problem! ", "Absolutely! "]
};

function getPersonalityPrefix(personality) {
  const options = personalityResponses[personality] || personalityResponses.friendly;
  return options[Math.floor(Math.random() * options.length)];
}

function formatAnswer(answer, personality) {
  const prefix = getPersonalityPrefix(personality);
  return prefix + answer;
}

function findBestAnswer(message) {
  const lowerMessage = message.toLowerCase().trim();
  let bestMatch = null;
  let highestScore = 0;

  chatbotTrainingData.forEach(item => {
    let score = 0;
    item.keywords.forEach(keyword => {
      if (lowerMessage.includes(keyword)) {
        score += keyword.length * 2;
      }
    });
    
    // Bonus for category match
    if (item.category === "CKA Information" && lowerMessage.includes("cka")) {
      score += 10;
    }
    
    if (score > highestScore) {
      highestScore = score;
      bestMatch = item;
    }
  });

  if (highestScore >= 5 && bestMatch) {
    return formatAnswer(bestMatch.answer, bestMatch.personality);
  }

  // Fallback responses with personality
  const fallbacks = [
    {
      answer: "🤔 That's an interesting question! While I don't have that exact info in my database, I'd recommend:\n\n• Checking the CKA website: www.ckaintl.com\n• Contacting admissions: admissions@ckaintl.com\n• Calling: +234 807 509 3533\n\nIs there anything else I can help you with? 😊",
      personality: "helpful"
    },
    {
      answer: "💡 Great question! For detailed information on that topic, I suggest:\n\n1. Visiting the school office\n2. Emailing info@ckaintl.com\n3. Checking the student portal\n\nI'm always learning too! What else can I assist you with? 🌟",
      personality: "encouraging"
    },
    {
      answer: "📚 I'd love to help with that! While I'm still expanding my knowledge on this specific topic, here are some resources:\n\n🌐 CKA Website: www.ckaintl.com\n📧 General: info@ckaintl.com\n📱 Phone: +234 803 322 0021\n\nFeel free to ask me about CKA info, academics, or general knowledge! 😊",
      personality: "warm"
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

function showQuickQuestions() {
  const container = document.getElementById('quickQuestions');
  container.innerHTML = quickQuestions.map(q => 
    `<button class="quick-question-btn" onclick="askQuickQuestion('${q}')">${q}</button>`
  ).join('');
}

function askQuickQuestion(question) {
  document.getElementById('aiInput').value = question;
  sendAIMessage();
}

// AI Modal Functions
function openAIModal() {
  document.getElementById('aiModal').classList.remove('hidden');
  const container = document.getElementById('aiChatMessages');
  if (container.children.length === 0) {
    addChatMessage('👋 Hey there! I\'m your friendly CKA Connect AI Assistant! 😊\n\nI\'m here to help you with:\n🎓 School info & admissions\n📚 Academics & curriculum\n🏠 Boarding & facilities\n📞 Contact details\n🌍 General knowledge questions\n\nTry asking:\n• "Tell me about CKA"\n• "How do I apply?"\n• "When did Nigeria gain independence?"\n\nWhat\'s on your mind? 💬✨', false);
    showQuickQuestions();
  }
}

function closeAIModal() {
  document.getElementById('aiModal').classList.add('hidden');
}

function sendAIMessage() {
  const input = document.getElementById('aiInput');
  const message = input?.value.trim();
  if (!message) return;

  // Add user message
  addChatMessage(message, true);
  input.value = '';

  // Show typing indicator
  showTypingIndicator();

  // Simulate thinking time (more natural variation)
  const thinkingTime = 600 + Math.random() * 900;
  
  setTimeout(() => {
    removeTypingIndicator();
    const response = findBestAnswer(message);
    addChatMessage(response, false);
  }, thinkingTime);
}

// Theme System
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
  const savedTheme = localStorage.getItem('cka-theme');
  if (savedTheme) setTheme(savedTheme);
  initColorPicker();
  
  // Register Service Worker for PWA
  if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('data:text/javascript,' + encodeURIComponent(`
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
  const textSecondary = getLuminance(gradient.colors[0]) > 0.5 ? '#4a4a4a' : '#e0e0e0';
  const textMuted = getLuminance(gradient.colors[0]) > 0.5 ? '#666666' : '#a0a0a0';
  
  const root = document.documentElement;
  root.style.setProperty('--bg-primary', gradient.colors[0]);
  root.style.setProperty('--bg-secondary', gradient.colors[1]);
  root.style.setProperty('--bg-card', adjustColor(gradient.colors[0], 20));
  root.style.setProperty('--bg-hover', adjustColor(gradient.colors[1], -20));
  root.style.setProperty('--text-primary', textColor);
  root.style.setProperty('--text-secondary', textSecondary);
  root.style.setProperty('--text-muted', textMuted);
  root.style.setProperty('--accent', textColor);
  root.style.setProperty('--accent-hover', getLuminance(gradient.colors[0]) > 0.5 ? '#f0f0f0' : '#e0e0e0');
  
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

function addBubbles(colors) {
  document.querySelectorAll('.bubble').forEach(b => b.remove());
  
  for (let i = 0; i < 15; i++) {
    setTimeout(() => {
      createBubble(colors);
    }, i * 500);
  }
  
  setInterval(() => {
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

// Pixel Animation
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

// Firebase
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

let currentUser = { uid: '', email: '', role: 'student', realName: '', codeName: '', xp: 0 };
let isLoginMode = true, isSigningUp = false, isAdminPortal = false;
let adminEmails = ['admin@ckaintl.com'];
let feedbackListener = null, chatListener = null, chartInstance = null;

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
      const userDoc = await db.collection('users').doc(user.uid).get();
      if (userDoc.exists) {
        const data = userDoc.data();
        currentUser = { uid: user.uid, email: user.email, role: data.role || 'student', realName: data.realName || '', codeName: data.codeName || user.email.split('@')[0], xp: data.xp || 0 };
        document.getElementById('adminBtn').classList.add('hidden');
        launchApp();
      } else {
        const role = adminEmails.includes(user.email) ? 'admin' : 'student';
        await db.collection('users').doc(user.uid).set({
          email: user.email, role, realName: user.email.split('@')[0], codeName: user.email.split('@')[0],
          createdAt: firebase.firestore.FieldValue.serverTimestamp(), xp: 0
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
        realName, codeName, email, role, xp: 0,
        createdAt: firebase.firestore.FieldValue.serverTimestamp()
      });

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
  document.getElementById('loginScreen').classList.add('hidden');
  document.getElementById('mainApp').classList.remove('hidden');
  initApp();
}

function initApp() {
  const nav = document.getElementById('sidebarNav');
  const items = currentUser.role === 'admin' ? 
    [
      { id: 'dashboard', label: 'Analytics', emoji: '📊' }, 
      { id: 'manage', label: 'Feedback', emoji: '📝' }, 
      { id: 'community', label: 'Chat', emoji: '💬' },
      { id: 'users', label: 'Users', emoji: '👥' }
    ] :
    [
      { id: 'dashboard', label: 'Dashboard', emoji: '🏠' }, 
      { id: 'feedback', label: 'Submit', emoji: '✍️' }, 
      { id: 'community', label: 'Chat', emoji: '💬' }
    ];

  document.getElementById('sidebarNameBottom').textContent = currentUser.role === 'admin' ? currentUser.realName : currentUser.codeName;
  document.getElementById('sidebarRoleBottom').textContent = currentUser.role.toUpperCase();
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
      closeModal(); closeAIModal(); closeCustomThemePicker(); closeDownloadModal();
      document.querySelectorAll('.theme-dropdown').forEach(d => d.classList.remove('active'));
    }
    if (e.ctrlKey && e.key === 'k' && currentUser.role === 'admin') {
      e.preventDefault();
      renderView('manage');
    }
  });
}

function renderView(viewId) {
  document.querySelectorAll('.nav-btn').forEach(btn => {
    btn.classList.toggle('active', btn.dataset.view === viewId);
  });
  
  const container = document.getElementById('contentContainer');
  container.classList.remove('view-enter');
  void container.offsetWidth;

  if (currentUser.role === 'admin') {
    switch(viewId) {
      case 'dashboard': container.innerHTML = getAdminDashboardHTML(); initAdminChart(); break;
      case 'manage': container.innerHTML = getAdminManageHTML(); loadAdminFeedback(); break;
      case 'community': container.innerHTML = getCommunityHTML(); loadCommunityChat(); break;
      case 'users': container.innerHTML = getAdminUsersHTML(); loadUserDirectory(); break;
      default: container.innerHTML = getAdminDashboardHTML(); initAdminChart();
    }
  } else {
    switch(viewId) {
      case 'dashboard': container.innerHTML = getDashboardHTML(); break;
      case 'feedback': container.innerHTML = getFeedbackHTML(); break;
      case 'community': container.innerHTML = getCommunityHTML(); loadCommunityChat(); break;
      default: container.innerHTML = getDashboardHTML();
    }
  }
  container.classList.add('view-enter');
}

function getDashboardHTML() {
  return `<div><h1 class="text-2xl font-bold font-mono mb-1">Welcome, ${currentUser.codeName} 👋</h1>
  <p class="text-sm mb-6" style="color: var(--text-muted);">System: <span style="color: var(--success);">● Online</span></p>
  <div class="grid sm:grid-cols-2 gap-4 mb-6">
    <div class="glass-card p-4 rounded-xl"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">XP ⭐</p><p class="text-2xl font-bold font-mono">${currentUser.xp || 0}</p></div>
    <div class="glass-card p-4 rounded-xl"><p class="text-xs uppercase tracking-wide mb-1" style="color: var(--text-muted);">Rank 🏆</p><p class="text-2xl font-bold font-mono">#14</p></div>
  </div>
  <div class="glass-card p-4 rounded-xl"><h3 class="font-medium mb-3 font-mono text-sm">Quick Actions</h3>
  <button onclick="renderView('feedback')" class="btn-bubble btn-bubble-primary w-full py-2.5 rounded-full text-sm">✍️ Submit Feedback</button></div></div>`;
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
  <select id="feedbackCategory" class="input-neon p-3 rounded-lg"><option>Academics</option><option>Sports</option><option>Facilities</option><option>Dining</option><option>Other</option></select></div>
  <div><label class="block text-xs font-medium uppercase tracking-wide mb-2" style="color: var(--text-muted);">Message 💬</label>
  <textarea id="feedbackText" rows="4" class="input-neon p-3 rounded-lg" placeholder="Describe your feedback..." required></textarea></div>
  <button type="submit" class="btn-bubble btn-bubble-primary w-full py-2.5 rounded-full text-sm">✓ Submit</button></form></div></div>`;
}

function getCommunityHTML() {
  return `<div class="flex flex-col h-[calc(100vh-140px)]"><h1 class="text-xl font-bold font-mono mb-4">Community 💬</h1>
  <div class="glass-card flex-1 flex flex-col overflow-hidden rounded-xl">
  <div class="p-3 border-b flex items-center gap-2" style="border-color: var(--border);"><span class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></span><span class="text-sm font-medium">#general</span></div>
  <div id="chatWindow" class="flex-1 p-4 overflow-y-auto space-y-3"><p class="text-center text-sm" style="color: var(--text-muted);">Loading...</p></div>
  <div class="p-3 border-t" style="border-color: var(--border);"><div class="flex gap-2">
  <input type="text" id="chatInput" class="input-neon flex-1 px-3 py-2 rounded-full text-sm" placeholder="Type a message..." onkeydown="if(event.key==='Enter')sendChatMessage()">
  <button onclick="sendChatMessage()" class="btn-bubble btn-bubble-small">➤</button></div></div></div></div>`;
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
  const textEl = document.getElementById('feedbackText');
  const categoryEl = document.getElementById('feedbackCategory');
  const text = textEl?.value.trim();
  const category = categoryEl?.value;
  
  if (!text) return showToast('Please enter a message', 'error');
  
  try {
    await db.collection('feedback').add({
      user: currentUser.codeName || 'Anonymous',
      realName: currentUser.realName || 'Anonymous',
      uid: currentUser.uid,
      type: currentFeedbackType,
      category: category || 'General',
      text: text,
      status: 'Open',
      date: firebase.firestore.FieldValue.serverTimestamp(),
      flagged: false
    });
    
    showToast('Submitted successfully');
    if (textEl) textEl.value = '';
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

  feedbackListener = db.collection('feedback').orderBy('date', 'desc').onSnapshot(snapshot => {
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
        <div class="flex items-center gap-2"><span class="emoji">${typeEmoji}</span><span class="font-medium text-sm">${f.user || 'Anonymous'}</span><span class="text-xs ml-2" style="color: var(--text-muted);">• ${f.category || 'General'}</span></div>
        <div class="flex items-center gap-2"><span class="badge ${badgeClass}">${f.status || 'Open'}</span><span class="text-xs" style="color: var(--text-muted);">${timestamp}</span></div>
      </div>
      <p class="text-sm mb-3">${f.text || 'No content'}</p>
      <div class="flex flex-wrap gap-2">
        <button onclick="updateFeedbackStatus('${f.id}', 'Urgent')" class="btn-bubble btn-bubble-small">⚠️ Urgent</button>
        <button onclick="updateFeedbackStatus('${f.id}', 'Resolved')" class="btn-bubble btn-bubble-small">✓ Resolve</button>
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
    
    // Correctly fetch user count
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

  try {
    const snapshot = await db.collection('users').get();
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

      const status = u.status || 'Active';
      const statusClass = status === 'Active' ? 'badge-open' : 'badge-urgent';
      const roleClass = u.role === 'admin' ? 'badge-urgent' : 'badge-open';

      return `<tr class="hover:bg-white/5">
        <td class="p-3 font-medium text-sm">${u.codeName || u.realName || 'User'}</td>
        <td class="p-3 text-sm" style="color: var(--text-secondary);">${u.email || '-'}</td>
        <td class="p-3 font-mono text-sm">${u.xp || 0}</td>
        <td class="p-3"><span class="badge ${roleClass}">${u.role || 'student'}</span></td>
        <td class="p-3"><span class="badge ${statusClass}">${status}</span></td>
        <td class="p-3 text-sm" style="color: var(--text-muted);">${joined}</td>
        <td class="p-3 text-right">
          <div class="flex justify-end gap-2">
            <button onclick="viewUserFeedback('${u.codeName}')" class="btn-bubble btn-bubble-small" title="View Feedbacks">📝</button>
            ${u.role !== 'admin' ? `
              <button onclick="toggleUserStatus('${u.id}', '${status}')" class="btn-bubble btn-bubble-small ${status === 'Active' ? 'text-red-400' : 'text-green-400'}">
                ${status === 'Active' ? '🚫' : '✅'}
              </button>
            ` : ''}
          </div>
        </td>
      </tr>`;
    }).join('');
    
  } catch (error) {
    console.error("User directory load error:", error);
    tbody.innerHTML = `<tr><td colspan="7" class="p-4 text-center"><p style="color: var(--danger);">Error: ${error.message}</p></td></tr>`;
  }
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

      chatWindow.innerHTML = snapshot.docs.map(doc => {
        const msg = doc.data();
        const isMe = msg.uid === currentUser.uid;
        
        let timestamp = '';
        if (msg.time) {
          try {
            const date = msg.time.toDate ? msg.time.toDate() : new Date(msg.time);
            timestamp = typeof dateFns !== 'undefined' ? dateFns.format(date, 'h:mm a') : date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
          } catch (e) {
            console.warn("Date formatting error:", e);
          }
        }

        return `<div class="flex gap-2 ${isMe ? 'justify-end' : ''}">
          ${!isMe ? `<div class="w-8 h-8 rounded-full" style="background: var(--accent); display: flex; align-items: center; justify-content: center; color: var(--bg-primary); font-size: 12px; font-weight: bold;">${(msg.user||'?').charAt(0)}</div>` : ''}
          <div class="${isMe ? 'chat-bubble-user' : 'chat-bubble-other'} p-3">
            ${!isMe ? `<p class="text-xs font-medium mb-0.5">${msg.user || 'Anonymous'}</p>` : ''}
            <p class="text-sm">${msg.text || ''}</p>
            <p class="text-xs opacity-60 mt-1 text-right">${timestamp}</p>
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
    await db.collection('chat').add({
      user: currentUser.codeName, text, time: firebase.firestore.FieldValue.serverTimestamp(), uid: currentUser.uid
    });
    if (input) input.value = '';
  } catch (err) {
    showToast('Send failed: ' + err.message, 'error');
  }
}

function toggleMobileNav() { document.getElementById('sidebar').classList.toggle('mobile-nav-open'); }
function closeModal() { document.getElementById('actionModal').classList.add('hidden'); }
function openAIModal() {
  document.getElementById('aiModal').classList.remove('hidden');
  const container = document.getElementById('aiChatMessages');
  if (container && container.children.length === 0) {
    addChatMessage('👋 Hey there! I\'m your friendly CKA Connect AI Assistant! 😊\n\nI\'m here to help you with:\n🎓 School info & admissions\n📚 Academics & curriculum\n🏠 Boarding & facilities\n📞 Contact details\n🌍 General knowledge questions\n\nTry asking:\n• "Tell me about CKA"\n• "How do I apply?"\n• "When did Nigeria gain independence?"\n\nWhat\'s on your mind? 💬✨', false);
    showQuickQuestions();
  }
}
function closeAIModal() { document.getElementById('aiModal').classList.add('hidden'); }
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
function logout() { cleanupListeners(); auth.signOut(); }
function cleanupListeners() {
  if (feedbackListener) feedbackListener();
  if (chatListener) chatListener();
  if (chartInstance) chartInstance.destroy();
  feedbackListener = chatListener = null;
}
</script>
</body>
</html>
