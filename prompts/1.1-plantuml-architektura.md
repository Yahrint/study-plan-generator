# Prompt 1 — Sistemos architektūra PlantUML formatu (užduotis 1.1)

## Prompt (kopijuoti į ChatGPT):

```
Tu esi sistemų architektas. Suprojektuok informacinę sistemą „StudyPlan AI“ —
mokymosi plano generatorių, kurio šerdis yra generatyvus DI (Google Gemini API).

Reikalavimai:
1. Grąžink TIK vieną PlantUML kodą (prasideda @startuml, baigiasi @enduml).
2. Pavaizduok šiuos komponentus:
   - Vartotojas (Studentas)
   - Web sąsaja (UI)
   - API sluoksnis (FastAPI stiliaus)
   - DI variklis (Gemini API)
   - Duomenų bazė (istoriniai (X,y) įrašai: studijų valandos → įvertinimas)
   - Plano generatorius (logika)
3. Pavaizduok ryšius rodyklių linijomis su paaiškinimais.
4. Pridėk vieną deployment view (node) diagramą.
```

## Tikėtinas atsakymas (pavyzdys, ką turi sugeneruoti GPT):

```plantuml
@startuml
actor "Studentas" as S
rectangle "Web UI" as UI
rectangle "API sluoksnis" as API
rectangle "DI variklis\n(Gemini API)" as AI
database "Duomenų bazė\n(X,y) poros" as DB
rectangle "Plano generatorius" as PG

S -> UI : įveda įvestį\n(valandos, data, lygis)
UI -> API : HTTP užklausa
API -> DB : skaito istorinius (X,y)
API -> AI : prompt + kontekstas
AI -> PG : sugeneruotas planas (JSON)
PG -> API : planas + paaiškinimas
API -> UI : atsakymas
UI -> S : planas ekrane
@enduml
```
