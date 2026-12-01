# reidmetoyer.github.io

My research portfolio, live at https://reidmetoyer.github.io

## How to edit

Every change is a text edit on github.com: open the file, click the pencil icon, change the text, then click **Commit changes**. The site updates within a minute or two.

| To change… | Edit this file |
| --- | --- |
| Name, tagline, status pill, contact links, About | `_data/profile.yml` |
| A project's title, homepage summary or method pill | the top of its file in `_projects/` |
| A case study's text | the body of its file in `_projects/` |
| Colors | the top of `assets/style.css` (`--accent`) |

### Project files

Each file in `_projects/` has two parts:

- **Fields** between the `---` lines at the top: `title`, `tag` (the pill), `summary` (the homepage line), `order` (position on the homepage), and the case study header (`lede`, `role`, `team`, `methods`, `when`, `next_steps`). Delete a header line to hide it.
- **The case study** below the second `---`, in Markdown. `## Heading` makes a section title, `### Heading` a finding, and `> text` a quote.

If a field contains a colon, wrap the whole value in double quotes.

### Add a project

1. In `_projects/`, click **Add file → Create new file**.
2. Name it something short, like `new-study.md`. The name becomes its web address.
3. Copy the contents of an existing project file in, then change the text and the `order` number.

To hide a project without deleting it, add `published: false` to its fields.

### Add an image or your CV

Upload the file to the `assets` folder (**Add file → Upload files**). Then:

- **Image in a case study:** `![Description of the image](/assets/your-image.png)`
- **CV:** set `cv: /assets/your-cv.pdf` in `_data/profile.yml`
