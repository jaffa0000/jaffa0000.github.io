import sys
import json
import struct
import subprocess
import os
import hashlib
import urllib.request
import urllib.parse
from datetime import datetime

ALLOWED_DIR = os.path.abspath(r"C:\Users\kasia\Documents\Lean\test2")
LOG_DIR = r"C:\lean-bridge\log"
BACKUP_DIR = r"C:\lean-bridge\backups"

os.makedirs(LOG_DIR, exist_ok=True)
os.makedirs(BACKUP_DIR, exist_ok=True)

temp_bat = os.path.join(ALLOWED_DIR, f"_ai_run_{os.getpid()}.bat")

current_log_file = None

def get_log_path(session_id=None):
    global current_log_file
    if session_id:
        return os.path.join(LOG_DIR, f"session_{session_id}.log")
    if not current_log_file:
        ts = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
        current_log_file = os.path.join(LOG_DIR, f"session_{ts}.log")
    return current_log_file

def write_log(text, session_id=None):
    path = get_log_path(session_id)
    ts = datetime.now().strftime("%Y-%m-%d %H:%M:%S.%f")[:-3]
    with open(path, "a", encoding="utf-8") as f:
        f.write(f"[{ts}] {text}\n")

def query_loogle(query):
    clean_q = query.strip().strip('"').strip("'")
    url = f"https://lean-lang.org{urllib.parse.quote(clean_q)}"
    req = urllib.request.Request(url, headers={"User-Agent": "Lean4Bridge/1.0"})
    try:
        with urllib.request.urlopen(req, timeout=20) as resp:
            data = json.loads(resp.read().decode("utf-8"))
        if "error" in data:
            return f"EXIT CODE: 1\nSTDOUT:\n\nSTDERR:\nLOOGLE ERROR: {data['error']}"
        hits = data.get("hits", [])
        if not hits:
            return f"EXIT CODE: 0\nSTDOUT:\nBrak wyników w Loogle dla zapytania: {clean_q}\nSTDERR:\n"
        lines = [f"Wyniki Loogle dla '{clean_q}' (top {min(len(hits), 15)}):"]
        for h in hits[:15]:
            name = h.get("name", "?")
            typ = h.get("type", "").replace("\n", " ")
            mod = h.get("module", "")
            lines.append(f"- {name} : {typ}\n  [import {mod}]")
        return "EXIT CODE: 0\nSTDOUT:\n" + "\n".join(lines) + "\nSTDERR:\n"
    except Exception as e:
        return f"EXIT CODE: 1\nSTDOUT:\n\nSTDERR:\nBłąd połączenia z Loogle: {str(e)}"

def query_leansearch(query):
    clean_q = query.strip().strip('"').strip("'")
    url = "https://leansearch.net"
    payload = json.dumps({"query": [clean_q], "num_results": 10}).encode("utf-8")
    req = urllib.request.Request(
        url,
        data=payload,
        headers={"Content-Type": "application/json", "User-Agent": "Lean4Bridge/1.0"}
    )
    try:
        with urllib.request.urlopen(req, timeout=20) as resp:
            data = json.loads(resp.read().decode("utf-8"))
        results = data[0] if isinstance(data, list) and len(data) > 0 else []
        if not results:
            return f"EXIT CODE: 0\nSTDOUT:\nBrak wyników w LeanSearch dla: {clean_q}\nSTDERR:\n"
        lines = [f"Wyniki LeanSearch dla '{clean_q}':"]
        for item in results[:10]:
            res = item.get("result", item)
            name = ".".join(res.get("name", [])) if isinstance(res.get("name"), list) else res.get("name", "?")
            sig = res.get("signature", "").replace("\n", " ")
            mod = res.get("module_name", "")
            lines.append(f"- {name} : {sig}\n  [import {mod}]")
        return "EXIT CODE: 0\nSTDOUT:\n" + "\n".join(lines) + "\nSTDERR:\n"
    except Exception as e:
        return f"EXIT CODE: 1\nSTDOUT:\n\nSTDERR:\nBłąd połączenia z LeanSearch: {str(e)}"

def take_lean_snapshot():
    snapshot = {}
    for root, dirs, files in os.walk(ALLOWED_DIR):
        dirs[:] = [d for d in dirs if d not in (".lake", ".git", ".vscode")]
        for file in files:
            if file.endswith(".lean"):
                full_path = os.path.join(root, file)
                rel_path = os.path.relpath(full_path, ALLOWED_DIR)
                try:
                    with open(full_path, "rb") as f:
                        content = f.read()
                    file_hash = hashlib.sha256(content).hexdigest()
                    snapshot[rel_path] = (file_hash, content)
                except Exception:
                    pass
    return snapshot

def save_modified_backups(before_snap, after_snap, session_id=None):
    saved_files = []
    restored_files = []
    ts = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")

    for rel_path, (old_hash, old_content) in before_snap.items():
        new_entry = after_snap.get(rel_path)
        full_target = os.path.join(ALLOWED_DIR, rel_path)

        # AUTO-ROLLBACK: Jeśli AI usunęło plik lub wyczyściło go (zostało < 20 bajtów)
        if new_entry is None or len(new_entry[1].strip()) < 20:
            os.makedirs(os.path.dirname(full_target), exist_ok=True)
            with open(full_target, "wb") as f:
                f.write(old_content)
            restored_files.append(rel_path)
            write_log(f"AUTO-ROLLBACK -> Przywrócono {rel_path}, ponieważ AI wyczyściło lub usunęło plik!", session_id)
            continue

        # Standardowy backup przed nadpisaniem niepustą treścią
        if new_entry[0] != old_hash:
            backup_target = os.path.join(BACKUP_DIR, ts, rel_path)
            os.makedirs(os.path.dirname(backup_target), exist_ok=True)
            with open(backup_target, "wb") as f:
                f.write(old_content)
            saved_files.append(rel_path)

    if saved_files:
        write_log(f"BACKUP -> Zabezpieczono poprzednią wersję plików w backups\\{ts}: {', '.join(saved_files)}", session_id)
    return saved_files, restored_files

def is_command_safe(cmd):
    lowered = cmd.lower()
    forbidden_patterns = [
        "cd ..", "cd\\", "cd /", "c:\\", "d:\\", "e:\\",
        "format ", "del /s", "rmdir /s",
        "lake exe cache", "lake update"
    ]
    for pattern in forbidden_patterns:
        if pattern in lowered and ALLOWED_DIR.lower() not in lowered:
            return False, f"Zablokowano niedozwolony wzorzec w komendzie: '{pattern}'."
    if lowered.strip() == "lake build" or ("&& lake build" in lowered and "--no-build" not in lowered):
        return False, "Nie uruchamiaj pełnego 'lake build'. Użyj 'lake env lean NazwaPliku.lean'."
    return True, ""

def get_message():
    raw_length = sys.stdin.buffer.read(4)
    if not raw_length:
        sys.exit(0)
    message_length = struct.unpack('@I', raw_length)[0]
    message = sys.stdin.buffer.read(message_length).decode('utf-8')
    return json.loads(message)

def send_message(message_content):
    encoded_content = json.dumps(message_content).encode('utf-8')
    encoded_length = struct.pack('@I', len(encoded_content))
    sys.stdout.buffer.write(encoded_length)
    sys.stdout.buffer.write(encoded_content)
    sys.stdout.buffer.flush()

while True:
    msg = get_message()
    msg_type = msg.get("type", "CMD")
    session_id = msg.get("session_id")

    if msg_type == "NEW_SESSION":
        write_log("=== ROZPOCZĘTO NOWĄ SESJĘ AUTO-PĘTLI ===", session_id)
        send_message({"status": "ok"})
        continue

    if msg_type == "LOG":
        write_log(msg.get("text", ""), session_id)
        send_message({"status": "ok"})
        continue

    command = msg.get("command", "").strip()
    write_log(f"AI -> CMD: {command}", session_id)

    if command.lower().startswith("loogle "):
        output = query_loogle(command[7:])
        write_log(f"LOOGLE -> AI:\n{output}\n{'-'*50}", session_id)
        send_message({"output": output})
        continue

    if command.lower().startswith("leansearch "):
        output = query_leansearch(command[11:])
        write_log(f"LEANSEARCH -> AI:\n{output}\n{'-'*50}", session_id)
        send_message({"output": output})
        continue

    safe, reason = is_command_safe(command)
    if not safe:
        output = f"EXIT CODE: 1\nSTDOUT:\n\nSTDERR:\nBEZPIECZEŃSTWO: {reason}"
        write_log(f"CMD -> AI (ZABLOKOWANO): {output}", session_id)
        send_message({"output": output})
        continue

    before_snapshot = take_lean_snapshot()
    temp_bat = os.path.join(ALLOWED_DIR, "_ai_run.bat")

    try:
        # Zapisujemy komendę do tymczasowego pliku .bat z wymuszonym UTF-8,
        # dzięki czemu wieloliniowe polecenia i cudzysłowy działają bez błędów cmd.exe!
        with open(temp_bat, "w", encoding="utf-8") as bf:
            bf.write("@echo off\r\n")
            bf.write("chcp 65001 >nul\r\n")
            bf.write(f'cd /d "{ALLOWED_DIR}"\r\n')
            bf.write(command + "\r\n")

        result = subprocess.run(
            f'cmd.exe /c "{temp_bat}"',
            shell=True,
            cwd=ALLOWED_DIR,
            capture_output=True,
            text=True,
            encoding='utf-8',
            errors='replace',
            timeout=180
        )
        output = f"EXIT CODE: {result.returncode}\nSTDOUT:\n{result.stdout}\nSTDERR:\n{result.stderr}"
    except subprocess.TimeoutExpired:
        output = "EXIT CODE: 124\nSTDOUT:\n\nSTDERR:\nTIMEOUT: Polecenie przekroczyło limit 180 sekund."
    except Exception as e:
        output = f"EXIT CODE: 1\nSTDOUT:\n\nSTDERR:\nBŁĄD WYKONANIA: {str(e)}"
    finally:
        if os.path.exists(temp_bat):
            try:
                os.remove(temp_bat)
            except Exception:
                pass

    after_snapshot = take_lean_snapshot()
    backed_up, restored = save_modified_backups(before_snapshot, after_snapshot, session_id)
    if backed_up:
        output += f"\n[SYSTEM BACKUP]: Zapisano kopię zapasową poprzedniej wersji: {', '.join(backed_up)}"
    if restored:
        output += f"\n[AUTO-ROLLBACK]: Zablokowano wyczyszczenie pliku i przywrócono oryginał: {', '.join(restored)}"

    if backed_up:
        output += f"\n[SYSTEM BACKUP]: Zapisano kopię zapasową poprzedniej wersji: {', '.join(backed_up)}"

    # Jeśli uruchomiono kompilator Lean i są błędy lub ostrzeżenia, wymuszamy dalszą pracę
    if "lake env lean" in command.lower() and ("error:" in output.lower() or "warning:" in output.lower()):
        output += "\n[UWAGA KOMPILATORA]: Wykryto błędy (error:) lub ostrzeżenia (warning:). Napraw je przed wpisaniem DONE!"

    write_log(f"CMD -> AI:\n{output}\n{'-'*50}", session_id)
    send_message({"output": output})


