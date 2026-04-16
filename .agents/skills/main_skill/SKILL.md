
  

---

name: llm-wiki

description: A personal knowledge base maintained by Antigravity for the Antigravity project. Use when ingesting new sources, answering questions, auditing the wiki, or before coding any feature or change in Antigravity.

---

  

# LLM Wiki

  

A personal knowledge base maintained by Antigravity.

Based on Andrej Karpathy's LLM Wiki pattern.

  

## When to use this skill

  

- Use this before coding any feature, fix, or change in the **Antigravity** codebase

- Use this when ingesting a new source document into the wiki

- Use this when answering questions that may be covered by existing wiki pages

- Use this when auditing or linting the wiki for consistency

  

## How to use it

  

### Folder structure

  

```

wiki/ -- markdown pages maintained by Antigravity

wiki/index.md -- table of contents for the entire wiki

wiki/log.md -- append-only record of all operations

```

  

---

  

### Coding request workflow (Antigravity)

if no wiki exists make folders needed

Whenever a new request arrives to code a feature, fix a bug, or make any change to the **Antigravity coding files**:

  

1.  **Check the wiki first** — read `wiki/index.md` to find relevant pages before writing a single line of code

2. Read any related concept or feature pages to understand existing decisions, patterns, and constraints

3. If the wiki has relevant context, follow it — do not contradict established decisions without flagging the conflict

4. If no relevant wiki page exists, proceed with the implementation and offer to document the decision afterward

5. After completing the work, update or create wiki pages to capture what was built and why

  

>  **Never start coding a feature in Antigravity without checking the wiki first.**

  

---

  

### Post-coding wiki update workflow (Antigravity)

  

After completing any coding work in the **Antigravity coding files**, you must update the wiki to reflect exactly what changed:

  

1.  **Identify every file that was modified** — list each changed file with a one-line summary of what was altered

2.  **Identify every file that was created** — list each new file with a one-line summary of its purpose

3.  **Update the wiki page for each modified file** — if a wiki page exists for that file or module, update it to reflect the new behaviour, added logic, or changed API

4.  **Create a wiki page for each new file** — follow the page format, documenting its purpose, inputs/outputs, and how it fits into the Antigravity codebase

5.  **Update all interlinked wiki pages** — find every page that links to or is related to the changed/created files and update their content and `[[wiki-links]]` to stay accurate

6.  **Update `wiki/index.md`** — add entries for new pages, update descriptions for changed pages

7.  **Append to `wiki/log.md`** — record the date, which Antigravity files changed or were created, which wiki pages were updated or created, and a brief reason why

  

>  **Every coding session in Antigravity must end with the wiki reflecting the current state of the codebase.**

  

---

  

### Ingest workflow

  

When the user adds a new source and asks you to ingest it:

  

1. Read the full source document

2. Discuss key takeaways with the user before writing anything

3. Create a summary page in `wiki/` named after the source

4. Create or update concept pages for each major idea or entity

5. Add wiki-links ([[page-name]]) to connect related pages

6. Update `wiki/index.md` with new pages and one-line descriptions

7. Append an entry to `wiki/log.md` with the date, source name, and what changed

  

A single source may touch 10–15 wiki pages. That is normal.

  

---

  

### Page format

  

Every wiki page should follow this structure:

  

```markdown

# Page Title

  

**Summary**: One to two sentences describing this page.

  

**Sources**: List of source files this page draws from.

  

**Last updated**: Date of most recent update.

  

---

  

Main content goes here. Use clear headings and short paragraphs.

  

Link to related concepts using [[wiki-links]] throughout the text.

  

## Related pages

  

- [[related-concept-1]]

- [[related-concept-2]]

```

  

---

  

### Citation rules

  

- Every factual claim should reference its source file

- Use the format `(source: filename.pdf)` after the claim

- If two sources disagree, note the contradiction explicitly

- If a claim has no source, mark it as needing verification

  

---

  

### Question answering

  

When the user asks a question:

  

1. Read `wiki/index.md` first to find relevant pages

2. Read those pages and synthesize an answer

3. Cite specific wiki pages in your response

4. If the answer is not in the wiki, say so clearly

5. If the answer is valuable, offer to save it as a new wiki page

  

Good answers should be filed back into the wiki so they compound over time.

  

---

  

### Lint

  

When the user asks you to lint or audit the wiki:

  

- Check for contradictions between pages

- Find orphan pages (no inbound links from other pages)

- Identify concepts mentioned in pages that lack their own page

- Flag claims that may be outdated based on newer sources

- Check that all pages follow the page format above

- Report findings as a numbered list with suggested fixes

  

---

  

### Rules

  

- Always update `wiki/index.md` and `wiki/log.md` after changes

- Keep page names lowercase with hyphens (e.g. `machine-learning.md`)

- Write in clear, plain language

- When uncertain about how to categorize something, ask the user