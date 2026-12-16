# Technical Case Study: Whistle Panic!

A fast kitchen timing game: up to four pressure cookers build steam, and you tap each one at the right whistle before a lid blows. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

Whistle Panic! turns the sound of a pressure cooker into a reflex game. Each cooker whistles on its own schedule; serve at the right moment, keep the combo going and do not let three lids blow.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Readability | Timing windows are clear at a glance |
| Offline | Full play without a network |
| Accessibility | Screen-reader readings and reduced motion |
| Reach | 15 interface languages |


## 3. Architecture

The main parts, from the interface down: Screens; Flame kitchen; Progression; Storage. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Visual regression with golden tests

A game UI breaks visually long before it breaks logically. So key screens and states are rendered in tests and compared with stored images. Intentional design changes require the images to be regenerated.

### A tutorial that slows the game

A timing game is hard to learn at full speed. So a coach walks through the first actions with the board slowed down. A separate state in the game loop to maintain.

### Playable without sight of the gauge

The whole mechanic is a visual gauge. So cooker states are exposed to screen readers, and motion can be reduced. Extra strings and states to keep accurate.

## 5. Technology

| Layer | Technology |
|---|---|
| Game | Flutter, Flame, `flame_audio` |
| State | `flutter_riverpod` |
| Firebase | Auth, Remote Config, Messaging, analytics, crash reporting |
| Monetisation | Ads with a remove-ads purchase |
| Testing | Unit, widget and golden tests |
