# ASCII Art Web

A web app written in Go that turns text into ASCII art. Choose a style, an alignment and a colour, see the result in the browser, then download it as a text file.

Built by a team of three at Zone01 Athens. The server uses only the Go standard library, and the app can also run in Docker.

![The word "Hello" in white and "Go" in blue, drawn as ASCII art under the form](docs/images/ascii-art-web.png)

## Features

- Three styles: standard, shadow and thinkertoy.
- Left, centre, right and justified alignment.
- Colour for the whole text or only for a part of it.
- Text on more than one line.
- Download of the result as `ascii-art.txt`.
- Light and dark theme.

It supports the standard printable ASCII characters, so Greek letters and emoji are rejected with a clear message.

## Run it

### With Go

You need Go 1.22.2 or newer. From the project folder:

```bash
go run .
```

Then open <http://localhost:8080>. Press **Ctrl+C** to stop the server.

### With Docker

```bash
docker build -t ascii-art-web .
docker run --rm -p 8080:8080 ascii-art-web
```

The image is built in two stages: the first runs the tests and compiles the server, and the second keeps only the server and the files it needs. The server doesn't run as root.

`./build.sh` does the same and keeps the container running in the background.

## How it works

1. **Check the form:** the server checks every value before it uses it, and limits the size of the request.
2. **Draw the text:** each character becomes eight rows from the chosen style, which is loaded once when the server starts.
3. **Align it:** the browser measures how many columns fit on the page, and the server adds the spaces.
4. **Show it:** colours become safe HTML, and the download gets the same text without colours.

The drawing and alignment code comes from our earlier command-line version. The web part is built around it.

The routes, status codes and technical decisions are in [docs/implementation.md](docs/implementation.md).

## Project structure

```txt
main.go               server startup and shutdown
internal/banner/      reads the style files
internal/renderer/    turns text into ASCII art and adds colour
internal/output/      alignment
internal/web/         routes, form checks and pages
templates/, static/   HTML, CSS and JavaScript
banners/              the three styles
docs/                 requirements, design and how we split the work
```

## Tests

```bash
go test -race ./...
```

## Team

| Member | Main part |
| --- | --- |
| Aris | Generating the art, the main page and the text controls ([tasks](docs/tasks/taska/task_a.md)) |
| Spiros | Form checks, errors and the download ([tasks](docs/tasks/TaskB/task_b.md)) |
| Kostis | Colour, showing the result safely, logging, static files and the dark theme ([tasks](docs/tasks/TaskC/task_c.md)) |

Each of us worked on both the Go code and the page for our part. The plan is in [docs/workFlow.md](docs/workFlow.md).

## How AI was used

Kostis used an AI assistant only as a mentor for their part: to explain ideas and give hints, not to write the code.
