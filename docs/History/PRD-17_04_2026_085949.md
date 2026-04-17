# PRD

## 1. Titolo

Archiviazione automatica dei documenti nella skill .NET Task Decomposition

## 2. Obiettivo

Aggiornare la skill `dotnet-task-decomposition` affinche, al termine dello sviluppo guidato da `docs/PRD.md` e `docs/PLAN.md`, il workflow preveda l'archiviazione dei due file in `docs/History` con nomi univoci.

## 3. Contesto

La skill scompone task grandi o multi-step in requisiti e piano operativo. Oggi mantiene i file correnti in `docs/PRD.md` e `docs/PLAN.md`, ma non esplicita una conservazione storica delle esecuzioni completate.

## 4. Scope

### In scope

- Aggiornare le istruzioni della skill `dotnet-task-decomposition`.
- Definire la creazione di `docs/History` quando manca.
- Definire la copia di `docs/PRD.md` e `docs/PLAN.md` nello storico a sviluppo completato.
- Richiedere nomi univoci basati su timestamp per evitare sovrascritture.

### Out of scope

- Implementare automazioni esterne o script dedicati.
- Modificare altre skill.
- Cambiare il formato generale di `PRD.md` e `PLAN.md`.

## 5. Requisiti funzionali

- [RF-1] La skill deve indicare di verificare l'esistenza di `docs/History`.
- [RF-2] La skill deve indicare di creare `docs/History` se assente.
- [RF-3] La skill deve indicare di archiviare `docs/PRD.md` e `docs/PLAN.md` al completamento dello sviluppo.
- [RF-4] I file archiviati devono usare nomi univoci, ad esempio `PRD-<giorno_mese_anno_data_ora>.md` e `PLAN-<giorno_mese_anno_data_ora>.md`.

## 6. Requisiti non funzionali

- Le istruzioni devono restare concise e operative.
- La modifica non deve introdurre dipendenze o comandi obbligatori non necessari.
- La convenzione deve preservare lo storico senza sovrascritture.

## 7. Vincoli tecnici

- La source of truth da archiviare resta `docs/PRD.md` e `docs/PLAN.md`.
- La directory prevista e `docs/History`.
- La modifica riguarda il file locale della skill in `C:\Users\Paolo\.codex\skills\custom\dotnet-task-decomposition\SKILL.md`.

## 8. Acceptance criteria

- [AC-1] La skill contiene una sezione o step che descrive l'archiviazione finale.
- [AC-2] Lo step specifica controllo e creazione di `docs/History`.
- [AC-3] Lo step specifica copia di `docs/PRD.md` e `docs/PLAN.md` con nomi univoci.
- [AC-4] L'output finale della skill include lo stato dell'archiviazione.

## 9. Definizione di completamento

Il task e completato quando:

- la skill e aggiornata;
- le istruzioni sono verificate tramite lettura locale;
- `docs/PLAN.md` e aggiornato con esito e validazione;
- una copia storica di `PRD.md` e `PLAN.md` e presente in `docs/History`.

## 10. Note e decisioni

- La convenzione timestamp sara descritta come `dd_MM_yyyy_HHmmss` per avere nomi leggibili e ordinabili.
