# Esempio: Feature collaborative editing verso revenue

Materiali di supporto al libro "[KPI the Right Way](https://leanpub.com/kpi)" di Francesco Fullone.

*Riferimento: Capitolo 8, Esempio 1*

## Carte pescate

- **Evento (Tecnico):** Lanciata nuova feature collaborative editing
- **Obiettivo:** Aumentare il revenue

## Narrativa

La feature collaborative editing permette ai team di lavorare insieme in tempo reale. Questo aumenta il valore percepito per i clienti che lavorano in team (70% della base). I team plan hanno un ARPU più alto degli individual plan (€50/mese vs €15/mese). Se la feature convince più utenti individual a passare a team plan, il revenue cresce.

## Assunzioni

1. La feature sarà effettivamente usata — **Rischio medio** (dipende da UX e awareness)
2. Uso della feature porta a percezione di valore maggiore — **Rischio basso** (ragionevole)
3. Valore maggiore porta a upgrade a team plan — **Rischio alto** (molti fattori in gioco)
4. Adoption sarà alta (>30% utenti attivi) — **Rischio medio** (dipende da promozione)

**Assunzione più rischiosa:** #3 — l'upgrade dipende anche da pricing, timing, alternative.

## KPI Bridge

**Scelto: Conversion rate Individual → Team Plan**

Misura direttamente il comportamento desiderato: utenti che passano da piano singolo a piano team. Se la feature funziona, questo rate dovrebbe salire.

- Baseline: 5% utenti individual fanno upgrade a team/mese
- Target: 8% entro 3 mesi
- Drill-down: % di nuovi team plan che hanno usato collaborative editing almeno 1x

**KPI scartati:**
- Revenue totale — troppo generico, non cattura il legame causale
- Numero di deal chiusi — output, non outcome
- NPS — troppo qualitativo per questo scenario

## Catena completa

```
EVENTO: Lanciata feature collaborative editing
    ↓
NARRATIVA: Team collaboration → valore percepito → upgrade plan
    ↓
ASSUNZIONI: Feature usata, valore percepito, upgrade comportamento
    ↓
KPI BRIDGE: Conversion rate Individual → Team Plan (5% → 8%)
    ↓
OBIETTIVO: Aumentare revenue
```

---

*Licenza: CC BY-NC-SA 4.0 — Daruma Consulting di Francesco Fullone*
