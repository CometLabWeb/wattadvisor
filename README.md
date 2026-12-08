# ⚡ WattAdvisor

Applicazione web single-file (HTML, CSS e JavaScript) per stimare i consumi elettrici domestici e simulare la spesa annua e mensile della fornitura con trasparenza su imposte e canone TV.

> **Versione pubblicata su GitHub:** `3.3`

## Link utili

* **Repository GitHub (codice sorgente e release):** https://github.com/CometLabWeb/wattadvisor
* **Sito web online (Cloudflare Pages):** https://wattadvisor.pages.dev

## Caratteristiche principali

* **Calcolo interamente locale nel browser:** non richiede installazione né backend e non invia dati a server esterni.
* **Modalità predefinita – Stima semplice al netto di tasse (`€/kWh`, no IVA):** stima rapida a partire da un corrispettivo unitario indicativo al netto di accise e IVA (valore iniziale di esempio `0,2400 €/kWh`, personalizzabile).
* **Modalità opzionale – Calcolo dettagliato:** permette di inserire le singole voci al netto di IVA (`€/kWh`, `€/mese`, `€/kW/mese`), eventuali altri costi mensili, accisa (`€/kWh`) e aliquota IVA (`%`) sull'imponibile.
* **Canone TV separato:** il canone TV non è trattato come costo dell'energia o voce energetica tassata, ma viene esposto separatamente nel dettaglio e nella media mensile (se dovuto).
* **Lettura immediata dei carichi:** distingue gli elettrodomestici con badge **`⚡ Alto consumo`** e **`⚡ Carico ordinario`**, affiancati dal riepilogo dei principali utilizzatori stimati in kWh/anno e dall'eventuale autoconsumo fotovoltaico.
* **Confronto con la bolletta ed esportazione:** consente di confrontare consumi e spesa stimati con i dati annuali reali, stampare/salvare in PDF, ripristinare i valori iniziali ed esportare il riepilogo in CSV (`WattAdvisor-3.3-riepilogo.csv`).

## Come usarlo

1. Visita la versione online su **Cloudflare Pages** (https://wattadvisor.pages.dev) oppure scarica/clona il repository da **GitHub** (https://github.com/CometLabWeb/wattadvisor).
2. Se usi i file in locale, apri il file HTML in un qualsiasi browser moderno (Chrome, Edge, Firefox, Safari).
3. Imposta profilo dell'utenza, elettrodomestici e modalità di calcolo della spesa.

## Note e trasparenza

* I consumi degli apparecchi sono **stime indicative** basate su potenze e abitudini medie, non misurazioni strumentali.
* I riferimenti e i criteri riportati nell'applicazione (come le indicazioni ARERA e i valori tecnici/di laboratorio ENEA) hanno scopo orientativo e non sostituiscono i dati contrattuali o le misure reali del contatore.

## Licenza

Questo progetto è distribuito sotto licenza **MIT**. Consulta il file `LICENSE` nel repository per i dettagli completi.
