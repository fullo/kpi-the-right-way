# Esempio causalità: Chat support e conversion — A/B test come gold standard

Materiali di supporto al libro "[KPI the Right Way](https://leanpub.com/kpi)" di Francesco Fullone.

*Riferimento: Capitolo 7.6 — Metodo 1: Esperimento controllato*

## Domanda

"Aggiungere chat support aumenta il conversion rate?"

## Design dell'esperimento

**Tipo:** A/B test randomizzato (gold standard per causalità).

**Setup:**
- Gruppo A (controllo): no chat support
- Gruppo B (trattamento): con chat support
- Tutto il resto identico (stesso prodotto, stesso periodo, stesso traffico)
- Assegnazione: random al 50%

**Metrica primaria:** Conversion rate (visitatore → cliente pagante)

**Durata:** 4 settimane (per avere significatività statistica)

## Risultati (ipotizzati)

```
Gruppo A (no chat):   conversion rate 3.2% (su 5.000 visitatori)
Gruppo B (con chat):  conversion rate 4.1% (su 5.000 visitatori)
Differenza: +0.9 punti percentuali (+28%)
p-value: 0.003 (statisticamente significativo)
```

## Checklist dei 5 test

| Test | Risultato |
|---|---|
| Correlazione | Sì — chat presente, conversion più alta |
| Precedenza temporale | Sì — chat attivata prima, conversion misurata dopo |
| Variabili confondenti | Controllate — randomizzazione elimina confounding |
| Meccanismo plausibile | Sì — chat risolve dubbi in tempo reale, riduce attrito |
| Esperimento controllato | Sì — A/B test con p-value < 0.05 |

**Verdetto: 5/5 — Causalità robusta**

## Lezione

L'A/B test è l'unico metodo che permette di dire con sicurezza "X causa Y". La randomizzazione elimina le variabili confondenti. Se non si può fare un A/B test, si possono usare analisi temporali o domande critiche, ma con meno certezza.

---

*Licenza: CC BY-NC-SA 4.0 — Daruma Consulting di Francesco Fullone*
