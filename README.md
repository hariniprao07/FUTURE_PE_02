# FUTURE_PE_02

# FUTURE_PE_02: AI Content Marketing using UGC Ads

## Project Overview
This project is Task 2 of the **Future Interns – Prompt Engineering Internship (2026)**. It features a structured prompt engineering system designed to generate high-converting User-Generated Content (UGC) ad packs—including scroll-stopping hooks, Problem → Solution → CTA video scripts, visual directions, and platform-specific captions.

## Brand & Product Chosen
* **Primary Brand:** KoraBrew Cold Brew Concentrate (D2C Specialty Coffee)
* **Secondary Validation (Tone Adaptation):** FocusFlow (B2B SaaS Productivity Tool)

## Tools Used
* **Prompt Engineering & Ad Scripting:** ChatGPT / Claude / Google Gemini
* **AI Video & B-Roll Concepts (Optional):** Runway ML / Pika Labs / CapCut AI
* **Documentation & Delivery:** Google Docs, GitHub

## Prompt Logic & Architecture
The master prompt (`prompts/01_master_ugc_prompt.md`) is built around direct-response ad psychology:
1. **Anti-Ad-Speak Guardrails:** Eliminates generic corporate clichés so scripts sound like authentic, raw creator recommendations.
2. **Conversion Framework:** Enforces a strict **Hook (0–3s) → Problem → Solution → Proof → CTA** structure.
3. **Platform & Brand Adaptation:** Adjusts pacing, `[VISUAL]`/`[AUDIO]` cues, and captions across Instagram Reels, YouTube Shorts, and Facebook Feed, while adapting seamlessly between D2C and SaaS brand voices.

## Repository Structure
* `prompts/01_master_ugc_prompt.md` — Reusable UGC ad generation prompt framework
* `prompts/02_video_broll_prompt.md` — Text-to-video B-roll prompts for Runway ML / Pika / CapCut AI
* `outputs/korabrew_ugc_ad_pack.md` — Complete UGC Ad Pack (5 hooks, 3 platform scripts, captions & CTAs)
* `outputs/brand_tone_adaptation_saas.md` — Tone adaptation demo for a SaaS product

## How to Use
1. Copy the prompt from `prompts/01_master_ugc_prompt.md`.
2. Replace the `{{VARIABLES}}` with any D2C product, local business, or SaaS tool.
3. Run it in ChatGPT, Claude, or Gemini to generate a complete, ready-to-shoot UGC ad pack.
