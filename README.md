# HIIT Timer per Android

La web app HIIT Timer (piani, coach, programma, voce, vibrazione) impacchettata come app Android con Capacitor.
Rispetto alla versione web, qui funzionano: voce di Android, schermo sempre acceso, timer a schermo spento
(servizio in primo piano con notifica), vibrazione, salvataggio della copia dei dati e font incorporati (niente rete).

## Costruire l'APK senza installare nulla (GitHub Actions)

1. Crea un repository su GitHub (privato va bene) e carica il contenuto di questa cartella:
   ```
   git init && git add . && git commit -m "HIIT Timer"
   git branch -M main
   git remote add origin <URL-del-tuo-repository>
   git push -u origin main
   ```
2. Su GitHub apri la scheda **Actions**, scegli **Build APK**. Parte da solo a ogni push; puoi anche premere **Run workflow**.
3. A fine lavoro (circa 5-10 minuti) apri l'esecuzione e scarica l'allegato **hiit-timer-apk**: dentro c'è `app-debug.apk`.

## Installare sul telefono

1. Copia `app-debug.apk` sul telefono e aprilo.
2. Android chiederà di consentire l'installazione da questa fonte: accetta.
3. Al primo allenamento consenti le **notifiche**: servono per tenere vivo il timer a schermo spento.
4. Per sicurezza, in Impostazioni di Android, Batteria, HIIT Timer, scegli **Nessuna restrizione**.

## Portare i dati dalla versione web

Nella versione web: Impostazioni, Dati, **Salva copia dei dati**. Nell'app: Impostazioni, Dati,
**Carica copia** (o incolla il testo e tocca **Importa dal testo**). I dati della web app sono nel browser e non passano da soli.

## Costruire in locale (alternativa)

Servono Node 22, JDK 21 e Android Studio.
```
npm ci
npx cap sync android
npx cap open android      # poi Build, Build APK
```

## Aggiornare l'app

La parte web è in `www/index.html` (con i font in `www/fonts`). Dopo ogni modifica:
```
npx cap sync android
```
e ricostruisci l'APK.

## Cosa c'è dentro

- `www/`: la web app (HTML, JavaScript e font).
- `android/`: progetto Android generato da Capacitor, con manifest, icona arancione, schermata di avvio e icona di notifica.
- `capacitor.config.json`: nome dell'app (HIIT Timer) e identificativo `it.hiittimer.app`.
- Plugin: KeepAwake, TextToSpeech, Haptics, Filesystem, Share e il servizio in primo piano di Capawesome (tipo mediaPlayback).
- `.github/workflows/android.yml`: costruzione automatica dell'APK di prova.

## Stato dei test

Provato: la logica della web app e i percorsi nativi (voce, vibrazione, schermo acceso, servizio, esportazione) con un Capacitor simulato.
Non ancora provato: la compilazione con Gradle e l'esecuzione su un telefono vero. Se la prima build su GitHub segnala errori,
copia il testo del log e inviamelo: sono correzioni rapide.
