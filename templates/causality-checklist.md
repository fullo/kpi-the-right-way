# Template: Causality Checklist
Materiali di supporto al libro "[KPI the Right Way](https://leanpub.com/kpi)" di Francesco Fullone.

*Riferimento: Capitolo 7.6 — Correlazione vs causalità, Capitolo 10 — Piramide dell'Impatto*

## Istruzioni

Questa checklist serve a verificare se una relazione tra due KPI (o tra un'azione e un risultato) è causale o solo correlata. Da usare ogni volta che si sente dire "X causa Y" oppure "quando X sale, Y migliora".

## Checklist: 5 test di causalità

Per ogni relazione sospetta, compilare tutti e 5 i test.

```
RELAZIONE DA VERIFICARE:
"[X] causa [Y]"

Esempio: "Più email inviate causa più vendite"
```

### Test 1 — Correlazione

```
X e Y si muovono insieme nei dati?
[ ] Sì — quando X sale, Y sale (o scende)
[ ] No — nessun pattern osservabile

Se No: non c'è nemmeno correlazione. La relazione non esiste.
Se Sì: proseguire. Correlazione necessaria, ma non sufficiente.
```

### Test 2 — Precedenza temporale

```
X precede Y nel tempo?
[ ] Sì — X cambia prima, Y cambia dopo
[ ] No — cambiano insieme o Y cambia prima
[ ] Non verificabile — i dati non hanno granularità temporale sufficiente

Se No: possibile reverse causality (Y causa X, non il contrario).
Se non verificabile: servono dati con timestamp più granulari.
```

### Test 3 — Variabili confondenti

```
Esiste una variabile Z che potrebbe causare sia X che Y?
[ ] Nessuna identificata (buon segno, ma non certezza)
[ ] Sì, possibile confounding: [Z = _______________]
[ ] Sì, probabile confounding: [Z = _______________]

Confounding comuni da verificare:
- Stagionalità (mese, trimestre, festività)
- Crescita organica (il business cresce comunque)
- Fattori esterni (mercato, competitor, regolamentazione)
- Selection bias (il campione non è rappresentativo)
- Simultaneità (un terzo evento ha causato entrambi)
```

### Test 4 — Meccanismo plausibile

```
Esiste una spiegazione logica di COME X causa Y?
[ ] Sì — il meccanismo è: [_________________________]
[ ] Parziale — il meccanismo ha buchi: [______________]
[ ] No — non si riesce a spiegare come X causerebbe Y

Se No: probabile correlazione spuria.
Se Parziale: le assunzioni deboli sono: [______________]
```

### Test 5 — Esperimento controllato

```
Si è fatto (o si potrebbe fare) un test controllato?
[ ] A/B test fatto — risultato: [____________________]
[ ] A/B test fattibile — design: [___________________]
[ ] Pilot/quasi-esperimento fatto — risultato: [______]
[ ] Non testabile direttamente

Se non testabile: quale proxy experiment si potrebbe fare?
[________________________________________________]
```

## Verdetto

```
Test superati: ___/5

5/5: Causalità robusta — agire con fiducia
4/5: Causalità probabile — agire con monitoraggio
3/5: Causalità possibile — testare prima di investire
2/5: Correlazione sospetta — non basare decisioni su questo
1/5: Correlazione spuria — scartare la relazione
0/5: Nessuna relazione — non esiste collegamento
```

## Red Flags — Frasi che mascherano correlazione come causalità

- "Quando facciamo X, Y migliora" → correlazione, non causalità
- "Abbiamo fatto X, poi Y è successo" → post hoc ergo propter hoc
- "È ovvio che X causa Y" → assunzione non testata
- "I dati mostrano che X e Y sono collegati" → collegati non significa causati
- "Le aziende che fanno X hanno Y migliore" → survivorship bias o reverse causality

---

*Licenza: CC BY-NC-SA 4.0 — Daruma Consulting di Francesco Fullone*
