# TRACE: Tracing Response Trajectories via Counterfactual Probing for AI-Generated Image Detection

**AAAI 2027 (Main Technical Track)**

Wenxu Liu, Kangkang Wei, Weiqi Luo, Shengbo Chen, Hong Rao, Feng Ding, Wenliang Du

[Paper (coming soon)] · [Trained weights](../../releases)

---

TRACE detects AI-generated images by tracing how a frozen CLIP ViT-L/14 encoder
responds, across depth, to one structural probe (patch shuffling) and two
bidirectional real-texture probes. The depth-wise response changes are organized
into intrinsic and counterfactual trajectories, summarized by a shared
trajectory encoder, related by a cross-trajectory relation module, and fused
with the global CLIP feature for real/fake prediction.

## Status

- [x] Trained detector weights (ProGAN-only training) — see [Releases](../../releases)
- [ ] Source code (training, evaluation, probe construction) — to be released with the AAAI-27 proceedings

## Released files

| File | Size | Description |
|---|---:|---|
| `trace_clip-vitl14_progan4.pth` | 67 MB | Trainable TRACE head (16.8M parameters). The frozen CLIP ViT-L/14 backbone is **not** included; use the official OpenAI CLIP weights. |
| `trace_real_texture_prior_progan4_seed3407.npz` | 4 KB | Fixed real-texture spectral direction *d* (32×32), estimated from ProGAN-4-class training **real** images only. |
| `SHA256SUMS` | — | Checksums of the two files above. |

The checkpoint is a plain PyTorch dictionary: `model_head` holds the head
`state_dict`; `epoch`, `global_step` and `val_metrics` record the
source-validation selection.

## Training and evaluation setting

- **Training data:** ProGAN-only, 4 classes (car, cat, chair, horse), 5,000 real + 5,000 ProGAN images per class; source validation 200 + 200 per class.
- **Backbone:** frozen CLIP ViT-L/14, input 224×224 (resize shorter side to 256, center crop).
- **Trace positions:** after blocks 4, 8, 12, 16, 20, plus the endpoint.
- **Probes:** patch shuffling with 14×14 patches; real-texture probes with 32×32 residual patches, Gaussian σ = 1.5, γ = 0.035 at evaluation.
- **Decision threshold:** 0.5 on the sigmoid output (label 1 = generated).

Reference results of this checkpoint (macro-averaged Acc / AP, %):

| ForenSynths | Ojha et al. | GenImage | All 24 domains |
|---:|---:|---:|---:|
| 95.1 / 99.6 | 94.6 / 98.1 | 82.3 / 94.1 | 90.7 / 97.3 |

## Limitations

The detector is trained on ProGAN images only. Accuracy on recent generators
outside UFD and GenImage (e.g. FLUX.1, SD 3.5, GPT-Image-1) is limited, strong
JPEG compression weakens the real-texture probes, and, like other learned
detectors, TRACE is not robust to white-box adversarial perturbations. Please do
not use it as the sole basis for decisions about individual images.

## Citation

```bibtex
@inproceedings{liu2027trace,
  title     = {TRACE: Tracing Response Trajectories via Counterfactual Probing for AI-Generated Image Detection},
  author    = {Liu, Wenxu and Wei, Kangkang and Luo, Weiqi and Chen, Shengbo and Rao, Hong and Ding, Feng and Du, Wenliang},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
