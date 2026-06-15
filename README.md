# JARVIS - Unified Messaging Edition

Assistente vocale JARVIS (Windows) con un **unico comando di messaggistica
cross-platform** che funziona via TOKEN/API, senza aprire mai un'app o
un sito.

> Forkato dal Mark XXXIX-OR di FatihMakes - questa edizione rimuove TUTTI
> i vecchi comandi di invio messaggi e li sostituisce con un'unica
> dashboard desktop (PyQt6) + notifiche vocali e risposta automatica.

---

## Cosa fa questa edizione

### 1. Comando UNICO: "Jarvis invia un messaggio"
Tutti i vecchi comandi di invio (WhatsApp via pyautogui, Instagram via
browser, Telegram via finestra, ecc.) sono stati **eliminati**.

Al loro posto, dire `"Jarvis invia un messaggio"` apre una **dashboard
desktop** (PyQt6) che permette di:

- selezionare una o piu' **piattaforme** (WhatsApp, Telegram, Discord, Instagram);
- **scansionare** tutte le chat di ogni piattaforma scelta;
- **selezionare** uno o piu' destinatari (lista multi-selezione);
- scrivere il **messaggio**;
- premere INVIA -> il messaggio parte su TUTTI i destinatari selezionati,
  **senza aprire alcuna app o sito**.

La dashboard viene lanciata in un **processo separato** (subprocess)
con un proprio `QApplication` sul main thread Qt: questo elimina il
crash classico `QObject: Cannot create children for a parent that is in
a different thread` che si presentava nelle versioni precedenti quando
veniva chiamata dal worker thread asyncio di JARVIS.

### 2. Notifiche vocali su tutte le piattaforme collegate
JARVIS avvia in background poller event-driven (Telegram) o periodici
(WhatsApp / Discord / Instagram) e quando arriva un messaggio nuovo:

- **dice vocalmente**: "Signore, nuovo messaggio &lt;piattaforma&gt; da &lt;mittente&gt;";
- ricorda il mittente come "ultimo in arrivo" per quella piattaforma.

### 3. Risposta automatica via voce
Dopo aver ricevuto una notifica, dire `"Rispondi con &lt;testo&gt;"` (o
`"Rispondigli &lt;testo&gt;"`, `"Digli &lt;testo&gt;"`) fa partire la risposta
**immediatamente**, sulla stessa piattaforma del messaggio in arrivo,
senza conferme. Sotto il cofano viene chiamato il tool `send_message`
con `receiver` e `platform` precompilati dall'ultimo mittente.

---

## Autenticazione - TUTTO via token / session (no credenziali in chiaro)

Nessuna piattaforma richiede username/password in chiaro. Tutte le
integrazioni usano TOKEN o file di sessione gia' autenticati una
volta sola.

### Discord
- Variabile d'ambiente: `DISCORD_USER_TOKEN`
- E' il token utente (account personale). Si recupera con DevTools
  del browser su `discord.com` (Network -> qualunque richiesta API ->
  header `Authorization`).
- ATTENZIONE: l'uso del token utente come "self-bot" viola i ToS di
  Discord. Usalo a tuo rischio.

### Telegram
- Variabili d'ambiente: `TELEGRAM_API_ID`, `TELEGRAM_API_HASH`
- Vai su https://my.telegram.org -> API development tools per ottenerli.
- Il primo avvio chiede numero + codice di conferma e crea il file
  `~/.jarvis_tg.session` (Telethon / MTProto). Da li' in poi e' tutto
  automatico - lavora come account utente, NON come bot.

### WhatsApp - bridge whatsapp-web.js
- Variabile d'ambiente: `WHATSAPP_BRIDGE_URL` (default
  `http://127.0.0.1:8765`).
- Serve un piccolo server locale che espone `/chats`, `/unread`, `/send`.
  L'implementazione di riferimento usa
  [`whatsapp-web.js`](https://github.com/pedroslopez/whatsapp-web.js)
  con autenticazione persistente: dopo aver scansionato UNA VOLTA il
  QR code, la sessione viene salvata su disco e funziona come "token"
  permanente.
- Vedi sotto: setup del bridge.

### Instagram - instagrapi
- File di sessione: `~/.jarvis_ig.json`
- Generato la prima volta facendo login con `instagrapi` (vedi sotto).
  Da li' in poi e' tutto via sessione (no password).

---

## Setup rapido

### 1. Clona e installa
```bash
git clone <questo repo>
cd jarvis_app
python -m venv .venv
.venv\Scripts\activate     # Windows
pip install -r requirements.txt
playwright install
```

### 2. API keys di base (Gemini + OpenRouter)
Crea/edita `config/api_keys.json`:
```json
{
  "gemini_api_key": "AIza...",
  "openrouter_api_key": "sk-or-..."
}
```

### 3. Variabili d'ambiente per la messaggistica
Crea un file `.env` (oppure imposta nel tuo sistema):
```ini
DISCORD_USER_TOKEN=MTAxxxxxxxxxxxxxxxxx
TELEGRAM_API_ID=1234567
TELEGRAM_API_HASH=abcd1234...
WHATSAPP_BRIDGE_URL=http://127.0.0.1:8765
```

### 4. Bridge WhatsApp (una tantum)
In una cartella separata:
```bash
npm init -y
npm install whatsapp-web.js express qrcode-terminal
```
Crea `wa-bridge.js` con un piccolo server Express che monta
`whatsapp-web.js` (vedi codice di esempio nel repo di
whatsapp-web.js). Avvialo, scansiona il QR la PRIMA volta - le
volte successive partira' gia' loggato.

### 5. Login Instagram (una tantum)
```python
from instagrapi import Client
cl = Client()
cl.login("USERNAME", "PASSWORD")     # solo la prima volta
cl.dump_settings("~/.jarvis_ig.json")
```
Da quel momento JARVIS usera' solo il file `~/.jarvis_ig.json`.

### 6. Avvio
```bash
python main.py
```

---

## Comandi vocali principali

| Comando | Cosa fa |
|---|---|
| `Jarvis invia un messaggio` | Apre la dashboard cross-platform |
| `Jarvis manda un messaggio su Discord a Mario: ciao` | Invio diretto, senza dashboard |
| `Jarvis ho messaggi da leggere?` | Riassume i non letti di tutte le piattaforme |
| `Rispondi con ci sentiamo dopo` | (Dopo notifica) Risponde all'ultimo mittente, stessa piattaforma |

---

## Struttura del progetto (parti chiave)

```
jarvis_app/
  main.py                       # Loop principale + tool dispatcher Gemini Live
  ui.py                         # UI Tkinter + overlay WhatsApp
  actions/
    send_message.py             # Tool 'send_message' (apre dashboard o invia diretto)
    send_dashboard.py           # Dashboard PyQt6 + sender via API/token
                                # Eseguito come subprocess (-m actions.send_dashboard)
    check_messages.py           # gather_unread() + start_notification_pollers()
    message_state.py            # Stato condiviso "ultimo messaggio in arrivo"
    whatsapp_bridge.py          # Wrapper HTTP per il bridge whatsapp-web.js
    ...
```

### Perche' la dashboard gira in subprocess?
PyQt6 vuole il proprio main thread. JARVIS gira il loop Gemini Live
in un asyncio task su un thread separato dal `Tk.mainloop()`. Aprire
una `QApplication` da quel worker thread causava il crash:

```
QObject: Cannot create children for a parent that is in a different thread.
```

La soluzione adottata e' avviare la dashboard con
`subprocess.Popen([python, '-m', 'actions.send_dashboard'])`. Il
processo figlio ha un suo main thread, una sua `QApplication`, e
quando l'utente chiude la finestra esce - senza toccare il processo
JARVIS.

---

## Limitazioni note

- **Discord user token**: viola i ToS Discord. Account a rischio ban.
- **WhatsApp**: richiede un bridge locale `whatsapp-web.js` attivo. Se
  il bridge non e' raggiungibile, lo scan e l'invio WhatsApp tornano
  errore (ma la dashboard non crasha).
- **Instagram**: l'account potrebbe richiedere 2FA/verifica al primo
  login `instagrapi`.
- **OS**: codice testato su Windows 10/11. Le azioni di sistema legacy
  (pywin32 / pycaw / win10toast) non funzionano su Linux/macOS, ma la
  parte di messaggistica e' OS-agnostic.

---

## Licenza

Uso personale e non commerciale.
Licenza originale del progetto: Creative Commons BY-NC 4.0.
