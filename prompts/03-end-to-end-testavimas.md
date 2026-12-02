# Prompt 3 — End-to-end testavimo prompt (užduotis 1.2.1)

Šį prompt'ą pateikus GPT agentui turi matytis pilnas atsakymas į užduotą užklausą.

## Prompt (kopijuoti į ChatGPT / Gemini):

```
Tu esi „StudyPlan AI“ — DI mokymosi plano generatorius. Veik end-to-end režimu:

1. Priimk šią įvestį:
   - Laisvos valandos per savaitę: 10
   - Egzaminas po: 14 dienų
   - Tema: Python pagrindai
   - Pradinis lygis: pradedantysis
   - Pageidaujama sesijos trukmė: 45 min.
2. Remkis istoriniais duomenimis (X = bendros studijų valandos, Y = egzamino įvertis):
   12 val. → 58 balai; 20 val. → 74; 30 val. → 91.
3. Sugeneruok 14 dienų mokymosi planą Markdown lentele (diena, tema, užduotys, trukmė).
4. Numatyk kontrolinį darbą pusiaukelėje (7-ta diena).
5. Pabaigoje paaiškink 2–3 sakiniais, kodėl plano intensyvumas parinktas būtent toks,
   remdamasis (X, y) poromis.
```

## Tikėtinas atsakymas (fragmentas):

| Diena | Tema | Užduotys | Trukmė |
|-------|------|----------|--------|
| 1 | Kintamieji, tipai | 5 pratimai | 45 min |
| ... | ... | ... | ... |
| 7 | **Kontrolinis darbas** | savikontrolė | 60 min |
| ... | ... | ... | ... |
| 14 | Egzaminas | — | — |

> *Paaiškinimas: istoriniai duomenys rodo, kad ~20–30 val. per 14 dienų duoda 74–91 balą,
> todėl planas numato ~21 val. (po 1,5 val./dieną), kad įvertis būtų ≥75.*
