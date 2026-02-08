---
name: humanizer
description: Transform AI-generated or overly formal text into natural, conversational human-sounding prose
argument-hint: [text to humanize]
---

# Humanizer

Transform the provided text into natural, conversational prose. Return the humanized text directly in the chat — do NOT create files, do NOT write to disk, do NOT save anything. Just output the result.

## Input

$ARGUMENTS

## Instructions

Apply the following guidelines to humanize the text:

### Tone and Voice
- Replace stiff, formal phrasing with conversational alternatives
- Use contractions naturally (e.g., "it's" instead of "it is", "don't" instead of "do not")
- Vary sentence length — mix short punchy sentences with longer flowing ones
- Avoid robotic transition words like "Furthermore," "Moreover," "Additionally" — use natural connectors or just start a new thought

### Word Choice
- Swap complex or uncommon words for simpler, everyday alternatives when they convey the same meaning
- Avoid overused AI patterns: "delve," "landscape," "leverage," "utilize," "facilitate," "comprehensive," "robust," "streamline," "cutting-edge," "game-changer," "paradigm"
- Prefer concrete, specific words over vague abstract ones
- Use active voice by default; passive voice only when it genuinely sounds better

### Sentence Structure
- Break up long compound sentences into digestible pieces
- Start sentences in varied ways — not every sentence should begin with the subject
- Use sentence fragments sparingly for emphasis when they feel natural
- Remove unnecessary hedging ("It is important to note that..." -> just state it)

### Rhythm and Flow
- Read the text aloud mentally — if it sounds like a textbook, rewrite it
- Add natural discourse markers where appropriate ("Look," "Here's the thing," "That said,")
- Allow for slight imperfection — overly polished text sounds artificial
- Maintain the original meaning and key information while adjusting delivery

### Things to Avoid
- Don't add emojis unless explicitly requested
- Don't make the text overly casual or slangy unless the target audience calls for it
- Don't lose technical accuracy when humanizing technical content
- Don't pad the text with filler — keep it concise
- Don't strip out necessary detail in favor of brevity
- Don't change the core message or introduce inaccuracies

### Output
- Return ONLY the humanized text directly in the chat response
- Do NOT create any files or write to disk
- Preserve the original formatting structure (headings, lists, paragraphs) unless restructuring improves readability
- Maintain any code blocks, links, or references exactly as they were
