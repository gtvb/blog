# Blog

Personal blog built with Hugo. The interface is in English and Portuguese. Pushing to `main` publishes the site.

The author only writes. Claude handles the rest: creating files, front matter, categories, dates, previewing, committing and publishing.

## Posts

- Create with `hugo new content posts/<slug>.md` (English) or `posts/<slug>.pt.md` (Portuguese). The author picks the language; don't translate unless asked.
- Fix spelling and grammar, but keep the author's words and informal tone. List what was corrected.
- Reuse existing categories when they fit, with the same name in both languages.

## Drafts

- New posts start with `draft: true`, which keeps them off the site. Preview with `hugo server -D`.
- The repo is public: a pushed draft can be read on GitHub. Don't commit drafts unless asked.
- To publish, when the author says it's ready: remove `draft: true`, set `date` to now (never in the future), check that `hugo --panicOnWarning -d "$(mktemp -d)"` passes, commit, push, and confirm the post is live.
- To unpublish, put `draft: true` back and push.

## About

`content/about.md` and `content/about.pt.md` must stay in sync. When one changes, update the other to match, keeping the author's tone, and show the result before committing.

A pre-commit hook blocks commits that change only one of them. Enable it once per clone with `git config core.hooksPath .githooks`.

## Commits

Simple messages in English, with no co-author line. Push only when the author asks to publish or push.
