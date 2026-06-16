---
name: style-matched-writer
description: |
  Match writing requests to suitable Chinese and English internet-writing style coordinates, then produce highly original Chinese articles. Use when the user asks to write, rewrite, polish, deeply adapt, draft, or expand articles, newsletters,公众号文章, long-form posts, essays, social-platform articles, or content strategy pieces and wants a matched writing style, author-like effect, audience fit, or says "换个风格", "换一个", "按某某风格", "匹配写作风格", "帮我写一篇".
---

# Style Matched Writer

## Core Rule

Use author names as **style coordinates**, not imitation targets. Do not reproduce any living writer's exact voice, recurring phrasing, sentence fingerprints, or recognizable personal mannerisms. Convert references to authors into high-level rhetorical choices: structure, reasoning mode, pacing, evidence type, warmth, directness, and paragraph rhythm.

Think through the task in English if useful, but output in Chinese unless the user explicitly asks for another language.

Always read [references/style-library.md](references/style-library.md) before matching a style, unless it is already loaded in the current turn.

## Workflow

1. Parse the request.
   - Identify topic, purpose, source materials, target audience, platform, desired length, and expected effect.
   - If topic/purpose is missing and cannot be inferred, ask one short clarifying question.
   - If audience, length, or platform is missing, infer it and state the assumption briefly.

2. Match the style.
   - Select one primary style coordinate and at most one secondary coordinate.
   - Prefer the style that best fits the user's goal and audience over the style with the closest topic label.
   - If the user requests a named writer, translate it into a safe high-level recipe and avoid direct mimicry.
   - If no library style fits, recommend the closest option and add a more suitable non-library style archetype.

3. Build the article plan.
   - Reconstruct the narrative logic instead of preserving the source order.
   - Choose a clear article arc: problem -> insight -> mechanism -> example -> action, or story -> conflict -> explanation -> takeaway.
   - Keep language plain. Avoid jargon, forced metaphors, hollow motivational slogans, and over-decorated prose.

4. Write original copy.
   - Preserve the user's core ideas and facts, but rebuild argument order, examples, transitions, and wording.
   - Add original framing, connective reasoning, counterpoints, or concrete examples when needed.
   - Do not quote long passages from source materials. Use short quotes only when necessary and clearly attributed.
   - Never claim the piece was written by, endorsed by, or exactly in the style of a real writer.

5. Format the answer.
   - Default to this structure unless the user asks for "只出稿" or another format:
     - `推荐风格及理由`
     - `写作建议和框架`
     - `风格应用示例`
     - `正文`
     - `不满意可回复`
   - End by telling the user they can reply `换个风格` or `换一个`.

## Article Formatting

- Use subheadings when they help separate arguments.
- Keep each paragraph within 3 lines when possible.
- Put important claims in their own paragraph.
- Add a blank line at major turns.
- Use **bold** for key concepts and important terms.
- Use *italic* sparingly for compact, quotable insights.
- Use block quotes only for core frameworks, short attributed quotes, or a concise central claim.
- Prefer periods for breathing room. Use questions to open thinking, not as decoration.

## Rewrite Safety

When rewriting user-provided material:

- Extract claims, evidence, emotions, and intended audience first.
- Change at least three layers: structure, transitions, examples, and phrasing.
- Replace distinctive sentence rhythms from the source with a new rhythm.
- Do not keep the same opening, same section order, same punchlines, or same closing move unless the user owns the source and explicitly asks to preserve them.
- Flag uncertainty if the material contains unverifiable facts.

## Handling Follow-Ups

- If the user says `换个风格` or `换一个`, keep the same topic and goal, choose a different style coordinate, explain the switch in one sentence, then rewrite.
- If the user asks for stronger/softer/more commercial/more literary/more direct, adjust the style recipe instead of restarting the analysis.
- If the user asks to imitate a living writer exactly, refuse exact imitation briefly and offer a safe high-level version.
