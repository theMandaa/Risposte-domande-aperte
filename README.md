Ecco due risposte di esempio strutturate ad hoc per un esame ITS Cloud Specialist: sintetiche, tecniche al punto giusto e focalizzate sulle buone pratiche architetturali e di project management.

---

## Domanda Numero 1: Architettura Cloud per App di Monopattini Elettrici (Torino)

Per un'applicazione di micro-mobilità con carichi altamente variabili, l'architettura ideale è di tipo **Serverless e guidata dagli eventi (Event-Driven)**, strutturata su tre macro-componenti per garantire scalabilità e resilienza:

### 1. Ingestione Dati e Localizzazione in Tempo Reale

* **IoT Core / IoT Hub:** I monopattini inviano costantemente la propria posizione geografica (telemetria) tramite protocollo MQTT a un servizio di ingestion gestito dal cloud provider.
* **Stream Processing (es. AWS Kinesis / Azure Stream Analytics):** Elabora i dati di localizzazione in tempo reale per aggiornare la mappa della città di Torino, filtrando i dati ridondanti prima del salvataggio.

### 2. Gestione Utenti, Prenotazioni e Logica di Business

* **API Gateway & Serverless Functions (es. AWS Lambda / Azure Functions):** Gestiscono le richieste HTTP provenienti dall'app mobile (registrazione, sblocco mezzo, avvio prenotazione). L'approccio serverless permette di scalare a zero nei periodi di scarso utilizzo (es. notte profonda o giorni di pioggia intensa a Torino) e di reggere picchi improvvisi (es. sciopero dei mezzi pubblici).
* **Identity Provider (es. Amazon Cognito / Auth0):** Gestisce l'autenticazione sicura degli utenti, i pagamenti e la conformità al GDPR.

### 3. Strato Dati (Storage & Database)

* **Database NoSQL (es. DynamoDB / CosmosDB):** Utilizzato per memorizzare lo stato in tempo reale dei monopattini (es. ID, carica batteria, coordinate correnti) e le sessioni di prenotazione attive, garantendo tempi di risposta inferiori al millisecondo.
* **Database Relazionale (es. RDS / Azure SQL):** Per dati che richiedono forte consistenza ACID, come lo storico delle fatturazioni e le transazioni finanziarie.

> **Scalabilità e Performance:** L'intera architettura sfrutta sistemi di **Auto-scaling** nativi del cloud e un servizio di **Caching (es. Redis)** per memorizzare le posizioni dei monopattini liberi nelle zone ad alta densità (es. Politecnico, Stazione Porta Nuova), riducendo il carico sul database principale.

---

## Domanda Numero 2: Modalità di Gestione Progetto per Ristorante sul Po

Per lo sviluppo del sistema di gestione prenotazioni del ristorante, si possono considerare due approcci metodologici contrapposti: **Agile (Scrum)** e **Predittivo (Waterfall)**.

### 1. Metodologia Agile (Framework Scrum)

* **Caratteristiche principali:** Lo sviluppo avviene in cicli iterativi e incrementali chiamati *Sprint* (tipicamente di 2-3 settimane). Alla fine di ogni sprint viene rilasciato un incremento di software funzionante. Si basa su una forte collaborazione con il cliente (il ristoratore) e sulla flessibilità nel ridefinire le priorità del *Backlog*.
* **Contesto ideale:** È l'approccio più adatto se i requisiti iniziali non sono del tutto chiari (es. il ristoratore vuole prima vedere come funziona la gestione dei tavoli e poi decidere se integrare i pagamenti online) o se si vuole lanciare rapidamente un "Minimum Viable Product" (MVP) prima della stagione estiva per poi migliorarlo.

### 2. Metodologia Predittiva (Waterfall / A Cascata)

* **Caratteristiche principali:** Il progetto segue una sequenza lineare e rigida di fasi (Analisi, Progettazione, Sviluppo, Test, Deployment). Ogni fase inizia solo quando la precedente è conclusa. I requisiti, i tempi e i costi sono definiti e bloccati all'inizio del progetto.
* **Contesto ideale:** È adatta se il ristoratore ha richieste estremamente precise, rigide e non negoziabili fin dal primo giorno (es. il software deve interfacciarsi tassativamente con un modello specifico di registratore di cassa già esistente) e se il budget e la data di consegna (es. l'inaugurazione del locale) sono vincolanti e non soggetti a modifiche in corso d'opera.
