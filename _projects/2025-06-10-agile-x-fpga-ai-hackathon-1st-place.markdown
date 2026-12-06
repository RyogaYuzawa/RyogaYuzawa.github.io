---
layout: post
title: "1st Place — The University of Tokyo, Agile-X Project: FPGA AI Design Hackathon"
list_title: "1st Place — The University of Tokyo, Agile-X Project: FPGA AI Design Hackathon"
date: 2025-06-10
author: Ryoga Yuzawa
image: /assets/media/projects/agile-x-fpga-ai-hackathon-1st-place/group-photo.jpg
categories: [Project, Competition, FPGA]
tags: [FPGA, Edge AI, KV260, CenterNet, Competition]
description: "1st place in the University of Tokyo Agile-X FPGA AI Design Hackathon, with a 340 FPS camera recognition pipeline on AMD Kria KV260."
keywords: "Agile-X, FPGA AI Design Hackathon, AMD Kria KV260, CenterNet, DPU, edge AI"
summary: "1st place in the University of Tokyo Agile-X FPGA AI Design Hackathon. Our end-to-end camera recognition pipeline achieved 340 FPS on AMD Kria KV260 using CenterNet on DPU IP and hardware, software, and AI co-optimization."
---

## Overview

Our team won **1st place** in the **FPGA AI Design Hackathon**, organized by the University of Tokyo's **Agile-X project**. The event took place on **June 10, 2025**, at **HotSPA 2025 in Inawashiro, Fukushima, Japan**.

The challenge focused on optimizing AI inference on FPGA, balancing processing speed and recognition accuracy. Participants started from a YOLOv3 implementation on KV260 and optimized video recognition performance. See the [official event overview](https://www.agile-x.t.u-tokyo.ac.jp/project/FPGAAIhackathon/) for the competition setup.

Our team's participation and win are featured in [Sony's official interview](https://www.sony.com/ja/SonyInfo/DiscoverSony/articles/202510/agile/).

<figure>
  <img src="/assets/media/projects/agile-x-fpga-ai-hackathon-1st-place/group-photo.jpg" alt="Group photo at the Agile-X FPGA AI Design Hackathon 2025" loading="lazy" style="width: 100%; height: auto;">
  <figcaption style="text-align: center;">FPGA AI Design Hackathon at HotSPA 2025 — June 10, 2025.</figcaption>
</figure>

## Implementation and Result

- **Team members**: Ryoga Yuzawa, Tasuku Takagi, Motoyuki Sugioka
- **Result**: 1st Place — Jun. 2025
- **Platform**: AMD Kria KV260
- **Model / Accelerator**: CenterNet on DPU IP
- **Throughput**: 340 FPS on an end-to-end camera recognition pipeline
- **Approach**: Hardware, software, and AI co-optimization

<!-- Implementation details above are based on the author's supplied project summary. Add architecture, optimization details, and benchmark conditions here when available. -->

## References

{% include link-card.html url="https://www.agile-x.t.u-tokyo.ac.jp/project/FPGAAIhackathon/" label="The University of Tokyo Agile-X — FPGA AI Design Hackathon" %}

{% include link-card.html url="https://www.sony.com/ja/SonyInfo/DiscoverSony/articles/202510/agile/" label="Discover Sony — Interview with the Winning Team" %}
