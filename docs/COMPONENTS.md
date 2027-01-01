# Components, data and licences (photo model)

| Component | Version | Licence | Source | Notes |
|---|---|---|---|---|
| PyTorch | >=2.2 (trained with 2.14.1; service tested with 2.16.0) | BSD-3-Clause | pytorch.org | Inference and training |
| torchvision | >=0.17 (service tested with 0.29.2) | BSD-3-Clause | github.com/pytorch/vision | Model code and transforms |
| Flask | >=3 (tested with 3.1.3) | BSD-3-Clause | palletsprojects.com | Local service |
| Pillow | >=10 (tested with 13.0.0) | MIT-CMU (HPND) | python-pillow.org | Image loading |
| MobileNetV3-small, ImageNet1K_V1 weights | torchvision | **Not confirmed.** torchvision does not state a licence for these pretrained weights. The code is BSD-3-Clause, and the weights come from training on ImageNet. | torchvision model zoo | Starting point for fine-tuning. We could not confirm the weights' terms; this is a known gap. |
| Database of eight common tomato pest images (8 classes, 4,263 photos; 4,239 used after near-duplicate grouping) | V1, 2020 | CC BY 4.0 (as stated on the Mendeley Data page) | Huang, M.-L. and Chuang, T. C., Mendeley Data, DOI 10.17632/s62zm6djd2.1 | Folders BA, HA, MP, SE, SL, TP, TU, ZC. The photos are not redistributed here, except one sample photo in `samples/` with attribution. Some photos show credit text in a corner; it was not removed. |
| Trained weights `pest_hint_final.pt` (6 MB) | trained 2026-12-31 | Our training code is Apache 2.0. The weights are derived from CC BY 4.0 photos, so they are shared with attribution to the dataset above. The base weights' terms are unconfirmed (see above). | Team | Committed at `server/model/pest_hint_final.pt`. |

Classes: *Bemisia argentifolii* (silverleaf whitefly), *Helicoverpa armigera* (cotton bollworm),
*Myzus persicae* (green peach aphid), *Spodoptera exigua* (beet armyworm), *Spodoptera litura*
(tobacco cutworm), *Tetranychus urticae* (two-spotted spider mite, a mite and not an insect),
*Thrips palmi* (melon thrips), *Zeugodacus cucurbitae* (melon fly).

Front-end dependencies (React, React DOM, Vite and build tools) are listed in
`THIRD_PARTY_DEPENDENCIES_AND_LICENCES.md`.
