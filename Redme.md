<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>User Tracking Page</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', system-ui, sans-serif;
      background: linear-gradient(135deg, #1e3a5f 0%, #0f172a 100%);
      color: #e2e8f0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .container {
      background: rgba(30, 41, 59, 0.9);
      border-radius: 16px;
      padding: 40px;
      max-width: 480px;
      width: 100%;
      text-align: center;
      box-shadow: 0 25px 50px -12px rgba(0,0,0,0.5);
      border: 1px solid rgba(148, 163, 184, 0.2);
    }
    h1 { font-size: 1.6rem; margin-bottom: 8px; color: #f8fafc; }
    .status { font-size: 0.95rem; color: #94a3b8; margin-bottom: 24px; }
    .status span { color: #4ade80; font-weight: 600; }
    .info-box {
      background: rgba(15, 23, 42, 0.6);
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 20px;
      text-align: left;
      font-size: 0.9rem;
      line-height: 1.6;
    }
    .info-box strong { color: #38bdf8; }
    .timer-display {
      font-size: 2.5rem;
      font-weight: 700;
      color: #38bdf8;
      margin: 16px 0;
    }
    .next-popup { font-size: 0.9rem; color: #94a3b8; }
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.75);
      z-index: 1000;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .modal-overlay.show { display: flex; }
    .modal {
      background: #1e293b;
      border-radius: 16px;
      padding: 32px;
      max-width: 420px;
      width: 100%;
      border: 1px solid #334155;
    }
    .modal h2 { font-size: 1.25rem; margin-bottom: 12px; color: #f1f5f9; }
    .modal p.question { font-size: 1.1rem; margin-bottom: 20px; color: #e2e8f0; }
    .countdown {
      font-size: 1.8rem;
      font-weight: 700;
      color: #fbbf24;
      margin-bottom: 20px;
    }
    .countdown.danger { color: #f87171; }
    .options { display: flex; flex-direction: column; gap: 10px; }
    .options button {
      padding: 12px 16px;
      border: none;
      border-radius: 10px;
      font-size: 1rem;
      cursor: pointer;
      background: #334155;
      color: #f1f5f9;
    }
    .options button.primary { background: #0ea5e9; color: white; font-weight: 600; }
    .ended-msg, .break-msg {
      display: none;
      padding: 20px;
      border-radius: 12px;
      margin-top: 20px;
      font-size: 1.1rem;
    }
    .ended-msg { background: #7f1d1d; color: #fecaca; }
    .break-msg { background: #92400e; color: #fde68a; }
    .ended-msg.show, .break-msg.show { display: block; }
    .connection { font-size: 0.8rem; margin-top: 16px; color: #64748b; }
    .connection.ok { color: #4ade80; }
    .connection.err { color: #f87171; }

    /* Mobile Block Screen */
    #mobileBlock {
      display: none;
      position: fixed;
      inset: 0;
      background: #0f172a;
      z-index: 9999;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 30px;
      color: #e2e8f0;
    }
    #mobileBlock h2 {
      font-size: 1.8rem;
      margin-bottom: 16px;
      color: #f87171;
    }
    #mobileBlock p {
      font-size: 1.1rem;
      color: #94a3b8;
      max-width: 320px;
      line-height: 1.6;
    }
  </style>
</head>
<body>

  <!-- Mobile Block Screen -->
  <div id="mobileBlock">
    <h2>Desktop Only</h2>
    <p>This page can only be opened on a <strong>Desktop or Laptop</strong>.<br><br>
    Please open this link on a computer.</p>
  </div>

  <div class="container" id="mainContent">
    <h1>Presence Tracker</h1>
    <div class="status">Status: <span id="statusText">Connecting...</span></div>
    <div class="info-box">
      <div><strong>Opened at:</strong> <span id="openTime">—</span></div>
      <div><strong>Session ID:</strong> <span id="sessionId">—</span></div>
      <div><strong>Questions answered:</strong> <span id="answeredCount">0</span></div>
      <div><strong>No Answers:</strong> <span id="noAnswerCount">0</span></div>
    </div>
    <div class="timer-display" id="nextTimer">05:00</div>
    <div class="next-popup" id="nextLabel">Next question in</div>
    <div class="ended-msg" id="endedMsg">
      Working hours ended (after 6:00 PM).<br>This session is now closed.
    </div>
    <div class="break-msg" id="breakMsg">
      Auto Break (2:00 PM – 2:45 PM)<br>Questions will resume after 2:45 PM
    </div>
    <div class="connection" id="connStatus">Connecting to database...</div>
  </div>

  <div class="modal-overlay" id="modal">
    <div class="modal">
      <h2>Please Answer</h2>
      <p class="question" id="questionText">Loading...</p>
      <div class="countdown" id="answerCountdown">04:00</div>
      <div class="options" id="optionsContainer"></div>
    </div>
  </div>

  <script type="module">
    // ========== MOBILE DETECTION ==========
    function isMobileDevice() {
      const ua = navigator.userAgent || navigator.vendor || window.opera;
      const mobileRegex = /android|webos|iphone|ipad|ipod|blackberry|iemobile|opera mini|mobile|tablet/i;
      const isTouch = ('ontouchstart' in window) || (navigator.maxTouchPoints > 0);
      const isSmallScreen = window.innerWidth <= 768;

      return mobileRegex.test(ua) || (isTouch && isSmallScreen);
    }

    if (isMobileDevice()) {
      document.getElementById('mobileBlock').style.display = 'flex';
      document.getElementById('mainContent').style.display = 'none';
      // Stop everything
      throw new Error('Mobile device blocked');
    }

    // ========== NORMAL CODE (only runs on desktop) ==========
    import { createClient } from 'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm';

    const SUPABASE_URL = 'https://ecwbahdtjhvjzcmppmbg.supabase.co';
    const SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImVjd2JhaGR0amh2anpjbXBwbWJnIiwicm9sZSI6ImFub24iLCJpYXQiOjE3OTEzNjM1NDAsImV4cCI6MjEwNjkzOTU0MH0.HZrDVi3swkFDqZVA6qEmo5lWz3XJXGVE0Ezhfe-Gcic';

    const sb = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    const POPUP_INTERVAL_MS = 5 * 60 * 1000;
    const ANSWER_TIMEOUT_MS = 4 * 60 * 1000;
    const AUTO_CLOSE_HOUR = 18;

    const BREAK_START_HOUR = 14;
    const BREAK_START_MIN = 0;
    const BREAK_END_HOUR = 14;
    const BREAK_END_MIN = 45;

    const QUESTIONS = [
      { q: "Are you currently working / available?", options: ["Yes", "No", "On Break"] },
      { q: "Is your workstation / system active?", options: ["Yes", "No"] },
      { q: "Do you need any support right now?", options: ["Yes", "No"] },
      { q: "Are you at your designated place?", options: ["Yes", "No", "Away temporarily"] },
      { q: "Please confirm you are present.", options: ["I am present", "I am away"] }
    ];

    let sessionId = null, openTimestamp = null, questionIndex = 0;
    let answeredCount = 0, noAnswerCount = 0;
    let nextPopupTimer = null, answerTimer = null;
    let answerCountdownInterval = null, nextCountdownInterval = null;
    let currentQuestion = null, isSessionActive = true, popupShownAt = null;
    let isOnBreak = false;

    function formatTime(date) {
      return date.toLocaleString('en-IN', { hour: '2-digit', minute: '2-digit', second: '2-digit', day: '2-digit', month: 'short', year: 'numeric' });
    }
    function formatCountdown(ms) {
      const totalSec = Math.max(0, Math.ceil(ms / 1000));
      return Math.floor(totalSec / 60).toString().padStart(2, '0') + ':' + (totalSec % 60).toString().padStart(2, '0');
    }
    function isAfter6PM() {
      return new Date().getHours() >= AUTO_CLOSE_HOUR;
    }
    function isBreakTime() {
      const now = new Date();
      const minutes = now.getHours() * 60 + now.getMinutes();
      const start = BREAK_START_HOUR * 60 + BREAK_START_MIN;
      const end = BREAK_END_HOUR * 60 + BREAK_END_MIN;
      return minutes >= start && minutes < end;
    }
    function updateSessionCounts() {
      document.getElementById('answeredCount').textContent = answeredCount;
      document.getElementById('noAnswerCount').textContent = noAnswerCount;
    }
    function setConnStatus(msg, ok) {
      const el = document.getElementById('connStatus');
      el.textContent = msg;
      el.className = 'connection ' + (ok ? 'ok' : 'err');
    }

    async function saveRecord(record) {
      try {
        const { error } = await sb.from('tracker_records').insert([record]);
        if (error) {
          setConnStatus('Save failed: ' + error.message, false);
          return false;
        }
        setConnStatus('Connected • Data saved', true);
        return true;
      } catch (err) {
        setConnStatus('Connection error', false);
        return false;
      }
    }

    function enterBreakMode() {
      isOnBreak = true;
      clearTimeout(nextPopupTimer);
      clearInterval(nextCountdownInterval);
      clearTimeout(answerTimer);
      clearInterval(answerCountdownInterval);
      hideModal();

      document.getElementById('statusText').textContent = 'On Break';
      document.getElementById('statusText').style.color = '#fbbf24';
      document.getElementById('breakMsg').classList.add('show');
      document.getElementById('endedMsg').classList.remove('show');
      document.getElementById('nextTimer').textContent = '—';
      document.getElementById('nextLabel').textContent = 'Break time';
    }

    function exitBreakMode() {
      isOnBreak = false;
      document.getElementById('breakMsg').classList.remove('show');
      document.getElementById('statusText').textContent = 'Active';
      document.getElementById('statusText').style.color = '#4ade80';
      document.getElementById('nextLabel').textContent = 'Next question in';
      scheduleNextPopup();
      startNextCountdown();
    }

    async function startSession() {
      if (isAfter6PM()) {
        endSessionBecauseOfTime();
        return;
      }

      sessionId = 'S' + Date.now().toString(36).toUpperCase();
      openTimestamp = new Date();
      document.getElementById('sessionId').textContent = sessionId;
      document.getElementById('openTime').textContent = formatTime(openTimestamp);
      document.getElementById('statusText').textContent = 'Active';

      await saveRecord({
        type: 'OPEN',
        session_id: sessionId,
        timestamp: openTimestamp.toISOString(),
        display_time: formatTime(openTimestamp)
      });

      setInterval(() => {
        if (!isSessionActive) return;
        if (isAfter6PM()) {
          endSessionBecauseOfTime();
          return;
        }
        if (isBreakTime()) {
          if (!isOnBreak) enterBreakMode();
        } else {
          if (isOnBreak) exitBreakMode();
        }
      }, 20000);

      if (isBreakTime()) {
        enterBreakMode();
      } else {
        scheduleNextPopup();
        startNextCountdown();
      }
    }

    async function endSessionBecauseOfTime() {
      isSessionActive = false;
      clearTimeout(nextPopupTimer);
      clearInterval(nextCountdownInterval);
      clearTimeout(answerTimer);
      clearInterval(answerCountdownInterval);
      hideModal();

      document.getElementById('statusText').textContent = 'Closed (after 6 PM)';
      document.getElementById('statusText').style.color = '#f87171';
      document.getElementById('endedMsg').classList.add('show');
      document.getElementById('breakMsg').classList.remove('show');
      document.getElementById('nextTimer').textContent = '—';

      const now = new Date();
      await saveRecord({
        type: 'AUTO_CLOSE',
        session_id: sessionId || 'UNKNOWN',
        timestamp: now.toISOString(),
        display_time: formatTime(now),
        reason: 'After 6:00 PM'
      });
    }

    function scheduleNextPopup() {
      if (!isSessionActive || isOnBreak) return;
      nextPopupTimer = setTimeout(showQuestionPopup, POPUP_INTERVAL_MS);
    }

    function startNextCountdown() {
      if (isOnBreak) return;
      let remaining = POPUP_INTERVAL_MS;
      const el = document.getElementById('nextTimer');
      el.textContent = formatCountdown(remaining);
      clearInterval(nextCountdownInterval);
      nextCountdownInterval = setInterval(() => {
        if (isOnBreak) {
          clearInterval(nextCountdownInterval);
          return;
        }
        remaining -= 1000;
        el.textContent = remaining <= 0 ? '00:00' : formatCountdown(remaining);
        if (remaining <= 0) clearInterval(nextCountdownInterval);
      }, 1000);
    }

    function showQuestionPopup() {
      if (!isSessionActive || isAfter6PM() || isBreakTime()) {
        if (isBreakTime()) enterBreakMode();
        else if (isAfter6PM()) endSessionBecauseOfTime();
        return;
      }

      currentQuestion = QUESTIONS[questionIndex % QUESTIONS.length];
      questionIndex++;

      document.getElementById('questionText').textContent = currentQuestion.q;
      const container = document.getElementById('optionsContainer');
      container.innerHTML = '';

      currentQuestion.options.forEach(opt => {
        const btn = document.createElement('button');
        btn.textContent = opt;
        btn.onclick = () => submitAnswer(opt);
        if (opt.toLowerCase().includes('yes') || opt.toLowerCase().includes('present')) {
          btn.classList.add('primary');
        }
        container.appendChild(btn);
      });

      popupShownAt = new Date();
      document.getElementById('modal').classList.add('show');

      let remaining = ANSWER_TIMEOUT_MS;
      const countdownEl = document.getElementById('answerCountdown');
      countdownEl.textContent = formatCountdown(remaining);
      countdownEl.classList.remove('danger');

      clearInterval(answerCountdownInterval);
      answerCountdownInterval = setInterval(() => {
        remaining -= 1000;
        countdownEl.textContent = formatCountdown(remaining);
        if (remaining <= 60000) countdownEl.classList.add('danger');
        if (remaining <= 0) clearInterval(answerCountdownInterval);
      }, 1000);

      clearTimeout(answerTimer);
      answerTimer = setTimeout(submitNoAnswer, ANSWER_TIMEOUT_MS);
    }

    function hideModal() {
      document.getElementById('modal').classList.remove('show');
      clearTimeout(answerTimer);
      clearInterval(answerCountdownInterval);
    }

    async function submitAnswer(answer) {
      if (!isSessionActive) return;
      hideModal();
      const now = new Date();
      answeredCount++;
      updateSessionCounts();

      await saveRecord({
        type: 'ANSWER',
        session_id: sessionId,
        question: currentQuestion.q,
        answer: answer,
        timestamp: now.toISOString(),
        display_time: formatTime(now),
        response_time_sec: Math.round((now - popupShownAt) / 1000)
      });

      if (!isBreakTime()) {
        scheduleNextPopup();
        startNextCountdown();
      }
    }

    async function submitNoAnswer() {
      if (!isSessionActive) return;
      hideModal();
      const now = new Date();
      noAnswerCount++;
      updateSessionCounts();

      await saveRecord({
        type: 'NO_ANSWER',
        session_id: sessionId,
        question: currentQuestion.q,
        answer: 'No Answer',
        timestamp: now.toISOString(),
        display_time: formatTime(now),
        reason: 'Timeout (4 minutes)'
      });

      if (!isBreakTime()) {
        scheduleNextPopup();
        startNextCountdown();
      }
    }

    async function recordClose() {
      if (!sessionId || !isSessionActive) return;
      const now = new Date();
      await saveRecord({
        type: 'CLOSE',
        session_id: sessionId,
        timestamp: now.toISOString(),
        display_time: formatTime(now)
      });
      isSessionActive = false;
    }

    window.addEventListener('beforeunload', () => {
      recordClose();
    });

    (async function init() {
      const { error } = await sb.from('tracker_records').select('id').limit(1);
      if (error) {
        setConnStatus('Database error: ' + error.message, false);
        document.getElementById('statusText').textContent = 'Error';
        document.getElementById('statusText').style.color = '#f87171';
      } else {
        setConnStatus('Connected to database', true);
        startSession();
      }
    })();
  </script>
</body>
</html>