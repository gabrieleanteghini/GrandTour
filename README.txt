# GrandTour — App di turismo e viaggio in Italia

**Progetto Universitario — Mobile Development (Android)**

**Autori:** 
- Gabriele Anteghini (859769)
- Carmine Fortezza (861036)
- Stefano Trotto (851622)

Gruppo: "Quelli della Brianza"

---

## Overview

GrandTour è un'applicazione Android per la scoperta e la pianificazione di viaggi in Italia. L'app permette agli utenti di:
- Cercare e visualizzare destinazioni turistiche
- Consultare informazioni dettagliate su attrazioni, regioni e itinerari
- Salvare le proprie recensioni e viaggi preferiti
- Visualizzare profili personalizzati con la cronologia dei viaggi
- Ricercare per regione, durata, mezzo di trasporto e altre caratteristiche

L'applicazione utilizza **Firebase** (Realtime Database e Storage) per la persistenza dei dati e offre un'interfaccia intuitiva con supporto per diverse modalità di ricerca.

---

## Features Principali

- **Home**: Dashboard principale con accesso rapido alle funzioni principali
- **Ricerca Avanzata**: filtri per regione, durata viaggio, mezzo di trasporto
- **Visualizzazione Dettagli**: informazioni complete su destinazioni e attrazioni
- **Profilo Utente**: gestione profilo, cronologia viaggi, recensioni
- **Scrittura Recensioni**: creazione e modifica di recensioni per le destinazioni visitate
- **Visualizzazione Recensioni**: lettura delle recensioni di altri utenti con controlli di validazione

---

## Stack Tecnologico

- **Linguaggio**: Java 8
- **Android SDK**: minSdk 21, targetSdk 30, compileSdk 30
- **Build System**: Gradle
- **Backend**: Firebase Realtime Database + Firebase Storage
- **UI Framework**: AndroidX, Material Design
- **Dipendenze principali**:
  - AndroidX AppCompat
  - Google Material Design
  - AndroidX Navigation
  - Firebase Authentication
  - Firebase Realtime Database
  - Firebase Storage
  - RecyclerView Flexible Divider

---

## Struttura del Progetto

```
GrandTour-master/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── AndroidManifest.xml
│   │   │   ├── java/com/example/grandtour/  (logica applicazione)
│   │   │   └── res/                         (risorse: layout, drawable, values, menu)
│   │   │       ├── drawable/                (icone e grafiche)
│   │   │       ├── layout/                  (layout XML per UI)
│   │   │       ├── menu/                    (menu e navigation)
│   │   │       ├── values/                  (stringhe, colori, dimensioni)
│   │   │       └── values-night/            (tema dark)
│   │   ├── androidTest/  (test instrumentati)
│   │   └── test/         (unit test)
│   ├── build.gradle      (configurazione build app)
│   ├── proguard-rules.pro (obfuscation rules)
│   └── google-services.json (configurazione Firebase)
├── build.gradle          (configurazione Gradle root)
├── gradle.properties     (proprietà Gradle)
├── settings.gradle       (moduli del progetto)
├── gradlew / gradlew.bat (Gradle wrapper)
└── screenshots/          (screenshot dell'app per Play Store/documentazione)
```

---

## Requisiti

- **Android Studio** versione recente
- **Android SDK** API 30 (target)
- **JDK 8** o superiore
- **Gradle 7.x** (incluso nel wrapper)
- Account **Firebase** configurato e `google-services.json` aggiunto

---

## Setup e Installazione

### 1. Clone del repository
```bash
git clone <repo-url>
cd GrandTour-master
```

### 2. Configurazione Firebase
- Crea un progetto su [Firebase Console](https://console.firebase.google.com)
- Scarica `google-services.json` e collocalo in `app/`
- Abilita Authentication, Realtime Database e Storage nel Firebase Console

### 3. Build e esecuzione
```bash
./gradlew build        # build di debug
./gradlew installDebug # installa su device/emulatore connesso
```

Oppure direttamente da Android Studio:
- Apri il progetto in Android Studio
- Sincronizza Gradle (Build → Make Project)
- Esegui su device/emulatore (Run → Run 'app')

---

## Schermate Principali

L'app contiene i seguenti schermi (vedi cartella `screenshots/`):

- **Home**: Dashboard e accesso rapido
- **Ricerca**: interfaccia completa con filtri (regione, durata, mezzo)
- **Risultati di ricerca**: listing con scroll infinito
- **Dettagli Destinazione**: informazioni complete e pulsanti d'azione
- **Profilo**: dati utente, cronologia viaggi, impostazioni
- **Scrittura Recensione**: form con controlli
- **Visualizzazione Recensioni**: lista con validazioni

---

## Componenti Architetturali

### Activity e Fragment
- **MainActivity**: attività principale che ospita i fragment
- **HomeFragment**: schermata di benvenuto e dashboard
- **SearchFragment**: interfaccia di ricerca avanzata
- **DetailFragment**: visualizzazione dettagli destinazione
- **ProfileFragment**: profilo utente e impostazioni
- **ReviewWriteFragment**: creazione/modifica recensioni
- **ReviewViewFragment**: visualizzazione e gestione recensioni

### Database (Firebase Realtime Database)
Struttura tipica:
```
{
  "destinazioni": { ... },
  "utenti": { ... },
  "recensioni": { ... },
  "itinerari": { ... }
}
```

### Storage (Firebase Storage)
- Immagini di destinazioni: `gs://bucket/destinations/{id}/`
- Foto profilo utenti: `gs://bucket/users/{uid}/`

---

## Configurazione Build

### File: `build.gradle` (app)
- `minSdk 21`: supporto per Android 5.0+
- `targetSdk 30`: ottimizzazione per Android 11
- `compileSdk 30`: compilazione verso Android 11
- View Binding abilitato per type-safety nelle view

### ProGuard
Configurato per obfuscation e ottimizzazione del release build. Vedi `proguard-rules.pro` per esclusioni Firebase.

---

## Testing

- **Unit Test**: `app/src/test/` (JUnit 4)
- **Instrumented Test**: `app/src/androidTest/` (AndroidJUnitRunner)

Esegui test:
```bash
./gradlew test           # unit test
./gradlew connectedAndroidTest  # instrumented test
```

---

## Debug e Logging

L'app utilizza il logging standard di Android (`android.util.Log`). Per visualizzare i log:
```bash
adb logcat | grep GrandTour
```

Oppure utilizza il Logcat viewer in Android Studio.

---

## Deployment

### Debug Build
```bash
./gradlew assembleDebug
```
APK generato: `app/build/outputs/apk/debug/app-debug.apk`

### Release Build
```bash
./gradlew assembleRelease
```
APK generato: `app/build/outputs/apk/release/app-release.apk`

Per il deploy su Google Play Store:
1. Firma il release APK
2. Carica tramite Google Play Console
3. Configura store listing e screenshot

---

## Troubleshooting

### Gradle Sync Failed
- Sincronizza Gradle: File → Sync Now
- Pulisci cache: `./gradlew clean`
- Ricostruisci: `./gradlew build`

### Firebase Configuration
- Verifica che `google-services.json` sia in `app/`
- Controlla le regole di sicurezza in Firebase Console
- Verifica autenticazione e database access

### Errori di Compilazione
- Assicurati di avere JDK 8+ configurato in Android Studio
- Aggiorna Android SDK se necessario
- Rimuovi `.gradle` e `build/` directories e ricostruisci

---

## Contribuire

Per segnalare bug o proporre miglioramenti:
- Apri una issue nel repository
- Crea una branch feature: `git checkout -b feature/your-feature`
- Commit con messaggi chiari
- Apri una pull request

---

## Roadmap / Possibili Estensioni

- Integrazione con mappe (Google Maps API)
- Sistema di notifiche push
- Offline-first sync con Room database
- Condivisione social dei viaggi
- Integrazioni con API di voli/hotel
- Supporto per più lingue (i18n)

---

## Licenza

Questo progetto è fornito per scopi didattici. Aggiungi qui la licenza desiderata se vuoi condividerlo (es. MIT, Apache 2.0).

---

## Contatti

Per domande o chiarimenti:
- **Gabriele Anteghini**: g.anteghini@polimi.it (o simile)
- **Carmine Fortezza**: c.fortezza@polimi.it
- **Stefano Trotto**: s.trotto@polimi.it

Oppure crea una issue nel repository.

---

## Note di Sviluppo

- L'app usa View Binding per accesso type-safe alle view (non usare findViewById direttamente)
- Firebase Realtime Database è configurato con regole di sicurezza di base; aggiornale secondo le tue esigenze
- Le immagini sono caricate su Firebase Storage; assicurati di ottimizzarle prima del caricamento
- I temi (day/night) sono configurati nella cartella `values` e `values-night`

