---
name: flashcards
description: Create recall-first flashcards for Spaced Repetition in Obsidian. Use for flashcards, study cards, spaced repetition, карточки для повторения, флэшкарды, and колода знаний. Verify category tags, keep the answer compact and preserve review history. Show an example before creating cards.
---

# Obsidian Flashcards

Create flashcards that are easy to grade during recall and remain valuable when opened as ordinary Obsidian notes. The mandatory answer stays small; explanations, tables, sources, and media live after the card boundary.

## Flashcard Template

All flashcards follow this structure:

### Metadata

Do not write frontmatter by hand. `vault` below stands for `python3 .claude/_engine/vault.py`, run from the vault root.

```bash
vault new note/specific/exact --title "binary search" \
  --set tags=note/specific/exact --set tags=category/computer_science \
  --body-file FILE
```

- Type is `note/specific/code` or `note/specific/exact` (`vault types note/specific` describes them).
- Spaced Repetition uses the `#category` tag hierarchy and ignores `#mark/ignore`. Keep the full category path in the tag.
- The engine fills `aliases`, `icon`, `color`, `created`, `updated`, puts exactly one blank line after the frontmatter, and refuses invalid values without writing.

### Content Structure

```markdown
**One precise question or term**
—
The smallest sufficient answer.[^1]

## Подробнее

Optional explanation, decision table, example, callout, illustration, or audio.

[^1]: [Source title](https://example.com)
```

**CRITICAL content rules:**
- Add exactly one blank line between closing frontmatter and the card front.
- Use `—` (em dash) as separator after the title/term
- The first blank line after the answer ends the recall section. Everything below it is extended note content and is not part of the recall criterion.
- Do not put blank lines inside the mandatory answer. Keep it to one independently gradable idea.
- Bold the front as `**Question or term**`. Prefer a question when it makes the expected recall clearer.
- Cite claims with footnote markers in the relevant sentence. Put footnote definitions after a blank line; do not add a separate `Source: [^1]` label.
- Keep the card atomic, but allow the extended note to contain concise details, tables, callouts, examples, wikilinks, illustrations, or audio.
- Leave scheduling to Spaced Repetition. Preserve existing `sr-*` properties and `<!--SR:…-->` comments when editing a card.

## Recall Design

Design the card around how the learner will decide whether recall succeeded:

1. **One cue, one grading target.** The front must make it clear what must be reproduced.
2. **Minimum sufficient answer.** Include only the information that must be remembered every time.
3. **Context independence.** The mandatory answer must make sense without opening Google or another note.
4. **Refined wording.** Remove qualifiers and examples that do not change the core claim.
5. **Split overload.** If it is unclear how many details must be recalled, create multiple cards instead of a list-heavy answer.
6. **Coverage over quotas.** Create enough cards to cover distinct learning objectives. Avoid quotas and duplicate ideas.

### Extended Note Content

After the first blank line, the flashcard becomes a normal knowledge note. Use this area to make the note useful without expanding the required recall:

- explain why the answer matters;
- add a small decision table when it reduces ambiguity;
- link prerequisite and neighboring concepts with wikilinks;
- add a callout for a practical test or common mistake;
- attach an illustration or audio example when perception is part of the concept;
- add authoritative sources as footnotes.

Media placement follows the learning goal:

- put media on the front when it is the stimulus to identify;
- keep it in the mandatory answer only when it is necessary feedback;
- otherwise place it in the extended note as optional reinforcement.

## Common Flashcard Types

### 1. Code Flashcard

**Tag**: `note/specific/code`
**Title format**: `(function_name) **function_name()**` (with parentheses)
**Use**: Programming functions, methods, syntax

Example:
```markdown
---
tags:
  - note/specific/code
  - category/js
aliases:
  - map
created: 2026-02-08T15:30:00+07:00
updated: 2026-02-08T15:30:00+07:00
---

**map()**
—
Creates a new array by applying a function to each element of the original array.

## Example

```js
const numbers = [1, 2, 3, 4];
const doubled = numbers.map(x => x * 2);
// [2, 4, 6, 8]
```
```

### 2. Exact Definition

**Tag**: `note/specific/exact`
**Use**: Precise terminology, formal definitions

Example:
```markdown
---
tags:
  - note/specific/exact
  - category/computer_science/algorithms
aliases: []
created: 2026-02-08T15:30:00+07:00
updated: 2026-02-08T15:30:00+07:00
---

**Quicksort**
—
A divide-and-conquer sorting algorithm that partitions elements around a selected pivot.

## Complexity

| Case | Time |
|---|---:|
| Average | `O(n log n)` |
| Worst | `O(n²)` |
```

## Category Validation

1. Read `home/prefixes.md` to find the category or code prefix.
2. Check the root category against the tags in `base/categories/*.md`.
3. Keep nested categories in a single tag. For example, `computer_science,algorithms` becomes `category/computer_science/algorithms`.
4. If the category is missing, suggest existing alternatives and ask which to use.

## Workflow

### Creating a Single Flashcard

1. **Validate the category first**:
   - Read `home/prefixes.md` to find available categories
   - Use Glob to verify category exists in `base/categories/`
   - If category doesn't exist, stop and ask user

2. **Gather information from user**:
   - What is the flashcard about? (topic/concept)
   - What type of flashcard? (basic, code, exact)
   - What category? (suggest from available in prefixes.md)
   - What is the content/definition?

3. **Generate example flashcard** with:
   - Proper filename (lowercase, noun phrases, no dates/numbers)
   - Metadata with a validated category tag, created through `vault new`
   - A single recall cue, `—`, and a compact mandatory answer ending at the first blank line
   - Optional extended note content after that boundary
   - Footnote sources and useful media where appropriate

4. **Show example to user** and ask: "Is this correct? Should I create this flashcard?"

5. **Create note** in `base/notes/` if user confirms

### Creating Multiple Flashcards

1. **Validate the category first** (same as single flashcard)
2. **Confirm topic and type** with user
3. **Ask for flashcard data** in structured format
4. **Build a learning-objective map** and split it into independently gradable cards; do not impose a fixed card count
5. **Generate examples for all flashcards** with validated metadata
6. **Show examples and ask for confirmation**
7. **Create all flashcards** if user confirms

## Quality Gate

Before creating each card, verify:

- the front asks for one thing;
- the mandatory back can be graded as recalled/not recalled without guessing a list length;
- the first blank line appears only after the mandatory answer;
- the mandatory answer is understandable without the extended note;
- extended details do not silently add new required recall criteria;
- tables are used for decisions or comparisons, not decoration;
- sources are footnotes with a blank line before their definitions;
- media improves recognition or understanding and is not merely ornamental;
- the filename is unique and the category tag is valid.

## Filename Rules

- **Lowercase** (except proper nouns)
- **Noun phrases** (no questions, no pronouns)
- **No dates or numbers** in filename
- **Filesystem-safe** characters only
- **Unique** across vault

Good examples:
- `binary search.md`
- `js map().md`
- `quicksort.md`

Bad examples:
- `What is binary search.md` (question)
- `2024-01-15 binary search.md` (date)
- `binary-search-algorithm-1.md` (number)

## Tips

- **Always validate first** — read `home/prefixes.md` and check `base/categories/` before creating flashcards
- **Keep recall atomic** — one grading target per card; move nuance below the first blank line
- **Code flashcards** should include working examples
- **Exact definitions** are for formal terminology
