# CoGCo

**Codec Guided Training-free Video-LLM Token Compressor**

**ICLR 2027** · [Paper on OpenReview](https://openreview.net/forum?id=jfWwZNE7i3) · [PDF](https://openreview.net/pdf?id=jfWwZNE7i3) · [BibTeX](CoGCo.bib) · [Video demo](#video-demo)

Yidan Shen, Edward Ratner, Zhipeng Cai, Aakash Agarwal, Daryl Alfaro, Yu Wen, Xin Fu, Renjie Hu

> **Code coming soon.** We will release the implementation in this repository.

## Video demo

https://github.com/user-attachments/assets/652f5f6b-2c62-4bfe-a606-96c5b45a2f11

[Download the original 1080p video](https://github.com/Yidan99/CoGCo/raw/refs/heads/main/CoGCo-Demo-v7.mp4) · 50 seconds · MP4

## What changes between frames?

A basketball player appears in consecutive frames. Recognizing the player is easy. Answering a question about his left hand requires preserving a small movement that might disappear during token compression.

![FlashVID and CoGCo token selections for player 36. CoGCo correctly identifies the extension of his left hand.](basketball.png)

*In this example, CoGCo keeps enough detail to answer the question even with fewer tokens in the predicted frame.*

## How CoGCo works

Video codecs already track what changes from frame to frame. CoGCo uses those signals to select visual tokens before they reach the language model, without training or changing model weights.

![CoGCo uses reference frames for scene context and predicted frames for motion and residual details, then merges compatible features.](pipeline.png)

1. **Establish context.** On reference frames, attention and feature diversity help select tokens that represent the scene. Motion in later frames can point back to important regions.
2. **Capture changes.** On predicted frames, camera-compensated motion vectors and prediction residuals help identify new details. CoGCo limits repeated selection of high-attention tokens that mostly describe the overall scene.
3. **Allocate the budget.** Frame packet sizes help distribute tokens across frames. CoGCo merges compatible features and redistributes unused capacity.

## Results on LLaVA-OneVision

With a **15% visual token budget**, CoGCo achieved **57.0%** average accuracy across four benchmarks. The full-token model scored **56.7%**.

| Method | Target retention | VideoMME | MVBench | MotionBench | LongVideoBench | Average |
|:--|--:|--:|--:|--:|--:|--:|
| Full model | 100% | 58.5 | 58.3 | 53.2 | 56.6 | 56.7 |
| CoGCo | 25% | 59.5 | 58.0 | 53.5 | 57.9 | 57.2 |
| CoGCo | 20% | 58.8 | 58.2 | 53.7 | 58.0 | 57.2 |
| CoGCo | **15%** | 58.9 | 57.7 | 53.2 | 58.1 | **57.0** |

Accuracy values are percentages from the main comparison table. VideoMME uses the overall score. Retention refers to the visual tokens passed to the language model.

## Citation

If you use CoGCo in your research, please cite our paper.

```bibtex
@inproceedings{shen2027cogco,
  title     = {{CoGCo}: Codec Guided Training-free {Video-LLM} Token Compressor},
  author    = {Shen, Yidan and Ratner, Edward and Cai, Zhipeng and Agarwal, Aakash and Alfaro, Daryl and Wen, Yu and Fu, Xin and Hu, Renjie},
  booktitle = {The Fifteenth International Conference on Learning Representations},
  year      = {2027},
  url       = {https://openreview.net/forum?id=jfWwZNE7i3}
}
```
