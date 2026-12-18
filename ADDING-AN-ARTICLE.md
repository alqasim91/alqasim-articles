# Adding an article

Every article follows the same shape: **one article file, one visual page, one README row, one entry in `docs/articles.json`.**

## 1. Pick a slug

Short, lower case, hyphens: `ai-wont-replace-billers` for "AI won't replace medical billers. Bad workflows will."

## 2. Write the article

Copy [`templates/article.md`](templates/article.md) to `articles/<slug>.md` and fill in every `{{...}}`.

- Lead with your take. A reader should know where you stand from the first two lines.
- One argument per article. If you have two, that's two articles.
- Back each claim with a fact, a number with its source, or something you saw yourself.
- Keep "Where I could be wrong" honest: the best case against you, not a weak one.
- End with steps a reader can actually take.

## 3. Make the visual page

Copy [`templates/page.html`](templates/page.html) to `docs/articles/<slug>/index.html` and fill in every `{{...}}`. The headline, take, key points and steps must match the article file.

## 4. Add it to the list

In `docs/articles.json`, add an entry at the **top** of `articles`:

```json
{
  "slug": "<slug>",
  "title": "<title>",
  "published": "YYYY-MM-DD",
  "reading_minutes": 5,
  "tags": ["AI", "work"],
  "one_line": "<your take in one sentence>",
  "article_file": "articles/<slug>.md",
  "page": "https://alqasim91.github.io/alqasim-articles/articles/<slug>/",
  "status": "published"
}
```

The visual home page reads this file, so the article shows up there on its own once it's `published`.

## 5. Add the README row

Replace the *First article coming soon* row (or add a new row at the top of the table) in [README.md](README.md):

```markdown
| **[<title>](articles/<slug>.md)**<br><sub>Dec 20, 2026 · 5 min read</sub> | <your take in one sentence> | [Article](articles/<slug>.md) · [Visual page](https://alqasim91.github.io/alqasim-articles/articles/<slug>/) |
```

Then raise the `articles-N` badge by one.

## 6. Check before you merge

- Every `{{` is gone: `grep -rn '{{' articles docs` prints nothing.
- `docs/articles.json` is valid: `python3 -m json.tool docs/articles.json`.
- The page opens, the checklist ticks, and the links work.

## Drafts

A new article can start on its own branch, `draft/<slug>`, with `"status": "draft"` in `articles.json`. GitHub Pages only builds `main`, so nothing is public until the branch is merged and the status is `published`.
