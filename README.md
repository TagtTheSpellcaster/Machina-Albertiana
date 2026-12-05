# Machina Albertiana

![Versione](https://img.shields.io/badge/VERSIONE-1.1-b8860b)
![Machina](https://img.shields.io/badge/Machina%20N%C2%B0-021-8a6c42)
![Licenza codice](https://img.shields.io/badge/codice-GPL--3.0--or--later-blue)
![Licenza testi](https://img.shields.io/badge/testi-CC%20BY--SA%204.0-lightgrey)
![HTML5](https://img.shields.io/badge/HTML5-SVG-e34f26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Dipendenze](https://img.shields.io/badge/dipendenze-nessuna-brightgreen)
![File singolo](https://img.shields.io/badge/file-singolo-informational)

Emulatore didattico del disco cifrante di Leon Battista Alberti (1467), in un unico file HTML, della serie OFFICINA DEGLI ENIGMI. Pubblico: dagli 11 anni circa; durata prevista: circa 15 minuti. Machina N° 021 della serie.

[Puoi usarlo qui](https://tagtthespellcaster.github.io/Machina-Albertiana/)

## Contenuto

1. **Storia**: quattro schermate (chi era Alberti, il problema delle frequenze, l'idea del disco, cosa è semplificato), con le fonti. Su schermi larghi ogni schermata ha accanto una figura (linea del tempo, grafico delle frequenze, disco, confronto 24/26 caselle); sul telefono solo il testo.
2. **Il disco**: disco SVG trascinabile (mouse, tocco, frecce da tastiera); su schermi stretti il disco resta fisso in alto con i comandi di riproduzione e la didascalia sotto, così si vede il cerchio avanzare; modalità Cifra e Decifra; vista passo dopo passo; tutorial in 5 passi.
3. **Principi di base**: grafico delle frequenze di un testo italiano di esempio (~830 lettere) in chiaro, cifrato con Cesare e cifrato con Alberti.
4. **Prova tu**: il disco resta visibile accanto agli esercizi (uno alla volta, con selettore 1–5); 5 esercizi, con risposte calcolate dal programma e risolti salvati in `localStorage` (in `try/catch`).
5. **Uso libero**: disco e strumento di cifratura/decifratura senza tutorial né esercizi (posizione iniziale, cambio ogni N lettere, lettere di cambio, testo fino a 600 caratteri, copia, «Decifra/Cifra il risultato»). Lo strumento è lo stesso della scheda 2: testo e opzioni restano quando si passa da una scheda all'altra.

## Regole implementate (modello semplificato)

- Cerchio esterno fisso: A–Z (testo in chiaro). Cerchio interno mobile: 26 minuscole mescolate, `kegnhjipqxcodrbfustzvwamly`. L'indice è la prima lettera (`k`).
- Posizione r = lettera maiuscola sotto cui sta l'indice. Cifrare: `C = INNER[(p − r) mod 26]`. Decifrare: `P = OUTER[(i + r) mod 26]`.
- Una maiuscola nel crittogramma è il segnale di ruotare il disco. Nello strumento il cambio è automatico ogni N lettere (anche «mai»), con le lettere di una parola scelta (predefinita ROMA).
- Il crittogramma comincia con la maiuscola della posizione iniziale. In Decifra, se manca, si usa la posizione impostata.
- Il testo è normalizzato: accenti tolti, solo A–Z.

## Semplificazioni dichiarate

- L'originale aveva 24 caselle (lettere latine e numeri da 1 a 4) e un alfabeto interno mescolato di 24 segni; qui 26 + 26 e nessun numero.
- Il momento e il modo del cambio di posizione erano a scelta del mittente; qui sono regolari e automatici.
- La parola di cambio che si ripete rende il cifrario attaccabile con metodi più tardi (per esempio l'esame di Kasiski); l'app lo dice senza date.
- L'Enigma è citato solo come affinità di principio, non come filiazione storica.

## Fonti

- Wikipedia, «Alberti cipher».
- Carnegie Mellon University Libraries, «La Cifra».

## Non verificato

- L'elenco esatto delle 20 lettere dell'anello originale e l'uso dei numeri 1–4 oltre quanto riportato dalle fonti.
- Il dettaglio storico della procedura sul primo carattere del crittogramma.
- Le frequenze delle lettere dell'italiano in generale: l'app usa solo quelle del testo di esempio, scritto per l'occasione.

## Verifiche eseguite

Chromium (Playwright): nessun errore di script, nessuna richiesta di rete, nessuno scorrimento orizzontale a 375, 768 e 1366 px; round-trip cifra/decifra su tre configurazioni; risoluzione degli esercizi e persistenza dopo il ricaricamento. Non provato su dispositivi touch reali né su Safari/Firefox.

## Licenze

- Codice: GPL-3.0-or-later (`SPDX-License-Identifier: GPL-3.0-or-later`).
- Testi didattici: CC BY-SA 4.0 (`CC-BY-SA-4.0`).
- Font incorporati (Cinzel, Cormorant Garamond, IM Fell English SC, Courier Prime): OFL-1.1.
- Espressione SPDX nel file: `GPL-3.0-or-later AND CC-BY-SA-4.0`.

Copyright (C) 2026 Alessandro Valli · Un progetto di Officina degli Enigmi
