<div align="center">

# sentinel-reverse

### KI-gestützte autonome Binär-Reverse-Engineering

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](../LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-Optimiert-black.svg?style=for-the-badge&logo=apple&logoColor=white)](#voraussetzungen)

**Die native KI-Reverse-Engineering-Engine von [Innora-Sentinel](https://innora.ai)**

*Null API-Kosten · Vollständige Datenprivatsphäre · GPU-beschleunigt · Iterative Analyse*

[English](../README.md) · [中文](README_ZH.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Tiếng Việt](README_VI.md) · [Español](README_ES.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT.md)

</div>

## Warum sentinel-reverse?

Traditionelle Reverse-Engineering-Tools (IDA Pro, Ghidra, radare2, Binary Ninja) erfordern **manuelle Analyse** für jede Funktion. Bei Binärdateien mit mehr als 500 Funktionen dauert dies **Tage bis Wochen** Expertenzeit.

**sentinel-reverse** automatisiert mit KI:

- **KI-gestützte Dekompilierung** — LLM-basierte iterative Verfeinerung
- **GPU-beschleunigte Embeddings** — MPS Metal GPU für Ähnlichkeitserkennung
- **Kostenlose Inferenz** — Lokales MLX-Modell, keine API-Aufrufe
- **100% lokal** — Daten verlassen Ihren Rechner nicht

## Schnellstart

```bash
brew install radare2
pip install sentinel-reverse
sentinel-reverse /path/to/binary -m exhaustive
```

## Lizenz

[MIT License](../LICENSE)

## Kontakt

- Web: [innora.ai](https://innora.ai)
- Sicherheit: [security@innora.ai](mailto:security@innora.ai)
- Support: [support@innora.ai](mailto:support@innora.ai)

---

<div align="center">

**Entwickelt von [Innora AI](https://innora.ai)**

</div>
