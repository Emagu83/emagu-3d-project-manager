# EMAGU 3D Project Manager

PWA per gestione inventario, progetti, stampe e calcolo dei costi.

## Setup
- Stampante: Anycubic Kobra
- Energia: 0,30 €/kWh
- Margine predefinito: 40%
- Materiali gestiti: PLA, PETG, ABS, TPU

## Inventario iniziale
Quattro bobine Anycubic PLA: bianco, verde, rosso e nero. Peso iniziale/residuo 1.000 g ciascuna, prezzo 13,25 € ciascuna, acquisto 01/12/2025. Totale 4 kg, valore 53,00 €. Importate dal file Excel e confermate piene dall'utente.

## Pubblicazione
Il workflow `.github/workflows/pages.yml` pubblica su GitHub Pages a ogni push su `main`. Impostare in Settings → Pages → Build and deployment → Source: GitHub Actions.

## Dati
I dati sono salvati nel localStorage del browser e non sincronizzati tra dispositivi. Esportare backup JSON. Energia calcolata in base alla potenza media inserita: è una stima. Il prezzo non comprende automaticamente tasse, commissioni o spedizione.