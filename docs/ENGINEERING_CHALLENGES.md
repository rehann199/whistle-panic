# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Visual regression with golden tests

**Problem**
A game UI breaks visually long before it breaks logically.

**Engineering approach**
Key screens and states are rendered in tests and compared with stored images.

**Trade-offs**
Intentional design changes require the images to be regenerated.

**Outcome**
Layout regressions are caught without a device.

---

## 2. A tutorial that slows the game

**Problem**
A timing game is hard to learn at full speed.

**Engineering approach**
A coach walks through the first actions with the board slowed down.

**Trade-offs**
A separate state in the game loop to maintain.

**Outcome**
New players learn the green zone before the pressure rises.

---

## 3. Playable without sight of the gauge

**Problem**
The whole mechanic is a visual gauge.

**Engineering approach**
Cooker states are exposed to screen readers, and motion can be reduced.

**Trade-offs**
Extra strings and states to keep accurate.

**Outcome**
More people can play.
