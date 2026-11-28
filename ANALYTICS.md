# Analisi degli utilizzi e della provenienza geografica

## Contesto

La GUI web principale è una single-page app Angular statica. I PDF vengono
elaborati nel browser e non caricati su un backend. Questa analisi riguarda il
monitoraggio della GUI pubblicata sul web; non considera le CLI.

Gli obiettivi possibili sono distinti:

1. **Misurare le visite**: visite, pagine viste, provenienza e paese/area
   approssimativi.
2. **Capire l'uso delle funzioni**: conteggi di azioni significative, per
   esempio analisi o rimozione completata.
3. **Rilevare la posizione precisa**: coordinate ottenute dal browser, che
   richiedono un'autorizzazione esplicita dell'utente.

Per valutare l'adozione dell'app, i primi due obiettivi sono in genere
sufficienti. La posizione precisa non è necessaria per statistiche aggregate.

## Alternative

| Soluzione | Visite e geografia approssimativa | Eventi personalizzati | Hosting e complessità |
|---|---|---|---|
| **Cloudflare Web Analytics** | Sì | Da verificare rispetto agli eventi richiesti e alla configurazione scelta | Adatta se il sito è pubblicato su Cloudflare Pages; configurazione semplice |
| **Plausible** | Sì | Sì, per azioni definite dall'app | Servizio gestito; integrazione leggera |
| **Umami** | Sì | Sì | Disponibile come servizio gestito o self-hosted; il self-hosting dà più controllo ma richiede manutenzione |
| **Matomo** | Sì | Sì | Gestito o self-hosted; offre molte opzioni, con più configurazione e manutenzione |
| **Google Analytics 4** | Sì | Sì | Servizio gestito e reportistica ampia; integrazione e impostazioni privacy più articolate |

Le funzionalità, i piani e le condizioni dei servizi possono cambiare: verificarli
sui siti ufficiali prima di scegliere. Anche le opzioni di hosting e il luogo in
cui vengono trattati i dati possono influire sulla scelta.

## Cosa significa “posizione geografica”

Le statistiche geografiche ricavate dall'indirizzo IP sono normalmente
approssimative: possono indicare un paese o una regione, ma non una posizione
esatta. VPN, reti mobili e altri fattori possono rendere il risultato
impreciso.

La geolocalizzazione precisa tramite API del browser è una funzionalità diversa:
chiede il permesso all'utente e raccoglie coordinate. Non è consigliata per il
semplice conteggio di visite o per statistiche aggregate sull'uso dell'app.

## Raccomandazione

- Per sapere quante persone visitano l'app e da quali paesi, valutare
  **Cloudflare Web Analytics** pubblicando la GUI su Cloudflare Pages e
  abilitando l'opzione integrata nel dashboard.
- Per contare anche azioni nell'app con un'integrazione essenziale, valutare
  **Plausible** o **Umami**.
- Scegliere **Umami** o **Matomo self-hosted** quando il controllo diretto
  dell'hosting e dei dati giustifica il lavoro operativo aggiuntivo.
- Preferire strumenti più completi, come **Matomo** o **Google Analytics 4**,
  solo se servono davvero le loro funzioni e report più estesi.

Una prima raccolta di eventi potrebbe limitarsi a conteggi generici come:

- `analisi_completata`
- `rimozione_completata`
- `download_completato`

Non inviare ai servizi di analytics i PDF, i loro nomi, il contenuto, le
dimensioni, i nomi dei file generati o altri dati non necessari. Poiché
l'elaborazione avviene localmente, gli eventi possono limitarsi a indicare che
un'azione è avvenuta, senza includere dettagli sui documenti.

## Attivazione con Cloudflare Pages

La GUI è pubblicata su <https://remove-pdf-bg.pages.dev/>. Il 28 novembre 2026
è stato creato un nuovo deploy di produzione; la risposta HTML ora include il
beacon Cloudflare Web Analytics, quindi lo strumento risulta attivo. Con
Cloudflare Pages non occorre aggiungere un token nel codice o modificare
`index.html`: il dashboard gestisce l'iniezione dello snippet.

Per abilitare lo strumento, nel dashboard Cloudflare aprire **Workers & Pages**,
selezionare il progetto Pages associato a `remove-pdf-bg.pages.dev` e attivare
**Metrics → Web Analytics → Enable**. Dopo l'attivazione, il deploy successivo
inserisce automaticamente lo snippet. Attendere qualche minuto e controllare i
dati nella sezione **Web Analytics**.

Procedura verificata sulla [documentazione ufficiale Cloudflare Web Analytics](https://developers.cloudflare.com/web-analytics/get-started/).

## Umami

Lo script Umami Cloud è stato aggiunto al `<head>` di `ts-angular/src/index.html`
con il website ID fornito e pubblicato nel deploy di produzione del
28 novembre 2026. Cloudflare Web Analytics resta attivo; ogni visita viene
quindi inviata separatamente a entrambi i servizi. I conteggi nei due dashboard
possono differire per modalità di conteggio o blocchi degli script.

## Privacy e verifiche prima dell'attivazione

- Definire quali metriche servono e raccogliere solo i dati strettamente
  necessari.
- Controllare le impostazioni di cookie, identificatori, IP, conservazione e
  trasferimento dei dati del servizio scelto.
- Aggiornare l'informativa privacy e valutare gli obblighi di consenso
  applicabili alla configurazione concreta e alla giurisdizione.
- Non assumere che uno strumento “senza cookie” sia automaticamente esente da
  obblighi: la valutazione dipende anche dai dati effettivamente raccolti e
  trattati.
- Verificare le condizioni e la documentazione ufficiale del fornitore; questa
  analisi è informativa e non costituisce consulenza legale.

