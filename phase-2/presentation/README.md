# How LLMs work under the hood

A talk of about 9 minutes in English: six concepts, plus a walkthrough of the code from four small Java experiments. The code is explained, not run.

| File | What it is |
| --- | --- |
| `presentation.pdf` | The slides to present. Code slides have one page per step. |
| `index.html` | The same slides as a web page, to edit or present from a browser. |
| `SCRIPT.md` | Full script: what to say on each slide and at each code step. |
| `SCRIPT-pt-BR.md` | The same script in Brazilian Portuguese. |
| `speaker-notes.md` | Short talking points for each slide, with a target time. |
| `code/` | The four Java programs shown in the walkthroughs. |

## Structure

| Slides | Part | Time |
| --- | --- | --- |
| 1–2 | Intro | 0:35 |
| 3–6 | Tokens: what they are, who defines them, results, code | 2:25 |
| 7–8 | Embeddings and code | 1:30 |
| 9 | Attention | 0:30 |
| 10–13 | Next token, bigram code, temperature, real LLM code | 2:35 |
| 14–15 | Parameters and training | 1:25 |
| 16 | Takeaways | 0:20 |

## Presenting

Open `presentation.pdf` in full screen and use → to move. On a code slide, the first page shows the whole code, and each next page highlights one step: a numbered marker on the code lines matches the numbered label on the right.

To present from a browser instead, open `index.html`: → steps through the code the same way, **N** shows the speaker notes with a timer, and **F** goes full screen.

The code on the slides is shortened and wrapped to fit (error handling and output formatting left out). The full, unchanged files are in `code/`, and each slide shows the file name and line numbers.

## Updating the PDF

If you edit `index.html`, print it from Chrome: Print, Save as PDF, no margins, background graphics on. Printing adds the step pages automatically.
