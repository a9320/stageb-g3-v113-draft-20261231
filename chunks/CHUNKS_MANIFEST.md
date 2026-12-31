# CHUNKS_MANIFEST · givegpt.rar · base64 分块（10 块）

**目标文件**：`givegpt.rar`，59615 字节，SHA-256 `9ae7c691886c6e62abfd802648eaa79465d7e9ed3b64b13da495ce9a30270dd3`。
**拼法**：按 part01 → part10 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 79488 个字符的 base64 串；`base64.b64decode(...)` 后应为 59615 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `ad6fb7632a383987ccec929eb170e9879a7f57a2fcd7b5274404083a3f8e7eb8` | 6000 | `a390951e7c98845293e9be80b4f6bef84a9b1cc6bc0ae7b0fbe3c353cedec8b0` |
| `part02.txt` | 8000 | `4a4f2f2183c57270064412d90e0f32fc52f2b6c2f03c24d01bb484fe2402dfb1` | 6000 | `e7183a16f9ebac0f6d96be22d3ee336f75f8aa084bc9203980ec074298c5da18` |
| `part03.txt` | 8000 | `3599805f6ddcf76e0eff18f5e02ecc0b26a9e56b34a0d67203f462f00aa076b2` | 6000 | `868ece220aa9d0cb08ab39e455945749831de0663167a2573f0d1d3a8b3de3dd` |
| `part04.txt` | 8000 | `d07c3b4952c4c4d5c15c088f25895a0232ae2e670edff75c2a8dc34a79a1e528` | 6000 | `cb9965eed717b85f722352241236cfd9371bbd81c15d1c34ad03fb6a601b301f` |
| `part05.txt` | 8000 | `c30e0ac841a32cd4ebf09cc4bef6409ab3378355da55da4ba36288fe1f65919f` | 6000 | `2260609449655695d95583c6234cf3f84ee3c67f51e8f8f09009ec02ff6291b3` |
| `part06.txt` | 8000 | `bef0f394e23d07480e1eea39d61efd5647e65361a5aeb2d1dfd4fe8d6b2aaaac` | 6000 | `4e333eef321a535e8480aa6932950fb0bd41c7fd41e943cac32af03840215d64` |
| `part07.txt` | 8000 | `e630002f8a8af30f73d95d705ce51d7f8035ebd6eb6a9d75c33dcb723c74f5af` | 6000 | `6ad02f81171f0a3b2ce2946b006abf77ca661b57eecd27146059ca2abdf44f6a` |
| `part08.txt` | 8000 | `d0dad3cee84a75dd52c7ccf08e705cde70b400f3946b183b7b6b5878f240071b` | 6000 | `4b3094b7b7c606001d3bf771115de177aa66cf66f509e8c342ed633b8f69ccf3` |
| `part09.txt` | 8000 | `4ea31a66fcbdd968935efc974c0cfcf78a346e77e4ddbb4585634a9840eb3220` | 6000 | `883fd0b3fbf6bfd5001ca3d72cb78e98bc02e35d171a6e3ec696c1a992be8f25` |
| `part10.txt` | 7488 | `9a1b486a0bbced9e3fabd6bd00cfe1f1d80cccb572eb5efd945f2f271bd886b5` | 5615 | `2799576a0a00300ddfa6ce909583257de2a9329aa8ee17fc5d5441026e5dee9c` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "ad6fb7632a383987ccec929eb170e9879a7f57a2fcd7b5274404083a3f8e7eb8", "decoded_bytes": 6000, "decoded_sha256": "a390951e7c98845293e9be80b4f6bef84a9b1cc6bc0ae7b0fbe3c353cedec8b0"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "4a4f2f2183c57270064412d90e0f32fc52f2b6c2f03c24d01bb484fe2402dfb1", "decoded_bytes": 6000, "decoded_sha256": "e7183a16f9ebac0f6d96be22d3ee336f75f8aa084bc9203980ec074298c5da18"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "3599805f6ddcf76e0eff18f5e02ecc0b26a9e56b34a0d67203f462f00aa076b2", "decoded_bytes": 6000, "decoded_sha256": "868ece220aa9d0cb08ab39e455945749831de0663167a2573f0d1d3a8b3de3dd"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "d07c3b4952c4c4d5c15c088f25895a0232ae2e670edff75c2a8dc34a79a1e528", "decoded_bytes": 6000, "decoded_sha256": "cb9965eed717b85f722352241236cfd9371bbd81c15d1c34ad03fb6a601b301f"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "c30e0ac841a32cd4ebf09cc4bef6409ab3378355da55da4ba36288fe1f65919f", "decoded_bytes": 6000, "decoded_sha256": "2260609449655695d95583c6234cf3f84ee3c67f51e8f8f09009ec02ff6291b3"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "bef0f394e23d07480e1eea39d61efd5647e65361a5aeb2d1dfd4fe8d6b2aaaac", "decoded_bytes": 6000, "decoded_sha256": "4e333eef321a535e8480aa6932950fb0bd41c7fd41e943cac32af03840215d64"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "e630002f8a8af30f73d95d705ce51d7f8035ebd6eb6a9d75c33dcb723c74f5af", "decoded_bytes": 6000, "decoded_sha256": "6ad02f81171f0a3b2ce2946b006abf77ca661b57eecd27146059ca2abdf44f6a"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "d0dad3cee84a75dd52c7ccf08e705cde70b400f3946b183b7b6b5878f240071b", "decoded_bytes": 6000, "decoded_sha256": "4b3094b7b7c606001d3bf771115de177aa66cf66f509e8c342ed633b8f69ccf3"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "4ea31a66fcbdd968935efc974c0cfcf78a346e77e4ddbb4585634a9840eb3220", "decoded_bytes": 6000, "decoded_sha256": "883fd0b3fbf6bfd5001ca3d72cb78e98bc02e35d171a6e3ec696c1a992be8f25"}, {"part": "part10.txt", "chars": 7488, "text_sha256": "9a1b486a0bbced9e3fabd6bd00cfe1f1d80cccb572eb5efd945f2f271bd886b5", "decoded_bytes": 5615, "decoded_sha256": "2799576a0a00300ddfa6ce909583257de2a9329aa8ee17fc5d5441026e5dee9c"}]
```

