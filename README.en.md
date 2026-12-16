[Português (Brasil)](README.md) | **English** | [Español](README.es.md)

# HTML to SCORM 1.2 Converter (Moodle) — APONTI Academy

An open-source, free, zero-dependency tool by **APONTI Academy** to package standalone `.html` files, slide decks, interactive exercises, or full web folders (HTML, CSS, JS, images) into **ADL SCORM 1.2 (`.zip`)** packages ready for **Moodle**.

* **Use online (English):** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=en](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=en)
* **Versão em Português:** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=pt](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=pt)
* **Versión en Español:** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=es](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=es)

---

## Repository Purpose & Advantages

* **Purpose:** Enable educators, instructors, and students at APONTI Academy / FAP and across the open-source community to publish web content into Moodle as standard SCORM 1.2 packages in seconds without paid authoring tools.
* **Built-in Graded Activity (SCORM 1.2 Quiz):** Create multiple-choice questions directly inside the converter, set a minimum passing percentage (`0-100`), grade responses locally, and send `cmi.core.score.raw` plus `passed`/`failed` to Moodle.
* **100% client-side privacy:** Zero files leave your browser; ZIP compression and `imsmanifest.xml` generation run locally without sign-up.
* **Multilingual UI (`EN` / `PT-BR` / `ES`) + Zero-dependency Python CLI (`conversor_scorm12.py`).**

---

## Moodle Upload & Python CLI

```bash
# Single HTML with completion button
python conversor_scorm12.py slides.html --titulo "AI Testing Workshop" --saida workshop-scorm12.zip

# Folder with graded SCORM 1.2 Quiz (min score 80%)
python conversor_scorm12.py ./my_project --titulo "Module 1 Quiz" --modo quiz --nota-minima 80 --saida quiz-scorm12.zip
```

1. In Moodle, turn on **Edit mode** -> **Add an activity or resource** -> **SCORM package**.
2. Drag the generated `.zip` file into the upload area.
3. Set Activity completion to **Completed** (or **Passed** for Quiz mode) and save.

---

## License

MIT License ([LICENSE](./LICENSE)).
