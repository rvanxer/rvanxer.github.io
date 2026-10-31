# Rajat Verma — personal website

The website is built with Jekyll. Edit the Markdown sources, then preview locally before pushing to GitHub.

## Where to edit

| File | Content | Published address |
| --- | --- | --- |
| `index.md` | About me, Education, Research interests and News | `/` |
| `publications.md` | Publications and the publication thumbnail | `/publications/` |
| `projects.md` | Project descriptions, images and links | `/projects/` |
| `_includes/sidebar.html` | Shared navigation and profile links | Every page |
| `public/css/custom.css` | Shared appearance and responsive layouts | Every page |
| `_config.yml` | Site title, subtitle and other settings | Site-wide |

Jekyll converts `index.md` into the generated `index.html`. There should not also be an `index.html` source file: both would compete to produce the homepage. Do not edit the generated files in `_site/`.

## Preview in VS Code or WebStorm

1. Open this repository folder in the editor.
2. Open the editor's integrated Terminal.
3. Run:

   ```sh
   ./bin/preview
   ```

4. Open [http://127.0.0.1:4000/](http://127.0.0.1:4000/) in a browser.
5. Edit a Markdown file and save it. Jekyll rebuilds the page and LiveReload refreshes the browser. GitHub is not involved.
6. Press `Ctrl+C` in the terminal when finished.

The first run installs missing preview dependencies into the ignored `vendor/bundle/` folder. Later runs reuse them. Ruby and Bundler must be available; the script has been tested with the Ruby 2.6 and Bundler 2.1 installed on this Mac. It does not install a new global Ruby or change your deployment bundle.

**VS Code shortcut:** choose **Terminal → Run Task → Preview website (Jekyll)**. This runs the same command through `.vscode/tasks.json`.

**WebStorm:** use its built-in Terminal and the same command. No special Jekyll extension is required in either editor.

The editor's normal Markdown preview is useful for reviewing the prose. Use the Jekyll browser preview to inspect the actual sidebar, page layout, cards and styling.

### Settings changes and occupied ports

After changing `_config.yml`, stop and restart the preview. Other page and stylesheet changes rebuild when saved.

If port 4000 is occupied:

```sh
./bin/preview --port 4001 --livereload-port 35730
```

Then open `http://127.0.0.1:4001/`.

For a one-off local build without starting a server:

```sh
BUNDLE_GEMFILE=Gemfile.preview BUNDLE_PATH=vendor/bundle bundle exec jekyll build
```

## Writing and expanding pages

Each page begins with YAML front matter between `---` lines. For example:

```yaml
---
layout: page
title: Publications
permalink: /publications/
---
```

The `permalink` controls the browser address. The rest of the file is page content written in Markdown.

Publications and Projects retain small HTML wrappers to preserve the existing cards and image layouts. The `markdown="1"` attribute tells Jekyll to process Markdown inside a wrapper. Keep a blank line after an opening wrapper and before a closing wrapper.

To add a publication, copy an existing `<article ... markdown="1">` block and replace its title, authors and journal. A minimal card is:

```markdown
<article class="card card-wide article" markdown="1">

[Paper title](https://doi.org/your-paper)
{: .article-title }

**R. Verma**, Co-author
{: .article-authors }

*Journal name* (**2026**)
{: .article-journal }

</article>
```

The `{: .article-title }` lines are Kramdown attributes: they apply the existing visual style to the preceding Markdown paragraph. Keep them immediately below the paragraph they style.

To add a project, copy an existing project block in `projects.md`, use a unique `id` and replace its content. Place new images in `public/img/`. For an ordinary paragraph, list or heading inside a card, use normal Markdown.

## Local preview and publication

`Gemfile.preview` and its lockfile provide a minimal local Jekyll bundle. The original `Gemfile` and `Gemfile.lock` are retained for the existing GitHub Pages workflow. This restructuring does not change how you publish: review locally, then commit and push when ready.

Local development files and installed dependencies are excluded from the generated website. Nothing is committed or pushed by `bin/preview`.

## Documentation

- [Jekyll Markdown pages](https://jekyllrb.com/docs/pages/)
- [Jekyll local development commands](https://jekyllrb.com/docs/usage/)
- [GitHub: testing a Jekyll site locally](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll)

## Repository housekeeping

Keep the CV source (`public/CV/CV.tex` and `CV.cls`) and published PDF (`public/CV/out/CV.pdf`). LaTeX auxiliary files, session histories and generated website output are ignored. Installed preview dependencies in `vendor/bundle/` remain local and are excluded from publication.

The layout is adapted from [Hyde](https://github.com/poole/hyde) and [Poole](https://github.com/poole/poole) by Mark Otto. Their original source attribution remains in the CSS files.
