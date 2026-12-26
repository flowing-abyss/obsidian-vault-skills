---
name: knap
description: 'Use only when the request or ongoing conversation clearly concerns creating, refining, or debugging Obsidian Web Clipper templates or field expressions. Validate and test those expressions with the Knap CLI.'
---

# Knap

Use Knap CLI to test Obsidian Web Clipper expressions. A URL, a metadata field, or a generic template request alone is insufficient.

Check availability with `knap --help`. If it is missing, explain that Knap requires Node.js 20 or later and offer installation with `npm install -g knap` or execution with `npx knap`. Do not claim a template was rendered if the tool is unavailable or returns an error.

Run `knap --help` for available commands and options. Discover the language through the CLI's offline reference:

```bash
knap help syntax
knap help filters
knap help filter date
knap help tags
knap help tag for
```

Use the lists to find names, then request individual help for syntax, parameters, and examples with expected output.

## Obsidian Web Clipper

When given a URL, use [defuddle](../defuddle/SKILL.md) first. Preserve the actual data types and distinguish missing keys, empty strings, scalar text, arrays and objects. Keep page content in the data input. Only run templates you have reviewed.

1. Start from the user's existing field and identify the expected result. For site-specific templates use a narrow URL trigger. Preserve the user's field names, property types, path conventions and Templater calls.
2. Check syntax with `knap validate -t '...'`, then render with actual values. Knap does not fetch URLs or resolve Web Clipper's DOM selectors, browser metadata, schema paths, highlights or prompts. Supply the resolved values under literal JSON keys or substitute a simple variable for the input while testing filters. Mark simulated values clearly.
3. Test missing and repeated values, extra whitespace, multiple authors, punctuation and partial dates. Prefer a verified author array. Split comma-separated text only when each comma separates authors. Preserve “Surname, Given” pairs. A year alone must stay a year. For filenames apply `safe_name` after choosing the title. Avoid repeating the filename in aliases.
4. Return one copyable expression per changed field, with expected results and any browser-only checks. For a request to edit Web Clipper, confirm the selected template name and trigger before typing, then reopen it and inspect the preview. Avoid creating a note just to test a template.

### Test a Web Clipper expression

```bash
knap render -t '{% if schema:@Article:headline %}{{schema:@Article:headline|safe_name}}{% else %}{{title|safe_name}}{% endif %}' \
  --data-json '{"schema:@Article:headline":"Sample article","title":"Page title"}'
```

This fixture tests the conditional. Remove the schema key to exercise the fallback. Replace the sample values with the page's actual metadata. Only the extension can confirm which variables it sees on the live page.

### Normalize names before creating links

```bash
knap render -t '{{author|trim|replace:("\|":"-","/\s*,\s*/g":",")|split:","|map:item => "[[base/creators/${item}|${item}]]"|join:", "}}' \
  --data-json '{"author":"  Ada Lovelace,  Grace Hopper  "}'
```

This example assumes nonempty text. Guard optional fields with `{% if author %}...{% endif %}` to avoid empty links. For an array of objects, select names with `map:item => item.name` before interpolating `${item}`. A Knap arrow expression cannot call a filter. Use the same pattern with `base/productions/` for publishers or journals.

For vault work, preview on stdout. Create notes and update properties through the matching vault skill and `python3 .claude/_engine/vault.py`. The standalone file and batch examples below are for exports outside the vault. When passing highlights to Templater, keep the user's escape for literal `<%` sequences.

## Usage

Render a template with JSON variables:

```bash
knap render template.md --data article.json -o note.md
```

`-o` creates parent folders and overwrites an existing file once rendering succeeds, so pick a new path to keep a file. Without `-o`, or with `-o -`, Knap prints to stdout.

Supply a template and data inline:

```bash
knap render -t '# {{ title | trim }}' --data-json '{"title":"Hello"}'
```

Override a variable or pipe JSON data:

```bash
knap render template.md --data article.json --set 'title=Custom title'
cat article.json | knap render template.md --data -
```

Data must be a JSON object; its properties become template variables. `--set` overrides literal top-level keys with strings. Use JSON for nested objects, arrays, numbers, and booleans.

Choose one template source (file, `-t`, or stdin) and one data source (`--data` or `--data-json`). Only one input can read stdin. Without a template file or `-t`, Knap reads the template from stdin.

Errors exit with status `1`; diagnostics go to stderr. Warnings can accompany successful output.

## Templates

Use `{{ variable }}` for values, `|` for filters, and `{% ... %}` for logic. For example, save this as `template.md`:

```knap
---
{{ title | yaml_property:"title" }}
{{ tags | yaml_property:"tags" }}
---
# {{ title | trim }}
{% if author %}
By {{ author }}
{% endif %}

{{ content }}
```

Use `yaml_property` for complete frontmatter properties so values are quoted and indented correctly. The CLI includes standard filters, but does not supply Web Clipper browser variables, selectors, prompts, or DOM-dependent HTML filters. Supply variables through JSON.

Check a template before rendering:

```bash
knap validate template.md
```

Validation checks syntax, filter names, and static filter arguments without data or file output. It does not check variable existence, runtime values, or dynamic arguments; render with real data to check runtime behavior. Diagnostics go to stderr and include relevant help commands.

## Defuddle pipeline

Set `url` to the requested page. Extract JSON with Markdown content and preview the rendered note:

```bash
defuddle parse "$url" --md --json \
  | knap render template.md --data -
```

Defuddle's JSON properties, such as `title` and `content`, become template variables directly.

## Batch rendering

Create one file per CSV row, JSON array object, or JSON file in a folder:

```bash
knap batch template.md --data articles.csv --output-dir notes \
  --filename '{{ title | safe_name }}.md'
```

Use `--data articles.json` for an array or `--data ./articles` for a folder of JSON objects. CSV headers become variable names and values remain strings. Piped data defaults to JSON; add `--format csv` for piped CSV.

Use `--dry-run` to validate and list output paths without writing files. Existing files need `--overwrite`, even in a dry run. Duplicate output names in one batch are errors even with `--overwrite`.

Filename templates must produce a single filename with its extension, without directories. Use `safe_name` for data-derived names. Without `--filename`, Knap preserves source JSON basenames or numbers CSV rows and array items as `1.md`, `2.md`, and so on.
