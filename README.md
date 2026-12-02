# Notebook sources

The notebooks behind the posts on [balajimahendra.me](https://balajimahendra.me/blog/).
Each one is the source for a published post, and every saved output here is
what the post shows.

Notebook posts start here. The `.ipynb` file is the source, and
`scripts/notebook-to-post.mjs` renders it into `src/content/blog/<slug>.md`.

## Write the notebook

Run the notebook so the outputs you want are saved. The converter does not
execute code. Then start the first Markdown cell with the title and one intro
paragraph:

```markdown
# Your title

One paragraph that explains what the post is about.
```

The paragraph becomes the search description and the card on `/blog`.

## Hide cells

Put one of these on the first line of a cell. They are comments, so the cell
still runs when you execute the notebook.

- `#hide` removes the cell from the post, code and output.
- `#hide_input` keeps the output and hides the code.
- `#hide_output` keeps the code and hides the output.

Keep the directive on its own line. A comment such as `#hide the axis labels`
is left alone. The converter strips the directive line from code that stays
visible. It also respects Jupyter's own hide settings
(`metadata.jupyter.source_hidden` and `metadata.jupyter.outputs_hidden`).

Markdown cells only use `#hide`, written without a space so it is not a
heading. The source notebook still contains the hidden cells and the directive
comments.

## Publish a notebook from another folder

Notebooks often live in a course repo or a scratch folder. Copy one in and
render its post in a single step:

```sh
npm run notebook:publish -- ~/code/ml-zoomcamp/03-experiment.ipynb
```

The file keeps its own name inside `notebooks/`, then the converter runs on it.
Pass `--force` to replace an existing notebook with the same name, `--name` to
publish under a different filename, and `--slug`, `--date` or `--category`
through to the converter.

Rerunning the same command after an edit refreshes the notebook, the post and
the images together.

## Convert it

```sh
npm run blog:notebook -- notebooks/your-notebook.ipynb
```

Optional flags:

```sh
npm run blog:notebook -- notebooks/your-notebook.ipynb --slug custom-slug
npm run blog:notebook -- notebooks/your-notebook.ipynb --date 2026-11-27
npm run blog:notebook -- notebooks/your-notebook.ipynb --category personal
```

The converter writes:

- `src/content/blog/<slug>.md`
- `public/blog/<slug>/*.webp` for image outputs

Rerun the same command after editing the notebook. The publish date stays the
same unless you pass `--date`. Each run clears and regenerates
`public/blog/<slug>/`, so do not put hand-made files in that folder.

## What is supported

- Markdown cells, with the first `# Title` removed from the body.
- `#hide`, `#hide_input`, and `#hide_output` directives, plus Jupyter's
  `source_hidden` and `outputs_hidden` metadata.
- Code cells and their saved outputs.
- Matplotlib and other PNG, JPEG, WebP, GIF and SVG image outputs.
- pandas HTML tables and other `text/html` outputs.
- Plain text, JSON and LaTeX outputs.
- Stream and error outputs, with ANSI color codes stripped.
- Markdown cell attachments.
- Altair and Plotly outputs are kept as HTML. The post loads the chart library
  when the converter sees one.
- `clear_output` and `update_display_data`, so progress bars render their final
  state.

Notebooks are not executed. If a cell has no saved output, the post has no
output for that cell.
