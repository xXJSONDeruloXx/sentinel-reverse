<div align="center">

# sentinel-reverse

### AI 기반 자율 바이너리 리버스 엔지니어링

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](../LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-최적화-black.svg?style=for-the-badge&logo=apple&logoColor=white)](#요구사항)

**[Innora-Sentinel](https://innora.ai)의 네이티브 AI 리버스 엔진**

*제로 API 비용 · 완전한 데이터 프라이버시 · GPU 가속 · 반복 분석*

[English](../README.md) · [中文](README_ZH.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Tiếng Việt](README_VI.md) · [Español](README_ES.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT.md)

</div>

## 왜 sentinel-reverse인가?

기존 리버스 엔지니어링 도구(IDA Pro, Ghidra, radare2, Binary Ninja)는 각 함수에 대해 **수동 분석**이 필요합니다. 500개 이상의 함수가 포함된 바이너리의 경우 전문가의 **수일에서 수주**의 시간이 소요됩니다.

**sentinel-reverse**는 AI로 자동화합니다:

- **AI 기반 디컴파일** — LLM 기반 반복 정제
- **GPU 가속 임베딩** — MPS Metal GPU로 함수 유사성 탐지
- **제로 비용 추론** — 로컬 MLX 모델, API 호출 불필요
- **100% 로컬** — 데이터가 머신을 떠나지 않습니다

## 빠른 시작

```bash
brew install radare2
pip install sentinel-reverse
sentinel-reverse /path/to/binary -m exhaustive
```

## 라이선스

[MIT License](../LICENSE)

## 문의

- 웹: [innora.ai](https://innora.ai)
- 보안: [security@innora.ai](mailto:security@innora.ai)
- 지원: [support@innora.ai](mailto:support@innora.ai)

---

<div align="center">

**[Innora AI](https://innora.ai)에서 개발**

</div>
