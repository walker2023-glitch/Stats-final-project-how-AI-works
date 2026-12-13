# Inside the AI

A MATH 425 mini-game about how a next-token model makes a decision. One self-contained page has four labs and the project notes:

- **Level 0 — Input & Tokenize.** Pick a preset or type a prompt and four next words. The page splits the prompt into tokens with stable ids, then carries those words into the next two labs.
- **Level 1 — Be the Optimizer.** Three weight sliders change the scores of the four words. Softmax turns those scores into probabilities, and cross-entropy loss tracks the target word.
- **Level 2 — Tune the Temperature.** The same four scores stay fixed. A temperature slider reshapes the probabilities, and you can draw the next token once or in a batch of 20.
- **Level 3 — Set the Guardrail.** A threshold has to block a harmful prompt without blocking two benign ones.
- **My Notes.** Learning notes from three videos, in the original wording, with the open questions left open.

The page is one HTML file. It does not load scripts, fonts, or anything else from the network. The YouTube links in My Notes are the only external URLs, and they are there as references.

## Run locally

Open `index.html` in a browser. Double-click the file, or use File → Open. It works from `file://` and it works offline.

## Edit the content

In `index.html`, the `CONFIG` object at the top of the `<script>` block is the part to edit. It holds:

- Level 0 presets, the custom-prompt labels, and the “Why this matters” placeholder
- the prompts and candidate tokens
- Level 1 feature weights, feature values, biases, and the starting slider positions
- Level 2 fixed scores and the temperature goals
- Level 3 prompts, activations, and the starting threshold
- the “Why this matters” placeholder on each level
- every My Notes entry

Change those values and reload the page. The layout and the math stay as they are.

Softmax subtracts the largest score before the exponential, so a low temperature does not overflow:

`p_i = exp((score_i - maxScore) / T) / sum(exp((score_j - maxScore) / T))`

Cross-entropy for the target word is `L = -ln(p_target)`.

## GitHub Pages

An empty `.nojekyll` file is at the repository root so GitHub Pages serves `index.html` directly and does not run Jekyll.

1. Push this repository to GitHub. Keep `index.html` at the repository root.
2. Open the repository **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/ (root)**, then save.
5. After the site finishes building, it is published at `https://walker2023-glitch.github.io/Stats-final-project-how-AI-works/`.
