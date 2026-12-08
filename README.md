# 🎮 TelePlay

**Mini App arcade per Telegram con tap-to-earn, giochi, missioni sociali, classifica e interfaccia wallet TON.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Telegram](https://img.shields.io/badge/Telegram_Mini_App-26A5E4?logo=telegram&logoColor=white)
![TON](https://img.shields.io/badge/TON-0098EA?logo=ton&logoColor=white)

> **Stato:** progetto dimostrativo/frontend. Salute, attività e pagamenti blockchain sono simulati nel browser e non richiedono un backend reale.

## ✨ Funzionalità

### 🪙 Tap-to-Earn
- Tocca la moneta per guadagnare TeleCoin.
- Energia limitata con ricarica automatica.
- Moltiplicatore acquistabile con costi progressivi.
- Feedback tattile e animazioni fluttuanti.
- Saldo, energia, moltiplicatore e upgrade salvati nel browser.

### 🕹️ TON Catcher
- Gioco arcade realizzato con Canvas HTML5.
- Raccogli gemme blu ed evita le bombe.
- Controlli touch, mouse e tastiera.
- Vite, punteggio e velocità crescente.
- Miglior punteggio persistente.
- Bonus pari al 50% del punteggio al termine della partita.

### 📋 Missioni sociali
- Missioni per canale, account social e referral.
- Ricompensa una tantum dopo il claim.
- Notifiche toast e link referral personalizzato.

### 🏆 Classifica
- Classifica demo con i primi cinque profili.
- Posizione dell'utente e sistema dei tier.
- Badge verificati nell'interfaccia.

### 💼 Wallet
- Stato connesso/disconnesso nell'interfaccia.
- Indirizzo wallet fittizio di esempio.
- Valore stimato di $TELE e USD.
- Sezione airdrop preparata per future funzionalità.

> Il pulsante wallet **non esegue una vera connessione Tonkeeper/MyTonWallet** e non firma né invia transazioni.

## 🚀 Demo online

La demo è pubblicata tramite GitHub Pages:

**https://muradrulls-sys.github.io/TelePlayGo/**

## 💻 Avvio locale

Non sono necessarie installazioni o build: il progetto è composto da un unico file HTML.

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
Tocca la moneta TON per accumulare TeleCoin. Quando l'energia è esaurita attendi la ricarica o acquista/raccogli eventuali bonus disponibili nell'interfaccia.

### Giochi
Gioca a **TON Catcher**: usa swipe, mouse o frecce per muovere il personaggio. Raccogli gli elementi azzurri e evita le bombe. Al termine ricevi il bonus previsto dal punteggio.

### Compiti
Completa le missioni sociali una volta sola e premi **Claim** per ricevere la ricompensa. Il link referral può essere copiato e condiviso.

### Classifica
Consulta i profili della classifica dimostrativa e la tua posizione simulata.

### Wallet
Visualizza lo stato della demo wallet e il valore stimato. Nessun token reale viene acquistato o trasferito.

## 💾 Persistenza dati

I dati vengono salvati in `localStorage` con la chiave definita dall'applicazione. Le informazioni tipicamente includono:

```js
{
  balance: 500,
  multiplier: 1,
  energy: 1000,
  maxEnergy: 1000,
  upgradeCost: 250,
  highScore: 0,
  walletConnected: false,
  tasksCompleted: {}
}
```

Per reimpostare il gioco: apri gli strumenti sviluppatore del browser, vai alla sezione **Application/Storage**, cancella i dati locali del sito e ricarica la pagina.

## 🗂️ Struttura progetto

```text
TelePlayGo/
├── index.html   # Interfaccia, stili e logica applicativa
└── README.md    # Documentazione del progetto
```

## 🛠️ Stack tecnico

| Tecnologia | Utilizzo |
|---|---|
| HTML5 | Struttura dell'app |
| Tailwind CSS | Utility e layout responsive |
| JavaScript vanilla | Stato, interazioni e logica |
| Canvas API | Rendering di TON Catcher |
| Telegram WebApp SDK | Informazioni utente e temi Telegram |
| Font Awesome | Icone |
| Google Fonts / Outfit | Tipografia |
| localStorage | Persistenza lato browser |

## 🧱 Architettura

Tutto il codice dell'applicazione è contenuto in `index.html`:

```text
<head>
├── Meta viewport e tema
├── Telegram WebApp SDK
├── Tailwind CSS
├── Font Awesome e Google Fonts
└── Stili personalizzati

<body>
├── Header e saldo
├── Viste dell'applicazione
│   ├── Clicca
│   ├── Giochi
│   ├── Compiti
│   ├── Classifica
│   └── Wallet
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
- Nessun dato personale inviato dalla demo.
- I dati vengono conservati soltanto nel browser dell'utente.
- Le missioni, i profili, il wallet e i pagamenti sono contenuti dimostrativi.
- Non inserire seed phrase, chiavi private o credenziali reali nell'app.

## 🧪 Sviluppo

La modifica principale avviene nel file `index.html`. Dopo aver modificato il file:

1. Verifica l'interfaccia in un browser mobile responsive.
2. Testa navigazione, tap, energia e upgrade.
3. Gioca una partita di TON Catcher.
4. Verifica persistenza e reset di `localStorage`.
5. Apri la pagina in Telegram attraverso la Mini App configurata.

## 🗺️ Roadmap

- [ ] Backend per dati e classifiche persistenti
- [ ] Autenticazione Telegram reale
- [ ] Integrazione wallet TON e firma delle transazioni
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