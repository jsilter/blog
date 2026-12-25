# jacobsilterra.com

Personal site and blog, built with [Hugo](https://gohugo.io/) and the PaperMod theme.
Pushing to `main` deploys it through GitHub Actions.

## Writing a new post

1. **Create it** from the template (`archetypes/default.md`):

   ```bash
   hugo new content posts/my-new-post/index.md   # folder, so images sit beside the post
   hugo new content posts/my-new-post.md         # single file, no images
   ```

2. **Fill in the front matter** at the top of the file:

   ```yaml
   ---
   title: "My New Post"
   date: 2026-01-31
   draft: true
   tags: ["machine-learning"]
   summary: "One or two sentences shown in the post list."
   math: true   # only if the post has equations
   ---
   ```

3. **Preview it** at <http://localhost:1313>, including drafts:

   ```bash
   hugo server -D
   ```

4. **Publish it**: set `draft: false`, then commit and push just that post:

   ```bash
   git add content/posts/my-new-post
   git commit -m "Add post: My New Post"
   git push
   ```

### Previewing

`hugo server -D` shows the post as it will really appear, and refreshes each time you save.
Keep it open next to your editor.

Kate can also render Markdown as you type, which is handy for a quick check:

1. `sudo apt install markdownpart`, then restart Kate.
2. Turn on **Document Preview** in **Settings > Configure Kate > Plugins**.
3. Open a `.md` file and click **Preview** in the sidebar.

Kate only understands plain Markdown, so it won't show the site's styling, equations, or shortcodes like `{{< figure >}}`.

### Without Hugo

Create the file by hand in any editor and paste in the front matter above.
Don't copy `archetypes/default.md` itself: only `hugo new` fills in its `{{ ... }}` placeholders.

### Images and math

- Image beside a folder post's `index.md`: `![Alt text](my-image.png)`
- Image in `static/images/`: `{{< figure src="/images/my-image.png" caption="Caption." >}}`
- Math (needs `math: true`): `$inline$` or `$$display$$`

### If a post doesn't show up

- `draft` is still `true`.
- `date` is in the future. Hugo skips it until a build runs after that date.
- The deploy failed. Check the repo's Actions tab on GitHub.

## Installing Hugo

Use the same version as `HUGO_VERSION` in `.github/workflows/hugo.yml`, so previews match the live site.
On Pop!_OS, Ubuntu or Debian (Intel/AMD):

```bash
HUGO_VERSION=0.147.0
wget "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb"
sudo apt install "./hugo_extended_${HUGO_VERSION}_linux-amd64.deb"
```

To upgrade, install the new version locally, check the site with `hugo server -D`, then update `HUGO_VERSION` in the workflow.

On a fresh clone, fetch the theme too: `git submodule update --init --recursive`
