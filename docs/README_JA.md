<div align="center">

# sentinel-reverse

### AI搭載自律型バイナリリバースエンジニアリング

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](../LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-最適化-black.svg?style=for-the-badge&logo=apple&logoColor=white)](#要件)

**[Innora-Sentinel](https://innora.ai) のネイティブAIリバースエンジン**

*APIコストゼロ · 完全なデータプライバシー · GPU高速化 · 反復分析*

[English](../README.md) · [中文](README_ZH.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Tiếng Việt](README_VI.md) · [Español](README_ES.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT.md)

</div>

## なぜ sentinel-reverse か？

従来のリバースエンジニアリングツール（IDA Pro、Ghidra、radare2、Binary Ninja）は、関数ごとに**手動分析**が必要です。500以上の関数を含むバイナリでは、専門家の**数日から数週間**の時間がかかります。

**sentinel-reverse** はAIで自動化します：

- **AI駆動の逆コンパイル** — LLMベースの反復精緻化
- **GPU高速化エンベディング** — MPS Metal GPUで関数類似性検出
- **ゼロコスト推論** — ローカルMLXモデル、API呼び出し不要
- **100%ローカル** — データはマシンから離れません

## クイックスタート

```bash
brew install radare2
pip install sentinel-reverse
sentinel-reverse /path/to/binary -m exhaustive
```

## ライセンス

[MIT License](../LICENSE)

## お問い合わせ

- Web: [innora.ai](https://innora.ai)
- セキュリティ: [security@innora.ai](mailto:security@innora.ai)
- サポート: [support@innora.ai](mailto:support@innora.ai)

---

<div align="center">

**[Innora AI](https://innora.ai) が開発**

</div>
