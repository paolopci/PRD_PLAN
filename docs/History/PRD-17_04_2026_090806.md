# PRD

## 1. Titolo

Consenso esplicito prima della decomposizione dei task corposi

## 2. Obiettivo

Aggiornare la skill `dotnet-task-decomposition` affinche, quando un task sembra o e corposo, grande, ambiguo o multi-step, venga chiesto prima all'utente se applicare la skill. La decomposizione in `PRD.md` e `PLAN.md` deve partire solo dopo risposta affermativa.

## 3. Contesto

La skill oggi viene usata quando il task richiede pianificazione o decomposizione. Il nuovo comportamento deve evitare di imporre sempre il workflow documentale: per task corposi l'assistente deve prima chiedere conferma, poi procedere con decomposizione solo se l'utente accetta; in caso contrario deve eseguire il task senza mini-step documentati.

## 4. Scope

### In scope

- Aggiungere alla skill una regola di consenso iniziale.
- Specificare quando chiedere conferma all'utente.
- Specificare cosa fare in caso di risposta affermativa.
- Specificare cosa fare in caso di risposta negativa.
- Mantenere il workflow esistente per PRD, PLAN, validazione e archiviazione quando la skill viene accettata.

### Out of scope

- Modificare altre skill.
- Implementare automazioni esterne.
- Cambiare il formato storico di `docs/History`.

## 5. Requisiti funzionali

- [RF-1] La skill deve indicare di chiedere conferma quando il task appare corposo, grande, ambiguo, rischioso o multi-step.
- [RF-2] La skill deve procedere con PRD/PLAN solo dopo risposta affermativa dell'utente.
- [RF-3] In caso di risposta negativa, la skill deve indicare di procedere con il task senza decomposizione in mini-step documentati.
- [RF-4] La domanda deve essere breve e chiara.
- [RF-5] Se l'utente ha gia chiesto esplicitamente di applicare la skill o di creare PRD/PLAN, non serve richiedere ulteriore conferma.

## 6. Requisiti non funzionali

- Le istruzioni devono restare operative e non ambigue.
- La modifica non deve rallentare task piccoli o chiaramente semplici.
- Il comportamento deve rispettare la scelta esplicita dell'utente.

## 7. Vincoli tecnici

- La modifica riguarda `C:\Users\Paolo\.codex\skills\custom\dotnet-task-decomposition\SKILL.md`.
- La source of truth del task corrente resta `docs/PRD.md` e `docs/PLAN.md`.
- A fine sviluppo, questi documenti devono essere archiviati in `docs/History`.

## 8. Acceptance criteria

- [AC-1] La skill contiene uno step iniziale di consenso per task corposi.
- [AC-2] Lo step chiarisce che PRD/PLAN si creano o aggiornano solo con risposta affermativa.
- [AC-3] Lo step chiarisce che, con risposta negativa, si procede senza decomposizione documentale.
- [AC-4] La validazione testuale conferma la presenza delle istruzioni aggiunte.

## 9. Definizione di completamento

Il task e completato quando:

- la skill e aggiornata;
- `docs/PLAN.md` riporta esito e validazione;
- `docs/PRD.md` e `docs/PLAN.md` sono archiviati in `docs/History` con nomi univoci.

## 10. Note e decisioni

- La domanda di consenso sara posizionata prima della normalizzazione dei requisiti e della creazione del piano.
