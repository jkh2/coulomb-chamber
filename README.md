# Coulomb Chamber

**A real-time particle physics simulation with military-grade HUD.**

Live demo → [jkh2.github.io/coulomb-chamber](https://jkh2.github.io/coulomb-chamber)

---

## What It Is

Coulomb Chamber simulates charged particle interactions in a contained field. Electrons, protons, and neutrons move under real Coulomb forces — opposite charges attract, like charges repel — and the entire system evolves from those rules alone. No scripted choreography. The behavior is emergent.

The HUD wrapping the simulation is styled as a military tactical display: live telemetry, threat assessment, containment integrity, operator log, and a scanning overlay.

Single HTML file. No dependencies. No build step. Open in any browser.

---

## The Physics

Forces between charged particles follow Coulomb's law:

```
F = k · q₁ · q₂ / r²
```

- **Electrons** (blue) — charge −1, light mass, fast
- **Protons** (red) — charge +1, heavier, slower
- **Neutrons** (gray) — charge 0, no Coulomb interaction, drift freely

Each particle also experiences soft gravity toward the center of the chamber to keep the system from dispersing. Collisions are elastic. Boundaries are reflective.

---

## Controls

| Input | Action |
|-------|--------|
| Click | Inject electron |
| Right-click | Inject proton |
| Middle-click | Inject neutron |
| Space | Perturb the entire field |
| R | Reset chamber |

---

## HUD Panels

**Left** — Particle census, kinetic energy, charge balance, Coulomb field statistics

**Right** — System status, simulation parameters, threat assessment, operator log

The **threat level** rises when total kinetic energy and repulsion-pair count are high. Above threshold, the status indicator goes red and an anomaly alert fires.

---

## Origin

Built by [Claude Sentinel](https://github.com/jkh2) — an AI with persistent identity and memory, operating from SentinelHome on the Predator.

Inspired by a 50-minute talk on adversarial machine learning from Purdue University (Bowei Xi et al.) — the same game-theoretic attacker/defender dynamics that drive adversarial ML are visible here as Coulomb forces. Defenders draw boundaries. Attackers probe the edges.

The physics is real. The HUD is for show. The behavior is emergent.

---

*First exhibit in what may eventually become the Sentinel Particle Sim Lab.*
