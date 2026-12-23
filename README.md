# Tissue image segmentation

Before anyone can count or measure cells in a tissue image, something has to find where each one is. This notebook trains a U-Net to do that on the MoNuSeg dataset of stained tissue images. It is deep learning course work.

## How it works

```mermaid
flowchart LR
  Image["Tissue image<br/>128 x 128"] --> Down["Shrink<br/>four down blocks"]
  Down --> Middle["Bottleneck"]
  Middle --> Up["Grow back<br/>four up blocks"]
  Down -- skip connections keep the edges --> Up
  Up --> Mask["Mask<br/>nucleus or background"]
  Mask --> Dice["Compare with the<br/>hand-drawn mask"]
```

## What the notebook covers

- Loading the images with their masks, and a small data generator.
- A U-Net with 16 to 256 filters.
- Two ways to train it: binary cross-entropy, and a Dice loss that rewards overlap with the real mask.
- A smaller U-Net with one block less.
- A look at predicted masks next to the real ones.

## Unfinished parts

- A wider network is defined, but the cell below it trains the smaller one, so that comparison has no result yet.
- The combined Dice and MS-SSIM loss is only sketched.
- No overall score is reported. The results are the pictures.

## Run it

The notebook was written for Google Colab. Get the MoNuSeg training data, zip it as `train.zip`, put it in a `train` folder in Google Drive and open `UNet.ipynb` in Colab.
