<div align="center">

# sentinel-reverse

### Engenharia reversa binária autônoma com IA

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](../LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-Otimizado-black.svg?style=for-the-badge&logo=apple&logoColor=white)](#requisitos)

**O motor nativo de engenharia reversa IA do [Innora-Sentinel](https://innora.ai)**

*Custo zero de API · Privacidade total · Aceleração GPU · Análise iterativa*

[English](../README.md) · [中文](README_ZH.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Tiếng Việt](README_VI.md) · [Español](README_ES.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT.md)

</div>

## Por que sentinel-reverse?

Ferramentas tradicionais de engenharia reversa (IDA Pro, Ghidra, radare2, Binary Ninja) requerem **análise manual** para cada função. Para binários com mais de 500 funções, isso leva **dias a semanas** de tempo de especialista.

**sentinel-reverse** automatiza com IA:

- **Descompilação com IA** — Refinamento iterativo baseado em LLM
- **Embeddings acelerados por GPU** — MPS Metal GPU para detecção de similaridade
- **Inferência gratuita** — Modelo MLX local, sem chamadas de API
- **100% local** — Os dados não saem da sua máquina

## Início rápido

```bash
brew install radare2
pip install sentinel-reverse
sentinel-reverse /path/to/binary -m exhaustive
```

## Licença

[MIT License](../LICENSE)

## Contato

- Web: [innora.ai](https://innora.ai)
- Segurança: [security@innora.ai](mailto:security@innora.ai)
- Suporte: [support@innora.ai](mailto:support@innora.ai)

---

<div align="center">

**Desenvolvido por [Innora AI](https://innora.ai)**

</div>
