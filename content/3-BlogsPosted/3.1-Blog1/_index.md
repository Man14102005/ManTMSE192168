---
title: "Blog 1"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# DELTATRE IMPLEMENTS IAB OPEN MEASUREMENT WITH AWS ELEMENTAL MEDIATAILOR AND DATAZOOM CLIENT SDK ENHANCING AD MEASUREMENT FOR SERVER-SIDE AD INSERTION

## Overview ##
This blog demonstrates how **Deltatre’s VESPER** platform integrates **AWS Elemental MediaTailor** with **Datazoom’s collector SDK** to bring **IAB Open Measurement (OM SDK)** ad viewability and invalid-traffic measurement to **server-side ad insertion (SSAI)** streaming workflows. It enables publishers to verify **MRC** and **GroupM** viewability standards and unlock higher **CPM** rates without pursuing per-platform **OM SDK** certification or exposing sensitive session parameters to client devices.

## Research Process ## 
- **Domain Problem Identification:** Investigated the measurement blind spot in **SSAI** streaming architectures, where server-side ad stitching prevents client players from loading ad creatives directly and makes verifying viewability, completion, and traffic legitimacy difficult.

- **Viewability & Certification Assessment:** Analyzed **MRC** (50% pixels for 2 continuous seconds) and **GroupM** (100% pixels for half duration with audio on) viewability requirements alongside the recurring engineering and annual renewal costs of maintaining **IAB OM SDK** certification across streaming platforms.

- **Architectural Framing:** Formulated a centralized, two-URL integration model for **Deltatre VESPER**:
  - Using server-side session initialization with **AWS Elemental MediaTailor** (`playerParams`, `manifestParams`, and `reportingMode: "client"`) to separate stream playback (`manifestUrl`) from client-side ad tracking (`trackingUrl`).
  - Delegating **IAB OM SDK** session lifecycle and beacon firing to **Datazoom’s collector SDK** while keeping **CDN** tokens, **ADS** credentials, and targeting logic under backend control.

## Main Topics Covered ##
- **Two-URL SSAI Measurement Workflow:** Separating **HLS**/**DASH** manifest stitching (`manifestUrl`) from periodic client polling of ad metadata and playback beacons (`trackingUrl`).

- **Server-Side Session Initialization:**
  - **Backend Configuration:** Passing `playerParams`, `manifestParams` (mapped to `originParams` in **Datazoom**), and `reportingMode: "client"` during explicit session creation.
  - **Client SDK Setup:** Creating a **MediaTailor** session with `trackingUrl`, attaching it to the **Datazoom** context (`attachMediaTailorSession`), and optionally starting **OM SDK** (`startOmidSessionClient`) with per-vendor `accessModeHandler` rules while playing via `manifestUrl`.

- **Automated OM SDK Lifecycle & Verification:** Partner registration, `AdSession` creation (`owner=NATIVE`, `creative type=VIDEO`, `impression type=BEGIN_TO_RENDER`), view and event mapping, direct signal delivery to **Integral Ad Science**, **DoubleVerify**, and **Comscore**, and **GIVT**/**SIVT** invalid-traffic detection.

- **Self-Serve & AI-Assisted Ad Operations:** Managing ad tags across regions and devices (**web**, **mobile**, and **CTV**) via dynamic macros, real-time validation, feature toggles, and natural-language ad-tag generation built on **Amazon Bedrock**.

## Knowledge Gained ##
- **Restoring Ad Context in SSAI:** Deepened understanding of how polling a **MediaTailor** `trackingUrl` bridges server-side stream stitching with client-side viewability and event tracking.

- **Client-Side Viewability & Fraud Signals:** Learned how **OM SDK** captures viewport geometry, pixel visibility, foreground/background state, and audio status alongside **GIVT** and **SIVT** checks across **iOS**, **Android**, web, and **CTV** devices.

- **Centralized Security & Toggle Control:** Understood how server-side session initialization keeps **CDN** tokens and **ADS** credentials off client apps while enabling centralized feature-toggle rollouts.

## Skills Developed ##
- **MediaTailor & Datazoom Integration:** Wiring **AWS Elemental MediaTailor** session tracking URLs with **Datazoom collector SDK** contexts and **OM SDK** client initialization hooks.

- **Cross-Platform Ad & Viewability Architecture:** Designing consistent ad-decisioning and measurement flows across **web**, **mobile**, and **CTV** environments without custom per-client SDK rewrites.

- **Ad-Ops Workflow Streamlining:** Leveraging self-serve macro validation and **Amazon Bedrock**-assisted ad-tag generation to reduce configuration errors across multi-region catalogs.

## Reflection ##
- The most compelling takeaway is that **standardized measurement does not require every streaming provider to bear independent certification overhead** when certified SDKs and server-side orchestration are cleanly paired.

- Keeping session initialization and sensitive parameters on the server—while delegating real-time viewability signals to the client—gives publishers both operational control and advertiser-grade trust.

## Image
![Medical coding workflow solution architecture](/ManTMSE192168/images/blog1.png)
<p align="center"><em>Figure 1: Deltatre VESPER platform architecture.</em></p>

## Link ##
- AWS for M&E Blog: [Deltatre implements IAB Open Measurement with AWS Elemental MediaTailor and Datazoom client SDK enhancing ad measurement for server-side ad insertion](\https://aws.amazon.com/vi/blogs/media/deltatre-implements-iab-open-measurement-with-aws-elemental-mediatailor-and-datazoom-client-sdk-enhancing-ad-measurement-for-server-side-ad-insertion/)
