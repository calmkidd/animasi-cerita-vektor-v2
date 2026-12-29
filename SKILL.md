---
name: animasi-cerita-vektor-v2
description: Script-driven 2D vector storytelling animation engine (v2).
version: 2.0.0
author: Iqbal Vanani
license: MIT
---

# Animasi Cerita Vektor Pipeline (v2)

## Overview
Automates professional-grade 2D vector animations using a JSON-driven storyboard system (`storyboard-schema.md`).

## Pipeline
1. **VO Generation:** Use `scripts/make_vo.py`.
2. **Storyboard Creation:** Define scenes in JSON using `examples/hospital_storyboard.json`.
3. **Mastering:** Use `scripts/mix_audio.py` for professional audio mix.
4. **Rendering:** Execute via `scripts/render_hospital_example.py` (or custom storyboard renderers).
5. **Quality Assurance:** Automated check via `scripts/qa_check.py`.

## Rules
- **Schema-First:** Always validate storyboards against `references/storyboard-schema.md`.
- **Modularity:** Keep visual components in `scripts/vektor_lib.py`.
- **QA Gate:** Every render must pass `scripts/qa_check.py` before final delivery.
