# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Screens]
    L1[Flame kitchen]
    L2[Progression]
    L3[Storage]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Firebase]
    L3 --> X1[Store And Ads]
    L3 --> X2[Device]
```

## 2. Main flow

```mermaid
flowchart LR
    C[Cooker builds steam] --> T{Tap timing}
    T -->|green zone| S[Dish served]
    T -->|too late| B[Lid blows]
    S --> P[Score, combo, rank]
    B --> L[Three ends the shift]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Screens | Home, level map, kitchen, results, shop |
| Flame kitchen | Cookers, steam, timing windows |
| Progression | Levels, Chef Ranks, daily orders |
| Storage | Local progress with optional backup |


## 4. Connected systems

| System | Used for |
|---|---|
| Firebase | Optional sign-in backup, Remote configuration, Analytics and crash reports |
| Store And Ads | Remove-ads purchase, Ad mediation |
| Device | Sound and vibration |
