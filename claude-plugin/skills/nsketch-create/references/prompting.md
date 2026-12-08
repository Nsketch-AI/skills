# Prompting Guide

## Images

Structure: **subject → style → lighting → composition → details**.

> "A ceramic coffee mug on a marble counter, product photography, soft morning window light, shallow depth of field, 85mm, steam rising"

- Name a concrete style ("editorial photo", "3D render, clay material", "flat vector illustration") — vague words like "beautiful" do nothing.
- Lighting words carry the most weight: golden hour, softbox, neon, overcast, rim light.
- For text in the image, quote it exactly and keep it short; pick a model that is good at text from `list_models`.
- Edits: describe the *change*, not the whole scene — "replace the sky with a storm, keep everything else".

## Video

Add **camera movement and motion** to the image structure:

> "Slow dolly-in on a lighthouse during a storm, waves crashing, handheld feel, cinematic, dusk"

- One scene, one camera move per clip. Multi-action prompts produce mush.
- Describe what moves and how fast; static prompts produce near-still footage.
- For image-to-video, the prompt should describe the motion only — the look comes from the image.

## What not to do

- Don't rewrite a detailed user prompt — trust it, fix only missing essentials.
- Don't stack 10 style keywords; 2–3 strong ones beat a pile.
- Don't put negative instructions in the prompt ("no blur") — most models ignore them.
