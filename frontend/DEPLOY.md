# 🚀 Deploy Frontend Brinmalte

Guida per deployare il frontend su DigitalOcean App Platform.

## 📋 Prerequisiti

1. Repository GitHub: [https://github.com/Didap/brinmalte-front.git](https://github.com/Didap/brinmalte-front.git)
2. Account DigitalOcean
3. Backend Strapi già deployato (per l'URL dell'API)

## 🎯 Deploy su DigitalOcean App Platform

### Step 1: Push del Codice su GitHub

Se non hai ancora pushato il codice:

```bash
cd frontend

# Inizializza git (se non già fatto)
git init

# Aggiungi il remote
git remote add origin https://github.com/Didap/brinmalte-front.git

# Aggiungi tutti i file
git add .

# Commit iniziale
git commit -m "Initial commit: Frontend Vue.js 3"

# Push su GitHub
git branch -M main
git push -u origin main
```

### Step 2: Crea App su DigitalOcean

1. Vai su [DigitalOcean App Platform](https://cloud.digitalocean.com/apps)
2. Clicca su **"Create App"**
3. Connetti il repository GitHub `brinmalte-front`
4. Seleziona il branch `main`

### Step 3: Configura il Componente Frontend

1. **Source Directory**: `/` (root del repository)
2. **Build Command**: `npm install && npm run build`
3. **Run Command**: `npm run preview`
4. **HTTP Port**: `4173`
5. **Environment Variables**:
   ```
   NODE_ENV=production
   VITE_API_URL=https://your-backend-url.ondigitalocean.app/api
   ```
   ⚠️ **Importante**: Sostituisci `your-backend-url` con l'URL effettivo del tuo backend Strapi

### Step 4: Configura le Routes

- **Route**: `/` → Frontend Service

### Step 5: Deploy

1. Clicca su **"Review"** per verificare
2. Clicca su **"Create Resources"**
3. Attendi il completamento (5-10 minuti)

### Step 6: Verifica

Dopo il deploy, verifica che:
- Il sito sia accessibile
- Le chiamate API funzionino correttamente
- Le immagini vengano caricate dal backend

## 🔧 Variabili d'Ambiente

### Sviluppo Locale

Crea un file `.env` nella root del frontend:

```env
VITE_API_URL=http://localhost:1337/api
```

### Produzione

Configura su DigitalOcean App Platform:

```env
NODE_ENV=production
VITE_API_URL=https://your-backend-url.ondigitalocean.app/api
```

## 📊 Costi Stimati

- **Basic Plan**: $5/mese
- **Professional Plan**: $12/mese (consigliato per produzione)

## 🔐 Note di Sicurezza

- Non committare mai file `.env` nel repository
- Usa sempre HTTPS in produzione
- Verifica che `VITE_API_URL` punti al backend corretto

## 🐛 Troubleshooting

### Build Fallisce

Controlla i logs su DigitalOcean:
1. Vai su App Platform → La tua app → Runtime Logs
2. Verifica errori di build o dipendenze mancanti

### API non Funziona

1. Verifica che `VITE_API_URL` sia corretto
2. Controlla che il backend sia accessibile
3. Verifica i CORS sul backend Strapi

### Immagini non Caricano

1. Verifica che le immagini siano servite correttamente dal backend
2. Controlla che gli URL delle immagini siano assoluti

## 📚 Risorse

- [DigitalOcean App Platform Docs](https://docs.digitalocean.com/products/app-platform/)
- [Vite Deployment Guide](https://vitejs.dev/guide/static-deploy.html)
- [Vue.js Deployment](https://vuejs.org/guide/scaling-up/deployment.html)

