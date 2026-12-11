<div align="center">

# ✨ E-dame

### Il tuo studio, i tuoi clienti, i tuoi documenti.

**L’applicazione locale per semplificare l’acquisizione e l’organizzazione dei dati fiscali.**

🖥️ Windows · 🌐 Interfaccia nel browser · 📂 Archivio dello studio · 👥 Pensata per commercialisti

[⬇️ Scarica dalle Releases](../../releases/latest) · [✉️ Informazioni e contatti](mailto:informazioni@studiodgconsulting.it)

</div>

---

## 🧭 Cos’è E-dame

**E-dame** aiuta gli studi commercialisti a raccogliere documenti dai portali fiscali, organizzare le anagrafiche e automatizzare le attività ripetitive.

Si utilizza dal browser, mentre il programma e l’archivio risiedono sul computer o sul server dello studio. I documenti vengono salvati nei percorsi scelti dall’utente; il collegamento ai portali degli enti richiede Internet.

Questa repository raccoglie **pacchetti di distribuzione, note di versione e informazioni sul progetto**.

## 🚀 Cosa puoi fare

| Area | Funzioni principali |
| :--- | :--- |
| 👤 **Profili di accesso** | Configura i profili degli intermediari e scegli il metodo di accesso ai portali. |
| 📋 **Deleghe e anagrafiche** | Importa i clienti dalle deleghe AdE, consulta le scadenze e filtra per servizio. Recupera denominazione e partita IVA dal Cassetto Fiscale. |
| 👥 **Clienti e gruppi** | Organizza le anagrafiche in gruppi e applica selezioni singole, multiple o di tutti i clienti attivi. |
| 🧾 **Fatturazione elettronica** | Acquisisci fatture emesse, ricevute e messe a disposizione, con originali, metadati ed esportazioni dove disponibili. Sono presenti sezioni per operazioni transfrontaliere e corrispettivi. |
| 📊 **Corrispettivi** | Salva gli elenchi disponibili e genera riepiloghi Excel dei corrispettivi aggregati. |
| 🏷️ **Bolli** | Acquisisci gli XML dell’Elenco A e i riepiloghi trimestrali, con controlli e segnalazioni sugli importi. |
| 🧮 **Ritenute** | Analizza le fatture ricevute datate nel mese scelto e genera Excel per cliente, con ritenute rilevate, contributi separati e riepilogo delle selezioni multiple. |
| 🏦 **F24 e quietanze** | Scarica dal Cassetto Fiscale i modelli F24 e le quietanze disponibili, selezionando il periodo per data del versamento. |
| 🗓️ **Operazioni e programmazioni** | Esegui gli scarichi subito oppure pianifica le operazioni disponibili con ricorrenze giornaliere, settimanali o mensili. |
| 🗂️ **Archivio e riepiloghi** | Consulta i documenti, controlla i file già presenti e visualizza nuovi download, avvisi ed errori al termine delle operazioni. |

> Le funzioni disponibili dipendono dalla release installata, dalle deleghe e dai documenti resi disponibili dai portali. I servizi ancora da implementare sono indicati nell’interfaccia.

## ⚙️ Come funziona

1. **Crea il tuo accesso locale** con nome utente e password: li utilizzerai per entrare in E-dame.
2. **Configura un profilo intermediario** e il metodo di accesso: Entratel, SPID o CIE, secondo il servizio e le abilitazioni disponibili.
3. **Importa le deleghe** e completa le anagrafiche con la funzione *Associa nome*.
4. **Scegli clienti o gruppi**, documenti e periodo da acquisire.
5. **Avvia o programma l’operazione** e consulta il riepilogo finale.

Con Entratel, le operazioni predisposte possono svolgersi in background. SPID e CIE richiedono l’autenticazione personale nel browser; successivamente E-dame prosegue nella stessa sessione per i servizi automatizzati. L’accesso manuale ai portali resta distinto dagli scarichi automatici.

Le programmazioni richiedono **computer ed E-dame avviati e un accesso locale valido**. SPID e CIE richiedono la presenza dell’utente quando è necessaria una nuova autenticazione.

## 📁 Documenti ordinati, percorsi personalizzabili

Puoi usare l’archivio predefinito oppure associare a ogni cliente una cartella dello studio. La struttura distingue annualità, cliente, mese o trimestre e categoria:

```text
edame/
└── 2026/
    └── CODICE_FISCALE_CLIENTE/
        ├── 1Trim/
        │   ├── Emesse/
        │   ├── Ricevute/
        │   ├── F24/
        │   └── QuietanzeF24/
        ├── 2Trim/
        ├── 3Trim/
        ├── 4Trim/
        └── Report/
```

Per i clienti mensili si utilizzano le cartelle da **Gen** a **Dic**. Nei percorsi personalizzati, il parametro dell’anno permette di aggiornare l’annualità di riferimento senza riscrivere ogni abbinamento.

## 💻 Download e primo avvio

1. Apri **[Releases](../../releases)** e leggi le note della versione scelta.
2. Scarica il pacchetto pubblico **`E-dame-X.Y.Z-Windows.zip`** dagli allegati della release.
3. Estrai **l’intera cartella** in una posizione accessibile e avvia **`E-dame.exe`**.
4. Completa la configurazione iniziale dalla pagina aperta nel browser.

Il pacchetto include Python e le librerie applicative: non è richiesta un’installazione separata di Python. Per l’accesso ai portali deve essere installato **Microsoft Edge o Google Chrome**, selezionabile nelle Impostazioni.

Lo sviluppo e le verifiche locali sono svolti su **Windows 11**. La compatibilità con Windows 10 e Windows Server 2022 o successivi va verificata sull’ambiente dello studio. Windows Hello è utilizzabile per l’accesso locale quando disponibile e configurato.

## ⏳ Edizione pubblica di prova

La versione **PUB** prevede **10 giorni di utilizzo dal primo avvio**. Il primo avvio di una release PUB più recente della più alta già utilizzata rinnova il periodo di prova; reinstallare la stessa versione o usarne una precedente non lo rinnova.

Alla scadenza, l’app invita a utilizzare una versione completa. I documenti già salvati restano disponibili nelle cartelle dello studio.

## 🔄 Aggiornamenti

Ogni release riporta le modifiche e le indicazioni per l’aggiornamento. Per le installazioni già utilizzate, segui le istruzioni della release per conservare **archivio, profili e configurazioni**.

L’aggiornamento guidato dall’app è previsto tra le prossime integrazioni.

## 🛠️ In sviluppo

- Download delle dichiarazioni fiscali e di ulteriori documenti dal Cassetto Fiscale.
- Acquisizione automatica da Agenzia delle entrate-Riscossione / EquiPro e INPS; attualmente è disponibile l’accesso manuale ai portali.
- Backup cifrati, ripristino guidato e collegamenti cloud.
- Distribuzione e installazione guidata degli aggiornamenti.

## 📌 Uso professionale

E-dame è uno strumento di supporto: **documenti scaricati, completezza dei dati e correttezza dei report devono essere verificati dal professionista prima del loro utilizzo**. Le *ritenute rilevate* non costituiscono automaticamente importi da versare: occorre verificare i pagamenti.

L’app richiede la presa visione e l’accettazione delle avvertenze professionali. Le modifiche dei portali esterni possono richiedere aggiornamenti dei connettori.

E-dame è un progetto indipendente e non è un prodotto ufficiale dell’Agenzia delle Entrate, dell’Agenzia delle entrate-Riscossione o dell’INPS.

---

<div align="center">

**Ideazione e sviluppo: Danilo Galotti**

✉️ [informazioni@studiodgconsulting.it](mailto:informazioni@studiodgconsulting.it)

© Danilo Galotti · E-dame

</div>
