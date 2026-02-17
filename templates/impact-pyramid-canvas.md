# Template: Impact Pyramid Canvas
Materiali di supporto al libro "[KPI the Right Way](https://leanpub.com/kpi)" di Francesco Fullone.

*Riferimento: Capitolo 10 — Esercizio "La Piramide dell'impatto"*

## Istruzioni

Questo canvas guida nella costruzione di una piramide completa dall'attività quotidiana all'impatto business. Compilare dal vertice (Impact) alla base (Activity): prima si definisce dove si vuole arrivare, poi si costruisce la strada.

## Canvas

### 1. IMPACT — Cosa cambia per il business (North Star Metric)

```
NORTH STAR METRIC: [Nome KPI]
Formula: [Come si calcola]
Valore attuale: [X]
Target: [Y] entro [periodo]

Perché questa è la North Star:
[1-2 frasi — perché questa metrica riassume il valore creato?]
```

### 2. OUTCOME — Cosa cambia per l'utente

```
OUTCOME KPI #1: [Nome]
  Formula: [___]  |  Attuale: [X]  |  Target: [Y]  |  Owner: [Chi]

OUTCOME KPI #2: [Nome]
  Formula: [___]  |  Attuale: [X]  |  Target: [Y]  |  Owner: [Chi]

OUTCOME KPI #3: [Nome]
  Formula: [___]  |  Attuale: [X]  |  Target: [Y]  |  Owner: [Chi]
```

### 3. OUTPUT — Cosa si consegna

```
OUTPUT KPI #1: [Nome]
  Formula: [___]  |  Attuale: [X]  |  Target: [Y]  |  Owner: [Chi]

OUTPUT KPI #2: [Nome]
  Formula: [___]  |  Attuale: [X]  |  Target: [Y]  |  Owner: [Chi]

OUTPUT KPI #3: [Nome]
  Formula: [___]  |  Attuale: [X]  |  Target: [Y]  |  Owner: [Chi]
```

### 4. ACTIVITY — Cosa si fa ogni giorno

```
ATTIVITÀ PRINCIPALI:
1. [Attività #1 — chi la fa, frequenza]
2. [Attività #2 — chi la fa, frequenza]
3. [Attività #3 — chi la fa, frequenza]
4. [Attività #4 — chi la fa, frequenza]
```

## Visualizzazione piramide

```
         ▲ IMPACT
        ╱ ╲
       ╱   ╲    [North Star]: [attuale] → [target]
      ╱     ╲
     ╱───────╲
    ╱ OUTCOME ╲
   ╱───────────╲  [Outcome KPI #1]: [attuale] → [target]
  ╱   OUTPUT    ╲ [Outcome KPI #2]: [attuale] → [target]
 ╱───────────────╲ [Outcome KPI #3]: [attuale] → [target]
╱    ACTIVITY     ╲
─────────────────── [Output KPI #1]: [attuale] → [target]
                    [Output KPI #2]: [attuale] → [target]
                    [Output KPI #3]: [attuale] → [target]

                    [Attività 1, 2, 3, 4...]
```

## Verifica catena causale

Per ogni collegamento tra livelli, verificare:

- [ ] Activity → Output: le attività quotidiane producono gli output previsti?
- [ ] Output → Outcome: gli output consegnati cambiano effettivamente il comportamento dell'utente?
- [ ] Outcome → Impact: i cambiamenti dell'utente impattano la North Star?
- [ ] Ci sono livelli saltati? (Se sì, la piramide è incompleta)
- [ ] C'è un'attività che non porta a nessun output significativo? (Se sì, eliminarla)

```
CATENA IN 1 FRASE:
"[Attività] → [Output] → [Outcome] → [Impact]"

Esempio: "TDD e automated testing → deploy frequenti con test coverage alto
→ MTTR e incident rate ridotti → system uptime garantito"
```

---

*Licenza: CC BY-NC-SA 4.0 — Daruma Consulting di Francesco Fullone*
