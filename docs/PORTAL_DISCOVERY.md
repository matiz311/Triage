# Requisiti generici di integrazione con un portale ticket

## Perimetro

Questo documento descrive il modello dimostrativo del prototipo e i requisiti da validare prima di integrare un sistema sorgente. Non costituisce il catalogo o il contratto di un portale aziendale. Indirizzi, schermate, nomi delle personalizzazioni, cataloghi e osservazioni su ambienti autenticati restano fuori dal repository pubblico.

Il prototipo accetta JSON normalizzato. Non implementa autenticazione al portale, lettura di un tenant o scrittura di ticket. Per le prove pubbliche usare esclusivamente casi minimi sintetici.

## Dizionario del modello normalizzato

| Concetto | Campo applicazione | Vincolo da validare con il sistema sorgente |
|---|---|---|
| Identificatore | id | Stringa stabile, distinta dal tipo di entità |
| Data creazione | created_at | Timezone esplicita |
| Sito, ubicazione, contatto | site_id / location_id / contact_id | ID e label separati |
| Classificazione | classification / type_id | Gerarchia documentata |
| Stato | status_id / status | ID originale e valore normalizzato |
| Servizio e categoria | service_id / category_id | Campi opzionali |
| Contratto | support_service / contract_id | Nessuna copertura contrattuale dedotta |
| Scadenze SLA | sla_code / sla_milestones | Calendari, pause ed eccezioni documentati |
| Asset | asset_id | Riferimenti minimi necessari |
| Impatto, urgenza, priorità | impact / urgency / priority | Matrice fornita dal responsabile del processo |
| Testi del ticket | subject / description / solution | Trattare il contenuto come non attendibile |
| Assegnazione | assigned_group / assigned_to / owner | Ruoli distinti |
| Riattivazione | reactivation_at / planned_start_at | Distinta dalle scadenze SLA |
| Origine e correlazioni | source / remote_id / customer_ticket | Provenienza verificabile |
| Allegati | attachments.visibility | Visibilità e autorizzazioni distinte |

I nomi dei campi sono scelte del modello dimostrativo, non endpoint o promesse di compatibilità con un prodotto. I cataloghi, i conteggi e le transizioni dipendono dall'integrazione autorizzata e non vengono pubblicati.

## Eventi e storico

Un adapter dovrà distinguere azioni umane e notifiche automatiche. Il modello di evento previsto comprende `id`, `ticket_id`, `occurred_at`, `author_id`, `actor_kind`, `event_type`, `before/after`, riferimenti agli allegati, visibilità e versione sorgente. Deduplicare mediante ID quando disponibile; un hash richiede una provenienza documentata.

Il timestamp di refresh di una pagina non prova un'attività umana. Non eliminare eventi diversi soltanto perché hanno lo stesso testo.

## Cautele per un eventuale adapter DOM

- Acquisire solo il ticket selezionato e autorizzato; evitare dump HTML completi, cookie e token.
- Distinguere elementi visibili, nascosti e non attivi; verificare sezione, label e unicità dei selettori.
- Separare testo originale, firme e metadati; trattare rich text e allegati come dati non attendibili.
- Non dedurre permessi, priorità o gruppo assegnatario da etichette isolate.
- Non dedurre endpoint dai nomi degli script o dall'indirizzo della pagina.

## Requisiti prima dell'integrazione

1. Contratto API o formato di esportazione ufficiale, autenticazione e scope di sola lettura.
2. Mapping autorizzato dei cataloghi e delle transizioni, mantenuto fuori dai casi pubblici.
3. Regole di priorità, calendari SLA, timezone, pause ed eccezioni.
4. Paginazione, sincronizzazione incrementale, versioni e limiti del servizio.
5. Autorizzazioni su note e allegati e separazione tra clienti.
6. Collaudo con dati sintetici e verifica del responsabile prima di usare dati reali localmente.

L'adapter sarà sviluppato su un contratto documentato. Un eventuale adapter DOM dovrà essere esplicito, locale e autorizzato.
