# Esempio causalità: Email e vendite — Correlazione spuria stagionale

Materiali di supporto al libro "[KPI the Right Way](https://leanpub.com/kpi)" di Francesco Fullone.

*Riferimento: Capitolo 7.6, Esempio 1*

## Osservazione

"Nei mesi in cui inviamo più email, le vendite aumentano. Quindi più email = più vendite."

## Analisi

**Correlazione osservata:** email inviate su, vendite su.

**È causalità?** No.

**Variabile confondente:** stagionalità. Dicembre = più email (campagne natalizie) + più vendite (festività). Le email non causano le vendite. Entrambe sono causate da dicembre. Se si inviano 3x email a febbraio, le vendite non triplicano.

## Checklist dei 5 test

| Test | Risultato |
|---|---|
| Correlazione | Sì — email e vendite si muovono insieme |
| Precedenza temporale | Ambiguo — entrambe salgono nello stesso periodo |
| Variabili confondenti | Sì — stagionalità causa entrambe |
| Meccanismo plausibile | Debole — le email hanno un effetto, ma non di questa entità |
| Esperimento controllato | Non fatto |

**Verdetto: 1/5 — Correlazione spuria**

## Come si sarebbe potuto testare

A/B test randomizzato. Gruppo A: email standard (1/settimana). Gruppo B: +50% email (1.5/settimana). Stesso mese, stesso prodotto, stesso target. Se il Gruppo B non aumenta vendite significativamente, le email non causano vendite — era correlazione spuria stagionale.

## Lezione

Attenzione alla stagionalità come variabile confondente. Ogni volta che due metriche salgono "insieme", chiedersi: c'è un fattore esterno che le muove entrambe?

---

*Licenza: CC BY-NC-SA 4.0 — Daruma Consulting di Francesco Fullone*
