# openflexo-markdown — Markdown technology adapter

**Status:** Active <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Reads and writes Markdown documents: headings, paragraphs and code blocks are selected, added and played by roles.

| | |
|---|---|
| Technology | Markdown, through flexmark |
| Libraries | `flexmark` 0.64.8 |
| Family | `DOC` · `R/W` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `MarkdownDocumentResourceFactory` (.md) |
| Test resource center | `http://openflexo.org/markdown-test` |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `MarkdownModelSlot` | `MDModelSlot` | `MarkdownHeadingRole`, `MarkdownParagraphRole`, `MarkdownCodeBlockRole` | `AddMarkdownHeading`, `AddMarkdownParagraph`, `AddMarkdownCodeBlock`, `CreateMarkdownDocumentResource` | `SelectMarkdownHeading`, `SelectMarkdownParagraph`, `SelectUniqueMarkdownHeading`, `SelectUniqueMarkdownParagraph` |

## Example

VirtualModels of the test resource center, for instance `FML/MarkdownModel.fml/MarkdownModel.fml` (165 lines).

Scripts: `markdown-ta-test-rc/…/FML/AutomatedTests/`.

## Modules

| Module | Content |
|---|---|
| `markdown-ta` | adapter, model slots, resources, domain model, dictionaries |
| `markdown-ta-ui` | controller, icons, module views, inspectors |
| `markdown-ta-test` | tests |
| `markdown-ta-test-rc` | test resource center |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-markdown:markdown-ta-test:cleanTest :openflexo-markdown:markdown-ta-test:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`MARKDOWN-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`MARKDOWN-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-markdown/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
