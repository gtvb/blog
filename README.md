# Gabriel Tiso

My personal blog: a place to write about how things work, mostly in software.

Read it at <https://gtvb.github.io/blog/>.

## Built with

- [Hugo](https://gohugo.io), which turns Markdown files into a static site
- Plain HTML templates and CSS, with no external theme
- GitHub Actions and GitHub Pages for publishing

## Writing

Create a post:

```sh
hugo new content posts/my-post.md
```

Posts start as drafts. Set `categories` at the top of the file to group them by topic, and remove `draft: true` when the post is ready.

## Running locally

With Hugo installed (`brew install hugo` on macOS):

```sh
hugo server -D
```

Open <http://localhost:1313/blog/>. The page reloads on every save, and `-D` includes drafts.

## Publishing

Every push to `main` builds and deploys the site.
