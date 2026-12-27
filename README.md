<h1 align="center">Indigo Renderer 5 - Path-Traced Rendering Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Indigo Renderer 5 - physical renderer, GPU acceleration, real-time denoiser, path tracing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Indigo Renderer 5 on Windows, reference page banner" width="100%"></p>

<h2 align="center">One-Click Setup</h2>

<p align="center">
  <a href="https://nune5anjali3.github.io/indigo-renderer-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance architectural visualization artist who has worked in Indigo Renderer 5 for about four years, producing still frames and short animation sequences for interior and exterior archviz clients.

## Opening question

> Q: What does a normal working day with Indigo Renderer 5 look like for you?

Most mornings start with a batch of overnight frames already finished. The user checks the Denoiser output in the render log, watches the sample convergence on any shots that ran long, and re-queues whatever needs another pass. Afternoons are for lighting tweaks and test crops, usually at half resolution before committing to a final.
​
## On the workflow

> Q: How do you usually begin a new project in Indigo Renderer 5?

A fresh scene starts with an empty Indigo scene, then materials go in through the Material Editor before any mesh import. The user sets the sun and sky model first because the environment drives every decision after it. Camera framing and exposure come next, still on the low sample count preset, so the layout is settled before anything heavy runs.

> Q: What does the middle of a session look like, when things get heavy?
​
This is where the GPU acceleration path earns its keep. The user switches the renderer device to GPU for interactive lighting passes, dropping the sample threshold low enough to judge bouncing light in a few seconds. Once the mood is right, the same scene goes back to CPU at full samples for the final frame.

> Q: How do you finish and deliver a project?

Final output goes through the Denoiser at full strength, then the user saves the tonemapped result as an EXR plus a PNG for client review. A light touch of Firefly Rejection handles stray pixels, and the finished frames land in the delivery folder without extra cleanup in another tool.

## Hot takes

| Topic | Hot take |
| --- | --- |
| GPU rendering | worth switching to early |
| Denoiser | leave at default strength |
| Sample count | stop chasing zero noise |
| Caustics | rarely worth the wait |
| EXR delivery | keep it, always |

## Closing question

> Q: What would you tell someone starting with Indigo Renderer 5 today?

Set your render device to GPU on day one and keep the sample threshold low for every test. New users burn hours waiting on CPU previews that a short GPU pass would have answered in seconds. Decide lighting on fast previews, then run the final frame properly.

## Notes

Indigo Renderer is a product of Glare Technologies. Indigo Renderer 5 is a trademark of its respective owner. Mention of features and settings reflects the user's own working experience and may vary across builds.

<!-- m:6c3bb62ef5 -->
