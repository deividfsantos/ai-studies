# How LLMs work under the hood — Speaker notes

About 10 minutes, 15 slides. Concepts take about 5:30 and the four code walkthroughs about 4:20.
Times are per slide; the running total is in brackets.

In the deck press **N** to see these notes and a timer under the slide. On the code slides, each → highlights the next step in the code before moving on.

## 1. How LLMs work under the hood

*0:15 · [0:15]*

- Topic: what happens inside an LLM.
- For each idea I wrote a small Java program. Concept first, then the code.

## 2. Why does the model answer, fail and cost what it does?

*0:25 · [0:40]*

- One question: why does the model answer, fail and cost what it does?
- Six concepts. Four have a Java experiment; attention and training are intuition only.
- All plain Java 21, local model, no API key. The code is in the `code/` folder.

## 3. Models read tokens, not words

*0:35 · [1:15]*

- The model never sees words: text is cut into tokens (whole words, pieces, punctuation).
- Tokenizers are trained mostly on English, so other languages break into more pieces.
- Everything is measured in tokens: price, rate limits, context window.

## 4. Same meaning, different bill

*0:35 · [1:50]*

- Same sentence: 14 tokens in English, 24 in Portuguese.
- JSON is the most expensive per character: every quote, brace and key is a token.
- Takeaway: the format and language you send is a cost decision.

## 5. How to count tokens with a local model

*1:05 · [2:55]*

- Step 1: one method, a text goes in, a number comes out.
- Step 2: two tricks. raw = true skips the chat template (it would add extra tokens). num_predict = 1 stops right away: we only care about reading the prompt.
- Step 3: a normal HTTP POST with Java's built-in HttpClient to Ollama running locally. No SDK.
- Step 4: Ollama answers with prompt_eval_count, exactly how many tokens it read. A regex pulls it out.
- main() just calls this for 5 sample texts and divides characters by tokens.

## 6. Meaning becomes a direction

*0:35 · [3:30]*

- An embedding model turns a sentence into a list of numbers (a vector).
- Sentences with similar meaning point in a similar direction, even with no words in common: "server is down" vs "API is not responding".
- We compare directions with cosine similarity: 1 = same, 0 = unrelated.
- This is the foundation of semantic search and RAG.

## 7. Embed sentences and compare them

*1:00 · [4:30]*

- Step 1: the embedding model is a Maven dependency and runs in the JVM. No server, no API key.
- Step 2: embed() turns each of the 10 sentences into a float array with 384 numbers.
- Step 3: two nested loops compare every sentence with every other and keep the best match.
- Step 4: the dot product. Multiply position by position and add up: big when both vectors point the same way.
- Step 5: divide by the lengths so only the angle matters, not the size. That's cosine similarity, written by hand: 8 lines.
- Expected: outage sentences match each other; "deploy on Friday" matches "release at the end of the week"; outage vs bakery is near 0.

## 8. Each token looks back at the others

*0:35 · [5:05]*

- Intuition only. While processing "it", every earlier token gets a weight. "server" wins, so the model knows what "it" refers to. (Weights are illustrative.)
- It only looks at what came before.
- Compare with the bigram model coming next: it looks 1 character back. A transformer looks at thousands of tokens, through many layers.

## 9. One token at a time, by probability

*0:30 · [5:35]*

- The model doesn't write an answer: it predicts one token, as a probability over every possible token.
- Pick one, append it, run again. A long answer is this loop thousands of times.
- Temperature and top-p decide how we pick. Let's see it in code.

## 10. The smallest language model: train and sample

*1:15 · [6:50]*

- Step 1: read the training text two characters at a time: current and next.
- Step 2: training is just counting, in a map of maps. That's the whole "model". Trained on a README file, it learned q → u 89% of the time.
- Step 3: temperature is one line: raise each count to the power 1/T. Low T exaggerates the winner, high T flattens.
- Step 4: weighted random pick. Roll a number up to the total, subtract weights until it runs out. generate() calls this 300 times.
- An LLM replaces the counting table with a neural network, but the generation loop is the same.

## 11. Temperature reshapes the odds

*0:40 · [7:30]*

- [Drag the slider.] Low T: the top option takes everything. High T: bars flatten, rare options get a chance.
- Real output from the bigram: 0.2 repeats "the the the", 1.0 makes word-like chunks, 2.0 is noise.
- Top-p is the other knob: only sample from the top tokens that add up to p, cutting the long tail.

## 12. Same idea with a real LLM

*1:00 · [8:30]*

- Step 1: a prompt with many valid answers: name a log parsing library.
- Step 2: same prompt 5 times at temperature 0 and 5 times at 1. At 0 it should repeat itself; at 1 it should vary.
- Step 3: temperature is only a field in the request JSON. Same HTTP call as experiment 1.
- Step 4: the hallucination test. A Java method, a Spring Boot version and a paper that don't exist, asked at temperature 0. Small models tend to answer confidently anyway.
- Rule of thumb: low T for JSON, extraction, classification; higher T for names and ideas.

## 13. From text predictor to assistant

*0:30 · [9:00]*

- Pre-training: the same next-token game on a huge amount of text. Result just continues documents. Most of the cost.
- Instruction tuning: fine-tune on request/answer examples so it answers questions.
- Alignment: RLHF (people rank answers) and Constitutional AI (trained against written principles).
- All done once by the lab. We only do inference.

## 14. Plausible text, not true text

*0:35 · [9:35]*

- All three follow from the same fact: the model only continues the text it was given.
- No memory: each request is independent; chat apps resend the conversation (and pay the tokens).
- Hallucination: like the experiment-04 questions. It predicts plausible text, not true text.
- Cutoff: frozen at training time; recent facts must come in through the prompt, tools or RAG.

## 15. What changes in my day-to-day

*0:20 · [9:55]*

- Cost is tokens: measure them, choose formats.
- Meaning is vectors: search by meaning, not keywords.
- Output is sampling: choose temperature on purpose.
- Plausible is not true: ground and verify.
- Going further: calling the model from code, with structured output and tool use. Thanks, questions?
