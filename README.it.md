[English](README.md) | [Italiano](README.it.md)

# Hryhorii Klymenko

Sono un data scientist e data analyst. Uso Python e SQL per studiare prezzi, vendite al dettaglio ed e-commerce. Verifico i risultati con validazione temporale e intervalli di confidenza.

Vivo a Venezia, ho il diritto di lavorare in Italia senza sponsorizzazione per il visto e sono disponibile a trasferirmi.

## Cosa cerco

Cerco un ruolo di Data Scientist o Data Analyst a Milano, Venezia, Padova o Treviso, oppure da remoto.

[LinkedIn](https://www.linkedin.com/in/hryhorii-klymenko/) · [Portfolio](https://gr1gorii.github.io/Gr1gorii/index.it.html)

## Progetti in evidenza

Salvo diversa indicazione, i progetti utilizzano dati pubblici. In ogni repository descrivo fonti, metodo e limiti.

### [Gli sconti del Black Friday sono reali? Italia 2026](https://github.com/Gr1gorii/price-tracker)

Dal 2 ottobre al 1° dicembre 2026 ho raccolto **247.604 rilevazioni di prezzo** per **2.205 prodotti** in sei negozi online italiani, due volte al giorno. Ho confrontato 882 offerte della Black Week con il prezzo minimo osservato nei 30 giorni precedenti, includendo solo quelle con almeno 25 giorni di storico.

Lo sconto mediano dichiarato era del **25%**, quello effettivo del **2,0%**. Il **48%** delle 882 offerte non comportava alcun risparmio rispetto al minimo precedente. Il giorno del Black Friday solo il **14,6%** dei 1.903 prodotti disponibili costava meno del minimo del mese precedente.

Ho costruito tutto il processo: un collector rispettoso dei siti su tre macchine (GitHub Actions, un server e un Mac), modelli dbt su DuckDB con un test che verifica che il SQL dia gli stessi risultati del controllo in Python su ogni offerta, un'analisi di sopravvivenza su come le offerte ritornano e un classificatore servito con FastAPI in Docker e come [demo nel browser](https://huggingface.co/spaces/GKL1/discount-label-scorer).

<a href="https://gr1gorii.github.io/price-tracker/"><img src="https://gr1gorii.github.io/price-tracker/og.png" alt="Sito del progetto: un'offerta del Black Friday confrontata con lo storico dei prezzi del prodotto" width="760"></a>

[Rapporto completo](https://github.com/Gr1gorii/price-tracker/blob/main/docs/report.md), [sito del progetto](https://gr1gorii.github.io/price-tracker/), [dashboard Tableau](https://public.tableau.com/app/profile/hryhorii.klymenko/viz/BlackFridayPriceAuditItaly2026/BlackFridayPriceAuditItaly2026), [demo](https://huggingface.co/spaces/GKL1/discount-label-scorer)

### [Previsione della domanda e gestione delle scorte](https://github.com/Gr1gorii/retail-demand-planner)

Ho usato LightGBM per prevedere la domanda giornaliera di **1.437** prodotti alimentari (Walmart M5) e pianificare gli ordini settimanali. Il costo simulato delle scorte è risultato inferiore del **20,75%** rispetto alla previsione stagionale naïve ed è stato il più basso in tutte e quattro le finestre temporali e in tutti e nove gli scenari di costo.

### [Effetto di una campagna email](https://github.com/Gr1gorii/discount-uplift)

Nell’esperimento randomizzato Hillstrom su **42.613** clienti, l’email ha aumentato la conversione di **0,68 punti percentuali** (IC 95% da 0,50 a 0,86). Contattare solo il 30% con il maggior effetto stimato non ha prodotto un vantaggio significativo rispetto all’invio a tutti: la differenza di profitto stimata è stata di −66 dollari ogni 10.000 clienti (IC 95% da −989 a +804). Prima di estendere la strategia proporrei un nuovo test randomizzato.

### [Valore e segmentazione dei clienti](https://github.com/Gr1gorii/ecommerce-clv-segmentation)

Ho verificato i modelli BG/NBD e Gamma-Gamma sul dataset Online Retail II in tre finestre temporali. In tutte e tre, il primo 10% e il primo 20% dei clienti selezionati rappresentavano una quota di ricavi maggiore rispetto a entrambi i metodi di riferimento. Uso il modello per stabilire le priorità di contatto. Inizierei con un test controllato di riattivazione su 104 clienti inattivi ad alto valore.

### [Analisi delle prenotazioni alberghiere](https://github.com/Gr1gorii/hotel-booking-analytics)

Su **119.390** prenotazioni, il tasso di cancellazione è stato del **41,7%** nell’hotel di città e del **27,8%** nel resort. È salito al **57,0%** per le prenotazioni con oltre 180 giorni di anticipo, contro il **9,6%** per quelle effettuate con 0–7 giorni di anticipo. Ho documentato il modello per le cancellazioni tardive e l’ho tenuto offline perché il piccolo miglioramento comportava troppi falsi allarmi.

### Altri progetti

- [Fraud Alert Queue](https://github.com/Gr1gorii/fraud-alert-queue) — Coda di revisione dei pagamenti IEEE-CIS con LightGBM. La suddivisione casuale sovrastima la PR-AUC del **65%** rispetto al test sugli ultimi 45 giorni (0,77 contro 0,47). [Demo](https://gr1gorii-fraud-alert-queue.streamlit.app/).
- [Copilot Agent Economics](https://github.com/Gr1gorii/copilot-agent-economics) — Su 301.026 sessioni pubbliche di GitHub Copilot ho stimato un risparmio del 7,7% eliminando i vecchi risultati degli strumenti dopo la scadenza della cache. Ho progettato un test A/B per verificare la modifica.
- [Motor Insurance Pricing](https://github.com/Gr1gorii/fremtpl2-motor-insurance-pricing) — Confronto tra GLM e gradient boosting su 678.013 polizze. Ho raccomandato il GLM per la leggibilità dei fattori tariffari, con una devianza peggiore di appena lo 0,82%.
- [Document Search RAG](https://github.com/Gr1gorii/document-search-rag) — Sistema RAG locale su 12 pagine della documentazione FastAPI, con citazioni e possibilità di astenersi. Nei test ha recuperato la pagina attesa tra i primi quattro risultati in 45 casi su 45 e si è astenuto in tutti i 15 casi fuori ambito.

[Tutti i repository](https://github.com/Gr1gorii?tab=repositories)

## Competenze

**Linguaggi e dati:** Python (pandas, scikit-learn, LightGBM), SQL (PostgreSQL e SQLite, oltre a DuckDB in price-tracker e in altri progetti).

**Statistica e machine learning:** validazione temporale, test A/B e modelli di uplift, intervalli bootstrap, previsione della domanda e modelli CLV. Ho usato PyTorch e TensorFlow nella tesi magistrale e negli hackathon.

**Pipeline e applicazioni:** Git, GitHub Actions, Streamlit e FastAPI. Ho usato Docker nei progetti, Airflow e Power BI nei progetti di portfolio e negli hackathon, dbt e Tableau in price-tracker.

## Formazione

- **MSc in Computer Science**, Petro Mohyla Black Sea National University, ottobre 2022 – febbraio 2024
- **BSc in Computer Science**, Petro Mohyla Black Sea National University, settembre 2018 – luglio 2022
- **Scambio Erasmus+**, Università Ca’ Foscari Venezia, settembre 2019 – febbraio 2020. Insegnamenti di statistica, econometria, teoria dei giochi ed economia.

## Contatti

[LinkedIn](https://www.linkedin.com/in/hryhorii-klymenko/) · [hry.klymenko@gmail.com](mailto:hry.klymenko@gmail.com)
