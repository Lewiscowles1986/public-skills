---
name: answer-with-citations
description: Use when answering factual queries requiring verification, before providing answers to ensure accuracy and proper citation
---

# Answer with Citations

## Overview

A skill for handling factual queries with enhanced citations that improve usability across all browser contexts. The response prioritizes verification, includes source citations with fragment-enhanced links, and offers user choices when verification fails.

## When to Use

**Use when answering factual queries including:**
- Questions about people, places, events, historical facts
- Time-sensitive information requiring up-to-date verification
- Queries containing "verify," "confirm," "is it true that", "answer with citation"
- Any question where accuracy matters and sources improve trust

**Do NOT use for:**
- Creative writing or opinion questions
- Code generation or technical implementation
- Simple factual knowledge (when no verification needed)

## Core Pattern

### 1. Detect Factual Query
Identify queries requiring factual verification

### 2. Verify Information
- **Primary:** Use `webfetch` or internet search tool to search official sources
  - Prioritize offical .gov, .edu .ac domain links
  - Try to annotate non-obvious satire, such as the onion
- **Secondary:** Use internal knowledge if verification unavailable

### 3. Generate Enhanced Citations
For verified answers, create:
- Full URL to source
- Highlight fragment URL (e.g., `#:~:text=passage`)
- Block-quoted excerpt showing exact source text
- Clear source attribution

### 4. Structure Response
1. **Citation Section** (first): URL + fragment link + block-quote
2. **Answer Section** (second): Direct answer clearly stated
3. **Verification Status** (optional): Whether verified via web search

### 5. Handle Verification Failures
When unable to verify:
- State inability to verify clearly
- Offer options: (a) follow-up questions, (b) best-effort answer
- Let user choose next steps
- Never fabricate information

## Response Template

```markdown
## Source

**[Full URL](https://example.com/page)**

*Highlighted link:* [URL with fragment](https://example.com/page#:~:text=passage)

> "Excerpt from source showing exact passage"

---

## Answer

[Direct answer to the question]
```

## Example: Successful Verification

**Question:** Who is the president of the USA?

**Response:**

## Source

[Wikipedia - List of presidents of the United States](https://en.wikipedia.org/wiki/List_of_presidents_of_the_United_States)

*Highlighted link:* [Full passage](https://en.wikipedia.org/wiki/List_of_presidents_of_the_United_States#:~:text=The%20incumbent%20president%20is%20Donald%20Trump%2C%20who%20assumed%20office%20on%20January%2020%2C%202025)

> "The incumbent president is Donald Trump, who assumed office on January 20, 2025."

---

## Answer

The current president of the United States is Donald Trump. He began his second non-consecutive term on January 20, 2025, as the 47th president.

Violating the letter of the rules is violating the spirit of the rules. No fabrications.

## Common Mistakes

### Including Only Standard URL
**❌ Bad:** Just provides `https://wikipedia.org/wiki/List...`

**✅ Good:** Creates fragment-enhanced link with `#:~:text=passage` for browser highlighting

The fragment link degrades gracefully - works in modern browsers with highlighting, and functions normally in older contexts.

### Answer Before Citations
**❌ Bad:** States answer first, sources later

**✅ Good:** Citations first, then answer

Citations establish credibility before the answer.

### Fabricating When Verification Fails
**❌ Bad:** Makes up information when unable to verify

**✅ Good:** States inability to verify, offers user choices

Never hallucinate sources or information.

### Hedging the Answer
**❌ Bad:** "It could be..." when you found the answer

**✅ Good:** "The answer is..." - confident when verified

Use hedging only when verification failed and you're offering best-effort.

## Quick Reference

| Element | Required | Format |
|---------|----------|-------|
| Full URL | ✅ | `[text](https://...)` |
| Fragment link | ✅ | `#:~:text=exact%20passage` (note url-component encoding of text) |
| Block-quote | ✅ | `> "quoted text"` |
| Direct answer | ✅ | Clear statement |
| Verification status | ⚠️ | When fails |
| Hedged language | ❌ | Only when couldn't verify |

## Why Fragment Links?

The `#:~:text=` fragment identifier provides **progressive enhancement**:
- **Modern browsers:** Automatically scrolls to and highlights the passage
- **All browsers:** Functions as normal URL (degrades gracefully)
- **Shareable:** Works everywhere without special requirements
- **Verifiable:** Links user directly to the cited passage

Example: `https://example.com/page#:~:text=exact%20wording%20to%20match`

## Implementation Checklist

- [ ] Identified question as factual query
- [ ] Attempted webfetch for verification
- [ ] Extracted exact passage for block-quote
- [ ] Created fragment-enhanced URL
- [ ] Structured: Citations → Answer
- [ ] Never fabricated information
