# 🎮 TelePlay

**Mini App arcade per Telegram con tap-to-earn, premi giornalieri, missioni e saldo Jetton TON.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Telegram](https://img.shields.io/badge/Telegram_Mini_App-26A5E4?logo=telegram&logoColor=white)
![TON](https://img.shields.io/badge/TON-0098EA?logo=ton&logoColor=white)

> **Stato:** i TELE guadagnati nel gioco sono punti demo locali. L'interfaccia legge il saldo Jetton on-chain da TON Testnet tramite TON Connect. Il Jetton TELE (supply prevista: 100.000.000, fissa) non è ancora stato creato: la distribuzione richiede una transazione approvata dal wallet dell'utente; poi il suo master address va inserito in `token-config.js`.

## ✨ Funzionalità

### 🪙 Tap-to-Earn
- Tocca la gemma per guadagnare TELE.
- Energia limitata con ricarica automatica.
- Upgrade acquistabili con costi progressivi.
- Feedback tattile e animazioni fluttuanti.
- Saldo, energia, upgrade e record salvati nel browser.

### 🕹️ Gem Rush
- Raccogli gemme ed evita le bombe.
- Le combo aumentano i punti; la velocità cresce con il punteggio.
- Partite da 20 secondi con tre vite.
- I punti di gioco assegnano soltanto TELE demo.
- Record persistente in `localStorage`.

### 🎁 Bonus e missioni
- Bonus giornaliero con ricompensa crescente per gli accessi consecutivi.
- Missioni locali basate sui tap e sulle partite completate.
- Ricompense TELE ritirabili una volta sola.

### 💼 Saldo Jetton
- Connessione TON Connect limitata a TON Testnet.
- Lettura del saldo on-chain del Jetton TELE configurato.
- La demo non distribuisce token e non firma transazioni di trasferimento.
- Mai inserire seed phrase o chiavi private nell'app.
- Guida nel gioco per wallet Testnet e faucet di TON di prova.

## 🚀 Demo online

La demo è pubblicata tramite GitHub Pages:

**https://muradrulls-sys.github.io/TelePlayGo/**

## 💻 Avvio locale

Non sono necessarie installazioni o build. Servono `index.html`, `token-config.js`, `tonconnect-manifest.json` e l'icona nella cartella principale.

```bash
git clone https://github.com/muradrulls-sys/TelePlayGo.git
cd TelePlayGo
```

Apri `index.html` direttamente nel browser, oppure avvia un server locale:

```bash
python -m http.server 8080
```

Quindi visita:

```text
http://localhost:8080
```

TON Connect richiede il manifest pubblicato su HTTPS: la connessione wallet non funziona aprendo `index.html` come file locale.

## 📱 Configurazione Telegram Mini App

1. Apri **@BotFather** in Telegram.
2. Usa `/newapp` oppure `/myapps` sul bot esistente.
3. Inserisci i dati dell'app:

```text
Nome: TelePlay
Descrizione: Mini-game arcade su Telegram e rete TON
URL: https://muradrulls-sys.github.io/TelePlayGo/
```

4. Salva l'applicazione e verifica il funzionamento dentro Telegram.

> Per pubblicare, GitHub Pages deve essere configurato sul branch `main` dalla cartella `/ (root)` nelle impostazioni del repository.

## 🎮 Utilizzo

### Clicca
Tocca la gemma per accumulare TELE demo. Quando l'energia è esaurita attendi la ricarica.

### Arcade
Gioca a **Gem Rush** per 20 secondi. Tocca le gemme, crea combo consecutive per aumentare il punteggio ed evita le bombe. I punti assegnano TELE demo, non Jetton.

### Missioni e bonus
Ritira il bonus giornaliero e completa le missioni di tap e partite. Le ricompense sono salvate localmente e le missioni si possono reclamare una volta sola.

### Saldo Jetton
Collega un wallet compatibile con TON Testnet per leggere il saldo TELE on-chain. La connessione è di sola lettura: non vengono richieste firme o seed phrase. Dopo aver distribuito il Jetton, inserisci l'indirizzo del suo master contract in `token-config.js`. Il saldo non sarà disponibile finché questo indirizzo non è configurato.

La guida **Come collegare un wallet Testnet** nell'interfaccia apre MyTonWallet e il faucet Testnet. Crea un wallet separato, seleziona Testnet nell'app wallet e poi riconnettilo a TelePlay. I TON del faucet sono solo per test e non hanno valore reale.

## 💾 Persistenza dati

I dati vengono salvati in `localStorage` con la chiave definita dall'applicazione. Le informazioni tipicamente includono:

```js
{
  balance: 500,
  power: 1,
  energy: 1000,
  maxEnergy: 1000,
  best: 120,
  totalTaps: 25,
  games: 3,
  missionClaims: {}
}
```

Per reimpostare il gioco: apri gli strumenti sviluppatore del browser, vai alla sezione **Application/Storage**, cancella i dati locali del sito e ricarica la pagina.

## 🗂️ Struttura progetto

```text
TelePlayGo/
├── index.html                 # Interfaccia e logica applicativa
├── token-config.js            # Indirizzo Jetton master Testnet
├── tonconnect-manifest.json   # Manifest richiesto da TON Connect
├── teleplay-icon.svg          # Icona mostrata dai wallet
└── README.md                  # Documentazione del progetto
```

## 🛠️ Stack tecnico

| Tecnologia | Utilizzo |
|---|---|
| HTML5 | Struttura dell'app |
| JavaScript vanilla | Stato, interazioni e logica |
| HTML/CSS | Interfaccia responsive e gioco arcade |
| Google Fonts | Tipografia |
| localStorage | Persistenza lato browser |

## 🧱 Architettura

La logica è in `index.html`; configurazione Jetton e manifest TON Connect sono file separati:

```text
<head>
├── Meta viewport e tema
├── TON Connect UI
├── Google Fonts
└── Stili personalizzati

<body>
├── Header e saldo
├── Viste dell'applicazione
│   ├── Tap-to-earn
│   ├── Gem Rush
│   └── Missioni
├── Navigazione inferiore
├── Toast notifications
└── Script applicativo
```

## 📱 Compatibilità

- Browser moderni desktop e mobile.
- Telegram WebView su Android e iOS.
- Touch, mouse e tastiera.
- Orientamento verticale ottimizzato.
- Safe area per dispositivi con notch.

## 🔒 Privacy e sicurezza

- Nessun server di progetto incluso.
- I progressi del gioco vengono conservati soltanto nel browser.
- TON Connect espone al wallet l'indirizzo e le richieste di connessione; questa demo non chiede firme.
- Il saldo Jetton è letto da TON Testnet tramite l'API pubblica di TONAPI.
- Missioni e TELE di gioco sono demo; non vengono effettuati pagamenti o trasferimenti.
- Non inserire seed phrase, chiavi private o credenziali reali nell'app.

## 🧪 Sviluppo

La logica principale è in `index.html`; configurazione Jetton e manifest TON Connect sono file separati. Dopo aver modificato i file:

1. Verifica l'interfaccia in un browser mobile responsive.
2. Testa navigazione, tap, energia e upgrade.
3. Gioca una partita di Gem Rush.
4. Verifica persistenza e reset di `localStorage`.
5. Apri la pagina in Telegram attraverso la Mini App configurata.

## 🗺️ Roadmap

- [ ] Backend per dati e classifiche persistenti
- [ ] Autenticazione Telegram reale
- [ ] Distribuzione del Jetton TELE su TON Testnet e configurazione del master address
- [ ] Missioni giornaliere e streak
- [ ] Sistema achievement
- [ ] Profilo utente e lista amici
- [ ] Più giochi arcade
- [ ] Notifiche Telegram
- [ ] Analytics privacy-first

## 🤝 Contribuire

1. Fai un fork del repository.
2. Crea un branch descrittivo:

```bash
git switch -c feature/nome-funzionalita
```

3. Applica le modifiche e testale su desktop e mobile.
4. Apri una Pull Request descrivendo cosa è stato modificato.

Puoi anche aprire una Issue per segnalare bug o proporre miglioramenti.

## 📄 Licenza

Questo repository non contiene una licenza dichiarata nella radice del progetto.

Prima di riutilizzare, distribuire o pubblicare il codice, definisci una licenza appropriata (ad esempio MIT) o contatta l'autore.

## 👤 Autore

**muradrulls-sys**

- GitHub: [@muradrulls-sys](https://github.com/muradrulls-sys)
- Repository: [muradrulls-sys/TelePlayGo](https://github.com/muradrulls-sys/TelePlayGo)

## 💬 Supporto

Per problemi o richieste di funzionalità:

- [Apri una Issue](https://github.com/muradrulls-sys/TelePlayGo/issues)
- Segnala i passaggi per riprodurre il problema
- Indica browser, versione Telegram e modello del dispositivo

**Buon gaming! 🚀**