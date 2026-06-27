# 🎮 TelePlay - Telegram Mini App Game

Una **Telegram Mini App** completa e moderna per gaming, tap-to-earn e arcade con integrazione TON wallet.

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Version](https://img.shields.io/badge/version-1.0.0-blue) ![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Caratteristiche Principali

### 🎯 Tap-to-Earn
- **Click sulla moneta TON** per guadagnare TeleCoins
- **Sistema energia** con ricarica automatica (+3/s)
- **Upgrade dinamici** del moltiplicatore con costi esponenziali
- **Animazioni fluttuanti** per ogni tap con haptic feedback

### 🕹️ TON Catcher Arcade
- **Gioco in tempo reale** con Canvas HTML5
- **Meccanica**: Raccogli monete azzurre, evita le bombe
- **Controlli**: Touch/Mouse/Tastiera
- **Difficoltà scalante** basata sul punteggio
- **Sistema vite** con game over screen
- **High score tracking** persistente

### 📋 Social Tasks (Compiti)
- Missioni pre-configure con ricompense
- Telegram Channel, Follow X, Referral
- Sistema claim con toast notifications
- Link referral personalizzato

### 🏆 Global Leaderboard
- Classifica mock con top 5 player
- Rank in tempo reale dell'utente
- Tier system e badge verificati

### 💼 TON Wallet Integration
- Connetti/Disconnetti wallet
- Visualizzazione indirizzo pubblico
- Stima valore token reale-time ($TELE)
- Airdrop placeholder (fine stagione)

### 📱 Mobile-First Design
- Fullscreen responsivo
- Telegram WebApp SDK integration
- Haptic feedback (vibrazione)
- Safe area support
- Zero scrollbar (custom)

---

## 🚀 Quick Start

### Browser Locale
```bash
1. Clona il repo: git clone https://github.com/muradrulls-sys/TelePlayGo.git
2. Apri index.html nel browser
3. Inizia a cliccare! 🎯
```

### GitHub Pages (Online) 🌐
```
https://muradrulls-sys.github.io/TelePlayGo/
```
**Accedi direttamente dal link sopra - nessun deployment necessario!**

### Telegram Mini App (Produzione)
Richiedi a Telegram il linking della mini app attraverso BotFather:
```
/newapp
Nome: TelePlay
URL: https://muradrulls-sys.github.io/TelePlayGo/
```

---

## 🎮 Come Giocare

### Tab 1: **Clicca** 🖱️
- Tocca la moneta azzurra grande
- Guadagna +1 TeleCoins per tap (aumentabile con upgrade)
- L'energia si ricarica da sola ogni 3 secondi
- Usa i TeleCoins per potenziare il moltiplicatore

### Tab 2: **Giochi** 🎯
- **TON Catcher**: Prendi le gemme, evita le bombe
- Aumenta il punteggio = aumenta la velocità
- Finisci il gioco e ricevi il 50% del punteggio come bonus
- Competi per il high score

### Tab 3: **Compiti** 📝
- Completa 3 missioni sociali (una volta sola)
- Ricevi ricompense istantanee (+10k, +5k, +25k TC)
- Copia il link referral e condividi con amici
- Guadagna il 10% sui click degli amici

### Tab 4: **Classifica** 🏅
- Vedi i top 5 player mondiali
- Scopri il tuo rank e il tuo tier
- La classifica si aggiorna in tempo reale

### Tab 5: **Wallet** 💳
- Connetti un wallet TON (Tonkeeper, MyTonWallet)
- Visualizza il controvalore stimato in $TELE e USD
- Airdrop ufficiale disponibile a fine stagione

---

## 💾 Dati Persistenti

Tutti i dati vengono salvati automaticamente in **localStorage**:
```javascript
{
  balance: 500,           // Saldo TeleCoins
  multiplier: 1,          // Moltiplicatore tap
  energy: 1000,           // Energia corrente
  highScore: 0,           // Miglior punteggio arcade
  walletConnected: false, // Stato wallet
  tasksCompleted: {...}   // Compiti completati
}
```

**Svuota i dati**: Apri DevTools (F12) → Application → Clear All → Ricarica

---

## 🛠️ Stack Tecnologico

| Tecnologia | Uso |
|-----------|-----|
| **HTML5** | Struttura markup |
| **Tailwind CSS** | Styling utility-first |
| **Vanilla JavaScript** | Logica core + game engine |
| **Canvas API** | Rendering gioco arcade |
| **Telegram WebApp SDK** | Integrazione mini app |
| **FontAwesome 6.4** | Icone vettoriali |

---

## 📊 Architettura del Codice

```
index.html
├── HEAD (Meta, SDK, CSS)
├── BODY
│   ├── Sandbox Banner (prova mode)
│   ├── Header (User Info + Balance)
│   ├── Main Container
│   │   ├── View 1: Tap-to-Earn
│   │   ├── View 2: Arcade Games
│   │   ├── View 3: Social Tasks
│   │   ├── View 4: Leaderboard
│   │   └── View 5: Wallet
│   ├── Toast Notifications
│   ├── Navigation Bar (Bottom)
│   └── SCRIPT (Game Logic)
```

### State Management
```javascript
const DEFAULT_STATE = {
  balance,        // Numero principale
  multiplier,     // Fattore moltiplicatore
  energy,         // Risorsa limitata
  maxEnergy,      // Capacità massima
  upgradeCost,    // Costo dinamico
  highScore,      // Persistente
  walletConnected,// Boolean
  tasksCompleted  // Object flags
};
```

---

## 🎨 Design System

### Colori
- **Primario TON**: `#0098ea` (azzurro TON)
- **Background**: `#0b141a` (deep navy)
- **Border**: `#23394f` (muted blue-gray)
- **Success**: `#22c55e` (green)
- **Error**: `#ef4444` (red)

### Tipografia
```css
font-family: 'Outfit', sans-serif;
weights: 300, 400, 600, 700, 800;
```

### Animazioni
- **Tap Bubbles**: `cubic-bezier(0.18, 0.89, 0.32, 1.28)` - snappy
- **Pulse Soft**: 2s infinite ease-in-out
- **Float & Fade**: 0.8s per bubble

---

## 🔧 Performance Optimization

✅ **Debounced energy regen** - `setInterval` ogni 1s  
✅ **Lazy canvas rendering** - Solo items attivi  
✅ **Passive event listeners** - Touch ottimizzato  
✅ **Hardware-accelerated blur** - `backdrop-filter` su GPU  
✅ **No heavy DOM queries** - Elementi cached  
✅ **Minimal repaints** - Intelligente state sync  

---

## 🌐 Browser Support

| Browser | Versione | Status |
|---------|----------|--------|
| **Chrome** | 90+ | ✅ Full Support |
| **Firefox** | 88+ | ✅ Full Support |
| **Safari** | 14+ | ✅ Full Support |
| **Telegram** | Any | ✅ Optimized |
| **Mobile** | iOS 12+ | ✅ Full Touch Support |

---

## 📝 Configurazione Telegram

### Per integrazione BotFather:
```
Nome Mini App: TelePlay
URL: https://muradrulls-sys.github.io/TelePlayGo/
Descrizione: Gaming Platform su TON Network
```

---

## 🚀 Future Roadmap

- [ ] **Backend API** - Multiplayer leaderboard real-time
- [ ] **TON Transactions** - Veri pagamenti blockchain
- [ ] **More Games** - TON Lander 3D, Asteroid Shooter
- [ ] **Daily Quest** - Missioni giornaliere
- [ ] **Achievement System** - Badge e trofei
- [ ] **Push Notifications** - Telegram Bot alerts
- [ ] **Analytics** - Engagement tracking
- [ ] **Social Features** - Friends list, gifting

---

## 📜 License

MIT © 2026 **muradrulls-sys**

---

## 👨‍💻 Author

**muradrulls-sys** - Telegram Mini App Developer  
🔗 GitHub: [@muradrulls-sys](https://github.com/muradrulls-sys)

---

## 💬 Supporto & Feedback

📧 Apri una **Issue** nel repo  
💡 Suggerisci miglioramenti con **Discussions**

---

**Buon gaming! 🚀🎮**