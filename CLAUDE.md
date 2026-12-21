# Blog

Personal blog built with Hugo. The interface is in English and Portuguese.

- **About:** exists in both languages (`content/about.md` and `content/about.pt.md`) and must stay in sync. When one changes, update the other to match, keeping the author's tone, and show the result before committing.
- **Posts:** written in whichever language the author chooses (`post.md` is English, `post.pt.md` is Portuguese). Don't translate them unless asked.

A pre-commit hook blocks commits that change only one About file. Enable it once per clone with `git config core.hooksPath .githooks`.
