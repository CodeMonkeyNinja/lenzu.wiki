# Prototypes Reference

Cross-reference mapping between prototypes in the
[`HidekiAI/lenzu-prototypes`](https://github.com/HidekiAI/lenzu-prototypes) archive
and the Lenzu wiki docs that describe their findings.

## Notable prototypes

| Prototype | Description |
|-----------|-------------|
| `manga-ocr-test` | manga-ocr-rs integration harness (now shipped as the [`manga-ocr-rs`](https://github.com/CodeMonkeyNinja/manga-ocr-rs) crate) |
| `dbnet-test`, `dbnet-ocr-pipeline` | DBNet text-detection experiments |
| `sarashina-onnx-test`, `sarashina-vision-py` | Sarashina LLM evaluation |
| `mecab-test` | MeCab morphological analysis (now shipping as the [`mecab-furigana-rs`](https://crates.io/crates/mecab-furigana-rs) crate) |
| `winit-test`, `gtk_gdk_test`, `gtk4_dialogbox_test`, `x11-gtk3-lens-test` | Windowing/compositor experiments (X11 vs Wayland, GTK3 vs GTK4) |
| `jp_ocr_app` | Early YOLO-based detector (superseded by DBNet) |
| `paddleocr-vl-manga`, `umi-ocr-eval` | Third-party OCR evaluations |
| `text-enrichment-test`, `kakasi-cli-test` | Text-processing experiments |

## Per-prototype doc coverage

| Prototype | Relevant wiki docs |
|-----------|--------------------|
| [`jp_ocr_app`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/jp_ocr_app) | [prototypes-desktop-issues](prototypes/prototypes-desktop-issues) — GTK4 migration, Cairo spinner fix, flash_alpha white-window fix, async capture |
| [`x11-gtk-lens-test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/x11-gtk-lens-test) | [prototypes-desktop-issues](prototypes/prototypes-desktop-issues) — GTK4 migration, transparent draw fix, SCIM noise |
| [`x11-gtk3-lens-test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/x11-gtk3-lens-test) | [technical-design.phase4-predetect](lenzu/technical-design.phase4-predetect) — ort version notes |
| [`gtk4_dialogbox_test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/gtk4_dialogbox_test) | [prototypes-desktop-issues](prototypes/prototypes-desktop-issues) — GTK4 migration decisions |
| [`gtk_gdk_test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/gtk_gdk_test) | [prototypes-desktop-issues](prototypes/prototypes-desktop-issues) — GTK4 migration decisions |
| [`manga-ocr-test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/manga-ocr-test) | [technical-design.manga-ocr](lenzu/technical-design.manga-ocr) — full ONNX OCR tier design |
| [`dbnet-test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/dbnet-test) | [technical-design.phase4-predetect](lenzu/technical-design.phase4-predetect) — DBNet algorithm, defaults, Cargo deps |
| [`dbnet-ocr-pipeline`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/dbnet-ocr-pipeline) | [scores](lenzu/scores), [technical-design](lenzu/technical-design) — benchmark results, architecture |
| [`sarashina-vision-py`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/sarashina-vision-py) | [technical-design.sarashina](lenzu/technical-design.sarashina), [model-evaluation](lenzu/model-evaluation) — vision-3b CPU rejection |
| [`sarashina-onnx-test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/sarashina-onnx-test) | [prototypes-desktop-issues](prototypes/prototypes-desktop-issues) — workspace dependency graph |
| [`umi-ocr-eval`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/umi-ocr-eval) | [model-evaluation](lenzu/model-evaluation), [session-log-2026-04-14](lenzu/session-log-2026-04-14) — eval results (0/3 pass) |
| [`paddleocr-vl-manga`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/paddleocr-vl-manga) | [session-log-2026-04-14](lenzu/session-log-2026-04-14) — eval results (2/3 pass) |
| [`winit-test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/winit-test) | [lenzu-desktop-issues](lenzu/lenzu-desktop-issues) — GTK replacement evaluation |
| [`text-enrichment-test`](https://github.com/HidekiAI/lenzu-prototypes/tree/trunk/prototypes/text-enrichment-test) | [planning-ollama-to-llamacpp](lenzu/planning-ollama-to-llamacpp) — Ollama health-check API notes |

---

*Source: [`HidekiAI/lenzu-prototypes` README](https://github.com/HidekiAI/lenzu-prototypes)*
