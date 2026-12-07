# How LLMs work under the hood

A 10-minute talk in English about how LLMs work under the hood: six concepts, plus a walkthrough of the code from the four experiments. The code is explained, not run.

| File | What it is |
| --- | --- |
| `index.html` | The slide deck. Open it in any browser; it works offline. |
| `SCRIPT.md` | Full script: what to say on each slide and at each code step. |
| `SCRIPT-pt-BR.md` | The same script in Brazilian Portuguese. |
| `speaker-notes.md` | Talking points for each slide, with a target time. |
| `presentation.pdf` | A PDF copy of the slides, as a backup or to share. |
| `code/` | The four Java programs shown in the walkthroughs. |

## Structure

| Slides | Part | Time |
| --- | --- | --- |
| 1–4 | Intro, tokens | ~1:45 |
| 5 | Code: `TokenCounter.java` | ~1:05 |
| 6 | Embeddings | ~0:35 |
| 7 | Code: `EmbeddingSimilarity.java` | ~1:00 |
| 8–9 | Attention, next-token prediction | ~1:05 |
| 10 | Code: `BigramModel.java` | ~1:15 |
| 11 | Temperature (live slider) | ~0:40 |
| 12 | Code: `SamplingExperiment.java` | ~1:00 |
| 13–15 | Training, limitations, takeaways | ~1:25 |

## Presenting

| Key | Action |
| --- | --- |
| → / Space | Next step or slide |
| ← | Previous step or slide |
| N | Show or hide the speaker notes and the timer |
| F | Full screen |
| Home / End | First / last slide |

On the code slides each → highlights the next step in the code, with a numbered badge on the matching lines, before moving to the next slide.

The code on the slides is shortened and wrapped to fit (error handling and output formatting left out). The full, unchanged files are in `code/`, and each slide shows the file name and line numbers.

If you edit `index.html`, regenerate the PDF from the browser: Print, Save as PDF, no margins, background graphics on.
