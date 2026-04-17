# PLAN

## 1. Riferimento

Questo piano implementa quanto definito in `docs/PRD.md`.

## 2. Strategia generale

Aggiornare in modo puntuale la skill locale `dotnet-task-decomposition`, aggiungendo al workflow uno step finale di archiviazione dei documenti. La validazione sara testuale: rilettura della skill e verifica delle stringhe chiave.

## 3. Fasi

### Phase 1 - Aggiornamento workflow di archiviazione

**Obiettivo**
Integrare nella skill la gestione di `docs/History` e la copia finale di `docs/PRD.md` e `docs/PLAN.md` con nomi univoci.

**Attivita**

- Leggere la skill esistente.
- Aggiungere uno step finale di archiviazione dopo l'aggiornamento del piano.
- Aggiornare l'output finale richiesto includendo l'esito dell'archiviazione.
- Verificare la presenza delle istruzioni tramite ricerca testuale.
- Archiviare i documenti correnti in `docs/History` a completamento fase.

**File attesi**

- `C:\Users\Paolo\.codex\skills\custom\dotnet-task-decomposition\SKILL.md`
- `docs/PRD.md`
- `docs/PLAN.md`
- `docs/History/PRD-<timestamp>.md`
- `docs/History/PLAN-<timestamp>.md`

**Validazione**

- Verifica testuale delle istruzioni aggiunte alla skill.
- Verifica esistenza dei file archiviati in `docs/History`.

**Definition of done**

- La skill descrive controllo/creazione di `docs/History`.
- La skill descrive copia di `docs/PRD.md` e `docs/PLAN.md` con nomi univoci.
- Il piano riporta stato, file modificati, validazione ed esito.

**Stato**
COMPLETED

**Note**

- Skill aggiornata con step finale di archiviazione.
- Validazione testuale completata tramite `Select-String`.
- File storici previsti:
  - `docs/History/PRD-17_04_2026_085949.md`
  - `docs/History/PLAN-17_04_2026_085949.md`
- Nessun codice applicativo coinvolto.

## 4. Dipendenze e blocchi

- Nessun blocco aperto.

## 5. Decision log

- 2026-04-17: definita una sola fase perche la modifica e documentale e circoscritta.
- 2026-04-17: aggiunto alla skill lo step `Archiviare i documenti a sviluppo completato`.

## 6. Stato complessivo

- Phase 1: COMPLETED

## 7. Prossima azione

Usare la skill aggiornata nei prossimi task multi-step; a sviluppo concluso, archiviare `docs/PRD.md` e `docs/PLAN.md` in `docs/History`.
