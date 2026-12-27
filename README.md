### WattAdvisor 3.5

Rilascio allineato alla **versione 3.5** dell'applicazione *single-file* per la stima dei consumi elettrici domestici e la simulazione trasparente della bolletta.

#### Cosa cambia rispetto alla 3.3
- **Nomenclatura e integrità:** riferimenti uniformati alla versione 3.5 e file principale `WattAdvisor_3.5.html`.
- **Contenuti:** ampliata la rotazione a **21 consigli Smart**.
- **Stampa ed esportazione:** foglio di stile `@media print` A4, modali interne di anteprima stampa e CSV (anche tramite pressione prolungata), copia negli appunti e download `.csv` UTF-8 con BOM e separatore `;`.
- **Sicurezza e privacy:** calcolo 100% locale nel browser, aggiornamento DOM tramite `textContent`/`createElement`, `referrer="no-referrer"` e soli collegamenti istituzionali ARERA/ENEA con `rel="noopener noreferrer"`.

#### Link utili
- Sito GitHub Pages: https://cometlabweb.github.io/wattadvisor/
- Demo / visualizzazione sicura: https://wattadvisor.pages.dev/


Rilascio allineato alla **versione 3.5** dell'applicazione *single-file* per la stima dei consumi elettrici domestici e la simulazione trasparente della bolletta.

#### Cosa cambia rispetto alla 3.3
- **Nomenclatura e integrità:** riferimenti uniformati alla versione 3.5 e file principale `WattAdvisor_3.5.html`.
- **Contenuti:** ampliata la rotazione a **21 consigli Smart**.
- **Stampa ed esportazione:** foglio di stile `@media print` A4, modali interne di anteprima stampa e CSV (anche tramite pressione prolungata), copia negli appunti e download `.csv` UTF-8 con BOM e separatore `;`.
- **Sicurezza e privacy:** calcolo 100% locale nel browser, aggiornamento DOM tramite `textContent`/`createElement`, `referrer="no-referrer"` e soli collegamenti istituzionali ARERA/ENEA con `rel="noopener noreferrer"`.

#### Link utili
- Sito GitHub Pages: https://cometlabweb.github.io/wattadvisor/
- Demo / visualizzazione sicura: https://wattadvisor.pages.dev/


Copia e incolla per i campi "Commit changes"
•	Per README.md — Commit message: docs(readme): allinea README alla versione 3.5, link live, licenza MIT e changelog
•	Per WattAdvisor_3.5.html — Commit message: feat(wattadvisor-3.5): consolida script 3.5 con 21 consigli, modali CSV/stampa e stampa A4
---

## 🕒 Cronologia delle versioni
Per mantenere visibile l'evoluzione del progetto anche senza consultare solo l'elenco dei commit, ogni aggiornamento rilevante viene documentato qui e accompagnato da un tag/release su GitHub:

* **v3.5 (versione attuale)** — Allineamento completo alla versione 3.5, 21 consigli Smart, modali interne di anteprima stampa/PDF e CSV (con supporto a pressione prolungata), export CSV con BOM UTF-8 e separatore `;`, rendering DOM con `textContent`/`createElement`, stampa A4 ottimizzata, link istituzionali ARERA/ENEA (`rel="noopener noreferrer"`) e riferimenti ai siti `https://cometlabweb.github.io/wattadvisor/` e `https://wattadvisor.pages.dev/`.
* **v3.3** — Base di calcolo client-side, 28 voci di consumo domestico, doppia modalità tariffaria (stima semplice al netto di tasse e calcolo dettagliato) e separazione del Canone TV.

> Per i pacchetti e le note complete di ogni versione consulta la sezione **Releases** del repository.


Copia e incolla da aggiungere in fondo a README.md
# ⚡ WattAdvisor 3.5

> **Smart Energy Calculator** — Ottimizza i consumi domestici e calcola la spesa annuale stimata con indicazione chiara di imposte e Canone TV.

---

## 🌟 Panoramica del Progetto
**WattAdvisor 3.5** è una web app *single-file* leggera e interattiva progettata per stimare i consumi energetici dei principali elettrodomestici di casa e simulare la spesa di fornitura in base al costo dell'energia, separando imposte e Canone TV.

Il progetto unisce **interfaccia scura ad alto contrasto con trama energetica dedicata**, **stampa A4 ottimizzata**, **usabilità responsive** (da smartphone a desktop) e **totale trasparenza dei dati**.

---

## 🔄 Novità rispetto alla versione 3.3
* **Interfaccia e stampa:** nuovo layout scuro con regole `@media print` dedicate al formato A4.
* **Anteprime e CSV:** modali interne per l'anteprima di stampa/PDF e del riepilogo CSV (anche tramite pressione prolungata sui pulsanti), copia negli appunti e download `.csv` con BOM UTF-8 e separatore `;`.
* **Sicurezza e DOM:** aggiornamento delle tabelle e dei riepiloghi tramite `textContent` / `createElement`, `referrer="no-referrer"` e `rel="noopener noreferrer"` sui link esterni.
* **Contenuti:** rotazione ampliata dei consigli Smart (21 voci) e riferimenti allineati alla versione 3.5.

---

## 🚀 Caratteristiche Principali
* **Calcolo in Tempo Reale:** modifica profili, elettrodomestici e abitudini (28 voci con badge *Alto consumo* / *Carico ordinario* e input decimali in formato italiano) per vedere subito l'impatto economico annuale.
* **Due Modalità Tariffarie:** *Stima semplice* predefinita al netto di tasse (`€/kWh`, senza accise né IVA) oppure *Calcolo dettagliato* con accise (`€/kWh`), IVA (`%`) e gestione del Canone TV separato.
* **Consigli Smart Dinamici:** box interattivo con suggerimenti pratici per il risparmio energetico domestico.
* **Design Adattivo (Responsive):** griglia flessibile su desktop, tablet e smartphone, con foglio di stile dedicato alla stampa.
* **Privacy by Design (GDPR Compliant):** tutti i calcoli avvengono interamente nel browser (*client-side*); nessun dato viene inviato, salvato o tracciato su server esterni.

---

## 📊 Fonti e Trasparenza
WattAdvisor 3.5 è uno strumento educativo e informativo: le stime preimpostate sono indicative e non sostituiscono i dati del contatore o una misura diretta.
* **Aggiornamento Periodico:** le stime di consumo e i riferimenti tariffari vengono verificati in linea con le disposizioni e le pubblicazioni di **ARERA** ed **ENEA**.
* **Collegamenti istituzionali:** [ARERA – Guida alle voci di spesa](https://www.arera.it/bolletta/guida-alla-lettura-delle-voci-di-spesa), [ARERA – Valori della materia energia](https://www.arera.it/consumatori/valori-della-materia-energia-per-il-servizio-di-maggior-tutela), [ENEA – Frigoriferi e congelatori](https://www.efficienzaenergetica.enea.it/servizi-per/cittadini/interventi-di-efficienza-e-risparmio-energetico-nelle-abitazioni/etichetta-energetica/etichetta-energetica-apparecchi/etichetta-energetica-per-frigoriferi-frigocongelatori-congelatori-e-cantinette.html) e [ENEA – Lavatrici](https://www.efficienzaenergetica.enea.it/servizi-per/cittadini/interventi-di-efficienza-e-risparmio-energetico-nelle-abitazioni/etichetta-energetica/etichetta-energetica-apparecchi/etichetta-energetica-per-lavatrici.html).

---

## 💻 Tecnologie Utilizzate
* **HTML5 / CSS3** (variabili custom, tema scuro, modali e `@media print` A4)
* **JavaScript Vanilla** (zero dipendenze esterne, calcolo locale, export CSV e anteprime integrate)

---

## 🌐 Link al Progetto
* **Sito su GitHub (GitHub Pages):** [https://cometlabweb.github.io/wattadvisor/](https://cometlabweb.github.io/wattadvisor/)
* **Visualizzazione sicura / Demo:** [https://wattadvisor.pages.dev/](https://wattadvisor.pages.dev/)
* **File principale consigliato:** `WattAdvisor_3.5.html`

---

## 📄 Licenza
Distribuito sotto licenza MIT. Sentiti libero di utilizzare, modificare e migliorare questo progetto!

---

## 🕒 Cronologia delle versioni
Per mantenere visibile l'evoluzione del progetto anche senza consultare solo l'elenco dei commit, ogni aggiornamento rilevante viene documentato qui e accompagnato da un tag/release su GitHub:

* **v3.5 (versione attuale)** — Allineamento completo alla versione 3.5, 21 consigli Smart, modali interne di anteprima stampa/PDF e CSV (con supporto a pressione prolungata), export CSV con BOM UTF-8 e separatore `;`, rendering DOM con `textContent`/`createElement`, stampa A4 ottimizzata, link istituzionali ARERA/ENEA (`rel="noopener noreferrer"`) e riferimenti ai siti `https://cometlabweb.github.io/wattadvisor/` e `https://wattadvisor.pages.dev/`.
* **v3.3** — Base di calcolo client-side, 28 voci di consumo domestico, doppia modalità tariffaria (stima semplice al netto di tasse e calcolo dettagliato) e separazione del Canone TV.

> Per i pacchetti e le note complete di ogni versione consulta la sezione **Releases** del repository.
