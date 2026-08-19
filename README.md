# Atelier — AI Phone Case Studio

**Turn a rough idea into an editable phone-case design, then inspect it on a realistic product preview.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-flowercrown.store-6C4CF1?style=for-the-badge)](https://flowercrown.store)
[![Project Type](https://img.shields.io/badge/Project-Public_Showcase-1F6FEB?style=for-the-badge)](#about-this-repository)

![Atelier studio overview](assets/images/studio-overview.png)

## Why Atelier

AI image generators can produce attractive images, but creating a design for a real product involves more than one prompt. People need help expressing an idea, refining only the part that is wrong, and judging how the artwork will look on the final object.

Atelier brings those steps into one human-in-the-loop workspace:

1. Describe an idea or add a reference image.
2. Refine the design brief with AI-assisted prompt enhancement.
3. Generate and compare design candidates.
4. Paint over a selected area and use **Remix** for a local change.
5. Undo, compare and continue iterating without losing the whole design.
6. Inspect the result in both 2D and interactive 3D previews.
7. Save designs to the gallery and revisit previous work.

## Local Remix

Instead of regenerating the entire image for every revision, the user marks the area that should change and describes the intended edit. Provider-specific image editing and local region compositing keep the revision focused on the selected area while preserving the surrounding artwork.

![Selected-area Remix workflow](assets/images/local-remix-workflow.png)

## From Artwork to Product Preview

The same artwork can be checked on a flat phone-case template and an interactive Three.js model. This makes placement, cropping and overall visual balance easier to judge before the design is treated as finished.

![2D and 3D phone-case previews](assets/images/2d-3d-preview.png)

## AI Pipeline

```mermaid
flowchart LR
    A[Idea or reference image] --> B[Prompt enhancement<br/>DeepSeek V4 Flash]
    B --> C[Primary image generation and editing<br/>OpenAI gpt-image-2]
    C -. fallback .-> D[Google image generation]
    C --> E[Candidate selection]
    D --> E
    E --> F[Selected-area Remix]
    F --> G[2D and interactive 3D preview]
    G --> H[Gallery, history and feedback]
```

- **Prompt understanding:** DeepSeek V4 Flash expands and refines a user's brief while keeping the user in control through enhance, refresh and undo actions.
- **Image generation and editing:** OpenAI `gpt-image-2` is the current primary image provider.
- **Service resilience:** a Google image-generation path is available as a fallback.
- **Controlled iteration:** selected-area editing and local compositing reduce unwanted changes outside the user's intended edit.
- **Human-in-the-loop design:** the user compares candidates, revises prompts, selects regions, undoes changes and decides when a design is complete.

Atelier does not claim to introduce a new foundation model. Its focus is the product workflow around existing AI capabilities: helping people express intent, refine locally and evaluate a design on a realistic object.

## System Architecture

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript |
| Product preview | Three.js, 2D phone-case templates |
| Backend | Flask, SQLAlchemy |
| Data and jobs | PostgreSQL, Redis, RQ |
| Image storage | Cloudflare R2 |
| Deployment | Railway |

## Demo Video

An approximately eight-minute end-to-end product walkthrough covers the complete workflow from the initial design brief to local Remix and product preview. A public video link will be added here after the existing export is located and checked for account information.

For now, the live product is available at **[flowercrown.store](https://flowercrown.store)**.

## About This Repository

This is a public product-showcase repository containing selected screenshots and technical documentation. The production source code, credentials, deployment configuration and private user data are not included.

---

Built and maintained by [chenfengqi2000](https://github.com/chenfengqi2000).
