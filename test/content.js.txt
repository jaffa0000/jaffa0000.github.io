if (!window.location.hostname.includes("google.")) {
  throw new Error("Not Google");
}

let autoMode = false;
let lastProcessedCommand = "";
let isBusy = false;
let candidateCommand = "";
let stabilityCounter = 0;
let currentSessionId = "";

// Panel kontrolny w rogu ekranu
const panel = document.createElement("div");
panel.style.cssText = "position:fixed; bottom:20px; right:20px; z-index:99999; background:#1e1e1e; color:#fff; padding:10px; border-radius:8px; font-family:monospace; font-size:12px; box-shadow:0 4px 12px rgba(0,0,0,0.4); width:270px;";
panel.innerHTML = `
  <div><b>Lean 4 Bridge v2.1</b></div>
  <button id="toggleAuto" style="margin-top:5px; padding:4px 8px; cursor:pointer;">Auto-pętla: OFF</button>
  <button id="runNow" style="margin-top:5px; padding:4px 8px; cursor:pointer;">Uruchom ostatni</button>
  <div id="bridgeStatus" style="margin-top:6px; color:#aaa; word-wrap:break-word;">Gotowy.</div>
`;
document.body.appendChild(panel);

function isExtensionValid() {
  return typeof chrome !== "undefined" && chrome.runtime && !!chrome.runtime.id;
}

function generateSessionId() {
  const now = new Date();
  const pad = (n) => String(n).padStart(2, '0');
  return `${now.getFullYear()}-${pad(now.getMonth() + 1)}-${pad(now.getDate())}_${pad(now.getHours())}-${pad(now.getMinutes())}-${pad(now.getSeconds())}`;
}

function remoteLog(text) {
  if (!isExtensionValid()) return;
  if (!currentSessionId) currentSessionId = generateSessionId();
  chrome.runtime.sendMessage({ type: "LOG", session_id: currentSessionId, text: text });
}

document.getElementById("toggleAuto").onclick = () => {
  if (!isExtensionValid()) {
    document.getElementById("bridgeStatus").innerText = "Odśwież stronę (F5) po aktualizacji wtyczki!";
    return;
  }
  autoMode = !autoMode;
  isBusy = false;
  stabilityCounter = 0;
  document.getElementById("toggleAuto").innerText = `Auto-pętla: ${autoMode ? "ON" : "OFF"}`;

  if (autoMode) {
    currentSessionId = generateSessionId();
    chrome.runtime.sendMessage({ type: "NEW_SESSION", session_id: currentSessionId });
    document.getElementById("bridgeStatus").innerText = `Log: session_${currentSessionId}.log`;
  } else {
    document.getElementById("bridgeStatus").innerText = "Zatrzymano.";
  }
};

function getLatestCodeBlock() {
  const codeBlocks = Array.from(document.querySelectorAll('pre code'));
  if (codeBlocks.length === 0) return "";
  return codeBlocks[codeBlocks.length - 1].innerText.trim();
}

function insertTextSafely(inputBox, text) {
  inputBox.focus();
  if (inputBox.tagName === "TEXTAREA") {
    const setter = Object.getOwnPropertyDescriptor(window.HTMLTextAreaElement.prototype, "value").set;
    setter.call(inputBox, text);
    inputBox.dispatchEvent(new Event("input", { bubbles: true }));
    inputBox.dispatchEvent(new Event("change", { bubbles: true }));
  } else {
    inputBox.textContent = text;
    inputBox.dispatchEvent(new InputEvent("input", { bubbles: true, data: text, inputType: "insertText" }));
  }
}

function sendReplyToGoogle(text) {
  const candidates = Array.from(document.querySelectorAll('textarea, [contenteditable="true"]'))
    .filter(el => el.offsetParent !== null && !el.disabled && !el.readOnly);

  const inputBox = candidates[candidates.length - 1];

  if (!inputBox) {
    document.getElementById("bridgeStatus").innerText = "Błąd: Brak pola tekstowego!";
    remoteLog("BŁĄD UI: Nie znaleziono pola tekstowego.");
    isBusy = false;
    return;
  }

  insertTextSafely(inputBox, text);
  document.getElementById("bridgeStatus").innerText = "Wpisano wynik, wysyłam...";

  setTimeout(() => {
    const buttons = Array.from(document.querySelectorAll('button')).filter(b => b.offsetParent !== null);
    const sendBtn = buttons.reverse().find(b => {
      const label = (b.getAttribute('aria-label') || b.innerText || "").toLowerCase();
      return label.includes("wyślij") || label.includes("send") || label.includes("prześlij") || label.includes("submit");
    });

    if (sendBtn && !sendBtn.disabled) {
      sendBtn.click();
      remoteLog("UI -> Wysłano odpowiedź (kliknięto przycisk).");
    } else {
      inputBox.dispatchEvent(new KeyboardEvent("keydown", {
        key: "Enter", code: "Enter", keyCode: 13, which: 13, bubbles: true
      }));
      remoteLog("UI -> Wysłano odpowiedź (Enter).");
    }

    document.getElementById("bridgeStatus").innerText = "Wysłano. Czekam na ruch AI...";
    
    setTimeout(() => {
      isBusy = false;
      stabilityCounter = 0;
    }, 5000);
  }, 1200);
}

function executeCommand(cmd) {
  if (!cmd || isBusy || !isExtensionValid()) return;
  if (!currentSessionId) currentSessionId = generateSessionId();

  // Zatrzymanie pętli, gdy AI wygeneruje słowo DONE
  if (cmd.trim().toUpperCase() === "DONE") {
    autoMode = false;
    isBusy = false;
    lastProcessedCommand = cmd;
    document.getElementById("toggleAuto").innerText = "Auto-pętla: OFF";
    document.getElementById("bridgeStatus").innerText = "Zadanie ukończone (DONE).";
    remoteLog("=== ZADANIE ZAKOŃCZONE PRZEZ AI (DONE) ===");
    return;
  }

  isBusy = true;
  lastProcessedCommand = cmd;
  document.getElementById("bridgeStatus").innerText = "Kompiluję: " + cmd.slice(0, 28) + "...";

  chrome.runtime.sendMessage({ type: "RUN_CMD", command: cmd, session_id: currentSessionId }, (response) => {
    const delaySec = Math.floor(Math.random() * 9) + 8;
    let remaining = delaySec;

    remoteLog(`UI -> Odczekuję ${delaySec}s przed wysłaniem odpowiedzi...`);

    const countdown = setInterval(() => {
      if (!autoMode && remaining > 0) {
        clearInterval(countdown);
        isBusy = false;
        document.getElementById("bridgeStatus").innerText = "Przerwano przez użytkownika.";
        return;
      }

      document.getElementById("bridgeStatus").innerText = `Przerwa anty-bot: ${remaining}s...`;
      remaining--;

      if (remaining < 0) {
        clearInterval(countdown);
        const safeOutput = (response && response.output) ? response.output.slice(0, 8000) : "Brak odpowiedzi z hosta.";
        const reply = "WYNIK Z TERMINALA (cmd.exe):\n" + safeOutput + "\n\nJeśli zadanie wymaga dalszych kroków, podaj kolejną komendę w bloku kodu `cmd`. Jeśli zadanie jest w pełni ukończone lub potrzebujesz mojej decyzji, wpisz w bloku `cmd` wyłącznie słowo: DONE";
        sendReplyToGoogle(reply);
      }
    }, 1000);
  });
}

document.getElementById("runNow").onclick = () => {
  if (!isExtensionValid()) {
    document.getElementById("bridgeStatus").innerText = "Odśwież stronę (F5)!";
    return;
  }
  isBusy = false;
  if (!currentSessionId) currentSessionId = generateSessionId();
  const cmd = getLatestCodeBlock();
  if (cmd) executeCommand(cmd);
  else document.getElementById("bridgeStatus").innerText = "Brak pełnego bloku kodu!";
};

const loopTimer = setInterval(() => {
  if (!isExtensionValid()) {
    clearInterval(loopTimer);
    return;
  }
  if (!autoMode || isBusy) return;

  const currentCode = getLatestCodeBlock();
  if (!currentCode || currentCode === lastProcessedCommand) {
    stabilityCounter = 0;
    return;
  }

  if (currentCode === candidateCommand) {
    stabilityCounter++;
    document.getElementById("bridgeStatus").innerText = `Stabilizacja kodu (${stabilityCounter}/2)...`;
    
    if (stabilityCounter >= 2) {
      stabilityCounter = 0;
      executeCommand(currentCode);
    }
  } else {
    candidateCommand = currentCode;
    stabilityCounter = 1;
    document.getElementById("bridgeStatus").innerText = "AI pisze blok kodu...";
  }
}, 2000);

