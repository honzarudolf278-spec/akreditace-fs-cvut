# Návod: Nastavení Firebase a GitHub Pages

## Co je potřeba
- Google účet (Gmail)
- GitHub účet (zdarma)

---

## KROK 1: Vytvoření Firebase projektu

1. Jdi na **https://console.firebase.google.com/**
2. Přihlas se svým Google účtem
3. Klikni na **"Add project"** (nebo česky "Přidat projekt")
4. Název projektu: `akreditace-fs-cvut` (nebo libovolný)
5. Google Analytics: můžeš vypnout → **Continue**
6. Klikni **"Create project"**

---

## KROK 2: Přidání webové aplikace

1. Na hlavní stránce projektu klikni na ikonu **`</>`** (Web)
2. Přezdívka aplikace: `akreditace-web`
3. **Nezaškrtávej** Firebase Hosting
4. Klikni **"Register app"**
5. Zobrazí se tvůj **firebaseConfig** – zkopíruj ho:

```javascript
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

6. Otevři soubor `js/config.js` a vyplň hodnoty do sekce `FIREBASE_CONFIG`

---

## KROK 3: Nastavení Firestore

1. V levém menu Firebase klikni na **Firestore Database**
2. Klikni **"Create database"**
3. Vyber **"Start in test mode"** (pro začátek)
4. Vyber oblast: **europe-west1** (nebo nejbližší)
5. Klikni **"Enable"**

---

## KROK 4: Nastavení Firebase Storage

1. V levém menu klikni na **Storage**
2. Klikni **"Get started"**
3. Vyber **"Start in test mode"**
4. Oblast: stejná jako Firestore
5. Klikni **"Done"**

---

## KROK 5: Bezpečnostní pravidla (po otestování)

Po prvotním testování doporučuji zpřísnit pravidla.

**Firestore rules** (`Firestore → Rules`):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /plans/{planId} {
      allow read: if true;
      allow write: if true;
    }
  }
}
```

**Storage rules** (`Storage → Rules`):
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /plans/{allPaths=**} {
      allow read: if true;
      allow write: if true;
    }
  }
}
```

---

## KROK 6: Nahrání na GitHub Pages

1. Jdi na **https://github.com/** a vytvoř účet (pokud nemáš)
2. Vytvoř nové **repozitáře**: `+ New repository`
   - Název: `akreditace-fs-cvut`
   - Nastav jako **Public**
3. Stáhni **GitHub Desktop** nebo použij web upload
4. Nahraj do repozitáře VŠECHNY soubory ze složky `web/` včetně `SP_tmp.xlsx`
5. V nastavení repozitáře (`Settings → Pages`):
   - Source: **"Deploy from a branch"**
   - Branch: **main** → **/root**
   - Klikni **Save**
6. Po ~2 minutách bude web dostupný na:
   `https://TVOJE_JMENO.github.io/akreditace-fs-cvut/`

---

## Struktura souborů v repozitáři

```
/
├── index.html          ← přihlašovací stránka
├── dashboard.html      ← pracovní plocha uživatele
├── plans.html          ← publikované plány
├── editor.html         ← editor Excelu
├── SP_tmp.xlsx         ← ŠABLONA (nutno zkopírovat z SP/Source_data/)
├── css/
│   └── style.css
└── js/
    ├── config.js       ← VYPLNIT Firebase config
    ├── auth.js
    ├── excel-processor.js
    ├── firebase-ops.js
    ├── dashboard.js
    ├── plans.js
    └── editor.js
```

---

## Poznámky

- **Heslo** je uloženo v `js/config.js` jako base64 – to je dostačující pro interní nástroj
- **Firebase free tier** (Spark plan) je pro tento rozsah použití zcela zdarma
- Pokud Firebase nenastavíš, aplikace funguje i bez něj – plány se ukládají lokálně v prohlížeči (bez sdílení)
