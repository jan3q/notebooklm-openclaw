# NotebookLM CLI na VPS z OpenClaw — Szybki poradnik

Instalacja `notebooklm-mcp-cli` na serwerze VPS (Ubuntu/Debian) z obsługą sesji przez wirtualny ekran.

---
Wideo instrukcja:
https://youtu.be/2yy1rhg7OSo
---

**Ze względów bezpieczeństwa polecam NIE logować się na główne konto Google.**

## 1. Zależności systemowe

```bash
sudo apt update
sudo apt install -y xvfb x11vnc xauth \
  libnss3 libatk-bridge2.0-0 libdrm2 libxkbcommon0 \
  libxcomposite1 libxdamage1 libxrandr2 libgbm1 \
  libasound2 libpango-1.0-0 fonts-liberation xdg-utils
```

`xvfb` — wirtualny ekran, `x11vnc` — serwer VNC, reszta to zależności Chromium.

---

## 2. Instalacja `uv` i CLI

```bash
# Instalacja uv (menedżer pakietów Python)
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

# Instalacja CLI
uv tool install notebooklm-mcp-cli

# Sprawdzenie
nlm --version
```

---

## 3. Instalacja Playwright i Chromium

```bash
bun add playwright
bunx playwright install chromium
```

Playwright to silnik przeglądarki sterowany przez kod — używany do logowania i sesji NotebookLM.

---

## 4. Uruchomienie wirtualnego ekranu i VNC

Wykonaj za każdym razem po restarcie VPS:

```bash
# Wirtualny ekran w pamięci
Xvfb :99 -screen 0 1280x720x24 &
export DISPLAY=:99

# Serwer VNC — -forever zapobiega wyłączeniu po rozłączeniu
DISPLAY=:99 x11vnc -display :99 -nopw -forever -bg -rfbport 5900
```

Sprawdzenie czy oba działają:

```bash
ps aux | grep Xvfb
ps aux | grep x11vnc
```

---

## 5. Tunel SSH i połączenie VNC (na lokalnym PC)

Otwórz terminal na **swoim komputerze** i zostaw to okno otwarte:

```bash
ssh -L 5900:localhost:5900 -N user@TWOJ_IP_VPS
```

Następnie otwórz **RealVNC Viewer** (pobierz z https://www.realvnc.com) i połącz się z:
```
localhost:5900
```
Zobaczysz czarny pulpit — to wirtualny ekran VPS.

---

## 6. Pierwsze logowanie

Na VPS (w osobnym terminalu SSH):

```bash
DISPLAY=:99 nlm login
```

W oknie VNC otworzy się Chrome. Zaloguj się do Google. Sesja zostaje zapisana na dysku.

Sprawdzenie czy logowanie się powiodło:

```bash
nlm login --check
```

Powinien pokazać Twój adres e-mail.

---

## 7. Instalacja skilla dla OpenClaw

To kluczowe aby Agent wiedział jak korzystać z CLI.

```
nlm skill install openclaw
```

## 8. Test działania

1. Zapytaj Agenta OpenClaw jakie notebooki widzi.
2. Poproś o stworzenie nowego i research źródeł
3. Wygeneruj podsumowanie audio
