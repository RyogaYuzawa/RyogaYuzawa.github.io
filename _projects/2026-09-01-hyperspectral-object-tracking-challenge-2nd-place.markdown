---
layout: post
title: "2nd Place — Hyperspectral Object Tracking Challenge 2026"
list_title: "2nd Place — Hyperspectral Object Tracking Challenge 2026"
# Only the month is known; the first day is used for collection sorting.
date: 2026-09-01
date_format: "%b. %Y"
author: Ryoga Yuzawa
image: /assets/media/projects/hyperspectral-object-tracking-challenge-2nd-place/award-certificate.png
categories: [Project, Competition, Computer Vision]
tags: [Hyperspectral Imaging, Object Tracking, Video Object Segmentation, Competition]
description: "2nd place out of 256 teams in the Hyperspectral Object Tracking Challenge 2026, with a video object segmentation algorithm using hyperspectral imagery."
keywords: "Hyperspectral Object Tracking Challenge 2026, hyperspectral imagery, video object segmentation, WHISPERS"
summary: "Ranked 2nd out of 256 teams in the Hyperspectral Object Tracking Challenge 2026. Developed a video object segmentation algorithm using hyperspectral imagery; presented orally at IEEE Workshop on Hyperspectral Imaging and Signal Processing: Evolution in Remote Sensing (WHISPERS)."
---

## Overview

Our team placed **2nd out of 256 teams** in the **Hyperspectral Object Tracking Challenge 2026** in **September 2026**.

We developed a **video object segmentation algorithm using hyperspectral imagery**.

<figure>
  <a href="/assets/media/projects/hyperspectral-object-tracking-challenge-2nd-place/award-certificate.pdf">
    <img src="/assets/media/projects/hyperspectral-object-tracking-challenge-2nd-place/award-certificate.png" alt="Second-place award certificate for Ryoga Yuzawa and Tasuku Takagi for HyperDAM at WHISPERS 2026" loading="lazy" style="width: 100%; height: auto;">
  </a>
  <figcaption style="text-align: center;">Second-place award certificate — WHISPERS 2026. <a href="/assets/media/projects/hyperspectral-object-tracking-challenge-2nd-place/award-certificate.pdf">View PDF</a></figcaption>
</figure>

## Implementation and Result

- **Team members**: Ryoga Yuzawa, Tasuku Takagi
- **Result**: 2nd Place — Sep. 2026
- **Participating teams**: 256
- **Task**: Object tracking
- **Input**: Hyperspectral imagery

## Solution

Our method, **HyperDAM**, extends DAM4SAM3 for hyperspectral tracking. It uses spectral information to distinguish targets from visually similar distractors and estimates the full target extent under occlusion.

- **HOTC2026-Modal**: Human-verified masks and tight bounding boxes for all 481 organizer-provided videos.
- **Spectral memory gate**: Calibrated on the first frame, it blocks spectrally inconsistent memory updates without changing the current prediction.
- **Amodal expansion**: A causal spatiotemporal module uses frozen SAM features to expand predictions toward the full target extent. Recovery and smoothing handle target switches and full occlusion.

The final system achieved **68.0093% AUC** and **87.7703% DP@20** in the organizer's private evaluation.

{% include link-card.html url="https://arxiv.org/abs/2609.34396" label="HyperDAM: Hyperspectral Distractor-Aware Memory with Amodal Expansion for SAM 3 Tracking (arXiv)" %}

We presented this work orally at **IEEE Workshop on Hyperspectral Imaging and Signal Processing: Evolution in Remote Sensing (WHISPERS)**.

## Reference

{% include link-card.html url="https://www.grss-ieee.org/event/2026-16th-workshop-on-hyperspectral-imaging-and-signal-processing-evolution-in-remote-sensing-whispers/" label="IEEE GRSS — WHISPERS 2026" %}
