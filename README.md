<div align="center">

<!-- HERO BANNER: Palitan ang path pagkatapos mong i-upload ang image sa assets/ folder -->
<img src="assets/banner.png" alt="Clearmark — Minimalist AI Transparency Badges" width="100%" />

# clearmark

**Minimalist SVG badges & copy-paste disclosure snippets for honest AI transparency across code, audio, and creative workflows.**

[![License: MIT](https://img.shields.io/badge/License-MIT-0f172a?style=flat-square)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-059669?style=flat-square)](#)
[![Built by Handlevault](https://img.shields.io/badge/Handlevault-Digital%20Atelier-6366f1?style=flat-square)](#)
[![Support me on Ko-fi](https://img.shields.io/badge/Support_on_Ko--fi-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/handlevaultofficial)


[Preview Badges](#-badge-collection) • [YouTube & Audio Snippets](#-youtube--audio-descriptions) • [How to Use](#-quick-start)

</div>

---

## Why `clearmark`?

Honest creative disclosure shouldn't require a cluttered paragraph or ugly generic badges. **Clearmark** gives developers, musicians, writers, and solo builders a clean, unified way to credit how a project was made—whether it is human-led, AI-assisted, or SynthID-tagged.

No tracking. No external scripts. No bloat. Just crisp SVGs and plain-text lines you can drop anywhere.

---

## Visual Preview

<!-- PREVIEW GRID IMAGE: Palitan ang path pagkatapos mong i-upload ang preview image -->
<img src="assets/preview-grid.png" alt="Clearmark SVG badge preview in light and dark mode" width="100%" />

---

## Badge Collection

Copy the Markdown or HTML snippet directly into your `README.md`, website footer, or documentation.

| Badge | Category | Markdown Snippet |
| :--- | :--- | :--- |
| ![Human-Led Edit](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/human-led-edit.svg) | Audio / Video | `![Human-Led Edit](https://raw.githubusercontent.com/<your-username>/clearmark/main/assets/human-led-edit.svg)` |
| ![AI-Assisted Audio](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/ai-assisted-audio.svg) | Music / Sound | `![AI-Assisted Audio](https://raw.githubusercontent.com/<your-username>/clearmark/main/assets/ai-assisted-audio.svg)` |
| ![SynthID Tagged](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/synthid-tagged.svg) | Verification | `![SynthID Tagged](https://raw.githubusercontent.com/<your-username>/clearmark/main/assets/synthid-tagged.svg)` |
| ![Code Human-Reviewed](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/code-human-reviewed.svg) | Software | `![Code Human-Reviewed](https://raw.githubusercontent.com/<your-username>/clearmark/main/assets/code-human-reviewed.svg)` |
| ![Docs AI-Assisted](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/docs-ai-assisted.svg) | Documentation | `![Docs AI-Assisted](https://raw.githubusercontent.com/<your-username>/clearmark/main/assets/docs-ai-assisted.svg)` |

Replace `<your-username>` with the GitHub account that hosts your copy of `clearmark`.
Only use badges that honestly describe your project.

## YouTube & Audio Descriptions

For creators who want clean, honest disclosure inside video or podcast descriptions:

**Ambient / AI-Assisted Music Loop:**
```text
[clearmark] Audio: AI-assisted music (Google Flow Music / SynthID) · Pacing & transitions: Human-curated fade-in/fade-out.

Mindfulness / Short-Form Content:
[clearmark] Concept & curation: Human-led · Supporting tools: AI-assisted production with transparent disclosure.

## Quick Start

Live Demo / Preview: [https://handlevault-official.github.io/clearmark/](https://handlevault-official.github.io/clearmark/)

1. **Fork or Clone** this repository:
   ```bash
   git clone [https://github.com/handlevault-official/clearmark.git](https://github.com/handlevault-official/clearmark.git)
2. Pick your SVG from the /svg folder or copy the snippet directly from the table above.
3. Customize colors or labels in any text editor—every badge is pure, readable SVG code.

Folder Structure:
clearmark/
├── assets/
│   ├── banner.png          # Hero banner for README
│   └── preview-grid.png    # Light/dark badge showcase
├── svg/
│   ├── human-led-edit.svg
│   ├── ai-assisted-audio.svg
│   ├── synthid-tagged.svg
│   ├── code-human-reviewed.svg
│   └── docs-ai-assisted.svg
├── LICENSE
└── README.md

## How to Apply in YouTube & Docs

### 1. In YouTube Video Descriptions
YouTube descriptions don't render SVG badges or Markdown image syntax (`![alt](url)`), so use clean **plain-text or bracketed disclosure lines** right inside your description box or pinned comment:

1. Open **YouTube Studio** → select your video → go to **Details**.
2. Paste a clear disclosure line near the bottom or credits section of the **Description**:
```text
[clearmark] Audio: AI-Assisted (Google Flow Music / SynthID) · Pacing & transitions: Human-Led Edit
3. For multi-part or recurring series (such as ambient loops, radio streams, or short reminders), keep the format consistent across uploads so viewers and reviewers can spot it easily.
4. Click Save and check the published video description to verify spacing and readability.
2. In Docs, Markdown & README Files
In GitHub repositories, Markdown docs, or documentation pages that support Markdown or raw HTML, link directly to the SVG badge in handlevault-official/clearmark (or your own fork):

Other users only need the full URL of the badge. There's nothing to install or download.

Option 1: Copy and paste (easiest)

1. Open your README or the showcase: https://handlevault-official.github.io/clearmark/
2. Copy the snippet for the badge that matches their project.
3. Paste it into their own README.md or docs, then commit.

For example, if their project has AI-assisted audio:

![Audio: AI-Assisted](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/ai-assisted-audio.svg)

Option 2: HTML (for websites or blogs)

<img src="https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/ai-assisted-audio.svg" alt="Audio: AI-Assisted" height="24" />

Option 3: Download and host it themselves

1. Download the .svg file.
2. Put it in their own assets/ folder.
3. Use a relative path: ![Audio: AI-Assisted](assets/ai-assisted-audio.svg)

Which badge to pick

If their project...	Badge
Was edited by a person (video or pacing)	Pacing · Human-Led Edit
Uses AI for audio or music	Audio · AI-Assisted
Has a SynthID watermark on its media	Provenance · SynthID Tagged
Had its code reviewed by a person	Code · Human-Reviewed
Used AI to help write its docs	Docs · AI-Assisted

They should only use a badge that honestly describes their project.

Add this to your README so everyone knows what to do:

## How to use:

1. Pick the badge that matches your project (see the table above).
2. Copy its Markdown snippet and paste it in your README, docs, or footer.
3. Commit. No install or build step needed.

```md
![Audio: AI-Assisted](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/ai-assisted-audio.svg)
```

Only use badges that honestly describe your project.

## Transparency & Provenance:

1. YouTube Descriptions (Plain-Text Label + Disclosure)
Because YouTube descriptions render plain text rather than SVG images or Markdown image links, use a bracketed channel/project label with the [clearmark] disclosure line:
[Tiny Joy Beats & Cloud Kingdom Radio· clearmark] Audio: AI-Assisted (Google Flow Music / SynthID) · Pacing & transitions: Human-Led Edit · clearmark]
[Tiny Love Track · clearmark] Audio: AI-Assisted (Google Flow Music / SynthID) · Pacing & transitions: Human-Led Edit
· clearmark]
Example of how it appears to viewers inside a video description:
Credits & Transparency
[Tiny Joy Beats · clearmark] Audio: AI-Assisted (Google Flow Music / SynthID) · Pacing & transitions: Human-Led Edit
2. GitHub README.md & Markdown Docs (Rendered SVG Badges)
On GitHub and Markdown pages that support image syntax, link directly to the badge files in handlevault-official/clearmark. Make sure the folder name (assets/ vs. svg/) matches where your .svg files are stored in the repository:

![Audio: AI-Assisted](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/ai-assisted-audio.svg)
![Pacing: Human-Led Edit](https://raw.githubusercontent.com/handlevault-official/clearmark/main/assets/human-led-edit.svg)

Concept & curation: Handlevault Digital Atelier · Video edit: human-led · Music: AI-assisted (Google Flow Music)
Disclosure badges by [clearmark](https://handlevault-official.github.io/clearmark/)

Part of **Handlevault Digital Atelier** (`crisp-suite-hub`) · Disclosure badges by [clearmark](https://handlevault-official.github.io/clearmark/)

Verification: Save README.md and open the Preview tab on GitHub to confirm both SVG badges render cleanly with no broken image icons.

Contributing
Have a practical transparency label that creators or devs need? Open a Pull Request or start an Issue with your suggested label and use case.
<div align="center">

Maintained by Handlevault Digital Atelier (crisp-suite-hub)
Released under the MIT License.
</div>
