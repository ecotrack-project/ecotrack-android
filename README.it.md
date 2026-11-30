[English](README.md) | Italiano

# EcoTrack – Android

App Android EcoTrack, per trovare i cestini dei rifiuti intorno a te.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?logo=googlemaps&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-48B983)
![MVVM](https://img.shields.io/badge/MVVM-555555)

**Autori:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani)), Salvatore Gesualdo ([@salvatoregesualdo](https://github.com/salvatoregesualdo)), Gledjan Meta ([@GledianMeta](https://github.com/GledianMeta)), Pietro Pappalepore ([@Darkheart298](https://github.com/Darkheart298))

**Periodo:** novembre 2024 – gennaio 2025

## Contesto

Progetto sviluppato in team per il corso **Software Architecture and Pattern Design**. EcoTrack è formato da una web app per gli operatori della raccolta e da un'app Android per gli utenti.

## Funzionalità

- Mappa dei cestini intorno a te, con tipo e livello di riempimento
- Percorso a piedi fino al cestino
- Segnalazione di un problema su un cestino
- Calendario della raccolta differenziata
- Test unitari e strumentali

## Installazione

Requisiti: Android Studio e il [backend di EcoTrack](https://github.com/ecotrack-project/ecotrack-backend) avviato.

```bash
git clone https://github.com/ecotrack-project/ecotrack-android.git
```

Apri il progetto in Android Studio e inserisci la tua chiave API di Google Maps in `app/src/main/res/values/strings.xml`.

## Uso

Avvia l'app su un emulatore o su un telefono. Nell'emulatore il backend è raggiungibile su `http://10.0.2.2:8080`.

## Versioni

| Branch | Contenuto |
|---|---|
| [`main`](../../tree/main) | Versione finale |
| [`exam`](../../tree/exam) | Versione presentata all'esame |

## Struttura

```
ecotrack-android/
└── app/src/
    ├── main/java/com/ecotrack/android/
    │   ├── ui/                          # home, mappa e segnalazione
    │   └── services/                    # chiamate al backend
    ├── test/                            # test unitari
    └── androidTest/                     # test strumentali
```

## Licenza

MIT
