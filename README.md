# 📚 StudyPlan AI — DI valdomas mokymosi plano generatorius

**Autoriai:** dviejų studentų komanda
**Dalykas:** 1 darbas — informacinė sistema su generatyviu dirbtiniu intelektu

## Apžvalga

**StudyPlan AI** yra informacinė sistema, kurios šerdis — generatyvus dirbtinis intelektas
(Google Gemini API). Sistema priima studento įvestį (laisvas valandas per savaitę,
pažangumo lygį, egzaminų datas, pageidaujamą mokymosi tempą), analizuoja istorinius
(X, y) duomenis (studijų valandos → galutinis įvertinimas) ir **generuoja personalizuotą
mokymosi planą**: paskirsto temas pagal dienas, numato kontrolinius darbus ir pateikia
paaiškinimą, kodėl planas sudarytas būtent taip.

Sistemos architektūra pirmiausia projektuojama **PlantUML**, o tada perkeliama į **Mermaid**
diagramas (žr. [`/prompts`](prompts)).

## Katalogų struktūra

```
study-plan-generator/
├── README.md                  ← šis failas
├── 1.2.2_study_plan_gemini.ipynb  ← 1.2.2: Colab prototipas su Gemini API
├── 1.4_cnn_studyplan.ipynb        ← 1.4: CNN užklausų vaizdų klasifikavimui
├── 1.5a_one_image_studyplan.ipynb ← 1.5a: vieno vaizdo klasifikavimas (iš anksto apmokytas modelis)
├── 1.5b_transfer_learning_studyplan.ipynb ← 1.5b: transfer learning ant užklausų vaizdų
├── 1.3a_nn_studyplan.ipynb               ← 1.3a: Neuroninis tinklas su savo duomenimis
├── 1.3b_decision_forests_studyplan.ipynb ← 1.3b: Decision Forests su savo duomenimis
├── prompts/                   ← prompt'ai pagal užduoties dalis
│   ├── 1.1-plantuml-architektura.md   ← 1.1: PlantUML architektūra
│   ├── 1.1-mermaid-diagramos.md       ← 1.1: Mermaid diagramos
│   └── 1.2.1-end-to-end-testavimas.md ← 1.2.1: testavimo prompt'ai
└── data/                      ← (X, y) poros (1.2.1)
    ├── study_sessions.csv     ← visi 26 įrašai (X požymiai + y: exam_score Y, passed)
    ├── train.csv              ← 20 mokymo (X, y) porų (1.3)
    ├── test.csv               ← 6 testavimo (X, y) poros (1.3)
    └── queries.csv            ← 144 tekstinių užklausų (X, y) poros (1.4)
```

## End-to-end pavyzdžiai (min. 3)

### Pavyzdys 1 — „Silpnas startas, stiprus finišas"
- **Įvestis:** 6 val./sav., pradinis lygis „pradedantysis", egzaminas po 14 dienų, tema — Python.
- **DI atsakas:** 14 dienų planas, po 45 min. per dieną, akcentuojami praktiniai uždaviniai,
  kontrolinis darbas 7-tą dieną.
- **Išvestis:** lentelė Markdown formatu + motyvacinė pastaba.

### Pavyzdys 2 — „Daug laiko, mažai disciplinos"
- **Įvestis:** 20 val./sav., lygis „pažengęs", egzaminas po 30 dienų, tema — duomenų struktūros.
- **DI atsakas:** planas su pasikartojimu (spaced repetition), 2 sesijos per dieną,
  kas 5-tą dieną — „laisva diena".
- **Išvestis:** planas + įspėjimas, kad 20 val. be pertraukų mažina efektyvumą.

### Pavyzdys 3 — „Egzaminas rytoj"
- **Įvestis:** 2 val. iki egzamino, tema — santrauka iš pateiktų skaidrių.
- **DI atsakas:** greito kartojimo planas: 3 temos ciklai po 30 min. su 10 min. pertraukomis.
- **Išvestis:** kompaktiškas „crash course" planas.

## Užduočių dalių žemėlapis

| Dalis | Vieta | Turinys |
|---|---|---|
| 1.1 | `prompts/1.1-plantuml-architektura.md`, `prompts/1.1-mermaid-diagramos.md` | Prompt'ai sistemai sukurti per PlantUML, tada per Mermaid |
| 1.2.1 | `data/study_sessions.csv`, `prompts/1.2.1-end-to-end-testavimas.md` | (X, y) poros + testavimo prompt'ai (3 end-to-end pavyzdžiai) |
| 1.2.2 | `1.2.2_study_plan_gemini.ipynb` | Colab prototipas su Gemini API: apžvalga, paaiškintas kodas, E2E procesas, vizualizacija |
| 1.3 | `1.3a_nn_studyplan.ipynb`, `1.3b_decision_forests_studyplan.ipynb` | NN ir Decision Forests su savo duomenimis (terminas 2025-10-12) |
| 1.4 | `1.4_cnn_studyplan.ipynb`, `data/queries.csv` | CNN klasifikuoja užklausos vaizdą į plano tipą (4 klasės) |
| 1.5 | `1.5a_one_image_studyplan.ipynb`, `1.5b_transfer_learning_studyplan.ipynb` | vieno vaizdo klasifikavimas + transfer learning su savo duomenimis |

## Kaip paleisti prototipą

1. Atidaryk `1.2.2_study_plan_gemini.ipynb` Google Colab aplinkoje (arba File → Upload notebook iš GitHub).
2. Įvesk savo `GOOGLE_API_KEY` (Google AI Studio → API key).
3. Paleisk visas celes — sistema nuo įvesties iki išvesties veiks end-to-end.
