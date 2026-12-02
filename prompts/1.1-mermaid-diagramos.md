# Prompt 2 — tos pačios sistemos perkėlimas į Mermaid (užduotis 1.1)

## Prompt (kopijuoti į ChatGPT):

```
Turiu informacinę sistemą „StudyPlan AI“ (mokymosi plano generatorius su Gemini API).
Konvertuok jos architektūrą į Mermaid diagramas. Grąžink TIK Mermaid kodą:

1. flowchart LR — end-to-end užklausos kelias nuo vartotojo įvesties iki plano išvesties.
2. sequenceDiagram — sąveika: Studentas → UI → API → Gemini API → Duomenų bazė → Studentas.
3. classDiagram — klasės: Studentas, StudyPlan, StudySession, GeminiClient.

Kiekvieną diagramą atskirk antrašte (## 1. ...).
```

## Tikėtinas atsakymas (pavyzdys):

```mermaid
flowchart LR
    A[Studentas] -->|įvestis| B[Web UI]
    B --> C[API sluoksnis]
    C --> D[Gemini API]
    C --> E[("Duomenų bazė: X,y porų")]
    D --> F[Plano generatorius]
    F --> B
    B -->|planas| A
```

```mermaid
sequenceDiagram
    participant S as Studentas
    participant UI as Web UI
    participant API as API
    participant G as Gemini API
    participant DB as Duomenų bazė
    S->>UI: įveda valandas, datą, lygį
    UI->>API: POST /plan
    API->>DB: SELECT istorines (X,y) poras
    API->>G: prompt + kontekstas
    G-->>API: sugeneruotas planas
    API-->>UI: JSON atsakymas
    UI-->>S: planas ekrane
```
