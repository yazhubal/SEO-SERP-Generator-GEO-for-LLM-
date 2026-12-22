# SEO & GEO Prompt Canvas

A private, browser-based workspace for creating evidence-led content prompts for traditional search and AI-assisted discovery. It produces localized prompts in English, German, French, Spanish, Italian, and Polish without sending form data to a server.

## What changed

The generator now treats generative engine optimization as an extension of sound, people-first SEO—not as a separate collection of ranking tricks. Its prompts prioritize clear answers, original evidence, attributable claims, useful structure, accurate metadata, and human editorial review. They avoid fixed character or word-count promises, featured-snippet guarantees, keyword stuffing, and unsupported schema or compliance claims.

## Key features

- **Structured brief:** Capture the topic, related entities and query variants, audience, search intent, content type, tone, competitor references, and an optional writing framework.
- **Evidence plan:** Add first-hand evidence, author expertise, sources, tests, and original media before generation.
- **Selectable deliverables:** Request the article, a concise direct answer, metadata, applicable JSON-LD, GEO guidance, and a technical publishing checklist.
- **Product and vehicle compliance:** Enabled by default. It prevents invented CE, ABE, Teilegutachten, certification, approval, and testing claims, but can be turned off when the subject is unrelated.
- **Current search guidance:** Prompts ask for people-first content, descriptive headings, claim-level source discipline, crawl and index checks, canonical and internal-link review, schema validation, and optional AI-search visibility checks.
- **Six output languages:** English, German, French, Spanish, Italian, and Polish, with localized prompt instructions.
- **Private and offline:** One self-contained HTML file, no external scripts, fonts, trackers, APIs, package installation, or build step.
- **Accessible responsive interface:** Keyboard-friendly controls, visible focus, semantic landmarks, a mobile-first layout, light/dark themes, reduced-motion support, and a larger preview dialog.
- **Local draft persistence:** The current brief and theme are stored only in the browser's local storage. A reset control clears the saved draft.

## Workflow

1. Choose an output language and complete the brief.
2. Add the available evidence, expertise, and original-media notes.
3. Keep the relevant deliverables enabled. Product and vehicle compliance starts on and can be disabled explicitly.
4. Review the generated prompt in the live preview.
5. Copy it into the language model used for the writing task.
6. Verify all facts, sources, structured data, and compliance statements before publishing.

## Run locally

Download [SEO-GEO-Generator.html](SEO-GEO-Generator.html) and open it in a modern browser. It works directly from the file system and does not require an internet connection.

For static hosting, upload the same HTML file to any ordinary static web host. Because the application has no runtime dependencies, no build command is needed.

## Implementation

- Semantic HTML
- Modern CSS with custom properties and responsive breakpoints
- Vanilla JavaScript
- Browser Clipboard, Dialog, and Local Storage APIs

## Customize

Open [SEO-GEO-Generator.html](SEO-GEO-Generator.html) in a text editor:

- `PROMPT_TEMPLATES` contains localized editorial instructions.
- `CURRENT_GUIDANCE` contains the current SEO/GEO guidance for each language.
- `buildPrompt()` assembles the brief, evidence, optional modules, and output requirements.

When changing prompt behavior, keep all six language variants aligned and run the built-in locale validation in the browser.

## Important limitation

The tool creates a production brief, not proof that generated content is correct or eligible for a particular search feature. A qualified person should review factual, legal, safety, and product-compliance claims before publication.

## License

[MIT License](LICENSE)
