# Esempio causalità: Deploy frequency e bug — Correlazione mediata

Materiali di supporto al libro "[KPI the Right Way](https://leanpub.com/kpi)" di Francesco Fullone.

*Riferimento: Capitolo 7.6, Esempio 2*

## Osservazione

"Team engineering che fanno più deploy hanno meno bug in production."

**Correlazione osservata:** deploy frequency su, bug count giù.

## Analisi con le 3 domande critiche

**Reverse causality:** meno bug permettono più deploy? Possibile — team con codebase stabile si fidano di mettere in produzione frequentemente.

**Confounding variable:** team skill causa entrambi? Molto probabile — team bravi scrivono codice di qualità (meno bug) e hanno buone pratiche (rilasciano spesso).

**Coincidenza o pratiche collegate?** Team che rilasciano spesso hanno anche test automation, code review rigorosi, monitoring avanzato. Sono queste pratiche che riducono i bug, non la deploy frequency di per sé.

## Checklist dei 5 test

| Test | Risultato |
|---|---|
| Correlazione | Sì — deploy frequency e bug si muovono inversamente |
| Precedenza temporale | Ambiguo — crescono/calano insieme nel tempo |
| Variabili confondenti | Sì — team skill e pratiche engineering |
| Meccanismo plausibile | Parziale — deploy più frequenti non eliminano bug direttamente |
| Esperimento controllato | Non fatto (difficile isolare il fattore) |

**Verdetto: 2/5 — Correlazione mediata, non causalità diretta**

## Cosa fare in pratica

Invece di usare "deploy frequency" come proxy di quality, misurare direttamente:
- **Test coverage %** — causale: più test, meno bug
- **Code review time** — causale: review veloce, bug trovati prima
- **Mean Time To Detection** — causale: monitoring migliore, bug trovati prima che facciano danno

Queste sono metriche causali vere, non proxy correlati.

## Lezione

Una correlazione mediata non è falsa, ma agire sul mediatore sbagliato non produce risultati. Non si migliorano i bug forzando deploy più frequenti. Si migliorano i bug investendo nelle pratiche che permettono sia deploy frequenti che meno bug.

---

*Licenza: CC BY-NC-SA 4.0 — Daruma Consulting di Francesco Fullone*
