<html>
<body>
<!--StartFragment-->
# Stackformer Wiki
--
 
Welcome to the **Stackformer Wiki** — a practical guide to help contributors and users understand, use, and extend the Stackformer library.
 
## 1) What is Stackformer?
 
Stackformer is a modular PyTorch library for Transformer-based models across NLP and vision. It is designed for:
 
- quick experimentation,
- reusable building blocks,
- cleaner model prototyping,
- production-oriented code structure.
 
## 2) Core package layout
 
```text
stackformer/
├── modules/
│   ├── Attention.py
│   ├── Feed_forward.py
│   ├── Normalization.py
│   └── position_embedding.py
├── models/
│   ├── OpenAI.py
│   ├── Meta.py
│   ├── Google.py
│   └── Transformer.py
├── vision/
│   ├── vit.py
│   └── segformer.py
├── generate.py
└── trainer.py
```
 
## 3) Install
 
```bash
pip install stackformer
```
 
Optional extras:
 
```bash
pip install "stackformer[train]"   # training utilities
pip install "stackformer[dev]"     # tests + development tools
```
 
## 4) Quick start
 
```python
import torch
from stackformer.models.OpenAI import GPT_2
 
model = GPT_2(
vocab_size=128,
num_layers=2,
embed_dim=32,
num_heads=4,
seq_len=16,
dropout=0.0,
hidden_dim=64,
)
 
x = torch.randint(0, 128, (2, 16))
logits = model(x)
print(logits.shape)
```
 
## 5) Module reference
 
### Attention (`stackformer.modules.Attention`)
Includes standard and optimized attention variants for experimentation:
 
- `Multi_Head_Attention`
- `Multi_query_Attention`
- `Group_query_Attention`
- RoPE-related helpers and KV-cache helpers
 
### Feed-forward (`stackformer.modules.Feed_forward`)
Multiple FFN choices:
 
- `FF_ReLU`
- `FF_GELU`
- `FF_SwiGLU`
 
### Normalization (`stackformer.modules.Normalization`)
 
- `LayerNormalization`
- `RMSNormalization`
 
### Positional embeddings (`stackformer.modules.position_embedding`)
 
- learned/absolute embeddings
- sinusoidal embeddings
- RoPE-style positional encoding
 
## 6) Model families
 
### OpenAI-style models (`stackformer.models.OpenAI`)
- `GPT_1`
- `GPT_2`
 
### Meta-style models (`stackformer.models.Meta`)
- `llama_1`
- `llama_2`
 
### Google-style models (`stackformer.models.Google`)
- `gemma_1_2b`
- `gemma_1_7b`
 
### Generic baseline (`stackformer.models.Transformer`)
- `transformer`
 
## 7) Vision models
 
### Vision Transformer
- `stackformer.vision.vit.ViT`
 
### SegFormer
- `stackformer.vision.segformer.SegFormerB0`
 
## 8) Training workflow (`stackformer.trainer.Trainer`)
 
Typical flow:
 
1. Prepare tokenized tensors/datasets.
2. Create a model.
3. Initialize `Trainer` with datasets + hyperparameters.
4. Call `trainer.train()`.
5. Evaluate/checkpoints from configured output directory.
 
## 9) Text generation helper
 
Use `stackformer.generate` for autoregressive generation with language models.
 
## 10) Development workflow
 
### Run tests
 
```bash
pytest -q
```
 
### Local editable install
 
```bash
pip install -e ".[dev]"
```
 
## 11) Contribution notes
 
- Keep modules independent and composable.
- Prefer clear, typed APIs.
- Add/update tests in `tests/` for every behavior change.
- Keep model defaults practical for quick smoke testing.
 
## 12) Project links
 
- Repository: https://github.com/Gurumurthy30/Stackformer
- Issues: https://github.com/Gurumurthy30/Stackformer/issues
- Discussions: https://github.com/Gurumurthy30/Stackformer/discussions
- Releases: https://github.com/Gurumurthy30/Stackformer/releases
 
---
 
If you are new to the project, start with:
 
1. `README.md` for overview,
2. `stackformer/modules/` for core blocks,
3. `tests/` for usage patterns and expected behavior.

<!--EndFragment-->
</body>
</html>