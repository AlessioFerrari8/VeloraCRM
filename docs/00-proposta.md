# VeloraCRM — Proposta

**Coppia:** Alessio Ferrari, Manuel Gjergji · **Classe:** 5CI · **Materia:** TPSIT · **Data:** 06/12/2026

## Il problema

Le piccole imprese (artigiani, studi professionali, piccoli negozi e agenzie) seguono i propri clienti con fogli Excel, rubriche del telefono e appunti sparsi. Le informazioni su un cliente sono divise fra più persone e più strumenti: non si sa chi l'ha sentito per ultimo, quali trattative sono aperte, quando va richiamato. I CRM esistenti (Salesforce, HubSpot) sono pensati per aziende grandi: costosi, complessi e in inglese.

## Gli utenti

- **Commerciale**: gestisce i propri clienti, i contatti, le trattative e le attività (chiamate, email, appuntamenti, richiami).
- **Amministratore**: gestisce gli utenti, vede e modifica i dati di tutti, può cancellare.
- **Assistente IA** (tramite MCP): agisce per conto di un commerciale, con i suoi stessi permessi.

## Che cosa fa

- Registrazione e accesso con JWT; due ruoli con permessi diversi.
- Anagrafica delle **aziende** clienti e dei loro **contatti** (persone di riferimento).
- **Trattative**: opportunità di vendita con valore, fase (nuova, in corso, vinta, persa) e data di chiusura prevista.
- **Attività**: chiamate, email, appuntamenti e richiami legati a un contatto o a una trattativa, con scadenza e stato.
- **Prodotti e servizi** a listino, e **preventivi** collegati a una trattativa, con righe prodotto, quantità, prezzo e totale.
- Ricerca e filtri (per nome, città, fase, scadenza).
- **Server MCP**: un assistente IA può cercare clienti, riassumere la situazione di un'azienda, creare un richiamo, elencare le trattative in scadenza, preparare un preventivo.

## Che cosa resta fuori

Fatturazione, invio reale di email, sincronizzazione con calendari esterni, più aziende separate sullo stesso sistema (multi-tenant), app mobile. Il frontend è minimo.

**Sviluppi futuri** (dopo il progetto, non valutati): fatture generate dai preventivi accettati, invio e ricezione email, sincronizzazione calendario, moduli personalizzati creati dall'utente, multi-azienda.

## Risorse principali

| Risorsa | Collegamenti | Responsabile |
|---|---|---|
| Aziende | 1 → N Contatti, 1 → N Trattative | Alessio Ferrari |
| Contatti | N → 1 Azienda, 1 → N Attività | Alessio Ferrari |
| Trattative | N → 1 Azienda, 1 → N Attività | Manuel Gjergji |
| Attività | N → 1 Contatto o Trattativa, N → 1 Utente assegnato | Manuel Gjergji |
| Prodotti | 1 → N righe di Preventivo | Alessio Ferrari |
| Preventivi | N → 1 Trattativa, 1 → N righe (Prodotto, quantità, prezzo) | Manuel Gjergji |

Gli **utenti** servono all'autenticazione e ai ruoli; ogni azienda, trattativa e attività ha un utente responsabile.

## Esempi d'uso via MCP

- «Quali clienti di Rovereto non sentiamo da più di un mese?» → `cerca_clienti`
- «Riassumimi la situazione con Rossi Srl» → `riassumi_azienda`
- «Ricordami di richiamare Bianchi giovedì alle 10» → `crea_richiamo`
- «Quali trattative chiudono questo mese?» → `trattative_in_scadenza`
- «Prepara un preventivo per Rossi Srl con 10 ore di consulenza» → `crea_preventivo`

## Tecnologie

Java 21, Spring Boot, PostgreSQL, Spring Security con JWT, server MCP (Spring AI). Documenti in Markdown con diagrammi Mermaid nella cartella `docs/` del repository GitLab.
