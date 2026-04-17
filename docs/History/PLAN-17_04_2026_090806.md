# PLAN

## 1. Riferimento

Questo piano implementa quanto definito in `docs/PRD.md`.

## 2. Strategia generale

Aggiornare la skill locale `dotnet-task-decomposition` con una regola di consenso iniziale. La validazione sara testuale tramite ricerca delle frasi chiave nella skill aggiornata, poi verranno archiviati PRD e PLAN correnti in `docs/History`.

## 3. Fasi

### Phase 1 - Gate di consenso per task corposi

**Obiettivo**
Richiedere conferma esplicita prima di applicare la decomposizione documentale a task corposi, grandi, ambigui, rischiosi o multi-step.

**Attivita**

- Aggiornare la skill con uno step iniziale di consenso.
- Definire comportamento per risposta affermativa.
- Definire comportamento per risposta negativa.
- Mantenere il workflow esistente quando la skill viene accettata.
- Validare testualmente la modifica.
- Archiviare i documenti correnti in `docs/History`.

**File attesi**

- `C:\Users\Paolo\.codex\skills\custom\dotnet-task-decomposition\SKILL.md`
- `docs/PRD.md`
- `docs/PLAN.md`
- `docs/History/PRD-<timestamp>.md`
- `docs/History/PLAN-<timestamp>.md`

**Validazione**

- Verifica testuale nella skill per consenso iniziale, risposta affermativa e risposta negativa.
- Verifica esistenza dei file storici.

**Definition of done**

- La skill chiede conferma prima della decomposizione per task corposi.
- La skill procede con PRD/PLAN solo con risposta affermativa.
- La skill procede senza decomposizione documentale con risposta negativa.
- Lo storico contiene PRD e PLAN finali.

**Stato**
COMPLETED

**Note**

- Skill aggiornata con step iniziale `Chiedere consenso per task corposi`.
- Validazione testuale completata tramite `Select-String`.
- File storici previsti:
  - `docs/History/PRD-17_04_2026_090806.md`
  - `docs/History/PLAN-17_04_2026_090806.md`
- Nessun codice applicativo coinvolto.

## 4. Dipendenze e blocchi

- Nessun blocco aperto.

## 5. Decision log

- 2026-04-17: definita una sola fase perche la modifica e documentale e circoscritta.
- 2026-04-17: aggiunto gate di consenso prima della decomposizione documentale.

## 6. Stato complessivo

- Phase 1: COMPLETED

## 7. Prossima azione

Applicare il gate di consenso nei prossimi task corposi: decomposizione solo con risposta affermativa, esecuzione diretta senza PRD/PLAN con risposta negativa.
