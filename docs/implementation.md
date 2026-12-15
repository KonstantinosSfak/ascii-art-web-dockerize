# Implementation details

How ASCII Art Web turns a form request into rendered text. For a short overview, see the [README](../README.md).

## Routes

```text
GET   /                       main page, and the target of Clear
POST  /ascii-art              generate and display
POST  /ascii-art/download     download the displayed result
GET   /static/style.css       stylesheet
GET   /static/app.js          column measurement and theme toggle
*     all other paths         custom 404 page
```

## Form fields

Exactly seven keys are accepted. Anything else — an unknown key, or the same key
twice — is rejected.

| Field | Type | Rule |
| --- | --- | --- |
| `text` | textarea | required, up to 4096 characters (whitespace-only is valid) |
| `banner` | radio | `standard` \| `shadow` \| `thinkertoy` |
| `use_color` | checkbox | `on` when present |
| `color` | colour input | `#RRGGBB`, validated only when colouring is on |
| `substring` | text | optional, up to 4096 characters |
| `align` | radio | `left` \| `center` \| `right` \| `justify` |
| `width` | hidden | integer 20–300; generation defaults to 80 and download retains the rendered width if viewport measurement fails |

## Status codes

| Code | When |
| --- | --- |
| `200` | success |
| `400` | empty text, unknown banner or alignment, invalid colour, bad width, unsupported character, malformed encoding, duplicate or unexpected field |
| `404` | unknown route, rendered with the minimal not-found page |
| `405` | wrong method on a known route (with an `Allow` header) |
| `413` | request body over 64 KiB |
| `415` | content type other than `application/x-www-form-urlencoded` |
| `500` | template, presenter, or unexpected internal failure |

Validation error pages keep the values you submitted, so nothing has to be
retyped. Unknown routes use a separate minimal 404 page with a link home.

## One pipeline, two endings

The page and the download run the **same generation pipeline**. The browser
aligns against the output panel; immediately before download, JavaScript
replaces only the download form's width with the current viewport width in
monospace columns. The server then regenerates the validated snapshot as plain
text, so content stays consistent while the download can use a wider alignment.

```text
HTTP request
  |
  |- parse & validate ----------- internal/web/form.go
  |     untrusted strings -> bounded, checked values
  |
  |- choose width --------------- output panel | download viewport
  |
  |- generate ------------------- internal/web/generate.go
  |     banner -> normalize -> build -> align at chosen width
  |
  |- present -------------------- internal/web/presenter.go
  |     ANSI -> styled runs (HTML) + plain text (download)
  |
  `- respond -------------------- HTML page  |  text attachment
```

## 1. Validation

Two boundaries are crossed before a single value is trusted.

**Request level.** The content type must be `application/x-www-form-urlencoded`.
The body is wrapped in a 64 KiB limit **before** `ParseForm` reads it, so a
malicious client can never make the parser allocate without bound. Values are
read from `PostForm` rather than the merged `Form`, which means a query-string
parameter cannot smuggle in a value or conflict with a submitted one.

**Field level.** Raw values are copied into a `FormState` that stays untrusted —
its only job is to be echoed back onto an error page unchanged. Validation then
produces a `GenerationInput` containing nothing but bounded, checked values.
Only that struct reaches generation.

The types enforce the boundary rather than relying on discipline:

```go
FormState        // raw, untrusted — for redisplay
GenerationInput  // validated, bounded — for generation
GeneratedASCII   // aligned ANSI text + the width it was aligned at
StyledLine       // safe runs — for the template
```

Text is deliberately **not** trimmed. HTML's `required` treats spaces as
content, and the original engine accepts whitespace-only input; silently
trimming would change established behaviour to make validation tidier.

## 2. Banner lookup

All three banner files are read and validated **once at startup** into a
read-only registry. Each file is 95 blocks of 9 lines — one block per printable
ASCII character, 32 to 126, of which 8 lines are art. A malformed file stops the
server rather than producing broken output at request time.

A request selects a banner by **identifier**, never by path. No browser value is
ever joined into a filename, which removes path traversal as a category of bug
rather than as a case to be caught.

## 3. Normalization

`renderer.NormalizeInput` splits the text into logical lines, treating four
separators as equivalent: `LF`, `CRLF`, a lone `CR`, and the literal `\n`
escape.

Order matters:

```text
"\r\n" -> "\n"     first  — a Windows line ending is one separator
"\r"   -> "\n"     second — a lone CR is also one
"\\n"  -> "\n"     the CLI-era escape joins the same alphabet
split on "\n"
```

Collapsing `CRLF` first is what keeps one Windows line ending from becoming two
blank-separated lines. After this step, exactly one kind of line break exists,
and every later stage can stop thinking about the question.

Spaces are never trimmed, collapsed, or reordered — leading, trailing, and
repeated spaces all survive into the rendered art.

## 4. Rendering

Each character maps to eight banner rows. Instead of returning flat rows, the
renderer returns **word and space segments**:

```text
"hi there" -> [word "hi"] [space " "] [word "there"]
```

This is what makes justify possible. Once rows are flattened into strings, a
space between words is indistinguishable from a space inside a glyph — and
expanding the wrong one shreds the letters. Keeping the structure lets alignment
expand only the real gaps.

When colouring is on, the substring matcher marks which character positions to
colour. Matching is case-sensitive, evaluated per line, and **includes
overlapping matches**: searching for `aa` in `aaa` colours all three characters,
because both matches are honoured rather than the first one consuming the input.
Those glyph rows are then wrapped in ANSI colour codes.

## 5. Alignment

| Mode | Behaviour |
| --- | --- |
| `left` | rows unchanged |
| `center` | pad each row by half the remaining width |
| `right` | pad each row by the full remaining width |
| `justify` | distribute the remaining columns across the gaps between words |

Justify gives any remainder to the **leftmost** gaps, matching how text
justification reads left to right. Only a space segment with a word on both
sides counts as a gap; leading and trailing spaces are never stretched.

All padding is computed from **visible** width. The width function walks the
string and skips ANSI escape sequences entirely, so a coloured row and an
uncoloured row of the same art pad identically. Without this, turning on colour
would silently shift the layout.

## 6. Width

Alignment needs a column count, and the two browser actions measure different
targets. Immediately before Generate, a hidden probe rendered in the terminal
font converts the output panel's pixel width into columns. Immediately before
Download, the same character measurement converts the current browser viewport
into columns without changing the browser result. Both values are clamped to
20–300. Generation falls back to 80; failed download measurement retains the
server-rendered generation width.

Each measurement happens **once**, when its form is submitted. Resizing sends no
request and does not re-align an existing browser result: the output is a
snapshot of the width it was generated at, and it scrolls sideways rather than
reflowing. A later Download intentionally observes the then-current viewport.

## 7. Presentation

The renderer speaks ANSI; browsers do not. The presenter scans the aligned
output byte by byte and produces both outputs in a single pass — styled runs for
HTML and an ANSI-free string for the download — which is what guarantees the two
can never disagree.

ANSI is treated as renderer-owned control data. Recognised foreground sequences
toggle a colour flag and are consumed:

```text
ESC[30m ... ESC[37m    basic foreground
ESC[38;5;208m          256-colour orange
ESC[38;2;R;G;Bm        truecolor
ESC[0m                 reset
```

Anything incomplete or unrecognised is an **internal failure**, not something to
pass through or guess at. No escape byte ever reaches the HTML or the downloaded
file.

Colour reaches the page as three integers. A `#RRGGBB` value is validated,
converted to `0–255` components, and rendered inside a fixed inline style:

```html
<span style="color: rgb(191, 215, 234)">...</span>
```

The rendered text stays an ordinary escaped template string. No user value is
ever marked as trusted HTML or CSS, so the only thing a request can influence is
three bounded numbers — injection has nowhere to land.

Output is written into a `<pre>` with `white-space: pre` inside a horizontally
scrolling container, preserving every space and line break exactly as generated.

## 8. Server lifecycle

```text
address              :8080
ReadHeaderTimeout    5s
ReadTimeout          15s
WriteTimeout         30s
IdleTimeout          60s
shutdown deadline    5s
```

Templates and banners load once at startup, so no request touches the filesystem
for them. Every page renders into a buffer first: a template failure becomes a
clean `500` instead of a half-written page with a `200` already sent. Buffered
HTML and successful text downloads declare their exact byte size with
`Content-Length`.

Structured logs go to **standard error** — method, route, status, duration, and
the selected banner. Submitted text, substrings, form bodies, generated output,
and headers are never logged. The application manages no log file of its own;
persistence belongs to whatever runs it.

## Limitations

- Only printable ASCII characters present in the banner files can be rendered;
  anything else is a `400` with a clear message.
- One colour and one substring per request. A substring containing a newline
  matches nothing.
- The browser result is a fixed snapshot: resizing the window does not re-align
  it until the next Generate.
- Download alignment targets the browser viewport at the moment Download is
  pressed. A text editor with a different font or window width may show a
  different visual center because plain text has no dynamic layout metadata.
- Text and substring are capped at 4,096 characters, the request body at 64 KiB.
- The theme is remembered per browser tab, not across tabs or sessions.
