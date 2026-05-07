# NEPQ Cold Call Script Generator

A browser based tool that generates tailored cold call scripts using Jeremy Miner's NEPQ (Neuro Emotional Persuasion Questioning) framework. Built to solve a real workflow problem from my sales internship at Equitable Advisors.

**Live demo:** [tylersexton-dev.github.io/nepq-cold-call-generator](https://tylersexton-dev.github.io/nepq-cold-call-generator)

## The Problem

Cold calling without a script is a coin flip. Cold calling with a generic script is worse, because prospects can hear the canned language from the first sentence and disconnect immediately.

The NEPQ methodology fixes this by replacing pitches with curious, low pressure questions that get prospects to articulate their own problems. The catch is that writing a good NEPQ script takes time, and most reps default to whatever script is sitting on their desk.

This tool generates a custom NEPQ script in under ten seconds based on three inputs: who you're calling, what they're probably struggling with, and what you want from the call.

## How It Works

The user enters three pieces of context: prospect industry, likely pain point, and call objective. The frontend builds a structured prompt around the NEPQ framework and sends it to Anthropic's Claude API. Claude returns a script following Jeremy Miner's exact question structure: connecting question, situation questions, problem awareness questions, solution awareness questions, consequence questions, and a soft transition.

There's also a demo mode that shows a sample output without needing an API key, so anyone landing on the site can see what the tool produces immediately.

## Tech Stack

- Vanilla HTML, CSS, and JavaScript (no framework)
- Anthropic Claude API (claude-sonnet-4-5)
- Hosted on GitHub Pages
- API key stored in browser localStorage (never sent to a third party)

I deliberately kept the stack minimal. The whole app is a single index.html file. No build step, no dependencies, no backend. Easier to host, faster to load, and the code is readable end to end without jumping between files.

## Design Notes

The UI is intentionally editorial rather than generic SaaS. Sales reps and recruiters both spend a lot of time looking at default templates, so I wanted something that felt deliberately designed: warm off white background, serif display type, rust accent, generous whitespace. The point is to signal that the person who built this thinks about details.

## What I Learned

Building this taught me a few things that will carry over to bigger projects:

**Prompts are products.** The system prompt is doing most of the heavy lifting. Small changes in how I described the NEPQ framework dramatically changed the quality of the output. I went through five or six iterations before the structure was reliable.

**Demo mode matters.** The first version of this tool required users to add an API key before seeing anything happen. Conversion was zero. Adding a sample output button completely changed how the tool presented itself.

**Constraints clarify design.** Not using a framework forced me to keep the code small and the UI focused. Single file, single purpose.

## Roadmap

- Industry templates for common verticals (insurance, SaaS, real estate)
- Output as a printable PDF instead of plain text
- Saved script library with localStorage
- Variant generation (e.g., generate three different opening lines)

## About

Built by Tyler Sexton, Business Communication student at SDSU and sales intern at Equitable Advisors. Find me on [GitHub](https://github.com/tylersexton-dev).
