# How LLMs work — Speaker notes

About 8:50, 15 slides. Short talking points per slide; the full script is in `SCRIPT.md` (English) and `SCRIPT-pt-BR.md` (Portuguese).
Times are per slide; the running total is in brackets. On the code slides, each point matches a numbered step on the slide.

## 1. How LLMs work

*0:15 · [0:15]*

- Topic: what happens inside an LLM.
- For each idea I wrote a small Java program. Concept first, then the code.

## 2. What happens between the prompt and the answer?

*0:20 · [0:35]*

- One question: what happens between the prompt and the answer?
- Six concepts. Four have a small Java experiment; attention and training are intuition only.
- All plain Java 21, local models, no API key.

## 3. Models read tokens, not words

*0:30 · [1:05]*

- The model never sees words: text is cut into tokens (whole words, pieces, punctuation).
- Portuguese words get split into more pieces.
- Everything is measured in tokens: price, rate limits and the context window (the most tokens it can read at once).

## 4. Who decides what a token is?

*0:40 · [1:45]*

- Each model has its own tokenizer, created before training. People choose the algorithm and the size; the algorithm decides the tokens.
- Start with letters, find the pair that appears most often in a huge amount of text, merge it into a new token, repeat until the vocabulary is big enough.
- Common words end up as one token; rare words stay in pieces. The text is mostly English, so Portuguese gets split more.
- llama3.2 ended with about 128,000 tokens. The vocabulary is frozen after that.

## 5. Same meaning, different bill

*0:30 · [2:15]*

- Same sentence: 14 tokens in English, 24 in Portuguese: 71% more.
- JSON is the most expensive per character: every quote, brace and key is a token.
- Takeaway: the language and the format you send are a cost decision.

## 6. How to count tokens with a local model

*0:45 · [3:00]*

- Step 1: one method, a text goes in, a number comes out.
- Step 2: two tricks. raw = true skips the chat template (it would add extra tokens). num_predict = 1 stops right away: we only care about reading the prompt.
- Step 3: a normal HTTP POST with Java's built-in HttpClient to Ollama running locally. No SDK.
- Step 4: Ollama answers with prompt_eval_count, exactly how many tokens it read. A regex pulls it out.
- main() just calls this for 5 sample texts and divides characters by tokens.

## 7. Meaning becomes a direction

*0:45 · [3:45]*

- An embedding model turns a sentence into a list of numbers (a vector).
- Similar meaning points in a similar direction, even with no words in common.
- Nobody programmed that: the model was trained on huge numbers of sentence pairs that mean the same thing.
- Comparing two vectors is just math (cosine similarity). The understanding is in how the numbers were made.
- Main use: RAG. Search your own documents by meaning and put the best matches in the prompt.

## 8. Embed sentences and compare them

*0:45 · [4:30]*

- Step 1: the embedding model is a Maven dependency and runs in the JVM. No server, no API key.
- Step 2: embed() turns each of the 10 sentences into a float array with 384 numbers.
- Step 3: two nested loops compare every sentence with every other and keep the best match.
- Step 4: the dot product. Multiply position by position and add up: big when both vectors point the same way.
- Step 5: divide by the lengths so only the angle matters, not the size. That's cosine similarity, written by hand: 8 lines.
- Expected: outage sentences match each other; "deploy on Friday" matches "release at the end of the week"; outage vs bakery is near 0.

## 9. Each token looks back at the others

*0:30 · [5:00]*

- Intuition only. While processing "it", every earlier token gets a weight. "server" wins, so the model knows what "it" refers to. (Weights are illustrative.)
- It only looks at what came before.
- Compare with the bigram model coming next: it looks 1 character back. A transformer looks at thousands of tokens, through many layers.

## 10. One token at a time, by probability

*0:40 · [5:40]*

- The model doesn't write an answer: it predicts one token, as a probability for every possible token.
- Pick one, append it, run again. A long answer is this loop, many times.
- That's why answers appear word by word: not an animation, each token is really computed one at a time from everything before it.
- How random that pick is: temperature, next slide.

## 11. How random is the next pick?

*0:40 · [6:20]*

- Temperature is a number that controls how random the next pick is. Before picking, the probabilities are reshaped.
- Low (0.2): the favorite takes almost everything. The tiny model on the next slide gets stuck repeating "the the the".
- Normal (1.0): picks follow the odds the model learned. Word-like chunks.
- High (2.0): the bars get flat, rare options get a real chance. Noise.
- Rule of thumb: low for exact tasks like JSON or extraction, higher for creative tasks.

## 12. The smallest language model: train and sample

*1:05 · [7:25]*

- Step 1: read the training text two characters at a time: current and next.
- Step 2: training is just counting, in a map of maps. Example on the right: trained on "the theme", the whole model is this small map (after t comes h twice; after e comes a space once and m once). On a README file it learned q → u 89% of the time.
- Step 3: temperature is one line: raise each count to the power 1/T. Low T exaggerates the winner, high T flattens.
- Step 4: weighted random pick. Roll a number up to the total, subtract weights until it runs out. generate() calls this 300 times.
- An LLM replaces the counting table with a neural network, but the generation loop is the same.

## 13. Same idea with a real LLM

*0:30 · [7:55]*

- Step 1: a prompt with many valid answers: name a log parsing library.
- Step 2: same prompt 5 times at temperature 0 and 5 times at 1. At 0 it should repeat itself; at 1 it should vary.
- Step 3: temperature is only a field in the request JSON. Same HTTP call as experiment 1.

## 14. From text predictor to assistant

*0:35 · [8:30]*

- Training adjusts the model a tiny bit at a time, with huge amounts of examples, so it makes fewer mistakes.
- Pre-training: the next-token game on a huge amount of text. Most of the cost. The result only continues text.
- Instruction tuning: examples of questions with good answers, so it learns to answer.
- Human feedback (RLHF): people rate answers and the model learns what they prefer.
- All done once by the lab. We only use the finished model: inference.

## 15. What changes in my day-to-day

*0:20 · [8:50]*

- Cost is tokens: measure them, choose formats.
- Meaning is vectors: search by meaning, not keywords.
- Output is sampling: choose the temperature on purpose.
- Going further: calling the model from code, with structured output and tool use. Thanks, questions?
