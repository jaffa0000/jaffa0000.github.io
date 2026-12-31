chrome.runtime.onMessage.addListener((request, sender, sendResponse) => {
  if (request.type === "RUN_CMD") {
    chrome.runtime.sendNativeMessage(
      "com.lean.bridge",
      { command: request.command },
      (response) => {
        if (chrome.runtime.lastError) {
          sendResponse({ output: "Błąd połączenia z hostem: " + chrome.runtime.lastError.message });
        } else {
          sendResponse(response);
        }
      }
    );
    return true; // utrzymuje otwarty kanał dla odpowiedzi asynchronicznej
  }
});
chrome.runtime.onMessage.addListener((request, sender, sendResponse) => {
  if (request.type === "RUN_CMD" || request.type === "NEW_SESSION" || request.type === "LOG") {
    chrome.runtime.sendNativeMessage(
      "com.lean.bridge",
      request,
      (response) => {
        if (chrome.runtime.lastError) {
          sendResponse({ output: "Błąd połączenia z hostem: " + chrome.runtime.lastError.message });
        } else {
          sendResponse(response);
        }
      }
    );
    return true;
  }
});
