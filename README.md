# The Cheap Drone Can Blind the Giant

## AI Vision, Camouflage, Adversarial Attack, and Why National Defense Must Verify What Machines See

**Research Paper No. 16**

Adjimon Kouatonou, MBA, Mercy University, Dobbs Ferry, New York, USA

ORCID: https://orcid.org/0009-0005-5500-4919

## Links

- Full paper (DOI): https://doi.org/10.5281/zenodo.25324896
- Run the notebook (Colab): https://colab.research.google.com/drive/16Aes9H99uNxswtuwtuBKoQvcpmRi8aHm?usp=sharing
- Author hub (all papers): https://kadjimonn-cell.github.io/

## What this paper tested

Using CIFAR-10 public images, a simple linear vehicle detector was trained on 15,000 images and tested on 10,000 held-out images, including 4,000 vehicles: airplanes, automobiles, ships, and trucks.

## Key numbers

- Clean accuracy: **81.53%** — **2,929 of 4,000** vehicles found
- Camouflage-style patch: vehicle recall **47.80%**
- Fog plus patch: only **639** vehicles found
- After hardened training, fog plus patch: **2,866** vehicles found (recall 15.97% to 71.65%; that combination was never in the training data)
- Adaptive 8/255 attack against the hardened model: only **17 of 4,000** vehicles found

Retraining helps. Verification decides. Independent red-team testing, a second sensor, human confirmation, and audit records still matter.

This paper is defense and verification only. It gives no weapon instructions.

## Files in this repository

- `Adjimon_Kouatonou_The_Cheap_Drone_Can_Blind_the_Giant_Research_Paper_16.pdf` — full paper
- `The_Cheap_Drone_Can_Blind_the_Giant_Paper16.ipynb` — reproducible notebook (prints: PASS: this run reproduces Research Paper No. 16 exactly.)
