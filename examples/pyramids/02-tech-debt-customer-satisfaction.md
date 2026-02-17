# Esempio: Tech debt verso soddisfazione utente

Materiali di supporto al libro "[KPI the Right Way](https://leanpub.com/kpi)" di Francesco Fullone.

*Riferimento: Capitolo 8, Esempio 2*

## Carte pescate

- **Evento (Tecnico):** Ridotto tech debt critico (da 120 issue a 40 issue)
- **Obiettivo:** Migliorare la soddisfazione utente

## Narrativa

Il tech debt critico blocca lo sviluppo di nuove feature e causa bug ricorrenti. Riducendo il debt, il team engineering può rilasciare feature più velocemente e con meno bug. Feature più rapide + meno bug = esperienza utente migliore = customer satisfaction più alta.

## Assunzioni

1. Il tech debt era effettivamente il collo di bottiglia (non l'organizzazione) — **Rischio medio**
2. Ridurre tech debt porta a velocity maggiore (si assume +30%) — **Rischio medio**
3. Velocity maggiore porta a più feature utili rilasciate — **Rischio basso**
4. Più feature + meno bug portano a CSAT migliore — **Rischio basso**

**Assunzione più rischiosa:** #1 — il collo di bottiglia potrebbe essere organizzativo, non tecnico.

## KPI Bridge

**Scelto: Customer Satisfaction Score (CSAT) + Bug Reopening Rate**

Il CSAT misura la soddisfazione percepita. Il Bug Reopening Rate misura la qualità (meno tech debt = meno bug che ritornano).

- CSAT: survey post-interazione, scala 1-5, target da 3.8 a 4.2 in 6 mesi
- Bug Reopening Rate: % bug riaperti entro 30gg, target da 25% a < 10%

## Catena completa

```
EVENTO: Ridotto tech debt critico (120 → 40 issue)
    ↓
NARRATIVA: Meno debt → velocity + qualità → esperienza migliore
    ↓
ASSUNZIONI: Debt era bottleneck, velocity migliora, UX migliora
    ↓
KPI BRIDGE: CSAT (3.8 → 4.2) + Bug Reopening Rate (25% → <10%)
    ↓
OBIETTIVO: Migliorare customer satisfaction
```

---

*Licenza: CC BY-NC-SA 4.0 — Daruma Consulting di Francesco Fullone*
