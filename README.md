# Handwritten Digit Recognition

> ### ⚠️ Attribution
>
> **This is not my original work.** It is a study copy of an open-source project
> by **Hovhannes Hovhannisyan**, kept here for learning purposes.
>
> The original was published at `github.com/hoffhannisyan/handwritten-digit-recognition`
> and released under the **MIT License**, as declared in `package.json`:
>
> ```json
> "author": "Hovhannes Hovhannisyan",
> "license": "MIT",
> "repository": "git+https://github.com/hoffhannisyan/handwritten-digit-recognition"
> ```
>
> That upstream repository is **no longer reachable** — both the repo and the
> `hoffhannisyan` account return `404` as of 2026-08-25 — so this copy cannot be
> converted into a proper GitHub fork, and the original `LICENSE` file could not
> be retrieved. The `LICENSE` in this repository is the standard MIT text with
> the copyright attributed to the original author, added so the licence notice
> travels with the code as MIT requires.
>
> All credit for the design and implementation belongs to the original author.
> My involvement is limited to reading and running it.

---

## What it does

A browser-based application for real-time handwritten digit recognition. You
draw a digit on an HTML5 canvas and a neural network — trained on MNIST with
PyTorch, then reimplemented in plain JavaScript for the browser — classifies it
as you draw.

## Running it

Requires Node.js 16 or newer. There are no dependencies to install.

```bash
npm start
```

Then open the address printed in the terminal.

## Layout

```
app.js          static file server (Node http, no framework)
constants/      MIME types and server configuration
public/         the client — canvas UI and the JS inference code
package.json    metadata; declares the MIT licence and original author
```

## Why this repository exists

I kept it to study how a PyTorch-trained network can be ported to run entirely
client-side with no dependencies and no inference server. If you are looking for
my own machine-learning work, see
[my profile](https://github.com/gajanand27-05) — for example
[sg-cube_v1](https://github.com/gajanand27-05/sg-cube_v1) or
[NoteSmith](https://github.com/gajanand27-05/NoteSmith).
