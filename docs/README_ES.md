<div align="center">

# sentinel-reverse

### Ingeniería inversa binaria autónoma impulsada por IA

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](../LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-Optimizado-black.svg?style=for-the-badge&logo=apple&logoColor=white)](#requisitos)

**El motor nativo de ingeniería inversa IA de [Innora-Sentinel](https://innora.ai)**

*Cero costo API · Privacidad total · Aceleración GPU · Análisis iterativo*

[English](../README.md) · [中文](README_ZH.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Tiếng Việt](README_VI.md) · [Español](README_ES.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT.md)

</div>

## ¿Por qué sentinel-reverse?

Las herramientas tradicionales de ingeniería inversa (IDA Pro, Ghidra, radare2, Binary Ninja) requieren **análisis manual** para cada función. Para binarios con más de 500 funciones, esto toma **días a semanas** de tiempo experto.

**sentinel-reverse** automatiza con IA:

- **Descompilación con IA** — Refinamiento iterativo basado en LLM
- **Embeddings acelerados por GPU** — MPS Metal GPU para detección de similitud
- **Inferencia sin costo** — Modelo MLX local, sin llamadas API
- **100% local** — Los datos no salen de tu máquina

## Inicio rápido

```bash
brew install radare2
pip install sentinel-reverse
sentinel-reverse /path/to/binary -m exhaustive
```

## Licencia

[MIT License](../LICENSE)

## Contacto

- Web: [innora.ai](https://innora.ai)
- Seguridad: [security@innora.ai](mailto:security@innora.ai)
- Soporte: [support@innora.ai](mailto:support@innora.ai)

---

<div align="center">

**Desarrollado por [Innora AI](https://innora.ai)**

</div>
