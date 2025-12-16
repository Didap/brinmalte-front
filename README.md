# Brinmalte Frontend

Frontend Vue.js 3 per la piattaforma ecommerce Brinmalte (UI basata su PrimeVue).

## 🚀 Tecnologie

- **Vue.js 3**
- **TypeScript**
- **PrimeVue**
- **Pinia**
- **Vue Router**
- **Axios**

## 🎨 Design

- Colori brand:
  - **Primary**: #e67f20
  - **Secondary**: #423e3d
  - **Background**: #faf8f5
- Tema PrimeVue personalizzato (preset Brinmalte)
- Responsive mobile-first

## 📋 Prerequisiti

- Node.js 18.x – 22.x
- npm o yarn

## 🛠️ Installazione

```bash
# Installa le dipendenze
npm install

# Configura le variabili d'ambiente
# Crea un file .env con:
VITE_API_URL=http://localhost:1337/api

# Avvia il dev server
npm run dev
```

## 📦 Comandi

```bash
# Sviluppo con hot-reload
npm run dev

# Build per produzione
npm run build

# Preview build di produzione
npm run preview

# Type-check
npm run type-check

# Lint
npm run lint
```

## 📁 Struttura

```
src/
├── components/              # Componenti riutilizzabili
│   ├── NavBar.vue          # Barra di navigazione
│   └── ProductCard.vue     # Card prodotto
├── views/                   # Pagine
│   ├── HomeView.vue        # Homepage
│   ├── ProductsView.vue    # Catalogo prodotti
│   ├── ProductDetailView.vue # Dettaglio prodotto
│   └── CartView.vue        # Carrello
├── stores/                  # Pinia stores
│   ├── products.ts         # Gestione prodotti
│   └── cart.ts             # Gestione carrello
├── services/                # Servizi API
│   ├── api.ts              # Configurazione Axios
│   └── strapi.ts           # Servizi Strapi
├── presets/                 # Temi PrimeVue
│   └── brinmalte.ts        # Tema personalizzato
└── router/                  # Routing
    └── index.ts
```

## 🎯 Features

- ✅ Catalogo prodotti con paginazione
- ✅ Dettaglio prodotto con immagini
- ✅ Carrello con persistenza in localStorage
- ✅ Gestione quantità e stock
- ✅ Toast notifications e confirm dialogs
- ✅ Design responsive
- ✅ Tema personalizzato con i colori del brand

## 🔌 Connessione al Backend

Assicurati che:
- Strapi sia in esecuzione su `http://localhost:1337`
- I Content Types (Product, Category) esistano
- I permessi pubblici siano configurati per le API

## 🌐 URLs

- **Frontend (dev)**: `http://localhost:5173`
- **Backend API**: `http://localhost:1337/api`
- **Strapi Admin**: `http://localhost:1337/admin`
