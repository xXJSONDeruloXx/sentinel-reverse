<div align="center">

# sentinel-reverse

### Rétro-ingénierie binaire autonome propulsée par l'IA

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](../LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-Optimisé-black.svg?style=for-the-badge&logo=apple&logoColor=white)](#prérequis)

**Le moteur natif de rétro-ingénierie IA d'[Innora-Sentinel](https://innora.ai)**

*Zéro coût API · Confidentialité totale · Accélération GPU · Analyse itérative*

[English](../README.md) · [中文](README_ZH.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Tiếng Việt](README_VI.md) · [Español](README_ES.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT.md)

</div>

## Pourquoi sentinel-reverse ?

Les outils traditionnels de rétro-ingénierie (IDA Pro, Ghidra, radare2, Binary Ninja) nécessitent une **analyse manuelle** pour chaque fonction. Pour les binaires avec plus de 500 fonctions, cela prend **des jours à des semaines** de temps expert.

**sentinel-reverse** automatise avec l'IA :

- **Décompilation par IA** — Raffinement itératif basé sur LLM
- **Embeddings accélérés GPU** — MPS Metal GPU pour la détection de similarité
- **Inférence gratuite** — Modèle MLX local, sans appels API
- **100% local** — Les données ne quittent pas votre machine

## Démarrage rapide

```bash
brew install radare2
pip install sentinel-reverse
sentinel-reverse /path/to/binary -m exhaustive
```

## Licence

[MIT License](../LICENSE)

## Contact

- Web: [innora.ai](https://innora.ai)
- Sécurité: [security@innora.ai](mailto:security@innora.ai)
- Support: [support@innora.ai](mailto:support@innora.ai)

---

<div align="center">

**Développé par [Innora AI](https://innora.ai)**

</div>
