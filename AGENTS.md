# AGENTS.md

## Scopo

Questo repository usa un workflow guidato da documenti per gestire task grandi o multi-step.

## Source of truth

Prima di fare qualunque modifica al codice, leggi sempre:

1. `docs/PRD.md`
2. `docs/PLAN.md`

## Regole operative

- `docs/PRD.md` definisce obiettivi, scope, vincoli e acceptance criteria.
- `docs/PLAN.md` definisce le fasi operative per arrivare al risultato.
- Se il task è grande, ambiguo o impatta più aree del progetto:
  - non partire direttamente dal codice;
  - aggiorna prima `docs/PLAN.md`;
  - spezza il lavoro in fasi piccole, verificabili e con valore autonomo.
- Esegui una sola fase per volta.
- Non iniziare la fase successiva se la fase corrente non è validata.

## Per ogni fase

Per ogni fase devi:

1. identificare i file da toccare;
2. descrivere il cambiamento previsto;
3. implementare il cambiamento minimo necessario;
4. eseguire validazioni locali;
5. aggiornare `docs/PLAN.md` con stato, note, blocchi ed esito.

## Validazione

Ogni fase deve avere:

- criterio di completamento;
- test o verifiche manuali;
- eventuali rischi residui.

Se i test falliscono:

- fermati;
- correggi il problema;
- non procedere alla fase successiva finché la validazione non passa.

## Cambi di piano

Se durante il lavoro emergono:

- vincoli non previsti,
- dipendenze mancanti,
- mismatch tra codice e requisiti,

aggiorna `docs/PLAN.md` prima di continuare.

Se cambia il risultato atteso, aggiorna anche `docs/PRD.md`.

## Output atteso

Quando concludi una fase, riporta sempre:

- fase completata;
- file modificati;
- test eseguiti;
- esito;
- prossimo step consigliato.
