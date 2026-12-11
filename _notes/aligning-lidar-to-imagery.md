---
title: "Aligning lidar canopy height to aerial imagery"
excerpt: "A cross-modal flow network adapted from GMFlow and CRFT, and its effect on canopy height models"
date: 2026-12-11
mathjax: true
header:
  teaser: /assets/images/notes/lidar-alignment/teaser.jpg
---

<p class="note-subtitle">A cross-modal flow network adapted from GMFlow and CRFT, and its effect on canopy height models</p>

<figure>
  <img src="{{ '/assets/images/notes/lidar-alignment/hero.gif' | relative_url }}" alt="Lidar canopy height moving from its recorded position onto the aerial photo">
  <figcaption>Fig 1. Lidar canopy height (viridis) over an aerial photo of a river bank, moving from its recorded position to the position predicted by the warp model. The estimated median shift for this tile is 10.6 px, or about 6 m.</figcaption>
</figure>

## Introduction

Canopy height models (CHMs) estimated from aerial or satellite imagery are trained on airborne lidar, which assumes that the image and the lidar describe the same location at the same pixel. In practice, the two come from different flights, sensors, and processing chains, often several years apart, so a crown in the lidar is usually displaced by several metres from the same crown in the image. This displacement is a smooth field rather than a single shift, and on aerial imagery it is approximately four times larger east–west than north–south, which is consistent with relief displacement across north–south flight lines.

This post describes a network that predicts this displacement field, the supervised and self-supervised data used to train it, and a controlled experiment that measures the effect of aligned labels on a downstream canopy height model.

## Motivation

### Why misaligned labels blur canopy height models

Most canopy height models are trained with per-pixel regression losses. When the lidar is displaced from the image by an offset $$d$$ that the model cannot infer from the image, the label at pixel $$x$$ is $$y(x + d)$$ rather than $$y(x)$$. Under an L2 loss, the prediction that minimises the expected error is the conditional mean of the label:

$$
\hat{y}(x) = \mathbb{E}_d\big[y(x + d)\big] = (y * p_d)(x),
$$

which is the true canopy convolved with the distribution of offsets $$p_d$$. The model is therefore rewarded for hedging, spreading each crown over every position where the label might put it. In the frequency domain, this multiplies the amplitude of the canopy at wavelength $$\lambda$$ by the characteristic function of the offsets, which for a Gaussian with standard deviation $$\sigma$$ is $$\exp(-2\pi^2\sigma^2/\lambda^2)$$. With the offsets measured below, features at 4.5–7 m keep only 42% of their amplitude east–west and 74% north–south, regardless of model capacity. An L1 loss leads to the conditional median instead, which preserves edges better but still flattens crown tops and fills gaps.

Monocular depth estimation faces the same problem. Depth Anything V2 trains its teacher model only on synthetic images, because real labelled depth maps contain label noise and coarse labels that miss fine detail at boundaries. Similarly, Depth Pro applies its derivative-based boundary losses only to synthetic data, because real ground truth can contain inaccurate and mismatched depth at object boundaries. For canopy height, no realistic synthetic data exists at scale, so the labels must be corrected instead.

### Measuring the offsets

<figure>
  <a href="{{ '/assets/images/notes/lidar-alignment/motiv-offsets.png' | relative_url }}"><img src="{{ '/assets/images/notes/lidar-alignment/motiv-offsets.png' | relative_url }}" alt="Label offsets before and after alignment" loading="lazy"></a>
  <figcaption>Fig 2. Offsets between lidar and image for 314 blind-labelled landmarks on 43 randomly sampled training tiles, before and after alignment. Shaded circles show click noise (1σ and 2σ) measured by repeat labelling; dashed ellipses show ±1 standard deviation of the offsets.</figcaption>
</figure>

The offsets were measured by placing 314 landmarks blind on 43 randomly sampled training tiles (Figure 2). Click noise, measured separately by re-placing landmarks blind, has a standard deviation of 0.56 m per axis (95% CI 0.43–0.71 m). Once click noise is removed, the raw offsets have a standard deviation of 2.0 m east–west and 0.5 m north–south. After alignment with the warp model, these fall to 0.8 m and 0.3 m, so the remaining north–south offset is barely distinguishable from click noise.

<figure>
  <a href="{{ '/assets/images/notes/lidar-alignment/motiv-hedge.png' | relative_url }}"><img src="{{ '/assets/images/notes/lidar-alignment/motiv-hedge.png' | relative_url }}" alt="Per-pixel-optimal fit vs trained models" loading="lazy"></a>
  <figcaption>Fig 3. Lidar, the lidar averaged over the measured offsets, and the predictions of models trained on raw and aligned labels, for a 200 m crop at Sila, Italy.</figcaption>
</figure>

Figure 3 compares the prediction that minimises an L2 loss under each offset distribution with models A and B from the experiment described below. The optimal fit to the raw labels loses individual crowns and is smoothed mainly east–west, and model A shows the same east–west streaking. Model A is blurrier than the optimal fit, which indicates that misalignment is not the only source of blur. In contrast, the optimal fit to the aligned labels and model B both retain most of the crowns.

<figure>
  <a href="{{ '/assets/images/notes/lidar-alignment/motiv-predicted-kernels.png' | relative_url }}"><img src="{{ '/assets/images/notes/lidar-alignment/motiv-predicted-kernels.png' | relative_url }}" alt="Predicted vs measured blur" loading="lazy"></a>
  <figcaption>Fig 4. Left: the effective blur of model B at 4.5–7 m, convolved with the extra blur, equals that of model A. Right: the extra blur of model A over model B, measured on 178 lidar tiles (solid, 95% CI) and predicted from the offsets in Figure 2 (dashed).</figcaption>
</figure>

If the models hedge as described, the offsets should predict how much additional blur model A has relative to model B, and in which direction. The loss of amplitude in each wavelength band is converted to the standard deviation of a Gaussian blur that would cause the same loss, $$\sigma = \lambda \sqrt{-\ln T}\,/\,(\pi\sqrt{2})$$ for an amplitude ratio $$T$$. Because Gaussian blurs add in quadrature, the extra blur of model A is $$\sqrt{\sigma_A^2 - \sigma_B^2}$$, and click noise cancels in the predicted difference.

At 4.5–7 m, model A has an effective blur of 1.62 m east–west and model B has 1.33 m. Although the totals differ by only 0.29 m, blurring B by a further 0.93 m gives $$\sqrt{1.33^2 + 0.93^2} = 1.62$$ m, so the extra blur is 0.93 m (95% CI 0.87–0.99 m), against 0.85 m predicted (Figure 4). At 7–10 m, the measured and predicted values are both 1.0 m. North–south, the extra blur is 0.54 m against 0.34 m predicted. The prediction increases with wavelength because the offsets are not Gaussian: short wavelengths are affected mainly by the many small offsets, while long wavelengths also feel the few large ones. Notably, the case-study forests come from different regions and imagery from the training corpus, so the east–west hedging is learned from the training labels and applied regardless of the geometry of the test image.

## Background material

### Image registration as optical flow

Registration of a lidar CHM to an image can be formulated as dense optical flow, in which the model predicts for each image pixel a displacement $$(dx, dy)$$ indicating where the lidar should be sampled. Unlike conventional optical flow, the two inputs are of different modalities. Aerial imagery is dominated by high-frequency texture from leaves, shadows, and colour, while a CHM is a smooth surface with sharp gradients only at crown boundaries, so methods that match the two directly perform poorly.

The approach taken here bridges the modalities with a CHM predicted from the image by an existing canopy height model. The predicted CHM can be compared with the lidar directly, and because it is computed from the image, it is in the image's frame of reference. When recovering a known shift with local normalised cross-correlation, the median error is 9.9 px when the lidar is matched against the image, 3.2 px against the predicted CHM, and 0.4 px against itself.

### GMFlow

GMFlow formulates optical flow as global matching. Features from both images are refined by a transformer with self- and cross-attention, every location in one image is correlated with every location in the other, and a softmax converts each row of the correlation matrix into a matching distribution. The flow is the expected matched position minus the location's own position. Because there is no fixed search window, GMFlow can recover large displacements.

### CRFT

CRFT is a cross-modal registration method that adds two components to coarse matching. A flow attention step replaces each coarse flow with an average of nearby flows weighted by feature similarity. A discrepancy-gated refinement step then warps one image's features by the current flow, compares them with the other image's features, and predicts a correction scaled by how well the two modalities agree.

## Method

### Architecture

<figure>
  <img src="{{ '/assets/images/notes/lidar-alignment/architecture.svg' | relative_url }}" alt="Architecture diagram" loading="lazy">
  <figcaption>Fig 5. Architecture of the warp network for a single pass. Components shown in blue are modified from the methods they are adapted from.</figcaption>
</figure>

The network takes two inputs (Figure 5). The image branch has six channels: RGB, a heatmap of tree detections, the predicted CHM, and its valid mask. The lidar branch has one channel, the lidar CHM. All tiles are resampled to a 427 × 427 grid at 0.6 m per pixel. Each branch is encoded by its own dilated convolutional network with a receptive field of 33 px, or approximately two to three crowns, and the complete network has 119 thousand parameters in the small configuration and 465 thousand in the large. The encoder outputs are pooled to 1/8 resolution for matching and 1/4 resolution for refinement.

The pooled features pass through a two-block transformer with self- and cross-attention. Unlike GMFlow, both branches share one set of transformer weights, which keeps the network small. Global matching then follows GMFlow directly, with a learned temperature and a softmax over all 1,024 lidar cells.

The flow attention step of CRFT is replaced with confidence-weighted propagation, in which a small convolutional head predicts the reliability of each cell's match and each cell takes a softmax-weighted average of the flows in its 9 × 9 neighbourhood. This reached a validation error of 2.54 px, compared with 2.65 px for CRFT-style feature attention. Canopy is highly self-similar, so averaging by feature similarity tends to combine flows from crowns that look alike but differ, while a learned confidence can favour well-anchored locations such as crown edges, gaps, and isolated trees.

The refinement step retains CRFT's warp-and-compare structure. The lidar features are warped by the current flow, and a three-layer convolutional network predicts a correction from the image features, the warped lidar features, their cosine similarity, and the current flow. The agreement gate was removed because training with it was unstable, and a closer reproduction of CRFT reached only 2.77 px.

The flow is represented only on a 32 × 32 grid and upsampled with bicubic interpolation, which acts as a hard low-frequency prior. Approximately 73% of the variance in the measured misalignment is global shift and the rest is smooth deformation, so the network does not need, and cannot produce, displacements at the scale of individual crowns. Finally, the network is made equivariant to left–right reflection by averaging its predictions on the tile and its mirror image. This removed a learned constant horizontal offset of approximately 1 px and reduced validation error from 3.42 to 3.09 px.

At inference, the network is applied twice. The first-pass flow is smoothed and used to pre-warp the lidar, and a second network, the refiner, predicts the remaining displacement at twice the resolution.

### Supervision

The network is trained with three sources of data that differ substantially in cost and quality.

The first source is hand-placed landmarks, each marking the same crown, crown edge, or gap in both the image and the lidar. The training set contains 299 tiles with 2,909 landmark pairs, and the validation set contains 76 tiles with 807 pairs. These are the only labels that describe real misalignment, but they are sparse, and each supervises only a disc of pixels around it, with full weight within 4 px tapering to zero at 12 px.

The second source is synthetic warps applied to an aligned canvas. A thin-plate spline through a tile's landmarks warps its lidar onto the image, after which the aligned lidar can be deformed by any known displacement field, providing an exact target at every pixel. Each synthetic field combines a global shift drawn from the real shift distribution, a mild affine transformation, and smooth deformation, and one fifth of samples receive no deformation. The target must be the exact inverse of the applied field. An earlier version used the forward field, which contradicted the real landmarks and caused every model to predict zero flow.

The third source is unlabelled tiles, used for self-supervised pretraining of the encoders. An image patch must be located within a larger lidar patch, using pairs aligned by an earlier version of the warp model.

<figure>
  <a href="{{ '/assets/images/notes/lidar-alignment/supervision.png' | relative_url }}"><img src="{{ '/assets/images/notes/lidar-alignment/supervision.png' | relative_url }}" alt="Validation error by supervision source" loading="lazy"></a>
  <figcaption>Fig 6. Validation error for the same model and schedule trained with each source of supervision.</figcaption>
</figure>

Figure 6 compares these sources with the model and schedule held fixed. Real landmarks alone reduce the error from 6.82 px to only 6.25 px, because each constrains only a small area. Synthetic warps alone reduce it to 4.06 px, but under-predict large real shifts, because the synthetic fields do not exactly match real misalignment. Combining both gives the lowest error, 3.58 px, a 12% relative improvement over synthetic warps alone. Of synthetic-to-real weightings of 1:1, 1:5, and 1:10, 1:5 gave the lowest error. Pretraining further reduces the error of the full schedule from 3.33 px without pretraining to 3.19 px with pairs aligned by a global shift and 3.06 px with pairs aligned by the warp model. The improvement depends on the alignment of the pretraining pairs rather than their number, as 5,000 and 20,000 tiles produced the same result.

### Loss function

Each pixel term uses a Charbonnier penalty $$\rho$$ on the flow vector, weighted by $$1 + 0.5\lVert t \rVert$$ so that large displacements are not dominated by the many pixels near zero. The total loss is

$$
\begin{aligned}
\mathcal{L} = {} & \sum_{d \in \{\text{syn},\,\text{real}\}} \lambda_d \Big[ \rho\big(f_{\text{ref}} - t\big) + 0.9\,\rho\big(f_{\text{coarse}} - t\big) \Big] \\
& + 200\, \mathcal{L}_{\text{curv}} + 0.1\, \mathcal{L}_{\text{conf}}
\end{aligned}
$$

where $$\lambda_{\text{syn}} : \lambda_{\text{real}} = 1 : 5$$. The coarse term keeps the matching stage accurate on its own. $$\mathcal{L}_{\text{curv}}$$ is the bending energy of the 32 × 32 flow on real crops. Its weight of 200 is deliberately large, because with weaker regularisation, tiles with large shifts split into regions that moved independently. $$\mathcal{L}_{\text{conf}}$$ is a binary cross-entropy that trains the propagation head to predict which coarse matches are accurate. The network is trained for 10,000 steps with AdamW on six synthetic and six real crops of 256 px per step.

## Results

### Alignment accuracy

<figure>
  <a href="{{ '/assets/images/notes/lidar-alignment/progress.png' | relative_url }}"><img src="{{ '/assets/images/notes/lidar-alignment/progress.png' | relative_url }}" alt="Validation error at each stage" loading="lazy"></a>
  <figcaption>Fig 7. Validation error after each change to the model.</figcaption>
</figure>

On the 76 held-out tiles, the error decreases from 6.8 px without correction to 2.43 px with the large model and refiner, a 64% relative improvement (Figure 7). On a random, blind-labelled sample of the tiles to which the model is applied, misalignment decreases from 2.5 px to 1.7 px, or from approximately 1.5 m to 1 m. Since click noise alone accounts for approximately 1.2 px, most of the remaining error is attributable to the model.

<figure>
  <img src="{{ '/assets/images/notes/lidar-alignment/typical-shift.gif' | relative_url }}" alt="A tile with a typical shift" loading="lazy">
  <figcaption>Fig 8. A tile with a typical shift of approximately 3.6 px. The isolated trees on the right move onto their crowns in the image.</figcaption>
</figure>

### Effect on a canopy height model

To isolate the effect of alignment, two canopy height models were trained from scratch with identical recipes: a frozen DINOv3 satellite backbone, a DPT decoder, the same losses and data, and 12,500 steps. Model A was trained on the original lidar, and model B on the same lidar after warping it with the warp model. Both were evaluated on 178 lidar tiles from 17 forests on six continents, none of which were used in training. Each prediction was first shifted rigidly onto the lidar, so that neither model is penalised for errors in the georeferencing of the imagery.

<figure>
  <a href="{{ '/assets/images/notes/lidar-alignment/ab-metrics.png' | relative_url }}"><img src="{{ '/assets/images/notes/lidar-alignment/ab-metrics.png' | relative_url }}" alt="Structure metrics, A vs B" loading="lazy"></a>
  <figcaption>Fig 9. Structural accuracy of models A and B against lidar, averaged over 178 tiles, with 95% bootstrap intervals for the difference.</figcaption>
</figure>

Treetop detection, measured as the F1 score of local maxima matched within 3 m, increases from 0.35 to 0.41 and improves on 96% of tiles (Figure 9). The largest gains are for tall trees, with recall of trees over 30 m increasing from 0.29 to 0.37, and canopy edges and gaps are also recovered more often. Height error also decreases, with the mean absolute error at 30 m resolution falling from 5.11 m to 4.56 m (95% CI for the difference −0.81 to −0.33 m), and from 11.8 m to 8.8 m where the canopy exceeds 30 m.

<figure>
  <a href="{{ '/assets/images/notes/lidar-alignment/ab-spectrum.png' | relative_url }}"><img src="{{ '/assets/images/notes/lidar-alignment/ab-spectrum.png' | relative_url }}" alt="Amplitude spectrum, A vs B" loading="lazy"></a>
  <figcaption>Fig 10. Amplitude of predicted canopy height relative to lidar for each wavelength band, pooled over 178 tiles.</figcaption>
</figure>

At crown-scale wavelengths of 4.5–7 m, model B retains 44% more height variation than model A, and its coherence with the lidar is higher in every band (Figure 10). However, each arm is a single short training run, neither matches the released model on most structural metrics, and model B still retains only about a third of the lidar's amplitude at 4.5–7 m. Alignment therefore removes one clear source of blur, but not all of it.

## Summary

In this post we have described a cross-modal flow network, adapted from GMFlow and CRFT, that uses a predicted CHM to bridge aerial imagery and lidar and reduces misalignment on held-out tiles from 6.8 px to 2.43 px. Dense synthetic warps provide most of the training signal, while sparse hand-placed landmarks correct the bias that arises because synthetic fields do not exactly match real misalignment. In a controlled comparison, a canopy height model trained on aligned labels detected more trees, recovered more canopy edges and gaps, and reduced height error relative to an identical model trained on the original labels, with the largest gains in tall forest.
