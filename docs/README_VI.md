<div align="center">

# sentinel-reverse

### Kỹ thuật đảo ngược nhị phân tự động bằng AI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](../LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-Tối_ưu-black.svg?style=for-the-badge&logo=apple&logoColor=white)](#yêu-cầu)

**Engine đảo ngược AI gốc từ [Innora-Sentinel](https://innora.ai)**

*Chi phí API bằng 0 · Bảo mật dữ liệu hoàn toàn · Tăng tốc GPU · Phân tích lặp*

[English](../README.md) · [中文](README_ZH.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Tiếng Việt](README_VI.md) · [Español](README_ES.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT.md)

</div>

## Tại sao chọn sentinel-reverse?

Các công cụ đảo ngược truyền thống (IDA Pro, Ghidra, radare2, Binary Ninja) yêu cầu **phân tích thủ công** cho mỗi hàm. Với binary chứa hơn 500 hàm, điều này mất **vài ngày đến vài tuần** thời gian của chuyên gia.

**sentinel-reverse** tự động hóa bằng AI:

- **Dịch ngược bằng AI** — Tinh chỉnh lặp dựa trên LLM
- **Nhúng tăng tốc GPU** — MPS Metal GPU phát hiện tương đồng hàm
- **Suy luận miễn phí** — Model MLX cục bộ, không cần gọi API
- **100% cục bộ** — Dữ liệu không rời máy

## Bắt đầu nhanh

```bash
brew install radare2
pip install sentinel-reverse
sentinel-reverse /path/to/binary -m exhaustive
```

## Giấy phép

[MIT License](../LICENSE)

## Liên hệ

- Web: [innora.ai](https://innora.ai)
- Bảo mật: [security@innora.ai](mailto:security@innora.ai)
- Hỗ trợ: [support@innora.ai](mailto:support@innora.ai)

---

<div align="center">

**Phát triển bởi [Innora AI](https://innora.ai)**

</div>
