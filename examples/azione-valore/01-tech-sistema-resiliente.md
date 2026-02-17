# Esempio piramide: Scalabilità infrastruttura — Fintech scaleup

Materiali di supporto al libro "[KPI the Right Way](https://leanpub.com/kpi)" di Francesco Fullone.

*Riferimento: Capitolo 10, Esempio 1 — Tech/Engineering*

## Contesto

Il CTO di una scaleup fintech vede un pattern preoccupante: 8 incident critici negli ultimi 3 mesi, contro i 2-3 "normali". Il team sta crescendo (da 15 a 35 engineer in 12 mesi), il traffico cresce (3x year-over-year), ma l'infrastruttura è ancora quella di una startup da 10 persone. Il board chiede: "Vogliamo un'infrastruttura resiliente e scalabile."

## Piramide completa

### IMPACT (North Star)

**System Uptime > 99.9%** — Il numero che il business vede. Se il sistema è down, i clienti non possono usare il prodotto e il revenue si ferma.

### OUTCOME

- MTTR < 1h
- Incident rate < 2/mese
- User-reported bugs < 10/mese

### OUTPUT

- Deploy frequency 10/settimana (vs 3 attuali)
- Test coverage > 85% (vs 60%)
- Code review time < 4h (vs 2 giorni)

### ACTIVITY

Sprint planning, Test-Driven Development, automated testing, monitoring setup, incident response drills, post-mortem after every incident.

## Visualizzazione

```
         ▲ IMPACT
        ╱ ╲
       ╱   ╲    System Uptime: > 99.9%
      ╱     ╲
     ╱───────╲
    ╱ OUTCOME ╲
   ╱───────────╲  MTTR: < 1h
  ╱   OUTPUT    ╲ Incident rate: < 2/mese
 ╱───────────────╲ User-reported bugs: < 10/mese
╱    ACTIVITY     ╲
─────────────────── Deploy freq: 10/sett | Test cov: >85%
                    Code review: < 4h

                    TDD, monitoring, incident drills,
                    post-mortem, sprint planning
```

## Catena causale (1 frase)

"TDD e automated testing (activity) → deploy frequenti con test coverage alto (output) → MTTR e incident rate ridotti (outcome) → system uptime garantito (impact)."

## Lezione chiave

Senza piramide, il team potrebbe ottimizzare per "deploy frequency" senza capire **perché** serve. Con la piramide, è chiaro: deploy frequency non è il goal, è un mezzo per raggiungere uptime.

---

*Licenza: CC BY-NC-SA 4.0 — Daruma Consulting di Francesco Fullone*
