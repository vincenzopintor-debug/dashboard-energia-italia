[README.md](https://github.com/user-attachments/files/30281832/README.md)# ⚡ Consumo ed Energia Elettrica in Italia (2019–2023)

Dashboard interattiva di analisi del **consumo** e della **produzione di energia elettrica** nelle regioni italiane, con focus sulla **transizione verso le fonti rinnovabili**.

Progetto realizzato come portfolio di **Data Analytics**: dall'estrazione dei dati in SQL fino alla visualizzazione in Power BI.

---

## 🎯 Obiettivo

Rispondere a domande di business reali che un'azienda del settore energetico si pone:

- Quanta energia consuma l'Italia e come è cambiato il consumo negli anni?
- Quali regioni e quali settori consumano di più?
- Come varia il consumo con le stagioni?
- Quanto è "verde" ogni regione? Le rinnovabili stanno crescendo?

---

## 🛠️ Strumenti utilizzati

| Fase | Strumento |
|------|-----------|
| Database e query | **SQL Server (T-SQL)** — SSMS |
| Pulizia e validazione dati | SQL (controllo NULL, duplicati, integrità referenziale, outlier) |
| Modello e misure | **Power BI** — modello a stella + **DAX** |
| Visualizzazione | Power BI (KPI, mappa, grafici interattivi) |

---

## 🗂️ Struttura dei dati

Database **`EnergiaItalia`** con 4 tabelle collegate (modello a stella):

- **`regioni`** — 20 regioni italiane (area, capoluogo, popolazione)
- **`fonti_energia`** — 6 fonti (idroelettrico, fotovoltaico, eolico, geotermico, biomasse, termoelettrico)
- **`consumi`** — consumo per regione × anno × stagione × settore (1.600 righe)
- **`produzione`** — produzione per regione × anno × fonte (505 righe)

> **Nota sui dati:** i dati sono **sintetici**, generati per riprodurre pattern realistici del sistema elettrico italiano (idroelettrico al Nord, solare ed eolico al Sud, geotermico in Toscana, calo dei consumi nel 2020). Ispirati ai dati aperti di **Terna** e **ISTAT**.

---

## 📊 Analisi principali (misure DAX)

- `Consumo Totale GWh` — consumo totale
- `Produzione Totale GWh` / `Produzione Rinnovabile GWh`
- `Quota Rinnovabili %` — percentuale di energia rinnovabile
- `Crescita Consumo %` — variazione del consumo 2019 → 2023

---

## 💡 Insight emersi

1. **Il consumo è cresciuto del ~4,7%** tra il 2019 e il 2023, con un **calo visibile nel 2020** (effetto pandemia sui settori Industria e Terziario).
2. **Lombardia e Lazio** sono le regioni con il consumo più alto, coerentemente con la popolazione.
3. **Valle d'Aosta e Trentino-Alto Adige** hanno la quota di rinnovabili più alta, grazie all'**idroelettrico alpino**; il **Sud e le Isole** crescono su **solare ed eolico**.
4. Il consumo è **più alto in inverno** (riscaldamento) e in estate (climatizzazione).

---

## 🚀 Come esplorare

Il dashboard è **interattivo**: cliccando su una regione, un anno o un settore, tutti i grafici si filtrano di conseguenza.

**File del progetto:**
- `Dashboard-EnergiaItalia.pbix` — dashboard Power BI
- `Banca-Dati-Energia-Italia-SQLSERVER.sql` — creazione e popolamento del database
- `Pulizia-Dati-SQL.sql` — controlli di qualità dei dati
- `Esercizi-SQL-Energia.sql` — query di analisi

---

*Realizzato da **Vincenzo Pintor** · Data Analyst · 2026*

